# Attribution

PeopleOS is a planning-artifact repository. Its documents have two sources plus original writing.

## 1. ChatGPT planning session

A substantial part of the product content originates from a ChatGPT conversation about "PeopleOS" — an enterprise HR operations and workflow management platform. That session produced the product vision, scope, personas sketch, functional requirements (FR-01 – FR-08), business rules (by lettered groups), workflow status lifecycle, technical architecture sketch, NFR table, QA strategy, roadmap milestones and risk list.

In this repository those ideas were **reorganized, renumbered into the framework's id scheme, and expanded**. Where a document continues that source, it may note the mapping (for example, [Business Rules](03-requirements/business-rules.md) §5 maps the original `BR-T01`/`BR-E01`/`BR-W01`/`BR-L01` ids to `BR-001` onward).

The ChatGPT session is not treated as an authoritative or verified source. Claims in it were labeled as hypotheses or engineering goals, not as findings or production results.

## 2. Digital Product Planning Framework

The document structure, front-matter schema, canonical-id rules and validator scripts come from the **Digital Product Planning Framework**:

- Repository: https://github.com/RakhaYandra/dpp
- License: documents under CC BY 4.0; scripts under MIT (see the framework's `LICENSE` and `LICENSE-CONTENT.txt`).

This project is scaffolded from the framework's `enterprise` profile. The templates' section headings and completion-criteria structure are reused under that license. This repository does not copy the framework's `templates/`, `guides/`, `scripts/` or `checklists/` directories; it contains only the filled project documents.

## 3. Written for this repository

The following were written specifically for this repository, not taken from either source above. Where such material sits inside a document that otherwise continues the source, it opens with a `> Written for this repository…` note and is generally shipped as `status: draft`:

- All of `07-quality/` (test strategy, plan, scenarios, cases, performance/security test plans, test data, UAT) — the source named a testing pyramid and ten critical scenarios; the scenarios, cases and traceability were authored here.
- All of `08-security/` (security requirements, threat model, privacy, data classification, access-control matrix, compliance assessment) — the source named security as a principle; the `SR-`/`TH-`/`PD-`/`CMP-` catalogues were authored here.
- The threat catalogue (TH-01 – TH-08), monitoring rules (MON-001 – MON-006) and analytics events (EVT-001 – EVT-012).
- All of `09-release-ops/` and `10-analytics/`.
- The four documents in `packages/enterprise/`.
- This `README.md` and this `ATTRIBUTION.md`.

## 4. Not claimed

Nothing here is certified or production-proven. No compliance certification (ISO 27001, SOC 2, PCI DSS, or any data-protection attestation) has been obtained, and no document claims otherwise. The product has no customers and no production deployment.
