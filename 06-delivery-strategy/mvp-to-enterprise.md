# From MVP to Enterprise

## Minimum viable architecture

| Included | Excluded |
|---|---|
| One part category with exact, universal and excluded cases | All categories |
| Two suppliers and one MongoDB source | API for each supplier |
| Full run | Incremental run |
| Glue, S3, Step Functions, small intake Lambda | Databricks, Dagster, dbt |
| Contracts, quarantine, reference cases | Automatic rule suggestions |
| Versioned MongoDB collections, pointer, rollback | R2, sharing protocols |
| Two access paths | Text-search engine |

The category must be **representative, not easy**. It needs universal parts and exclusions, but no safety-critical part for the first publication.

## Hypotheses

| Hypothesis | Test | If false |
|---|---|---|
| Computation is a relevant delay | Baseline | Improve process |
| Suppliers can declare empty values | Two contracts | Review queue and lower automation |
| Three serving versions fit | POC-3 | Separate cluster |
| Glue is sufficient | POC-4 | Tune, then option B |
| Experts can review exceptions daily | Pilot | Narrower limits or fewer categories |

## Growth

| Step | Trigger | Addition |
|---|---|---|
| Incremental | Full run trusted and longer than one hour | Impact calculation |
| Change stream | Freshness under one hour needed | Consumer and monitoring |
| CloudFront | More than two partners or repeated downloads | Partner paths |
| Databricks | One ADR-001 trigger | Option B on the same contracts |
| R2 | Break-even met | Replica with manifest |
| Search engine | Text search not acceptable in MongoDB | Search index by version |
| Universal rules at read time | Relationship growth near x100 | New read model |

## Business value at MVP

Measure time from supplier update to publication, manual hours, corrected fitment errors and coverage. Compare with the baseline, never with an assumed figure.
