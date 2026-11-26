---
id: PEOPLEOS-07-test-data-management
title: Test Data Management — PeopleOS
domain: 07-quality
tier: optional
status: draft
version: 1.0.0
owner: qa-lead
contributors: [engineering-lead, security-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [test-strategy, data-model]
feeds: [test-plan, test-case, performance-test-plan, security-test-plan]
applies_to: [enterprise, web]
---

# Test Data Management — PeopleOS

> Written for this repository. The source session required "seeded tenant, organisation and employee data for the demo" (DEP-02) but did not specify how; this document defines the data sets and rules.

## 1. Data needs

| ID | Data set | Used by | Entities (from Data Model) | Volume | Characteristics |
|---|---|---|---|---|---|
| DS-tenant-01 | Three isolated tenants with similar structure | TS-001 – TS-003, isolation | tenants, users, employees | 3 tenants | Deliberately similar names so a cross-tenant filter is the only thing that hides data |
| DS-org-01 | Departments and positions at depth > 2 | TS-019 | departments, positions | ~40 departments, ~60 positions | Root/child/grandchild so tree depth is exercised |
| DS-employee-01 | Employees across statuses | TS-005, TS-006, TS-007 | employees, employment_histories | 10k employees | Mix of `active`, `inactive`, `pending_activation`, `terminated`; unique and duplicate-prone numbers |
| DS-workflow-01 | Running requests at every step | TS-008 – TS-014 | workflow_definitions, versions, instances, tasks | ~200 instances | One- and multi-step chains; one instance on an old version |
| DS-leave-01 | Balances and overlapping leave | TS-015 – TS-018 | leave_types, balances, transactions | ~5k balances | Zero balance, exact-fit balance, overlapping approved leave, holiday-spanning ranges |
| DS-perf-01 | Production-like volume | TS-030 – TS-035 | all | 10k employees, 3 tenants | Skewed: 5% of departments hold 40% of employees |

## 2. Sourcing rules

| Source | Allowed? | Conditions |
|---|---|---|
| Synthetic generation | **Required** | Generated from the schema and rules; deterministic seed so runs repeat |
| Hand-crafted fixtures | Yes | For edge cases (overlap, zero balance, old version); stored in version control |
| Anonymized production data | **Not allowed** | There is no production data in this project |
| Raw production data | **Not allowed** | — |
| Public datasets | If licence permits | Record licence |

## 3. Protection rules by classification

| Classification (see [Data Classification](../08-security/data-classification.md)) | In test environments |
|---|---|
| Public / internal | Allowed |
| Confidential (employee PII, contact details) | Synthetic only; realistic format, fictitious values |
| Restricted (credentials, session tokens) | Never real; generated per run and discarded |

Test accounts are not shared with any real system, are rotated, and are removed after use. No real employee data exists anywhere in this project.

## 4. Masking and anonymization

Not applicable: all data is synthetic from generation. If production-derived data were ever introduced, §3 forbids it without an approved masking process and a documented approval record.

## 5. Provisioning and refresh

| Item | Approach |
|---|---|
| How data is loaded | Scripted seed (Go fixture tool) reproducible from version control |
| Reset between runs | Per test suite; the concurrency tests reset their own slice |
| Refresh schedule | On each schema migration and before each release |
| Time-dependent data | Dates generated relative to run time (working-day calculations, leave periods) |
| Third-party sandboxes | Optional SMTP test sink only |
| Environment parity | The single demo host uses DS-perf-01; see [Environment Strategy](../09-release-ops/environment-strategy.md) |

## 6. Ownership and retention

| Data set | Owner | Retention | Deletion method |
|---|---|---|---|
| All DS-* sets | QA lead | Life of the seeded environment | Reseeded, never partially edited |

## 7. Risks

| ID | Risk | Mitigation |
|---|---|---|
| RISK-09 | Seed drifts from the schema and tests fail for the wrong reason | Generate from schema; validate the seed on each release |
| RISK-03 | Similar tenants mask a missing filter | DS-tenant-01 designed so only the filter separates tenants |

## Completion Criteria

- [x] Each test type has identified data sets with volume and edge-case characteristics.
- [x] The no-real-personal-data rule is explicit.
- [x] Protection rules match the data classification.
- [x] Data creation is scripted and repeatable; refresh and reset are defined.
- [x] Ownership, retention and deletion are assigned.
