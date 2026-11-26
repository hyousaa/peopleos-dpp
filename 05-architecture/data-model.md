---
id: PEOPLEOS-05-data-model
title: Data Model — PeopleOS
domain: 05-architecture
tier: mandatory
status: approved
version: 1.0.0
owner: architect
contributors: [business-analyst]
created: 2026-11-26
last_updated: 2026-11-26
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

## 5. Retention and deletion

| Data | Behaviour |
|---|---|
| Employee record | Soft delete; never physically removed through the app |
| Audit event | Never deleted through the app; partitioned by month |
| Session | Deleted on logout or expiry |
| Notification | Retained; older than 180 days archived |
| Leave transaction | Append-only |

## 6. What this model deliberately does not hold

Salary amounts, bank details, tax identifiers, attendance records, documents. None is in MVP scope, and storing them would imply a security obligation the product does not meet.

## Completion Criteria

- [x] Every entity in the requirement set has a table.
- [x] Isolation, history and idempotency are enforced by constraints where possible.
- [x] Key tables list columns and constraints.
- [x] Excluded data is named, with the reason.
