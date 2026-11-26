---
id: PEOPLEOS-09-backup-and-recovery
title: Backup and Recovery Plan — PeopleOS
domain: 09-release-ops
tier: recommended
status: draft
version: 1.0.0
owner: operations-lead
contributors: [engineering-lead, security-lead]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [non-functional-requirements, data-model, infrastructure-and-scalability]
feeds: [operational-readiness, incident-management, deployment-plan, privacy-requirements]
applies_to: [enterprise, web]
---

# Backup and Recovery Plan — PeopleOS

> Written for this repository. RISK-12 records that a Postgres instance could be lost before backup restore is tested; this plan addresses that risk for the single demo environment.

## 1. Recovery objectives

| Data / service | Criticality | RPO | RTO | Source |
|---|---|---|---|---|
| Employee, workflow and leave data | High | ≤ 24 h | ≤ 4 h | NFR-005 (integrity), demo scale |
| Audit log | High | ≤ 24 h | ≤ 4 h | NFR-010 |
| Configuration and secrets | High | ≤ 24 h | ≤ 4 h | — |
| Application logs and metrics | Low | ≤ 24 h | ≤ 3 days | — |

These objectives are for the demo environment, not a production SLA. No RPO/RTO guarantee is claimed until a restore is rehearsed (NFR-002 non-claim).

## 2. Backup design

| Data set | Method | Frequency | Retention | Location / isolation | Encryption | Owner |
|---|---|---|---|---|---|---|
| PostgreSQL | `pg_dump` snapshot | Daily | 14 days | Separate directory/volume | At rest per host | Engineering |
| Audit log | Included in the database dump (append-only table) | Daily | 14 days | Same as DB | Yes | Engineering |
| Infrastructure definitions | Versioned source (Compose + migrations) | Every change | Forever | Git | — | Engineering |
| Secrets | Environment configuration, not in the dump | Per change | — | Host environment | Yes | Engineering |

## 3. Recovery procedures

| Scenario | Procedure summary | Expected duration | Responsible |
|---|---|---|---|
| Accidental deletion / corruption | Restore snapshot to a side database; verify; selective recovery | < 1 h | Engineering |
| Data store failure | Provision new DB; restore latest snapshot | < 4 h | Engineering |
| Host loss | Rebuild host from Compose + migrations; restore snapshot | < 4 h | Engineering |
| Compromise | Isolate, rebuild clean, restore known-good snapshot, rotate secrets | < 8 h | Engineering |

## 4. Testing

| Test | Frequency | Success criteria | Last result / date |
|---|---|---|---|
| Restore snapshot to isolated DB | Each release | Meets RPO/RTO; row counts match | Scheduled M8 |
| Full rebuild exercise | Yearly | Host rebuilt, data restored | Not yet run |
| Backup success monitoring | Continuous | Alert on failure | MON-001 covers service health |

The restore rehearsal in M8 is what closes RISK-12; until it runs, restore is *documented but unproven* and that is stated.

## 5. Privacy and retention interaction

Soft-deleted employees remain in the database and thus in snapshots. A restore resurrects them in their soft-deleted state, which is acceptable because the record was never hard-deleted. No real personal data exists in the demo, so the legal retention question is deferred to [Privacy Requirements](../08-security/privacy-requirements.md).

## 6. Gaps and decisions

| Gap | Risk | Decision / action | Risk ID |
|---|---|---|---|
| Restore never rehearsed before M8 | Data loss unrecoverable in the meantime | Schedule rehearsal in M8 | RISK-12 |
| No off-host backup at MVP | Host loss loses the day's data | Accept for demo; document | RISK-10 |

## Completion Criteria

- [x] RPO and RTO exist for each critical data set and match the NFRs.
- [x] Backups are isolated and have defined retention.
- [x] Recovery procedures exist for the main failure scenarios.
- [x] Restores are scheduled to be tested, and the current "documented but unproven" status is stated.
- [x] Interaction with deletion and privacy obligations is defined.
