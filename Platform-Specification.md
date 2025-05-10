# Vulnerability & Patch Management Metrics Platform – Specification

*Version 0.1 – 10 May 2025*

---

## 1  Purpose
Provide a centrally managed service that:
1. Ingests vulnerability & patch data (initially from Nessus) on a schedule.
2. Calculates a standard set of risk-focused metrics defined in a declarative YAML DSL.
3. Stores metric snapshots for reporting.
4. Exposes an API that is equally consumable by the in-house web UI **and** client BI tools (Power BI, Tableau, etc.).
5. Supports multi-framework mapping (CIS v8.1, ISO 27001/2 2022, APRA CPS 234, NIST CSF, Australian ISM + Essential Eight) so each metric's compliance relevance is explicit.

## 2  Scope / Objectives
* **MVP** covers one data source (Nessus), one tenant, read-only BI integration.
* Provide **daily** metric snapshots for SecOps; **monthly/quarterly** aggregates for governance audiences.
* Zero manual SQL: all metric logic lives in version-controlled YAML definitions.
* Deployment target: Kubernetes (preferred) or containerised Docker Compose for POC.

## 3  Personas & Stakeholders
| Persona | Need | Consumes via |
|---------|------|--------------|
| **Security Operations** | Near-real-time dashboards (open criticals, KEV backlog) | Web UI, JSON API |
| **Patch Teams** | Lists of assets & deadlines | Web UI |
| **Risk Committee / Board** | Quarterly scorecards, trend lines | Power BI CSV/OData feeds |
| **Developers** | Modify metric definitions, onboard data sources | Admin UI / Git + CI |

## 4  Functional Requirements
### 4.1 Data Ingestion
* **Collector Service** pulls Nessus REST API every 6 h.
* Normalises to `Asset` & `Vulnerability` tables (PostgreSQL).
* Deduplicates on `plugin_id` + `asset_id`.

### 4.2 Metric Calculation Engine
* Runs after each ingest.
* Loads active `MetricDefinition`s (YAML in DB / Git).
* Executes SQL/DSL, writes `MetricSnapshot` rows.
* Supports daily, weekly, monthly, quarterly grains.

### 4.3 Metric Definition Management
* Admin UI or CLI to create/modify definitions.
* Version field (`int`) auto-incremented on change.
* Definition schema (YAML keys):
```yaml
slug: mttr
name: Mean Time to Remediate
description: >
  Average number of days between detection and closure
  of vulnerabilities, measured per severity band.
unit: days
targets:
  critical: 7
  high: 14
audiences: [secops, risk_committee]
framework_map:
  CISv8.1: "IG2-7.2"
  ISO27002: "8.8"
  Essential8: "Patch Management – ML3"
calculation:
  source: vulnerabilities
  filters:
    status: closed
    severity: [critical, high]
  sql: |
    SELECT AVG(date_part('day', closed_at - first_seen))
    FROM vulnerabilities
    WHERE severity IN %(severity)s
```

### 4.4 API Layer (v1)
* Django REST Framework (DRF) with dual renderers: JSON **(default)**, CSV (`?format=csv`).
* OData v4 endpoint for live DirectQuery (`/odata/`).
* Endpoint summary:

| Path | Method | Purpose |
|------|--------|---------|
| `/api/v1/assets/` | GET | List, filter, paginate assets |
| `/api/v1/vulnerabilities/` | GET | Query open/closed vulns |
| `/api/v1/metric-definitions/` | GET | Retrieve metadata catalogue |
| `/api/v1/metrics/` | GET | Latest snapshots w/ filters |
| `/api/v1/metrics/<slug>/trend/` | GET | Time-series for charting |

Common query params: `severity`, `status`, `audience`, `period`, `format`, `csv_delimiter`.

### 4.5 Authentication & Authorisation
* JWT bearer tokens for web app.
* Read-only API keys (header X-API-Key) for BI clients.
* RBAC roles: `board`, `risk_committee`, `secops`, `patch_team`, `owner`, `admin`.

### 4.6 Front-End (out-of-scope for this spec)
* React + Tailwind PWA to consume JSON API (spec separate).

## 5  Non-Functional Requirements
* **Performance**: API < 300 ms p95 for common queries (≤ 50 k rows).
* **Scalability**: horizontal Celery workers, DB read replicas optional.
* **Reliability**: 99.9 % uptime; retries for Nessus ingest.
* **Security**: HTTPS only; OWASP Top 10 hardened; DB encryption at rest.
* **Auditing**: log every change to `MetricDefinition` (who/when/what diff).

## 6  Architecture Overview
```mermaid
graph TD
    subgraph Ingestion
        Nessus -->|REST| Collector[Nessus Collector]
    end
    Collector --> Postgres[(Core DB)]
    MetricEngine[Metric Calc Engine] --> Postgres
    Postgres --> DRFAPI[REST/OData API]
    DRFAPI -->|JSON| WebUI[React Front-End]
    DRFAPI -->|CSV/OData| PowerBI[Client BI Tools]
```

## 7  Data Model (ER Diagram)

### Entity-Relationship Diagram
```mermaid
erDiagram
    Asset {
        int id PK
        string hostname
        string ip
        int owner_id FK
        string criticality
    }
    Vulnerability {
        int id PK
        int plugin_id
        int asset_id FK
        float cvss
        string severity
        date first_seen
        date last_seen
        string status
    }
    MetricDefinition {
        int id PK
        string slug
        string name
        string description
        string category
        string unit
    }
    MetricSnapshot {
        int id PK
        int metric_id FK
        date period_start
        date period_end
        string granularity
        numeric value
    }
    CollectorRun {
        int id PK
        timestamp started_at
        timestamp finished_at
        string status
    }

    Asset ||--o{ Vulnerability : "has"
    MetricDefinition ||--o{ MetricSnapshot : "has"
    Vulnerability }o--|| Asset : "belongs to"
```

### Data Model Relationships Explained
- **Asset**: Represents a host or endpoint. Each asset can have multiple vulnerabilities.
- **Vulnerability**: Linked to a single asset (`asset_id`). Contains details about the vulnerability, including severity, status, and whether it is known to be exploited (KEV).
- **MetricDefinition**: Stores the definition and configuration for each metric, including calculation logic, targets, and framework mappings. Each metric has a unique slug.
- **MetricSnapshot**: Stores the calculated value of a metric for a given period. Each snapshot references a `MetricDefinition` (`metric_id`). Snapshots may also include breakdowns by asset or other dimensions (in `json_breakdown`).
- **CollectorRun**: Records each data ingestion run, including start/finish times and status. Used for auditing and troubleshooting.

#### Key Relationships
- An **Asset** can have many **Vulnerabilities** (one-to-many).
- Each **Vulnerability** belongs to one **Asset** (many-to-one).
- Each **MetricDefinition** can have many **MetricSnapshots** (one-to-many).
- Each **MetricSnapshot** is for one **MetricDefinition** (many-to-one).
- **CollectorRun** is independent but may be referenced in logs or for operational monitoring.

This model supports extensibility (e.g., adding new metrics, assets, or vulnerability sources) and is designed for efficient querying and reporting.

### Data Retention Strategy

To optimize database performance and storage while maintaining all necessary historical data, the following data retention approach will be implemented:

#### Vulnerability Data Retention

1. **Retain in primary Vulnerability table**:
   - All current open vulnerabilities (regardless of age)
   - Recently closed vulnerabilities (last 90 days)
   - Critical and high severity closed vulnerabilities (last 180 days)
   - Essential lifecycle timestamps (first_seen, last_seen, closed_at)

2. **Archive to summary storage**:
   - Closed medium/low vulnerabilities older than 90 days
   - Move to Vulnerability_Archive table with minimal context data
   - Implement monthly purge process for archived data older than 1 year

3. **Additional tables needed**:
   ```mermaid
   erDiagram
       Vulnerability_Archive {
           int id PK
           int original_vuln_id FK
           int asset_id FK
           string plugin_id
           string severity
           date first_seen
           date closed_at
           timestamp archived_at
       }
   ```

4. **Implementation approach**:
   - Automated monthly archiving task using Celery
   - Database partitioning for Vulnerability table (by quarter)
   - Summary-only storage of aged vulnerability data:
     ```sql
     INSERT INTO vulnerability_archive 
     SELECT id, id as original_vuln_id, asset_id, plugin_id, severity, 
            first_seen, closed_at, CURRENT_TIMESTAMP
     FROM vulnerability 
     WHERE status = 'closed' 
       AND severity IN ('medium', 'low')
       AND closed_at < NOW() - INTERVAL '90 days';
     
     DELETE FROM vulnerability
     WHERE status = 'closed' 
       AND severity IN ('medium', 'low')
       AND closed_at < NOW() - INTERVAL '90 days';
     ```

#### Metric Data Preservation

Since MetricSnapshot records contain the distilled analysis of vulnerability data, they serve as the historical record for reporting purposes:

1. **Complete retention of MetricSnapshot data**:
   - All metric snapshots preserved indefinitely (or per data retention policy)
   - Enables full historical reporting without keeping all raw vulnerability data
   - Supports comparison, trending, and compliance reporting

2. **Snapshot granularity optimizations**:
   - Daily snapshots: Retain for 90 days
   - Weekly snapshots: Retain for 1 year
   - Monthly/quarterly snapshots: Retain indefinitely

This approach ensures compliance with requirements for historical trending while significantly reducing database size and improving query performance on the active Vulnerability table.

## 8  Collector Implementation Details
* Management command `collect_nessus --since <timestamp>`
* Tenable API pagination handled with cursor.
* On completion, triggers Celery task `calculate_metrics`.
* Failure modes: retry 3× exponential back-off; alert via Opsgenie.

## 9  Deployment
* **Docker images**: `web`, `worker`, `beat`, `postgres`, `redis`.
* Helm chart for K8s with HorizontalPodAutoscaler on `worker`.
* Secrets via Kubernetes `ExternalSecrets` → AWS Secrets Manager.

## 10  Logging & Monitoring
* Structured JSON logs → Loki.
* Metrics: Prometheus exporter (ingest latency, calc time, API p95).
* Alerts: critical KEV backlog > 0 for 48 h triggers PagerDuty.

## 11  Testing & QA
| Layer | Tests |
|-------|-------|
| Python | PyTest unit + integration |
| Metric formulas | YAML fixtures vs expected result snapshots |
| API | Postman/Newman CI collection |
| Security | Bandit + OWASP Zap baseline in CI |

## 12  CI/CD
* GitHub Actions → flake8, black, PyTest, Docker build.
* Tag → push to GitHub Container Registry; Helm chart update.
* Staging environment auto-deployed; prod via manual approval.

## 13  Risks & Mitigations
| Risk | Impact | Mitigation |
|------|--------|------------|
| Nessus API rate limits | Delays data ingest | Caching + staggered schedules |
| Metric SQL errors at runtime | Missing snapshots | Validate SQL on definition save; roll back version |
| YAML config drift | Broken calculations | Definitions in Git with PR review; CI schema lint |

## 14  Future Enhancements
* **Multi-tenant** support (tenant_id FK in all tables).
* **GraphQL** façade (`/api/graphql`) for flexible front-end queries.
* **Additional data sources**: Qualys, Rapid7, Jira (patch tickets).
* **Event streaming** to Kafka for near-real-time metric updates.

## 15  Acceptance Criteria (MVP)
1. Collector ingests Nessus data for at least 10 k assets in < 30 min.
2. Metric engine produces daily MTTR, KEV compliance, open criticals metrics.
3. `/api/v1/metrics/?format=csv` returns valid CSV and loads in Power BI Web connector without manual tweaks.
4. Admin creates a new metric via YAML, pushes to Git → CI passes → snapshot appears next run.
5. All endpoints secured with JWT/API key; unauthenticated requests rejected.
6. Unit test coverage ≥ 80 % on calculation engine.

---
## 16  Metric Library & Framework Mappings
The following baseline metrics MUST be included in the MVP.  Each metric has a canonical **slug** that will be referenced in YAML definitions, API responses and dashboards.

| Slug | Display Name | Category | Unit | Primary Audience | Default Grain | Default Targets | Framework Mappings |
|------|--------------|----------|------|------------------|---------------|-----------------|---------------------|
| `scan_coverage` | Asset Scan Coverage % | exposure | % | SecOps, Risk Committee | Monthly | ≥ 98 % | CIS 7.1, ISO27002 8.8, CPS 234 s20, NIST DE.CM-8, ISM VULN.MGMT, Essential 8 Patch Apps |
| `scan_cadence` | Scan Cadence Compliance % | exposure | % | SecOps | Weekly | ≥ 95 % | CIS 7.1, ISO27002 8.8, NIST DE.CM-8 |
| `open_vulns` | Total Open Vulns | exposure | count | SecOps | Daily | ↓ QoQ | CIS 7.2, ISO27002 8.8 |
| `open_crit_vulns` | Open Critical Vulns | exposure | count | Board, Risk Comm. | Weekly | 0 outside SLA | CIS 7.2, ISO27002 8.8, Essential 8 ML3 |
| `external_crit_vulns` | Internet-Facing Critical Vulns | exposure | count | CISO | Daily | 0 | NIST PR.AC-5 |
| `vuln_avg_age` | Avg Vuln Age (days) | exposure | days | SecOps | Monthly | ↓ MoM | ISO27002 8.8 |
| `unsupported_assets` | Unsupported / EOL Assets | exposure | count | CIO, Risk Comm. | Quarterly | ↓ QoQ | CIS 1/2, ISO27002 5.10 |
| `mttr` | Mean Time to Remediate | remediation | days | SecOps | Monthly | Crit ≤ 7 d, High ≤ 14 d | CIS 7.2, ISO27002 8.8, Essential 8 |
| `sla_compliance` | SLA Compliance % | remediation | % | Patch Teams | Monthly | ≥ 95 % | ISO27002 8.8, CPS 234 |
| `closure_ratio` | Vuln Closure Ratio | remediation | ratio | CISO | Monthly | > 1 | CIS 7.3 |
| `patch_success` | Patch Success Rate | remediation | % | Patch Teams | Monthly | ≥ 98 % | NIST PR.IP-11 |
| `recurrence_rate` | Vulnerability Recurrence % | remediation | % | SecOps | Monthly | < 5 % | CIS 4.1, NIST PR.MA-1 |
| `kev_backlog` | Known Exploited Vuln Backlog | risk | count | CISO, Board | Daily | 0 | CIS 7.2, ISO27002 5.7, NIST RS.MI-3 |
| `kev_compliance` | KEV Compliance % | risk | % | CISO | Weekly | ≥ 95 % | same as above |
| `risk_index` | Overall Vulnerability Risk Score | risk | index | Board | Quarterly | ↓ QoQ | ISO27005, CPS 234 |

#### YAML stub for one metric (`scan_coverage`)
```yaml
slug: scan_coverage
name: Asset Scan Coverage %
category: exposure
unit: percent
audiences: [secops, risk_committee]
targets:
  default: 98
framework_map:
  CISv8.1: "7.1"
  ISO27002: "8.8"
  CPS234: "s20"
  NIST_CSF: "DE.CM-8"
calculation:
  source: asset_scan_view
  sql: |
    SELECT 100.0 * COUNT(DISTINCT asset_id) / (SELECT COUNT(*) FROM asset_inventory)
    FROM latest_scan_results
```

## 17  UI / UX Specifications
### 17.1 Web Dashboard (React PWA)
#### Global Layout
* **Top nav** with role switcher (Board, Risk Comm, SecOps, Patch Team, Owner).
* **Left sidebar** filters (business unit, environment, region).
* **Main canvas** responsive grid (`grid-cols-12`).

#### Dashboard Views
| Role | Default Landing Widgets |
|------|-------------------------|
| Board | KPI cards: `open_crit_vulns`, `kev_backlog`, `risk_index`; trend line `risk_index` last 4 quarters; donut `kev_backlog` by business unit |
| Risk Committee | Table top-10 overdue critical vulns; `sla_compliance` gauge; MTTR sparkline; EOL asset list |
| SecOps | Real-time table newest vulns (auto-refresh 60 s); bar `open_vulns` by severity; stacked area `closure_ratio` 30-day; line `patch_success` last 6 cycles |
| Patch Team | Kanban (Backlog→In Progress→Done) from `/vulnerabilities/`; KPI `sla_compliance`; list upcoming patch windows |
| Owner | Asset list they own with current `open_vulns`; timeline `mttr` for their systems |

#### Charting Guidelines
* Recharts; avoid 3-D.
* Palette: red (critical), amber (high).
* Tooltip shows value, target, delta.
* Widget config pulled from `/metric-definitions/`.

#### Interactivity
* KPI click → modal with DataGrid + CSV export.
* Global date picker via URL (`?from=&to=`).
* Real-time widgets via SSE `/api/v1/stream/metrics/`.

### 17.2 Power BI Template App
* **Connection**: OData `https://<host>/odata/`.
* **Dataset tables**: `MetricSnapshot`, `MetricDefinition`, `Vulnerability`, `Asset`.
* **Measures (DAX)**:
  * `MTTR_days := AVERAGE(MetricSnapshot[value])` where `metric_slug = "mttr"`
  * `KEV_Backlog := CALCULATE(SUM(MetricSnapshot[value]), MetricDefinition[slug] = "kev_backlog")`
* **Report Pages**:
  1. **Exec Overview** – cards `open_crit_vulns`, `kev_backlog`; KPI `risk_index` vs last quarter; area trend.
  2. **Remediation Ops** – bar `closure_ratio`; table worst asset groups.
  3. **Compliance Map** – matrix metric vs framework with conditional formatting.
* **Parameters**: `pAudience`, `pDateFrom`, `pDateTo` global filters.
* **Theme**: JSON theme; font Inter.
* **Refresh**: DirectQuery for ≤1 M rows else Import with 3× daily refresh.

> Dev Notes: UI widgets reference metrics via `slug`. Adding a new metric auto-lists it in widget picker.

---

## 18 Implementation Guide

This section provides additional technical details to assist the development team in implementing the application.

### 18.1 Technology Stack

| Component | Technology | Version | Notes |
|-----------|------------|---------|-------|
| **Backend** | Django / Django REST Framework | 4.2+ | Core API and business logic |
| **Database** | PostgreSQL | 15+ | Production database with JSONB support |
| **Cache** | Redis | 7+ | For API caching and Celery broker |
| **Task Queue** | Celery | 5+ | Async task processing (metric calculations) |
| **Frontend** | React | 18+ | With TypeScript and Tailwind CSS |
| **State Management** | Redux Toolkit | 1.9+ | Application state management |
| **Charting** | Recharts | 2.5+ | Data visualization components |
| **Authentication** | Django REST Auth + JWT | - | User authentication |
| **API Spec** | OpenAPI 3.0 | - | API documentation |
| **Containerization** | Docker | - | Development and production environments |
| **Orchestration** | Kubernetes / Helm | - | Production deployment |

### 18.2 Development Environment Setup

```yaml
# docker-compose.yml for local development
version: '3.8'

services:
  db:
    image: postgres:15
    environment:
      - POSTGRES_DB=vulnmetrics
      - POSTGRES_USER=vulnmetrics
      - POSTGRES_PASSWORD=devpassword
    volumes:
      - postgres_data:/var/lib/postgresql/data/
    ports:
      - "5432:5432"

  redis:
    image: redis:7
    ports:
      - "6379:6379"

  web:
    build: 
      context: ./backend
    command: python manage.py runserver 0.0.0.0:8000
    volumes:
      - ./backend:/app
    ports:
      - "8000:8000"
    depends_on:
      - db
      - redis
    environment:
      - DATABASE_URL=postgres://vulnmetrics:devpassword@db:5432/vulnmetrics
      - REDIS_URL=redis://redis:6379/0
      - DEBUG=True
      - SECRET_KEY=devsecretkey
      - ALLOWED_HOSTS=localhost,127.0.0.1

  worker:
    build:
      context: ./backend
    command: celery -A vulnmetrics worker -l info
    volumes:
      - ./backend:/app
    depends_on:
      - web
      - redis
    environment:
      - DATABASE_URL=postgres://vulnmetrics:devpassword@db:5432/vulnmetrics
      - REDIS_URL=redis://redis:6379/0

  beat:
    build:
      context: ./backend
    command: celery -A vulnmetrics beat -l info
    volumes:
      - ./backend:/app
    depends_on:
      - web
      - redis
    environment:
      - DATABASE_URL=postgres://vulnmetrics:devpassword@db:5432/vulnmetrics
      - REDIS_URL=redis://redis:6379/0

  frontend:
    build:
      context: ./frontend
    command: npm start
    volumes:
      - ./frontend:/app
      - node_modules:/app/node_modules
    ports:
      - "3000:3000"
    environment:
      - REACT_APP_API_URL=http://localhost:8000/api/v1
    depends_on:
      - web

volumes:
  postgres_data:
  node_modules:
```

### 18.3 Database Migration Strategy

1. Initial schema creation with Django migrations:
```bash
python manage.py makemigrations core metrics collector
python manage.py migrate
```

2. Data seeding for development:
```bash
python manage.py loaddata initial_metric_definitions
python manage.py seed_test_data --assets 100 --vulns 500
```

3. Production migration strategy:
   - Use Django migrations for schema changes
   - Database backups before migrations
   - Zero-downtime migrations for schema changes using pg_repack
   - Migration applied in CI/CD pipeline with rollback plan

### 18.4 API Contracts

#### Asset API
```
GET /api/v1/assets/
```
Parameters:
- `hostname` (filter by hostname, supports wildcards)
- `ip` (filter by IP address)
- `owner_id` (filter by owner)
- `criticality` (filter by criticality level)
- `tags` (filter by tags)
- `page`, `page_size` (pagination)

Response:
```json
{
  "count": 125,
  "next": "http://example.com/api/v1/assets/?page=2",
  "previous": null,
  "results": [
    {
      "id": 1,
      "hostname": "web-server-01.example.com",
      "ip": "10.0.0.1",
      "owner": {
        "id": 3,
        "name": "Web Team"
      },
      "criticality": "high",
      "tags": {
        "environment": "production",
        "region": "us-east",
        "category": "web-server"
      },
      "vulnerability_count": 7,
      "last_scan": "2025-05-01T14:30:00Z"
    },
    // ... more assets
  ]
}
```

#### Vulnerability API
```
GET /api/v1/vulnerabilities/
```
Parameters:
- `asset_id` (filter by asset)
- `severity` (filter by severity: critical, high, medium, low)
- `status` (filter by status: open, closed, in_progress)
- `kev` (filter by Known Exploited Vulnerability, boolean)
- `first_seen_after`, `first_seen_before` (filter by detection date)
- `page`, `page_size` (pagination)

Response:
```json
{
  "count": 500,
  "next": "http://example.com/api/v1/vulnerabilities/?page=2",
  "previous": null,
  "results": [
    {
      "id": 42,
      "plugin_id": "CVE-2025-1234",
      "asset": {
        "id": 1,
        "hostname": "web-server-01.example.com"
      },
      "cvss": 9.8,
      "severity": "critical",
      "first_seen": "2025-05-01T12:00:00Z",
      "last_seen": "2025-05-02T12:00:00Z",
      "status": "open",
      "exploit_available": true,
      "kev": true,
      "description": "Remote code execution vulnerability in OpenSSL",
      "remediation": "Update to OpenSSL version 3.2.1 or later"
    },
    // ... more vulnerabilities
  ]
}
```

#### Metrics API
```
GET /api/v1/metrics/
```
Parameters:
- `slug` (filter by metric slug)
- `category` (filter by category: exposure, remediation, risk)
- `period_start`, `period_end` (filter by time period)
- `granularity` (daily, weekly, monthly, quarterly)
- `audience` (filter by target audience)
- `format` (json, csv)

Response:
```json
{
  "count": 15,
  "results": [
    {
      "slug": "open_crit_vulns",
      "name": "Open Critical Vulnerabilities",
      "value": 12,
      "period_start": "2025-05-01T00:00:00Z",
      "period_end": "2025-05-08T00:00:00Z",
      "granularity": "weekly",
      "target": 0,
      "trend": "+5 from previous period",
      "breakdown": {
        "by_business_unit": [
          {"name": "Engineering", "value": 7},
          {"name": "Marketing", "value": 3},
          {"name": "Operations", "value": 2}
        ]
      },
      "collected_at": "2025-05-08T12:00:00Z"
    },
    // ... more metrics
  ]
}
```

```
GET /api/v1/metrics/<slug>/trend/
```
Parameters:
- `period_start`, `period_end` (filter by time period)
- `granularity` (daily, weekly, monthly, quarterly)

Response:
```json
{
  "slug": "open_crit_vulns",
  "name": "Open Critical Vulnerabilities",
  "points": [
    {"period_start": "2025-04-01T00:00:00Z", "period_end": "2025-04-07T23:59:59Z", "value": 7},
    {"period_start": "2025-04-08T00:00:00Z", "period_end": "2025-04-14T23:59:59Z", "value": 10},
    {"period_start": "2025-04-15T00:00:00Z", "period_end": "2025-04-21T23:59:59Z", "value": 8},
    {"period_start": "2025-04-22T00:00:00Z", "period_end": "2025-04-28T23:59:59Z", "value": 15},
    {"period_start": "2025-04-29T00:00:00Z", "period_end": "2025-05-05T23:59:59Z", "value": 12}
  ],
  "target": 0
}
```

### 18.5 Authentication & Authorization Implementation

Authentication is implemented using JWT tokens:

1. Login flow:
```
POST /api/v1/auth/token/
Content-Type: application/json

{
  "username": "user@example.com",
  "password": "password123"
}

Response:
{
  "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
  "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

2. API key generation for BI tools:
```
POST /api/v1/auth/api-key/
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "name": "Power BI Connection",
  "expires_at": "2026-05-10T00:00:00Z"
}

Response:
{
  "id": "f0e9d8c7-b6a5-4321-9876-543210fedcba",
  "key": "vr_f0e9d8c7b6a5432198765432",
  "name": "Power BI Connection",
  "created_at": "2025-05-10T15:30:00Z",
  "expires_at": "2026-05-10T00:00:00Z"
}
```

3. API Key usage:
```
GET /api/v1/metrics/
X-API-Key: vr_f0e9d8c7b6a5432198765432
```

4. RBAC implementation using Django's permissions system:
   - `board` role: read-only access to executive metrics
   - `risk_committee` role: access to compliance and risk metrics
   - `secops` role: full access to vulnerability data and metrics
   - `patch_team` role: access to remediation workflows
   - `owner` role: access to own assets
   - `admin` role: full system access including metric definitions

### 18.6 Nessus Data Collection Implementation

1. Collector service configuration:
```python
# settings.py
NESSUS_CONFIG = {
    'api_url': 'https://nessus.example.com/api/v2',
    'access_key': os.environ.get('NESSUS_ACCESS_KEY'),
    'secret_key': os.environ.get('NESSUS_SECRET_KEY'),
    'verify_ssl': True,
    'page_size': 100,
    'rate_limit': 30,  # requests per minute
}
```

2. Collection task implementation:
```python
# collector/tasks.py
@app.task(bind=True, max_retries=3, default_retry_delay=300)
def collect_nessus_data(self, since=None):
    collector_run = CollectorRun.objects.create(
        started_at=timezone.now(),
        status='running',
        stats={'processed': 0, 'new': 0, 'updated': 0}
    )
    
    try:
        # Initialize Nessus client
        client = NessusClient()
        
        # Set default since timestamp if not provided
        if not since:
            since = timezone.now() - timedelta(days=1)
            
        # Query Nessus for vulnerabilities
        scans = client.get_scans(since=since)
        
        for scan in scans:
            # Process scan results
            process_scan_results(scan, collector_run)
            
        # Update stats and status
        collector_run.status = 'completed'
        collector_run.finished_at = timezone.now()
        collector_run.save()
        
        # Trigger metric calculation
        calculate_metrics.delay()
        
    except Exception as e:
        collector_run.status = 'failed'
        collector_run.finished_at = timezone.now()
        collector_run.stats['error'] = str(e)
        collector_run.save()
        
        # Retry with exponential backoff
        raise self.retry(exc=e)
```

### 18.7 Sample Data

For development purposes, a sample dataset is available with:

- 100 sample assets across different business units and criticality levels
- 500 vulnerabilities with various severities and statuses
- Pre-configured metric definitions for all metrics in section 16
- Sample metric snapshots for the past 90 days

Sample data can be loaded using:
```bash
python manage.py loaddata sample_data
```

### 18.8 Implementation Sequence

The recommended implementation sequence is:

1. **Phase 1: Core Data Model and API (4 weeks)**
   - Set up project structure and development environment
   - Implement database models and migrations
   - Create basic CRUD API endpoints
   - Implement authentication and authorization
   - Add unit and integration tests

2. **Phase 2: Data Collection and Metric Engine (3 weeks)**
   - Implement Nessus data collector
   - Build metric calculation engine
   - Create metric definition management
   - Set up Celery for async tasks
   - Add scheduler for regular collection

3. **Phase 3: API Enhancement and Frontend (4 weeks)**
   - Enhance API with filtering and pagination
   - Implement OData endpoint for BI integration
   - Develop React frontend components
   - Build dashboard views for different personas
   - Create charts and data visualizations

4. **Phase 4: Testing and Deployment (2 weeks)**
   - End-to-end testing
   - Performance testing and optimization
   - Documentation
   - Set up CI/CD pipeline
   - Create Kubernetes deployment configuration

---

