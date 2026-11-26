---
id: PEOPLEOS-01-user-research
title: User Research Plan — PeopleOS
domain: 01-discovery
tier: recommended
status: draft
version: 0.1.0
owner: product-manager
contributors: [ux-researcher]
created: 2026-11-26
last_updated: 2026-11-26
depends_on: [product-brief, persona]
feeds: [assumption-map, prd, opportunity-assessment]
applies_to: [enterprise, web]
---

# User Research Plan — PeopleOS

> The source session proposed a research plan and interview questions but no interviews were conducted. Nothing in this repository is validated by a user. This document is the plan, not the findings.

## 1. What must be learned

Ordered by the cost of being wrong:

| # | Question | Wrong answer costs |
|---|---|---|
| R1 | Do approvals actually wait on people, or on missing information? | Whole product premise |
| R2 | Who resolves an approver when the configured approver is absent? | Workflow engine design, BR-018 |
| R3 | Is leave the right reference workflow, or is it the most automated already? | MVP workflow choice |
| R4 | What would an auditor accept as evidence of an approval? | Audit model, export design |
| R5 | Does changing a workflow mid-quarter actually happen? | Versioning complexity |

## 2. Method

| Activity | Target | Output | Effort |
|---|---|---|---|
| Semi-structured interviews | 3–5 HR administrators and managers in 500+ employee organisations | Notes per question, verbatim quotes | 5 × 45 min |
| AS-IS process mapping | 3 processes: onboarding, data change, leave | Current-state diagram with actors and handoffs | 3 sessions |
| Auditor interview | 1 internal auditor | Evidence requirements list | 1 × 45 min |
| Competitor trial | 1 reference product | Verified comparison table | 2 h |

## 3. Interview script

Opening: ask for a recent, specific instance, not an opinion.

1. Walk me through the last employee you onboarded, step by step. Who did what?
2. Who decides who approves a request? Where is that written down?
3. What happens when the approver is on leave or has left the company?
4. When an employee's data changes, how do you find out afterwards? Show me.
5. Show me how you would answer "who approved this, and when?"
6. What made the last HR administrative task late?

Follow-up rules: ask for the artefact (screenshot, thread, spreadsheet); do not accept "we have a system for that" without seeing it.

## 4. Sample and bias

Convenience sample of 3–5 people. This is enough to falsify a hypothesis, not to quantify. Report findings as "in the sample", never as "enterprises do X".

## 5. What would change the plan

| Finding | Consequence |
|---|---|
| Approvals are already fully automated in the sample | Reposition toward audit and data-change governance only |
| Absent-approver is the dominant pain | Add delegation to MVP, revisit DEC-003 |
| Leave is already solved everywhere | Replace the third workflow |
| Auditors accept email screenshots | Audit export drops in priority |

## 6. Ethics and data handling

Interview notes hold personal data about a third party's employees. Notes are stored without names, quotes are paraphrased unless permission is given, and no employer-identifying detail is published in this repository.

## Completion Criteria

- [x] Research questions are ordered by cost of being wrong.
- [x] Method, sample and bias are stated.
- [x] The plan states what would change the product.
- [ ] At least R1 and R3 are answered before the readiness gate.
