---
id: PEOPLEOS-02-business-model
title: Business Model — PeopleOS
domain: 02-strategy
tier: optional
status: draft
version: 0.1.0
owner: product-manager
contributors: []
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [market-research, opportunity-assessment]
feeds: [prd, roadmap]
applies_to: [enterprise, web]
---

# Business Model — PeopleOS

> Written for this repository. The source session never discussed pricing or revenue. Everything here is a proposal for a product that does not yet have a customer, and it must not be presented as a validated model.

## 1. Reality check first

PeopleOS is a portfolio artifact. There is no paying customer, no pipeline and no design partner. A business model is included because an enterprise product plan without one is incomplete, not because this model is real.

## 2. Model options

| Option | How it charges | Fit | Problem |
|---|---|---|---|
| Per-seat, per-workflow | Monthly per active employee, workflow module only | Matches how HR software is bought | Undercut by suites that bundle workflow for free |
| Per-tenant platform fee | Flat annual fee by tenant size band | Simple, predictable for enterprise procurement | Hard to justify without breadth |
| Implementation-led | Licence plus paid configuration | Mirrors enterprise reality: workflow customisation is a project | Requires a services team |
| Open core | Free single-tenant build, paid managed multi-tenant | Fits a portfolio product and demonstrates the architecture | No revenue path in the artifact's lifetime |

## 3. Recommended for the artifact: open core, no revenue claim

- Single-tenant self-hosted build is free and demonstrable.
- Multi-tenant managed deployment is the hypothetical commercial product.
- No price is published, because a price without a customer is fiction.

## 4. Cost structure if pursued

| Cost | Nature |
|---|---|
| Hosting | Low at demo scale, grows with tenants |
| Integration work per customer | High; identity and HRIS integration is bespoke |
| Compliance and audit | High; enterprise procurement requires evidence the product does not have |
| Support | Moderate; HR software is used by non-technical staff |

## 5. Unit economics that would matter

Annual contract value must exceed implementation cost plus support, per tenant. With implementation-led pricing, the ratio is favourable only above mid-market contract sizes — which is consistent with the enterprise-only segment, and inconsistent with any attempt to serve SMEs.

## 6. Decision

No pricing, no go-to-market, no revenue plan. The model documents the shape a business would take so the engineering scope stays honest about which integrations matter.

## Completion Criteria

- [x] The absence of a customer is stated before any model.
- [x] Options are compared on fit, not on revenue projection.
- [x] Cost drivers are named.
- [x] A decision is recorded, including the decision not to monetise.
