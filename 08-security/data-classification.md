---
id: PEOPLEOS-08-data-classification
title: Data Classification — PeopleOS
domain: 08-security
tier: recommended
status: approved
version: 1.0.0
owner: security-lead
contributors: [product-manager, engineering-lead, legal]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [architecture-overview, data-model]
feeds: [security-requirements, privacy-requirements, threat-model, access-control-matrix, backup-and-recovery, test-data-management]
applies_to: [enterprise, web]
---

# Data Classification — PeopleOS

> Written for this repository. The source session named sensitive data as a concern; the inventory below classifies every entity in the [Data Model](../05-architecture/data-model.md).

## 1. Classification scheme

| Level | Definition | Example in PeopleOS | Harm if exposed |
|---|---|---|---|
| **Public** | Intended for anyone | Login page, product name | None |
| **Internal** | Not secret, not for outsiders | Aggregated headcount counts, module names | Low |
| **Confidential** | Disclosure harms an individual or the tenant | Employee name, email, leave dates, employment status | Significant |
| **Restricted** | Disclosure causes severe harm or breaks obligations | Password hashes, session tokens, permission assignments | Severe |

## 2. Handling rules by level

| Rule | Public | Internal | Confidential | Restricted |
|---|---|---|---|---|
| Storage encryption | Not required | Recommended | Required | Required |
| Transport encryption | Required | Required | Required | Required |
| Who may access | Anyone | Staff | Need-to-know, tenant- and scope-based | Named services, audited |
| Allowed in logs/errors | Yes | Yes | **No** (mask or omit) | **Never** |
| Allowed in non-production | Yes | Yes | Synthetic only | Never real |
| Sharing with third parties | Free | Approval | Tenant-scoped, contract | Prohibited unless approved |
| Backup protection | Standard | Standard | Encrypted, access-controlled | Encrypted, separate access |
| Retention and deletion | Per policy | Per policy | Soft delete, tenant policy | Minimal, rotated |
| Labelling | Not needed | Header | Dataset label | Dataset label |

## 3. Data inventory and classification

| Data set | Entity / field (Data Model) | Level | Personal data? | Owner | Stored in | Shared with | Retention |
|---|---|---|---|---|---|---|---|
| Tenant registry | tenants.* | Internal | No (organisation) | Product | PostgreSQL | — | Life of tenant |
| Users | users.* | Confidential | Yes (work email) | Engineering | PostgreSQL | — | Life of account |
| Credentials | users.password_hash, sessions.* | Restricted | No | Engineering | PostgreSQL | — | Life of account / session |
| Roles and permissions | roles, permissions, user_roles | Restricted | Indirectly | Engineering | PostgreSQL | — | Life of tenant |
| Departments and positions | departments.*, positions.* | Internal | No | Product | PostgreSQL | — | Life of tenant |
| Employee records | employees.* | Confidential | Yes | Product | PostgreSQL | Within tenant | Employment + retention |
| Employment history | employment_histories.* | Confidential | Yes | Product | PostgreSQL | Within tenant | Employment + retention |
| Workflow definitions | workflow_definitions, versions, steps | Internal | No | Product | PostgreSQL | — | Life of tenant |
| Requests | workflow_instances (incl. payload) | Confidential | Possibly (subject employee) | Product | PostgreSQL | Within tenant | Per retention |
| Approval tasks and history | approval_tasks, approval_histories | Confidential | Yes (actor) | Product | PostgreSQL | Within tenant | Per retention |
| Leave data | leave_types, balances, transactions | Confidential | Yes | Product | PostgreSQL | Within tenant | Per retention |
| Notifications | notifications.* | Confidential | Yes | Product | PostgreSQL | Recipient only | 180 days |
| Audit log | audit_logs.* | Confidential | Yes (actor) | Engineering | PostgreSQL (append-only) | Auditor / compliance | Long, per policy |
| Application logs | — | Internal | Must not contain personal data | Engineering | Log store | — | Short |

## 4. Special cases

| Case | Rule |
|---|---|
| Derived or joined data (e.g. employee + audit) | Takes the highest level of its components |
| Aggregated headcount | May be Internal only when it cannot re-identify an individual |
| Data from third parties | None at MVP; SMTP processes only work email (PD-002) |
| Test and training data | Synthetic only; never copied from any real source (see [Test Data Management](../07-quality/test-data-management.md)) |

## 5. Ownership and review

| Item | Rule |
|---|---|
| Data owner responsibilities | Approve classification, access and sharing |
| Review cadence | Annually and on each new data type |
| Reclassification process | Request → owner approval → update inventory and tests |

## Completion Criteria

- [x] The scheme has few levels, each defined by harm, with an example.
- [x] Handling rules cover storage, transit, access, logging, non-production use, sharing, backup and deletion.
- [x] Every entity in the data model appears in the inventory with a level and an owner; personal data is flagged.
- [x] Derived and aggregated data rules are defined.
- [x] Rules are reflected in `SR-` requirements and test-data rules.
