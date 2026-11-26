---
id: PEOPLEOS-05-adr
title: Architecture Decision Records — PeopleOS
domain: 05-architecture
tier: recommended
status: approved
version: 1.0.0
owner: architect
contributors: [engineering-lead, security-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [prd, non-functional-requirements]
feeds: [architecture-overview, component-design, data-model, deployment-plan]
applies_to: [enterprise, web]
---

# Architecture Decision Records — PeopleOS

One record per irreversible-feeling decision. Each states context, decision, consequences and the condition that would reverse it.

## ADR-0001 — Modular monolith rather than microservices

**Status** Accepted · **Date** 2026-11-26

**Context.** The product must stay deliverable by one developer in ten weeks. Two operations must be atomic: an approval decision and the resulting leave-balance debit, and an employee change and its audit event.

**Decision.** One Go binary with domain packages: identity, authorization, tenant, organization, employee, workflow, leave, notification, audit.

**Consequences.**

- Atomicity is a database transaction, not a saga.
- Boundaries are conventions defended in review; nothing stops an import.
- Deployment is one image plus one database.
- A module cannot be scaled independently.

**Reversal trigger.** Team grows beyond five engineers, or one module needs an independent scaling or failure profile. Even then, the first move is process separation, not service separation.

## ADR-0002 — Stateless API with server-side session records

**Status** Accepted · **Date** 2026-11-26

**Context.** NFR-007 requires horizontal scalability; enterprise users expect immediate revocation on deactivation.

**Decision.** The API holds no session state. A session token references a `sessions` row in PostgreSQL; revocation deletes or expires the row. Redis is optional for caching and future rate limiting, never the source of session truth.

**Consequences.**

- Any instance can serve any request.
- Revocation is immediate and auditable.
- One database read per authenticated request, mitigated by an in-process cache with short TTL and a revocation version.

**Reversal trigger.** Session lookups become the top latency contributor under load testing.

## ADR-0003 — Tenant isolation enforced twice: middleware and repository

**Status** Accepted · **Date** 2026-11-26

**Context.** A single missed `WHERE tenant_id` is a data breach. Relying on developer discipline is not a control.

**Decision.**

1. Middleware resolves the tenant from the session and puts it in the request context. Tenant ids in request bodies or query strings are ignored.
2. Every repository method takes the tenant from context and applies it to the query; no repository exposes a method that can query across tenants.
3. Cross-tenant identifiers return 404 or 403, never an empty success.
4. The isolation suite runs in CI on every push and covers every endpoint family.

**Consequences.**

- Duplicate enforcement costs a little code.
- Reporting across tenants requires a separate admin-only path, which does not exist in MVP.

**Reversal trigger.** None. Relaxing this requires a new ADR and a security review.

## ADR-0004 — Versioned workflow definitions, immutable for running instances

**Status** Accepted · **Date** 2026-11-26

**Context.** HR changes procedures while requests are in flight. If configuration is mutable, an approval chain can change mid-request and the audit trail becomes a lie.

**Decision.** A workflow definition has versions. A version is immutable once activated. An instance stores `workflow_version_id` at creation and resolves every step from that version. New versions apply only to new instances. Approval steps are ordered; approver resolution is one of: department manager of requester, holders of a role, a named user. No condition language, no parallel branches, no dynamic step insertion.

**Consequences.**

- Every request is reproducible.
- Changing a workflow is a create-then-activate, not an edit.
- Complexity stays bounded, at the cost of expressiveness.

**Reversal trigger.** A real requirement for parallel approval or conditional routing. That is a scoping decision, not a technical one, and it requires a new ADR.

## ADR-0005 — Append-only audit table with restricted database privileges

**Status** Accepted · **Date** 2026-11-26

**Context.** NFR-010 requires that audit events cannot be modified. Application-level checks do not protect against an administrator with a database session.

**Decision.** `audit_logs` is write-once. The application role holds `INSERT` and `SELECT` only — no `UPDATE`, no `DELETE`. Retention is handled by partitioning and archival, not by deletion through the app. Payloads store before/after values but exclude secrets and full documents.

**Consequences.**

- Correction of a wrong audit event is impossible by design; a compensating event is the only mechanism.
- Schema changes to the audit table require a migration by a different role.
- Storage grows monotonically; partitioning is required before it matters.

**Reversal trigger.** None for the append-only rule. Retention and partitioning strategy may change independently.

## Open architectural questions

| Question | Owner | Needed by |
|---|---|---|
| Is in-process notification acceptable, or is a queue needed at MVP? | Architect | Before M6 |
| Does audit export need a signed manifest to be accepted as evidence? | Auditor interview | Before M8 |
| Will the demo environment run a second database for restored backups? | Engineering lead | Before M8 |

## Completion Criteria

- [x] Every decision states context, decision, consequences and reversal trigger.
- [x] Consequences include the costs, not only the benefits.
- [x] The one decision that cannot be reversed (tenant isolation) is marked as such.
- [x] Open questions have owners and dates.
