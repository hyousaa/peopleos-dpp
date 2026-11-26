---
id: PEOPLEOS-09-incident-management
title: Incident Management — PeopleOS
domain: 09-release-ops
tier: recommended
status: draft
version: 1.0.0
owner: operations-lead
contributors: [engineering-lead, product-manager, security-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [observability-strategy, operational-readiness]
feeds: [operational-readiness, maintenance-plan, post-launch-review, risk-register]
applies_to: [enterprise, web]
---

# Incident Management — PeopleOS

> Written for this repository. The source session listed operational risks but no incident process. Because the product has a single operator and no real users, the severity targets below are deliberately modest and honest.

## 1. Definitions and severity

| Severity | Definition | Example | Response target | Update cadence |
|---|---|---|---|---|
| SEV1 | Core function unavailable or data integrity at risk | Approval produces a double decision; tenant leak; API down | Immediate (solo on-call) | Every 30 min |
| SEV2 | Major function degraded; workaround exists | Dashboard slow; notifications backlogged | Within 4 hours | Daily |
| SEV3 | Minor impact | Cosmetic error | Next business day | As needed |

These targets fit a single operator; no 24/7 rota is claimed.

## 2. Roles

| Role | Responsibility | Primary | Backup |
|---|---|---|---|
| Incident commander | Coordinates, decides, tracks timeline | Engineering lead | Product manager |
| Technical lead | Diagnoses and fixes | Engineering lead | — |
| Communications | Updates reviewers/stakeholders | Product manager | — |

One person may hold several roles in a portfolio artifact; the roles are named so the hand-off is clear if more people join.

## 3. Response process

```mermaid
flowchart LR
  D[Detect: alert or report] --> T[Triage: severity]
  T --> M[Mitigate: restore service]
  M --> C[Communicate]
  M --> R[Resolve and verify]
  R --> P[Postmortem within 5 days]
  P --> A[Track corrective actions]
```

| Phase | Actions |
|---|---|
| Detect | Alerts (MON-001 – MON-006), smoke test failure |
| Triage | Assign severity; open an incident record |
| Mitigate | Rollback, restore snapshot, disable feature; record each change |
| Communicate | Update reviewers/demo audience |
| Resolve | Confirm recovery through SLIs; close |
| Learn | Blameless postmortem for SEV1/SEV2 |

## 4. Communication

| Audience | Channel | Template message | Owner |
|---|---|---|---|
| Reviewers / demo audience | Repo issue + note | "We are investigating…; impact…; next update at…" | PM |
| Engineering | Internal notes | Timeline of changes | Eng |

## 5. Postmortem template (blameless)

| Section | Content |
|---|---|
| Summary | What happened, impact, duration |
| Timeline | Detection → resolution (UTC) |
| Impact | Users (none live), data, SLO consumption |
| Root cause and contributing factors | Systems and process, not individuals |
| What went well / poorly / luck | |
| Corrective actions | Action, owner, due date, linked RISK-/ticket |

## 6. Security incidents and personal-data breaches

Because no real personal data exists in the demo, a data breach in the legal sense cannot occur here. For a real deployment, containment, evidence preservation, affected-data assessment and **legal notification duties and deadlines must be determined with qualified advice** — that is an open question in [Privacy Requirements](../08-security/privacy-requirements.md), not a settled procedure.

## 7. Contacts and tools

Solo operator; alert channel is the observability stack. No vendor support contracts exist at MVP.

## Completion Criteria

- [x] Severity levels are defined by impact with realistic, single-operator targets.
- [x] Roles are assigned; the solo constraint is stated.
- [x] Communication paths and templates exist.
- [x] A blameless postmortem process with tracked actions is defined.
- [x] Security/breach handling is framed as an open legal question, not a claim.
- [x] The plan is simple enough to be tested by a tabletop exercise.
