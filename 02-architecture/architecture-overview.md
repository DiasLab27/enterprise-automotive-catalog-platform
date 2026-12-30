# Architecture Overview

## In one paragraph

Suppliers and MongoDB provide parts, vehicles and fitment rules. Glue jobs load a consistent snapshot or the changes into S3. Data contracts and quality checks reject bad input. The engine finds what a change affects and recalculates only those relationships. The result is written as a **new, complete and unread version**, in MongoDB for applications and in S3 for partners. After checks, one pointer changes. Readers then see the new catalogue. Rollback changes the pointer back.

## Principles

| Principle | Consequence |
|---|---|
| Measure the process before optimising an engine | Baseline is the first deliverable |
| Use what the need asks for | AWS, Glue, Lambda, MongoDB and PySpark |
| Calculate the change, verify with the whole | Daily increment, weekly full run |
| Rules before relationships | Suppliers express rules; the engine expands them |
| Publish by switching, not by overwriting | Readers never see construction |
| One writer for each version | No mixed results |
| Add a cloud only for a measured reason | Options B and C have triggers |

## Context

```mermaid
flowchart LR
  SUP[Parts suppliers] --> P
  VEH[Vehicle reference<br/>providers] --> P
  MDB[(Operational MongoDB)] --> P
  PRC[Price source] --> P
  P((Catalogue<br/>platform)) --> APP[Catalogue applications]
  P --> MKT[Automotive marketplaces]
  P --> ANA[Product and Business teams]
  EXP[Fitment experts] -- approve rules --> P
```

## Layers

| Layer | Content | Owner |
|---|---|---|
| Raw | Snapshots and supplier files, unchanged | Data platform |
| Standard | Clean parts, configurations, rules | Data platform, supplier managers |
| Compatibility | Expanded part and configuration relationships | Catalogue engineering, fitment experts |
| Release | Complete versioned catalogue | Product |
| Analytics | Coverage, quality and change tables | Product and Business |

Next: [high-level design](high-level-design.md), [catalogue generation](catalog-generation-strategy.md), [incremental computation](incremental-computation.md) and [publication](catalog-publication.md).
