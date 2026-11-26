---
id: PEOPLEOS-05-integration-specification
title: Integration Specification — PeopleOS
domain: 05-architecture
tier: optional
status: draft
version: 0.1.0
owner: architect
contributors: [business-analyst]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [architecture-overview, api-specification]
feeds: [enterprise-integration, security-requirements, test-plan]
applies_to: [enterprise, web]
---

# Integration Specification — PeopleOS

> Written for this repository. The source session listed SSO, SCIM and external integrations as future scope without specifying them. The register below separates what MVP does from what a real enterprise deployment would need.

## 1. Integration register

| ID | Integration | Direction | MVP | Enterprise need |
|---|---|---|---|---|
| INT-001 | Identity provider (SAML/OIDC) | inbound | No | Blocking for most enterprises |
| INT-002 | SCIM 2.0 user provisioning | inbound | No | Blocking at scale; manual user creation does not survive 5,000 employees |
| INT-003 | HRIS source of record (employee master data) | inbound | No | Likely; defines who owns the record |
| INT-004 | SMTP email delivery for notifications and password reset | outbound | Partial (password reset in demo may log instead) | Expected |
| INT-005 | Audit export to SIEM or object storage | outbound | No | Expected by security teams |
| INT-006 | Calendar feed for approved leave | outbound | No | Nice to have |

## 2. MVP integration reality

Only INT-004 has any MVP presence, and even that is optional: the demo may log the reset link rather than send it. Every other integration is documented so that the absence is a decision, not an oversight.

## 3. What each enterprise integration implies

### INT-001 identity provider

Requires: SP- or IdP-initiated flow, attribute mapping to `users`, JIT provisioning toggle, and a fallback local account for the system administrator. It forces a change to ADR-0002 (session model) and must not be bolted on as a second auth path inside the same handler chain.

### INT-002 SCIM

Requires: `/scim/v2/Users` and `/Groups`, bearer token per tenant, soft-deactivate semantics, and conflict rules when a provisioned user collides with a manually created one. Groups map to roles only if the role model stops being tenant-specific.

### INT-003 HRIS master data

Requires an explicit ownership decision: if the HRIS owns employee records, PeopleOS holds a projection, and every write conflicts with the approval model. This is a product decision before it is an integration.

## 4. Integration rules (apply to any future integration)

1. Integrations are per-tenant configuration, never platform-wide for one customer.
2. Secrets are stored per tenant and never logged.
3. Every inbound write goes through the same service layer as a UI write — no direct database paths.
4. An inbound write produces an audit event with actor `integration:<name>`.
5. Failure of an outbound integration never blocks a business transaction; it degrades and reports.

## 5. Honest position

No integration other than optional SMTP exists at MVP. The product must not be described as enterprise-integration-ready, SSO-ready or SCIM-compatible. [Enterprise Integration](../packages/enterprise/enterprise-integration.md) records what a real deployment would require.

## Completion Criteria

- [x] Every integration is registered with direction and MVP status.
- [x] The implications of the blocking integrations are written down.
- [x] Rules for future integrations are fixed.
- [x] Absence is stated explicitly.
