# 090. CloudWatch Alarms

> A CloudWatch alarm watches one metric (or a formula, or a log query) and changes state when a threshold is crossed, so it can notify you or trigger an automatic action like scaling.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** Under $0.50 (a standard alarm costs a few cents a month; delete everything at the end; check the CloudWatch pricing page)

All examples use the **us-east-1** (N. Virginia) region and the fake account id `123456789012`.

---

## 🧠 In plain English (real-world analogy)

Think of a **smoke detector with a phone line**. It does not put out fires. It just keeps checking the air. When the smoke level stays too high for long enough, it screams, and a monitoring company calls you. If the air goes clear, it goes quiet and tells you "all clear".

Some smoke detectors are also wired to a sprinkler. That is an **alarm action** that does something automatically.

| Smoke detector analogy | CloudWatch term |
|---|---|
| The air quality reading, every minute | A **metric** (for example `CPUUtilization`) |
| "Too smoky" line | The **threshold** |
| "Smoky for 3 checks out of 5" rule | **Evaluation periods** and **datapoints to alarm** |
| Quiet / screaming / sensor broken | `OK` / `ALARM` / `INSUFFICIENT_DATA` states |
| The monitoring company that phones you | An **SNS topic** (Simple Notification Service) |
| Sprinkler wired to the detector | An **alarm action** (Auto Scaling, EC2 action, Systems Manager) |
| One big panel that only rings if kitchen AND hall both detect smoke | A **composite alarm** |

> 💡 **Where the analogy breaks:** a smoke detector reads the air itself. A CloudWatch alarm reads **numbers that something else already published** to CloudWatch. If nobody publishes the number, the alarm has nothing to look at, and that is its own state (`INSUFFICIENT_DATA`).

---

## 🤔 Why does this exist?

- **Nobody watches a dashboard 24 hours a day.** You need something to look at the numbers for you and tap your shoulder.
- **Raw metrics are noisy.** One CPU spike for 60 seconds is normal. CPU at 90% for 10 minutes is a problem. Alarms let you express "for how long" and "how many times".
- **Fast reaction beats human reaction.** An alarm can add servers or restart an instance before a person wakes up.
- **Alarms connect AWS services.** Metric to alarm to SNS to email, chat or a ticket system is the standard alerting backbone on AWS.
- **Operations need a single "is it broken?" signal.** Composite alarms turn many small signals into one clean one.

---

## ⚡ In one minute

- An alarm **watches a single metric** (or a math expression on metrics) and compares it to a threshold, over a period you choose.
- It is always in one of **three states**: `OK`, `ALARM`, `INSUFFICIENT_DATA`.
- Actions fire **when the state changes** (not on every check). The Auto Scaling action is the exception: it repeats each minute while the alarm stays in the new state.
- Alarm types: **metric alarm**, **composite alarm**, plus newer **PromQL alarms** and **log alarms** (query-based).
- The usual action is **SNS**: it fans out to email, SMS, chat tools, Lambda or ticket systems.
- **Missing data handling** matters a lot. Wrong setting means false alarms or silent failures.
- You pay per alarm per month (price depends on type and resolution). Check the pricing page for exact figures.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Metric** | A time series of numbers, like CPU % every minute. Identified by namespace + name + dimensions |
| **Namespace** | A folder for metrics, like `AWS/EC2` or `AWS/Lambda` |
| **Dimension** | A label that picks one thing, like `InstanceId=i-0abc...` |
| **Period** | How long one datapoint covers, in seconds (60, 300, ...). High-resolution alarms can use 10 or 30 seconds |
| **Statistic** | How to squash many values in a period into one: Average, Sum, Maximum, Minimum, SampleCount, or a percentile like p99 |
| **Threshold** | The number you compare against |
| **Evaluation periods (N)** | How many recent periods the alarm looks at |
| **Datapoints to alarm (M)** | How many of those N must be breaching. This is the "M out of N" rule |
| **Alarm action** | What happens on a state change |
| **SNS (Simple Notification Service)** | A topic you publish to; subscribers (email, Lambda, HTTPS, SQS) all receive the message |
| **Treat missing data** | How the alarm treats periods with no datapoint: `missing`, `notBreaching`, `breaching`, `ignore` |
| **Composite alarm** | An alarm whose rule combines other alarms with AND / OR / NOT |
| **Anomaly detection** | A machine-learned expected band; the alarm fires when the metric leaves the band |
| **EventBridge** | Event bus; CloudWatch publishes alarm state-change events there too |

---

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

Services like EC2, Lambda and RDS push numbers to CloudWatch automatically. Your own code can push **custom metrics** too. CloudWatch stores each number with a timestamp.

An alarm is a small stored rule. CloudWatch **evaluates it on a schedule** (about every period, or every 10-30 seconds for high-resolution alarms). Each evaluation does this:

1. Take the last **N periods** of the metric (after applying the statistic).
2. Count how many datapoints are **breaching** (on the wrong side of the threshold).
3. If **M or more** are breaching, the alarm is `ALARM`.
4. If there are not enough datapoints to decide, apply your **missing data** rule. If that leaves it undecided, the state is `INSUFFICIENT_DATA`.
5. Otherwise the state is `OK`.
6. If the state **changed** since last time, run the actions for the new state.

```mermaid
flowchart LR
    S["AWS service or<br/>your app"] -->|"publishes numbers"| M["CloudWatch metric"]
    M --> A["Alarm rule<br/>threshold, M of N"]
    A -->|"OK to ALARM"| SNS["SNS topic"]
    A -->|"ALARM"| AS["Auto Scaling policy"]
    A -.->|"state change event"| EB["EventBridge"]
    SNS --> E["Email / SMS"]
    SNS --> L["Lambda / chat / ticket"]
```

### Why "M out of N" exists

Cloud metrics are bumpy. A single spike should not wake someone at 3 am. With **3 out of 5**, the alarm needs three breaching datapoints within the last five. A real, ongoing problem trips it. A single blip does not.

| Setting | Meaning | Good for |
|---|---|---|
| 1 out of 1 | Fire at the first bad datapoint | Critical errors, very rare events |
| 3 out of 3 | Must be bad three times in a row | Calm, stable metrics |
| 3 out of 5 | Bad three times within five | Bumpy metrics like CPU or latency |

### The three states

| State | Meaning |
|---|---|
| `OK` | The metric is within the threshold |
| `ALARM` | The metric breached the threshold per your M-of-N rule |
| `INSUFFICIENT_DATA` | Not enough data yet (new alarm), or the metric stopped reporting |

An alarm **only runs actions on a state change.** If it sits in `ALARM` for two hours you get one email, not 120. (Auto Scaling actions are the exception; they repeat once per minute while the alarm stays in that state.)

### What an alarm can do

| Action type | Example |
|---|---|
| Notify | Publish to an SNS topic |
| EC2 action | Stop, terminate, reboot, or recover an instance |
| Auto Scaling | Run a scaling policy to add or remove instances |
| Systems Manager | Create an OpsItem or an incident |
| Investigation | Start a CloudWatch investigation |

Composite alarms can notify and create OpsItems or incidents, but they **cannot** run EC2 or Auto Scaling actions.

### First hands-on: alarm on an EC2 instance CPU with an email

**Cost:** pennies. You need one running instance to test with, or you can use the "set state" trick below instead. A `t3.micro` or `t2.micro` is usually in the free tier or costs about a cent per hour (check the pricing page).

**Console steps**

1. Open the **CloudWatch** console in **us-east-1**. Left menu: **Alarms**, then **All alarms**, then **Create alarm**.
2. Choose **Select metric**. Go to **EC2**, then **Per-Instance Metrics**. Tick `CPUUtilization` for your instance. Choose **Select metric**.
3. **Statistic:** Average. **Period:** 5 minutes.
4. **Conditions:** Static, **Greater than**, threshold **80**.
5. **Additional configuration:** datapoints to alarm **2 out of 3**. Missing data: **Treat missing data as missing**.
6. Choose **Next**. Under **Notification**, pick **Create new topic**, name it `my-alerts`, enter your email, choose **Create topic**.
7. Name the alarm `my-ec2-high-cpu`, choose **Next**, then **Create alarm**.
8. Open your email and **confirm the subscription**. SNS will not send anything until you click the link.

**The same thing with the AWS CLI**

```bash
# 1. Create the topic and subscribe your email
aws sns create-topic --name my-alerts --region us-east-1
# returns: { "TopicArn": "arn:aws:sns:us-east-1:123456789012:my-alerts" }

aws sns subscribe \
  --topic-arn arn:aws:sns:us-east-1:123456789012:my-alerts \
  --protocol email \
  --notification-endpoint you@example.com \
  --region us-east-1

# 2. Create the alarm
aws cloudwatch put-metric-alarm \
  --alarm-name my-ec2-high-cpu \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-0123456789abcdef0 \
  --statistic Average \
  --period 300 \
  --evaluation-periods 3 \
  --datapoints-to-alarm 2 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data missing \
  --alarm-actions arn:aws:sns:us-east-1:123456789012:my-alerts \
  --ok-actions arn:aws:sns:us-east-1:123456789012:my-alerts \
  --region us-east-1
```

**Test it without burning CPU.** You can force a state temporarily:

```bash
aws cloudwatch set-alarm-state \
  --alarm-name my-ec2-high-cpu \
  --state-value ALARM \
  --state-reason "Testing the notification path" \
  --region us-east-1
```

✅ **You should see:**

- The alarm appears in **All alarms**, first as `INSUFFICIENT_DATA`, then `OK` after a few minutes.
- After `set-alarm-state`, the state flips to `ALARM` and you get an email with the reason text.
- A few moments later the next real evaluation moves it back to `OK` (the forced change only lasts until the next comparison).

**What just happened?**

- You created a stored rule. CloudWatch evaluates it by itself, no server of yours involved.
- The state change triggered an SNS publish. SNS delivered to every subscriber of the topic.
- `set-alarm-state` is a safe way to test the **notification path** (SNS, email, Lambda) without causing a real incident.

---

## 🟡 Level 2 - Practitioner: using it for real

### Alarm types in depth

| Type | Watches | Typical use |
|---|---|---|
| **Metric alarm (static)** | One metric or math expression vs a fixed threshold | CPU above 80, errors above 5 |
| **Metric alarm (anomaly detection)** | One metric vs a learned expected band | Traffic that has daily/weekly patterns |
| **Metrics Insights alarm** | A query across many metrics, can use resource tags | "Any Lambda in env=prod with errors" |
| **Composite alarm** | A rule over other alarms | Cut noise, "page only if both are bad" |
| **PromQL alarm** | A PromQL instant query on metrics sent via the CloudWatch OTLP endpoint | Teams already using Prometheus queries |
| **Log alarm** | A scheduled CloudWatch Logs Insights query result | Patterns in logs without building a metric filter |

> 📝 PromQL and log alarms are newer additions. Check the current CloudWatch alarms documentation for regions and pricing before relying on them.

### How a datapoint is built (the part people miss)

Metric data arrives as many small values. CloudWatch groups them into **periods** and applies your **statistic**. So "Average over 5 minutes" is not the latest value. It is the average of everything in that 5-minute bucket.

- **Period must match how often data arrives.** A custom metric published every 5 minutes with a 1-minute alarm period leaves four empty periods in five. The alarm sees "missing" most of the time.
- **Statistic changes meaning.** Use `Maximum` to catch spikes, `Average` to catch sustained load, `p99` for tail latency.
- **Maximum evaluation window:** period times evaluation periods can be at most one day for periods under one hour, and seven days for periods of one hour or more.

### Missing data: the four choices

| Setting | State when data is missing | Choose when |
|---|---|---|
| `missing` (default) | Alarm keeps its current state; moves to `INSUFFICIENT_DATA` after enough empty periods | Metrics that report steadily |
| `notBreaching` | Missing counts as good | Metrics that only exist when something happens (error counts) |
| `breaching` | Missing counts as bad | "No heartbeat means broken" |
| `ignore` | Keep the current state | Sparse, optional data |

Real example: `AWS/Lambda Errors` only reports when the function runs. If nobody calls it, there is no data. Using `breaching` would page you at night for a quiet function. Use `notBreaching`.

The opposite: a heartbeat job that publishes `HeartbeatOK=1` every minute. If the job dies, data stops. Here `breaching` is exactly right, because silence means failure.

### Mini scenario 1: web error rate with metric math

You have an Application Load Balancer. You care about the **percentage** of 5xx errors, not the count.

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name my-alb-5xx-rate \
  --evaluation-periods 5 \
  --datapoints-to-alarm 3 \
  --threshold 2 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:us-east-1:123456789012:my-alerts \
  --metrics '[
    {"Id":"e1","Expression":"100 * m1 / m2","Label":"5xx percent","ReturnData":true},
    {"Id":"m1","ReturnData":false,"MetricStat":{"Metric":{"Namespace":"AWS/ApplicationELB","MetricName":"HTTPCode_Target_5XX_Count","Dimensions":[{"Name":"LoadBalancer","Value":"app/my-alb/50dc6c495c0c9188"}]},"Period":60,"Stat":"Sum"}},
    {"Id":"m2","ReturnData":false,"MetricStat":{"Metric":{"Namespace":"AWS/ApplicationELB","MetricName":"RequestCount","Dimensions":[{"Name":"LoadBalancer","Value":"app/my-alb/50dc6c495c0c9188"}]},"Period":60,"Stat":"Sum"}}
  ]' \
  --region us-east-1
```

Why a percentage: 20 errors out of 100 requests is a disaster. 20 errors out of 2 million is background noise. Math expressions handle that. Note that only the expression has `ReturnData: true`; the alarm evaluates that one.

### Mini scenario 2: scale an Auto Scaling group

For scaling, prefer **target tracking** policies, which create and manage their own alarms. Use manual alarms with **step scaling** when you need different reactions to different severity.

```bash
# Policy first (returns a PolicyARN), then attach it to the alarm
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name my-asg \
  --policy-name scale-out-by-2 \
  --policy-type StepScaling \
  --adjustment-type ChangeInCapacity \
  --step-adjustments MetricIntervalLowerBound=0,ScalingAdjustment=2

aws cloudwatch put-metric-alarm \
  --alarm-name my-asg-cpu-high \
  --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=AutoScalingGroupName,Value=my-asg \
  --statistic Average --period 60 --evaluation-periods 3 \
  --threshold 70 --comparison-operator GreaterThanThreshold \
  --alarm-actions arn:aws:autoscaling:us-east-1:123456789012:scalingPolicy:EXAMPLE-POLICY-ID:autoScalingGroupName/my-asg:policyName/scale-out-by-2
```

Because Auto Scaling actions repeat each minute while the alarm stays in `ALARM`, the group keeps stepping up until the alarm clears (subject to cooldowns and warm-up settings).

### Mini scenario 3: composite alarm to cut noise

Two metric alarms: `api-high-latency` and `api-high-errors`. Latency alone can be a slow query. Errors alone can be a bad deploy that is already rolling back. You want to page only when **both** are bad.

```bash
aws cloudwatch put-composite-alarm \
  --alarm-name my-api-degraded \
  --alarm-rule 'ALARM("api-high-latency") AND ALARM("api-high-errors")' \
  --alarm-actions arn:aws:sns:us-east-1:123456789012:my-pager \
  --region us-east-1
```

Pattern: keep the child alarms **without** actions (so they do not page), and put actions only on the composite. Rules can use `AND`, `OR`, `NOT`, `ALARM()`, `OK()`, `INSUFFICIENT_DATA()`, and `TRUE`/`FALSE`. You can nest composite alarms. Cross-account composite alarms are not supported.

### Anomaly detection

For metrics with daily or weekly rhythm (website traffic, orders), a fixed threshold is wrong half the day. With anomaly detection, CloudWatch trains a model on past data and draws a band. You alarm when the value goes **above, below, or outside** the band. It needs some history to learn from, so it is weak on brand new metrics.

In the console: create alarm, choose **Anomaly detection** as the condition. The band width is set by a number of standard deviations; wider means fewer alarms.

### Integrations

| With | How |
|---|---|
| **SNS** | Standard notification target; email, SMS, HTTPS, Lambda, SQS |
| **Chat tools** | Use **AWS Chatbot / Amazon Q Developer in chat applications** subscribed to the SNS topic (check current naming), or a Lambda that posts to a webhook |
| **EventBridge** | Alarm state changes are events. Route them to Lambda, Step Functions, ticketing |
| **Auto Scaling** | Step and simple scaling policies are alarm actions |
| **EC2 actions** | Stop, terminate, reboot or recover an instance on a status-check alarm |
| **Systems Manager** | Create OpsItems or incidents (Incident Manager) |
| **Dashboards** | Add alarms as widgets; red = `ALARM`, grey = `INSUFFICIENT_DATA` |
| **CloudFormation** | `AWS::CloudWatch::Alarm` and `AWS::CloudWatch::CompositeAlarm` |

### Cost model

You pay **per alarm per month**. The rate depends on the type: standard resolution (60 s or longer) is cheapest, high-resolution (10 or 30 s) costs more, and alarms on metric math or Metrics Insights queries cost more than simple ones. Composite alarms have their own rate. SNS and any custom metrics you create are billed separately. The free tier historically included a small number of standard alarms; check the free tier and pricing pages for the current offer.

Levers: delete alarms for resources that no longer exist; do not create high-resolution alarms unless you need sub-minute reaction; use composites to reduce the number of paging alarms (but they still cost per alarm).

### Monitoring the alarms themselves

- Alarm **history** is kept for 30 days (`describe-alarm-history`).
- `aws cloudwatch describe-alarms --state-value ALARM` lists all alarms currently firing.
- Alarm state changes publish events to EventBridge, so you can alert on "alarm stuck in INSUFFICIENT_DATA".
- CloudWatch does **not** validate your action targets. If the SNS topic was deleted, the alarm still changes state and the notification quietly goes nowhere. Test with `set-alarm-state` after setting up.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Alarm stuck at `INSUFFICIENT_DATA` | Wrong dimension value, wrong namespace, resource stopped, period shorter than data frequency | Open the metric in **All metrics**, copy exact dimensions; match period to publish rate |
| No email arrived | SNS subscription unconfirmed, or email in spam, or topic policy blocks CloudWatch | Check subscription status is `Confirmed`; `aws sns list-subscriptions-by-topic` |
| Flapping between OK and ALARM | Threshold near the normal value, M-of-N too small | Raise N, use 3 of 5, or add a gap between ALARM and OK actions |
| Alarm for a metric that has not been created yet | Needs **all** dimensions plus namespace and name to match exactly | Create the alarm with the full dimension set |
| Alarm fires at night for a quiet service | Missing data treated as breaching | Use `notBreaching` |
| Cross-account alarm cannot see metrics | Cross-account observability not set up | Link accounts via CloudWatch cross-account observability |
| KMS-encrypted SNS topic gets no messages | The key policy does not allow CloudWatch to use the key | Allow `cloudwatch.amazonaws.com` to `kms:Decrypt` and `kms:GenerateDataKey*` in the key policy |

---

## 🔴 Level 3 - Architect: designing with it

### Design principles

1. **Alert on symptoms, investigate causes.** Page on "users see errors" or "latency SLO burning", not on "one instance CPU is 85". Keep cause-level alarms as non-paging warnings.
2. **Every paging alarm needs an owner and a runbook.** Put the runbook URL in the alarm description.
3. **Two severities.** Page (wake someone) and ticket (look tomorrow). Use two SNS topics.
4. **Alarm on the absence of data** for things that must keep running (heartbeats, batch jobs).
5. **Alarm in code.** Define alarms in CloudFormation/CDK/Terraform alongside the resource, so alarms are created with the service and destroyed with it.

### Alarm placement patterns

| Pattern | What it is | Choose when |
|---|---|---|
| Per-resource alarms | One alarm per instance/function | Small estates, very specific resources |
| Aggregated alarms | One alarm on `AutoScalingGroupName` or ALB-level metric | Fleets; avoids alarm sprawl |
| Metrics Insights / tag-based alarms | One query alarm over many resources by tag | Dynamic fleets where resources come and go |
| SLO-based alarms (Application Signals) | Alarm on error-budget burn rate | Mature teams with defined SLOs |
| Composite "service health" alarm | Combines symptoms into one paging signal | Cut alert noise across many components |
| Synthetic + alarm | Canary success percent triggers alarm | Detect outages with zero real traffic (see the canaries topic) |

### Trade-offs table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Static threshold | Simple, predictable | Wrong for seasonal metrics | Stable metrics, hard limits (disk 90%) |
| Anomaly detection | Handles daily/weekly rhythm | Needs history; harder to explain | Traffic, orders, queue depth with patterns |
| Many small alarms | Precise | Cost and noise | Few critical resources |
| Composite alarms | Low noise, one page | Hides a single failing component if used alone | On-call paging |
| Alarm to SNS to Lambda | Flexible automation | You own and monitor the Lambda | Custom remediation |
| Alarm to EventBridge | Rich routing and filtering | Slightly more setup | Multi-target workflows, ticketing |
| Third-party paging tool via SNS | Escalation, schedules, on-call rotation | Extra vendor cost | Real on-call teams |

### HA, reliability and failure modes of alerting

- CloudWatch alarms are a **regional** service. If a region is unhealthy, alarms in that region may also be impaired. For critical systems, add an **external check** (or a canary in another region) so something outside the failing region notices.
- Alarm evaluation is not instant. Plan for a **detection delay** of period times datapoints. A 5-minute period with 3 datapoints means up to about 15 minutes before an alarm. For fast detection, use 1-minute periods and 2-3 datapoints; use high-resolution only where it pays off.
- Metric delivery has a small lag. Some metrics (for example some basic EC2 metrics) arrive at 5-minute granularity unless detailed monitoring is enabled.
- Notifications can fail silently: deleted topics, unconfirmed subscriptions, KMS key policies, email filters. **Test the chain regularly** with `set-alarm-state` in a game-day.
- Prefer **two independent notification paths** for critical alarms (for example SNS to a paging tool plus SNS to chat).

### Security and IAM

- Creating alarms needs `cloudwatch:PutMetricAlarm`. Scoping by alarm-name ARN is possible, so teams can manage only their own alarms.
- Alarm actions that touch EC2 (stop, terminate, recover) use a **service-linked role**; if the alarm was created by a user without the right permissions, the action can fail.
- The SNS topic policy must allow `cloudwatch.amazonaws.com` to publish (the console adds this for you; IaC needs it explicit).
- Encrypting SNS topics with a customer managed KMS key is good, but remember the key policy has to allow CloudWatch.
- Never put secrets in alarm descriptions; they are visible to anyone with read access.

Sample SNS topic policy fragment (placeholders):

```json
{
  "Sid": "AllowCloudWatchAlarms",
  "Effect": "Allow",
  "Principal": { "Service": "cloudwatch.amazonaws.com" },
  "Action": "sns:Publish",
  "Resource": "arn:aws:sns:us-east-1:123456789012:my-alerts",
  "Condition": {
    "ArnLike": { "aws:SourceArn": "arn:aws:cloudwatch:us-east-1:123456789012:alarm:*" },
    "StringEquals": { "aws:SourceAccount": "123456789012" }
  }
}
```

### Multi-account and multi-region

- With **cross-account observability**, a central monitoring account can see metrics from source accounts and build alarms on them (cross-account composite alarms are not supported).
- Alarms live in a single region. For multi-region apps, deploy the same alarm set to each region via StackSets or pipelines.
- In an AWS Organizations setup, keep a **security alarm baseline** (root login, unauthorized API calls, console login without MFA) deployed to every account. Those use CloudTrail logs, metric filters, then alarms (see the CloudTrail topic).

### Cost levers

| Lever | Effect |
|---|---|
| Delete orphaned alarms | Stops paying for dead resources |
| Standard resolution instead of high-resolution | Cheaper per alarm |
| Alarm on an aggregate metric instead of per instance | Fewer alarms |
| Avoid metric-math alarms where a simple metric works | Lower per-alarm price |
| Use Auto Scaling target tracking | Alarms are created and managed for you (still billed) |
| Avoid creating custom metrics only to alarm on them | Custom metrics have their own charge |

### Limits to know

- No stated limit on the number of alarms per account. API throttling still applies.
- Maximum evaluation window: 1 day for periods under 1 hour, 7 days for periods of 1 hour or more.
- Alarm history is kept 30 days.
- Alarm names: UTF-8, no control characters.
- Actions per alarm: a limited number per state (check current quotas).

### When NOT to use CloudWatch alarms alone

- You need **on-call scheduling, escalation, acknowledgement**. Add a paging tool or Systems Manager Incident Manager.
- You need **rich multi-signal correlation** across traces and logs. Use Application Signals or a full observability platform.
- You need **sub-10-second** detection. Alarms are not real time; build detection into the data path.

### Equivalents in other clouds

| AWS | GCP | Azure |
|---|---|---|
| CloudWatch alarm | Cloud Monitoring alerting policy | Azure Monitor alert rule |
| SNS topic | Notification channel / Pub/Sub | Action group |
| Composite alarm | Multi-condition alerting policy | Smart groups / multi-condition alerts |
| Anomaly detection alarm | Forecast / anomaly-based alerting | Dynamic thresholds |

### Anti-patterns

- Alarming on every metric "just in case" (alert fatigue; people start ignoring pages).
- Paging on CPU alone with no user-facing symptom.
- No `--ok-actions`, so nobody knows an incident ended.
- Leaving missing-data at default for event-style metrics.
- Alarms created by hand in the console, not in code; they drift and vanish.
- Alarm action pointing at a deleted or unconfirmed SNS topic.
- One huge shared SNS topic for everything (cannot separate severity).

---

## 🌍 Real-world example

**Shop Corner** runs an online shop on an Application Load Balancer (ALB) and an Auto Scaling group of 6 instances. Traffic peaks at 400 requests/second at lunch.

Problem: engineers were paged by 30 different CPU and memory alarms, most of them false. During a real outage a database lock caused 5xx errors for 12 minutes before anyone noticed, buried in noise.

Redesign:

```mermaid
flowchart TD
    A1["Alarm: 5xx rate over 2 percent<br/>3 of 5 minutes"] --> C["Composite: shop-degraded"]
    A2["Alarm: p99 latency over 1.5 s<br/>3 of 5 minutes"] --> C
    C -->|"ALARM"| P["SNS: pager topic"]
    W1["Alarm: CPU over 85 percent"] -->|"warning"| T["SNS: ticket topic"]
    W2["Alarm: queue age over 10 min"] -->|"warning"| T
    H["Heartbeat job<br/>missing data = breaching"] --> P
    P --> PD["Paging tool"]
    T --> CH["Team chat channel"]
```

Reasoning:

- Page only when **users are hurt** (errors AND slow). A latency blip alone no longer wakes anyone.
- CPU and queue-age alarms became **tickets**, because they are causes, not symptoms.
- A heartbeat metric with `breaching` on missing data catches silent failure of the nightly order sync.
- Result after one month: pages dropped from roughly 60 per month to about 6, and the mean time to notice a real incident dropped from ~12 minutes to ~5 (3 of 5 minute datapoints plus delivery).
- Alarm cost: about 12 alarms instead of 30, so the monthly alarm bill fell as well (a few dollars; the real win was people sleeping).

---

## 🧹 Clean up

```bash
# Delete the alarms (composite first if you created one, since it depends on others)
aws cloudwatch delete-alarms \
  --alarm-names my-ec2-high-cpu my-alb-5xx-rate my-asg-cpu-high my-api-degraded \
  --region us-east-1

# Delete the SNS subscription and topic
aws sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:us-east-1:123456789012:my-alerts --region us-east-1
aws sns unsubscribe --subscription-arn <SubscriptionArn-from-above> --region us-east-1
aws sns delete-topic \
  --topic-arn arn:aws:sns:us-east-1:123456789012:my-alerts --region us-east-1

# Stop the test instance if you launched one
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0 --region us-east-1
```

Only alarms that exist are deleted; unknown names are ignored. If a composite alarm references another alarm, delete the composite alarm first.

---

## ⚠️ Common mistakes

1. **Forgetting to confirm the SNS email subscription.** No confirmation, no email, and the alarm looks fine.
2. **Wrong missing-data setting.** `breaching` on error counts, or `missing` on heartbeats.
3. **Period shorter than the data frequency**, leaving most periods empty.
4. **Typos in dimensions**, producing a permanently empty `INSUFFICIENT_DATA` alarm.
5. **Alarming on counts, not rates**, so a busy day floods you.
6. **No OK action**, so the channel never says "resolved".
7. **Treating "state change only" as "repeat reminders"**. Alarms do not re-notify while still in `ALARM`.
8. **Setting thresholds by guess** instead of looking at a few weeks of the metric.
9. **Alarms defined by hand** and never deleted with the resource.
10. **Trusting that actions are validated.** CloudWatch does not check that your topic exists.

---

## ✅ Check yourself

**Beginner**

1. What are the three alarm states?
2. When does an alarm run its actions?
3. What does "3 out of 5" datapoints mean?

<details><summary>Answers</summary>

1. `OK`, `ALARM`, `INSUFFICIENT_DATA`.
2. When the state **changes** (Auto Scaling actions are the exception: they repeat every minute while the alarm stays in that state).
3. Out of the last five periods, at least three must be breaching before the alarm goes to `ALARM`. It filters out one-off spikes.
</details>

**Architect**

4. Your team gets paged 50 times a month and ignores most pages. How would you redesign the alarms?
5. A critical alarm never notified anyone during an outage even though it showed `ALARM`. List the places the chain can be broken and how to prevent it.

<details><summary>Answers</summary>

4. Alert on user symptoms (error rate, latency SLO) and page only on those. Move cause alarms (CPU, queue depth) to a ticket topic. Use M-of-N and composite alarms to remove noise. Give every paging alarm a runbook and an owner. Review pages monthly and delete or tune the noisy ones.
5. Deleted or unconfirmed SNS topic or subscription, SNS topic policy not allowing CloudWatch, KMS key policy blocking CloudWatch, email filters, a downstream Lambda or chat integration failing, or no alarm actions set at all. Prevent it with alarms and topics in code, a regular `set-alarm-state` game-day test, delivery-failure monitoring on SNS, and a second independent notification path.
</details>

---

## 🎤 Interview questions

<details><summary>1. Explain how a CloudWatch alarm decides its state.</summary>

It takes the last N periods of a metric, applies the statistic per period, counts how many datapoints breach the threshold, and goes to ALARM if at least M breach. Missing periods are treated per the missing-data setting. A state change triggers the configured actions.
</details>

<details><summary>2. When would you use a composite alarm?</summary>

To reduce noise by combining signals with AND/OR/NOT. For example, page only when latency AND error rate are both in ALARM. Child alarms keep no paging actions. Composites cannot run EC2 or Auto Scaling actions.
</details>

<details><summary>3. What is the difference between static and anomaly-detection alarms?</summary>

Static uses a fixed number. Anomaly detection uses a learned band that follows daily and weekly patterns, so it fits seasonal metrics, but it needs history and is less obvious to explain.
</details>

<details><summary>4. How do you alarm on a service that sometimes has no traffic?</summary>

Set treat-missing-data to `notBreaching` for event-style metrics like error counts, so silence does not look like failure. Use a separate heartbeat or synthetic check (with missing data as `breaching`) to detect that the service itself is down.
</details>

<details><summary>5. How would you manage alarms across 100 accounts?</summary>

Define a baseline alarm set in IaC (CloudFormation StackSets, Terraform, or Control Tower customizations), deploy it to every account and region, use cross-account observability for central views, and route notifications to a central topic or paging tool.
</details>

<details><summary>6. An alarm is stuck in INSUFFICIENT_DATA. What do you check?</summary>

Namespace, metric name and exact dimensions; whether the resource is running and emitting; whether the period matches the publish frequency; and the missing-data setting.
</details>

---

## 📚 Official docs

- [Using Amazon CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [put-metric-alarm (AWS CLI reference)](https://docs.aws.amazon.com/cli/latest/reference/cloudwatch/put-metric-alarm.html)
- [Configuring how alarms treat missing data](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarms-and-missing-data.html)
- [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)

---

## 🔗 Related topics

- Previous: [089 CloudWatch Logs and Insights](../089-cloudwatch-logs-and-insights/README.md)
- Next: [091 X-Ray and tracing](../091-xray-and-tracing/README.md)
- Related: [088 CloudWatch metrics and dashboards](../088-cloudwatch-metrics-and-dashboards/README.md)
- Related: [092 CloudTrail](../092-cloudtrail/README.md)
- Related: [SNS](../../07-serverless-event-driven/076-sns/README.md)
- Related: [EventBridge](../../07-serverless-event-driven/074-eventbridge/README.md)
