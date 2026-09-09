# AGENTS.md — crewai-contact-center

Canonical project instructions live in **`CLAUDE.md`** (same directory) — read it before working here. Essentials:

- **5-agent CrewAI crew** (FastAPI, `src/crewai_contact_center/`) for lead scoring, QA, routing/campaign optimization, and sentiment. Called by `telephony-service` via `CREWAI_API_URL` + `Authorization: Bearer <CREWAI_API_KEY>` (never `JWT_TOKEN`). This dir is a **git submodule** of the `luhx/` workspace.
- **Package manager is `uv`** (`uv.lock` present). Local run: PM2 process `crewai-contact-center` → `uv run uvicorn crewai_contact_center.api:app --port 8000`.
- API: `GET /health` (open), `GET /inputs`, `POST /kickoff`, `GET /status/{id}` (all Bearer-auth).
- **Gotcha**: config YAMLs must be bundled as package data (`[tool.setuptools.package-data]` in `pyproject.toml`) or the crew fails with `KeyError: 'score_lead_task'`.
- **Deploy**: Fly app `crewai-contact-center` (:8000, `/health`), `fly deploy --remote-only`; auto-deployed on super-repo `main` push. Keep `CREWAI_API_KEY` synced with backend secrets.
- No AI attribution in commits; Conventional Commits.
