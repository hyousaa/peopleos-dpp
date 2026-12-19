# AGENTS.md — PeopleOS UX/UI

## Directory purpose

This directory owns the interaction model: information architecture, user flows, wireframes, screen-level design, the interactive prototype, design tokens and accessibility targets. It does not own implementation code or research claims.

## Responsibilities

- Keep screen IDs (`S-01` – `S-10`) and flow IDs (`UF-01` – `UF-06`) stable across wireframes, UI design, prototype and test scenarios.
- Record per-screen states and the decision the user makes, not decoration.
- Keep the prototype aligned with [`ui-design.md`](ui-design.md) and [`wireframe-spec.md`](wireframe-spec.md).
- Record accessibility intent and its limits; an axe pass is not a conformance claim.

## Contents

| File | Purpose |
|---|---|
| [`information-architecture.md`](information-architecture.md) | navigation and page hierarchy |
| [`user-flow.md`](user-flow.md) | UF-01 – UF-06 |
| [`wireframe-spec.md`](wireframe-spec.md) | S-01 – S-10 layout inventory |
| [`ui-design.md`](ui-design.md) | screen decisions, states and prototype artefact |
| [`ui-prototype.html`](ui-prototype.html) | self-contained clickable reference |
| [`prototype-review.md`](prototype-review.md) | review status and limits |
| [`design-system.md`](design-system.md) | tokens and components |
| [`accessibility-and-responsive.md`](accessibility-and-responsive.md) | targets and checks |

## Rules and constraints

1. `ui-prototype.html` is one file with inline CSS and vanilla JavaScript; no external assets, fonts or build step.
2. Prototype screen labels and routes must match the IDs in `ui-design.md` §2 and `wireframe-spec.md`.
3. Every control has a real action within the prototype, and every state names its cause and next action.
4. The prototype must remain usable with keyboard only, at a narrow width and at 200% zoom.
5. Do not invent research findings, user quotes or usability results. The prototype is a built reference of shipped behaviour, not user testing.
6. Update `ui-design.md` and `prototype-review.md` in the same change when the prototype changes.

## Verification

- Open the file in a browser and tab through each screen.
- Check the approval decision, conflict and terminal states in the request detail.
- Confirm no placeholder text remains and no external request is made.
- Record the check in [`prototype-review.md`](prototype-review.md).
