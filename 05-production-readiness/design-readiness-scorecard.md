# Design Readiness Scorecard

Scale: 0 absent, 1 identified, 2 partly designed, 3 coherent, 4 detailed with validation criteria, 5 implemented and proven. Performance has the highest weight because it is the main need.

| Dimension | Weight | Score | Why | Evidence missing | Next level needs |
|---|---|---|---|---|---|
| Functional fit | 12 | 4 | Rules, versions and flows defined | Real rules | Approved reference cases |
| Architecture quality | 8 | 4 | Few services, options compared | External review | Implementation |
| Performance | 18 | 3 | Model, bottlenecks, protocol | Baseline | Benchmark design with real distribution |
| Scalability | 10 | 3 | Three load levels and design limit | Volumes | Same |
| Reliability and publication | 12 | 4 | Atomic switch, gate, rollback | Application constraints | POC-3 |
| Security | 8 | 3 | Access matrix and threats | Network detail | Reviewed low-level security design |
| Governance and data rights | 6 | 2 | Roles named, contracts not seen | Supplier rights | Legal review |
| Data quality | 8 | 4 | Contracts, reference cases, gate | Thresholds | Real defects tested |
| FinOps | 8 | 3 | Unit cost and break-even | MongoDB and labour cost | Costed MVP |
| Observability | 3 | 3 | Indicators, runbooks | Limits agreed | Alerts tested |
| DevOps | 4 | 3 | Candidate comparison | Current tool | Pipeline proof |
| Delivery feasibility | 3 | 3 | Phased effort | Team | Named staff |

Weighted score: (48 + 32 + 54 + 30 + 48 + 24 + 12 + 32 + 24 + 9 + 12 + 9) / 100 = 334 / 100 = **3.3 out of 5**.
