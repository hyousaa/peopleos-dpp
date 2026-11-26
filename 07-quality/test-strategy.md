---
id: PEOPLEOS-07-test-strategy
title: Test Strategy — PeopleOS
domain: 07-quality
tier: mandatory
status: approved
version: 1.0.0
owner: qa-lead
contributors: [engineering-lead, product-manager, security-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [prd, non-functional-requirements, architecture-overview]
feeds: [test-plan, test-scenarios, test-data-management, performance-test-plan, security-test-plan, uat-plan, release-plan]
applies_to: [enterprise, web]
---

# Test Strategy — PeopleOS

> Written for this repository. The source session listed a testing pyramid and ten critical scenarios; this document turns them into a strategy with levels, gates and traceability that the rest of the quality set depends on.

## 1. Objectives and quality goals

Testing exists to prove the five engineering goals in [Goals & Metrics](../02-strategy/goals-and-metrics.md), not to raise a coverage percentage. The load-bearing properties are: tenant isolation (MET-03), approval integrity (MET-07), leave balance consistency (MET-01), audit completeness (MET-05) and latency (MET-06). A green build that leaves any of those unproven is not a passing build.

## 2. Scope

| In scope | Out of scope (and why) |
|---|---|
| FR-001 – FR-008 functional behaviour, BR-001 – BR-031, NFR-001 – NFR-012 | Payroll, attendance, recruitment — declared out of MVP scope by the PRD |
| API contracts (API-001 – API-020) | Third-party integration internals — none exist at MVP beyond optional SMTP (INT-004) |
| Concurrency for approval and leave balance | Native mobile — responsive web only |
| Tenant isolation across every endpoint family | Production-scale capacity beyond the stated seeded dataset |
| Accessibility and responsive review of core journeys | Compliance certification — not claimed (see [Compliance Assessment](../08-security/compliance-assessment.md)) |

## 3. Risk-based focus

| Area | Risk / criticality | Test emphasis |
|---|---|---|
| Tenant isolation | RISK-03, GOAL-04: one missed `tenant_id` is a breach | Isolation suite on every push; cross-tenant negatives across every endpoint family (TS-002, TS-040) |
| Approval race condition | RISK-04: double decision corrupts the chain | Concurrency test with `Idempotency-Key` and optimistic lock (TS-010) |
| Leave balance | RISK-05: double debit or negative balance | Append-only ledger reconciliation under concurrency (TS-009, TS-017) |
| Audit consistency | RISK-08: audit diverges from the change | Same-transaction assertion with rollback (TS-013) |
| Workflow versioning | RISK-02: engine overbuilt; version rewind | Version pinning and immutability (TS-014) |

## 4. Test levels and types

| Level / type | Purpose | Owner | Automated? | When it runs | Entry / exit |
|---|---|---|---|---|---|
| Unit | Business rules in isolation | Developers | Yes | Every change | Pass required to merge |
| Integration / component | Modules and PostgreSQL together; transactions and constraints | Developers | Yes | Every change / nightly | |
| API / contract | Interface behaviour, error shapes, idempotency, pagination against the specification | Dev + QA | Yes | Every change | See §6 |
| End-to-end | Critical journeys (onboarding, data change, leave) | QA | Selected journeys | Per build / pre-release | |
| Concurrency / integrity | Approval and balance under parallel submissions | Developers + QA | Yes | Every change to workflow/leave | |
| Performance | NFR-004 and NFR-007 against the seeded dataset | QA / Eng | Yes | Pre-release | [Performance Test Plan](performance-test-plan.md) |
| Security | SR requirements and threat mitigations | Security / QA | Partially | Pre-release | [Security Test Plan](security-test-plan.md) |
| Accessibility | NFR-011 on the five critical journeys | QA / Design | Partly | Per release | |
| Exploratory | Find what scripted tests miss | QA | No | Per feature | |
| Regression | Protect existing behaviour | QA | Yes | Pre-release | |
| User acceptance | Confirm the business can operate the product | Business | No | Pre-release | [UAT Plan](uat-plan.md) |

## 5. Approach by concern

| Concern | Approach |
|---|---|
| **Test design** | Scenarios derived from `AC-` and `BR-`; boundary, negative, permission and concurrency cases required wherever data, roles or shared resources exist |
| **Traceability** | Every Must AC maps to ≥ 1 scenario (`TS-`); matrix maintained in the [RTM](../03-requirements/requirements-traceability-matrix.md) and [Test Scenarios](test-scenarios.md) §3 |
| **Defect management** | Severity scale in §9; triage cadence agreed per release |
| **Test data** | See [Test Data Management](test-data-management.md); synthetic only, seeded and resettable |
| **Environments** | See [Environment Strategy](../09-release-ops/environment-strategy.md); the demo runs one environment, so "staging" and "production" are the same host in this portfolio artifact |
| **Configuration and compatibility** | Current Chrome, Firefox, Safari, Edge; responsive down to 360 px (NFR-012) |

## 6. API testing approach

- **Contract:** the [API Specification](../05-architecture/api-specification.md) is the source of truth; tests verify responses, error envelope `{code, message, field?, request_id}`, pagination metadata, `Idempotency-Key` and `If-Match` behaviour.
- **Negative and security cases:** invalid input, missing or expired session, over-limit pagination, cross-tenant ids, injection attempts.
- **Consumers and providers:** no third-party consumers at MVP; the frontend is the single consumer and is tested against the same generated client.

## 7. Test automation approach

| Question | Answer |
|---|---|
| What is automated first? | Tenant isolation, approval integrity, leave balance, API contract — the integrity properties |
| What stays manual? | Exploratory sessions, accessibility walkthroughs, visual review, UAT |
| Automation principles | Deterministic, independent, seeded data, fast; treated as product code |
| Where does it run? | Local pre-push and CI on every push (DEP-03) |
| Flaky tests | Quarantined with an owner and a fix deadline; never silently retried to green |
| Maintenance ownership | The module owner owns its tests |

Tooling (Go testing, pgx-backed integration harness, Playwright, k6) is recorded in the [Technology Stack](../05-architecture/technology-stack.md); this strategy stays tool-agnostic.

## 8. Entry, exit and release quality criteria

| Gate | Criteria |
|---|---|
| Ready to test a build | Build deploys to the test environment; smoke tests pass |
| Ready for UAT | All Must stories implemented; no open Critical/High defects in them |
| **Ready to release** | All Must scenarios pass; no open Critical defects; High defects accepted by PM with mitigation; NFR-004/007 targets met or exception approved; isolation suite 100%; regression complete; known issues documented |

Final release criteria are confirmed in the [Release Plan](../09-release-ops/release-plan.md).

## 9. Defect severity and handling

| Severity | Definition | Response |
|---|---|---|
| Critical | Data loss, tenant leak, core flow unusable, audit chain broken, no workaround | Block release; fix immediately |
| High | Major function broken, poor workaround | Fix before release unless approved |
| Medium | Function impaired, reasonable workaround | Schedule |
| Low | Cosmetic or minor | Backlog |

## 10. Roles, metrics and reporting

- **Roles:** the solo developer acts as author and self-reviewer; ADRs and the decision log substitute for a second reviewer (RISK-07). A QA pass is simulated by the automated gates.
- **Metrics:** scenario pass rate, requirement coverage, defect escape rate, flaky-test rate. Metrics are reported only with the reproducible command that produced them.
- **Reporting:** per release in the [Release Plan](../09-release-ops/release-plan.md) and in the RTM.

## 11. Risks and assumptions

| Risk | Mitigation |
|---|---|
| RISK-09: tests written after the code leave rules unproven | Vertical-slice development; milestone exit requires tests in CI |
| RISK-04: race condition not reproduced deterministically | Explicit concurrency harness with controlled interleaving, not timing luck |
| No production traffic means real-world defects go unseen | Stated as a limitation in the README; the artifact claims engineering goals only |

## Completion Criteria

- [x] Scope and exclusions are explicit, with reasons.
- [x] Test levels cover functional behaviour and each Must NFR category.
- [x] High-risk areas receive explicit emphasis, traced to the Risk Register.
- [x] Traceability from acceptance criteria to scenarios is defined.
- [x] Automation approach states what is automated, where it runs and who maintains it.
- [x] Defect severity scale and release quality gates are defined.
- [x] Environments and test data approach avoid real personal data.
