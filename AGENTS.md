# AGENTS.md — PeopleOS DPP

## Repository purpose

This repository is the planning set for PeopleOS, an enterprise HR operations and workflow platform. It owns **what to build and why**: discovery, strategy, requirements, UX/UI decisions, architecture, quality plans, security requirements, release plans and analytics. It does not own implementation, integration, code review or build evidence; those belong to the [Software Development Framework (SDF)](https://github.com/RakhaYandra/sdf) and are recorded in `peopleos-sdf`.

## Architectural responsibilities

| This repository owns | This repository does not own |
|---|---|
| Product scope, FR/NFR, business rules and acceptance criteria | Code, build scripts and deployment |
| UX/UI design, prototype and accessibility targets | Implementation work breakdown and engineering evidence |
| Architecture decisions, data model, API contract and technology stack | CI results, test execution and QE handoff packages |
| Security, privacy and compliance requirements | Secure coding practice and production operations |
| Release and operational plans | Release execution, deployment and monitoring evidence |

When a fact is needed by engineering, cite its identifier (`FR-`, `US-`, `AC-`, `BR-`, `ADR-`) instead of restating it. Implementation procedures live in SDF.

## Directory structure

```
.
├── AGENTS.md                 AI entry point and navigation (this file)
├── README.md                 product overview, document map and verification commands
├── 00-foundation/            manifest, glossary, decision log, readiness review
├── 01-discovery/             brief, personas, research, competitors, assumptions
├── 02-strategy/              vision, goals and metrics, MVP, roadmap, business model
├── 03-requirements/          PRD, NFRs, stories, business rules, traceability, use cases
├── 04-ux-ui/                 information architecture, flows, wireframes, UI design,
│                             interactive prototype, design system, accessibility
├── 05-architecture/          overview, ADRs, data model, API, auth, components, stack
├── 06-project-mgmt/          charter, milestones, WBS, risks, working agreements
├── 07-quality/               test strategy, plan, scenarios, cases, UAT
├── 08-security/              requirements, threat model, privacy, access control
├── 09-release-ops/           environments, release, observability, incidents, recovery
├── 10-analytics/             analytics, event tracking, feedback, post-launch review
├── packages/enterprise/      audit logging, integration, governance, change management
└── exports/                  generated PDF (do not hand-edit)
```

Directory-level instructions: [`04-ux-ui/AGENTS.md`](04-ux-ui/AGENTS.md) for prototype and design-artefact rules.

## Workflow navigation

1. Start with the [project manifest](00-foundation/project-manifest.yaml), [glossary](00-foundation/glossary.md) and [decision log](00-foundation/decision-log.md).
2. Read the [planning readiness review](00-foundation/planning-readiness-review.md) before treating scope as approved.
3. Follow requirement IDs from the [PRD](03-requirements/prd.md) to [user stories](03-requirements/user-stories.md), [business rules](03-requirements/business-rules.md), the [traceability matrix](03-requirements/requirements-traceability-matrix.md) and [test scenarios](07-quality/test-scenarios.md).
4. For UI work, read [UI design and prototype](04-ux-ui/ui-design.md), [wireframe spec](04-ux-ui/wireframe-spec.md) and [design system](04-ux-ui/design-system.md); open [`ui-prototype.html`](04-ux-ui/ui-prototype.html) for the clickable reference.
5. For architecture, read [architecture overview](05-architecture/architecture-overview.md), [ADRs](05-architecture/adr.md), [data model](05-architecture/data-model.md) and [API specification](05-architecture/api-specification.md).
6. Record any new product or process decision in the [decision log](00-foundation/decision-log.md) before changing requirements.

## Engineering constraints

- One fact has one home. Requirements live in the PRD and stories; architecture in ADRs; tests in the quality documents. Link instead of copying.
- Every document keeps frontmatter with `id`, `domain`, `tier`, `status`, `version`, `depends_on` and `feeds`, and ends with completion criteria.
- Use the existing identifier scheme: `FR-`, `NFR-`, `US-`, `AC-`, `BR-`, `ADR-`, `TS-`, `SR-`, `RISK-`, `DEC-`, `API-`, `EVT-`, `MON-`.
- Never present an engineering target as a measured outcome, and never claim a certification or compliance status.
- State limits explicitly. Keep the demonstration-release wording for R1; do not describe a production system.
- UI prototype rules are in [`04-ux-ui/AGENTS.md`](04-ux-ui/AGENTS.md). The prototype is a reference, not evidence of user testing.
- Do not hand-edit `exports/`; regenerate the PDF with the DPP `export-pdf` script.
- Implementation prompts, skills and engineering evidence live in SDF; do not duplicate them here.

## Context loading strategy

1. Read this file.
2. Identify the task and its owning domain.
3. Read only the relevant domain `AGENTS.md` when one exists.
4. Open the specific document and the documents it cites.
5. Apply the constraints above and update the decision log when a decision is made.

Do not load the whole planning set for a single change. Use the document map in `README.md` to choose the smallest set of files.
