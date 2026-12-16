# 074. Amazon EventBridge

> EventBridge is a serverless event router: services and apps publish events to a bus, rules match them by pattern, and matching events are delivered to targets such as Lambda, SQS or Step Functions.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free or a few cents (AWS service events on the default bus are free; custom events cost about $1 per million). Delete the lab at the end.

## 🧠 In plain English (real-world analogy)

Think of a **big city post office with a sorting room**.

- Anyone can drop a letter (an **event**) in the box. The letter says "something happened": "order 42 was placed", "an EC2 server stopped".
- The sender does not say who should read it. The sender does not even know who is interested.
- In the sorting room, clerks hold **rulebooks**: "any letter about orders over $100 goes to the fraud team", "any letter about a stopped server goes to the on-call phone".
- A clerk copies the letter and sends it to every team whose rule matches.
- If a delivery fails, the clerk tries again for a while, then puts it in a "could not deliver" tray.

| Analogy | EventBridge term |
|---|---|
| The letter | Event (a JSON document) |
| The post office box / sorting room | Event bus |
| The clerk's rulebook entry | Rule with an event pattern |
| The team receiving a copy | Target |
| "Could not deliver" tray | Dead-letter queue (DLQ) |
| A reminder that arrives at 9am daily | Scheduled rule / EventBridge Scheduler |

**Where the analogy breaks:** a real post office loses nothing and is slow. EventBridge delivers **at least once** (you may get duplicates), does **not guarantee order**, and normally delivers in well under a second.

## 🤔 Why does this exist?

- **Tight coupling hurts.** If the "orders" service calls the "email", "billing" and "analytics" services directly, adding a fourth consumer means changing the orders code.
- **AWS itself produces thousands of facts** ("instance terminated", "S3 object created", "GuardDuty finding"). You want to react to them without polling.
- **Polling wastes money.** A cron job asking "did anything change?" every minute is slow and costly.
- **SaaS and partners** (Zendesk, Datadog, Shopify and others) also produce events you want inside AWS.
- **Teams need independence.** A producer team and a consumer team should be able to change on their own schedule, agreeing only on the event shape.

EventBridge gives you a managed **publish/subscribe router with content-based filtering**. You pay per event and run no servers.

## ⚡ In one minute

- An **event** is a small JSON document that says something happened.
- An **event bus** receives events. Every account has a **default bus** that already receives events from AWS services for free.
- A **rule** holds an **event pattern** (a filter). Matching events go to up to **5 targets** per rule (classic bus limit, check the quotas page).
- Targets include Lambda, SQS, SNS, Step Functions, Kinesis, API destinations (any HTTPS endpoint), another bus (even in another account or Region) and many more.
- Delivery is **at least once**. Make consumers **idempotent** (safe to run twice).
- Failed deliveries are retried (default up to 24 hours and 185 attempts). Add a **DLQ** to keep what still fails.
- EventBridge also does **Scheduler** (cron and one-time jobs at scale), **Pipes** (point-to-point source to target with filtering and enrichment), **Archive and Replay** and a **Schema registry**.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Event | JSON saying "this happened". Has `source`, `detail-type`, `detail`, `time`, `id`. |
| Event bus | The channel events are sent to. `default`, custom, or partner bus. |
| Rule | A filter plus one or more targets, attached to a bus. |
| Event pattern | JSON that describes which events match. |
| Target | Where a matching event is sent. |
| Input transformer | Reshapes the event before delivery to the target. |
| Pub/sub | Publish/subscribe: producers publish, subscribers listen, neither knows the other. |
| Idempotent | Running the same thing twice gives the same result as once. |
| DLQ | Dead-letter queue (an SQS queue) that holds events that could not be delivered. |
| Archive / Replay | Store events and send them again later. |
| Scheduler | Separate EventBridge feature for cron and one-time schedules. |
| Pipe | Connects one source (SQS, Kinesis, DynamoDB stream) to one target with optional filter and enrichment. |
| API destination | A target that calls any HTTPS endpoint, with auth handled for you. |
| Schema registry | Stores event structure so developers can generate code bindings. |

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

1. A **producer** sends a JSON event to a bus (`PutEvents` API). AWS services do this for you on the default bus.
2. EventBridge stores the event durably in several Availability Zones, then evaluates **every rule on that bus** against the event.
3. For each matching rule, EventBridge makes a copy per target and calls the target. It uses a **resource policy** or an **IAM role** you gave the rule.
4. If the target is unavailable or throttles, EventBridge **retries with backoff**.
5. If all retries fail, the event goes to the DLQ (if configured) or is dropped.

Why designed this way: producers stay simple (one `PutEvents` call), consumers stay independent, and the router scales without you managing partitions or servers.

```mermaid
flowchart LR
    A["Order service"] -->|PutEvents| B["Event bus"]
    S["AWS services (EC2, S3, GuardDuty)"] --> B
    B --> R1["Rule: OrderPlaced"]
    B --> R2["Rule: EC2 stopped"]
    R1 --> T1["Lambda: send email"]
    R1 --> T2["SQS: billing queue"]
    R2 --> T3["SNS: page on-call"]
    R1 -.failed.-> D["SQS DLQ"]
```

### Anatomy of an event

```json
{
  "version": "0",
  "id": "6a7e8feb-b491-4cf7-a9f1-bf3703467718",
  "detail-type": "OrderPlaced",
  "source": "com.myshop.orders",
  "account": "123456789012",
  "time": "2026-12-16T10:15:30Z",
  "region": "us-east-1",
  "resources": [],
  "detail": { "orderId": "42", "amount": 250, "country": "DE" }
}
```

- `source` and `detail-type` say **what kind** of event it is. Custom sources must not start with `aws.`.
- `detail` is **your data**. Keep it small. The whole event is limited to **1 MB** per `PutEvents` request (check current quotas).

### Event patterns (the filter language)

A pattern is JSON that mirrors the event. Every field you list must match.

```json
{
  "source": ["com.myshop.orders"],
  "detail-type": ["OrderPlaced"],
  "detail": { "amount": [{ "numeric": [">", 100] }] }
}
```

| Operator | Example | Meaning |
|---|---|---|
| Exact match | `"country": ["DE","FR"]` | Value is DE or FR (OR inside a list) |
| prefix | `{"prefix": "eu-"}` | Starts with |
| anything-but | `{"anything-but": ["TEST"]}` | Not that value |
| numeric | `{"numeric": [">", 100, "<=", 500]}` | Number range |
| exists | `{"exists": false}` | Field missing |
| wildcard | `{"wildcard": "*.pdf"}` | Wildcard match (limited number of rules per bus may use it) |

Different fields combine with AND. Values in one list combine with OR.

### Buses

| Bus | What it is |
|---|---|
| Default bus | One per account per Region. Receives AWS service events for free. |
| Custom bus | You create it for your own app events. Can have its own access policy. |
| Partner bus | Receives events from SaaS partners. |

Note: AWS has been introducing a newer "Custom Event Bus" generation beside the classic rules-and-targets bus. This module teaches the classic rules model, which is what most accounts use today. Check the EventBridge docs for the newer bus.

### First hands-on lab (cost: about $0)

Region: **us-east-1** for all examples.

**Goal:** when a custom event is sent, a rule logs it into CloudWatch Logs.

**Console steps**
1. Open **EventBridge** > **Rules** > **Create rule**.
2. Name `my-orders-rule`, bus `default`, rule type **Rule with an event pattern**.
3. Event source **Other**. Paste the pattern with `"source": ["com.myshop.orders"]`.
4. Target: **CloudWatch log group** `/aws/events/my-orders`. Create.
5. Open **Event buses** > **Send events**, source `com.myshop.orders`, detail-type `OrderPlaced`, detail `{"orderId":"42","amount":250}`.

**CLI**

```bash
aws logs create-log-group --log-group-name /aws/events/my-orders --region us-east-1

aws events put-rule --name my-orders-rule --region us-east-1 \
  --event-pattern '{"source":["com.myshop.orders"],"detail-type":["OrderPlaced"]}'

# EventBridge needs permission to write to the log group (a resource policy).
# The Console adds it for you; with the CLI use "aws logs put-resource-policy".

aws events put-targets --rule my-orders-rule --region us-east-1 \
  --targets "Id"="1","Arn"="arn:aws:logs:us-east-1:123456789012:log-group:/aws/events/my-orders"

aws events put-events --region us-east-1 --entries \
  '[{"Source":"com.myshop.orders","DetailType":"OrderPlaced","Detail":"{\"orderId\":\"42\",\"amount\":250}"}]'
```

✅ **You should see:** `put-events` prints `"FailedEntryCount": 0` and an `EventId`. A log stream appears in `/aws/events/my-orders` holding the full event JSON within seconds.

**What just happened?** Your `PutEvents` call put an event on the default bus. EventBridge compared it to your rule's pattern, it matched, and the service wrote a copy into the log group. Nothing polled anything.

**Common first error:** `FailedEntryCount: 1` with `ErrorCode: InvalidArgument` often means `Detail` was not valid JSON (unescaped quotes).

## 🟡 Level 2 - Practitioner: using it for real

### Delivery semantics you must understand

| Topic | Behavior |
|---|---|
| Delivery | At least once. Duplicates possible. |
| Ordering | Not guaranteed. |
| Retry policy | Default: retry up to 24 hours (`MaximumEventAgeInSeconds` 86400) and 185 attempts, with exponential backoff and jitter. Tunable per target. |
| Throttling | If a target throttles, EventBridge keeps retrying within the policy. |
| DLQ | Per-target SQS queue. Events that exhaust retries or hit non-retriable errors land here with error metadata. |
| Latency | Typically well under a second but not a hard guarantee. |
| Fan-out | One event can match many rules and many targets. |

Because of at-least-once delivery, your consumer should deduplicate on the event `id` (or a business key such as `orderId`) or be naturally idempotent. Powertools for AWS Lambda has an idempotency helper.

### Targets and permissions

Two ways EventBridge is allowed to call a target:

| Target type | Permission model |
|---|---|
| Lambda, SQS, SNS, CloudWatch Logs, another event bus (resource policy supported) | **Resource-based policy** on the target |
| Step Functions, Kinesis, ECS tasks, API destinations, Firehose and others | **IAM role** you give the rule (`RoleArn`) that EventBridge assumes |

A typical Lambda permission:

```bash
aws lambda add-permission --function-name my-fn --statement-id evb-orders \
  --action lambda:InvokeFunction --principal events.amazonaws.com \
  --source-arn arn:aws:events:us-east-1:123456789012:rule/my-orders-rule
```

If you forget this, the rule matches but the target is never invoked. Check the `FailedInvocations` metric.

### Input transformers

You can send only part of the event, or reshape it:

```json
{
  "InputPathsMap": { "id": "$.detail.orderId", "amt": "$.detail.amount" },
  "InputTemplate": "{\"order\": <id>, \"total\": <amt>}"
}
```

This keeps targets simple (a queue gets only what it needs).

### Scenario 1: react to AWS events (no code to emit them)

Stop an alarm storm: alert when an EC2 instance changes to `stopped`.

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": { "state": ["stopped"] }
}
```

Target: SNS topic [076-sns](../076-sns/README.md) that emails the team. This is free on the default bus (you pay for the SNS delivery only).

### Scenario 2: fan-out with filtering

The orders service emits `OrderPlaced`. Three rules on a custom bus `shop-bus`:

| Rule | Pattern | Target |
|---|---|---|
| `big-orders` | `amount > 1000` | Lambda (fraud check) |
| `eu-orders` | `country` in EU list | SQS (EU warehouse) |
| `all-orders` | any `OrderPlaced` | Kinesis / analytics queue |

The orders service knows none of them. Adding a fourth consumer is a new rule only.

```bash
aws events create-event-bus --name shop-bus --region us-east-1
aws events put-rule --name big-orders --event-bus-name shop-bus --region us-east-1 \
  --event-pattern '{"detail-type":["OrderPlaced"],"detail":{"amount":[{"numeric":[">",1000]}]}}'
```

### Scenario 3: cross-account and cross-Region routing

- Target of a rule can be **another event bus** in a different account or Region. The destination bus needs a **resource policy** allowing `events:PutEvents` from the source account (or your AWS Organization).
- Common pattern: every workload account forwards security events to a central "platform" bus.

```bash
aws events put-permission --event-bus-name shop-bus --region us-east-1 \
  --action events:PutEvents --principal 111122223333 --statement-id allow-prod
```

### Scheduler (cron and one-time jobs)

**EventBridge Scheduler** is a separate feature built for schedules. Prefer it over the old "scheduled rule" for new work.

| Feature | Scheduler | Old scheduled rule |
|---|---|---|
| Scale | Millions of schedules | Limited by rules quota |
| One-time schedules | Yes (`at(2026-12-31T23:00:00)`) | No |
| Time zones | Yes | UTC only |
| Retry and DLQ | Yes | Limited |
| Targets | 270+ services via universal targets | Rule targets |

```bash
aws scheduler create-schedule --name nightly-report --region us-east-1 \
  --schedule-expression "cron(0 2 * * ? *)" --schedule-expression-timezone "UTC" \
  --flexible-time-window Mode=OFF \
  --target '{"Arn":"arn:aws:lambda:us-east-1:123456789012:function:report","RoleArn":"arn:aws:iam::123456789012:role/scheduler-role"}'
```

Cron fields: minute, hour, day-of-month, month, day-of-week, year. One of day-of-month or day-of-week must be `?`.

### Pipes

A **pipe** wires a source (SQS, Kinesis, DynamoDB Streams, Kafka and more) to a target, with optional **filter**, **enrichment** (Lambda, API Gateway, Step Functions) and **transform**. Use it when you have one source and one target and want less glue code than a polling Lambda. It is not a bus: there is no fan-out.

### Archive and Replay

- Turn on an **archive** on a bus with a pattern. Events are stored (set retention or keep forever).
- A **replay** re-sends archived events from a time range to the bus. Great for fixing a consumer bug or loading a new consumer with history.
- Replayed events carry a `replay-name` field. Make sure your consumers can handle old events and do not send real emails twice.

### Schema registry

EventBridge can **discover** schemas from events on a bus. Developers download code bindings (Java, Python, TypeScript) so they build events with typed classes. Good for agreeing a contract between teams.

### Pricing model

| You pay for | Notes |
|---|---|
| Custom events published | About $1.00 per million (check the pricing page; one event is each 64 KB chunk) |
| AWS service events on the default bus | **Free** |
| Cross-account / cross-Region event delivery | Charged per event to the target bus |
| Archive | Per GB processed, plus storage |
| Replay | Per event replayed |
| Scheduler | Per million invocations, with a free monthly allowance |
| Pipes | Per million requests after filtering |
| API destinations | Per million invocations |
| Schema discovery | Free allowance then per million ingested events |

Levers: filter at the rule so targets do less; do not publish huge events; send only needed data.

### Monitoring and troubleshooting

CloudWatch metrics (namespace `AWS/Events`) per rule: `Invocations`, `FailedInvocations`, `TriggeredRules`, `MatchedEvents`, `ThrottledRules`, `DeadLetterInvocations`, `InvocationsFailedToBeSentToDlq`.

| Symptom | Likely cause | Fix |
|---|---|---|
| Rule never fires | Pattern too strict, or sent to wrong bus | Use the Console **Event pattern tester**. Check `source` and `detail-type` spelling and bus name. |
| Rule matches, target silent | Missing permission | Add Lambda resource policy or rule IAM role. Check `FailedInvocations`. |
| `AccessDenied` on put-events | IAM lacks `events:PutEvents` or bus policy | Fix identity or bus resource policy. |
| Events arrive twice | At-least-once delivery | Make consumers idempotent. |
| Target throttled | Lambda concurrency or SQS limits | Raise limits; put SQS between bus and consumer. |
| `ValidationException` pattern | Pattern JSON invalid or operator misspelled | Validate with `aws events test-event-pattern`. |
| Cannot see why failed | No DLQ | Add a DLQ per target and alarm on its depth. |

```bash
aws events test-event-pattern --region us-east-1 \
  --event-pattern file://pattern.json --event file://event.json
```

## 🔴 Level 3 - Architect: designing with it

### Design patterns

| Pattern | Idea |
|---|---|
| **Fan-out** | One event, many independent consumers via rules. |
| **Event-carried state vs notification** | "thin" events (only ID, consumer calls back) vs "fat" events (data inside, no callback). Thin is smaller and safer; fat reduces coupling and API load. |
| **Choreography** | Each service reacts to events and emits new ones. No central brain. See [078-event-driven-architectures](../078-event-driven-architectures/README.md). |
| **Orchestration** | A coordinator (Step Functions, [073-step-functions](../073-step-functions/README.md)) controls the flow. EventBridge triggers it. |
| **Central bus per domain, hub bus per org** | Domain buses publish; a hub receives cross-account events for audit and security. |
| **Buffer behind the bus** | Rule target = SQS ([075-sqs](../075-sqs/README.md)), consumer pulls at its own pace. Protects slow consumers. |
| **Anti-corruption transform** | Input transformer maps a producer's shape to a consumer's shape. |

### Choosing a messaging service

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| EventBridge | Content-based filtering, 200+ AWS event sources, SaaS, schema registry, easy cross-account | Higher latency than SNS/Kinesis, lower throughput per account, at-least-once, no ordering | Routing many event types to many targets; reacting to AWS state changes |
| SNS ([076-sns](../076-sns/README.md)) | Very high throughput, low latency, mobile/SMS/email, FIFO option | Simpler filtering (attribute or payload policies), fewer targets | Broadcasting to many subscribers fast |
| SQS ([075-sqs](../075-sqs/README.md)) | Buffering, backpressure, one consumer group | Not pub/sub on its own | Decoupling producer and a worker pool |
| Kinesis ([077-kinesis-streams](../077-kinesis-streams/README.md)) | Ordered per key, replay, high volume | Shard management (provisioned), polling | Ordered analytics streams |
| Direct API call | Simple, synchronous | Tight coupling, cascading failures | You need the answer right now |

### Reliability, HA and SLA

- EventBridge is a regional service replicated across AZs. Check the SLA page for the current figure.
- **No ordering, at-least-once.** Design for duplicates, out-of-order arrival and replays.
- Use DLQs on **every** target and alarm on `DeadLetterInvocations`.
- Retry window max is 24 hours: if a target is down longer, events are lost (or in the DLQ). Alarm early.
- **Global endpoints**: EventBridge global endpoints (with a Route 53 health check) can fail over `PutEvents` to a secondary Region and replicate events back. Use for multi-Region active/passive producers.
- DR option: replicate buses cross-Region with a rule targeting a bus in another Region.

### Security and IAM

- **Producers:** IAM `events:PutEvents` on specific bus ARNs. Restrict `events:source` using a condition key where supported.
- **Bus resource policy:** limit who can put events. Use `aws:PrincipalOrgID` to allow the whole Organization.
- **Rule target roles:** least privilege, one role per target class.
- **Encryption:** events are encrypted at rest; you can use a customer managed KMS key for the bus.
- **Do not put secrets or PII in events.** Events show up in logs, DLQs and archives.
- Audit changes to rules with CloudTrail ([092-cloudtrail](../../10-observability/092-cloudtrail/README.md)).

### Networking

EventBridge is a public regional API reached over HTTPS. Use **interface VPC endpoints** (PrivateLink) so VPC workloads can call `PutEvents` without internet or NAT. API destinations call public endpoints; for private targets use a Lambda in the VPC or a private API with a Step Functions/API Gateway pattern.

### Cost levers

- Do not use custom events when an AWS service event on the default bus already exists (free).
- Filter early: a rule that matches fewer events means fewer invocations downstream.
- Avoid chatty tiny events if you can batch (up to 10 entries per `PutEvents` call on the classic bus).
- Archive only what you will replay; set retention.
- Pipes and Scheduler have their own request pricing: check before moving millions of events.

### Quotas and limits (verify; many are adjustable)

| Item | Typical value |
|---|---|
| Rules per event bus | 300 default (some Regions 100), adjustable |
| Targets per rule | 5 (fixed on classic bus) |
| Custom event buses per account | 100 (classic) |
| Event pattern size | 2,048 characters |
| PutEvents entries per request | 10 on classic bus |
| PutEvents request size | Limited in total size per request (the newer bus documents 1 MB); check the quotas page for the classic bus |
| `PutEvents` throttle | Region dependent, e.g. 10,000 per second in us-east-1 (adjustable) |
| Rules with wildcards | 30 per bus |
| Retry | up to 24 h, 185 attempts |

Check the current quotas page. A newer bus generation lists different numbers (up to 100 entries per request and 500,000 events per second).

### When NOT to use EventBridge

- You need **strict ordering** or **very high throughput** (hundreds of thousands per second per stream): use Kinesis or SQS FIFO.
- You need **a reply** (request/response): use an API.
- You need **sub-10ms latency**: use SNS or direct calls.
- Large payloads (above 1 MB): store in S3 and send the key (claim check pattern).

### Alternatives and cloud equivalents

| AWS | GCP | Azure |
|---|---|---|
| EventBridge bus and rules | Eventarc | Event Grid |
| EventBridge Scheduler | Cloud Scheduler | Logic Apps / Event Grid timers |
| SNS | Pub/Sub | Service Bus topics / Event Grid |
| EventBridge Pipes | Eventarc / Dataflow | Event Grid + Functions |

### Anti-patterns

- **Event as remote procedure call:** emitting "DoThis" commands and waiting for results. Use a queue or Step Functions.
- **One giant rule** with a catch-all pattern and logic inside Lambda. Use patterns.
- **No DLQ, no alarm.** Silent loss.
- **Secrets in `detail`.**
- **Event ping-pong loops:** a rule target emits an event that matches the same rule. Costs explode. Use distinct `source` values and test patterns.
- **Relying on ordering** across events.
- **Unversioned event shapes.** Add a `version` in `detail` and keep old fields.

## 🌍 Real-world example

**Story:** an online shop, "ShopCo", sells about 200,000 orders a day (about 2.3 per second average, peaks of 40 per second on sale days).

Before: the orders API called four internal services in sequence. A slow email service caused checkout timeouts.

After: orders API publishes one `OrderPlaced` event (about 2 KB) to the `shop-bus` bus. Rules fan out.

```mermaid
flowchart LR
    O["Orders API"] -->|OrderPlaced| B["shop-bus"]
    B -->|all orders| Q1["SQS: email"]
    B -->|amount over 1000| L["Lambda: fraud"]
    B -->|country in EU| Q2["SQS: EU warehouse"]
    B -->|all orders| K["Kinesis: analytics"]
    Q1 --> W["Email workers"]
    B -.DLQ.-> D["SQS DLQ + alarm"]
```

Numbers: 200,000 events a day is 6 million a month. At about $1 per million that is about $6 a month for the bus, plus the targets. Checkout latency dropped because the API only does one `PutEvents` call (a few ms). When the email service had a 40-minute outage, the SQS queue held the backlog and nothing was lost.

Reasoning: EventBridge for routing and filtering, SQS in front of slow consumers, DLQ everywhere, idempotent consumers keyed on `orderId`.

## 🧹 Clean up

```bash
aws events remove-targets --rule my-orders-rule --ids 1 --region us-east-1
aws events delete-rule --name my-orders-rule --region us-east-1
aws logs delete-log-group --log-group-name /aws/events/my-orders --region us-east-1
aws events delete-event-bus --name shop-bus --region us-east-1   # only if you created it
aws scheduler delete-schedule --name nightly-report --region us-east-1   # only if you created it
```

Remember: a rule must have its targets removed before it can be deleted.

## ⚠️ Common mistakes

- Forgetting the target permission (Lambda resource policy or rule role). The rule shows matches but nothing runs.
- Sending to the wrong bus, or using the wrong Region.
- Putting `detail` as a JSON object in CLI `--entries` instead of an escaped JSON string.
- No DLQ and no monitoring.
- Assuming exactly-once or ordered delivery.
- Pattern case mismatch: matching is case sensitive.
- Creating event loops.
- Using scheduled rules for millions of per-user timers (use Scheduler).
- Putting large payloads in events.

## ✅ Check yourself

1. What is the difference between an event bus and a rule?
2. Which events are free on the default bus?
3. A rule matches but your Lambda never runs. What do you check first?
4. (Architect) Orders must be processed in strict order per customer at 50,000 events per second. Is EventBridge a good fit? What do you use?
5. (Architect) Design a way to survive a 3-hour outage of one consumer without losing events.

<details><summary>Answers</summary>

1. The bus receives events. A rule sits on a bus, holds a pattern, and sends matching events to targets.
2. Events emitted by AWS services onto the default bus.
3. The Lambda resource policy allowing `events.amazonaws.com` for that rule ARN (or the rule role), then `FailedInvocations`.
4. No. EventBridge gives no ordering guarantee and throughput limits apply. Use Kinesis Data Streams with the customer ID as partition key, or SQS FIFO with message groups.
5. Rule target is an SQS queue (retention up to 14 days) with the consumer reading at its pace, plus a DLQ and alarms. Do not rely on the 24-hour retry window alone.
</details>

## 🎤 Interview questions

<details><summary>1. EventBridge vs SNS vs SQS?</summary>
SQS buffers messages for one consumer group. SNS broadcasts fast to many subscribers. EventBridge routes by content with rich filtering, AWS and SaaS sources and cross-account support, at lower throughput and higher latency than SNS.
</details>

<details><summary>2. What delivery guarantees does EventBridge give?</summary>
At-least-once, no ordering. You handle duplicates with idempotent consumers and retry/DLQ settings.
</details>

<details><summary>3. How do you share events across accounts?</summary>
Use a rule with another event bus as target, and a resource policy on the destination bus allowing `events:PutEvents` from the source account or Organization.
</details>

<details><summary>4. Scheduler vs scheduled rule?</summary>
Scheduler scales to millions of schedules, supports time zones, one-time schedules, retries and DLQs. Use it for new work.
</details>

<details><summary>5. How do you replay events after a bug?</summary>
Enable an archive on the bus, fix the consumer, start a replay for the time window. Consumers must be idempotent and aware of replays.
</details>

<details><summary>6. How do you prevent event loops?</summary>
Use distinct sources and detail-types, narrow patterns, test with `test-event-pattern`, and alarm on invocation counts.
</details>

## 📚 Official docs

- [What is Amazon EventBridge?](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [EventBridge quotas](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-quota.html)
- [Event patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html)
- [EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
- [EventBridge pricing](https://aws.amazon.com/eventbridge/pricing/)

## 🔗 Related topics

- Previous: [073-step-functions](../073-step-functions/README.md)
- Next: [075-sqs](../075-sqs/README.md)
- Related: [070-lambda-basics](../070-lambda-basics/README.md), [076-sns](../076-sns/README.md), [078-event-driven-architectures](../078-event-driven-architectures/README.md), [092-cloudtrail](../../10-observability/092-cloudtrail/README.md)
