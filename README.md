# Exec Hub — Centralized Executive Analytics Platform (Portfolio Showcase)

> **Empowering eSpace leadership with an effortless, single-source-of-truth centralized dashboard that turns scattered operational data into instant, high-impact business insights for strategic decision-making.**

[![Next.js](https://img.shields.io/badge/Next.js-16.2-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Ruby on Rails](https://img.shields.io/badge/Rails-8.1.3-CC0000?logo=ruby-on-rails&logoColor=white)](https://rubyonrails.org/)
[![Ruby](https://img.shields.io/badge/Ruby-3.3.6-CC342D?logo=ruby&logoColor=white)](https://www.ruby-lang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

> [!NOTE]
> **Portfolio & IP Notice:** This public documentation showcase highlights my full-stack engineering contributions to **Exec Hub (PSCS Command Center)** during my time at **eSpace Technologies** (July – September 2026). To respect proprietary ownership, **no production source code, environment secrets, or company database records are included**. All screenshots and the product launch video use **100% fictional placeholder names and metrics**.

---

## 🎬 Product Launch Video & UI Walkthrough

![Exec Hub Product Walkthrough](./media/exec-hub-demo.gif)

> Want full `1080p` quality with music and sound effects? **[Watch the 20s launch video inline on talga.dev](https://talga.dev/projects/exec-hub/)** (or download [`media/brag.mp4`](./media/brag.mp4)).

| Command Center Intro | Team Utilization Drilldown |
| :---: | :---: |
| ![PSCS Command Center Intro](./media/scene-hook.jpg) | ![Team Utilization Expanded Member Breakdown](./media/scene-utilization.jpg) |

| Executive Summary & Health Gauge | AI Insights & 24h Sync Pipeline |
| :---: | :---: |
| ![Executive Summary Capacity Flow and Team Health Index](./media/brag-poster.jpg) | ![AI Insights & Alerts with Sync Pipeline](./media/scene-insights.jpg) |

---

## 🔭 Project Overview

The **PSCS Command Center** is a centralized executive analytics platform designed to automate utilization reporting and transform operational data into actionable intelligence.

Previously, the PSCS team manually compiled monthly utilization reports from Jira worklogs and fed them into AI tools for analysis — a slow, repetitive process producing static snapshots that quickly went stale.

**Exec Hub** automates the entire pipeline: ingesting raw operational streams from Jira and Google Sheets via **Airbyte**, normalizing them through PostgreSQL analytics views, computing department- and member-level metrics inside a **Rails 8.1 API**, running asynchronous **n8n AI insight workflows**, and presenting everything in a clean **Next.js 16** leadership cockpit.

---

## 🚀 My Role & Engineering Contributions

**Role:** Fullstack Engineer Intern — [Abdelrahman Omar](https://github.com/abd0-omar)  
**Timeline:** July – September 2026 · **Scope:** End-to-end ownership across both `exec_hub_backend` (Rails 8.1 API) and `exec-hub-frontend` (Next.js 16 App Router), contributing across architecture, UI design-system foundations, executive visualizations, authentication/session APIs, ActiveAdmin operations tooling, timesheet compliance services, and CI/security hardening.

### Key Highlights

- **Executive Summary & Operational Health UI (`Next.js 16 / React 19 / TypeScript / Zod`)**
  - Built and refined the core executive cockpit (`ExecutiveMap`, numeric/unit-typed `MetricCard` system, `CapacityBreakdownFlow`, and semicircular SVG `TeamHealthGauge` with Zod runtime validation, bench-rate indicators, and >100% health index support).
  - Replaced mock states with live `operational_health` API integration, aligned semantic color tokens across KPIs and charts, and added history-preserving `BackButton` navigation and filter bar ergonomics.
- **Design System Shell & Brand Identity (`Tailwind CSS v4 / Figma Tokens`)**
  - Implemented the sticky deep-navy `Header` with the signature 5-color rainbow accent bar, `Logo` SVG variants, `Footer`, and responsive `ProfileMenu` dropdown with role/title formatting.
  - Migrated frontend linting from deprecated `next lint` to flat-config ESLint 9.
- **Google OAuth SSO & Session API (`Rails 8.1 + Next.js BFF`)**
  - Built `GET /api/v1/auth/session`, `UserBlueprint` serialization, auth protection middleware, unified structured API error envelopes (replacing raw Devise defaults), and OpenAPI 3.0 / Rswag Swagger documentation.
  - Wired `@espace.com.eg` hosted-domain enforcement and BFF session fetching on the frontend.
- **Passwordless User Model & ActiveAdmin Ops Portal (`Rails 8.1 / Devise / ActiveAdmin`)**
  - Designed the passwordless `users` schema with reversible migrations, domain whitelist and role normalization (`CEO`, `CTO`, `COO`, `PSCS Head`), Devise trackable audit fields, and comprehensive RSpec model tests.
  - Built out the ActiveAdmin internal ops console with custom dashboard summaries, Dockerized Tailwind CSS asset compilation, Ransack compatibility, and hardened export options.
- **Timesheet Compliance Engine & Airbyte Schema Hygiene (`PostgreSQL 16 / Scenic Views / Kaminari`)**
  - Refactored timesheet compliance computation into a dedicated service layer reading Airbyte-synced Jira views with configurable target hours, 20th-of-previous-month late-logger cutoffs, `Filterable` support, and Kaminari pagination.
  - Separated Airbyte-managed `jira_*` tables from Rails schema migrations and standardized two-decimal hour precision.
- **Background Jobs & CI/Security Hardening (`Sidekiq / Redis / RSpec / RuboCop`)**
  - Configured ActiveJob with Sidekiq + Redis and ActiveAdmin Sidekiq visibility for AI Insights background runs, remediated a vulnerable `mail` gem CVE in CI, and maintained automated test/lint gates.

👉 Read the full engineering breakdown in **[`docs/my-contributions.md`](./docs/my-contributions.md)** and the deep system design in **[`docs/architecture.md`](./docs/architecture.md)**.

---

## ⚡ Platform Features

### 🔐 Authentication & Session Management
- **Google OAuth (SSO) login** with strict `@espace.com.eg` company domain and server-side whitelist enforcement — no passwords created or stored.
- **Server-side session authority (BFF)** — Next.js route handlers proxy authenticated requests with `HttpOnly`, `SameSite=Lax`, `Secure` cookies while Rails remains the sole authority on identity, JWT issuance, rotation, and revocation.
- **Idle auto-logout & cross-tab sync** — shared inactivity timer across open tabs (admin-configurable without redeploy) plus instant cross-tab logout propagation and full token-family revocation on replay detection.

### 🏠 Command Center & Interactive PSCS Dashboards
- **Executive Summary Tab** — custom/preset date-range filtering (`Apply Filter` / `Reset`), color-matched KPI cards, **Capacity Breakdown Flow**, and the **Team Health Index** gauge.
- **Team Utilization Tab** — per-member **Submitted**, **Billable**, **Non-Billable**, and **Childcare** (7h adjusted target) tracking, first-class **Utilization %** and **Compliance %** pills, **Target vs. Actual** deltas, color-coded daily project stacked bars, and task-level drilldowns.
- **Timesheet Compliance Tab** — organization-wide **Compliance Rate**, **Late Loggers**, and **Unsubmitted Hours** calculated through yesterday with paginated per-member status breakdowns.
- **AI-Powered Insights & Alerts Tab** — asynchronous **n8n** workflow generating monthly executive intelligence with PostgreSQL cache-first retrieval and benchmarked **~92% AI spend reduction** (~72% lower input tokens, ~82% lower output tokens vs. naive per-request generation).

### 🛠️ Admin Ops Portal & Managed Data Sync
- **ActiveAdmin (`/admin`)** — user & whitelist management, RBAC (`ceo`, `cto`, `coo`, `pscs_head`, `admin_user`), append-only **Activity Logs**, and runtime platform settings.
- **Airbyte 24h Sync** — scheduled ingestion from Jira Cloud and Google Sheets into PostgreSQL `airbyte_internal` streams surfaced through Scenic SQL analytics views.

---

## 🏛️ System Architecture

```mermaid
flowchart LR
    U["Leadership User"] --> FE["Next.js 16 Frontend (:3001)"]
    FE -->|"Browser routes, BFF auth routes & API forwarding"| API["Rails 8.1 API (:3000)"]
    API --> PG[("PostgreSQL 16")]
    API --> R[("Redis 7")]
    R --> SQ["Sidekiq"]
    API --> N8N["n8n AI Workflow"]
    N8N -->|"HMAC-signed callback"| API
    DS["Jira & Google Sheets (Airbyte 24h Sync)"] --> PG
    AA["ActiveAdmin (/admin)"] --> API
```

For the full **AI Insights async sequence diagram**, **Airbyte → PostgreSQL ETL pipeline**, **Security/RBAC matrix**, and **API endpoint surface**, see **[`docs/architecture.md`](./docs/architecture.md)**.

---

## 🧩 Functional Modules

| Module | Purpose | Key Capabilities |
| :--- | :--- | :--- |
| **Command Center & Executive Metrics** | High-level operational cockpit for leadership. | Aggregated KPI cards, billable FTE metrics, utilization percentages, dashboard navigation cards. |
| **Operational Health** | Departmental capacity, performance, and efficiency monitoring. | Capacity Breakdown Flow, Team Health Index gauge, billable vs. non-billable ratios, idle bench rate. |
| **Team Utilization** | Deep drill-down into individual and squad allocation. | Working days adjusted for holidays/childcare, stacked daily project bars, 5-column target breakdown, task worklogs. |
| **Timesheet Compliance** | Continuous compliance monitoring for worklog submissions. | Compliance %, missing/unsubmitted hours, late-logger detection, paginated audit tables. |
| **AI Insights Engine** | Automated monthly operational intelligence. | Cache-first PostgreSQL storage, DB-level concurrency lock, self-healing TTL, HMAC-verified n8n callbacks. |
| **Internal Ops Panel** | Governance and operations administration (ActiveAdmin). | User whitelist, role management, append-only activity logs, runtime settings (idle timeout). |

---

## 📂 Showcase Repository Contents

```text
exec-hub-showcase/
├── README.md                     # Executive overview, visual walkthrough, and contribution summary
├── docs/
│   ├── my-contributions.md       # Detailed breakdown of my full-stack ownership & engineering impact
│   └── architecture.md           # System diagrams, AI async flow, Airbyte ETL, RBAC, and API contract
└── media/
    ├── exec-hub-demo.gif         # Inline README animated walkthrough (fictional placeholder data)
    ├── brag.mp4                  # 20s 1080p product launch video with audio (fictional placeholder data)
    ├── brag-poster.jpg           # High-res Executive Summary poster frame
    ├── scene-hook.jpg            # Command Center title & brand reveal
    ├── scene-utilization.jpg     # Team Utilization expanded member drilldown
    ├── scene-insights.jpg        # AI Insights & Alerts + 24h sync pipeline
    └── scene-outro.jpg           # Executive Hub brand outro
```

---

## 👥 Team & Mentorship

| Name | Role |
| :--- | :--- |
| [Abdelrahman Omar](https://github.com/abd0-omar) | Fullstack Engineer Intern |
| [Shaymaa Samak](https://github.com/SSamakk) | Full Stack Developer |
| [Omar Gaber](https://github.com/OmarMGaber) | Full Stack Developer |
| [Ahmed Elmasry](https://github.com/ahmed-elmasryy) | Full Stack Developer |
| [Rawan Mohamed](https://github.com/Rawan-Mohamed-Farouk) | Full Stack Developer |
| [Aly Eldeen Refaat](https://github.com/AlyEldeen1) | Full Stack Developer |

Developed with the support of [Eng. Hazem Bakr](https://github.com/hazemBakr7), [Eng. Mina Henen](https://github.com/minahenen10) & [Eng. Mahmoud Essam](https://github.com/MahmoudEssam707).  
Developed under the mentorship and guidance of [Eng. Ahmed Yassen](https://github.com/Ahmed-Yassen), [Eng. Wessam Saeid](https://github.com/WessamSaeid1) & [Eng. Basma Zeyada](https://github.com/bzeyada).

---

## 📄 Ownership & Confidentiality

Copyright © 2026 **eSpace Technologies**. All rights reserved.  
The production Exec Hub platform is internal proprietary software owned by eSpace Technologies. This repository is a **public portfolio documentation and media showcase** containing no proprietary source code or real operational data.
