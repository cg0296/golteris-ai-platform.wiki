# Data Model DDL

Current schema as represented by `backend/db/models.py`.

Important:

- The ORM file is more current than earlier docs.
- Many flexible fields use `JSONB`.
- The schema assumes Postgres behavior even though some code comments mention SQLite fallback.

## Enums

### `rfq_state`

- `needs_clarification`
- `ready_to_quote`
- `waiting_on_carriers`
- `quotes_received`
- `waiting_on_broker`
- `quote_sent`
- `won`
- `lost`
- `cancelled`

### `message_direction`

- `inbound`
- `outbound`

### `approval_status`

- `pending_approval`
- `approved`
- `rejected`
- `skipped`

### `approval_type`

- `customer_reply`
- `carrier_rfq`
- `customer_quote`

### `agent_run_status`

- `running`
- `completed`
- `failed`
- `paused_for_hitl`

### `agent_call_status`

- `success`
- `failed`
- `timeout`
- `rate_limited`

### `review_queue_status`

- `pending`
- `resolved`
- `ignored`

### `message_routing_status`

- `attached`
- `new_rfq`
- `needs_review`
- `ignored`

### `mailbox_provider_type`

- `imap`
- `gmail`
- `graph`
- `file`

### `job_status`

- `pending`
- `running`
- `completed`
- `failed`

### `carrier_send_status`

- `pending_approval`
- `queued`
- `sent`
- `failed`

## Tables

### `organizations`

- `id`
- `name`
- `slug` unique
- `settings` JSONB
- `active`
- `created_at`

### `users`

- `id`
- `org_id` nullable FK
- `email` unique
- `hashed_password`
- `name`
- `role`
- `active`
- `created_at`

### `workflows`

- `id`
- `name` unique
- `enabled`
- `config` JSONB
- `created_at`
- `updated_at`

### `rfqs`

- `id`
- `customer_name`
- `customer_email`
- `customer_company`
- `origin`
- `destination`
- `equipment_type`
- `truck_count`
- `commodity`
- `weight_lbs`
- `pickup_date`
- `delivery_date`
- `special_requirements`
- `state`
- `confidence_scores` JSONB
- `outcome`
- `quoted_amount`
- `closed_at`
- `created_at`
- `updated_at`

Indexes:

- `ix_rfqs_state`
- `ix_rfqs_created_at`

### `messages`

- `id`
- `rfq_id` nullable FK
- `direction`
- `sender`
- `recipients`
- `subject`
- `body`
- `raw_content`
- `thread_id`
- `in_reply_to`
- `message_id_header`
- `routing_status`
- `received_at`
- `created_at`

Indexes:

- `ix_messages_rfq_id`
- `ix_messages_thread_id`
- `ix_messages_received_at`

### `agent_runs`

- `id`
- `rfq_id` nullable FK
- `workflow_id` nullable FK
- `workflow_name`
- `trigger_source`
- `status`
- `started_at`
- `finished_at`
- `duration_ms`
- `total_cost_usd`
- `total_input_tokens`
- `total_output_tokens`

### `agent_calls`

- `id`
- `run_id` FK
- `agent_name`
- `provider`
- `model`
- `system_prompt`
- `user_prompt`
- `response`
- `input_tokens`
- `output_tokens`
- `cost_usd`
- `started_at`
- `finished_at`
- `duration_ms`
- `status`
- `error_message`

### `approvals`

- `id`
- `rfq_id` FK
- `approval_type`
- `draft_body`
- `draft_subject`
- `draft_recipient`
- `reason`
- `status`
- `resolved_body`
- `resolved_by`
- `created_at`
- `resolved_at`

### `audit_events`

- `id`
- `rfq_id` nullable FK
- `event_type`
- `actor`
- `description`
- `event_data` JSONB
- `created_at`

### `carrier_bids`

- `id`
- `rfq_id` FK
- `carrier_name`
- `carrier_email`
- `rate`
- `currency`
- `rate_type`
- `terms`
- `availability`
- `notes`
- `raw_response` JSONB
- `message_id` nullable FK
- `received_at`
- `created_at`

### `review_queue`

- `id`
- `message_id` FK
- `candidates` JSONB
- `reason`
- `status`
- `resolved_rfq_id` nullable FK
- `resolved_by`
- `resolved_at`
- `created_at`

### `carriers`

- `id`
- `name`
- `email`
- `contact_name`
- `phone`
- `equipment_types` JSONB
- `lanes` JSONB
- `preferred`
- `active`
- `created_at`

### `carrier_rfq_sends`

- `id`
- `rfq_id` FK
- `carrier_id` FK
- `approval_id` nullable FK
- `status`
- `email_subject`
- `email_body`
- `sent_at`
- `error_message`
- `created_at`

### `jobs`

- `id`
- `job_type`
- `payload` JSONB
- `status`
- `rfq_id` nullable FK
- `workflow_id` nullable FK
- `retry_count`
- `max_retries`
- `error_message`
- `created_at`
- `started_at`
- `finished_at`

### `agent_memories`

- `id`
- `category`
- `content`
- `source`
- `approval_id` nullable FK
- `status`
- `confidence`
- `times_applied`
- `created_at`
- `updated_at`

### `mailboxes`

- `id`
- `name`
- `email`
- `provider_type`
- `config` JSONB
- `active`
- `poll_interval_seconds`
- `last_polled_at`
- `last_error`
- `created_at`
- `updated_at`

## Schema Notes

- `JSONB` is used widely enough that the current model set is Postgres-oriented.
- Multi-tenancy is only partially applied. `Organization` and `User.org_id` exist, but most business tables do not currently carry `org_id`.
- Auth roles are not normalized into a separate table.
- Memory, mailbox, billing, and organization models extend the system past the original RFQ MVP.
