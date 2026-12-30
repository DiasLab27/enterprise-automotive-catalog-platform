# Scalability Review

## What makes the volume grow

`relationships = active parts × average matching configurations`

The second factor is the dangerous one. A new market can multiply configurations, and a supplier with universal rules can multiply matches. **Parts alone do not predict load.**

## Scenarios

All figures are hypotheses (E4).

| | Nominal | x10 | x100 |
|---|---|---|---|
| Relationships | 200 million | 2 billion | 20 billion |
| Raw size at 300 bytes | 60 GB | 600 GB | 6 TB |
| Compute | One full run | More workers; skew more visible | Do not expand all rules |
| MongoDB | Grouped documents | Sharding or separate cluster likely | Serve rules and popular groups only |
| Files | Full export | Changes preferred | Changes only |
| Design change | None | Capacity and partition review | **New read model** |

At x100, universal rules stay as rules and are evaluated at read time or for a selected export. Expanding twenty billion rows because the pipeline can do it would be a design mistake.

## Limits to watch

| Limit | Signal | Action |
|---|---|---|
| Source read | Replica delay | Fewer connections, change stream |
| Join | A few tasks run much longer than the rest | Separate universal and popular groups |
| MongoDB load | Queue, disk and read latency | Larger groups, slower writes, separate cluster |
| Document size | Near group limit | New page |
| AWS quotas | Job concurrency or capacity refused | Request increase before full test |
| Experts | Growing exception queue | Better supplier rules, not more servers |

## Backpressure

One full run at a time. Supplier batches wait in S3, which acts as a durable queue. MongoDB write speed adapts to read latency. If exceptions exceed the agreed number, automatic publication stops.

## Capacity decision

After POC-4, publish duration and cost against relationship count for 0.25x, 1x, 4x and 10x. The shape of the curve is more useful than one maximum figure.
