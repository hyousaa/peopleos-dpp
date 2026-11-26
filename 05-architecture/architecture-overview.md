---
id: PEOPLEOS-05-architecture-overview
title: Architecture Overview — PeopleOS
domain: 05-architecture
tier: recommended
status: approved
version: 1.0.0
owner: architect
contributors: [engineering-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [prd, non-functional-requirements, adr]
feeds: [component-design, data-model, api-specification, infrastructure-and-scalability]
applies_to: [enterprise, web]
---

# Architecture Overview — PeopleOS

## 1. Shape

A modular monolith: one Go service, one PostgreSQL database, one React front end, delivered as containers. Domain boundaries exist as packages and are enforced by review, not by network calls.

```mermaid
flowchart TB
    subgraph Client
        WEB[React + TypeScript SPA]
    end

    subgraph Backend["Go service (single binary)"]
        API[HTTP router / middleware chain]
        IAM[identity]
        AUTHZ[authorization]
        TEN[tenant]
        ORG[organization]
        EMP[employee]
        WF[workflow]
        LV[leave]
        NOTIF[notification]
        AUD[audit]
    end

    subgraph Data
        PG[(PostgreSQL)]
        RD[(Redis — optional)]
        OBJ[(Object storage — optional)]
    end

    WEB -->|JSON over HTTPS| API
    API --> IAM & AUTHZ & TEN & ORG & EMP & WF & LV & NOTIF & AUD
    IAM & AUTHZ & TEN & ORG & EMP & WF & LV & AUD --> PG
    NOTIF --> RD
    EMP -. documents .-> OBJ
```

Redis and object storage are optional at MVP: notification can run in-process, and document upload is out of scope. They are drawn because the module boundary already allows them to appear without a redesign.

## 2. Request path

Every request passes the same chain, in this order:

```
1. correlation id        assign if absent, attach to context
2. authentication        session or token → user id
3. tenant resolution     tenant id from session, never from body/query
4. authorization         role + scope + permission for resource:action
5. validation            request schema, then domain invariants
6. handler → service → repository
7. audit write           inside the same transaction as the mutation
8. response              consistent error envelope
```

Steps 2–4 are middleware. A handler that reads a tenant id from the request body is a defect, not a style choice; the repository layer also filters by the context tenant as a second line (ADR-0003).

## 3. Module boundaries

| Module | Owns | Must not |
|---|---|---|
| identity | users, sessions, credentials | know about departments or requests |
| authorization | roles, permissions, scopes | embed business policy |
| tenant | tenant registry, tenant settings | own employee data |
| organization | departments, positions, reporting lines | approve anything |
| employee | employee records, employment status, change history | compute leave balances |
| workflow | definitions, versions, instances, approval tasks | know what a leave request *means* |
| leave | leave types, balances, transactions | own the approval mechanism |
| notification | notifications, read state | be a delivery guarantee |
| audit | append-only events | be writable by any other module |

Dependencies point inward to `shared` (ids, errors, clock, transaction helper). A module importing another module's repository is a review rejection; it may call the other module's *service* interface.

## 4. Why not microservices

| Consideration | Monolith | Microservices |
|---|---|---|
| Solo development | One build, one deploy | Nine pipelines |
| Approval transaction | Local transaction | Distributed saga |
| Tenant isolation | One middleware | Nine implementations to keep in sync |
| Portfolio evidence | Domain boundaries visible in code | Boundaries proven by infrastructure |

The workflow decision and the leave-balance debit must be atomic. In a monolith that is a transaction; in a distributed system it is a saga with compensations, which is a larger engineering problem than this product needs. ADR-0001 records the reasoning and the reversal trigger.

## 5. Cross-cutting concerns

| Concern | Approach | Owner |
|---|---|---|
| Tenant context | Derived in middleware, propagated in Go context, enforced in repository | architect |
| Authorisation | Permission strings `resource:action` plus scope predicate | authorization |
| Transactions | One helper; service layer owns the boundary | engineering lead |
| Audit | Emitted by services inside the transaction | audit |
| Errors | Single envelope `{code, message, field?, request_id}` | engineering lead |
| Logging | Structured JSON, correlation id on every line | engineering lead |
| Migrations | Versioned SQL, forward-only, applied at deploy | engineering lead |

## 6. Known architectural risks

| Risk | Mitigation |
|---|---|
| Tenant filter missed in one new query | Repository-level enforcement plus isolation suite in CI |
| Workflow engine grows a general expression language | Scope rule: ordered steps and approver rules only (ADR-0004) |
| Audit write forgotten in a new service method | Audit helper required in the transaction; coverage matrix review |
| Approval and balance drifting apart | Both inside one transaction, tested by TS-017 |

## 7. Related decisions

ADR-0001 modular monolith · ADR-0002 stateless API and session storage · ADR-0003 tenant isolation strategy · ADR-0004 workflow versioning model · ADR-0005 audit storage.

## Completion Criteria

- [x] The shape is stated in one diagram and one paragraph.
- [x] Request path order is fixed and explains where tenant context comes from.
- [x] Every module has an ownership boundary and a prohibition.
- [x] The rejected alternative is argued, with a reversal trigger.
- [x] Cross-cutting concerns each have an owner.
