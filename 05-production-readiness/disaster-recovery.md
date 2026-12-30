# Disaster Recovery

## Priority

Reading the catalogue comes before generating a new one. The recovery plan protects them separately.

| Asset | Protection | Restore order |
|---|---|---|
| Complete serving export and manifest | One unfiltered export per version, copied to a second region | 1 |
| Serving MongoDB | Replicas and backup; can be loaded from the complete export | 2 |
| Pointer | Stored with serving data and written in the manifest | 3 |
| Fitment rules and reference cases | Versioned, daily copy | 4 |
| Raw supplier files and source snapshots | Lifecycle and copy | 5 |
| Standard and compatibility tables | Recalculated | 6 |
| Infrastructure and code | Repository, protected state | Used throughout |

## Scenarios

| Event | Action | Target |
|---|---|---|
| Wrong release | Change pointer | 10 min |
| Serving database node lost | Replica election | Database service level |
| Serving database lost | Load last release into new cluster | 4 h objective until a drill proves less; 1 h would need a warm standby |
| Region lost | Start serving in second region from the complete export | 8 h |
| Rules corrupted | Restore signed version, rebuild | 8 h |

The objective includes cluster creation, both access paths and indexes. With one document per relationship, loading alone may take about 2.8 hours. **Document design therefore affects disaster recovery, not only query speed.**

## Drill

Twice a year: load the last release in an empty cluster, run reference reads, publish one partner file, then compare time and content. Once before go-live, repeat it in the second region.

## Limits

A second region doubles some storage. A warm database there is not proposed until the business gives the cost of one unavailable day.
