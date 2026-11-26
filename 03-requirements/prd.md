---
id: PEOPLEOS-03-prd
title: Product Requirements Document — PeopleOS
domain: 03-requirements
tier: mandatory
status: approved
version: 1.0.0
owner: product-manager
contributors: [business-analyst, architect, qa-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [product-brief, goals-and-metrics, mvp-and-prioritization]
feeds: [user-stories, business-rules, non-functional-requirements, architecture-overview, test-strategy]
applies_to: [enterprise, web]
prd_mode: full
---

# Product Requirements Document — PeopleOS

## 1. Executive summary

| | |
|---|---|
| **Product** | PeopleOS — Enterprise HR Operations & Workflow Management Platform |
| **Problem** | At enterprise scale, HR administration is a coordination problem: scattered data, approvals in email, divergent procedures, no central audit trail |
| **Solution** | One platform holding employee data and executing HR workflows with ordered, versioned approval and immutable audit |
| **Primary metrics** | MET-01 request success ≥ 99% · MET-03 isolation 100% · MET-05 audit coverage 100% |
| **Target release** | M8, week 10 of the roadmap |
| **Platform** | Responsive web application |
| **Type** | B2B, multi-tenant, enterprise |

## 2. Context and rationale

### 2.1 Why now

Nothing external forces the timing. This is a portfolio artifact with a stated engineering thesis: approval orchestration is the hard part of HR software, and demonstrating it properly is more valuable than demonstrating breadth. That thesis is why scope is deliberately narrow.

### 2.2 What is already decided

Architecture is a modular monolith (ADR-0001); tenant isolation is enforced centrally (ADR-0003); workflow definitions are versioned (DEC-006). Requirements here do not reopen those decisions.

### 2.3 Assumptions and constraints

| ID | Type | Statement | Owner |
|---|---|---|---|
| CON-01 | Constraint | One developer, roughly 20 hours per week, ten weeks | Product |
| CON-02 | Constraint | Go + Gin + PostgreSQL for backend, React + TypeScript for frontend | Architect |
| CON-03 | Constraint | No payroll, attendance, recruitment or performance scope | Product |
| CON-04 | Constraint | No compliance certification or SSO in MVP | Product |
| CON-05 | Constraint | All success targets are engineering goals in a test environment | Product |
| DEP-01 | Dependency | Docker Compose stack for local and demo environments | Architect |
| DEP-02 | Dependency | Seeded tenant, organisation and employee data for the demo | Engineering lead |
| DEP-03 | Dependency | CI running unit, integration and isolation suites on every push | Engineering lead |

## 3. Users

Five role archetypes, defined in [Personas](../01-discovery/persona.md): System Administrator (PER-01), HR Administrator (PER-02), Department Manager (PER-03), Employee (PER-04), Internal Auditor (PER-05).

## 4. Functional requirements

| ID | Requirement | Priority | Stories |
|---|---|---|---|
| FR-001 | **Authentication and identity.** Users log in and out; credentials and sessions are managed server-side; password reset is available; a user is bound to one tenant and may be linked to at most one employee record; accounts have status active, inactive or suspended. | Must | US-001 |
| FR-002 | **Role-based access control.** Administrators create roles and permissions as `resource:action`; roles carry an organisational scope; authorisation is enforced in the backend on every request; privilege escalation through request manipulation is impossible. | Must | US-002, US-003, US-004 |
| FR-003 | **Organisation management.** HR maintains departments with a parent and an assigned manager, positions with a level, and employee reporting lines; the tree supports arbitrary depth; organisation changes are audited. | Must | US-005, US-006, US-007, US-008 |
| FR-004 | **Employee management.** HR creates and reads employee records, updates permitted fields, and changes employment status through an approved path; employees read their own record; employees cannot write sensitive fields directly; changes are retained as history. | Must | US-009, US-010, US-011, US-012, US-013 |
| FR-005 | **Workflow management.** Requests run on a versioned definition with ordered approval steps; the active approver is resolved from configuration and organisation; approvers approve or reject with a reason; every decision is recorded; finished requests are immutable; HR monitors requests within their scope. | Must | US-014, US-015, US-016, US-017, US-018, US-019 |
| FR-006 | **Notification.** In-app notifications are produced when a request is created, when an approver receives a task, and when a requester's status changes; history is retained; users can mark notifications read. | Must | US-027, US-028 |
| FR-007 | **Audit logging.** Authentication events, employee data changes, role and permission changes, approval decisions and workflow configuration changes produce audit events; audit records cannot be edited or deleted through the application. | Must | US-025, US-026 |
| FR-008 | **Dashboard and reporting.** HR sees active headcount and headcount by department; HR sees request counts by status; managers see their pending approvals; auditors see history within their scope. | Must | US-029, US-030, US-031 |

## 5. Scope boundaries

### 5.1 In scope

Identity and access, organisation, employee records, workflow with versioned definitions, leave as reference request type, audit events, in-app notification, role-aware dashboard.

### 5.2 Out of scope

Payroll and payslips, attendance and time tracking, recruitment, performance management, native mobile, SSO/SAML, SCIM provisioning, compliance certification, external integrations beyond the demo, analytics beyond operational counts.

### 5.3 Deferred, not refused

Approval delegation for absent approvers, workflow conditions beyond ordered steps, file attachments on requests, email delivery of notifications, multi-language UI.

## 6. Business rules

Canonical definitions live in [Business Rules](business-rules.md) (BR-001 – BR-031). This PRD links to them and does not restate them.

Three rules are load-bearing and appear in every design discussion:

- BR-005 — a request is only served with a validated tenant context.
- BR-020 — a finished request cannot be modified.
- BR-028 — a leave balance is changed by exactly one transaction per approval.

## 7. Non-functional requirements

Canonical definitions live in [Non-Functional Requirements](non-functional-requirements.md) (NFR-001 – NFR-012). Summary: P95 < 500 ms on main endpoints under the stated dataset, Argon2id password hashing, central tenant enforcement, transactional integrity for approval and balance operations, structured logs with correlation id, keyboard-accessible UI.

## 8. Primary workflows

| Workflow | Actors | Terminal outcome |
|---|---|---|
| Onboarding | HR → employee | Employee active with an audited record |
| Data change | Employee → manager → HR | Sensitive field updated after approval, history retained |
| Leave request | Employee → manager (→ HR) | Balance debited exactly once, calendar updated |

Detailed flows are in [Use Cases](use-cases.md) (UC-001 – UC-005).

## 9. Success criteria

The MVP is successful when, in one environment and one scripted journey:

1. Three tenants exist and cross-tenant access is rejected (MET-03).
2. An employee is onboarded to active status with audit events (MET-04).
3. A sensitive data change requires approval and is rejected without one.
4. A leave request is approved and the balance changes exactly once (MET-01, MET-07).
5. An auditor reconstructs the chain from audit events (MET-05).
6. P95 stays under 500 ms on the seeded dataset (MET-06).

## 10. Decisions this document depends on

| Decision | Effect on requirements |
|---|---|
| DEC-003 three workflows | Defines FR-005 scope |
| DEC-004 modular monolith | Shapes NFR-007 and the deployment model |
| DEC-006 workflow versioning | Forces FR-005 "finished requests immutable" and BR-020 |
| DEC-008 append-only leave transactions | Forces BR-028 and the balance data model |
| DEC-009 engineering-goal metrics | Forces the wording of every target |

## Completion Criteria

- [x] Every requirement is testable and has a story.
- [x] Business rules are separated, not restated.
- [x] Scope boundaries include deferrals, not only exclusions.
- [x] Success criteria are demonstrable without reading other documents.
- [x] Decisions behind requirements are cited.
