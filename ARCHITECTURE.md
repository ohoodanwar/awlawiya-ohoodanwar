# System Architecture — Awlawiya (أولوية)

## 1. Runtime & Container Topology (Day 2)
The FastAPI priority-scoring service is packaged into a repeatable, non-root Docker image (`awlawiya:workshop`, running as `USER 10001:10001` on `python:3.12-slim`) with OCI title `"Awlawiya workshop - Ohood"`.

### Port Mapping & Network Isolation
- **Host Loopback Binding:** `127.0.0.1:8081` (configured via `127.0.0.1:${API_PORT:-8081}:8000` in `compose.yaml` and `API_PORT=8081` in `.env.example`) — restricts external access to the host's loopback interface only.
- **Container Internal Port:** `8000` (Uvicorn listens on `0.0.0.0:8000` inside the `api` container).
- **Compose Service-to-Service Address:** `http://api:8000` over the isolated Docker Compose internal network.

### Request & Readiness Path
```text
[Host Loopback: 127.0.0.1:8081] ──(port forward)──▶ [api Container :8000 (Uvicorn)]
                                                            ▲
[smoke Container] ──(HTTP over Compose network)─────────────┘
       │
       ├─ 1. Healthcheck Gate: GET /ready  ──▶ Verifies model artifact (/service/model/priority.json)
       ├─ 2. Liveness Check:   GET /health ──▶ Verifies FastAPI process is alive (200 OK)
       └─ 3. Acceptance Check: POST /v1/predict ──▶ Validates normal (200), high (200), and invalid payload (422)
