---
id: PEOPLEOS-01-market-research
title: Market Research — Enterprise HR Operations Software
domain: 01-discovery
tier: recommended
status: draft
version: 0.1.0
owner: product-manager
contributors: []
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [product-brief]
feeds: [competitor-analysis, vision-and-value-proposition, business-model]
applies_to: [enterprise, web]
---

# Market Research — Enterprise HR Operations Software

> Written for this repository. The source planning session only stated the target segment; no market sizing or segment research was performed. Numbers below are deliberately absent where unverified.

## 1. Segment definition

| Dimension | Definition |
|---|---|
| Organisation size | 500+ employees |
| Structure | Several departments or business units, hierarchical reporting, formal approval procedures |
| Buyer | HR operations lead, HRIS owner, or COO in organisations without a dedicated HRIS team |
| Trigger events | Headcount crossing a threshold where spreadsheets break; an internal audit finding; a failed HR system migration |

## 2. What the segment actually buys

Enterprise HR software is bought in categories, and the categories compete on breadth: payroll, attendance, recruitment, performance, benefits. A workflow-first product is bought differently — as a process system that sits next to, or replaces part of, an existing suite.

Two consequences follow, and this project depends on them:

1. **The buyer must already feel the coordination pain.** Organisations under a few hundred employees rarely do.
2. **Integration is a purchase condition, not a feature.** An enterprise will not run a second silo; the product must read from and write to existing systems (HRIS master data, identity provider).

## 3. Segments explicitly not served in MVP

| Segment | Why not |
|---|---|
| Startup / small business (10–50) | Approval depth is unnecessary; price sensitivity high; incumbents free or cheap |
| SME (50–500) | Served adequately by existing suites; the coordination pain is not yet acute |
| Regulated payroll-heavy enterprises | Payroll regulation is a domain of its own and out of scope |

## 4. Demand signals to verify

These are questions to answer before treating the market as real, not findings:

- How many organisations in the target segment run HR approvals over email or chat today?
- Is HR workflow procurement usually part of an HRIS purchase, or a separate line item?
- What is the switching cost from an incumbent for the workflow portion only?
- Do internal audit functions drive HR system procurement in this segment?

## 5. Market constraints worth recording

- Enterprise sales cycles are long; a portfolio artifact cannot demonstrate them.
- Data protection obligations differ per jurisdiction and must be verified, not assumed.
- Local labour regulation affects leave and employment-status semantics. The product models mechanisms; it does not encode a jurisdiction's rules.

## 6. Honest conclusion

There is no evidence in this repository that the market is large, reachable or underserved — only a reasoned hypothesis that workflow depth is a differentiator incumbents under-serve. Treating that as validated would be a planning error.

## Completion Criteria

- [x] Segment is defined by observable characteristics.
- [x] Excluded segments are stated with a reason.
- [x] Unverified claims are phrased as questions.
- [ ] At least one demand signal is answered with a source before the readiness gate closes.
