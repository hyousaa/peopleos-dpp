---
id: PEOPLEOS-00-planning-readiness-review
title: Planning Readiness Review — PeopleOS
domain: 00-foundation
tier: mandatory
status: in-review
version: 1.3.0
owner: product-manager
contributors: [architect, qa-lead, security-lead]
created: 2026-11-26
last_updated: 2026-12-13
depends_on: [product-brief, goals-and-metrics, prd, user-stories, test-strategy, risk-register]
feeds: [roadmap, release-plan]
applies_to: [enterprise, web]
---

# Planning Readiness Review — PeopleOS

Gate between planning and building. Build starts only when every **Mandatory** row is `Pass`, or its exception is recorded with an owner and a date.

## 1. Scope readiness

| # | Criterion | Status | Evidence |
|---|---|---|---|
| 1.1 | Problem statement is stated and evidence is labelled hypothesis or fact | Pass | [Product Brief](../01-discovery/product-brief.md) §2, §5 |
| 1.2 | Target segment is narrow enough to name a first customer | Pass | Enterprise, 500+ employees |
| 1.3 | Non-goals are written | Pass | [MVP & Prioritization](../02-strategy/mvp-and-prioritization.md) §5 |
| 1.4 | MVP cut line is explicit and defensible | Pass | Three workflows, `Must` set only |
| 1.5 | Every `Must` requirement has a user story and acceptance criteria | Pass | [User Stories](../03-requirements/user-stories.md) |

## 2. Requirements readiness

| # | Criterion | Status | Evidence |
|---|---|---|---|
| 2.1 | Functional requirements are uniquely identified and testable | Pass | FR-001 – FR-008 |
| 2.2 | Business rules are separated from requirements | Pass | [Business Rules](../03-requirements/business-rules.md) BR-001 – BR-031 |
| 2.3 | Non-functional requirements carry measurable targets | Pass | NFR-001 – NFR-012 |
| 2.4 | Requirements trace to goals | Pass | [Traceability Matrix](../03-requirements/requirements-traceability-matrix.md) |
| 2.5 | Ambiguities are either closed or listed as open questions | Pass | All three items in [Decision Log](decision-log.md) now carry a resolution: the labour-law question is deferred by DEC-015, the second-tenant question is closed by DEC-017 and approval delegation by DEC-018 |

## 3. Design readiness

| # | Criterion | Status | Evidence |
|---|---|---|---|
| 3.1 | Information architecture exists for all MVP domains | Pass | [Information Architecture](../04-ux-ui/information-architecture.md) |
| 3.2 | Primary flows are modelled | Pass | [User Flow](../04-ux-ui/user-flow.md) UF-01 – UF-06 |
| 3.3 | Wireframes exist for approval-critical screens | Pass (drawn from state tables) | [Wireframe Spec](../04-ux-ui/wireframe-spec.md) §2–§3 layout inventory plus [UI Design](../04-ux-ui/ui-design.md) state tables. DEC-014 accepts these as the build reference and defers high-fidelity wireframes; not an unaddressed gap |
| 3.4 | Design system decisions are recorded | Pass | [Design System](../04-ux-ui/design-system.md) §2–§6 record semantic tokens, type scale, spacing, component states and content rules. Token implementation is a build task carried by WI-017, not a planning decision |

## 4. Technical readiness

| # | Criterion | Status | Evidence |
|---|---|---|---|
| 4.1 | Architecture is decided and justified | Pass | [Architecture Overview](../05-architecture/architecture-overview.md), ADR-0001 |
| 4.2 | Data model covers all MVP entities | Pass | [Data Model](../05-architecture/data-model.md) |
| 4.3 | Tenant isolation strategy is explicit | Pass | ADR-0003, BR-001 – BR-006 |
| 4.4 | API contract shape is agreed | Pass | [API Specification](../05-architecture/api-specification.md) |
| 4.5 | Technology choices are recorded with version and reason | Pass | [Technology Stack](../05-architecture/technology-stack.md) |

## 5. Quality readiness

| # | Criterion | Status | Evidence |
|---|---|---|---|
| 5.1 | Test strategy names layers, tools and ownership | Pass | [Test Strategy](../07-quality/test-strategy.md) |
| 5.2 | Critical scenarios exist for every high-risk rule | Pass | [Test Scenarios](../07-quality/test-scenarios.md) TS-001 – TS-020 |
| 5.3 | Acceptance criteria are written testably | Pass | `AC-xxx.y` in User Stories |
| 5.4 | UAT approach is defined | Pass | [UAT Plan](../07-quality/uat-plan.md) defines participants, eight Must scenarios, entry and exit criteria, triage and sign-off. Execution is scheduled at M8, which is release activity rather than a planning gap |

## 6. Security readiness

| # | Criterion | Status | Evidence |
|---|---|---|---|
| 6.1 | Data is classified | Pass | [Data Classification](../08-security/data-classification.md) |
| 6.2 | Access control model is defined | Pass | [Access Control Matrix](../08-security/access-control-matrix.md) |
| 6.3 | Threat model exists for the MVP surface | Pass | [Threat Model](../08-security/threat-model.md) covers TH-01 – TH-08 across every trust-boundary flow, each with a decision and an `SR-` mitigation; residuals are handed to the Risk Register. TH-05 remains accepted at Medium by the product owner |
| 6.4 | Privacy obligations are identified, not asserted | Pass (identified, deferred) | [Privacy Requirements](../08-security/privacy-requirements.md) lists the questions; DEC-015 defers them until before any real deployment, and R1 carries synthetic data only |

## 7. Delivery readiness

| # | Criterion | Status | Evidence |
|---|---|---|---|
| 7.1 | Roadmap fits the stated capacity | Pass | Twelve-week baseline, solo, vertical slices; the WBS/capacity comparison and the cut line are recorded in DEC-016 |
| 7.2 | Risks are registered with mitigation and owner | Pass | [Risk Register](../06-project-mgmt/risk-register.md) |
| 7.3 | Environments and deployment approach are defined | Pass | [Environment Strategy](../09-release-ops/environment-strategy.md) defines local and demo, their parity and gaps, promotion by one image, secrets handling and access. A single demo environment with no production is accepted by EQ-003, not left undefined |
| 7.4 | Observability plan exists | Pass | [Observability Strategy](../09-release-ops/observability-strategy.md) defines four SLIs with targets, telemetry, logging standard, MON-001 – MON-006 with responses, and the absence of 24/7 on-call |

## 8. Gate decision

| | |
|---|---|
| **Decision** | Go — Foundation (auth, tenant, RBAC) starts now; work after Foundation starts after the dated M3-exit review |
| **Blocking items** | None. 3.3 closed by DEC-014 (state tables and layout inventory are the build reference); 6.4 closed by DEC-015 (deferred until before any real deployment) |
| **Owner** | Product Manager |
| **Review date** | 2026-12-29 (M3 exit) as recorded by DEC-013; held early on 2026-12-13 by DEC-023 |
| **Next review** | Held 2026-12-13: **Go** for post-Foundation work (WI-005 – WI-013, WI-015 – WI-017). Every criterion is Pass, the repeat-review criterion is checked below, and DEC-024 records the two gaps WI-005 exposed. No blocking items |

## Completion Criteria

- [x] Every section has a status and an evidence link.
- [x] Failures have a named owner and a date.
- [x] Decision, blocking items and next review date are recorded.
- [x] Review is repeated at the recorded next review point (held 2026-12-13 by DEC-023; outcome recorded in §8).
