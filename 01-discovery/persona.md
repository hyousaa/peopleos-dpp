---
id: PEOPLEOS-01-persona
title: Personas — PeopleOS
domain: 01-discovery
tier: recommended
status: approved
version: 1.0.0
owner: product-manager
contributors: [ux-designer, business-analyst]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [product-brief, glossary]
feeds: [prd, information-architecture, user-flow, user-stories]
applies_to: [enterprise, web]
---

# Personas — PeopleOS

Five role archetypes. They are role-based, not demographic: the same person may hold two roles in a small tenant, and access is granted per role, never per person.

## Persona register

| ID | Persona | Responsibility | Primary surface |
|---|---|---|---|
| PER-01 | System Administrator | Platform and access management | Administration |
| PER-02 | HR Administrator | Employee master data and HR operations | People, Workflows |
| PER-03 | Department Manager | Approval authority | Pending approvals |
| PER-04 | Employee | Self-service | Own profile, own requests |
| PER-05 | Internal Auditor | Read-only oversight | Audit & Reports |

## PER-01 — System Administrator

*Platform and access management.*

**Context.** Owns tenant configuration, users, roles and permissions. Is not an HR person and does not touch employee data as part of the job.

**Needs.** Create roles without engineering help; see which permission a role actually grants; remove access without destroying history; confirm which tenant a user belongs to.

**Pains.** Permission systems that require a deploy to change; roles that silently accumulate permissions; deleting a user and losing the audit trail.

**Success.** A new department's access pattern is configured in one sitting and verified by a permission list, not by trial and error.

## PER-02 — HR Administrator

*Primary operational user.*

**Context.** Runs the administrative machine: hires people into the system, keeps records correct, configures workflows, chases stuck approvals.

**Needs.** One place for employee records; a visible list of what is waiting and on whom; the ability to change sensitive data *through* an approval instead of around it; confidence that a correction does not break history.

**Pains.** Spreadsheet reconciliation; requests stuck in someone's inbox; being asked "who changed this?" with no answer; onboarding steps nobody owns.

**Success.** Onboarding a hire takes one pass through a guided flow; no reconciliation at month end.

## PER-03 — Department Manager

*Approval authority.*

**Context.** Approves requests from their team in addition to their real job. Approves on a laptop, in gaps between meetings.

**Needs.** A single list of what is waiting on them; enough context to decide without opening five screens; the reason a request exists; certainty that the request will not be approved twice.

**Pains.** Approval requests buried in email; no visibility of what happens after approving; being asked to approve something they did not raise and cannot judge.

**Success.** A decision takes under a minute and the outcome is visible to the requester immediately.

## PER-04 — Employee

*Self-service user.*

**Context.** Uses the platform a few times a quarter: viewing payslip-free profile data, requesting leave, checking status.

**Needs.** See their own data; request leave without emailing anyone; know the current state of a request; not be able to break anything.

**Pains.** Repeatedly asking HR for information already recorded; requests vanishing into a process; not knowing whether a request was received.

**Success.** Submits a leave request in under a minute and never has to ask for a status update.

## PER-05 — Internal Auditor

*Read-only oversight.*

**Context.** Periodically reconstructs what happened: who changed which employee record, who approved which request, when.

**Needs.** Complete, immutable history; filtering by actor, entity and time; proof that records were not edited after the fact; access without the ability to modify.

**Pains.** Logs that were rotated away; audit tables that administrators can edit; reconstructed timelines with gaps.

**Success.** A full approval chain is reconstructed from one screen and exported as evidence.

## Shared constraints

- All five work through a browser; no native client in MVP.
- None of them is technical; no interface may require reading a schema.
- PER-03 and PER-05 are occasional users and must not depend on memorised navigation.

## Completion Criteria

- [x] Every persona maps to a role in the access control model.
- [x] Each persona states needs, pains and an observable success condition.
- [x] Personas are role-based, so one person may combine two.
- [x] No persona exists that the product does not serve in MVP.
