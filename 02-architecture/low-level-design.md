# Low-Level Design

Conceptual content only.

## Logical model

```mermaid
erDiagram
  PART ||--o{ FITMENT_RULE : described_by
  FITMENT_RULE ||--o{ COMPATIBILITY : expands_to
  VEHICLE_CONFIGURATION ||--o{ COMPATIBILITY : matched_by
  PART ||--o{ PART_PRICE : priced_by
  PART ||--o{ PART_SUPERSESSION : replaced_by
  RELEASE ||--|{ RELEASE_CONTENT : contains
  COMPATIBILITY ||--o{ RELEASE_CONTENT : selected_in
```

| Entity | Key | Note |
|---|---|---|
| Part | Supplier code and supplier part number | Normalised display number kept separately |
| Vehicle configuration | Make, model, generation, production period, engine, body, drivetrain, market | Hash key plus readable fields |
| Fitment rule | Rule identifier and version | Include, exclude, attribute ranges, position on vehicle |
| Compatibility | Part, configuration, position | Stores the source rule, valid-from and valid-to production dates (or chassis range) and qualifiers |
| Release | Version identifier | Inputs, code version, counts, status |

**Partial overlap.** A rule may say "from March 2019" while a configuration was built from 2018 to 2021. The relationship is stored with its limits, and the buyer sees the condition. It is never rounded to "fits".

**Industry standards.** Suppliers and partners may use reference systems such as TecDoc vehicle types or the ACES and PIES formats. Which one applies is an open question for week one, because it can decide the configuration key.

A vehicle identification number identifies one car. A catalogue needs a configuration shared by thousands of cars. A separate service can translate a number into a configuration.

## Empty values in rules

| Rule value | Meaning | Treatment |
|---|---|---|
| `ANY` | Supplier states that all values fit | Expand |
| `UNKNOWN` | Supplier did not say | Do not expand; send to review |
| Explicit list | Only these values | Match |
| Exclusion | All except these | Expand, then remove |

An empty input is mapped to `ANY` or `UNKNOWN` by supplier contract, never by a default in code. Exclusions always win over inclusions.

## Identifiers and versions

Each run has a `run_id`, input snapshot identifiers, rule version and code version. A release is reproducible while its inputs are kept.

## Table layout

| Table | Partition | Sort inside files | Reason |
|---|---|---|---|
| Parts | None, or category if large | Part key | Too few rows for many partitions |
| Configurations | None | Make, model | Small reference |
| Compatibility | Fixed hash bucket on part key | Part key, configuration | Replacing a part touches one bucket; the vehicle view is built in the release step |
| Complete serving export | Version | Part key | Unfiltered copy used for recovery, never sent to partners |
| Partner files | Partner and version | Part key | Delivery, filtered by rights |

Partitioning by part number would create millions of small folders. Target file size starts at 256 to 512 MB (E5) and is adjusted by benchmark.

## Quality checks

| Stage | Examples |
|---|---|
| Input | Unique part key, valid period, known unit, supplier control total |
| Rule | At least one configuration matched, no contradictory rule |
| Compatibility | No duplicate relationship, reference cases correct |
| Release | Change in relationship count by category within limits, no missing main image if required, all keys resolve |

## Idempotency and concurrency

A step writes to a path containing its `run_id`. Repeating a step replaces its own result only. A lease prevents two runs from preparing the same release, and the final switch checks that the expected previous version is still active.
