# 078. Event-Driven Architectures on AWS

> Event-driven architecture builds systems from small services that announce facts ("order placed") and react to facts, using EventBridge, SNS, SQS, Kinesis, Lambda and Step Functions instead of calling each other directly.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~70 min | **Cost to practice:** Free to a few cents (small lab with one bus, one queue and one function, all inside the free tier; delete after)

## 🧠 In plain English (real-world analogy)

Think of a **newsroom**.

- Old style (request/response): the editor phones each journalist: "Write this. Call me when done." If one journalist does not pick up, the editor waits. If a new journalist joins, the editor must learn their number.
- Event-driven style: when something happens (an election result), a **wire service** announces it. Each journalist, the photo desk, the web team and the TV team **react** on their own. The wire service never calls anyone.
- If the photo desk is closed for an hour, the announcement waits in their **inbox** (a queue). Nothing is lost.
- A new team can start listening tomorrow without anyone changing the wire service.

| Analogy | Event-driven term |
|---|---|
| Wire announcement "result is in" | Event (a fact about the past) |
| Editor's phone call "write this" | Command (a request to do something) |
| Wire service | Event bus / topic / stream |
| A team's inbox | Queue |
| Journalists, photo desk | Event consumers |
| A story assembled by an editor following a checklist | Orchestration (Step Functions) |
| Teams reacting independently | Choreography (EventBridge rules) |

**Where the analogy breaks:** in a newsroom, people understand a confusing announcement. Software needs a **precise, versioned event shape**, and must deal with duplicates, delays and out-of-order arrival.

## 🤔 Why does this exist?

- **Synchronous chains are fragile.** If service A calls B, which calls C, which calls D, the user waits for all four, and if D is down, A fails.
- **Coupling slows teams.** Every new consumer means changing the producer.
- **Traffic is bursty.** Instant calls push spikes straight into databases. Queues and streams smooth them.
- **Work is naturally async.** Sending email, resizing images, generating reports and syncing partners should not block a click.
- **Serverless fits.** Lambda scales per event and you pay only when events happen.
- **Auditability.** A stream of facts is a record of what happened.

## ⚡ In one minute

- An **event** is an immutable fact in the past tense ("OrderPlaced"). A **command** asks for something ("PlaceOrder"). Keep them distinct.
- The three AWS building blocks: **router** (EventBridge, SNS), **buffer** (SQS), **log** (Kinesis).
- Two coordination styles: **choreography** (services react to each other's events, no boss) and **orchestration** (Step Functions runs a defined workflow).
- Delivery is **at least once** almost everywhere. Consumers must be **idempotent**.
- Order is limited: guaranteed only within a FIFO group or a Kinesis partition key.
- The system is **eventually consistent**. Users may briefly see old data. Design the UI for it.
- Every consumer needs retries, a **DLQ**, alarms, and **tracing** with a correlation ID.
- The price you pay: harder to see the whole flow and debug. You buy loose coupling, resilience and scale.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Event | A record that something happened. Immutable. |
| Command | A request to do something. Can be rejected. |
| Producer / Consumer | Emits events / reacts to them. |
| Pub/sub | Publish/subscribe fan-out. |
| Choreography | Services react to events with no central coordinator. |
| Orchestration | A central workflow tells each step what to do and tracks state. |
| Saga | A long business transaction made of local steps with compensating actions on failure. |
| Compensation | An action that undoes an earlier step (refund the payment). |
| Idempotency | Doing it twice has the same effect as once. |
| Eventual consistency | Different parts agree after a short delay, not instantly. |
| Outbox pattern | Write the event in the same database transaction as the data, then publish from there. |
| CQRS | Command Query Responsibility Segregation: separate write model and read models. |
| Event sourcing | Store the sequence of events as the source of truth, derive state from them. |
| Poison message | A message that always fails and blocks or loops. |
| DLQ | Dead-letter queue: where failed messages go for inspection. |
| Correlation ID | An ID carried through every event of one business flow so you can trace it. |
| Backpressure | A slow consumer pushing back so producers or buffers absorb load. |
| Claim check | Put big payload in S3, send a pointer. |

## 🟢 Level 1 - Beginner: the basics

### Request/response vs event-driven

```mermaid
flowchart LR
    subgraph Sync["Synchronous chain"]
        A1["Orders"] --> B1["Billing"] --> C1["Inventory"] --> D1["Email"]
    end
    subgraph Async["Event-driven"]
        A2["Orders"] -->|OrderPlaced| BUS["Event bus"]
        BUS --> B2["Billing"]
        BUS --> C2["Inventory"]
        BUS --> D2["Email"]
    end
```

| Question | Synchronous | Event-driven |
|---|---|---|
| Caller waits for everything? | Yes | No, only for the publish |
| One slow service affects the user? | Yes | Rarely (it queues) |
| Add a new consumer | Change producer | Add a subscription |
| Debugging | Easy stack trace | Needs tracing |
| Consistency | Immediate | Eventual |
| Good for | Queries that need an answer now | Work that can happen after |

### The three building blocks

Each AWS service is one kind of tool. Choosing means matching the need.

| Need | Tool | Module |
|---|---|---|
| "Route this event to whoever cares, filter by content" | EventBridge | [074-eventbridge](../074-eventbridge/README.md) |
| "Buffer work for workers, retry, DLQ" | SQS | [075-sqs](../075-sqs/README.md) |
| "Push to many subscribers fast, or to humans" | SNS | [076-sns](../076-sns/README.md) |
| "Ordered, replayable firehose of data" | Kinesis Data Streams | [077-kinesis-streams](../077-kinesis-streams/README.md) |
| "Run code per event" | Lambda | [070-lambda-basics](../070-lambda-basics/README.md) |
| "Run a multi-step workflow with state" | Step Functions | [073-step-functions](../073-step-functions/README.md) |
| "Expose a synchronous front door" | API Gateway | [072-api-gateway](../072-api-gateway/README.md) |

### How an event travels (under the hood, end to end)

1. A user clicks "Buy". API Gateway ([072-api-gateway](../072-api-gateway/README.md)) calls a Lambda.
2. The Lambda saves the order in DynamoDB and publishes `OrderPlaced` to EventBridge. It answers the user with "order received" (HTTP 202).
3. EventBridge matches rules and fans the event out: one rule to an SQS queue for billing, another to a Step Functions workflow for fulfillment, another to SNS for email.
4. Each consumer works at its own pace. Billing may retry for minutes. Email may be delayed. The user is not waiting.
5. Each consumer publishes its own events (`PaymentCaptured`, `EmailSent`), which others may react to.

Why this works: the only synchronous part is the thing the user needs right now (saving the order). Everything else is promised "soon".

### Events vs commands

| | Event | Command |
|---|---|---|
| Name | Past tense: `OrderPlaced` | Imperative: `ChargeCard` |
| Sender knows receiver? | No | Yes, targeted |
| Can be rejected? | No, it already happened | Yes |
| Typical tool | EventBridge, SNS, Kinesis | SQS to a specific worker, direct call |

A frequent mistake is sending "commands disguised as events" ("SendEmailToCustomer"). That recreates coupling.

### First hands-on lab (cost: about $0)

One small lab: **EventBridge to SQS to Lambda**, Region **us-east-1**. You will not build a full project, just watch one event flow.

**Console steps**
1. SQS > create queue `my-work-queue` (Standard).
2. EventBridge > Rules > create `my-orders-to-queue` on the default bus with pattern `{"source":["com.myshop.orders"]}`, target = the SQS queue.
3. EventBridge > **Send events** with source `com.myshop.orders`, detail type `OrderPlaced`, detail `{"orderId":"42"}`.
4. SQS > `my-work-queue` > **Poll for messages**.

**CLI**

```bash
aws sqs create-queue --queue-name my-work-queue --region us-east-1

aws events put-rule --name my-orders-to-queue --region us-east-1 \
  --event-pattern '{"source":["com.myshop.orders"]}'

# The queue needs a policy letting events.amazonaws.com send (Console adds it automatically).
aws events put-targets --rule my-orders-to-queue --region us-east-1 \
  --targets "Id"="1","Arn"="arn:aws:sqs:us-east-1:123456789012:my-work-queue"

aws events put-events --region us-east-1 --entries \
  '[{"Source":"com.myshop.orders","DetailType":"OrderPlaced","Detail":"{\"orderId\":\"42\"}"}]'

aws sqs receive-message --queue-url https://sqs.us-east-1.amazonaws.com/123456789012/my-work-queue \
  --wait-time-seconds 10 --region us-east-1
```

✅ **You should see:** `receive-message` returns a body containing the full EventBridge envelope (`"detail-type":"OrderPlaced"`, `"detail":{"orderId":"42"}`).

**What just happened?** The producer knew nothing about the queue. EventBridge matched the pattern and delivered to the queue. Any worker can now pull at its own speed.

## 🟡 Level 2 - Practitioner: using it for real

### Choreography vs orchestration

| | Choreography | Orchestration |
|---|---|---|
| Who controls the flow? | Nobody: each service reacts | A coordinator (Step Functions) |
| Coupling | Very loose | Coordinator knows the steps |
| Visibility | Hard (flow is implicit) | Easy (execution graph) |
| Error handling | Each service, plus compensating events | Central retry, catch, compensation |
| Change the flow | Touch many services | Edit one workflow |
| Best for | Simple fan-out, independent reactions | Business processes with order, waits and failure paths |

Common mix: **choreography between domains** (Orders, Billing, Shipping publish events) and **orchestration inside a domain** (a Step Functions workflow for "fulfil order"). Use choreography for "things that happen as a result", orchestration for "steps that must go in this order".

### Idempotency (the most important habit)

Since delivery is at least once, the same event can arrive twice. Techniques:

| Technique | How |
|---|---|
| Natural idempotency | "Set status = shipped" can run twice safely |
| Dedup key | Store `eventId` in DynamoDB with a **conditional write** (`attribute_not_exists`). If it exists, skip. |
| Idempotency key in downstream API | Pass the order ID as the key (payment APIs support this) |
| FIFO dedup | SQS FIFO or SNS FIFO dedups at the **send** side within 5 minutes only |
| Powertools for AWS Lambda | Has an idempotency utility backed by DynamoDB |

```python
# conditional write sketch
table.put_item(
    Item={"pk": event_id, "ttl": expires},
    ConditionExpression="attribute_not_exists(pk)")   # raises if already processed
```

### The outbox pattern (publish reliably)

Problem: a service saves to its database and then publishes an event. If it crashes between the two, the event is lost, or the opposite (event sent, save failed).

Solution options on AWS:

| Option | How |
|---|---|
| **Outbox table** | In one DynamoDB transaction write the order and an "outbox" item. A stream (DynamoDB Streams) triggers a Lambda or an EventBridge Pipe that publishes it. |
| **DynamoDB Streams + Pipes** | Table changes are the event source. Pipe filters and sends to EventBridge. |
| **Step Functions as the unit** | Workflow persists state and calls both steps with retries. |

```mermaid
flowchart LR
    API["API Lambda"] -->|"one transaction"| DDB["DynamoDB: order + outbox"]
    DDB --> ST["DynamoDB Streams"]
    ST --> PIPE["EventBridge Pipe (filter)"]
    PIPE --> BUS["Event bus"]
```

### Retries, DLQs and poison messages

Each hop has its own failure behavior. Know it:

| Hop | On failure | Your job |
|---|---|---|
| Event bus to target | Retries up to 24 h / 185 attempts, then DLQ if set | Configure DLQ per target |
| SNS to subscriber | Long retries for SQS/Lambda, policy for HTTPS, then DLQ | Configure DLQ per subscription |
| SQS to consumer | Message returns after visibility timeout, DLQ after `maxReceiveCount` | Redrive policy, partial batch response |
| Lambda async invoke | 2 retries by default, then on-failure destination or DLQ | Set destination |
| Kinesis to Lambda | Retries blocks the shard until success or expiry | Bisect, max attempts, on-failure destination |
| Step Functions | `Retry` and `Catch` blocks per state | Define them |

Rule: **every asynchronous hop needs a DLQ or failure destination, and an alarm on it.** A silent drop is the worst bug in event-driven systems.

### Ordering

| Need | Use |
|---|---|
| No order needed | Standard SQS, SNS, EventBridge |
| Order per entity (per customer) | SQS FIFO with `MessageGroupId`, SNS FIFO, or Kinesis with partition key |
| Global order | Almost always a design smell; funnel through one shard/group and accept low throughput |
| Order not guaranteed but needed | Put a **version or timestamp** in events and have consumers ignore stale ones |

### Schema design and versioning

Treat the event as a **public contract**.

```json
{
  "detail-type": "OrderPlaced",
  "source": "com.myshop.orders",
  "detail": {
    "schemaVersion": 2,
    "eventId": "a1b2-...",
    "correlationId": "req-7788",
    "occurredAt": "2026-12-16T10:15:30Z",
    "orderId": "42",
    "customerId": "c-9",
    "total": { "amount": 250, "currency": "EUR" }
  }
}
```

- Include `eventId`, `correlationId`, `occurredAt`, `schemaVersion`.
- **Add** fields, do not rename or remove them (backward compatible). Consumers ignore unknown fields.
- Use the EventBridge **Schema Registry** to publish and discover schemas.
- **Thin vs fat events:** thin (IDs only) forces consumers to call back (coupling, load); fat (full data) is self-contained but larger and may leak data. A common middle path: carry the data consumers usually need plus the ID.

### Tracing and debugging

- Pass a **correlation ID** in every event and log it in every consumer (structured JSON logs, [089-cloudwatch-logs-and-insights](../../10-observability/089-cloudwatch-logs-and-insights/README.md)).
- AWS X-Ray / OpenTelemetry ([091-xray-and-tracing](../../10-observability/091-xray-and-tracing/README.md)) can follow traces through Lambda, SQS and SNS (trace headers propagate over SQS and SNS in many cases; EventBridge propagation needs care, so also carry your own correlation ID).
- Use EventBridge **archive and replay** and DLQ contents to reproduce a failure.
- Build an alarm for **age of oldest message** (SQS) and **iterator age** (Kinesis).

### Scenario 1: file upload processing

S3 `ObjectCreated` event to EventBridge to SQS to Lambda to DynamoDB. If Lambda fails 3 times the message goes to a DLQ, and an alarm notifies the team. Cost: pennies per thousand files.

### Scenario 2: order saga with compensation

Step Functions workflow: reserve stock, charge payment, create shipment. If payment fails, a `Catch` branch runs "release stock". Each step is a Lambda or an SDK integration; retries are configured per state. After success, the workflow publishes `OrderCompleted` for other domains to react to.

### Scenario 3: change data capture

A DynamoDB table feeds a stream, an EventBridge Pipe filters `INSERT` and `MODIFY` events and forwards them to a bus, so a search index (OpenSearch) and an analytics stream update without touching the original service.

### Pricing model

There is no price for "event-driven" itself. You pay for the services:

| Service | Main price driver |
|---|---|
| EventBridge | Custom events published (AWS service events free) |
| SNS | Publishes; deliveries to SQS/Lambda free |
| SQS | Requests (1M free monthly) |
| Kinesis | Shard-hours or stream-hours plus data |
| Lambda | Requests and GB-seconds |
| Step Functions | State transitions (Standard) or duration (Express) |

Event-driven designs are cheap at low volume (scale to zero) but can become costly at very high volume, where a stream or a container service may be cheaper. Run the numbers.

## 🔴 Level 3 - Architect: designing with it

### Pattern catalog

| Pattern | Use it when | AWS building blocks |
|---|---|---|
| **Pub/sub fan-out** | One event, many reactions | EventBridge or SNS to SQS |
| **Queue-based load leveling** | Spiky input, limited backend | SQS + Lambda with max concurrency |
| **Competing consumers** | Scale workers | SQS, Kinesis (per shard) |
| **Saga** | Multi-service transaction | Step Functions with Catch/compensation |
| **Outbox** | Reliable publish with DB write | DynamoDB transaction + Streams + Pipes |
| **CQRS** | Read patterns differ greatly from writes | DynamoDB write model, OpenSearch / DynamoDB read models fed by streams |
| **Event sourcing** | You need full history, audit, rebuild | Kinesis or DynamoDB as event store, S3 archive, replay |
| **Claim check** | Large payload | S3 + pointer in message |
| **Strangler / event bridge for legacy** | Migrate monolith gradually | Monolith emits events; new services consume |
| **Anti-corruption layer** | Protect model from other teams | Input transformers, Lambda translators |
| **Priority lanes** | Different SLAs | Separate queues per priority |
| **Circuit breaker + retry with backoff** | Failing downstream | SQS visibility timeout, Step Functions Retry |
| **Scheduler / timer events** | Delayed or recurring work | EventBridge Scheduler |
| **Cell-based / multi-tenant isolation** | Noisy neighbor | Per-tenant queues, SQS fair queues, per-cell buses |

### Choosing the backbone

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| EventBridge as the backbone | Rich filtering, AWS and SaaS sources, cross-account, schema registry, archive/replay | Lower throughput, higher latency, at-least-once, no order | Domain events across many teams and accounts |
| SNS + SQS | Very high throughput, low latency, cheap, simple | Simpler filters, no replay on standard | High-volume fan-out inside a domain |
| Kinesis | Ordered per key, replay, many consumers | Capacity planning, per-shard limits | High-volume ordered telemetry and analytics |
| MSK (Kafka) | Kafka ecosystem, long retention | More ops | Existing Kafka skills, very large streams |
| Step Functions orchestration | Visible, durable workflows | Coordinator coupling, per-transition cost | Business processes |
| Direct synchronous call | Simple, immediate answer | Coupling | Queries needing an answer now |

Typical mature design: **EventBridge between domains, SNS/SQS or Kinesis inside high-volume paths, Step Functions for processes.**

### Reliability, HA and SLA

- Each managed messaging service is regional and multi-AZ. Compose SLAs: the end-to-end availability is roughly the product of the services in the path, but because of buffers, **temporary outage of a consumer does not become an outage of the producer**. That is the main reliability gain.
- Design for **partial failure**: every consumer down for hours should recover without data loss. Retention windows: SQS up to 14 days, Kinesis up to 365 days, EventBridge retry 24 hours (use archive).
- **Multi-Region:** options are active/passive using EventBridge global endpoints for `PutEvents` failover, dual-publishing, DynamoDB global tables for state, and replaying from archive. Idempotency and ordering become harder across Regions.
- **Replay plan:** know how to reprocess a day of events safely (archive, DLQ redrive, stream retention).
- **Backpressure:** cap Lambda concurrency, use queues in front of databases.
- **Load test the failure path**, not only the happy path.

### Security and IAM

- **Least privilege per producer and consumer**: `events:PutEvents` on one bus; `sqs:ReceiveMessage` on one queue.
- **Resource policies** with `aws:SourceArn`/`aws:SourceAccount` on queues, topics and buses to avoid the confused deputy problem.
- **Cross-account**: bus-to-bus with Organization-wide conditions (`aws:PrincipalOrgID`).
- **Encryption**: KMS on SQS, SNS, Kinesis and EventBridge buses where required; remember key policies for service principals.
- **Data minimization**: events spread data to many places (logs, DLQs, archives). Avoid secrets and limit PII; use data protection policies (SNS) and tokenization.
- **Event authenticity**: validate the `source` and signature for webhooks; do not let any account put events on your bus.
- **Audit**: CloudTrail for control plane, event archive for data plane.
- Private access: VPC interface endpoints for SQS, SNS, EventBridge, Kinesis.

### Cost levers

- Use AWS service events (free) rather than emitting your own.
- Filter early (rules, SNS filter policies) so consumers do less work.
- Batch: SQS batch of 10, `PutEvents` batches, Lambda batch size and batching window.
- Pick the cheapest transport per path (SQS is very cheap per message; EventBridge costs more per event but buys routing).
- Avoid event loops and chatty micro-events (one event per field change).
- Use Lambda max concurrency to avoid overprovisioned downstream.
- Right-size retention and archives.
- For sustained very high rates, compare against containers or a stream consumer.

### Quotas and limits to remember (confirm on the docs pages)

| Service | Key limits |
|---|---|
| EventBridge (classic bus) | 5 targets per rule, 300 rules per bus default, `PutEvents` regional TPS (e.g. 10,000 per second in us-east-1), retries up to 24 h |
| SQS | 1 MiB messages, 14-day retention, 12 h visibility, ~120,000 in-flight (standard) |
| SNS | 256 KiB default (1 MiB max), filter policies 200 per topic, FIFO 100 subscriptions per topic |
| Kinesis | 1 MB/s and 1,000 records/s write per shard, 2 MB/s read, retention to 365 days |
| Lambda | Async event up to 256 KB (check current), 15 min timeout, concurrency quotas per Region |
| Step Functions | Standard workflow up to 1 year; payload 256 KiB; Express up to 5 minutes |

### When NOT to go event-driven

- The user needs an **immediate, consistent answer** (account balance, stock check at purchase): call synchronously.
- The domain is **small and one team owns it all**: a simple monolith or a few sync calls is easier to reason about.
- You cannot invest in **observability, idempotency and schema governance**.
- You need **strong transactions across services**: a single database may be better than a saga.
- Team is new to distributed systems and deadlines are tight: introduce async step by step, at obvious seams (email, thumbnails, notifications).

### Equivalents

| AWS | GCP | Azure |
|---|---|---|
| EventBridge | Eventarc | Event Grid |
| SNS | Pub/Sub | Service Bus topics / Event Grid |
| SQS | Pub/Sub pull / Cloud Tasks | Service Bus queues / Storage queues |
| Kinesis | Pub/Sub / Dataflow | Event Hubs |
| Step Functions | Workflows | Logic Apps / Durable Functions |
| Lambda | Cloud Functions / Cloud Run functions | Azure Functions |

### Anti-patterns

- **Distributed monolith:** services emit "events" that are really commands with hidden call chains and shared databases.
- **Event spaghetti:** no one knows which service reacts to which event. Keep an event catalog and use the schema registry.
- **No idempotency.** Duplicates double-charge customers.
- **No DLQs or alarms.** Failures vanish.
- **Event loops** (consumer emits an event that triggers itself).
- **Using events for queries** (request/reply over queues for everything).
- **Giant fat events** with sensitive data copied to every consumer.
- **Assuming ordering** across partitions.
- **Breaking schema changes** without versioning.
- **One shared "everything" bus and one shared queue** for all tenants and all priorities.
- **Orchestrating with events** (long, stateful, conditional flows implied by event chains). Use Step Functions.

## 🌍 Real-world example

**Story:** "BookNook", an online bookshop, sells 50,000 orders a day normally and 600,000 on Black Friday. Before, checkout called payment, stock, email and loyalty services in a chain. On Black Friday 2025 the loyalty service was slow, and 8 percent of checkouts timed out.

Redesign:

```mermaid
flowchart LR
    U["Shopper"] --> AG["API Gateway"] --> L["Checkout Lambda"]
    L -->|"save order"| DB["DynamoDB"]
    L -->|OrderPlaced| BUS["EventBridge bus"]
    BUS -->|"rule: all"| Q1["SQS: loyalty"]
    BUS -->|"rule: all"| SF["Step Functions: fulfil order"]
    BUS -->|"rule: all"| KN["Kinesis: analytics"]
    SF --> PAY["Payment"]
    SF --> STK["Stock"]
    SF -->|"fail: compensate"| REL["Release stock, refund"]
    SF --> SNS["SNS: customer email/SMS"]
    Q1 --> LL["Loyalty Lambda (max concurrency 20)"]
    Q1 -.DLQ.-> D["DLQ + alarm"]
```

Reasoning and numbers:
- Checkout now does two fast things: a DynamoDB write and one `PutEvents` (a few ms). 99th percentile checkout latency fell from about 4 s to under 400 ms in their tests.
- Peak load: 600,000 orders a day with a 10x spike hour is about 70 orders per second. EventBridge handles that comfortably (regional default quota is in the thousands per second).
- Loyalty is slow? Its queue grows. Nothing else is affected. Max concurrency 20 protects the loyalty database. Backlog clears within an hour after the peak.
- Fulfilment needs order and compensation, so it is a Step Functions workflow, not a chain of events.
- Analytics needs ordered, replayable data, so Kinesis, keyed by `customerId`.
- Every consumer is idempotent via a DynamoDB conditional write on `eventId`. Every hop has a DLQ and alarm. A `correlationId` runs through all logs.
- Cost: bus events 600,000 per day at about $1 per million is under $1 a day; the rest (Lambda, SQS, Step Functions) are low double digits of dollars per day at this scale. Check each pricing page.

## 🧹 Clean up

```bash
aws events remove-targets --rule my-orders-to-queue --ids 1 --region us-east-1
aws events delete-rule --name my-orders-to-queue --region us-east-1
aws sqs delete-queue --queue-url https://sqs.us-east-1.amazonaws.com/123456789012/my-work-queue --region us-east-1
```

Also delete any Lambda functions, event source mappings, log groups and alarms you created while experimenting.

## ⚠️ Common mistakes

- Treating async as free: forgetting idempotency, DLQs and alarms.
- Sending commands as events and rebuilding tight coupling.
- Changing event shapes without versioning.
- No correlation ID, so nobody can trace a flow.
- Expecting order in standard queues, SNS or EventBridge.
- Using events for every call, including those that need an answer now.
- Publishing after a database commit with no outbox, losing events on a crash.
- Letting Lambda scale unlimited into a fragile database (no max concurrency).
- Using choreography for a complex process that needs central visibility.
- Not setting retention long enough to survive a long outage.

## ✅ Check yourself

1. What is the difference between an event and a command? Give an example of each.
2. Why must event consumers be idempotent?
3. When would you use Step Functions instead of EventBridge rules?
4. (Architect) A service writes an order to a database and then publishes an event. Sometimes the event is lost. Explain why and give two fixes.
5. (Architect) Choose the backbone for 200,000 ordered telemetry events a second plus a few hundred business events a minute across 20 teams.

<details><summary>Answers</summary>

1. Event: a fact already true (`OrderPlaced`); can't be refused. Command: a request (`ChargeCard`); can be rejected and has a specific receiver.
2. Most AWS messaging is at-least-once, so the same message can arrive twice (retries, timeouts, redelivery). Without idempotency you double-charge, double-email, etc.
3. When you need ordered steps, waits, branching, centralized retry/catch and compensation, and visibility of the whole execution.
4. The process can crash between the database commit and the publish (a dual write problem). Fixes: outbox in the same transaction with Streams/Pipes publishing, or let Step Functions persist and drive both steps with retries.
5. Kinesis Data Streams (or MSK) for the telemetry (ordered, high volume, replay), and EventBridge for cross-team business events (routing, schema registry, cross-account). Different tools for different traffic shapes.
</details>

## 🎤 Interview questions

<details><summary>1. Choreography or orchestration?</summary>
Choreography for loosely coupled reactions between domains; orchestration (Step Functions) for ordered, stateful processes needing visibility and compensation. Many systems use both.
</details>

<details><summary>2. How do you make processing exactly-once?</summary>
You usually cannot get true exactly-once end to end. You get at-least-once delivery plus idempotent processing (dedup key with conditional writes, idempotent downstream calls), which achieves exactly-once effects.
</details>

<details><summary>3. How do you debug a distributed event flow?</summary>
Correlation IDs in every event and log, structured logging, X-Ray/OpenTelemetry tracing, DLQ inspection, archive and replay, and metrics like queue age and iterator age.
</details>

<details><summary>4. What is the saga pattern?</summary>
A business transaction split into local transactions, each with a compensating action to undo it if a later step fails. Implement with Step Functions or with events.
</details>

<details><summary>5. How do you evolve an event schema safely?</summary>
Add optional fields only, never rename or remove, include `schemaVersion`, use a schema registry, run old and new in parallel, and keep consumers tolerant of unknown fields.
</details>

<details><summary>6. Eventual consistency: how do you handle it in the UI?</summary>
Show "processing" states, return 202 with a status endpoint or push update (WebSocket/AppSync), read your own writes from the primary store, and avoid assuming other views are updated yet.
</details>

## 📚 Official docs

- [Amazon EventBridge user guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [Amazon SQS developer guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Amazon SNS developer guide](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
- [Kinesis Data Streams quotas](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html)

## 🔗 Related topics

- Previous: [077-kinesis-streams](../077-kinesis-streams/README.md)
- Next: [079-cloudformation](../../08-infrastructure-as-code/079-cloudformation/README.md)
- Related: [073-step-functions](../073-step-functions/README.md), [074-eventbridge](../074-eventbridge/README.md), [075-sqs](../075-sqs/README.md), [076-sns](../076-sns/README.md)
