# Environment Setup Runbook

Local setup instructions based on the current repository.

## Prerequisites

- Python 3.12+
- Node 20+
- Postgres preferred
- Git

Optional:

- Anthropic/OpenAI API keys
- Microsoft Graph or IMAP credentials
- Stripe credentials

## 1. Clone

```bash
git clone https://github.com/cg0296/golteris-ai-platform.git
cd golteris-ai-platform
```

## 2. Environment

Create `.env` from `.env.example` and set at least:

- `DATABASE_URL`
- `JWT_SECRET_KEY`
- `ANTHROPIC_API_KEY` if using chat/extraction flows
- `OPENAI_API_KEY` if using OpenAI-backed flows

## 3. Database

Recommended: Postgres.

Set:

```bash
DATABASE_URL=postgresql://...
```

### Important Note About SQLite

The code claims it can fall back to local SQLite, but the current ORM uses enough `JSONB` columns that startup schema creation fails on SQLite.

Treat Postgres as the real supported local database for the current codebase.

## 4. Install Backend Dependencies

```bash
pip install -r backend/requirements.txt
```

## 5. Start Backend

```bash
uvicorn backend.main:app --host 0.0.0.0 --port 8001 --reload
```

Why `8001`:

- frontend dev code points to `http://localhost:8001`
- CORS in `main.py` explicitly allows that port

## 6. Install Frontend Dependencies

```bash
cd frontend
npm install
```

## 7. Start Frontend

```bash
npm run dev
```

Open:

- frontend: `http://localhost:5173`
- backend docs: `http://localhost:8001/docs`

## 8. Start Worker

```bash
python -m backend.worker
```

## 9. Demo Data

```bash
curl -X POST http://localhost:8001/api/dev/reseed
```

## 10. Test Script Recommendation

```powershell
$ErrorActionPreference = "Stop"

Write-Host "Backend tests"
pytest -q

Write-Host "Frontend build"
Push-Location frontend
npm run build
Pop-Location

Write-Host "Health check"
Invoke-WebRequest http://localhost:8001/health | Select-Object -Expand Content
```

If you want to catch the current SQLite mismatch explicitly, add a schema-creation check with `DATABASE_URL=""`.

## 11. Deployment Shape

- FastAPI serves API and built frontend
- worker runs as separate process/service
- Postgres is external
- static assets come from `frontend/dist`
