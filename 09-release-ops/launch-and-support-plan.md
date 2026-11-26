---
id: PEOPLEOS-09-launch-and-support-plan
title: Launch and Support Plan — PeopleOS
domain: 09-release-ops
tier: optional
status: draft
version: 1.0.0
owner: product-manager
contributors: [support-lead, engineering-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [release-plan, vision-and-value-proposition]
feeds: [operational-readiness, post-launch-review, user-feedback-plan, release-plan]
applies_to: [enterprise, web]
---

# Launch and Support Plan — PeopleOS

> Written for this repository. There is no commercial launch: the "launch" is the R1 demonstration of the artifact to a reviewer. This plan is scoped to that reality rather than inventing a marketing campaign.

## 1. Launch objectives

| Objective | Metric | Target |
|---|---|---|
| Demonstrate the end-to-end journey | MET-04 critical E2E scenarios | 100% |
| Prove isolation | MET-03 isolation suite | 100% |
| Prove approval integrity | MET-07 | 100% |

All are engineering goals for the demo, not market outcomes.

## 2. Audience and positioning

| Segment | Message (benefit-led) | Proof point | Channel |
|---|---|---|---|
| Portfolio reviewer | "An HR workflow platform that treats approval integrity and audit as the hard problem" | Scripted demo journey; reproducible metric commands | Repository README |
| Technical interviewer | "Modular monolith, tenant isolation enforced twice, append-only audit" | ADRs and architecture docs | Repository |

**Terms to use and avoid:** use "portfolio artifact", "engineering goals", "demo environment". Avoid "production-ready", "compliant", "enterprise-grade" — each is unsupported (see [Vision & Value Proposition](../02-strategy/vision-and-value-proposition.md)).

## 3. Launch approach

| Phase | Audience | Activities | Owner | Success signal |
|---|---|---|---|---|
| Internal smoke | Operator | Deploy, run smoke test | Eng | Journeys pass |
| Demo walkthrough | Reviewer | Run UC-001 – UC-005 end to end | PM | All complete without error |
| UAT round | Role-players | Execute [UAT Plan](../07-quality/uat-plan.md) | PM | Sign-off |

## 4. Pricing and packaging

Not applicable: there is no commercial offering. Any future commercialisation is a separate decision (DEC log), not part of this plan.

## 5. User documentation and onboarding

| Material | Audience | Owner | Status |
|---|---|---|---|
| README (how to run, what it is and is not) | Reviewer | PM | Planned |
| Demo script (UC-001 – UC-005) | Reviewer | PM | Planned |
| Seed instructions | Operator | Eng | Planned |

## 6. Support readiness

| Item | Plan |
|---|---|
| Channels | Repository issues |
| Response targets | Best effort; no SLA |
| Staffing | Solo operator |
| Known issues and workarounds | Listed in README |
| Escalation | [Incident Management](incident-management.md) |
| Feedback capture | Route to [User Feedback Plan](../10-analytics/user-feedback-plan.md) |

## 7. Sales and partner enablement

Not applicable (B2B enterprise artifact, no sales motion).

## 8. Risks and contingencies

| Risk | Mitigation | Risk ID |
|---|---|---|
| Demo fails live | Scripted smoke test run before each demonstration | RISK-09 |
| Reviewer interprets scope as broader than delivered | README limitations section; non-goals listed | RISK-10 |

## Completion Criteria

- [x] Launch objectives link to metrics.
- [x] Messaging is specific to the audience and supported by proof.
- [x] Documentation and the demo script exist before the walkthrough.
- [x] Pricing/billing are explicitly not applicable.
- [x] Feedback capture and contingency plans exist.
