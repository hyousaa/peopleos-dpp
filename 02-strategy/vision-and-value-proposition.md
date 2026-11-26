---
id: PEOPLEOS-02-vision-and-value-proposition
title: Vision and Value Proposition — PeopleOS
domain: 02-strategy
tier: recommended
status: approved
version: 1.0.0
owner: product-manager
contributors: []
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [product-brief, market-research, competitor-analysis]
feeds: [goals-and-metrics, prd, information-architecture]
applies_to: [enterprise, web]
---

# Vision and Value Proposition — PeopleOS

## 1. Vision

> HR administration in a large organisation should be executed, not negotiated — every request follows a configured path, every decision is attributable, and every change is reconstructable.

## 2. Positioning statement

For HR operations teams in organisations with 500+ employees, PeopleOS is an HR operations platform that executes employee lifecycle workflows with configurable, versioned approval and an immutable audit trail. Unlike general HR suites, it does not compete on module count; it competes on the integrity of a single approval from request to evidence.

## 3. Value by role

| Role | Value | Proof in the product |
|---|---|---|
| HR Administrator | Records are correct and changes happen through a controlled path | Employee record with change requests and history |
| Department Manager | Decisions take under a minute, with context | Pending approvals with request detail and prior decisions |
| Employee | No emailing HR for status | Own requests and balances, live status |
| System Administrator | Access is configurable without engineering | Roles, permissions, scopes |
| Internal Auditor | The trail is complete and uneditable | Immutable audit events, filtered by tenant and scope |

## 4. Three propositions, ranked

1. **Ordered, versioned approval.** Approvals run in sequence, resolve approvers from the organisation tree, and never change underneath a running request.
2. **Attributable history.** Every sensitive change records actor, time, before and after. Nothing in the trail is editable through the application.
3. **Tenant isolation you can test.** Isolation is enforced in one place and proven by an automated suite, not asserted in a document.

A proposition that is not in this list does not justify scope in MVP.

## 5. What PeopleOS refuses to be

| Refusal | Reason |
|---|---|
| A full HRIS | Module breadth is a losing competition and dilutes the differentiator |
| A payroll system | Regulatory domain with its own complexity and liability |
| A workflow engine sold as a framework | Generic engines exist; the value is the HR domain built on one |
| An enterprise-certified product | No certification, audit or compliance claim is made |

## 6. Message discipline

Any public description of this product must state that it is a portfolio artifact with engineering targets, not a production system with customers. Presenting engineering goals as achieved performance would be a misrepresentation.

## Completion Criteria

- [x] Vision is a claim about the customer's world, not about the product.
- [x] Positioning names segment, category, differentiator and proof.
- [x] Refusals are explicit and defensible.
- [x] Public messaging limitation is stated.
