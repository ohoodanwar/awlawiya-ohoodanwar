# System Architecture - Awlawiya

## 1. Request flow

```text
Ticketing system --JSON--> FastAPI (app/main.py)
   -> validates the contract (422 on invalid input)
   -> app/domain.py asks the model for a score and applies the priority rule
   -> app/model_adapter.py reads model/priority.json and computes the score
   -> API returns priority, score, model_version
```

If the model cannot be loaded, `/health` still returns 200, `/ready` returns 503, and a valid `/v1/predict` request returns 503 instead of a fake prediction.

## 2. Components and separation of concerns

| File | Role |
|---|---|
| `app/main.py` | HTTP handling, input validation, response codes |
| `app/domain.py` | Prediction and priority rule (`score >= 0.5` -> `high`), independent of HTTP |
| `app/model_adapter.py` | Reads the training model JSON and calculates the score |
| `app/settings.py` | Settings, including `MODEL_PATH` |

`MODEL_PATH` is read from the environment (default `/service/model/priority.json` in the container, set in `compose.yaml`). Pointing it at a missing or invalid file puts the service in the not-ready state described above.

## 3. Runtime and container topology (Day 2)

The service runs in `awlawiya:workshop` (`python:3.12-slim`, non-root `USER 10001:10001`) with OCI title `Awlawiya workshop - Ohood`.

- Host: `127.0.0.1:8081` (`127.0.0.1:${API_PORT:-8081}:8000` in `compose.yaml`, `API_PORT=8081` documented in `.env.example`, which is documentation only).
- Container: Uvicorn on `0.0.0.0:8000`.
- Internal test connection: the `smoke` service calls `http://api:8000` over the Compose network.
- The `api` healthcheck waits on `/ready`, so the smoke test starts only when the model is ready.

```text
[host 127.0.0.1:8081] --> [api container :8000]
                                   ^
[smoke container] --http://api:8000-+
   1. GET /ready  (model ready)
   2. GET /health (process alive)
   3. POST /v1/predict: normal 200, high 200, invalid 422
```

## 4. Build and release flow

```text
Colab -> GitHub commit -> Actions checks -> Reviewed PR -> main
  -> Release tag (vX.Y.Z) -> GHCR image digest -> Temporary staging checks
```

Actions checks: compile Python source, pytest, Ruff (lint and format), mypy, Compose acceptance, and the Day 2 port and image-label check. On a `v*` tag, the checked image is published to GHCR and the exact `@sha256` reference is pulled and tested in temporary staging (inside Actions, not a production URL).

## 5. Where things live

- **Editable source:** `notebooks/Awlawiya.ipynb`, with `.github/workflows/workshop.yml`, `README.md`, `ARCHITECTURE.md`, `REVIEW.md`.
- **Generated runtime files:** the app, model, tests, `Dockerfile`, `compose.yaml` are produced by GitHub Actions from the marked notebook cells and uploaded as the `awlawiya-stage-3` artifact (run: https://github.com/ohoodanwar/awlawiya-ohoodanwar/actions/runs/49540558298). They are not copied into the repository root by hand.

## 6. Limitations

Synthetic data and model only; not production-ready. Artifact retention in Actions is limited, so a local copy of `awlawiya-stage-3` is kept.
