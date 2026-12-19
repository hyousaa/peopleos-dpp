# PeopleOS — Digital Product Planning Documents

PeopleOS is an **enterprise HR operations and workflow management platform**: one authoritative employee record per tenant, with every sensitive change passing through an ordered, versioned approval chain and an append-only audit trail.

This repository contains the **planning documents** for that product, written against the [Digital Product Planning Framework](https://github.com/RakhaYandra/dpp). It is a planning artifact, not an application: there is no runnable code here.

- **77 planning documents** across 11 domains plus one enterprise package, with two `AGENTS.md` navigation files and one HTML prototype. The Markdown count including README and attribution is 81.
- The repository also has an [AGENTS.md](AGENTS.md) navigation layer for AI agents; implementation prompts and skills live in SDF.
- Every document carries front-matter (`id`, `domain`, `tier`, `status`, `depends_on`, `feeds`, …) and a `## Completion Criteria` section.
- The set validates cleanly: metadata, links and traceability all report **0 errors, 0 warnings**.
- The R1 release plan records **Go (demonstration release)** as of 2026-12-18; the demo and its limits are in [09-release-ops/release-plan.md](09-release-ops/release-plan.md).
- One combined PDF with cover, table of contents and rendered diagrams: [`exports/peopleos-dpp.pdf`](exports/peopleos-dpp.pdf).

## What this product is

| | |
|---|---|
| **Problem** | At enterprise scale, HR administration is a coordination problem: scattered data, approvals in email, divergent procedures, no central audit trail |
| **Solution** | One platform holding employee data and executing HR workflows with ordered, versioned approval and immutable audit |
| **Shape** | Modular monolith: one Go service, one PostgreSQL database, one React web client (see [Architecture Overview](05-architecture/architecture-overview.md)) |
| **Type** | B2B, multi-tenant, enterprise, responsive web |
| **Thesis** | Approval orchestration is the hard part of HR software; demonstrating it properly beats demonstrating breadth |

The five personas are System Administrator (PER-01), HR Administrator (PER-02), Department Manager (PER-03), Employee (PER-04) and Internal Auditor (PER-05). The three workflows are employee onboarding, employee data change, and leave request.

## Document map

| Domain | Documents |
|---|---|
| [00 Foundation](00-foundation/) | [Project Manifest](00-foundation/project-manifest.yaml) · [Glossary](00-foundation/glossary.md) · [Decision Log](00-foundation/decision-log.md) · [Planning Readiness Review](00-foundation/planning-readiness-review.md) |
| [01 Discovery](01-discovery/) | [Product Brief](01-discovery/product-brief.md) · [Personas](01-discovery/persona.md) · [Market Research](01-discovery/market-research.md) · [Competitor Analysis](01-discovery/competitor-analysis.md) · [Opportunity Assessment](01-discovery/opportunity-assessment.md) · [User Research](01-discovery/user-research.md) · [Assumption Map](01-discovery/assumption-map.md) |
| [02 Strategy](02-strategy/) | [Vision & Value Proposition](02-strategy/vision-and-value-proposition.md) · [Goals & Metrics](02-strategy/goals-and-metrics.md) · [MVP & Prioritization](02-strategy/mvp-and-prioritization.md) · [Roadmap](02-strategy/roadmap.md) · [Business Model](02-strategy/business-model.md) |
| [03 Requirements](03-requirements/) | [PRD](03-requirements/prd.md) · [User Stories](03-requirements/user-stories.md) · [Business Rules](03-requirements/business-rules.md) · [Non-Functional Requirements](03-requirements/non-functional-requirements.md) · [Use Cases](03-requirements/use-cases.md) · [Traceability Matrix](03-requirements/requirements-traceability-matrix.md) |
| [04 UX/UI](04-ux-ui/) | [Information Architecture](04-ux-ui/information-architecture.md) · [User Flows](04-ux-ui/user-flow.md) · [Wireframe Spec](04-ux-ui/wireframe-spec.md) · [UI Design & Prototype](04-ux-ui/ui-design.md) · [Interactive Prototype](04-ux-ui/ui-prototype.html) · [Design System](04-ux-ui/design-system.md) · [Accessibility & Responsive](04-ux-ui/accessibility-and-responsive.md) · [Prototype Review](04-ux-ui/prototype-review.md) |
| [05 Architecture](05-architecture/) | [Architecture Overview](05-architecture/architecture-overview.md) · [ADRs](05-architecture/adr.md) · [Data Model](05-architecture/data-model.md) · [API Specification](05-architecture/api-specification.md) · [Authentication & Authorization](05-architecture/authentication-authorization.md) · [Component Design](05-architecture/component-design.md) · [Integration Specification](05-architecture/integration-specification.md) · [Technology Stack](05-architecture/technology-stack.md) · [Infrastructure & Scalability](05-architecture/infrastructure-and-scalability.md) |
| [06 Project Management](06-project-mgmt/) | [Project Charter](06-project-mgmt/project-charter.md) · [Milestone Plan](06-project-mgmt/milestone-plan.md) · [WBS](06-project-mgmt/wbs.md) · [Sprint Planning](06-project-mgmt/sprint-planning.md) · [Resource Plan](06-project-mgmt/resource-plan.md) · [Risk Register](06-project-mgmt/risk-register.md) · [Communication Plan](06-project-mgmt/communication-plan.md) · [Working Agreements](06-project-mgmt/working-agreements.md) |
| [07 Quality](07-quality/) | [Test Strategy](07-quality/test-strategy.md) · [Test Plan](07-quality/test-plan.md) · [Test Scenarios](07-quality/test-scenarios.md) · [Test Cases](07-quality/test-case.md) · [Performance Test Plan](07-quality/performance-test-plan.md) · [Security Test Plan](07-quality/security-test-plan.md) · [Test Data Management](07-quality/test-data-management.md) · [UAT Plan](07-quality/uat-plan.md) |
| [08 Security](08-security/) | [Security Requirements](08-security/security-requirements.md) · [Threat Model](08-security/threat-model.md) · [Privacy Requirements](08-security/privacy-requirements.md) · [Data Classification](08-security/data-classification.md) · [Access Control Matrix](08-security/access-control-matrix.md) · [Compliance Assessment](08-security/compliance-assessment.md) |
| [09 Release & Ops](09-release-ops/) | [Environment Strategy](09-release-ops/environment-strategy.md) · [Deployment Plan](09-release-ops/deployment-plan.md) · [Release Plan](09-release-ops/release-plan.md) · [Observability Strategy](09-release-ops/observability-strategy.md) · [Incident Management](09-release-ops/incident-management.md) · [Backup & Recovery](09-release-ops/backup-and-recovery.md) · [Maintenance Plan](09-release-ops/maintenance-plan.md) · [Launch & Support Plan](09-release-ops/launch-and-support-plan.md) · [Operational Readiness](09-release-ops/operational-readiness.md) |
| [10 Analytics](10-analytics/) | [Analytics Plan](10-analytics/analytics-plan.md) · [Event Tracking Plan](10-analytics/event-tracking-plan.md) · [Post-Launch Review](10-analytics/post-launch-review.md) · [User Feedback Plan](10-analytics/user-feedback-plan.md) |
| [Enterprise Package](packages/enterprise/) | [Audit Logging](packages/enterprise/audit-logging.md) · [Enterprise Integration](packages/enterprise/enterprise-integration.md) · [Data Governance](packages/enterprise/data-governance.md) · [Change Management & Training](packages/enterprise/change-management-and-training.md) |

## Follow one thread

The documents connect in a chain. Trace a single requirement from idea to release gate:

1. **Brief** — the problem and the thesis: [Product Brief](01-discovery/product-brief.md)
2. **Goal and metric** — GOAL-03 (ordered, versioned approval without corruption) and MET-07 (exactly one decision under concurrency) in [Goals & Metrics](02-strategy/goals-and-metrics.md)
3. **Requirement** — FR-005 (workflow management) in the [PRD](03-requirements/prd.md)
4. **Story and criteria** — US-016 (a manager approves a request) and AC-016.5 (concurrent double decision yields one result) in [User Stories](03-requirements/user-stories.md)
5. **Rule** — BR-022 (one approval task decided exactly once, including under concurrency) in [Business Rules](03-requirements/business-rules.md)
6. **Quality target** — NFR-006 (concurrent approval produces exactly one decision) in [Non-Functional Requirements](03-requirements/non-functional-requirements.md)
7. **Design decision** — ADR-0004 (versioned workflow definitions, immutable for running instances) in the [ADRs](05-architecture/adr.md)
8. **Test** — TS-010 (two concurrent decisions produce one decision) in [Test Scenarios](07-quality/test-scenarios.md), executed per [Test Case](07-quality/test-case.md) TC-005
9. **Threat** — TH-07 (repudiation through missing or editable audit) in the [Threat Model](08-security/threat-model.md), mitigated by SR-007
10. **Gate** — the go/no-go criteria in the [Release Plan](09-release-ops/release-plan.md), backed by the [Operational Readiness](09-release-ops/operational-readiness.md) checklist

Every acceptance criterion in [User Stories](03-requirements/user-stories.md) is referenced by at least one scenario in [Test Scenarios](07-quality/test-scenarios.md); the coverage map lives in §3 of that document.

## How to verify

The framework ships validator scripts. From a checkout of the framework that also contains this project:

```
python3 scripts/validate-metadata   /path/to/peopleos-dpp
python3 scripts/check-links         /path/to/peopleos-dpp
python3 scripts/check-traceability  /path/to/peopleos-dpp
python3 scripts/check-agents
```

Expected result on `main`: each script prints `0 error(s), 0 warning(s)`. The traceability script additionally confirms that every `Must` functional requirement has a story, every story has acceptance criteria, and every acceptance criterion is covered by a test scenario.

## Combined PDF

[`exports/peopleos-dpp.pdf`](exports/peopleos-dpp.pdf) is a single PDF of every document, with a cover page, a table of contents grouped by domain, and Mermaid diagrams rendered as vector SVG. It is generated by the framework's `export-pdf` script, not maintained by hand. Regenerate it (requires Pandoc and headless Chromium):

```
cd /path/to/dpp
python3 scripts/export-pdf --root /path/to/peopleos-dpp \
  --out /path/to/peopleos-dpp/exports/peopleos-dpp.pdf \
  --title "PeopleOS — Digital Product Planning"
```

`exports/` is gitignored; PDFs are force-added deliberately, matching the framework's own convention.

## Status and honest limits

This is a **portfolio artifact**, and the planning documents say so throughout. Read these limits before drawing conclusions:

- **No production system.** There is no deployment serving real users. [Environment Strategy](09-release-ops/environment-strategy.md) states plainly that no production environment exists.
- **Engineering goals, not measured outcomes.** Every target in [Goals & Metrics](02-strategy/goals-and-metrics.md) is an engineering goal for a controlled test environment, not a production result.
- **No compliance certification.** Audit logging is not compliance. [Compliance Assessment](08-security/compliance-assessment.md) records applicability as open legal questions and claims no certification (ISO 27001, SOC 2, or otherwise).
- **No enterprise identity.** SSO/SAML, SCIM and MFA are not implemented (DEC-010); the product must not be described as SSO- or SCIM-ready.
- **Scope is deliberately narrow.** No payroll, attendance, recruitment or performance management ([MVP & Prioritization](02-strategy/mvp-and-prioritization.md)).
- **Solo review.** One developer wrote and self-reviewed the set; ADRs and the decision log substitute for an independent reviewer (RISK-07).
- **Draft items are marked.** Some late-domain documents (release, operations, some security) are `status: draft`; where a section is not grounded in the source material it opens with a `> Written for this repository` note.

## Provenance

Part of the content derives from a ChatGPT planning session about "PeopleOS" and from the Digital Product Planning Framework (RakhaYandra/dpp, CC BY 4.0). Documents written specifically for this repository say so. See [ATTRIBUTION.md](ATTRIBUTION.md).
