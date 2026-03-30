# ADR-001: ServiceNow Analytics Application Architecture

## Status

Accepted

## Context

The team needs a web application to visualize and analyze data from a ServiceNow (SNOW) instance
(`https://dev311050.service-now.com`). The application must surface insights from 10 SNOW tables:
`incident`, `problem`, `change_request`, `sc_request`, `sc_req_item`, `task`, `cmdb_ci`,
`sys_user`, `kb_knowledge`, and `syslog`.

Requirements:
- Read-only analytics view over SNOW data
- Charts: distribution by status/state, creation trend over time, raw record browsing
- Backend serves as a proxy/aggregation layer; frontend consumes a JSON REST API
- Frontend and backend teams must be able to work in parallel

---

## System Overview

```
┌──────────────────────────────────────────────────────────────────┐
│  Browser (React SPA)                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ TableSelector│  │  ChartPanel  │  │    RecordsTable      │   │
│  │  (sidebar)   │  │ (bar/line)   │  │   (paginated grid)   │   │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘   │
│         └─────────────────┴──────────────────────┘               │
│                      API Client (fetch / axios)                   │
└──────────────────────────┬───────────────────────────────────────┘
                           │ HTTP JSON  (CORS: localhost:5173 / :80)
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│  Spring Boot 3.2 (Java 21)  — backend/:8080                     │
│                                                                   │
│  AnalyticsController  /api/v1/analytics/**                       │
│       │                                                           │
│  AnalyticsService  (in-memory aggregation: group-by, trend)      │
│       │                                                           │
│  SnowClient  (java.net.http.HttpClient, Basic Auth)              │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTPS  /api/now/table/{table}
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  ServiceNow REST Table API                                       │
│  dev311050.service-now.com                                       │
│                                                                   │
│  Tables: incident · problem · change_request · sc_request        │
│          sc_req_item · task · cmdb_ci · sys_user                 │
│          kb_knowledge · syslog                                    │
└──────────────────────────────────────────────────────────────────┘
```

---

## Data Flow Diagram

```
User selects table "incident" in UI
         │
         ▼
React: GET /api/v1/analytics/incident
         │
         ▼
AnalyticsController.full("incident")
         │
         ▼
AnalyticsService.getSummary("incident")
  │  fields = "state,priority,category,opened_by,sys_created_on"
  │  limit  = 500 records fetched from SNOW
         │
         ▼
SnowClient.fetchRecords("incident", fields, 500)
  │  GET https://dev311050.service-now.com/api/now/table/incident
  │      ?sysparm_limit=500
  │      &sysparm_display_value=true
  │      &sysparm_fields=state,priority,category,opened_by,sys_created_on
  │  Authorization: Basic <base64(user:pass)>
         │
         ▼
SNOW returns JSON { "result": [ {...}, ... ] }
         │
         ▼
SnowClient maps each result node → SnowRecord(Map<String, Object>)
  (reference fields expanded to {value, display_value} maps)
         │
         ▼
AnalyticsService aggregates:
  summary  = GROUP BY state, COUNT  (sorted desc by count)
  trend    = GROUP BY sys_created_on[0:7], COUNT (sorted asc by month)
  records  = first 50 raw records
         │
         ▼
Controller returns TableSummary JSON to browser
         │
         ▼
React: renders BarChart (summary), LineChart (trend), DataGrid (records)
```

---

## SNOW Table Access Strategy

**Protocol**: ServiceNow REST Table API (`/api/now/table/{tableName}`)

**Authentication**: HTTP Basic Auth with service account `gv_dev_agent`.
Credentials are injected via environment variables `SNOW_USERNAME` / `SNOW_PASSWORD`
at runtime; the application properties file must not embed credentials in source control.

**Field selection** (`sysparm_fields`): Each table exposes only its analytically relevant
fields rather than all columns. This reduces payload size and avoids over-fetching:

| Table | Key Fields | Group-by Field |
|---|---|---|
| `incident` | state, priority, category, opened_by, sys_created_on | state |
| `problem` | state, major_problem, cmdb_ci, sys_created_on | state |
| `change_request` | type, state, risk, sys_created_on | state |
| `sc_request` | state, price, requested_for, sys_created_on | state |
| `sc_req_item` | state, price, cat_item, sys_created_on | state |
| `task` | state, priority, assigned_to, sys_created_on | state |
| `cmdb_ci` | sys_class_name, operational_status, sys_created_on | operational_status |
| `sys_user` | active, department, location, sys_created_on | active |
| `kb_knowledge` | workflow_state, category, author, sys_created_on | workflow_state |
| `syslog` | level, source, sys_created_on | level |

**Display values** (`sysparm_display_value=true`): SNOW reference fields are returned
as `{value, display_value}` pairs, enabling human-readable labels without additional
lookups.

**Fetch limit**: 500 records per request. Aggregation happens in-process on the backend.
This is acceptable for the current SNOW dev instance scale; a pagination strategy should
be introduced before moving to production instances with large table volumes.

---

## Backend REST Endpoint Design

All endpoints are served under the prefix `/api/v1/analytics`.

### Listing endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/analytics/tables` | List all supported table names |

### Per-table endpoints

| Method | Path | Query Params | Description |
|---|---|---|---|
| `GET` | `/api/v1/analytics/{table}` | — | Full response: total count + summary + trend + first 50 records |
| `GET` | `/api/v1/analytics/{table}/summary` | — | Distribution counts grouped by primary field only |
| `GET` | `/api/v1/analytics/{table}/trend` | — | Monthly creation trend counts only |
| `GET` | `/api/v1/analytics/{table}/records` | `limit` (default 50) | Raw field values for the first N records |

**Rationale for dedicated sub-endpoints** (`/summary`, `/trend`, `/records`):
The full `/{table}` endpoint makes 1 SNOW call and computes all three views from a single
500-record batch. The sub-endpoints re-use the same computation path. Frontend components
that render only a chart (e.g., a trend sparkline in a dashboard overview) should prefer
the narrower endpoints to avoid receiving unnecessary data.

**Error handling convention** (to be implemented by backend-dev):
- `400 Bad Request` — unknown table name
- `502 Bad Gateway` — SNOW API unreachable or returned non-200
- `504 Gateway Timeout` — SNOW API response timeout

---

## Frontend Component Breakdown

```
App
├── Sidebar
│   └── TableSelector          — lists 10 table names; highlights active selection
│
└── MainContent
    ├── PageHeader              — displays selected table name + total record count
    │
    ├── SummaryChart            — BarChart (Recharts) over GroupCount[]
    │   └── data source: GET /{table}/summary
    │
    ├── TrendChart              — LineChart (Recharts) over GroupCount[] by month
    │   └── data source: GET /{table}/trend
    │
    └── RecordsTable            — paginated data grid of raw records
        └── data source: GET /{table}/records?limit=50
```

**State management**: Per-table data is fetched on table selection change. A simple
`useState` + `useEffect` pattern is sufficient given the read-only, non-collaborative
nature of the app. A shared API client module (`src/api/analyticsApi.ts`) should
encapsulate all `fetch` calls, typed against the shapes defined in `docs/api-spec.md`.

**Styling**: Tailwind CSS utility classes. No custom CSS files required.

**Charts library**: Recharts — chosen for native TypeScript support, React composability,
and zero SVG boilerplate.

---

## Considered Options

### Option A: Direct browser-to-SNOW calls

| Pros | Cons |
|---|---|
| Zero backend needed | SNOW blocks cross-origin requests from browsers |
| Simpler deployment | Credentials exposed in frontend bundle |
| | No aggregation layer; SNOW counts via aggregate API would require one call per metric |

**Rejected**: CORS policy and credential exposure make this infeasible.

### Option B: Backend as thin proxy only (no aggregation)

| Pros | Cons |
|---|---|
| Backend is trivial | Frontend must do all grouping/aggregation in JS |
| | Large payload — full table records sent to browser |
| | Recharts receives raw data; frontend code becomes complex |

**Rejected**: Aggregation belongs on the backend where data volume is controlled.

### Option C (Chosen): Backend as aggregation proxy

| Pros | Cons |
|---|---|
| Credentials stay server-side | Additional network hop |
| Aggregated responses — small payloads | In-memory aggregation of 500 records per request |
| Frontend receives chart-ready `GroupCount[]` | Fetch limit (500) is a known ceiling |
| Parallel development via API contract | |

**Accepted**.

### Option D: Introduce a database / caching layer

| Pros | Cons |
|---|---|
| Could support larger datasets | Adds operational complexity (DB, migrations, sync jobs) |
| Enables historical snapshots | Significant over-engineering for a dev-instance analytics tool |

**Deferred** — revisit when production instance data volumes require it.

---

## Technology Choices Rationale

| Component | Technology | Rationale |
|---|---|---|
| Backend language | Java 21 | Team expertise; LTS release; virtual threads (Project Loom) available if needed |
| Backend framework | Spring Boot 3.2 | Industry standard for Java REST services; auto-configuration reduces boilerplate |
| HTTP client (SNOW) | `java.net.http.HttpClient` | Built into Java 11+; no extra dependency; sufficient for synchronous REST calls |
| JSON | Jackson (via Spring Boot) | Default Jackson integration; `JsonNode` for schema-flexible SNOW responses |
| Frontend language | TypeScript | Type safety; catches API shape mismatches at compile time |
| Frontend framework | React 18 | Team expertise; component model maps cleanly to per-table views |
| Charts | Recharts | React-native; composable; TypeScript types; MIT license |
| Styling | Tailwind CSS | Utility-first; no design system required for internal analytics tool |
| Container | Docker (Dockerfile present) | Consistent dev/prod environment; CORS origins include `http://frontend` (container name) |

---

## Consequences

**Accepted trade-offs:**
- Fetching 500 records per table per request is acceptable now but will hit the SNOW API
  rate limiter on large production instances. A caching layer (Redis or in-memory TTL)
  should be added before production use.
- Credentials are stored in `application.properties` as environment variable references
  (`${SNOW_PASSWORD}`). The `.env` file or secrets manager must be used in deployment;
  the raw password must never be committed to source control.
- In-memory aggregation means there is no persistence of analytics state between restarts.

**What this enables:**
- `backend-dev` can implement the endpoints described in `docs/api-spec.md` independently.
- `frontend-dev` can build against the API spec using mock data before the backend is deployed.
- The aggregation logic in `AnalyticsService` can be extended with additional group-by
  fields or time granularities without touching the API surface.

**Future work (not in scope for this ADR):**
- Authentication for the analytics app itself (currently unauthenticated)
- Pagination beyond the 500-record fetch window
- WebSocket or Server-Sent Events for live SNOW incident feeds
- Role-based access control aligned with SNOW ACLs
