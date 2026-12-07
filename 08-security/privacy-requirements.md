---
id: PEOPLEOS-08-privacy-requirements
title: Privacy Requirements — PeopleOS
domain: 08-security
tier: recommended
status: draft
version: 1.0.0
owner: product-manager
contributors: [legal, security-lead, engineering-lead]
created: 2026-11-26
last_updated: 2026-12-07
depends_on: [data-classification, data-model]
feeds: [security-requirements, compliance-assessment, user-stories, event-tracking-plan, backup-and-recovery, data-governance]
applies_to: [enterprise, web]
---

# Privacy Requirements — PeopleOS

> Written for this repository. The source session required "least privilege and data minimization" for employee data but did not address privacy law. This document records the requirements and, crucially, the questions that need a qualified reviewer — it does not assert legal compliance.

## 1. Personal data inventory

| ID | Data element | Whose data | Purpose | Necessary? | Source | Sensitivity | Shared with | Retention |
|---|---|---|---|---|---|---|---|---|
| PD-001 | Employee full name | Tenant employee | Identify the record | Yes | HR | Confidential | Within tenant only | Employment + retention |
| PD-002 | Work email | Tenant employee | Login and contact | Yes | HR | Confidential | Within tenant only | Employment + retention |
| PD-003 | Employee number | Tenant employee | Stable identifier | Yes | HR | Internal | Within tenant | Employment + retention |
| PD-004 | Department, position, manager | Tenant employee | Organisation and approver resolution | Yes | HR | Internal | Within tenant | Employment + retention |
| PD-005 | Employment status and history | Tenant employee | Records and audit | Yes | HR/workflow | Confidential | Within tenant | Employment + retention |
| PD-006 | Leave dates and type | Tenant employee | Absence processing | Yes | Employee | Confidential | Within tenant | Employment + retention |
| PD-007 | Audit actor and action | Tenant users | Accountability | Yes (BR-012) | System | Confidential | Tenant auditor / compliance | Append-only, long retention |
| PD-008 | Session and connection metadata | Tenant users | Security and diagnostics | Yes | System | Internal | Engineering | Short |

No special-category data (health details, biometrics, financial identifiers) is collected. **Sick leave** is a leave *type*, not a health record, and must never carry a diagnosis field; that constraint is deliberate.

## 2. Applicable obligations (to be identified and verified)

| Jurisdiction / sector | Law, regulation or contract | Applies? (why) | Key obligations identified | Verified by / date |
|---|---|---|---|---|
| Where employees work (e.g. Indonesia's PDP Law) | General data-protection law of the operating jurisdiction | Likely — product handles employee personal data | Lawful basis, notice, rights, breach notification | **Requires legal review** |
| Where the company operates | Local employment and data law | Likely | Employee-data processing rules | **Requires legal review** |
| Customer contracts | Enterprise data-processing terms | Possible — enterprise buyers will ask | Processing agreement, sub-processors | **Requires legal review** |
| Sector rules | HR/payroll sector rules | Only if payroll were in scope — it is not | — | Not applicable |

Nothing above is asserted as met. Each is a question for a qualified legal reviewer; this portfolio artifact does not process real personal data.

## 3. Privacy requirements catalog

Summarised here; the canonical NFR wording stays in [Non-Functional Requirements](../03-requirements/non-functional-requirements.md) where it affects the product.

| Topic | Requirement | Source | Priority | Verification |
|---|---|---|---|---|
| Notice | Users are told what employee data is held, why, and to whom it is visible, before or at collection | [Obligation] | Must | Inspection |
| Basis | The lawful basis for processing employee data is recorded by the tenant as controller | [Obligation] | Must | Inspection |
| Minimisation | Only PD-001 – PD-008 are collected; new fields require review | Policy | Must | Inspection |
| Retention | Employee records are soft-deleted and retained per tenant policy; audit is append-only | Policy | Must | Test |
| Rights handling | Access, correction and deletion requests can be received and fulfilled within the applicable time limit | [Obligation] | Must | Test |
| Processors | No processor handles personal data at MVP beyond optional SMTP | Policy | Must | Inspection |
| Cross-border | The demo does not transfer data across borders | Policy | Should | Inspection |
| Breach handling | Suspected breaches are triaged and notified per [Incident Management](../09-release-ops/incident-management.md) and applicable law | [Obligation] | Must | Exercise |

## 4. Individual rights handling

| Right | How a request is received | Identity check | Systems to search | Owner | Response time |
|---|---|---|---|---|---|
| Access | HR administrator export of the employee record | Session + role | employees, history, requests | HR Admin | Per tenant policy |
| Correction | Employee change request (UC-002) through approval | Authenticated employee | employee record | HR Admin | Per tenant policy |
| Deletion | Not supported as hard delete; anonymisation through tenant policy | HR Admin | employees (soft delete), audit (retained) | HR Admin | Per policy |
| Portability | Employee record export (CSV/JSON) | HR Admin | employees | HR Admin | Per policy |
| Objection | Out of scope for employee-of-tenant records | — | — | — | — |

The auditor role never sees data outside their tenant scope.

## 5. Processors, sharing and transfers

| Recipient | Role | Data | Purpose | Agreement | Location | Transfer mechanism |
|---|---|---|---|---|---|---|
| Optional SMTP relay (INT-004) | Processor | PD-002 (work email) for reset messages | Delivery | Tenant-configured | Tenant choice | Not assessed at MVP |

No other processor exists at MVP. Any analytics processor would need an entry here before use; see [Event Tracking Plan](../10-analytics/event-tracking-plan.md), which carries no personal data.

## 6. Design implications

Privacy appears in the product as: tenant-scoped visibility, masked support access (future), soft delete rather than hard delete, employee-initiated correction through approval, and an append-only audit that records who saw or changed what. These map to [User Stories](../03-requirements/user-stories.md) US-011 through US-013 and US-025.

## 7. Open questions

| # | Question | Owner | Due |
|---|---|---|---|
| 1 | Which data-protection law governs the demo's intended jurisdiction, and what are its employee-data obligations? | Product / Legal | Before any real deployment (deferred by DEC-015) |
| 2 | Does sick-leave tracking trigger special-category rules even without a diagnosis field? | Legal | Before any real deployment (deferred by DEC-015) |
| 3 | Is a data-protection impact assessment required before processing employee data? | Legal | Before any real deployment (deferred by DEC-015) |

DEC-015 records the deferral: R1 processes synthetic data only, so these questions gate a real deployment, not the demo build. The requirements catalog in §3 still applies to the product design.

## Completion Criteria

- [x] Every personal data element has a purpose, a justification and a retention period.
- [x] Applicable laws are recorded as questions with a named reviewer, not asserted from memory.
- [x] Requirements cover notice, basis, minimisation, retention, rights, processors, transfers and breach handling.
- [x] Each vendor processing personal data is listed (or its absence stated).
- [x] This document does not claim legal compliance.
