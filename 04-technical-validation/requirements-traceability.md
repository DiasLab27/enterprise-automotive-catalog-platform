# Requirements Traceability

Coverage is at **design level**. Evidence codes are in [assumptions](../10-references/assumptions.md).

| ID | Requirement | Origin | Priority | Component | Mechanism | Business value | Coverage | Evidence | Remaining gap | Acceptance criterion | Validation |
|---|---|---|---|---|---|---|---|---|---|---|---|
| FR-001 | A few hours | Explicit | Mandatory | Whole flow | Time budget, impact calculation, grouped load | Fresher offer | Insufficient evidence | E3, E6 | No baseline or benchmark | Four hours at p95 over ten full runs | POC-4 |
| FR-002 | Ingest sources | Explicit | High | Lambda, Glue | Contract per supplier, snapshots | Faster onboarding | Partially | E2, E3 | Hosting and API limits | Each source reloaded twice with the same result | POC-1 |
| FR-003 | Compatibility | Explicit | Mandatory | Rule engine | Expansion by rule shape | Right part | Fully | E3 | Real rules | All reference cases correct | Reference set |
| FR-004 | Impacted only | Explicit | High | Impact calculation | Complete part replacement | Less work | Partially | E3 | Change rate; publication still loads a full version | Same as full run, published in two hours | Weekly comparison, POC-3 |
| FR-005 | Versions and rollback | Explicit | High | Release, pointer | Immutable version | Safe release | Fully | E2, E3 | Application change | Rollback in ten minutes | POC-3 |
| FR-006 | Analysis-ready data | Explicit | High | Analytics tables | Coverage, change and quality tables | Better decisions | Partially | E3 | User questions | Three questions answered without an engineer | User test |
| FR-007 | Distribution | Explicit | Medium | S3, CloudFront | Manifest, signed access | Partner reach | Partially | E2, E3 | Partner formats | One partner completes full and change delivery | POC-5 |
| TEC-001 | Glue, S3, Lambda | Explicit | Mandatory | All | Clear role for each | Fits team | Fully | E1, E2 | None at design | Services used for stated role | Review |
| TEC-002 | PySpark | Explicit | Mandatory | Glue jobs | Standard DataFrame logic | Portability | Fully | E1, E2 | None at design | Business logic without Glue helpers | Code review |
| TEC-003 | MongoDB optimisation | Explicit | Mandatory | Serving model | Groups, indexes, versions | Fast reads | Partially | E2, E3 | Current schema and queries | Main queries within limit under load | POC-3 |
| TEC-004 | Terraform | Explicit | High | Foundation | Modules, state by environment | Repeatable | Fully | E1, E3 | Not run | Test account rebuilt | Rebuild |
| NFR-001 | Scalability | Explicit | Mandatory | Glue, layout | Parallel full run, skew handling | Growth | Partially | E3 | Volumes | 10x run completes with cost recorded | POC-4 |
| NFR-002 | Reads during generation | Inferred | High | Separate versions | Controlled load | Stable application | Partially | E3 | Cluster capacity | Read p95 within limit during load | POC-3 |
| NFR-003 | No partial catalogue | Inferred | High | Pointer, manifest | Single switch | Trust | Fully | E2, E3 | Two targets are not one transaction | No mixed version in session | Fault injection |
| DQ-001 | Quality | Explicit | Mandatory | Contracts, gate | Reference cases, limits, approval | Fewer returns | Fully | E3 | Thresholds | Planted errors blocked | Fault injection |
| SEC-001 | Access and isolation | Inferred | High | IAM, signed access | Prefix and role by partner | Confidentiality | Partially | E3 | Partner identity | Partner A cannot read B | Access test |
| SEC-002 | Data rights | Inferred | High | Contract metadata | Rights by supplier and channel | Lawful reuse | Partially | E3 | Contracts not seen | No export without a right | Rule test |
| OPS-001 | Deployment automation | Explicit | High | Delivery flow | Test, reference run, approval | Safe change | Fully | E3 | Existing tool | Failed reference case blocks release | Negative test |
| OPS-002 | Data administration | Explicit | High | Scheduled tasks | Compaction, retention, access review, onboarding | Less manual work | Partially | E3 | Current tasks unknown | Three manual tasks removed | Time study |
| OPS-003 | Monitoring | Inferred | High | Metrics, alerts | Stage times, freshness | Early action | Partially | E3 | Support model | Late run detected in 15 minutes | Alert test |
| DOC-001 | Documentation | Explicit | Medium | This repository, runbooks | Change with code | Knowledge transfer | Fully | E3 | Real operation | New engineer completes a run alone | Handover |
| FIN-001 | Cost | Explicit | High | Tags, model | Unit cost, break-even | Informed choice | Partially | E2, E3 | Real use | Cost per run published | Monthly review |
| LEAD-001 | Product and Business | Explicit | High | Rituals, gate | Shared rules and exceptions | Accepted result | Partially | E3 | Real stakeholders | Product signs release rules | Workshop |

## Coverage calculation

Fully counts 1, partially 0.5, insufficient evidence 0. All 23 requirements are in the denominator.

| Status | Count | Points |
|---|---|---|
| Fully | 9 | 9.0 |
| Partially | 13 | 6.5 |
| Insufficient evidence | 1 | 0.0 |
| **Total** | **23** | **15.5, that is 67 %** |

The requirement without evidence is the **main business goal**. This must be said before the percentage. Verified operational coverage is 0 %.
