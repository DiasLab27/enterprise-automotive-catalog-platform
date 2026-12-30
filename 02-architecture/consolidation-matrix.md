# Consolidation Matrix

| Component or decision | Source | Requirement | Purpose | Advantage | Limitation | Compatibility | Ops | Cost | Security | Scalability | Decision | Rationale | Validation |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AWS as single cloud | V0 | TEC-001 | Hosting | Matches the need | Provider dependency | High | Low | Usage | One identity model | High | KEEP | ADR-001 | None |
| Amazon S3 | All | TEC-001 | Storage and versions | Durable, simple | Object semantics | High | Low | Low | Strong | High | KEEP | | None |
| AWS Glue | V0 | TEC-001, TEC-002 | Spark jobs | No cluster to manage | Start time, tuning limits | High | Low | Per DPU-hour | IAM | High | KEEP | ADR-002 | POC-2, POC-4 |
| AWS Lambda | V0 | TEC-001 | Light events | Simple triggers | 30-minute limit | High | Low | Low | IAM | High | KEEP | Never for bulk computation | None |
| PySpark | V0, V3 | TEC-002 | Transformation | Portable skills | Shuffle cost | High | Medium | Compute | Neutral | High | KEEP | | Benchmark |
| MongoDB | V0, V1 | TEC-003 | Source and serving | Fits product documents | Growing arrays | High | Medium | To size | Roles | Medium | KEEP | ADR-009 | POC-1, POC-3 |
| MongoDB change capture | V1, V2 | FR-004 | Fresh changes | Captures deletes | Depends on hosting and log | Conditional | Medium | Continuous | Read rights | High | REQUIRES VALIDATION | ADR-006 | Hosting check |
| Supplier APIs and files | V1, V2 | FR-002 | Input | Existing practice | Uneven quality | High | Medium | Low | Per supplier | Medium | KEEP | With contracts | Contract test |
| ERP and CRM sources | V1, V2 | FR-002 | Prices and customers | Richer data | Not needed for compatibility | Conditional | Medium | Medium | Personal data in CRM | High | OPTIONAL | Price source only, no CRM in the core | Business case |
| Web scraping | V1 | FR-002 | Extra data | Coverage | Rights and stability | Low | High | Medium | Legal risk | Low | REMOVE | SEC-002 | None |
| Delta Lake | V1 to V3 | FR-005 | Tables with versions | ACID, portable to option B | Native AWS fit to compare with Iceberg | Conditional | Low | Low | Neutral | High | REQUIRES VALIDATION | ADR-003 | POC-2 |
| Databricks on AWS | V1 to V3 | NFR-001 | Processing | Optimised Spark, integrated governance | Second platform | High | Medium | DBU plus compute | Strong | High | OPTIONAL | Trigger in ADR-001 | POC-4 result |
| Lakeflow pipelines | V2, V3 | FR-004 | Declarative pipelines | Less code | Needs Databricks | Option B | Low | DBU | Strong | High | DEFER | Follows option B | None |
| dbt | V2, V3 | FR-006 | SQL models | Tests and docs | Another tool; duplicate Gold | Option B | Low | Low | Neutral | Warehouse | DEFER | One transformation engine first | None |
| Dagster | V1, V3 | OPS-001 | Orchestration | Asset view | Service to run | High | Medium | Medium | Secrets | Medium | REPLACE | Step Functions, ADR-007 | None |
| Unity Catalog | V1 to V3 | SEC-001 | Governance | Fine rights | One metastore per region | Option B | Low | Included | Strong | High | DEFER | Follows option B | None |
| Central hub in Azure | V1, V2 | SEC-001 | Cross-cloud governance | Single view in theory | Does not enforce rights in AWS | Low | High | Extra | Extra trust path | n/a | REMOVE | ADR-011 | None |
| Microsoft Purview | V1 | SEC-001 | Catalogue | Known product | Support ends 12 Nov 2027 | Low | Medium | Medium | Neutral | n/a | REMOVE | ADR-011 | None |
| Microsoft Entra ID | V1, V2 | SEC-001 | Identity | Company directory | Needs federation to AWS | High | Low | Low | Strong | High | OPTIONAL | Only if it is the company directory | Login test |
| Azure DevOps | V1, V2 | OPS-001 | Delivery | Approvals | Vendor tool | High | Low | Low | Federated | High | OPTIONAL | Use the existing delivery tool | None |
| Terraform | All | TEC-004 | Infrastructure | Reproducible | State protection | High | Medium | None | Strong | High | KEEP | Explicit need | Rebuild |
| Delta Sharing | V1 to V3 | FR-007 | Partner tables | Live data | Partner capability | Conditional | Low | Egress | Strong | High | DEFER | Files first | Partner survey |
| Cloudflare R2 | V1 to V3 | FR-007 | Low read cost | No egress fee | Copy, provider, rights | Conditional | Medium | Break-even | Second access model | High | DEFER | ADR-010 | POC-5 |
| CloudFront | Review | FR-007 | Delivery | Same cloud, plans with allowance | Account eligibility | High | Low | Low | Signed access in every plan | High | KEEP (added) | ADR-010 | POC-5 |
| Z-order and Bloom filters | V1, V3 | NFR-001 | File pruning | Selective reads | Applied to partition key; unmeasured | Low | Medium | Rewrite | Neutral | Medium | REMOVE | Start with partition and sort | Benchmark |
| Compatibility graph | V1, V2 | FR-003 | Relationships | Clear concept | Another database | n/a | High | Medium | Neutral | Medium | MERGE | Rules and edge table, ADR-004 | Reference cases |
| Incremental generation | V1 to V3 | FR-004 | Less work | Faster runs | Drift | High | Medium | Lower | Neutral | High | KEEP | Corrected, ADR-005 | Compare with full run |
| Periodic full run | Review | DQ-001 | Detect drift | Truth reference | Extra compute | High | Low | Small | Neutral | High | KEEP (added) | ADR-005 | Weekly |
| Versioned publication | V1, V2 | FR-005 | Release and rollback | Safe change | Space for versions | High | Medium | Storage | Neutral | High | KEEP | Atomic pointer added, ADR-008 | POC-3 |
| Data contracts | V2 | DQ-001 | Supplier obligations | Early rejection | Negotiation | High | Low | Low | Neutral | High | KEEP | | Contract test |
| Vehicle number as key | V3 | FR-003 | Vehicle identity | Precise | Wrong grain for a catalogue | Low | High | High | May be personal data | Low | REPLACE | Configuration key, ADR-004 | Reference cases |

**Result: 31 decisions.** 13 KEEP (two added by this review), 5 DEFER, 4 OPTIONAL, 4 REMOVE, 2 REPLACE, 2 REQUIRES VALIDATION and 1 MERGE.
