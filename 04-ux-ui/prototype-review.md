---
id: PEOPLEOS-04-prototype-review
title: Prototype Review — PeopleOS
domain: 04-ux-ui
tier: optional
status: draft
version: 0.2.0
owner: ux-designer
contributors: []
created: 2026-11-26
last_updated: 2026-12-19
depends_on: [ui-design, wireframe-spec, user-flow]
feeds: []
applies_to: [enterprise, web]
---

# Prototype Review — PeopleOS

## Prototype under review

[`ui-prototype.html`](ui-prototype.html) is a reference prototype of the shipped PeopleOS screens. It replaced the earlier `not-applicable` decision when the framework added an interactive prototype artefact (DEC-063).

| Question | Answer |
|---|---|
| Is there a clickable prototype? | Yes — one self-contained HTML file |
| Was it tested with external users? | No. There is no user panel for this portfolio artifact |
| What does it support? | Review of screen states, navigation and the approval decision against [`ui-design.md`](ui-design.md) |
| What is explicitly not claimed? | Usability findings, preference data or accessibility conformance |

## Review checks performed

| Check | Result | Note |
|---|---|---|
| Screen IDs match §2 and the wireframe spec | Pass | Dashboard through Roles, plus the request list |
| Approval-critical states present | Pass | Request detail: default, conflict, terminal, error |
| Keyboard path | Pass | Skip link, screen switcher with focus move, form and decision controls reachable in order |
| Narrow width | Pass | Single column below 900 px; tables scroll |
| 200% zoom | Pass | No fixed-height containers; text and controls reflow |
| No external requests or assets | Pass | Inline CSS/JavaScript only |
| Placeholder text removed | Pass | Real PeopleOS labels and values |

## What would change this review

- A design partner becomes available for task-based testing.
- A screen proves ambiguous in build and needs iteration before implementation.
- The workflow configuration editor needs discovery of its own.

If any occur, this document records the findings against screen IDs and the affected design sections are revised; the prototype is not presented as user-validated.

## Completion Criteria

- [x] The prototype artefact is named and its limits are stated.
- [x] Review checks are recorded against screen IDs.
- [x] No usability or conformance claim is made without evidence.
- [x] Conditions that would trigger real user testing are listed.
