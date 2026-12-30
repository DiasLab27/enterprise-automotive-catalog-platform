# Catalogue Generation Strategy

## Two kinds of run

| | Incremental run | Full run |
|---|---|---|
| Trigger | Once a day; more often only if POC-3 validates partial publication | Weekly, or after a major rule or reference change |
| Input | Changes since the last committed snapshot | All active inputs |
| Compute | Impacted relationships | All relationships |
| Purpose | Freshness | Reference and drift detection |
| Published | Yes, after checks | Yes, after comparison |

If the impacted share exceeds a threshold, the incremental run becomes a full run. I propose 30 % (E5), to replace with the point where measured durations cross.

## Sequence

```mermaid
sequenceDiagram
  autonumber
  participant T as Schedule or event
  participant S as Step Functions
  participant E as Extraction
  participant Q as Checks
  participant C as Compatibility
  participant R as Release
  participant X as Experts
  T->>S: Start with run identifier
  S->>E: Fix snapshot boundaries
  E->>Q: Raw data and counts
  alt input invalid
    Q-->>S: Exclude supplier batch or stop
  else input valid
    Q->>C: Impacted parts and configurations
    C->>R: Relationships and removals
    R->>R: Build complete version, run gate
    alt unusual change
      R->>X: Request approval
      X->>R: Approve or reject
    end
    R->>S: Switch pointer
  end
```

## Time budget for four hours

| Stage | Budget | Reason |
|---|---|---|
| Extraction | 45 min | Limited by source protection |
| Standardise and check | 25 min | |
| Impact and compatibility | 60 min | Full run |
| Release build and MongoDB load | 60 min | Often underestimated |
| Gate and switch | 15 min | |
| Reserve for one retry | 35 min | |
| **Total** | **240 min** | |

These are **allocations, not measurements**. The [performance model](../04-technical-validation/performance-review.md) tests whether they are plausible.

## Human step

If each release needs a manual review of thousands of rows, no engine reaches four hours. Experts review **exceptions**: new categories, large changes, contradictory rules and safety-related parts. A normal supplier update passes automatically when reference cases and limits are respected.

## One supplier must not block all others

A failed supplier batch is excluded. Its last accepted data stays in the release, with its age displayed. A shared reference failure stops the full release.
