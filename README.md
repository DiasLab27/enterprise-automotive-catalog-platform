# Enterprise Automotive Catalog Platform

**How can a monthly catalogue generation become a platform able to publish updated catalogues within a few hours, while controlling cost, risk and operational complexity?**

> Independent architecture case study and professional portfolio. It was not commissioned by any organisation. It describes a target that has **not** been deployed and contains no implementation code.

## Executive summary

A catalogue says which part fits which vehicle. Releasing it once a month does not prove that computation is slow, so this study starts with a clock. It then proposes an AWS platform that calculates fitment from rules, builds a complete new version, checks it and makes it visible with one switch.

Three options were scored on thirteen criteria. The simplest one, AWS native, was selected. An error in the author's earlier cost notes was corrected: 8,640 USD a month becomes about 1,287, and this removes the main argument for a multi-cloud design.

| Result | Value | What it means |
|---|---|---|
| Design coverage | 67 % of 23 requirements | [Method and gaps](04-technical-validation/requirements-traceability.md); the speed objective has no evidence yet |
| Design readiness | 3.3 / 5 | Ready for baseline and proofs |
| Operational readiness | 0.7 / 5 | No evidence of a complete run |
| Self-assessed board decision | Design conditionally approved, production **No-Go** | [Assessment](05-production-readiness/go-no-go-assessment.md) |

## Business problem

Parts multiply by vehicle configurations. Rules contain exceptions, and an empty value may mean "all" or "unknown". A mistake can put the wrong brake part on sale. The platform must be faster **without spreading errors faster**.

## Architecture

![Platform architecture: parts, vehicles and rules flow through AWS Glue, a candidate catalogue is checked, then one pointer publishes it](02-architecture/diagrams/platform-architecture.png)

**[Architecture on one page](ARCHITECTURE.md)**: context, both diagrams, and why each choice was made for scalability, robustness, cost and optimisation, with possible extensions.

## Key decisions

| Decision | Reason | Accepted cost |
|---|---|---|
| [AWS native](03-architecture-decisions/ADR-001.md) | Matches the need; bottlenecks are not proven to be the engine | Less integrated lineage |
| [Rules at configuration grain](03-architecture-decisions/ADR-004.md) | Explainable and removable relationships | Many rows |
| [Full run first, increment second](03-architecture-decisions/ADR-005.md) | An increment needs a truth to compare with | Two modes later |
| [Immutable version and pointer](03-architecture-decisions/ADR-008.md) | No mixed catalogue, quick rollback | Extra storage |
| [Grouped MongoDB documents](03-architecture-decisions/ADR-009.md) | Database load may exceed Spark time | Duplicated data |

## Highlights

- **Performance.** The model gives about 1.6 to 5.8 hours under hypotheses. The largest difference is document design, not Spark capacity.
- **Security and governance.** Suppliers, processing, serving and partners are isolated. Each relationship keeps its source rule.
- **Scalability.** Designed for scalability with a test at 10x. At 100x the read model changes.
- **FinOps.** Cost per million relationships, corrected egress and explicit break-even.
- **Reliability.** Generation can fail while the current catalogue remains available.

## Trade-offs to discuss

Simplicity against integrated tooling. Expanded relationships against storage. Extra versions against safe rollback. Strict meaning of empty values against supplier effort.

## Main risks

| Risk | Mitigation |
|---|---|
| The delay is outside the platform | Timed baseline and stop rule |
| Wrong safety-related fitment | Reference cases and expert approval |
| Mixed catalogue | Pointer and session pinning |

Full [risk register](05-production-readiness/risk-register.md) and [blockers](05-production-readiness/production-blockers.md).

## Roadmap

Baseline in 25 person-days, MVP after 140, go-live after 265, over about eight months. This is direct effort; the funded team capacity is about 540 person-days. See the [playbook](06-delivery-strategy/from-scratch-playbook.md) and [roadmap](06-delivery-strategy/implementation-roadmap.md).

## Reading paths

| Reader | Time | Path |
|---|---|---|
| Recruiter or executive | 5 min | This page, then sections 1 and 2 of the [architecture page](ARCHITECTURE.md) and the [executive summary](07-rfp-response/executive-summary.md) |
| Technical hiring manager | 15 min | [Architecture page](ARCHITECTURE.md), [Overview](02-architecture/architecture-overview.md), [generation strategy](02-architecture/catalog-generation-strategy.md), [options](02-architecture/aws-architecture-alternatives.md) |
| Principal architect | 45 min | [Consolidation](02-architecture/architecture-consolidation.md), [incremental computation](02-architecture/incremental-computation.md), [processing](02-architecture/distributed-processing-strategy.md), [MongoDB](02-architecture/mongodb-optimization.md), [performance model](04-technical-validation/performance-review.md), [break-even](04-technical-validation/finops-break-even-analysis.md) |

## Repository map

| Folder | Content |
|---|---|
| [01-business-context](01-business-context/business-problem.md) | Problem, [requirements](01-business-context/requirements.md), [success criteria](01-business-context/success-criteria.md) |
| [02-architecture](02-architecture/architecture-overview.md) | [High-level](02-architecture/high-level-design.md) and [low-level design](02-architecture/low-level-design.md), [scores](02-architecture/architecture-alternatives.md), [components](02-architecture/component-catalog.md), [publication](02-architecture/catalog-publication.md) |
| [03-architecture-decisions](03-architecture-decisions/README.md) | Eleven ADRs |
| [04-technical-validation](04-technical-validation/requirements-traceability.md) | [Integrations](04-technical-validation/integration-validation.md), [security](04-technical-validation/security-review.md), [scalability](04-technical-validation/scalability-review.md), [reliability](04-technical-validation/reliability-review.md), [governance](04-technical-validation/governance-review.md), [FinOps](04-technical-validation/finops-review.md), [operations](04-technical-validation/operational-excellence.md) |
| [05-production-readiness](05-production-readiness/production-readiness-scorecard.md) | [Design score](05-production-readiness/design-readiness-scorecard.md), [failure modes](05-production-readiness/failure-mode-analysis.md), [validation plan](05-production-readiness/validation-plan.md), [recovery](05-production-readiness/disaster-recovery.md) |
| [06-delivery-strategy](06-delivery-strategy/from-scratch-playbook.md) | [MVP](06-delivery-strategy/mvp-to-enterprise.md), [team](06-delivery-strategy/team-and-raci.md), [first 90 days](06-delivery-strategy/30-60-90-day-plan.md) |
| [07-rfp-response](07-rfp-response/technical-proposal.md) | Proposal, [compliance](07-rfp-response/compliance-matrix.md), [value](07-rfp-response/business-value.md), [differentiators](07-rfp-response/architecture-differentiators.md) |
| [10-references](10-references/assumptions.md) | [Sources](10-references/anonymized-source-inventory.md), assumptions, [documentation](10-references/official-documentation.md), [glossary](10-references/glossary.md) |

## Author

Said Mohamed, Data & AI Architect.
