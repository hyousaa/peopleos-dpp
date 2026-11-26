---
id: PEOPLEOS-06-resource-plan
title: Resource Plan — PeopleOS
domain: 06-project-mgmt
tier: optional
status: draft
version: 0.1.0
owner: product-manager
contributors: [architect]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [project-charter, wbs]
feeds: [milestone-plan, deployment-plan]
applies_to: [enterprise, web]
---

# Resource Plan — PeopleOS

## 1. People

| Role | Allocation | Note |
|---|---|---|
| Product / business analysis | 20% | Same person as engineering |
| Backend engineering | 45% | The bulk of the work |
| Frontend engineering | 20% | Five journeys, ten screens |
| QA and test automation | 15% | Must not be squeezed; it is a stated objective |

One person, four hats, 20 hours per week. The percentages are a budget for attention, not separate people.

## 2. Tooling and licences

| Item | Cost | Note |
|---|---|---|
| Go, PostgreSQL, React, Playwright, k6 | 0 | Open source |
| GitHub Actions | 0 | Free tier covers a solo project |
| Demo host | ~small monthly VM | Cheapest tier sufficient |
| Domain | optional | Not needed for a portfolio demo |

Total cash cost is near zero. The real budget is time: roughly 320 hours per the WBS against 200 available hours in ten weeks.

## 3. Environment resources

| Environment | vCPU / RAM | Purpose |
|---|---|---|
| Local | developer machine | Development and tests |
| CI | service containers | Ephemeral per run |
| Demo | 2 vCPU / 4 GB | Public demonstration |

## 4. Resource risks

| Risk | Effect | Response |
|---|---|---|
| Time is the binding constraint | Scope pressure at M4–M5 | Cut line applied early, not at the end |
| No second reviewer | Blind spots | Written decisions, external review at M8 |
| Machine used for both dev and demo | Contention during load tests | Run load tests before deploying the demo build |

## 5. What is not resourced

Design (no dedicated designer), security review (self-review only), legal or compliance advice (not obtained). Each absence is reflected in the claims the product is allowed to make.

## Completion Criteria

- [x] Roles are allocated as attention budgets.
- [x] Cash cost is stated, including that it is negligible.
- [x] The real constraint (time) is named with numbers.
- [x] Unresourced capabilities are listed so their absence is not a surprise.
