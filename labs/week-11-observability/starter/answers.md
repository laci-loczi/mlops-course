## Exercise 1 — Instrument the service

1. No. `age` is unbounded: about 100 possible values (the contract allows 0–120, and floats make it
   worse), times 2 outcomes, turns today's 2 series into about 200. Each extra label or replica
   multiplies that again, and `make cardinality` showed the same effect: 2 series vs 51. The age
   belongs in the JSON request log or a prediction log that is analysed offline. If the dashboard
   really needs it, use a bounded label such as an age band (4 values, so 8 series).

## Exercise 2 — Scrape and query

2. No. A mean of three p95s is not the p95 of the traffic: percentiles cannot be averaged, and a
   replica with little traffic would count as much as a busy one. Instead, sum the bucket rates
   across the replicas first, then take the quantile:

   ```promql
   histogram_quantile(0.95,
     sum by (le) (rate(http_request_duration_seconds_bucket{job="diabetes-api"}[5m])))
   ```

   `sum by (le)` adds the bucket counts of all replicas, so the quantile is computed over every
   request together, as if one service had answered them all.

## Exercise 4 — SLO and alerts

3. No, not for this service as it runs now. At 99.9% the error budget is **43m 12s** per 30 days,
   compared with 7h 12m at 99%. The service is a single container with no replica. In my
   `make alert-fire` run, `ServiceDown` only fired 90 s after the API stopped, so a single bad
   deploy or crash that takes half an hour to fix would spend the whole month's budget. I would
   accept 99.9% only with replicas, a tested rollback and 24/7 on-call, and only if the callers
   really need it.
