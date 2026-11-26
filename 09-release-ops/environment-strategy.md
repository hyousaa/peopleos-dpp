---
id: PEOPLEOS-09-environment-strategy
title: Environment Strategy — PeopleOS
domain: 09-release-ops
tier: recommended
status: draft
version: 1.0.0
owner: engineering-lead
contributors: [operations-lead, qa-lead, security-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [architecture-overview, infrastructure-and-scalability]
feeds: [deployment-plan, test-plan, test-data-management, release-plan, operational-readiness]
applies_to: [enterprise, web]
---

# Environment Strategy — PeopleOS

> Written for this repository. The source session assumed a Docker Compose local stack (DEP-01) and a demo deployment; this document states plainly that there is **no separate production environment** — the artifact runs one demo environment.

## 1. Environment catalog

| Environment | Purpose | Used by | Production parity | Data | Access | Deployed from | Lifetime |
|---|---|---|---|---|---|---|---|
| Local / development | Build and debug | Developer | Low | Synthetic | Developer | Working copy | Per developer |
| Demo (test) | Functional, integration, performance, UAT, demonstration | Developer, role-players | **Medium** (same topology, smaller scale) | Seeded synthetic (10k employees, 3 tenants) | Restricted | Merged builds | Persistent |

There is no staging distinct from demo and **no production environment**, because the product has no real users. Any statement implying a live production system is false and must not be made.

## 2. Parity and differences

| Aspect | Demo vs a hypothetical production | Accepted difference and risk |
|---|---|---|
| Topology, scale | Single host vs multi-instance | Load tests measure the single host only |
| Versions, configuration | Same container image | No drift because there is one deployment path |
| Third-party integrations | Optional SMTP test sink | No live email delivery claimed |
| Data volume | 10k employees, 3 tenants | Real enterprise scale would be larger |

## 3. Promotion and configuration

| Topic | Decision |
|---|---|
| Promotion path | The same container image moves from local to demo; no rebuild |
| Configuration and secrets | Per-environment env vars, never in the repository (SR-004) |
| Environment creation | Reproducible from versioned Docker Compose definitions (DEP-01) |
| Database changes | Forward-only migrations applied at deploy |
| Feature flags | Not used at MVP; simple toggles only if needed during a release |

## 4. Access and security

| Environment | Who may access | How | Data restrictions |
|---|---|---|---|
| Local | Developer | Local | Synthetic |
| Demo | Developer, role-players during UAT | Restricted access | Synthetic only; no real personal data ever |

## 5. Cost and housekeeping

The demo host is a single disposable VM. Seed data is rebuilt on migration. Because there is no production tier, there are no production cost controls to document; this is a limitation of the artifact, not an oversight.

## Completion Criteria

- [x] Each environment has a purpose, access rule and data rule.
- [x] Parity gaps are listed with their risk.
- [x] The promotion path uses the same build artifact.
- [x] No real personal data in the demo; only synthetic data.
- [x] Configuration and secrets handling is defined.
