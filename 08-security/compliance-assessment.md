---
id: PEOPLEOS-08-compliance-assessment
title: Compliance Assessment — PeopleOS
domain: 08-security
tier: optional
status: draft
version: 1.0.0
owner: compliance-lead
contributors: [legal, security-lead, product-manager, engineering-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [security-requirements, privacy-requirements]
feeds: [risk-register, release-plan, operational-readiness, data-governance, project-charter]
applies_to: [enterprise, web]
---

# Compliance Assessment — PeopleOS

> Written for this repository. This document records applicability decisions and gaps. **It does not claim any certification or compliance.** Every "Applies?" answer below is a question for a qualified reviewer, not a legal conclusion. The source session explicitly warned against implying compliance from audit logging alone; this document honours that.

## 1. Applicability screening

| Framework / regulation / standard | Why it might apply | Applies? | Decision basis and source | Confirmed by / date |
|---|---|---|---|---|
| Data-protection law (e.g. Indonesia PDP Law, EU GDPR if EU users) | Employee personal data is processed | **Unsure** — needs legal review | Product handles PD-001 – PD-008 | Pending legal |
| Accessibility standards (WCAG 2.2 AA as intent) | Internal enterprise web app | Partly — NFR-011 states intent | NFR-011 | Product / open |
| Information security management (ISO/IEC 27001) | Enterprise buyers expect a posture | **No** — not pursued for a portfolio artifact | Cannot certify | Product / open |
| Service organisation report (SOC 2) | Enterprise buyers request it | **No** — not pursued | Cannot certify | Product / open |
| Payment-card standard (PCI DSS) | Not applicable | **No** — no payment data in scope | PRD §5.2 | Product |
| Sector rules (health, finance, etc.) | Depends on customer sector | **Unsure** — depends on tenants | Not known at MVP | Pending |
| Consumer protection / e-commerce / tax | Not applicable | **No** — B2B internal tool, no transactions | PRD §5.2 | Product |

**Screening summary:** only data-protection law and accessibility intent plausibly apply. Both are recorded as questions, not as met obligations.

## 2. Requirements register (only items that might apply)

| ID | Source (name, version, clause) | Obligation in our words | Applies to | Owner | Priority |
|---|---|---|---|---|---|
| CMP-001 | Data-protection law (to be named by legal) | Provide notice, lawful basis, rights handling and breach notification for employee data | Privacy Requirements | Product / Legal | Must (if applies) |
| CMP-002 | Accessibility intent (WCAG 2.2 AA) | Core journeys keyboard-operable with visible focus and semantic landmarks | NFR-011 | Design / QA | Should |
| CMP-003 | Contractual data-processing terms | Sign processing agreements with enterprise tenants | Privacy Requirements | Legal | Must (if sold commercially) |

Each is also reflected as an `NFR-` or a privacy requirement where it affects the product.

## 3. Gap assessment

| Obligation | Current state | Evidence | Gap and remediation | Owner | Risk ID |
|---|---|---|---|---|---|
| CMP-001 | Unknown | No legal review yet | Obtain a legal opinion on applicable law and obligations | Product / Legal | RISK-11 |
| CMP-002 | Partly | NFR-011 intent, accessibility checklist planned | Complete manual accessibility review before release | QA | RISK-09 |
| CMP-003 | Not met | No commercial sale in the artifact | Draft a DPA template if commercialised | Legal | RISK-10 |

## 4. Evidence register

| Evidence | Demonstrates | Location | Owner | Last updated |
|---|---|---|---|---|
| Audit design (append-only) | Accountability controls exist | [Audit Logging](../packages/enterprise/audit-logging.md) | Engineering | 2026-11-26 |
| Security tests | Access control executed | [Security Test Plan](../07-quality/security-test-plan.md) | QA | 2026-11-26 |
| Access matrix | Least-privilege defined | [Access Control Matrix](access-control-matrix.md) | Security | 2026-11-26 |

## 5. Certification and attestation decisions

| Option | Driver | Cost/effort | Timing | Decision | Log |
|---|---|---|---|---|---|
| ISO/IEC 27001 | Enterprise sales expectation | High; disproportionate for a portfolio artifact | — | ☐ Defer | — |
| SOC 2 Type II | Enterprise buyers | High | — | ☐ Not needed | — |

No certification is pursued or claimed.

## 6. Ongoing compliance

| Activity | Frequency | Owner |
|---|---|---|
| Re-screen applicability (new market, data, feature) | Each release planning and annually | Product |
| Review regulatory changes | Annually | Legal |
| Evidence refresh | Per release | Security |
| Vendor review | When a vendor is added | Security |

## Completion Criteria

- [x] Every framework, law, standard and contract considered has an applicability decision with a source and reviewer.
- [x] Obligations that might apply are recorded with sources and reflected in `NFR-`/`SR-`/privacy requirements.
- [x] Gaps have owners and linked risks.
- [x] Evidence locations are recorded for each obligation claimed.
- [x] Certification decisions are recorded as decisions.
- [x] No statement claims compliance or certification that has not been obtained.
