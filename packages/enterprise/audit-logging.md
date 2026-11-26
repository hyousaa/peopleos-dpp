---
id: PEOPLEOS-PKG-enterprise-audit-logging
title: Audit Logging Requirements — PeopleOS
domain: package-enterprise
tier: package
status: draft
version: 1.0.0
owner: security-lead
contributors: [engineering-lead, compliance-lead, product-manager]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [security-requirements, access-control-matrix, observability-strategy]
feeds: [data-model, test-strategy, compliance-assessment, user-stories, incident-management]
applies_to: [enterprise, web]
---

# Audit Logging Requirements — PeopleOS

> Written for this repository. The source session required an immutable audit trail (BR-012, NFR-010); this package document specifies what an enterprise buyer would audit, beyond the MVP implementation. Storage and privilege design are in [ADR-0005](../05-architecture/adr.md).

## 1. Audit objectives

| Objective | Question the log must answer | Source |
|---|---|---|
| Accountability | Who changed an employee's status, and through which request? | SR-007 |
| Investigation | What did a compromised account access? | SR-007 |
| Customer assurance | Which HR/admin actions touched our data? | SR-007 |
| Compliance evidence | Evidence that approvals and reviews happened | CMP-001 (candidate) |

Audit logging is **not** compliance certification; that distinction is stated throughout.

## 2. Auditable events

| Category | Events | Actor types | Details captured |
|---|---|---|---|
| Authentication | Sign-in success/failure, password reset, session revocation | All users | actor, method, outcome |
| Authorisation and roles | Role/permission change, user-role assignment | Admin | before/after |
| Data access | Read of sensitive records (auditor, HR), export | HR, auditor | record ids, purpose |
| Data change | Employee create/update/status, leave grant/adjust | HR, workflow | before/after (minimised) |
| Workflow configuration | Definition create, version activation | HR | version id |
| Approval | Decision recorded (approve/reject) | Manager, HR | task id, decision, reason |
| Lifecycle | Tenant/user/employee deactivation | Admin, HR | before/after |
| Audit system itself | Access to audit data, privilege changes | Admin | actor, action |

## 3. Record format

| Field | Description |
|---|---|
| `event_id`, `timestamp` (UTC) | Unique, ordered |
| `tenant_id`, `actor_id`, `actor_role` | Who, where |
| `action`, `entity`, `entity_id` | What |
| `outcome` | success / failure / denied |
| `request_id` | Correlation id (NFR-009) |
| `changes` | Field-level before/after, sensitive values masked |
| `reason` | Justification/approval reference where applicable |

## 4. Integrity, storage and access

| Topic | Requirement |
|---|---|
| Tamper resistance | Append-only table; app role has INSERT/SELECT only, no UPDATE/DELETE (ADR-0005) |
| Completeness | A mutating transaction that fails writes no audit row; success writes exactly one (AC-025.2) |
| Retention | Long; partitioned by month; archival, not deletion through the app |
| Access | Restricted roles; access to the audit trail is itself audited |
| Tenant access | A tenant auditor reads only their tenant's events (AC-025.3) |
| Time | UTC, synchronised |
| Privacy | Personal data minimised; sensitive values masked |

## 5. Reporting and review

| Item | Requirement |
|---|---|
| Search and filtering | By actor, entity, action, time |
| Export | CSV/JSON export for evidence (INT-005 candidate for SIEM) |
| Alerts on suspicious patterns | Privilege drift (MON-005), approval anomaly (MON-004) |
| Periodic reviews | Access review per release |

## 6. Testing

Covered by TS-013: every auditable event produces a correct record; tamper attempts are blocked at the DB privilege level; retention and access controls verified; completeness under failure (rollback writes none).

## Completion Criteria

- [x] Audit objectives trace to security requirements.
- [x] Auditable events cover authentication, roles, data access/change, configuration, approval and the audit system itself.
- [x] Record format identifies who, what, when, where, outcome and reason with minimal personal data.
- [x] Integrity, retention, access and tenant visibility are defined.
- [x] Review process and tests exist.
