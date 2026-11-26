---
id: PEOPLEOS-PKG-enterprise-change-management-and-training
title: Change Management and Training — PeopleOS
domain: package-enterprise
tier: package
status: draft
version: 1.0.0
owner: product-manager
contributors: [business-owner, hr-or-training-lead, support-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [persona, release-plan, communication-plan]
feeds: [launch-and-support-plan, uat-plan, operational-readiness, post-launch-review]
applies_to: [enterprise]
---

# Change Management and Training — PeopleOS

> Written for this repository. The source session described HR workflows but not how staff adopt a new system. This document describes what adoption would require when PeopleOS is introduced to a real organisation; in the portfolio artifact the "users" are role-players, so the training plan is a template, not a delivered programme.

## 1. Impact assessment

| Stakeholder group | Current way of working | What changes | Degree (H/M/L) | Likely concerns | Benefit to them |
|---|---|---|---|---|---|
| HR administrators (PER-02) | Spreadsheets and email approvals | Maintain records and workflows in one system | High | Learning curve; fear of rigid processes | One source of truth; audit trail |
| Department managers (PER-03) | Approvals in email | Approve via pending-approvals queue | Medium | Another tool to check | Clear queue; no lost requests |
| Employees (PER-04) | Ask HR for changes | Submit change/leave requests themselves | Medium | Trust the approval path | Self-service; visible status |
| Internal auditor (PER-05) | Manual evidence gathering | Read audit log | Low | — | Fast, tamper-evident evidence |
| System admin (PER-01) | — | Manage tenants, roles, users | Medium | Access-control setup | Central control |

## 2. Change strategy

| Topic | Decision |
|---|---|
| Case for change | Replace scattered approvals and manual recordkeeping with one audited platform |
| Sponsor | HR leadership |
| Champions | One HR super-user and one manager per department |
| Rollout approach | Pilot with one department → phased waves |
| Parallel running | Run old and new for one cycle, then retire the old path on a fixed date |
| Process changes | Formal approval steps replace email sign-off; sensitive-field changes must go through a request |

## 3. Training plan

| Audience | Learning objective | Method | Duration | Timing | Success check |
|---|---|---|---|---|---|
| HR admins | Create/update employee, configure a workflow | Hands-on workshop + quick guide | 2 h | 2 weeks before go-live | Complete UC-001 and UC-004 unaided |
| Managers | Approve and reject from the queue | Short workshop | 45 min | 1 week before | Approve a seeded request |
| Employees | Submit a change and a leave request | Job aid + video | 20 min | At go-live | Submit one request |
| Auditors | Read the audit log | Guide | 30 min | Before go-live | Reconstruct one chain |

**Materials and environment:** seeded demo with synthetic data; quick-reference guides; short videos; FAQ. Updated each release.

## 4. Communication timeline

| When | Message | Audience | Channel | Owner |
|---|---|---|---|---|
| T–6 weeks | What is changing and why | All affected | Email + town hall | Sponsor |
| T–2 weeks | Training schedule | Affected groups | Email | PM |
| T–0 | Go-live and where to get help | All | Email + in-app | PM |
| T+2 weeks | Early results and fixes | All | Email | PM |

## 5. Support during transition

| Item | Plan |
|---|---|
| Hypercare | Super-users on call for the first two weeks |
| Help channel | Support inbox; response within one business day |
| Known issues | Maintained list shared at go-live |
| Feedback loop | Weekly check-in with champions; route to [User Feedback Plan](../10-analytics/user-feedback-plan.md) |

## 6. Adoption measurement

| Measure | Target | Source | Review |
|---|---|---|---|
| Eligible employees submitting requests online | ≥ 80% by month 2 | EVT-006, EVT-009 | Monthly |
| Approvals done in-system vs email | ≥ 90% by month 2 | EVT-007 | Monthly |
| Training completion | 100% of affected staff | Attendance record | At go-live |
| Support contacts per user (declining) | Down month over month | Support log | Monthly |

## 7. Resistance and risks

| Risk | Early signal | Response |
|---|---|---|
| Users keep emailing approvals | Low in-system approval rate | Leader reinforcement; retire the email path on the fixed date |
| Managers ignore the queue | Growing pending age (MON-006 analogue) | Reminder notifications; escalation rule |

## Completion Criteria

- [x] Each affected group has a defined impact, concerns and benefits.
- [x] A rollout approach with cut-over and fallback is described.
- [x] Training objectives, methods, timing and success checks exist for every audience.
- [x] Communication and hypercare plans are scheduled.
- [x] Adoption is measured and fed into the post-launch review.
- [x] The portfolio-artifact reality is stated (training is a template, not delivered).
