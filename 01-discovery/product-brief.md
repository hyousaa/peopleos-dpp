---
id: PEOPLEOS-01-product-brief
title: Product Brief — PeopleOS
domain: 01-discovery
tier: mandatory
status: approved
version: 1.0.0
owner: product-manager
contributors: [business-analyst]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [glossary]
feeds: [vision-and-value-proposition, goals-and-metrics, prd, persona]
applies_to: [enterprise, web]
---

# Product Brief — PeopleOS

## 1. One-line description

PeopleOS is an enterprise HR operations platform for organisations with 500+ employees, built around configurable, auditable approval workflows rather than around module count.

## 2. Problem

At enterprise scale, HR administration stops being a records problem and becomes a coordination problem. Employee data lives in several places, approvals run through email and chat, every department invents its own procedure, and nobody can reconstruct who approved what after the fact.

| Problem | Business impact |
|---|---|
| Employee data scattered across files, spreadsheets and chat | Conflicting records, expensive reconciliation, no reliable source of truth |
| Approvals handled by email or chat | No status visibility, no SLA, no evidence of who decided |
| Workflows not standardised across departments | Same request type behaves differently per unit; impossible to audit consistently |
| No central audit trail | Internal audit becomes manual archaeology |
| Employee data changes handled manually | Administrative error on identity, salary, employment status |
| Onboarding not integrated | Unclear ownership between HR, manager and IT |

**Core problem:** an enterprise needs one system to hold employee data and execute HR operational workflows with consistent access control, ordered approval and a permanent activity record.

## 3. Proposed solution

One platform with three workflow patterns covering the range of HR operations:

1. **Employee onboarding** — creates an entity.
2. **Employee data change** — changes sensitive fields behind approval.
3. **Employee administrative request** — leave as the reference case, requires validation then ordered approval.

Every request runs on a versioned workflow definition, resolves approvers from the organisation tree, records each decision immutably, and produces audit events for every sensitive change.

## 4. Who it is for

| | |
|---|---|
| **Primary segment** | Enterprise, 500+ employees |
| **First buyer** | HR operations lead or HRIS owner in an organisation with several departments and formal approval procedures |
| **Primary daily user** | HR administrator |
| **Others** | System administrator, department manager, employee, internal auditor |

## 5. Evidence status

This brief is a **hypothesis** derived from a product planning session, not from customer research. No interviews, no process mapping and no validated requirement set exists yet.

| Claim | Status | How to validate |
|---|---|---|
| Approval cycles are a real bottleneck | Unvalidated | Interview 3–5 HR administrators and managers |
| Departments run divergent procedures | Unvalidated | Map 3 current HR processes AS-IS |
| Audit reconstruction is manual | Unvalidated | Interview one internal auditor |
| Enterprises would buy a workflow-first HRIS instead of an all-in-one suite | Unvalidated | Compare against 3 incumbents on workflow depth, not feature list |

Planned validation is described in [User Research](user-research.md).

## 6. Why this can win

Competing on module count means losing to established suites. PeopleOS competes on the depth of one thing: the lifecycle of an approval — how it is configured, resolved, escalated, versioned and audited. That depth is also where the engineering evidence lives for a portfolio audience.

## 7. Success in one sentence

An HR administrator can take a new hire from record creation to an active, audited employee account, and an employee can submit a leave request that a manager approves with the balance updated exactly once — all traceable afterwards.

## Completion Criteria

- [x] The problem is stated in terms of the customer, not the product.
- [x] The segment is specific enough to name a first customer.
- [x] Evidence status is honest; hypotheses are labelled.
- [x] Success is observable without reading the rest of the document set.
