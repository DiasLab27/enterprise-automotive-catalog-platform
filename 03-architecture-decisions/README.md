# Architecture Decision Records

"Accepted at design" means decided on paper. No decision has been confirmed by operation.

| ADR | Decision | Question answered |
|---|---|---|
| [001](ADR-001.md) | AWS native platform, with triggers for Databricks | Which option? |
| [002](ADR-002.md) | Glue for Spark, version pinned after a test | Why not another engine? |
| [003](ADR-003.md) | Delta tables, compared with Iceberg before foundation | Which table format? |
| [004](ADR-004.md) | Rules expanded to relationships at configuration grain | How is compatibility modelled? |
| [005](ADR-005.md) | Incremental by impacted part, verified by full runs | How do we go faster safely? |
| [006](ADR-006.md) | Watermark and key comparison first, change stream later | How do we read MongoDB? |
| [007](ADR-007.md) | Step Functions for order, Lambda for light events | Who controls the run? |
| [008](ADR-008.md) | Immutable releases and one active pointer | How do we publish and roll back? |
| [009](ADR-009.md) | Separate, grouped serving collections in MongoDB | How do we optimise MongoDB? |
| [010](ADR-010.md) | S3 and CloudFront first, R2 by break-even | How do partners download? |
| [011](ADR-011.md) | Governance in AWS, no hub in another cloud | Who governs? |
