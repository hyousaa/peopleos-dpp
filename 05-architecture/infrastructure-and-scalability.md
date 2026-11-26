---
id: PEOPLEOS-05-infrastructure-and-scalability
title: Infrastructure and Scalability — PeopleOS
domain: 05-architecture
tier: optional
status: draft
version: 0.1.0
owner: architect
contributors: [engineering-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [architecture-overview, non-functional-requirements]
feeds: [environment-strategy, deployment-plan, observability-strategy, backup-and-recovery]
applies_to: [enterprise, web]
---

# Infrastructure and Scalability — PeopleOS

> Written for this repository. The source session named Docker Compose and GitHub Actions and nothing beyond that.

## 1. Topology

```
                ┌──────────────────────────┐
  browser ──443─▶  reverse proxy (TLS)     │
                └────────────┬─────────────┘
                             │
                ┌────────────▼─────────────┐
                │  api (Go, stateless)     │  ← 1..N containers
                │  serves SPA + /api/v1    │
                └───────┬──────────┬───────┘
                        │          │
              ┌─────────▼───┐  ┌───▼──────────┐
              │ PostgreSQL  │  │ Redis (opt.) │
              └─────────────┘  └──────────────┘
```

The SPA is embedded in the Go binary and served from the same origin. One origin removes CORS, simplifies cookies and cuts one deployment unit.

## 2. Environments

| Environment | Purpose | Data |
|---|---|---|
| local | Development | Seeded 3 tenants |
| ci | Tests on every push | Ephemeral PostgreSQL service container |
| demo | Portfolio demonstration | Seeded 3 tenants, load dataset 10k employees |

No production environment exists. Stating otherwise would be a misrepresentation.

## 3. Capacity model

| Assumption | Value | Basis |
|---|---|---|
| Active users | 50 concurrent | Demo audience plus automated load |
| Requests per second | 50 sustained, 200 peak | Load test target for NFR-004 |
| Employees per tenant | 10,000 | Seed dataset |
| Audit events per day | ~100,000 at load | Derived from request rate |
| Database size at demo scale | < 5 GB | Estimate, verified in load test |

## 4. Scaling path

| Pressure | First response | Not the first response |
|---|---|---|
| CPU-bound API | Add API containers (stateless, ADR-0002) | Split services |
| Read-heavy queries | Indexes, then a read replica | Caching everything |
| Audit table growth | Monthly partitions, archive cold partitions | Deleting events |
| Slow approval queries | Index on `(tenant_id, status, step_order)` | Denormalising the instance table |
| Notification volume | Move to Redis-backed queue | Making the UI poll faster |

## 5. Cost and operational reality

A single small VM with 2 vCPU and 4 GB runs the whole stack at demo scale. The point of recording this is honesty: the product is not engineered for enterprise load, and [goals-and-metrics](../02-strategy/goals-and-metrics.md) labels its targets as engineering goals for a controlled environment.

## 6. Availability posture

| Property | Value |
|---|---|
| Redundancy | None; single instance |
| Maintenance window | None defined; the demo is redeployed |
| RTO | Not committed |
| RPO | Backup daily; restore untested until M8 |

Enterprise buyers would require far more. The gap is documented, not papered over — see [Operational Readiness](../09-release-ops/operational-readiness.md).

## Completion Criteria

- [x] Topology is drawn and explained.
- [x] Environments are listed with their data.
- [x] Capacity assumptions are stated as assumptions.
- [x] Scaling responses are ordered, with explicit non-responses.
- [x] Availability gaps are documented.
