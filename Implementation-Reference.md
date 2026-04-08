# Implementation Reference

This page explains how the current application is put together at runtime.

## Backend App Shell

`backend/main.py` does all of the following:

- loads `.env` with `python-dotenv`
- configures structured JSON logging
- adds request-id middleware
- creates the FastAPI app
- tries `Base.metadata.create_all(bind=engine)` at startup
- mounts all routers
- serves `frontend/dist`
- uses a catch-all GET route for SPA paths while excluding `/api/*`

## Mounted Routers

Mounted and active:

- auth
- agent runs
- dashboard
- approvals
- carriers
- workflows
- agent controls
- chat
- jobs
- dev
- mailboxes
- metrics
- summary
- memories
- organizations
- metering
- billing
- onboarding
- admin
- webhooks

See [[API Contract]] for the full path list.

## Worker

`backend/worker.py` is a polling loop with:

- poll interval from `WORKER_POLL_INTERVAL`, default `10`
- max jobs per cycle from `WORKER_MAX_JOBS_PER_CYCLE`, default `5`
- queue table `jobs`
- retry behavior based on `retry_count` and `max_retries`

### Dispatch Table

Implemented `job_type` mappings:

- `extraction`
- `validation`
- `quote_sheet`
- `matching`
- `send_outbound_email`
- `parse_carrier_bid`

### Important Current Behavior

- mailbox polling runs every cycle before queue processing
- `matching` jobs enqueued by email ingestion do not include `workflow_id`
- jobs with `workflow_id is None` bypass workflow-enable checks
- result: the kill switch does not fully stop inbound message ingestion/matching

## Email Ingestion

`backend/services/email_ingestion.py`:

- fetches from a provider
- deduplicates on `message_id_header`
- persists `Message`
- enqueues `matching`
- creates `email_received` audit events

Provider selection order:

1. Microsoft Graph if graph env vars present
2. IMAP if IMAP env vars present
3. file seed provider otherwise

## Auth Model

Backend auth exists in `backend/auth.py`:

- bcrypt password hashing
- JWT with 24 hour expiration
- `get_current_user()`
- `require_role()`

Frontend auth exists in `frontend/src/lib/auth.tsx`:

- token stored in `localStorage`
- token validated via `/api/auth/me` on mount
- login/register mutations call auth endpoints

### Critical Current Security Reality

- the general API wrapper does not inject bearer tokens
- most backend routes do not use `Depends(get_current_user)` or `Depends(require_role(...))`
- admin routes are mounted without enforced role protection even though comments say “admin only”

This is the current state of the app, not a secure production posture.

## Logging and Middleware

Structured logging:

- configured in `backend/logging_config.py`
- JSON output
- includes `timestamp`, `level`, `logger`, `message`
- also includes `request_id`, `run_id`, `rfq_id` when available

Middleware:

- `RequestIdMiddleware`
- assigns short UUID per request
- sets `X-Request-ID`
- logs request completion with duration

## Frontend App Shell

`frontend/src/main.tsx`:

- wraps app in `QueryClientProvider`
- wraps app in `AuthProvider`
- wraps app in `CostVisibilityProvider`
- uses React Router
- query defaults:
  - stale time `5s`
  - refetch interval `10s`
  - retry `2`

`frontend/src/App.tsx`:

- left sidebar desktop nav
- mobile nav overlay
- topbar
- route outlet
- global chat bubble

## Frontend Pages

### Dashboard

Live APIs:

- dashboard summary
- pending approvals
- active RFQs
- recent activity

Also includes approval modal and RFQ detail drawer.

### Inbox

Live APIs:

- message list
- message counts
- message thread

### RFQs

Live APIs:

- RFQ list
- RFQ counts
- RFQ detail

Includes CSV export.

### History

Live APIs:

- history stats
- closed RFQs
- RFQ detail

### Agent

Mixed live and static implementation:

- Metrics: live
- Timeline: live
- Decisions: live
- Tasks: live
- Memory: live
- Chat: live
- Schedule: static sample data
- Guidance: local-only editable UI, not persisted

### Settings

Mixed live and static implementation:

- workflows: live
- system status: live
- mailbox CRUD/test: live
- agent controls: live, but in-memory on backend
- reseed/clear/demo actions: live

### Admin

Live APIs:

- process manager
- worker restart
- pipeline search
- pipeline trace

## Seed / Demo Story

`/api/dev/reseed` populates:

- workflows
- carriers
- RFQs in multiple states
- messages with routing statuses
- approvals
- carrier bids
- agent runs
- audit events

This seed powers most of the visible UI.
