---
id: PEOPLEOS-10-user-feedback-plan
title: User Feedback Plan — PeopleOS
domain: 10-analytics
tier: optional
status: draft
version: 1.0.0
owner: product-manager
contributors: [ux-researcher, designer]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [analytics-plan, launch-and-support-plan]
feeds: [post-launch-review, roadmap, user-research, mvp-and-prioritization]
applies_to: [enterprise, web]
---

# User Feedback Plan — PeopleOS

> Written for this repository. With no real users, "feedback" comes from role-players, reviewers and reviewers' critiques during the demo and UAT. This plan captures that honestly rather than pretending to run a customer feedback programme.

## 1. Feedback goals

| Goal | Decision it supports |
|---|---|
| Learn whether the five journeys are understandable unaided | Onboarding/documentation improvements |
| Find where the approval model confuses users | UX and copy changes |
| Capture reviewer critiques of the architecture | Whether ADRs need revision |

## 2. Channels

| Channel | Type | Audience | Trigger / timing | Owner | Volume |
|---|---|---|---|---|---|
| UAT observations | Qualitative | Role-players | UAT rounds (M8) | PM | Low |
| Repository issues | Reactive | Reviewers | Continuous | Eng | Low |
| Demo walkthrough notes | Qualitative | Reviewer | At demonstration | PM | Low |
| Reviewer critique | Qualitative | Technical reviewer | On review | PM | Low |

Surveys, in-product prompts and public reviews are **not applicable** — there is no installed base.

## 3. Taxonomy and handling

| Item | Rule |
|---|---|
| Categories | Bug · Usability · Missing capability · Clarity · Praise |
| Tagging | Category, persona, feature area, severity |
| Storage | Repository issues; no personal data |
| Triage cadence | After each UAT round and each review |
| Link to roadmap | Themes with evidence feed [MVP & Prioritization](../02-strategy/mvp-and-prioritization.md) |

## 4. Closing the loop

On the next release, note in the changelog which feedback led to a change and which was declined with a reason (for example, deferred enterprise features).

## 5. Reporting

| Report | Audience | Cadence | Content |
|---|---|---|---|
| Feedback digest | Team | Per release | Top themes, trends, actions |

## 6. Ethics and privacy

No real users means no personal data; when a role-player is quoted, use their permission and no identifying contact details. This is stated so a future real deployment does not inherit an under-specified process.

## Completion Criteria

- [x] Each channel has an owner, timing and handling rule.
- [x] Feedback is categorised consistently and routed to decision makers.
- [x] Loop-closing and reporting exist.
- [x] The no-real-users reality is stated rather than papered over.
