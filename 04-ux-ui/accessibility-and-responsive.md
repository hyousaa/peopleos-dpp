---
id: PEOPLEOS-04-accessibility-and-responsive
title: Accessibility and Responsive Behaviour — PeopleOS
domain: 04-ux-ui
tier: recommended
status: draft
version: 0.1.0
owner: ux-designer
contributors: [frontend-engineer, qa-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [design-system, information-architecture]
feeds: [test-plan, security-test-plan, release-plan]
applies_to: [enterprise, web]
---

# Accessibility and Responsive Behaviour — PeopleOS

> Written for this repository. No accessibility audit was performed. The target is WCAG 2.2 level AA *intent* for the five critical journeys; no conformance claim is made until an audit exists.

## 1. Scope of the commitment

| Journey | Why it is critical |
|---|---|
| Log in | Entry point for every role |
| View and approve a pending request | The product's core decision |
| Submit a leave request | Primary employee self-service |
| View own profile and balance | Read access to personal data |
| Read an audit event detail | Auditor's only workflow |

Everything else must not *break* accessibility, but these five are reviewed deliberately.

## 2. Requirements

| # | Requirement | Verification |
|---|---|---|
| A1 | Every interactive element is reachable and operable by keyboard in a logical order | Keyboard-only pass on the five journeys |
| A2 | Focus is always visible; `:focus-visible` uses a 2 px outline with 3:1 contrast against adjacent colour | Visual inspection, token check |
| A3 | Focus moves to the heading of a newly opened page or dialog and returns on close | Manual test with screen reader |
| A4 | Form errors are programmatically associated with their field and announced | Screen reader pass |
| A5 | Status is never conveyed by colour alone; every status pill carries text | Design review, automated contrast check |
| A6 | Text meets 4.5:1, large text and UI borders meet 3:1 | Contrast tool on tokens |
| A7 | Page has one `h1`, landmarks (`nav`, `main`), and a skip link | DOM review |
| A8 | Tables use real table semantics with header scope | DOM review |
| A9 | No time-limited action silently expires a session mid-form without warning | Manual test |
| A10 | Zoom to 200% does not lose content or function | Browser zoom pass |

## 3. Responsive behaviour

| Breakpoint | Behaviour |
|---|---|
| ≥ 1280 px | Two-column detail layout, rail expanded |
| 1024–1279 px | Single-column detail, rail expanded |
| 768–1023 px | Rail collapses to icons, tables drop low-priority columns |
| 360–767 px | Cards replace tables in Directory and Pending Approvals; decision actions become a sticky footer bar |

Tables that drop columns must keep: identifier, status, and the action. Anything dropped behind a row expansion, never removed.

## 4. Known limitations

- Approval queues above 50 rows are paginated rather than virtualised; on a small screen this is usable but not fast.
- The diff view is a two-column comparison; under 480 px it becomes stacked rather than side-by-side, which makes large changes harder to scan.
- No screen reader certification exists for the audit export.

## 5. What is explicitly not claimed

The product does not claim WCAG conformance, Section 508 compliance, or a VPAT. Those require an independent audit. Claiming them on the basis of a checklist would be a misrepresentation, and is prohibited by product messaging rules in [Vision and Value Proposition](../02-strategy/vision-and-value-proposition.md) §6.

## Completion Criteria

- [x] Critical journeys are named.
- [x] Requirements are verifiable by a specific test.
- [x] Responsive behaviour is defined per breakpoint with the columns never dropped.
- [x] The absence of a conformance claim is explicit.
- [ ] Keyboard and screen-reader passes are run on the five journeys in M7.
