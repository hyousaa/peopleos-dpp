---
id: PEOPLEOS-01-competitor-analysis
title: Competitor Analysis — HR Platforms
domain: 01-discovery
tier: recommended
status: draft
version: 0.1.0
owner: product-manager
contributors: [business-analyst]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [product-brief, market-research]
feeds: [vision-and-value-proposition, mvp-and-prioritization, prd]
applies_to: [enterprise, web]
---

# Competitor Analysis — HR Platforms

> The source session compared against one reference product (Mekari Talenta) qualitatively. No feature audit, pricing check or trial was performed. Every cell below marked `?` is unverified and must be checked before it is used as a decision input.

## 1. Comparison basis

Compare on the axis the product competes on: **the lifecycle and governance of one approval**, not the number of modules.

Criteria:

1. Configurable multi-level approval — can a tenant define steps, approver rules and conditions without vendor involvement?
2. Versioning — does changing a workflow affect requests already in flight?
3. Audit — is the approval decision trail immutable and exportable?
4. Organizational scope — can approval authority be restricted by department and role?
5. Self-service — can an employee act without emailing HR?

## 2. Reference competitors

| Product | Category | Strength relevant here | Gap relevant here |
|---|---|---|---|
| Mekari Talenta | Indonesian HRIS suite | Broad coverage: employee data, attendance, leave, payroll, ESS in one place | Workflow is configured toward HR administration, not toward arbitrary approval orchestration; deep customisation is vendor-assisted |
| Global enterprise HCM suites | Broad HCM | Deep org modelling, strong reporting, enterprise procurement confidence | Heavy implementation, high cost, over-specified for a workflow-first requirement; configuration is a project |
| HR case/process tools built on generic workflow engines | Process platform | Truly configurable approval and audit | Not HR-aware: no employee records, no leave semantics, no org tree; requires building the domain |

## 3. Feature comparison (to verify)

| Capability | PeopleOS (target) | Talenta | Global HCM | Generic process tool |
|---|---|---|---|---|
| Configurable approval steps | Yes, versioned | ? | Yes, consultant-configured | Yes |
| Approval versioning for in-flight requests | Yes | ? | ? | ? |
| Immutable audit of decisions | Yes | ? | Yes | Yes |
| Department-scoped approver resolution | Yes | ? | Yes | No |
| Leave balance from append-only transactions | Yes | ? | ? | No |
| Deployment effort | Docker Compose | Managed SaaS | Months | Months |

## 4. Where the differentiation claim is weak

The "workflow depth" claim collapses if an incumbent already supports configurable versioned approval. That must be checked directly, with a trial tenant, before the positioning is used externally. It is listed as an open question in the [Decision Log](../00-foundation/decision-log.md).

## 5. Implication for scope

Because competitors win on breadth and implementation confidence, PeopleOS must not:

- add modules to look complete (payroll, attendance, recruitment);
- claim compliance certifications;
- present itself as a replacement for an enterprise HCM suite.

It must demonstrate one workflow executed with integrity, and be explicit that it is a portfolio artifact.

## Completion Criteria

- [x] Comparison criteria follow from the positioning, not from a generic checklist.
- [x] Unverified cells are marked, not guessed.
- [x] The weakness in the differentiation claim is stated.
- [ ] Each `?` cell is verified with a dated source or removed.
