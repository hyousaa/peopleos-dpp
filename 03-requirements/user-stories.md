---
id: PEOPLEOS-03-user-stories
title: User Stories and Acceptance Criteria — PeopleOS
domain: 03-requirements
tier: mandatory
status: approved
version: 1.0.0
owner: business-analyst
contributors: [product-manager, qa-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [prd, persona, business-rules]
feeds: [test-scenarios, test-case, uat-plan, requirements-traceability-matrix]
applies_to: [enterprise, web]
---

# User Stories and Acceptance Criteria — PeopleOS

Format: `As a [role], I want [capability], so that [value]`. Every story carries at least two acceptance criteria in Given–When–Then form, written so they translate directly into test scenarios.

## Epic 1 — Identity and Access

| ID | Story | FR | Priority |
|---|---|---|---|
| US-001 | As a user, I want to log in so that I can access the system | FR-001 | Must |
| US-002 | As an administrator, I want to manage roles so that access can be controlled | FR-002 | Must |
| US-003 | As an administrator, I want to assign permissions per role so that authority is granular | FR-002 | Must |
| US-004 | As a system administrator, I want to manage tenant users so that access stays current | FR-002 | Must |

| AC | Given | When | Then |
|---|---|---|---|
| AC-001.1 | An active account with a correct password | The user logs in | An authenticated session is created and an `auth.login` audit event is written |
| AC-001.2 | An incorrect password | The user logs in | Authentication is rejected with a generic message, no account state is revealed |
| AC-001.3 | An inactive or suspended account | The user logs in | Access is denied and the denial is recorded in the audit log |
| AC-001.4 | A user of tenant A | The user requests data belonging to tenant B | The request is rejected with 403 and no tenant B data appears in the response |
| AC-002.1 | An administrator with `role:manage` | A role is created | The role is stored under the administrator's tenant |
| AC-002.2 | A role assigned to at least one user | The role is deleted | Deletion is refused; deactivation is offered instead |
| AC-002.3 | A user without `role:manage` | The user attempts role management | The API returns 403 and no state changes |
| AC-003.1 | An existing role | A permission is added to the role | Only users holding that role gain the capability, verified by a second request |
| AC-003.2 | A permission string not in the resource:action registry | It is submitted | The request is rejected as invalid |
| AC-004.1 | An employee record without a user account | The administrator creates an account | The account is linked to that employee and to the same tenant |
| AC-004.2 | A user currently linked to an employee | The administrator deactivates the account | Sessions are invalidated and history is retained |
| AC-004.3 | An employee already linked to an active account | A second account is linked to the same employee | The request is rejected |

## Epic 2 — Organisation

| ID | Story | FR | Priority |
|---|---|---|---|
| US-005 | As HR, I want to create departments so that the organisation is modelled | FR-003 | Must |
| US-006 | As HR, I want to maintain positions so that employees have a defined role | FR-003 | Must |
| US-007 | As HR, I want to assign a manager to a department so that approval authority is known | FR-003 | Must |
| US-008 | As HR, I want to view the organisation structure so that I understand reporting lines | FR-003 | Must |

| AC | Given | When | Then |
|---|---|---|---|
| AC-005.1 | HR with `department:create` | A department is created with a valid name | The department is stored with tenant id and parent |
| AC-005.2 | A department name already used in the tenant | A duplicate is submitted | The request is rejected with a conflict response |
| AC-005.3 | A department with active employees | Deletion is attempted | Deletion is refused; the department must be reassigned or deactivated |
| AC-005.4 | A department in tenant A | HR of tenant B requests it | The API returns 403 |
| AC-006.1 | HR with `position:create` | A position with name and level is created | The position is stored and selectable for employees |
| AC-006.2 | A position referenced by an employee | Deletion is attempted | Deletion is refused |
| AC-007.1 | A department and an active employee | The employee is assigned as department manager | The department shows that manager and approver resolution uses it |
| AC-007.2 | A manager assignment change | The change is saved | An audit event records the previous and new manager |
| AC-008.1 | HR with `organisation:read` | The organisation tree is opened | Departments, positions and reporting lines render with depth greater than two |
| AC-008.2 | An employee without organisation read permission | The tree endpoint is called | The API returns 403 |

## Epic 3 — Employee

| ID | Story | FR | Priority |
|---|---|---|---|
| US-009 | As HR, I want to add a new employee so that the person enters the system | FR-004 | Must |
| US-010 | As HR, I want to see employee detail so that I can administer the record | FR-004 | Must |
| US-011 | As an employee, I want to see my own profile so that I can verify my data | FR-004 | Must |
| US-012 | As an employee, I want to request a data change so that corrections happen properly | FR-004 | Must |
| US-013 | As HR, I want to see change history so that I can explain the record | FR-004 | Must |

| AC | Given | When | Then |
|---|---|---|---|
| AC-009.1 | HR with `employee:create` and valid mandatory fields | The employee is created | The record is stored with the tenant id and an audit event is written |
| AC-009.2 | An employee number or work email already used in the tenant | A duplicate is submitted | The request is rejected with a conflict response |
| AC-009.3 | A department or position from another tenant | The record is submitted | The request is rejected |
| AC-010.1 | HR with `employee:read` | The employee detail is opened | Profile, employment status and organisation assignment are shown |
| AC-010.2 | An employee in another department, outside the HR scope | The detail is requested | The API returns 403 |
| AC-011.1 | An authenticated employee linked to a record | The profile page is opened | Only their own record is returned |
| AC-011.2 | An employee | Another employee's id is requested | The API returns 403 |
| AC-012.1 | An employee | A change request for a permitted field is submitted | A workflow request is created in `Draft` or `Submitted` |
| AC-012.2 | A change request touching a sensitive field | It is submitted | The value is not written until final approval |
| AC-012.3 | A change request that is rejected | The request reaches `Rejected` | The original value remains unchanged |
| AC-012.4 | An employee who is inactive | A new change request is submitted | The request is rejected |
| AC-013.1 | An employee record with at least one applied change | HR opens history | Each change lists actor, time and before/after values |
| AC-013.2 | A change applied through approval | History is read | The approving request id is referenced |

## Epic 4 — Workflow and Approval

| ID | Story | FR | Priority |
|---|---|---|---|
| US-014 | As an employee, I want to submit an administrative request so that it is handled formally | FR-005 | Must |
| US-015 | As a manager, I want to see my pending approvals so that I can act on them | FR-005 | Must |
| US-016 | As a manager, I want to approve a request so that it can proceed | FR-005 | Must |
| US-017 | As a manager, I want to reject a request with a reason so that the requester understands | FR-005 | Must |
| US-018 | As a requester, I want to see request history so that I know the current state | FR-005 | Must |
| US-019 | As HR, I want to configure approval workflows so that procedures are standardised | FR-005 | Must |

| AC | Given | When | Then |
|---|---|---|---|
| AC-014.1 | An active employee and a valid workflow definition | A request is submitted | An instance is created in `Submitted` with the definition version pinned |
| AC-014.2 | A request with missing mandatory fields | It is submitted | Validation fails and no instance is created |
| AC-014.3 | An inactive employee | A request is submitted | The request is rejected by BR-010 |
| AC-015.1 | A manager with active approval tasks | The pending list is opened | Only tasks whose active step resolves to that manager are shown |
| AC-015.2 | A manager whose tasks belong to another tenant | The list is requested | No cross-tenant task appears |
| AC-016.1 | A request in `InReview` where the user is the active approver | Approval is submitted | A decision is recorded with actor and timestamp |
| AC-016.2 | A request with a further step | The current step is approved | The instance stays `InReview` and the next approver receives a task |
| AC-016.3 | A request on its final step | It is approved | The instance becomes `Approved` |
| AC-016.4 | A user who is not the active approver | Approval is submitted | The API returns 403 and no decision is recorded |
| AC-016.5 | The same approval task | Approval is submitted twice, including concurrently | Exactly one decision is recorded; the second attempt returns a conflict |
| AC-017.1 | The active approver and a non-empty reason | Rejection is submitted | The instance becomes `Rejected` and the reason is stored |
| AC-017.2 | An empty rejection reason | Rejection is submitted | The request is rejected by validation |
| AC-017.3 | A request in a terminal state | Rejection is attempted | The API returns a conflict |
| AC-018.1 | A requester with at least one request | History is opened | Every status transition is listed with time and actor |
| AC-018.2 | Another employee's request id | History is requested | The API returns 403 |
| AC-019.1 | HR with `workflow:configure` and valid steps | A definition is created | A new version is stored; previous versions remain readable |
| AC-019.2 | A definition step with an unresolvable approver rule | It is saved | The configuration is rejected |
| AC-019.3 | A definition version used by a running instance | A new version is activated | Running instances keep their pinned version |
| AC-019.4 | A new version active | A new request is submitted | It uses the new version |

## Epic 5 — Leave

| ID | Story | FR | Priority |
|---|---|---|---|
| US-020 | As an employee, I want to see my leave balance so that I can plan | FR-005 | Must |
| US-021 | As an employee, I want to request leave so that absence is recorded | FR-005 | Must |
| US-022 | As a manager, I want to approve leave so that the team plan is respected | FR-005 | Must |
| US-023 | As HR, I want to manage leave types and policies so that entitlements match policy | FR-005 | Should |
| US-024 | As an employee, I want to see my leave history so that I can verify past absence | FR-005 | Must |

| AC | Given | When | Then |
|---|---|---|---|
| AC-020.1 | An employee with a balance for the current period | The balance is opened | Remaining entitlement per leave type is shown |
| AC-020.2 | An employee without a balance for a leave type | It is opened | A zero balance is shown, not an error |
| AC-021.1 | Sufficient balance and valid dates | Leave is requested | A request is created in `Submitted` |
| AC-021.2 | Insufficient balance | Leave is requested | The request is rejected by BR-027 |
| AC-021.3 | Dates overlapping an approved leave | Leave is requested | The request is rejected by BR-031 |
| AC-021.4 | Dates spanning a weekend or holiday | Leave is requested | Duration counts working days only |
| AC-021.5 | Start date after end date | Leave is requested | The request is rejected by BR-024 |
| AC-022.1 | A leave request awaiting the manager | The manager approves | The request becomes `Approved` and one debit transaction is written |
| AC-022.2 | The same approval submitted twice | Both submissions arrive | The balance is debited exactly once |
| AC-023.1 | HR with `leave-policy:manage` | A leave type is created with accrual rules | The type is available for requests |
| AC-023.2 | A leave type referenced by a balance | Deletion is attempted | Deletion is refused |
| AC-024.1 | An employee with past leave | History is opened | Requests with final status and dates are listed |
| AC-024.2 | A rejected request in history | History is opened | It is shown without any balance impact |

## Epic 6 — Audit and Notification

| ID | Story | FR | Priority |
|---|---|---|---|
| US-025 | As an auditor, I want to read audit logs so that activity can be verified | FR-007 | Must |
| US-026 | As HR, I want to know about important data changes so that I stay informed | FR-007 | Must |
| US-027 | As an approver, I want notification of new tasks so that nothing is missed | FR-006 | Must |
| US-028 | As an employee, I want status updates so that I am not blind to progress | FR-006 | Must |

| AC | Given | When | Then |
|---|---|---|---|
| AC-025.1 | A successful employee record change | The transaction commits | An audit event is stored with actor, entity and before/after |
| AC-025.2 | A business transaction that fails | It is rolled back | No success audit event for it exists |
| AC-025.3 | An auditor with audit read scope | History is opened | Only events inside their tenant and scope are returned |
| AC-025.4 | Any user, including a tenant administrator | An audit record edit is attempted | No write path exists; the API returns 405 or 403 |
| AC-026.1 | A sensitive field change | It is approved and applied | HR notification subscribers receive an in-app notification |
| AC-026.2 | An unrelated read operation | It is performed | No notification is produced |
| AC-027.1 | A step becoming active for an approver | The task is created | That approver receives an unread notification |
| AC-027.2 | A notification | The user marks it read | Its state changes and the change is idempotent |
| AC-028.1 | A request reaching a terminal status | The status changes | The requester receives a notification |
| AC-028.2 | A notification for another user | It is requested | The API returns 403 |

## Epic 7 — Dashboard and Reporting

| ID | Story | FR | Priority |
|---|---|---|---|
| US-029 | As HR, I want an employee overview so that I know the headcount state | FR-008 | Should |
| US-030 | As a manager, I want my approval queue on the dashboard so that I start where the work is | FR-008 | Must |
| US-031 | As HR, I want request statistics so that I can see where requests stall | FR-008 | Should |

| AC | Given | When | Then |
|---|---|---|---|
| AC-029.1 | HR with dashboard permission | The dashboard is opened | Active headcount is shown and matches the seeded data |
| AC-029.2 | A department filter | It is applied | Only that department's employees are counted |
| AC-029.3 | A user without dashboard permission | The dashboard endpoint is called | The API returns 403 |
| AC-030.1 | A manager with pending tasks | The dashboard is opened | The queue shows the same count as the pending approvals list |
| AC-030.2 | A manager with no pending tasks | The dashboard is opened | An empty state is shown, not an error |
| AC-031.1 | Requests in several statuses | Statistics are opened | Counts by status match the request list totals |
| AC-031.2 | A non-HR user | Statistics are requested | The API returns 403 |

## Traceability rule

Each `AC-xxx.y` is exercised by at least one test scenario in [Test Scenarios](../07-quality/test-scenarios.md). A story without acceptance criteria is not ready for implementation; a criterion without a scenario is not verified.

## Completion Criteria

- [x] Every `Must` functional requirement has at least one story.
- [x] Every story has at least two acceptance criteria.
- [x] Criteria are stated as observable outcomes, never as implementation steps.
- [x] Each story names its role from the persona set.
