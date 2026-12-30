# Failure Mode Analysis

Theoretical stress test. Nothing was executed. "Existing" means present in earlier designs.

| # | Scenario | Affected | Expected behaviour | Existing | Added | Test and success criterion | Residual |
|---|---|---|---|---|---|---|---|
| 1 | Supplier sends ten times more data | Intake, compatibility | Wait in S3, full run if impact is high | Auto-scaling | Threshold, lease | Send 10x; current catalogue stable | Medium |
| 2 | Volume grows by 100 | All | New read model | None | Stop expanding universal rules | Paper model, then sample | High |
| 3 | Source database unavailable | Extraction | Current version stays | None explicit | Raw snapshot, date displayed | Block access; no partial release | Low |
| 4 | Glue unavailable | Generation | No new version | None | Rerun, rebuild elsewhere if prolonged | Stop job; resume | Medium |
| 5 | Workflow stops midway | Run | Resume failed step | Partial | Run paths, lease | Stop each step once | Low |
| 6 | Supplier renames a column | Supplier | Batch refused | Schema merge | Contract | Rename field; no null expansion | Low |
| 7 | Duplicate delivery | Intake | Ignored | Partial | Checksum | Send twice; equal result | Low |
| 8 | Older event arrives late | Parts | History only | Faulty (F-07) | Source version | Send v3 then v2 | Low |
| 9 | Part deleted | Catalogue | Relationships removed | None | Key comparison | Delete one; absent in next version | Low |
| 10 | Wrong fitment published | Buyers | Rollback, partner notice | Table history | Pointer, rejected status | Drill under 10 minutes | Medium |
| 11 | Two releases compete | Pointer | Second switch refused | None | Conditional update | Start both; one succeeds | Low |
| 12 | MongoDB slows during load | Applications | Load slows or stops | None | Backpressure | Load under traffic | Medium |
| 13 | One task runs for hours | Compatibility | Stage alert | Adaptive execution assumed | Universal path | Skewed dataset | Medium |
| 14 | Credential expires | Extraction | Run fails early | None | Rotation test, pre-check | Expire in test | Low |
| 15 | Partner link stolen | Partner files | Access expires or is revoked | R2 token | One path and short life | Revoke within one hour | Low |
| 16 | Cost doubles | Compute | Cap and alert | None explicit | Maximum duration | Loop in test | Low |
| 17 | R2 replica is stale | Partners | Old version identified | None | Manifest version | Skip refresh | Medium |
| 18 | Provider must change | Platform | Code and tables move | Delta | Portable PySpark, plain exports | Run reference job elsewhere | Medium |

No agent or language model is part of the target, so related scenarios are not applicable.
