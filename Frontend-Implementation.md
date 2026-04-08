# Frontend Implementation

Current SPA implementation under `frontend/src`.

## Stack

- React 18
- TypeScript
- React Router
- TanStack Query
- Vite

## App Routing

Configured in `frontend/src/main.tsx`.

Routes:

- `/` -> `DashboardPage`
- `/inbox` -> `InboxPage`
- `/rfqs` -> `RfqsPage`
- `/history` -> `HistoryPage`
- `/agent` -> `AgentPage`
- `/settings` -> `SettingsPage`
- `/admin` -> `AdminPage`

If `AuthProvider` has no user, `LoginPage` is shown instead of the route tree.

## Layout

Global layout from `App.tsx`:

- sidebar
- mobile nav
- topbar
- route outlet
- global chat bubble

## Data Fetching

Global query defaults:

- `staleTime: 5000`
- `refetchInterval: 10000`
- `retry: 2`

The app is polling-oriented rather than websocket-driven.

## API Wrapper

`frontend/src/lib/api.ts`:

- base URL is `http://localhost:8001` in dev
- empty string in prod
- exposes `get`, `post`, `patch`, `delete`
- does not automatically attach JWT bearer tokens

## Pages

### Login Page

- sign in form
- create account toggle
- uses `useAuth().login()` and `useAuth().register()`

### Dashboard Page

Sections:

- greeting banner
- KPI strip
- urgent actions list
- active RFQs table
- recent activity feed
- approval modal
- RFQ detail drawer

### Inbox Page

Features:

- search by sender/subject
- routing filter pills
- paginated message table
- click row -> thread modal
- jump from thread modal to RFQ detail drawer

### RFQs Page

Features:

- state filter pills
- search
- pagination
- CSV export
- row click -> RFQ detail drawer

### History Page

Features:

- stat strip
- outcome filters
- period filters
- closed RFQ table

### Agent Page

Tabs:

- Metrics
- Timeline
- Decisions
- Tasks
- Memory
- Schedule
- Chat
- Guidance

Live tabs:

- Metrics
- Timeline
- Decisions
- Tasks
- Memory
- Chat

Static/partial tabs:

- Schedule
- Guidance

### Settings Page

Features:

- workflow toggle cards
- global kill switch
- system status
- email connections
- agent controls
- cost visibility toggle
- reseed and clear actions

### Admin Page

Tabs:

- Process Manager
- Pipeline Tracker

## UX Notes

- desktop-first business dashboard styling
- left nav + topbar shell
- badges for states/statuses
- backend supplies most plain-English labels

## Frontend Gaps

- no automatic auth header injection in shared API wrapper
- schedule tab has no backend API
- guidance tab has no persistence API
