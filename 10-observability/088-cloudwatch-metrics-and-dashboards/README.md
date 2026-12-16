# 088. CloudWatch Metrics and Dashboards

> CloudWatch Metrics are the numbers AWS (and your apps) record over time, like CPU percent or request count. Dashboards put those numbers on one screen so you can see health at a glance.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (AWS service metrics are free; the free tier includes 3 dashboards and 10 custom metrics; delete custom items afterward)

---

## 🧠 In plain English (real-world analogy)

Think of **a car dashboard**.

Your car has sensors: speed, engine temperature, fuel level. Each sensor reports a number again and again. The dashboard shows these numbers so you notice trouble before the engine fails. Nobody reads a log book of every spark plug firing; they glance at the gauges.

| Car | CloudWatch |
|---|---|
| A sensor (speed, temperature) | A **metric** (`CPUUtilization`) |
| The car model's sensor group | A **namespace** (`AWS/EC2`) |
| Which car the sensor belongs to | A **dimension** (`InstanceId=i-0abc...`) |
| One reading at one moment | A **data point** |
| "Average speed over the last 5 minutes" | A **statistic** over a **period** |
| The dashboard panel | A **dashboard** with **widgets** |
| The warning light | An **alarm** (see [../090-cloudwatch-alarms/README.md](../090-cloudwatch-alarms/README.md)) |

> 💡 **Where the analogy breaks:** a car has one speedometer. In the cloud, the same metric name exists for thousands of servers, and you must say which one (the dimensions). Also, CloudWatch keeps history, so you can look back months.

---

## 🤔 Why does this exist?

- **You cannot watch servers by staring at them.** Numbers over time show trends and sudden changes.
- **Every AWS service already produces numbers** (EC2 CPU, S3 request counts, Lambda errors). A shared place to see them saves each team from building one.
- **Alerts and auto scaling need numbers.** Alarms and Auto Scaling policies read metrics.
- **Capacity and cost planning.** Trends show when to resize.
- **One screen in an incident.** A good dashboard answers "is it us, and where?" in seconds.

---

## ⚡ In one minute

- A **metric** = a named series of time-stamped numbers, identified by **namespace + name + dimensions**.
- AWS services publish metrics **automatically and free** (for example `AWS/EC2`, `AWS/Lambda`, `AWS/ApplicationELB`). You can publish **custom metrics** for your own apps (paid per metric per month).
- **Resolution:** standard = 1 minute; high-resolution = 1 second (custom metrics only). EC2 default (basic) monitoring is every 5 minutes; **detailed monitoring** is every 1 minute (extra cost).
- **Retention:** 1-second data for 3 hours, 1-minute for 15 days, 5-minute for 63 days, 1-hour for 455 days (15 months). Data is rolled up as it ages.
- **Statistics:** Average, Sum, Minimum, Maximum, SampleCount, and **percentiles** like p95 and p99 for supported metrics.
- **Metric math** lets you compute new series from others (for example error rate = errors / requests).
- **Dashboards** are JSON-defined pages of widgets. Free tier: 3 dashboards with up to 50 metrics each.
- Metrics live in **one Region**; cross-region and cross-account views are possible.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Metric** | A series of numbers over time with a name |
| **Namespace** | A container grouping metrics (`AWS/EC2`, or your own such as `MyApp/Orders`) |
| **Dimension** | A name/value pair that identifies a metric variation (`InstanceId=i-0abc`); up to 30 per metric |
| **Data point** | One value with a timestamp and optional unit |
| **Unit** | Count, Seconds, Bytes, Percent, and so on |
| **Period** | The time bucket for a statistic (60 seconds, 300 seconds) |
| **Statistic** | How to summarize a bucket: Average, Sum, Max, p99 |
| **Resolution** | How often data is stored: standard (60 s) or high (1 s) |
| **Metric math** | Formulas across metrics (`m1/m2*100`) |
| **Embedded Metric Format (EMF)** | A JSON log format that CloudWatch Logs turns into metrics automatically |
| **Widget** | One panel on a dashboard (line, number, gauge, text, alarm status, logs table) |
| **Metric stream** | Continuous export of metrics to Firehose (for S3 or partners) |
| **Metrics Insights** | A SQL-like query engine for metrics at scale |
| **OpenTelemetry metrics** | Metrics sent with OTel conventions; CloudWatch supports them with labels and PromQL queries (check the docs for the current state) |

---

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

1. **A source emits a data point.** An EC2 host's hypervisor reports CPU; Lambda reports Invocations; your app calls `PutMetricData`.
2. **CloudWatch stores it** under the key (namespace, metric name, dimensions) in the Region. Each unique combination of dimensions is its **own metric** (and for custom metrics, its own billable metric).
3. **You ask a question** by naming that key, a statistic, a period and a time range: "Average of CPUUtilization for InstanceId=i-0abc over 5-minute periods for the last 3 hours."
4. **CloudWatch aggregates** the raw points inside each period and returns one value per period.
5. **Over time CloudWatch rolls up** old data into coarser periods (1-minute data becomes 5-minute after 15 days, and 1-hour after 63 days). This is why old charts are smoother.

Why designed like this? Storing every raw reading forever would be expensive. Rolling up keeps trends cheap while recent data stays detailed.

**An important idea: dimensions are part of the identity.** `Latency` with `Service=api` and `Latency` with `Service=web` are two separate metrics. CloudWatch does **not** automatically sum across dimensions for custom metrics; you only retrieve combinations you actually published (metric math `SEARCH` can help find many).

```mermaid
flowchart LR
  EC2[EC2 hosts] --> CW[(CloudWatch metrics store<br/>namespace + name + dimensions)]
  LAM[Lambda] --> CW
  APP[Your app: PutMetricData or EMF] --> CW
  CW --> DASH[Dashboards]
  CW --> ALARM[Alarms]
  CW --> API[API / CLI queries]
  CW --> STREAM[Metric streams to Firehose or S3]
```

### Which metrics already exist?

| Service | Namespace | Handy metrics |
|---|---|---|
| EC2 | `AWS/EC2` | `CPUUtilization`, `NetworkIn`, `StatusCheckFailed` (memory and disk are **not** included; use the CloudWatch agent) |
| Lambda | `AWS/Lambda` | `Invocations`, `Errors`, `Duration`, `Throttles`, `ConcurrentExecutions` |
| ALB | `AWS/ApplicationELB` | `RequestCount`, `TargetResponseTime`, `HTTPCode_Target_5XX_Count`, `HealthyHostCount` |
| RDS | `AWS/RDS` | `CPUUtilization`, `DatabaseConnections`, `FreeStorageSpace` |
| S3 | `AWS/S3` | `BucketSizeBytes`, `NumberOfObjects` (daily); request metrics are optional and paid |
| SQS | `AWS/SQS` | `ApproximateNumberOfMessagesVisible`, `ApproximateAgeOfOldestMessage` |

### Hands-on lab (one small lab)

**Region:** `us-east-1`. **Cost:** free (service metrics are free; one custom metric is inside the 10 free; one dashboard is inside the 3 free).

**Console steps:**
1. Open **CloudWatch**, then **Metrics**, **All metrics**.
2. Pick a namespace you already have data in (for example **EC2**, then **Per-Instance Metrics**, or **Lambda**, **By Function Name**). If your account is empty, do the CLI part below to create your own metric.
3. Tick a metric and watch the line graph. Change **Statistic** to Maximum and **Period** to 1 minute.
4. Choose **Add to dashboard**, create a dashboard named `my-first-dashboard`.

**CLI steps:**

```bash
# Publish a custom data point (namespace: Demo/Shop)
aws cloudwatch put-metric-data --namespace "Demo/Shop" \
  --metric-name OrdersPlaced --value 3 --unit Count \
  --dimensions Env=dev --region us-east-1

# Publish a few more over a couple of minutes
aws cloudwatch put-metric-data --namespace "Demo/Shop" \
  --metric-name OrdersPlaced --value 5 --unit Count --dimensions Env=dev --region us-east-1

# List it (new metrics can take a few minutes to appear)
aws cloudwatch list-metrics --namespace "Demo/Shop" --region us-east-1

# Read statistics: Sum per 60 seconds for the last 15 minutes
aws cloudwatch get-metric-statistics --namespace "Demo/Shop" \
  --metric-name OrdersPlaced --dimensions Name=Env,Value=dev \
  --start-time "$(date -u -v-15M +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --period 60 --statistics Sum --region us-east-1
```

(`date -v-15M` is macOS syntax; on Linux use `date -u -d '15 minutes ago' +%Y-%m-%dT%H:%M:%SZ`.)

✅ **You should see:** `list-metrics` shows `OrdersPlaced` with dimension `Env=dev`. `get-metric-statistics` returns a `Datapoints` list with `Sum` values such as 3.0 and 5.0, each with a `Timestamp` and `Unit: Count`. Metrics do not appear instantly, so wait a couple of minutes and retry.

**What just happened?** You created a metric simply by publishing to it: no setup needed. CloudWatch stored your points, then aggregated them into one-minute buckets when you asked for a Sum.

---

## 🟡 Level 2 - Practitioner: using it for real

### Statistics and periods: pick the right one

| Goal | Statistic | Notes |
|---|---|---|
| CPU trend | Average (and Maximum) | Average hides spikes |
| Count of events (errors, requests) | **Sum** | Average of a count is rarely meaningful |
| Latency | **p95 or p99** (and Average) | Averages hide slow tails |
| Queue depth | Maximum | |
| "How many data points did I get?" | SampleCount | |

The **period** should be at least as long as the metric's resolution. EC2 basic metrics arrive every 5 minutes, so a 1-minute period shows gaps.

### Metric math

Error rate as a percent, from two Lambda metrics (console: **Add math** then **Start with empty expression**; CLI: `get-metric-data`):

```bash
aws cloudwatch get-metric-data --region us-east-1 \
  --start-time "$(date -u -v-3H +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --metric-data-queries '[
    {"Id":"errors","MetricStat":{"Metric":{"Namespace":"AWS/Lambda","MetricName":"Errors",
      "Dimensions":[{"Name":"FunctionName","Value":"my-func"}]},"Period":300,"Stat":"Sum"},"ReturnData":false},
    {"Id":"invocations","MetricStat":{"Metric":{"Namespace":"AWS/Lambda","MetricName":"Invocations",
      "Dimensions":[{"Name":"FunctionName","Value":"my-func"}]},"Period":300,"Stat":"Sum"},"ReturnData":false},
    {"Id":"error_pct","Expression":"100 * errors / invocations","Label":"Error percent"}
  ]'
```

`get-metric-data` is preferred over `get-metric-statistics` for new work: it can fetch many metrics in one call, and supports math.

### Custom metrics: three ways

| Method | How | Good for |
|---|---|---|
| `PutMetricData` API / CLI | Call directly | Scripts, a few metrics |
| **Embedded Metric Format (EMF)** | Write a structured JSON log line; CloudWatch extracts metrics | High-volume apps and Lambda: no extra API calls, you also keep the log line with extra context |
| **CloudWatch agent** | Collects memory, disk, swap, processes, StatsD, collectd | EC2 and on-premises hosts (the agent is how you get memory metrics) |
| **OpenTelemetry** | SDK or collector sends OTel metrics | Teams standardizing on OTel (see [../095-managed-prometheus-grafana-and-opentelemetry/README.md](../095-managed-prometheus-grafana-and-opentelemetry/README.md)) |

An EMF log line looks like this (printed to stdout in Lambda, or sent to a log group):

```json
{
  "_aws": {
    "Timestamp": 1735689600000,
    "CloudWatchMetrics": [{
      "Namespace": "Demo/Shop",
      "Dimensions": [["Env"]],
      "Metrics": [{"Name": "OrderLatencyMs", "Unit": "Milliseconds"}]
    }]
  },
  "Env": "prod",
  "OrderLatencyMs": 182,
  "orderId": "o-1001"
}
```

CloudWatch Logs reads the `_aws` block and creates the metric; `orderId` stays in the log for debugging (not as a dimension, which keeps cost low). See [../089-cloudwatch-logs-and-insights/README.md](../089-cloudwatch-logs-and-insights/README.md).

### Dashboards

A dashboard is JSON. Minimal example:

```json
{
  "widgets": [
    {
      "type": "metric", "x": 0, "y": 0, "width": 12, "height": 6,
      "properties": {
        "title": "Lambda invocations and errors",
        "region": "us-east-1",
        "stat": "Sum", "period": 300,
        "metrics": [
          ["AWS/Lambda", "Invocations", "FunctionName", "my-func"],
          ["AWS/Lambda", "Errors", "FunctionName", "my-func"]
        ]
      }
    },
    {
      "type": "text", "x": 12, "y": 0, "width": 12, "height": 6,
      "properties": {"markdown": "## Runbook\n[Open the on-call guide](https://example.com/runbook)"}
    }
  ]
}
```

```bash
aws cloudwatch put-dashboard --dashboard-name my-first-dashboard \
  --dashboard-body file://dashboard.json --region us-east-1
aws cloudwatch list-dashboards --region us-east-1
aws cloudwatch get-dashboard --dashboard-name my-first-dashboard --region us-east-1
```

`put-dashboard` creates or replaces, so keep the JSON in Git and deploy it (CloudFormation resource `AWS::CloudWatch::Dashboard` also works; see [../../08-infrastructure-as-code/079-cloudformation/README.md](../../08-infrastructure-as-code/079-cloudformation/README.md)).

Widget types: line, stacked area, number, gauge, bar, pie, text (Markdown), alarm status, **Logs Insights query** widgets, explorer widgets, and automatic dashboards per service (free).

### Scenario A: "Is the website healthy?" dashboard

Row 1 (user view): ALB `RequestCount`, `HTTPCode_Target_5XX_Count`, `TargetResponseTime` p95.
Row 2 (capacity): ECS service CPU and memory, `HealthyHostCount`.
Row 3 (dependencies): RDS `DatabaseConnections`, `CPUUtilization`, SQS age of oldest message.
Row 4: alarm status widget plus a text widget with the runbook link.

Rule of thumb: start with the **four golden signals**: latency, traffic, errors, saturation.

### Scenario B: EC2 memory metric

EC2 does not report memory natively. Install the CloudWatch agent (through Systems Manager or the package) with a config that includes `mem_used_percent`. It publishes in the `CWAgent` namespace. Custom metrics are charged per metric.

### Scenario C: cross-account and cross-region view

With **CloudWatch cross-account observability**, a monitoring account sees metrics, logs and traces from source accounts (set up using Observability Access Manager links). A dashboard can show metrics from several Regions in one widget (each metric names its Region in the widget JSON).

### Integrations

- **Alarms** read metrics ([../090-cloudwatch-alarms/README.md](../090-cloudwatch-alarms/README.md)).
- **Auto Scaling** policies use metrics (target tracking).
- **Logs metric filters** convert log patterns into metrics ([../089-cloudwatch-logs-and-insights/README.md](../089-cloudwatch-logs-and-insights/README.md)).
- **Metric streams** send near-real-time metrics to Kinesis Data Firehose, S3 or partner tools.
- **Managed Grafana** and **Managed Prometheus** can read CloudWatch ([../095-managed-prometheus-grafana-and-opentelemetry/README.md](../095-managed-prometheus-grafana-and-opentelemetry/README.md)).
- **Container Insights, Lambda Insights, Application Insights** produce curated metrics for containers, functions and applications.

### Pricing model

Verified on the pricing page (rates are examples, check for your Region):

| Item | Model |
|---|---|
| AWS service metrics (basic) | Free |
| EC2 detailed monitoring | Charged per metric per month |
| Custom metrics | About $0.30 per metric per month for the first 10,000, cheaper tiers above; each unique dimension combination counts as a metric |
| `PutMetricData` calls | Charged per call (many small calls add up; batch them) |
| `GetMetricData` / API requests | First 1 million API requests per month free; beyond that charged |
| Dashboards | 3 free (up to 50 metrics each); additional dashboards charged monthly |
| Metric streams | Per metric update |

**Biggest cost trap:** high-cardinality dimensions (user ID, request ID, container ID). One metric with 100,000 distinct dimension values is 100,000 custom metrics.

### Troubleshooting

| Symptom or error | Likely cause | Fix |
|---|---|---|
| Graph is empty | Wrong Region, wrong dimension, or no recent data | Check Region selector and exact dimension values; metrics with no data for 2 weeks vanish from search but can still be fetched with `get-metric-data` |
| `InvalidParameterValue: The value ... for parameter ... is invalid` on `put-metric-data` | Bad timestamp, NaN or unit | Timestamps can be up to 2 weeks in the past and 2 hours in the future |
| `Insufficient data` on an alarm | Metric sends data less often than the alarm period | Match periods, or treat missing data appropriately |
| Custom metric not found | Used different dimensions when reading than when writing | Query the exact combination that was published |
| No memory or disk metrics for EC2 | Not published by default | Install the CloudWatch agent |
| `Throttling: Rate exceeded` | Too many API calls | Batch (`PutMetricData` takes many values per call), use EMF, back off |
| Spike in the CloudWatch bill | High-cardinality dimensions or many GetMetricData calls from dashboards | Remove IDs from dimensions; lower refresh rate; use Metrics Insights |
| `AccessDenied: cloudwatch:PutMetricData` | Role lacks permission | Allow `cloudwatch:PutMetricData` (optionally with the `cloudwatch:namespace` condition) |

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

- **Naming and dimension design.** Choose namespaces per application or domain, dimensions with **low cardinality** (service, environment, region, status class). Put high-cardinality detail in logs or traces (EMF keeps both).
- **Layered dashboards.** One **executive or service health** dashboard (golden signals), one **per-service** deep dive, one **dependency** view, and **runbook links** in text widgets.
- **SLO-oriented metrics.** Define success rate and latency percentiles per user journey; compute error budget with metric math; alarm on burn rate.
- **Dashboards as code.** Keep JSON or CDK in Git; parameterize function names, so every environment gets identical dashboards.
- **Central monitoring account.** Use cross-account observability so on-call has a single pane.
- **Alarm on symptoms, dashboard for causes.** Page on user impact, use dashboards to investigate.

### Trade-off table: where should my numbers go?

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **CloudWatch Metrics (native)** | Zero setup for AWS services, alarms, auto scaling, IAM-integrated | Cost for custom metrics, dimension limits, less flexible queries than PromQL | Default for AWS workloads |
| **EMF** | Metrics plus rich context in one log line, no PutMetricData calls | Needs a logging path; log ingestion cost | Lambda and containers |
| **Amazon Managed Service for Prometheus + Managed Grafana** | PromQL, Kubernetes-native, high cardinality at lower cost | Another system to learn and integrate | EKS and teams with Prometheus skills |
| **OpenTelemetry to CloudWatch** | Vendor-neutral instrumentation | Newer path; check feature status in docs | Standardizing on OTel |
| **Third-party APM (Datadog, New Relic)** | Rich features, one tool across clouds | Extra cost and data egress | Multi-cloud estates |
| **Metric streams to S3 / data lake** | Long-term retention, analytics | Storage and per-update cost | Capacity planning, compliance |

### HA, DR and SLA

CloudWatch is a regional service; metrics exist only in the Region where created, so a Region outage affects visibility there. For critical workloads, run **independent external checks** (Synthetics canaries from other Regions, see [../094-synthetics-and-canaries/README.md](../094-synthetics-and-canaries/README.md)) and consider streaming metrics to another Region or tool. Check the CloudWatch SLA page for committed availability.

Long-term retention beyond 15 months needs **metric streams** to S3 (or a Prometheus workspace), because CloudWatch itself rolls data to 1-hour resolution and then expires it.

### Security and IAM

- Separate **write** permission (`cloudwatch:PutMetricData`, restrict by namespace using the `cloudwatch:namespace` condition key) from **read** (`GetMetricData`, `ListMetrics`) and **dashboard edit** (`PutDashboard`).
- For cross-account sharing, use Observability Access Manager rather than long-lived keys.
- Metric names and dimension values are **not secret-safe**: do not put emails, tokens or personal data in dimensions.
- Audit changes to dashboards and alarms with CloudTrail ([../092-cloudtrail/README.md](../092-cloudtrail/README.md)).
- Encrypt metric streams' destinations (Firehose, S3) with KMS.

### Networking

Applications in private subnets need a path to the CloudWatch API: NAT gateway or an **interface VPC endpoint** for `monitoring` (metrics) and `logs`. Endpoints avoid NAT data charges for high-volume publishers. See [../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md).

### Cost levers

- Control dimension cardinality.
- Batch `PutMetricData` (one call can carry many data points) or use EMF.
- Avoid 1-second metrics unless you truly need them.
- Do not enable EC2 detailed monitoring everywhere; use it where 1-minute scaling decisions matter.
- Delete unused custom metrics sources (they expire after 15 months without new data, and you stop paying when you stop publishing).
- Dashboards: lower auto-refresh, fewer high-cardinality widgets; Logs Insights widgets run queries on each refresh.
- Use Metrics Insights queries instead of enumerating thousands of metrics in widgets.

### Quotas and limits to remember

| Item | Value (verified or typical) |
|---|---|
| Dimensions per metric | Up to 30 |
| Retention | 3 hours (<60 s), 15 days (60 s), 63 days (5 min), 455 days (1 h) |
| Timestamp window | Up to 2 weeks in the past, 2 hours in the future |
| Namespace name | 255 characters or fewer |
| Metrics expire | After 15 months without new data; they cannot be deleted manually |
| Alarms, dashboards, API rates | Quotas apply; see CloudWatch service quotas |

### When NOT to use CloudWatch Metrics

- You need ad-hoc analysis of high-cardinality dimensions (per user): use logs, traces or Prometheus/OTel backends.
- Sub-second analytics: use specialized streaming and time-series stores.
- Business reporting with SQL joins: use Athena or a warehouse over exported data.

### Equivalents on other clouds

| AWS | GCP | Azure |
|---|---|---|
| CloudWatch Metrics | Cloud Monitoring (metrics) | Azure Monitor Metrics |
| Dashboards | Monitoring dashboards | Azure Dashboards / Workbooks |
| EMF | Log-based metrics | Log-based metrics |
| Managed Prometheus + Grafana | Managed Service for Prometheus | Azure Monitor managed Prometheus |

### Anti-patterns

- Dimensions with unbounded values (request IDs, user IDs).
- Alarming on averages of latency instead of percentiles.
- One giant dashboard with 80 widgets nobody can read.
- Using the Console as the only source of truth for dashboards.
- Publishing metrics every second "just in case".
- Monitoring only infrastructure (CPU) and not user-visible success rate.

---

## 🌍 Real-world example

**Story:** An online ticket shop on ECS Fargate behind an ALB. During a flash sale, checkouts slowed down, but average CPU looked normal, so no alarm fired.

**Fix:** the team built a service dashboard and added percentile latency and a business metric through EMF.

```mermaid
flowchart LR
  USERS[Shoppers] --> ALB[ALB]
  ALB --> ECS[ECS tasks]
  ECS --> DB[(RDS)]
  ALB -. AWS/ApplicationELB metrics .-> CW[(CloudWatch)]
  ECS -. EMF: CheckoutLatencyMs, CheckoutFailures .-> CW
  DB -. AWS/RDS metrics .-> CW
  CW --> D[Dashboard + alarms]
```

**Numbers (illustrative):**
- Dashboard: 12 widgets (traffic, 5xx, p95 and p99 latency, task CPU, DB connections, checkout failures per minute).
- Custom metrics: 3 metrics with 2 dimensions each (`Env`, `Service`), about 6 billable metrics: roughly $2 per month at $0.30 each. An earlier attempt used `UserId` as a dimension and would have created tens of thousands of metrics.
- During the next sale the p99 latency widget showed 4.8 s while average CPU stayed at 35 percent; DB connections were at 98 percent of the limit. The fix was a connection pool and a bigger instance class; p99 dropped to 0.6 s.

**Reasoning:** the right statistic (p99) and a saturation metric (DB connections) exposed what averages hid; low-cardinality dimensions kept cost trivial.

---

## 🧹 Clean up

```bash
aws cloudwatch delete-dashboards --dashboard-names my-first-dashboard --region us-east-1
```

Custom metrics cannot be deleted; they stop costing once you stop publishing and expire after 15 months of no data. Remove any scripts or cron jobs that keep publishing `Demo/Shop` data, and delete any alarms you created.

---

## ⚠️ Common mistakes

1. **Averaging counts** (use Sum) and **averaging latency** (use percentiles).
2. **High-cardinality dimensions** that explode the bill.
3. **Wrong Region** in the console (metrics are regional).
4. **Expecting memory and disk metrics from EC2** without the agent.
5. **Querying a dimension combination you never published.**
6. **Period shorter than the metric's resolution**, producing gaps.
7. **Dashboards built by hand and never backed up.**
8. **Monitoring only CPU**, not user-facing success and latency.
9. **High-resolution metrics everywhere** without need.

---

## ✅ Check yourself

**Beginner**

1. What three things identify a metric?
2. Why can a 1-minute graph from two months ago look different?
3. Which statistic should you use for an error count?

<details><summary>Answers</summary>

1. Namespace, metric name and dimensions.
2. CloudWatch rolls data up as it ages: 1-minute data is kept 15 days, then 5-minute until day 63, then hourly.
3. Sum.

</details>

**Architect**

4. A team wants to track latency per customer ID. What do you advise?
5. How would you keep metrics for 3 years?

<details><summary>Answers</summary>

4. Do not use customer ID as a dimension (cost and cardinality). Emit it in EMF logs or traces, aggregate by tier or service in metrics, and query the logs with Logs Insights for per-customer analysis.
5. Use metric streams to Firehose and S3 (query with Athena) or send to a Prometheus or time-series store, since CloudWatch keeps data at most 15 months.

</details>

---

## 🎤 Interview questions

<details><summary>1. What is a dimension and why does it matter for cost?</summary>

A name/value pair that is part of a metric's identity. Each unique combination is a separate metric, and custom metrics are billed per metric, so unbounded dimensions create huge bills.

</details>

<details><summary>2. Difference between basic and detailed monitoring for EC2?</summary>

Basic: 5-minute data, free. Detailed: 1-minute data, extra cost. Neither includes memory or disk; you need the CloudWatch agent for those.

</details>

<details><summary>3. What is EMF and when would you use it?</summary>

Embedded Metric Format: JSON log lines with metric definitions that CloudWatch turns into metrics. Great for Lambda and high-volume apps because it avoids PutMetricData calls and keeps context in logs.

</details>

<details><summary>4. How do you compute an error rate?</summary>

Metric math: `100 * errors / requests` over the same period, shown on a dashboard or used in an alarm.

</details>

<details><summary>5. What would you put on a service health dashboard?</summary>

The golden signals: latency (percentiles), traffic, errors, saturation, plus dependency health, alarm status and a runbook link.

</details>

---

## 📚 Official docs

- [CloudWatch metrics concepts](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html)
- [Using CloudWatch dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html)
- [Publish custom metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html)
- [CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)

---

## 🔗 Related topics

- Previous: [../../09-cicd/087-deploy-to-ecs-and-eks/README.md](../../09-cicd/087-deploy-to-ecs-and-eks/README.md)
- Next: [../089-cloudwatch-logs-and-insights/README.md](../089-cloudwatch-logs-and-insights/README.md)
- Related: [../090-cloudwatch-alarms/README.md](../090-cloudwatch-alarms/README.md), [../091-xray-and-tracing/README.md](../091-xray-and-tracing/README.md), [../095-managed-prometheus-grafana-and-opentelemetry/README.md](../095-managed-prometheus-grafana-and-opentelemetry/README.md), [../../04-compute/034-ec2/README.md](../../04-compute/034-ec2/README.md)
