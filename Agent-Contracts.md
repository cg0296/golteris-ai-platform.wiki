# Agent Contracts

> Issue: [#62](https://github.com/cg0296/golteris-ai-platform/issues/62)

Every AI agent's contract: what it does, what it takes in, what it produces, and how to verify it works. Any engineer (or AI dev agent) can implement or replace an agent from this doc.

---

## Agent Overview

| Agent | Input | Output | Issue | Phase |
|---|---|---|---|---|
| Extraction | Raw email text | Structured RFQ fields + confidence | #24 | 2 |
| Validation | Extracted RFQ fields | Pass/fail + missing field list | #15 | 2 |
| Matching | Inbound message + active RFQs | RFQ ID or review queue entry | #13 | 2 |
| Draft Reply | RFQ with missing fields | Draft clarification email | #15 | 2 |
| Quote Sheet | Complete RFQ | Structured spreadsheet/JSON | #16 | 2 |
| Carrier Distribution | Approved RFQ + carrier list | Per-carrier personalized emails | #32 | 9 |
| Carrier Response Parser | Carrier reply email | Structured bid record | #33 | 9 |
| Bid Comparison | Multiple carrier bids | Ranked bids with reasons | #34 | 9 |
| Pricing / Markup | Selected bid + margin rules | Final customer price | #35 | 9 |
| Customer Quote | Priced RFQ | Branded quote email | #36 | 9 |

---

## 1. Extraction Agent

**Purpose:** Turn an inbound customer email into structured RFQ fields using LLM tool-use.

**Input:**
```json
{
  "message_body": "Need a rate on 3 flatbeds Dallas to Atlanta next Tue...",
  "message_subject": "Quote request - Beltmann project",
  "sender": "tom@beltmann.com"
}
```

**LLM Tool-Use Schema:**
```json
{
  "name": "extract_rfq",
  "description": "Extract freight RFQ fields from a customer email",
  "input_schema": {
    "type": "object",
    "properties": {
      "origin":               {"type": "string", "description": "Pickup city/state"},
      "destination":          {"type": "string", "description": "Delivery city/state"},
      "equipment_type":       {"type": "string", "description": "Truck type (flatbed, van, reefer, etc.)"},
      "truck_count":          {"type": "integer", "description": "Number of trucks needed"},
      "pickup_date":          {"type": "string", "description": "Requested pickup date (ISO 8601)"},
      "delivery_date":        {"type": "string", "description": "Requested delivery date (ISO 8601)"},
      "commodity":            {"type": "string", "description": "What is being shipped"},
      "weight_lbs":           {"type": "integer", "description": "Load weight in pounds"},
      "special_requirements": {"type": "string", "description": "Tarping, lift gate, driver unload, storage, etc."},
      "customer_name":        {"type": "string", "description": "Contact name"},
      "customer_company":     {"type": "string", "description": "Company name"},
      "confidence":           {
        "type": "object",
        "description": "Per-field confidence score 0.0-1.0",
        "properties": {
          "origin": {"type": "number"},
          "destination": {"type": "number"},
          "equipment_type": {"type": "number"},
          "truck_count": {"type": "number"},
          "commodity": {"type": "number"},
          "weight_lbs": {"type": "number"}
        }
      }
    },
    "required": ["origin", "destination", "confidence"]
  }
}
```

**Output:** RFQ row in database + `agent_calls` log entry

**Acceptance Criteria (#24):**
- Extracts correctly from 5 sample Beltmann-style emails
- Handles messy formatting (multi-truck, multi-lane, free-form)
- Flags low-confidence fields (threshold 0.90)
- Run duration and cost visible in `agent_calls` table

**LLM Configuration:**
- Default provider: Anthropic (configurable — system is LLM-agnostic per REQUIREMENTS.md §2.5)
- Default model: Claude Sonnet 4.6 (configurable per-agent via Settings #44)
- Alternative: OpenAI GPT-4o or GPT-4.1 (same tool-use schema works with both)
- Max tokens: 4096 output
- Temperature: 0 (deterministic extraction)
- All calls go through the provider abstraction layer (`backend/llm/`)

---

## 2. Validation Agent (Missing-Info Detection)

**Purpose:** Check if an extracted RFQ has all required fields. If not, draft a clarification email.

**Input:** RFQ record from database (after extraction)

**Required Fields Check:**
- origin (non-null, confidence >= 0.90)
- destination (non-null, confidence >= 0.90)
- equipment_type (non-null)
- truck_count (non-null, > 0)
- commodity (non-null)

**Output — if complete:** Set state to `ready_to_quote`

**Output — if incomplete:** 
- Set state to `needs_clarification`
- Create an `approvals` row with a drafted follow-up email
- The draft calls out exactly which fields are missing

**Example Draft Output:**
```
Hi Tom,

Thanks for the request. To get you an accurate rate on the 3 flatbeds 
Dallas → Atlanta pickup April 7, I need to confirm:

1. Commodity and weight?
2. Any tarping required?
3. Delivery appointment time?

I'll have carriers lined up as soon as I hear back.

— Jillian
```

**Acceptance Criteria (#15):**
- Flags missing required fields from a sample Beltmann-style email
- Draft follow-up clearly calls out the missing items
- Draft is reviewable before sending (creates an approval, not auto-sends)

---

## 3. Matching Agent

**Purpose:** Attach an inbound message to the correct RFQ.

**Strategy (in order):**
1. **Deterministic match** — `thread_id` or `in_reply_to` header matches an existing message's `message_id_header`
2. **Context scoring** — sender/company matches, plus lane/equipment/dates similarity
3. **Human review** — if no confident match, create a `review_queue` entry

**Input:**
```json
{
  "message_id": 123,
  "sender": "tom@beltmann.com",
  "subject": "Re: Dallas to Atlanta...",
  "thread_id": "abc123",
  "in_reply_to": "msg-456",
  "body": "Steel coils, 45k lbs, tarped..."
}
```

**Output:**
- If match found: set `messages.rfq_id`, set `routing_status = 'attached'`
- If new RFQ: create RFQ row, set `routing_status = 'new_rfq'`, trigger extraction
- If ambiguous: create `review_queue` entry, set `routing_status = 'needs_review'`

**Acceptance Criteria (#13):**
- Deterministic reply matches attach automatically
- Non-deterministic messages are scored against active RFQs
- Ambiguous matches do NOT auto-attach silently
- Match reason is stored for auditability

---

## 4. Quote Sheet Generator

**Purpose:** Turn a complete RFQ into a structured format suitable for sending to carriers.

**Input:** Complete RFQ record (all required fields present)

**Output:** JSON or structured data with:
- Lane details (origin → destination)
- Equipment type and count
- Commodity and weight
- Special requirements
- Pickup/delivery dates

**Acceptance Criteria (#16):**
- A sample inbound email produces a usable structured sheet
- Output contains the fields the broker needs to review or send onward
- Output is stable enough for demo use

---

## 5–10. Carrier Loop Agents (Phase 9)

These agents will be fully specified when Phase 9 work begins. Placeholder contracts:

### 5. Carrier Distribution (#32)
- **In:** Approved RFQ + carrier list → **Out:** Per-carrier personalized emails sent

### 6. Carrier Response Parser (#33)
- **In:** Inbound carrier email → **Out:** Structured `carrier_bids` row

### 7. Bid Comparison (#34)
- **In:** Multiple `carrier_bids` for one RFQ → **Out:** Ranked list with reasons

### 8. Pricing Engine (#35)
- **In:** Selected bid + margin rules → **Out:** Final customer price

### 9. Customer Quote (#36)
- **In:** Priced RFQ → **Out:** Branded quote email (via approval pipeline)

---

## Cross-Cutting Rules (All Agents)

1. **Every LLM call writes to `agent_calls`** with prompt, provider, model, tokens, cost, duration (C4, C5). All calls go through the provider abstraction layer (`backend/llm/`).
2. **Every agent run writes to `agent_runs`** with start/end, status, cost rollup (NFR-OB-2)
3. **No agent sends outbound email directly** — all outbound goes through the `approvals` table (C2)
4. **Low-confidence fields escalate to Needs Review** — threshold 0.90 default (FR-AG-2, FR-AG-3)
5. **Agents only run for enabled workflows** — worker checks `workflows.enabled` before dispatch (C1)
6. **All agents write audit_events** for every meaningful action (C4)

## References

- Requirements: [REQUIREMENTS.md §6.3](https://github.com/cg0296/golteris-ai-platform/blob/master/REQUIREMENTS.md)
- Workflow: [`planning/workflow.md`](https://github.com/cg0296/golteris-ai-platform/blob/master/planning/workflow.md)
