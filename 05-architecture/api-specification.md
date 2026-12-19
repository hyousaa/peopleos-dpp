---
id: PEOPLEOS-05-api-specification
title: API Specification — PeopleOS
domain: 05-architecture
tier: mandatory
status: approved
version: 1.10.0
owner: architect
contributors: [engineering-lead, qa-lead]
created: 2026-11-26
last_updated: 2026-12-13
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
| API-001 | POST | `/auth/login` | Authenticate, issue session. Optional `tenant` slug; `409 TENANT_REQUIRED` when the email exists in more than one tenant and no slug is supplied | public |
| API-002 | POST | `/auth/logout` | Invalidate session | authenticated |
| API-003 | GET | `/me` | Current user, roles, scopes | authenticated |
| API-004 | GET | `/employees` | Employee directory with filters | `employee:read` |
| API-005 | POST | `/employees` | Create employee | `employee:create` |
| API-006 | GET | `/employees/{id}` | Employee detail | `employee:read` (scoped) |
| API-007 | POST | `/employees/{id}/change-requests` | Submit a data change request | `employee:change-request` |
| API-008 | GET | `/departments`, `/positions`, `/organisation/tree` | Organisation reference data and the tree required by AC-008.1 | `organisation:read` |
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
| API-020 | GET | `/notifications` | Own notifications, with `read_at` | authenticated |
| API-021 | POST | `/roles` | Create a role in the caller's tenant | `role:create` |
| API-022 | PATCH | `/roles/{id}` | Rename a role or set it inactive | `role:update` |
| API-023 | DELETE | `/roles/{id}` | Delete an unused role; `409 ROLE_IN_USE` when assigned | `role:update` |
| API-024 | PUT | `/roles/{id}/permissions` | Replace the permission set; `422 BR-INVALID-PERMISSION` for an unknown `resource:action` | `role:update` |
| API-025 | GET | `/permissions` | Permission catalogue for role administration | `role:read` |
| API-026 | GET | `/users` | Tenant users with status and roles | `user:read` |
| API-027 | POST | `/users` | Create a user linked to an employee; `409 ACCOUNT_EXISTS` if one is active | `user:create` |
| API-028 | PATCH | `/users/{id}` | Change status or roles; deactivation revokes sessions | `user:update` / `user:deactivate` |
| API-029 | POST | `/auth/password-reset` | Issue a single-use reset token, valid 30 minutes | public |
| API-030 | POST | `/auth/password-reset/confirm` | Set a new password and revoke all sessions | public, token bound |
| API-031 | POST | `/departments` | Create a department; `409 DEPARTMENT_EXISTS` on duplicate name | `department:create` |
| API-032 | PATCH | `/departments/{id}` | Rename, move or deactivate a department | `department:update` |
| API-033 | DELETE | `/departments/{id}` | Delete an empty department; `409 DEPARTMENT_IN_USE` when employees remain | `department:update` |
| API-034 | POST | `/positions` | Create a position; `409 POSITION_EXISTS` on duplicate title | `position:create` |
| API-035 | PATCH | `/positions/{id}` | Rename or deactivate a position | `position:update` |
| API-036 | DELETE | `/positions/{id}` | Delete an unused position; `409 POSITION_IN_USE` when referenced | `position:update` |
| API-037 | PATCH | `/notifications/{id}` | Mark a notification read | authenticated, owner |
| API-038 | GET | `/employees/{id}/history` | Applied change history with actor, time and before/after (AC-013) | `employee:read` (scoped) |
| API-039 | GET | `/workflow-definitions` | Definitions with versions and steps | `workflow:read` |
| API-040 | GET | `/workflows/requests/{id}` | Request detail with its transition history (AC-018.1) | `request:read` (scoped) |
| API-041 | GET | `/leaves` | Own leave history with final status and dates (AC-024.1) | `leave:read` |
| API-042 | POST | `/leaves/{instanceId}/cancel` | Cancel a request; an approved leave gets a reversal, never an edit (BR-023, BR-030) | `leave:request` |
| API-043 | GET | `/leave-types` | Active leave types with annual days | `leave-policy:read` |
| API-044 | POST | `/leave-types` | Create a leave type; `409 LEAVE_TYPE_EXISTS` on duplicate name | `leave-policy:manage` |
| API-045 | PATCH | `/leave-types/{id}` | Rename or change annual days | `leave-policy:manage` |
| API-046 | DELETE | `/leave-types/{id}` | Soft-delete an unused type; `409 LEAVE_TYPE_IN_USE` when referenced | `leave-policy:manage` |
| API-047 | GET | `/roles` | Roles with granted permission keys and user counts | `role:read` |

System roles (`is_system`) reject `PATCH /roles/{id}` and `PUT /roles/{id}/permissions` with `409 ROLE_SYSTEM` (DEC-059).
| API-048 | GET | `/audit-logs/export` | Audit CSV with a SHA-256 checksum header (DEC-055) | `audit:read`, tenant scope |
| API-049 | GET | `/audit-logs/verify` | Verify the audit hash chain; reports checked, unchained, ok and the first broken entry | `audit:read`, tenant scope |

Administrative endpoints (API-021 to API-037) follow the same scope predicate: the tenant comes from the session, never from the request body. Role and organisation administration is the Foundation surface. The reset flow uses a single-use token bound to one user, not an account identifier supplied by the caller.

## 3. Rules every endpoint obeys

1. **Authentication then tenant then authorisation.** No endpoint resolves tenant from input, with one pre-authentication exception: `POST /auth/login` accepts an optional `tenant` slug because an email is only unique within a tenant (DEC-022). The slug selects a tenant for that request only; it never sets or overrides the session tenant afterwards.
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
