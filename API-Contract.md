# API Contract

> Issue: [#61](https://github.com/cg0296/golteris-ai-platform/issues/61) | Source: [`backend/main.py`](https://github.com/cg0296/golteris-ai-platform/blob/master/backend/main.py)

## Base URL

- **Production:** `https://golteris-web.onrender.com`
- **Local dev:** `http://localhost:8000`
- **API docs (Swagger):** `/docs`

## Authentication

MVP uses a hardcoded demo user. Real auth (email/password or Google OAuth) is deferred to issue #54.

## Endpoints

### System

| Method | Path | Description | Issue |
|---|---|---|---|
| GET | `/health` | Health check — returns `{"status": "ok"}` | #19 |
| GET | `/api` | API version info | #19 |
| GET | `/docs` | Auto-generated Swagger UI | Built-in |

### RFQs

| Method | Path | Description | Issue |
|---|---|---|---|
| GET | `/api/rfqs/active` | All non-closed RFQs with state and next-action | #17 |
| GET | `/api/rfqs` | Full paginated list, supports filter by state and search | #29 |
| GET | `/api/rfqs/:id` | Full RFQ record with messages, timeline, reasoning | #27 |

#### GET `/api/rfqs/active` — Response
```json
{
  "rfqs": [
    {
      "id": 42,
      "customer_name": "Tom",
      "customer_company": "Beltmann",
      "origin": "Dallas, TX",
      "destination": "Atlanta, GA",
      "equipment_type": "Flatbed",
      "truck_count": 3,
      "state": "needs_clarification",
      "next_action": "Send customer follow-up",
      "updated_at": "2026-04-05T10:42:00Z"
    }
  ]
}
```

#### GET `/api/rfqs/:id` — Response
```json
{
  "id": 42,
  "customer_name": "Tom",
  "customer_company": "Beltmann",
  "origin": "Dallas, TX",
  "destination": "Atlanta, GA",
  "equipment_type": "Flatbed",
  "truck_count": 3,
  "commodity": "Steel coils",
  "weight_lbs": 45000,
  "special_requirements": "Tarping required",
  "state": "waiting_on_carriers",
  "confidence_scores": {"origin": 0.95, "destination": 0.92, "commodity": 0.88},
  "created_at": "2026-04-05T10:14:00Z",
  "updated_at": "2026-04-05T10:35:00Z",
  "messages": [...],
  "timeline": [...],
  "agent_reasoning": [...]
}
```

### Approvals (HITL)

| Method | Path | Description | Issue |
|---|---|---|---|
| GET | `/api/approvals/pending` | Needs Review queue | #17 |
| GET | `/api/approvals/:id` | Single approval with draft and context | #26 |
| POST | `/api/approvals/:id/approve` | Mark approved, enqueue send | #26 |
| POST | `/api/approvals/:id/reject` | Mark rejected | #26 |
| POST | `/api/approvals/:id/edit` | Accept edited body, mark approved | #26 |

#### POST `/api/approvals/:id/approve` — Request
```json
{}
```

#### POST `/api/approvals/:id/edit` — Request
```json
{
  "body": "Hi Tom,\n\nEdited reply content here.\n\n— Jillian"
}
```

### Activity

| Method | Path | Description | Issue |
|---|---|---|---|
| GET | `/api/activity/recent` | Filtered event feed (last 20 business-level events) | #17 |

### Messages / Inbox

| Method | Path | Description | Issue |
|---|---|---|---|
| GET | `/api/messages` | All messages with routing status badges | #28 |
| GET | `/api/messages/:id` | Single message with full content | #28 |

### History

| Method | Path | Description | Issue |
|---|---|---|---|
| GET | `/api/history` | Closed RFQs with stats (completed today, avg time to quote, time saved) | #30 |

### Settings / Workflows

| Method | Path | Description | Issue |
|---|---|---|---|
| GET | `/api/workflows` | All workflows with enabled status | #31 |
| PUT | `/api/workflows/:id` | Toggle workflow on/off | #31 |
| POST | `/api/workflows/kill` | Kill switch — disable all workflows | #31 |

### Agent Observability

| Method | Path | Description | Issue |
|---|---|---|---|
| GET | `/api/agent/calls` | Paginated agent calls with filters | #37 |
| GET | `/api/agent/calls/:id` | Single call with full prompt/response | #37 |
| GET | `/api/agent/runs` | Paginated agent runs | #38 |
| GET | `/api/agent/runs/:id` | Single run with child calls | #38 |
| GET | `/api/agent/tasks` | Live task queue (running, queued, waiting, done) | #39 |

## Error Format

All errors return:
```json
{
  "detail": "Human-readable error message"
}
```

| Status | Meaning |
|---|---|
| 200 | Success |
| 400 | Invalid request |
| 404 | Resource not found |
| 422 | Validation error |
| 500 | Server error |

## Polling

The frontend uses React Query to poll endpoints every 10 seconds. No WebSockets in v1.

## References

- Requirements: [REQUIREMENTS.md §6.5](https://github.com/cg0296/golteris-ai-platform/blob/master/REQUIREMENTS.md)
- UX spec: [`planning/product-ux.md`](https://github.com/cg0296/golteris-ai-platform/blob/master/planning/product-ux.md)
