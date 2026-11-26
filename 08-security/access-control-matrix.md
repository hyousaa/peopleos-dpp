---
id: PEOPLEOS-08-access-control-matrix
title: Access Control Matrix — PeopleOS
domain: 08-security
tier: recommended
status: approved
version: 1.0.0
owner: security-lead
contributors: [product-manager, engineering-lead, qa-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [authentication-authorization, data-classification]
feeds: [user-stories, test-scenarios, security-test-plan, audit-logging, wireframe-spec]
applies_to: [enterprise, web]
---

# Access Control Matrix — PeopleOS

> Written for this repository. The roles and scopes come from [Authentication & Authorization](../05-architecture/authentication-authorization.md); this matrix makes each role × resource cell explicit so it can be tested (TS-040).

## 1. Roles

| Role | Description | Assigned how | Principal type | Persona |
|---|---|---|---|---|
| System Administrator | Manages users, roles, organisation, platform settings | Account creation | Human | PER-01 |
| HR Administrator | Owns employee master data and HR operations | Account creation | Human | PER-02 |
| Department Manager | Approves requests for their subtree | Account creation | Human | PER-03 |
| Employee | Self-service: own profile and own requests | Account creation | Human | PER-04 |
| Internal Auditor | Read-only oversight within the tenant | Account creation | Human | PER-05 |

No service account or integration client exists at MVP (INT-001/002 deferred).

## 2. Permission matrix

**Actions:** **C** create · **R** read · **U** update · **D** deactivate/soft-delete · **X** a named special action · **–** no access · **own** only the caller's record · **dept** only the caller's department subtree · **tenant** all records in the caller's tenant.

| Resource | System Admin | HR Admin | Department Manager | Employee | Auditor |
|---|---|---|---|---|---|
| Users | C R U D (tenant) | R (tenant) | R own | R own | – |
| Roles / permissions | C R U D (tenant) | – | – | – | R (read definitions only) |
| Departments | C R U D (tenant) | R (tenant) | R (dept) | – | R (tenant) |
| Positions | C R U D (tenant) | C R U D (tenant) | R (dept) | – | R (tenant) |
| Employee records | R (tenant) | C R U (tenant) | R (dept) | R own, X: request change | R (tenant) |
| Sensitive fields (salary, status) | – | U via approval | – | – | R |
| Requests | R (tenant) | C R (tenant) | R (dept), X: decide | C, R own, X: cancel own | R (tenant) |
| Approvals | – | R | X: decide (dept) | – | R |
| Leave balances | R (tenant) | R (tenant) | R (dept) | R own, X: request | R (tenant) |
| Leave policy | – | C R U D (tenant) | – | – | R |
| Workflow definitions | – | C R U (tenant), X: activate | – | – | R |
| Notifications | R own | R own | R own | R own, X: mark read | R own |
| Audit log | R (tenant) | R (scoped) | – | – | R (tenant) |
| Dashboard | R (tenant) | R (tenant) | R (dept) | – | – |

## 3. Ownership and tenant rules

| ID | Rule | Applies to | Business rule / SR |
|---|---|---|---|
| BR-001 | Every tenant has a unique identifier | All | SR-002 |
| BR-004 | Cross-tenant access is rejected, never silently filtered | All | SR-002 |
| BR-005 | Tenant context is validated on every business request | All | SR-002 |
| BR-011 | An employee cannot change their own salary or employment status | Sensitive fields | SR-001 |
| Scope | A `department`-scoped manager querying outside their subtree receives 404 | Employee, request, leave | authentication-authorization |
| Scope | An `own`-scoped employee receives 403 on another employee's id | Employee records | authentication-authorization |

## 4. Privileged access

| Access | Who | Approval | Duration | Audit / alert |
|---|---|---|---|---|
| Tenant user/role administration | System Administrator | Not applicable (their role) | Standing | Role changes audited (SR-007) |
| Audit log read | Auditor, HR (scoped) | Assigned role | Standing | Access to audit is itself audited |
| Database direct access | Engineering | Change/task reference | Per task | Assumed host access; out of app scope |
| Break-glass emergency access | Not implemented at MVP | — | — | Recorded as absent, not claimed |

## 5. Lifecycle and review

| Event | Required action |
|---|---|
| Role granted or changed | Audited with actor and before/after; effective immediately |
| User deactivated | All sessions deleted (AC-004.2); history retained |
| Employee leaves the tenant | HR sets status `terminated`; account deactivated |
| Periodic review | Each release, the matrix is re-read against the permission catalogue |
| Dormant accounts | Deactivated after a tenant-defined period |

## 6. Verification

| Check | Method | Scenario |
|---|---|---|
| Every "–" cell is denied | Automated authorisation tests per role and resource | TS-040 |
| Cross-tenant attempts fail | Negative tests with two tenants | TS-002 |
| Scope predicates hold (dept subtree, own) | Negative tests with an out-of-scope id | TS-006, TS-011 |
| Privileged actions are audited | Inspection of audit events | TS-013 |

## Completion Criteria

- [x] Every role in the PRD and personas has a column; no undefined roles exist.
- [x] Every resource in the data model has permissions per role, with default deny.
- [x] Ownership and tenant rules reference business-rule and requirement IDs.
- [x] Privileged access is scoped and audited; absent capabilities are stated.
- [x] A review cadence and joiner/leaver process exist.
- [x] Each permission is covered by a story and a test.
