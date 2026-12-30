# Success Criteria

Targets are proposals (E5) until the baseline is measured.

| Outcome | Indicator | Proposed target |
|---|---|---|
| Speed | Cut-off to published version, p95 | 4 hours or less for a full run |
| Freshness | Change received to visible, incremental run | 2 hours or less, conditional on the partial publication method tested in POC-3 |
| Correctness | Reference compatibility cases reproduced | 100 % of safety-related cases |
| Coverage | Parts with at least one valid vehicle, or a stated exemption | 99 %, by category |
| Consistency | Readers seeing two versions in one session | 0 when the version is pinned |
| Reversibility | Return to previous catalogue | 10 minutes or less |
| Source protection | Extra MongoDB load during extraction | Below a limit agreed with its owner |
| Unit cost | Cost for one million recalculated relationships | Measured and stable |
| Human effort | Manual hours per release | Baseline, then reduced |

## Why speed is not enough

A catalogue that is wrong in three hours is worse than one that is right in three weeks. A version is published only when quality checks pass. Late but correct is the default. An emergency correction has its own small path and still uses the same checks.
