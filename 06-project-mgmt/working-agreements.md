---
id: PEOPLEOS-06-working-agreements
title: Working Agreements — PeopleOS
domain: 06-project-mgmt
tier: optional
status: draft
version: 0.1.0
owner: engineering-lead
contributors: [product-manager, qa-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [project-charter, communication-plan]
feeds: [release-plan, test-strategy]
applies_to: [enterprise, web]
---

# Working Agreements — PeopleOS

Rules the project holds itself to. They exist because a solo project has no code review to catch drift, so the rules must be checkable by the person applying them.

## 1. Code

| Agreement | Why |
|---|---|
| Every database query goes through a repository that requires tenant context | ADR-0003 has no backstop if a handler queries directly |
| Audit writes happen inside the business transaction | Otherwise the trail has holes exactly when it matters |
| No business rule implemented only in the UI | The API is the product; the UI is one client |
| No feature merged without tests for its rules | QA is a stated objective, not a phase |
| Dependencies pinned; upgrades are their own change | Incidental upgrades hide regressions |

## 2. Documents

| Agreement | Why |
|---|---|
| A decision goes to the decision log or an ADR before it goes to code | Prevents retro-fitted justification |
| A requirement change updates the PRD and the story in the same commit | Prevents document drift |
| Recovered content is labelled as recovered | Provenance matters more than polish |
| A metric without a reproducible command does not count | Prevents self-reported success |

## 3. Scope

| Agreement | Why |
|---|---|
| Adding scope requires removing scope | Capacity is fixed |
| The cut line is applied at plan time, not under pressure | Mid-sprint cuts are usually the wrong ones |
| "It would be nice" is not a reason | Stated to make it easy to refuse |

## 4. Honesty

| Agreement | Why |
|---|---|
| No claim of production readiness, compliance or customers | The product has none |
| Targets are labelled engineering goals | Avoids implying measured performance |
| Unverified competitor cells are marked, not guessed | A wrong comparison undermines the whole analysis |
| Limitations are written where a reader will look for them | Hiding them is the failure mode |

## 5. Review checklist (applied before each milestone closes)

- [ ] Every new endpoint has tenant and scope enforcement plus a test
- [ ] Every new business rule has a scenario
- [ ] Every new decision is recorded
- [ ] Every claim in the README is still true
- [ ] No document contradicts another about scope

## Completion Criteria

- [x] Every agreement is checkable, not aspirational.
- [x] The reasons are stated so the rule survives a future self.
- [x] A review checklist operationalises the agreements.
- [x] Honesty rules are explicit.
