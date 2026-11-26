---
id: PEOPLEOS-03-use-cases
title: Use Cases — PeopleOS
domain: 03-requirements
tier: recommended
status: approved
version: 1.0.0
owner: business-analyst
contributors: [qa-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [prd, business-rules, persona]
feeds: [user-flow, test-scenarios, test-case, uat-plan]
applies_to: [enterprise, web]
---

# Use Cases — PeopleOS

Use cases describe actor-to-system interaction with preconditions and postconditions. They complement stories: stories say *what* a role wants, use cases say *in what order the system allows it*.

## UC-001 — Onboard an employee

| | |
|---|---|
| **Primary actor** | HR Administrator (PER-02) |
| **Supporting actors** | Employee (PER-04), System Administrator (PER-01) |
| **Trigger** | A new hire starts |
| **Preconditions** | Department and position exist in the tenant; HR holds `employee:create` |
| **Postconditions** | Employee record exists with status `PendingActivation`; account exists when created; audit events written for each transition |

**Main flow**

1. HR creates the employee record with mandatory fields.
2. System validates uniqueness of employee number and work email (BR-007, BR-008).
3. System validates department and position belong to the tenant (BR-009).
4. HR assigns department, position and manager.
5. System creates a user account linked to the record (AC-004.1).
6. Employee completes permitted profile fields.
7. HR verifies completeness and sets status to `Active`.
8. System writes audit events for creation, assignment and activation (BR-012).

**Alternative flows**

| # | Condition | Outcome |
|---|---|---|
| A1 | Duplicate employee number or email | Step 2 rejects; no record created |
| A2 | Department or position from another tenant | Step 3 rejects |
| A3 | Employee does not complete the profile | Record stays `PendingActivation`; not counted as active |
| A4 | HR assigns the employee as their own department manager | Rejected by BR-018 at approval time, allowed at assignment |

**Business rules:** BR-007 – BR-013, BR-001 – BR-006.

## UC-002 — Request a change to employee data

| | |
|---|---|
| **Primary actor** | Employee (PER-04) |
| **Supporting actors** | Department Manager (PER-03), HR Administrator (PER-02) |
| **Trigger** | The employee finds incorrect data |
| **Preconditions** | Employee is active; a data-change workflow version is active |
| **Postconditions** | Either the field is updated through an approved request, or the record is unchanged; history retained |

**Main flow**

1. Employee selects a field and proposes a new value.
2. System classifies the field as permitted or sensitive.
3. System creates a request pinned to the active workflow version (AC-014.1).
4. Manager approves or rejects.
5. On approval, system applies the change and writes before/after audit (AC-025.1).
6. Requester is notified of the final status.

**Alternative flows**

| # | Condition | Outcome |
|---|---|---|
| A1 | Field is not employee-editable | Request cannot be created; only HR may initiate |
| A2 | Request rejected | Original value retained (AC-012.3) |
| A3 | Employee becomes inactive before approval | Approval blocked by BR-010 |
| A4 | Two requests touch the same field | Second request is queued behind the first; applying both would need a conflict rule, so the second is rejected at approval |

## UC-003 — Request and approve leave

| | |
|---|---|
| **Primary actor** | Employee (PER-04) |
| **Supporting actors** | Department Manager (PER-03), HR Administrator (PER-02) |
| **Trigger** | Planned absence |
| **Preconditions** | Employee active; leave type active; balance record exists for the period |
| **Postconditions** | Balance debited exactly once on final approval, or unchanged on rejection/cancellation |

**Main flow**

1. Employee selects leave type and date range.
2. System validates dates (BR-024) and working-day duration (BR-026).
3. System validates available balance (BR-027) and overlap (BR-031).
4. System creates a request and notifies the manager.
5. Manager approves or rejects with a reason.
6. On final approval, system writes one debit transaction (BR-028) and notifies the employee.

**Alternative flows**

| # | Condition | Outcome |
|---|---|---|
| A1 | Insufficient balance | Rejected at step 3 |
| A2 | Overlapping approved leave | Rejected at step 3 |
| A3 | Rejected by manager | No balance change (BR-029) |
| A4 | Approval submitted twice | One debit; second attempt gets a conflict (AC-022.2) |
| A5 | Approved leave later cancelled | Reversal transaction, not an edit (BR-030) |

## UC-004 — Configure an approval workflow

| | |
|---|---|
| **Primary actor** | HR Administrator (PER-02) |
| **Trigger** | A procedure must be standardised or changed |
| **Preconditions** | HR holds `workflow:configure`; organisation tree is populated |
| **Postconditions** | A new immutable version exists; running instances unaffected |

**Main flow**

1. HR duplicates or creates a definition with ordered steps.
2. HR sets approver resolution per step (department manager, specific role, specific user).
3. System validates every step resolves to at least one potential approver.
4. HR activates the version.
5. New requests use the new version; existing instances keep theirs (AC-019.3).

**Alternative flows**

| # | Condition | Outcome |
|---|---|---|
| A1 | A step references a department without a manager | Validation fails for that step |
| A2 | Version has zero steps | Rejected |
| A3 | HR attempts to edit an active version | Rejected; a new version must be created |

## UC-005 — Reconstruct an approval chain

| | |
|---|---|
| **Primary actor** | Internal Auditor (PER-05) |
| **Trigger** | Audit request or investigation |
| **Preconditions** | Auditor holds audit read scope |
| **Postconditions** | Chain displayed and exportable; no data modified |

**Main flow**

1. Auditor filters events by entity, actor and date range.
2. System returns events inside the auditor's tenant and scope.
3. Auditor opens one request and sees the ordered decision chain with actor and timestamp.
4. Auditor exports the chain for evidence.

**Alternative flows**

| # | Condition | Outcome |
|---|---|---|
| A1 | Filter would return another tenant's data | Empty result, not an error, and no leak |
| A2 | Auditor attempts to modify or delete an event | No write path exists (AC-025.4) |

## Completion Criteria

- [x] Every MVP workflow has a use case.
- [x] Preconditions and postconditions are testable.
- [x] Alternative flows cover the business rules that reject.
- [x] Actors come from the persona set.
