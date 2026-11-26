---
id: PEOPLEOS-10-event-tracking-plan
title: Event Tracking Plan — PeopleOS
domain: 10-analytics
tier: recommended
status: draft
version: 1.0.0
owner: product-manager
contributors: [engineering-lead, security-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [analytics-plan, user-flow, privacy-requirements]
feeds: [user-stories, test-scenarios, working-agreements, post-launch-review]
applies_to: [enterprise, web]
---

# Event Tracking Plan — PeopleOS

> Written for this repository. The source session limited analytics to "operational counts" and declared advanced analytics out of scope (PRD §5.2). This plan therefore tracks product-health events, not user surveillance, and carries no personal data.

## 1. Naming and property conventions

| Topic | Convention |
|---|---|
| Event name | `object_action` in snake_case, e.g. `employee_created` |
| Property names | snake_case; units in the name where relevant (`duration_days`) |
| Timestamps | UTC, ISO 8601, generated server-side |
| Identifiers | Pseudonymous tenant and actor ids only; never names or emails |
| Versioning | `schema_version` property; never reuse a name with a changed meaning |
| Environments | Demo events are labelled and excluded from any external report |

## 2. Common properties (sent with every event)

| Property | Type | Description | PII? |
|---|---|---|---|
| timestamp | datetime | When the event occurred | No |
| tenant_id | string | Pseudonymous tenant | No |
| actor_id | string | Pseudonymous user id | No |
| component | enum | identity / employee / workflow / leave / audit | No |
| schema_version | integer | | No |

## 3. Event catalog

| ID | Event name | Trigger (exactly when) | Source | Properties | Feeds metric | Flow | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| EVT-001 | `user_login_succeeded` | A login creates a session | Server | method | health: auth success | UF-01 | Eng | Specified |
| EVT-002 | `user_login_failed` | A login is rejected | Server | reason_code | health: auth failure rate | UF-01 | Eng | Specified |
| EVT-003 | `employee_created` | An employee record is committed | Server | department_id | activation | UC-001 | PM | Specified |
| EVT-004 | `employee_change_requested` | A change request is submitted | Server | field_group | workflow volume | UC-002 | PM | Specified |
| EVT-005 | `employee_change_applied` | An approved change is written | Server | field_group | MET-05 coverage | UC-002 | PM | Specified |
| EVT-006 | `request_submitted` | A workflow instance reaches `Submitted` | Server | request_type | MET-01 denominator | UF-03 | PM | Specified |
| EVT-007 | `request_decision_recorded` | An approval or rejection is recorded | Server | decision, step_order | MET-01, MET-07 | UF-04 | PM | Specified |
| EVT-008 | `request_completed` | An instance reaches a terminal status | Server | final_status | MET-01 numerator | UF-04 | PM | Specified |
| EVT-009 | `leave_requested` | A leave request is submitted | Server | leave_type, duration_days | leave volume | UC-003 | PM | Specified |
| EVT-010 | `leave_approved` | A leave request is finally approved | Server | leave_type, duration_days | balance integrity watch | UC-003 | PM | Specified |
| EVT-011 | `notification_delivered` | An in-app notification is created for a user | Server | notification_type | housekeeping | UF-05 | Eng | Specified |
| EVT-012 | `audit_event_written` | An audit row is inserted | Server | action, entity | MET-05 coverage | UC-005 | Eng | Specified |

No event fires on pure reads, and none carries free text or personal data.

## 4. Property detail (key events)

| Event | Property | Type | Allowed values | Required | PII? |
|---|---|---|---|---|---|
| `request_decision_recorded` | decision | enum | approved, rejected | Yes | No |
| `request_decision_recorded` | step_order | integer | ≥ 1 | Yes | No |
| `leave_requested` | leave_type | enum | annual, sick, unpaid | Yes | No |
| `leave_approved` | duration_days | number | > 0 | Yes | No |

## 5. Funnels and reports supported

| Funnel | Steps (EVT-) | Metric |
|---|---|---|
| Onboarding to active | EVT-003 → EVT-006 → EVT-008 | Activation |
| Request lifecycle | EVT-006 → EVT-007 → EVT-008 | MET-01 success rate |
| Approval integrity watch | EVT-007 count vs approval tasks | MET-07 |

## 6. Implementation and validation

| Topic | Rule |
|---|---|
| Implementation | Server-side, emitted by the service layer next to the business fact |
| QA | Each event verified against [Test Scenarios](../07-quality/test-scenarios.md) before release |
| Monitoring | Alert if key event volume drops unexpectedly (see MON rules) |
| Privacy | Events carry pseudonymous ids only; never names or emails (see [Privacy Requirements](../08-security/privacy-requirements.md)) |
| Change process | Pull request; the event catalog is versioned |

## Completion Criteria

- [x] Every metric in the Analytics Plan has events that feed it.
- [x] Every event has a precise trigger, owner, properties and a metric it supports.
- [x] No event carries personal data or free text.
- [x] Naming, versioning and implementation rules are defined.
- [x] Events are included in the Definition of Done and test scenarios.
