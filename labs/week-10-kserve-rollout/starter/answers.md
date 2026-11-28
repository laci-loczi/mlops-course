## Exercise 2 — The rollout plan

1. **Promote:** "the canary's HTTP 5xx rate stays under 1% and its p95 under 200 ms." It watches
   the error rate and latency of the canary revision. It can decide within hours, but the plan
   asks for 7 days. **Rollback:** "the canary's share of positive predictions differs from v1's
   by more than 10 points over a day." It watches the distribution of predictions and can decide
   after about a day. Neither can use the true diagnosis, because it arrives weeks or months
   later, after lab tests and follow-up, and only for some patients. The canary is over long
   before then.
2. 300 × 10% = **30 patients a day**. That is not enough to show v2 is better: the two models'
   test F1 scores differ by about 1 point (0.645 vs 0.634), which would take thousands of labelled
   cases to detect, and there are no labels yet anyway. It can show that v2 works in production:
   no errors, acceptable latency, valid answers, and a prediction mix similar to v1's.
3. I chose **0.3**. The spreads were 0.919 (v1), 0.710 (v2) and 0.198 (v3), so any value above
   0.198 also catches v3, and 0.3 does. A value close to v2's 0.71 would fail good models because
   of ordinary retraining noise, and block a valid release.

## Exercise 3 — Canary

4. Each request is routed independently at random, so the count is a binomial sample. At n = 200
   the standard error is √(0.1 · 0.9 / 200) ≈ 2.1 points, and my 12.5% is about 1.2 standard
   errors from 10%. For a 1-point difference to mean something (about 2 standard errors), you need
   n ≈ 4 · 0.09 / 0.01² ≈ **3,600 requests**.

## Exercise 4 — Stopping a bad canary

5. **Failed:** `identity.gate` (NO-GO), `behaviour.positive_is_positive` (the ill patient got 0,
   p = 0.475) and `behaviour.not_a_constant` (spread 0.198 < 0.3). **Passed:** `identity.health`,
   `identity.version`, `contract.illegal_rejected`, `behaviour.negative_is_negative`,
   `protocol.v1_agrees`, and Kubernetes' readiness probe. If I could keep only one, I would keep
   `identity.gate`. It stands for the full evaluation (192 test patients, minimums, regression,
   slices and fairness), while the behaviour check looks at only two patients.

## Exercise 5 — Rollback

6. The rollback changed only the traffic split: v3 went from 10% back to 0% and v1 to 100%, in
   about 6 seconds. It did not touch the registry alias, `metrics/baseline.json` or the DVC files;
   none of them changed during the canary. v3 is still in `model-store/`, and its revision is
   still running at 0% with the tag `latest`. The answers v3 gave while it had traffic stay given:
   those callers got wrong predictions, and they have to be found in the logs and contacted.
7. Rollback steps:
   1. Set the canary to 0%: `make rollback` (or re-apply `k8s/inferenceservice.yaml`).
   2. Check that `make isvc-status` shows 100% on the old revision and `make isvc-health` reports
      the old store version.
   3. Find the requests the canary answered (from the logs, by revision) and tell their owners.
   4. Remove the bad version: delete its revision and `model-store/<version>`, and record why.
   5. Write up what happened, and add the check that would have caught it to the smoke test.

   I tested steps 1 and 2. I have not tested steps 3–5, or re-applying the base manifest
   (`make rollback-reapply`).
