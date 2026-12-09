# Week 12 Lab — Reference Solution

**Drift & degradation**: prediction logs, reference windows, two-sample statistics, a drift policy
you can argue with, drift alerts that never page, and what to actually do when a signal crosses a
line.

Canonical tutorials followed:

- Evidently quickstart — https://docs.evidentlyai.com/quickstart_ml
- Evidently metrics reference — https://docs.evidentlyai.com/metrics/all_metrics
- `prometheus_client` custom collectors — https://prometheus.github.io/client_python/collector/custom/
- Prometheus alerting rules and rule unit tests —
  https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/ ·
  https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/
- Google SRE Workbook, *Alerting on SLOs* (why every rule here is a ticket) —
  https://sre.google/workbook/alerting-on-slos/

**Required deviations, one line each:**

1. **The verdict is hand-written; only the statistics come from Evidently.** `drift.yaml` and
   `drift_policy.py` decide what a number means, for the reason Week 6's gate is hand-written.
2. **Methods and thresholds are declared explicitly rather than inherited from the preset**, because
   the preset's default silently changes with reference-window size — measured below.
3. **`evidently` is a dependency GROUP, not a runtime dependency**, so the serving image never
   carries it and `tests/test_scope.py` enforces that the serving path cannot reach it.
4. **No Evidently UI and no Evidently Cloud.** The report is a JSON file and an HTML file; the
   dashboard stays Grafana, provisioned from Git.
5. **Drift metrics reach Prometheus through a custom collector reading a file**, not a Pushgateway —
   a Pushgateway is a second architecture for one number, and the file is already the artifact of
   record.

## Changes from starter

The starter ships the same code. Only `drift.yaml` differs:

| Value | Starter | Solution |
| :--- | :--- | :--- |
| glucose `threshold` (Ex. 3) | 0.20 | 0.22 |
| `min_samples` (Ex. 3) | 30 | 500 |
| `degradation.primary_metric` and `min_drop` (Ex. 4) | `f1`, 0.01 | `roc_auc`, 0.03 |

Everything from Weeks 4–11 is carried forward unchanged: the DVC pipeline, both contracts, the
release gate, MLflow linkage, `ruff`, the marker axes, both workflows, the Prefect flow, the API,
`serve.Dockerfile`, the model store, the KServe manifests, `metrics.py`, `slo.yaml` and all six of
Week 11's alerts.

## Prerequisites

**The cluster stays down and the Compose stack stays up** — the same posture as Week 11, so there is
nothing to switch this week.

```bash
kind delete cluster --name mlops        # if you still have Week 10's
cd ../../week-11-observability/solution && make down
```

**No new host tool, no new service, and no new port.** The stack is Week 11's seven plus the profiled
API. That is worth noticing rather than skipping: **the drift monitor is a job, not a server.** Drift
is a computation over a *window* of requests compared against a *reference*, run on its own schedule
after the fact — there is nothing to increment when a request arrives and nothing to listen on.

**One new Python dependency, and this time it is genuinely new.** `evidently==0.7.21`, in a
`[dependency-groups] drift` group rather than in `dependencies`. Measured: **+19 packages, and the
version of nothing already in the lock changed** — no silent backtrack. But read the 19:

```
litestar  litestar-htmx  msgspec  multipart      <- a web framework and its serialisation
plotly                                            <- a browser charting stack
statsmodels  patsy                                <- regression
nltk                                              <- an NLP toolkit
faker  polyfactory                                <- test-data factories, in a runtime tree
dynaconf  deprecation  defusedxml  rich-click  tenacity  ujson  uuid6  watchdog
```

...in order to compute two-sample tests. That is not a criticism of the project — it ships a UI and
an LLM-evaluation half this course does not use — but it is exactly why the group exists.
`serve.Dockerfile` runs `uv sync --locked --no-dev`, which installs no non-default group, so the
process that scores patients installs none of it. `tests/test_scope.py` enforces the other half:
`api.py` must not reach `evidently` even transitively.

## Running the solution

```bash
cp .env.example .env
make up                              # the same seven services as Week 11
make repro && make register && make promote-champion
make image && make api-up            # the service to observe
make predictions-on                  # turn the prediction log ON — read what that means
make api-down api-up                 # so the container re-reads the environment
make traffic-drift                   # 800 requests from the DRIFTED cohort
make drift-report                    # two windows in, a verdict out
```

---

## Exercise 1 — log the requests

`/metrics` cannot say whether the glucose of the patients being scored has moved: it never kept the
inputs. The prediction log keeps them. Every response carries an `x-request-id` header, and the
same id is in both logs:

```text
$ make request
HTTP/1.1 200 OK
x-request-id: 7a13ffdd-ba5b-4d29-a3aa-476edba4de23
{"prediction":1,"probability":0.7293,...}

$ make request ZERO=glucose
HTTP/1.1 422 Unprocessable Entity
x-request-id: aeaa6be3-7173-4ec1-9e2b-444d3cb66e20
{"detail":{"message":"payload failed the model-input contract",...}}
```

| | request log (`make api-logs`) | prediction log (`make predictions-head`) |
| :--- | :--- | :--- |
| the `200` request | id, route, status 200, duration | id, the eight inputs, prediction, probability, `logged_at` |
| the `422` request | id, route, status 422, duration | not there |

A batch of 100 requests with 10% invalid payloads (measured with the API on the host): the request
log had 93 `200` lines (91 from the batch, the single valid request and one `/health` call) and 10
`422` lines. The prediction log had 92 rows: one per scored `/predict` request.

So the population a drift monitor sees is the population that passed validation, not the one that
arrived. About half of each batch has a sentinel zero and is rejected: batch_01 461 → 235 rows,
batch_02 307 → 157, the training split 576 → 288.

The log holds eight clinical measurements per person. It is off by default
(`PREDICTION_LOG_PATH`), bounded (`PREDICTION_LOG_MAX_ROWS`) and kept out of Git. How long it may
be kept is a Week 13 decision.

---

## Exercise 2 — choose the reference

The same drift check, four references (glucose is gated at 0.22, the other features report at 0.2):

| reference | traffic | what it shows | |
| :--- | :--- | :--- | :--- |
| pinned (`train.csv`, filtered) | known-good, 800 rows | glucose 0.161, `skin_thickness` 0.069 | NO_DRIFT, correct |
| `unfiltered` | known-good, 800 rows | `skin_thickness` **1.517** | false alarm |
| `small` (50 rows), seeds 1, 2, 3 | known-good, 800 rows | glucose **0.476, 0.580, 0.659** | false alarm, a different number each run |
| pinned | drifted, 800 rows | glucose 0.251 | DRIFT, correct |
| `log` (the prediction log) | drifted, 800 rows | glucose **0.026** | missed change |

- **Unfiltered.** The live window has no sentinel zeros, because the API rejects them. A reference
  that still has them differs from the live data before the world changes anything. The largest
  "drift" is on a feature that did not move.
- **Too small.** Fifty rows are not a distribution. The reference itself is noise, so known-good
  traffic looks drifted.
- **Moving.** A reference built from recent production data has already drifted, so it agrees with
  the live data and the check stays green on the day the world changes.

The good reference is the training split, pinned to the dataset version the champion was trained
on, and filtered by the same rule as the live window (`contract_admissible`, used on both sides).
`tests/test_drift_policy.py` checks that the md5 in `drift.yaml` still matches
`data/measurements.csv.dvc`.

---

## Exercise 3 — set the threshold

### A p-value depends on the number of rows

`make drift-sample-size`, the same drifted data at four window sizes:

```text
   n_current   glucose K-S p      verdict at 0.05    glucose psi     verdict at 0.15
   100         6.550e-05         DRIFT              0.5328          DRIFT
   200         1.115e-05         DRIFT              0.3636          DRIFT
   400         1.229e-06         DRIFT              0.2558          DRIFT
   800         2.362e-07         DRIFT              0.2506          DRIFT
```

The p-value keeps falling because there is more evidence for the same change. PSI settles at the
size of the change. A rule on a p-value alerts on traffic volume.

### Too few rows

`make drift-report COHORT=reference N=50` with seeds 1, 2 and 3 gives a glucose PSI of 0.435, 0.513
and 0.436 on known-good traffic: three false alarms at the starter's threshold of 0.20. A small
window is noise. Below `min_samples` the verdict is `INSUFFICIENT`, which means "we could not
check", not "no drift":

```text
$ make drift-insufficient
  VERDICT   : INSUFFICIENT   (severity: none)
      · only 300 rows in the current window; drift.yaml requires at least 500.
        This is NOT a clean bill of health — we did not measure.
```

### The calibration

Glucose PSI, 12 seeds per cell:

| n_current | known-good min / median / max | drifted min / median / max | separated? |
| ---: | :--- | :--- | :--- |
| 200 | 0.0591 / 0.1589 / 0.3220 | 0.2583 / 0.3163 / 0.4629 | no, the ranges overlap |
| 270 | 0.0872 / 0.1721 / 0.2813 | 0.2407 / 0.3460 / 0.3820 | no, the ranges overlap |
| 500 | 0.0854 / 0.1482 / 0.1897 | 0.2380 / 0.3346 / 0.3886 | yes, gap 0.048 |
| 1000 | 0.0931 / 0.1335 / 0.2026 | 0.2693 / 0.3468 / 0.4116 | yes, gap 0.067 |
| 2000 | 0.0911 / 0.1177 / 0.1428 | 0.2816 / 0.3156 / 0.3399 | yes, gap 0.139 |

At 200 and 270 rows no threshold separates the two cohorts. From 500 rows they separate, so
`min_samples: 500`. At 720 rows, known-good glucose reaches at most 0.2042 and drifted starts at
0.2403, so `threshold: 0.22` sits in the gap. Only glucose is gated: on the other features the two
cohorts overlap, and on `diabetes_pedigree`, `age` and `skin_thickness` the drifted cohort scores
lower than known-good traffic.

---

## Exercise 4 — check for degradation

`make drift-impact` scores the model on both labelled windows:

```text
  window                         n     pos     acc    prec     rec      f1     auc   pred+
  reference window (training)   288  0.3056  0.8090  0.7143  0.6250  0.6667  0.8761  0.2674
  reference cohort             235  0.2681  0.8170  0.7381  0.4921  0.5905  0.8789  0.1787
  drifted cohort               157  0.4268  0.7452  0.7077  0.6866  0.6970  0.8050  0.4140
```

F1 falls by 0.076 on the known-good cohort and rises by 0.030 on the drifted one: it gets both
backwards. F1 depends on the share of positives (30.6% in the reference, 26.8% and 42.7% in the
cohorts). ROC-AUC does not, and gets both right: +0.003 and −0.071. Hence
`degradation.primary_metric: roc_auc` with `min_drop: 0.03`. Week 6's gate can use F1 because it
compares two models on one dataset, where the share of positives is the same.

`make drift-report COHORT=drifted N=800 IMPACT=1` then gives `DRIFT_WITH_DEGRADATION` (a page).

`make drift-vs-contract` shows Week 5's contract passing on the drifted batch (307 rows, 0 failures)
while glucose drifts: a contract catches the impossible, drift is the merely different.

| case | what to do |
| :--- | :--- |
| drift **and** degradation | roll back first (needs no labels), then decide about retraining |
| drift, **no** degradation | the common case: a ticket, no retraining |
| degradation, **no** drift | concept drift: only the labels show it |

---

## Already wired: drift on the dashboard, and the alert that watches the watcher

Drift is computed periodically and published, so it cannot come from middleware. It arrives through a
**custom collector** that reads `reports/drift.json` **at scrape time** — a job wrote a file, a
read-only mount carried it in, and nothing was pushed anywhere.

```text
$ make drift-metrics
model_drift_report_timestamp_seconds 1.7710e+09
model_drift_score{feature="glucose",method="psi"} 0.2358
model_drift_threshold{feature="glucose",method="psi"} 0.22
model_drift_feature_gated{feature="glucose"} 1.0
model_drift_features_drifted 2.0
model_drift_features_drifted_gated 1.0
model_drift_features_total 8.0
model_drift_verdict{verdict="DRIFT"} 1.0
model_drift_verdict{verdict="NO_DRIFT"} 0.0
model_reference_positive_rate 0.2674
```

**Two rules a custom collector must obey**, and both were learned the hard way:

1. **`collect()` must not raise.** `generate_latest()` walks every registered collector; one
   exception and the whole `/metrics` response fails, taking the request counters, the latency
   histogram and the SLO's inputs with it — including the metrics that would have told you why.
   *Observability must not be able to break the thing it is observing.*
   `tests/test_drift_metrics.py` parameterises nine malformed reports and asserts every one degrades
   to fewer series.
2. **It must still publish a timestamp when there is no report.** The obvious implementation yields
   nothing, and then `time() - model_drift_report_timestamp_seconds` selects no series, the
   comparison is false, and `DriftReportStale` **can never fire on a monitor that has never run** —
   which is exactly the case you most want to hear about. A missing report publishes `0`; `time() - 0`
   is about fifty-six years, so it fires on the first evaluation.

### The sharpest alert in the course so far

> **A drift monitor that stopped running reports no drift, forever, and looks exactly like good
> news.**

Every other signal this course has built fails *loudly*. A bad threshold fires too often. A broken
query returns no series and a panel goes empty. A failing gate exits non-zero. A dead service makes
`up` go to 0. This one fails **silently and reassuringly**, and the only defence is to stop measuring
the number and measure the **clock**.

Four rules, **all `ticket`, not one of them pages**:

| alert | expression | `for:` |
| :--- | :--- | :--- |
| `DriftReportStale` | `time() - model_drift_report_timestamp_seconds > 93600` | 10m |
| `DriftWindowStale` | `model_drift_window_age_seconds > 93600` | 10m |
| `FeatureDriftDetected` | `model_drift_features_drifted_gated > 0` | 1h |
| `PredictionMixShift` | the positive-prediction share vs `model_reference_positive_rate`, `> 0.10` | 6h |

**Two clocks, because two things can quietly stop.** `DriftReportStale` is for a job that died.
`DriftWindowStale` is for a job running perfectly on a window that no longer describes anything — the
report is fresh, the statistics are correct, the verdict is NO_DRIFT, and nobody has sent a request
in three days. Week 11's `ServiceDown` does not cover that: the service is up and answering scrapes,
it simply has not been asked to score anybody.

**`PredictionMixShift` is the proxy**, and it is deliberately the weak one. Built entirely from Week
11's `model_prediction_score` histogram: no prediction log, no Evidently, no labels. Any system that
has ever instrumented a classifier can compute it today.

```text
reference window     0.2674   predicted-positive rate
drifted cohort       0.4140   +0.147  <- the proxy WORKS
known-good cohort    0.1787   -0.089  <- and this is what it is confounded by
```

Clean traffic moved it by nearly nine points with no drift at all, because its prevalence differs
from the training mixture. A leading indicator, not a verdict — hence the wide threshold and the 6h
`for:`.

`le="0.5"` is an exact **string** match against a bucket boundary, exactly as Week 11's latency SLI
matches `le="0.25"`. If 0.5 were not in `metrics.SCORE_BUCKETS` the expression would select nothing
and the alert could never fire; `tests/test_drift_metrics.py` checks it from both ends.

### Testing them

```bash
make drift-alerts-test        # promtool: check rules + 17 test cases over all 10 alerts
make drift-alerts-test-fail   # plant `for: 6h` on FeatureDriftDetected; the suite MUST go red
make drift-stale              # age the report by 27h and watch it fire, for real
```

```text
$ make drift-alerts-test
Checking /etc/prometheus/rules/drift.yml
  SUCCESS: 4 rules found
Unit Testing:  /etc/prometheus/tests/alerts_test.yml
  SUCCESS
```

`make drift-stale` moves `computed_at` back 27 hours and changes nothing else — same verdict, same
numbers, same green panels:

```text
=== 3. watch it change state (polling every 15s for 12 minutes) ===
    +   0s  DriftReportStale: pending
    +  15s  DriftReportStale: pending
    ...
    + 615s  DriftReportStale: firing
```

**Ten minutes and change, for a daily job — and every other panel on the dashboard stayed green the
whole time.** That is the demonstration.

The promtool assertion worth copying is the one about the synthetic clock. `time()` inside a promtool
test returns the *test* clock, which starts at the Unix epoch, so "a report 26 hours stale at t=0" is
expressed as a timestamp of `-93600`. It looks wrong and it is the only way to say it.

---

## Already wired: the reaction protocol

Detecting drift is the easy half.

```text
$ make drift-protocol

  signal                      labels?   action                          why
  --------------------------------------------------------------------------------------------
  input drift, one feature    not needed TICKET: investigate in hours    no action exists at 03:00
  input drift, every feature  not needed TICKET, but suspect the PIPELINE the world rarely moves all at once
  proxy: prediction mix moved not needed TICKET: check traffic mix first  confounded by who is calling you
  contract violations rising  not needed TICKET: a caller changed         Week 5's gate, in production
  drift + measured degradation REQUIRED  PAGE, then ROLL BACK (Week 10)   rollback needs no labels
  degradation, inputs unmoved  REQUIRED  concept drift. Retrain or retire nothing here can see it
  drift report went stale     not needed TICKET: fix the MONITOR          silence looks like good news
```

**No drift verdict pages**, and `drift_policy.load_policy` refuses a policy that says otherwise — the
one rule in this week enforced in code rather than left to taste. Apply Week 11's 03:00 test: the
service is up, the SLO is met, every request returns a 200, and the population has changed. There is
nothing to do until morning. An alert that wakes somebody with nothing for them to do is Week 11's
Sentinel Event Alert 50 — *85% to 99% of alarm signals do not require clinical intervention* —
reinvented by an ML team.

### The four things you can do, in the order they cost

1. **Nothing, on purpose, with the reason written down.** A recorded decision not to act is an
   engineering output. An unrecorded one is an oversight, and they are indistinguishable six months
   later.
2. **Roll back** to the previous model version. Week 10 built this, and it is the only real action
   available with **no labels at all**.
3. **Collect labels** on a sample — a periodic labelled study. The only thing that actually measures
   concept drift, and it is a budget line and a rota, not a metric.
4. **Retrain**, which requires labels for the drifted window.

### Four drifts, and only one is detectable here

| kind | what changes | detectable without labels? |
| :--- | :--- | :--- |
| covariate / data drift | `P(X)` | **yes** — this is what `drift.py` does |
| label shift | `P(y)` | proxy only |
| **concept drift** | `P(y\|X)` | **no. never.** |
| schema drift / skew | columns, types, units | yes — Week 5 already catches it |

**The kind of drift that actually breaks a model is the kind you cannot see.** And for *this* model
it is worse than hard: the label is a diabetes diagnosis arriving years after the measurement, so
concept drift for the diabetes classifier is not merely delayed, it is **structurally unmeasurable in
production**. Naming that hole beats shipping an alert that pretends to watch it.

### The retraining trigger, with its safety catch on

```bash
make retrain-trigger
```

Three things it demonstrates, and the third is the one that matters:

1. A `DRIFT` verdict can trigger the Week 8 flow. The wiring is trivial.
2. **Week 6's gate still decides.** `register`, `promote` and `make image` all still refuse a non-GO.
   An automatic retrain that shipped without the gate would be the **fifth** door into production —
   after register, promote, `docker build` and the model store — and the widest, because nobody typed
   a command.
3. **Retraining needs labels for the drifted window**, which is the assumption the phrase "automated
   retraining" hides. This target works because the drifted window is a historical batch with
   `outcome` attached. For a real deployment of this model the loop is not available at all.

**And a retraining loop can chase its own tail:** drift → retrain → deploy → log new predictions →
compare against the same stale reference → drift → retrain. Two things stop it, and both are in this
lab: the reference window is pinned by md5, and there is a human gate in the middle.

---

## The traceability chain, link eleven

Week 11 ended at *"the dashboard can name the model behind the graph"*. Week 12 adds: **the drift
report names the data the model was trained on** — and it is the first link that points *forward*,
from the model to what happened after it shipped.

```bash
make drift-report && python3 -c "
import json; r=json.load(open('reports/drift.json'))
print(r['reference']['dataset_md5'], r['model'], r['verdict'])"
make trace     # ...and that md5 resolves back to a run, a validation verdict and a gate decision
```

## What is NOT here

Deliberately out of scope, each with its home:

- **Governance, Model Cards, incident management, postmortems, kill-switches** — Week 13. The drift
  report and the prediction log are *evidence*, and the log's retention policy is a governance
  decision, which is exactly why it is off by default.
- **Alertmanager** — still Week 13. Prometheus evaluates the rules and shows pending/firing itself.
- **Evidently UI / Evidently Cloud** — the report is a file; the dashboard is Grafana, in Git.
- **`alibi-detect`, `river`, online learning** — choosing the statistic, threshold and window *is*
  the lesson, and a library that makes those three choices behind one `predict()` hides it.
  `tests/test_scope.py` keeps them forbidden permanently.
- **MMD, adversarial-validation drift detectors, a model that detects drift.**
- **A label-collection pipeline**, a feature store, shadow deployments, A/B tests.
- **Embedding or prompt drift** — Week 14's outlook, and a different problem.
- **Any new modelling.** `metrics/metrics.json` is byte-identical to Weeks 5–11 and the gate is still
  **GO — 13 passed, 0 failed, 4 skipped**.

## Tests

**478 collected, 470 passed, 8 skipped** (the skips need the live stack). Layers: unit **272**,
data **107**, eval **91**, integration **8**; **unmarked: 0**.

New this week, all offline, all running rather than skipping in the autograder:

| File | What it defends |
| :--- | :--- |
| `tests/test_drift.py` | real Evidently calls against the committed batches: the argument order (pinned with Wasserstein as a canary, because psi is symmetric and cannot be one); psi's invariance to n against a p-value's drift; the drifted cohort detected and the known-good one not; a missing feature as an error; the unfiltered-reference artifact being *larger* than the real signal; F1 and ROC-AUC disagreeing in **both** directions |
| `tests/test_drift_policy.py` | the reference md5 against `data/measurements.csv.dvc`; thirteen malformed policies each failing with an actionable sentence; `INSUFFICIENT` ≠ `NO_DRIFT`; report-only features never producing a verdict; **drift alone never paging**; the admissibility filter not touching `pregnancies` and not moving the drift axis; the rules' thresholds recomputed from `drift.yaml` |
| `tests/test_prediction_log.py` | off by default; flat features that round-trip into the reference's frame; a truncated last line skipped and counted; the bound; the rolling window; the `request_id` join; a 422 **not** in the log; the response body byte-identical with the log on and off |
| `tests/test_drift_metrics.py` | nine malformed reports that must not take `/metrics` down; the zero timestamp when there is no report; a null statistic as *no series* rather than a zero; every verdict published so a change of verdict is a change of value; `le="0.5"` existing and rendering exactly |

`tests/test_scope.py` gains a **third kind of rule**, and it is a different question from the other
two. `evidently` graduates out of `FUTURE_WEEK_MODULES` — which is now empty, deliberately, because
Weeks 13–14 introduce no new Python tooling — and a new **directional, transitive** guard asserts
that `api.py`, `inference.py`, `metrics.py`, `drift_metrics.py` and `drift_policy.py` cannot reach
`evidently` through any first-party import. Not "which week does this tool belong to" but **"which
process is allowed to reach it"**, because the serving image does not install it. A function-level
import would not have saved us — an `ast` guard sees an import wherever it is written — which is
precisely why `drift_policy.py` exists as a separate module.

## Make targets

| Target | What it does |
| :--- | :--- |
| `make predictions-on` / `predictions-off` | the prediction log, and being able to switch it off |
| `make request` | one request to the API (`ZERO=glucose` for a 422), with its `x-request-id` |
| `make api-logs` | the last lines of the request log (`N=`) |
| `make predictions-head` | the last rows of the prediction log, and the row count |
| `make traffic-drift` | 800 requests from a real drifted cohort (`COHORT=reference` for the other) |
| `make drift-report` | two windows in, a verdict out. `COHORT=`, `N=`, `SEED=`, `REFERENCE=pinned\|unfiltered\|small\|log`, `IMPACT=1` |
| `make drift-insufficient` | the same verdict with too few rows, on purpose |
| `make drift-open` | Evidently's HTML report |
| `make drift-policy` | the policy, parsed, with every threshold and its direction |
| `make drift-sample-size` | a p-value vs an effect size, measured |
| `make drift-impact` | the model on labelled windows — and F1 getting it backwards |
| `make drift-vs-contract` | Week 5's contract passing on drifted data |
| `make drift-metrics` | the verdict as Prometheus sees it |
| `make drift-alerts-test` / `drift-alerts-test-fail` | promtool, and the negative test |
| `make drift-stale` | age the report and watch the watcher's alarm fire |
| `make drift-protocol` | the reaction protocol |
| `make retrain-trigger` | the loop, end to end, with the gate still holding the door |
| `make test-drift` | just this week's tests. No Docker, no services, no network. |

## Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `no prediction log at …` | it is off by default | `make predictions-on`, then restart the service |
| Verdict is always `INSUFFICIENT` | fewer than 500 rows in the window | `make traffic-drift` (800 requests → ~720 scored) |
| Every feature "drifts", `skin_thickness` worst | the reference was not filtered like the current window | use `load_reference`, not a bare `read_csv` |
| The drift panels are empty | no report yet, or the mount is missing | `make drift-report`; check `DRIFT_REPORT_PATH` |
| `/metrics` returns 500 | a `collect()` that raises | it must degrade to fewer series — see `_number` |
| `DriftReportStale` never fires though there is no report | the collector yields no timestamp | publish `0`; absence needs a value |
| `PredictionMixShift` never fires | `le="0.5"` is not a bucket boundary | it must be in `metrics.SCORE_BUCKETS` |
| Permission denied writing `predictions/` | Docker created the bind mount as root | `predictions/.gitkeep` is committed for this reason |
| `ImportError: evidently is not installed` inside the container | that is the design working | the group is not installed by `uv sync --no-dev` |
| Drift numbers change when you re-run | psi on a sampled window is noisy | pass `--seed`, and read the 12-seed table above |

## Where to look, in order

1. `reports/drift.json` — what was the verdict, and *when* was it computed?
2. `make drift-policy` — what does the policy actually say, including the direction of each test?
3. `predictions/predictions.jsonl` — are there rows at all, and how old is the newest one?
4. `http://127.0.0.1:5560/graph` — type `model_drift_report_timestamp_seconds`. Is it 0?
5. `http://127.0.0.1:5560/alerts` — inactive, pending, or firing?
6. `http://127.0.0.1:5561` — only now is it Grafana's fault.

---

## Verification — measured live

evidently **0.7.21**, Prometheus **v3.13.2**, Grafana **13.1.3**, Docker Engine **29.6.2**, 10-CPU
MacBook, Docker limited to 8 GiB.

| | |
| :--- | :--- |
| `uv lock` after declaring evidently | **+19 packages**, **0 version changes** to existing ones |
| Serving image | unchanged — the `drift` group is not installed by `uv sync --no-dev` |
| Contract-admissible rows | train 288/576 (50.0%) · batch_01 235/461 (51.0%) · batch_02 157/307 (51.1%) |
| Glucose mean, admissible | reference cohort **113.26** · drifted cohort **136.66** |
| `make drift-report` wall clock | ~3 s for both artifacts (JSON + HTML) |
| `reports/drift.json` / `drift.html` | **3.4 KB** / **4.2 MB** (Evidently inlines its JS bundle) |
| Prediction log | ~330 bytes per row; 720 rows ≈ 235 KB |
| Verdict, drifted cohort n=720 | **DRIFT** — glucose psi 0.2358 > 0.22 |
| Verdict, known-good cohort n=720 | **NO_DRIFT** — glucose psi 0.1199 |
| Verdict, drifted cohort n=300 | **INSUFFICIENT** — below `min_samples` 500 |
| Evidently's dataset-level vote on the same drifted window | 3/8, share **0.375** → "no dataset drift" |
| `promtool check rules drift.yml` | SUCCESS, 4 rules |
| `promtool test rules` | SUCCESS — **17 cases over all 10 alerts** |
| `make drift-alerts-test-fail` | promtool exit **1**, drift.yml restored — the suite *can* go red |
| `DriftReportStale` after `make drift-stale` | inactive → **pending at +0s** → **firing at +615s** (`for: 10m`, 15s evaluation) |
| Alerts now | **10 total, 4 page** — the page count is unchanged from Week 11 |
| Dashboard | **15 panels**, five of them drift |
| Pipeline | `metrics/metrics.json` **byte-identical to Weeks 5–11**; gate **GO — 13 passed, 0 failed, 4 skipped** |
| Tests | 478 collected, **470 passed, 8 skipped**, 0 unmarked, ~20 s |
| `make ci` | passes from clean, still with no Docker and no services |

### What could not be measured

- **Concept drift on this model.** Not a limitation of the lab — the label is a diagnosis that
  arrives years after the measurement, so there is nothing to measure against. The
  `DRIFT_WITH_DEGRADATION` path is exercised with historical labelled batches, which is honest only
  because the README says so.
- **A real production reference window.** Ours is a 288-row training split, which is small enough
  that psi is visibly noisy — hence the 12-seed tables. A production reference of tens of thousands
  of rows would separate the cohorts far more cleanly, and would also have crossed Evidently's
  1000-row method switch (the preset uses K-S up to 1000 reference rows and Wasserstein above).
- **Long-horizon behaviour.** Every drift number here comes from one window. Whether a threshold
  calibrated today still holds in three months is the question `for:` clauses and quarterly
  recalibration exist for, and one lab session cannot answer it.
