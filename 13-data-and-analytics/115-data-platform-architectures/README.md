# 115. Data Platform Architectures

> How to combine S3, Glue, Athena, Redshift, Kinesis, Lake Formation and QuickSight into one data platform: data lake, warehouse, lakehouse, streaming and data mesh, and how to choose.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** Free to read. The optional lab costs a few cents with a tiny S3 file and Athena queries.

## 🧠 In plain English (real-world analogy)

Think of a **city's food supply**.

- **Farms** are your source systems: apps, databases, sensors.
- A **huge warehouse** accepts any crate, any shape, cheaply. That is the **data lake** (Amazon S3).
- A **supermarket** has neat shelves, labels and prices. Shoppers find things fast. That is the **data warehouse** (Amazon Redshift).
- A **sorting depot** cleans, washes and packs. That is **ETL** (Extract, Transform, Load), done by AWS Glue, EMR or Spark.
- A **conveyor belt** moves fresh produce continuously. That is **streaming** (Kinesis, MSK).
- A **catalogue and security guard** says what is in each aisle and who may take it. That is the **Glue Data Catalog and Lake Formation**.
- **Restaurants** serve the final meals to customers. That is **BI** (Business Intelligence): QuickSight dashboards.

| Analogy | AWS service |
|---|---|
| Warehouse of crates | S3 |
| Supermarket | Redshift |
| Sorting depot | Glue, EMR |
| Conveyor belt | Kinesis, Firehose, MSK |
| Catalogue and guard | Glue Data Catalog, Lake Formation |
| Restaurant | QuickSight |
| Quick taste test of a crate | Athena |

**Where the analogy breaks:** food is eaten once. Data is copied and reused many times, and the same crate may feed many restaurants. Also storage and compute are separated in modern designs, which a real warehouse cannot do.

## 🤔 Why does this exist?

- Companies have data in dozens of places. Nobody can answer "how is the business doing?" without gathering it.
- Operational databases (for orders, users) are tuned for many small writes. Running a huge report on them slows the app.
- Raw data keeps growing. Storing it in a database is expensive; storing it in S3 is cheap.
- Different people need different things: analysts want SQL, data scientists want files, executives want dashboards, apps want real-time numbers.
- Rules (privacy, access) must apply in one place, not in 40 scripts.

## ⚡ In one minute

- Almost every AWS data platform follows five layers: **ingest, store, process, serve, govern**.
- **S3 is the centre.** Storage and compute are separate, so you can scale and pay for each alone.
- **Lake** = files in S3 (cheap, flexible). **Warehouse** = managed SQL engine with tuned tables (fast, structured). **Lakehouse** = both worlds together, using open table formats like Apache Iceberg.
- **Batch** processes data in chunks (hourly, daily). **Streaming** processes events as they arrive.
- **Data mesh** is an organisational idea: each domain team owns and publishes its data as a product.
- Start simple: S3 + Glue Catalog + Athena. Add Redshift or streaming only when a real need appears.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Data lake | Storage for raw data of any shape, usually S3. |
| Data warehouse | A database tuned for analytics (big scans, aggregations). |
| Lakehouse | Lake files with warehouse-like features (tables, transactions). |
| ETL / ELT | Extract, Transform, Load. ELT loads first, transforms inside the engine. |
| Batch | Process a bounded chunk of data on a schedule. |
| Streaming | Process unbounded events continuously. |
| Parquet | A columnar file format. Small and fast to scan. |
| Iceberg | An open table format that adds tables, schema change and ACID on S3 files. |
| ACID | Atomic, Consistent, Isolated, Durable: reliable transactions. |
| Partition | Folder-style split of data (e.g. by date) so queries read less. |
| Medallion | Bronze (raw), silver (clean), gold (business-ready) layers. |
| Data catalog | A directory of datasets, schemas and locations. |
| Data mesh | Decentralised ownership of data products by domain teams. |
| Lineage | Where data came from and what changed it. |

## 🟢 Level 1 - Beginner: the basics

### The five-layer mental model

```mermaid
flowchart LR
    S[Sources: apps, DBs, SaaS, IoT] --> I[Ingest: DMS, Firehose, Kinesis, AppFlow]
    I --> L[(Store: S3 data lake)]
    L --> P[Process: Glue, EMR, Athena SQL]
    P --> W[Serve: Redshift, Athena, OpenSearch]
    W --> B[BI and ML: QuickSight, SageMaker]
    G[Govern: Glue Catalog, Lake Formation, IAM, KMS] -.-> L
    G -.-> W
```

| Layer | Question it answers | Main AWS services |
|---|---|---|
| Ingest | How does data arrive? | DMS ([058](../../05-storage-and-databases/058-database-migration-service/README.md)), Firehose and Kinesis ([111](../111-kinesis-firehose-and-msk/README.md)), AppFlow, Transfer Family |
| Store | Where does it rest? | S3 ([044](../../05-storage-and-databases/044-s3/README.md)) |
| Process | How is it cleaned and joined? | Glue ETL, EMR ([110](../110-emr/README.md)), Athena |
| Serve | How do people query it? | Athena, Redshift ([109](../109-redshift/README.md)), OpenSearch ([114](../114-opensearch/README.md)) |
| Govern | Who may see what? | Lake Formation ([112](../112-lake-formation/README.md)), IAM, KMS |
| Consume | How is it shown? | QuickSight ([113](../113-quicksight/README.md)), SageMaker |

### Why S3 is the heart (theory)

In an old on-premises warehouse, disks and CPUs were glued together in one box. To get more space you bought more CPUs. In AWS:

- S3 stores data for pennies per GB per month, with very high durability (designed for 11 nines).
- Compute engines (Athena, Redshift Serverless, EMR, Glue) **read from S3 when needed** and shut down afterwards.
- Many engines can read the **same files** without copying. This is called **decoupled storage and compute**.

### File format matters

| Format | Type | Good for |
|---|---|---|
| CSV / JSON | Row-based text | Landing zone, human readable, big and slow |
| Parquet / ORC | Columnar | Analytics. Reads only the columns you ask for. Often 5 to 10 times smaller than CSV |
| Iceberg / Delta / Hudi | Table format over Parquet | Updates, deletes, time travel, schema change |

A query like `SELECT sum(amount)` on a 100-column table reads **one** column in Parquet but all columns in CSV. Athena bills by data scanned, so format directly affects cost.

### Batch vs streaming

| | Batch | Streaming |
|---|---|---|
| Data arrives as | Files or table snapshots | Events one by one |
| Latency | Minutes to hours | Seconds or less |
| Complexity | Lower | Higher (ordering, late events, state) |
| Typical tool | Glue job, Athena CTAS, EMR | Kinesis Data Streams, MSK, Managed Flink, Firehose |
| Use when | Daily reports, ML training | Fraud alerts, live dashboards |

Rule: **do not stream unless a person or system truly needs an answer in seconds.**

### Small lab (optional, one only)

Cost: a few cents. Region: us-east-1.

1. Make a bucket and upload a tiny CSV:

```bash
aws s3 mb s3://my-bucket-123-data --region us-east-1
printf 'id,city,amount\n1,Paris,10\n2,Rome,25\n3,Paris,5\n' > sales.csv
aws s3 cp sales.csv s3://my-bucket-123-data/sales/sales.csv
```

2. In the Athena console set a query result location (such as `s3://my-bucket-123-data/results/`), then run:

```sql
CREATE DATABASE demo;
CREATE EXTERNAL TABLE demo.sales (id int, city string, amount int)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
LOCATION 's3://my-bucket-123-data/sales/'
TBLPROPERTIES ('skip.header.line.count'='1');
SELECT city, sum(amount) FROM demo.sales GROUP BY city;
```

✅ You should see: Paris 15, Rome 25.

**What just happened?** No server was created. Athena read the file from S3, applied the schema you declared (schema-on-read), and returned results. This is a tiny data lake.

## 🟡 Level 2 - Practitioner: using it for real

### Reference architecture A: batch lake (the default start)

```mermaid
flowchart LR
    DB[(Orders DB)] -->|DMS CDC| B[S3 bronze raw]
    SaaS[SaaS export] --> B
    B -->|Glue ETL| S[S3 silver clean Parquet]
    S -->|Glue or Athena CTAS| G[S3 gold curated]
    G --> A[Athena]
    G --> Q[QuickSight]
    CAT[Glue Data Catalog] -.-> B
    CAT -.-> S
    CAT -.-> G
```

- **Bronze:** exact copy of source. Never edited. Lets you reprocess.
- **Silver:** deduplicated, typed, validated, in Parquet or Iceberg.
- **Gold:** business tables such as `daily_revenue`, shaped for dashboards.
- **Crawlers or explicit DDL** register tables in the Glue Data Catalog ([108-athena-and-glue](../108-athena-and-glue/README.md)).
- Orchestrate with Step Functions ([073](../../07-serverless-event-driven/073-step-functions/README.md)), Glue workflows or Managed Workflows for Apache Airflow (MWAA).

### Reference architecture B: lake plus warehouse

Add Redshift when you need many concurrent BI users with sub-second dashboards, or complex joins over curated data.

- Load gold data with `COPY` from S3, or query S3 in place through **Redshift Spectrum**.
- Use **Redshift Serverless** to avoid cluster sizing (billed by RPU-seconds; check pricing).
- Keep the lake as the system of record and the warehouse as a fast serving layer.

### Reference architecture C: streaming

```mermaid
flowchart LR
    App[Apps and devices] --> KDS[Kinesis Data Streams or MSK]
    KDS --> F[Managed Service for Apache Flink]
    F --> OS[(OpenSearch live dashboards)]
    KDS --> FH[Firehose]
    FH --> S3[(S3 Parquet by hour)]
    S3 --> Ath[Athena]
```

- One stream, two paths: a **hot path** for seconds-latency alerts and a **cold path** to S3 for history. This is the idea behind the "lambda architecture". Many teams now prefer one streaming pipeline writing into Iceberg tables (the "kappa" style) to avoid maintaining two code paths.
- Firehose can convert JSON to Parquet and partition output automatically, which is the easiest way to land streams in S3.

### Reference architecture D: lakehouse with Iceberg

- Store tables as **Apache Iceberg** in S3. AWS supports Iceberg in Athena, Glue, EMR and Redshift, and offers **S3 Tables** (managed Iceberg tables) and **SageMaker Lakehouse** to unify access. Check current docs for feature availability by Region.
- You gain row-level updates and deletes (useful for privacy requests), schema evolution, and time travel queries.
- Cost: you must also run table maintenance (compaction, snapshot expiry). Managed options reduce this work.

### Governance basics

| Need | Tool |
|---|---|
| Know what data exists | Glue Data Catalog, SageMaker Catalog (built on DataZone) |
| Column and row level access | Lake Formation permissions |
| Encryption | S3 SSE-KMS ([096-kms](../../11-security/096-kms/README.md)) |
| PII discovery | Macie ([101-inspector-and-macie](../../11-security/101-inspector-and-macie/README.md)) |
| Audit | CloudTrail ([092-cloudtrail](../../10-observability/092-cloudtrail/README.md)) |
| Cross-account sharing | Lake Formation sharing, or RAM |

### Data quality

Add checks between layers: row counts, null rates, uniqueness, freshness. AWS Glue Data Quality can evaluate rules (DQDL) inside jobs. A failed check should stop the pipeline and alert, not silently publish bad numbers.

### Pricing model

| Component | You pay for |
|---|---|
| S3 | GB-month stored, requests, retrieval for cold classes |
| Athena | Data scanned (per TB), or provisioned capacity |
| Glue | DPU-hours for jobs and crawlers, catalog storage and requests beyond free |
| Redshift | Node hours (provisioned) or RPU-hours (serverless), plus managed storage |
| Kinesis / MSK | Shard hours or throughput, data in and out |
| QuickSight | Per author or reader seat, capacity pricing option |

Check each pricing page for current numbers. Main levers: Parquet, partitioning, lifecycle rules, right-sizing, turning things off.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Athena `HIVE_BAD_DATA` or zero rows | Schema does not match files, wrong location | Fix DDL, check partitions (`MSCK REPAIR TABLE`) |
| Athena query is slow and costly | CSV, no partitions, too many small files | Convert to Parquet, partition, compact files |
| Glue job runs out of memory | Skew or huge files | More workers, repartition |
| Lake Formation `AccessDenied` | IAM allows but Lake Formation does not grant | Add Lake Formation grant to the role |
| Dashboard numbers differ from source | Late data, duplicates | Add dedup key, define freshness rules |
| Thousands of tiny S3 files | Streaming with short buffers | Increase Firehose buffer, compact |

## 🔴 Level 3 - Architect: designing with it

### Choosing the shape

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Pure S3 + Athena lake | Cheapest, serverless, simple | Weaker concurrency, less tuning for dashboards | Starting out, ad hoc analysis, logs |
| Lake + Redshift warehouse | Fast BI, strong SQL, concurrency scaling | Second copy, load jobs, more cost | Many dashboard users, strict SLAs |
| Lakehouse (Iceberg) | One copy, many engines, updates and deletes | Maintenance and format knowledge | Multiple engines, privacy deletes, CDC data |
| Streaming-first | Seconds latency | Hard to operate, ordering and state | Fraud, monitoring, personalisation |
| Data mesh | Scales ownership across big orgs | Needs culture and platform team | 10+ domain teams, central team is a bottleneck |
| Centralised data team | Consistent, simpler | Bottleneck as company grows | Small and mid-size orgs |

### Data mesh on AWS

Principles: domain ownership, data as a product, self-serve platform, federated governance.

- Each domain has its own **AWS account** (see [128-landing-zone-and-multi-account-strategy](../../16-architecture-and-migration/128-landing-zone-and-multi-account-strategy/README.md)) with its own S3 buckets and Glue catalog.
- A central **governance account** holds shared catalog, policies and tags.
- Domains **publish** data products by sharing catalog tables through Lake Formation cross-account sharing or Amazon DataZone / SageMaker Catalog, where consumers request access.
- A platform team provides templates (Terraform or CDK), pipelines, quality checks.

Do not adopt mesh just for fashion. If you have one data team of five, a lake is enough.

### Design principles

1. **Separate storage and compute.** Never lock data inside one engine.
2. **Open formats.** Parquet and Iceberg keep exit doors open.
3. **Immutable raw layer.** Always keep bronze so you can replay.
4. **Partition by how you filter**, usually date. Avoid over-partitioning (millions of tiny partitions).
5. **Idempotent pipelines.** Running a job twice gives the same result.
6. **Treat schema as a contract.** Version it and detect drift.
7. **Cost per query is a design goal**, not an afterthought.

### HA, DR and SLA

- S3 stores data across at least 3 AZs. Cross-Region Replication ([048-s3-replication-and-performance](../../05-storage-and-databases/048-s3-replication-and-performance/README.md)) gives regional DR for data, but the **catalog, IAM, Glue jobs and Lake Formation settings must also be deployed as code in the DR Region**.
- Redshift: use snapshots, cross-Region snapshot copy, and Multi-AZ RA3 option where available. Check current docs.
- Streaming: Kinesis and MSK are Regional; multi-Region needs replication (MSK Replicator, or dual write). State RPO and RTO first; see [118-disaster-recovery](../../14-reliability-engineering/118-disaster-recovery/README.md).
- Pipelines need SLOs (freshness and completeness), not just uptime. See [116-sli-slo-sla-and-error-budgets](../../14-reliability-engineering/116-sli-slo-sla-and-error-budgets/README.md).

### Security design

- Deny public access on all data buckets (default now, still verify). Use bucket policies with VPC endpoint conditions.
- Use **Lake Formation** as the single place for table, column and row permissions rather than raw S3 policies per user.
- Encrypt with KMS keys per domain. Mind that cross-account readers need key policy grants too.
- Mask or tokenise PII before the silver layer when possible.
- Use IAM Identity Center groups for analysts ([017-identity-center-sso](../../02-iam-and-identity/017-identity-center-sso/README.md)).
- Log data access with CloudTrail data events for sensitive buckets.

### Networking

- Use **gateway VPC endpoints** for S3 and DynamoDB (free) so ETL in private subnets avoids NAT charges ([030-privatelink-and-vpc-endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md), [024-nat-gateway](../../03-networking-vpc/024-nat-gateway/README.md)).
- Keep compute in the same Region as the data. Cross-Region reads cost transfer fees and time.

### Cost levers

| Lever | Effect |
|---|---|
| Parquet + compression + partitioning | Cuts Athena scan cost sharply |
| S3 lifecycle to cheaper classes | Lowers storage on old bronze data |
| Compact small files | Fewer requests, faster queries |
| Redshift Serverless base capacity limits, pause unused clusters | Stops idle spend |
| Spot for EMR task nodes | Big compute savings for fault-tolerant jobs |
| Workgroup data-scanned limits in Athena | Prevents runaway queries |
| Retention policy per layer | Delete what has no purpose |

### Quotas and limits

Always check Service Quotas ([010-service-quotas-and-limits](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md)). Common ones: Athena concurrent queries per account, Glue concurrent job runs and DPUs, Kinesis shards per stream, Redshift nodes per account. Values change; do not hard-code them in designs.

### When NOT to build a big platform

- You have a few GB of data and Postgres handles it.
- No one owns data quality.
- There is no clear consumer. Build for a question, not for "someday".

### Alternatives and equivalents

| Concept | AWS | GCP | Azure |
|---|---|---|---|
| Lake storage | S3 | Cloud Storage | ADLS Gen2 |
| Serverless SQL on files | Athena | BigQuery external tables | Synapse serverless SQL |
| Warehouse | Redshift | BigQuery | Synapse / Fabric Warehouse |
| ETL | Glue, EMR | Dataflow, Dataproc | Data Factory, Databricks |
| Streaming | Kinesis, MSK, Flink | Pub/Sub, Dataflow | Event Hubs, Stream Analytics |
| Governance | Lake Formation, DataZone | Dataplex | Purview |
| BI | QuickSight | Looker | Power BI |
| Unified platform | SageMaker Unified Studio / Lakehouse | BigQuery + Vertex | Microsoft Fabric |

### Anti-patterns

- **Data swamp:** dumping files with no catalog, owner or quality checks.
- Running heavy analytics on the production OLTP database.
- Streaming everything "just in case".
- Copying the same data into five engines with five access models.
- Giving analysts direct S3 write access to curated layers.
- No lifecycle rules, so bronze grows forever.

## 🌍 Real-world example

**Story:** An online retailer has 12 million orders a year in Aurora, plus clickstream (about 30 million events a day) and a marketing SaaS export.

```mermaid
flowchart TD
    A[(Aurora orders)] -->|DMS CDC| B[S3 bronze]
    C[Web events] --> K[Kinesis Data Streams]
    K --> FH[Firehose to Parquet]
    FH --> B
    M[Marketing CSV] --> B
    B -->|Glue ETL nightly| S[S3 silver Iceberg]
    S -->|SQL models| G[S3 gold]
    G --> R[(Redshift Serverless)]
    R --> QS[QuickSight dashboards]
    G --> AT[Athena for analysts]
    LF[Lake Formation] -.-> S
    LF -.-> G
```

Reasoning with numbers:

- Clickstream: 30M events x about 1 KB = about 30 GB per day raw JSON. As Parquet it is roughly 5 to 8 GB. Over a year that is about 2.5 TB, which is a small S3 bill.
- Executives need dashboards loading in under 3 seconds for 80 users at 9am. Athena alone struggled with concurrency, so gold tables are loaded into Redshift Serverless. Analysts keep using Athena for exploration.
- Customers can ask for deletion (privacy law). Iceberg `DELETE` in silver handles it without rewriting the full lake by hand.
- Orders data freshness SLO: 99 percent of days, gold is updated by 6:00 am. A Step Functions failure sends an SNS alert.
- Start-up phase: the first version was only S3 + Glue + Athena + QuickSight. Redshift was added in month 4 when concurrency became a real problem.

## 🧹 Clean up

For the optional lab:

```bash
aws s3 rm s3://my-bucket-123-data --recursive
aws s3 rb s3://my-bucket-123-data
```

In Athena, run `DROP TABLE demo.sales;` and `DROP DATABASE demo;`. If you created crawlers, Glue jobs, Redshift Serverless namespaces or Kinesis streams while exploring, delete them too.

## ⚠️ Common mistakes

1. Building a warehouse before there is a question to answer.
2. Keeping data as CSV and wondering why Athena is expensive.
3. No catalog, so nobody knows what the data means.
4. Forgetting that Lake Formation and IAM both must allow access.
5. Over-partitioning (by user id) and creating millions of partitions.
6. No raw layer, so a bug cannot be fixed by replay.
7. Skipping data quality checks.
8. Using NAT Gateway for all S3 traffic instead of a gateway endpoint.

## ✅ Check yourself

**Beginner**

1. What is the difference between a data lake and a data warehouse?
2. Why is Parquet cheaper to query than CSV in Athena?
3. What do bronze, silver and gold mean?

**Architect**

4. When would you add Redshift to an existing S3 + Athena platform?
5. What must you replicate for DR besides the S3 data?

<details>
<summary>Answers</summary>

1. A lake stores raw files of any shape cheaply (S3). A warehouse is a tuned SQL engine with structured tables for fast analytics.
2. Parquet is columnar and compressed, so queries read only needed columns and fewer bytes. Athena charges by bytes scanned.
3. Raw copy, cleaned and typed data, and business-ready tables.
4. When many concurrent users need fast, consistent dashboard performance, or complex joins and workloads outgrow Athena's concurrency and latency.
5. The catalog definitions, Lake Formation permissions, IAM roles, KMS keys, job code and pipelines, all as infrastructure as code. Also streaming state and any warehouse data.
</details>

## 🎤 Interview questions

<details>
<summary>1. Explain lake, warehouse and lakehouse in one minute.</summary>
A lake is cheap file storage for raw data. A warehouse is a managed engine with structured tables optimised for SQL. A lakehouse puts warehouse features (tables, ACID, schema evolution) on open lake files, such as Iceberg on S3.
</details>

<details>
<summary>2. How do you design a pipeline to be reliable?</summary>
Immutable raw data, idempotent jobs, orchestration with retries and alerts, data quality gates, schema contracts, monitoring of freshness and volume.
</details>

<details>
<summary>3. Batch or streaming for a daily sales report?</summary>
Batch. Streaming adds cost and complexity with no benefit when nobody needs second-level freshness.
</details>

<details>
<summary>4. How do you secure a multi-team data lake?</summary>
Central catalog, Lake Formation column and row permissions, KMS encryption, per-domain accounts, IAM Identity Center groups, CloudTrail audit, Macie for PII.
</details>

<details>
<summary>5. What is a data mesh and when is it a bad idea?</summary>
Domain teams own their data as products with federated governance. Bad for small orgs without the platform and culture to support it.
</details>

## 📚 Official docs

- [AWS prescriptive guidance: data lakes and analytics](https://docs.aws.amazon.com/prescriptive-guidance/)
- [Disaster recovery of workloads on AWS (whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)
- [Amazon SageMaker overview (lakehouse naming)](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html)

## 🔗 Related topics

- Previous: [114-opensearch](../114-opensearch/README.md)
- Next: [116-sli-slo-sla-and-error-budgets](../../14-reliability-engineering/116-sli-slo-sla-and-error-budgets/README.md)
- Related: [108-athena-and-glue](../108-athena-and-glue/README.md), [109-redshift](../109-redshift/README.md), [112-lake-formation](../112-lake-formation/README.md), [132-reference-architectures](../../16-architecture-and-migration/132-reference-architectures/README.md)
