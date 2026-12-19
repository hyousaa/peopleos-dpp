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

### 3.2 Evidence recorded (2026-12-18)

| Item | State | Note |
|---|---|---|
| Backend `check` workflow | Pass | CI run `50307912799` on `1105903`: build, unit, integration, isolation, lint, `govulncheck`, gitleaks, image build |
| Frontend `check` workflow | Pass | CI run `50308086190` job `check`: `tsc`, ESLint, 14 Vitest tests, production build, image build |
| One-command demo (native) | Pass | `scripts/demo.sh` (DEC-046) starts Postgres, migrates, seeds, runs the API and serves the built web client on `:4173`; `/readyz` and login through the proxy returned 200 |
| Scripted demo journeys | Pass | Eight Playwright tests (five journeys + login spec) green locally against `demo-local` and in CI run `50308086190` job `e2e` |
| Accessibility | Pass (axe) | axe-core assertions on login and Pending Approvals report no serious or critical violations; a manual keyboard pass is recorded in the QE handoff as reviewed, not audited |
| Performance (NFR-004) | Pass (smoke) | Go smoke (DEC-047), 50 rps for 2 minutes: 6000 requests, 0 errors, p95 2 ms against the local stack |
| Restore rehearsal | Pass | `pg_dump` before a mutation, restore into `peopleos_restore`: counts matched (6 employees, 34 audit rows, 4 departments); `/readyz` and login returned 200 against the restored database |
| Container `docker compose` path | Pass | `make demo-container` (DEC-049) built the runtime images and started the stack in 14 seconds; `/readyz` and proxy login returned 200, and the eight Playwright journeys passed against `http://localhost:8080` |
| Go/no-go decision | **Go (demonstration release)** | DEC-048. Limits: single host, no production environment, no a11y conformance claim, no 24/7 support, solo review (RISK-07), container path unproven |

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

**Decision:** ☑ Go (demonstration release) — product manager, 2026-12-18, DEC-048; container path closed 2026-12-19. Structural limits remain listed.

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
