---
id: PEOPLEOS-07-test-case
title: Test Cases — PeopleOS
domain: 07-quality
tier: recommended
status: approved
version: 1.1.0
owner: qa-lead
contributors: [engineering-lead, business-analyst]
created: 2026-11-26
last_updated: 2026-12-02
depends_on: [test-scenarios, test-strategy]
feeds: [test-plan, uat-plan, requirements-traceability-matrix]
applies_to: [enterprise, web]
---

# Test Cases — PeopleOS

Step-by-step execution for scenarios that need a human or a scripted sequence the automated suite does not already encode. Each case links back to a scenario in [Test Scenarios](test-scenarios.md) and to the acceptance criteria or rules it proves. Every case uses synthetic data only; see [Test Data Management](test-data-management.md).

## 1. Test case catalog

| ID | Title | Scenario | Covers | Type | Pri | Automation |
|---|---|---|---|---|---|---|
| TC-001 | Log in and confirm the audit event | TS-004 | AC-001.1, AC-001.3 | Functional | Must | Manual (verified once, then automated) |
| TC-002 | Tenant A user requests a tenant B employee | TS-002 | AC-001.4, BR-004 | Permission | Must | Manual |
| TC-003 | Create a role and confirm only holders gain the permission | TS-007 | AC-002.1, AC-003.1 | Functional | Must | Manual |
| TC-004 | Employee submits a sensitive data change and approval applies it | TS-006, TS-013 | AC-012.1, AC-012.2, AC-025.1 | Functional | Must | Manual |
| TC-005 | Two approvers decide the same task at the same moment | TS-010 | AC-016.5, BR-022 | Concurrency | Must | Manual |
| TC-006 | Leave approval debits the balance exactly once | TS-017 | AC-022.1, BR-028 | Functional | Must | Manual |
| TC-007 | Workflow version change does not affect a running instance | TS-014 | AC-019.3 | Functional | Must | Manual |
| TC-008 | Auditor reconstructs the approval chain | TS-013 | AC-018.1, AC-025.3 | Functional | Must | Manual |
| TC-009 | Attempt to edit an audit record | TS-013 | AC-025.4, NFR-010 | Negative | Must | Manual |
| TC-010 | Password hash representation check | TS-020 | NFR-001 | Non-functional | Must | Automated |
| TC-011 | Create a duplicate department, then delete one with employees | TS-021 | AC-005.2, AC-005.3, AC-006.2 | Negative | Must | Manual |

## 2. Worked case — TC-005: two approvers decide the same task

| Field | Value |
|---|---|
| **Test case ID** | TC-005 |
| **Scenario** | TS-010 |
| **Covers** | AC-016.5 · BR-022 · NFR-006 · MET-07 |
| **Requirement / story** | FR-005 / US-016 |
| **Type / priority** | Concurrency / Must |
| **Automation** | Automated — parallel request script in the workflow test suite |
| **Author / reviewer / date** | QA lead / engineering lead / 2026-11-26 |
| **Estimated time** | 10 min |

### 2.1 Preconditions and data

| Item | Detail |
|---|---|
| Environment / build | Test environment; latest merged build |
| Required state | One leave request in `InReview` with a single active approval task assigned to manager M |
| Accounts and roles | Employee E, manager M (synthetic, same tenant) |
| Data set | DS-workflow-01 (see [Test Data Management](test-data-management.md)) |
| Dependencies | None beyond the backend and database |

### 2.2 Steps and expected results

| # | Action | Test data | Expected result |
|---|---|---|---|
| 1 | Read the active approval task id and its current `version` | task id from the request detail | Task exists, status `pending` |
| 2 | Send two `POST /approvals/{id}/approve` requests concurrently with the same `Idempotency-Key` and `If-Match` | same key, version v | Exactly one returns 200; the other returns 409 |
| 3 | Re-read the task and the request | — | Task status `approved`; request `Approved`; one approval history row |
| 4 | Re-read the leave balance | — | Exactly one debit transaction; balance reduced once |

### 2.3 Postconditions and clean-up

Leave balance reflects one debit; approval history has one row. Reset with the seeded fixture between runs.

### 2.4 Result record (per execution)

| Date | Build | Tester | Result (Pass / Fail / Blocked) | Defect ID | Evidence | Notes |
|---|---|---|---|---|---|---|
| — | — | — | Not yet executed | — | — | — |

## 3. Result record format (applies to every case)

| Date | Build | Tester | Result | Defect ID | Evidence | Notes |
|---|---|---|---|---|---|---|

A defect blocks the release per the severity scale in [Test Strategy](test-strategy.md).

## Completion Criteria

- [x] Every case links to a scenario and to the acceptance criteria or rules it covers.
- [x] Preconditions and data are specified and use no real personal data.
- [x] Each step has an expected, observable result.
- [x] A person unfamiliar with the feature can execute each case unaided.
- [x] Result records and defect links are kept for each run.
