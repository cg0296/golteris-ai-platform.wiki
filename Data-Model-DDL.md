# Data Model DDL

> Issue: [#60](https://github.com/cg0296/golteris-ai-platform/issues/60) | Source: [`backend/db/schema.sql`](https://github.com/cg0296/golteris-ai-platform/blob/master/backend/db/schema.sql) | ORM: [`backend/db/models.py`](https://github.com/cg0296/golteris-ai-platform/blob/master/backend/db/models.py)

An engineer can recreate the entire schema from this page alone.

---

## Overview

| Table | Purpose | Key Constraint |
|---|---|---|
| `workflows` | Workflow on/off toggle | C1 — kill switch |
| `rfqs` | Core RFQ record with extracted fields and state | FR-DM-1..5 |
| `messages` | Inbound/outbound email with thread metadata | FR-EI-1 |
| `agent_runs` | Per-workflow-invocation tracking | NFR-OB-2 |
| `agent_calls` | Per-LLM-call logging | C4, C5, NFR-OB-1 |
| `approvals` | HITL review queue | C2 — nothing sends without approval |
| `audit_events` | Immutable event log | C4 — full traceability |
| `carrier_bids` | Carrier quote responses | Placeholder for Phase 9 |
| `review_queue` | Ambiguous message matching | FR-EI-4 |

## Entity Relationship Diagram

```
workflows 1──┐
              │
rfqs 1────────┼──* messages
  │           │
  ├──* agent_runs 1──* agent_calls
  │
  ├──* approvals
  │
  ├──* audit_events
  │
  ├──* carrier_bids ──? messages
  │
  └──? review_queue ──1 messages
```

## Enum Types

### rfq_state
RFQ lifecycle states. See [REQUIREMENTS.md §6.2 FR-DM-3](https://github.com/cg0296/golteris-ai-platform/blob/master/REQUIREMENTS.md).

| Value | Meaning |
|---|---|
| `needs_clarification` | Missing required fields, follow-up needed |
| `ready_to_quote` | All fields complete, ready to send to carriers |
| `waiting_on_carriers` | RFQ sent to carriers, awaiting bids |
| `quotes_received` | At least one carrier bid received |
| `waiting_on_broker` | Bids ready for broker review |
| `quote_sent` | Final quote sent to customer |
| `won` | Customer accepted the quote |
| `lost` | Customer declined or went elsewhere |
| `cancelled` | RFQ cancelled by customer or broker |

### message_direction
| Value | Meaning |
|---|---|
| `inbound` | Received from customer or carrier |
| `outbound` | Sent by the system (after human approval) |

### message_routing_status
How a message was routed after ingestion. Shown as badges in the Inbox view.

| Value | Inbox Badge | Meaning |
|---|---|---|
| `attached` | "Attached to RFQ #N" | Matched to an existing RFQ |
| `new_rfq` | "New RFQ created" | Created a new RFQ from this message |
| `needs_review` | "Needs review" | Ambiguous — sent to review queue |
| `ignored` | "Ignored" | Filtered out by rules (e.g., newsletter) |

### approval_status
| Value | Meaning |
|---|---|
| `pending_approval` | Draft waiting for human review (default) |
| `approved` | Human approved — ok to send |
| `rejected` | Human rejected — do not send |
| `skipped` | Human skipped — come back later |

### approval_type
| Value | Gates |
|---|---|
| `customer_reply` | Reply to customer (clarification, follow-up) |
| `carrier_rfq` | RFQ sent to carriers |
| `customer_quote` | Final quote sent to customer |

### agent_run_status
| Value | Meaning |
|---|---|
| `running` | Currently executing |
| `completed` | Finished successfully |
| `failed` | Error occurred |
| `paused_for_hitl` | Waiting for human approval |

### agent_call_status
| Value | Meaning |
|---|---|
| `success` | LLM returned a valid response |
| `failed` | Error in the call |
| `timeout` | Call timed out |
| `rate_limited` | LLM provider rate limit hit |

### review_queue_status
| Value | Meaning |
|---|---|
| `pending` | Awaiting human decision |
| `resolved` | Human assigned to an RFQ |
| `ignored` | Human marked as not relevant |

## Tables

### workflows

Workflow definitions with on/off toggle. **C1 enforcement point** — when `enabled=false`, the worker stops dispatching jobs for this workflow.

```sql
CREATE TABLE workflows (
    id              SERIAL PRIMARY KEY,
    name            VARCHAR(255) NOT NULL UNIQUE,
    enabled         BOOLEAN NOT NULL DEFAULT FALSE,
    config          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMP NOT NULL DEFAULT NOW()
);
```

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | SERIAL | No | auto | Primary key |
| `name` | VARCHAR(255) | No | — | Unique workflow name (e.g., "Inbound Quote Processing") |
| `enabled` | BOOLEAN | No | FALSE | C1: worker checks this before dispatching. Kill switch sets all to FALSE. |
| `config` | JSONB | No | `{}` | Per-workflow settings (approval policies, scope rules, mailbox filters) |
| `created_at` | TIMESTAMP | No | NOW() | |
| `updated_at` | TIMESTAMP | No | NOW() | Auto-updated on change |

### rfqs

Core business object — one row per quote request. This is what the broker sees everywhere.

```sql
CREATE TABLE rfqs (
    id                    SERIAL PRIMARY KEY,
    customer_name         VARCHAR(255),
    customer_email        VARCHAR(255),
    customer_company      VARCHAR(255),
    origin                VARCHAR(500),
    destination           VARCHAR(500),
    equipment_type        VARCHAR(255),
    truck_count           INTEGER,
    commodity             VARCHAR(255),
    weight_lbs            INTEGER,
    pickup_date           TIMESTAMP,
    delivery_date         TIMESTAMP,
    special_requirements  TEXT,
    state                 rfq_state NOT NULL DEFAULT 'needs_clarification',
    confidence_scores     JSONB,
    outcome               VARCHAR(50),
    quoted_amount         NUMERIC(12, 2),
    closed_at             TIMESTAMP,
    created_at            TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at            TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX ix_rfqs_state ON rfqs (state);
CREATE INDEX ix_rfqs_created_at ON rfqs (created_at);
```

| Column | Type | Nullable | Notes |
|---|---|---|---|
| `id` | SERIAL | No | Primary key |
| `customer_name` | VARCHAR(255) | Yes | Extracted from email |
| `customer_email` | VARCHAR(255) | Yes | Extracted from email |
| `customer_company` | VARCHAR(255) | Yes | Extracted from email |
| `origin` | VARCHAR(500) | Yes | Route origin |
| `destination` | VARCHAR(500) | Yes | Route destination |
| `equipment_type` | VARCHAR(255) | Yes | e.g., "Flatbed", "53' Drive Van with Lift Gate" |
| `truck_count` | INTEGER | Yes | Number of trucks needed |
| `commodity` | VARCHAR(255) | Yes | What's being shipped |
| `weight_lbs` | INTEGER | Yes | Load weight |
| `pickup_date` | TIMESTAMP | Yes | Requested pickup |
| `delivery_date` | TIMESTAMP | Yes | Requested delivery |
| `special_requirements` | TEXT | Yes | Free text (tarping, driver unload, storage, etc.) |
| `state` | rfq_state | No | Current state. History lives in audit_events. |
| `confidence_scores` | JSONB | Yes | Per-field confidence from extraction agent (0.0–1.0) |
| `outcome` | VARCHAR(50) | Yes | "won", "lost", "cancelled" — set when RFQ closes |
| `quoted_amount` | NUMERIC(12,2) | Yes | Final quoted price to customer |
| `closed_at` | TIMESTAMP | Yes | When the RFQ was closed |
| `created_at` | TIMESTAMP | No | |
| `updated_at` | TIMESTAMP | No | |

### messages

Inbound and outbound emails. `rfq_id` is nullable because a message may not be matched yet.

```sql
CREATE TABLE messages (
    id                SERIAL PRIMARY KEY,
    rfq_id            INTEGER REFERENCES rfqs(id),
    direction         message_direction NOT NULL,
    sender            VARCHAR(500) NOT NULL,
    recipients        TEXT,
    subject           VARCHAR(1000),
    body              TEXT NOT NULL,
    raw_content       TEXT,
    thread_id         VARCHAR(500),
    in_reply_to       VARCHAR(500),
    message_id_header VARCHAR(500),
    routing_status    message_routing_status,
    received_at       TIMESTAMP NOT NULL DEFAULT NOW(),
    created_at        TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX ix_messages_rfq_id ON messages (rfq_id);
CREATE INDEX ix_messages_thread_id ON messages (thread_id);
CREATE INDEX ix_messages_received_at ON messages (received_at);
```

### agent_runs

One row per workflow invocation. Cost and tokens roll up from child `agent_calls`.

```sql
CREATE TABLE agent_runs (
    id                  SERIAL PRIMARY KEY,
    rfq_id              INTEGER REFERENCES rfqs(id),
    workflow_id         INTEGER REFERENCES workflows(id),
    workflow_name       VARCHAR(255) NOT NULL,
    trigger_source      VARCHAR(255),
    status              agent_run_status NOT NULL DEFAULT 'running',
    started_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    finished_at         TIMESTAMP,
    duration_ms         INTEGER,
    total_cost_usd      NUMERIC(10, 6) DEFAULT 0,
    total_input_tokens  INTEGER DEFAULT 0,
    total_output_tokens INTEGER DEFAULT 0
);

CREATE INDEX ix_agent_runs_rfq_id ON agent_runs (rfq_id);
CREATE INDEX ix_agent_runs_status ON agent_runs (status);
CREATE INDEX ix_agent_runs_started_at ON agent_runs (started_at);
```

### agent_calls

One row per LLM API call (any provider). **C4 + C5 enforcement point.**

```sql
CREATE TABLE agent_calls (
    id              SERIAL PRIMARY KEY,
    run_id          INTEGER NOT NULL REFERENCES agent_runs(id),
    agent_name      VARCHAR(255) NOT NULL,
    model           VARCHAR(100) NOT NULL,
    system_prompt   TEXT,
    user_prompt     TEXT NOT NULL,
    response        TEXT,
    input_tokens    INTEGER NOT NULL DEFAULT 0,
    output_tokens   INTEGER NOT NULL DEFAULT 0,
    cost_usd        NUMERIC(10, 6) NOT NULL DEFAULT 0,
    started_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    finished_at     TIMESTAMP,
    duration_ms     INTEGER,
    status          agent_call_status NOT NULL DEFAULT 'success',
    error_message   TEXT
);

CREATE INDEX ix_agent_calls_run_id ON agent_calls (run_id);
CREATE INDEX ix_agent_calls_agent_name ON agent_calls (agent_name);
CREATE INDEX ix_agent_calls_started_at ON agent_calls (started_at);
```

### approvals

HITL review queue. **C2 enforcement point** — nothing sends without `status = 'approved'`.

```sql
CREATE TABLE approvals (
    id              SERIAL PRIMARY KEY,
    rfq_id          INTEGER NOT NULL REFERENCES rfqs(id),
    approval_type   approval_type NOT NULL,
    draft_body      TEXT NOT NULL,
    draft_subject   VARCHAR(1000),
    draft_recipient VARCHAR(500),
    reason          TEXT,
    status          approval_status NOT NULL DEFAULT 'pending_approval',
    resolved_body   TEXT,
    resolved_by     VARCHAR(255),
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    resolved_at     TIMESTAMP
);

CREATE INDEX ix_approvals_rfq_id ON approvals (rfq_id);
CREATE INDEX ix_approvals_status ON approvals (status);
CREATE INDEX ix_approvals_created_at ON approvals (created_at);
```

### audit_events

Immutable event log. Application code must **NEVER** update or delete rows.

```sql
CREATE TABLE audit_events (
    id          SERIAL PRIMARY KEY,
    rfq_id      INTEGER REFERENCES rfqs(id),
    event_type  VARCHAR(255) NOT NULL,
    actor       VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    event_data  JSONB,
    created_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX ix_audit_events_rfq_id ON audit_events (rfq_id);
CREATE INDEX ix_audit_events_event_type ON audit_events (event_type);
CREATE INDEX ix_audit_events_created_at ON audit_events (created_at);
```

### carrier_bids

Carrier quote responses. Placeholder for Phase 9 — Carrier Loop (#32–#36).

```sql
CREATE TABLE carrier_bids (
    id              SERIAL PRIMARY KEY,
    rfq_id          INTEGER NOT NULL REFERENCES rfqs(id),
    carrier_name    VARCHAR(255) NOT NULL,
    carrier_email   VARCHAR(255),
    rate            NUMERIC(12, 2),
    currency        VARCHAR(10) DEFAULT 'USD',
    rate_type       VARCHAR(100),
    terms           TEXT,
    availability    VARCHAR(255),
    notes           TEXT,
    raw_response    JSONB,
    message_id      INTEGER REFERENCES messages(id),
    received_at     TIMESTAMP NOT NULL DEFAULT NOW(),
    created_at      TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX ix_carrier_bids_rfq_id ON carrier_bids (rfq_id);
```

### review_queue

Ambiguous message matches needing human review (FR-EI-4).

```sql
CREATE TABLE review_queue (
    id              SERIAL PRIMARY KEY,
    message_id      INTEGER NOT NULL REFERENCES messages(id),
    candidates      JSONB,
    reason          TEXT NOT NULL,
    status          review_queue_status NOT NULL DEFAULT 'pending',
    resolved_rfq_id INTEGER REFERENCES rfqs(id),
    resolved_by     VARCHAR(255),
    resolved_at     TIMESTAMP,
    created_at      TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX ix_review_queue_status ON review_queue (status);
CREATE INDEX ix_review_queue_message_id ON review_queue (message_id);
```

## Migration History

| Version | Description | Date |
|---|---|---|
| Initial | All 9 tables + 8 enum types + indexes | 2026-04-05 |

## References

- ORM models: [`backend/db/models.py`](https://github.com/cg0296/golteris-ai-platform/blob/master/backend/db/models.py)
- Standalone DDL: [`backend/db/schema.sql`](https://github.com/cg0296/golteris-ai-platform/blob/master/backend/db/schema.sql)
- Requirements: [REQUIREMENTS.md §6.2](https://github.com/cg0296/golteris-ai-platform/blob/master/REQUIREMENTS.md)
