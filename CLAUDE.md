# CrewAI Contact Center — Project Memory

## What It Is
Con.Nexus Contact Center AI Crew — a self-hosted HTTP service running 5 CrewAI agents for:
- Lead scoring & qualification
- Call quality analysis (QA)
- Routing optimization
- Campaign performance optimization
- Real-time sentiment tracking

## Deployed
- **Fly.io**: `https://crewai-contact-center.fly.dev`
- **Auth**: Bearer auth enabled with `CREWAI_API_KEY`; `telephony-service` must use the same value and sends it as `Authorization: Bearer <CREWAI_API_KEY>`
- **Region**: iad (us-east-1)
- **Machine**: 6835e7ebd69658, shared CPU 1, 1GB RAM
- **Docker**: `Dockerfile` builds from `python:3.11-slim`, installs deps, runs `crewai_contact_center_api`

## API Endpoints
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/health` | No | Liveness probe, returns active kickoffs |
| GET | `/inputs` | Bearer | Lists required input keys (24 fields) |
| POST | `/kickoff` | Bearer | Starts crew run, returns `kickoff_id` |
| GET | `/status/{id}` | Bearer | Polls run status and result |

## Environment (`.env` — gitignored)
- MODEL=gpt-4-turbo
- OPENAI_API_KEY — set in Fly secrets and .env
- LANGSMITH_API_KEY — set in Fly secrets and .env
- CREWAI_API_URL=https://crewai-contact-center.fly.dev
- CREWAI_API_KEY — shared bearer token aligned with `telephony-service`
- PORT=8000, LOG_LEVEL=info, CREW_MAX_WORKERS=4

## Fly Secrets
Set via `flyctl secrets set`:
- MODEL, OPENAI_API_KEY, LANGSMITH_API_KEY, PORT, LOG_LEVEL, CREW_MAX_WORKERS, LANGSMITH_PROJECT, LANGSMITH_TRACING
- CREWAI_API_URL, CREWAI_API_KEY, CREWAI_USER_TOKEN, CREWAI_MCP_TOKEN

## Key Files
- `src/crewai_contact_center/api.py` — FastAPI app, entrypoint `serve()`, loads `.env` via `load_dotenv()`
- `src/crewai_contact_center/crew.py` — CrewAI crew definition with 5 agents/tasks
- `src/crewai_contact_center/tools.py` — Custom tools: transcript analysis, lead scoring, QA scoring
- `src/crewai_contact_center/config/agents.yaml` — Agent role/goal/backstory definitions
- `src/crewai_contact_center/config/tasks.yaml` — Task descriptions and expected outputs
- `pyproject.toml` — Package metadata, includes `package-data` for YAML config files
- `Dockerfile` — Multi-stage build for Fly.io deployment
- `fly.toml` — Fly.io app config (auto-stop enabled, min_machines=0)

## Recent Session History

### June 12, 2026
1. Re-pointed production CrewAI wiring to the self-hosted contact-center runtime: `https://crewai-contact-center.fly.dev`.
2. Synced `CREWAI_API_KEY` between `telephony-service` and `crewai-contact-center`; do not use `JWT_TOKEN` for direct CrewAI calls.
3. Verified production mock-call flow: `/health` 200, `/inputs` 200 with 24 required inputs, `/kickoff` 200, `/status/{id}` completed.

### May 19, 2026
1. Merged stale branches into main: `chore/update-env-config` (env config) and `claude/codebase-reference-docs-Jaucc` (references.md)
2. Fixed `api.py` to call `load_dotenv()` at startup (PR #2)
3. Fixed `pyproject.toml` to bundle `config/*.yaml` as package data (PR #3) — critical fix, without this the crew errors with `KeyError: 'score_lead_task'`
4. Deployed to Fly.io with secrets
5. Set up ngrok tunnel for local testing (may still be running)
6. Historical note: auth had previously been disabled; production now requires `CREWAI_API_KEY`.

## Local Dev
```bash
cd /Users/seanchapman/DDev/containers/telephony/luhx/crewai-contact-center
.venv/bin/pip install -e ".[dev]"
python -c "from crewai_contact_center.api import serve; serve()"  # starts on :8000
```

## Common Issues
- **KeyError on task names**: Config YAMLs not bundled in package. Fix: `pyproject.toml` needs `[tool.setuptools.package-data]`
- **401 OpenAI errors**: Check `OPENAI_API_KEY` in Fly secrets: `flyctl secrets list -a crewai-contact-center`
- **Auth 401**: If `CREWAI_API_KEY` is set in secrets, all endpoints except `/health` require `Authorization: Bearer <key>`

## Deploy & Verify (Fly.io — app `crewai-contact-center`)

```bash
fly deploy --remote-only -a crewai-contact-center
curl https://crewai-contact-center.fly.dev/health   # liveness (no auth)
fly secrets list -a crewai-contact-center           # confirm OPENAI_API_KEY, CREWAI_API_KEY
fly logs -a crewai-contact-center
```

- `fly.toml`: internal port **8000**, `/health` check, `auto_stop_machines = "suspend"`, `min_machines_running = 1`, `CREW_MAX_WORKERS=4`.
- Pushing super-repo `main` auto-deploys this submodule when changed (`.github/workflows/deploy.yml`).
- **`CREWAI_API_KEY` must stay in sync with `telephony-service`** — the backend sends `Authorization: Bearer <CREWAI_API_KEY>` (never `JWT_TOKEN`). Rotating it here without updating backend secrets breaks all crew kickoffs.

## Workspace Relationships

- **Caller**: `telephony-service` `crewai-connector.ts` (`CREWAI_API_URL`, gated by `FEATURE_EXTERNAL_AGENCY`); flow is `/inputs` → `/kickoff` → poll `/status/{id}`.
- **Siblings**: `chappy-lang-api` (LangGraph, :8002) handles live-call actions; this crew handles heavier async analysis (lead scoring, QA, routing/campaign optimization, sentiment tracking). `swarms-api` (:8001) covers agent assist. The backend orchestrates all three; they never call each other.
- This repo is a **git submodule** of `luhx/` — commits land here. Local dev under PM2: process `crewai-contact-center` → `uv run uvicorn crewai_contact_center.api:app --port 8000`.
