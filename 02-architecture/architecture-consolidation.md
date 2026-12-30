# Architecture Consolidation

## Inputs

| Version | Source | Nature |
|---|---|---|
| V0 | SRC-AUTO-001 | Need: AWS, Glue, S3, Lambda, MongoDB, PySpark, Terraform |
| V1 | SRC-AUTO-002 | Diagram "factory, warehouse, storefront" across two clouds and R2 |
| V2 | SRC-AUTO-003 | Diagram of the same idea as a flow: ingest, process, optimise, govern, distribute |
| V3 | SRC-AUTO-005 | Author's prototype on Databricks |
| N | SRC-AUTO-004 | Author's comparison notes and cost calculations |

## Reading the versions

### V1
- **Strong:** clear metaphor, bronze to gold flow, awareness of egress, versioned distribution.
- **Weak:** a central governance hub in another cloud controls an AWS platform. MongoDB and Glue are not central, although the need names them. Monthly savings are displayed without a calculation.

### V2
- **Strong:** incremental processing and data contracts are visible.
- **Weak:** the logical flow hides which engine does what. Publication has no atomic switch.

### V3, prototype
- **Strong:** compatibility model, tests on generated data, modular infrastructure.
- **Weak:** MongoDB, Glue and Lambda are absent. I found no evidence of a complete run.

**The main conclusion is uncomfortable: my earlier design answered a more fashionable question than the one asked.**

## Findings from reviewing the prototype

| ID | Finding | Consequence | Correction |
|---|---|---|---|
| F-01 | The compatibility model selects a drivetrain field that its source structure does not contain | The transformation would fail | Contract test before build |
| F-02 | The incremental filter compares ingestion time with the last write time of the target | Rows arriving during a run can be skipped | Snapshot or batch identifier |
| F-03 | In the dbt models, a price or part change is not propagated to denormalised compatibility rows | Stale catalogue | Impacted-entity calculation |
| F-04 | In the dbt models, counts by vehicle or part are not updated when only compatibility changes | Wrong indicators | Dependency map |
| F-05 | An empty engine code never matches the equality join used to count parts by vehicle; an open-ended year fails in the same way | Universal parts are missing from each vehicle's available-parts count; the compatibility row itself remains | Explicit wildcard in the rule |
| F-06 | The vehicle join can return several rows for one vehicle key | Ambiguous merge in dbt, duplicate rows in the pipeline version | One row per key, tested |
| F-07 | Change order uses ingestion time | An old update can overwrite a new one | Source version |
| F-08 | The external share points to the source tables, not to their R2 copy | The expected egress benefit does not exist | Reviewed in [ADR-010](../03-architecture-decisions/ADR-010.md) |
| F-09 | Gold tables are defined in two tools | Two versions of truth | One engine |
| F-10 | Savings and speed gains are stated without a measurement | Claims cannot be defended | Removed and recalculated |

These findings come from reading the code, not from execution.

## The cost correction

The notes calculate partner egress for 40 GB a day, 12 partners and 30 days, and give 8,640 USD per month. The volume is 14,400 GB. At the list price of 0.09 USD per GB after 100 free GB, the result is **about 1,287 USD**. The earlier figure was about 6.7 times too high. This single correction changes the case for a multi-cloud design. See the [break-even analysis](../04-technical-validation/finops-break-even-analysis.md).

## Contradictions resolved

| Topic | Contradiction | Resolution |
|---|---|---|
| Engine | Need says Glue; designs say Databricks | Glue first, Databricks as an option with triggers |
| Governance | One central catalogue for several clouds | Not possible as drawn: a Unity Catalog metastore belongs to one region |
| Orchestration | Dagster, workflows and scripts | Step Functions |
| Compatibility | Graph in diagrams, joins in code | Rules plus an edge table |
| Grain | Vehicle identification number against model configuration | Configuration |
| Distribution | R2 presented as obvious | S3 and CloudFront first |

## States

Original: V0 to V3. Consolidated: the [matrix](consolidation-matrix.md). Recommended target: [option A](aws-architecture-alternatives.md). MVP: [one part category](../06-delivery-strategy/mvp-to-enterprise.md). Extensions: change streams, Databricks, R2 and sharing.

Atomic publication, impacted-entity calculation and periodic full comparison are **additions of this review**.
