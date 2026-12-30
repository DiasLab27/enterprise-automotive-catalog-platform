# Implementation Roadmap

```mermaid
gantt
  title Illustrative roadmap in months
  dateFormat YYYY-MM-DD
  axisFormat M%m
  section Learn
  Baseline and cases   :a1, 2030-01-01, 30d
  Foundation and POCs  :a2, 2030-01-20, 45d
  section Build
  MVP one category     :b1, 2030-03-05, 60d
  Full catalogue       :b2, 2030-05-04, 45d
  Increment, partners  :b3, 2030-06-05, 45d
  section Replace
  Parallel catalogues  :c1, 2030-07-01, 60d
  Handover             :c2, 2030-08-20, 20d
```

The year is fictitious. Go-live is expected after about eight months. Two monthly catalogues in parallel set the minimum length of the last stage.

## Milestones

| Milestone | Decision | Evidence |
|---|---|---|
| Baseline | Continue, reduce or stop | Timed process |
| Foundation | Table format and Glue version | POC-1, POC-2 |
| MVP | Extend to all categories | Reference cases, POC-3 |
| Benchmark | Keep A or test B | POC-4 |
| Incremental | Publish increments | Four comparisons |
| Go-live | Stop old process | Checklist |

## Critical path

Access to source data, fitment expert time and the application change that reads the pointer. Spark development can proceed in parallel with synthetic data.

## Early value

After the baseline, the team often can remove a manual step or fix a query. Such improvements are delivered immediately and recorded separately, so that the platform does not claim their benefit.
