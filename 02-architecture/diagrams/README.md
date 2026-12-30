# Diagram Index

## Overview diagrams (PNG)

| Diagram | File |
|---|---|
| Complete platform | [platform-architecture.png](platform-architecture.png) |
| From a supplier rule to a published catalogue | [rule-to-catalogue.png](rule-to-catalogue.png) |

They are explained on the [architecture page](../../ARCHITECTURE.md). Both show a target that has not been deployed.

## Detailed diagrams (Mermaid)

| Diagram | Type | State shown | Location |
|---|---|---|---|
| Catalogue platform and neighbours | C4 context | Target | [Overview](../architecture-overview.md) |
| Platform containers | C4 container | Target | [High-level design](../high-level-design.md) |
| Trust boundaries, deployment, failure | Security, deployment, flow | Target | [High-level design](../high-level-design.md) |
| Logical model | Entity | Target | [Low-level design](../low-level-design.md) |
| Generation run | Sequence | Target | [Generation](../catalog-generation-strategy.md) |
| Impact calculation | Flow | Target | [Incremental computation](../incremental-computation.md) |
| Publication | Sequence | Target | [Publication](../catalog-publication.md) |
| Rule correction | Sequence | Target | [Data flow](../end-to-end-data-flow.md) |
| Options A, B and C | Alternatives | Comparison | [AWS alternatives](../aws-architecture-alternatives.md) |
| Delivery | Flow | Target | [Operations](../../04-technical-validation/operational-excellence.md) |

The two overview diagrams keep the visual style of the original diagrams, but show the reviewed target. Their differences are in the [consolidation](../architecture-consolidation.md).

## Component view: compatibility job

```mermaid
flowchart LR
  R[(Rules)] --> SP{Rule shape}
  SP -- exact --> J1[Equality join]
  SP -- any engine --> J2[Join on make<br/>and model group]
  SP -- universal --> J3[Separate path]
  V[(Configurations)] --> J1
  V --> J2
  V --> J3
  J1 --> U[Union]
  J2 --> U
  J3 --> U
  X[(Exclusions)] --> AJ[Remove excluded]
  U --> AJ --> DD[Remove duplicates]
  DD --> CK{Reference cases}
  CK -- pass --> OUT[(Compatibility)]
  CK -- fail --> STOP[Stop and report rule]
```
