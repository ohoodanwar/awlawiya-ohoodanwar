# Awlawiya | Ticket Priority Scoring Service

A small FastAPI service that receives synthetic support-ticket data and returns a suggested priority (`normal` or `high`) using a ready-made training model. It does not train a model, does not connect to a real ticketing system, and uses synthetic data only. The score is not a guarantee of real-world accuracy.

## API contract

| Field | Type and limits |
|---|---|
| `hours_open` | number, 0 to 720 |
| `followups` | integer, 0 to 30 (fractions or strings such as `"2"` are rejected) |
| `service_interrupted` | JSON boolean (`true` / `false`) |

All three fields are required; extra fields are rejected.

Response fields: `priority`, `score` (0 to 1), `model_version` (`synthetic-lr-v1`).

Decision rule: `score >= 0.5` -> `high`, otherwise `normal`.

| Endpoint | Behavior |
|---|---|
| `GET /health` | 200 whenever the app responds, even if the model is unavailable |
| `GET /ready` | 200 when the model is ready, 503 when there is no valid model |
| `POST /v1/predict` | 200 valid request, 422 invalid input, 503 valid request but model unusable |
| `GET /openapi.json` | machine-readable contract |

### 422 vs 503 on `/v1/predict`

- **422 (invalid request):** the payload fails schema, type or range validation (missing or extra fields, a non-integer `followups` such as `0.5`, or out-of-range values such as `followups = 31` or `hours_open = 721`). The model is not consulted.
- **503 (model unavailable):** the payload is valid, but the scoring model is not loaded or is invalid. The service refuses to return a fake prediction. `/health` still returns 200 and `/ready` returns 503 in this state.

### Example

Request:

```json
{"hours_open":2,"followups":0,"service_interrupted":false}
```

Response (HTTP 200):

```json
{"priority":"normal","score":0.004084,"model_version":"synthetic-lr-v1"}
```

Invalid example: `{"hours_open":2,"followups":0.5,"service_interrupted":false}` returns HTTP 422.

## How to re-run the tests

Source of truth is `notebooks/Awlawiya.ipynb`; GitHub Actions generates the runtime files and uploads them as the `awlawiya-stage-3` artifact. From the extracted artifact folder:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
python -m ruff check app tests scripts
python -m ruff format --check app tests scripts
python -m mypy app
```

Run the service in Docker Compose (host port `127.0.0.1:8081`, container port `8000`):

```bash
docker compose up --build --wait api
docker compose run --rm --no-deps smoke
docker compose down -v
```

## Evidence

| Item | Link |
|---|---|
| Final notebook | https://github.com/ohoodanwar/awlawiya-ohoodanwar/blob/main/notebooks/Awlawiya.ipynb |
| Reviewed pull request | https://github.com/ohoodanwar/awlawiya-ohoodanwar/pull/1 |
| Intended red run (threshold `>` 0.5) | https://github.com/ohoodanwar/awlawiya-ohoodanwar/actions/runs/49506183476 |
| Green run after the fix | https://github.com/ohoodanwar/awlawiya-ohoodanwar/actions/runs/49523498173/job/152468894375 |
| Compose evidence (run, `127.0.0.1:8081`, image title, 200/422) | https://github.com/ohoodanwar/awlawiya-ohoodanwar/actions/runs/49278373888/job/151614436977 |
| Release and tag | https://github.com/ohoodanwar/awlawiya-ohoodanwar/releases/tag/v1.0.0 |
| Tag run (publish + temporary staging) | https://github.com/ohoodanwar/awlawiya-ohoodanwar/actions/runs/49540558298 |
| GHCR image with digest | `ghcr.io/ohoodanwar/awlawiya-ohoodanwar@sha256:baadd997399b15bfb18d5bdec940791d3f19b3825823544ef2890930ceee56ac` |
| Run containing `awlawiya-stage-3` | https://github.com/ohoodanwar/awlawiya-ohoodanwar/actions/runs/49540558298 |

## Progress log

- **Day 1 (STAGE 1):** built the API, added the `followups: 0.5` -> 422 test.
- **Day 2 (STAGE 2):** Dockerfile with non-root user and image title, `compose.yaml` on `127.0.0.1:8081`, real HTTP smoke in Compose.
- **Day 3 (STAGE 3):** added the `Compile Python source` step, ran the intended threshold failure and fixed it, peer review in PR #1 (posted after the merge), tagged release `v1.0.0`, image checked by digest in temporary staging.
- **Follow-up after review:** added boundary tests (`followups = 31`, `hours_open = 721` return 422) and documented 422 vs 503 (self-review note on PR #1; 16 tests passing).

## Limits

Synthetic data and cases only. The tests prove the service's behavior on training cases; they do not prove model accuracy, fairness, or production readiness.


## Training-program attribution

This project was completed for the **Awlawiya | Software Engineering Practices for AI Systems** workshop, delivered by **SDAIA Academy** via **Learning Space** as a three-day program. Session: **December 2026**.

Training-program reference: [SDAIA Academy on GitHub](https://github.com/SDAIAAcademy).
