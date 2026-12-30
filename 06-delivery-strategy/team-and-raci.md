# Team and RACI

| Role | Allocation, hypothesis | Main work |
|---|---|---|
| Lead data architect | 0.6 | Decisions, model, validation |
| Data engineers | 2.0 | Glue, contracts, increments |
| Platform engineer | 0.5 | AWS, Terraform, delivery |
| Application engineer | 0.3 | Pointer and queries |
| Database administrator | 0.2 | Limits, indexes, capacity |
| Fitment expert | 0.4 | Rules and exceptions |
| Product owner | 0.4 | Priorities and release |
| Security and legal | 0.1 | Access and rights |

## RACI

| Activity | Architect | Data engineering | Platform | Database owner | Fitment expert | Product owner |
|---|---|---|---|---|---|---|
| Process baseline | R | C | I | C | C | A |
| Fitment meaning | C | C | I | I | R | A |
| Compatibility code | C | A/R | I | I | C | I |
| MongoDB model | A | R | I | R | I | C |
| Extraction limit | C | R | I | A | I | I |
| Release gate | C | R | I | I | R | A |
| Infrastructure | C | C | A/R | C | I | I |
| Wrong fitment incident | C | R | I | I | R | A |
| Partner export | C | R | C | I | I | A |

One role is accountable per activity.

## Working rhythm

| Meeting | Frequency | Output |
|---|---|---|
| Exception review | Two short sessions a week | Decisions and new reference cases |
| Performance review | Every two weeks | One bottleneck, one experiment |
| Supplier quality | Monthly | Corrections and contract changes |
| Architecture review | Monthly | ADR changes |

A performance change is accepted with a before-and-after run. An opinion about a plan is not evidence.
