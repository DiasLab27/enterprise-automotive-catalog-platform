# Incremental Computation

## Why a simple timestamp is not enough

A changed supplier price touches one part. A new vehicle configuration may touch thousands of parts. A corrected rule may add **and remove** relationships. "Process rows changed since yesterday" misses the last two.

## Impact map

| Change | Recalculate | Remove old rows? |
|---|---|---|
| Part description or price | Part document only | No |
| Part attribute used by a rule | All relationships of the part | Yes |
| New or changed rule | Relationships of parts using the rule | Yes |
| New configuration | Rules that may match its make, model and period | No |
| Changed configuration | Same, for its old and new attributes | Yes |
| Withdrawn part or configuration | Its relationships | Yes |
| Meaning of an attribute or shared code | Full run | Yes |

```mermaid
flowchart LR
  DP[Changed parts] --> I[Impacted parts]
  DR[Changed rules] --> I
  DV[Changed configurations] --> M[Match candidate rules<br/>old and new values]
  M --> I
  I --> N[Calculate new relationships<br/>for complete parts]
  O[(Current relationships<br/>of same parts)] --> D{Difference}
  N --> D
  D --> ADD[Add]
  D --> DEL[Remove]
  D --> UPD[Update]
```

## Choice of unit: the complete part

The engine recalculates **all relationships of an impacted part**, then replaces them. It does more work than an edge-by-edge update, but the result is easy to verify and removals are automatic. For a universal part with a very large number of relationships, the replacement is done by make group.

## Consistent boundaries

1. Record the end boundary before reading.
2. Read changes after the last **committed** boundary and up to the new one.
3. Commit the boundary only when the run is accepted.
4. Reprocessing the same interval gives the same result.

Each release stores its input boundary and the version of the compatibility table. After a rollback, both return to the active release, and the next run starts from there or runs in full. Otherwise it would build on rejected data.

This replaces the prototype method, which compared arrival time with target write time (F-02).

## Deletes

A watermark on modification time never sees a deleted document. Three choices: change events, a deletion flag in the source, or a daily comparison of keys. The MVP uses the key comparison because it works with any hosting.

## Late and out-of-order changes

Order comes from the source version. A supplier date is used only when the supplier guarantees it. An older version is stored in history and does not replace a newer value.

## Drift control

The weekly full run is compared with the accumulated result: missing, extra and different relationships. Any difference has a cause and a correction. Two weeks with zero difference is the condition for reducing the frequency of full runs.
