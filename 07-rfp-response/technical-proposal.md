# Technical Proposal

*Response to an anonymised request, prepared as an independent portfolio study.*

## 1. Understanding of the challenge

The request combines speed, correctness, AWS constraints and MongoDB optimisation. The risk is to optimise Spark while the time is lost elsewhere, or to publish faster and spread errors faster.

## 2. Solution

Lambda registers deliveries. Glue reads MongoDB and supplier data, checks them, expands rules and builds a release. MongoDB serves bounded groups by version. S3 and CloudFront deliver partner files. Step Functions controls the run. See the [high-level design](../02-architecture/high-level-design.md).

## 3. Key arguments

| Requirement | Decision | Mechanism | Benefit | Trade-off | Evidence | Validation |
|---|---|---|---|---|---|---|
| A few hours | Time budget by stage | Model, full run, impact calculation | Work on real bottleneck | Baseline delays build | Hypothetical model | POC-4 |
| Correct fitment | Rules at configuration grain | Explicit `ANY`, `UNKNOWN` and exclusions | Explainable result | Supplier effort | Prototype defects | 300 cases |
| Incremental generation | Complete replacement by impacted part | Impact map and weekly full comparison | Handles removals | Two modes | Design | Four comparisons |
| Consistent publication | Immutable version and pointer | Conditional single-document update | No mixed catalogue | Extra storage | Database and storage documentation | POC-3 |
| MongoDB optimisation | Bounded groups for two access paths | Fewer documents and useful indexes | Short load, simple reads | Duplicate data | Model and document limit | POC-3 |
| AWS stack | Option A | Glue, S3, Lambda, Terraform | Fits skills and need | Less integrated lineage | Scored options | POC-2, POC-4 |
| Lower distribution cost | Send changes, then CloudFront | Manifest and delta files | Less traffic | Partner change | Corrected calculation | One month measured |
| Data integrity | Contracts and gate | Blocking checks and expert exceptions | Errors stop early | Some manual work | Design | Fault injection |

## 4. Non-functional strategies

- **Performance:** correct the join, treat skew, group documents, then add capacity ([model](../04-technical-validation/performance-review.md)).
- **Scalability:** designed for scalability to test at 10x; a different read model at 100x ([review](../04-technical-validation/scalability-review.md)).
- **Reliability:** generation can fail while the catalogue stays available ([review](../04-technical-validation/reliability-review.md)).
- **Security:** isolated suppliers and partners ([review](../04-technical-validation/security-review.md)).
- **FinOps:** cost per million relationships and corrected break-even ([review](../04-technical-validation/finops-review.md)).

## 5. Delivery

265 person-days of direct effort to go-live, or roughly 540 of funded team capacity over about eight months, with a stop decision after 25 days ([playbook](../06-delivery-strategy/from-scratch-playbook.md)).

## 6. Main risks

Real delay outside the platform, wrong safety-related fitment and mixed publication. See the [register](../05-production-readiness/risk-register.md).

## 7. Assumptions and exclusions

Read access to a MongoDB secondary, expert time and an application able to read a version pointer. Excluded: customer application redesign, supplier contract negotiation and legal opinion.

## 8. Acceptance

All reference cases correct, p95 under four hours over ten runs, no mixed read during fault injection, rollback in ten minutes, partner isolation and two parallel catalogues explained.

## 9. Recommendation

Start with the clock, not with the cluster. Select option A, keep B testable and do not fund option C.
