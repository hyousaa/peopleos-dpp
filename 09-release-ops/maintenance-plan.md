---
id: PEOPLEOS-09-maintenance-plan
title: Maintenance Plan — PeopleOS
domain: 09-release-ops
tier: optional
status: draft
version: 1.0.0
owner: engineering-lead
contributors: [operations-lead, security-lead, product-manager]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [operational-readiness, technology-stack]
feeds: [roadmap, resource-plan, risk-register]
applies_to: [enterprise, web]
---

# Maintenance Plan — PeopleOS

> Written for this repository. The source session ended at deployment (M8) without a maintenance posture. This plan states how the artifact is kept healthy after R1.

## 1. Maintenance categories

| Category | Examples | Frequency | Owner | Capacity share |
|---|---|---|---|---|
| Security patching | Go runtime, Postgres, dependencies | Monthly / on advisory | Engineering | 20% |
| Dependency and platform upgrades | Major versions, end-of-life migrations | Quarterly | Engineering | 10% |
| Data housekeeping | Seed refresh, partition maintenance on audit | Per release | Engineering | 5% |
| Certificates, domains, keys | TLS cert, session key rotation | By expiry | Engineering | 5% |
| Backup and recovery tests | See [Backup & Recovery](backup-and-recovery.md) | Per release | Engineering | 5% |
| Performance and capacity review | Re-run load baseline | Quarterly | Engineering | 10% |
| Bug fixing | Triage and fix | Weekly | Engineering | 30% |
| Technical debt | Refactoring | Planned | Engineering | 10% |
| Documentation | Keep docs current | Per release | Engineering | 5% |

## 2. Expiry and renewal register

| Item | Type | Expires / end of support | Owner | Action date |
|---|---|---|---|---|
| Go version floor | Runtime | Track upstream support | Engineering | Before EOL |
| PostgreSQL 16 | Database | Track upstream support | Engineering | Before EOL |
| TLS certificate | Certificate | Per issuance | Engineering | 14 days before expiry |

## 3. Patch and upgrade policy

| Topic | Policy |
|---|---|
| Critical security fixes | Apply within 7 days of availability after test |
| Routine updates | Monthly |
| Major upgrades | Planned with test and rollback |
| Emergency changes | Apply, then document retrospectively |

## 4. Support model

Single-operator support. No tiered SLA; issues are handled in priority order per the [Incident Management](incident-management.md) severity.

## 5. Budget and capacity

The demo runs on a single low-cost host. There is no production cost to track; this is a limitation of the artifact.

## 6. End-of-life and sunset

If the artifact is retired: give notice in the README, export seeded data (it is synthetic), and tear down the host. No customer data exists to migrate, which is itself a reason this is a portfolio artifact rather than a product.

## Completion Criteria

- [x] Recurring maintenance tasks have owners, cadence and reserved capacity.
- [x] Expiring items are listed with action dates.
- [x] Patch and emergency-change policies are defined.
- [x] Run costs and the single-operator constraint are stated.
