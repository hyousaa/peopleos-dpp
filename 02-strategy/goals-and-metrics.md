---
id: PEOPLEOS-02-goals-and-metrics
title: Goals and Metrics — PeopleOS
domain: 02-strategy
tier: mandatory
status: approved
version: 1.0.0
owner: product-manager
contributors: [qa-lead, architect]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [product-brief, vision-and-value-proposition]
feeds: [prd, roadmap, test-strategy, analytics-plan]
applies_to: [enterprise, web]
---

# Goals and Metrics — PeopleOS

One goal per product promise. Every metric has a target, a source of truth and a measurement method. Because the product has no customers, all targets are **engineering goals for a controlled test environment** — stated as such, never as achieved results.

## Goals

| ID | Goal | Horizon | Success looks like |
|---|---|---|---|
| GOAL-01 | One authoritative employee record per tenant | MVP | No duplicate or conflicting record can be created |
| GOAL-02 | Every sensitive change passes through an attributable approval | MVP | Zero direct writes to sensitive fields |
| GOAL-03 | Requests move through ordered, versioned approval without corruption | MVP | No double decision, no rewound configuration |
| GOAL-04 | Tenant data never crosses a tenant boundary | MVP | Isolation suite passes completely |
| GOAL-05 | The product demonstrates five engineering competencies as a portfolio artifact | 10 weeks | Documented and demonstrable end to end |

## Metrics

| ID | Metric | Target | Goal | Source | Measured by |
|---|---|---|---|---|---|
| MET-01 | Workflow requests processed successfully | ≥ 99% | GOAL-03 | API + audit events | Automated E2E suite over 100 runs |
| MET-02 | API success rate for normal operations (non-4xx intended) | ≥ 99% | GOAL-03 | Request logs | Load harness run, aggregated by status class |
| MET-03 | Tenant isolation test pass rate | 100% | GOAL-04 | Test report | Isolation suite in CI on every commit |
| MET-04 | Critical E2E scenarios passing | 100% | GOAL-01, GOAL-02 | Test report | Playwright suite, critical tag |
| MET-05 | Audit coverage of critical actions | 100% | GOAL-02 | Audit log vs action inventory | Coverage matrix checked per release |
| MET-06 | P95 response time, main endpoints | < 500 ms | GOAL-03 | Load test results | k6 run at target concurrency |
| MET-07 | Approval decision recorded exactly once under concurrent submission | 100% | GOAL-03 | Test report | Concurrency scenario TS-010 |

## Metric definitions and traps

| Metric | Definition | Trap it avoids |
|---|---|---|
| MET-01 | Denominator counts submitted requests; numerator counts requests reaching a terminal status without an unhandled error | Avoids "the endpoint returned 200" as success |
| MET-05 | Critical action inventory is enumerated in [Test Scenarios](../07-quality/test-scenarios.md) §4; coverage means each enumerated action produced an event | Avoids counting any log line as audit |
| MET-06 | Measured on the seeded dataset (10k employees, 3 tenants) under stated concurrency | Avoids quoting an empty-database latency |
| MET-07 | Two concurrent approval requests for the same task result in one decision and one conflict response | Avoids optimistic locking being assumed untested |

## Explicit non-metrics

The following are tracked for context but are not goals: number of features, lines of code, test count, document count. A larger number here is not progress.

## Reporting

Metrics are reported per release in the [Release Plan](../09-release-ops/release-plan.md) with the command used to produce them. A metric without a reproducible command is treated as unmeasured.

## Completion Criteria

- [x] Every goal has at least one metric.
- [x] Every metric has a target, a source and a measurement method.
- [x] Targets are labelled as engineering goals.
- [x] A reproducible command is required before a metric counts.
