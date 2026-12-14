---
id: PEOPLEOS-09-release-plan
title: Release Plan — PeopleOS
domain: 09-release-ops
tier: mandatory
status: draft
version: 1.0.0
owner: product-manager
contributors: [engineering-lead, qa-lead, operations-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [prd, test-strategy, risk-register]
feeds: [deployment-plan, operational-readiness, launch-and-support-plan, post-launch-review]
applies_to: [enterprise, web]
---

# Release Plan — PeopleOS R1 (MVP)

> Written for this repository. The source session planned an 8-milestone, 10-week build with M8 as delivery. R1 is the MVP release at M8; it is a demonstration release, not a production launch.

## 1. Release summary

| | |
|---|---|
| **Release ID / name** | R1 — MVP |
| **Type** | MVP / initial |
| **Target date / window** | M8, week 10 of the roadmap |
| **Audience** | Portfolio reviewer and role-players in the demo environment |
| **Release manager** | Engineering lead · **Decision maker (go/no-go):** Product manager |

## 2. Scope

| Item | ID | Status | Notes |
|---|---|---|---|
| Identity, tenant, RBAC | FR-001, FR-002 (US-001–004) | In scope | |
| Organisation | FR-003 (US-005–008) | In scope | |
| Employee | FR-004 (US-009–013) | In scope | |
| Workflow and approval | FR-005 (US-014–019) | In scope | The differentiator |
| Leave | FR-005 (US-020–024) | In scope | Reference request type |
| Audit and notification | FR-006, FR-007 (US-025–028) | In scope | |
| Dashboard | FR-008 (US-029–031) | In scope | |
| SSO, SCIM, compliance certification | INT-001, INT-002 | Deferred | See DEC-010 |

**Visible changes:** first release; no migration from a prior version.

## 3. Release strategy

| Question | Decision |
|---|---|
| Rollout approach | Recreate the single demo environment |
| Phases | Internal smoke → scripted journey demo → UAT |
| Advance criteria | All Must scenarios pass; isolation suite 100% |
| Data migration needed | No (fresh seed) |
| Compatibility | Single web client, deployed together |

### 3.1 Release candidate checklist

- [ ] All in-scope stories meet their acceptance criteria.
- [ ] Test Strategy "ready to release" criteria met.
- [ ] Deployment and rollback rehearsed.
- [ ] Monitoring and alerts in place ([Observability Strategy](observability-strategy.md)).
- [ ] [Operational Readiness](operational-readiness.md) checklist complete.
- [ ] Support and documentation ready.

### 3.2 Evidence recorded 2026-12-13

| Item | State | Note |
|---|---|---|
| Backend `check` workflow | Recorded | Build, unit, integration, isolation, lint, `govulncheck`, gitleaks green on the integrated tip |
| Frontend `check` workflow | Recorded | `tsc --noEmit`, ESLint, 14 Vitest tests and the production build green |
| Tenant isolation suite (MET-03) | Recorded | `make test-isolation` runs in CI on every push |
| Documentation checks | Recorded | `sdf-check` reports 0 errors and 0 warnings |
| One-command demo stack | Defined, not yet rehearsed end to end | `docker compose` defines db, migrate, seed, api and web; images build in CI. A full run and the scripted journeys remain open |
| Rollback rehearsal | Not performed | The single demo environment is recreated, not rolled back |
| Scripted demo journeys | Pending | The Playwright journey job against the compose stack is the remaining evidence |
| Go/no-go decision | Open | Not signed; this table records evidence, it does not approve the release |

## 4. Go / no-go criteria

| Criterion | Threshold | Evidence | Status |
|---|---|---|---|
| Must scenarios pass | 100% | Test report | |
| Open Critical defects | 0 | Defect list | |
| Open High defects | 0 or approved exception | Defect list + approval | |
| NFR-004, NFR-007 targets | Met or exception approved | Load results | |
| Tenant isolation suite | 100% (MET-03) | CI report | |
| Audit coverage | 100% (MET-05) | Coverage matrix | |
| Security review | No open Critical findings | [Security Test Plan](../07-quality/security-test-plan.md) | |
| Rollback tested | Yes | Rehearsal log | |
| Open High risks | Accepted with mitigation | [Risk Register](../06-project-mgmt/risk-register.md) | |

**Decision:** ☐ Go · ☐ Conditional go · ☐ No-go — by product manager.

## 5. Schedule

| Milestone | Activity | Owner |
|---|---|---|
| M7 | Code freeze; release candidate; full test cycle | Engineering / QA |
| M7 end | Regression; go/no-go | QA / PM |
| M8 | Deploy per [Deployment Plan](deployment-plan.md) | Engineering |
| M8 | UAT and post-deploy verification | QA / role-players |

## 6. Communication

| Audience | Message | Channel | When | Owner |
|---|---|---|---|---|
| Team (solo) | Release status | Repo notes | T–1 day, T–0 | PM |
| Reviewers | Demo script and limitations | README / demo notes | At release | PM |

## 7. Rollback plan

| Item | Plan |
|---|---|
| **Rollback triggers** | Error rate > 2% for 10 min; Critical defect; data integrity issue (double decision, tenant leak) |
| **Decision authority** | Engineering lead |
| **Method** | Redeploy previous image; restore snapshot if schema incompatible |
| **Data changes** | Forward-only migrations; snapshot restore if unsafe |
| **Verification after rollback** | Smoke test and integrity checks pass |
| **Point of no return** | Once a migration drops a column, only snapshot restore reverses it |

## 8. Post-release monitoring

| Period | Watch | Owner | Escalation |
|---|---|---|---|
| First hours | Error rate, latency, audit coverage, decision uniqueness | Engineering | [Incident Management](incident-management.md) |
| First week | MET-01 – MET-07 reproducible results | PM | |

Follow-up: [Post-Launch Review](../10-analytics/post-launch-review.md) at week 2.

## 9. Risks

| ID | Release risk | Mitigation | Owner |
|---|---|---|---|
| RISK-09 | Tests incomplete at M7 | Vertical-slice testing; milestone gate requires CI green | QA |
| RISK-07 | Solo project, no reviewer | ADRs and decision log; self-review checklist | Product |
| RISK-10 | Artifact described as production-ready | README states limitations; metrics labelled engineering goals | Product |

## 10. Sign-off

| Role | Name | Decision | Date |
|---|---|---|---|
| Product | | ☐ Approve | |
| Engineering | | ☐ Approve | |
| QA | | ☐ Approve | |

## Completion Criteria

- [x] Scope lists requirement and story IDs and states what is deferred.
- [x] Rollout strategy and phase criteria are defined.
- [x] Go/no-go criteria are measurable, evidenced and owned.
- [x] Rollback triggers, method, authority and data handling are defined.
- [x] Communication is planned.
- [x] Post-release monitoring and a review date exist.
- [x] Quality gates match the Test Strategy; the release is honestly framed as a demonstration.
