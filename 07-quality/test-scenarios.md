---
id: PEOPLEOS-07-test-scenarios
title: Test Scenarios — PeopleOS
domain: 07-quality
tier: recommended
status: approved
version: 1.1.1
owner: qa-lead
contributors: [business-analyst, engineering-lead, product-manager]
created: 2026-11-26
last_updated: 2026-12-13
depends_on: [user-stories, business-rules, non-functional-requirements, test-strategy]
feeds: [test-case, test-plan, requirements-traceability-matrix, uat-plan]
applies_to: [enterprise, web]
---

# Test Scenarios — PeopleOS

One row per verifiable behaviour, derived from acceptance criteria (`AC-`), business rules (`BR-`) and non-functional requirements (`NFR-`). Execution detail lives in [Test Cases](test-case.md); release scope in the [Test Plan](test-plan.md).

## 1. Functional and rule scenarios

**Type:** F functional · N negative · B boundary · C concurrency · P permission · I integration · NF non-functional.
**Priority:** Must / Should / Could · **Automation:** Auto / Manual / Planned.

| ID | Scenario | Covers (AC / BR / NFR) | Preconditions | Expected result | Type | Pri | Automation |
|---|---|---|---|---|---|---|---|
| TS-001 | Every business record carries the session tenant and identifiers are unique | BR-001, BR-002 | Seeded tenants A, B, C | No record is created without a tenant; a duplicate tenant key is rejected | F | Must | Auto |
| TS-002 | Cross-tenant read, write and approval attempts are rejected | AC-001.4, AC-005.4, AC-015.2, AC-025.3, BR-003, BR-004, BR-006 | Two tenants with similar data | Every cross-tenant request returns 403/404; no foreign data in the response | P | Must | Auto |
| TS-003 | Tenant context is validated on every business request | BR-005, NFR-003 | Requests carrying a forged `tenant_id` in body/query | The body/query tenant is ignored; session tenant governs; the attempt is logged | N | Must | Auto |
| TS-004 | Login succeeds, fails generically, and blocks inactive accounts | AC-001.1, AC-001.2, AC-001.3 | Active, suspended and inactive users | Correct password yields a session; wrong password returns a generic message; inactive account is denied and audited | F | Must | Auto |
| TS-005 | Employee creation enforces uniqueness and valid organisation references | AC-004.1, AC-005.1, AC-006.1, AC-009.1, AC-009.2, AC-009.3, AC-010.1, BR-007, BR-008, BR-009 | Departments and positions in tenant A | Duplicate number/email rejected with 409; cross-tenant department/position rejected; valid record stored with tenant and an audit event | F | Must | Auto |
| TS-006 | Employees read only their own record; inactive employees cannot submit requests | AC-011.1, AC-011.2, AC-012.1, AC-012.2, AC-012.3, AC-012.4, BR-010 | One active and one inactive employee | Own record only; foreign id returns 403; sensitive change stays pending; inactive submission rejected | P | Must | Auto |
| TS-007 | RBAC limits role management and blocks privilege escalation and self-change | AC-002.1, AC-002.2, AC-002.3, AC-003.1, AC-003.2, AC-004.2, AC-004.3, AC-010.2, BR-011, BR-013 | Roles with and without `role:manage` | Role changes stay inside the tenant; deleting an assigned role is refused; unknown permission rejected; self salary/status change refused; soft delete only | P | Must | Auto |
| TS-008 | Request lifecycle assigns a unique id, a valid status and recorded history | AC-012.1, AC-014.1, AC-014.2, AC-014.3, AC-018.1, AC-018.2 | Active workflow version | Instance created `Submitted` with pinned version; invalid payload creates nothing; every transition appears in history; foreign history returns 403 | F | Must | Auto |
| TS-009 | Leave balance stays consistent under concurrent approval of one request | ASM-08, BR-028 | One leave request at its final step | Ledger sum equals cached balance; no negative or duplicate entry | C | Must | Auto |
| TS-010 | Two concurrent decisions on one approval task produce exactly one decision | AC-016.5, AC-022.2, BR-022, NFR-006, MET-07 | One active approval task | Exactly one decision is persisted; the second attempt returns 409 | C | Must | Auto |
| TS-011 | Only the resolved approver may decide; self-approval is refused | AC-015.1, AC-016.1, AC-016.4, BR-016, BR-018, NFR-002 | Request awaiting its manager | Assigned approver succeeds; non-assigned returns 403; self-approval refused unless the version allows it | P | Must | Auto |
| TS-012 | Steps run in order; rejection needs a reason; notifications and dashboard reflect state | AC-016.2, AC-016.3, AC-017.1, AC-017.2, AC-017.3, AC-026.1, AC-026.2, AC-027.1, AC-027.2, AC-028.1, AC-028.2, AC-029.1, AC-029.2, AC-029.3, AC-030.1, AC-030.2, AC-031.1, AC-031.2, BR-017, BR-019 | Multi-step workflow; several requests | Next approver receives a task; empty reason rejected; terminal rejection safe; notifications only for relevant events; dashboard counts match lists | F | Must | Auto |
| TS-013 | Audit events are written in the same transaction and are never editable | AC-013.1, AC-013.2, AC-025.1, AC-025.2, AC-025.3, AC-025.4, AC-026.1, BR-012, NFR-010 | One successful and one failed mutation | Success writes one event with actor and before/after; rollback writes none; no update/delete path returns 405/403 | I | Must | Auto |
| TS-014 | Approved requests are immutable and workflow versions do not rewind | AC-019.1, AC-019.2, AC-019.3, AC-019.4, BR-020 | Running instance on version v1, new version v2 | Finished request rejects edits; running instance keeps v1; new requests use v2; an unresolvable approver rule is rejected | F | Must | Auto |
| TS-015 | Leave validates dates, active type and available balance | AC-020.1, AC-020.2, AC-021.1, AC-021.2, AC-021.5, AC-023.1, AC-023.2, BR-024, BR-025, BR-027 | Balances seeded per leave type | Zero balance shown without error; insufficient balance and inverted dates rejected; a referenced type cannot be deleted | B | Must | Auto |
| TS-016 | Leave duration counts working days only | AC-021.4, BR-026 | Range spanning a weekend and a holiday | Duration excludes non-working days per the tenant calendar | B | Must | Auto |
| TS-017 | Balance is debited exactly once on final approval; rejected leave never changes it | AC-022.1, AC-022.2, AC-024.1, AC-024.2, BR-028, BR-029, NFR-005 | Pending leave with available balance | One debit transaction on approval; rejection leaves the balance unchanged; history reflects both | F | Must | Auto |
| TS-018 | Cancelling approved leave writes a reversal, never an edit | BR-030 | An approved leave | A reversal transaction offsets the debit; original rows are unchanged | F | Must | Auto |
| TS-019 | Leave overlap and organisation-tree depth behave correctly | AC-007.1, AC-007.2, AC-008.1, AC-008.2, AC-021.3, BR-031 | Approved leave exists; deep org tree | Overlapping request rejected; manager assignment audited; tree renders depth > 2; unauthorised tree returns 403 | F | Must | Auto |
| TS-020 | Passwords are stored only as Argon2id hashes with per-user salt | NFR-001 | A newly created user | Storage holds no reversible form; hash parameters recorded; verification succeeds with plaintext absent | NF | Must | Auto |
| TS-021 | Organisation administration rejects duplicates and unsafe deletion | AC-005.2, AC-005.3, AC-006.2 | Two departments in tenant A, one with an active employee | Duplicate name returns 409 with `DEPARTMENT_EXISTS`; deleting the used department returns 409 with `DEPARTMENT_IN_USE` and leaves the record active; deleting a referenced position returns 409 | N | Must | Auto |

## 2. Non-functional scenarios

| ID | Scenario | Covers (NFR / MET / SR) | Condition | Expected result | Type | Pri | Automation |
|---|---|---|---|---|---|---|---|
| TS-030 | Baseline single-user timing of main endpoints | NFR-004, MET-06 | Seeded dataset (10k employees, 3 tenants), 1 user | p95 < 500 ms per endpoint | NF | Must | Auto |
| TS-031 | Load test at target concurrency | NFR-004, NFR-007, MET-02, MET-06 | 50 rps sustained for 30 min | p95 < 500 ms; success rate ≥ 99% | NF | Must | Auto |
| TS-032 | Stress test until degradation | NFR-004 | Ramp beyond 50 rps | Degrades gracefully; recovers when load drops | NF | Should | Auto |
| TS-033 | Soak test for leaks and drift | NFR-004 | 60% of peak for 8 h | No monotonic growth in memory or latency | NF | Should | Auto |
| TS-034 | Spike test | NFR-004 | 0 → 5× peak in 1 min | No data loss; recovery within target | NF | Should | Auto |
| TS-035 | Scalability step test | NFR-007 | Stepwise to 10× | Stateless tier scales without code change | NF | Should | Auto |
| TS-040 | Authorisation negative suite across roles and resources | NFR-002, NFR-003, SR-001, SR-002 | Every endpoint × role matrix | Every "deny" cell in the access-control matrix returns 403/404; no data leaked | P | Must | Auto |

## 3. Acceptance-criteria coverage map

Every acceptance criterion maps to at least one scenario above. Ranges are inclusive.

| Story | Acceptance criteria | Scenarios |
|---|---|---|
| US-001 | AC-001.1 – AC-001.4 | TS-004, TS-020 |
| US-002 | AC-002.1 – AC-002.3 | TS-007 |
| US-003 | AC-003.1 – AC-003.2 | TS-007 |
| US-004 | AC-004.1 – AC-004.3 | TS-005, TS-007 |
| US-005 | AC-005.1 – AC-005.4 | TS-001, TS-002, TS-021 |
| US-006 | AC-006.1 – AC-006.2 | TS-005, TS-021 |
| US-007 | AC-007.1 – AC-007.2 | TS-019 |
| US-008 | AC-008.1 – AC-008.2 | TS-019 |
| US-009 | AC-009.1 – AC-009.3 | TS-005 |
| US-010 | AC-010.1 – AC-010.2 | TS-005, TS-007 |
| US-011 | AC-011.1 – AC-011.2 | TS-006 |
| US-012 | AC-012.1 – AC-012.4 | TS-006, TS-008 |
| US-013 | AC-013.1 – AC-013.2 | TS-013 |
| US-014 | AC-014.1 – AC-014.3 | TS-008 |
| US-015 | AC-015.1 – AC-015.2 | TS-002, TS-011 |
| US-016 | AC-016.1 – AC-016.5 | TS-010, TS-011 |
| US-017 | AC-017.1 – AC-017.3 | TS-012 |
| US-018 | AC-018.1 – AC-018.2 | TS-008 |
| US-019 | AC-019.1 – AC-019.4 | TS-014 |
| US-020 | AC-020.1 – AC-020.2 | TS-015 |
| US-021 | AC-021.1 – AC-021.5 | TS-015, TS-016 |
| US-022 | AC-022.1 – AC-022.2 | TS-010, TS-017 |
| US-023 | AC-023.1 – AC-023.2 | TS-015 |
| US-024 | AC-024.1 – AC-024.2 | TS-017 |
| US-025 | AC-025.1 – AC-025.4 | TS-013 |
| US-026 | AC-026.1 – AC-026.2 | TS-012, TS-013 |
| US-027 | AC-027.1 – AC-027.2 | TS-012 |
| US-028 | AC-028.1 – AC-028.2 | TS-012 |
| US-029 | AC-029.1 – AC-029.3 | TS-012 |
| US-030 | AC-030.1 – AC-030.2 | TS-012 |
| US-031 | AC-031.1 – AC-031.2 | TS-012 |

## 4. Business-rule coverage

| Rule group | Rules | Scenarios |
|---|---|---|
| Tenant | BR-001 – BR-006 | TS-001, TS-002, TS-003 |
| Employee | BR-007 – BR-013 | TS-005, TS-006, TS-007, TS-013 |
| Workflow | BR-014 – BR-023 | TS-008, TS-010, TS-011, TS-012, TS-014 |
| Leave | BR-024 – BR-031 | TS-015, TS-016, TS-017, TS-018, TS-019 |

## 5. Non-functional coverage

| Requirement | Scenario |
|---|---|
| NFR-001 hashing | TS-020 |
| NFR-002 server-side authorisation | TS-011, TS-040 |
| NFR-003 tenant context | TS-001, TS-002, TS-003, TS-040 |
| NFR-004 latency | TS-030, TS-031, TS-032, TS-033, TS-034 |
| NFR-005 transactional integrity | TS-009, TS-017 |
| NFR-006 single decision | TS-010 |
| NFR-007 stateless API | TS-031, TS-035 |
| NFR-008 module boundaries | Code review, see [Test Strategy](test-strategy.md) |
| NFR-009 structured logs | [Observability Strategy](../09-release-ops/observability-strategy.md) MON-001, MON-002 |
| NFR-010 auditability | TS-013, MON-005 |
| NFR-011 accessibility | Manual review, see [Test Strategy](test-strategy.md) |
| NFR-012 compatibility | Playwright viewport matrix, see [Test Strategy](test-strategy.md) |

## 6. Retired and changed scenarios

| ID | Change | Reason | Date |
|---|---|---|---|
| — | — | No scenario retired in this revision | — |

Never reuse an ID. A retired scenario keeps its row with a note.

## Completion Criteria

- [x] Every acceptance criterion, business rule and Must NFR is linked to at least one scenario.
- [x] Negative, boundary, permission and concurrency cases exist for stories with data entry, roles or shared resources.
- [x] Scenarios state conditions and observable results, one idea each.
- [x] Priority, type and automation status are set.
- [x] IDs are unique and consistent with the RTM.
