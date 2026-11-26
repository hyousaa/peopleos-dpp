---
id: PEOPLEOS-03-business-rules
title: Business Rules — PeopleOS
domain: 03-requirements
tier: mandatory
status: approved
version: 1.0.0
owner: business-analyst
contributors: [architect, qa-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [glossary, prd]
feeds: [user-stories, test-scenarios, data-model, api-specification]
applies_to: [enterprise, web]
---

# Business Rules — PeopleOS

Rules that must hold regardless of interface. Each is enforced in the service layer, not in the UI, and each has at least one test scenario in [Test Scenarios](../07-quality/test-scenarios.md).

Rule numbering is group-based: 001–006 tenant, 007–013 employee, 014–023 workflow, 024–031 leave. The source session used lettered groups (`BR-T01`, `BR-E01`, …); the mapping is in §5.

## 1. Tenant rules

| ID | Rule | Enforced in | Scenario |
|---|---|---|---|
| BR-001 | Every tenant has a unique tenant identifier | Database constraint | TS-001 |
| BR-002 | Every business record is bound to exactly one tenant | Schema, repository layer | TS-001 |
| BR-003 | A user may only access tenants they are authorised for | Auth middleware | TS-002 |
| BR-004 | Cross-tenant access is rejected, never silently filtered | Middleware + repository | TS-002 |
| BR-005 | Tenant context is validated on every business request | Middleware | TS-003 |
| BR-006 | A tenant may not modify or read another tenant's data through any endpoint | Middleware + service | TS-002 |

## 2. Employee rules

| ID | Rule | Enforced in | Scenario |
|---|---|---|---|
| BR-007 | Employee number is unique within a tenant | Unique constraint | TS-005 |
| BR-008 | Work email is unique within a tenant | Unique constraint | TS-005 |
| BR-009 | An employee must reference a valid department and position in the same tenant | Foreign key + service validation | TS-005 |
| BR-010 | An inactive employee cannot create new requests | Service | TS-006 |
| BR-011 | An employee cannot change their own salary or employment status | Authorization | TS-007 |
| BR-012 | Every significant data change produces an audit event | Service, same transaction | TS-013 |
| BR-013 | Employee records are never physically deleted through normal operations | Soft delete | TS-007 |

## 3. Workflow rules

| ID | Rule | Enforced in | Scenario |
|---|---|---|---|
| BR-014 | Every request has a unique request identifier | Database constraint | TS-008 |
| BR-015 | Every request has one of the defined statuses | Enum + service | TS-008 |
| BR-016 | Only the approver resolved for the active step may decide | Service | TS-011 |
| BR-017 | Approval steps execute in configured order | Service | TS-012 |
| BR-018 | Self-approval is refused unless the workflow version explicitly allows it | Service | TS-011 |
| BR-019 | Rejection requires a non-empty reason | Validation | TS-012 |
| BR-020 | An approved request cannot be modified; correction requires a new request | Service | TS-014 |
| BR-021 | Every status transition is written to approval history | Service, same transaction | TS-008 |
| BR-022 | One approval task can be decided exactly once, including under concurrency | Optimistic lock + unique constraint | TS-010 |
| BR-023 | A requester may cancel until the request reaches a terminal status, per the workflow version | Service | TS-008 |

## 4. Leave rules

| ID | Rule | Enforced in | Scenario |
|---|---|---|---|
| BR-024 | Start date must not be later than end date | Validation | TS-015 |
| BR-025 | Leave requests must use an active leave type | Service | TS-015 |
| BR-026 | Duration counts working days only, per tenant calendar | Domain calculation | TS-016 |
| BR-027 | Available balance must cover the requested duration at submission | Service | TS-015 |
| BR-028 | Balance is debited only on final approval, by exactly one transaction | Transaction + idempotency key | TS-017 |
| BR-029 | A rejected request never changes the balance | Service | TS-017 |
| BR-030 | Cancelling an approved leave requires a reversal transaction, never an edit | Service | TS-018 |
| BR-031 | A leave request may not overlap an approved request for the same employee | Service | TS-019 |

## 5. Source mapping

| Source id | Current id |
|---|---|
| BR-T01 – BR-T06 | BR-001 – BR-006 (T05 and T06 swapped so tenant validation is BR-005) |
| BR-E01 – BR-E07 | BR-007 – BR-013 |
| BR-W01 – BR-W10 | BR-014 – BR-023 |
| BR-L01 – BR-L08 | BR-024 – BR-031 |

## 6. Status lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted
    Draft --> Cancelled
    Submitted --> InReview
    Submitted --> Cancelled
    InReview --> InReview: approve current step
    InReview --> Approved: final approval
    InReview --> Rejected: reject
    InReview --> Cancelled: authorised cancellation
    Approved --> [*]
    Rejected --> [*]
    Cancelled --> [*]
```

`InReview` is the request-level status. The active step is stored on the approval task, never inferred from the request status alone; without it, a multi-level approval cannot tell which approver is next.

## 7. Rules that are deliberately not asserted

- Statutory leave entitlements and public-holiday calendars are tenant configuration, not product rules.
- Retention periods and lawful basis for processing employee data are jurisdiction questions; see [Privacy Requirements](../08-security/privacy-requirements.md).
- Payroll rounding, tax and contribution rules are out of scope entirely.

## Completion Criteria

- [x] Every rule is testable and names where it is enforced.
- [x] Every rule has a scenario.
- [x] Source-to-current id mapping is recorded.
- [x] Rules that depend on law or tenant policy are excluded and pointed at their owner document.
