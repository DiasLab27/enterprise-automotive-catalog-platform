# Performance Model and Benchmark Protocol

**No duration below is a measurement.**

## Input hypotheses

| Variable | Symbol | Illustrative value |
|---|---|---|
| Active parts | P | 2 million |
| Vehicle configurations | V | 50,000 |
| Matching configurations per part, average | m | 100 |
| Relationships | R = P × m | 200 million |
| Average source document | d | 5 KB |
| Parts changed per day | c | 1 %, that is 20,000 |
| Safe source read rate | r | 5 to 50 MB/s |
| Relationships per second and DPU | q | 20,000 |
| DPUs | N | 40 |
| Shuffle and skew factor | k | 3 |
| Make and model groups per part | g | 5 |
| Categories per configuration, one page each | a | 40 |
| Database write rate | w | 5,000 grouped or 20,000 small documents per second |

## Formulas

- `extraction = P × d / r`
- `compute = R × k / (q × N)`
- `grouped documents = P × g + V × a × pages`, because both access paths are loaded: 10 million + 2 million = 12 million
- `load = documents / w`
- `end-to-end = extraction + checks + compute + release build + load + indexes + gate`

## Illustrative result

| Stage | Favourable | Unfavourable | Comment |
|---|---|---|---|
| Extraction, 10 GB | 3 min | 33 min | Depends on source limit |
| Standardise and check | 10 min | 25 min | Allowance |
| Compute | 13 min | 38 min | Second case assumes k = 9 |
| Release build | 10 min | 20 min | Allowance |
| MongoDB load, both paths | 40 min, 12 million groups | 174 min, 200 million documents for one path and 2 million groups for the other | **Largest difference** |
| Indexes and warm-up | 10 min | 45 min | Allowance |
| Gate and switch | 10 min | 15 min | Without manual wait |
| **Total** | **96 min** | **350 min** | About 1.6 to 5.8 hours |

The model does not show that four hours are reachable. It shows **where to look first**: document shape, source limit and human approval. In this model, doubling Spark workers saves 6 to 19 minutes, while grouping documents saves up to 134. The value of `g` is unknown and strongly changes the result, so it is measured first.

## Incremental case

20,000 changed parts give 2 million relationships, so compute is short and fixed start times dominate. But one changed reference code can touch 40 % of the catalogue. The median is therefore not a sufficient indicator. Publish p95 and the impacted share.

An incremental run still has to provide a **complete new version**. Copying all unchanged groups may cost as much as a full load. POC-3 compares three methods: full load each time, server-side copy plus changes, and shared unchanged groups with version ranges. The first is the MVP because it is simplest. **With it, an incremental run saves extraction and compute only.** In the model that is 16 to 71 minutes, so the two-hour freshness target depends on one of the other methods.

## Technique review

| Technique | Use here | How to verify |
|---|---|---|
| Partition pruning | Read affected part buckets | Files read in query plan |
| Predicate pushdown | MongoDB dates and Parquet columns | Database and Spark plans |
| Broadcast | Configurations after projection | Plan and driver memory |
| Skew treatment | Universal parts and popular makes | Longest task against median |
| Adaptive Query Execution | Enabled, not assumed sufficient | Compare on and off |
| Shuffle reduction | Prune columns; aggregate late | Bytes shuffled |
| File sizing | 256 to 512 MB target | File count and scan time |
| Cache | Only a dataset reused several times | Duration with and without |

## Benchmark protocol

1. **Baseline.** Time every step of the current monthly process, including waiting.
2. **Dataset.** Synthetic data with the real distribution: popular makes, universal parts, empty values, exclusions, deletes. A uniform dataset hides skew.
3. **Correctness.** Compare with the reference set before any timing.
4. **Scale.** 0.25x, 1x, 4x and 10x.
5. **Repetition.** Ten 1x runs, three at other sizes. Report median, p95 and failures.
6. **Change types.** 1 % price, 1 % rules, one reference change, one supplier withdrawal.
7. **Interference.** Repeat with application reads and normal source load.
8. **Failure.** Stop one step and measure time after resume.
9. **Cost.** DPU-hours, storage, requests and database capacity.
10. **Decision.** Accept if p95 is under four hours and quality passes. Otherwise tune once, then run the same test on option B.

With ten runs, p95 is close to the worst result, so report the maximum as well.
