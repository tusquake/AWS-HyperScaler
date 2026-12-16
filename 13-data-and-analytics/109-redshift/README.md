# 109. Redshift

> Amazon Redshift is AWS's managed data warehouse: a database built to run big analytical SQL queries over billions of rows fast. You use it for reports and dashboards over large, structured data.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** roughly $1-$3 using Serverless at the smallest base capacity for an hour or two (check the free trial offer on the pricing page; delete everything at the end)

---

## 🧠 In plain English (real-world analogy)

Imagine a **supermarket**. The cash register system (a normal database like RDS) is designed to handle one customer at a time, quickly: scan, pay, next. That is **OLTP** (Online Transaction Processing).

Now the head office asks: "What was the total sales of dairy in every store for the past three years, by week?" Asking the cash register to answer that would be painfully slow and block customers. So head office copies the sales into a **big analysis building** with many analysts, each assigned a slice of the data, who work in parallel and combine their answers. That building is a **data warehouse**, and Redshift is AWS's version.

| Supermarket analogy | Redshift term |
|---|---|
| Cash register system | Source OLTP database (Aurora, RDS) |
| Analysis building | **Redshift warehouse** |
| Head analyst who splits the question | **Leader node** |
| Team of analysts, each with their own shelves | **Compute nodes** (slices) |
| Data stored sorted by aisle for quick finding | **Sort key** |
| Which analyst gets which rows | **Distribution style / key** |
| Keeping only the needed columns from every ledger | **Columnar storage** |
| Extra temporary analysts hired for rush hour | **Concurrency scaling** |
| Renting the building by the hour with auto staffing | **Redshift Serverless** |

> 💡 **Where the analogy breaks:** unlike the cash register, a warehouse is bad at "update one row at a time, thousands of times a second". It likes **bulk loads** and **big scans**.

---

## 🤔 Why does this exist?

- **Normal databases are row stores.** To sum one column of 100 columns, they read whole rows. Warehouses store by column and read only what is needed.
- **One machine runs out of power.** Redshift uses **MPP** (Massively Parallel Processing): many nodes each work on a slice, and results combine.
- **Analytics hurts production.** Running heavy reports on the app database slows the app. A separate warehouse isolates the load.
- **Business needs one consistent set of numbers** joined from many systems.
- **Traditional warehouses were expensive and slow to buy.** Redshift made them pay-as-you-go.

---

## ⚡ In one minute

- **Redshift** = managed, columnar, MPP **data warehouse**, SQL compatible with PostgreSQL (with differences).
- Two deployment models: **Redshift Serverless** (capacity measured in **RPUs**, you pay per second of use) and **Provisioned clusters** (you pick node types such as **RA3** and a node count).
- **RA3 nodes** separate compute from storage (**Redshift Managed Storage** backed by S3). You scale each independently.
- Load data with **COPY** from S3 (fast, parallel), **zero-ETL integrations** (from Aurora, RDS, DynamoDB and others), streaming ingestion, or **Spectrum** to query S3 directly.
- Tune with **sort keys**, **distribution styles**, compression (mostly automatic), and **materialized views**. Modern Redshift has **Automatic Table Optimization**.
- **Data sharing** lets other Redshift warehouses read live data without copying.
- Redshift is not for single-row transaction processing.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Data warehouse** | Database designed for analysis over large history, not for app transactions. |
| **OLAP / OLTP** | Analytical processing / transaction processing. |
| **Columnar** | Stores each column together. Good for summing and filtering few columns. |
| **MPP** | Many nodes process in parallel, each on their own slice of the data. |
| **Cluster** | A provisioned warehouse: one leader node plus compute nodes. |
| **Leader node** | Receives queries, plans them, coordinates compute nodes. |
| **Compute node / slice** | Worker with CPU, memory and storage; each splits into slices. |
| **RA3** | Current node family with managed storage that scales separately. |
| **DC2** | Older dense-compute node family. Check current docs; RA3 or Serverless are recommended for new work. |
| **Namespace** | Serverless: holds databases, users, encryption settings (the data side). |
| **Workgroup** | Serverless: holds compute settings (RPUs, network, security groups). |
| **RPU** | Redshift Processing Unit. Serverless capacity unit (each RPU gives 16 GB memory). |
| **Distribution key (DISTKEY)** | Column deciding which node gets each row. |
| **Sort key (SORTKEY)** | Column order on disk. Helps skip blocks on range filters. |
| **COPY** | Bulk-load command from S3, DynamoDB or others. |
| **Spectrum** | Query S3 files (via the Glue catalog) from Redshift without loading. |
| **Materialized view** | Stored, refreshable result of a query. |
| **WLM** | Workload management: queues and rules for query priority and memory. |
| **Zero-ETL** | Managed replication from a source database into Redshift with no pipeline to build. |
| **Data sharing** | Share live read access to tables across warehouses and accounts. |
| **VACUUM / ANALYZE** | Re-sort rows and update statistics (now mostly automatic). |

---

## 🟢 Level 1 - Beginner: the basics

### The mental model

A Redshift cluster has two kinds of machines:

1. **Leader node**: you connect to this one. It parses SQL, builds a plan, sends work to the compute nodes, and merges the final result.
2. **Compute nodes**: each holds part of every table and runs its portion of the plan in parallel. Each node is divided into **slices**, and each slice gets a share of the node's memory and CPU.

In **Serverless**, you do not see nodes. AWS manages the cluster for you and you only set a base capacity in RPUs.

```mermaid
flowchart TB
  BI[BI tool or SQL client] --> L[Leader node<br/>plan and coordinate]
  L --> C1[Compute node 1<br/>slices]
  L --> C2[Compute node 2<br/>slices]
  L --> C3[Compute node 3<br/>slices]
  C1 --- S3[(Managed storage<br/>backed by S3)]
  C2 --- S3
  C3 --- S3
  S3 --- SP[Spectrum<br/>S3 data lake files]
```

### Why columnar storage is fast (under the hood)

Take a table `sales(order_id, store, product, amount, date, ... 40 more columns)`. A query `SELECT SUM(amount) FROM sales WHERE date >= '2026-01-01'` needs 2 columns.

- **Row store:** reads all 45 columns of every row from disk.
- **Column store:** reads only `amount` and `date`, about 4% of the bytes.
- Same-type values stored together **compress much better** (for example dates, repeated product names). Compression means even less I/O.
- Data is stored in **blocks** with min/max values (**zone maps**). If the filter says dates after January 1 and a block's max date is December 2025, the block is skipped without reading. A good **sort key** makes this skipping effective.

### How a query runs

1. Client sends SQL to the leader.
2. Leader checks the **result cache**. If the same query ran earlier and the data did not change, the answer returns instantly.
3. Otherwise it compiles and distributes a plan. Each slice scans its local data, filters, aggregates partially.
4. Partial results flow to the leader (or are redistributed between nodes for joins).
5. Leader finishes the aggregation and returns rows.

The expensive moment is the **redistribution of data between nodes for joins** when the join keys are not co-located. This is why distribution design matters (Level 2).

### Provisioned vs Serverless

| | **Serverless** | **Provisioned (RA3 clusters)** |
|---|---|---|
| Setup | Pick RPU base capacity | Pick node type and count |
| Scaling | Automatic, scales RPUs with load and can scale down | Manual or scheduled resize, plus concurrency scaling |
| Billing | Per RPU-second while queries run (60 s minimum per charge); idle costs nothing for compute | Per node-hour, always on (can pause and resume) |
| Storage | Managed storage billed per GB-month | Managed storage billed per GB-month for RA3 |
| Good for | Spiky, unpredictable, dev/test, new projects | Steady 24x7 heavy use where reserved nodes make it cheaper |

### First hands-on: Serverless, load from S3, query

**Cost to practice:** around $1-$3 for an hour or two at a 4 or 8 RPU base capacity (in us-east-1 the on-demand rate has been about $0.375 per RPU-hour; check the pricing page). **Region:** us-east-1.

**Console steps**

1. Open **Amazon Redshift** > **Redshift Serverless** > **Create workgroup** (the console may offer a "free trial" or default creation flow; choose **Customize settings**).
2. **Workgroup name:** `demo-wg`. **Base capacity:** choose the smallest option offered (4 or 8 RPUs; 4 RPUs is available in many Regions).
3. **Namespace name:** `demo-ns`. Set an **admin user name** (for example `awsuser`) and let AWS **manage the admin password in Secrets Manager** (recommended).
4. Network: use the default VPC. **Turn off "publicly accessible"** if you use the in-browser query editor (it works through the console).
5. Create the **IAM role** for S3 access when asked (or later). Click **Save**.
6. Wait a few minutes. Open **Query editor v2**, connect to `demo-wg`.

**SQL in Query editor v2:**

```sql
CREATE TABLE sales (
  order_id   INT,
  store      VARCHAR(20),
  amount     DECIMAL(10,2),
  order_date DATE
);

INSERT INTO sales VALUES
 (1,'NYC',25.50,'2026-12-01'),
 (2,'NYC',12.00,'2026-12-01'),
 (3,'LAX',99.99,'2026-12-02');

SELECT store, SUM(amount) AS total
FROM sales
GROUP BY store
ORDER BY total DESC;
```

(Inserting single rows is fine for a demo. In real work, use COPY.)

**CLI equivalent of the query (Data API, no driver needed):**

```bash
aws redshift-data execute-statement \
  --workgroup-name demo-wg --database dev \
  --sql "SELECT store, SUM(amount) FROM sales GROUP BY store"
# returns an Id; then:
aws redshift-data get-statement-result --id <statement-id>
```

✅ **You should see:** `LAX 99.99` then `NYC 37.5`. The first query on an idle Serverless workgroup can take a few seconds longer as compute spins up.

**What just happened?** Serverless allocated compute, stored your table in managed storage, ran the query in parallel, and will bill you for RPU-seconds used, plus the tiny storage.

---

## 🟡 Level 2 - Practitioner: using it for real

### Loading data

| Method | Use for | Notes |
|---|---|---|
| **COPY from S3** | Bulk loads | Fastest. Split data into many files (a multiple of slices) of equal size, compressed (gzip, zstd) or Parquet. |
| **Zero-ETL integration** | Continuous replication from Aurora, RDS (MySQL, PostgreSQL), DynamoDB, and some SaaS apps | No pipeline to build. Near real-time. Check supported sources. |
| **Streaming ingestion** | Direct from Kinesis Data Streams or MSK via an external schema and materialized view | Low latency analytics |
| **INSERT ... SELECT, CTAS** | Transform inside the warehouse | ELT style |
| **Spectrum external tables** | Leave data in S3, query when needed | Cheaper storage; slower than local |
| **Data API / JDBC / ODBC / Python driver** | Applications and tools | Data API needs no connection management |

Example COPY:

```sql
COPY sales
FROM 's3://my-bucket-123/sales/2026/12/'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftS3Read'
FORMAT AS PARQUET;
```

For CSV: `CSV IGNOREHEADER 1 GZIP`. Always check `STL_LOAD_ERRORS` / `SYS_LOAD_ERROR_DETAIL` when a load fails.

Why COPY is fast: every slice loads a different file at the same time. One giant file loads on one slice (slow). Many equal-sized files use all slices.

### Table design: distribution and sort keys

**Distribution style** decides which node stores each row:

| Style | Meaning | Use when |
|---|---|---|
| **AUTO** (default) | Redshift picks and adapts | Start here |
| **KEY** | Rows with same key value on same node | Large fact and dimension tables that join often on that column (co-located joins) |
| **ALL** | Full copy on every node | Small dimension tables (up to a few million rows) |
| **EVEN** | Round-robin | Table not joined, or no clear key |

**Sort key** orders rows on disk. Choose the column most used in range filters (often `order_date`). **Compound** sort keys help prefix filters, **interleaved** gives equal weight to several columns (rarely needed; check docs for current guidance). With **Automatic Table Optimization (ATO)**, Redshift can pick and change these for you based on workload, so on new tables prefer `DISTSTYLE AUTO SORTKEY AUTO` unless you have strong evidence.

```sql
CREATE TABLE fact_sales (
  sale_id BIGINT,
  customer_id INT,
  product_id INT,
  sale_date DATE,
  amount DECIMAL(10,2)
)
DISTSTYLE KEY DISTKEY (customer_id)
SORTKEY (sale_date);
```

Compression encodings: with `ENCODE AUTO` (default) Redshift picks per column. You rarely need to set them.

### Performance features

| Feature | What it does |
|---|---|
| **Result cache** | Repeat queries return in milliseconds if data unchanged |
| **Materialized views** | Precomputed results, auto-refresh and automatic query rewriting |
| **Concurrency scaling** | Adds temporary capacity for bursts of concurrent queries (a number of free credits accrue each day per cluster; beyond that it is billed per second) |
| **Short query acceleration (SQA)** | Fast lane for short queries |
| **Automatic WLM** | ML-driven queues and priorities |
| **Query priorities / queue rules** | Separate dashboards from heavy ETL |
| **AI-driven scaling (Serverless)** | Adjusts RPUs by workload, with price-performance target settings |
| **Autonomics: auto vacuum, auto analyze** | Maintenance in the background |

### Spectrum: query the lake from the warehouse

```sql
CREATE EXTERNAL SCHEMA lake
FROM DATA CATALOG DATABASE 'shop'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftSpectrumRole';

SELECT count(*) FROM lake.orders_parquet WHERE order_month = '2026-12';
```

Spectrum bills per data scanned in S3 (about $5 per TB scanned; Serverless includes it in RPU billing differently, so check the pricing page for your mode). Use it for **cold or huge history**. Keep **hot** data in Redshift local storage.

### Data sharing

Producer cluster/workgroup shares schemas, tables or views. Consumers (other clusters, other accounts, other Regions in some cases) query the **live** data without copies and without extra load on storage. It enables a hub-and-spoke pattern: one ETL warehouse, many team warehouses sized for their own users.

### Security basics

- **Network:** place in private subnets. Control access with VPC security groups. Use **VPC endpoints** for S3 (enhanced VPC routing) so COPY and UNLOAD traffic stays in your VPC.
- **Auth:** IAM (temporary credentials with `redshift:GetClusterCredentials` or Serverless `GetCredentials`), IAM Identity Center and federated SSO, or database users. **Do not use the admin user for daily work.**
- **Encryption:** at rest with KMS (on by default for new warehouses), in transit with SSL (can be enforced with `require_ssl`).
- **Fine-grained:** column-level grants, **row-level security**, **dynamic data masking**, and Lake Formation integration for Spectrum and shared data.
- **Audit:** connection and user logs to S3 or CloudWatch Logs, plus CloudTrail for API calls.
- **Secrets:** let Redshift **manage the admin password in Secrets Manager**.

### Backups and recovery

- **Automatic snapshots** (incremental) with a retention period (default 1 day for provisioned; adjustable up to 35 days). Serverless has **recovery points** (kept for 24 hours automatically) plus user snapshots.
- **Manual snapshots** are kept until deleted. You pay for their storage.
- **Restore** creates a new warehouse from a snapshot. Table-level restore is available.
- **Cross-Region snapshot copy** for DR.
- **Provisioned Multi-AZ (RA3)** deployment runs compute in two AZs for higher availability. Check the docs for Regions and node types supported.

```bash
aws redshift-serverless create-snapshot \
  --namespace-name demo-ns --snapshot-name demo-snap-1 --retention-period 7
```

### Monitoring

- **Console query monitoring** and **system views** (`SYS_QUERY_HISTORY`, `SYS_QUERY_DETAIL`, `SVL_*`) show query duration, queue time, spilled disk and scanned rows.
- **CloudWatch metrics:** `CPUUtilization`, `PercentageDiskSpaceUsed`, `DatabaseConnections`, `ComputeCapacity` (RPUs for Serverless).
- **Redshift Advisor** gives table-design recommendations.
- Serverless has **usage limits**: set a maximum RPU-hours per day/week/month with an action (log, alert, or turn off user queries) to control cost.

```sql
SELECT query_id, user_id, elapsed_time/1000000 AS secs, query_text
FROM sys_query_history
WHERE status = 'success'
ORDER BY elapsed_time DESC LIMIT 10;
```

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| COPY error `Access denied` / `S3ServiceException` | IAM role not associated or lacks S3 and KMS permission | Associate role to namespace/cluster, allow `s3:GetObject` and `s3:ListBucket`, `kms:Decrypt` |
| COPY slow | One large file or uncompressed small files | Split into many equal-sized compressed files |
| Query slow with `DS_BCAST_INNER` or `DS_DIST_BOTH` in the plan | Data redistributed for joins | Choose better DISTKEY or ALL for small dims |
| `Disk full` | Intermediate results spill, or data bigger than disk | Resize, use RA3/Serverless, reduce cross joins |
| Queue wait long | Too many concurrent queries | Enable concurrency scaling, WLM queues, or more RPUs |
| Cannot connect from laptop | Not publicly accessible, security group, or no route | Use Query editor v2, VPN or bastion, or open a narrow security-group rule |
| Serverless cost surprise | High base capacity, constant polling queries | Lower base RPU, set usage limits, fix the polling BI tool |
| `Serializable isolation violation` | Concurrent writes conflict | Retry, reduce overlapping transactions |

---

## 🔴 Level 3 - Architect: designing with it

### When Redshift is the right answer

Choose Redshift when you have: structured/semi-structured analytical data, many users and dashboards needing consistent sub-second to seconds performance, complex joins across large tables, and a need for strong SQL and governance. It shines as the **serving layer** for BI.

### Decision table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Redshift Serverless** | No capacity planning, pay per use, auto scale, easy dev/test | Harder to predict cost, no node-level tuning | Variable workloads, new projects, many small teams |
| **Redshift provisioned RA3** | Predictable monthly cost, reserved node discounts, control | You size, resize, pause manually | Steady 24x7 workload with strong baseline |
| **Redshift provisioned with Reserved Nodes** | Up to roughly 60-70% less than on-demand for 1-3 year terms (check pricing) | Commitment | Predictable load |
| **Athena** | No infrastructure, cheap for ad-hoc | Less consistent latency, concurrency limits | Occasional queries, lake exploration |
| **Redshift + Spectrum** | Hot data local, cold data in S3 | Two places to tune | Large history, cost-sensitive |
| **Aurora / RDS with read replicas** | Simple, same engine as app | Row store, not for huge scans | Small analytics (under ~1 TB) |
| **OpenSearch** | Text search, logs | Not a warehouse | Search and log analytics |
| **Snowflake / BigQuery (other)** | Other managed warehouses | Not AWS native (BigQuery is another cloud) | Existing standards |

### Reference architecture

```mermaid
flowchart LR
  APP[(Aurora / RDS)] -->|zero-ETL| RS[Redshift producer<br/>warehouse]
  DDB[(DynamoDB)] -->|zero-ETL| RS
  KIN[Kinesis / MSK] -->|streaming ingestion| RS
  S3L[(S3 data lake<br/>Glue catalog)] -->|Spectrum and COPY| RS
  RS -->|data sharing| BI1[Finance warehouse<br/>Serverless]
  RS -->|data sharing| BI2[Marketing warehouse<br/>Serverless]
  BI1 --> QS[QuickSight and BI tools]
  BI2 --> QS
```

Pattern: **one producer warehouse for ingestion and transforms**, **consumer warehouses per team** via data sharing. Workload isolation without data copies.

### Modeling advice

- **Star schema** (a big **fact** table of events, small **dimension** tables) is still the safest design.
- **Fact table**: DISTKEY on the most common join column (or AUTO), SORTKEY on date.
- **Small dimensions**: `DISTSTYLE ALL`.
- Keep **column data types tight** (VARCHAR lengths sized sensibly; wide VARCHAR uses more memory in intermediate steps).
- Prefer **ELT**: load raw to staging, transform with SQL inside Redshift, publish to marts.
- Use **primary and foreign keys as hints**: Redshift does not enforce them but the optimizer uses them. Enforce uniqueness in your load process.
- **Late-arriving data and updates:** a delete and insert (or `MERGE`) pattern. Frequent small updates create many deleted rows that need vacuuming, which is mostly automatic now.

### HA, DR, SLA

- Provisioned clusters are normally **single-AZ**. **Multi-AZ RA3** puts compute resources in two AZs and fails over automatically (check current availability). Serverless is multi-AZ-capable (you provide subnets in at least three AZs in a Region for Serverless workgroups).
- **RPO/RTO:** snapshots with cross-Region copy provide DR with RPO from minutes (automated snapshots about every 8 hours or every 5 GB of changes per node, whichever first) to your manual cadence. RTO is the restore time (tens of minutes to hours depending on size). For low RPO, run a second warehouse fed by the same pipeline.
- Check the Redshift SLA page for current availability commitments.

### Security and compliance design

- Private subnets, no public endpoints. Enhanced VPC routing and endpoint policies.
- **IAM Identity Center** with trusted identity propagation to give per-user audit trails through BI tools.
- **Roles per persona** (RBAC), not per-user grants. Use role hierarchy: `analyst`, `engineer`, `admin`.
- **RLS and masking** for PII. **Lake Formation** for governed Spectrum.
- Customer-managed KMS keys for regulated data. Rotate.
- Audit logging on. Alert on admin logins and unusual UNLOAD to S3.

### Cost levers

| Lever | Effect |
|---|---|
| Serverless base RPU as small as workable, plus **max RPU** cap and **usage limits** | Prevents runaway |
| **Reserved nodes** (provisioned) or **Serverless reservations** | Discounts for steady use (verify current options) |
| **Pause and resume** non-prod provisioned clusters | Pay only storage while paused |
| Compression and good sort keys | Less storage and I/O |
| **Spectrum for cold data**, **UNLOAD** old partitions to S3 Parquet | Cheaper storage tier |
| Drop unused tables and old snapshots | Storage cost |
| Avoid BI tools polling every few seconds on Serverless | Keeps compute awake |
| Use result cache and materialized views | Fewer heavy runs |
| Right-size with Advisor and Compute Optimizer style review | Remove idle capacity |

### Quotas and limits to know (verify in docs)

| Item | Typical value |
|---|---|
| Serverless base capacity | 4 to 1024 RPUs (4 RPU minimum is available in many Regions; older docs say 8 or 32) |
| Max nodes per provisioned cluster | Up to 128 for the largest RA3 node types (smaller node types have lower limits) |
| Concurrent connections | Default 500 per cluster (adjustable by parameter and limited by node size) |
| Max concurrent queries (WLM) | Auto WLM manages; manual WLM has a cap of 50 slots total |
| Max table columns | 1,600 |
| Maximum row/VARCHAR | VARCHAR up to 65,535 bytes |
| Snapshot retention | Automated up to 35 days |

### When NOT to use Redshift

- Single-row, high-rate transactional workloads (use Aurora, DynamoDB).
- Tiny datasets that fit comfortably in PostgreSQL.
- Sporadic once-a-week queries on files already in S3 (Athena is cheaper).
- Full-text search and log analytics (OpenSearch).
- Unstructured data and file blobs (S3).

### Cross-cloud equivalents

| Need | AWS | Google Cloud | Azure |
|---|---|---|---|
| Data warehouse | Redshift | BigQuery | Synapse dedicated SQL pool / Fabric Warehouse |
| Serverless mode | Redshift Serverless | BigQuery (serverless by design) | Fabric / Synapse serverless |
| Query lake files | Spectrum | BigLake external tables | Synapse serverless external tables |
| Share live data | Data sharing | Analytics Hub | Data Share |

### Anti-patterns

- Using Redshift as an app's primary OLTP database.
- Thousands of single-row INSERTs instead of COPY.
- Leaving a big Serverless base capacity for a tiny workload.
- DISTKEY on a skewed column (one node gets most rows).
- Using the admin user in BI tools.
- No usage limits, no monitoring.
- Keeping all history hot forever.

---

## 🌍 Real-world example

**Company:** a travel booking site. Bookings live in Aurora PostgreSQL (about 800 GB). The product team wants dashboards joining bookings, searches (clickstream in S3, 20 TB history) and marketing spend.

**Problem:** running reports on Aurora slowed checkout at peak and could not join clickstream.

**Design:**

1. **Zero-ETL integration** replicates Aurora bookings to a Redshift Serverless **producer** workgroup (about 8-16 RPU base) in seconds.
2. Clickstream stays in S3 as Parquet. The last 90 days are **COPY**-loaded nightly into a local table sorted by date. Older history is queried via **Spectrum**.
3. The producer builds **materialized views** (daily conversion by channel).
4. A **marketing consumer** workgroup (8 RPU) and a **finance consumer** workgroup (8 RPU) read via **data sharing**, so heavy finance month-end queries do not slow marketing dashboards.
5. QuickSight reads from the consumers. Usage limits cap each workgroup at 400 RPU-hours per month.

**Numbers:** Serverless compute bills only while queries run: the producer averages 6 active hours per day at 16 RPU. That is 16 x 6 x 30 = 2,880 RPU-hours, about $1,080 per month at $0.375 per RPU-hour, plus the two consumers and storage of about 3 TB local (a few hundred dollars). Dashboards that took 4-10 minutes on Aurora take 2-8 seconds.

```mermaid
flowchart LR
  AUR[(Aurora bookings)] -->|zero-ETL| P[Producer workgroup]
  S3[(S3 clickstream)] -->|COPY 90 days and Spectrum| P
  P -->|data share| M[Marketing workgroup]
  P -->|data share| F[Finance workgroup]
  M --> Q[QuickSight]
  F --> Q
```

Reasoning: isolate analytics from the transactional database, keep hot data local and cold in S3, and isolate teams with shared (not copied) data. Numbers are illustrative.

---

## 🧹 Clean up

Serverless compute stops billing when idle, but **storage and snapshots keep billing**. Delete the demo.

```bash
# Delete the workgroup first, then the namespace
aws redshift-serverless delete-workgroup --workgroup-name demo-wg
aws redshift-serverless delete-namespace --namespace-name demo-ns
```

Console: Redshift > Serverless dashboard > select namespace > Actions > Delete (choose whether to create a final snapshot; for the lab, skip it). Then delete any **manual snapshots** and **recovery points**, the IAM role you created, and the S3 sample bucket. For provisioned clusters, `aws redshift delete-cluster --cluster-identifier my-cluster --skip-final-cluster-snapshot` removes the cluster.

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Treating Redshift like Postgres for OLTP | Slow, bloated | Use Aurora for transactions |
| Many single-row inserts | Very slow, lots of overhead | Batch with COPY |
| One huge file for COPY | Loads on one slice | Many equal files |
| Bad DISTKEY (skewed) | One node overloaded | Check `SVV_TABLE_INFO.skew_rows`; use AUTO or better key |
| Oversized Serverless base RPU | Pay for unused capacity | Start small, watch, use limits |
| Public endpoint to the internet | Attack surface | Private subnets, VPN or endpoints |
| Using the admin account everywhere | No audit, high risk | Roles per persona |
| Forgetting to delete snapshots | Ongoing cost | Cleanup with retention rules |
| No workload isolation | Dashboards stall during ETL | WLM queues or separate workgroups |

---

## ✅ Check yourself

**Beginner**

1. Why is a columnar warehouse faster for analytics than a row database?
2. What does the leader node do?
3. What is the best way to load a lot of data from S3?

**Architect**

4. Finance and marketing both query a central warehouse and interfere. What do you propose?
5. When would you pick provisioned RA3 over Serverless?

<details>
<summary>Answers</summary>

1. It reads only the columns a query needs, compresses similar values well, and skips blocks using sort-key zone maps.
2. It receives SQL, plans and compiles the query, coordinates compute nodes and merges results.
3. `COPY` from S3, using many equal-sized compressed or Parquet files so all slices load in parallel.
4. Use data sharing: keep one producer warehouse for data, and give each team its own consumer workgroup (Serverless or provisioned) reading live shared data, with usage limits.
5. A steady, heavy, predictable 24x7 workload where reserved nodes make cost lower, or when you need fine control of node types and sizing.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. How does Redshift achieve fast queries?</summary>

Columnar storage, compression, MPP (parallel slices), sort-key zone maps, co-located joins through distribution keys, result caching and materialized views.
</details>

<details>
<summary>2. Distribution styles?</summary>

AUTO, KEY, ALL and EVEN. Use KEY to co-locate large joined tables, ALL for small dimension tables, AUTO as default.
</details>

<details>
<summary>3. Redshift vs Athena?</summary>

Redshift is a warehouse with local optimized storage, strong concurrency and consistent latency for BI. Athena is serverless SQL over S3, best for ad-hoc and lake exploration. They often coexist, with Spectrum bridging them.
</details>

<details>
<summary>4. What is zero-ETL?</summary>

Managed continuous replication from sources like Aurora, RDS and DynamoDB into Redshift without building a pipeline.
</details>

<details>
<summary>5. How do you control Serverless cost?</summary>

Pick a small base RPU, set a maximum RPU, define usage limits with actions, tune queries and BI polling, and use reservations if usage is steady.
</details>

<details>
<summary>6. How do you do DR for Redshift?</summary>

Automated and manual snapshots with cross-Region copy, Multi-AZ where supported, and for tight RPO a second warehouse loaded by the same pipeline.
</details>

---

## 📚 Official docs

- [What is Amazon Redshift?](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html)
- [Amazon Redshift Serverless](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-whatis.html)
- [Billing for Redshift Serverless](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-billing.html)
- [Amazon Redshift pricing](https://aws.amazon.com/redshift/pricing/)
- [Redshift Database Developer Guide](https://docs.aws.amazon.com/redshift/latest/dg/welcome.html)

---

## 🔗 Related topics

- Previous: [Athena and Glue](../108-athena-and-glue/README.md)
- Next: [EMR](../110-emr/README.md)
- Related: [Lake Formation](../112-lake-formation/README.md)
- Related: [QuickSight](../113-quicksight/README.md)
- Related: [Aurora](../../05-storage-and-databases/054-aurora/README.md)
- Related: [Data platform architectures](../115-data-platform-architectures/README.md)
