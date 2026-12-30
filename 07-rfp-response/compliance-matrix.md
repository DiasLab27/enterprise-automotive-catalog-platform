# Compliance Matrix

| Family | Requirements | Fully | Partially | Insufficient evidence | Main open point |
|---|---|---|---|---|---|
| Functional | 7 | 2 | 4 | 1 | Four-hour objective not measured |
| Technology | 4 | 3 | 1 | 0 | Current MongoDB schema and queries |
| Non-functional | 3 | 1 | 2 | 0 | Volumes and load |
| Data quality | 1 | 1 | 0 | 0 | Thresholds to agree |
| Security | 2 | 0 | 2 | 0 | Rights and partner identity |
| Operations | 3 | 1 | 2 | 0 | Existing tasks and support |
| Documentation | 1 | 1 | 0 | 0 | Test with a newcomer |
| Financial | 1 | 0 | 1 | 0 | Real use |
| Leadership | 1 | 0 | 1 | 0 | Real stakeholders |
| **Total** | **23** | **9** | **13** | **1** | |

Coverage: (9 + 13 × 0.5) / 23 = 67 %. Details are in the [traceability matrix](../04-technical-validation/requirements-traceability.md).

## Compliance with named technologies

| Named technology | Used | Role |
|---|---|---|
| Glue | Yes | Extraction, transformation, release build |
| S3 | Yes | Raw data, tables, releases |
| Lambda | Yes | Intake and notifications |
| MongoDB | Yes | Source and versioned serving |
| PySpark | Yes | Business transformation |
| Terraform | Yes | Infrastructure |

## Deviations from earlier designs

Databricks, dbt, Unity Catalog and R2 are not in the first target. Each has a trigger. The Azure hub, Purview and web scraping are removed.
