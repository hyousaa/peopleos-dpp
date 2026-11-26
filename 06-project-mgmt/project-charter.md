---
id: PEOPLEOS-06-project-charter
title: Project Charter — PeopleOS
domain: 06-project-mgmt
tier: recommended
status: approved
version: 1.0.0
owner: product-manager
contributors: [architect]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [product-brief, mvp-and-prioritization, roadmap]
feeds: [risk-register, milestone-plan, wbs, working-agreements]
applies_to: [enterprise, web]
---

# Project Charter — PeopleOS

## 1. Purpose

Build and document an enterprise HR operations platform that demonstrates five engineering competencies: backend engineering, business and system analysis, quality assurance, full-stack development, and system architecture.

## 2. Objectives

| # | Objective | Measure |
|---|---|---|
| 1 | Deliver the MVP journey end to end | Demo script passes in one environment |
| 2 | Prove tenant isolation | MET-03 at 100% |
| 3 | Prove approval integrity | MET-06, MET-07 at 100% |
| 4 | Keep the documentation set internally consistent | All three framework checks at zero errors |
| 5 | Make the reasoning legible to a reviewer | Every decision has a reason and a reversal trigger |

## 3. In scope

Identity, organisation, employee records, workflow with versioned definitions, leave as reference request type, audit, notification, dashboard. Documentation for all of it.

## 4. Out of scope

Payroll, attendance, recruitment, performance, native mobile, SSO/SCIM, compliance certification, sales and pricing.

## 5. Constraints

| Type | Constraint |
|---|---|
| Capacity | One developer, ~20 h/week, 10 weeks |
| Technology | Go, PostgreSQL, React (DEC-004) |
| Quality | No feature ships without tests for its business rules |
| Honesty | No claim about production readiness, compliance or customers |

## 6. Success and failure criteria

| | |
|---|---|
| **Success** | The demo journey runs from a clean checkout; the three validators pass; a reviewer can reconstruct any decision from the documents |
| **Partial** | MVP journey works but a quality metric is unmeasured — treated as failure for the metric, not for the product |
| **Failure** | Cross-tenant access possible, double approval possible, or balance corrupted — any one invalidates the product's claim |

## 7. Governance

| Role | Person | Authority |
|---|---|---|
| Sponsor and product owner | Rakha Yandra Putra | Scope, priority, cut decisions |
| Architect | Rakha Yandra Putra | Technical decisions, ADRs |
| QA lead | Rakha Yandra Putra | Release gate |

Solo project: the same person holds every role. That is a risk, recorded as RISK-07, and mitigated by writing decisions down instead of holding them in memory.

## 8. Approval

Charter approved 2026-11-26. Changes to scope require a decision-log entry, not an edit to this document.

## Completion Criteria

- [x] Objectives are measurable.
- [x] Scope and exclusions are explicit.
- [x] Constraints include honesty about claims.
- [x] Failure criteria define what invalidates the product.
- [x] Solo-role risk is acknowledged.
