---
id: PEOPLEOS-00-decision-log
title: Decision Log — PeopleOS
domain: 00-foundation
tier: mandatory
status: approved
version: 1.1.0
owner: product-manager
contributors: [architect, engineering-lead]
created: 2026-11-26
last_updated: 2026-12-02
depends_on: [glossary]
feeds: [adr, prd, mvp-and-prioritization, planning-readiness-review]
applies_to: [enterprise, web]
---

# Decision Log — PeopleOS

Short, dated decisions with their reason. Architecture-level decisions live in [ADRs](../05-architecture/adr.md); this log records product and process choices.

## Provenance

The planning set was reconstructed from two sources:

1. **A ChatGPT planning session** about building an HRIS product in the style of Mekari Talenta. The session failed to render but its payload was recovered in full, including product discovery, PRD, business rules, user stories, architecture and roadmap. Those parts are reproduced here with structure, IDs and traceability added.
2. **Documents that session never produced** — foundation, security, analytics, enterprise package, ADRs, UAT. These are written for this repository and marked `status: draft`. They are proposals, not recovered content.

Every document originating in source 2 carries this note in its body. Nothing from source 1 was invented on top of: where the source was silent, the document says so.

## Decisions

| ID | Date | Decision | Reason | Revisit when |
|---|---|---|---|---|
| DEC-001 | 2026-11-26 | Product targets enterprise organisations with 500+ employees, not SME | Approval depth, tenant isolation and auditability only pay off at that scale; a broad SME HRIS competes on module count | A design partner below 200 employees requests the product |
| DEC-002 | 2026-11-26 | Scope is HR operations and workflow, explicitly not a general-purpose HRIS | Competing feature-by-feature with Talenta is unwinnable for a portfolio product; workflow depth is the differentiator | Never — this is the positioning |
| DEC-003 | 2026-11-26 | Three workflows in MVP: onboarding, employee data change, leave request | Each represents a distinct pattern: entity creation, sensitive-field change, validated request needing approval | Post-MVP expansion |
| DEC-004 | 2026-11-26 | Modular monolith on Go + Gin + PostgreSQL, not microservices | One developer must be able to run, test and deploy the whole system; domain boundaries stay in code, not in network hops | Team grows beyond five, or one module needs independent scaling |
| DEC-005 | 2026-11-26 | Workflow engine is a first-class domain, not a feature of employee management | Approval orchestration is the product's value and its main source of complexity; burying it in employee CRUD hides that | Never |
| DEC-006 | 2026-11-26 | Workflow definitions are versioned; running instances keep their original version | Without versioning, activating a new configuration silently rewrites in-flight approvals and destroys audit integrity | Never |
| DEC-007 | 2026-11-26 | Payroll, attendance, recruitment and performance are out of MVP scope | Each is a regulated or data-heavy domain of its own; including them would make the product undeliverable in ten weeks | Phase 2 |
| DEC-008 | 2026-11-26 | Leave balance is derived from append-only transactions, not a mutable counter column | Double-approval and concurrent approval produce wrong balances when a counter is updated in place | Never |
| DEC-009 | 2026-11-26 | Success metrics are engineering goals for a portfolio artifact, not production claims | The product has no live enterprise customers; presenting targets as achieved results would be dishonest | Real usage data exists |
| DEC-010 | 2026-11-26 | SSO/SAML, SCIM and formal compliance certification are future enterprise requirements | Claiming enterprise readiness without them would misrepresent the product; audit logging alone is not compliance | Enterprise pilot signed |
| DEC-011 | 2026-12-02 | The Data Model specifies columns for all 24 tables, using the verified schema baseline | Leaving 20 tables to implementation-time invention made WI-002 choices untraceable; the migrated schema has passed 27 schema rules | A migration changes a column, which requires a new migration and a Data Model amendment |
| DEC-012 | 2026-12-02 | Administrative capabilities get first-class endpoints (API-021 to API-037) | Must criteria for roles, permissions, tenant users, organisation and notifications had no contract; dev would have invented them mid-milestone | An endpoint is removed inside v1, which the API versioning rule already forbids |

## Open questions

| Question | Owner | Needed by |
|---|---|---|
| Which Indonesian labour regulation obligations apply to leave balances in a demo product? | Product | Before leave module implementation |
| Is a second tenant seeded in the demo environment, or is isolation proven only by automated tests? | Engineering lead | Before release plan |
| Does the product need approval delegation when an approver is absent, in MVP? | Product | Before workflow engine implementation |

## Completion Criteria

- [x] Every decision has a date, a reason and a reversal trigger.
- [x] Recovered versus new content is distinguished.
- [x] Open questions have an owner and a date.
- [ ] Each open question is closed or explicitly deferred before the readiness gate.
