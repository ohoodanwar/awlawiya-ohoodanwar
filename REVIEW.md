# Pull request review

Reviewer decision: accept

- **Pull Request:** https://github.com/ohoodanwar/awlawiya-ohoodanwar/pull/1
- **Reviewer:** `lujainalzahrani877-dotcom` (Lujain). Her comment on the PR states that it was a review after merge, and it is a checklist-style confirmation.

## Reviewer comment (summary)
API contract unchanged and invalid input returns 422; tests pass; the `Compile Python source` step is in the workflow; the Dockerfile has the image title LABEL; `compose.yaml` maps host port 8081 to container port 8000; model settings look fine; no secrets in the code; checks are green.

## Author reply
Thanked the reviewer and confirmed each point against the checks and runs.

## Failure and repair
- Intentional threshold regression (`> 0.5` in `app/domain.py`), red run: https://github.com/ohoodanwar/awlawiya-ohoodanwar/actions/runs/49506183476
- Restored `>= 0.5`, green run: https://github.com/ohoodanwar/awlawiya-ohoodanwar/actions/runs/49523498173

## Follow-up (self-review, not an external peer review)
Added boundary tests for `followups = 31` and `hours_open = 721` (both return 422) and documented 422 vs 503 on `/v1/predict` in the README. Commits: `d29b043ea585f996b9f133c8339eebb24f304d51` (tests), `d6f601dcd8bd06d4a49a7e71d8b3507a8b8b9205` (README). Run #60 is green with 16 tests passing.

## Engineering decision and pre-production limitation
- **Engineering decision:** keep scoring and priority logic separate from the FastAPI/configuration layer, publish the container image referenced by its `@sha256` digest in GHCR, and validate it in a temporary staging run.
- **Limitation before production:** everything was verified on a synthetic model and data in a temporary environment; production would need approved data and model artifacts, observability, and security hardening.
