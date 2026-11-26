---
id: PEOPLEOS-05-api-specification
title: API Specification — PeopleOS
domain: 05-architecture
tier: mandatory
status: approved
version: 1.0.0
owner: architect
contributors: [engineering-lead, qa-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [prd, business-rules, data-model]
feeds: [test-plan, component-design, deployment-plan]
applies_to: [enterprise, web]
---

# API Specification — PeopleOS

REST over JSON, versioned in the path. The OpenAPI document generated from the code is the implementation contract; this page records the surface and the rules that apply to all of it.

## 1. Conventions

| Rule | Detail |
|---|---|
| Base path | `/api/v1` |
| Tenant | From session only. A `tenant_id` in body or query is ignored, and its presence is logged as a client defect |
| Auth | Session token in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie |
| Pagination | `?page=&per_page=` (max 100), response carries `meta.total` |
| Filtering | Explicit allow-listed query parameters per endpoint |
| Errors | `{code, message, field?, request_id}` with a stable machine `code` |
| Idempotency | `Idempotency-Key` header honoured on approval, rejection and leave submission |
| Concurrency | `If-Match` with the task version on approval decisions; mismatch returns 409 |
| Timestamps | RFC 3339, UTC |
| Audit | Mutating endpoints write an audit event in the same transaction |

## 2. Endpoint register

| ID | Method | Path | Purpose | Permission |
|---|---|---|---|---|
| API-001 | POST | `/auth/login` | Authenticate, issue session | public |
| API-002 | POST | `/auth/logout` | Invalidate session | authenticated |
| API-003 | GET | `/me` | Current user, roles, scopes | authenticated |
| API-004 | GET | `/employees` | Employee directory with filters | `employee:read` |
| API-005 | POST | `/employees` | Create employee | `employee:create` |
| API-006 | GET | `/employees/{id}` | Employee detail | `employee:read` (scoped) |
| API-007 | POST | `/employees/{id}/change-requests` | Submit a data change request | `employee:change-request` |
| API-008 | GET | `/departments`, `/positions` | Organisation reference data | `organisation:read` |
| API-009 | POST | `/workflows/requests` | Submit a workflow request | `request:create` |
| API-010 | GET | `/workflows/requests` | Request list, scoped | `request:read` |
| API-011 | POST | `/approvals/{taskId}/approve` | Approve the active task | `approval:decide` |
| API-012 | POST | `/approvals/{taskId}/reject` | Reject with reason | `approval:decide` |
| API-013 | GET | `/approvals/pending` | Tasks assigned to caller | `approval:decide` |
| API-014 | POST | `/leaves` | Submit a leave request | `leave:request` |
| API-015 | GET | `/leaves/balances` | Own balances (scoped) | `leave:read` |
| API-016 | GET | `/audit-logs` | Audit events | `audit:read` |
| API-017 | POST | `/workflow-definitions` | Create definition or version | `workflow:configure` |
| API-018 | POST | `/workflow-definitions/{id}/versions/{v}/activate` | Activate a version | `workflow:configure` |
| API-019 | GET | `/dashboard/summary` | Role-aware counts | role-dependent |
| API-020 | GET | `/notifications` | Own notifications | authenticated |

## 3. Rules every endpoint obeys

1. **Authentication then tenant then authorisation.** No endpoint resolves tenant from input.
2. **Scope predicate.** A permission alone is not enough; the scope (tenant, department, own) narrows the query.
3. **Validation before mutation.** Schema validation, then domain invariants; a rejected invariant returns 422 with the rule id in `code` (for example `BR-027`).
4. **No enumeration.** A cross-tenant or out-of-scope id returns 404, not 403, where the caller has no legitimate reason to know the resource exists.
5. **Consistent pagination.** Lists never return an unbounded set.

## 4. Approval decision contract

```
POST /api/v1/approvals/{taskId}/approve
If-Match: "7"
Idempotency-Key: 6b0c…

200 { "task": {...}, "instance_status": "in_review", "next_approver": {...} }
409 { "code": "APPROVAL_ALREADY_DECIDED", "message": "Already approved by D. Santoso at 14:02", ... }
403 { "code": "NOT_ACTIVE_APPROVER", ... }
422 { "code": "BR-018", "message": "Self-approval is not allowed for this workflow", ... }
```

The 409 message names the other actor. A generic "conflict" would leave the manager unable to tell whether they double-clicked or lost a race.

## 5. Versioning

Breaking changes require `/api/v2`. Additive fields are allowed in v1. Deprecation is announced in the release plan with a removal date; no endpoint is removed inside a milestone.

## 6. What is not in the API

Bulk import, file upload, PDF export, webhooks, public API keys, GraphQL. Each is a deliberate exclusion, not an omission.

## Completion Criteria

- [x] Every MVP capability has an endpoint.
- [x] Permissions are named per endpoint.
- [x] Rules that apply to all endpoints are stated once.
- [x] The concurrency contract is explicit.
- [x] Exclusions are listed.
