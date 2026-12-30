# FinOps Break-Even Analysis: Distribution

List prices in USD read on 30 December 2026. Taxes, discounts and request charges are excluded unless stated.

## Correcting the earlier calculation

| | Earlier notes | Recalculation |
|---|---|---|
| Volume | 40 GB × 12 partners × 30 days | 14,400 GB |
| Free allowance | Not considered | 100 GB |
| Price | 0.09 per GB | 0.09 per GB |
| Monthly egress | 8,640 | **1,287** |

(14,400 − 100) × 0.09 = 1,287. AWS lowers the price after 10 TB. With the US East second tier (0.085), the result is about 1,267. The chosen region was not checked, so 1,287 is kept as an upper estimate. The savings shown in the earlier diagrams are not used.

## Before changing provider: send less

If partners receive 5 % changes on 29 days and one full file per month:

`12 × (40 + 29 × 2) = 1,176 GB per month`

`(1,176 − 100) × 0.09 = 97 per month`

This process change removes more than 90 % of the volume with **no new provider**. The 5 % rate is a hypothesis.

## Options for the original 14,400 GB

| Option | Monthly infrastructure | Condition |
|---|---|---|
| Direct from S3 | 1,287 | None |
| CloudFront plan, Pro level | 15 | 50 TB and 10 million requests included; signed URLs allowed. Not available with some account types and features; sustained excess is not billed but may reduce delivery quality |
| CloudFront plan, Business level | 200 | 50 TB and 125 million requests included |
| R2 copy | About 121 | See below |
| Requester pays | 0 transfer for provider | Partner must have an AWS identity and accept the cost |

R2: 40 GB × 30 days × 0.09 = 108 for the copy from AWS, without the free allowance. Seven retained versions give 280 GB × 0.0185 = 5.18. An allowance of 8 for operations and checks gives about 121. Clone compute and support are **not** included.

## Break-even for R2

`monthly saving = current delivery cost − (copy egress + R2 storage + requests + compute) − support hours × rate`

| Compared with | Gross saving | Support hours that cancel it at 80 per hour |
|---|---|---|
| Direct S3, full files | About 1,166 | 14.6 hours |
| CloudFront Business | About 79 | 1 hour |
| CloudFront Pro | None | R2 costs more |
| Changes only, on both sides | About 75 | 0.9 hour |

The rate of 80 is an example, not a salary reference.

For changes only, R2 receives 40 + 29 × 2 = 98 GB a month: 98 × 0.09 = 9, plus about 13 for storage and operations, so 22 against 97.

**Conclusion.** At this volume, R2 has no case if a CloudFront plan is suitable or if partners accept changes. It becomes relevant for much larger repeated downloads, or if plan conditions exclude this use.

## Payback of a migration

`payback in months = set-up cost / net monthly saving`

If set-up takes 20 days of 8 hours at 80, it costs 12,800. With the full gross saving of 1,166 and no support, payback is 11 months. With 8 hours of support a month, net saving is 526 and payback becomes 24 months. With changes only, payback takes about 14 years before any support cost.

## Risks not visible in the formula

Second access model, stale replica, revocation in two places, provider review, incident analysis across two providers, and partners that must change configuration.

## Validation

Measure for one month: bytes by partner, repeated downloads, change rate and requests. Confirm plan conditions in writing. Then recalculate. The decision rule is in [ADR-010](../03-architecture-decisions/ADR-010.md).
