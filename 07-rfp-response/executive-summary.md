# Executive Summary

**Situation.** The catalogue is released once a month. The business wants an update in a few hours.

**First finding.** Monthly is a release rhythm. The computation time is unknown. The delay may come from extraction, manual checks or approvals, so the study starts with a timed baseline.

**Proposal.** Use the named AWS services. Calculate compatibility from supplier rules, first in full and then only for impacted parts. Build each catalogue as a new version. Check it, then make it visible with one switch. Keep the previous version for a ten-minute rollback.

**Why this option.** Three architectures were scored on thirteen criteria. AWS native obtains 4.08, AWS with Databricks 3.55 and multi-cloud 2.71. Databricks remains an option if a measured trigger is met.

**A corrected business case.** An earlier note estimated partner egress at 8,640 USD a month. The correct list-price result is about 1,287. Sending changes instead of full files could reduce it to about 97 under a 5 % change hypothesis. A second cloud is not justified by these figures.

**What is not proven.** The four-hour objective. The model gives from about 1.6 to 5.8 hours depending on document design and limits. A benchmark decides.

**Status.** Design readiness 3.3 out of 5, operational readiness 0.7, production No-Go.

**Decision requested.** Fund 25 days for the baseline, then decide on the 115 further days that lead to the MVP.
