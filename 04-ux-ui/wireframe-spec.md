---
id: PEOPLEOS-04-wireframe-spec
title: Wireframe Specification — PeopleOS
domain: 04-ux-ui
tier: optional
status: draft
version: 0.2.0
owner: ux-designer
contributors: []
created: 2026-11-26
last_updated: 2026-12-07
depends_on: [information-architecture, user-flow]
feeds: [design-system, test-plan, uat-plan]
applies_to: [enterprise, web]
---

# Wireframe Specification — PeopleOS

> Written for this repository. No wireframes were produced in the source session; this is a layout inventory to build from. DEC-014 accepts this inventory plus the [UI Design](ui-design.md) state tables as the build reference for R1 and defers high-fidelity wireframes, closing readiness item 3.3 without a separate artefact.

## 1. Layout system

| Region | Rule |
|---|---|
| App shell | Fixed left rail 240 px, collapsed to icons under 1024 px |
| Header | Breadcrumb left, tenant switcher and user menu right |
| Content | Single column, max 1200 px, 24 px gutters |
| Detail pages | Two columns above 1280 px: primary content 2/3, decision sidebar 1/3 |
| Tables | Sticky header, 48 px rows, pagination footer |
| Actions | Primary action top-right of the content region, never in the header |

## 2. Screen inventory and required regions

| # | Screen | Regions to define |
|---|---|---|
| 1 | Dashboard | Role-specific count cards, queue preview, empty states for each card |
| 2 | Employee Directory | Search, filters (department, status, position), table, bulk selection off |
| 3 | Employee Profile | Header with status pill, tabs Profile / Employment / History, edit affordances per field |
| 4 | Onboarding Wizard | Four steps, step indicator, resume state, review summary |
| 5 | Request Detail | Request fields, timeline of decisions, decision sidebar with Approve / Reject |
| 6 | Pending Approvals | Queue table with age column, filter by type, per-row open |
| 7 | Workflow Configuration | Step list with drag order, approver rule editor, version history panel |
| 8 | Leave Balance | Balance cards per type, transaction table |
| 9 | Audit Log | Filter bar, event table, event detail drawer with diff |
| 10 | Roles & Permissions | Role list, permission matrix grouped by resource, effective-access preview |

## 3. Approval-critical screens

The three screens that must be right before build, because they carry the product's claim: **Request Detail**, **Pending Approvals**, **Workflow Configuration**. They each need three states drawn — default, empty, and conflict ("already decided by another approver").

## 4. Component needs by screen

| Component | Used by |
|---|---|
| Status pill | Profile, Request Detail, Approvals |
| Decision timeline | Request Detail, Audit event detail |
| Diff view (before/after) | History tab, Audit event detail |
| Step editor row | Workflow Configuration |
| Permission matrix cell | Roles & Permissions |
| Balance card | Leave Balance, Dashboard |

## 5. What is not specified here

- Exact typography and colour: defined in [Design System](design-system.md).
- Motion and transitions: deferred; no animation is load-bearing.
- Print and PDF layouts for audit export: needed for evidence, deferred to M8.

## Completion Criteria

- [x] Layout rules are stated once for the whole product.
- [x] Every screen in the IA inventory has a region list.
- [x] The three approval-critical screens are identified with required states.
- [x] The three critical screens can be built from this inventory and the [UI Design](ui-design.md) state tables; high-fidelity wireframes are deferred by DEC-014, so readiness item 3.3 is closed without a separate wireframe artefact.
