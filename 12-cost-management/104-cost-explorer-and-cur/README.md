# 104. Cost Explorer and CUR

> Cost Explorer is the AWS tool that charts and filters your spend. The Cost and Usage Report (CUR, now delivered through Data Exports) is the full line-by-line bill you query yourself.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** Cost Explorer console is free (API calls cost about $0.01 each). Data Exports are free to create; you pay for S3 storage and any Athena queries (pennies for a small account)

---

## 🧠 In plain English (real-world analogy)

Think of your **credit-card statement**.

- **Cost Explorer** is the banking app's **spending dashboard**: pie charts, "you spent most on restaurants this month", a forecast for next month. Quick, visual, good for questions like "why did my bill jump?".
- **CUR / Data Exports** is the **raw transaction file** (a giant spreadsheet with every swipe, time, merchant, and tags). You can open it in any tool and answer questions the dashboard cannot, like "what did each team spend per hour on each instance?".

| Credit card | AWS |
|---|---|
| Spending dashboard | **Cost Explorer** |
| Raw transaction download | **Cost and Usage Report (CUR)** via **Data Exports** |
| Category labels you add ("birthday gift") | **Cost allocation tags** |
| Unusual-charge alert | **Cost Anomaly Detection** |
| Family card used by many people | **Consolidated billing** in an Organization |

> 💡 **Where the analogy breaks:** card transactions are final once posted. AWS costs can be **restated** (refunds, credits, Savings Plan adjustments, support charges added later), so the numbers for a month can change until it is finalised, and "unblended" vs "amortized" views show the same money in different ways.

---

## 🤔 Why does this exist?

- **Cloud bills are usage-based and surprising.** A forgotten NAT gateway or a data transfer spike shows up only as a bigger bill.
- **Many teams share one bill.** Finance needs to know which team or product spent what (**showback** or **chargeback**).
- **You cannot optimise what you cannot see.** Before buying Savings Plans or right-sizing, you need the breakdown by service, account, tag and usage type.
- **Forecasting and budgets** need history.
- **Detailed data** for FinOps tools, dashboards and audits cannot come from a chart UI.

---

## ⚡ In one minute

- **Cost Explorer (CE):** a console tool to **view, filter and group** spend (by service, account, Region, tag, usage type...), with **forecasts** and Savings Plans/Reserved Instance reports. The console is free.
- Default history: about **14 months** of daily data. **Opt-in** (management account) to extend to **38 months at monthly granularity** and optionally **hourly and resource-level** granularity (the granular options cost a bit; check the docs).
- **Cost allocation tags** must be **activated** in the Billing console before they show up (and only apply going forward).
- **CUR** = the most detailed AWS billing dataset, delivered to **S3** as Parquet or CSV. **CUR 2.0** and **Data Exports** (the new way) let you choose columns and use SQL to define the export. Legacy CUR still exists but new work should use **Data Exports**.
- **Cost Anomaly Detection** (free) uses machine learning to alert when spend is unusual.
- Data lags: charges appear within hours to a day; finalisation takes longer.
- **FOCUS** is an open standard schema for cloud billing data that AWS Data Exports can produce.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Cost Explorer** | Console and API for analysing cost and usage |
| **Group by / Filter** | Split the chart by a dimension (service, account...) / limit to some values |
| **Granularity** | Monthly, daily or hourly detail |
| **Unblended cost** | The actual rate charged for usage when it happened |
| **Blended cost** | An average rate across accounts in an organization (mostly legacy) |
| **Amortized cost** | Upfront payments (RIs, Savings Plans) spread across the term, so cost looks smooth |
| **Net amortized cost** | Amortized, after discounts like EDP or credits are applied |
| **Usage type** | The meter name, for example `BoxUsage:t3.micro`, `NatGateway-Bytes` |
| **Cost allocation tag** | A tag you activate so it appears in billing data (user-defined or `aws:` created) |
| **Cost category** | A rule-based grouping you define (for example "Team A = these accounts + these tags") |
| **CUR** (Cost and Usage Report) | The detailed billing data file |
| **Data Exports** | The service for creating CUR 2.0, FOCUS 1.0, cost optimisation recommendations and other exports |
| **Management (payer) account** | The Organization account that receives the bill |
| **Linked account** | A member account whose usage is billed through the payer |
| **Showback / chargeback** | Showing teams their cost / actually billing them internally |
| **FinOps** | The practice of managing cloud cost together across engineering and finance |
| **Anomaly monitor / subscription** | What Cost Anomaly Detection watches / who gets alerted |

---

## 🟢 Level 1 - Beginner: the basics

### Where the numbers come from (theory)

Every AWS service sends **usage records** to the billing system (for example "instance i-0abc ran 1 hour", "10 GB stored"). Billing multiplies by prices, applies discounts and credits, and produces the line items. Those line items feed two things:

```mermaid
flowchart LR
    SVC["AWS services<br/>(EC2, S3, NAT...)"] --> BILL["Billing system<br/>usage x price, discounts"]
    BILL --> CE["Cost Explorer<br/>charts + forecast + API"]
    BILL --> DE["Data Exports<br/>CUR 2.0 / FOCUS"]
    DE --> S3["S3 bucket<br/>(Parquet)"]
    S3 --> ATH["Athena / QuickSight / FinOps tools"]
    BILL --> AD["Anomaly Detection"]
    AD --> SNS["Email / SNS alerts"]
```

### Your first look at Cost Explorer

You need permission: in a new account the root user has it; IAM users need billing access explicitly (see Level 3) and the account setting to allow IAM access to billing info.

**Console steps**
1. Open **Billing and Cost Management**, then **Cost Explorer** (the first time, choose to **turn it on**; data appears within about 24 hours).
2. Choose a **date range** (for example last 3 months), **granularity** Daily.
3. **Group by: Service.** You will see a bar chart with your top services.
4. Change **Group by** to **Usage type** to find what exactly costs money (for example `USE1-NatGateway-Hours`).
5. Open **Forecast** to see the predicted end-of-month cost.

**CLI**
```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-11-01,End=2026-12-01 \
  --granularity MONTHLY \
  --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE \
  --region us-east-1
```
(The Cost Explorer API endpoint lives in us-east-1.) **Each API request costs about $0.01**, so do not call it in a loop from a dashboard.

✅ **You should see:** JSON with `ResultsByTime` and groups such as `Amazon Elastic Compute Cloud - Compute` with an `Amount` like `"12.3456789"` and `Unit` `USD`. Dates are start-inclusive and end-exclusive.

**What just happened?** You asked billing for the November totals grouped by service. The time end date `2026-12-01` is **exclusive**, so it covers all of November.

### Reading the chart: the four questions

1. **What changed?** Compare this month to the last, grouped by service.
2. **Who spent it?** Group by **Linked account** or by an activated **tag** (like `team`).
3. **Where?** Group by **Region**.
4. **Why?** Group by **Usage type** and filter on one service.

### Activate a cost allocation tag

Tags like `team=payments` do not appear in cost data until you **activate** them:
1. Tag your resources ([Tags, ARNs and Naming](../../01-aws-fundamentals/011-tags-arns-and-naming/README.md)).
2. Billing console, **Cost allocation tags**, select your tag keys, **Activate**.
3. Wait up to about 24 hours. **Tags only apply from activation onward** (they are not back-filled; recent releases offer a backfill option for a limited history, so check the docs).

```bash
aws ce update-cost-allocation-tags-status \
  --cost-allocation-tags-status TagKey=team,Status=Active --region us-east-1
```

---

## 🟡 Level 2 - Practitioner: using it for real

### Cost Explorer features worth knowing

| Feature | What it does |
|---|---|
| **Saved reports** | Keep a filtered view (for example "Prod by service") for reuse |
| **Forecast** | Predicts future cost from history (the newer model forecasts up to about 18 months and offers AI-driven explanations of changes) |
| **Cost and usage comparison** | Explains why cost changed between two periods |
| **Resource-level data** | See cost per resource id (opt-in; limited recent window) |
| **Hourly granularity** | Opt-in; good for spotting spikes; extra charge applies |
| **Savings Plans and RI reports** | Coverage and utilization; recommendations ([Savings Plans and Reserved Instances](../106-savings-plans-and-reserved-instances/README.md)) |
| **Cost categories** | Group costs by business rules (team, product, environment) in one definition |
| **Rightsizing recommendations** | EC2 downsizing hints ([Cost Optimization and Compute Optimizer](../107-cost-optimization-and-compute-optimizer/README.md)) |

### Which cost metric should I use?

| Metric | Use when |
|---|---|
| **Unblended** | Reconciling with the invoice for a payer account |
| **Amortized** | Showing team cost fairly when you buy Savings Plans or RIs |
| **Net unblended / Net amortized** | When you have private discounts or credits and want real net cost |
| **Usage quantity / normalized units** | Tracking consumption instead of dollars |

A very common confusion: a team sees a huge spike on the day a **1-year all-upfront Savings Plan** is purchased (unblended), but amortized view shows it spread evenly.

### Cost Anomaly Detection

Free service inside Billing. How it works:
1. You create **monitors**: AWS services, linked accounts, cost categories or cost allocation tags.
2. ML learns normal spend patterns for each monitored segment.
3. When spend deviates beyond a threshold, it creates an **anomaly** with an estimated **root cause** (service, Region, usage type, account).
4. **Subscriptions** send alerts by email, or SNS to Slack or ticketing, daily, weekly or immediately, filtered by an absolute dollar or percentage impact.

```bash
aws ce create-anomaly-monitor --anomaly-monitor 'MonitorName=all-services,MonitorType=DIMENSIONAL,MonitorDimension=SERVICE' --region us-east-1

aws ce create-anomaly-subscription --anomaly-subscription \
  'SubscriptionName=daily-alerts,Threshold=50,Frequency=DAILY,MonitorArnList=arn:aws:ce::123456789012:anomalymonitor/11111111-2222-3333-4444-555555555555,Subscribers=[{Type=EMAIL,Address=finops@example.com}]' \
  --region us-east-1
```
(`Threshold` is a legacy field in absolute dollars; newer APIs use `ThresholdExpression`. Check `aws ce create-anomaly-subscription help` for the current form.) Use "Individual alerts" through SNS for near real-time paging, and "daily summary" emails for the rest.

### Data Exports and CUR 2.0

**Legacy CUR** gave a fixed wide schema. **CUR 2.0** (created through **Data Exports**) lets you:
- Pick columns, nested data and **SQL-style queries** to define the export.
- Choose Parquet or CSV (Parquet is far smaller and faster with Athena).
- Include **resource ids**, **tags**, **split cost allocation data** (EKS pod and ECS task cost), and **Savings Plan** attributes.
- Deliver **hourly, daily or monthly** time granularity.
- Output in **FOCUS** format (the open FinOps schema), useful for multi-cloud comparison.

Create from the console: **Billing and Cost Management**, **Data Exports**, **Create export**, choose export type **Standard data export** (CUR 2.0), the table `COST_AND_USAGE_REPORT`, pick columns or all, time granularity, S3 bucket and prefix, format Parquet. AWS delivers files into the bucket and **updates them multiple times a day** until the month is final.

CLI sketch (check `aws bcm-data-exports help` for exact shape):
```bash
aws bcm-data-exports create-export --export file://export.json --region us-east-1
aws bcm-data-exports list-exports --region us-east-1
```
Where `export.json` contains the data query (for example `SELECT line_item_usage_account_id, line_item_product_code, line_item_unblended_cost, resource_tags FROM COST_AND_USAGE_REPORT`), table configuration (`TIME_GRANULARITY`, `INCLUDE_RESOURCES`, `INCLUDE_SPLIT_COST_ALLOCATION_DATA`), and the S3 destination with `OutputType` and `Format` of `PARQUET`. The bucket needs a policy that allows `billingreports.amazonaws.com` and `bcm-data-exports.amazonaws.com` to write.

### Query it with Athena

With Parquet exports in S3, define an Athena table (the console can generate a CloudFormation integration for legacy CUR; for Data Exports you can create the table with a DDL or crawl with Glue; see [Athena and Glue](../../13-data-and-analytics/108-athena-and-glue/README.md)). Example query (legacy CUR column names shown; CUR 2.0 uses the same style names):

```sql
SELECT line_item_product_code AS service,
       SUM(line_item_unblended_cost) AS cost
FROM cur_table
WHERE year = '2026' AND month = '11'
GROUP BY 1 ORDER BY cost DESC LIMIT 10;
```

Tag-based chargeback:
```sql
SELECT resource_tags_user_team AS team,
       SUM(line_item_unblended_cost) AS cost
FROM cur_table
WHERE year='2026' AND month='11'
GROUP BY 1 ORDER BY cost DESC;
```
Always **filter on partition columns** (year, month) so Athena scans less data and costs less.

### Cost Explorer vs CUR vs others

| Need | Use |
|---|---|
| Quick "why did the bill jump?" | **Cost Explorer** |
| Per-resource, per-hour, per-tag analysis, custom dashboards | **CUR 2.0 + Athena + QuickSight** |
| Alerts on unusual spend | **Anomaly Detection** |
| Fixed monthly limit with alerts or actions | **Budgets** ([Budgets and Alerts](../105-budgets-and-alerts/README.md)) |
| Programmatic cost data in an app | **Cost Explorer API** (watch the per-request fee) |
| Multi-cloud cost comparison | **FOCUS exports** or a FinOps tool |

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "You are not authorized to view this page" | IAM user lacks billing permissions or account setting off | Root enables "IAM user and role access to Billing", then grant `ce:*` / `aws-portal` style permissions (Billing now uses fine-grained actions; check the current IAM actions for Billing) |
| Tag missing in Cost Explorer | Not activated, or resources not tagged before activation | Activate the key; tag resources; wait 24 hours |
| Cost Explorer shows nothing in a new account | Not yet enabled or no usage yet | Enable and wait |
| Numbers differ from the invoice | Different metric (amortized vs unblended), taxes, support, credits applied later | Compare using the same metric and include tax |
| Athena returns zero rows | Partition not loaded, or wrong table or time | Run partition repair or use partition projection |
| Export not appearing | Bucket policy missing, wrong prefix, or first delivery is delayed (up to 24 hours) | Check the policy and wait |
| Big API bill | A dashboard calling `get-cost-and-usage` every minute | Cache results; use exports |
| Shared costs (support, tax, data transfer) not attributed | They are not tied to tagged resources | Use cost categories with split charge rules |

---

## 🔴 Level 3 - Architect: designing with it

### FinOps data architecture

```mermaid
flowchart LR
    ORG["AWS Organization<br/>management account"] --> DE["Data Exports<br/>CUR 2.0 hourly Parquet"]
    DE --> S3["Central S3 bucket<br/>(KMS, lifecycle)"]
    S3 --> GL["Glue catalog / Athena"]
    GL --> QS["QuickSight dashboards<br/>by team, product"]
    GL --> REP["Chargeback reports"]
    ORG --> CE["Cost Explorer + categories"]
    ORG --> AD["Anomaly Detection"]
    AD --> SNS["SNS"] --> CHAT["Slack / tickets per team"]
```

### Design options

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Cost Explorer only** | Zero setup, free console | Limited retention and joins, no custom logic | Small accounts, ad hoc checks |
| **CUR/Data Exports + Athena + QuickSight** | Full detail, cheap storage, flexible SQL | You build and maintain the pipeline | Mid-size to large estates |
| **AWS-provided dashboards** (Cloud Intelligence Dashboards, Cost and Usage Dashboards Operations Solution) | Ready-made templates over CUR | Need setup and QuickSight | Fast path to rich dashboards |
| **Third-party FinOps platform** (Vantage, CloudHealth, Cloudability, nOps) | Multi-cloud, anomaly and optimisation features | Licence cost, data access | Multi-cloud or large FinOps teams |
| **Warehouse (Redshift/Snowflake/BigQuery) with FOCUS data** | Join cost with business metrics (cost per order) | More engineering | Unit economics and mature FinOps |

### Allocation strategy (the hard part)

| Layer | Approach |
|---|---|
| **Account structure** | One account per team or environment is the cleanest allocation ([Accounts and Organizations](../../01-aws-fundamentals/007-accounts-and-organizations/README.md)) |
| **Tags** | Mandatory keys such as `team`, `service`, `env`, `cost-center` enforced by **tag policies** (Organizations) and SCPs or Config rules; activate them as cost allocation tags |
| **Cost categories** | Map messy reality (accounts, tags, services) into business units; supports **split charge** rules to distribute shared costs proportionally |
| **Containers** | Enable **split cost allocation data** for ECS and EKS so shared cluster costs map to namespaces, pods and tasks |
| **Shared services** | Decide a rule (even split, proportional to usage, or central budget) and document it |
| **Untagged remainder** | Track "% untagged" as a KPI; aim below 5-10% |

### Security and IAM

- Billing data is sensitive (it reveals architecture and growth). Grant least privilege: finance gets Cost Explorer read (`ce:Get*`, `ce:Describe*`), engineers get their team view via cost categories or linked-account access.
- Only the **management account** (and delegated cost admin features in some cases) sees consolidated data; members can see their own account unless restricted. Control with the account setting and IAM.
- Export bucket: block public access, enable SSE-KMS ([KMS](../../11-security/096-kms/README.md)), restrict to the export service principals with `aws:SourceArn` and `aws:SourceAccount` conditions, lifecycle old data to cheaper classes ([S3 lifecycle](../../05-storage-and-databases/046-s3-lifecycle-and-versioning/README.md)).
- The legacy `aws-portal:*` IAM actions were replaced by fine-grained Billing and Cost Management actions; migrate policies and test access.
- Use SCPs to stop members from enabling things that undermine allocation (for example removing tags from critical resources).

### HA, DR and SLA

- Billing and Cost Explorer are global-ish, AWS-managed services; no HA design is required from you.
- **Data durability** is your job for exports: S3 is durable; enable **versioning** and **cross-Region replication** if you need audit retention (7+ years for finance).
- Exports are append-and-overwrite: AWS overwrites the current month's files as data updates. Keep snapshots (Athena views or copies) at month end for audit.
- Cost Explorer retention is limited (14 months by default, up to 38 monthly with opt-in), so long-term analysis needs your own export history.

### Limits and quotas to know

| Item | Note |
|---|---|
| Cost Explorer API | About $0.01 per paginated request; rate limits apply |
| Default history | 14 months daily; opt-in up to 38 months monthly (management account) |
| Resource-level / hourly data | Opt-in, limited recent window (for example 14 days), extra cost |
| Tags | Up to 50 user tags per resource; activate up to a limit of cost allocation tag keys (check Billing quotas) |
| Cost categories | Limited rules per category and categories per account |
| Anomaly monitors | Limited per account (for example up to 500 monitors, check docs) |
| Data Exports | Limited number per account; refresh up to several times a day |
| Data latency | Typically within 24 hours; finalised after month end |

### Cost levers (for the cost tools themselves, and what they reveal)

- The console is free; avoid the **API** for dashboards (use exports instead).
- Parquet plus partitioning keeps Athena queries cheap (cost per TB scanned).
- Choose **daily** granularity unless you truly need hourly (hourly files are much bigger).
- Use the data to find the big levers: Savings Plans, right-sizing, NAT and data transfer, idle resources, storage tiering (see [Cost Optimization and Compute Optimizer](../107-cost-optimization-and-compute-optimizer/README.md)).
- Track **unit economics** (cost per customer, per 1,000 requests); total cost alone hides whether growth is healthy.

### When NOT to use / limits of these tools

- Cost Explorer is **not real-time** and is not a **hard spending cap**; for caps use Budgets with actions and guardrails.
- It does not allocate cost within a **shared** resource unless you configure split allocation.
- CUR is heavy for tiny accounts: Cost Explorer is enough.
- Do not use CUR as a live monitoring signal; latency is hours.

### Alternatives and equivalents

| Cloud | Equivalent |
|---|---|
| **Google Cloud** | Cloud Billing reports, Billing export to BigQuery, Budgets and alerts |
| **Azure** | Cost Management + Billing (cost analysis), cost exports to storage, Azure Advisor |
| **Neutral** | FinOps platforms (Vantage, CloudHealth, Cloudability), OpenCost/Kubecost for Kubernetes, the FOCUS schema |

### Anti-patterns

- Tagging after the fact and **never activating** the tag keys.
- No mandatory tag standard, so 40% of cost is untagged.
- Using **unblended** cost for team chargeback when Savings Plans exist.
- Polling the Cost Explorer API in a loop.
- Exporting CSV instead of **Parquet** and scanning it unpartitioned.
- Everyone has admin on billing.
- Looking at costs only when the invoice arrives.

---

## 🌍 Real-world example

**Story:** a SaaS company's monthly bill rose from $42,000 to $61,000 in two months. Finance asked engineering "why?".

**Investigation with Cost Explorer:**
1. Group by **Service**: EC2 stable, **Data Transfer** and **NAT Gateway** up by about $9,000.
2. Group by **Usage type**, filter on EC2-Other: `NatGateway-Bytes` doubled.
3. Group by **Linked account**: one analytics account caused 80% of it.
4. CUR query by `line_item_resource_id` found one NAT gateway: a new batch job pulled 6 TB per day from S3 **through NAT** because there was no S3 gateway endpoint.

**Fix:** add a free **S3 gateway endpoint** ([PrivateLink and VPC endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)) so S3 traffic skipped NAT. NAT processing at roughly $0.045 per GB meant 6 TB per day of about 180 TB per month, so around $8,000 per month saved (figures illustrative; check current pricing). Then they added an **anomaly monitor** per account with SNS to the team's chat, a **mandatory `team` tag** enforced by tag policy, and a monthly Athena-based showback report.

```mermaid
flowchart LR
    CE["Cost Explorer: NAT usage type up"] --> ACC["Linked account: analytics"]
    ACC --> CUR["CUR query: one NAT gateway"]
    CUR --> FIX["S3 gateway endpoint (free)"]
    FIX --> AD["Anomaly monitor + tag policy"]
```

Reasoning: start broad in Cost Explorer, then go to row-level data when you need a resource id, then add guardrails so it does not recur.

---

## 🧹 Clean up

Cost Explorer needs no clean-up. If you created test items:
```bash
aws ce list-cost-allocation-tags --region us-east-1
aws ce update-cost-allocation-tags-status --cost-allocation-tags-status TagKey=team,Status=Inactive --region us-east-1
aws ce delete-anomaly-subscription --subscription-arn <subscription-arn> --region us-east-1
aws ce delete-anomaly-monitor --monitor-arn <monitor-arn> --region us-east-1
aws bcm-data-exports delete-export --export-arn <export-arn> --region us-east-1
aws s3 rm s3://my-billing-exports-123 --recursive   # empties the export bucket
aws s3 rb s3://my-billing-exports-123
```
Delete the Athena table and QuickSight subscription too if you made them (QuickSight has its own monthly fee).

---

## ⚠️ Common mistakes

1. Not **activating** cost allocation tags.
2. Comparing **unblended** vs **amortized** numbers and thinking they disagree.
3. Polling the **Cost Explorer API** and paying per call.
4. Scanning a **non-partitioned CSV** CUR in Athena.
5. Forgetting to **keep history**; Cost Explorer only keeps 14 or 38 months.
6. No **owner** for anomaly alerts.
7. Expecting **real-time** numbers.
8. Ignoring **data transfer and NAT** lines (the classic surprises).
9. Giving broad billing access to everyone.

---

## ✅ Check yourself

**Beginner**

1. What is Cost Explorer for?
2. Why do my `team` tags not show in Cost Explorer?
3. What is CUR?

<details><summary>Answers</summary>

1. Viewing, filtering, grouping and forecasting your AWS spend.
2. The tag key was not activated as a cost allocation tag (and tags apply going forward only, so wait a day).
3. The Cost and Usage Report: the most detailed billing data, delivered to S3 (now through Data Exports as CUR 2.0).
</details>

**Architect**

4. Design cost allocation for a 40-team organization using shared EKS clusters.
5. When do you choose amortized cost over unblended?

<details><summary>Answers</summary>

4. Account per team where possible, mandatory tags enforced by tag policies, cost categories for business units with split charge rules for shared services, split cost allocation data for EKS pods, CUR 2.0 hourly Parquet to S3 with Athena and QuickSight dashboards, anomaly monitors per team, and a regular showback review.
5. When purchases like Savings Plans or Reserved Instances would otherwise create lumpy upfront charges; amortized spreads them so team comparisons and trends are fair.
</details>

---

## 🎤 Interview questions

<details><summary>1. How do you find why the bill increased 30% last month?</summary>

Compare periods in Cost Explorer grouped by service, then usage type, then account and tag; drill into CUR for resource ids; check recent deployments and data transfer or NAT lines.
</details>

<details><summary>2. What is the difference between CUR and Cost Explorer?</summary>

Cost Explorer is an interactive, aggregated view with limited history. CUR is the full line-item dataset in S3 for custom analysis and long-term retention.
</details>

<details><summary>3. How do you make tags useful for chargeback?</summary>

Define mandatory keys, enforce with tag policies and automation, activate them as cost allocation tags, track the untagged percentage, and use cost categories for the remainder.
</details>

<details><summary>4. How can you get alerted to unexpected spend?</summary>

Cost Anomaly Detection monitors with subscriptions (SNS or email) and Budgets with thresholds on actual and forecasted spend.
</details>

<details><summary>5. Why can the Cost Explorer API be expensive?</summary>

Each paginated request costs about $0.01, so frequent polling or large queries add up; use exports for programmatic analysis.
</details>

---

## 📚 Official docs

- [What is AWS Cost Management](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html)
- [Analyzing your costs with Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [Multi-year and granular data configuration](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-configuring-data.html)
- [What is AWS Data Exports](https://docs.aws.amazon.com/cur/latest/userguide/what-is-data-exports.html)
- [Detecting unusual spend with Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html)
- [AWS CLI `ce`](https://docs.aws.amazon.com/cli/latest/reference/ce/index.html)

---

## 🔗 Related topics

- Previous: [103. Cognito](../../11-security/103-cognito/README.md)
- Next: [105. Budgets and Alerts](../105-budgets-and-alerts/README.md)
- Related: [Billing and Cost Basics](../../01-aws-fundamentals/008-billing-and-cost-basics/README.md), [Tags, ARNs and Naming](../../01-aws-fundamentals/011-tags-arns-and-naming/README.md), [Savings Plans and Reserved Instances](../106-savings-plans-and-reserved-instances/README.md), [Athena and Glue](../../13-data-and-analytics/108-athena-and-glue/README.md)
