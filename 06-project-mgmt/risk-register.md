---
id: PEOPLEOS-06-risk-register
title: Risk Register — PeopleOS
domain: 06-project-mgmt
tier: mandatory
status: approved
version: 1.0.0
owner: product-manager
contributors: [architect, qa-lead, security-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [project-charter, assumption-map, mvp-and-prioritization]
feeds: [milestone-plan, release-plan, planning-readiness-review]
applies_to: [enterprise, web]
---

# Risk Register — PeopleOS

Scored 1–5 for likelihood and impact. Any risk scored 4+ on impact has a mitigation that is already a requirement or a test, not an intention.

| ID | Risk | Likelihood | Impact | Score | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|---|
| RISK-01 | Scope creep — payroll or attendance added mid-build | 4 | 5 | 20 | Non-goals fixed in DEC-007; cut line defined; any scope change needs a decision-log entry | Product | Open |
| RISK-02 | Workflow engine overbuilt into a general expression language | 3 | 4 | 12 | ADR-0004 caps it: ordered steps, three approver rules, no conditions | Architect | Open |
| RISK-03 | Tenant data leakage through one missed query | 2 | 5 | 10 | ADR-0003 double enforcement; isolation suite in CI; repository-only data access | Architect | Open |
| RISK-04 | Approval race condition producing two decisions | 3 | 4 | 12 | Unique `(instance_id, step_order)`, optimistic lock, `Idempotency-Key`, TS-010 | Engineering lead | Open |
| RISK-05 | Leave balance corrupted by double approval | 2 | 5 | 10 | Append-only transactions, unique idempotency key, single transaction with approval, TS-017 | Engineering lead | Open |
| RISK-06 | Sensitive employee data exposed to a wider scope than intended | 2 | 5 | 10 | Scope predicates in repository; access control matrix; cross-scope test in TS-007 | Security lead | Open |
| RISK-07 | Solo project — no reviewer, blind spots persist | 5 | 3 | 15 | Decision log and ADRs written before code; self-review checklist; external review of the demo build | Product | Open |
| RISK-08 | Audit trail inconsistent with the business change | 3 | 4 | 12 | Audit written in the same transaction (AC-025.2); coverage matrix reviewed per release | Engineering lead | Open |
| RISK-09 | Tests written after the code, leaving rules unproven | 3 | 4 | 12 | Test with the vertical slice; milestone exit requires tests in CI | QA lead | Open |
| RISK-10 | Product described as production-ready, damaging credibility | 2 | 4 | 8 | Messaging rule in vision §6; every metric labelled an engineering goal | Product | Open |
| RISK-11 | Source material contains unverified claims presented as findings | 3 | 3 | 9 | Provenance note in decision log; hypothesis labels in brief and research | Product | Monitored |
| RISK-12 | Postgres single instance lost before backup restore is tested | 2 | 4 | 8 | Daily backup from M3; restore rehearsal scheduled in M8 | Engineering lead | Open |

## Review cadence

Reviewed at every milestone exit. A risk whose score rises above 15 blocks the milestone until its mitigation is demonstrated, not merely planned.

## Risks deliberately accepted

| Risk | Why accepted |
|---|---|
| No redundancy, no HA | Demo deployment; the cost is disproportionate to the purpose |
| No MFA or SSO | Out of MVP scope by DEC-010; recorded so nobody assumes otherwise |
| No compliance certification | Cannot be obtained for a portfolio artifact; claiming it would be worse than lacking it |

## Completion Criteria

- [x] Every risk has a score, an owner and a mitigation tied to an artefact.
- [x] High-impact risks have a test or a requirement, not an intention.
- [x] Accepted risks are listed rather than hidden.
- [x] A review cadence and a blocking threshold exist.
