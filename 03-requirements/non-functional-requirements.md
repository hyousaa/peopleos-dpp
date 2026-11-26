---
id: PEOPLEOS-03-non-functional-requirements
title: Non-Functional Requirements — PeopleOS
domain: 03-requirements
tier: mandatory
status: approved
version: 1.0.0
owner: architect
contributors: [qa-lead, security-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [prd, goals-and-metrics]
feeds: [architecture-overview, test-strategy, performance-test-plan, security-test-plan, observability-strategy]
applies_to: [enterprise, web]
---

# Non-Functional Requirements — PeopleOS

Each requirement states the quality, the measurable target and how it is verified. Targets apply to the seeded test dataset (10k employees, 3 tenants) unless stated otherwise.

## 1. Register

| ID | Category | Requirement | Target | Verified by |
|---|---|---|---|---|
| NFR-001 | Security | Passwords are stored only as Argon2id hashes with per-user salt | No reversible form anywhere | TS-020, security review |
| NFR-002 | Security | Every request is authorised server-side against role and scope | 100% of endpoints covered | TS-011, API suite |
| NFR-003 | Isolation | Tenant context is derived from the session, never from client input | 100% of business endpoints | TS-001 – TS-003 |
| NFR-004 | Performance | P95 latency for main endpoints | < 500 ms | Load test at 50 rps sustained |
| NFR-005 | Reliability | Approval and balance operations run in a single database transaction | No partial commit observed | TS-010, TS-017 |
| NFR-006 | Integrity | Concurrent approval of one task produces exactly one decision | 100% of runs | TS-010 |
| NFR-007 | Scalability | API tier is stateless; session state is external | Horizontal scaling needs no code change | Architecture review, ADR-0002 |
| NFR-008 | Maintainability | One module owns one domain; no shared god-service package | Module boundaries enforced in review | ADR-0001 |
| NFR-009 | Observability | Structured JSON logs with request correlation id and tenant id | Every request logged | MON-001, MON-002 |
| NFR-010 | Auditability | Audit events are append-only at the database privilege level | Application role has no UPDATE/DELETE on audit table | MON-005, TS-013 |
| NFR-011 | Accessibility | Core journeys are keyboard operable with visible focus; semantic landmarks | WCAG 2.2 AA intent for the five critical journeys | Manual review, accessibility checklist |
| NFR-012 | Compatibility | Responsive down to 360 px width; supported on current Chrome, Firefox, Safari, Edge | No horizontal scrolling on core screens | Manual matrix, Playwright viewports |

## 2. Targets explicitly not claimed

| Quality | Why it is not claimed |
|---|---|
| High availability (99.9%+) | Single-node demo deployment; no redundancy |
| Disaster recovery with RPO/RTO guarantees | Backup exists, restore is untested until M8 |
| Compliance certification (ISO 27001, SOC 2) | Audit logging is not certification; claiming it would be false |
| Enterprise SSO and SCIM readiness | Deferred by DEC-010 |
| Sub-100 ms latency | Not needed for the product's workflows |

## 3. Verification plan

| Requirement group | Where it is verified |
|---|---|
| NFR-001, NFR-002 | [Security Test Plan](../07-quality/security-test-plan.md) |
| NFR-003 | Isolation suite, [Test Scenarios](../07-quality/test-scenarios.md) TS-001 – TS-003 |
| NFR-004, NFR-007 | [Performance Test Plan](../07-quality/performance-test-plan.md) |
| NFR-005, NFR-006 | TS-010, TS-017 |
| NFR-009, NFR-010 | [Observability Strategy](../09-release-ops/observability-strategy.md) MON-001 – MON-006 |
| NFR-011, NFR-012 | [Accessibility and Responsive](../04-ux-ui/accessibility-and-responsive.md) |

## 4. Trade-offs accepted

1. **Consistency over speed.** Approval and balance operations take a transaction and a lock; throughput is secondary.
2. **Simplicity over elasticity.** A monolith is easier to operate than the load requires.
3. **Testability over convenience.** Tenant enforcement lives in middleware *and* repository, which duplicates a check on purpose.

## Completion Criteria

- [x] Every requirement has a measurable target.
- [x] Every requirement names its verification.
- [x] Unclaimed qualities are listed, so absence is not read as oversight.
- [x] Trade-offs are explicit.
