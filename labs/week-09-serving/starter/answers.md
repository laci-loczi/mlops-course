**Pod `/health` (Exercise 5):**

```json
{"status":"ok","model_version":"3","run_id":"3eb9ea6cda0549e185152e8a6f795fa2","gate_verdict":"GO","schema_version":"1.0.0","model_source":"registry champion"}
```

## Exercise 1 — The MLflow model server

| Request | Status | Answer |
| --- | --- | --- |
| base patient | 200 | `{"predictions": [1]}` |
| `glucose` 0 | 200 | `{"predictions": [0]}` |
| `glucose` −50 | 200 | `{"predictions": [0]}` |
| `age` 250, `bmi` 336 | 200 | `{"predictions": [1]}` |
| extra `cholesterol` | 400 | `ValueError: ... Feature names unseen at fit time: - cholesterol` |
| no `bmi` | 400 | `ValueError: ... Feature names seen at fit time, yet now missing: - bmi` |
| columns in another order | 400 | `ValueError: ... Feature names must be in the same order as they were in fit.` |

1. **Scored:** the base patient, glucose 0, glucose −50, and age 250 with bmi 336.
   **Refused:** the extra column, the missing column and the reordered columns. In all three,
   scikit-learn detected the problem, not MLflow: the pipeline's first step, `SimpleImputer`,
   compares the column names with the ones it saw at fit time
   (`sklearn/utils/validation.py`, `_check_feature_names`). MLflow only wraps the error in a 400,
   because the model was logged without a signature.
2. - glucose 0: `glucose` `gt=0` (a 0 means "not measured" and must be sent as null).
   - glucose −50: the same `gt=0` rule.
   - age 250: `age` `le=MAX_AGE` (120). bmi 336: `bmi` `le=MAX_BMI` (100).
3. A health endpoint that reports readiness and which model version is running. Errors that name
   the broken rule (a 422), instead of a 400 with a stack trace.

## Exercise 3 — Batch versus online

1. Batch runs one vectorised `predict_proba` call on all rows. Each online request also goes
   through JSON encoding, the `TestClient`/ASGI transport, FastAPI routing and Pydantic validation,
   the pandera contract check, building a one-row DataFrame, the model's per-call overhead, and
   encoding and decoding the response. The model is a small part of it: about 0.4 ms of a 9.6 ms
   request.
2. Batch: a nightly run that scores every patient in a register to make a follow-up list. Online:
   a clinician needs the risk score during a consultation. The difference is whether all the
   inputs are available in advance, and how soon someone needs the answer.
3. Latency is skewed, with a long tail of slow requests. The mean mixes the two and is pulled by
   outliers. p50 shows the typical request, and p95 shows the tail that users notice and that
   latency targets are written against.

## Exercise 4 — A container image with the model in it

1. With this image, the new pod still starts: the model is inside the image, so it loads
   `model.pkl`, passes readiness and serves the same model as the other pods. An image that
   downloads the model at startup cannot get it. The pod crashes or stays unready (503), receives
   no traffic, and the service runs with fewer pods until the registry is back. If the alias moved
   in the meantime, the new pod could also load a different model than the others.
