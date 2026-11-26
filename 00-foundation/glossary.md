---
id: PEOPLEOS-00-glossary
title: Glossary — PeopleOS Vocabulary
domain: 00-foundation
tier: mandatory
status: approved
version: 1.0.0
owner: business-analyst
contributors: []
created: 2026-11-26
last_updated: 2026-11-26
depends_on: []
feeds: [business-rules, prd, data-model, user-stories]
applies_to: [enterprise, web]
---

# Glossary — PeopleOS Vocabulary

Terms below are canonical. Documents use these exact words; synonyms are listed only to redirect.

## Product and market

| Term | Definition |
|---|---|
| **PeopleOS** | Working product name for the Enterprise HR Operations & Workflow Management Platform described by this project. Not a final brand. |
| **HR operations** | The administrative work of maintaining employee records and executing HR processes: onboarding, data changes, leave, approvals. |
| **HRIS** | Human Resource Information System. PeopleOS covers only the records-and-workflow part of an HRIS, not payroll, attendance or recruitment. |
| **Tenant** | One customer organisation using the platform. All business data belongs to exactly one tenant. |
| **Enterprise target** | An organisation with 500 or more employees, several departments, hierarchical management and formal approval procedures. |

## People and access

| Term | Definition |
|---|---|
| **User** | An authenticated principal with credentials. A user belongs to one tenant and may be linked to zero or one employee record. |
| **Employee** | A person employed by the tenant. The employee record holds identity, employment and organisational data. |
| **Persona** | One of the five role archetypes: System Administrator, HR Administrator, Department Manager, Employee, Internal Auditor. |
| **Role** | A named bundle of permissions, assignable to users within a tenant. |
| **Permission** | A single allowed action on a resource, expressed as `resource:action` (for example `employee:update`). |
| **Scope** | The organisational reach of an assignment: tenant-wide, department, or own record only. |
| **Self-approval** | An approver approving a request they raised. Prohibited by default. |

## Organisation

| Term | Definition |
|---|---|
| **Department** | A unit of the organisation tree. Has one assigned manager and one parent department (nullable at root). |
| **Position** | A job title with a defined level, assigned to employees. |
| **Reporting line** | The manager relationship between employees, derived from the department tree and employee manager assignment. |

## Workflow

| Term | Definition |
|---|---|
| **Workflow definition** | A named, versioned template describing steps and approver rules for a request type. |
| **Workflow version** | One immutable revision of a definition. Instances keep the version they started on. |
| **Workflow instance** | One request being processed. Also called a *request*. |
| **Approval step** | One stage in a workflow version that requires a decision from a resolved approver. |
| **Approval task** | The actionable item assigned to a specific approver for one step of one instance. |
| **Approval history** | Append-only record of every decision: actor, timestamp, decision, reason. |
| **Request status** | One of `Draft`, `Submitted`, `InReview`, `Approved`, `Rejected`, `Cancelled`. |
| **Pending approval** | An approval task in status `Submitted` or `InReview` whose active step is assigned to the current user. |

## Leave

| Term | Definition |
|---|---|
| **Leave type** | A category of absence with its own accrual and approval policy (annual, sick, unpaid). |
| **Leave balance** | Remaining entitlement for one employee and one leave type in one period. |
| **Working day** | A day that counts toward leave duration under the tenant calendar; weekends and public holidays excluded. |
| **Leave transaction** | An append-only debit or credit against a leave balance. Balance is the sum of transactions. |

## Audit and data

| Term | Definition |
|---|---|
| **Audit event** | An immutable record of one significant action: actor, tenant, action, entity, entity id, before value, after value, timestamp. |
| **Effective-dated record** | A record storing valid-from and valid-to so history is preserved without overwriting. |
| **Soft delete** | Marking a record inactive instead of physically removing it, so history and references stay intact. |
| **Tenant context** | The validated tenant identity attached to every request after authentication; never taken from client input. |

## Delivery vocabulary

| Term | Definition |
|---|---|
| **Vertical slice** | One feature completed end to end: UI, API, database, business rules, automated tests. |
| **Critical journey** | A user path whose failure blocks the product: login, create employee, submit request, approve, view audit. |

## Completion Criteria

- [x] Every domain concept used by a requirement appears here.
- [x] No term has two competing definitions in the document set.
- [x] Synonyms are redirected, not redefined.
- [x] Terms introduced after this version are added with a decision-log entry.
