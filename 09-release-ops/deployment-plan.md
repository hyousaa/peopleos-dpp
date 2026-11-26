---
id: PEOPLEOS-09-deployment-plan
title: Deployment Plan — PeopleOS
domain: 09-release-ops
tier: recommended
status: draft
version: 1.0.0
owner: engineering-lead
contributors: [operations-lead, qa-lead, security-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [release-plan, environment-strategy, infrastructure-and-scalability]
feeds: [operational-readiness, incident-management, observability-strategy]
applies_to: [enterprise, web]
---

# Deployment Plan — PeopleOS

> Written for this repository. The source session listed "M8 Delivery" but not the mechanics. This is the standing procedure for deploying the single demo environment; it does not describe a multi-instance production rollout.

## 1. Deployment approach

| Topic | Decision |
|---|---|
| Strategy | Recreate — stop the container, apply migrations, start the new image |
| Automation | One pipeline: build image → migrate → deploy → smoke test |
| Downtime expected | Brief; acceptable for a demo with no real users |
| Roles during deployment | Solo operator: executes, verifies, and records; self-review checklist substitutes for a second reviewer |

## 2. Prerequisites checklist

- [ ] Release candidate built once and tested per [Test Strategy](../07-quality/test-strategy.md) gates.
- [ ] Target host healthy; database reachable.
- [ ] Migration reviewed; backward-compatible ordering defined.
- [ ] Secrets present in environment, none in source (SR-004).
- [ ] Backup/restore point confirmed ([Backup & Recovery](backup-and-recovery.md)).
- [ ] Monitoring and alerts active ([Observability Strategy](observability-strategy.md)).
- [ ] Rollback steps reviewed.

## 3. Deployment steps

| # | Step | Owner | Action reference | Expected result | If it fails |
|---|---|---|---|---|---|
| 1 | Announce start | Operator | — | Change window noted | — |
| 2 | Verify backup | Operator | `pg_dump` snapshot | Backup id recorded | Stop |
| 3 | Apply forward-only migration | Operator | `migrate up` | Migration log clean | Roll back per §5 |
| 4 | Deploy new image | Operator | `docker compose up -d` | Health check passes | Stop, roll back |
| 5 | Smoke test | Operator | login + submit + approve script | Key journeys pass | |
| 6 | Post-deploy checks | Operator | Dashboard | Error rate and latency within thresholds | |

## 4. Verification

| Check | Method | Pass criteria |
|---|---|---|
| Health and version | Status endpoint | Expected version running |
| Smoke test | Scripted journeys | All pass |
| Metrics | Dashboard | Error rate and latency within thresholds (NFR-004) |
| Audit | Insert a change and read its event | Event present, in-transaction (NFR-010) |

## 5. Technical rollback procedure

| Step | Action | Verification |
|---|---|---|
| 1 | Stop the new container | Host responsive |
| 2 | Redeploy previous image | Health check passes |
| 3 | Data: keep compatible schema (forward-only) or restore snapshot | Data matches pre-deploy state if restored |
| 4 | Verify health and key journeys | Smoke test passes |
| 5 | Record the rollback in the incident/change log | Entry exists |

Decision criteria for rollback are in the [Release Plan](release-plan.md); this is the *how*.

## 6. Post-deployment

Watch the dashboard for the first hour. Because no real users exist, "hypercare" is a scripted re-run of the critical journeys rather than traffic monitoring.

## Completion Criteria

- [x] A person unfamiliar with the system could follow the steps.
- [x] Prerequisites, verification and rollback are explicit and owned.
- [x] Data migration and backup handling are addressed.
- [x] The procedure targets the single demo environment, stated honestly.
- [x] No secrets or personal data appear in the document.
