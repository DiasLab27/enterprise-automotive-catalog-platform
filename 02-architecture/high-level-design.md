# High-Level Design

**Recommended target**, option A. It has not been deployed.

## Containers

```mermaid
flowchart TB
  SUP[Supplier files and APIs] --> LAM[Lambda<br/>receive and register]
  MDB[(Source MongoDB<br/>secondary read)] --> EXT[Glue extraction]
  LAM --> RAW
  EXT --> RAW
  subgraph AWS[AWS region]
    RAW[(S3 raw)] --> STD[Glue standardise<br/>and check]
    STD --> SIL[(S3 standard tables)]
    STD --> QUA[(Quarantine)]
    SIL --> IMP[Glue impact<br/>calculation]
    IMP --> CMP[Glue compatibility]
    CMP --> EDG[(Compatibility tables)]
    EDG --> BLD[Glue release build]
    BLD --> REL[(S3 release files<br/>and manifest)]
    BLD --> SRV[(Serving MongoDB<br/>new version)]
    REL --> GAT{Release gate}
    SRV --> GAT
    GAT -- pass --> PTR[Active version pointer]
    SFN[Step Functions] -.-> STD
    SFN -.-> CMP
    SFN -.-> GAT
  end
  PTR --> API[Catalogue applications]
  PTR --> MAN[Partner manifest] --> CDN[CloudFront] --> PAR[Partners]
  REL -.-> CDN
  EDG --> ATH[Analytics queries]
```

## Trust boundaries

```mermaid
flowchart LR
  subgraph Z1[External suppliers]
    S[Untrusted files]
  end
  subgraph Z2[Intake]
    I[Raw and quarantine]
  end
  subgraph Z3[Processing]
    G[Glue roles and private network]
  end
  subgraph Z4[Operational data]
    M[Source MongoDB<br/>read-only account]
  end
  subgraph Z5[Publication]
    V[Release and serving]
  end
  subgraph Z6[Partners]
    C[Only their files]
  end
  S --> I --> G
  M --> G --> V --> C
```

Suppliers can write only to their own prefix. No supplier file is executed. Processing cannot write to the source database.

## Deployment

```mermaid
flowchart LR
  CI[Delivery tool] -- federated role --> DEV[Development account]
  CI --> TST[Test account<br/>benchmark data]
  CI -- approval --> PRD[Production account]
  subgraph PRD2[Production network]
    PRD --> GL[Glue jobs]
    GL --> EP[Private endpoints]
    EP --> S3[(S3)]
    GL --> PC[Private connection] --> MG[(MongoDB)]
  end
  S3 --> BK[(Copy in a second region<br/>raw, rules and releases)]
```

## Failure and recovery

```mermaid
flowchart TD
  F[Failure] --> W{Stage}
  W -- extraction --> A[Resume or restart snapshot;<br/>current catalogue stays]
  W -- compatibility --> B[Retry step; then stop]
  W -- quality gate --> C[No switch; experts review]
  W -- after switch --> D[Point to previous version]
  D --> E[Mark version rejected,<br/>find affected rules]
```
