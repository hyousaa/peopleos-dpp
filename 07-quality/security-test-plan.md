---
id: PEOPLEOS-07-security-test-plan
title: Security Test Plan — PeopleOS
domain: 07-quality
tier: optional
status: draft
version: 1.0.0
owner: security-lead
contributors: [qa-lead, engineering-lead, operations-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [security-requirements, threat-model, test-strategy]
feeds: [test-plan, release-plan, risk-register, operational-readiness]
applies_to: [enterprise, web]
---

# Security Test Plan — PeopleOS

> Written for this repository. The source session called for "OWASP-oriented tests" targeting access control; this plan turns that into scoped checks tied to the security requirements and threat model.

## 1. Scope

| Item | In scope | Out of scope (and why) |
|---|---|---|
| Applications and APIs | Web client, REST API (`/api/v1`) | Third-party provider internals — none at MVP |
| Environments | Demo environment (the only one) | No production environment exists |
| Components from threat model | TH-01 – TH-08 elements | Physical layer — assumed hosted and out of scope (ASM) |
| Data | Synthetic only | Real personal data does not exist in this project |

## 2. Test objectives and sources

| Objective | Source requirement / threat | Verified by |
|---|---|---|
| Authentication cannot be bypassed or brute-forced | SR-001, TH-01 | Dynamic test, manual review |
| Users cannot reach other tenants' data | SR-002, TH-02, TH-03 | Authorisation tests, TS-040 |
| Passwords are not recoverable | NFR-001, SR-003 | TS-020, inspection |
| Input is validated and output encoded | SR-005, TH-04 | Automated and manual tests |
| Session handling resists fixation and hijack | SR-001, TH-06 | Manual review |
| Audit events resist tampering | SR-007, TH-07 | TS-013, privilege inspection |
| Secrets are not in source or logs | SR-004, TH-08 | Secrets scan |

## 3. Test types

| Type | What it does | When | Who | Output |
|---|---|---|---|---|
| Design / threat-model review | Confirm each TH has a mitigation | Before build, on change | Security + Eng | Review notes |
| Code review (security focus) | Insecure patterns, tenant predicate presence | Per change | Developer + self-review | Findings |
| Static analysis | Automated source checks | Every change | CI | Report |
| Dependency and licence scan | Known vulnerable components | Every change | CI | Report |
| Secrets scanning | Credentials in code/config | Every change | CI | Report |
| Dynamic analysis | Automated tests against the running system | Per release | QA | Report |
| Authorisation and business-logic testing | Role/ownership checks, workflow abuse | Per release | QA / Security | Scenarios, results |
| Configuration review | Hardening, exposure, access | Per release | Ops / Security | Checklist |

Penetration testing by a qualified external tester is **not** planned for this portfolio artifact; if the product were real, it would be required before launch of a multi-tenant HR system.

## 4. Coverage checklist (OWASP-oriented)

| Weakness area | Relevant? | Test(s) | Result |
|---|---|---|---|
| Broken access control / object-level authorisation | Yes | TS-002, TS-011, TS-040 | Pending |
| Authentication and session management | Yes | TS-004, session review | Pending |
| Injection and unsafe input handling | Yes | API negative suite | Pending |
| Security misconfiguration | Yes | Config review | Pending |
| Vulnerable and outdated components | Yes | Dependency scan | Pending |
| Cryptographic failures and data exposure | Yes | TS-020, inspection | Pending |
| Logging and monitoring gaps | Yes | TS-013, MON rules | Pending |
| Server-side request and unsafe external calls | Low (no outbound calls at MVP) | Review | N/A |
| API-specific: excessive data exposure, missing rate limits, mass assignment | Yes | API tests, field allow-list review | Pending |

Adopt a named, current edition of the list and record its version and date here when testing begins: [ ].

## 5. Rules of engagement and authorization

| Item | Detail |
|---|---|
| Authorization | Product owner authorises testing; the demo host is isolated and disposable |
| Testers | Solo developer acting under the security-lead role |
| Allowed techniques and windows | Non-destructive tests against seeded data |
| Prohibited | No denial-of-service on shared infrastructure; no data destruction; no tests against third-party services |
| Data handling | Synthetic only; evidence stored in the repository without secrets |
| Stop conditions | Stop and record if a test reveals a real tenant cross-leak |

## 6. Findings management

| Severity | Definition | Target response |
|---|---|---|
| Critical | Exploitable now with serious impact (tenant leak, auth bypass) | Block release; fix immediately |
| High | Likely exploitable; significant impact | Fix before release unless accepted in writing |
| Medium | Limited exploitability or impact | Schedule fix |
| Low / informational | Hardening advice | Backlog |

Each finding: ID, description, evidence, component, severity, recommended fix, owner, status, retest result. High residual risks go to the [Risk Register](../06-project-mgmt/risk-register.md).

## 7. Retest and release criteria

| Gate | Criteria |
|---|---|
| Ready to release | No open Critical findings; High fixed or accepted; critical fixes retested; isolation suite 100% (MET-03) |
| Ongoing | Scheduled scans each release; re-test after major changes to auth or tenant handling |

## 8. Schedule and responsibilities

| Activity | Owner | Milestone |
|---|---|---|
| Threat-model review | Security lead | M2 |
| Authorisation test suite | QA + Dev | M3, M5 |
| Full security pass | Security lead | M7 |
| Retest after fixes | Security lead | M8 |

## Completion Criteria

- [x] Scope names components, environments and exclusions, with reasons.
- [x] Each objective traces to a security requirement or threat.
- [x] Test types, owners and timing are defined; no penetration test is falsely claimed.
- [x] Rules of engagement exist before any active testing.
- [x] The weakness checklist is OWASP-oriented and will be named with its version when run.
- [x] Severity scale, finding workflow, retest and release criteria are agreed.
