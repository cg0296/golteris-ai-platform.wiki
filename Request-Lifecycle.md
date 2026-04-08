# Request Lifecycle

This is the implemented RFQ lifecycle, including where the current code is incomplete.

## 1. Message Arrival

Source:

- Microsoft Graph
- IMAP
- seed file provider

Flow:

1. worker calls `poll_mailbox()`
2. `get_provider_from_config()` selects provider
3. `ingest_new_messages()` fetches new messages
4. each message is deduplicated on `message_id_header`
5. `Message` row is inserted
6. `matching` job is enqueued
7. `email_received` audit event is created

## 2. Matching

Matching service can:

- attach to an existing RFQ
- create a new RFQ
- create `review_queue` entry
- mark message ignored

Relevant state:

- `messages.rfq_id`
- `messages.routing_status`
- `review_queue`
- new `rfqs` row when needed

## 3. Extraction

Extraction agent writes:

- customer fields
- route fields
- equipment/load fields
- dates
- `confidence_scores`

It also writes:

- `agent_runs`
- `agent_calls`
- `audit_events`

## 4. Validation

Validation either:

- advances RFQ state
- drafts clarification email
- creates `approvals` row with `pending_approval`

## 5. Approval Gate

Broker actions:

- approve
- reject
- skip

Approve behavior:

1. `approvals.status` becomes `approved`
2. outbound send job is enqueued
3. worker later executes send job

## 6. Outbound Send

Outbound send uses configured provider abstraction.

On success:

- creates outbound `messages` row
- creates audit event(s)

## 7. Carrier Distribution

Broker selects carriers for an RFQ.

System creates:

- approval(s) for carrier-facing communication
- `carrier_rfq_sends` rows for per-carrier tracking

## 8. Carrier Bids

Carrier replies become:

- inbound messages
- parsed `carrier_bids`
- ranked bid output through bid-ranking API

## 9. Pricing

Pricing computes:

- markup percent
- markup amount
- customer rate
- margin
- optional manual override

RFQ `quoted_amount` becomes the customer-facing number.

## 10. Customer Quote Generation

Once priced, the app can generate a customer-facing quote.

Current implementation:

- creates approval payload for review
- does not bypass the human approval step

## 11. Closure

RFQ outcome endpoint sets:

- terminal state
- `outcome`
- `closed_at`
- audit event(s)

Supported outcomes:

- won
- lost
- cancelled

## RFQ State Set

1. `needs_clarification`
2. `ready_to_quote`
3. `waiting_on_carriers`
4. `quotes_received`
5. `waiting_on_broker`
6. `quote_sent`
7. `won`
8. `lost`
9. `cancelled`

## Current Lifecycle Gaps

- kill switch does not fully stop ingestion/matching because message-ingestion jobs are enqueued without `workflow_id`
- auth does not fully guard lifecycle endpoints
- some later-stage features are thin APIs over partial backend logic
- demo reseed is a major source of visible lifecycle data
