---
id: PEOPLEOS-04-user-flow
title: User Flows — PeopleOS
domain: 04-ux-ui
tier: recommended
status: approved
version: 1.0.0
owner: ux-designer
contributors: [business-analyst]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [information-architecture, use-cases, business-rules]
feeds: [wireframe-spec, test-scenarios, accessibility-and-responsive]
applies_to: [enterprise, web]
---

# User Flows — PeopleOS

Each flow is the UI-level path for a use case. The business rules behind the branches live in [Business Rules](../03-requirements/business-rules.md); this document only says what the user sees and where they go next.

## UF-01 — Onboard an employee

```
HR: People → Onboarding
  │
  ├─ Step 1 identity ── mandatory fields ── duplicate number/email? ──▶ inline error, stay
  │
  ├─ Step 2 assignment ── department ▾ · position ▾ · manager ▾ ── invalid tenant ref? ──▶ error, stay
  │
  ├─ Step 3 account ── create user account? [yes]
  │        └─ email already linked? ──▶ warning with "continue without account"
  │
  ├─ Step 4 review ── summary ── [Create employee]
  │
  └─ Result: Employee Profile · status PendingActivation
         │
         └─ Employee completes profile ── HR verifies ── [Activate]
                 └─ status Active · audit entry visible on History tab
```

Exit points: any step can be abandoned; the record stays `PendingActivation` and is listed under Onboarding with resume.

## UF-02 — Employee requests a data change

```
Employee: My Profile → field with edit affordance → [Request change]
  │
  ├─ dialog: current value (read-only) · proposed value · reason
  │        └─ field not editable by employee? ──▶ no edit affordance at all
  │
  ├─ submit ──▶ My Requests · status Submitted
  │
  └─ Manager: Pending Approvals → Request Detail
         ├─ [Approve] ──▶ Applied · History shows before/after · employee notified
         └─ [Reject] + reason (required) ──▶ Rejected · original value unchanged
```

## UF-03 — Leave request and approval

```
Employee: Leave → [Request leave]
  │
  ├─ leave type ▾ · date range
  │     ├─ start > end ──▶ inline error
  │     ├─ insufficient balance ──▶ error shows remaining vs requested
  │     ├─ overlaps approved leave ──▶ error names the conflicting range
  │     └─ valid ──▶ duration preview: 3 working days (weekend excluded)
  │
  ├─ [Submit] ──▶ status Submitted · manager notified
  │
  └─ Manager: Pending Approvals → detail (balance after, team calendar)
         ├─ [Approve] ──▶ Approved · balance debited once · employee notified
         ├─ [Reject] + reason ──▶ Rejected · balance unchanged
         └─ second submitter on same task ──▶ "already decided by <name>"
```

## UF-04 — HR configures a workflow

```
HR: Workflows → Workflow Configuration → definition → [New version]
  │
  ├─ steps list ── add step ── approver rule: department manager | role | user
  │     └─ step resolves to nobody ──▶ validation error at save, step highlighted
  │
  ├─ [Save draft] ── editable
  └─ [Activate] ── confirm: "Requests already running keep version N"
         └─ new requests use version N+1
```

## UF-05 — Auditor reconstructs a chain

```
Auditor: Audit & Reports → Audit Log
  │
  ├─ filters: entity type · entity id · actor · date range
  ├─ result list ── row: time · actor · action · entity
  └─ row → event detail: before/after diff · request link
         └─ [Export] ── download evidence file
```

No write affordance exists anywhere in this flow; there is no edit button to disable.

## UF-06 — Administrator manages access

```
Admin: Administration → Roles → [New role]
  │
  ├─ name · scope (tenant | department | own)
  ├─ permission list grouped by resource ── checkbox per action
  ├─ [Save]
  └─ Users → user → assign role ──▶ effective permission preview
         └─ role in use? delete blocked ──▶ [Deactivate role] offered
```

## Flow conventions

| Convention | Rule |
|---|---|
| Destructive action | Always second-step confirmation naming the object |
| Validation | Inline at the field, message states what is wrong and how to fix |
| Concurrency | Any "already decided/changed" response names the other actor and offers refresh |
| Long operations | Explicit progress, no optimistic success |
| Back | Browser back must not lose an in-progress wizard step |

## Completion Criteria

- [x] Every use case has a flow.
- [x] Branches correspond to a named business rule or criterion.
- [x] Every flow ends in a state the user can see.
- [x] Conventions are stated once and apply to all flows.
