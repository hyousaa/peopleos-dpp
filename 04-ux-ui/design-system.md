---
id: PEOPLEOS-04-design-system
title: Design System — PeopleOS
domain: 04-ux-ui
tier: optional
status: draft
version: 0.1.0
owner: ux-designer
contributors: [frontend-engineer]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [information-architecture, wireframe-spec]
feeds: [accessibility-and-responsive, test-plan]
applies_to: [enterprise, web]
---

# Design System — PeopleOS

> Written for this repository. The source session defined no visual language. Tokens below are a working baseline sized for an enterprise operations tool, not a brand exercise.

## 1. Design intent

Dense, calm, unambiguous. The product is used to decide things about other people's employment, so the interface must never make a status or a consequence ambiguous. No decoration that competes with state.

## 2. Colour tokens

Semantic naming only; no component references a raw hex value.

| Token | Use | Note |
|---|---|---|
| `surface`, `surface-raised`, `surface-sunken` | Page, card, table stripe | Three levels are enough |
| `border`, `border-strong` | Dividers, input outlines | Inputs need `border-strong` for the 3:1 contrast floor |
| `text`, `text-muted`, `text-inverse` | Body, secondary, on dark | Muted still meets 4.5:1 on `surface` |
| `accent` | Primary action only | One accent; a second accent signals a second primary action, which is a design error |
| `success`, `warning`, `danger`, `info` | Status and feedback | Paired with an icon and a word, never colour alone |
| `status-draft`, `status-review`, `status-approved`, `status-rejected`, `status-cancelled` | Request status pills | Distinct hue plus distinct label text |

## 3. Type scale

| Token | Size / line height | Use |
|---|---|---|
| `text-xs` | 12 / 16 | Table meta, timestamps |
| `text-sm` | 14 / 20 | Body default, table cells |
| `text-md` | 16 / 24 | Form labels, detail body |
| `text-lg` | 20 / 28 | Section headings |
| `text-xl` | 24 / 32 | Page titles |
| `text-2xl` | 30 / 36 | Dashboard counts only |

Body text is 14 px because the product is table-heavy; anything smaller fails at 100% zoom on a 1366 px laptop.

## 4. Spacing and density

4 px base scale: 4, 8, 12, 16, 24, 32, 48. Table rows 48 px, form control height 36 px, form field gap 16 px, section gap 32 px. Density is fixed — no compact/comfortable toggle in MVP, because two densities means two untested layouts.

## 5. Core components

| Component | States required |
|---|---|
| Button | default, hover, focus-visible, active, disabled, loading |
| Input / Select / Date range | default, focus, filled, invalid, disabled, read-only |
| Status pill | six request statuses, four account statuses |
| Table | default, sorted, empty, loading, error, page boundary |
| Decision timeline | ordered, in-progress step, terminal |
| Diff view | added, removed, unchanged |
| Toast | success, error, conflict (names the other actor) |
| Dialog | confirmation, destructive confirmation |
| Empty state | icon, one sentence, one action |

## 6. Content rules

| Rule | Example |
|---|---|
| Button labels are verbs | "Approve request", not "OK" |
| Errors state cause and next step | "Balance is 2 days; you requested 3. Choose fewer days or another leave type." |
| Status is never abbreviated | "In review", not "IR" |
| Conflict names the actor | "Already approved by D. Santoso at 14:02" |
| No exclamation marks, no "Oops" | Enterprise record-keeping tone |

## 7. Implementation note

Tokens ship as CSS custom properties; components live in one folder with no per-screen overrides. A screen that needs a new component proposes it here first — otherwise the design system decays into screenshots.

## Completion Criteria

- [x] Tokens are semantic, not literal.
- [x] Colour is never the only carrier of meaning.
- [x] Every core component lists its states.
- [x] Content rules are testable in review.
- [ ] Tokens are implemented and visually reviewed in M2.
