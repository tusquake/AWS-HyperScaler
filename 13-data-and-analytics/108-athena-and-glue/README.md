# 108. Athena and Glue

> Athena lets you run SQL directly on files in S3 with no servers. Glue keeps the table catalog and runs the jobs that clean and convert your data. Together they are the base of a simple data lake.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** well under $1 with a tiny dataset (Athena bills per data scanned; Glue crawlers bill per DPU-hour; delete everything at the end)

---

## 🧠 In plain English (real-world analogy)

Think of a **huge warehouse full of boxes of paper records** (your files in S3). You do not want to build a new filing system and move everything. You want to ask questions like "how many orders last March?" and get an answer.

- **Glue Data Catalog** is the **card catalog at the library entrance**. It says: "Orders are in aisle 4, each card has these columns, and they are stored as Parquet files."
- **Athena** is the **research assistant** you hire per question. The assistant reads the catalog, walks to the right shelves, reads only what is needed, and hands you a table of results. You pay per question, based on how many boxes were opened.
- **Glue ETL jobs** are the **night crew** that re-pack messy boxes into neat, compressed, labeled ones so tomorrow's questions are cheaper and faster. (ETL means Extract, Transform, Load.)

| Library analogy | AWS term |
|---|---|
| Warehouse of boxes | **S3 bucket** with data files |
| Card catalog | **Glue Data Catalog** (databases and tables) |
| Staff who scans the shelves and writes cards | **Glue crawler** |
| Research assistant paid per box opened | **Athena** (pay per TB scanned) |
| Night crew repacking boxes | **Glue ETL job** (Spark) |
| Boxes sorted by year/month shelves | **Partitions** |
| Compact boxes with labeled columns | **Parquet** files |

> 💡 **Where the analogy breaks:** the card catalog holds **only descriptions**, never the data. Deleting a table in the catalog does not delete the S3 files (for normal external tables).

---

## 🤔 Why does this exist?

- **Loading data into a database first is slow and costly.** For logs, clickstreams and exports, you often just want to query them where they are.
- **Data lakes are cheap.** S3 costs a fraction of a database disk, and storage and compute can scale separately.
- **Many tools need to agree what a "table" is.** A shared catalog means Athena, EMR, Redshift Spectrum and Glue all see the same table definitions.
- **Raw files are messy.** CSV and JSON are big and slow to scan. Converting them to columnar formats can cut scanning cost dramatically.
- **Ad-hoc analysis should not need a cluster.** Analysts want to type SQL and get an answer.

---

## ⚡ In one minute

- **Amazon Athena** = serverless, interactive SQL on S3 (engine based on Trino and Presto, plus Spark notebooks). No servers to manage.
- **Pricing:** by default, you pay per **data scanned** (roughly $5 per TB in us-east-1 with a 10 MB minimum per query; check the pricing page). Failed queries and DDL (like CREATE TABLE) are free.
- **AWS Glue** = serverless data integration: **Data Catalog**, **crawlers**, **ETL jobs** (Spark, Python shell, Ray), **workflows**, **Data Quality**, and more.
- The **Glue Data Catalog** is the shared metadata store (a Hive-metastore compatible catalog) used by Athena, EMR, Redshift Spectrum and Lake Formation.
- **Cost trick #1:** store data as **Parquet or ORC**, **compressed**, and **partitioned**. This can cut scan size by 90% or more.
- Athena is great for ad-hoc and moderate workloads. For heavy, constant, concurrent BI use, consider Redshift.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Data lake** | Raw and processed data kept as files in S3, in open formats. |
| **Schema-on-read** | The structure is applied when you read the data, not when you write it. |
| **Data Catalog** | Glue's central list of databases, tables, columns and where the data lives. |
| **Database (in catalog)** | A folder-like grouping of tables. Not a server. |
| **Table (external)** | A definition pointing to S3 files. Data stays in S3. |
| **Crawler** | Glue job that scans S3, guesses the schema and creates or updates tables. |
| **Partition** | A folder naming scheme like `year=2026/month=12/` that lets queries skip data. |
| **Parquet / ORC** | Columnar file formats: store by column, compressed, fast to scan only needed columns. |
| **Columnar** | Data stored column by column, so reading 2 of 50 columns reads about 4% of the bytes. |
| **SerDe** | Serializer/Deserializer: the code that reads a file format (JSON, CSV, Parquet). |
| **Workgroup** | Athena setting group: output location, cost limits, engine version, per team. |
| **DPU** | Data Processing Unit in Glue: 4 vCPU and 16 GB memory. You pay per DPU-hour. |
| **ETL** | Extract, Transform, Load. Reading data, changing it, writing it somewhere else. |
| **CTAS** | CREATE TABLE AS SELECT: write query results as a new table (and files). |
| **Iceberg** | Open table format on S3 that adds updates, deletes, time travel and schema evolution. |
| **Spark** | Distributed data-processing engine that Glue jobs run on. |
| **Federated query** | Athena querying other sources (RDS, DynamoDB, etc.) through connectors. |

---

## 🟢 Level 1 - Beginner: the basics

### The mental model

There are only three moving parts:

1. **Files** in S3 (the data).
2. **A table definition** in the Glue Data Catalog (the map).
3. **A query engine** (Athena) that reads the map, then reads only the needed file parts.

Athena itself stores **no data**. It stores query history and results in S3 (a results bucket you choose).

```mermaid
flowchart LR
  U[You: SQL query] --> A[Athena engine]
  A -->|1. look up table| C[(Glue Data Catalog)]
  A -->|2. read needed files| S[(S3 data lake)]
  A -->|3. write result CSV| R[(S3 results bucket)]
  A --> U
  J[Glue crawler or ETL job] -->|creates tables / rewrites data| C
  J --> S
```

### What happens on one Athena query (under the hood)

1. You submit `SELECT ...`. Athena checks you have permission (IAM, and Lake Formation if enabled).
2. It asks the Data Catalog for the table: columns, file format, **S3 location**, partitions.
3. It plans the query: which **partitions** to read (partition pruning), which **columns** (columnar format), and how to split the work.
4. A **fleet of workers** (managed by AWS, shared, you never see them) reads the files in parallel from S3.
5. Results are combined, written as a CSV to your **query results location**, and shown to you.
6. You are billed for bytes **scanned**, rounded up to a 10 MB minimum per query. (Compressed bytes count, so compression lowers cost.)

Why design it like this? S3 can supply huge parallel read bandwidth, and keeping compute separate from storage means you pay for compute only when you ask a question. The cost of that design: every query pays the cost of reading data from S3 again. Hence the importance of file format, size and partitions.

### File formats compared

| Format | Type | Splittable | Scan cost | Use for |
|---|---|---|---|---|
| CSV | Row, text | If uncompressed | High | Small, simple exports |
| JSON | Row, text | Mostly | High | Raw logs, then convert |
| **Parquet** | **Columnar**, binary | Yes | **Low** | Default for analytics |
| ORC | Columnar, binary | Yes | Low | Hive/EMR-heavy shops |
| Avro | Row, binary | Yes | Medium | Streaming and schema evolution |

### First hands-on: query a CSV in S3

**Cost to practice:** a few cents. **Region:** us-east-1.

**Step 1 - Put a tiny file in S3** (Console: S3 > create bucket `my-bucket-123` > upload; or CLI):

Create a local file `orders.csv`:

```text
order_id,customer,amount,order_date
1001,alice,25.50,2026-12-01
1002,bob,12.00,2026-12-01
1003,alice,99.99,2026-12-02
```

```bash
aws s3 mb s3://my-bucket-123 --region us-east-1
aws s3 cp orders.csv s3://my-bucket-123/orders/orders.csv
```

(Each table needs its own folder: Athena reads **all files in the folder**, so the folder `orders/` becomes the table.)

**Step 2 - Set the query results location** (Console: Athena > Settings > Manage > pick `s3://my-bucket-123/athena-results/`).

**Step 3 - Create a database and table in the Athena query editor:**

```sql
CREATE DATABASE shop;

CREATE EXTERNAL TABLE shop.orders (
  order_id int,
  customer string,
  amount double,
  order_date string
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
LOCATION 's3://my-bucket-123/orders/'
TBLPROPERTIES ('skip.header.line.count'='1');
```

**Step 4 - Query:**

```sql
SELECT customer, SUM(amount) AS total
FROM shop.orders
GROUP BY customer
ORDER BY total DESC;
```

**CLI version of the query:**

```bash
aws athena start-query-execution \
  --query-string "SELECT customer, SUM(amount) AS total FROM shop.orders GROUP BY customer" \
  --query-execution-context Database=shop \
  --result-configuration OutputLocation=s3://my-bucket-123/athena-results/
# note the QueryExecutionId in the output, then:
aws athena get-query-results --query-execution-id <id>
```

✅ **You should see:** two rows: `alice 125.49` and `bob 12.0`. The "Data scanned" shown beside the result is a few hundred bytes (you are billed the 10 MB minimum, which is a tiny fraction of a cent).

**What just happened?** `CREATE EXTERNAL TABLE` wrote only a **definition** in the Glue Data Catalog. The data stayed in S3. The query read the file once and summed the amounts.

> If you see `HIVE_BAD_DATA` or all values in the first column, check the delimiter and header line. If you see `Unable to verify/create output bucket`, set the results location.

---

## 🟡 Level 2 - Practitioner: using it for real

### Glue Data Catalog in depth

- **Hierarchy:** Catalog (one per account per Region) > Databases > Tables > Partitions.
- A table stores: column names and types, file format and SerDe, **S3 location**, partition keys, table properties.
- The first million objects stored in the catalog and the first million requests per month are free (check pricing page). Beyond that there are small charges.
- Access to the catalog and S3 is controlled by IAM, and optionally by **Lake Formation** (fine-grained permissions on databases, tables, columns).
- The same catalog is used by **EMR**, **Redshift Spectrum**, **Athena**, and Glue jobs. Creating tables via any of them creates the same objects.

### Crawlers

A **crawler** samples files, infers schema, detects partitions, and registers or updates tables.

| Pros | Cons |
|---|---|
| Quick start, no DDL writing | Bills per DPU-hour of runtime |
| Detects new partitions | Can guess wrong types or merge schemas oddly |
| Runs on a schedule | Surprise schema changes can create duplicate tables |

For production, many teams skip crawlers for known schemas. They define tables in IaC (Terraform, CloudFormation) and add partitions with **partition projection** or `MSCK REPAIR TABLE`.

```bash
aws glue create-crawler \
  --name orders-crawler \
  --role arn:aws:iam::123456789012:role/GlueCrawlerRole \
  --database-name shop \
  --targets '{"S3Targets":[{"Path":"s3://my-bucket-123/orders/"}]}'
aws glue start-crawler --name orders-crawler
```

### Partitioning and the cost of a query

Suppose logs are stored like `s3://my-bucket-123/logs/year=2026/month=12/day=15/part-0001.parquet`.

```sql
SELECT count(*) FROM logs
WHERE year = '2026' AND month = '12' AND day = '15';
```

Athena reads only that one day's folder. Without a partition filter, it scans everything. Billing difference is typically 30x to 365x for time-series data.

**Adding partitions:**

| Method | How | Use when |
|---|---|---|
| `MSCK REPAIR TABLE logs;` | Scans S3 for new folders | Small tables, Hive-style folder names |
| `ALTER TABLE ... ADD PARTITION` | Explicit | A few partitions |
| Crawler | Scheduled | Convenience |
| **Partition projection** | Define the pattern in table properties. Athena computes partitions without catalog lookups | Many partitions, predictable naming (dates), fastest planning |
| Glue ETL writes partitions | Job adds them | ETL pipelines |

Do not over-partition. Thousands of tiny files per partition make queries slower. Aim for files of roughly **128 MB to 1 GB** each, and a partition count in the thousands, not millions.

### Convert to Parquet with CTAS

```sql
CREATE TABLE shop.orders_parquet
WITH (
  format = 'PARQUET',
  write_compression = 'SNAPPY',
  external_location = 's3://my-bucket-123/orders_parquet/',
  partitioned_by = ARRAY['order_month']
) AS
SELECT order_id, customer, amount, order_date,
       substr(order_date, 1, 7) AS order_month
FROM shop.orders;
```

(In CTAS the partition columns must be last in the SELECT list.) Now queries on `orders_parquet` scan far fewer bytes and can skip months.

### Glue ETL jobs

| Job type | Engine | Use for |
|---|---|---|
| **Spark** (PySpark or Scala) | Distributed Spark | Big transformations, joins |
| **Python shell** | Single Python process | Small scripts, light work |
| **Ray** | Ray engine | Python-heavy parallel work |
| **Visual ETL (Glue Studio)** | Generates Spark script | Low-code pipelines |
| **Streaming ETL** | Spark streaming from Kinesis/Kafka | Continuous ingestion |

- **Pricing:** per **DPU-hour**, billed per second with a 1-minute minimum (about $0.44 per DPU-hour for standard ETL in us-east-1; verify on the pricing page). Flex execution (cheaper, not time-critical) exists for some jobs.
- Jobs have **job bookmarks** (remember which files were already processed), **workflows** and **triggers** for chaining, and **Data Quality** rules.
- Glue versions (for example Glue 4.0, 5.0) correspond to Spark, Python and library versions. Pick a current version unless pinned.

A minimal PySpark Glue script:

```python
import sys
from awsglue.utils import getResolvedOptions
from awsglue.context import GlueContext
from pyspark.context import SparkContext

args = getResolvedOptions(sys.argv, ["JOB_NAME"])
glue = GlueContext(SparkContext())
spark = glue.spark_session

df = spark.read.option("header", "true").csv("s3://my-bucket-123/orders/")
df.write.mode("overwrite").partitionBy("order_date") \
  .parquet("s3://my-bucket-123/orders_clean/")
```

### Athena configuration and controls

| Setting | Purpose |
|---|---|
| **Workgroups** | Separate teams, results locations, tags, and **per-query data scan limits** and per-workgroup alarms |
| **Engine version** | Athena engine version 3 is based on Trino; used by default for SQL |
| **Provisioned capacity** | Reserve DPUs for predictable performance and cost instead of per-TB pricing |
| **Query result reuse** | Reuse earlier identical results to save cost and time |
| **Encryption** | Encrypt results with SSE-S3, SSE-KMS or CSE-KMS |
| **Federated queries** | Lambda-based connectors to query RDS, DynamoDB, Redshift, on-prem |
| **Spark notebooks** | Interactive Spark sessions without a cluster |
| **Table formats** | Iceberg (read/write, MERGE, time travel), Hudi and Delta (read) |

### Integrations

| With | How |
|---|---|
| **S3** | Data and results. Use SSE-KMS and bucket policies. |
| **CloudTrail, ALB, VPC Flow Logs, S3 access logs** | Query logs directly with documented `CREATE TABLE` templates and partition projection |
| **QuickSight** | Use Athena as a data source for dashboards |
| **Lake Formation** | Column and row-level security |
| **EMR and Redshift Spectrum** | Share the same catalog |
| **EventBridge and Step Functions** | Orchestrate Athena queries and Glue jobs |
| **Kinesis Firehose** | Deliver and convert streaming data to partitioned Parquet |

### Monitoring and cost visibility

- Athena shows **data scanned** for each query. Query history lists every run.
- CloudWatch metrics per workgroup (`ProcessedBytes`, `TotalExecutionTime`).
- Set a **workgroup scan limit** (for example 1 TB per query) to avoid accidental `SELECT *` on a petabyte.
- Glue job runs show DPU-seconds, logs in CloudWatch Logs, and the **Spark UI**.
- Cost Explorer filter: service **Athena**, **AWS Glue**, and tag-based allocation via workgroup tags.

### Troubleshooting

| Error or symptom | Cause | Fix |
|---|---|---|
| `HIVE_PARTITION_SCHEMA_MISMATCH` | Partition schema differs from table | Recreate table or fix partition columns |
| `HIVE_CURSOR_ERROR` / `HIVE_BAD_DATA` | File does not match table schema or format | Check format, delimiter, compression, corrupted file |
| Query returns 0 rows | Partitions not loaded | `MSCK REPAIR TABLE` or use partition projection |
| `Access Denied` on S3 | Missing IAM permission, bucket policy or KMS key access | Allow `s3:GetObject`, `s3:ListBucket` on the data and results buckets, `kms:Decrypt` if encrypted |
| `Query exhausted resources at this scale factor` | Very large join/sort on limited memory | Filter earlier, use CTAS, avoid giant `ORDER BY`, or use Spark or Redshift |
| `TOO_MANY_OPEN_PARTITIONS` (writing) | CTAS or INSERT creates more than the partition limit (100 in a single write) | Break the work into batches or use Glue |
| Slow query on many tiny files | Small-file problem | Compact with CTAS or a Glue job to 128 MB or larger files |
| Glue job `OutOfMemoryError` | Data skew or too few DPUs | Add workers, repartition, use G.2X workers |
| Crawler made a table per file | Inconsistent folder layout | Fix layout, set crawler "single schema" option |

---

## 🔴 Level 3 - Architect: designing with it

### Reference architecture: the lake layers

```mermaid
flowchart LR
  SRC[Sources<br/>apps DB logs events] --> RAW[(S3 raw<br/>bronze)]
  RAW -->|Glue ETL| CUR[(S3 cleaned<br/>silver Parquet)]
  CUR -->|Glue ETL or CTAS| MART[(S3 curated<br/>gold marts)]
  CAT[(Glue Data Catalog<br/>and Lake Formation)] --- RAW
  CAT --- CUR
  CAT --- MART
  MART --> ATH[Athena]
  MART --> RS[Redshift Spectrum]
  ATH --> QS[QuickSight]
```

Pattern: **bronze** (raw, immutable), **silver** (cleaned, typed, deduplicated, Parquet or Iceberg), **gold** (business-ready aggregates). Keep raw forever (cheap), rebuild downstream if logic changes.

### Design choices and trade-offs

| Decision | Option A | Option B | Choose A when | Choose B when |
|---|---|---|---|---|
| Query engine | **Athena** (serverless) | **Redshift** (warehouse) | Ad-hoc, spiky, light concurrency | Constant, many users, sub-second BI, complex joins |
| Pricing | **On-demand per TB** | **Provisioned capacity (DPUs)** | Occasional queries | Steady heavy use, need predictable cost/perf |
| Table format | Hive-style Parquet | **Apache Iceberg** | Append-only, simple | Need updates, deletes, upserts, time travel, schema evolution, compaction |
| Schema discovery | Crawlers | Explicit DDL in IaC | Exploration, unknown sources | Production, governed schemas |
| Partition management | MSCK / crawler | **Partition projection** | Few partitions | Many predictable partitions |
| ETL engine | **Glue Spark** | EMR | Serverless, moderate scale, simple ops | Very large scale, custom tuning, many frameworks |
| ETL for small data | Glue Python shell, Lambda | Glue Spark | Tiny data (under a few GB) | Larger data |
| SQL transforms | Athena CTAS / INSERT | Glue Spark | Simple SQL, small teams | Complex logic, ML prep |

### Iceberg: the modern default for lakes

Plain Parquet folders are append-only in practice. Updating a row means rewriting files and hoping no one reads mid-write. **Apache Iceberg** adds a metadata layer (snapshots and manifests) giving you:

- Atomic commits (readers see a consistent snapshot).
- `UPDATE`, `DELETE`, `MERGE INTO` from Athena.
- **Time travel** (`FOR TIMESTAMP AS OF ...`).
- Schema evolution without rewriting data.
- Hidden partitioning and partition evolution.
- **Compaction** (`OPTIMIZE`) and snapshot cleanup (`VACUUM`) to control small files and storage.

Create one:

```sql
CREATE TABLE shop.orders_iceberg (
  order_id bigint,
  customer string,
  amount double,
  order_date date
)
PARTITIONED BY (month(order_date))
LOCATION 's3://my-bucket-123/orders_iceberg/'
TBLPROPERTIES ('table_type'='ICEBERG');
```

Amazon S3 Tables (managed Iceberg tables in S3) is another option that automates compaction. Check the current docs for its status and Region availability.

### Performance tuning checklist

1. **Columnar + compressed** (Parquet with Snappy or ZSTD).
2. **Partition by the columns used in WHERE** (usually date). Not by high-cardinality IDs.
3. **File size** 128 MB to 1 GB. Compact small files.
4. **Select only needed columns.** Never `SELECT *` on wide tables.
5. **Put the big table first in joins** (or let the optimizer do it). Filter before joining.
6. Use `LIMIT` with care: it does not reduce data scanned on unsorted data in many cases.
7. Use **approximate** functions (`approx_distinct`) for large cardinality.
8. **Bucketing / sorting** within partitions for point lookups.
9. **S3 request limits**: very many tiny files cause throttling (HTTP 503 SlowDown). Spread across prefixes and compact.
10. Reuse results (**query result reuse**) for dashboards that rerun the same query.

### Security and IAM

- **Two levels of permissions:** Athena/Glue API permissions (`athena:StartQueryExecution`, `glue:GetTable`) **and** data permissions (S3 object access). Without Lake Formation, the user's IAM identity must reach S3 directly.
- With **Lake Formation**, you grant table/column/row permissions to roles, and Athena uses them. This is the recommended approach for multi-team lakes (see the Lake Formation topic).
- **Encrypt** S3 data (SSE-S3 or SSE-KMS), results, and Glue job bookmarks and logs. Grant `kms:Decrypt` where needed.
- **Block Public Access** on the buckets. Use bucket policies to restrict by VPC endpoint when needed.
- **Network:** Athena is a public regional service but you can use **VPC interface endpoints** (AWS PrivateLink) so that traffic stays on the AWS network. Glue jobs can run with a **Glue connection** into your VPC subnets to reach databases, which requires NAT or VPC endpoints for S3.
- **Governance:** CloudTrail logs Athena and Glue API calls. Use workgroups per team with tags and scan limits.
- **PII:** classify data with Macie, mask with Lake Formation data filters or Glue sensitive data detection.

### HA, DR and SLA

- Athena and Glue are **regional managed services** running across multiple AZs. There is nothing for you to fail over inside a Region.
- **Your data is your DR.** Use S3 **Cross-Region Replication** of the lake buckets, plus replicate or recreate the **Glue catalog** (export with scripts or IaC; there is no built-in cross-Region catalog replication except through tools such as Lake Formation or AWS-provided sample utilities).
- Treat table definitions, jobs and workgroups as **code** (Terraform/CloudFormation). Then DR is "redeploy and point at replicated data".
- Check the service SLA pages for current commitments.

### Quotas and limits to know (verify current values in Service Quotas)

| Item | Notes |
|---|---|
| Athena DML query timeout | Default 30 minutes (adjustable) |
| Athena DDL timeout | 600 minutes |
| Concurrent queries (active DML) | Per-account, per-Region quota (varies by Region), request increases |
| Query string length | 262,144 bytes |
| Partitions in a single CTAS/INSERT INTO | Up to 100 partitions written per query |
| Glue catalog | Many millions of partitions per table feasible, but planning slows without projection |
| Glue DPU per job | Account quota on concurrent DPUs |
| S3 request rates | 3,500 writes and 5,500 reads per second per prefix |

### Cost levers

| Lever | Effect |
|---|---|
| Parquet + compression | Up to 90%+ fewer bytes scanned |
| Partition filters | Scan only relevant folders |
| Workgroup scan limits | Cap accidental spend |
| Provisioned capacity | Predictable cost for heavy use |
| Result reuse and caching | Avoid repeat scans |
| Glue **Flex** and right-sized workers; auto-scaling | Cut ETL cost |
| S3 lifecycle on raw and results buckets | Delete query results older than 7-30 days |
| Avoid crawlers on huge prefixes | Crawler DPU-hours add up |

### When NOT to use Athena/Glue

- **Low-latency app queries** (milliseconds): use a database (Aurora, DynamoDB) or OpenSearch.
- **High-concurrency dashboards with sub-second SLAs** on huge data: Redshift is a better fit.
- **Frequent single-row updates** on plain Parquet: use Iceberg, or a database.
- **Tiny datasets**: just use a database or a spreadsheet.
- **Very heavy Spark with custom tuning, long-lived clusters**: consider EMR.

### Alternatives and cross-cloud equivalents

| Need | AWS | Google Cloud | Azure |
|---|---|---|---|
| Serverless SQL on object storage | Athena | BigQuery (external tables, BigLake) | Synapse serverless SQL pool |
| Metadata catalog | Glue Data Catalog | Dataplex / BigLake metastore | Microsoft Purview / Unity Catalog |
| Serverless ETL | Glue | Dataflow, Dataproc Serverless | Data Factory, Synapse Spark |
| Warehouse | Redshift | BigQuery | Synapse dedicated SQL |

### Anti-patterns

- Querying large CSV or JSON directly all day.
- One partition per customer ID (millions of partitions).
- Thousands of tiny files from a streaming job with no compaction.
- Crawlers running every 5 minutes on a huge prefix.
- Sharing one workgroup with no limits across the company.
- Treating the catalog as a backup (it holds no data).
- Giving all analysts `s3:*` instead of governed access.
- `SELECT *` into dashboards.

---

## 🌍 Real-world example

**Company:** an e-commerce site keeps ALB access logs and clickstream JSON in S3. About 2 TB of raw JSON gets added per month, and analysts query it with Athena.

**Before:** raw JSON, no partitions. Each analyst query scans the whole 24 TB year: 24 TB x $5 = **$120 per query**. Ten queries a day is $1,200 a day.

**Fixes:**

1. A **Glue Spark job** (nightly, about 10 DPUs for 20 minutes = 3.3 DPU-hours = about $1.50) converts each day's JSON to **Parquet with Snappy**, partitioned by `year/month/day`. Size drops from 2 TB to about 200 GB per month.
2. Table uses **partition projection** on date. No crawlers needed.
3. A **workgroup** caps each query at 500 GB scanned.
4. Dashboards use **query result reuse** for 30 minutes.

**After:** a typical "yesterday's errors by URL" query reads one day's Parquet folder and only 4 columns: about 3 GB scanned, which costs **$0.015**. Monthly Athena bill drops from tens of thousands of dollars to under $300.

```mermaid
flowchart LR
  ALB[ALB logs and clickstream JSON] --> RAW[(S3 raw)]
  RAW -->|nightly Glue job| PQ[(S3 Parquet<br/>partitioned by day)]
  PQ --> ATH[Athena workgroup<br/>with scan limit]
  ATH --> QS[QuickSight dashboards]
```

Reasoning: change the **shape of the data** once, so every future query is cheap.

---

## 🧹 Clean up

Athena has no idle cost. Storage and Glue resources do.

```bash
# Delete tables and database (catalog only; files stay)
aws glue delete-database --name shop

# Delete the crawler if created
aws glue delete-crawler --name orders-crawler

# Remove the data and results (this deletes the files permanently)
aws s3 rm s3://my-bucket-123 --recursive
aws s3 rb s3://my-bucket-123
```

Console check: Athena > Workgroups (delete extra workgroups), Glue > Jobs and Crawlers (nothing left), S3 > no leftover results buckets.

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Querying CSV/JSON at scale | Pay for every byte | Convert to Parquet |
| No partitions or wrong partition keys | Full scans | Partition by date (the usual WHERE) |
| Too many tiny files | Slow and S3 throttling | Compact to 128 MB+ |
| `SELECT *` | Reads all columns | Name columns |
| Forgetting the results bucket policy and lifecycle | Cost and access errors | Lifecycle rule to expire results |
| Several files with different schemas in one folder | Errors and wrong data | One schema per table folder |
| Assuming deleting a table deletes data | Surprise leftover storage | Delete S3 files separately |
| Crawlers on everything | DPU bills and schema drift | IaC tables and partition projection |
| No scan limits | Runaway cost | Workgroup limits and alarms |

---

## ✅ Check yourself

**Beginner**

1. What does the Glue Data Catalog store: data or descriptions of data?
2. How does Athena charge by default?
3. Why is Parquet cheaper to query than CSV?

**Architect**

4. Your Athena bill is $9,000 a month, mostly scanning raw JSON. List the first three changes.
5. When would you choose Redshift over Athena?

<details>
<summary>Answers</summary>

1. Descriptions (schemas, locations, partitions). The data is in S3.
2. Per amount of data scanned (about $5 per TB in us-east-1, 10 MB minimum per query). Provisioned capacity is an alternative.
3. It is columnar and compressed, so queries read only needed columns and fewer bytes.
4. Convert to compressed Parquet or Iceberg, partition by date and filter on it, and add workgroup scan limits (plus compaction and result reuse).
5. For constant, high-concurrency BI with low latency needs, complex joins on large data, or when you want a managed warehouse with workload management.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. How do Athena and Glue relate?</summary>

Athena is the query engine. Glue provides the Data Catalog that Athena uses for table metadata, and Glue crawlers and ETL jobs prepare the data. All of it works on files in S3.
</details>

<details>
<summary>2. How do you reduce Athena cost?</summary>

Use Parquet or ORC with compression, partition and filter on partitions, select needed columns, compact files, use workgroup limits and result reuse, and consider provisioned capacity for steady heavy use.
</details>

<details>
<summary>3. What is partition projection?</summary>

A table property that tells Athena how partition values are formed (for example date ranges), so it computes partitions itself instead of looking them up in the catalog. It speeds planning and removes the need to add partitions.
</details>

<details>
<summary>4. Why use Iceberg?</summary>

It adds ACID commits, row-level update and delete, time travel, schema evolution and compaction on top of S3 files.
</details>

<details>
<summary>5. How do you secure a shared data lake?</summary>

Encrypt with KMS, block public access, use Lake Formation for table, column and row permissions, use workgroups per team, log with CloudTrail, and use VPC endpoints.
</details>

<details>
<summary>6. What is the small-files problem?</summary>

Many tiny files cause heavy per-file overhead and S3 request limits. Fix by compacting into files of 128 MB to 1 GB.
</details>

---

## 📚 Official docs

- [What is Amazon Athena?](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)
- [Athena performance tuning tips](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning.html)
- [Amazon Athena pricing](https://aws.amazon.com/athena/pricing/)
- [What is AWS Glue?](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html)
- [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html)
- [AWS Glue pricing](https://aws.amazon.com/glue/pricing/)

---

## 🔗 Related topics

- Previous: [Cost optimization and Compute Optimizer](../../12-cost-management/107-cost-optimization-and-compute-optimizer/README.md)
- Next: [Redshift](../109-redshift/README.md)
- Related: [Lake Formation](../112-lake-formation/README.md)
- Related: [QuickSight](../113-quicksight/README.md)
- Related: [S3](../../05-storage-and-databases/044-s3/README.md)
- Related: [Data platform architectures](../115-data-platform-architectures/README.md)
