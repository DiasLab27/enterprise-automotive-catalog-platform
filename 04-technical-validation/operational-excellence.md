# Operational Excellence

## Indicators

| Indicator | Proposed target | Alert |
|---|---|---|
| Cut-off to publication, p95 | 4 h full, 2 h incremental | Stage exceeds its budget by 25 % |
| Successful runs | 95 % monthly without manual action | Two failures in a row |
| Rollback time | 10 minutes | Drill only |
| Application read latency during load | Limit agreed with owner | Above limit for 5 minutes: slow load |
| MongoDB replica delay | Limit agreed with owner | Extraction stops |
| Full against incremental difference | 0 unexplained | Any difference |
| Exception queue | Reviewed in one working day | Older safety case |
| Cost per million relationships | Baseline then stable | 30 % increase |

With about 34 runs a month, a 95 % target allows one or two failures. This is a more honest unit than a 99.9 % availability claim for a batch process.

## Traceability

The `run_id` links jobs, tables, candidate, approval, manifest and cost. The release version links user complaints to inputs.

## Runbooks

| ID | Situation | First action |
|---|---|---|
| RB-1 | Run is late | Find the stage over budget; keep current catalogue |
| RB-2 | Wrong fitment reported | Read its rule; roll back if safety-related |
| RB-3 | Supplier batch rejected | Send reasons; keep last accepted data |
| RB-4 | Source database is slow | Stop extraction, contact owner |
| RB-5 | Weekly comparison differs | Publish full result after checks; suspend increments |
| RB-6 | Partner cannot read | Check manifest, access expiry and version |

## Delivery

```mermaid
flowchart LR
  C[Change] --> U[Unit tests and<br/>contract tests]
  U --> R[Reference cases]
  R --> S[Small full run in test]
  S --> P[Performance check<br/>if join or layout changed]
  P --> A[Approval]
  A --> D[Production job version]
  D --> K[Candidate release only]
  K --> G[Compare with current<br/>then switch]
```

New logic first builds a candidate beside the current catalogue. This is a data equivalent of a canary: the result is compared before any user sees it.

## Automated data administration

Compaction, version cleanup, index-use report, access expiry, supplier onboarding template, schema documentation and restore test. Each task has an owner and a dry-run mode before deletion.

## Tests

| Type | Example |
|---|---|
| Unit | Exclusion wins over inclusion |
| Property | Adding an unrelated vehicle never removes a relationship |
| Contract | Empty engine without declared meaning is refused |
| Integration | One supplier delivery to a candidate |
| Regression | Reference cases |
| Load | 1x and 10x with skew |
| Failure | Stop during load; no reader sees candidate |
| Security | Partner A requests partner B file |
