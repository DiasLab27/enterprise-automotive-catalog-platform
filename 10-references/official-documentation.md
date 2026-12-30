# Official Documentation

Read on 30 December 2026. Check again before relying on a detail.

| Ref | Subject | Finding used | Link |
|---|---|---|---|
| D-01 | Glue versions | 6.0 default with Spark 4.1; 6.1 also available; 5.1 with Spark 3.5; table format versions | [Release notes](https://docs.aws.amazon.com/glue/latest/dg/release-notes.html) |
| D-02 | Glue and MongoDB | Connection for Glue 4.0+; bookmarks not documented for this source | [MongoDB](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-connect-mongodb-home.html), [bookmarks](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html) |
| D-03 | Change streams | Replica set or sharded cluster; resume depends on operation log | [MongoDB](https://www.mongodb.com/docs/manual/changeStreams/) |
| D-04 | Database Migration Service | MongoDB source limits; Atlas not supported | [AWS DMS](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.MongoDB.html) |
| D-05 | Spark connector | Partitioner choices | [Read options](https://www.mongodb.com/docs/spark-connector/current/batch-mode/batch-read-config/) |
| D-06 | S3 conditional writes | If-Match and If-None-Match | [AWS S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html) |
| D-07 | CloudFront plans | Monthly plans and included transfer, per distribution; signed URLs in every tier; no overage charge, but sustained excess may reduce delivery quality | [Pricing](https://aws.amazon.com/cloudfront/pricing/), [plans](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html) |
| D-08 | Sharing from R2 | Replica pattern, clustering limit | [Manage egress](https://docs.databricks.com/aws/en/delta-sharing/manage-egress), [clone](https://docs.databricks.com/aws/en/delta/clone) |
| D-09 | Unity Catalog scope | One metastore per region; lineage and access do not cross | [Practices](https://docs.databricks.com/aws/en/data-governance/unity-catalog/best-practices) |
| D-10 | Glue price | 0.308 per DPU-hour for Glue 6.0 and later (EU Ireland), 0.44 before; flexible rate 0.203; one-minute minimum | [Pricing](https://aws.amazon.com/glue/pricing/), [price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSGlue/current/eu-west-1/index.json) |
| D-11 | S3 egress and requester pays | 0.09 per GB for the first 10 TB after 100 GB, then 0.085 (tier read for US East only) | [Pricing](https://aws.amazon.com/s3/pricing/), [requester pays](https://docs.aws.amazon.com/AmazonS3/latest/userguide/RequesterPaysBuckets.html) |
| D-12 | R2 price | Storage and requests; new storage price in 2027 | [R2 pricing](https://developers.cloudflare.com/r2/pricing/) |
| D-13 | Lambda limits | 30-minute timeout and 10,240 MB memory | [Limits](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html) |
| D-15 | Athena and table formats | Delta Lake read-only; Iceberg v2 read and write | [Delta](https://docs.aws.amazon.com/athena/latest/ug/delta-lake-tables.html), [Iceberg](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html) |
| D-16 | MongoDB limits | 16 MB per document | [Limits](https://www.mongodb.com/docs/manual/reference/limits/) |
| D-14 | Purview | New governance accounts closed; support ends 12 November 2027 | [Announcement](https://techcommunity.microsoft.com/blog/microsoft-security-blog/a-next-step-in-the-evolution-of-the-microsoft-data-governance-strategy/4572227) |

## Not verified

S3 egress tiers and storage price in the chosen region, eligibility of the real account for a CloudFront plan, the default behaviour changes in Spark 4 for this code, and all MongoDB capacity prices.
