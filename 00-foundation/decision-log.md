---
id: PEOPLEOS-00-decision-log
title: Decision Log — PeopleOS
domain: 00-foundation
tier: mandatory
status: approved
version: 1.9.0
owner: product-manager
contributors: [architect, engineering-lead]
created: 2026-11-26
last_updated: 2026-12-13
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
| DEC-013 | 2026-12-07 | The readiness gate is reviewed once, at M3 exit (target 2026-12-29), and every work item after Foundation waits for that review | An open-ended "after M3" gate gave twelve work items no completion criterion; a dated review at the point where auth, tenant and RBAC are proven fixes the entry point | M3 exit criteria change, or the review slips past the target date |
| DEC-014 | 2026-12-07 | The three approval-critical screens are built from the UI Design state tables and the Wireframe Specification layout inventory; no separate high-fidelity wireframes are produced for R1 | The state tables and layout inventory already name every required region and the three states per screen, so a separate wireframe artefact adds no information a build can use; a build-time UX review replaces it | A build-time review finds a screen cannot be rebuilt from the state tables |
| DEC-015 | 2026-12-07 | Privacy obligations for employee data are deferred until before any real deployment; R1 processes synthetic data only | The demo holds no real personal data, so the open legal questions cannot be answered by the team and do not block a demo build; asserting compliance without review would be dishonest | Any real or customer data enters an environment |
| DEC-016 | 2026-12-13 | R1 is delivered on a 12-week, 240-hour baseline with the WBS cut line applied; M1 and M2 count as delivered because their outputs exist as DPP documents | 320 h is 16 weeks at 20 h/week. M1–M2 (60 h) are already produced, leaving ~260 h; the 42 h cut line brings that to ~218 h, about 11 weeks, so 12 weeks carries one week of buffer. A 10-week target would need ~40 h of further cuts that have not been identified | A milestone exceeds its window by more than 50%, which triggers the cut line again rather than a further extension |
| DEC-017 | 2026-12-13 | The demo environment seeds two tenants; isolation is demonstrated manually at M8 in addition to the automated suite | The backend seed already creates two tenants, so the evidence costs nothing and closes the question of whether isolation is only ever proven in tests | The demo host cannot hold two tenants, or M8 drops the manual walkthrough |
| DEC-018 | 2026-12-13 | R1 has no approval delegation. When an approver is absent the request stays pending; an administrator reassigns the role or named-user step through the existing role endpoints | Delegation is a second state machine with its own race conditions. WI-007 is blocked on this answer, and "no delegation" unblocks it without adding scope | A demo journey requires an absent approver to be covered automatically |
| DEC-019 | 2026-12-13 | Notifications are written in-process to a database outbox in the same transaction as the business change; no queue or broker is used in R1 | A queue adds operational surface for one demo host and breaks the single-transaction guarantee that the approval claim depends on. This is consistent with ADR-0002, where Redis is optional and never the source of truth | Notification delivery must survive a process crash before the outbox is drained, or a second consumer appears |
| DEC-020 | 2026-12-13 | Audit export carries a SHA-256 checksum and the audit hash chain instead of a signed manifest | Signing requires key management that a demo does not have. A checksum plus the append-only chain gives verifiable integrity without pretending to be a legal evidence package | An auditor requires a signature, or audit export becomes a customer-facing artefact |
| DEC-021 | 2026-12-13 | The demo environment runs one database. Backup and restore are rehearsed against a temporary restore of that database, not a permanently separate second instance | EQ-003 already accepts a single demo host. A standing second database doubles the configuration for a demonstration release | The demo needs to keep serving while a restore is rehearsed |
| DEC-022 | 2026-12-13 | Login accepts an optional `tenant` slug. When an email matches users in more than one tenant and no slug is supplied, the request is rejected rather than resolved by guessing | `users` is unique on `(tenant_id, lower(email))`, so the same email can exist in two tenants. Guessing the tenant would cross an isolation boundary, which ADR-0003 forbids. The parameter is additive, so the v1 contract does not change | A tenant-resolution mechanism, such as verified email domains, replaces the parameter |
| DEC-023 | 2026-12-13 | The M3-exit gate review was held on 2026-12-13, ahead of the 2026-12-29 target recorded by DEC-013, and returned Go for post-Foundation work | Every M3 exit criterion was already proven by the merged Foundation build and the `check` run on `main`; waiting sixteen more days would produce no new evidence and would idle the next twelve work items | A new Foundation defect is found, or an M3 exit criterion stops holding |
| DEC-024 | 2026-12-13 | A department stores `manager_employee_id`, nullable, and the permission catalogue gains `organisation:read` | AC-007.1 requires a department manager that approval resolution can use, but neither the data model nor the schema had a column for it; AC-008.1/008.2 require a tree endpoint guarded by `organisation:read`, which the catalogue lacked. The reference to BR-016 for manager assignment in the milestone plan is corrected: BR-016 governs approver decisions, not the assignment | Employee data moves out of the employee module, or organisation scoping changes |
| DEC-025 | 2026-12-13 | WI-006 delivers employee records, the directory, self-service and history; employee change requests (AC-012, API-007) move to a new WI-018 that depends on the workflow engine (WI-008). Employee reads enforce the role scope (tenant, department, own) and a history endpoint API-038 is added | `workflow_instances` requires a definition and version, so AC-012.1 cannot be satisfied before the engine exists; building a parallel request path would be the bespoke approval the plan forbids. AC-010.2 and AC-011.2 require scoped reads, which the permission check alone does not provide | The workflow engine lands earlier than WI-008, or history is folded into the employee detail response |
| DEC-026 | 2026-12-13 | `POST /workflow-definitions` creates a definition or its next version; `GET /workflow-definitions` (API-039) reads definitions with their versions and steps; approver rules are `manager`, `role:<name>` or `user:<uuid>`; activation marks exactly one version active and never mutates an existing version | AC-019 needs a readable configuration surface for the UI and for tests, and ADR-0004 names three rule kinds while the data model named only two. Making named users explicit closes the inconsistency; validating rules at save time is what AC-019.2 requires | A fourth rule kind is needed, or the UI needs a different shape |
| DEC-027 | 2026-12-13 | Submission creates the instance in `Submitted`, activates the first approval task in the same transaction and moves the instance to `InReview`; both transitions are written to the audit trail. A role rule resolves to the active employee of a holder with the lowest employee number. Self-approval is refused. Payload validation is structural until version field contracts exist. API-040 reads a request with its transition history | AC-014.1 requires the `Submitted` state, while AC-016.1 requires `InReview` before a decision; recording both transitions keeps both true. The schema has no field-contract column and no approver-allow flag, so inventing either would misrepresent the data model. A deterministic role resolution avoids a second approver per step, which the unique `(instance_id, step_order)` forbids. AC-018 needs a readable history endpoint that the API list omitted | A version field contract is added, or a step must fan out to several approvers |
| DEC-028 | 2026-12-13 | Leave duration counts Monday–Friday only; no tenant holiday calendar exists, so holidays are out of R1. A balance row is created lazily on the first leave request of the year with one `grant` transaction equal to the type's annual days; `GET /leaves/balances` reports stored rows plus zero rows for other active types without writing | The schema has no holiday calendar and inventing one is scope the MVP cut line does not carry. Lazy grant keeps the ledger append-only and lets a demo employee request leave without an administration step; zero rows answer AC-020.2 without mutating on a read | A holiday calendar enters scope, or leave administration must pre-grant balances |
| DEC-029 | 2026-12-13 | `POST /leaves` uses the active version of a definition named `Leave`, case-insensitive; when none is active the request is rejected with `422 WORKFLOW_NOT_CONFIGURED` | API-014 has no definition id, and a bespoke leave approval path would duplicate the engine. A named definition keeps the contract small and fails loudly when unconfigured | Request types need independently named definitions per tenant |
| DEC-030 | 2026-12-13 | The request service calls an `ApprovalEffect` port only on final approval, inside the same transaction; leave debits there and employee change requests apply the field there. Allowed change fields are `full_name`, `work_email`, `department_id`, `position_id`, `manager_id`; `status` and salary are refused, and self-approval is refused | Side effects applied outside the approval transaction could commit a decision without its consequence. Refusing status and salary honours BR-011 without inventing a salary column | A second effect is needed outside approval, or salary enters scope |

## Open questions

| Question | Owner | Needed by | Resolution |
|---|---|---|---|
| Which Indonesian labour regulation obligations apply to leave balances in a demo product? | Product | Before any real deployment | Deferred by DEC-015; R1 carries synthetic data only and nothing in R1 depends on the answer |
| Is a second tenant seeded in the demo environment, or is isolation proven only by automated tests? | Engineering lead | Before the release plan (M8) | Closed by DEC-017: two tenants are seeded and isolation is also walked through manually at M8 |
| Does the product need approval delegation when an approver is absent, in MVP? | Product | Before the workflow engine work item (SDF WI-007) starts | Closed by DEC-018: no delegation in R1; the request stays pending and an administrator reassigns the step |

## Completion Criteria

- [x] Every decision has a date, a reason and a reversal trigger.
- [x] Recovered versus new content is distinguished.
- [x] Open questions have an owner and a date.
- [x] Each open question is closed or explicitly deferred before the readiness gate. The labour-law question is deferred by DEC-015; the other two carry a dated gate (M8 and WI-007) and block no Foundation work.
