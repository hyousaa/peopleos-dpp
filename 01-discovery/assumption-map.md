---
id: PEOPLEOS-01-assumption-map
title: Assumption Map — PeopleOS
domain: 01-discovery
tier: recommended
status: approved
version: 1.0.0
owner: product-manager
contributors: [architect]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [product-brief, user-research]
feeds: [prd, risk-register, mvp-and-prioritization]
applies_to: [enterprise, web]
---

# Assumption Map — PeopleOS

Every assumption the plan rests on, with the cost of being wrong and how it gets tested. Assumptions are not facts until the evidence column says so.

## Register

| ID | Assumption | Type | If wrong | Test | Evidence today |
|---|---|---|---|---|---|
| ASM-01 | Enterprise HR approvals are a real bottleneck, not a solved problem | Desirability | Product has no reason to exist | Interviews R1, R3 | None |
| ASM-02 | Buyers prefer workflow depth over module breadth | Desirability | Positioning collapses to a niche | Competitor trial, 3 interviews | None |
| ASM-03 | Departing or absent approvers are common enough to design for | Desirability | Delegation is wasted complexity | Interview R2 | None |
| ASM-04 | An approval trail with actor, time, before/after values satisfies an internal auditor | Feasibility | Audit model needs redesign | Auditor interview R4 | None |
| ASM-05 | One Go service can serve auth, org, employee, workflow, leave, audit and notification at MVP load | Feasibility | Premature split into services | Load test at 50 rps sustained | None |
| ASM-06 | Tenant isolation can be enforced at the middleware plus repository layer without leaking through a missed query | Feasibility | Security model fails | Isolation test suite, cross-tenant scenarios | Design only, ADR-0003 |
| ASM-07 | A solo developer can complete the MVP in 10 weeks at the stated scope | Viability | Roadmap slips or scope is cut | Milestone review at M3 | None |
| ASM-08 | Leave balance computed from append-only transactions stays consistent under concurrent approval | Feasibility | Balance corruption in production | Concurrency test, TS-009 | Design only, BR-027 |

## Risk ranking

```
impact if wrong
   high │  ASM-01        ASM-06
        │  ASM-02        ASM-05
        │  ASM-04        ASM-08
   low  │  ASM-03        ASM-07
        └──────────────────────────
          likely        unlikely to be wrong
```

ASM-01 and ASM-02 are the ones that invalidate the project. They are cheap to test — five conversations — and must be tested before the readiness gate.

## Assumptions that were closed

None. No assumption here has moved to "validated"; the repository contains no research evidence.

## Completion Criteria

- [x] Every assumption states what happens if it is wrong.
- [x] Each has a test that can produce a negative result.
- [x] The evidence column is honest about being empty.
- [ ] ASM-01 and ASM-02 are tested before the planning gate closes.
