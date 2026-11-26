---
id: PEOPLEOS-01-opportunity-assessment
title: Opportunity Assessment — PeopleOS
domain: 01-discovery
tier: optional
status: draft
version: 0.1.0
owner: product-manager
contributors: [architect]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [product-brief, market-research, competitor-analysis, assumption-map]
feeds: [business-model, mvp-and-prioritization, project-charter]
applies_to: [enterprise, web]
---

# Opportunity Assessment — PeopleOS

> Written for this repository. Scores are judgement, not measurement.

## 1. Opportunity statement

Enterprises coordinate HR administration through email, chat and spreadsheets long after they have bought an HRIS. A product that executes and evidences the approval itself — versioned, org-aware, immutable — addresses a coordination gap that suite vendors treat as configuration.

## 2. Scorecard

| Dimension | Score (1–5) | Reasoning |
|---|---|---|
| Problem severity | 3 | Real friction, but rarely existential for the customer |
| Frequency | 4 | Daily for HR administrators, weekly for managers |
| Willingness to pay | 2 | Workflow is usually bundled, not bought separately |
| Reachability | 2 | Enterprise buyers are hard to reach without a sales motion |
| Competitive whitespace | 3 | Plausible, unverified |
| Buildability at stated capacity | 4 | One service, one database, ten weeks |
| Evidence available for a portfolio | 5 | Every layer is demonstrable: rules, isolation, approvals, tests |

**Weighted read:** weak as a business, strong as an engineering artefact. That is consistent with the product's stated purpose — a portfolio project that behaves like a real enterprise product.

## 3. Why build it anyway

| Reason | What it must demonstrate |
|---|---|
| Business analysis | Business rules derived from process, not from screens |
| Backend engineering | Domain modules, transactional integrity, tenant isolation |
| QA | Business-rule test coverage, not more CRUD tests |
| Architecture | Documented boundaries, versioned workflow, explicit trade-offs |
| Full-stack | One vertical slice complete through UI, API, database and tests |

## 4. What would make this a real business

If it were pursued commercially: a design partner in the target segment, an integration path into an incumbent HRIS, and a jurisdiction-specific compliance story. None of the three exists, and this repository does not pretend otherwise.

## 5. Decision

Proceed as a portfolio artifact with a strict MVP. Do not invest in sales, pricing or compliance until a design partner exists.

## Completion Criteria

- [x] Scores come with reasoning.
- [x] The business-versus-artefact distinction is explicit.
- [x] Conditions for commercial pursuit are stated.
- [x] The decision follows from the scores rather than contradicting them.
