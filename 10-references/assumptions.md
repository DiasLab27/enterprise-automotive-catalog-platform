# Assumptions and Evidence Levels

| Code | Meaning |
|---|---|
| E1 | Observed in the source documents |
| E2 | Supported by official documentation that was read |
| E3 | Derived from the architecture |
| E4 | Assumption to confirm |
| E5 | Recommendation |
| E6 | Needs empirical validation |

| ID | Assumption | If false |
|---|---|---|
| A-01 | Four hours includes extraction and publication | Change time budget |
| A-02 | A MongoDB secondary can be read | Use export or change events |
| A-03 | 2 million parts, 50,000 configurations, 100 matches on average | Recalculate the model |
| A-04 | One percent of parts change daily | Compare full and incremental again |
| A-05 | Applications can read a pointer | Add an API layer |
| A-06 | Suppliers can define empty values | More manual exceptions |
| A-07 | 40 GB a day and 12 partners come from earlier notes | Measure distribution |
| A-08 | Five percent of the partner file changes daily | Recalculate delta delivery |
| A-09 | Throughput values are placeholders | Replace with POC results |
| A-10 | Scores and risk levels are judgement | Review with stakeholders |
