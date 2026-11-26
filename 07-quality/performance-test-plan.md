---
id: PEOPLEOS-07-performance-test-plan
title: Performance Test Plan — PeopleOS
domain: 07-quality
tier: optional
status: draft
version: 1.0.0
owner: qa-lead
contributors: [engineering-lead, operations-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [non-functional-requirements, test-strategy, infrastructure-and-scalability]
feeds: [test-plan, release-plan, observability-strategy, operational-readiness]
applies_to: [enterprise, web]
---

# Performance Test Plan — PeopleOS

> Written for this repository. The source session set "P95 < 500 ms on main endpoints in the test environment" and named k6 as the tool; the workload model and scenarios below were written here.

## 1. Objectives and targets

| Objective | NFR | Target | Condition |
|---|---|---|---|
| Main-endpoint latency | NFR-004 | p95 < 500 ms; p99 < 1 s | Seeded dataset, stated concurrency |
| API success rate under load | NFR-004 | ≥ 99% | Sustained target load |
| Horizontal headroom | NFR-007 | 10× load with no code change | Stateless tier behind a load balancer |
| Approval/leave throughput | NFR-005, NFR-006 | No partial commit or double decision under load | Concurrent decisions |

All targets apply to the seeded test dataset (10k employees, 3 tenants), never to an empty database (MET-06 trap).

## 2. Workload model

| Item | Value | Source |
|---|---|---|
| User mix | 10% HR, 10% managers, 75% employees, 5% auditors | Persona set |
| Peak arrival rate | 50 rps sustained | Target concurrency in [Goals & Metrics](../02-strategy/goals-and-metrics.md) |
| Typical session | Browse employees, open one request, one decision or submit | UF-01 – UF-06 |
| Think time | 1–3 s between requests | Realistic admin usage |
| Data distribution | Skewed: 5% of departments hold 40% of employees | DS-perf-01 in [Test Data Management](test-data-management.md) |
| Pattern | Business-hours plateau, not a consumer spike | HR operations |

## 3. Test scenarios

These reference the non-functional scenarios defined in [Test Scenarios](test-scenarios.md).

| ID | Type | Purpose | Load profile | Duration | Success criteria |
|---|---|---|---|---|---|
| TS-030 | Baseline | Single-user timing of main endpoints | 1 user | — | p95 < 500 ms |
| TS-031 | Load | Expected peak | 50 rps sustained | 30 min | NFR-004; errors < 1% |
| TS-032 | Stress | Find the breaking point | Ramp past 50 rps | Until degradation | Degrades gracefully; recovers |
| TS-033 | Soak | Detect leaks and drift | 60% of peak | 8 h | No growth in memory or latency |
| TS-034 | Spike | Sudden surge | 0 → 5× in 1 min | 15 min | No data loss; recovery within target |
| TS-035 | Scalability | Verify growth step | Stepwise to 10× | Per step | Stateless tier scales as designed |

## 4. Environment and parity

| Item | Test environment | Production | Gap and impact |
|---|---|---|---|
| Compute | Single demo host | Same host (portfolio artifact) | No parity gap in this project; stated so nobody assumes isolation |
| Data volume | 10k employees, 3 tenants | Same seeded set | Real enterprise scale would be larger |
| Third-party | Optional SMTP test sink | None at MVP | No external latency dependency |
| Monitoring | Enabled | Enabled | Metrics feed [Observability Strategy](../09-release-ops/observability-strategy.md) |

There is no separate production environment; performance claims describe the demo host only.

## 5. Measurements

| Category | Metrics |
|---|---|
| User-facing | Response latency percentiles, error rate, throughput |
| System | CPU, memory, I/O, database connections, queue depth |
| Database | Query latency, lock waits, connection saturation |
| Integrity | Zero double decisions; zero partial commits |

Use percentiles, not averages, and correlate load-generator output with the metrics in the observability dashboard.

## 6. Pass / fail and reporting

| Criterion | Pass | Fail action |
|---|---|---|
| Targets in §1 met in TS-031 | Yes | Raise defect; find the bottleneck |
| Stress degrades gracefully and recovers | Yes | Raise Critical defect |
| Soak shows no resource growth | Yes | Investigate leak |
| No double decision or partial commit under load | Yes | Raise Critical defect; block release |

Report: summary vs targets, charts, bottlenecks, recommendations, residual risk, retest plan. Results feed the [Release Plan](../09-release-ops/release-plan.md) go/no-go.

## 7. Schedule, roles and constraints

| Activity | Owner | Milestone | Notes |
|---|---|---|---|
| Prepare environment and seed | Eng / QA | M7 | Deterministic seed |
| Run baseline and load | QA | M7 | |
| Analyse and tune; retest | Eng | M8 | |

Safety: the demo host is shared with functional testing, so load runs are scheduled and capped; no test writes real data.

## Completion Criteria

- [x] Every performance test traces to an NFR with a measurable target.
- [x] Workload model reflects the expected user mix, peaks and data distribution.
- [x] Baseline, load, stress, soak, spike and scalability scenarios are defined with success criteria.
- [x] Environment differences are listed and their effect assessed.
- [x] Percentile-based metrics and system monitoring are in place.
- [x] Pass/fail rules and reporting feed the release decision.
