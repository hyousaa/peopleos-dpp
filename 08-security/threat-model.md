---
id: PEOPLEOS-08-threat-model
title: Threat Model — PeopleOS
domain: 08-security
tier: recommended
status: approved
version: 1.0.0
owner: security-lead
contributors: [architect, engineering-lead, product-manager]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [architecture-overview, data-classification]
feeds: [security-requirements, security-test-plan, risk-register, authentication-authorization, test-strategy]
applies_to: [enterprise, web]
---

# Threat Model — PeopleOS

> Written for this repository. The source session named security as a design principle but did not model threats; the catalogue below applies STRIDE-style thinking to the modular monolith described in the [Architecture Overview](../05-architecture/architecture-overview.md).

## 1. Scope and assumptions

| | |
|---|---|
| **System / feature in scope** | Web client, REST API, Go service, PostgreSQL (all modules) |
| **Out of scope** | Hosting provider physical and hypervisor layer; browser internals |
| **Assumptions** | The host is patched and access-controlled (see [Assumption Map](../01-discovery/assumption-map.md)); no real production data exists (portfolio artifact); one environment |
| **Version of design analysed** | Architecture Overview v1.0.0 |
| **Participants and date** | Security lead, engineer, architect — 2026-11-26 |

## 2. Assets

| Asset | Why it matters | Classification | Owner |
|---|---|---|---|
| Employee personal data | Privacy harm; legal exposure | Confidential | Product |
| Employee record integrity | The system of record must be trustworthy | Confidential | Product |
| Leave balances and transactions | Financial-equivalent correctness | Confidential | Product |
| Credentials and session tokens | Gate to all data | Restricted | Engineering |
| Approval history and audit logs | Evidence for accountability | Confidential (append-only) | Engineering |
| Availability of the platform | HR operations depend on it | — | Engineering |

## 3. Data flow and trust boundaries

```mermaid
flowchart LR
  subgraph Internet[Untrusted: browser]
    U[User]
  end
  subgraph Platform[Trusted: single demo host]
    API[API + middleware chain]
    SVC[Domain services]
    DB[(PostgreSQL)]
  end
  U -->|1 HTTPS session| API
  API -->|2 tenant-scoped calls| SVC
  SVC -->|3 SQL| DB
```

| Flow | From → To | Data | Boundary crossed | Protection |
|---|---|---|---|---|
| 1 | Browser → API | Credentials, session cookie, request payloads | Internet → platform | TLS; HttpOnly/Secure/SameSite cookie; server-side validation |
| 2 | API → services | Tenant context, actor, payload | Middleware → domain | Tenant from session only; authorisation before the handler |
| 3 | Services → DB | SQL with tenant predicate | Service → data store | Parameterised queries; least-privilege DB role; append-only audit privileges |

## 4. Threat catalog

| ID | Element / flow | Category | Threat (who does what, to get what) | Likelihood | Impact | Decision | Mitigation (SR / design) | Residual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TH-01 | Flow 1 | Spoofing | Attacker brute-forces or replays credentials to impersonate a user | M | H | Mitigate | SR-001; Argon2id, lockout, session-fixation defence | Low | Open |
| TH-02 | Flow 2 | Elevation of privilege | Caller forges `tenant_id` or a permission string to act across tenants | M | H | Mitigate | SR-001, SR-002; tenant from session, permission-catalogue validation | Low | Open |
| TH-03 | Flow 3 | Information disclosure | A repository query omits the tenant filter and returns another tenant's rows | L | H | Mitigate | SR-002; ADR-0003 double enforcement; isolation suite | Low | Open |
| TH-04 | Flow 1 | Tampering | Injection via request payloads reaches SQL or rendered output | M | H | Mitigate | SR-005; parameterised queries, output encoding, server-side validation | Low | Open |
| TH-05 | Flow 1 | Denial of service | Scripted requests exhaust connections or lock up the single host | M | M | Reduce | SR-006; rate limiting on auth and write endpoints | Medium | Open |
| TH-06 | Flow 1 | Spoofing / session | A stolen or fixed session token is reused to hijack a session | L | H | Mitigate | SR-001; new token on login, revocation on deactivation | Low | Open |
| TH-07 | Flow 2 | Repudiation | A user changes sensitive data and denies it because audit is missing or editable | M | H | Mitigate | SR-007; same-transaction append-only audit; no UPDATE/DELETE at DB | Low | Open |
| TH-08 | Repo / config | Information disclosure | Secrets (DB password, session key) leak via source or environment config | M | H | Mitigate | SR-004; secrets out of source, secrets scan in CI | Low | Open |

**Category prompts:** *S* pretending to be someone else · *T* changing data or code without permission · *R* denying an action when no evidence exists · *I* exposing data to those not entitled · *D* making the service unavailable · *E* gaining capabilities not granted.
**Decision options:** Mitigate · Avoid · Transfer · Accept (with owner and review date).

## 5. Residual risk and hand-offs

| Threat | Residual | Risk ID | Accepted by / date |
|---|---|---|---|
| TH-05 | Medium — no WAF at MVP | RISK-04 (adjacent availability concern) | Product, open |
| TH-08 | Low | RISK-11 | Product, open |

Hand-offs: requirements go to [Security Requirements](security-requirements.md); test ideas to the [Security Test Plan](../07-quality/security-test-plan.md); accepted or unresolved threats to the [Risk Register](../06-project-mgmt/risk-register.md).

## 6. Review log

| Date | Trigger | Changes | Reviewer |
|---|---|---|---|
| 2026-11-26 | Initial model for MVP | First catalogue of TH-01 – TH-08 | Security lead |

## Completion Criteria

- [x] Scope, assumptions and the design version analysed are stated.
- [x] Assets are identified and classified; trust boundaries are drawn.
- [x] Every boundary-crossing flow is examined across threat categories.
- [x] Each threat has a decision, an owner and a mitigation that traces to an `SR-` requirement.
- [x] Residual and accepted risks are handed to the Risk Register.
- [x] A review trigger exists.
