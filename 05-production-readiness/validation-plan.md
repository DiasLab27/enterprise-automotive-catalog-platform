# Validation Plan

| Proof type | Claims |
|---|---|
| Shown by sources | Need, stack, monthly rhythm |
| Coherent by design | Impact map, release switch, grouping |
| Supported by documentation | Glue connection, conditional writes, service limits, egress prices |
| Needs a proof of concept | [POC-1 to POC-5](../04-technical-validation/integration-validation.md) |
| Needs a load test | Four-hour objective, 10x, MongoDB load |
| Needs security validation | Supplier and partner isolation |
| Needs operational validation | Rollback, late run, wrong fitment incident |

## Sequence

| Order | Activity | Exit criterion | Blocks |
|---|---|---|---|
| 1 | Time current process | Each step and wait known | Investment decision |
| 2 | Describe source MongoDB | Version, topology, load, owner limits | POC-1 |
| 3 | Reference cases | Experts sign 300 cases | Compatibility build |
| 4 | POC-1 and POC-2 | Passed or alternative chosen | Foundation close |
| 5 | Full run on one category | All reference cases correct | Full catalogue |
| 6 | POC-3 | No mixed read; rollback in 10 minutes | Any publication |
| 7 | POC-4 | p95 under four hours | Speed commitment |
| 8 | Four weekly comparisons | No unexplained difference | Incremental publication |
| 9 | POC-5 and access tests | Isolation and cost known | Partner delivery |
| 10 | Two parallel monthly catalogues | Differences explained | Old process retirement |

## Parallel comparison with the current catalogue

Differences are classified as target error, old error, timing or rule interpretation. The old catalogue is a reference, not the truth.

## Operational acceptance

A newcomer runs a generation, handles one rejected supplier, stops a harmful extraction and performs a rollback with the runbooks only.
