# Known Gaps and Current Behavior

This page records important implementation facts that differ from comments, plans, or ideal architecture.

## Security

- JWT auth exists.
- Most frontend requests do not attach bearer tokens.
- Most backend routes do not enforce authentication.
- Admin routes are not actually role-protected in their decorators.

## Workflow Controls

- workflow toggles exist
- kill switch exists
- mailbox polling and `matching` jobs can continue because they are not fully tied to workflow gating

## SQLite

- code comments describe SQLite fallback for local dev
- current ORM uses `JSONB` broadly
- startup schema creation fails on SQLite

## Placeholder or Mocked UI

- agent schedule tab is static data
- agent guidance tab is local state + toast only
- some settings/admin surfaces are more operational shell than fully hardened systems

## Billing

- Stripe endpoints are mounted
- status endpoint can run in free mode
- checkout requires real Stripe config
- portal/webhook flows are only partially fleshed out

## Multi-Tenancy

- organizations and user org linkage exist
- most business tables are not yet organization-scoped
- app still behaves largely single-tenant
