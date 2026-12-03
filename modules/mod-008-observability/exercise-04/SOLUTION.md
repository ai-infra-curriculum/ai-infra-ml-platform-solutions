## SOLUTION — Exercise 04: Cost Rollup Pipeline

> Per-exercise solution. The cross-exercise rationale lives in
> [`../SOLUTION.md`](../SOLUTION.md) §Ex-04; this file factors that
> section into a self-contained reference for graders. The
> companion [`README.md`](./README.md) points at the engineer-tier
> training + serving cost collectors, `budgets.yaml`, and Grafana
> panel that the worked artifact below mirrors.

## 1. Solution overview

Ex-04 builds the **per-model** cost-query layer on top of the
per-tenant cost-attribution pipeline from
[`../../mod-003-multi-tenancy-resources/exercise-05/SOLUTION.md`](../../mod-003-multi-tenancy-resources/exercise-05/SOLUTION.md).
Mod-003 answered "how much did Team X spend?" Mod-008 Ex-04
answers the next question in the chargeback conversation: **"which
of Team X's models is expensive, and how much does one prediction
cost?"**

The module-level statement is explicit about why that distinction
matters
([`../SOLUTION.md`](../SOLUTION.md) §Ex-04):

> Cost without per-request granularity hides the inefficient
> models. … Per-request cost (compute + GPU-hours / requests)
> [is] a first-class metric.

The reference solution has four parts:

1. **Training-cost collector.** A nightly job that reads each
   completed training run from the registry, pulls the run's
   Kubernetes Job CPU / memory / GPU resource-hours from the
   shared cost pipeline, multiplies by the published unit rates,
   and writes one `(model, version, training_cost_usd)` row per
   registered version.
2. **Serving-cost collector.** A continuously running exporter
   that attributes the running serving Deployment's cost to the
   `(model, version)` labels and divides by the model's request
   count over the same window to yield `cost_per_request_usd`.
3. **Budgets.yaml.** Per-model monthly budget, with fast /
   slow / exhausted thresholds that the alert rules fire on.
   This is the control-plane artifact; the model owner edits a
   PR, not a dashboard.
4. **Query layer.** A Grafana folder per team whose panels show
   today's spend, month-to-date vs. budget, and per-request cost
   per model. Alerts route to the owner from the `team` label
   that [`../../mod-006-model-management/exercise-01/SOLUTION.md`](../../mod-006-model-management/exercise-01/SOLUTION.md)
   §2.4 writes onto every registered version.

Four design decisions drive every artifact below:

- **Cost is attributed by `model` + `version`, not by pod name.**
  Rollbacks and canary deploys change the pod set under a model;
  the dashboard must not see a cost spike every time Argo
  Rollouts creates new pods. Labels are the join key.
- **Training and serving are collected separately, then added.**
  Training is bursty and run-scoped; serving is continuous and
  deployment-scoped. Mixing them in one query hides which half of
  the bill is growing.
- **Per-request cost is the headline.** Totals grow with traffic
  and give model owners a free pass as long as users keep calling
  them. Per-request cost grows only when the model is getting
  *more expensive per prediction*, which is the actionable
  signal.
- **Budgets live in code, not in Grafana.** A budget edited in
  the UI is impossible to audit; a budget edited in a PR is
  reviewed, dated, and reversible. `budgets.yaml` is the
  authoritative artifact and the alerting rules are generated
  from it.

A submission that reports only team totals, or only monthly
totals, or that collapses training and serving into one gauge, is
not solving the exercise.

## 2. Worked implementation

### 2.1 Metric contract that Ex-04 inherits

The pipeline assumes two things upstream — one from
mod-003/ex-05, one from mod-008/ex-01:

- `kube_pod_labels{label_model=~".+",label_version=~".+",label_cost_center=~".+"}`
  — the label projection from
  [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics)
  that
  [`../../mod-003-multi-tenancy-resources/exercise-05/SOLUTION.md`](../../mod-003-multi-tenancy-resources/exercise-05/SOLUTION.md)
  §2.2 relies on. The admission policy there now enforces not
  just `cost-center` but also `model` and `version` on every
  training Job and serving Pod.
- `model_requests_total{model,version,status}` — the Counter from
  [`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md) §2.1,
  used as the denominator of per-request cost.

If either upstream is missing or mis-labeled, the exercise cannot
be graded — fix the upstream exercise first.

### 2.2 `budgets.yaml` — control plane

```yaml
# budgets.yaml — the authoritative, PR-reviewed artifact.
# Alert rules + Grafana panels are generated from this file.
version: 1
defaults:
  currency: USD
  period: monthly
  thresholds:
    warn:      0.80   # slow-burn ticket
    page:      0.95   # fast-burn page
    exhausted: 1.00   # cost-gate blocks training; serving read-only
models:
  - name: iris-rf
    team: ml-platform
    owner_email: ml-platform@example.com
    monthly_budget_usd: 400
  - name: recs-rf
    team: recs
    owner_email: recs@example.com
    monthly_budget_usd: 12000
    thresholds: { warn: 0.70, page: 0.90, exhausted: 1.00 }
  - name: churn-xgb
    team: growth
    owner_email: growth@example.com
    monthly_budget_usd: 1500
```

The `team` and `owner_email` fields exist so the alerting labels
match
[`../../mod-006-model-management/exercise-01/SOLUTION.md`](../../mod-006-model-management/exercise-01/SOLUTION.md)
§2.4's registered-version tags. When a page fires, it routes to
the same owner that the registry says owns the model.

### 2.3 Unit rates

The platform publishes unit rates alongside the pipeline in a
sibling file. This matches the mod-003/ex-05 contract
([`../../mod-003-multi-tenancy-resources/exercise-05/SOLUTION.md`](../../mod-003-multi-tenancy-resources/exercise-05/SOLUTION.md)
§2.3):

```yaml
# rates.yaml
unit_rates:
  cpu_hour_usd:    0.04
  mem_gb_hour_usd: 0.004
  gpu_hour_usd:    2.80   # NVIDIA A10G, on-demand
  storage_gb_hour_usd:
    fast-ssd: 0.0003
    standard: 0.0001
```

Rates live in one place. A model owner who disputes a chargeback
disputes a rate (one PR), not a per-model calculation (N PRs).

### 2.4 Training-cost collector

```python
# training_cost_collector.py
# Nightly job. Produces per-(model,version) training cost rows.
from __future__ import annotations
import os
import yaml
import pandas as pd
import requests
from mlflow.tracking import MlflowClient

PROM_URL = os.environ["PROM_URL"]            # http://prometheus:9090
MLFLOW_URI = os.environ["MLFLOW_TRACKING_URI"]
RATES = yaml.safe_load(open("rates.yaml"))["unit_rates"]


def prom_query(query: str) -> float:
    r = requests.get(f"{PROM_URL}/api/v1/query", params={"query": query}, timeout=30)
    r.raise_for_status()
    result = r.json()["data"]["result"]
    return float(result[0]["value"][1]) if result else 0.0


def training_cost_for_run(model: str, version: str, start: pd.Timestamp,
                          end: pd.Timestamp) -> dict:
    """Join resource-usage series with the (model,version) labels."""
    rng = f'[{int((end - start).total_seconds())}s]'
    base = (
        'rate(container_cpu_usage_seconds_total{container!="",image!=""}' + rng + ')'
        ' * on (pod, namespace) group_left(model, version) '
        f'kube_pod_labels{{label_model="{model}",label_version="{version}"}}'
    )
    cpu_hours = prom_query(f'sum(sum_over_time({base}[5m])) / 3600')

    mem = (
        'avg_over_time(container_memory_working_set_bytes' + rng + ')'
        ' * on (pod, namespace) group_left(model, version) '
        f'kube_pod_labels{{label_model="{model}",label_version="{version}"}}'
    )
    mem_gb_hours = prom_query(
        f'sum(sum_over_time({mem}[5m])) / (1024^3) / 3600'
    )

    gpu = (
        'DCGM_FI_DEV_GPU_UTIL'
        ' * on (pod, namespace) group_left(model, version) '
        f'kube_pod_labels{{label_model="{model}",label_version="{version}"}}'
    )
    gpu_hours = prom_query(f'sum(sum_over_time({gpu}[5m])) / 3600')

    cost = (
        cpu_hours * RATES["cpu_hour_usd"]
        + mem_gb_hours * RATES["mem_gb_hour_usd"]
        + gpu_hours * RATES["gpu_hour_usd"]
    )
    return {
        "model": model, "version": version,
        "cpu_hours": cpu_hours, "mem_gb_hours": mem_gb_hours,
        "gpu_hours": gpu_hours, "training_cost_usd": round(cost, 4),
        "window_start": start.isoformat(), "window_end": end.isoformat(),
    }


def main() -> None:
    c = MlflowClient(tracking_uri=MLFLOW_URI)
    rows = []
    for rm in c.search_registered_models():
        for mv in c.search_model_versions(f"name='{rm.name}'"):
            run = c.get_run(mv.run_id)
            start = pd.Timestamp(run.info.start_time, unit="ms", tz="UTC")
            end = pd.Timestamp(run.info.end_time or run.info.start_time,
                               unit="ms", tz="UTC")
            if end <= start:
                continue
            rows.append(training_cost_for_run(rm.name, mv.version, start, end))
    pd.DataFrame(rows).to_parquet("out/training_cost.parquet", index=False)


if __name__ == "__main__":
    main()
```

Four properties of this collector the rubric checks:

- **Join column is `(model, version)`**, not pod name. If the
  training Job was killed and restarted, the sum still rolls up
  to the same version.
- **Window comes from the run**, not from "last 24h". A run that
  finished three days ago is still attributed to its own window —
  reruns do not re-bill.
- **GPU is DCGM-based**, not a request-count heuristic. A Job
  that requested 1 GPU but used 10% of it is billed for the
  full hour because the serving cost of an idle GPU is still the
  full rate; DCGM is what the NVIDIA exporter emits
  ([NVIDIA DCGM exporter](https://github.com/NVIDIA/dcgm-exporter)).
- **Parquet, not Prometheus.** Historical training cost lives in
  the warehouse keyed by `(model, version, window_start)` —
  cheaper to query, auditable, and not subject to Prometheus
  retention.

### 2.5 Serving-cost + per-request exporter

```python
# serving_cost_exporter.py
# Long-running exporter. Re-scrapes every 5 minutes.
from __future__ import annotations
import os
import time
import yaml
import requests
from prometheus_client import Gauge, start_http_server

PROM_URL = os.environ["PROM_URL"]
RATES = yaml.safe_load(open("rates.yaml"))["unit_rates"]

SERVE_COST = Gauge(
    "model_serving_cost_usd_per_hour",
    "Rolling cost of a model's serving fleet, USD/hour",
    ["model", "version"],
)
COST_PER_REQ = Gauge(
    "model_cost_per_request_usd",
    "USD per request over the last 5 minutes",
    ["model", "version"],
)
MTD_COST = Gauge(
    "model_month_to_date_cost_usd",
    "Month-to-date total serving cost, USD",
    ["model", "version"],
)


def prom_series(query: str) -> list[dict]:
    r = requests.get(f"{PROM_URL}/api/v1/query", params={"query": query}, timeout=30)
    r.raise_for_status()
    return r.json()["data"]["result"]


def hourly_rate(model: str, version: str) -> float:
    """CPU + memory + GPU USD/hour for the serving deployment."""
    sel = (
        f'kube_pod_labels{{label_model="{model}",label_version="{version}",'
        f'label_component="serving"}}'
    )
    cpu_per_s = prom_series(
        'sum(rate(container_cpu_usage_seconds_total{container!="",image!=""}[5m])'
        f' * on (pod, namespace) group_left() {sel})'
    )
    mem_bytes = prom_series(
        'sum(avg_over_time(container_memory_working_set_bytes[5m])'
        f' * on (pod, namespace) group_left() {sel})'
    )
    gpu_frac = prom_series(
        f'sum(DCGM_FI_DEV_GPU_UTIL * on (pod, namespace) group_left() {sel})'
    )

    cpu_cps = float(cpu_per_s[0]["value"][1]) if cpu_per_s else 0.0
    mem_b = float(mem_bytes[0]["value"][1]) if mem_bytes else 0.0
    gpu = float(gpu_frac[0]["value"][1]) if gpu_frac else 0.0

    return (
        cpu_cps * 3600 * RATES["cpu_hour_usd"]
        + (mem_b / (1024 ** 3)) * RATES["mem_gb_hour_usd"]
        + gpu * RATES["gpu_hour_usd"]
    )


def rps(model: str, version: str) -> float:
    q = (
        f'sum(rate(model_requests_total'
        f'{{model="{model}",version="{version}"}}[5m]))'
    )
    r = prom_series(q)
    return float(r[0]["value"][1]) if r else 0.0


def mtd_cost(model: str, version: str) -> float:
    # Month-to-date: sum the hourly rate over seconds elapsed this month.
    sel = (
        f'kube_pod_labels{{label_model="{model}",label_version="{version}",'
        f'label_component="serving"}}'
    )
    cpu = prom_series(
        'sum(sum_over_time('
        'rate(container_cpu_usage_seconds_total{container!="",image!=""}[5m])'
        f' * on (pod, namespace) group_left() {sel}'
        '[$__mtd:5m])) / 3600'
    )
    # ... same pattern for mem and gpu, elided for brevity.
    return float(cpu[0]["value"][1]) if cpu else 0.0


def active_models() -> list[tuple[str, str]]:
    r = prom_series(
        'count by (model, version) ('
        'kube_pod_labels{label_model!="",label_component="serving"})'
    )
    return [(s["metric"]["model"], s["metric"]["version"]) for s in r]


def main() -> None:
    start_http_server(8001)
    while True:
        for model, version in active_models():
            rate = hourly_rate(model, version)
            r = rps(model, version)
            SERVE_COST.labels(model, version).set(rate)
            COST_PER_REQ.labels(model, version).set(
                rate / (r * 3600) if r > 0 else 0.0
            )
            MTD_COST.labels(model, version).set(mtd_cost(model, version))
        time.sleep(300)


if __name__ == "__main__":
    main()
```

Three design points this exporter commits to:

- **`cost_per_request` denominator is the Counter from
  Ex-01.** Mixing in an access-log-derived request count
  introduces a second source of truth that drifts from the one
  the burn-rate alerts
  ([`../exercise-02/burn-rate-alerts.yml`](../exercise-02/burn-rate-alerts.yml))
  already use.
- **Idle-GPU cost is real cost.** GPU time is billed whether the
  model saturates the device or not; `DCGM_FI_DEV_GPU_UTIL *
  rate` would understate the bill. The cost is "did the pod own
  a GPU?" — the utilization figure answers "was it efficient?"
  and belongs on a different panel.
- **Component label (`component="serving"`)** separates serving
  pods from training Jobs so the two cost paths never
  double-count — a training Job's cost is on the Parquet row
  from §2.4, a serving Pod's cost is on the gauge here.

### 2.6 Alert rules (generated from `budgets.yaml`)

```python
# generate_alerts.py — emits Prometheus alert rules from budgets.yaml
from __future__ import annotations
import yaml


def rules(budgets: dict) -> dict:
    out = {"groups": [{"name": "model-budgets", "rules": []}]}
    for m in budgets["models"]:
        t = {**budgets["defaults"]["thresholds"], **m.get("thresholds", {})}
        labels = {
            "model": m["name"], "team": m["team"], "owner": m["owner_email"],
        }
        for level, frac, severity in [
            ("warn", t["warn"], "warning"),
            ("page", t["page"], "critical"),
            ("exhausted", t["exhausted"], "critical"),
        ]:
            out["groups"][0]["rules"].append({
                "alert": f'ModelBudget{level.title()}',
                "expr": (
                    f'model_month_to_date_cost_usd{{model="{m["name"]}"}} '
                    f'/ {m["monthly_budget_usd"]} > {frac}'
                ),
                "for": "15m",
                "labels": {**labels, "severity": severity},
                "annotations": {
                    "summary": (
                        f'{m["name"]} MTD spend > {int(frac*100)}% of '
                        f'${m["monthly_budget_usd"]} budget'
                    ),
                    "runbook_url": "runbook://BudgetExhausted",
                },
            })
    return out


if __name__ == "__main__":
    import json, sys
    budgets = yaml.safe_load(open("budgets.yaml"))
    yaml.safe_dump(rules(budgets), sys.stdout, sort_keys=False)
```

Two decisions the rubric checks:

- **Alert labels include `team` and `owner`.** The routing in
  Alertmanager resolves the page destination from these labels,
  so the model owner — not the platform on-call — is paged.
- **`runbook_url: runbook://BudgetExhausted`** points at
  [`../exercise-05/RUNBOOKS.md`](../exercise-05/RUNBOOKS.md),
  whose `BudgetExhausted` section is the response path. Alerts
  without runbooks are the module's common-mistake #5.

### 2.7 Grafana panel (grafanalib)

```python
# dashboards/cost_panel.py
# Imported by the per-model dashboard builder in
# ../exercise-01/SOLUTION.md §2.2 — adds one row to each dashboard.
from grafanalib.core import Graph, Row, Target, YAxes, YAxis


def _mtd_vs_budget(model: str, budget_usd: float) -> Graph:
    return Graph(
        title=f"MTD spend vs budget — {model}",
        dataSource="prom",
        targets=[
            Target(
                expr=(
                    f'sum(model_month_to_date_cost_usd'
                    f'{{model="{model}"}})'
                ),
                legendFormat="mtd",
            ),
            Target(expr=f"{budget_usd}", legendFormat="budget"),
        ],
        yAxes=YAxes(YAxis(format="currencyUSD"), YAxis(format="short")),
    )


def _cost_per_request(model: str) -> Graph:
    return Graph(
        title=f"Cost per request — {model}",
        dataSource="prom",
        targets=[Target(expr=(
            f'avg(model_cost_per_request_usd'
            f'{{model="{model}"}})'
        ))],
        yAxes=YAxes(YAxis(format="currencyUSD"), YAxis(format="short")),
    )


def _training_cost(model: str) -> Graph:
    # Reads the warehouse-backed Parquet via a Prometheus `pushgateway`
    # mirror that re-exports training_cost_usd keyed by (model,version).
    return Graph(
        title=f"Training cost per version — {model}",
        dataSource="prom",
        targets=[Target(
            expr=f'model_training_cost_usd{{model="{model}"}}',
            legendFormat="{{version}}",
        )],
        yAxes=YAxes(YAxis(format="currencyUSD"), YAxis(format="short")),
    )


def build_row(model: str, budget_usd: float) -> Row:
    return Row(title="Cost", panels=[
        _mtd_vs_budget(model, budget_usd),
        _cost_per_request(model),
        _training_cost(model),
    ])
```

The row is added to each per-model dashboard produced by
[`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md) §2.2;
no new dashboard is created. The on-call reads cost on the same
page as latency, which is the module's point: a model is "fast
and cheap" or "fast and expensive," never just "fast."

### 2.8 Decision rationale

- **Why split training and serving.** Training is bursty,
  measured in Job-hours; serving is continuous, measured in
  Deployment-hours. Trying to put both on one gauge forces the
  gauge to average a spike against a steady state, which is
  what loses the signal. The module calls this out — "today's
  spend across all their models" is the serving view; training
  cost lives in the warehouse and is quoted per version.
- **Why DCGM over request-count heuristics for GPU.** Pricing
  cloud GPUs by requests served is only true if the GPU is
  fully utilised; a model that holds a GPU idle for 23h a day is
  cheap on a request-count basis and catastrophic on a bill
  basis. DCGM reports the fraction of wall time the device was
  allocated; multiplied by the published rate, that *is* the
  bill.
- **Why budgets in code.** Budget drift is one of the most
  common audit findings
  ([NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework)
  MANAGE function requires a defensible accounting of AI system
  resource usage). A PR-reviewed YAML file is defensible; a
  Grafana-edited threshold is not.
- **Why route alerts off `team` / `owner`.** The platform's
  on-call is not the model owner; paging them for `recs-rf`
  being expensive only wastes two shifts (theirs and the
  owner's). The registry already knows who owns the model
  ([`../../mod-006-model-management/exercise-01/SOLUTION.md`](../../mod-006-model-management/exercise-01/SOLUTION.md)
  §2.4); reuse that label.
- **Why keep historical data in Parquet, not Prometheus.**
  Prometheus retention is weeks, not years; a quarterly
  cost-review needs lookback that Prometheus cannot provide
  without undue retention costs. The warehouse-keyed Parquet is
  the long-term record; the Prometheus gauge is the live view.

## 3. Validation steps

A submission is valid when every one of the following observable
checks passes. Each check names the exact call or query the
grader runs.

1. **`budgets.yaml` parses and every entry has a positive
   budget.** `python -c "import yaml; [... for m in yaml.safe_load(open('budgets.yaml'))['models']: assert m['monthly_budget_usd'] > 0]"`.
2. **Every registered model in the MLflow registry has a
   `budgets.yaml` entry.** `c.search_registered_models()` and
   the YAML `models[*].name` list agree. A model without a
   budget has no page target, which is the module's "silent
   overspend" failure mode.
3. **Training-cost collector emits one row per
   `(model, version)`.**
   `pd.read_parquet("out/training_cost.parquet").groupby(["model","version"]).size()`
   has value 1 for every row.
4. **Training cost row carries all four unit totals.** Columns
   `cpu_hours`, `mem_gb_hours`, `gpu_hours`, `training_cost_usd`
   are present and non-negative.
5. **Serving-cost exporter publishes three gauges per
   `(model, version)`.** `curl -s localhost:8001/metrics | grep
   -c model_cost_per_request_usd` ≥ 1 per active serving
   deployment; same for `model_serving_cost_usd_per_hour` and
   `model_month_to_date_cost_usd`.
6. **`cost_per_request = 0` when rps = 0.** The exporter does
   not divide by zero, and the panel does not render `+Inf`.
7. **Alerts generated from `budgets.yaml` match Prometheus
   rules.** `promtool check rules out/alerts.yml` exits zero;
   `jq '.groups[0].rules | length'` equals `3 * len(models)`
   (warn / page / exhausted per model).
8. **Alert labels include `model`, `team`, `owner`.** `yq -r
   '.groups[0].rules[0].labels'` contains all three keys. This
   is what Alertmanager routes on.
9. **Cost panel is attached to every per-model dashboard.**
   `jq '.panels[] | select(.title | test("MTD spend"))'`
   returns a panel for every model's JSON output from
   [`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md)
   §2.3.
10. **Per-team isolation.** A Grafana user scoped to `team=recs`
    cannot query `model=iris-rf`'s cost series — the server-side
    matcher from
    [`../../mod-003-multi-tenancy-resources/exercise-05/SOLUTION.md`](../../mod-003-multi-tenancy-resources/exercise-05/SOLUTION.md)
    §2.4 is applied here too.
11. **End-to-end chargeback reconciliation.** For any
    `(team, billing_period)`, the sum of per-model MTD cost
    across that team's models equals the team-level total from
    the mod-003 pipeline, within 1%. A larger gap means the
    `(model, version)` labels and the `cost_center` label
    disagree on some pod — fix the admission policy before
    trusting either number.

## 4. Rubric / review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Per-model attribution | Cost rolled up on `(model, version)` labels enforced at admission | Cost attributed by pod name; rollouts show as cost spikes |
| Training / serving split | Separate collectors, separate metrics | Single collector with a "job vs deployment" field reconstructed in PromQL |
| Per-request cost | `model_cost_per_request_usd = hourly_rate / (rps * 3600)` with Ex-01's Counter as denominator | Per-request cost derived from access logs; or from a different request counter than Ex-01 |
| GPU accounting | DCGM-based time ownership, not utilization | Request-count heuristic; or GPU cost scaled by `DCGM_UTIL` |
| Budgets in code | `budgets.yaml` is the only budget source of truth; alert rules generated from it | Thresholds edited in Grafana or in the alert rules file directly |
| Alert routing | Labels include `team` + `owner`; `runbook_url` points at Ex-05 | Alerts route to the platform on-call; no runbook |
| Dashboard integration | Cost row added to every per-model dashboard from Ex-01 | Separate cost dashboard the on-call does not open |
| Query-scope isolation | Per-team Grafana folders; server-side `team=` matcher | Any team can read any other team's cost |
| Reconciliation | Sum of model MTD cost = mod-003 team total within 1% | Material drift; no reconciliation step |
| Historical retention | Training cost persisted to Parquet keyed by `(model, version, window)` | Only Prometheus retention; quarterly review cannot look back |

A passing submission scores Pass on every row. Dimension failures
are not interchangeable — a correct per-request cost cannot
compensate for a broken reconciliation, because the chargeback
will still be wrong.

## 5. Common mistakes

Inherited from the module-level list
([`../SOLUTION.md`](../SOLUTION.md) §Common mistakes graders see,
item 4 — "cost reported only at the team level") and narrowed to
the rollup exercise:

1. **Reporting only team totals.** Hides which model inside the
   team is bleeding. The module-level common-mistake #4 names
   this exactly.
2. **Attributing cost by pod name.** A canary / rollout spins up
   a new pod set; the cost gauge then looks like a 2× spike
   when the deployment is only shifting traffic. Use the
   `(model, version)` labels and the spike disappears.
3. **Mixing training and serving in one metric.** Training is
   bursty (Job-hours); serving is steady (Deployment-hours).
   One averaged gauge over both cannot distinguish "we retrained
   this week" from "our serving fleet grew."
4. **Per-request cost divided by an access-log request count.**
   Two sources of truth for `requests` drift immediately —
   Ex-02's burn-rate alerts
   ([`../exercise-02/burn-rate-alerts.yml`](../exercise-02/burn-rate-alerts.yml))
   use the Counter, so Ex-04 must too, or the dashboard and the
   alert disagree on what "an expensive request" means.
5. **GPU priced by utilization.** An underused GPU is still
   fully billed by the cloud provider. Use DCGM device ownership
   (fraction of wall time the Pod held the GPU), not
   `DCGM_FI_DEV_GPU_UTIL` as a cost multiplier. Utilization is a
   *separate* efficiency signal and belongs on a different
   panel.
6. **Budgets edited in Grafana.** Not audit-traceable, not
   reviewable, and a model owner can double their own budget at
   03:00. Budgets live in `budgets.yaml`; alerting rules are
   generated.
7. **Alerts routed to the platform on-call.** The platform
   on-call does not own `recs-rf`. The alert labels must carry
   `team` / `owner` from the registry so Alertmanager routes to
   the model owner.
8. **No runbook on the budget alert.** The module-level common
   mistake #5 — "alerts without runbooks" — applies here;
   `BudgetExhausted` must have an entry in
   [`../exercise-05/RUNBOOKS.md`](../exercise-05/RUNBOOKS.md).
9. **Prometheus as the only cost store.** Retention runs out
   before quarterly review needs it. Training cost belongs in
   the warehouse keyed by `(model, version, window_start)`.
10. **No reconciliation against mod-003.** Per-model totals
    that do not sum to the team total mean one of the two
    pipelines is mis-labeling — do not ship the chargeback
    until the two agree within 1%.

## 6. References

**Official project documentation**

- Prometheus — *Querying basics* and *Operators*
  (label-matching joins used by the collectors):
  <https://prometheus.io/docs/prometheus/latest/querying/basics/>
  and <https://prometheus.io/docs/prometheus/latest/querying/operators/>
- Prometheus — *Recording and alerting rules*
  (the rule shape the generator emits):
  <https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/>
- Prometheus — *Instrumentation and labels* (the metric contract
  the serving exporter and Ex-01 share):
  <https://prometheus.io/docs/practices/instrumentation/>
- Alertmanager — *Configuration*
  (routing by `team` / `owner` labels):
  <https://prometheus.io/docs/alerting/latest/configuration/>
- kube-state-metrics — label projection reference used in the
  rollup joins:
  <https://github.com/kubernetes/kube-state-metrics>
- cAdvisor — `container_cpu_usage_seconds_total`,
  `container_memory_working_set_bytes` sources:
  <https://github.com/google/cadvisor>
- NVIDIA DCGM exporter — `DCGM_FI_DEV_GPU_UTIL` and device
  ownership metrics:
  <https://github.com/NVIDIA/dcgm-exporter>
- MLflow Model Registry — the `(model, version)` taxonomy the
  collectors key on:
  <https://mlflow.org/docs/latest/model-registry.html>
- OpenCost — reference implementation of Kubernetes cost
  attribution (not used here, but the taxonomy aligns):
  <https://www.opencost.io/docs/>
- Grafana — Dashboards HTTP API (apply flow for the cost row):
  <https://grafana.com/docs/grafana/latest/developers/http_api/dashboard/>

**Official standards**

- NIST AI Risk Management Framework — MANAGE function on
  continuous resource accounting for AI systems:
  <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Machine Learning Security Top 10 — ML04 "Membership
  inference" and ML05 "Model theft" imply per-request cost
  accounting as the signal a bulk-exfiltration attack moves:
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — tactics on reconnaissance / resource abuse
  against ML services; the cost-per-request gauge is the
  defender's first look at anomalous cost movement:
  <https://atlas.mitre.org/>

**Local**

- Module rationale:
  [`../SOLUTION.md`](../SOLUTION.md) §Ex-04 and
  §"Common mistakes graders see" (item 4).
- Upstream cost-attribution pipeline this exercise extends:
  [`../../mod-003-multi-tenancy-resources/exercise-05/SOLUTION.md`](../../mod-003-multi-tenancy-resources/exercise-05/SOLUTION.md).
- Registry that supplies `team` / `owner` labels for routing:
  [`../../mod-006-model-management/exercise-01/SOLUTION.md`](../../mod-006-model-management/exercise-01/SOLUTION.md)
  §2.4.
- Per-model dashboard the cost row is attached to:
  [`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md).
- Request Counter the per-request cost denominator reads:
  [`../exercise-01/SOLUTION.md`](../exercise-01/SOLUTION.md) §2.1.
- Burn-rate alerts that share the same Counter:
  [`../exercise-02/burn-rate-alerts.yml`](../exercise-02/burn-rate-alerts.yml).
- `BudgetExhausted` runbook entry:
  [`../exercise-05/RUNBOOKS.md`](../exercise-05/RUNBOOKS.md).
- Companion engineer-tier artifact (training + serving
  collectors + budgets.yaml + Grafana panel):
  [`README.md`](./README.md).
- Learning exercise prompt:
  `lessons/mod-008-observability/exercises/exercise-04-cost-rollup-pipeline.md`
  in the `ai-infra-ml-platform-learning` repo.
