# My Engineering Contributions — Exec Hub (eSpace Technologies)

**Author:** [Abdelrahman Omar](https://github.com/abd0-omar)  
**Role:** Fullstack Engineer Intern (Rails 8.1 API + Next.js 16 / TypeScript)  
**Engagement Window:** July 22, 2026 – September 7, 2026  

This document details the features, architecture decisions, and engineering hardening I owned across both the **Rails 8.1 backend** (`exec_hub_backend`) and the **Next.js 16 frontend** (`exec-hub-frontend`) while building **Exec Hub (PSCS Command Center)** at eSpace.

> **Note:** No proprietary source files, secrets, or live database records are published here. Descriptions reflect architectural work and technical decisions completed across the delivery cycle.

---

## 1. Executive Summary & Operational Health Cockpit (Frontend)

**Stack:** Next.js 16 (App Router), React 19, TypeScript (Strict Mode), Tailwind CSS v4, Zod, Vitest / React Testing Library  
**Primary Areas:** `ExecutiveMap`, `MetricCard`, `CapacityBreakdownFlow`, `TeamHealthGauge`, `DashboardFilterBar`, `BackButton`

### What I Built & Owned
- **MetricCard & Semantic Design Refactor**: Refactored executive metric cards from loosely typed string values into strongly typed numeric models with explicit unit formatting (`hours`, `percentage`, `staff`) and color accents synchronized with downstream charts (`Total Capacity`, `Actual Logged`, `Billable Hours`, `Non-Billable`, `Billable Util %`, `Available / Bench`, `Overtime Hours`).
- **Capacity Breakdown Flow**: Built the 4-bar capacity waterfall (`Total Roster Capacity → Actual Hours Logged → Billable Work Realized → Unlogged Capacity / Bench`), migrated it from mock data to the live `/api/v1/operational_health` API, and added defensive zero-capacity and fallback percentage guards.
- **Team Health Index Gauge**: Built the semicircular SVG gauge component with runtime **Zod schema validation**, dynamic color thresholds (`On Track`, `Warning`, `Below Track`), status badge formatting, idle bench rate readout, and relaxed constraints to cleanly handle >100% overtime-driven indices.
- **Error Handling & UX Polish**: Integrated project-wide `ErrorBoundary` / `ErrorState` retry patterns into executive panels, implemented history-preserving `BackButton` navigation using `router.back()` and `cn` class merging, aligned typography/spacing scales across desktop and tablet breakpoints, and refined filter bar interactions (`Apply Filter` / `Reset`).

---

## 2. Application Shell, Brand Identity & Frontend Tooling (Frontend)

**Stack:** Next.js 16, Tailwind CSS v4 (`@theme` tokens), `next/font/google` (`Cairo`), ESLint 9  
**Primary Areas:** `Header`, `Footer`, `Logo`, `ProfileMenu`, `globals.css`, ESLint configuration

### What I Built & Owned
- **Global Navigation Chrome**: Implemented the sticky deep-navy gradient `Header` topped with the signature 5-color rainbow accent bar, semantic `Logo` component supporting header and footer SVG logomark variants with Next.js `Link` and `priority` loading, and the organization `Footer`.
- **Profile Dropdown & Responsive Menu**: Built `ProfileMenu` displaying authenticated user name, normalized uppercase executive role (`CEO`, `CTO`, `COO`, `PSCS Head`), job title, outside-click dismissal, smooth transitions, and mobile-safe layout behavior.
- **Design Token System**: Translated Figma color palettes, typography scales, spacing variables, and elevation shadows into Tailwind CSS v4 `@theme` custom properties in `globals.css`.
- **Linting Modernization**: Migrated frontend linting from deprecated `next lint` to flat-config ESLint 9 and cleaned up repository tracking/ignore hygiene.

---

## 3. Google OAuth SSO & Session BFF Pipeline (Full Stack)

**Stack:** Ruby on Rails 8.1 API, Devise, Blueprinter, Rswag (OpenAPI 3.0), Next.js Route Handlers (BFF)  
**Primary Areas:** `GET /api/v1/auth/session`, `UserBlueprint`, auth middleware, frontend session API & Google SSO domain restriction

### What I Built & Owned
- **Session Verification API**: Built the RESTful `GET /api/v1/auth/session` endpoint backed by `UserBlueprint` serialization and auth protection middleware, returning structured JSON envelopes matching the platform's unified response and error contracts instead of raw Devise defaults.
- **Legacy Auth Cleanup**: Removed deprecated authentication and stale Redis client code as the platform consolidated onto the Google token-exchange + BFF cookie flow.
- **Google Hosted-Domain Restriction**: Enforced `@espace.com.eg` hosted-domain (`hd`) configuration on the Google OAuth flow and aligned frontend session retrieval with the backend contract.
- **OpenAPI / Swagger Documentation**: Authored and maintained Rswag request specs generating `swagger/v1/swagger.yaml` for session and auth endpoints.

---

## 4. Passwordless User Domain & ActiveAdmin Operations Portal (Backend)

**Stack:** Ruby on Rails 8.1, PostgreSQL 16, Devise, ActiveAdmin 4, Tailwind CSS CLI, Ransack, RSpec  
**Primary Areas:** `User` model & migrations, `AdminUser`, `app/admin/*`, Dockerized ActiveAdmin Tailwind build

### What I Built & Owned
- **Passwordless User Schema & Validations**: Designed the `users` table and model without password columns (enforcing Google SSO-only login), added reversible `down` migrations, Devise `trackable` columns (`sign_in_count`, timestamps, IPs) for both `users` and `admin_users`, email domain whitelist validation, name/title validation with hyphen normalization, and role formatting.
- **ActiveAdmin Internal Ops Console**: Configured the internal ops panel (`/admin`) with dashboard widgets for recent users/admins, custom sidebar tab ordering and Exec Hub cross-link, Ransack attribute allowlisting, localization fixes, user-facing confirmation copy refinement, and removal of faulty/unneeded XML download actions.
- **Dockerized CSS Pipeline**: Wired ActiveAdmin's Tailwind CSS build cleanly into the Dockerized development workflow (`Procfile.dev` + `Dockerfile`) and backed the `User` and `AdminUser` models with explicit unit test suites.

---

## 5. Timesheet Compliance Engine & Airbyte Data Layer (Backend)

**Stack:** Ruby on Rails 8.1, PostgreSQL 16, Scenic SQL Views, Airbyte, Kaminari, RSpec, Rswag  
**Primary Areas:** `TimesheetCompliance` service & controller, read-only Jira models/associations, schema hygiene

### What I Built & Owned
- **Service-Layer Compliance Engine**: Extracted timesheet compliance computation out of models into a dedicated service layer operating against Airbyte-synced Jira worklog, user, and project records.
- **Business Rule Precision**: Implemented configurable late-logger rules (tracking compliance starting from the 20th of the previous month), active `jira_user` scoping, read-only model safeguards (removing destructive `dependent: :destroy` callbacks on read-only analytics views), and two-decimal hours rounding consistency.
- **Pagination, Filtering & API Docs**: Migrated pagination from Pagy to **Kaminari**, integrated the shared `Filterable` concern, updated Swagger specs to reflect refined filter parameters, and added comprehensive pagination/filtering request specs.
- **Airbyte Schema Separation**: Configured Rails schema handling to ignore external Airbyte-managed `jira_*` tables from application migrations so ActiveRecord migrations remain clean and reproducible across environments.

---

## 6. Background Jobs, Testing & CI Hardening (Backend)

**Stack:** Sidekiq, Redis 7, ActiveJob, RuboCop, Brakeman, Bundler-Audit, GitHub Actions  
**Primary Areas:** AI Insights job infrastructure, CI workflows, dependency security

### What I Built & Owned
- **Background Job Infrastructure**: Configured ActiveJob with Redis + Sidekiq queues for asynchronous AI Insights processing and surfaced Sidekiq operational visibility inside the admin dashboard.
- **Security & CI Reliability**: Patched a vulnerable `mail` gem CVE flagged by `bundler-audit`, added default `CORS_ORIGIN` fallback configuration for CI runs, and maintained strict RuboCop + RSpec compliance across pull requests.
