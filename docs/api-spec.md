# API Specification — ServiceNow Analytics Backend

Base URL: `http://localhost:8080` (dev) / `http://backend:8080` (Docker Compose)
API prefix: `/api/v1/analytics`
All responses: `Content-Type: application/json`
All requests: read-only (`GET` only, no auth required from frontend)

---

## Common Types

### `GroupCount`

```json
{
  "label": "string",   // The grouped value (e.g. "Open", "2024-03", "High")
  "count": 42          // Number of records in this group
}
```

### `TableSummary`

```json
{
  "table":   "incident",
  "total":   500,
  "summary": [ GroupCount, ... ],   // distribution by primary field
  "trend":   [ GroupCount, ... ],   // monthly creation counts (YYYY-MM)
  "records": [ { "field": "value", ... }, ... ]  // first 50 raw records
}
```

### `SnowRecord` (within `records` array)

A flat `Map<String, Object>`. Reference fields are expanded to nested objects:

```json
{
  "sys_id":       "abc123",
  "state":        "Open",
  "priority":     "2 - High",
  "category":     "Software",
  "sys_created_on": "2024-03-15 10:22:00",
  "opened_by": {
    "value":         "user_sys_id",
    "display_value": "John Smith"
  }
}
```

Field presence depends on the table's key field set (see ADR-001).

---

## Endpoints

---

### `GET /api/v1/analytics/tables`

Returns the list of supported SNOW table names.

**Request**: no parameters

**Response `200 OK`**:
```json
[
  "incident",
  "problem",
  "change_request",
  "sc_request",
  "sc_req_item",
  "task",
  "cmdb_ci",
  "sys_user",
  "kb_knowledge",
  "syslog"
]
```

---

### `GET /api/v1/analytics/{table}`

Returns the full analytics payload for a table: record count, status distribution,
monthly trend, and a sample of raw records.

**Path parameters**:

| Name | Type | Description |
|---|---|---|
| `table` | string | One of the supported table names (see `/tables`) |

**Response `200 OK`** — `TableSummary`:
```json
{
  "table": "incident",
  "total": 487,
  "summary": [
    { "label": "Open",        "count": 210 },
    { "label": "In Progress", "count": 145 },
    { "label": "Resolved",    "count": 89  },
    { "label": "Closed",      "count": 43  }
  ],
  "trend": [
    { "label": "2024-01", "count": 38 },
    { "label": "2024-02", "count": 52 },
    { "label": "2024-03", "count": 61 }
  ],
  "records": [
    {
      "state":    "Open",
      "priority": "2 - High",
      "category": "Software",
      "opened_by": { "value": "abc", "display_value": "Jane Doe" },
      "sys_created_on": "2024-03-15 10:22:00"
    }
  ]
}
```

**Error responses**:

| Status | Condition |
|---|---|
| `400 Bad Request` | Unknown table name |
| `502 Bad Gateway` | SNOW API returned non-2xx |
| `504 Gateway Timeout` | SNOW API did not respond in time |

---

### `GET /api/v1/analytics/{table}/summary`

Returns only the status/state distribution for a table. Use this endpoint when
rendering a bar chart without needing trend or raw record data.

**Path parameters**:

| Name | Type | Description |
|---|---|---|
| `table` | string | One of the supported table names |

**Response `200 OK`** — `GroupCount[]`:
```json
[
  { "label": "Open",     "count": 210 },
  { "label": "Resolved", "count": 89  },
  { "label": "Closed",   "count": 43  }
]
```

The `label` value corresponds to the group-by field for each table:

| Table | Group-by field |
|---|---|
| `incident`, `problem`, `change_request`, `sc_request`, `sc_req_item`, `task` | `state` |
| `cmdb_ci` | `operational_status` |
| `sys_user` | `active` |
| `kb_knowledge` | `workflow_state` |
| `syslog` | `level` |

**Error responses**: same as `/{table}`.

---

### `GET /api/v1/analytics/{table}/trend`

Returns monthly creation counts for a table, sorted chronologically. Use this endpoint
when rendering a line/area chart showing volume over time.

**Path parameters**:

| Name | Type | Description |
|---|---|---|
| `table` | string | One of the supported table names |

**Response `200 OK`** — `GroupCount[]`:
```json
[
  { "label": "2024-01", "count": 38 },
  { "label": "2024-02", "count": 52 },
  { "label": "2024-03", "count": 61 },
  { "label": "unknown", "count":  3 }
]
```

`label` is `YYYY-MM` (first 7 characters of `sys_created_on`). Records with a missing
or malformed date appear under the label `"unknown"`.

**Error responses**: same as `/{table}`.

---

### `GET /api/v1/analytics/{table}/records`

Returns raw SNOW records for a table with a configurable row limit.
Use this endpoint to populate a data grid or table view.

**Path parameters**:

| Name | Type | Description |
|---|---|---|
| `table` | string | One of the supported table names |

**Query parameters**:

| Name | Type | Default | Description |
|---|---|---|---|
| `limit` | integer | `50` | Maximum number of records to return (1–500) |

**Response `200 OK`** — `SnowRecord[]`:
```json
[
  {
    "state":         "Open",
    "priority":      "2 - High",
    "category":      "Software",
    "sys_created_on":"2024-03-15 10:22:00",
    "opened_by": {
      "value":         "abc123",
      "display_value": "Jane Doe"
    }
  },
  {
    "state":         "Closed",
    "priority":      "4 - Low",
    "category":      "Network",
    "sys_created_on":"2024-03-16 09:00:00",
    "opened_by": {
      "value":         "xyz789",
      "display_value": "Bob Smith"
    }
  }
]
```

Fields present in each record vary by table (see table key-fields in ADR-001).
All values are strings or nested `{value, display_value}` objects.

**Error responses**: same as `/{table}`.

---

## CORS Policy

The backend allows cross-origin requests from:

| Origin | Use case |
|---|---|
| `http://localhost:5173` | Vite dev server |
| `http://localhost:80` | Nginx / production-like local |
| `http://frontend` | Docker Compose service-to-service name |

Allowed methods: `GET`, `POST`, `OPTIONS`

---

## Frontend Integration Notes

### TypeScript type definitions

Frontend-dev should define these types in `src/types/api.ts`:

```typescript
export interface GroupCount {
  label: string;
  count: number;
}

export interface SnowRecord {
  [field: string]: string | { value: string; display_value: string };
}

export interface TableSummary {
  table:   string;
  total:   number;
  summary: GroupCount[];
  trend:   GroupCount[];
  records: SnowRecord[];
}
```

### Recharts mapping

`summary` → `<BarChart data={summary}><Bar dataKey="count" /></BarChart>`
`trend`   → `<LineChart data={trend}><Line dataKey="count" /></LineChart>`

X-axis `dataKey` should be `"label"` for both charts.

### Suggested API client (src/api/analyticsApi.ts)

```typescript
const BASE = '/api/v1/analytics';

export const getTables  = (): Promise<string[]>      => fetch(`${BASE}/tables`).then(r => r.json());
export const getSummary = (t: string): Promise<GroupCount[]>    => fetch(`${BASE}/${t}/summary`).then(r => r.json());
export const getTrend   = (t: string): Promise<GroupCount[]>    => fetch(`${BASE}/${t}/trend`).then(r => r.json());
export const getRecords = (t: string, limit = 50): Promise<SnowRecord[]> =>
  fetch(`${BASE}/${t}/records?limit=${limit}`).then(r => r.json());
export const getFull    = (t: string): Promise<TableSummary>    => fetch(`${BASE}/${t}`).then(r => r.json());
```

---

## Health Check

Spring Boot Actuator exposes:

```
GET /actuator/health   →  { "status": "UP" }
```

Use this for Docker Compose `healthcheck` and liveness probes.
