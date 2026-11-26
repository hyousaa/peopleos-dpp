---
id: PEOPLEOS-07-uat-plan
title: UAT Plan — PeopleOS
domain: 07-quality
tier: recommended
status: draft
version: 1.0.0
owner: product-manager
contributors: [qa-lead, business-analyst, business-stakeholders]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [user-stories, test-plan, use-cases]
feeds: [release-plan, operational-readiness, post-launch-review]
applies_to: [enterprise, web]
---

# UAT Plan — PeopleOS R1

> Written for this repository. The source session named the five personas and their journeys but did not run acceptance testing. This plan defines how a real HR/manager/auditor would accept the MVP. Because the product has no customers, participants are role-players against the seeded demo rather than a live business.

## 1. Objectives and scope

| | |
|---|---|
| **Objective** | Confirm that HR (PER-02), a Manager (PER-03), an Employee (PER-04) and an Auditor (PER-05) can complete their key tasks to a business's satisfaction |
| **Release / build** | R1, release candidate |
| **In scope** | FR-001 – FR-008 Must items, demonstrated through UC-001 – UC-005 |
| **Out of scope** | Performance and security testing (covered elsewhere); deferred enterprise features (SSO, SCIM) |
| **Environment** | Demo environment with seeded synthetic data; see [Test Data Management](test-data-management.md) |

## 2. Participants

| Role / persona | Participant(s) | Responsibilities | Availability |
|---|---|---|---|
| HR Administrator (PER-02) | Role-player, one per acceptance round | Run HR scenarios, log feedback | Milestone M8 |
| Department Manager (PER-03) | Role-player | Run approval scenarios | M8 |
| Employee (PER-04) | Role-player | Run self-service scenarios | M8 |
| Internal Auditor (PER-05) | Role-player | Reconstruct an approval chain | M8 |
| Business sponsor | Product owner | Decide acceptance | M8 |

## 3. UAT scenarios

| ID | Business scenario | Role | Source | Acceptance criteria | Result | Comments |
|---|---|---|---|---|---|---|
| UAT-001 | Onboard a new hire to active status with audited transitions | HR | US-009, US-013, UC-001 | AC-009.1, AC-013.1 | | |
| UAT-002 | Correct a sensitive employee field through approval | Employee → Manager | US-012, UC-002 | AC-012.1, AC-012.2, AC-025.1 | | |
| UAT-003 | Submit leave and have the manager approve it | Employee → Manager | US-021, US-022, UC-003 | AC-021.1, AC-022.1 | | |
| UAT-004 | Manager works the pending-approvals queue from the dashboard | Manager | US-015, US-030 | AC-015.1, AC-030.1 | | |
| UAT-005 | HR configures an approval workflow and confirms running requests keep their version | HR | US-019, UC-004 | AC-019.1, AC-019.3 | | |
| UAT-006 | A rejected request leaves the record and balance unchanged | Manager | US-017, US-024 | AC-017.1, AC-024.2 | | |
| UAT-007 | Auditor reconstructs one approval chain from audit events | Auditor | US-025, UC-005 | AC-025.3, AC-018.1 | | |
| UAT-008 | Confirm a cross-tenant attempt is refused in the UI | HR | US-001, AC-001.4 | AC-001.4 | | |

Each `UAT-` ID is local to this document and links to its source story and use case.

### 3a. Conduct

| Item | Plan |
|---|---|
| Briefing | Walkthrough of the five journeys; state what is and is not being tested |
| Test period | M8, before the go/no-go |
| Recording | Structured form per scenario, with screenshots on failure |
| Support | Product owner available during the round |

## 4. Entry and exit criteria

| Gate | Criteria |
|---|---|
| Entry | Test Plan exit criteria met; no open Critical defects; environment stable; participants confirmed |
| Exit | All Must UAT scenarios executed; no open Critical or unaccepted High defects; sponsor has signed |

## 5. Defect and feedback triage

| Category | Definition | Handling |
|---|---|---|
| Defect | Behaviour contradicts an acceptance criterion or rule | Log, severity per [Test Strategy](test-strategy.md), fix and retest |
| Change request | A new or different need | Log as a decision candidate (`DEC-`) or backlog item; decide with PM |
| Usability issue | Task possible but difficult | Record; prioritise with design |
| Documentation gap | User confused by missing help | Route to [Launch & Support Plan](../09-release-ops/launch-and-support-plan.md) |

Triage meeting: end of each UAT round. Decision authority on severity and acceptance: product owner.

## 6. Results summary

| Scenarios | Planned | Passed | Failed | Blocked | Accepted with conditions |
|---|---|---|---|---|---|
| Must | 8 | — | — | — | — |
| Should | — | — | — | — | — |

| Open issue | Severity | Decision (fix before release / accept / defer) | Owner |
|---|---|---|---|

## 7. Sign-off

| Role | Name | Decision | Conditions | Date |
|---|---|---|---|---|
| Business sponsor | | ☐ Accept ☐ Accept with conditions ☐ Reject | | |
| Product | | | | |
| QA | | | | |

Sign-off feeds the go/no-go decision in the [Release Plan](../09-release-ops/release-plan.md).

## Completion Criteria

- [x] Scope, participants and environment are defined; participants represent real roles.
- [x] Every Must story with a business-facing outcome has a UAT scenario.
- [x] Scenarios use business language and have explicit acceptance criteria.
- [x] Entry and exit criteria and decision authority are agreed in advance.
- [x] Defects, change requests and usability issues are separated and triaged.
- [x] Results and sign-off are recorded and feed the release decision.
