# Integration Validation

References are in [official documentation](../10-references/official-documentation.md), read on 30 December 2026. Nothing was tested for this study.

| Source | Target | Mechanism | Supported configuration | Version | Authentication | Format | Failure handling | Security | Reference | Status | Proof of concept |
|---|---|---|---|---|---|---|---|---|---|---|---|
| MongoDB | Glue | MongoDB connection for Spark | Glue 4.0 and later; partitioner options | To pin | Secret in vault | Documents | Restart from boundary | Private network, read-only | D-02 | DOCUMENTED SUPPORT | POC-1, POC-2 |
| MongoDB | Glue job bookmark | Built-in progress tracking | Not documented for MongoDB | n/a | n/a | n/a | Own boundary table | n/a | D-02 | UNVERIFIED | Not used |
| MongoDB | S3 | Change stream consumer | Replica set or sharded cluster | 6.0+ for before and after images | Read role | Events | Resume token within log window | Limited collections | D-03 | CUSTOM INTEGRATION REQUIRED | Later phase |
| Self-hosted MongoDB | S3 | AWS DMS | Operation log kept long enough | Current | Source user | Change files | Task restart | Private network | D-04 | CONDITIONALLY SUPPORTED | If hosting matches |
| MongoDB Atlas | S3 | AWS DMS | Not supported as source | Current | n/a | n/a | n/a | n/a | D-04 | NOT SUPPORTED | None |
| Glue | Delta or Iceberg on S3 | Native table libraries | Versions listed by Glue release | 5.1 or 6.x | Job role | Table format | Transaction by table | Encryption | D-01 | DOCUMENTED SUPPORT | POC-2 |
| Athena | Delta or Iceberg tables | Catalogue table | Delta: read only, no time travel. Iceberg v2: read and write | Current | Role | Table format | Query error | Fine rights | D-15 | DOCUMENTED SUPPORT | POC-2 |
| Glue | Serving MongoDB | Spark connector | Batch write | To pin | Write role on candidate | Documents | Rebuild candidate | No access to pointer | D-05 | DOCUMENTED SUPPORT | POC-3 |
| Release job | S3 manifest | Conditional write | If-Match and If-None-Match | Current | Job role | JSON | Conflict response, retry | Release prefix | D-06 | DOCUMENTED SUPPORT | POC-3 |
| S3 | Lambda | Event | Standard AWS pattern, page not read | Current | Service role | Event | Retry, failure queue | Prefix | None | UNVERIFIED | Pilot |
| S3 | CloudFront | Origin | Pricing plans documented; signed access included in every plan; account eligibility to check | Current | Signed access | Files | Client retry | Partner path | D-07 | CONDITIONALLY SUPPORTED | POC-5 |
| Databricks | R2 | Deep clone and share of replica | Unity Catalog, runtime 14.3+, compatible layout | Current | R2 credential | Delta | Refresh again | Second policy set | D-08 | CONDITIONALLY SUPPORTED | POC-5 if triggered |
| Unity Catalog AWS | Unity Catalog Azure | Single metastore | One region, one cloud | Current | n/a | n/a | n/a | n/a | D-09 | NOT SUPPORTED | None |
| Unity Catalog AWS | Unity Catalog Azure | Sharing | Between metastores | Current | Databricks identity | Tables | Retry | Rights set at each side | D-09 | DOCUMENTED SUPPORT | If triggered |

## Proofs of concept

| ID | Question | Success | If it fails |
|---|---|---|---|
| POC-1 | How fast can MongoDB be read safely? | Inside 45 minutes; replica delay below agreed limit | Export, longer window or change stream |
| POC-2 | Which Glue version and table format work together? | Read, replace, past version and analytics query pass | Previous Glue version or other format |
| POC-3 | Can a version load and switch under read traffic? | Read p95 within limit, no mixed version, rollback in ten minutes | Separate serving cluster |
| POC-4 | Does the full flow meet four hours at 1x and complete at 10x? | p95 under four hours over ten 1x runs | Tune, then compare option B |
| POC-5 | Which delivery path is cheapest and secure? | Partner isolation, revocation and measured cost | Direct S3 with changes only |
