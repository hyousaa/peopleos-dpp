---
id: PEOPLEOS-05-technology-stack
title: Technology Stack — PeopleOS
domain: 05-architecture
tier: mandatory
status: approved
version: 1.0.0
owner: architect
contributors: [engineering-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [architecture-overview, non-functional-requirements]
feeds: [deployment-plan, environment-strategy, test-strategy]
applies_to: [enterprise, web]
---

# Technology Stack — PeopleOS

Choices with a reason and an alternative that was rejected. Technology names appear in this document and nowhere else in the plan.

## 1. Backend

| Choice | Version floor | Reason | Rejected alternative |
|---|---|---|---|
| Go | 1.22 | Static binary, strong concurrency for load tests, fast test cycles | Node/TypeScript (shared language, weaker binary story); Java (heavier for one developer) |
| Gin | 1.x | Minimal router, well-known middleware model, no opinion about domain structure | Echo, chi — equivalent; Gin chosen for familiarity |
| pgx | 5.x | Direct PostgreSQL driver with prepared statements and good type support | database/sql wrapper, GORM |

**On ORMs.** GORM appears in the original planning notes. It is not used: the data model depends on explicit constraints, optimistic locks and partial indexes, and those are clearer in SQL. Migrations and queries are hand-written against `pgx`.

## 2. Data

| Choice | Reason |
|---|---|
| PostgreSQL 16 | Transactions, partial indexes, partitioning for audit, JSONB for request payloads |
| Redis (optional) | Notification queue and rate limiting only; not a source of truth |
| Object storage (optional) | Documents are out of MVP scope |

## 3. Frontend

| Choice | Reason | Rejected |
|---|---|---|
| React 18 | Component model fits table-heavy admin UI | Vue, Svelte — equivalent; React chosen for familiarity |
| TypeScript 5 | Permission and payload types are the main source of UI bugs | JavaScript |
| Vite | Fast dev server, small build | CRA, webpack |
| TanStack Query | Server state caching without a global store | Redux Toolkit Query (heavier), hand-rolled fetch layer |

No component library in MVP: the design system is small enough to own, and a library would impose a visual language that contradicts the density requirements.

## 4. Testing

| Layer | Tool | Scope |
|---|---|---|
| Unit | `go test` | Business rules, pure domain logic |
| Integration | `go test` + testcontainers-style PostgreSQL | Repositories, transactions, isolation |
| API contract | Newman (Postman collection) | Endpoint shapes and status codes |
| E2E | Playwright | Five critical journeys |
| Load | k6 | NFR-004, NFR-006 under concurrency |
| Accessibility | axe-core in Playwright plus manual pass | Critical journeys |

## 5. Infrastructure and delivery

| Choice | Reason |
|---|---|
| Docker Compose | Whole stack in one command for the demo |
| GitHub Actions | CI on every push: lint, unit, integration, isolation |
| Reverse proxy with TLS | Single origin, secure cookies |
| Versioned SQL migrations | Forward-only, applied at deploy |

## 6. Explicit exclusions

Kubernetes, service mesh, Terraform, Kafka, GraphQL, a second datastore, an API gateway product. Each would add operational surface without serving a requirement in this scope. Reintroducing any of them requires an ADR.

## 7. Version pinning policy

Every dependency is pinned in a lockfile. Unpinned `latest` tags are prohibited in Docker Compose. A dependency upgrade is its own change with a test run, never incidental to a feature.

## 8. Build versus buy

| Need | Decision |
|---|---|
| Auth | Build; the flow is small and owns the session model |
| Workflow engine | Build; it is the product |
| Design system | Build; small, dense, specific |
| Email | Buy (SMTP provider) when needed |
| Error tracking | Buy (hosted) if the demo needs it, else logs |

## Completion Criteria

- [x] Every choice has a reason and a rejected alternative.
- [x] The ORM deviation from the source plan is explained.
- [x] Testing tools map to test layers.
- [x] Exclusions that require an ADR to revisit are named.
- [x] Version pinning is a rule, not a preference.
