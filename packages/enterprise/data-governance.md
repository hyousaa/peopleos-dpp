---
id: PEOPLEOS-PKG-enterprise-data-governance
title: Data Governance — PeopleOS
domain: package-enterprise
tier: package
status: draft
version: 1.0.0
owner: data-owner
contributors: [compliance-lead, security-lead, engineering-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [data-classification, privacy-requirements, data-model]
feeds: [audit-logging, compliance-assessment, enterprise-integration, backup-and-recovery, test-data-management]
applies_to: [enterprise, web]
---

# Data Governance — PeopleOS

> Written for this repository. The source session required "least privilege and data minimisation" but not a governance model; this package document defines one for an enterprise deployment, scoped to what the artifact can support.

## 1. Roles and accountability

| Role | Responsibility | Person / team |
|---|---|---|
| Data owner (per domain) | Decides purpose, access, retention and sharing | Product |
| Data steward | Maintains definitions and quality | Engineering |
| Data custodian (technical) | Implements controls, storage, backup | Engineering |
| Privacy contact | Advises on obligations | Product / Legal |
| Data consumers | Follow rules; report issues | All users |

## 2. Data domains and ownership

| Domain | Key entities | Owner | Source of truth | Classification | Shared externally? |
|---|---|---|---|---|---|
| Identity | users, sessions, credentials | Engineering | This system | Restricted | No |
| Organisation | departments, positions | Product | This system | Internal | No |
| Employee | employees, employment_histories, changes | Product | This system (unless INT-003 HRIS adopted) | Confidential | Within tenant |
| Workflow | definitions, versions, instances | Product | This system | Confidential | No |
| Leave | types, balances, transactions | Product | This system | Confidential | Within tenant |
| Audit | audit_logs | Engineering | This system | Confidential | Auditor/regulator |

## 3. Policies

| Policy area | Rule | Basis | Enforcement |
|---|---|---|---|
| Access | Need-to-know; role- and scope-based; periodic review | SR-002; access-control-matrix | Middleware + repository |
| Retention and deletion | Soft delete for employees; append-only audit; deactivation for users | Privacy Requirements | Soft-delete columns |
| Quality | Field-level validation; uniqueness constraints | BR-007 – BR-009 | DB constraints |
| Sharing and transfer | Tenant-scoped; no cross-border transfer in the demo | Privacy Requirements | Tenant isolation |
| Secondary use | Events carry no personal data | Event Tracking Plan | Service-layer emission |
| Test/non-production use | Synthetic only | Test Data Management | Seeding |
| Lineage | This document plus the Data Model | — | Documentation |

## 4. Processes

| Process | Trigger | Owner | Record |
|---|---|---|---|
| Data access request/approval | New role or scope | Data owner | Access matrix update |
| Data quality issue | Validation failure | Engineering | Issue tracker |
| Data subject request | Employee asks HR | HR Admin | Employee change request |
| Retention review and disposal | Periodic | Product | Soft-delete/archive log |
| New data collection approval | Any new personal field | Data owner | Decision log entry |
| Incident involving data | See [Incident Management](../09-release-ops/incident-management.md) | Engineering | Incident record |

## 5. Controls and monitoring

| Control | Evidence | Frequency | Owner |
|---|---|---|---|
| Access recertification | Matrix re-read against permission catalogue | Per release | Security |
| Retention job execution | Soft-delete reports | Per release | Engineering |
| Data quality metrics | Constraint violation logs | Continuous | Engineering |
| Policy exceptions | EX-01, EX-02 in security-requirements | Per release | Security |

## 6. Exceptions and escalation

Exceptions are requested in writing, approved by the data owner, time-limited and recorded against a `RISK-` id. Disputes between owners escalate to the product manager.

## Completion Criteria

- [x] Every data domain has a named owner, source of truth and classification.
- [x] Policies for access, retention, quality, sharing and non-production use are defined with their basis.
- [x] Processes have owners, triggers and records.
- [x] Controls produce reviewable evidence on a schedule.
- [x] No legal obligation is asserted without a verified reference.
