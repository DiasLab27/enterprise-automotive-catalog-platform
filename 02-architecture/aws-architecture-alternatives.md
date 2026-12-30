# AWS Architecture Alternatives

## Option A: AWS native, selected

```mermaid
flowchart LR
  M[(MongoDB)] --> G[Glue and PySpark]
  S[Suppliers] --> L[Lambda] --> R[(S3)]
  R --> G --> T[(S3 tables)] --> P[Versioned release]
  P --> MS[(MongoDB serving)]
  P --> C[CloudFront]
  F[Step Functions] -.-> G
```

**For:** matches the stated stack and uses few services. **Against:** less integrated development and lineage; tuning control is limited. **Falsified if** the benchmark cannot meet the window after the join, skew and file corrections.

## Option B: AWS with Databricks

```mermaid
flowchart LR
  M[(MongoDB)] --> I[Ingestion to S3]
  S[Suppliers] --> I
  I --> D[Databricks<br/>pipelines and dbt]
  D --> T[(Delta tables)] --> P[Versioned release]
  U{{Unity Catalog}} -.-> D
  P --> MS[(MongoDB serving)]
```

**For:** strong Spark environment, integrated lineage and fine-grained access. **Against:** second platform, contract and skills; the MongoDB load remains the same. **Chosen if** one trigger is met:

1. Tuned Glue misses the window, and the same workload on Databricks meets it.
2. Three or more teams need shared governed tables and lineage.
3. The company already operates Databricks.

## Option C: Multi-cloud distribution

```mermaid
flowchart LR
  A[AWS storage and compute] --> D[Databricks lakehouse]
  D --> R[(Cloudflare R2 copy)]
  D --> H[Governance in several places]
  R --> P[Partners]
  H -.-> P
```

**For:** low cost for very frequent downloads and possible provider independence. **Against:** second identity and access model, copied data, more failure modes. **Rejected** for the core. Its useful part, R2 distribution, can be added to option A or B without a second compute cloud.

## Feasibility findings

| Assumption in earlier designs | Finding |
|---|---|
| One Unity Catalog metastore can govern AWS and Azure | A metastore belongs to one region of one cloud. Sharing connects metastores; lineage and access control do not cross |
| Central hub makes governance central | It can centralise **policy decisions**. Enforcement stays federated in each platform |
| R2 removes egress | Reads from R2 have no egress fee, but the copy leaves AWS and is charged |
| Deep clone keeps everything | It copies data and can be refreshed, but history and catalogue tags are not copied |
| Any optimised table can be shared from R2 | Tables with Liquid Clustering and V2 checkpoint cannot |
| Sharing the original table uses the copy | No. The share must reference the R2 replica |
| Revocation protects data | It stops future access only |
| Replica is always consistent | It has the version of its last successful refresh; a manifest must identify it |

The scored comparison is in [architecture alternatives](architecture-alternatives.md).
