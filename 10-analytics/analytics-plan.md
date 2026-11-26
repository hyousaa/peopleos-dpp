---
id: PEOPLEOS-10-analytics-plan
title: Analytics Plan — PeopleOS
domain: 10-analytics
tier: recommended
status: draft
version: 1.0.0
owner: product-manager
contributors: [engineering-lead, security-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [goals-and-metrics, prd]
feeds: [event-tracking-plan, user-feedback-plan, post-launch-review, observability-strategy]
applies_to: [enterprise, web]
---

# Analytics Plan — PeopleOS

> Written for this repository. The source session declared "advanced analytics" out of scope; this plan limits analytics to the engineering metrics in [Goals & Metrics](../02-strategy/goals-and-metrics.md). There are no acquisition or revenue metrics because there are no customers.

## 1. Questions and decisions

| Question | Decision it informs | Metrics |
|---|---|---|
| Does the approval chain complete without corruption? | Whether the workflow engine is trustworthy | MET-01, MET-07 |
| Does tenant isolation hold across all endpoints? | Whether the product is safe to show | MET-03 |
| Is audit coverage complete? | Whether the evidence layer is real | MET-05 |
| Is latency within the engineering target? | Whether the demo is usable | MET-06 |

## 2. Metric dictionary

These reference the canonical definitions in [Goals & Metrics](../02-strategy/goals-and-metrics.md); the formulas restated here are for the instrumentation owner.

| ID | Name | Definition | Formula | Event(s) | Frequency | Owner | Caveats |
|---|---|---|---|---|---|---|---|
| MET-01 | Request success rate | Requests reaching terminal status without unhandled error | EVT-008 ÷ EVT-006 | EVT-006, EVT-008 | Per test run | PM | Depends on submitted requests as denominator |
| MET-02 | API success rate | Non-4xx intended responses | success ÷ total | request logs | Per load run | PM | Load harness only |
| MET-03 | Isolation pass rate | Isolation suite pass share | passed ÷ total | test report | Every commit | QA | CI-derived |
| MET-04 | Critical E2E pass | Critical journeys passing | passed ÷ total | test report | Per build | QA | |
| MET-05 | Audit coverage | Critical actions that produced an event | covered ÷ enumerated | EVT-012 vs action inventory | Per release | Eng | Inventory in test-scenarios §1 |
| MET-06 | P95 latency | 95th percentile response time | load test | request logs | Per load run | PM | Seeded dataset only |
| MET-07 | Single decision | Concurrent approvals yielding one decision | one ÷ attempts | EVT-007 | Per test run | QA | Concurrency harness |

## 3. Product health metrics

| Dimension | Metric | Definition | Healthy range | Owner |
|---|---|---|---|---|
| Quality | Error rate on key flows | MET-02 inverse | < 1% | Eng |
| Integrity | Decision uniqueness | MET-07 | 100% | QA |
| Integrity | Audit coverage | MET-05 | 100% | Eng |
| Performance | P95 latency | MET-06 | < 500 ms | Eng |
| Reliability | Request success | MET-01 | ≥ 99% | PM |

Acquisition, engagement, retention and revenue metrics are **not tracked** because there are no real users; listing them would be vanity.

## 4. Instrumentation approach

| Topic | Decision |
|---|---|
| Tooling | Events written by the service layer; aggregated from logs and the audit table; no third-party analytics SDK |
| Identity | Pseudonymous tenant and actor ids only |
| Consent | Not applicable — no real users; a real deployment would require consent per [Privacy Requirements](../08-security/privacy-requirements.md) |
| Data quality | Reconcile EVT-007 counts with `approval_tasks`; reconcile EVT-012 with audit table |
| Retention | Metrics 30 days; events follow log retention |
| Access | Engineering only |

## 5. Reporting and review

| Report | Audience | Cadence | Metrics | Owner |
|---|---|---|---|---|
| Release quality summary | Reviewer | Per release | MET-01 – MET-07 | PM |
| Integrity dashboard | Engineering | Per run | MET-05, MET-07 | Eng |

## 6. Experimentation

Not applicable: no A/B testing infrastructure and no users to test on.

## Completion Criteria

- [x] Every goal metric has an unambiguous definition, formula, source and owner.
- [x] Metrics link to the decisions they inform; vanity metrics are avoided and named as absent.
- [x] Health metrics cover quality, integrity, performance and reliability.
- [x] Identity, retention and access follow the privacy requirements.
- [x] Reports and review cadence exist.
