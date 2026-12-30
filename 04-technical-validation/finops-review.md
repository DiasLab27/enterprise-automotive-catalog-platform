# FinOps Review

This page covers platform cost and TCO. Distribution is in the [break-even analysis](finops-break-even-analysis.md). Prices are list prices in USD read on 30 December 2026.

## Unit cost of generation

`run cost = DPUs × hours × 0.308`

This is the EU (Ireland) list rate for Glue 6.0 and later. Earlier versions cost 0.44.

| Run | Hypothesis | Glue compute |
|---|---|---|
| Full | 40 DPU for 1 hour | 12.32 |
| Incremental | 10 DPU for 30 minutes | 1.54 |

One incremental run a day and four full runs a month cost 30 × 1.54 + 4 × 12.32 = **95.48 per month** of Glue compute under these hypotheses. Failed runs, development and tests must be added.

The one-hour figure is a unit of comparison. In the [performance model](performance-review.md), Glue is active from extraction to database load for 76 to 290 minutes. Holding 40 DPUs for that time costs **about 16 to 60 per full run**. The load step waits for the database, so it must run with fewer DPUs.

**Consequence:** if these magnitudes are confirmed, compute is not the main cost. Spending weeks to halve it saves less than two days of an engineer in a year.

## TCO model

| Cost item | A: AWS native | B: with Databricks | C: multi-cloud |
|---|---|---|---|
| Spark compute | DPU-hours × 0.308 | DBU × contract rate + instances, unless included | Same as B |
| Storage | S3 × versions | Same | Plus R2 copy |
| Serving | MongoDB capacity | Same | Same |
| Distribution | Changed files, CloudFront | Same | Paid copy, no R2 read egress |
| Network | Endpoints and private links | Plus workspace network | Plus second cloud |
| Operation | `h_A` hours per month | `h_A + h_platform` | `h_A + h_platform + h_cloud` |
| Security and audit | One provider | Plus one platform | Plus R2 and second identity model |
| Build | Estimate in playbook | Plus platform set-up | Plus replica and controls |

`TCO over 3 years = build + 36 × (compute + storage + serving + distribution + network + operation × hourly rate)`

I do not give a three-year total because MongoDB capacity, contract rates and labour cost are unknown.

## Three load scenarios

| Scenario | Runs | Main cost | Lever |
|---|---|---|---|
| MVP, one category | Weekly full | People | Limit scope |
| Nominal, full catalogue | Daily increment, weekly full | MongoDB capacity and support | Grouping, version retention |
| High scale, x10 | Several increments | Serving and export volume | Send changes, separate cluster |

Monthly cost is the unit cost multiplied by the measured number of runs, plus fixed services. Annual cost is twelve times that, with growth shown separately.

## When would option B be cheaper?

`platform B is cheaper if hours saved × labour rate + compute saved > DBU cost + platform operation`

With Glue compute at about 110 to 290 a month (30 × 1.54 + 4 × 16 to 60) in this model, compute saving alone can never justify a second platform. Meeting the deadline, shared governance or labour saving can.

## Guardrails

Tag by run type and supplier onboarding. Maximum DPUs and duration per job. Alert when cost per million relationships rises by 30 %. Delete candidates after failure. Keep three serving versions. Scale test capacity to zero after use.
