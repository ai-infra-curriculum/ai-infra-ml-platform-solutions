## SOLUTION — Exercise 01: Per-Model Dashboard

> Per-exercise solution. The cross-exercise rationale lives in
> [`../SOLUTION.md`](../SOLUTION.md); this file factors the Ex-01
> section into a self-contained reference for graders. The
> companion [`README.md`](./README.md) points at the engineer-tier
> `grafanalib`-based dashboards-as-code implementation that the
> worked artifact below mirrors.

## 1. Solution overview

The deliverable is **one Grafana dashboard per registered model,
generated from code, with a fixed panel layout** that no learner
is free to reshuffle. The module-level rationale
([`../SOLUTION.md`](../SOLUTION.md) §Ex-01) commits the reference
answer to the following panel set and that set is non-negotiable:

| Band | Panels | What it answers |
|---|---|---|
| 1. Golden signals | p50 / p95 / p99 latency, request rate, error-rate %, saturation (GPU + memory util) | "Is the model serving traffic?" |
| 2. ML signals | average confidence, class-distribution histogram, drift score vs last-week baseline | "Is the model serving traffic *correctly*?" |

Four design decisions drive every downstream artifact in this
exercise and in [`../exercise-02`](../exercise-02/),
[`../exercise-03`](../exercise-03/):

1. **One dashboard per model, not one mega-dashboard.** The
   on-call reads this dashboard at 03:00 — it must fit one screen
   per model owner, not scroll through fifty tenants.
2. **Panel layout is reserved by role.** Band-1 is the Google SRE
   *four golden signals* (latency, traffic, errors, saturation)
   in a fixed order
   ([Google SRE Book — *Monitoring Distributed Systems*](https://sre.google/sre-book/monitoring-distributed-systems/)).
   Band-2 is the ML-specific overlay (confidence, class
   distribution, drift). Every model's dashboard looks identical,
   so an incident on `recs-rf` reads the same as an incident on
   `iris-rf`.
3. **Dashboards are generated from code** (`grafanalib`), not
   hand-edited in the Grafana UI. Hand-edited dashboards drift
   across models until band-1 for `iris-rf` looks nothing like
   band-1 for `recs-rf`, which defeats the point of a fixed
   layout. See the engineer-tier worked implementation in
   [`README.md`](./README.md).
4. **Latency is read off `histogram_quantile` over a
   `*_bucket` histogram**, never off an averaged gauge. The
   Prometheus docs are explicit that averages of percentiles are
   not percentiles
   ([Prometheus — *Histograms and summaries*](https://prometheus.io/docs/practices/histograms/));
   this is the most-common correctness bug the rubric catches.

A dashboard that shows infra metrics only, or that collapses
models into one tenant-wide panel grid, is not solving the
exercise.

## 2. Worked implementation

### 2.1 Metric contract the model server must expose

The dashboard assumes the serving container exports Prometheus
metrics with a `model` label on every series. This is the only
contract between model owner and platform team; without it, the
dashboard cannot be generated.

```python
# model_server_metrics.py — the contract model owners implement
from prometheus_client import Counter, Histogram, Gauge

LATENCY = Histogram(
    "model_request_latency_seconds",
    "Request latency",
    ["model", "version"],
    buckets=(0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10),
)
REQUESTS = Counter(
    "model_requests_total",
    "Total requests",
    ["model", "version", "status"],
)
CONFIDENCE = Histogram(
    "model_prediction_confidence",
    "Max softmax probability per prediction",
    ["model", "version"],
    buckets=(0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0),
)
PREDICTED_CLASS = Counter(
    "model_predicted_class_total",
    "Count of predictions per class",
    ["model", "version", "class"],
)
GPU_UTIL = Gauge(
    "model_gpu_utilization_ratio",
    "GPU utilization 0..1 (scraped from DCGM)",
    ["model", "version"],
)
```

Five label contracts, enforced at scrape time:

- `model` is the registered-model name from
  [`../../mod-006-model-management/exercise-01/SOLUTION.md`](../../mod-006-model-management/exercise-01/SOLUTION.md).
- `version` is the registry version (`"1"`, `"2"`, …). Rollback
  changes `version`; it does not change `model`.
- `status` is `"2xx" | "4xx" | "5xx"` only — bucketing in the
  exporter, not in PromQL.
- Latency buckets are **shared across all models** so cross-model
  comparisons on the same percentile are well-defined.
- `model_drift_psi{model,feature}` is emitted by the Ex-03
  [`drift_exporter.py`](../exercise-03/drift_exporter.py);
  the dashboard panels in band-2 read from that gauge.

### 2.2 Dashboards-as-code module

The dashboard builder is a single function that takes a model
name and emits a `grafanalib` dashboard. The output JSON is
committed to version control and applied to Grafana by CI; no
one edits the JSON by hand.

```python
# dashboards/model_dashboard.py
from grafanalib.core import (
    Dashboard, Graph, Row, Target, Templating, Template,
    YAxes, YAxis, SECONDS_FORMAT, PERCENT_FORMAT, SHORT_FORMAT,
)

def _latency_panel(model: str) -> Graph:
    return Graph(
        title=f"Latency p50/p95/p99 — {model}",
        dataSource="prom",
        targets=[
            Target(
                expr=(
                    f'histogram_quantile({q}, sum by (le) ('
                    f'rate(model_request_latency_seconds_bucket'
                    f'{{model="{model}"}}[5m])))'
                ),
                legendFormat=f"p{int(q * 100)}",
            )
            for q in (0.50, 0.95, 0.99)
        ],
        yAxes=YAxes(YAxis(format=SECONDS_FORMAT), YAxis(format=SHORT_FORMAT)),
    )


def _request_rate_panel(model: str) -> Graph:
    return Graph(
        title=f"Request rate — {model}",
        dataSource="prom",
        targets=[Target(
            expr=(
                f'sum by (status) ('
                f'rate(model_requests_total{{model="{model}"}}[5m]))'
            ),
            legendFormat="{{status}}",
        )],
        yAxes=YAxes(YAxis(format=SHORT_FORMAT), YAxis(format=SHORT_FORMAT)),
    )


def _error_rate_panel(model: str) -> Graph:
    return Graph(
        title=f"Error rate % — {model}",
        dataSource="prom",
        targets=[Target(expr=(
            f'sum(rate(model_requests_total'
            f'{{model="{model}",status="5xx"}}[5m]))'
            f' / '
            f'sum(rate(model_requests_total{{model="{model}"}}[5m]))'
        ))],
        yAxes=YAxes(YAxis(format=PERCENT_FORMAT), YAxis(format=SHORT_FORMAT)),
    )


def _saturation_panel(model: str) -> Graph:
    return Graph(
        title=f"Saturation — {model}",
        dataSource="prom",
        targets=[
            Target(
                expr=f'avg(model_gpu_utilization_ratio{{model="{model}"}})',
                legendFormat="gpu",
            ),
            Target(
                expr=(
                    f'sum(container_memory_working_set_bytes'
                    f'{{pod=~"{model}-.*"}}) / '
                    f'sum(kube_pod_container_resource_limits_memory_bytes'
                    f'{{pod=~"{model}-.*"}})'
                ),
                legendFormat="mem",
            ),
        ],
        yAxes=YAxes(YAxis(format=PERCENT_FORMAT), YAxis(format=SHORT_FORMAT)),
    )


def _confidence_panel(model: str) -> Graph:
    return Graph(
        title=f"Mean confidence — {model}",
        dataSource="prom",
        targets=[Target(expr=(
            f'sum(rate(model_prediction_confidence_sum'
            f'{{model="{model}"}}[5m])) / '
            f'sum(rate(model_prediction_confidence_count'
            f'{{model="{model}"}}[5m]))'
        ))],
    )


def _class_dist_panel(model: str) -> Graph:
    return Graph(
        title=f"Predicted class distribution — {model}",
        dataSource="prom",
        targets=[Target(
            expr=(
                f'sum by (class) ('
                f'rate(model_predicted_class_total{{model="{model}"}}[1h]))'
            ),
            legendFormat="{{class}}",
        )],
    )


def _drift_panel(model: str) -> Graph:
    return Graph(
        title=f"Drift (PSI) — {model}",
        dataSource="prom",
        targets=[Target(
            expr=f'max by (feature) (model_drift_psi{{model="{model}"}})',
            legendFormat="{{feature}}",
        )],
    )


def build(model: str) -> Dashboard:
    return Dashboard(
        title=f"Model — {model}",
        uid=f"model-{model}",
        tags=["ml-platform", "model"],
        templating=Templating(list=[
            Template(name="version", query=(
                f'label_values(model_requests_total'
                f'{{model="{model}"}}, version)'
            ), dataSource="prom", includeAll=True, multi=True),
        ]),
        rows=[
            Row(title="Golden signals", panels=[
                _latency_panel(model),
                _request_rate_panel(model),
                _error_rate_panel(model),
                _saturation_panel(model),
            ]),
            Row(title="ML signals", panels=[
                _confidence_panel(model),
                _class_dist_panel(model),
                _drift_panel(model),
            ]),
        ],
    ).auto_panel_ids()
```

Two rows, seven panels, same layout for every model. The CI job
imports `build("iris-rf")`, `build("recs-rf")`, … and posts the
rendered JSON to the Grafana HTTP API.

### 2.3 Rendering + apply flow

```bash
# render.py — committed artifact, runs in CI
python -c '
import json
from dashboards.model_dashboard import build
from grafanalib._gen import DashboardEncoder
models = ["iris-rf", "recs-rf", "churn-xgb"]
for m in models:
    with open(f"out/model-{m}.json", "w") as fh:
        json.dump(
            build(m).to_json_data(),
            fh, cls=DashboardEncoder, indent=2, sort_keys=True,
        )
'

# apply.sh — Grafana HTTP API, one POST per dashboard
for f in out/*.json; do
  curl -sS -H "Authorization: Bearer $GRAFANA_TOKEN" \
       -H "Content-Type: application/json" \
       -X POST "$GRAFANA_URL/api/dashboards/db" \
       -d "$(jq '{dashboard: ., overwrite: true, folderUid: "ml"}' "$f")"
done
```

Everything that is not in `render.py` output is drift. If a
model owner wants a new panel, they open a PR against the
builder; they do not click "Save" in Grafana.

### 2.4 Decision rationale

- **Why the four golden signals.** *Monitoring Distributed
  Systems* in the Google SRE book names latency, traffic, errors,
  and saturation as the minimum coverage set for a user-facing
  service ([Google SRE Book — *Monitoring Distributed Systems*](https://sre.google/sre-book/monitoring-distributed-systems/)).
  A model behind an API *is* a user-facing service, so skipping
  any one of the four is the same bug it would be in a
  non-ML system. The fixed order preserves muscle memory during
  incidents.
- **Why `histogram_quantile` rather than a p95 gauge.** Prometheus
  percentiles live on histogram buckets; computing them in the
  exporter and emitting them as a gauge is mathematically wrong
  when summed across pods
  ([Prometheus — *Histograms and summaries*](https://prometheus.io/docs/practices/histograms/)).
  `histogram_quantile(0.95, sum by (le) (rate(..._bucket[5m])))`
  is the only form the rubric accepts.
- **Why one dashboard per model, not per team or per cluster.**
  Each model has its own owner, its own SLO (see
  [`../exercise-02`](../exercise-02/)), and its own runbook (see
  [`../exercise-05`](../exercise-05/)). Grouping models together
  forces the on-call to filter at read time, which is exactly the
  work that should have been done at write time.
- **Why dashboards-as-code at all.** Hand-edited dashboards drift
  silently; a model that was added in a hurry gets a worse
  dashboard than one that got attention. Generating from code
  makes the dashboard a property of the model, not a property of
  whoever opened Grafana most recently. This is the same
  "state-machine, not folder" principle the registry module
  applies to model versions
  ([`../../mod-006-model-management/SOLUTION.md`](../../mod-006-model-management/SOLUTION.md)).
- **Why the ML row sits *under* the golden signals.** When a page
  fires, the on-call first wants to know whether the service is
  up; the ML signals matter only if the service is up. Any layout
  that buries latency below class distribution loses this
  ordering in the incident reading path.

## 3. Validation steps

A submission is valid when every one of the following observable
checks passes. Each check names the exact API or PromQL call the
grader runs.

1. **Builder is a function of model name, not a template file
   with placeholders.** `build("iris-rf")` and `build("recs-rf")`
   return `Dashboard` instances whose panel titles differ only by
   model name and whose panel targets differ only in the `model=`
   label selector.
2. **Rendered JSON validates.** `grafanalib`'s `DashboardEncoder`
   serializes every output; `jq '.panels | length'` returns the
   same count for every model's JSON.
3. **Each dashboard has exactly seven panels** across two rows —
   four golden signals, three ML signals. Extra panels require a
   module-level review, not a per-model override.
4. **Latency uses `histogram_quantile`** over the
   `..._bucket` series. `jq '.panels[] | select(.title | test("Latency")) | .targets[].expr'`
   contains `histogram_quantile` and `rate(...bucket[`; it does
   not contain a bare `_sum / _count` ratio for percentiles.
5. **Every PromQL target selects the model by label.** `jq -r
   '.panels[].targets[].expr'` shows `model="<name>"` on every
   query. A missing selector means a model owner would see cluster
   totals mixed into their panel.
6. **Error-rate panel is a ratio in `[0, 1]`.** The target
   divides `status="5xx"` requests by total requests over the
   same window; a submission that reports raw 5xx count fails
   because it scales with traffic.
7. **Saturation panel references GPU utilization.** The saturation
   target names `model_gpu_utilization_ratio`; CPU-only saturation
   is not sufficient for GPU-served models.
8. **Drift panel references Ex-03 output.** The drift panel's
   target reads `model_drift_psi{model=…}` — the same gauge
   exported by [`../exercise-03/drift_exporter.py`](../exercise-03/drift_exporter.py).
   If the submission re-implements drift inside the dashboard,
   the two signals will disagree and the module falls apart.
9. **CI apply is idempotent.** Re-running `apply.sh` produces no
   diff against the Grafana UI state on the second run. Idempotent
   apply is what makes dashboards-as-code trustworthy.

## 4. Rubric / review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Per-model scoping | One dashboard per registered model; builder is a function of model name | Single mega-dashboard with a "model" dropdown as the only differentiator |
| Golden-signal coverage | Latency, traffic, errors, saturation all present, in a fixed order | One or more omitted; order shuffled between models |
| Latency math | `histogram_quantile` over `rate(..._bucket[...])` with `sum by (le)` | p95 read off a gauge; percentile of an averaged series |
| Error-rate shape | Ratio in `[0,1]`, status bucketed in the exporter | Raw 5xx count; status parsed in PromQL via regex on every query |
| Saturation | Includes GPU (DCGM) for GPU-served models and memory util | CPU-only; no GPU series |
| ML overlay | Confidence, class distribution, drift (PSI) — three panels, model-labelled | Drift computed inside the dashboard; class distribution derived from logs instead of the Counter |
| Drift wiring | Panel reads `model_drift_psi` exported by Ex-03 | Drift panel queries a different metric name or a different window |
| Dashboards-as-code | `grafanalib` builder in VCS, rendered JSON applied by CI | Dashboard built in UI and the JSON exported post-hoc |
| Apply flow | `apply.sh` is idempotent; second run is a no-op | Each apply creates a new dashboard UID / clones the dashboard |
| Label hygiene | Every PromQL target selects on `model=`; buckets are shared across models | Per-model bucket boundaries; missing selector leaks cluster totals |

A passing submission scores Pass on every row. Dashboards-as-code
is not negotiable — a beautiful hand-edited dashboard still fails
the "Dashboards-as-code" row.

## 5. Common mistakes

Inherited from the module-level list
([`../SOLUTION.md`](../SOLUTION.md) §Common mistakes graders see)
and narrowed to the dashboard exercise:

1. **One mega-dashboard for all models.** Unreadable at 03:00;
   the model owner's eyes land on another tenant's p95 spike and
   wastes five minutes. The fixed per-model layout is the whole
   point.
2. **Percentiles computed as averages.** `avg(p95)` across pods is
   not the p95 of the fleet; neither is
   `rate(_sum) / rate(_count)`. Only
   `histogram_quantile(0.95, sum by (le) (rate(_bucket[...])))`
   is correct
   ([Prometheus — *Histograms and summaries*](https://prometheus.io/docs/practices/histograms/)).
3. **Status parsed in PromQL instead of in the exporter.** Every
   panel that needs an error rate now carries a regex on `status`,
   which drifts across panels; bucket the status at emission and
   keep the dashboard queries boring.
4. **CPU-only saturation on a GPU-served model.** The GPU is the
   expensive resource and the first to pin; a saturation panel
   that ignores it is fiction. Pull GPU utilization from DCGM.
5. **Class distribution read off the inference log instead of the
   `Counter`.** The log arrives late and is often sampled, so the
   dashboard trails production by minutes-to-hours. The Counter
   increments synchronously with the prediction.
6. **Drift re-implemented inside the dashboard.** Two different
   drift calculations guarantee that the dashboard and the alert
   (Ex-02 / Ex-03) will disagree. Read the Ex-03 gauge.
7. **Dashboards edited in the UI.** They work the day they are
   saved and drift from every other model's dashboard within a
   week. The repo is the source of truth; the UI is read-only.
8. **Missing the `model` label on a metric.** Panels silently
   aggregate across tenants, and model owners fight over whose
   traffic is causing a spike. Enforce the label at scrape time.

## 6. References

**Official project documentation**

- Google SRE Book — *Monitoring Distributed Systems*
  (the four golden signals):
  <https://sre.google/sre-book/monitoring-distributed-systems/>
- Prometheus — *Histograms and summaries* (why percentiles must
  be computed over histogram buckets):
  <https://prometheus.io/docs/practices/histograms/>
- Prometheus — *Instrumentation and labels* (naming, status
  bucketing):
  <https://prometheus.io/docs/practices/instrumentation/>
- Prometheus — *Querying basics / `histogram_quantile`*:
  <https://prometheus.io/docs/prometheus/latest/querying/functions/#histogram_quantile>
- Grafana — *Dashboards HTTP API*:
  <https://grafana.com/docs/grafana/latest/developers/http_api/dashboard/>
- `grafanalib` (Weaveworks) — Python DSL for Grafana dashboards:
  <https://github.com/weaveworks/grafanalib>
- NVIDIA DCGM exporter — GPU utilization metrics:
  <https://github.com/NVIDIA/dcgm-exporter>

**Official standards**

- NIST AI Risk Management Framework — MEASURE function
  (measurement surfaces for deployed AI systems; the dashboard
  is the operational view of what Measure asks of a model):
  <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Machine Learning Security Top 10 — ML04 "Membership
  inference" / ML05 "Model theft" motivate rate-limit and
  anomaly panels on the request Counter:
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — tactics on model-service reconnaissance and
  exfiltration; the dashboard's traffic + error panels are the
  defender's first look at those behaviors:
  <https://atlas.mitre.org/>

**Local**

- Module rationale:
  [`../SOLUTION.md`](../SOLUTION.md) §Ex-01.
- Companion engineer-tier artifact (grafanalib code the worked
  implementation above mirrors):
  [`README.md`](./README.md).
- Downstream consumers of this dashboard's metric contract:
  [`../exercise-02/burn-rate-alerts.yml`](../exercise-02/burn-rate-alerts.yml),
  [`../exercise-03/drift_exporter.py`](../exercise-03/drift_exporter.py),
  [`../exercise-05/RUNBOOKS.md`](../exercise-05/RUNBOOKS.md).
- Registry that supplies the `model` / `version` labels used by
  every panel:
  [`../../mod-006-model-management/exercise-01/SOLUTION.md`](../../mod-006-model-management/exercise-01/SOLUTION.md).
- Learning exercise prompt:
  `lessons/mod-008-observability/exercises/exercise-01-build-model-dashboard.md`
  in the `ai-infra-ml-platform-learning` repo.
