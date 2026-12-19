---
id: PEOPLEOS-09-operational-readiness
title: Operational Readiness Review — PeopleOS
domain: 09-release-ops
tier: recommended
status: draft
version: 1.0.0
owner: operations-lead
contributors: [engineering-lead, qa-lead, product-manager, security-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [deployment-plan, observability-strategy, incident-management, backup-and-recovery]
feeds: [release-plan, launch-and-support-plan, planning-readiness-review]
applies_to: [enterprise, web]
---

# Operational Readiness Review — PeopleOS R1

> Written for this repository. This checklist is applied before the R1 demonstration. Items that assume a production environment are marked "not applicable — no production" rather than falsely ticked.

## 1. Readiness checklist

| # | Area | Check | Critical? | Status | Evidence / owner |
|---|---|---|---|---|---|
| 1 | Deployment | Deployment and rollback rehearsed in the demo environment | Yes | Native and container paths rehearsed; restore recorded; environment recreated, not rolled back | `scripts/demo.sh`, `scripts/demo-container.sh`, release plan §3.2 |
| 2 | Deployment | Configuration, secrets and migrations verified | Yes | Verified | migrate + seed via env, CI runs, `scripts/demo.sh` |
| 3 | Monitoring | Dashboards and alerts live; alerts tested | Yes | Planned | MON-001 – MON-006 |
| 4 | Monitoring | Synthetic check covers the main journey | Yes | Planned | observability §2 |
| 5 | Incidents | On-call (solo), escalation and runbooks in place | Yes | Documented | [Incident Management](incident-management.md) |
| 6 | Incidents | Communication templates ready | No | Documented | incident §4 |
| 7 | Recovery | Backups running; restore tested within RPO/RTO | Yes | Restore rehearsal recorded 2026-12-18 | `pg_dump` → `peopleos_restore`, counts matched |
| 8 | Security | Security tests complete; no open Critical findings | Yes | Planned | [Security Test Plan](../07-quality/security-test-plan.md) |
| 9 | Security | Access to the demo host limited and audited | Yes | Planned | environment-strategy |
| 10 | Privacy | Privacy notices and data-subject processes ready | Yes | **Not applicable — no real data** | privacy-requirements |
| 11 | Performance | Load targets met (NFR-004, NFR-007) | Yes | Smoke passed: 50 rps, 0 errors, p95 2 ms | Go smoke DEC-047; not a capacity test |
| 12 | Capacity | Host capacity and DB connections verified | No | Planned | infrastructure-and-scalability |
| 13 | Dependencies | Vendor limits and contacts confirmed | No | **N/A — no vendors** | — |
| 14 | Support | Documentation and known issues ready | Yes | Demo command and limits documented | repository READMEs, QE handoff |
| 15 | Business | Billing, legal terms, pricing live | No | **N/A — not commercial** | — |
| 16 | Analytics | Events and dashboards verified for launch metrics | No | Events emitted to logs and `/metrics`; no external dashboard (accepted) | detail in observability strategy |
| 17 | Documentation | Runbooks and architecture docs current | No | In progress | — |
| 18 | People | Launch roles and availability confirmed | No | Solo operator | — |

## 2. Gaps and risk acceptance

| # | Gap | Risk | Mitigation | Accepted by |
|---|---|---|---|---|
| 7 | Restore not yet rehearsed | RISK-12 | Rehearsal scheduled in M8; restore documented | Engineering lead |
| 15 | No commercial terms | RISK-10 | Framed as portfolio artifact | Product |

### 2.1 M8 note (2026-12-13)

- The one-command demo stack is defined (`db`, `migrate`, `seed`, `api`, `web`) and both images build in their own CI jobs. An end-to-end compose run is **not yet proven**: a local build exceeded ten minutes and the CI e2e job was cancelled while still building. The demo seed now creates departments, positions, employees and manager links, so the journeys can run once the stack starts.
- Backup/restore is still a rehearsal against a temporary database (DEC-021); no standing second database exists.
- There is no 24/7 support and no production environment; see the stated limits in the README of each repository.

## 3. Conclusion

☐ Ready ☐ Ready with accepted gaps ☐ Not ready — **Reviewer:** operations lead / engineering lead, pending M8. Summary: operational controls are documented; the two hard gates (restore rehearsal, full security pass) close in M8.

## Completion Criteria

- [x] Every checklist item is marked with evidence, a gap plan or a reasoned "not applicable".
- [x] Critical gaps are identified and owned.
- [x] Recovery and rollback are recognised as needing rehearsal, not just documentation.
- [x] The conclusion is recorded and links to the Release Plan.
