---
id: PEOPLEOS-02-mvp-and-prioritization
title: MVP Scope and Prioritization — PeopleOS
domain: 02-strategy
tier: mandatory
status: approved
version: 1.0.0
owner: product-manager
contributors: [architect, qa-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [product-brief, goals-and-metrics, vision-and-value-proposition]
feeds: [prd, roadmap, milestone-plan, release-plan]
applies_to: [enterprise, web]
---

# MVP Scope and Prioritization — PeopleOS

## 1. The MVP in one sentence

An HR administrator can onboard an employee to an active, audited account; an employee can submit a leave request; a manager can approve it; the balance updates exactly once; an auditor can reconstruct the whole chain.

## 2. Domains in scope

| Domain | Included | Why it is in MVP |
|---|---|---|
| Identity & Access | Authentication, RBAC, tenant management | Everything else depends on who the actor is |
| Organisation | Department, position, reporting line | Approver resolution needs the tree |
| Employee | Record, profile, employment status, change requests | The system of record |
| Workflow | Definitions, versions, instances, approval tasks, history | The differentiator |
| Leave | Types, balances, requests, transactions | The reference request type |
| Audit & Notification | Audit events, in-app notifications | The evidence layer |
| Dashboard | Employee overview, pending approvals, status counts | The one screen each role opens first |

## 3. Three workflows, and why these three

| Workflow | Pattern it proves | Key rules |
|---|---|---|
| Employee onboarding | Creating an entity through steps | BR-007, BR-013 |
| Employee data change | Changing sensitive fields behind approval | BR-011, BR-020 |
| Leave request | Validated request needing ordered approval | BR-024 – BR-031 |

Together they cover creation, mutation and validation-plus-approval. Any further workflow in MVP would repeat one of these patterns without adding a new engineering problem.

## 4. Prioritization

| Priority | Items | Rule |
|---|---|---|
| **Must** | Identity, tenant, RBAC, organisation, employee record, workflow engine, approval tasks, leave request with balance, audit events | Without any one of these the demo journey breaks |
| **Should** | Dashboard statistics, leave policy configuration, reporting filters, notification preferences | Adds usability, not integrity |
| **Could** | SSO/SAML, SCIM, external analytics, approval delegation | Named as future, not designed now |
| **Won't (this release)** | Payroll, attendance, recruitment, performance, native mobile, compliance certification | Out of scope by decision DEC-007 |

## 5. Non-goals, stated plainly

1. **No payroll calculation.** No PPh 21, no BPJS, no payslips.
2. **No attendance or time tracking.** Leave exists as an approval workflow, not as an attendance system.
3. **No recruitment or performance management.**
4. **No native mobile application.** Responsive web only.
5. **No SSO, SCIM or enterprise identity federation.** Password authentication in MVP.
6. **No compliance certification or claim.** Audit logging is not compliance.
7. **No external integration in MVP** beyond what the demo needs.

## 6. Cut line

If the schedule slips, cut in this order:

1. Dashboard beyond pending approvals
2. Notification preferences
3. Leave policy configuration UI (seed policies instead)
4. Reporting filters
5. Onboarding workflow (keep data change and leave)

Never cut: tenant isolation, audit events, approval ordering, leave balance integrity, or the automated tests that prove them.

## 7. Definition of "MVP done"

All of the following hold in one environment, demonstrated by one scripted journey:

- [ ] Three tenants seeded; cross-tenant access rejected and tested
- [ ] Onboarding reaches `Active` with audit events for each transition
- [ ] Data change modifies a sensitive field only after approval
- [ ] Leave approval updates the balance exactly once, including under concurrent submission
- [ ] Auditor reconstructs the full chain from audit events
- [ ] MET-01 through MET-07 have reproducible results

## Completion Criteria

- [x] Scope is expressed as a customer journey, not a feature list.
- [x] Every included domain has a stated dependency reason.
- [x] Non-goals are explicit.
- [x] A cut order exists and protects the integrity features.
