# Risk Register

| ID | Risk | Level | Probability | Impact | Mitigation | Proposed owner | Residual |
|---|---|---|---|---|---|---|---|
| R-01 | A few-hour goal is missed because the real delay is manual or upstream | Critical | High | High | Timed process map before build | Product owner | Medium |
| R-02 | A wrong safety-related fitment is published | Critical | Medium | Very high | Reference cases, exclusions, expert approval, rollback | Fitment lead | Medium |
| R-03 | Readers see a partial or mixed catalogue | Critical | Medium | High | Immutable versions, pointer, session pinning | Catalogue engineering | Low |
| R-04 | Extraction slows the operational database | High | Medium | High | Secondary, limits, stop rule | Database owner | Low |
| R-05 | Deleted parts remain published | High | High | High | Key comparison, complete-part replacement | Data platform | Low |
| R-06 | Supplier data is reused without a right | High | Medium | High | Rights in contract, export rule | Legal, supplier manager | Medium |
| R-07 | Skew or universal parts break the time budget | High | Medium | Medium | Separate path, benchmark with real distribution | Data platform | Medium |
| R-08 | Incremental result drifts from truth | High | Medium | High | Weekly full comparison | Catalogue engineering | Low |
| R-09 | Partner access leaks | Medium | Medium | Medium | Short life, one path per partner | Security | Low |
| R-10 | Library or Glue upgrade breaks jobs | Medium | Medium | Medium | Version pin and reference run | Data platform | Low |
| R-11 | Three serving versions exceed disk or memory | Medium | Medium | High | Size before load, retention | Database owner | Low |
| R-12 | A faulty run repeats and spends without limit | Medium | Low | Medium | Duration and capacity caps | Platform | Low |
| R-13 | File size is not optimal | Low | Medium | Low | Weekly compaction | Data platform | Low |

3 critical, 5 high, 4 medium and 1 low. Residual levels are judgements; no mitigation has been tested.
