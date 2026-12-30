# From-Scratch Playbook

Efforts are person-days for an illustrative scope (E4).

| Phase | Goal | Deliverable | Decisions | Dependencies | Responsible | Main risk | Exit criterion | Effort |
|---|---|---|---|---|---|---|---|---|
| 1. Discovery and baseline | Find the real delay | Timed process, source profile, reference cases | Go, reduce scope or stop | Experts, database owner | Architect, Product | Building for the wrong bottleneck | B-01 to B-03 closed | 25 |
| 2. Foundation | Safe environments and first proofs | Accounts, network, Terraform, delivery, POC-1 and POC-2 | ADR-002, 003, 006 | Source access | Platform engineer | Private connection delay | Test environment rebuilt | 35 |
| 3. MVP | One category from supplier to version | Contracts, full run, gate, pointer | ADR-004, 008, 009 | Application change | Catalogue engineering | Wrong rule meaning | Reference cases and POC-3 pass | 80 |
| 4. Full catalogue | All categories at required speed | Join and load tuning, POC-4 | Option A or B | Real distribution | Data engineering | Skew | p95 under four hours | 55 |
| 5. Increment and distribution | Fresh data and partner files | Impact calculation, CloudFront, access | ADR-005, 010 | Partner formats | Data engineering, security | Drift | Four clean weekly comparisons | 40 |
| 6. Go-live | Replace old process | Parallel catalogues, drills, training | Go or No-Go | Product calendar | Product owner | Two processes remain | Checklist closed | 30 |
| 7. Handover | Team works alone | Runbook acceptance | Support model | Operations | Architect | Expert dependency | Newcomer run | 10 |

Total to go-live: 25 + 35 + 80 + 55 + 40 + 30 = **265 person-days**. With handover: **275**. The MVP is reached after **140**.

**Effort is not budget.** These figures are direct task effort. The team in the [RACI page](team-and-raci.md) has about 3.4 delivery roles. Over eight months, that is roughly 540 person-days of capacity, including waiting, support, the parallel run and rework. A budget request must use the second figure or a smaller team.

Assumptions: three to four delivery people, one application change, five to ten first suppliers, and experts available two half-days a week.

## How I start from a blank page

1. Follow one part from supplier message to customer screen, with a clock.
2. Ask what "a few hours" starts from.
3. Write ten difficult fitment cases with an expert.
4. Look at the source database before choosing an extraction tool.
5. Draw the release and rollback first. Work backwards to ingestion.
6. Build the full run, then the incremental one.
7. Test the simplest engine that may meet the target.

## Stop rule

If discovery shows that more than 70 % of elapsed time is waiting or manual approval, improve that process first and reduce the platform scope. The 70 % threshold is a proposal.
