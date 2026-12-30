# End-to-End Data Flow

## Example: a supplier corrects one rule

A supplier first declared that a brake pad fits all engines of a model. It then excludes one engine.

```mermaid
sequenceDiagram
  autonumber
  participant S as Supplier
  participant I as Intake
  participant V as Standardise
  participant K as Impact
  participant C as Compatibility
  participant G as Gate
  participant E as Expert
  participant P as Pointer
  S->>I: Rule version 2 with exclusion
  I->>V: Registered delivery and checksum
  V->>K: Valid rule change
  K->>C: One part, all its relationships
  C->>C: New set minus old set
  C->>G: 14 relationships removed
  G->>P: Switch version by the urgent path
  G->>E: Review lost coverage afterwards
```

The figure 14 is fictitious. The key point is the **removal**: a process that only adds or updates would keep a dangerous relationship. A removal must not wait for approval. An **added** safety-related relationship does: it stays blocked until an expert accepts it.

## Flows

| Flow | Path | Control |
|---|---|---|
| Data | Source, raw, standard, compatibility, release | Counts and keys at each step |
| Control | EventBridge, Step Functions, jobs | Run identifier, lease |
| Metadata | Contracts, Glue Data Catalog, manifest | Versions |
| Lineage | Relationship to rule, rule to supplier delivery | Stored in the data |
| Quality | Checks, gate, approval | Named approver |
| Cost | Tags by run type | Cost per million relationships |

Lineage at relationship level answers the question a customer really asks: "Why do you say this part fits my car?"
