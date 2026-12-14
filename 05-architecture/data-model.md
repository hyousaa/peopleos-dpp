---
id: PEOPLEOS-05-data-model
title: Data Model — PeopleOS
domain: 05-architecture
tier: mandatory
status: approved
version: 1.3.1
owner: architect
contributors: [business-analyst]
created: 2026-11-26
last_updated: 2026-12-13
depends_on: [prd, business-rules, glossary]
feeds: [api-specification, data-classification, test-data-management, privacy-requirements]
applies_to: [enterprise, web]
---

# Data Model — PeopleOS

## 1. Entities by domain

| Domain | Tables |
|---|---|
| Tenant | `tenants` |
| Identity | `users`, `sessions`, `password_resets` |
| Authorization | `roles`, `permissions`, `user_roles`, `role_permissions` |
| Organization | `departments`, `positions` |
| Employee | `employees`, `employment_histories`, `employee_changes` |
| Workflow | `workflow_definitions`, `workflow_versions`, `workflow_steps` |
| Request | `workflow_instances`, `approval_tasks`, `approval_histories` |
| Leave | `leave_types`, `leave_balances`, `leave_transactions` |
| Notification | `notifications` |
| Audit | `audit_logs` |

## 2. Relationships

```mermaid
erDiagram
    TENANTS ||--o{ USERS : contains
    TENANTS ||--o{ EMPLOYEES : contains
    TENANTS ||--o{ DEPARTMENTS : contains
    TENANTS ||--o{ POSITIONS : contains
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned
    ROLES ||--o{ ROLE_PERMISSIONS : grants
    EMPLOYEES ||--o| USERS : linked
    DEPARTMENTS ||--o{ DEPARTMENTS : parent_of
    DEPARTMENTS ||--o{ EMPLOYEES : contains
    POSITIONS ||--o{ EMPLOYEES : assigned
    WORKFLOW_DEFINITIONS ||--o{ WORKFLOW_VERSIONS : has
    WORKFLOW_VERSIONS ||--o{ WORKFLOW_STEPS : defines
    WORKFLOW_VERSIONS ||--o{ WORKFLOW_INSTANCES : instantiates
    WORKFLOW_INSTANCES ||--o{ APPROVAL_TASKS : contains
    APPROVAL_TASKS ||--o{ APPROVAL_HISTORIES : records
    EMPLOYEES ||--o{ WORKFLOW_INSTANCES : requests
    EMPLOYEES ||--o{ LEAVE_BALANCES : owns
    LEAVE_BALANCES ||--o{ LEAVE_TRANSACTIONS : has
    EMPLOYEES ||--o{ AUDIT_LOGS : acts_on
```

## 3. Design rules

| Rule | Reason |
|---|---|
| UUID primary keys | No cross-tenant enumeration by sequence; merge-safe |
| `tenant_id` on every business table, part of the unique constraints | Isolation enforced in schema, not only in code (ADR-0003) |
| Foreign keys and unique constraints declared, not implied | Catches duplicate employee number and email at the database |
| UTC timestamps, `timestamptz` | Leave calendars are tenant-local, storage is not |
| Soft delete for employees, departments, positions, leave types | History and references must survive (BR-013) |
| Append-only for `audit_logs` and `leave_transactions` | Both are evidence (ADR-0005, DEC-008) |
| `workflow_version_id` on `workflow_instances` | Reproducibility (ADR-0004) |
| Optimistic lock column on `approval_tasks` and `leave_balances` | Prevents double decision and double debit |
| Effective-dated `employment_histories` rows | No overwriting of a past employment state |

## 4. Key tables

### employees

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk |
| tenant_id | uuid | fk tenants, not null |
| employee_number | text | unique (tenant_id, employee_number) |
| work_email | text | unique (tenant_id, lower(work_email)) |
| full_name | text | not null |
| department_id | uuid | fk departments, not null |
| position_id | uuid | fk positions, not null |
| manager_id | uuid | fk employees, nullable |
| user_id | uuid | nullable, fk users, unique when set |
| status | enum | pending_activation, active, inactive, terminated |
| hired_on | date | not null |
| deleted_at | timestamptz | nullable (soft delete) |

### workflow_instances

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk |
| tenant_id | uuid | fk tenants |
| workflow_definition_id | uuid | fk |
| workflow_version_id | uuid | fk, immutable once set |
| request_type | enum | onboarding, employee_change, leave |
| requester_employee_id | uuid | fk employees |
| subject_employee_id | uuid | fk employees, nullable |
| status | enum | draft, submitted, in_review, approved, rejected, cancelled |
| payload | jsonb | validates against the version's field contract |
| created_at / updated_at | timestamptz | |

### approval_tasks

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk |
| tenant_id | uuid | fk tenants |
| instance_id | uuid | fk workflow_instances |
| step_order | int | unique (instance_id, step_order) |
| approver_employee_id | uuid | fk employees, resolved at step activation |
| status | enum | pending, approved, rejected, cancelled |
| decided_at | timestamptz | nullable |
| version | int | optimistic lock |

Unique `(instance_id, step_order)` plus the optimistic lock is what makes "exactly one decision" enforceable in the database rather than in code (BR-022).

### leave_transactions

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk |
| tenant_id | uuid | fk tenants |
| balance_id | uuid | fk leave_balances |
| delta_days | numeric(5,2) | non-zero |
| reason | enum | grant, approval, reversal, adjustment |
| instance_id | uuid | nullable, fk workflow_instances |
| idempotency_key | text | unique |
| created_at | timestamptz | |

`leave_balances.remaining` is a cached projection of the sum of transactions, rebuilt in the same transaction. The unique `idempotency_key` is what makes a repeated approval harmless (BR-028).

### tenants

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk, default `gen_random_uuid()` |
| name | text | not null |
| slug | text | unique when set; the login selector (DEC-022) |
| created_at | timestamptz | not null, default now |

`slug` is nullable only so historical rows and test fixtures remain valid; seeded tenants always carry one. Login uses it solely to disambiguate an email that exists in more than one tenant, as recorded in DEC-022.

### users

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk; unique `(tenant_id, id)` |
| tenant_id | uuid | fk tenants, not null |
| email | text | not null; unique `(tenant_id, lower(email))` |
| password_hash | text | Argon2id string with parameters, never reversible |
| state | enum | `account_state`: active, inactive, suspended; default active |
| failed_logins | int | default 0 |
| locked_until | timestamptz | nullable |
| created_at / updated_at | timestamptz | not null, default now |

### sessions

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk |
| tenant_id | uuid | fk `(tenant_id, user_id)` to users |
| user_id | uuid | as above; index `(tenant_id, user_id)` |
| token_hash | bytea | unique; SHA-256 of the opaque 256-bit token, token never stored |
| created_at / last_seen_at | timestamptz | not null, default now |
| expires_at | timestamptz | not null, absolute lifetime 12 h |
| ip | inet | nullable |

### password_resets

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk |
| tenant_id / user_id | uuid | fk `(tenant_id, user_id)` to users, cascade |
| token_hash | bytea | unique; hashed single-use token |
| expires_at | timestamptz | not null, 30 minutes |
| used_at | timestamptz | nullable, set on use |
| created_at | timestamptz | not null, default now |

### roles

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk; unique `(tenant_id, id)` |
| tenant_id | uuid | fk tenants, not null |
| name | text | not null, unique `(tenant_id, name)` |
| scope | enum | `permission_scope`: tenant, department, own |
| is_system | boolean | default false |
| created_at | timestamptz | not null, default now |

### permissions

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk |
| resource | text | not null, `resource:action` catalogue |
| action | text | not null, unique `(resource, action)` |

Permissions are global, not tenant data. The MVP catalogue is in [Authentication & Authorization](authentication-authorization.md#3-permission-catalogue-mvp).

### role_permissions

| Column | Type | Constraint |
|---|---|---|
| tenant_id | uuid | fk `(tenant_id, role_id)` to roles |
| role_id | uuid | part of pk `(role_id, permission_id)` |
| permission_id | uuid | fk permissions |

### user_roles

| Column | Type | Constraint |
|---|---|---|
| tenant_id | uuid | fk `(tenant_id, user_id)` and `(tenant_id, role_id)` |
| user_id | uuid | part of pk `(user_id, role_id)` |
| role_id | uuid | as above |

### departments

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk; unique `(tenant_id, id)` |
| tenant_id | uuid | fk tenants, not null |
| name | text | not null; partial unique `(tenant_id, lower(name))` where not deleted |
| parent_id | uuid | nullable, fk `(tenant_id, parent_id)` to departments |
| manager_employee_id | uuid | nullable, fk `(tenant_id, manager_employee_id)` to employees; the assignment recorded by AC-007.1 and DEC-024 |
| deleted_at | timestamptz | nullable soft delete |

The manager is an employee, not a user: approval resolution needs the person's reporting position, and an employee can exist before an account does. A manager change writes an audit event with the previous and new value (AC-007.2).

### positions

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk; unique `(tenant_id, id)` |
| tenant_id | uuid | fk tenants, not null |
| title | text | not null; partial unique `(tenant_id, lower(title))` where not deleted |
| deleted_at | timestamptz | nullable soft delete |

### employment_histories

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk |
| tenant_id / employee_id | uuid | fk `(tenant_id, employee_id)` to employees |
| department_id | uuid | fk `(tenant_id, department_id)` to departments |
| position_id | uuid | fk `(tenant_id, position_id)` to positions |
| manager_id | uuid | nullable fk `(tenant_id, manager_id)` to employees |
| status | enum | `employee_status` |
| effective_from | date | not null; unique `(employee_id, effective_from)` |
| effective_to | date | nullable, `>= effective_from` |

### employee_changes

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk |
| tenant_id / employee_id | uuid | fk `(tenant_id, employee_id)` to employees |
| instance_id | uuid | nullable fk `(tenant_id, instance_id)` to workflow_instances |
| field | text | not null |
| old_value / new_value | jsonb | nullable; new value is not written before final approval |
| applied_at | timestamptz | nullable |
| created_at | timestamptz | not null, default now |

### workflow_definitions

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk; unique `(tenant_id, id)` |
| tenant_id | uuid | fk tenants, not null |
| name | text | not null, unique `(tenant_id, name)` |
| created_at | timestamptz | not null, default now |

### workflow_versions

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk; unique `(tenant_id, id)` |
| tenant_id / definition_id | uuid | fk `(tenant_id, definition_id)` to workflow_definitions |
| version_number | int | not null, unique `(definition_id, version_number)` |
| is_active | boolean | default false; at most one active per definition |
| created_at | timestamptz | not null, default now |

### workflow_steps

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk |
| tenant_id / version_id | uuid | fk `(tenant_id, version_id)` to workflow_versions |
| step_order | int | not null, `> 0`, unique `(version_id, step_order)` |
| approver_rule | text | `manager`, `role:<name>` or `user:<uuid>`; validated when the version is saved (DEC-026) |

### approval_histories

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk |
| tenant_id / task_id | uuid | fk `(tenant_id, task_id)` to approval_tasks |
| actor_employee_id | uuid | fk `(tenant_id, actor_employee_id)` to employees |
| decision | enum | `task_status` |
| comment | text | nullable, required by US-017 for rejection |
| decided_at | timestamptz | not null, default now |

### leave_types

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk; unique `(tenant_id, id)` |
| tenant_id | uuid | fk tenants, not null |
| name | text | not null; partial unique `(tenant_id, lower(name))` where not deleted |
| annual_days | numeric(5,2) | not null, `>= 0` |
| deleted_at | timestamptz | nullable soft delete |

### leave_balances

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk; unique `(tenant_id, id)` |
| tenant_id / employee_id | uuid | fk `(tenant_id, employee_id)` to employees |
| leave_type_id | uuid | fk `(tenant_id, leave_type_id)` to leave_types |
| year | int | not null; unique `(employee_id, leave_type_id, year)` |
| remaining | numeric(5,2) | not null, `>= 0`, cached projection of transactions |
| version | int | default 0, optimistic lock |

### notifications

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk |
| tenant_id / user_id | uuid | fk `(tenant_id, user_id)` to users; index `(tenant_id, user_id, created_at desc)` |
| kind | text | not null |
| payload | jsonb | not null, default `{}` |
| read_at | timestamptz | nullable |
| archived_at | timestamptz | nullable |
| created_at | timestamptz | not null, default now |

### audit_logs

| Column | Type | Constraint |
|---|---|---|
| id | uuid | pk |
| tenant_id | uuid | fk tenants, not null; index `(tenant_id, occurred_at desc)` |
| occurred_at | timestamptz | not null, default now |
| actor_user_id | uuid | nullable |
| action / entity_type | text | not null |
| entity_id | uuid | nullable |
| before_value / after_value | jsonb | nullable; never secrets or full documents |
| request_id | text | nullable correlation id |
| ip | inet | nullable |

Every tenant-scoped parent exposes `UNIQUE (tenant_id, id)` so children reference it with a composite foreign key: a row cannot point at another tenant's parent (ADR-0003). The application role `peopleos_app` has no `UPDATE` or `DELETE` on `audit_logs` and `leave_transactions`; both tables are append-only to the application (ADR-0005, DEC-008).

## 5. Retention and deletion

| Data | Behaviour |
|---|---|
| Employee record | Soft delete; never physically removed through the app |
| Audit event | Never deleted through the app; monthly partitioning deferred until volume warrants it |
| Session | Deleted on logout or expiry |
| Notification | Retained; older than 180 days archived |
| Leave transaction | Append-only |

## 6. What this model deliberately does not hold

Salary amounts, bank details, tax identifiers, attendance records, documents. None is in MVP scope, and storing them would imply a security obligation the product does not meet.

## Completion Criteria

- [x] Every entity in the requirement set has a table.
- [x] Isolation, history and idempotency are enforced by constraints where possible.
- [x] All 24 tables list columns and constraints.
- [x] Excluded data is named, with the reason.
