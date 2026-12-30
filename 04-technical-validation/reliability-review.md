# Reliability Review

## Guarantees

| Step | Guarantee | Mechanism |
|---|---|---|
| Intake | Each delivery registered at least once; duplicates ignored | Checksum and failure queue |
| Extraction | Repeatable for a committed interval | Boundary table and overlap |
| Compatibility | Same inputs and code give the same relationships | Deterministic rules, stable keys |
| Release | Complete or unpublished | Manifest and gate |
| Application read | One version during a session | Version pinning |
| Partner files | Complete files listed by a manifest | Manifest written last |

## Failure handling

| Failure | Retry | Then |
|---|---|---|
| Lost worker | Spark and Glue handle task retry | Step retry, twice |
| Supplier API limit | Exponential delay with jitter | Use last accepted data, display age |
| MongoDB replica late | Pause | Stop extraction |
| Quality failure | None | Current catalogue stays |
| Load failure | Restart candidate | Delete candidate |
| Pointer conflict | None | Investigate second run |

After three consecutive failures of one supplier, its intake is suspended until review. Others continue.

## Objectives, proposed

| Asset | Recovery point | Recovery time |
|---|---|---|
| Catalogue in service | Last published version | 10 min for a wrong release; 4 h if the serving database is lost |
| Rules and supplier files | 24 h | 8 h |
| Releases and manifests | Last published version | 8 h |
| Generation platform | Rebuilt from code | 24 h |

If generation is unavailable for one day, the current catalogue still works. This is why publication and generation are separated.

## Degraded modes

| Situation | Service offered |
|---|---|
| No new generation | Current version with displayed date |
| One supplier missing | Release with its previous accepted data |
| MongoDB unavailable | Application search stops; partner files remain available |
| Impact calculation uncertain | Full run |
| Expert unavailable | Safety changes wait; ordinary changes are released separately only if independent |
