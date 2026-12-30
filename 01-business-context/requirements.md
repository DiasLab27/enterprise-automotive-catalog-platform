# Requirements

"Explicit" comes from the anonymised requirements text or designs. "Inferred" is my deduction.

| ID | Requirement | Origin | Priority |
|---|---|---|---|
| FR-001 | Generate a catalogue in a few hours | Explicit | Mandatory |
| FR-002 | Ingest MongoDB, supplier files and APIs, and price sources | Explicit | High |
| FR-003 | Calculate part-to-vehicle compatibility | Explicit | Mandatory |
| FR-004 | Recalculate only impacted entities | Explicit | High |
| FR-005 | Publish versions and allow rollback | Explicit | High |
| FR-006 | Give Product and Business teams analysis-ready data | Explicit | High |
| FR-007 | Distribute to marketplaces and partners | Explicit | Medium |
| TEC-001 | Use AWS with Glue, S3 and Lambda | Explicit | Mandatory |
| TEC-002 | Use PySpark for transformation | Explicit | Mandatory |
| TEC-003 | Optimise MongoDB structures | Explicit | Mandatory |
| TEC-004 | Use Terraform | Explicit | High |
| NFR-001 | Scale with parts, vehicles and relationships | Explicit | Mandatory |
| NFR-002 | Keep catalogue reads responsive during generation | Inferred | High |
| NFR-003 | Never expose a partial or mixed catalogue | Inferred | High |
| DQ-001 | Guarantee quality and integrity | Explicit | Mandatory |
| SEC-001 | Control access and isolate partners | Inferred | High |
| SEC-002 | Respect supplier data rights | Inferred | High |
| OPS-001 | Automate deployment | Explicit | High |
| OPS-002 | Automate data administration | Explicit | High |
| OPS-003 | Monitor generation and publication | Inferred | High |
| DOC-001 | Maintain technical documentation | Explicit | Medium |
| FIN-001 | Control cost | Explicit | High |
| LEAD-001 | Work with Product and Business teams | Explicit | High |

23 requirements. Technologies named in the need are treated as constraints. Any deviation needs a justification in an [ADR](../03-architecture-decisions/README.md).

## Interpretation of "a few hours"

I propose **four hours at p95** from cut-off time to published version (E5). It includes extraction, checks and publication, not computation alone. The business must confirm the start event: last supplier file, a fixed hour or a price change.

## Open questions in order

1. What are the steps and waiting times of the current month?
2. Is MongoDB managed or self-hosted? Which version, topology and load?
3. How many active parts, vehicle configurations and relationships?
4. What does an empty engine or trim mean in each supplier feed?
5. Do partners need full files, changes or an API?
