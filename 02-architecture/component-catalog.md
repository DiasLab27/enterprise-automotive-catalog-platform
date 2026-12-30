# Component Catalogue

| Component | Responsibility | Owner | Failure effect | Recovery | Phase |
|---|---|---|---|---|---|
| Intake Lambda | Register supplier delivery, check size and type | Data platform | New deliveries wait | Event retry and failure queue | MVP |
| Glue extraction | Read source snapshot or changes | Data platform | Data is not refreshed | Restart from committed boundary | MVP |
| Glue standardisation | Apply contracts and quality rules | Data platform | Run stops | Repeat step | MVP |
| Impact calculation | Find affected parts | Catalogue engineering | Fall back to full run | Full run | Phase 5 |
| Compatibility job | Expand rules | Catalogue engineering | No new release | Repeat step | MVP |
| Release build | Prepare MongoDB and files | Catalogue engineering | No switch | Delete candidate, repeat | MVP |
| Release gate | Decide on publication | Product, experts | Current version stays | Manual decision | MVP |
| Active pointer | Identify the version | Catalogue engineering | Applications use cached version | Restore document | MVP |
| Serving MongoDB | Catalogue reads | Application operations | Catalogue unavailable | Replica election, restore | MVP |
| Step Functions | Order, retries, state | Data platform | No new run | Resume failed step | MVP |
| CloudFront | Partner delivery | Platform | Downloads delayed | Direct controlled access | Phase 5 |
| Terraform | Infrastructure | Platform | No change possible | State recovery | Foundation |

## Single points of failure

| Item | Treatment |
|---|---|
| Fitment expert | Written rules, reference cases, second reviewer |
| Active pointer | Replicated database, application keeps last known version |
| Source MongoDB | Raw snapshots allow recalculation without it |
| Region | Raw data, rules and releases copied to a second region |

## Redundancies removed

Two definitions of Gold tables, two orchestrators, two governance catalogues, and Databricks beside Glue.
