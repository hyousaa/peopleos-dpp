---
id: PEOPLEOS-06-sprint-planning
title: Sprint Planning — PeopleOS
domain: 06-project-mgmt
tier: optional
status: draft
version: 0.1.0
owner: product-manager
contributors: [engineering-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [wbs, milestone-plan, mvp-and-prioritization]
feeds: [working-agreements, release-plan]
applies_to: [enterprise, web]
---

# Sprint Planning — PeopleOS

Solo project, so a "sprint" is one week and the ceremony is a single planning note. The point is not process theatre; it is a written commitment that can be compared against outcomes.

## 1. Sprint shape

| Day | Focus |
|---|---|
| 1 | Plan: pick packages from the WBS, write the week's exit criteria |
| 2–4 | Build one vertical slice; tests with the slice |
| 5 | Verify, update documents, review cut line |

## 2. Weekly commitment template

```
Week:            N   (milestone: Mx)
Packages:        WBS ids
Exit criteria:   observable, testable statements
Cut if needed:   which package drops first
Documents to update:
Result:          met / partially met / missed + why
```

## 3. Sprint history

| Week | Milestone | Planned | Result |
|---|---|---|---|
| 1 | M1 | Discovery packages | Not started — planning phase completed first |

The history starts empty on purpose. Recording a sprint that did not happen as complete would defeat the purpose of the log.

## 4. Definition of ready

A package may enter a sprint only when:

- the requirement and its acceptance criteria exist;
- the data model impact is understood;
- the test approach is named;
- anything blocked by an unresolved open question is excluded.

## 5. Definition of done

Same as the milestone definition of done: exit criteria pass, tests in CI, documents updated, no critical defect open. A package that is "code complete but untested" is not done.

## 6. Capacity rules

- No sprint plans more than 20 hours.
- 20% of capacity is reserved for the previous sprint's debt; a sprint that consistently uses it signals an estimation error.
- A cut decision is taken at plan time, not mid-sprint under pressure.

## Completion Criteria

- [x] Sprint shape and commitment template are defined.
- [x] The history is honest about not having run any sprint.
- [x] Ready and done definitions exist.
- [x] Capacity rules prevent silent overload.
