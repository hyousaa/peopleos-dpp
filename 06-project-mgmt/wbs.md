---
id: PEOPLEOS-06-wbs
title: Work Breakdown Structure — PeopleOS
domain: 06-project-mgmt
tier: optional
status: draft
version: 0.2.0
owner: product-manager
contributors: [architect]
created: 2026-11-26
last_updated: 2026-12-13
depends_on: [milestone-plan, component-design]
feeds: [sprint-planning, resource-plan]
applies_to: [enterprise, web]
---

# Work Breakdown Structure — PeopleOS

Work packages sized at half a day to two days. Estimates in hours; a package above 16 h is split before it is scheduled.

## 1. Packages by milestone

| Milestone | Package | Est. |
|---|---|---|
| M1 | Interview script, 3 interviews, notes synthesis | 12 |
| M1 | Competitor trial and comparison table | 4 |
| M1 | Brief and assumptions update | 4 |
| M2 | Information architecture and flows | 8 |
| M2 | ERD and table specifications | 10 |
| M2 | API surface and error envelope | 6 |
| M2 | Three critical wireframes | 10 |
| M2 | ADR-0001 – ADR-0005 | 6 |
| M3 | Compose stack, migrations runner, config | 8 |
| M3 | Identity: login, session, reset | 14 |
| M3 | Authorization: roles, permissions, middleware | 12 |
| M3 | Tenant middleware and isolation suite skeleton | 8 |
| M3 | Audit writer and first events | 6 |
| M4 | Organisation: departments, positions, tree | 12 |
| M4 | Employee record and directory with scope | 14 |
| M4 | Onboarding flow and status transitions | 10 |
| M4 | Change request creation | 6 |
| M5 | Definition, version, step storage | 10 |
| M5 | Approver resolver | 8 |
| M5 | Instance service and status machine | 12 |
| M5 | Task decision with optimistic lock | 10 |
| M5 | History and audit integration | 6 |
| M6 | Leave types, balances, transactions | 14 |
| M6 | Leave submission and validation | 8 |
| M6 | Notification module and UI | 8 |
| M6 | Audit UI with filters and export | 10 |
| M7 | Integration suite for transactions | 10 |
| M7 | E2E for five critical journeys | 12 |
| M7 | Load test and tuning | 8 |
| M7 | Accessibility pass | 6 |
| M8 | Demo environment and seed data | 8 |
| M8 | Demo script and walkthrough | 6 |
| M8 | Documentation pass and validators | 4 |

## 2. Total

Roughly 320 hours, which at 20 h/week is 16 weeks — **six weeks more than the roadmap allows**. This is the single most important number in the plan.

## 3. Consequence

The estimate and the roadmap disagree, so one of them is wrong. The response is the cut line, applied in this order before M4:

| Cut | Hours saved |
|---|---|
| Dashboard beyond pending approvals | 10 |
| Notification preferences and history UI | 6 |
| Leave policy configuration UI (seed policies instead) | 8 |
| Reporting filters | 6 |
| Onboarding flow reduced to a single form | 8 |
| Quarterly-onboarding wizard polish | 4 |

Total recoverable: ~42 hours, which is not enough for ten weeks. Decided by DEC-016: the baseline is 12 weeks (240 hours) with this cut line applied. M1–M2 (60 hours) count as delivered because their outputs already exist as DPP documents, so the remaining packages are ~260 hours, reduced to ~218 hours by the cut line — about eleven weeks, with the twelfth as buffer. Ten weeks would require roughly forty further hours of cuts that have not been identified, so it is not claimed.

## Completion Criteria

- [x] Packages are sized, not just named.
- [x] The total is compared against capacity, and the disagreement is stated.
- [x] Recovery options are enumerated with their cost.
- [x] The timeline-or-scope decision is taken at the planning gate (DEC-016: 12-week baseline with the cut line applied).
