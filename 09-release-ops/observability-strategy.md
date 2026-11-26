---
id: PEOPLEOS-09-observability-strategy
title: Observability Strategy — PeopleOS
domain: 09-release-ops
tier: recommended
status: draft
version: 1.0.0
owner: operations-lead
contributors: [engineering-lead, security-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [architecture-overview, non-functional-requirements]
feeds: [operational-readiness, incident-management, deployment-plan, test-strategy, analytics-plan]
applies_to: [enterprise, web]
---

# Observability Strategy — PeopleOS

> Written for this repository. The source session required "structured logging and request correlation id" (NFR-009) and an append-only audit (NFR-010); this strategy defines the `MON-` rules that NFR-009 and NFR-010 point to. All monitors run against the single demo environment; nothing here describes a production deployment, because none exists.

## 1. Objectives and service levels

| Service level indicator (SLI) | Target (SLO) | Source requirement | Measured by |
|---|---|---|---|
| API success rate (non-4xx intended) | ≥ 99% | NFR-004, MET-02 | Request outcome metric |
| Main-endpoint latency (p95) | < 500 ms | NFR-004, MET-06 | Latency metric |
| Approval decision uniqueness | 100% | NFR-006, MET-07 | Decision counters vs task counters |
| Audit write completeness | 100% of mutating requests | NFR-010, MET-05 | Audit count vs mutation count |

These are engineering targets for the demo dataset, not production SLAs.

## 2. Telemetry plan

| Signal | What we collect | Where | Retention | Owner |
|---|---|---|---|---|
| Metrics | Request rate, errors, latency percentiles, DB connection and lock counts, queue age (notifications) | Metrics store | 30 days | Engineering |
| Logs | Structured JSON application logs with correlation id and tenant id | Log store | 14 days | Engineering |
| Audit | Append-only business events | PostgreSQL `audit_logs` | Long, per policy | Engineering |
| Traces | Request-scoped spans (single service, so lightweight) | Trace store | 7 days | Engineering |
| Synthetic checks | Scripted login + submit + approve journey from outside | Synthetic runner | 30 days | Ops |

## 3. Logging standards

| Topic | Standard |
|---|---|
| Format | JSON with `timestamp` (UTC), `severity`, `component`, `correlation_id`, `tenant_id` |
| Levels | `error` (needs attention), `warn` (degraded), `info` (business fact), `debug` (off in demo) |
| Content rules | No secrets, tokens, password material; personal data minimised — log ids, not names |
| Audit events | Authentication, role/permission change, data change, approval decision, workflow config change |
| Retention and access | Logs 14 days; audit long; access restricted to engineering |
| Time | UTC, synchronised clock |

## 4. Alerting

| ID | Alert | Condition | Severity | Notify | Response / runbook | SLO |
|---|---|---|---|---|---|---|
| MON-001 | High request error rate | 5xx > 2% for 10 min | Page | On-call (solo) | Check recent deploy, DB health | SLI row 1 |
| MON-002 | Latency regression | p95 > 500 ms for 15 min | Ticket | Engineering | Profile slow endpoints, check locks | SLI row 2 |
| MON-003 | Audit write failure | Any mutating request without a matching audit row | Page | On-call | Stop mutations, investigate transaction | NFR-010 |
| MON-004 | Approval anomaly | Task decisions exceed tasks activated in a window | Page | On-call | Inspect concurrency path, locks | MET-07 |
| MON-005 | Audit table privilege drift | DB role gains UPDATE/DELETE on `audit_logs` | Page | Security | Revert privileges, investigate | NFR-010 |
| MON-006 | Notification backlog | Undelivered notifications older than 5 min | Ticket | Engineering | Check worker, DB | housekeeping |

**Alert quality rule:** review monthly; delete or tune any alert routinely ignored.

## 5. Dashboards and reports

| Dashboard | Audience | Content |
|---|---|---|
| Service health | On-call | SLIs, error budget, DB health |
| Integrity | Engineering | Audit coverage, decision uniqueness |
| Capacity | Engineering | Connection use, latency trend |

## 6. On-call and response

A single operator (solo project). Escalation is the [Incident Management](incident-management.md) plan; there is no 24/7 rota for a portfolio artifact, and this is stated rather than implied.

## 7. Privacy, security and cost of telemetry

Logs carry ids, not names, to honour data minimisation. Audit logs are Confidential and access-controlled. Retention is short except for audit. Cost is bounded by sampling of debug-level logs off in the demo.

## Completion Criteria

- [x] Each service level is tied to a requirement and has an SLI and measurement.
- [x] Telemetry covers metrics, logs, audit and at least one external synthetic check.
- [x] Logging rules prevent secrets and unnecessary personal data.
- [x] Every alert (MON-001 – MON-006) is actionable and links to a response.
- [x] Retention, access and on-call ownership are defined, and the absence of 24/7 support is stated.
