# Automotive Catalogue Platform: Architecture on One Page

> Independent design study. This is a **target**: nothing here has been deployed or benchmarked. Durations come from a calculation, not a measurement.

**Reading time.** Two minutes: sections 1 and 2. Ten minutes: the whole page. Each section links to the detailed documents.

## 1. Context

An Automotive Data Provider tells garages and marketplaces **which part fits which vehicle**. Its catalogue is published once a month. The business wants a new one within a few hours.

| Difficulty | Example |
|---|---|
| Matches multiply | One oil filter fits hundreds of vehicles |
| Rules have exceptions | "All engines except diesel, from March 2019" |
| An empty field is ambiguous | It can mean "all engines" or "unknown" |
| Errors have consequences | A wrong brake part is a safety problem |

**The goal:** publish faster **without spreading mistakes faster**.

**Not known yet:** how long the calculation really takes. A monthly rhythm may come from approvals or supplier calendars. If machines work 40 minutes inside a three-week process, a faster engine changes nothing. So the first deliverable is a timed map of today's process.

## 2. The solution

![Platform architecture: MongoDB, supplier files and vehicle references enter S3 through Lambda and Glue, Glue Spark jobs calculate compatibility, a candidate version is checked by a release gate and published by an active pointer to applications and partners](02-architecture/diagrams/platform-architecture.png)

**In plain words.** The platform collects parts, vehicles and supplier rules, checks them, then calculates every match. It builds the new catalogue beside the old one. Only when all checks pass does one switch make it visible. The previous version stays ready.

**For a technical reader**

| Part | Responsibility |
|---|---|
| Lambda | Receives and registers supplier files |
| Glue (Spark) | Extraction, standardisation, compatibility, release build |
| S3 | Raw input, clean tables, matches, partner files |
| Step Functions | Order, retries and state of each run |
| MongoDB | Fast reads for applications, with documents grouped by access path |
| Release gate | Counts, reference cases, query speed; experts approve safety parts |
| Active pointer | One document that says which version is live |
| CloudFront | Delivers to each partner only its files |

### From a rule to a published catalogue

![How one supplier rule becomes matches and exclusions, how version 42 replaces version 41 without mixing them, and a time model of 96 to 350 minutes against a four-hour target](02-architecture/diagrams/rule-to-catalogue.png)

The third part of the diagram changed my priorities. In the model, doubling the Spark workers saves 6 to 19 minutes. Grouping documents before loading MongoDB saves up to 134.

## 3. Why these choices

### Scalability

| Choice | Why | Limit and proof needed |
|---|---|---|
| Spark on Glue for the calculation | A full recalculation splits well across machines, and the need names Glue | Test at 0.25, 1, 4 and 10 times the volume (POC-4) |
| Universal parts on a separate path | A part that fits everything would overload a few tasks and slow the others | Needs data with the real distribution |
| Grouped MongoDB documents | 12 million documents to load instead of about 202 million, in the model | Group size to be measured on real data |

**Where it stops.** The example is 2 million parts × 100 vehicles = 200 million matches. At 10 times, MongoDB probably needs sharding or its own cluster. At 100 times, writing 20 billion matches would be a design mistake: universal rules must stay as rules and be evaluated when somebody asks.

Details: [scalability review](04-technical-validation/scalability-review.md), [performance model](04-technical-validation/performance-review.md)

### Robustness

| Choice | Why | Limit and proof needed |
|---|---|---|
| Complete new version, then one switch | A reader sees version 41 or 42, never a mixture. A failed run is invisible | Three versions use more storage |
| Previous version kept loaded | Way back in 10 minutes or less (objective) | Files already downloaded by partners cannot be recalled |
| Every match keeps its source rule | A wrong match can be explained, found and removed | More columns to store |
| Empty value never guessed | The supplier contract says "all", or the row goes to review | Suppliers must make an effort |
| Generation separated from reading | If generation stops for a day, the current catalogue still works | Loss of the serving database: 4-hour objective, to be tested |

Details: [reliability review](04-technical-validation/reliability-review.md), [publication](02-architecture/catalog-publication.md), [recovery](05-production-readiness/disaster-recovery.md)

### Cost

List prices in USD read on 30 December 2026, applied to hypothetical volumes.

| Choice | Why | Limit and proof needed |
|---|---|---|
| One cloud, managed services | Fewer platforms to operate. Operations cost more than Spark here | Weaker built-in lineage |
| Glue paid per use | About 16 to 60 per full run at 40 DPU | MongoDB and support are excluded, and probably cost more |
| Send changes, not full files | For 40 GB and 12 partners, monthly transfer falls from about 1,287 to about 97, with 5 % daily changes | Partners must accept change files |
| CloudFront before Cloudflare R2 | A fixed plan at 15 or 200 a month covers this volume, so a second provider has no case | Plan conditions to be confirmed |

An earlier version of my notes estimated transfer at 8,640 a month. The recalculation gives about 1,287. This correction removed the main argument for a multi-cloud design.

Details: [FinOps review](04-technical-validation/finops-review.md), [break-even analysis](04-technical-validation/finops-break-even-analysis.md)

### Optimisation

| Choice | Effect |
|---|---|
| Filter the source and read only useful columns | Less load on the operational database |
| Broadcast the small vehicle table | Avoids moving the large table between machines |
| Fixed buckets on the part key | Replacing one part touches one bucket |
| Files of 256 to 512 MB as a starting point | Avoids thousands of small files |
| Fewer Spark workers during the MongoDB load | No payment for workers that wait for the database |

## 4. What I considered and did not choose

| Alternative | Why not here | When it is the better answer |
|---|---|---|
| Improve today's process only | It may be enough, but nobody has timed it yet | The baseline shows that waiting dominates |
| Relational database | Possible at this volume; Spark is an explicit constraint of the need | Rules and matches fit on one server and the team knows SQL well |
| AWS with Databricks | Strong Spark tooling, but a second platform, and the MongoDB load stays the same | Tuned Glue misses the target, or shared governance is needed |
| AWS, Databricks and Cloudflare | Two access models and extra copies | Very large repeated downloads |

Weighted scores: 4.08, 3.55 and 2.71 for the three cloud options. They are my judgement, not measurements. See [alternatives](02-architecture/architecture-alternatives.md).

## 5. Possible extensions

| Extension | What it adds | Condition |
|---|---|---|
| Incremental calculation | Recompute only what changed | Full run correct and longer than one hour |
| MongoDB change streams | Fresher input | A withdrawn part must disappear within one hour |
| Databricks | Integrated Spark, lineage and access control | One of the [written triggers](02-architecture/aws-architecture-alternatives.md) is met |
| Cloudflare R2 | No transfer charge on partner reads | Annual saving above twice the yearly cost of operating a second provider |
| Universal rules evaluated on read | Avoids billions of rows | Volume approaches 100 times the example |
| Search engine | Text and filter search | It becomes the main user need |

## 6. Honest status

| Question | Answer |
|---|---|
| Is it running? | No. Design readiness 3.3 out of 5, operational readiness 0.7 out of 5 (self-assessed) |
| Is four hours proven? | **No.** The model gives 1.6 to 5.8 hours. A benchmark must decide |
| Requirements covered by the design | 67 % of 23, by [this method](04-technical-validation/requirements-traceability.md) |
| Biggest risks | The delay is outside the platform, a wrong safety match, a mixed catalogue |
| Can it go to production? | **Not yet.** See the [blockers](05-production-readiness/production-blockers.md) |

## Go deeper

[High-level design](02-architecture/high-level-design.md) · [Generation strategy](02-architecture/catalog-generation-strategy.md) · [MongoDB design](02-architecture/mongodb-optimization.md) · [Security review](04-technical-validation/security-review.md) · [Decisions](03-architecture-decisions/README.md)

Product names and logos belong to their owners and are used only to identify the technologies.
