---
id: PEOPLEOS-06-milestone-plan
title: Milestone Plan — PeopleOS
domain: 06-project-mgmt
tier: recommended
status: approved
version: 1.1.0
owner: product-manager
contributors: [architect, qa-lead]
created: 2026-11-26
last_updated: 2026-12-13
depends_on: [roadmap, mvp-and-prioritization]
feeds: [release-plan, sprint-planning, wbs]
applies_to: [enterprise, web]
---

# Milestone Plan — PeopleOS

## 1. Milestones and exit criteria

| Milestone | Week | Exit criteria (all must hold) |
|---|---|---|
| M1 Discovery | 1 | Brief updated with interview findings or explicit hypothesis labels; assumptions ASM-01 and ASM-02 tested |
| M2 Design | 2 | IA, ERD, API surface and three critical wireframes reviewed; ADR-0001 – ADR-0005 written |
| M3 Foundation | 3 | Login works for three roles; tenant context enforced and tested; RBAC denies correctly; audit event written on login and role change |
| M4 Core HR | 4–5 | Onboarding reaches `Active`; employee directory scoped; data change request created and applied through approval |
| M5 Workflow | 6–7 | Definition with two steps; version pinned; next approver resolved; double decision returns 409 |
| M6 Operations | 8 | Leave approved, one debit, one notification; auditor filters and exports a chain |
| M7 Quality | 9 | MET-01 – MET-07 reproducible; isolation, concurrency and accessibility passes complete |
| M8 Delivery | 10 | One-command demo environment; demo script passes; documentation checks at zero errors |

## 2. Dependencies between milestones

```
M1 ─▶ M2 ─▶ M3 ─▶ M4 ─▶ M5 ─▶ M6 ─▶ M7 ─▶ M8
                     │
                     └── M4 needs department manager assignment (AC-007.1, DEC-024) before M5 can resolve approvers
```

M5 cannot start before M4 has a populated organisation tree; approver resolution is untestable otherwise.

## 3. Definition of done per milestone

A milestone is done when its exit criteria pass **and**:

- automated tests for the new behaviour are in CI;
- the affected documents are updated in the same change;
- no known critical or high severity defect is open.

## 4. Slip handling

| Slip | Response |
|---|---|
| ≤ 1 week behind | Recover within the next milestone; no scope change |
| > 1 week behind | Apply the cut line in [MVP & Prioritization](../02-strategy/mvp-and-prioritization.md) §6 |
| M5 overruns by two weeks | Cut the third workflow, not the engine's integrity guarantees |

The baseline was set once, at twelve weeks (DEC-016), after the WBS estimate was compared with capacity. Beyond that baseline the roadmap is not extended: a further slip means the scope was wrong, not the estimate.

## 5. Milestone risk watch

| Milestone | Highest risk | Early signal |
|---|---|---|
| M3 | Tenant enforcement retrofitted late | Any query written without a tenant predicate |
| M4 | Employee change semantics | Sensitive field applied without approval |
| M5 | Workflow engine scope creep | A condition language appears |
| M6 | Balance concurrency | Any balance update outside a transaction |
| M7 | Tests written late | A milestone closing with fewer tests than rules |

## Completion Criteria

- [x] Every milestone has testable exit criteria.
- [x] Dependencies are drawn.
- [x] Slip responses are decided in advance.
- [x] Early warning signals are named.
