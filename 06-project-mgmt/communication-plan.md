---
id: PEOPLEOS-06-communication-plan
title: Communication Plan — PeopleOS
domain: 06-project-mgmt
tier: optional
status: draft
version: 0.1.0
owner: product-manager
contributors: []
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [project-charter]
feeds: [working-agreements]
applies_to: [enterprise, web]
---

# Communication Plan — PeopleOS

> A solo project has no team communication. This document exists because the artifact does have an audience — reviewers, interviewers, and the future maintainer — and they need to know where truth lives.

## 1. Audiences and channels

| Audience | What they need | Where they get it |
|---|---|---|
| Reviewer / interviewer | What was built and why, in ten minutes | `README.md`, then the demo script |
| Future maintainer (probably the same person in six months) | Why a decision was made | Decision log, ADRs |
| Curious engineer | How the pieces fit | Architecture overview, component design |
| Nobody | Status updates | Not published; there is no stakeholder to update |

## 2. Channel discipline

| Channel | Use | Never |
|---|---|---|
| Repository documents | Durable decisions and specifications | Ephemeral status |
| Commit messages | Why a change exists | Restating the diff |
| Decision log | Product and process choices | Technical detail that belongs in an ADR |
| Code comments | Non-obvious constraint or workaround | Explaining what the code does |

## 3. Repository as the single source

If a decision is not in the repository, it did not happen. This is a deliberate rule for a solo project, where the alternative is tacit knowledge that evaporates.

## 4. What is deliberately absent

Standups, status reports, escalation paths, stakeholder maps, release announcements. Adding them would produce documents nobody reads, which is worse than having none.

## Completion Criteria

- [x] Audiences are real, including "nobody".
- [x] Each channel has a prohibition, not just a purpose.
- [x] The single-source rule is stated.
- [x] Absent artefacts are listed with a reason.
