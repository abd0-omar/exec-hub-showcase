# System Architecture & Technical Design — Exec Hub

This document summarizes the high-level architecture, data ingestion pipeline, authentication security model, asynchronous AI workflow, and REST API surface of **Exec Hub (PSCS Command Center)**.

---

## 1. End-to-End Architecture

```mermaid
flowchart LR
    U["Leadership User"] --> FE["Next.js 16 Frontend (:3001)"]
    FE -->|"Browser routes, BFF auth routes & API forwarding"| API["Rails 8.1 API (:3000)"]
    API --> PG[("PostgreSQL 16")]
    API --> R[("Redis 7")]
    R --> SQ["Sidekiq"]
    API --> N8N["n8n AI Workflow"]
    N8N -->|"HMAC-signed callback"| API
    DS["Jira Cloud & Google Sheets (Airbyte 24h Sync)"] --> PG
    AA["ActiveAdmin (/admin)"] --> API
```

### Core Architectural Principles
- **Single Source of Truth**: The Rails 8.1 API owns authentication verification, authorization (Pundit RBAC), business-rule computation, and PostgreSQL access.
- **Backend-For-Frontend (BFF) Isolation**: Next.js server route handlers proxy browser API requests and hold `HttpOnly`, `SameSite=Lax`, `Secure` auth cookies so raw tokens are never exposed to client JavaScript.
- **Decoupled Ingestion & Intelligence**: Airbyte handles scheduled data ingestion into PostgreSQL (`24h` sync cadence), and external **n8n** workflows execute LLM analysis asynchronously without blocking HTTP threads.

---

## 2. Data Pipeline & Analytics Layer

```mermaid
flowchart LR
    subgraph Sources["Enterprise Sources"]
        S1["Jira Cloud API"]
        S2["Google Sheets"]
    end

    subgraph AirbyteETL["Airbyte Ingestion"]
        A1["Airbyte Connectors"]
        A2["JSONB Normalization"]
    end

    subgraph PostgresDWH["PostgreSQL 16"]
        T1[("Raw Streams (airbyte_internal)")]
        T2[("Scenic SQL Views (analytics.*)")]
        T3[("Domain Tables (Members, Holidays, Settings)")]
    end

    subgraph Services["Domain Computation Services"]
        C1["EligibleMembersService"]
        C2["MemberWorkingDaysService"]
        C3["BillableFTEsService"]
        C4["TimesheetComplianceService"]
    end

    S1 --> A1
    S2 --> A1
    A1 --> A2
    A2 -->|"24h Sync"| T1
    T1 --> T2
    T2 --> T3
    T3 --> Services
```

1. **Airbyte Scheduled Sync**: Extracts raw Jira worklogs, users, projects, holiday calendars, and roster metadata into PostgreSQL `airbyte_internal` / `public.jira_*` tables.
2. **Scenic SQL Analytics Views**: Transforms raw synced columns into clean, read-only relational views (`analytics.worklogs`, `analytics.jira_accounts`, `analytics.projects`).
3. **Domain Computation Services**:
   - `MemberWorkingDaysService`: Computes exact target working hours deducting national holidays and childcare/maternity reduced-hour periods (7h/day).
   - `BillableFulltimeEmployeesService` & `OperationalHealthService`: Computes billable vs. non-billable utilization, idle bench capacity, and rolled-up Team Health Index scores.
   - `TimesheetComplianceService`: Scores daily/monthly submission compliance, unsubmitted hours, and late-logger counts.

---

## 3. Asynchronous AI Insights Engine (n8n + PostgreSQL)

The AI Insights module uses a **cache-first, non-blocking** architecture backed entirely by PostgreSQL and external n8n workflows — reducing monthly AI spend by **~92%** compared to uncached generation.

```mermaid
sequenceDiagram
    autonumber
    actor Exec as Executive / Browser
    participant FE as Next.js Dashboard
    participant API as Rails API (AiInsightsController)
    participant DB as PostgreSQL
    participant n8n as External n8n Workflow

    Exec->>FE: View Monthly Insights ("Oct 2026")
    FE->>API: GET /api/v1/ai_insights?period=Oct+2026
    API->>DB: Query AiInsight (cache check)

    alt Insights Already Cached
        DB-->>API: Return cached insight records
        API-->>FE: 200 OK (status: "completed", data: [...])
        FE-->>Exec: Render AI Executive Summary
    else Insights Generating or Not Found
        API->>DB: Acquire Run Lock in ai_insight_execution_logs
        API->>n8n: Dispatch Webhook (run_id, period, signed callback_url)
        API-->>FE: 200 OK (meta: { status: "generating" })
        FE-->>Exec: Display Generating State

        Note over n8n: n8n aggregates period metrics, runs LLM prompt, structures output

        n8n->>API: POST /api/v1/ai_insights/callback?run_id=...&sig=...
        API->>API: Verify HMAC Signature (CallbackVerifier)
        API->>DB: Upsert AiInsight rows & mark run SUCCESS
        API-->>n8n: 200 OK

        FE->>API: Poll GET /api/v1/ai_insights?period=Oct+2026
        API->>DB: Fetch cached insight rows
        API-->>FE: 200 OK (status: "completed", data: [...])
        FE-->>Exec: Render AI Summary & Alerts
    end
```

### Reliability & Security Safeguards
1. **DB-Level Concurrency Lock**: A partial unique index on `ai_insight_execution_logs.period` (active while `pending` or `in_progress`) guarantees at most one concurrent generation run per period.
2. **Self-Healing Callback TTL**: Stale `in_progress` runs past `callback_ttl_minutes` are automatically expired so a failed external run never deadlocks a reporting month.
3. **Cryptographic Callback Verification**: `CallbackVerifier` validates the signed `run_id` / `sig` pair via `ActiveSupport::MessageVerifier` before touching any execution log row.
4. **Idempotent Finalization**: Duplicate or late callbacks cannot flip an already-finalized run status.

---

## 4. Security, Authentication & RBAC

### Google Workspace SSO + BFF Proxy
- **Passwordless Google OAuth 2.0**: Restricts login to `@espace.com.eg` accounts verified against the backend user whitelist.
- **HttpOnly BFF Cookies**: Next.js route handlers store and forward session cookies; tokens never live in `localStorage`.
- **Token Rotation & Replay Protection**: Refresh tokens belong to tracked token families; reuse triggers full family revocation.
- **Cross-Tab Idle Timeout & Logout Sync**: Shared activity state across tabs with admin-configurable timeout via ActiveAdmin settings (no redeploy required).

### Role-Based Access Control (Pundit)

| Role | Operational Scope | Access Privileges |
| :--- | :--- | :--- |
| **`ceo` / `cto` / `coo` / `pscs_head`** | Organization-Wide | Access to executive dashboards, utilization drilldowns, compliance views, and AI insights. |
| **`admin_user`** | System Administration | Access to ActiveAdmin internal ops console (`/admin`) for user/whitelist management, settings, and audit logs. |

### Append-Only Audit Trails
- `ActivityLog` uses database-level triggers enforcing **append-only** persistence so login and operational audit entries cannot be altered or deleted.

---

## 5. Technology Stack Matrix

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 16 (App Router, Standalone Docker output), React 19, TypeScript (Strict), Tailwind CSS v4, TanStack Table, Zod, Lucide Icons, `@react-oauth/google` |
| **Frontend Quality** | Vitest, React Testing Library, JSDOM, ESLint 9, Prettier, `eslint-plugin-security`, Husky, lint-staged, Commitlint |
| **Backend** | Ruby 3.3.6, Ruby on Rails 8.1.3 (API Mode), PostgreSQL 16 (Scenic views + JSONB), Redis 7, Sidekiq, ActiveAdmin 4, Blueprinter, Kaminari |
| **Auth & Security** | Devise, `google-auth-library-ruby`, Pundit, JWT rotation, Brakeman, Bundler-Audit |
| **API & Quality** | Rswag (OpenAPI 3.0 / Swagger UI), RSpec, FactoryBot, Faker, RuboCop, Overcommit |
| **Ingestion & Automation** | Airbyte (24h Jira & Google Sheets sync), n8n (async AI insight workflows), Docker & Docker Compose |

---

## 6. Primary REST API Surface

```text
Authentication & Session
├── POST /api/v1/auth/google                       # Exchange Google credential for JWT session
├── POST /api/v1/auth/refresh                      # Rotate refresh & access tokens
├── POST /api/v1/auth/logout                       # Revoke active token family & clear cookies
└── GET  /api/v1/auth/session                      # Verify active session & return user profile/role

Executive Dashboards & Configuration
├── GET  /api/v1/landing_metrics                   # Organization-level executive KPIs
├── GET  /api/v1/operational_health                # Capacity breakdown flow & Team Health Index
├── GET  /api/v1/cards                             # Configured Command Center module cards
└── GET  /api/v1/settings                          # Runtime settings (e.g., idle session timeout)

Team Utilization & Timesheet Compliance
├── GET  /api/v1/team_utilization/members          # Paginated member utilization summaries
├── GET  /api/v1/team_utilization/members/:id      # Member target breakdown & daily timeline
├── GET  /api/v1/team_utilization/members/:id/days/:date  # Task-level worklog detail for one day
└── GET  /api/v1/timesheet_compliance              # Aggregate & per-member compliance audit

AI Insights Engine
├── GET  /api/v1/ai_insights                       # Cache-first monthly insights / async trigger
└── POST /api/v1/ai_insights/callback              # HMAC-verified n8n completion webhook
```
