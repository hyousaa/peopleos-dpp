---
id: PEOPLEOS-05-component-design
title: Component Design — PeopleOS
domain: 05-architecture
tier: recommended
status: approved
version: 1.0.0
owner: engineering-lead
contributors: [architect]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [architecture-overview, data-model, api-specification]
feeds: [test-strategy, deployment-plan]
applies_to: [enterprise, web]
---

# Component Design — PeopleOS

## 1. Repository layout

```
backend/
├── cmd/api/main.go
├── internal/
│   ├── platform/          database, middleware, logger, config, idgen, clock
│   ├── modules/
│   │   ├── identity/      users, sessions, credentials
│   │   ├── authorization/ roles, permissions, scopes
│   │   ├── tenant/        tenant registry, settings
│   │   ├── organization/  departments, positions, reporting lines
│   │   ├── employee/      records, status, change requests
│   │   ├── workflow/      definitions, versions, instances, tasks
│   │   ├── leave/         types, balances, transactions
│   │   ├── notification/  notifications, read state
│   │   └── audit/         append-only events
│   └── shared/            errors, pagination, transaction helper, validation
├── migrations/
└── tests/                 integration and concurrency suites
frontend/
├── src/app/               shell, routing, auth guard
├── src/features/          one folder per domain mirroring backend modules
├── src/components/        design system primitives
└── src/api/               typed client generated from OpenAPI
```

## 2. Module internal structure

Every module follows the same five-part shape:

| Part | Responsibility | Rule |
|---|---|---|
| handler | HTTP decode, validate shape, map errors | No business logic, no SQL |
| service | Business rules, transactions, audit emission | Owns the transaction boundary |
| repository | SQL, tenant predicate, row mapping | Never called from a handler |
| model | Domain entities and invariants | No JSON tags on domain models |
| dto | Request and response contracts | Owns the wire format |

A module exposes a small interface to other modules — for example `workflow.RequestCreator` — and nothing else. Other modules may not import its repository.

## 3. The workflow engine, in components

| Component | Responsibility |
|---|---|
| Definition store | Persist definitions, versions, ordered steps; activate versions |
| Approver resolver | Resolve step to an employee: department manager of subject, role holders, named user |
| Instance service | Create instance pinned to a version, drive status transitions |
| Task service | Activate the next step, assign approver, decide with optimistic lock |
| History writer | Append decision with actor, time, decision, reason |

The resolver is the only place that knows the organisation tree. That keeps approval logic testable without the org module.

## 4. Cross-module operations

| Operation | Participants | Transaction |
|---|---|---|
| Approve final leave step | workflow task, leave debit, notification, audit | One transaction, one commit |
| Apply employee change | workflow decision, employee update, employment history, audit | One transaction |
| Activate employee | employee status, session eligibility, audit | One transaction |
| Create role | authorization, audit | One transaction |

A cross-module operation is orchestrated by the *consumer* module's service (leave orchestrates the debit after workflow reports a final decision, within the same transaction), never by a shared god-service.

## 5. Frontend structure

| Layer | Rule |
|---|---|
| Routing | Role guard at route level; a forbidden route never renders its data fetch |
| State | Server state from the API client; local form state only. No global store for server data |
| Permission gate | Components ask the session for a permission; hidden, not disabled |
| Error surface | 409 conflict rendered as an inline banner naming the other actor |
| Forms | Field-level validation mirroring server rules, never replacing them |

## 6. Testing seams

| Seam | What it enables |
|---|---|
| Repository interface per module | Unit tests without a database |
| Clock and id generator injected | Deterministic audit timestamps and ids |
| Transaction helper | Test that approval plus debit commits atomically |
| Approver resolver interface | Test multi-level approval without building an org tree each time |

## Completion Criteria

- [x] Layout mirrors domain boundaries from the architecture overview.
- [x] Every module has the same five-part structure.
- [x] The workflow engine's parts are separable and named.
- [x] Cross-module transactions name their orchestrator.
- [x] Test seams exist for the behaviours that matter.
