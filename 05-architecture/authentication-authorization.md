---
id: PEOPLEOS-05-authentication-authorization
title: Authentication and Authorization — PeopleOS
domain: 05-architecture
tier: mandatory
status: approved
version: 1.0.0
owner: security-lead
contributors: [architect]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [prd, business-rules, data-model]
feeds: [access-control-matrix, security-requirements, api-specification]
applies_to: [enterprise, web]
---

# Authentication and Authorization — PeopleOS

## 1. Authentication

| Aspect | Decision |
|---|---|
| Method | Email plus password; no SSO in MVP (DEC-010) |
| Password storage | Argon2id, per-user salt, parameters recorded with the hash so they can be upgraded |
| Password policy | Minimum 12 characters, no forced composition rules, checked against a small breached-password list |
| Session | Opaque random token (256-bit) stored hashed in `sessions`; cookie `HttpOnly`, `Secure`, `SameSite=Lax` |
| Session lifetime | 12 h absolute, 30 min idle; refresh on activity |
| Revocation | Deleting the session row; deactivating a user deletes all their sessions |
| Failed logins | Counted per account and per IP; progressive delay, then lockout with an audit event |
| Password reset | Single-use token, 30 min, invalidated on use; reset revokes all sessions |
| Account states | `active`, `inactive`, `suspended`; only `active` authenticates |

Deliberately absent in MVP: MFA, SSO/SAML, SCIM, API keys, device trust. Each is an enterprise requirement that would be misrepresented if claimed.

## 2. Authorization model

Three inputs decide every request: **role** (what), **scope** (where), **action** (how).

```
permission = resource:action           e.g. employee:update
scope      = tenant | department | own
```

A role is a named set of permissions plus a scope. A user holds roles within a tenant. Effective authorization is the union of roles, narrowed by the org scope.

### Scope semantics

| Scope | Meaning | Example |
|---|---|---|
| `tenant` | All records in the tenant | System administrator managing users |
| `department` | Records of the caller's department subtree | Manager approving team requests |
| `own` | Only records where the employee is the subject or requester | Employee reading their own profile |

Scope is evaluated in the repository predicate, not only in the handler. A `department`-scoped manager querying an employee outside their subtree receives 404.

## 3. Permission catalogue (MVP)

| Resource | Actions |
|---|---|
| `user` | read, create, update, deactivate |
| `role` | read, create, update, deactivate |
| `department` | read, create, update, deactivate |
| `position` | read, create, update, deactivate |
| `employee` | read, create, update, change-request, change-status |
| `request` | read, create, cancel |
| `approval` | read, decide |
| `leave` | read, request |
| `leave-policy` | read, manage |
| `workflow` | read, configure |
| `audit` | read |
| `dashboard` | read |

## 4. Default role composition

| Role | Scope | Key permissions |
|---|---|---|
| System Administrator | tenant | user:*, role:*, department:*, audit:read, dashboard:read |
| HR Administrator | tenant | employee:*, department:read, position:*, request:*, leave-policy:*, workflow:*, audit:read (scoped) |
| Department Manager | department | request:read, approval:*, leave:read (team), dashboard:read |
| Employee | own | employee:read (own), leave:request, request:create/read (own) |
| Internal Auditor | tenant read | audit:read, request:read, employee:read |

## 5. Privilege escalation defences

| Attack | Defence |
|---|---|
| Adding a role to self | `user:update` on self is refused; role assignment requires `role` scope above the assigned role |
| Sending another tenant id in the body | Tenant taken from session; body value ignored and logged |
| Requesting an approver task not assigned | Active-approver check against the persisted task, not the request payload |
| Forging a permission string | Permission strings validated against the catalogue at role-save time |
| Session fixation | New token on login; old token destroyed |
| Mass assignment of `status` or `salary` | Field allow-list per endpoint, not model binding |

## 6. What is not claimed

Multi-factor authentication, federated identity, and role-based access certification are not implemented. The product must not be described as SSO-ready or MFA-capable until they exist.

## Completion Criteria

- [x] Authentication mechanism and lifetime are decided.
- [x] Scope semantics are defined with an example each.
- [x] Permission catalogue covers every endpoint.
- [x] Escalation defences map to a concrete control.
- [x] Absent capabilities are named.
