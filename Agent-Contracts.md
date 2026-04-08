# Agent Contracts

This page documents the agent-like units that actually exist in the codebase today.

It includes true agents, agent-adjacent services, and operational components that the UI treats as “agents.”

## Implemented Units

| Unit | Type | Current Role |
|---|---|---|
| Extraction | agent | Parse RFQ fields from inbound content |
| Validation | agent | Identify missing/uncertain fields and draft follow-up |
| Quote Sheet | agent | Generate structured quote-sheet output |
| Carrier Bid Parser | agent | Parse carrier reply content into bid structure |
| Matching | service used like an agent | Attach inbound messages to RFQs or create review/new RFQ outcomes |
| Email Send | service | Send approved outbound email |
| Pricing | service | Compute markup and customer rate |
| Bid Ranking | service | Rank carrier bids |
| Customer Quote | service | Generate customer-facing quote draft |
| Chat | LLM assistant endpoint | Read-only question answering over live system context |

## 1. Extraction

Purpose:

- convert inbound request content into structured RFQ fields

Writes:

- RFQ fields
- confidence scores
- agent run/call observability records
- audit trail entries

Primary output domains:

- origin
- destination
- equipment type
- truck count
- commodity
- weight
- dates
- special requirements
- customer identity fields

## 2. Validation

Purpose:

- inspect an RFQ after extraction
- decide if it is sufficiently complete/confident
- create a clarification draft when needed

Writes:

- RFQ state changes
- approval records
- audit events

## 3. Matching

Purpose:

- route an inbound message to:
  - existing RFQ
  - new RFQ
  - review queue
  - ignored state

Writes:

- `messages.rfq_id`
- `messages.routing_status`
- `review_queue`
- new RFQ records when needed

## 4. Quote Sheet

Purpose:

- convert RFQ data into a structured output suitable for broker review/carrier sending

Current retrieval pattern:

- downstream API reads the latest `agent_calls.response` for `agent_name == "quote_sheet"`
- response parsing is somewhat heuristic/string-based

## 5. Carrier Bid Parser

Purpose:

- normalize carrier replies into `carrier_bids`

Outputs:

- carrier name/email
- rate
- rate type
- availability/terms/notes
- raw parsed response

## 6. Email Send

Purpose:

- send outbound messages only after approval

Notes:

- invoked from worker job `send_outbound_email`
- uses configured email provider abstraction

## 7. Pricing

Purpose:

- calculate customer-facing rate from selected carrier bid

Supports:

- default markup logic
- manual override
- override reason

## 8. Bid Ranking

Purpose:

- rank carrier bids and assign tags/reasons for comparison UI

## 9. Customer Quote

Purpose:

- create customer-facing quote content from priced RFQ
- place quote behind approval gate

## 10. Chat

Purpose:

- answer read-only broker questions using live data snapshot

Current behavior:

- single endpoint `POST /api/chat`
- Anthropic direct call
- no action-taking
- context built from active RFQs, approvals, bids, and audit events

## Cross-Cutting Rules In Current Code

- observability tables `agent_runs` and `agent_calls` exist and are used
- approval-gated outbound flow exists
- audit logging exists throughout business actions
- workflow gating exists but is not comprehensive
- agent controls UI exists, but backend config is currently in-memory

## Current Gaps

- not every “agent” is a clean isolated abstraction; several are plain services
- guidance editor is not connected to persistent agent prompt storage
- schedule tab is static UI, not a scheduler control plane
- auth/authorization is not consistently enforced around agent/admin operations
