---
id: PEOPLEOS-07-test-plan
title: Test Plan — PeopleOS
domain: 07-quality
tier: recommended
status: approved
version: 1.0.0
owner: qa-lead
contributors: [engineering-lead, product-manager]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [test-strategy, prd, user-stories]
feeds: [test-scenarios, uat-plan, release-plan, planning-readiness-review]
applies_to: [enterprise, web]
---

# Test Plan — PeopleOS R1 (MVP)

> Written for this repository. The source session defined milestones M1–M8 and a Definition of Done; this plan binds the testing for the MVP release to those milestones.

## 1. Release context

| | |
|---|---|
| **Release** | R1 — MVP |
| **Target release date** | M8, week 10 of the roadmap |
| **Test window** | M7 (quality milestone) through M8 pre-release |
| **Strategy version followed** | [Test Strategy](test-strategy.md) v1.0.0; deviations in §10 |
| **Environment** | Single demo environment (see [Environment Strategy](../09-release-ops/environment-strategy.md)); no separate production |

## 2. Scope

### 2.1 In scope

| Requirement | Stories | Priority | Test focus | Scenarios |
|---|---|---|---|---|
| FR-001 Authentication | US-001 | Must | Functional, negative, hashing | TS-004, TS-020 |
| FR-002 RBAC | US-002 – US-004 | Must | Permission, escalation | TS-007, TS-040 |
| FR-003 Organisation | US-005 – US-008 | Must | Functional, depth, isolation | TS-019, TS-001, TS-002 |
| FR-004 Employee | US-009 – US-013 | Must | Functional, audit, scope | TS-005, TS-006, TS-008, TS-013 |
| FR-005 Workflow | US-014 – US-022, US-024 | Must | Functional, concurrency, ordering | TS-008 – TS-012, TS-014 – TS-017 |
| FR-006 Notification | US-027, US-028 | Must | Functional | TS-012 |
| FR-007 Audit | US-025, US-026 | Must | Integration, immutability | TS-013 |
| FR-008 Dashboard | US-029 – US-031 | Must | Functional (Should stories) | TS-012 |
| NFR-004, NFR-007 Performance | — | Must | Load | TS-030, TS-031, TS-035 |

### 2.2 Out of scope for this release

| Item | Reason | Risk accepted by |
|---|---|---|
| SSO/SAML, SCIM (INT-001, INT-002) | Deferred by DEC-010 | Product |
| Compliance certification | Not obtainable for a portfolio artifact | Product |
| Multi-region failover | Single-node demo | Engineering lead |

## 3. Test approach for this release

| Test type | Applies? | Coverage target | Owner | Notes |
|---|---|---|---|---|
| Unit / integration | Yes | Per strategy | Developers | Business rules and transactions |
| API / contract | Yes | All API-001 – API-020 | Dev + QA | Error envelope, idempotency |
| End-to-end | Yes | Onboarding, data change, leave | QA | Playwright critical tag |
| Concurrency / integrity | Yes | TS-009, TS-010 | QA + Dev | Approval and balance |
| Performance | Yes | NFR-004, NFR-007 | QA / Eng | See [Performance Test Plan](performance-test-plan.md) |
| Security | Yes | SR-001 – SR-008 | Security / QA | See [Security Test Plan](security-test-plan.md) |
| Accessibility | Yes | Five critical journeys | QA / Design | NFR-011 |
| Exploratory | Yes | 1 session per Must FR | QA | |
| Regression | Yes | Smoke + integrity set | QA | |
| UAT | Yes | See [UAT Plan](uat-plan.md) | Business | |

## 4. Schedule

| Milestone | Activity | Owner | Depends on |
|---|---|---|---|
| M7 start | Environment ready; smoke tests pass | Eng | Deployment |
| M7 mid | Scenario execution cycle 1 | QA | Feature complete (Must) |
| M7 end | Defect fix window | Dev | Cycle 1 results |
| M8 start | Cycle 2 + regression + load | QA | |
| M8 mid | UAT | Business | Exit criteria cycle 2 |
| M8 end | Go/no-go (see [Release Plan](../09-release-ops/release-plan.md)) | PM | |

Dates are milestone-relative; the roadmap sets the calendar.

## 5. Environments and data

| Environment | Purpose | Build / config | Data | Owner |
|---|---|---|---|---|
| Local | Development and unit tests | Working copy | Synthetic, per developer | Developer |
| Demo (test) | Functional, integration, performance, UAT | Release candidate | Seeded: 10k employees, 3 tenants | Eng |

Third-party services: none mandatory at MVP; optional SMTP uses a test sink.

## 6. Roles and responsibilities

| Role | Person | Responsibilities |
|---|---|---|
| Test lead | QA lead (solo, simulated by CI gates) | Plan, reporting, quality gate input |
| Developer | Engineering lead | Fix defects, maintain automated tests |
| Product owner | Product manager | Triage priority, accept risks |

## 7. Entry and exit criteria

| Gate | Criteria (this release) |
|---|---|
| Entry: start cycle 1 | Build deployed; smoke tests pass; scenarios reviewed; seed data loaded |
| Exit: cycle complete | All planned scenarios run; no open Critical defects; High defects triaged |
| Exit: ready for UAT | All Must scenarios pass; Critical = 0, High accepted or fixed |
| Exit: ready to release | Meets [Test Strategy §8](test-strategy.md) and the [Release Plan](../09-release-ops/release-plan.md) go/no-go criteria |

## 8. Defect handling for this release

| Item | Decision |
|---|---|
| Tracker and workflow | Repository issue tracker |
| Triage cadence | Daily during the test window |
| Fix and retest turnaround | Critical: same day; High: 2 days |

## 9. Risks and contingencies

| ID | Test risk | Mitigation | Owner |
|---|---|---|---|
| RISK-07 | Solo project — no independent reviewer | Self-review checklist plus automated gates | Product |
| RISK-09 | Tests written after code | Vertical-slice development; tests in CI per milestone | QA |

## 10. Deviations from the Test Strategy

None at planning time. Any departure is recorded here with approval before the release gate.

## 11. Reporting

| Report | Content | Audience | Frequency |
|---|---|---|---|
| Progress | Scenarios run/passed/failed, open defects by severity | Team | Daily |
| Quality summary | Coverage by requirement, NFR results, residual risk | PM | At each gate |

## Completion Criteria

- [x] In-scope and out-of-scope items reference requirement and story IDs.
- [x] Every Must requirement has scenarios assigned and an owner.
- [x] Schedule, environments and test data are available for every planned activity.
- [x] Entry and exit criteria are measurable and consistent with the Test Strategy and Release Plan.
- [x] Test risks are recorded with mitigations.
- [x] Deviations from the strategy are documented.
