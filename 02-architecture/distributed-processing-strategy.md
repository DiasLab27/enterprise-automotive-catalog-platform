# Distributed Processing Strategy

## The expensive operation

Expanding rules on configurations is a **range and wildcard join**. A direct join with "any engine or same engine" conditions prevents an efficient equality join and may compare every rule with every configuration.

| Step | Technique | Effect |
|---|---|---|
| 1 | Split rules by shape: exact, any engine, range, exclusion | Each shape gets a suitable join |
| 2 | Join first on make and model group | Real equality key |
| 3 | Expand production years into buckets, then check exact dates | Smaller range comparison |
| 4 | Broadcast configurations if small enough after column pruning | No shuffle for that join |
| 5 | Apply exclusions with an anti-join | Clear semantics |
| 6 | Remove duplicate relationships last | One controlled shuffle |

50,000 configurations with 200 useful bytes occupy about 10 MB before memory overhead, so a broadcast is a reasonable hypothesis to test. If several markets multiply the reference, check again.

## Skew

Popular makes and universal parts concentrate work. Adaptive Query Execution can split large partitions in many cases, but not a rule that itself produces millions of rows. Universal parts are therefore processed separately, or stored as a rule and expanded only for exports that need it.

## Optimisation order

1. Remove unused data and columns.
2. Correct the join condition.
3. Check partition pruning and pushed filters in the plan.
4. Use broadcast where size allows.
5. Treat skew.
6. Choose shuffle partitions from data size.
7. Compact files.
8. Only then add workers.

Adding workers to a bad join pays more for the same bottleneck.

## Reading MongoDB from Spark

| Choice | Position |
|---|---|
| Partitioner | Start with the connector default, compare with size-based and sampled ones on the real key distribution |
| Projection and filters | Sent to the database; check with its query plan |
| Parallel connections | Limited by an agreed source load, not by worker count |
| Join inside MongoDB | Avoid for bulk work; load collections separately |

## Files

Small files increase planning time. Very large files reduce parallelism. The write step coalesces to the target size and records file count as a metric.

## Workload isolation

Full runs, incremental runs, supplier onboarding and analytics use separate job definitions and capacity limits. An incremental run waits if a full run holds the release lease.

## Parallel publication

The compute stage can produce 200 million relationships faster than a database can index them. The [publication model](catalog-publication.md) therefore groups relationships and limits write speed.
