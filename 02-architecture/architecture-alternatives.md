# Architecture Alternatives: Scored Comparison

Options are described in [AWS architecture alternatives](aws-architecture-alternatives.md). Scores from 1 to 5 are architect judgement (E3).

| Criterion | Weight | A: AWS native | B: AWS and Databricks | C: Multi-cloud | Main reason |
|---|---|---|---|---|---|
| Business alignment | 12 | 5 | 4 | 3 | A answers the named need |
| Compatibility with existing | 12 | 5 | 3 | 2 | Glue, S3, Lambda already expected |
| Migration effort | 8 | 4 | 3 | 2 | Fewer new platforms |
| Performance | 12 | 3 | 4 | 4 | Not measured; B has more engine options |
| Scalability | 8 | 4 | 5 | 5 | All use distributed Spark |
| Reliability | 8 | 4 | 4 | 3 | More transfers in C |
| Security | 7 | 4 | 4 | 3 | Two access models in C |
| Operational complexity | 8 | 4 | 3 | 1 | Providers and copies |
| Skills | 6 | 4 | 3 | 2 | |
| Vendor lock-in | 4 | 3 | 3 | 3 | Each option moves dependency |
| Cost | 7 | 4 | 3 | 2 | Includes people |
| Time-to-market | 6 | 4 | 3 | 2 | |
| Reversibility | 2 | 4 | 3 | 2 | |
| **Weighted score** | **100** | **4.08** | **3.55** | **2.71** | |

Totals: A = 408, B = 355, C = 271, divided by 100.

## Sensitivity

If performance counts double (24, with other weights reduced in proportion), A scores 3.93 and B 3.61. The order does not change.

Performance is also a **condition**, not only a score. If tuned Glue fails the agreed window, option A is eliminated whatever its total.

## Simpler alternatives

| Alternative | When it is right |
|---|---|
| Improve the existing process only | Baseline shows that waiting and manual steps dominate |
| MongoDB aggregation | Few million relationships and no load conflict |
| Relational database | Rules and relationships fit on one server and the team knows SQL well |
| Search engine for serving | Text and filter search is the main user need |

The second and third options must be tested against real volumes before funding a distributed platform. At 200 million relationships, a well-indexed relational database is still possible. Spark is preferred because it is an explicit constraint and because full recalculation is parallel, not because the volume is impossible elsewhere.
