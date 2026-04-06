# Environment Setup Runbook

> Issue: [#63](https://github.com/cg0296/golteris-ai-platform/issues/63)

Go from zero to running in under 30 minutes.

---

## Prerequisites

| Tool | Version | Check |
|---|---|---|
| Python | 3.12+ | `python --version` |
| Node.js | 20+ | `node --version` |
| PostgreSQL | 15+ | `psql --version` |
| Git | any | `git --version` |
| GitHub CLI | any | `gh --version` |

## 1. Clone the repo

```bash
git clone https://github.com/cg0296/golteris-ai-platform.git
cd golteris-ai-platform
```

## 2. Set up environment variables

```bash
cp .env.example .env
```

Edit `.env` and fill in:

| Variable | Where to get it | Required |
|---|---|---|
| `DATABASE_URL` | Your local Postgres (see step 3) or Render external URL | Yes |
| `ANTHROPIC_API_KEY` | https://console.anthropic.com/settings/keys | At least one LLM provider |
| `OPENAI_API_KEY` | https://platform.openai.com/api-keys | At least one LLM provider |
| `LLM_DEFAULT_PROVIDER` | `anthropic` or `openai` | Yes |
| `LLM_DEFAULT_MODEL` | e.g., `claude-sonnet-4-6` or `gpt-4o` | Yes |
| `LLM_DAILY_COST_CAP` | Default: `20.00` (across all providers) | Yes |
| `LLM_MONTHLY_COST_CAP` | Default: `100.00` (across all providers) | Yes |
| `RENDER_API_KEY` | https://dashboard.render.com → Account Settings → API Keys | For deploy script only |

## 3. Set up the database

### Option A: Local Postgres

```bash
# Create the database and user
createdb golteris
psql -d golteris -c "CREATE USER golteris WITH PASSWORD 'golteris';"
psql -d golteris -c "GRANT ALL PRIVILEGES ON DATABASE golteris TO golteris;"

# Set in .env:
# DATABASE_URL=postgresql://golteris:golteris@localhost:5432/golteris
```

### Option B: Use the Render database (remote)

The external connection string is available in the Render dashboard or from the setup script output. Set it in `.env`:

```
DATABASE_URL=postgresql://golteris:PASSWORD@dpg-XXXXX.oregon-postgres.render.com:5432/golteris
```

## 4. Install backend dependencies

```bash
pip install -r backend/requirements.txt
```

## 5. Run database migrations

```bash
alembic upgrade head
```

If no migrations exist yet (initial setup), tables are auto-created on first app startup.

## 6. Start the backend

```bash
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```

Verify:
```bash
curl http://localhost:8000/health
# Expected: {"status":"ok","service":"golteris-api"}

curl http://localhost:8000/api
# Expected: {"service":"golteris-api","version":"0.1.0","docs":"/docs"}
```

Also visit http://localhost:8000/docs for the Swagger UI.

## 7. Install frontend dependencies

```bash
cd frontend
npm install
```

## 8. Start the frontend (dev mode)

```bash
npm run dev
# Vite dev server starts on http://localhost:5173
```

The frontend proxies API calls to the backend at `localhost:8000` (CORS is configured).

## 9. Start the worker (optional for dev)

```bash
# In a separate terminal from the project root:
python -m backend.worker
```

The worker polls for jobs every 10 seconds. It's only needed if you're testing the agent pipeline end-to-end.

## 10. Run tests

```bash
# Backend
pytest backend/ -v

# Frontend
cd frontend && npx vitest run
```

## 11. Deploy to Render (production)

```bash
# One-time setup — provisions Postgres, web service, and worker
python scripts/setup_render.py
```

After that, every push to `master` auto-deploys.

## Project Structure

```
golteris-ai-platform/
├── backend/
│   ├── main.py              # FastAPI app entry point
│   ├── worker.py            # Background worker
│   ├── requirements.txt     # Python dependencies
│   └── db/
│       ├── models.py        # SQLAlchemy ORM models
│       ├── database.py      # DB connection + session
│       ├── schema.sql       # Standalone DDL reference
│       └── migrations/      # Alembic migrations
├── frontend/
│   ├── package.json         # Node dependencies
│   ├── vite.config.ts       # Vite configuration
│   ├── index.html           # SPA entry point
│   └── src/
│       ├── main.tsx          # React entry point
│       └── App.tsx           # Root component
├── scripts/
│   └── setup_render.py      # Render provisioning script
├── planning/                # Product specs and meeting notes
├── .env.example             # Environment variable template
├── .gitignore
├── alembic.ini              # Alembic configuration
├── Dockerfile               # Multi-stage Docker build
├── Procfile                 # Render process definitions
├── render.yaml              # Render Blueprint (IaC)
├── REQUIREMENTS.md          # What the app must do
├── DEVELOPMENT-WORKFLOW.md  # How dev agents work
├── TESTING-WORKFLOW.md      # How testing agents verify
└── PROJECT-PLAN.md          # Phased build plan
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `psycopg2` install fails | Install `libpq-dev` (Linux) or use `psycopg2-binary` (already in requirements.txt) |
| DB connection refused | Check Postgres is running and `DATABASE_URL` is correct |
| `alembic upgrade head` fails | Make sure `DATABASE_URL` is set in `.env` |
| Frontend won't start | Run `npm install` in `frontend/` first |
| Worker crashes on import | Run from project root: `python -m backend.worker` |

## References

- Tech stack: [REQUIREMENTS.md §2](https://github.com/cg0296/golteris-ai-platform/blob/master/REQUIREMENTS.md)
- Dev workflow: [DEVELOPMENT-WORKFLOW.md](https://github.com/cg0296/golteris-ai-platform/blob/master/DEVELOPMENT-WORKFLOW.md)
