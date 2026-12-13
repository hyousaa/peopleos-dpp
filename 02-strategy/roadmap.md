---
id: PEOPLEOS-02-roadmap
title: Roadmap — PeopleOS
domain: 02-strategy
tier: recommended
status: approved
version: 1.1.0
owner: product-manager
contributors: [architect]
created: 2026-11-26
last_updated: 2026-12-13
depends_on: [mvp-and-prioritization, goals-and-metrics]
feeds: [milestone-plan, release-plan, wbs]
applies_to: [enterprise, web]
---

# Roadmap — PeopleOS

A twelve-week delivery baseline, one developer, vertical slices: each milestone ends with something demonstrable through UI, API, database and tests. A milestone that is only backend is not finished.

The milestone sequence below still occupies ten weeks of activity. DEC-016 sets the delivery baseline at twelve weeks because the WBS estimates more hours than ten weeks holds; the extra two weeks absorb that gap and are not unscheduled scope.

## Milestones

| Milestone | Week | Deliverable | Demonstrable proof |
|---|---|---|---|
| M1 Discovery | 1 | Validated problem for the demo persona | Discovery notes, updated brief |
| M2 Design | 2 | Information architecture, ERD, architecture, wireframes | Diagrams reviewed, ADRs written |
| M3 Foundation | 3 | Auth, tenant context, RBAC, audit skeleton | Login as three roles; cross-tenant request rejected; audit event written |
| M4 Core HR | 4–5 | Organisation tree, employee record, change requests | Onboard an employee end to end |
| M5 Workflow | 6–7 | Workflow definitions, versions, instances, approval tasks | Two-level approval executed, version immutable |
| M6 Operations | 8 | Leave, notification, audit UI | Leave request approved, balance changed once, auditor reconstructs |
| M7 Quality | 9 | Automated suites, performance run, security checks | All metrics reproducible |
| M8 Delivery | 10 | Deployment, documentation, demo script | One-command environment, scripted journey |

## Sequencing rules

1. **Tenant context before any business table.** A module written before tenant enforcement must be retrofitted, and retrofits leak.
2. **Workflow engine before leave.** Leave is a consumer of approval; building it first produces a bespoke approval path that must be deleted.
3. **Audit writes in the same transaction as the business change.** Retrofitting audit produces gaps at exactly the moments that matter.
4. **Tests with the slice, not after.** M7 hardens; it does not create coverage that M3–M6 skipped.

## What "week" means

One week is roughly 20 focused hours. The baseline is twelve weeks, or 240 hours, per DEC-016. M1 and M2 count as delivered because their outputs already exist as DPP documents. A milestone that exceeds its window by more than 50% triggers the cut line in [MVP & Prioritization](mvp-and-prioritization.md); the twelve-week baseline is already committed, so a further slip applies the cut line again rather than extending the timeline.

## Dependencies on the environment

| Milestone | Needs |
|---|---|
| M3 | Docker Compose stack, seeded tenants, CI running tests |
| M5 | Seeded organisation tree with at least two approval levels |
| M6 | Seeded leave types and a working calendar |
| M7 | Load-test dataset: 10k employees, 3 tenants |
| M8 | Deployment target and demo credentials |

## Risks to this schedule

Tracked in the [Risk Register](../06-project-mgmt/risk-register.md). The schedule risk that matters most is workflow-engine scope creep — three workflow types, no general-purpose expression language.

## After M8

Not planned here. Phase 2 candidates are recorded in [MVP & Prioritization](mvp-and-prioritization.md) §4 and are not commitments.

## Completion Criteria

- [x] Each milestone produces something demonstrable.
- [x] Sequencing rules state what must come before what.
- [x] Capacity assumptions are explicit.
- [x] Post-MVP work is explicitly not committed.
