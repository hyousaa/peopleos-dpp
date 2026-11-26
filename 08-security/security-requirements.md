---
id: PEOPLEOS-08-security-requirements
title: Security Requirements — PeopleOS
domain: 08-security
tier: recommended
status: approved
version: 1.0.0
owner: security-lead
contributors: [engineering-lead, product-manager, qa-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [non-functional-requirements, architecture-overview]
feeds: [authentication-authorization, threat-model, security-test-plan, test-strategy, access-control-matrix, compliance-assessment]
applies_to: [enterprise, web]
---

# Security Requirements — PeopleOS

> Written for this repository. The source session required Argon2id hashing, tenant isolation and audit integrity; those are expanded here into verifiable `SR-` requirements, derived from the [Threat Model](threat-model.md).

## 1. Security objectives

1. **Confidentiality of employee data** — no user or tenant reads another tenant's people data.
2. **Integrity of records and approvals** — only authorised, authenticated actors change data, and only through the approval path.
3. **Accountability** — every sensitive action is attributable and tamper-evident.
4. **Availability** — the demo platform resists casual abuse; it does not claim high availability.

## 2. Requirement catalog

**Priority:** Must / Should / May · **Verification:** Test (T), Inspection (I), Analysis (A), Monitoring (M).

| ID | Area | Requirement | Source | Priority | Verification | Status |
|---|---|---|---|---|---|---|
| SR-001 | Identity and access | Every non-public API operation authenticates the caller and checks authorisation before returning data; sessions are server-side with a new token on login and revocation on deactivation | TH-01, TH-06; NFR-002 | Must | T | Proposed |
| SR-002 | Isolation | Access to another tenant's records is denied even with a valid session; the tenant is derived from the session, never from client input | TH-02, TH-03; BR-005 | Must | T | Proposed |
| SR-003 | Data protection | Data is encrypted in transit (TLS); password material is stored only as Argon2id hashes with a per-user salt and recorded parameters | TH-01; NFR-001 | Must | I, T | Proposed |
| SR-004 | Secrets | Secrets are absent from source control and documents; they are held in environment configuration and scanned for in CI | TH-08 | Must | I, M | Proposed |
| SR-005 | Input handling | All external input is validated on the server; SQL is parameterised; output is encoded for its context | TH-04 | Must | T | Proposed |
| SR-006 | Abuse protection | Authentication and write endpoints are rate-limited to limit scripted abuse | TH-05 | Should | T, M | Proposed |
| SR-007 | Logging and audit | Authentication events, role and permission changes, data changes and approval decisions are written to an append-only audit log in the same transaction, protected from alteration at the database privilege level | TH-07; NFR-010 | Must | I, T | Proposed |
| SR-008 | Vulnerability management | Dependencies are scanned on every build; Critical findings are fixed or formally accepted before release | RISK-07 | Must | M | Proposed |

## 3. Area checklist

| Area | Prompts | Written / N/A |
|---|---|---|
| Identity and access | Authentication strength, session handling, least privilege, default deny — see [Authentication & Authorization](../05-architecture/authentication-authorization.md) and [Access Control Matrix](access-control-matrix.md) | Written (SR-001, SR-002) |
| Data protection | Classification-based handling ([Data Classification](data-classification.md)), encryption, masking | Written (SR-003) |
| Input and output handling | Validation, encoding, injection classes | Written (SR-005) |
| Secure development | Code review, branch protection, secrets scanning, dependency policy | Written (SR-004, SR-008) |
| Third parties | Vendor assessment; none at MVP beyond optional SMTP | N/A for MVP |
| Logging, monitoring and audit | What is logged, protection, alerting — see [Observability Strategy](../09-release-ops/observability-strategy.md) | Written (SR-007) |
| Vulnerability and patch management | Scanning cadence, response times | Written (SR-008) |
| Infrastructure and configuration | Hardening, environment separation | Partly; single environment, see [Environment Strategy](../09-release-ops/environment-strategy.md) |
| Resilience and abuse | Rate limiting, denial-of-service posture | Written (SR-006) |
| Incident response | Detection, roles, communication — see [Incident Management](../09-release-ops/incident-management.md) | Written there |
| Privacy | Personal-data handling — see [Privacy Requirements](privacy-requirements.md) | Written there |

## 4. Exceptions and accepted risk

| ID | Requirement affected | Reason | Compensating control | Approved by / expiry | Risk ID |
|---|---|---|---|---|---|
| EX-01 | SR-006 | No WAF or edge rate limiter at MVP; single host | Per-account and per-IP throttling in application; lockout on auth | Product / open | RISK-04 |
| EX-02 | SR-003 (at rest) | No managed-KMS encryption claimed for the demo DB volume | Host disk encryption assumed; recorded as unverified | Product / open | RISK-11 |

Every exception has an expiry and a Risk Register entry.

## 5. Traceability

| SR | Threat | NFR | Design | Scenario |
|---|---|---|---|---|
| SR-001 | TH-01, TH-06 | NFR-002 | ADR-0002, authentication-authorization | TS-004, TS-011, TS-040 |
| SR-002 | TH-02, TH-03 | NFR-003 | ADR-0003 | TS-002, TS-003, TS-040 |
| SR-003 | TH-01 | NFR-001 | authentication-authorization | TS-020 |
| SR-004 | TH-08 | — | technology-stack | Secrets scan (CI) |
| SR-005 | TH-04 | — | api-specification | API negative suite |
| SR-006 | TH-05 | — | architecture-overview | Rate-limit test |
| SR-007 | TH-07 | NFR-010 | ADR-0005 | TS-013 |
| SR-008 | RISK-07 | — | technology-stack | Dependency scan (CI) |

## Completion Criteria

- [x] Every checklist area has a requirement or a recorded reason it does not apply.
- [x] Each `SR-` requirement is verifiable, with a priority and verification method.
- [x] Requirements derived from threats cite the `TH-` ID; each Must threat mitigation has an `SR-`.
- [x] Exceptions have compensating controls, expiry dates and linked risks.
- [x] No unassessed conformance or certification is claimed.
- [x] The NFR summary and this document are consistent.
