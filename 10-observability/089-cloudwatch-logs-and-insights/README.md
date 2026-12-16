# 089. CloudWatch Logs and Logs Insights

> CloudWatch Logs collects and stores the text logs your apps and AWS services write. Logs Insights is the search-and-math tool you use to find answers inside those logs.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free to a few cents (free tier includes 5 GB per month of ingestion, storage and Insights scans; set retention and delete the log group at the end)

---

## 🧠 In plain English (real-world analogy)

Imagine a **ship's captain's logbook**. Every crew member writes short notes: "10:02 engine started", "10:15 storm warning". All notes go into one shared book per ship (a **log group**), and each crew member's pages are kept together (a **log stream**).

When something goes wrong, you need to find "every note mentioning 'engine' between 10:00 and 11:00". Flipping pages is slow. **Logs Insights** is a smart librarian: tell it what to find, filter and count, and it answers in seconds.

| Logbook | CloudWatch Logs |
|---|---|
| One ship's logbook | A **log group** (for example `/aws/lambda/my-func`) |
| One crew member's pages | A **log stream** (one per Lambda container, ECS task, or server) |
| One written note | A **log event** (timestamp + message) |
| How long you keep old books | **Retention** setting |
| Archive room (cheaper) | **Essentials log class** (formerly Infrequent Access) or export to S3 |
| The smart librarian | **Logs Insights** |
| A rule: "ring the bell when 'fire' appears" | **Metric filter** + alarm |

> 💡 **Where the analogy breaks:** logs are not free to keep. Every GB you write and every GB you store costs money, and by default CloudWatch keeps logs **forever**. You must choose a retention period.

---

## 🤔 Why does this exist?

- **Servers and containers disappear.** Lambda containers, spot instances and ECS tasks vanish. If logs lived only on them, evidence would vanish too.
- **Many sources, one place.** Applications, load balancers, Lambda, VPC Flow Logs, CloudTrail and more can all send to one searchable store.
- **Debugging needs search.** Finding one failing request among millions of lines requires filtering and aggregation.
- **Logs can become numbers and alerts.** Count "ERROR" lines per minute and alarm on them.
- **Compliance.** Keep, protect and prove records for a required time.

---

## ⚡ In one minute

- **Log group** = a container for logs with shared settings (retention, encryption, access). **Log stream** = a sequence of events from one source. **Log event** = one record.
- Many AWS services write logs automatically: **Lambda** to `/aws/lambda/<name>`, **CodeBuild** to `/aws/codebuild/<project>`, ECS with the `awslogs` driver, API Gateway, VPC Flow Logs and more.
- **Retention default is "never expire".** Set it (for example 14, 30 or 90 days).
- **Log classes:** **Standard** (full features) and **Essentials** (formerly Infrequent Access: cheaper ingestion, fewer features). A **Delivery** class exists for logs delivered from some AWS services; check the docs for its current use.
- **Logs Insights** queries logs using a pipe-based language (Logs Insights QL), and also supports OpenSearch **PPL** and **SQL**.
- **Metric filters** turn log patterns into CloudWatch metrics. **Subscription filters** stream logs to Lambda, Kinesis or Firehose in near real time.
- **Live Tail** shows incoming logs live; `aws logs tail --follow` does the same in the terminal.
- Pricing: pay for **ingestion (per GB)**, **storage (per GB-month)** and **Insights (per GB scanned)**.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Log group** | Named container for log streams with shared retention, encryption and permissions |
| **Log stream** | One ordered sequence of events from a single source |
| **Log event** | A timestamp and a message (text or JSON) |
| **Retention** | How long events are kept before automatic deletion |
| **Ingestion** | Data written to CloudWatch Logs (billed per GB) |
| **Log class** | Standard, Essentials (formerly Infrequent Access), or Delivery |
| **Logs Insights** | The interactive query tool for log data |
| **Logs Insights QL** | Its default query language: `fields`, `filter`, `stats`, `sort`, `limit`, `parse` |
| **Metric filter** | A rule that increments a metric when a pattern is found |
| **Subscription filter** | Streams matching events to Lambda, Kinesis Data Streams, Firehose or OpenSearch |
| **Live Tail** | Real-time view of log events as they arrive |
| **Data protection policy** | Detects and masks sensitive data (emails, card numbers) in logs |
| **Field index** | An index on a field that makes queries skip irrelevant data and scan less |
| **Structured log** | A log line in JSON with named fields, easy to query |
| **Correlation ID** | A request ID repeated in every log line of one request |

---

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

1. **A source writes events.** An app or agent calls the `PutLogEvents` API (or an AWS service does it for you). Lambda's runtime captures everything your code prints to stdout and forwards it. On EC2, the **CloudWatch agent** tails log files and ships them.
2. **The event lands in a log stream inside a log group.** Events are stored with their timestamp and ingestion time, encrypted at rest.
3. **Retention runs in the background.** Events older than the retention setting are deleted automatically.
4. **You read in three ways:** browse in the console, **tail** live, or **query** with Logs Insights.
5. **Logs Insights query execution:** you pick one or more log groups and a time range. The service scans the events in that range (in parallel, which is why queries on big data take seconds), applies your commands in order (`filter`, `parse`, `stats`...) and returns rows. You are billed for the **GB of data scanned**, so a narrow time range and few log groups mean a cheaper query.

**Why separate group and stream?** A group holds settings that apply to everything inside (retention, KMS key, permissions). A stream keeps one source's order of events together. Thousands of Lambda containers each write their own stream into one group.

```mermaid
flowchart LR
  L[Lambda] --> G1[Log group: /aws/lambda/my-func]
  E[ECS tasks awslogs] --> G2[Log group: /ecs/web]
  H[EC2 + CloudWatch agent] --> G3[Log group: /myapp/syslog]
  G1 --> Q[Logs Insights queries]
  G2 --> Q
  G3 --> Q
  G2 --> MF[Metric filter] --> M[(Metric)] --> A[Alarm]
  G2 --> SF[Subscription filter] --> K[Kinesis / Firehose / Lambda]
  G1 --> X[Export to S3]
```

### Hands-on lab (one small lab)

**Region:** `us-east-1`. **Cost:** a few KB of logs: free.

**Console steps:**
1. Open **CloudWatch**, then **Logs**, **Log management**, **Create log group**. Name `/demo/app`, retention **1 day** (never leave "Never expire" on test data).
2. Open the group, **Create log stream** named `stream-1`.
3. Open the stream. Use the CLI below to send events, then refresh.
4. Open **Logs Insights**, select `/demo/app`, set time range 1 hour, run the default query.

**CLI steps:**

```bash
aws logs create-log-group --log-group-name /demo/app --region us-east-1
aws logs put-retention-policy --log-group-name /demo/app --retention-in-days 1 --region us-east-1
aws logs create-log-stream --log-group-name /demo/app --log-stream-name stream-1 --region us-east-1

# Timestamp must be milliseconds since epoch
NOW=$(($(date +%s)*1000))
aws logs put-log-events --log-group-name /demo/app --log-stream-name stream-1 --region us-east-1 \
  --log-events \
    timestamp=$NOW,message='{"level":"INFO","msg":"app started","requestId":"r-1"}' \
    timestamp=$((NOW+1)),message='{"level":"ERROR","msg":"payment failed","requestId":"r-2","ms":812}' \
    timestamp=$((NOW+2)),message='{"level":"INFO","msg":"order saved","requestId":"r-3","ms":95}'

# Read them back
aws logs get-log-events --log-group-name /demo/app --log-stream-name stream-1 --region us-east-1

# Follow the group live (Ctrl+C to stop)
aws logs tail /demo/app --follow --region us-east-1
```

Now run a first Logs Insights query (console) over `/demo/app`:

```text
fields @timestamp, level, msg, requestId
| filter level = "ERROR"
| sort @timestamp desc
| limit 20
```

✅ **You should see:** `put-log-events` returns `nextSequenceToken` (may be absent in newer CLI versions; that is fine) and no errors. `get-log-events` lists three events. The Insights query shows one row: `payment failed` with `requestId r-2`.

**What just happened?** You created a group and stream, wrote events through the API, and asked Insights to filter them. Because your messages were JSON, Insights auto-discovered the fields `level`, `msg` and `requestId`, so you could filter on them directly.

---

## 🟡 Level 2 - Practitioner: using it for real

### Where logs come from

| Source | How |
|---|---|
| **Lambda** | Automatic. Needs `logs:CreateLogGroup`, `CreateLogStream`, `PutLogEvents` in the execution role (the basic execution role includes it) |
| **ECS** | Task definition `logConfiguration` with `awslogs` driver (log group, region, stream prefix) |
| **EKS** | A log forwarder such as Fluent Bit or the CloudWatch Observability add-on |
| **EC2 / on-premises** | **CloudWatch agent** with a log collection config |
| **API Gateway, VPC Flow Logs, Route 53 resolver, CloudTrail, RDS, WAF** | Enable log delivery to CloudWatch Logs in each service |
| **Your own code** | AWS SDK `PutLogEvents`, or write to stdout where an agent or runtime captures it |

ECS snippet:

```json
"logConfiguration": {
  "logDriver": "awslogs",
  "options": {
    "awslogs-group": "/ecs/web",
    "awslogs-region": "us-east-1",
    "awslogs-stream-prefix": "web"
  }
}
```

### Logging well: structured JSON

Plain text like `Order 123 failed for user bob` is hard to analyze. Prefer JSON with a **correlation ID**:

```json
{"ts":"2026-12-16T10:15:02Z","level":"ERROR","service":"checkout","requestId":"r-2","msg":"payment failed","ms":812}
```

Rules of thumb: one event per line, consistent field names, log levels, never log secrets or full card numbers, avoid giant payloads (events have a size limit; check the quotas page).

### Logs Insights: the commands you use daily

| Command | Purpose | Example |
|---|---|---|
| `fields` | Choose or compute columns | `fields @timestamp, @message` |
| `filter` | Keep matching events | `filter @message like /timeout/` |
| `parse` | Extract fields from text | `parse @message "user=* action=*" as user, action` |
| `stats` | Aggregate (count, avg, pct, sum) | `stats count(*) by bin(5m)` |
| `sort` | Order results | `sort @timestamp desc` |
| `limit` | Cap rows | `limit 50` |
| `dedup` | Remove duplicates | `dedup requestId` |
| `display` | Final columns to show | `display @timestamp, msg` |
| `pattern`, `diff`, `anomaly` | Machine-assisted analysis: cluster messages, compare to an earlier period, flag unusual patterns | `pattern @message` |
| `SOURCE` (CLI/API only) | Select many log groups by name prefix, account, class or tag | See docs |
| `estimate` | Estimate bytes scanned before running | See docs |

Discovered fields start with `@` (`@timestamp`, `@message`, `@logStream`, `@log`, and for Lambda `@duration`, `@billedDuration`, `@maxMemoryUsed`, `@requestId`).

### Scenario A: find slow and failing requests

```text
fields @timestamp, requestId, ms, msg
| filter level = "ERROR" or ms > 500
| sort ms desc
| limit 25
```

### Scenario B: error count per 5 minutes (graph it)

```text
filter level = "ERROR"
| stats count(*) as errors by bin(5m)
```

Switch to the **Visualization** tab for a chart, and **Add to dashboard** to put it on a CloudWatch dashboard (see [../088-cloudwatch-metrics-and-dashboards/README.md](../088-cloudwatch-metrics-and-dashboards/README.md)).

### Scenario C: Lambda performance report

```text
filter @type = "REPORT"
| stats count(*) as invocations,
        avg(@duration) as avgMs,
        pct(@duration, 95) as p95Ms,
        max(@maxMemoryUsed / 1000 / 1000) as maxMemMB
  by bin(1h)
```

`REPORT` lines are written by Lambda at the end of every invocation. See [../../07-serverless-event-driven/070-lambda-basics/README.md](../../07-serverless-event-driven/070-lambda-basics/README.md).

### Running queries from the CLI

```bash
QID=$(aws logs start-query --log-group-name /demo/app \
  --start-time $(($(date +%s)-3600)) --end-time $(date +%s) \
  --query-string 'fields @timestamp, msg | filter level = "ERROR" | limit 20' \
  --region us-east-1 --query queryId --output text)

# Poll until status is Complete
aws logs get-query-results --query-id "$QID" --region us-east-1
```

`start-query` is asynchronous: you get a query ID, then poll `get-query-results` until `status` is `Complete`. Queries can run for up to the service's timeout (check the quotas page).

### Metric filters: logs to numbers to alarms

```bash
aws logs put-metric-filter --log-group-name /demo/app \
  --filter-name ErrorCount \
  --filter-pattern '{ $.level = "ERROR" }' \
  --metric-transformations \
    metricName=AppErrors,metricNamespace=Demo/App,metricValue=1,defaultValue=0 \
  --region us-east-1
```

Now every JSON line with `level` equal to `ERROR` adds 1 to `Demo/App` `AppErrors`. Alarm on it: [../090-cloudwatch-alarms/README.md](../090-cloudwatch-alarms/README.md). Metric filters apply only to **new** events after creation.

### Subscription filters (stream out in near real time)

Send matching events to **Kinesis Data Streams**, **Firehose**, **Lambda** or **OpenSearch**. Each log group allows a small fixed number of subscription filters (commonly 2; check quotas). Typical uses: central security log account, SIEM, S3 archive through Firehose. See [../../07-serverless-event-driven/077-kinesis-streams/README.md](../../07-serverless-event-driven/077-kinesis-streams/README.md).

### Export and archive

```bash
aws logs create-export-task --log-group-name /demo/app \
  --from 1735689600000 --to 1735776000000 \
  --destination my-bucket-123-logs --destination-prefix demo-app --region us-east-1
```

The destination bucket needs a policy that allows CloudWatch Logs to write. Exports are batch (not real time) and can take time to start; for continuous delivery use a subscription filter to Firehose.

### Pricing model

Verified on the CloudWatch pricing page (example US East rates; check your Region):

| Item | Model |
|---|---|
| Ingestion, Standard class | About $0.50 per GB |
| Ingestion, Essentials (formerly Infrequent Access) | Lower, about half (tiered) |
| Storage (archive) | About $0.03 per GB-month |
| Logs Insights | Per GB of data scanned |
| Live Tail | Free minutes, then per minute |
| Vended logs (VPC flow, WAF, and so on) | Tiered ingestion pricing |
| Free tier | 5 GB per month covering ingestion, storage and Insights scans, plus 1,800 Live Tail minutes |

**Ingestion is the big line.** A chatty app writing 200 GB a month costs roughly $100 to ingest, before storage and queries.

### Monitoring and troubleshooting

| Symptom or error | Likely cause | Fix |
|---|---|---|
| Lambda has no logs | Execution role lacks `logs:*` permissions, or function never ran | Add the logging permissions (basic execution policy) |
| ECS task stops with `CannotStartContainerError ... failed to create Cloud Watch log stream` | Log group does not exist, or the execution role lacks `logs:CreateLogStream` | Create the group (or add `awslogs-create-group: "true"` plus `logs:CreateLogGroup`) |
| `ResourceNotFoundException: The specified log group does not exist` | Typo or wrong Region | Check name and Region |
| `InvalidParameterException: Log events in a single PutLogEvents request must be in chronological order` | Events out of order | Sort by timestamp |
| `InvalidSequenceTokenException` | Old SDKs and tokens | Newer APIs no longer need sequence tokens; update SDK or use the returned token |
| `DataAlreadyAcceptedException` | Duplicate batch | Safe to ignore |
| Insights returns nothing | Time range or log group wrong; field names differ | Widen range, check `@message`, check JSON field names |
| Query is slow or expensive | Huge range or many groups | Narrow time, fewer groups, use field indexes with `filterIndex`, add `limit` |
| Events seem missing | Metric filter or Insights timestamps in the future/past; ingestion delay | Allow a minute of delay; check event timestamps |
| Log group cost climbing | Retention "Never expire" or debug logging | Set retention, lower log level, sample |
| `ThrottlingException` on `PutLogEvents` | Per-stream or per-account rate limits | Batch events, spread across streams, retry with backoff |

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

- **Naming convention.** `/<env>/<app>/<component>` or `/aws/<service>/<name>`. Consistent names let `SOURCE` and IAM wildcards select groups.
- **Retention by data class.** Debug and app logs 14-30 days; audit and security 1-7 years (or export to S3 with Object Lock and lifecycle to Glacier); flow logs shorter or sent to S3.
- **Centralized logging account.** Workload accounts stream via **subscription filters** or cross-account log delivery into a log archive account; use cross-account observability to query across accounts.
- **Two-tier storage.** Recent logs in CloudWatch for fast queries; long-term in **S3** (cheaper) queried with **Athena**; see [../../05-storage-and-databases/044-s3/README.md](../../05-storage-and-databases/044-s3/README.md).
- **Structured logging plus field indexes.** Index high-value fields (requestId, userId) so queries scan less.
- **Logs as a metrics source (EMF)** for high-volume apps; metrics plus context in one line ([../088-cloudwatch-metrics-and-dashboards/README.md](../088-cloudwatch-metrics-and-dashboards/README.md)).
- **Sampling and levels.** Log INFO for state changes, DEBUG only temporarily; sample noisy successes.
- **Trace linking.** Put the X-Ray or OpenTelemetry trace ID in every log line ([../091-xray-and-tracing/README.md](../091-xray-and-tracing/README.md)).

### Trade-off table: log destinations

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **CloudWatch Logs (Standard)** | Fast Insights queries, metric filters, Live Tail, alarms, deep AWS integration | Highest per-GB cost | Operational logs you query often |
| **CloudWatch Logs (Essentials, formerly IA)** | Cheaper ingestion | Fewer features (for example no `pattern`, `diff`, `unmask` commands in Insights; check others) | High-volume logs rarely queried |
| **S3 + Athena** | Cheapest storage, SQL analytics, years of retention | Not real time; query setup | Archives, compliance, analytics |
| **OpenSearch Service** | Full-text search, dashboards, relevance | Cluster operations and cost | Search-heavy log analytics, SIEM |
| **Third-party (Datadog, Splunk)** | Rich UX, cross-cloud | Cost, egress, vendor lock | Existing standard |
| **Managed Grafana + Loki / OTel backends** | Open-source ecosystems | Run and integrate yourself | Platform teams with OTel |

### HA, DR and SLA

Logs are regional and stored durably by the service. For DR, stream critical logs to another Region or S3 with replication; for audit, also send to an immutable archive. During a regional impairment you may lose live visibility there; keep an external path (for example log shipping to a secondary store). Check the CloudWatch SLA page for numbers.

### Security and IAM

- **Encrypt with a KMS key** at the log group level for sensitive data ([../../11-security/096-kms/README.md](../../11-security/096-kms/README.md)); the key policy must allow the CloudWatch Logs service.
- **Data protection policies** detect and mask PII (emails, credit card numbers, AWS secret keys) in ingested logs; `unmask` is a controlled permission.
- **Least privilege:** writers get `logs:PutLogEvents` and `CreateLogStream` on specific groups; readers get `logs:StartQuery`, `GetQueryResults`, `GetLogEvents`; restrict `logs:DeleteLogGroup` and `PutRetentionPolicy`.
- **Never log secrets** (tokens, passwords, full card numbers); treat logs as sensitive.
- **Tamper evidence:** CloudTrail records who changed retention or deleted groups ([../092-cloudtrail/README.md](../092-cloudtrail/README.md)); for legal hold export to S3 with Object Lock.
- **Cross-account sharing** via resource policies or Observability Access Manager, not shared keys.

### Networking

Workloads in private subnets reach CloudWatch Logs through a **NAT gateway** or an **interface VPC endpoint** for `logs`. At high volumes the endpoint avoids NAT data processing charges. See [../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md) and [../../03-networking-vpc/033-vpc-flow-logs-and-reachability-analyzer/README.md](../../03-networking-vpc/033-vpc-flow-logs-and-reachability-analyzer/README.md).

### Cost levers

1. **Set retention everywhere** (enforce with an AWS Config rule or an automation).
2. **Lower log verbosity;** turn off debug in production.
3. **Use the Essentials class** for logs you rarely query.
4. **Send bulk logs (flow logs, access logs) directly to S3** instead of CloudWatch.
5. **Filter before ingestion** (agent or Fluent Bit rules).
6. **Narrow Insights queries:** short time range, fewer groups, field indexes, `estimate` first.
7. **Watch dashboard refresh** rates for Insights widgets (each refresh runs a query).
8. **Find the top ingesters** using the `IncomingBytes` metric per log group in `AWS/Logs`.

### Quotas and limits to remember

Values change; check **CloudWatch Logs quotas** in the docs. Typical categories: maximum event size, maximum batch size for `PutLogEvents`, events per request, log groups per account and Region, subscription filters per group (a small number), metric filters per group, concurrent Insights queries, maximum log groups per query, and maximum query run time. Many are adjustable through Service Quotas.

### When NOT to use CloudWatch Logs

- Petabyte-scale long-term analytics: use S3 plus Athena or a data lake.
- You need advanced full-text relevance search across billions of lines: OpenSearch.
- You already standardized on a third-party platform and pay for it anyway (still keep audit logs in AWS).
- Metrics that should be numbers from the start: publish metrics directly or via EMF rather than parsing logs.

### Equivalents on other clouds

| AWS | GCP | Azure |
|---|---|---|
| CloudWatch Logs | Cloud Logging | Azure Monitor Logs (Log Analytics workspace) |
| Logs Insights | Logs Explorer / Log Analytics (SQL) | Kusto Query Language (KQL) |
| Metric filter | Log-based metrics | Log-based alerts / metrics |
| Subscription filter | Log sinks | Diagnostic settings / Event Hubs |

### Anti-patterns

- Leaving retention at "Never expire".
- Logging everything at DEBUG in production.
- Unstructured logs with no request ID.
- Logging secrets or personal data.
- Querying 90 days across 50 groups to find one request.
- Using logs as the only monitoring: no metrics, alarms or traces.
- One giant log group shared by unrelated apps (hard to secure, retain and cost-attribute).

---

## 🌍 Real-world example

**Story:** A SaaS company ran 30 microservices on ECS. CloudWatch cost jumped from about $400 to about $2,300 in one month, and on-call still took 40 minutes to trace a customer's failed payment.

**Investigation and fix:**

```mermaid
flowchart LR
  ECS[ECS services<br/>structured JSON + requestId] --> LG[Log groups per service<br/>retention 30 days]
  LG --> INS[Logs Insights<br/>field index on requestId]
  LG --> MF[Metric filters: ERROR count] --> AL[Alarms]
  LG --> FH[Subscription filter to Firehose] --> S3[(S3 archive<br/>1 year, then Glacier)]
  ALB[ALB access logs] --> S3
```

**Numbers (illustrative):**
- A Logs Insights query on the `IncomingBytes` metric per log group showed one service wrote 900 GB a month of DEBUG output. Dropping to INFO cut ingestion by about 85 percent for that group.
- ALB access logs (heavy) moved directly to S3: saved roughly $350 a month versus CloudWatch ingestion.
- Retention set to 30 days (was never): storage stabilized instead of growing.
- A shared `requestId` plus a field index let on-call run one query: `filter requestId = "r-8841" | sort @timestamp`. Triage dropped from about 40 minutes to about 4 minutes.
- Final cost about $900 per month, with better visibility.

**Reasoning:** most log cost is ingestion of low-value text; structure plus retention plus the right destination per log type controlled cost while improving debugging.

---

## 🧹 Clean up

```bash
aws logs delete-metric-filter --log-group-name /demo/app --filter-name ErrorCount --region us-east-1
aws logs delete-log-group --log-group-name /demo/app --region us-east-1
```

Also delete any export bucket, alarms and dashboard widgets you created. Remember that service-created log groups (`/aws/lambda/...`, `/aws/codebuild/...`) keep growing with "Never expire" until you delete them or set retention.

✅ Check: `aws logs describe-log-groups --log-group-name-prefix /demo --region us-east-1` returns an empty list.

---

## ⚠️ Common mistakes

1. **Never setting retention.**
2. **Logging secrets or personal data.**
3. **Unstructured logs** with no request ID.
4. **Wide, long Insights queries** that scan (and bill) far more than needed.
5. **Expecting metric filters to work on old logs.**
6. **Wrong Region or log group name** when querying.
7. **Missing `logs:*` permissions** on Lambda or ECS roles.
8. **Sending very high volume logs (flow, access) to Standard class** instead of S3 or Essentials.
9. **Relying on logs alone** for alerting instead of metrics and alarms.

---

## ✅ Check yourself

**Beginner**

1. What is the difference between a log group and a log stream?
2. What is the default retention for a new log group?
3. What does a Logs Insights `stats count(*) by bin(5m)` do?

<details><summary>Answers</summary>

1. The group holds shared settings (retention, encryption, access); a stream is the ordered sequence of events from one source.
2. Never expire (events are kept forever until you set a retention).
3. Counts matching events in 5-minute buckets, which you can chart.

</details>

**Architect**

4. Your logging bill tripled. How do you find the cause and reduce it?
5. Design logging for a multi-account organization with a 7-year audit requirement.

<details><summary>Answers</summary>

4. Look at `IncomingBytes` per log group in `AWS/Logs`, find the top writers, reduce verbosity, set retention, move high-volume vended logs to S3 or the Essentials class, filter before ingestion, and narrow Insights queries.
5. Send logs from every account through subscription filters (or native delivery) to a log-archive account, store in S3 with encryption, Object Lock and lifecycle to Glacier for 7 years, keep short retention in CloudWatch for operations, protect with SCPs, and audit with CloudTrail.

</details>

---

## 🎤 Interview questions

<details><summary>1. How does CloudWatch Logs Insights bill?</summary>

By gigabytes of log data scanned per query, so narrow time ranges, fewer log groups, filters on indexed fields and limits reduce cost.

</details>

<details><summary>2. How do you turn a log pattern into an alert?</summary>

Create a metric filter on the log group that emits a metric when the pattern appears, then create a CloudWatch alarm on that metric.

</details>

<details><summary>3. How do you ship logs from EC2 and containers?</summary>

EC2: the CloudWatch agent tails files. ECS: the `awslogs` driver or FireLens. EKS: Fluent Bit or the CloudWatch Observability add-on. Lambda: automatic.

</details>

<details><summary>4. How do you control logging cost?</summary>

Set retention, reduce verbosity, choose the right log class, send bulk logs straight to S3, filter before ingest and tune queries.

</details>

<details><summary>5. How can you stream logs to another system in near real time?</summary>

Subscription filters to Kinesis Data Streams, Firehose, Lambda or OpenSearch. For bulk archive, Firehose to S3 or an export task.

</details>

<details><summary>6. How do you protect sensitive data in logs?</summary>

Do not log it in the first place; use data protection policies to mask, KMS encryption, tight IAM on read and unmask, and short retention.

</details>

---

## 📚 Official docs

- [What is Amazon CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [Analyzing log data with Logs Insights: supported query languages](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_AnalyzeLogData_Languages.html)
- [Logs Insights QL query syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html)
- [CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)

---

## 🔗 Related topics

- Previous: [../088-cloudwatch-metrics-and-dashboards/README.md](../088-cloudwatch-metrics-and-dashboards/README.md)
- Next: [../090-cloudwatch-alarms/README.md](../090-cloudwatch-alarms/README.md)
- Related: [../091-xray-and-tracing/README.md](../091-xray-and-tracing/README.md), [../092-cloudtrail/README.md](../092-cloudtrail/README.md), [../../07-serverless-event-driven/070-lambda-basics/README.md](../../07-serverless-event-driven/070-lambda-basics/README.md), [../../03-networking-vpc/033-vpc-flow-logs-and-reachability-analyzer/README.md](../../03-networking-vpc/033-vpc-flow-logs-and-reachability-analyzer/README.md)
