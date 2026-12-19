---
id: PEOPLEOS-04-ui-design
title: UI Design and Interactive Prototype — PeopleOS
domain: 04-ux-ui
tier: recommended
status: draft
version: 1.1.0
owner: ux-designer
contributors: [product-manager, frontend-engineer, qa-lead]
created: 2026-11-29
last_updated: 2026-12-19
depends_on: [prd, persona, information-architecture, user-flow, design-system, accessibility-and-responsive]
feeds: [wireframe-spec, prototype-review, test-scenarios, event-tracking-plan]
applies_to: [enterprise, web]
---

# UI Design and Interactive Prototype — PeopleOS

> Written for this repository. Added when the source framework introduced `ui-design` as a core document (2026-11). The layout inventory lives in [Wireframe Specification](wireframe-spec.md) and the tokens in [Design System](design-system.md); this document records the screen-level decisions and state coverage those two do not. The clickable reference is [`ui-prototype.html`](ui-prototype.html); its scope and limits are recorded in [Prototype Review](prototype-review.md) and §4.

## 1. Direction and inputs

| Item | Source | Decision for this product |
|---|---|---|
| Product and audience | [Product Brief](../01-discovery/product-brief.md), [Personas](../01-discovery/persona.md) | Dense B2B admin UI for five roles; optimised for decisions, not browsing |
| Visual direction | [Design System](design-system.md) §1 | Dense, calm, unambiguous; state must never be ambiguous |
| Flows in scope | [User Flows](user-flow.md) | UF-01 – UF-06 |
| Tokens and components | [Design System](design-system.md) §2–§5 | Semantic tokens only; one accent for the primary action |
| Accessibility target | [Accessibility and Responsive](accessibility-and-responsive.md) | WCAG 2.2 AA intent for the five critical journeys (NFR-011) |

**Direction status:** ☑ Direction exists (via design-system) ☐ Draft without direction.

## 2. Screen inventory

Screen IDs match [Wireframe Specification](wireframe-spec.md) §2. No prototype routes exist; the `Route` column records the intended path used when the frontend is built.

| Route | Wireframe screen | Screen name | Flow | Requirement | States covered | Status |
|---|---|---|---|---|---|---|
| `/dashboard` | 1 | Dashboard | UF-02, UF-03 | FR-008 | default, empty, error | draft |
| `/employees` | 2 | Employee Directory | UF-01, UF-02 | FR-003, FR-004 | default, loading, empty, error | draft |
| `/employees/:id` | 3 | Employee Profile | UF-01, UF-02 | FR-004 | default, history, error | draft |
| `/onboarding` | 4 | Onboarding Wizard | UF-01 | FR-004 | default, resume, review, error | draft |
| `/requests/:id` | 5 | Request Detail | UF-02, UF-03 | FR-005 | default, conflict, terminal | draft |
| `/approvals` | 6 | Pending Approvals | UF-03 | FR-005 | default, empty, loading | draft |
| `/workflows` | 7 | Workflow Configuration | UF-04 | FR-005 | default, validation-error, version-history | draft |
| `/leave` | 8 | Leave Balance | UF-03 | FR-005 | default, empty | draft |
| `/audit` | 9 | Audit Log | UF-05 | FR-007 | default, empty, error | draft |
| `/admin/roles` | 10 | Roles & Permissions | UF-06 | FR-002 | default, matrix-editing, error | draft |

## 3. Screen design — approval-critical screens

These three screens carry the product's claim (approval integrity). Detail follows the [Design System](design-system.md) components; only the decisions that differ per screen are recorded.

### Request Detail (S-05, route `/requests/:id`)

| Item | Detail |
|---|---|
| Decision the user makes here | Approve or reject the request (if they are the active approver) |
| Wireframe and flow | S-05, UF-02 / UF-03 |
| Layout regions | Header with status pill and requester; body with request fields; right sidebar with decision controls and timeline |
| Components and tokens | Status pill, decision timeline, diff view, approve/reject buttons, toast (conflict) |
| Content and copy | Decision sidebar states the active step and approver by name, never "someone" |
| Interaction and feedback | Approve opens a confirm dialog; reject requires a reason (BR-019) |
| Responsive behaviour | Two columns ≥1280 px; sidebar stacks below body under 1280 px |
| Keyboard and screen-reader path | Tab order: fields → timeline → reason → reject → approve; announce status changes |

| State | What the user sees | Cause | Next action |
|---|---|---|---|
| Default | Request fields, current step, decision controls if applicable | Normal use | Decide or read |
| Conflict | "Already decided by <name>" toast; controls disabled | Another approver decided (TS-010) | Reload to see the outcome |
| Terminal | Status `Approved`/`Rejected`/`Cancelled`; controls hidden | Request finished (BR-020) | None; correction is a new request |

### Pending Approvals (S-06, route `/approvals`)

| Item | Detail |
|---|---|
| Decision the user makes here | Which request to open next |
| Wireframe and flow | S-06, UF-03 |
| Layout regions | Filter bar (type, age); queue table with age column; per-row open |
| Components and tokens | Table (sorted, empty, loading, error), status pill, toast |
| Content and copy | Age shown in working days; empty state names the reason |
| Interaction and feedback | Row click opens Request Detail; queue refreshes on focus |
| Responsive behaviour | Table scrolls horizontally under 720 px; age column stays pinned |
| Keyboard and screen-reader path | Full row focusable; Enter opens; sort announced |

| State | What the user sees | Cause | Next action |
|---|---|---|---|
| Default | Queue rows sorted by age | Tasks assigned to the caller | Open a request |
| Empty | "No approvals waiting" with one sentence | Nothing pending (AC-030.2) | Return to dashboard |
| Loading | Skeleton rows | Fetch in progress | Wait |

### Workflow Configuration (S-07, route `/workflows`)

| Item | Detail |
|---|---|
| Decision the user makes here | Define ordered steps and approver rules, then activate a version |
| Wireframe and flow | S-07, UF-04 |
| Layout regions | Step list with drag order; approver-rule editor per step; version-history panel |
| Components and tokens | Step editor row, dialog (activation confirmation), toast |
| Content and copy | Names the rule kinds exactly: department manager, role holders, named user |
| Interaction and feedback | Saving a step with an unresolvable approver is rejected inline (AC-019.2) |
| Responsive behaviour | Single column under 1024 px; rule editor becomes a drawer |
| Keyboard and screen-reader path | Reorder via move-up/down buttons, not drag only; each rule field labelled |

| State | What the user sees | Cause | Next action |
|---|---|---|---|
| Default | Current draft version with steps | Editing a definition | Add/edit steps |
| Validation error | Inline error on the failing step | Approver rule resolves to nobody (AC-019.2) | Fix the rule |
| Version history | List of versions with active marker | Viewing history | Activate a new version |

## 4. Prototype artefact

[`ui-prototype.html`](ui-prototype.html) is a clickable reference of the shipped screens, adapted from the framework starter rather than copied empty. It covers the ten screens in §2 and the approval-critical states in §3: default, conflict, terminal, empty, loading and error. It is a decision and review tool, not production code and not evidence of user testing.

| | |
|---|---|
| File | [`ui-prototype.html`](ui-prototype.html) — one file, inline CSS and vanilla JavaScript |
| Format | No build step, no external assets, no network requests |
| Status | Reference prototype built from the shipped UI; not user-tested (see [Prototype Review](prototype-review.md)) |
| Open it | Open the file in a browser. No server is required. |

Choices and reasons:

| Choice | Reason |
|---|---|
| Same semantic tokens as the Design System | Review sees the real density and contrast, not an unrelated mock |
| Screen switcher labelled with S-01 – S-11 | Review notes can point at the same IDs used in the wireframe and test scenarios |
| State switches on the approval-critical screens | Conflict, terminal and error are the states that carry the integrity claim |
| Motion limited to hover and focus | Review focuses on decisions, not animation |
| Dark theme toggle | Confirms the tokens work in both themes; it is not a product requirement |

Before review:

- [x] Replace the starter placeholders with PeopleOS screen labels and content.
- [x] Keep screen IDs aligned with §2 and the wireframe specification.
- [x] Use the Design System tokens rather than starter values.
- [x] Give every control a real action inside the prototype.
- [x] Check keyboard use, narrow width and 200% zoom (recorded in [Prototype Review](prototype-review.md)).

## 5. Handoff to prototype review

When a prototype or the built screens reach review, use [Prototype Review](prototype-review.md). Record each finding against a screen ID from §2 and move Critical or Major findings back into this document and [Wireframe Specification](wireframe-spec.md).

## Completion Criteria

- [x] Direction is stated (via design-system), not left as "draft without direction".
- [x] Every critical screen has a design block and a state table.
- [x] Screen IDs match the wireframe spec and flows.
- [x] The prototype artefact exists, opens without a server, and its limits are stated.
- [x] Every control has a real action, and each state names its cause and next action.
- [x] Keyboard path and responsive behaviour are recorded per critical screen.
