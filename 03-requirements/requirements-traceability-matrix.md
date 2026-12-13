---
id: PEOPLEOS-03-requirements-traceability-matrix
title: Requirements Traceability Matrix — PeopleOS
domain: 03-requirements
tier: recommended
status: in-review
version: 1.1.0
owner: business-analyst
contributors: [qa-lead]
created: 2026-11-26
last_updated: 2026-12-13
depends_on: [prd, user-stories, business-rules, test-scenarios]
feeds: [test-plan, release-plan]
applies_to: [enterprise, web]
---

# Requirements Traceability Matrix — PeopleOS

Read left to right: a goal justifies a requirement, the requirement is realised by stories, stories are accepted by criteria, and criteria are proven by scenarios. Rows that stop before the last column are gaps.

## 1. Goal to requirement

| # | Goal | Requirements | Metric |
|---|---|---|---|
| 1 | One authoritative employee record per tenant | FR-003, FR-004 | MET-04 |
| 2 | Every sensitive change passes through approval | FR-004, FR-005, FR-007 | MET-05 |
| 3 | Ordered, versioned approval without corruption | FR-005, FR-006 | MET-01, MET-02, MET-07 |
| 4 | Tenant data never crosses a boundary | FR-001, FR-002, FR-007 | MET-03 |
| 5 | Five engineering competencies demonstrated | All | MET-01 – MET-07 |

## 2. Requirement to story and criterion

| # | Requirement | Stories | Criteria | Scenarios |
|---|---|---|---|---|
| 1 | FR-001 authentication | US-001 | AC-001.1 – AC-001.4 | TS-004, TS-020 |
| 2 | FR-002 RBAC | US-002, US-003, US-004 | AC-002.1 – AC-004.3 | TS-007, TS-011 |
| 3 | FR-003 organisation | US-005, US-006, US-007, US-008 | AC-005.1 – AC-008.2 | TS-005, TS-019 |
| 4 | FR-004 employee | US-009, US-010, US-011, US-012, US-013 | AC-009.1 – AC-013.2 | TS-005 – TS-007, TS-013 |
| 5 | FR-005 workflow | US-014 – US-022, US-024 | AC-014.1 – AC-022.2, AC-024.1 – AC-024.2 | TS-008 – TS-012, TS-014 |
| 6 | FR-006 notification | US-027, US-028 | AC-027.1 – AC-028.2 | TS-012 |
| 7 | FR-007 audit | US-025, US-026 | AC-025.1 – AC-026.2 | TS-013, TS-014 |
| 8 | FR-008 dashboard | US-029, US-030, US-031 | AC-029.1 – AC-031.2 | TS-012 |

## 3. Rule to criterion

| # | Rule | Criteria | Scenario |
|---|---|---|---|
| 1 | BR-001 – BR-006 tenant | AC-001.4, AC-005.4, AC-015.2, AC-025.3 | TS-001, TS-002, TS-003 |
| 2 | BR-007 – BR-013 employee | AC-009.1 – AC-013.2 | TS-005, TS-006, TS-007 |
| 3 | BR-014 – BR-023 workflow | AC-014.1 – AC-019.4 | TS-008 – TS-012, TS-014 |
| 4 | BR-024 – BR-031 leave | AC-020.1 – AC-024.2 | TS-015 – TS-019 |

## 4. Non-functional coverage

| # | Requirement | Verification |
|---|---|---|
| 1 | NFR-001 password hashing | TS-020 |
| 2 | NFR-002 server-side authorisation | TS-011 |
| 3 | NFR-003 tenant context | TS-001 – TS-003 |
| 4 | NFR-004 latency | Performance plan, load run |
| 5 | NFR-005 transactional integrity | TS-010, TS-017 |
| 6 | NFR-006 single decision | TS-010 |
| 7 | NFR-007 stateless API | Architecture review |
| 8 | NFR-008 module boundaries | Code review checklist |
| 9 | NFR-009 structured logs | MON-001, MON-002 |
| 10 | NFR-010 append-only audit | MON-005 |
| 11 | NFR-011 accessibility | Accessibility checklist |
| 12 | NFR-012 compatibility | Playwright viewport matrix |

## 5. Known gaps

| Gap | Impact | Owner |
|---|---|---|
| Stories US-023 and US-031 are `Should`; their scenarios exist but are not in the release gate | Lower priority, acceptable for MVP | Product |
| None open. AC-019.2 (unresolvable approver rule) is exercised by TS-014, which asserts that a rule with no resolvable approver is rejected | Closed 2026-12-13 | QA |
| No high-fidelity wireframes; UI-level criteria are verified against the UI Design state tables and the Wireframe Spec layout inventory | DEC-014 makes those the build reference; this is not an unverifiable gap | UX |

## Completion Criteria

- [x] Every goal maps to requirements.
- [x] Every requirement maps to stories and criteria.
- [x] Gaps are listed with an owner.
- [x] Every row reaches a scenario before the release gate.
