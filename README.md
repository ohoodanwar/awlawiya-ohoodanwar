# Awlawiya | Ticket Priority Scoring Service

## What this service does

A synthetic support-ticket priority scoring service exposed via a FastAPI API (`/v1/predict`, `/health`, and `/ready`). It takes `hours_open` (non-negative integer), `followups` (non-negative integer), and `service_interrupted` (boolean), and returns a `normal` or `high` priority classification along with a `score` and `model_version` (`synthetic-lr-v1` loaded via `MODEL_PATH`). It operates on synthetic data only and does not act on real support tickets.

## How to reproduce

1. Open `notebooks/Awlawiya.ipynb` on branch `workshop/ohoodanwar` to see the Day 1 checkpoint.
2. Open the green Stage 3 Actions run and download/extract `awlawiya-stage-3` *(placeholder until Day 3)*.
3. From the extracted artifact directory, with Docker Compose available, run:

```bash
docker compose up --build --wait api
docker compose run --rm --no-deps smoke
docker compose down -v
```

## Training-program attribution

This project was completed for the **Awlawiya | Software Engineering Practices for AI Systems** workshop, delivered by **SDAIA Academy** via **Learning Space** as a three-day program. Session: **December 2026**.

Training-program reference: [SDAIA Academy on GitHub](https://github.com/SDAIAAcademy).
