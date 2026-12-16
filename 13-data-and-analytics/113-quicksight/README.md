# 113. QuickSight

> Amazon QuickSight is AWS's cloud business-intelligence (BI) tool: you connect data, build charts and dashboards in the browser, and share them with a team. It is now branded Quick Sight inside the Amazon Quick Suite family.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** a free trial is usually offered for new accounts, then a per-user monthly fee (check the pricing page; delete the subscription at the end)

---

## 🧠 In plain English (real-world analogy)

Think of a **car dashboard**. The engine (your databases and data lake) produces thousands of numbers a second. You do not want to read raw sensor logs while driving. You want a speedometer, a fuel gauge and a warning light.

**QuickSight builds the dashboard for your business.** The sensors are your data sources. The designer's workshop is where an **author** picks gauges (charts). The driver, the **reader**, just looks and clicks.

| Dashboard analogy | QuickSight term |
|---|---|
| Sensors and the engine | **Data sources** (Athena, Redshift, RDS, S3, SaaS) |
| Sensor readings copied into a fast panel memory | **SPICE** (in-memory cache) |
| Reading the sensor live every time | **Direct Query** |
| The workshop where gauges are designed | **Analysis** |
| The finished dashboard in the car | **Dashboard** (published, read-only for viewers) |
| Gauge types (dial, bar, map) | **Visuals** (charts) |
| Mechanic who builds dashboards | **Author** |
| Driver who only looks | **Reader** |
| Only show the driver's own trip | **Row-level security** |

> 💡 **Where the analogy breaks:** a car dashboard shows live data by design. In QuickSight, a dashboard on SPICE shows data **as of the last refresh**. If the refresh failed last night, you see yesterday's numbers.

---

## 🤔 Why does this exist?

- **Raw data is not insight.** Executives and sales teams need charts and trends, not SQL results.
- **Traditional BI tools need servers and licences per seat.** QuickSight is serverless and can charge readers per session.
- **Scaling to thousands of viewers** is hard on a database. SPICE absorbs the load so dashboards do not hammer your warehouse.
- **Embedding analytics inside your own app** (customer-facing dashboards) needs a service that scales and handles security.
- **AWS data is already in AWS.** A native tool connects with IAM, VPC and the Glue catalog without moving data out.

---

## ⚡ In one minute

- **QuickSight** = serverless BI: **datasets** > **analyses** > **dashboards**. You pay per **user** (authors and readers) and for **SPICE** capacity; reader billing can be per user or per session. Check the pricing page for the current plans.
- **Naming:** in October 2025 AWS repositioned QuickSight inside **Amazon Quick Suite** (an AI-powered workspace). The BI part is called **Quick Sight**. Names have changed more than once, and the console and API still use `quicksight`. Check the current docs for the latest branding.
- **SPICE** (Super-fast, Parallel, In-memory Calculation Engine) caches data for fast dashboards. **Direct Query** goes to the source every time.
- **Data sources:** Athena, Redshift, RDS and Aurora, S3 (manifest files), OpenSearch, Snowflake, Salesforce, files (CSV, Excel), and more.
- **Security:** IAM, IAM Identity Center or SSO, **row-level** and **column-level** security, VPC connections to private data.
- **Embedding** dashboards in web apps is a core feature.
- Great for: quick dashboards, embedded analytics, AWS-centered data stacks.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **BI (Business Intelligence)** | Tools and practice of turning data into reports and dashboards. |
| **Data source** | A connection to where the data lives (for example Athena). |
| **Dataset** | A prepared table in QuickSight built from a data source (fields, joins, calculated columns). |
| **SPICE** | QuickSight's in-memory engine. Datasets are imported and compressed there. |
| **Direct Query** | Each visual sends a live query to the source. |
| **Analysis** | The editing workspace where authors build visuals. |
| **Visual** | One chart, table, KPI or map. |
| **Sheet** | A page within an analysis or dashboard. |
| **Dashboard** | A published read-only version of an analysis that others view. |
| **Author / Reader** | A user who builds / a user who views. In the Quick Suite plans, roles may be named by plan (for example Professional and Enterprise); check current docs. |
| **Admin** | Manages users, data sources, permissions and settings. |
| **Calculated field** | A new column computed with a formula. |
| **Parameter / filter / control** | Interactive choices viewers use to slice the data. |
| **Row-level security (RLS)** | A rule that shows each user only certain rows. |
| **Column-level security (CLS)** | Hide certain columns from certain users. |
| **Embedding** | Showing a dashboard inside your own web app. |
| **Namespace** | Isolated tenant space for multi-tenant embedding. |
| **Insights / forecast / anomaly detection** | Built-in ML features for narratives, forecasts and outliers. |
| **Paginated reports** | Pixel-perfect printable reports (PDF/email) for scheduled delivery. |

---

## 🟢 Level 1 - Beginner: the basics

### The three objects (mental model)

1. **Dataset:** "which data and which fields". Built from a data source (a table, a custom SQL query, a file). You may join tables, rename fields, create calculated fields and choose SPICE or Direct Query.
2. **Analysis:** "which charts". The authoring canvas. Drag fields onto visuals.
3. **Dashboard:** "the published product". A snapshot of an analysis you share with readers.

Why split them? So that **data prep** (done once, reusable) is separate from **visual design** (many analyses can reuse one dataset) and **publication** (readers cannot break the design).

### SPICE vs Direct Query (the key concept)

| | **SPICE** | **Direct Query** |
|---|---|---|
| Where data lives for dashboards | Copied into QuickSight's in-memory store | Stays in your database |
| Speed | Fast and consistent | Depends on the source |
| Load on source | Only during refresh | On every dashboard view and filter click |
| Freshness | As of last refresh (scheduled or API-triggered) | Always current |
| Cost | SPICE capacity (per GB-month beyond included amount) | Source query costs (Athena scans, Redshift compute) |
| Good for | Most dashboards, many viewers | Real-time needs, very large data you cannot import |

**Under the hood of SPICE:** when you import, QuickSight reads the data (with the query you defined), compresses it column by column into memory-optimized storage, and replicates it for availability. Dashboard queries run against this copy using a massively parallel engine. That is why a dashboard with 500 viewers does not melt your Redshift cluster.

```mermaid
flowchart LR
  A[Athena] --> DS[Dataset]
  R[Redshift] --> DS
  S3[S3 files] --> DS
  DB[RDS or Aurora] --> DS
  DS -->|import| SP[(SPICE in-memory)]
  DS -.->|Direct Query| A
  SP --> AN[Analysis<br/>authors build visuals]
  AN -->|publish| DASH[Dashboard]
  DASH --> RD[Readers]
```

### First hands-on: sign up and build one chart

**Cost to practice:** the first sign-up often includes a 30-day free trial for a number of users (check the sign-up page). Afterwards it is a monthly per-user fee. **Region:** us-east-1 is the example. The QuickSight account is created in a **home Region** you choose and the choice matters for SPICE data location.

**Console steps**

1. In the AWS Console search **QuickSight** (or **Quick Suite**) and choose **Sign up** / **Create account**.
2. Choose an **edition or plan** (Enterprise is the full-featured option; read the page for the current plan list).
3. Choose **authentication**: IAM Identity Center (recommended for people) or IAM federated or QuickSight-managed users. Give an account name (unique) and notification email.
4. On **permissions**, tick **Amazon Athena** and **Amazon S3** (and select the bucket `my-bucket-123` that holds your demo data).
5. Finish. You land in the home page.
6. **Datasets > New dataset > Upload a file.** Upload a small CSV, for example:

```text
region,product,sales,month
EU,Widget,120,2026-10
EU,Gadget,80,2026-10
US,Widget,200,2026-10
US,Gadget,150,2026-11
EU,Widget,140,2026-11
```

7. **Next > Visualize.** In the analysis, drag **sales** to the value well and **region** to the group/color well. Choose a bar chart. Add a second visual: sales by month (line chart).
8. Click **Publish dashboard**, name it `sales-demo`, and share with yourself.

**CLI check (read-only):**

```bash
aws quicksight list-dashboards --aws-account-id 123456789012 --region us-east-1
aws quicksight list-data-sets --aws-account-id 123456789012 --region us-east-1
```

(Replace the placeholder account ID with your own. The CLI service name remains `quicksight`.)

✅ **You should see:** a bar chart with EU and US totals (EU 340, US 350) and a line chart by month. The dashboard appears in the **Dashboards** list.

**What just happened?** QuickSight imported the CSV into SPICE (a dataset), you built visuals in an analysis, and publishing created a read-only dashboard that readers can open without editing rights.

---

## 🟡 Level 2 - Practitioner: using it for real

### Connecting to AWS data

| Source | How | Notes |
|---|---|---|
| **Athena** | Choose the workgroup and database/table, or write custom SQL | Great for S3 lakes; Direct Query pays Athena scans per interaction, so prefer SPICE |
| **Redshift** | Cluster endpoint or Serverless workgroup; IAM or database credentials | Use a VPC connection if private |
| **RDS / Aurora** | Host, port, database, user | Private databases need a **VPC connection** (QuickSight creates ENIs in your subnets) |
| **S3 (manifest)** | JSON manifest listing file locations and format | Good for CSV and Parquet files |
| **OpenSearch** | Domain endpoint | Limited SQL features |
| **SaaS** | Salesforce, ServiceNow, Jira and others | OAuth connectors |
| **Snowflake, Teradata, SQL Server, and others** | Native connectors | Requires network path |

**Private data:** if your Redshift or RDS is in a private subnet, create a **VPC connection** (subnets, security group) under **Manage QuickSight > VPC connections**. The security group must allow QuickSight to reach the database port. Without this, you see connection timeouts.

### Dataset preparation

- **Join** tables (inner, left, right, full) inside the dataset editor.
- **Calculated fields:** `ifelse({sales} > 100, 'High', 'Low')`, `dateDiff()`, `sumOver()`, level-aware calculations (`sum({sales}, [{region}])`).
- **Change data types, rename fields, hide fields, set geospatial roles.**
- **Filters at dataset level** reduce the data imported into SPICE (saves SPICE capacity).
- **Refresh:** schedule hourly/daily/weekly/monthly (Enterprise supports frequent schedules, check the limit per dataset per day), or trigger by API after your pipeline finishes.
- **Incremental refresh** loads only new data for a time window.

Trigger a refresh from your pipeline:

```bash
aws quicksight create-ingestion \
  --aws-account-id 123456789012 \
  --data-set-id my-dataset-id \
  --ingestion-id refresh-2026-12-16-01 \
  --region us-east-1

aws quicksight describe-ingestion \
  --aws-account-id 123456789012 \
  --data-set-id my-dataset-id \
  --ingestion-id refresh-2026-12-16-01
```

Each ingestion ID must be unique. The describe call returns a status such as `INITIALIZED`, `RUNNING`, `COMPLETED` or `FAILED`.

### Visual types and interactivity

| Need | Use |
|---|---|
| Compare categories | Bar and column charts |
| Trend over time | Line and area charts |
| Parts of a whole (few) | Pie or donut, treemap |
| Two measures | Scatter plot |
| Single number | KPI visual with comparison and sparkline |
| Detail | Table, pivot table |
| Location | Maps (point and filled) |
| Flow | Sankey, funnel |
| Distribution | Histogram, box plot |

Interactivity: **filters**, **parameters** with **controls** (drop-downs, sliders), **actions** (click a bar to filter other visuals or open a URL), **drill-down** hierarchies, and **themes** for branding. Built-in **ML insights** add forecasts, anomaly detection and automatic narratives.

### Sharing and users

| Item | How |
|---|---|
| **Add users and groups** | Via IAM Identity Center sync, or invite by email, or IAM federation |
| **Share a dashboard** | Give a user or group **Viewer** (or **Co-owner**) permission on the dashboard |
| **Folders** | Group assets and manage permissions at the folder level |
| **Email reports** | Schedule PDF or image snapshots to readers |
| **Paginated reports** | Pixel-perfect reports for printing and email delivery |
| **Alerts** | Threshold alerts on KPI visuals, emailed to users |
| **Embedding** | Registered-user embedding, anonymous embedding (capacity pricing), console embedding |

### Row-level security (RLS) example

Use a **permissions dataset** (a table that lists who may see which rows) and attach it to the main dataset.

Permissions CSV:

```text
UserName,region
alice,EU
bob,US
manager1,
```

(A blank value means all rows for that column.) Upload as a dataset, then in the main dataset choose **Row-level security > Select permissions dataset**. Now alice sees only EU rows, bob only US rows. For groups use `GroupName` as a column. For **tag-based** RLS in embedding, pass session tags in the embed URL. **Column-level security** is configured in the dataset by restricting columns to specific users and groups.

### Embedding (customer-facing analytics)

Create an embed URL (backend, using IAM credentials and an allow-listed domain):

```bash
aws quicksight generate-embed-url-for-registered-user \
  --aws-account-id 123456789012 \
  --user-arn arn:aws:quicksight:us-east-1:123456789012:user/default/alice \
  --experience-configuration '{"Dashboard":{"InitialDashboardId":"my-dashboard-id"}}' \
  --region us-east-1
```

Add the allowed domains to **Manage QuickSight > Domains and Embedding** first. The URL is short-lived and single-use, so your backend must generate a fresh one per page load. Check current docs for the latest embedding options and any renamed parameters.

### Pricing model (what you pay for)

| Component | Idea |
|---|---|
| **Authors / Admins** | Monthly fee per user (varies by plan and edition) |
| **Readers** | Either a small monthly fee per reader with a cap, or **pay per session** (a session is a 30-minute window of activity) with a monthly cap per reader. Check current plan rules. |
| **SPICE** | Included allowance per author, then per-GB-month charge |
| **Capacity pricing** | Fixed monthly fee for a block of reader sessions. Good for large or anonymous audiences (embedding) |
| **Add-ons** | Paginated reports, Q or AI/agent features, alerts and more, priced per user or usage |
| **Data source costs** | Athena scans, Redshift compute, and so on (separate bills) |

Pricing and plan names changed with Quick Suite. **Always read the current pricing page** before sizing a rollout.

### Monitoring and operations

- **Refresh history** per dataset: failed refreshes appear in the dataset's **Refresh** tab and generate email on failure if configured.
- **CloudWatch metrics** (namespace `AWS/QuickSight`): `IngestionErrorCount`, `IngestionInvocationCount`, `IngestionLatency`, dashboard/visual load times (`DashboardViewLoadTime`) for embedded use.
- **CloudTrail** logs API calls (`CreateDashboard`, `UpdatePermissions`). Enable **dashboard and asset usage reports** through the admin console or CloudTrail analysis.
- **Asset-as-code:** export/import with the **Asset Bundle APIs** (`start-asset-bundle-export-job`, `start-asset-bundle-import-job`) to promote dashboards dev to prod, or use CloudFormation and Terraform where supported.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Unable to connect to data source` (Redshift/RDS) | Private network, security group, wrong endpoint | Use a VPC connection and open the DB port to the QuickSight security group |
| Athena dataset `Insufficient permissions` / `Access Denied` on S3 | QuickSight role not allowed to read the bucket or KMS key | **Manage QuickSight > Security & permissions**: add S3 bucket; allow `kms:Decrypt`; check Lake Formation grants for the QuickSight role |
| SPICE refresh failed `SQL_EXCEPTION` or timeout | Query too slow or too much data | Filter the dataset, optimize the query, use incremental refresh |
| `SPICE capacity exceeded` | Datasets exceed purchased capacity | Reduce columns or rows, purchase capacity, remove unused datasets |
| Dashboard shows old numbers | Refresh not run or failed | Check refresh history and schedule |
| Row-level security shows no data to a user | Username in the rules does not match the exact QuickSight username or ARN | Fix the permissions dataset, check case and format |
| Embedded dashboard blank or `Forbidden` | Domain not allow-listed or URL expired or reused | Add the domain, generate a fresh URL for each load |
| Users cannot sign in with SSO | Identity Center app assignment or role mapping | Assign users and groups to the QuickSight application |
| Visual slow with Direct Query | Source slow | Switch to SPICE or optimize the source |

---

## 🔴 Level 3 - Architect: designing with it

### Where QuickSight fits

```mermaid
flowchart LR
  SRC[Operational DBs<br/>SaaS apps logs] --> ING[Ingestion<br/>zero-ETL Glue Firehose]
  ING --> LAKE[(S3 lake<br/>Iceberg Parquet)]
  ING --> WH[(Redshift)]
  LAKE --> ATH[Athena]
  GOV[Lake Formation<br/>governance] --- LAKE
  GOV --- ATH
  ATH --> QS[Quick Sight<br/>datasets and SPICE]
  WH --> QS
  QS --> DASH[Dashboards<br/>internal users]
  QS --> EMB[Embedded analytics<br/>in customer app]
```

QuickSight is the **presentation layer**. The **semantic layer** (joins, metric definitions) should live in warehouse views or curated tables where possible, so that different tools show the same numbers.

### Design decisions

| Decision | Option | Pros | Cons | Choose when |
|---|---|---|---|---|
| Data access | **SPICE** | Fast, protects the source, scalable viewers | Staleness, capacity cost, refresh limits | Default for dashboards |
| | **Direct Query** | Real time, no copy | Slower, hits source, per-interaction cost | Real-time needs, data too large for SPICE, strict data residency in the source |
| Semantic layer | Logic in QuickSight calculated fields | Fast to build | Logic locked in the tool, inconsistent | Small teams |
| | Logic in warehouse/Athena views (dbt, SQL) | Reusable, tested, consistent | More engineering | Multi-tool, governed metrics |
| Identity | **IAM Identity Center** | Central SSO, group sync, per-user audit | Setup | People users (recommended) |
| | QuickSight-managed users | Quick for demos | Another password silo | Small pilots only |
| Reader pricing | **Per-user** | Predictable for known staff | Costly for large audiences | Internal teams |
| | **Per-session** or **capacity** | Pay for use | Less predictable | Many occasional viewers, embedding |
| Embedding | **Registered users** | Per-user RLS and personalization | Users must be registered | Known customers |
| | **Anonymous (session capacity)** | Public or unregistered viewers | Pre-bought capacity, tag-based RLS | Public dashboards, huge audiences |
| BI tool | **QuickSight** | Serverless, AWS-native, embed, cost-effective at scale | Less flexible modeling than some rivals | AWS-centered stack |
| | Tableau / Power BI / Looker | Rich ecosystems | Licensing and hosting | Existing standards in the company |

### Multi-account and multi-environment

- **Dev, test, prod**: separate QuickSight accounts (or separate namespaces/folders) and promote via **Asset Bundle APIs** or Infrastructure as Code. Do not let people edit production dashboards by hand.
- **Central BI account** reading from data accounts: use cross-account roles and Lake Formation resource links. The QuickSight service role in the BI account needs the grants.
- **Multi-tenant SaaS:** use **namespaces** to isolate customers' users and assets, or one dashboard with **RLS by tenant** (cheaper, but test isolation thoroughly).

### Security and compliance

| Layer | Controls |
|---|---|
| **Identity** | IAM Identity Center or federation, MFA at the IdP, groups for permissions |
| **Authorization** | Dashboard and dataset sharing by group, folders, **RLS and CLS**, restricted data source permissions to authors only |
| **Data access** | QuickSight service role with least privilege to S3, Athena, Glue, KMS; **Lake Formation** to limit tables and columns |
| **Network** | **VPC connections** to private sources; **private access** (VPC endpoints) so the QuickSight console is reachable only through your VPC; IP allow-lists; embedding domain allow-lists |
| **Encryption** | SPICE encrypted at rest (AWS-managed or customer-managed KMS key, where offered); TLS in transit |
| **Audit** | CloudTrail and admin usage reports |
| **Data export** | Restrict who may download CSV/PDF where available |

A frequent mistake is granting QuickSight access to **all** S3 buckets. Limit to specific buckets.

### SPICE capacity planning

- Estimate `rows x columns` compressed. A rough guide is that SPICE stores data compressed, so size in SPICE is often smaller than the CSV, but check actual numbers after the first import.
- **Filter at the dataset** (only last 24 months), drop unused columns, and **aggregate** upstream (daily instead of event-level) if the dashboard only needs summaries.
- Monitor SPICE usage in the admin console. Per-GB overage charges apply.
- **Refresh limits:** the number of full refreshes per dataset per day is limited (check current quotas). For near-real-time use Direct Query on a fast store (Redshift or OpenSearch) or incremental refresh.

### Performance tips

1. Prefer SPICE for dashboards with more than a handful of viewers.
2. Keep datasets **narrow** (only needed columns).
3. Pre-aggregate heavy calculations in the warehouse.
4. Limit visuals per sheet (around 10-15) and use **sheet-level filters**.
5. Avoid high-cardinality fields in color or group wells.
6. For Direct Query, use partitioned Parquet in Athena, or a right-sized Redshift with materialized views.
7. Use **dataset parameters** and **controls** to reduce data scanned.

### HA, DR and SLA

- QuickSight is a managed regional service. SPICE data is stored redundantly within the Region.
- **DR:** QuickSight does not replicate assets across Regions automatically. Keep **asset bundles** (dashboards, datasets, data sources) exported to S3 on a schedule and replicated cross-Region, and keep IaC. Rebuild in a second Region and re-ingest SPICE from sources (the source data is your durable store).
- Consider the **home Region** for identity and SPICE capacity when selecting where to create the account.
- Check the SLA page for current commitments.

### Quotas and limits to know (verify current values)

| Item | Note |
|---|---|
| SPICE refreshes per dataset per day | Limited (a number such as 32 or 100 per day depending on edition/plan; check docs) |
| SPICE dataset size | Up to a large number of rows (tens to hundreds of millions of rows, or ~500 GB, depending on plan; check docs) |
| Visuals per sheet / sheets per analysis | Documented maximums (for example 50 visuals per sheet; 20 sheets) |
| Import timeout | Each SPICE refresh has a time limit (for example 10 hours) |
| Direct Query timeout | Query time limits (for example 2 minutes for some sources) |
| API rate limits | Per-account throttling on embedding and asset APIs |
| Users and groups | Account-level maximums |

### When NOT to use QuickSight

- You need highly custom, pixel-perfect, operational UIs: build an app with charts (or embed QuickSight in it).
- Heavy modeling or governed semantic layers across many tools with strict metric definitions: consider a dedicated semantic layer (dbt Semantic Layer, Looker), and use QuickSight on top.
- The company already standardized on Power BI or Tableau with deep investments.
- Real-time operational monitoring at sub-second refresh: use CloudWatch dashboards, Grafana or OpenSearch Dashboards.
- Tiny audience where a spreadsheet will do.

### Cross-cloud equivalents

| Need | AWS | Google Cloud | Azure |
|---|---|---|---|
| Managed BI | Quick Sight | Looker, Looker Studio | Power BI |
| In-memory cache | SPICE | BI Engine | Power BI Import mode / VertiPaq |
| Embedded analytics | QuickSight embedding | Looker embedding | Power BI Embedded |
| Natural-language BI | Quick Suite AI features (formerly Q) | Gemini in Looker | Copilot in Power BI |

### Anti-patterns

- Direct Query on a large production OLTP database for a popular dashboard.
- Importing every column "just in case".
- Business logic buried in dozens of calculated fields per analysis.
- Individuals editing production dashboards by hand with no promotion process.
- Granting QuickSight access to every bucket and every Glue table.
- One shared login per team.
- Ignoring refresh failures until the CEO notices stale numbers.
- Using per-user reader pricing for a public embedded audience.

---

## 🌍 Real-world example

**Company:** a logistics SaaS with 200 internal staff and 3,000 customer companies. Two needs: internal dashboards on shipments, and a customer-facing "My shipments" page.

**Design:**

1. Shipment events land in **S3 as Iceberg** (via Firehose) and are summarized hourly in **Athena** views (shipments by customer, by lane, on-time rate).
2. **Lake Formation** governs the tables. QuickSight's role gets only the summary views.
3. **Internal:** 40 authors and analysts use author seats; 160 readers on per-user reader pricing. Authentication through **IAM Identity Center**. Datasets in **SPICE**, refreshed hourly via `create-ingestion` triggered by EventBridge after the Athena summary job finishes.
4. **Customer-facing:** one dashboard embedded in the app using **registered-user embedding**, with a **row-level security** dataset on `customer_id` so each customer sees only their rows. Capacity pricing covers about 30,000 sessions per month.
5. **Promotion:** dashboards are exported with **Asset Bundle APIs** from a dev account and imported to prod by the CI pipeline.

**Numbers (illustrative):** 40 authors and 160 readers at per-user list prices is a few thousand dollars a month. SPICE holds about 120 GB of aggregates (after a 2-year filter and daily rollups) rather than 6 TB raw events. Dashboard load drops from 20-40 seconds (Direct Query over Athena) to 1-3 seconds (SPICE), and Athena scan cost falls by about 95 percent because only the hourly refresh queries it.

```mermaid
flowchart LR
  E[Events to S3 Iceberg] --> A[Athena summary views]
  A -->|hourly ingestion| SP[(SPICE)]
  SP --> INT[Internal dashboards<br/>Identity Center users]
  SP --> EMB[Embedded customer page<br/>RLS by customer_id]
  CI[CI pipeline] -->|asset bundles| SP
```

Reasoning: do heavy work once upstream, serve many viewers from SPICE, and enforce tenancy with RLS.

---

## 🧹 Clean up

QuickSight bills per user per month even when nobody logs in, so remove the subscription after the lab.

1. **Delete the lab assets:** Console > Dashboards, Analyses and Datasets > delete `sales-demo` and the demo dataset.
2. **Remove extra users** (Manage QuickSight > Manage users).
3. **Delete the account subscription:** Manage QuickSight > Account settings > **Delete account** (you may need to turn off account termination protection first). Deleting removes all users, assets and SPICE data in that account.
4. CLI inspection (read-only first):

```bash
aws quicksight list-users --aws-account-id 123456789012 --namespace default --region us-east-1
aws quicksight list-dashboards --aws-account-id 123456789012 --region us-east-1
```

5. Delete the S3 demo bucket and any IAM roles created for the lab. Check **Billing** next month to confirm no QuickSight charges remain.

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Direct Query everywhere | Slow dashboards, big source and Athena costs | SPICE by default |
| Importing raw event data | SPICE overage, slow refresh | Aggregate and filter upstream |
| Not scheduling refreshes or monitoring failures | Stale dashboards | Schedule, alarm on `IngestionErrorCount` |
| QuickSight access to all of S3 | Over-broad permission | Specific buckets, Lake Formation |
| Missing VPC connection for private DBs | Connection timeouts | Create VPC connection |
| Per-user reader pricing for huge audiences | Surprise cost | Session or capacity pricing |
| Manual edits in production | No version control | Asset bundles and IaC |
| RLS with mismatched usernames | Users see nothing or everything | Test with real accounts, use groups |
| Forgetting to delete the subscription | Ongoing monthly charges | Clean up after labs |
| Assuming product names never change | Docs and UI differ | Check current naming; API remains `quicksight` |

---

## ✅ Check yourself

**Beginner**

1. What is the difference between an analysis and a dashboard?
2. What is SPICE?
3. Name two data sources QuickSight can use.

**Architect**

4. A dashboard for 2,000 viewers on Direct Query is slow and Athena costs are high. What do you change?
5. How do you let each customer see only their own data in an embedded dashboard?

<details>
<summary>Answers</summary>

1. An analysis is the authoring workspace for authors. A dashboard is the published, read-only version shared with readers.
2. QuickSight's in-memory engine that caches imported datasets for fast, scalable dashboards.
3. Athena, Redshift, RDS or Aurora, S3 files, OpenSearch, Snowflake, Salesforce, and uploaded files, among others.
4. Switch to SPICE with scheduled or API-triggered refresh, pre-aggregate and filter upstream, and review reader pricing (sessions or capacity) for the audience.
5. Use row-level security with a permissions dataset keyed on customer (or tag-based RLS via session tags for anonymous embedding), and generate a short-lived embed URL per session from the backend. Test isolation with several tenants.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. SPICE vs Direct Query: how do you choose?</summary>

SPICE for speed, concurrency and protecting the source; accept staleness bounded by refresh. Direct Query when you need real-time data or the data cannot or should not be imported, and the source can handle the load.
</details>

<details>
<summary>2. How do you secure a QuickSight deployment?</summary>

SSO through IAM Identity Center, group-based sharing, least-privilege access to data sources and buckets, Lake Formation for column and row control, RLS and CLS, VPC connections and private access, domain allow-lists for embedding, and CloudTrail auditing.
</details>

<details>
<summary>3. How do you promote dashboards from dev to prod?</summary>

Use the Asset Bundle export and import APIs (or CloudFormation/Terraform) in a CI pipeline, with parameter overrides for data sources, rather than manual edits.
</details>

<details>
<summary>4. How do you embed analytics for external customers?</summary>

Allow-list the domain, have the backend generate an embed URL (registered user or anonymous), enforce row-level security per tenant, and choose capacity or session-based pricing.
</details>

<details>
<summary>5. How would you reduce QuickSight and Athena cost?</summary>

Use SPICE, filter and aggregate datasets, remove unused columns, use incremental refresh, choose the right reader pricing, and clean up unused datasets and users.
</details>

---

## 📚 Official docs

- [What is Amazon Quick Suite / Quick Sight?](https://docs.aws.amazon.com/quicksuite/latest/userguide/what-is.html)
- [Amazon Quick Suite announcement: QuickSight evolves](https://aws.amazon.com/blogs/business-intelligence/reimagine-business-intelligence-amazon-quicksight-evolves-to-amazon-quick-suite)
- [Importing data into SPICE](https://docs.aws.amazon.com/quicksuite/latest/userguide/spice.html)
- [Amazon QuickSight pricing](https://aws.amazon.com/quicksight/pricing/)
- [Embedding analytics](https://docs.aws.amazon.com/quicksuite/latest/userguide/embedded-analytics.html)

---

## 🔗 Related topics

- Previous: [Lake Formation](../112-lake-formation/README.md)
- Next: [OpenSearch](../114-opensearch/README.md)
- Related: [Athena and Glue](../108-athena-and-glue/README.md)
- Related: [Redshift](../109-redshift/README.md)
- Related: [Data platform architectures](../115-data-platform-architectures/README.md)
- Related: [Identity Center and SSO](../../02-iam-and-identity/017-identity-center-sso/README.md)
