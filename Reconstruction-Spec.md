# Reconstruction Spec

This page is the fastest route to rebuilding the current Golteris application.

It describes the app that is actually implemented, not the ideal future platform.

## Product Shape

Build a single FastAPI + React application for freight/RFQ operations with these top-level capabilities:

- dashboard for RFQs, approvals, and recent activity
- inbox view for messages with routing status
- RFQ list and RFQ detail drawer
- history view for closed RFQs
- agent observability page with metrics, runs, jobs, memory, and chat
- settings page for workflow toggles, mailbox connections, and demo reseed
- admin page for process status and RFQ pipeline traces
- background worker using a database-backed job queue

## Runtime Topology

Use these runtime components:

- `backend/main.py`
- `backend/worker.py`
- `frontend/`
- SQLAlchemy models in `backend/db/models.py`

## Stack

- Backend: FastAPI, SQLAlchemy, Uvicorn
- Frontend: React 18, React Router, TanStack Query, Vite, TypeScript
- Auth: bcrypt + JWT
- LLM providers: Anthropic and OpenAI abstractions
- Email providers: file seed provider, IMAP, Microsoft Graph, Gmail
- Logging: custom JSON formatter + request-id middleware

## Frontend Routes

- `/`
- `/inbox`
- `/rfqs`
- `/history`
- `/agent`
- `/settings`
- `/admin`

Unauthenticated users see login/register UI first.

## Core Tables

- `organizations`
- `users`
- `workflows`
- `rfqs`
- `messages`
- `agent_runs`
- `agent_calls`
- `approvals`
- `audit_events`
- `carrier_bids`
- `review_queue`
- `carriers`
- `carrier_rfq_sends`
- `jobs`
- `agent_memories`
- `mailboxes`

## Worker Job Types

- `matching`
- `extraction`
- `validation`
- `quote_sheet`
- `send_outbound_email`
- `parse_carrier_bid`

## Important Current Behavior To Preserve

- frontend API wrapper does not automatically attach JWT to most requests
- most backend routes are not protected with `get_current_user` or `require_role`
- admin endpoints are mounted without enforced role checks
- some agent/settings tabs are static or local-only UI
- app startup catches schema/database errors and still starts
- SQLite fallback is claimed in comments but does not work with current `JSONB` usage

## Rebuild Sequence

1. Define ORM models and enums from [[Data Model DDL]].
2. Build auth helpers and JWT flow.
3. Build FastAPI app shell and mount all routers from [[API Contract]].
4. Build worker and `jobs` queue.
5. Build the React shell and page routes from [[Frontend Implementation]].
6. Implement dashboard, RFQ, approval, carrier, memory, metrics, mailbox, and admin APIs.
7. Add seeded demo data and reseed endpoint.
8. Add structured logging and request IDs.

## Verification Target

After rebuild, you should be able to:

- sign in or register
- open dashboard, inbox, RFQs, history, agent, settings, and admin pages
- reseed demo data
- view RFQ detail drawers
- approve/reject/skip approvals
- inspect jobs, runs, metrics, alerts, memories, and pipeline traces
