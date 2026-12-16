# 092. CloudTrail

> CloudTrail records who did what in your AWS account (every API call from the console, CLI and SDKs), so you can audit, investigate and prove compliance.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** About $0 to a few cents (one free copy of management events; you pay only S3 storage and any extra trails or data events; delete at the end)

All examples use **us-east-1** and the fake account id `123456789012`.

---

## 🧠 In plain English (real-world analogy)

Think of the **security camera and visitor logbook** at the front door of an office building. Every time someone swipes a badge, opens a door or changes a lock, the logbook gets a line: who, when, from where, which door, and whether the door opened.

The logbook does not stop anyone. It tells you **what happened**, so after an incident you can ask: "Who unlocked the server room at 02:14?"

| Logbook analogy | CloudTrail term |
|---|---|
| A line in the logbook | An **event** (one API call) |
| Who badge-swiped | The **identity** (`userIdentity`: user, role, service) |
| Which door | The **resource** and the **API action** (`eventName`) |
| Where they came from | `sourceIPAddress` and `userAgent` |
| Door opened or denied | Success, or an `errorCode` like `AccessDenied` |
| Last 90 days at the front desk | **Event history** |
| Copying the book to a vault | A **trail** delivering to S3 |
| Tamper-evident seal on pages | **Log file integrity validation** |
| Cameras at the back doors too | **Data events** (object-level activity) |

> 💡 **Where the analogy breaks:** the logbook only records **actions through the AWS API**. It does not record what happens inside your server (commands typed on an EC2 instance) or what your application does by itself. Those need other logs.

---

## 🤔 Why does this exist?

- **"Who deleted that?"** is the most common question after an incident. Without records, nobody can say.
- **Security investigations** need a timeline of API calls, from the first suspicious login to the last data download.
- **Compliance** (PCI, SOC 2, HIPAA, ISO 27001) requires audit logs kept for a set time, protected from tampering.
- **Operational debugging**: "Why did this security group change?" or "Which pipeline modified this role?"
- **Detection**: unusual activity (a burst of `RunInstances` in a region you never use) can raise alarms.

---

## ⚡ In one minute

- **Everything you do in AWS is an API call.** The console and CLI call APIs too. CloudTrail records them as **events**.
- **Event history** is on by default in every account: a **90-day**, searchable, read-only record of **management events** in each region. Free to view.
- A **trail** delivers events to an **S3 bucket** (and optionally to CloudWatch Logs and EventBridge) for as long as you want. **One copy of ongoing management events can be delivered free**; you pay for S3 storage.
- **Management events** = control plane (create a bucket, change a role). **Data events** = data plane (read an S3 object, invoke a Lambda). Data events are **off by default** and are charged.
- **Insights events** detect unusual API call rates or error rates.
- **CloudTrail Lake** is a managed, queryable store for events (SQL queries, retention up to several years). Check the current availability and pricing before choosing it.
- Turn on **log file integrity validation** and protect the bucket from deletion.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Event** | A record of one API call or account activity |
| **Management event** | Control-plane operation (also called control plane operations): `CreateUser`, `RunInstances`, `PutBucketPolicy` |
| **Data event** | Data-plane operation on a resource: S3 `GetObject`/`PutObject`, Lambda `Invoke`, DynamoDB item operations |
| **Network activity event** | Records VPC endpoint activity (check current docs for details) |
| **Insights event** | Automatically detected unusual activity |
| **Event history** | The free 90-day view of management events |
| **Trail** | A configuration that delivers events to S3 (and more) |
| **Multi-region trail** | One trail that records all regions |
| **Organization trail** | One trail created by the management account that logs all accounts in the organization |
| **Event data store** | A CloudTrail Lake container for events |
| **Digest file** | A signed hourly summary used to prove logs were not altered |
| **Read-only / write-only** | Whether an event only reads data or changes something |
| **ARN** | Amazon Resource Name, the unique id of a resource |
| **Service-linked / role session** | Temporary identity shown in `userIdentity` when roles are assumed |

---

## 🟢 Level 1 - Beginner: the basics

### How CloudTrail works under the hood

1. You (or a program or another AWS service) call an AWS API, such as `DeleteBucket`.
2. The call reaches the AWS service endpoint. Before it runs, **IAM** decides allow or deny.
3. The service reports the call (and the result) to **CloudTrail**. This happens whether the call succeeded or was denied.
4. CloudTrail writes an **event** (a JSON record) and makes it available in **Event history** within minutes (management events).
5. If you have a **trail**, CloudTrail also batches events into **log files** (gzip JSON) and delivers them to your S3 bucket, typically within about 5 minutes. A trail can also stream to **CloudWatch Logs** and **EventBridge**.

Important: CloudTrail is **always on at the account level for event history**. A trail is what you create to keep events **longer than 90 days** and to get data events.

```mermaid
flowchart LR
    U["User, role, service"] -->|"API call"| A["AWS service"]
    A --> I["IAM allow or deny"]
    A -->|"event"| CT["CloudTrail"]
    CT --> EH["Event history<br/>90 days, free to view"]
    CT --> TR["Trail"]
    TR --> S3[("S3 bucket<br/>log files + digests")]
    TR --> CWL["CloudWatch Logs"]
    TR --> EB["EventBridge"]
```

### What an event looks like

A trimmed example of a `DeleteBucket` event:

```json
{
  "eventVersion": "1.09",
  "userIdentity": {
    "type": "IAMUser",
    "arn": "arn:aws:iam::123456789012:user/alice",
    "accountId": "123456789012",
    "userName": "alice"
  },
  "eventTime": "2026-12-15T09:14:03Z",
  "eventSource": "s3.amazonaws.com",
  "eventName": "DeleteBucket",
  "awsRegion": "us-east-1",
  "sourceIPAddress": "203.0.113.25",
  "userAgent": "aws-cli/2.x",
  "requestParameters": { "bucketName": "my-bucket-123" },
  "errorCode": "AccessDenied",
  "eventType": "AwsApiCall",
  "recipientAccountId": "123456789012"
}
```

How to read it (the "five Ws"):

| Question | Field |
|---|---|
| Who? | `userIdentity` |
| What? | `eventSource` + `eventName` |
| When? | `eventTime` |
| Where from? | `sourceIPAddress`, `userAgent`, `awsRegion` |
| On what? | `requestParameters`, `resources` |
| Did it work? | absence of `errorCode`, or the error code |

### Management events vs data events

| | Management events | Data events |
|---|---|---|
| About | Setting up and changing things | Using the data inside things |
| Examples | `CreateRole`, `StopInstances`, `PutBucketPolicy` | `GetObject`, `PutObject`, Lambda `Invoke` |
| Volume | Low to moderate | Can be huge |
| Default | **On** (event history, and first trail copy free) | **Off** (must opt in, billed per event) |
| Typical use | Security, change tracking | Data access auditing (who read this file?) |

### First hands-on: look at events and create a trail

**Cost:** event history is free. A trail delivering one copy of management events is free from CloudTrail; you pay S3 storage (tiny). Do not enable data events for this lab.

**Part 1: browse event history (Console)**

1. Open **CloudTrail**, then **Event history**.
2. Set **Lookup attributes** to **Event name**, type `ConsoleLogin`, and choose search.
3. Open an event and choose **View event** to see the JSON.

**Part 1 with the CLI**

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin \
  --max-results 5 \
  --region us-east-1
```

Event history lookups filter on **one attribute** at a time (event name, user name, resource name, event source, and so on). That is why long-term analysis uses trails plus Athena.

**Part 2: create a trail (Console)**

1. **CloudTrail**, then **Trails**, then **Create trail**. Name: `my-account-trail`.
2. **Storage location:** create a new S3 bucket (the name must be globally unique, like `my-trail-logs-123456789012`). Keep **log file validation** enabled.
3. Leave encryption default (SSE-S3) for the lab; for real work use a KMS key.
4. **Events:** leave **Management events** (Read and Write) selected. Do **not** add data events.
5. Choose **Create trail**. Make it **multi-region** (the console default for new trails).

**CLI version**

```bash
# Bucket first
aws s3api create-bucket --bucket my-trail-logs-123456789012 --region us-east-1

# The bucket needs a policy that lets CloudTrail write (the console does this for you).
# Save it to a file named trail-bucket-policy.json (see the Level 3 section for the policy), then:
aws s3api put-bucket-policy --bucket my-trail-logs-123456789012 \
  --policy file://trail-bucket-policy.json

aws cloudtrail create-trail \
  --name my-account-trail \
  --s3-bucket-name my-trail-logs-123456789012 \
  --is-multi-region-trail \
  --enable-log-file-validation \
  --region us-east-1

aws cloudtrail start-logging --name my-account-trail --region us-east-1
aws cloudtrail get-trail-status --name my-account-trail --region us-east-1
```

✅ **You should see:**

- `"IsLogging": true` in `get-trail-status`.
- After about 5 to 15 minutes, objects under `s3://my-trail-logs-123456789012/AWSLogs/123456789012/CloudTrail/us-east-1/YYYY/MM/DD/` ending in `.json.gz`.
- Digest files under a `CloudTrail-Digest` prefix about an hour later.

**What just happened?**

- Before the trail, you only had 90 days of event history in the console.
- The trail made CloudTrail copy every new event into your own S3 bucket, where you control retention. That is the standard way to keep evidence.
- Delivery is not instant. For "now" investigations use event history; for "last year" use the trail logs.

---

## 🟡 Level 2 - Practitioner: using it for real

### The three ways CloudTrail keeps events

| Way | Retention | Query | Cost shape |
|---|---|---|---|
| **Event history** | 90 days, management events only | Console/CLI lookup, one attribute filter | Free |
| **Trail to S3** | As long as you keep the files (lifecycle rules) | Athena, scripts, SIEM | First copy of management events free; S3 and extra copies/data events/insights billed |
| **CloudTrail Lake** | Up to about 7 to 10 years depending on pricing option | SQL directly in CloudTrail | Per GB ingested and retained, plus per GB scanned. Verify current availability for new customers |

### Choosing event types for a trail

| Event type | Turn on when | Watch out for |
|---|---|---|
| Management (read+write) | Always | Free first copy; each extra trail copy is billed |
| Management (write only) | You only need changes | Loses read-only calls like `GetSecretValue` visibility |
| Data events: S3 | Sensitive buckets, compliance | Volume and cost; select specific buckets or prefixes |
| Data events: Lambda | Who invoked sensitive functions | Cost per event |
| Data events: DynamoDB, KMS, others | Regulatory need | Check the supported resource types list |
| Insights | Detect anomalies in API rates or errors | Extra charge; needs baseline time |
| Network activity events | Audit VPC endpoint traffic | Newer feature; check docs |

**Advanced event selectors** let you filter precisely, for example "S3 data events only for bucket `my-sensitive-bucket` and only write events":

```bash
aws cloudtrail put-event-selectors \
  --trail-name my-account-trail \
  --advanced-event-selectors '[
    {
      "Name": "Management events",
      "FieldSelectors": [ { "Field": "eventCategory", "Equals": ["Management"] } ]
    },
    {
      "Name": "S3 writes on one bucket",
      "FieldSelectors": [
        { "Field": "eventCategory", "Equals": ["Data"] },
        { "Field": "resources.type", "Equals": ["AWS::S3::Object"] },
        { "Field": "readOnly", "Equals": ["false"] },
        { "Field": "resources.ARN", "StartsWith": ["arn:aws:s3:::my-sensitive-bucket/"] }
      ]
    }
  ]' \
  --region us-east-1
```

(Run `aws cloudtrail put-event-selectors help` to check the exact JSON shape for your CLI version.)

> Heads up from the CloudTrail docs: starting **21 December 2026**, CloudTrail will start delivering two new S3 data event types (**S3 Lifecycle events** and **S3 authentication failure events**) to trails that already log S3 data events. They are billed at normal data event rates, so review your selectors and exclude them if you do not want them.

### Mini scenario 1: who changed the security group?

1. Ask for events by resource:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=sg-0123456789abcdef0 \
  --region us-east-1 \
  --query 'Events[].{Time:EventTime,Name:EventName,User:Username}' --output table
```

2. You see `AuthorizeSecurityGroupIngress` by `deploy-role-session` at 14:02.
3. Open the event JSON: `requestParameters` shows port 22 open to `0.0.0.0/0`, and `sourceIPAddress` is your CI runner. The pipeline template had a bad default. Fix the template and revert the rule.

### Mini scenario 2: query a year of logs with Athena

Trails in S3 are JSON files. Athena (SQL on S3) can query them. The CloudTrail console has a **Create Athena table** shortcut in Event history, which builds the table for you. A typical query:

```sql
SELECT eventtime, useridentity.arn, eventname, sourceipaddress, errorcode
FROM cloudtrail_logs_my_trail_logs
WHERE eventname = 'DeleteBucket'
  AND eventtime > '2026-11-01T00:00:00Z'
ORDER BY eventtime DESC
LIMIT 50;
```

Tip: add **partition projection** or partition by date, so Athena scans only the days you need. Scanning a year of unpartitioned logs is slow and billed per TB scanned.

### Mini scenario 3: alert on root account usage

Metric filter pattern in CloudWatch Logs (needs the trail delivering to a log group):

```
{ $.userIdentity.type = "Root" && $.userIdentity.invokedBy NOT EXISTS && $.eventType != "AwsServiceEvent" }
```

Create a metric from it, then a CloudWatch alarm that notifies SNS on any occurrence. Or skip logs and use an **EventBridge rule** on the pattern `detail-type: AWS Console Sign In via CloudTrail` with `userIdentity.type: Root`. Either route works; the EventBridge route is simpler and reacts faster.

### Mini scenario 4: react automatically

An EventBridge rule on CloudTrail management events can trigger a Lambda that immediately fixes a mistake, for example re-blocking public access when `PutBucketPublicAccessBlock` is turned off. Management events on the **default event bus** are delivered by CloudTrail without needing a trail (check the current EventBridge/CloudTrail doc for which events are covered and any delay).

### Digest files and integrity validation

With validation on, CloudTrail writes an **hourly digest file** with the hash of each log file delivered that hour, signed. To check logs have not been altered:

```bash
aws cloudtrail validate-logs \
  --trail-arn arn:aws:cloudtrail:us-east-1:123456789012:trail/my-account-trail \
  --start-time 2026-12-01T00:00:00Z \
  --region us-east-1
```

It reports each file as valid, or flags missing or modified ones. Use it as part of forensics and audits.

### Integrations

| With | Why |
|---|---|
| **S3** | Long-term storage; use lifecycle rules to move to cheaper classes |
| **CloudWatch Logs** | Real-time metric filters and alarms |
| **EventBridge** | Event-driven reaction to specific API calls |
| **Athena** | SQL over trail logs |
| **AWS Config** | Config tells you what the configuration *is*; CloudTrail tells you *who changed it* |
| **GuardDuty** | Uses CloudTrail management and S3 data events as a source (you do not need to enable a trail for it) |
| **Security Hub / Detective** | Investigations built on CloudTrail data |
| **KMS** | Encrypt log files with a customer managed key; KMS calls are themselves logged |
| **Organizations** | One organization trail covers all accounts |

### Cost model

- **Event history:** free to view.
- **Management events, first copy per region:** delivered to S3 free of CloudTrail charge. You pay S3 storage and requests.
- **Additional copies of management events** (a second trail): billed per event.
- **Data events:** billed per 100,000 events (check the pricing page for the rate).
- **Insights events:** billed per 100,000 events analysed.
- **CloudTrail Lake:** billed on ingestion and storage (depends on the pricing option you pick), plus per GB scanned by queries.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Trail created but no files in S3 | Bucket policy does not allow `cloudtrail.amazonaws.com`, or logging not started | Check the policy; run `get-trail-status`, look at `LatestDeliveryError` |
| Cannot find a recent event | Delivery delay (a few minutes) | Wait; use event history |
| Event missing | It is a data event and not enabled; or a non-API activity | Enable data events for that resource type |
| Lookup shows only 90 days | That is the event history limit | Use the trail logs or CloudTrail Lake |
| Duplicate events | Both a regional and a multi-region trail, or an organization trail plus account trail | Keep one trail per purpose; extra copies are billed |
| `AccessDenied` writing logs with KMS | Key policy missing CloudTrail permission | Allow `cloudtrail.amazonaws.com` `kms:GenerateDataKey*` and `kms:DescribeKey` |
| Cannot read log files | Missing S3 or KMS permissions for the reader | Grant `s3:GetObject` and `kms:Decrypt` |
| Global service events (IAM, STS) missing | Trail not multi-region or global events turned off | Use multi-region trail with global service events included |

---

## 🔴 Level 3 - Architect: designing with it

### The landing-zone baseline

For any serious AWS setup:

1. **One organization trail**, created from the management (or delegated administrator) account, **multi-region**, covering all accounts and regions, including accounts created later.
2. Deliver to an S3 bucket in a **dedicated log archive account** that almost nobody can access.
3. **Log file validation on.** Encrypt with a **customer managed KMS key**.
4. Bucket policy denies delete, **S3 Versioning** on, and **S3 Object Lock** (compliance or governance mode) if regulation demands immutability.
5. A **lifecycle rule** to transition older logs to cheaper storage and expire them per policy (for example Standard for 90 days, then Glacier classes, delete after 7 years if required).
6. Also stream to **CloudWatch Logs** (or a SIEM) for real-time alerts.
7. Turn on **GuardDuty** and **Security Hub** for automated analysis on top.

```mermaid
flowchart TD
    subgraph ORG["AWS Organization"]
        A1["Account A"]
        A2["Account B"]
        A3["Account C"]
    end
    A1 --> OT["Organization trail<br/>multi-region"]
    A2 --> OT
    A3 --> OT
    OT --> LA[("Log archive account<br/>S3 bucket, versioning,<br/>Object Lock, KMS")]
    OT --> CW["CloudWatch Logs<br/>metric filters, alarms"]
    OT --> EB["EventBridge<br/>auto-remediation"]
    LA --> AT["Athena / SIEM / Lake"]
```

### Trade-offs table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Event history only | Free, zero setup | 90 days, management only, single-attribute search | Sandbox accounts |
| Single-account trail to S3 | Simple, cheap | Per-account effort, can be turned off by an admin of that account | One or two accounts |
| Organization trail | Central, covers new accounts, member accounts cannot remove it | Needs Organizations; careful with central bucket policy | Any multi-account setup |
| CloudTrail Lake | SQL in console, long retention, no Athena setup | Ongoing ingest cost; check availability for new customers | Teams without a data platform who want quick queries |
| Trail plus Athena | Cheap storage, flexible | You manage tables, partitions | Cost-sensitive, existing analytics skills |
| Trail plus SIEM (Splunk, OpenSearch, etc.) | Real-time detection and correlation | Licence and ingest costs | Security operations center |
| Data events on everything | Full visibility | Very high cost and volume | Rarely; target sensitive buckets only |

### Security, IAM and tamper resistance

- **Protect the trail itself.** An attacker's first move is often `StopLogging` or `DeleteTrail`. Use SCPs (service control policies from Organizations) to deny `cloudtrail:StopLogging`, `DeleteTrail`, `UpdateTrail` (except for a break-glass role).
- **Separate accounts.** The log archive account should have no workloads and tightly limited human access.
- **Bucket policy for CloudTrail** (placeholder names), allowing the service to check the ACL and write logs, scoped to your trail ARN:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AWSCloudTrailAclCheck",
      "Effect": "Allow",
      "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": "s3:GetBucketAcl",
      "Resource": "arn:aws:s3:::my-trail-logs-123456789012",
      "Condition": { "StringEquals": {
        "aws:SourceArn": "arn:aws:cloudtrail:us-east-1:123456789012:trail/my-account-trail" } }
    },
    {
      "Sid": "AWSCloudTrailWrite",
      "Effect": "Allow",
      "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::my-trail-logs-123456789012/AWSLogs/123456789012/*",
      "Condition": { "StringEquals": {
        "s3:x-amz-acl": "bucket-owner-full-control",
        "aws:SourceArn": "arn:aws:cloudtrail:us-east-1:123456789012:trail/my-account-trail" } }
    }
  ]
}
```

(The `aws:SourceArn` condition prevents the "confused deputy" problem where another account's trail could write into your bucket.)

- **Least privilege for readers.** Auditors need read-only on the bucket and `kms:Decrypt`. Nobody needs delete.
- **Sensitive content.** Events can contain request parameters such as names, ARNs, and sometimes sensitive values passed in API calls. Treat logs as sensitive. Some services redact secrets, but do not rely on it.
- **Cross-account use of the KMS key** needs both key policy and IAM permissions.

### HA, durability and SLA

- CloudTrail is a **regional service with global coverage via multi-region trails**. Event delivery to S3 inherits S3's 11-nines durability; the main risks are **delivery delays** and **misconfiguration**, not data loss.
- Delivery is "typically within about 5 minutes" of the API call; not a guarantee. Do not build real-time control loops that need guaranteed sub-minute delivery.
- For DR, replicate the log bucket cross-region (S3 Replication) to another region and, ideally, another account.
- Monitor trail health: alarm on `StopLogging`, delivery errors (`LatestDeliveryError`), and the absence of new log files.

### Multi-account and region design

- Prefer **organization trails**; member accounts see the trail but cannot modify it.
- Use a **delegated administrator** account (not the management account) for CloudTrail where supported, to keep the management account clean.
- **Global service events** (IAM, STS, CloudFront) are recorded in **us-east-1**; a multi-region trail with global events enabled captures them once. Disable global events on additional regional trails to avoid duplicate cost.
- Consider **opt-in regions** and unused regions: multi-region trails cover them, which helps detect crypto-miners spun up in forgotten regions.

### Cost levers

| Lever | Effect |
|---|---|
| Only one multi-region management trail per account (or one org trail) | Avoids paying for duplicate copies |
| Scope data events with advanced selectors (specific buckets, write-only) | Big saver; data events are the typical cost explosion |
| Lifecycle S3 logs to cheaper classes and expire per policy | Lower storage |
| Partition Athena tables / use partition projection | Pay less per query |
| Use Insights only on key trails | Avoid per-event analysis charges |
| Compare Lake ingest costs versus Athena before choosing | Lake is convenient but billed on ingest |

### Limits and facts to know

- Event history: 90 days, management events, per region, read-only/immutable.
- Trails per region per account: default quota of a handful (check the quotas page, commonly 5). Organization trails count separately for member accounts.
- Event size limit and log file formats are fixed by the service.
- CloudTrail Lake retention: up to 3,653 days (about 10 years) with the extendable one-year pricing option, or up to 2,557 days (about 7 years) with the seven-year retention pricing option.
- Data event types available are a fixed list (S3, Lambda, DynamoDB, EBS direct APIs, KMS, and many more). Check the docs for the current list.

### When NOT to use (or not alone)

- For **in-guest activity** (SSH commands, application behaviour): use OS logs, application logs, SSM Session Manager logs.
- For **network traffic details**: use VPC Flow Logs, not CloudTrail.
- For **configuration state and compliance rules**: add AWS Config.
- For **real-time blocking**: CloudTrail only observes; use IAM, SCPs, permission boundaries and preventive controls.

### Equivalents in other clouds

| AWS | GCP | Azure |
|---|---|---|
| CloudTrail | Cloud Audit Logs (Admin Activity, Data Access) | Azure Activity Log and resource diagnostic logs |
| Organization trail | Aggregated log sink at the organization | Diagnostic settings / Activity Log export at management group |
| CloudTrail Lake | Log Analytics / BigQuery log sink | Log Analytics workspace (KQL) |

### Anti-patterns

- No trail at all, relying on the 90-day event history.
- Trails in each workload account with the same admins who could delete them.
- Data events enabled "for all S3" with no budget.
- Logs in the same account and bucket as the workload, with delete permissions.
- Never running `validate-logs` or never testing that you can actually query the logs during an incident.
- Treating CloudTrail as prevention rather than detection and evidence.

---

## 🌍 Real-world example

**BlueFin Bank** (fictional) has 40 AWS accounts. An auditor asks: "Show every change to IAM policies in the last 6 months and prove the logs are intact."

Setup that made it easy:

- One **organization trail**, multi-region, delivering to a bucket in the **log-archive account** with versioning, Object Lock (governance mode) and a KMS key.
- An SCP blocks `cloudtrail:StopLogging` and `DeleteTrail` in all member accounts.
- S3 lifecycle: 90 days in Standard, then Glacier Instant Retrieval until 2 years, then deleted per policy.
- Athena table with partition projection by account, region and date.

```mermaid
flowchart LR
    M["40 accounts"] --> T["Org trail"]
    T --> B[("Log archive bucket<br/>Object Lock + KMS")]
    B --> Q["Athena queries"]
    B --> V["validate-logs digests"]
    T --> E["EventBridge rule:<br/>root login, StopLogging,<br/>policy changes"]
    E --> S["SNS to security team"]
```

Numbers: roughly 1.2 million management events per day across accounts (about 18 GB compressed per month). Query for IAM policy changes (`eventsource = 'iam.amazonaws.com'` and event names like `PutRolePolicy`, `AttachRolePolicy`, `CreatePolicyVersion`) scanned only the six relevant monthly partitions, costing under a dollar. `validate-logs` confirmed no gaps, which satisfied the auditor in a day instead of weeks. Cost: management events free from CloudTrail; storage around a few dollars per month plus KMS requests; data events limited to two sensitive buckets.

---

## 🧹 Clean up

```bash
# Stop and delete the trail
aws cloudtrail stop-logging --name my-account-trail --region us-east-1
aws cloudtrail delete-trail --name my-account-trail --region us-east-1

# Empty and delete the log bucket (this deletes the log files permanently)
aws s3 rm s3://my-trail-logs-123456789012 --recursive
aws s3api delete-bucket --bucket my-trail-logs-123456789012 --region us-east-1
```

If you enabled versioning on the bucket, list and delete versions too (use the S3 console **Empty** button). If you created an Athena table or CloudTrail Lake event data store, delete those as well (event data stores continue to bill until removed; in the console, turn off termination protection first).

---

## ⚠️ Common mistakes

1. **Relying on event history only.** 90 days vanishes fast.
2. **Single-region trails**, missing activity in other regions.
3. **Forgetting global service events** (IAM, STS) in a multi-region setup.
4. **Enabling data events broadly** and paying a surprise bill.
5. **Logs in the same account, deletable by admins.**
6. **No integrity validation**, so you cannot prove logs are untampered.
7. **Wrong bucket policy or KMS key policy**, silently stopping delivery.
8. **Duplicate trails** paying for second copies of management events.
9. **Querying unpartitioned logs** in Athena.
10. **Assuming CloudTrail records what happens inside servers.**

---

## ✅ Check yourself

**Beginner**

1. How long does CloudTrail event history keep events, and which events?
2. What is the difference between a management event and a data event?
3. What does a trail do that event history does not?

<details><summary>Answers</summary>

1. 90 days, management events only, per region.
2. Management events are control-plane actions (create, change, delete resources). Data events are actions on the data inside resources (S3 object reads/writes, Lambda invokes). Data events are off by default and billed.
3. It delivers events to your S3 bucket (and optionally CloudWatch Logs and EventBridge), so you keep them as long as you want, and it can include data events.
</details>

**Architect**

4. Design CloudTrail for a 50-account organization with a compliance requirement of 7-year tamper-proof audit logs.
5. An attacker with admin rights in one workload account tries to hide their tracks. How does your design stop them?

<details><summary>Answers</summary>

4. One multi-region organization trail with global service events, delivered to an S3 bucket in a dedicated log-archive account. Enable log file validation, KMS CMK encryption, S3 versioning and Object Lock, lifecycle to Glacier classes with 7-year retention, cross-region replication, CloudWatch Logs/EventBridge for alerting, Athena or Lake for queries, and scoped data events for sensitive buckets only.
5. The trail is organization-owned, so the member account admin cannot modify it. An SCP denies `StopLogging`/`DeleteTrail`. Logs are in another account with Object Lock and no delete permission, digests prove integrity, and alarms fire on any tampering attempt.
</details>

---

## 🎤 Interview questions

<details><summary>1. What does CloudTrail record, and what does it not?</summary>

It records AWS API activity (console, CLI, SDK, services) as events, including denied calls. It does not record in-guest OS activity, application logs, or network packet data.
</details>

<details><summary>2. How do you investigate "who deleted this resource"?</summary>

Look up the delete event by resource name or event name in event history (within 90 days) or query trail logs in S3 with Athena or Lake. Read `userIdentity`, `sourceIPAddress`, `userAgent`, and `requestParameters`. For assumed roles, follow the session's `sessionContext` back to the original identity.
</details>

<details><summary>3. How would you protect CloudTrail logs from tampering?</summary>

Organization trail, separate log-archive account, S3 versioning plus Object Lock, KMS encryption, bucket policy denying deletion, SCPs preventing `StopLogging`, log file validation, and replication to another region.
</details>

<details><summary>4. How can you be notified in near real time when someone logs in as root?</summary>

Create an EventBridge rule for the console sign-in event with `userIdentity.type = Root` and send it to SNS, or deliver the trail to CloudWatch Logs with a metric filter and alarm.
</details>

<details><summary>5. What makes CloudTrail costs grow, and how do you control them?</summary>

Data events and extra trail copies. Scope data events with advanced selectors, keep a single management trail, partition Athena tables, apply S3 lifecycle rules, and evaluate Lake ingestion versus S3 plus Athena.
</details>

<details><summary>6. CloudTrail vs AWS Config?</summary>

CloudTrail answers who did what and when (API calls). Config records what a resource's configuration was over time and whether it complies with rules. They complement each other.
</details>

---

## 📚 Official docs

- [What is AWS CloudTrail?](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [lookup-events (AWS CLI reference)](https://docs.aws.amazon.com/cli/latest/reference/cloudtrail/lookup-events.html)
- [Creating a trail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-and-update-a-trail.html)
- [AWS CloudTrail pricing](https://aws.amazon.com/cloudtrail/pricing/)

---

## 🔗 Related topics

- Previous: [091 X-Ray and tracing](../091-xray-and-tracing/README.md)
- Next: [093 AWS Config](../093-aws-config/README.md)
- Related: [089 CloudWatch Logs and Insights](../089-cloudwatch-logs-and-insights/README.md)
- Related: [096 KMS](../../11-security/096-kms/README.md)
- Related: [S3 security and encryption](../../05-storage-and-databases/047-s3-security-and-encryption/README.md)
- Related: [Accounts and organizations](../../01-aws-fundamentals/007-accounts-and-organizations/README.md)
