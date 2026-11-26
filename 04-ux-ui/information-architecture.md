---
id: PEOPLEOS-04-information-architecture
title: Information Architecture — PeopleOS
domain: 04-ux-ui
tier: recommended
status: approved
version: 1.0.0
owner: ux-designer
contributors: [product-manager]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [persona, prd]
feeds: [user-flow, wireframe-spec, design-system, accessibility-and-responsive]
applies_to: [enterprise, web]
---

# Information Architecture — PeopleOS

## 1. Navigation model

Seven destinations, ordered by how often the role uses them. Navigation is role-aware: a destination that a role cannot use is absent, not disabled — a greyed-out Administration menu tells an employee that an administration area exists and invites probing.

```
PeopleOS
├── Dashboard                 all roles
├── My Work
│   ├── My Profile            PER-04, PER-02, PER-03, PER-01
│   ├── My Requests           PER-04, PER-02, PER-03, PER-01
│   ├── Pending Approvals     PER-03, PER-02
│   └── Notifications         all roles
├── People                    PER-02, PER-01
│   ├── Employee Directory
│   ├── Employee Profile
│   ├── Onboarding
│   └── Data Changes
├── Organisation              PER-02, PER-01
│   ├── Departments
│   ├── Positions
│   └── Reporting Structure
├── Workflows                 PER-02, PER-01
│   ├── All Requests
│   ├── Request Detail
│   └── Workflow Configuration
├── Leave                     PER-04 (own), PER-03 (team), PER-02 (all)
│   ├── Leave Requests
│   ├── Leave Balance
│   └── Leave Policies        PER-02
├── Audit & Reports           PER-05, PER-01 (read), PER-02 (scoped)
│   ├── Audit Log
│   └── Request Statistics
└── Administration            PER-01
    ├── Users
    ├── Roles
    ├── Permissions
    └── Tenant Settings
```

## 2. Access matrix by destination

| Destination | PER-01 | PER-02 | PER-03 | PER-04 | PER-05 |
|---|---|---|---|---|---|
| Dashboard | Full | HR view | Manager view | Personal | Audit view |
| Employee Directory | Read | Read/write | Team only | None | Read |
| Organisation | Read/write | Read/write | Read | None | Read |
| Workflow Configuration | Read | Read/write | None | None | Read |
| Pending Approvals | None | Own scope | Own scope | None | None |
| Leave Policies | None | Read/write | None | Read | Read |
| Audit Log | Read | Scoped | None | None | Read |
| Administration | Write | None | None | None | None |

## 3. Screen inventory

| Screen | Purpose | Primary role |
|---|---|---|
| Dashboard | Start-of-day state: counts and queue | All |
| Employee Directory | Find an employee | PER-02 |
| Employee Profile | Record with tabs: Profile, Employment, History | PER-02, PER-04 (own) |
| Onboarding Wizard | Ordered steps to active status | PER-02 |
| Request Detail | One request: fields, decisions, timeline | All participants |
| Pending Approvals | Queue of tasks assigned to me | PER-03 |
| Workflow Configuration | Steps and approver rules, versioned | PER-02 |
| Leave Balance | Entitlement, used, remaining, transactions | PER-04 |
| Audit Log | Filterable immutable events | PER-05 |
| Roles & Permissions | Role editor with permission list | PER-01 |

## 4. Detail-view pattern

Every entity opens as a page, not a modal: a request, an employee, a department. Modals are reserved for confirmation and for single-field edits. Reason: approval decisions need the full context (request fields, prior decisions, requester, dates) on one screen, and modals truncate.

## 5. Naming rules

| Concept | UI label | Never say |
|---|---|---|
| Workflow instance | Request | Ticket, case, task |
| Approval task | Approval | Step, stage, level |
| Workflow definition | Workflow | Template, flow |
| Employee record | Employee | User (a user may have no employee record) |
| Tenant | Organisation settings | Company, account |

## 6. Empty and error states

| Screen | Empty state | Error state |
|---|---|---|
| Pending Approvals | "No approvals are waiting for you" | Retry with request id shown |
| Employee Directory | "No employees match this filter" + clear filters | Permission error explains the scope, not the role internals |
| Audit Log | "No events match this filter" | Filter error names the offending field |
| Leave Balance | Zero balances shown, not hidden | Unavailable balance is an error with a retry, never a zero |

## Completion Criteria

- [x] Every screen in the inventory is reachable from one destination.
- [x] Access per destination is explicit for all five roles.
- [x] Naming rules prevent the user/user-record ambiguity.
- [x] Empty and error states are defined for the screens that can be empty.
