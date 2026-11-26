---
id: PEOPLEOS-PKG-enterprise-enterprise-integration
title: Enterprise Integration — PeopleOS
domain: package-enterprise
tier: package
status: draft
version: 1.0.0
owner: engineering-lead
contributors: [architect, security-lead, product-manager]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [integration-specification, authentication-authorization, architecture-overview]
feeds: [test-strategy, risk-register, change-management-and-training, operational-readiness, data-governance]
applies_to: [enterprise]
---

# Enterprise Integration — PeopleOS

> Written for this repository. The integration register (INT-001 – INT-006) is defined in the [Integration Specification](../05-architecture/integration-specification.md); this package document discusses what a real enterprise deployment would require and **does not redefine any `INT-` id** — it refers to them by name.

## 1. Landscape and constraints

| Item | Detail |
|---|---|
| Hosting model expected | Cloud SaaS or customer-hosted; the artifact runs a single demo host |
| IT policies that would apply | Security baseline, change management, data residency, approved technologies |
| Architecture review board | Present in most enterprises; lead time weeks to months |
| Integration test environments | Customer-provided dev/test of the connected systems; availability windows |

## 2. Identity, access and provisioning

| Topic | Requirement | Status |
|---|---|---|
| Single sign-on | SAML/OIDC via a customer IdP (INT-001) | Not implemented; deferred by DEC-010 |
| Multi-factor authentication | Delegated to the IdP | Not implemented |
| User provisioning | SCIM 2.0 (INT-002) | Not implemented |
| Role mapping | Directory groups → product roles | Not implemented |
| Access reviews | Periodic certification reports | Not implemented |

The MVP uses local password authentication only; the product must not be described as SSO- or SCIM-ready.

## 3. Connected systems

The systems below are the ones the [Integration Specification](../05-architecture/integration-specification.md) registers as future enterprise needs. They are named, not re-identified with new ids.

| System | Purpose | Direction | Method | MVP? | Notes |
|---|---|---|---|---|---|
| Identity provider (INT-001) | SSO | inbound | SAML/OIDC | No | Forces a change to the session model (ADR-0002) |
| SCIM provisioning (INT-002) | Lifecycle | inbound | SCIM 2.0 | No | Required beyond a few thousand users |
| HRIS source of record (INT-003) | Master data | inbound | API/batch | No | Forces an ownership decision about employee records |
| SMTP relay (INT-004) | Email delivery | outbound | SMTP | Partial | Demo may log the reset link instead |
| Audit export (INT-005) | SIEM/archival | outbound | files/stream | No | Expected by security teams |
| Calendar feed (INT-006) | Leave visibility | outbound | iCal | No | Nice to have |

## 4. Data exchange rules

| Topic | Decision |
|---|---|
| Source of truth per element | Must be decided per integration; HRIS could own employee master data (INT-003) |
| Formats and standards | JSON for APIs; SCIM schema for provisioning; iCal for calendar |
| Reconciliation | Error queue with owner; rejected records reported to the tenant admin |
| Initial migration | A cut-over plan per tenant; validated against seeded fixtures |
| Batch windows | Tenant-defined |

## 5. Operations and support model

| Topic | Decision |
|---|---|
| Monitoring of integrations | Would need per-tenant integration health dashboards |
| Incident routing | Cross-organisation contacts; see [Incident Management](../09-release-ops/incident-management.md) |
| Change coordination | Notice of changes to connected systems; test before production |
| Documentation | Runbooks and data-flow diagrams for customer IT |

## 6. Security and compliance alignment

Enterprises will send security questionnaires and may require evidence such as architecture docs and test reports. The [Compliance Assessment](../08-security/compliance-assessment.md) records that no certification is held; the product must not imply otherwise. Planned: a security packet assembled from the existing security documents.

## 7. Risks

| ID | Risk | Mitigation |
|---|---|---|
| RISK-10 | Enterprise-readiness implied without SSO/SCIM | README and this doc state the gap plainly |

## Completion Criteria

- [x] Organisational constraints and lead times are identified.
- [x] Identity, provisioning, role mapping and access review needs are specified (as future).
- [x] Every connected system is named and mapped to its `INT-` id without redefining it.
- [x] Data ownership, reconciliation and migration are discussed.
- [x] Absence of SSO/SCIM at MVP is stated, not implied.
