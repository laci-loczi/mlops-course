## Exercise 3 — Set the threshold

1. Glucose PSI (pinned reference):

   | N | reference s1 / s2 / s3 | drifted s1 / s2 / s3 |
   | :--- | :--- | :--- |
   | 50 | 0.435 / 0.513 / 0.436 | 1.081 / 0.416 / 0.386 |
   | 100 | 0.149 / 0.367 / 0.174 | 0.470 / 0.296 / 0.363 |
   | 300 | 0.114 / 0.189 / 0.148 | 0.389 / 0.286 / 0.295 |
   | 500 | 0.126 / 0.183 / 0.140 | 0.366 / 0.283 / 0.389 |
   | 800 | 0.119 / 0.233 / 0.151 | 0.361 / 0.323 / 0.336 |

2. `threshold: 0.24`, `min_samples: 500`. At N ≥ 300 the highest known-good value is 0.233
   (N=800 s2) and the lowest drifted one is 0.283 (N=500 s2), so 0.24 sits above the noise and below
   the real shift (default seed: reference 0.161, drifted 0.251). Below 300 the cohorts overlap
   (N=100 s2 reference 0.367 > drifted 0.296; N=50 reference is always > 0.43), and N=500 separates
   them cleanly, so 500 is the minimum.

3. `INSUFFICIENT` means we did not look (too few rows to decide), `NO_DRIFT` means we looked with
   enough rows and the distributions agree.

## Exercise 4 — Check for degradation

1. `roc_auc` (`min_drop: 0.03`). F1 depends on prevalence: on the known-good cohort it falls
   (0.667 → 0.591, a false alarm) because there are fewer positives, and on the drifted cohort it
   rises (0.667 → 0.697, a missed degradation) because there are more. ROC-AUC is
   prevalence-independent: 0.876 → 0.879 (known-good, fine) and 0.876 → 0.805 (drifted, worse).

2.

   | Case | Your numbers | What you would do |
   | :--- | :--- | :--- |
   | drift **and** degradation | drifted cohort: glucose PSI 0.251 > 0.24, ROC-AUC 0.876 → 0.805 (−0.071 > 0.03) | Page: roll back to the previous model version, then investigate and decide about retraining on labelled new data. |
   | drift, **no** degradation | not seen in the lab: glucose PSI > 0.24 but ROC-AUC within 0.03 (known-good cohort shows the model can hold, 0.876 → 0.879) | Ticket only: check in working hours which feature moved and whether upstream changed; no rollback or automatic retrain. |
   | degradation, **no** drift | not seen in the lab: inputs look like the reference (e.g. PSI ≈ 0.16) but ROC-AUC drops > 0.03 | Concept drift or a label/pipeline problem: page/roll back, check labels and the pipeline, then retrain on fresh labels. |
