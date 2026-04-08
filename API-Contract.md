# API Contract

Code-accurate API surface mounted by `backend/main.py`.

This page distinguishes between:

- active and mounted
- live and meaningfully implemented
- mounted but placeholder/lightly enforced

## Base URLs

- Local backend: `http://localhost:8001`
- Swagger UI: `/docs`

## Authentication Reality

JWT auth exists, but enforcement is partial.

- `POST /api/auth/login`, `POST /api/auth/register`, and `GET /api/auth/me` are implemented.
- The frontend stores JWT in `localStorage`.
- Most API calls do not include the token.
- Most backend routes do not require auth dependencies.

## System

| Method | Path | Notes |
|---|---|---|
| GET | `/health` | Simple health JSON |
| GET | `/api` | Version/docs info |
| GET | `/api/debug/tables` | Raw debug endpoint |

## Auth

| Method | Path | Notes |
|---|---|---|
| POST | `/api/auth/login` | Returns JWT + user |
| POST | `/api/auth/register` | First user becomes owner; later owner enforcement is TODO |
| GET | `/api/auth/me` | Requires bearer token |

## Dashboard / RFQs / Messages / History

| Method | Path | Notes |
|---|---|---|
| GET | `/api/dashboard/summary` | KPI counts |
| GET | `/api/rfqs` | Paginated list with `state`, `search`, `include_terminal` |
| GET | `/api/rfqs/counts` | Counts by state |
| GET | `/api/rfqs/{id}` | Full RFQ detail payload |
| GET | `/api/history` | Closed RFQs + stats |
| GET | `/api/messages` | Inbox list |
| GET | `/api/messages/counts` | Counts by routing status |
| GET | `/api/messages/{message_id}/thread` | Thread modal data |
| GET | `/api/approvals` | Current code ignores incoming `status` filter |
| GET | `/api/activity/recent` | Recent audit events |

## Approvals

| Method | Path | Notes |
|---|---|---|
| GET | `/api/approvals/{id}` | Full approval detail |
| POST | `/api/approvals/{id}/approve` | Enqueues outbound send job |
| POST | `/api/approvals/{id}/reject` | Marks rejected |
| POST | `/api/approvals/{id}/skip` | Marks skipped |

## Carriers / Pricing / Quote Flow

| Method | Path | Notes |
|---|---|---|
| GET | `/api/carriers` | Active carriers |
| GET | `/api/carriers/match/{rfq_id}` | Matching carriers |
| POST | `/api/rfqs/{rfq_id}/distribute` | Creates approval/send tracking |
| POST | `/api/rfqs/{rfq_id}/price` | Pricing engine with optional manual override |
| POST | `/api/rfqs/{rfq_id}/outcome` | Sets won/lost/cancelled |
| GET | `/api/rfqs/{rfq_id}/quote-sheet` | Parses latest quote-sheet agent call |
| POST | `/api/rfqs/{rfq_id}/generate-quote` | Creates customer quote approval |
| GET | `/api/rfqs/{rfq_id}/bids` | Ranked bids |

## Workflows / Settings

| Method | Path | Notes |
|---|---|---|
| GET | `/api/workflows` | Workflow toggle list |
| PUT | `/api/workflows/{workflow_id}` | Toggle workflow |
| POST | `/api/workflows/kill` | Disables all workflows |
| GET | `/api/settings/status` | Cost caps, mailbox provider, workflow counts |
| GET | `/api/settings/agents` | In-memory agent config |
| PUT | `/api/settings/agents` | Updates in-memory config only |

## Agent / Observability

| Method | Path | Notes |
|---|---|---|
| GET | `/api/agent/runs` | Run summaries |
| GET | `/api/agent/runs/{id}` | Run detail + child calls |
| GET | `/api/agent/jobs` | Job queue |
| GET | `/api/agent/dlq` | Failed jobs |
| POST | `/api/agent/dlq/{job_id}/retry` | Reset failed job |
| GET | `/api/metrics` | Metrics from calls, runs, jobs |
| GET | `/api/alerts` | Derived alerts |
| GET | `/api/agent/memories` | Memory list |
| POST | `/api/agent/memories` | Manual memory create |
| PATCH | `/api/agent/memories/{memory_id}` | Update memory |
| DELETE | `/api/agent/memories/{memory_id}` | Delete memory |
| POST | `/api/chat` | Anthropic-backed read-only assistant |

## Mailboxes / Email Connections

| Method | Path | Notes |
|---|---|---|
| GET | `/api/mailboxes` | List mailbox records |
| POST | `/api/mailboxes` | Create mailbox |
| PATCH | `/api/mailboxes/{mailbox_id}` | Update/toggle mailbox |
| DELETE | `/api/mailboxes/{mailbox_id}` | Delete mailbox |
| POST | `/api/mailboxes/{mailbox_id}/test` | Connectivity test |

## Dev / Demo

| Method | Path | Notes |
|---|---|---|
| POST | `/api/dev/clear` | Destructive clear |
| POST | `/api/dev/reseed` | Destructive demo reseed |
| GET | `/api/dev/debug-auth` | Debug helper |
| POST | `/api/dev/migrate` | Migration helper |
| POST | `/api/dev/reset-jobs` | Resets queue state |
| POST | `/api/dev/create-admin` | Creates admin user |

## Daily Summary

| Method | Path | Notes |
|---|---|---|
| GET | `/api/summary/daily` | Summary preview |
| POST | `/api/summary/daily/send` | Sends summary to hardcoded broker email |

## Organizations / Onboarding / Metering / Billing

| Method | Path | Notes |
|---|---|---|
| GET | `/api/organizations` | Tenant list |
| POST | `/api/organizations` | Create org |
| GET | `/api/organizations/{org_id}` | Get org |
| PATCH | `/api/organizations/{org_id}` | Update org |
| POST | `/api/onboarding/signup` | Create org + owner |
| GET | `/api/onboarding/status` | Milestone progress |
| POST | `/api/onboarding/complete` | Marks complete |
| GET | `/api/metering/mailboxes` | Usage metrics |
| GET | `/api/metering/quotes` | Quote metrics |
| GET | `/api/billing/status` | Placeholder/free-mode aware |
| POST | `/api/billing/checkout` | Real only if Stripe configured |
| POST | `/api/billing/portal` | Placeholder response unless fully wired |
| POST | `/api/billing/webhook` | Stripe webhook handler |

## Admin / Webhooks

| Method | Path | Notes |
|---|---|---|
| GET | `/api/admin/processes` | Process/job status |
| POST | `/api/admin/restart-worker` | Starts/kills local worker subprocess |
| POST | `/api/admin/poll` | Manual mailbox poll + job processing |
| GET | `/api/admin/pipeline/{rfq_id}` | Per-RFQ pipeline trace |
| GET | `/api/admin/pipeline` | Search RFQs for pipeline tracker |
| POST | `/api/admin/graph/subscribe` | Graph subscription management |
| DELETE | `/api/admin/graph/subscribe` | Graph subscription deletion |
| GET | `/api/admin/graph/subscribe` | Graph subscription inspection |
| POST | `/api/admin/graph/renew` | Graph subscription renewal |
| POST | `/api/webhooks/graph` | Microsoft Graph webhook endpoint |

## Important Notes

- The catch-all frontend route excludes `api/*` paths so SPA serving does not swallow API routes.
- Auth comments in several modules overstate protection. Mounted routes should be treated as largely unprotected unless a dependency is visibly attached.
- Agent controls are in-memory, billing is partial, and guidance/schedule UI is not fully backed by persistence APIs.
