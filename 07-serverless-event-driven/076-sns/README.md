# 076. Amazon SNS (Simple Notification Service)

> SNS is a publish/subscribe service: you publish one message to a topic and SNS pushes copies to every subscriber (SQS, Lambda, HTTPS, email, SMS, mobile push).

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** Free (first 1 million publishes a month are free; email subscriptions are free for the first 1,000 deliveries). Avoid SMS in the lab. Delete the topic at the end.

## 🧠 In plain English (real-world analogy)

Think of a **radio station**.

- A presenter speaks once into the microphone (**publish** to a **topic**).
- Every listener tuned to that station hears it at the same moment (**subscribers**), whether they use a car radio, a phone app or a smart speaker (different **protocols**).
- The presenter does not know who is listening, and does not care.
- A listener can ask the station to only broadcast sports news to them (**filter policy**).

| Analogy | SNS term |
|---|---|
| Radio station | Topic |
| Presenter | Publisher |
| Listener | Subscriber |
| Type of radio (car, phone) | Protocol (SQS, Lambda, HTTPS, email, SMS) |
| "Only sports please" | Subscription filter policy |
| A listener's voicemail when out | SQS queue subscriber / DLQ |

**Where the analogy breaks:** radio is "if you are not listening you miss it". SNS **retries** delivery to many endpoints for a while, but it does **not store** messages for you to read later. If you need storage, subscribe an SQS queue.

## 🤔 Why does this exist?

- **One-to-many.** One event (an order) must reach many systems (billing, email, analytics).
- **Push, not poll.** Subscribers should learn about events right away, without checking every minute.
- **Human alerts.** CloudWatch alarms and budgets need to email or text a person.
- **Decoupling.** The publisher only knows the topic, not the receivers.
- **Scale.** Millions of messages per second across subscribers, with no servers to run.

## ⚡ In one minute

- A **topic** is a channel. **Publishers** send to it. **Subscribers** receive from it.
- SNS **pushes**; SQS is **pulled**. They are often used together (**fan-out**).
- Subscriber types: SQS, Lambda, HTTP/HTTPS, email, email-JSON, SMS, mobile push, Kinesis Data Firehose.
- Two topic types: **Standard** (very high throughput, at-least-once, best-effort order) and **FIFO** (strict order per group, dedup, but only SQS (and Firehose) style endpoints; limits lower).
- **Filter policies** let each subscriber receive only the messages it wants.
- Max message size is **256 KiB** by default, raisable to **1 MiB** per topic (verify in quotas).
- Failed deliveries retry; configure a **DLQ per subscription** for what still fails.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Topic | Named channel that receives published messages. |
| Publisher | Anything that calls `Publish`. |
| Subscription | A link between a topic and an endpoint. |
| Endpoint | Where messages go (queue, function, URL, email, phone). |
| Fan-out | One message delivered to many endpoints. |
| Filter policy | JSON on a subscription that selects which messages it gets. |
| Message attributes | Key/value metadata beside the body. |
| FIFO topic | Topic with ordering and deduplication. Name ends `.fifo`. |
| Message group ID | FIFO ordering key. |
| Delivery policy | Retry rules for HTTP(S) endpoints. |
| DLQ | An SQS queue attached to a subscription for undeliverable messages. |
| Raw message delivery | Send only the body, without the SNS JSON envelope. |
| Confirm subscription | Step where an HTTP or email endpoint proves it wants the messages. |

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

1. A publisher calls `Publish` with a message (and optional attributes) on a topic ARN.
2. SNS stores the message across multiple servers and Availability Zones so it is not lost.
3. SNS evaluates **each subscription's filter policy**.
4. For each matching subscription, SNS **pushes** a copy using that protocol. For Lambda it invokes asynchronously; for SQS it calls `SendMessage`; for HTTPS it `POST`s; for email it sends mail.
5. If a push fails, SNS retries according to a policy. After retries, the message goes to the subscription's DLQ (if set) or is dropped.

Why designed this way: push with fan-out removes polling, and the publisher's work stays constant (one call) no matter how many subscribers exist.

```mermaid
flowchart LR
    P["Publisher: order service"] -->|Publish| T["SNS topic: order-events"]
    T --> Q1["SQS: billing"]
    T --> Q2["SQS: warehouse"]
    T --> L["Lambda: audit"]
    T --> E["Email: ops team"]
    T --> H["HTTPS: partner webhook"]
```

### Standard vs FIFO topics

| Feature | Standard | FIFO |
|---|---|---|
| Ordering | Best effort | Strict per message group |
| Duplicates | Possible | Deduplicated (5-minute window) |
| Throughput | Very high (per-account regional limits, e.g. 30,000 msgs/s in us-east-1; adjustable) | Per topic default 3,000 msgs/s or 20 MB/s; per message group 300 msgs/s |
| Subscribers | SQS, Lambda, HTTPS, email, SMS, mobile push, Firehose | SQS (standard or FIFO) queues and Lambda (check the docs for current protocols), Firehose |
| Subscribers per topic | up to 12.5 million | 100 |
| Topics per account | 100,000 | 1,000 |

### First hands-on lab (cost: about $0)

Region: **us-east-1**. You will use email, which is free at this scale. Do not use SMS in a lab (it costs money and needs sandbox setup).

**Console steps**
1. **SNS** > **Topics** > **Create topic**. Type **Standard**, name `my-alerts`. Create.
2. **Create subscription**: protocol **Email**, endpoint your email. Create.
3. Open the email and click **Confirm subscription**.
4. Back on the topic click **Publish message**, subject `Hello`, body `First message`.

**CLI**

```bash
aws sns create-topic --name my-alerts --region us-east-1
# TopicArn: arn:aws:sns:us-east-1:123456789012:my-alerts

aws sns subscribe --region us-east-1 \
  --topic-arn arn:aws:sns:us-east-1:123456789012:my-alerts \
  --protocol email --notification-endpoint you@example.com

aws sns publish --region us-east-1 \
  --topic-arn arn:aws:sns:us-east-1:123456789012:my-alerts \
  --subject "Hello" --message "First message"
```

✅ **You should see:** `subscribe` returns `"SubscriptionArn": "pending confirmation"`. After you click the link in the email, `publish` returns a `MessageId` and the email arrives in seconds.

**What just happened?** The topic stored your message, found the one confirmed subscription and pushed an email. Unconfirmed subscriptions receive nothing.

## 🟡 Level 2 - Practitioner: using it for real

### Subscriber protocols in practice

| Protocol | Notes |
|---|---|
| SQS | Best for reliable processing. Queue needs a policy allowing the topic. |
| Lambda | Async invoke. Lambda needs a resource policy allowing SNS (the Console adds it). |
| HTTP/HTTPS | SNS POSTs JSON. Endpoint must confirm the subscription (handle `SubscriptionConfirmation`). Verify message signatures. |
| Email / Email-JSON | For humans. Rate limit of 10 messages/s per subscription. Not for high volume. |
| SMS | Per-message cost, sandbox for new accounts, opt-out handling, country rules. |
| Mobile push | Via platform applications (APNs, FCM). |
| Firehose | Archive messages to S3 and more. |
| Application-to-person vs application-to-application | A2P = email/SMS/push to people; A2A = SQS/Lambda/HTTPS/Firehose to systems. |

### Message attributes and filter policies

Without filters, every subscriber gets every message. Filters save compute and cost.

Publish with attributes:

```bash
aws sns publish --region us-east-1 \
  --topic-arn arn:aws:sns:us-east-1:123456789012:order-events \
  --message '{"orderId":"42","amount":250}' \
  --message-attributes '{"country":{"DataType":"String","StringValue":"DE"},"amount":{"DataType":"Number","StringValue":"250"}}'
```

Subscription filter policy (default scope: message attributes):

```json
{
  "country": ["DE", "FR"],
  "amount": [{ "numeric": [">=", 100] }]
}
```

```bash
aws sns set-subscription-attributes --region us-east-1 \
  --subscription-arn arn:aws:sns:us-east-1:123456789012:order-events:11111111-2222-3333-4444-555555555555 \
  --attribute-name FilterPolicy \
  --attribute-value '{"country":["DE","FR"]}'
```

- You can set **`FilterPolicyScope` to `MessageBody`** to filter on fields inside a JSON body, so publishers need not add attributes.
- Operators include exact match, `prefix`, `suffix`, `anything-but`, `numeric`, `exists`, and `$or`.
- A message that matches **no** subscription is simply not delivered (and not an error).
- Limits: up to 200 filter policies per topic and 10,000 per account by default (verify).

### Fan-out to SQS

The classic pattern:

1. Create topic `order-events`.
2. Create queues `billing`, `warehouse`, `analytics`.
3. Allow the topic to send to each queue (queue policy with `aws:SourceArn`).
4. Subscribe each queue. Turn on **raw message delivery** if consumers want only the body.

```bash
aws sns subscribe --region us-east-1 \
  --topic-arn arn:aws:sns:us-east-1:123456789012:order-events \
  --protocol sqs \
  --notification-endpoint arn:aws:sqs:us-east-1:123456789012:billing \
  --attributes RawMessageDelivery=true
```

Benefits: each team has its own buffer and DLQ ([075-sqs](../075-sqs/README.md)), and a slow consumer cannot affect the others.

### Delivery, retries and DLQs

| Endpoint | Retry behavior |
|---|---|
| SQS, Lambda, Firehose (AWS managed endpoints) | SNS retries for a long period (about 23 days for SQS/Lambda per docs) because failures are usually temporary. Verify current numbers. |
| HTTP/S | Customizable delivery policy (number of retries, backoff, min/max delay). Default 3 immediate attempts then backoff. |
| Email, SMS | Limited retries; no guarantee. |

Set a **subscription redrive policy** (DLQ = an SQS queue) so messages that SNS cannot deliver (for example the endpoint was deleted or permissions are wrong) are saved:

```bash
aws sns set-subscription-attributes --region us-east-1 \
  --subscription-arn <subscription-arn> \
  --attribute-name RedrivePolicy \
  --attribute-value '{"deadLetterTargetArn":"arn:aws:sqs:us-east-1:123456789012:sns-dlq"}'
```

The DLQ must be in the same account and Region and needs a policy that lets SNS send to it.

### Large messages

Default max is 256 KiB. You can raise a topic to 1 MiB by setting `MaximumMessageSize`. For anything bigger use the **Extended Client Library** (payload in S3, up to 2 GB) or the claim-check pattern yourself.

### Data protection

- **Server-side encryption** with a KMS key (AWS managed `alias/aws/sns` or customer managed). If a CloudWatch alarm or EventBridge publishes to an encrypted topic, the key policy must allow that service.
- **Data protection policies** can find and mask or block sensitive data (like card numbers) in messages.
- Use `aws:SecureTransport` in the topic policy to force HTTPS.

### Scenario 1: alarm to people

CloudWatch alarm ([090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md)) action = SNS topic `ops-alerts` with email, a chat webhook (via Lambda or AWS Chatbot / Amazon Q Developer in chat applications) and a pager integration over HTTPS.

### Scenario 2: S3 upload to many consumers

S3 event notification to a topic, which fans out to a thumbnail queue, a virus-scan Lambda and a metadata indexer. Topic policy must allow `s3.amazonaws.com` with `aws:SourceArn` of the bucket.

### Scenario 3: HTTPS webhook to a partner

```bash
aws sns subscribe --region us-east-1 --topic-arn <topic-arn> \
  --protocol https --notification-endpoint https://partner.example.com/hook
```

The partner endpoint receives a `SubscriptionConfirmation` message containing a `SubscribeURL`. It must call that URL once. Then it receives `Notification` messages. **Always verify the signature** (`SigningCertURL`, `Signature`) and check the `TopicArn` is yours.

### Pricing model

| You pay for | Notes |
|---|---|
| Publishes (requests) | First 1 million per month free, then per million. Each 64 KB chunk counts as one request. |
| Deliveries | Free to SQS, Lambda, Firehose, and the first 100,000 HTTP/S deliveries a month; then per million. Email: first 1,000 free, then per 100,000. |
| SMS | Per message, varies by country. Can be significant. |
| Mobile push | Per million, first million free. |
| FIFO | Higher per-request price. |
| Message archiving / replay (FIFO) | Extra charges. |
| Data transfer | Standard AWS rates for cross-Region or internet. |

Check the SNS pricing page for current numbers. Set a monthly SMS spend limit.

### Monitoring and troubleshooting

CloudWatch namespace `AWS/SNS`:

| Metric | Meaning |
|---|---|
| `NumberOfMessagesPublished` | Publish volume |
| `NumberOfNotificationsDelivered` | Successful deliveries |
| `NumberOfNotificationsFailed` | Failed after retries |
| `NumberOfNotificationsFilteredOut` | Dropped by filter policy |
| `NumberOfNotificationsRedrivenToDlq` | Saved to DLQ |
| `NumberOfNotificationsFailedToRedriveToDlq` | DLQ also failed (alarm!) |

You can also turn on **delivery status logging** to CloudWatch Logs for Lambda, SQS, HTTP, Firehose and mobile push.

| Symptom | Cause | Fix |
|---|---|---|
| Email never arrives | Subscription not confirmed, spam folder | Confirm; check `list-subscriptions-by-topic` |
| SQS subscriber gets nothing | Queue policy missing | Allow `sns.amazonaws.com` with `aws:SourceArn` |
| Lambda not invoked | Missing resource policy | `aws lambda add-permission` for `sns.amazonaws.com` |
| `AuthorizationError` on publish | Caller lacks `sns:Publish` or topic policy blocks | Fix IAM or topic policy |
| `KMSAccessDenied` | Encrypted topic, publisher lacks key use | Update key policy |
| Subscriber gets fewer messages than expected | Filter policy mismatch | Check scope (attributes vs body), types (String vs Number) |
| Duplicates | Standard topic is at-least-once | Idempotent consumers or FIFO |
| `InvalidParameter: Invalid parameter: Message too long` | Over size limit | Claim check |

## 🔴 Level 3 - Architect: designing with it

### Design patterns

| Pattern | Idea |
|---|---|
| **SNS + SQS fan-out** | The default way to give many consumers reliable, independent buffers. |
| **Filtered fan-out** | Filter policies replace many topics; one topic per event domain. |
| **Alerting hub** | One topic per severity or team; humans plus chat plus ticketing subscribe. |
| **FIFO fan-out** | FIFO topic to FIFO queues keeps order per group for each consumer. |
| **Cross-account fan-out** | Topic policy lets other accounts subscribe their queues. |
| **Cross-Region fan-out** | Subscribe an SQS queue or Lambda in another Region (SNS can deliver across Regions). |
| **Event to Firehose archive** | Subscribe Firehose to store every message in S3 for audit and analytics. |
| **Message replay (FIFO)** | Archive on FIFO topics lets a new subscriber replay history. |

### SNS vs alternatives

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| SNS standard | Highest throughput, low latency, many protocols, push to people | No storage or replay (standard), simple filtering | Broadcasting alerts and fan-out |
| SNS FIFO | Ordering and dedup in fan-out | Lower throughput, fewer protocols | Per-entity order for many consumers |
| EventBridge ([074-eventbridge](../074-eventbridge/README.md)) | Rich content routing, AWS/SaaS sources, schema registry, Scheduler | Lower throughput and higher latency, 5 targets per rule | Many event types and sources, routing logic |
| SQS ([075-sqs](../075-sqs/README.md)) | Buffering and one consumer group | No fan-out alone | Work queues |
| Kinesis ([077-kinesis-streams](../077-kinesis-streams/README.md)) | Ordered, replayable, many readers | Shards, polling | Streams and analytics |
| Direct Lambda invoke | Simple | Tight coupling | One consumer only |

Rule of thumb: **SNS when you need raw speed/volume and push to many or to people; EventBridge when you need smart routing; SQS behind both when you need buffering.**

### Reliability, HA and SLA

- A topic is regional and replicated across AZs. Check the SLA page for the figure.
- Delivery to SQS/Lambda retries for many days; HTTPS retries follow your policy; email/SMS are best effort.
- For DR, create the same topics in a second Region and publish to both, or subscribe a cross-Region queue. Infrastructure as code ([079-cloudformation](../../08-infrastructure-as-code/079-cloudformation/README.md)) makes this repeatable.
- Always set a DLQ on every important subscription and alarm on `NumberOfNotificationsFailed` and redrive failures.
- Make consumers idempotent: standard topics can duplicate.

### Security and IAM

- Two layers: **IAM** for who may publish and manage; **topic policy** (resource policy) for cross-account and service principals (S3, CloudWatch, EventBridge, Budgets).
- Always add `aws:SourceArn` / `aws:SourceAccount` conditions to topic policies that allow AWS services, to prevent the confused deputy.
- Block public access: do not use `Principal: "*"` without strict conditions.
- Encrypt with customer managed KMS keys when auditing key use matters.
- HTTPS subscribers: validate signatures and the topic ARN; never trust unsigned posts.
- Do not send secrets or personal data. Use data protection policies for defense in depth.
- Email and SMS leave your control: treat their content as public.

### Networking

SNS publishes over the public regional endpoint. For private workloads use an **interface VPC endpoint** (PrivateLink) for `sns`. SNS delivery to your private HTTP endpoints is not possible directly: use an SQS or Lambda subscriber that lives in your VPC instead.

### Cost levers

- Use filter policies so subscribers do not receive and pay to process unwanted messages.
- Prefer SQS and Lambda subscriptions (free delivery) to SMS and email for volume.
- Batch publishes with `PublishBatch` (up to 10 messages per call).
- Keep messages small (each 64 KB chunk is a request).
- Control SMS: monthly spend limit, correct sender type, avoid sending to every user.
- FIFO costs more: use only if you need it.

### Quotas and limits (from docs; confirm for your Region)

| Item | Value |
|---|---|
| Message size | 256 KiB default, up to 1 MiB with `MaximumMessageSize` |
| Topics | 100,000 standard, 1,000 FIFO per account |
| Subscriptions per topic | 12.5 million standard, 100 FIFO |
| Pending subscriptions | 5,000 per account |
| Filter policies | 200 per topic, 10,000 per account |
| `PublishBatch` | up to 10 entries |
| Publish throughput (soft) | e.g. us-east-1 30,000 msgs/s; us-west-2 and eu-west-1 9,000; some Regions 1,500; others 300 |
| FIFO per message group | 300 msgs/s; per topic 3,000 msgs/s or 20 MB/s (default scope Topic) |
| Email delivery | 10 msgs/s per subscription (hard) |
| SMS spend threshold | default 1 USD per month until raised |

### When NOT to use SNS

- You need **queue semantics** (buffering, one consumer takes it, visibility timeout): use SQS.
- You need **long retention and replay on standard topics**: use Kinesis or EventBridge Archive.
- You need **content-based routing across many AWS sources**: EventBridge.
- Marketing email at scale: use Amazon SES or Pinpoint-style services (check current naming/availability), not SNS email.
- Sending messages to millions of phone users with campaigns, segments and analytics: use a messaging service built for that.

### Equivalents

| AWS | GCP | Azure |
|---|---|---|
| SNS topic | Pub/Sub topic with push subscriptions | Event Grid / Service Bus topics |
| SNS + SQS | Pub/Sub topic + pull subscriptions | Service Bus topic + subscriptions |
| SNS mobile push | Firebase Cloud Messaging | Notification Hubs |
| SNS filter policy | Pub/Sub subscription filter | Service Bus subscription rules |

### Anti-patterns

- **Topic per customer** or per event type with many topics instead of attribute/body filters.
- **No DLQ** on key subscriptions.
- **Lambda subscribed directly** for heavy, slow work with no buffer: add SQS in between for backpressure.
- **Email as a log or high-volume channel.**
- **Open topic policy** (`Principal: "*"`).
- **Assuming order or once-only on a standard topic.**
- **Unverified webhooks.**
- **SMS with no spend control.**

## 🌍 Real-world example

**Story:** "FlightCo" sends status updates for flights. A flight status change must reach: the mobile app (push), a customer email system, an analytics pipeline, and 3 partner airlines' webhooks. 40,000 changes a day, with bursts of 500 per second during storms.

```mermaid
flowchart LR
    S["Status service"] -->|Publish with attributes| T["SNS: flight-status"]
    T -->|"type = DELAY"| Q1["SQS: email-sender"]
    T -->|all| F["Firehose to S3 analytics"]
    T -->|"airline in partners"| H["HTTPS partner hooks"]
    T -->|"type = DELAY or CANCEL"| P["Mobile push"]
    T -.failed.-> D["SQS DLQ + alarm"]
```

Reasoning:
- One publish call from the status service, whatever the number of consumers.
- Filters send only delays and cancellations to push and email (about 12 percent of events), saving most deliveries.
- The email system is slow in storms, so an SQS queue sits in front of it.
- Partner webhooks get a customized retry policy; permanently failing ones land in a DLQ.
- Cost: 40,000 publishes a day is 1.2 million a month, so only a small charge after the free million; SQS and Firehose deliveries are free from SNS, mobile push and HTTP are cents. The topic bill is a few dollars a month at most (check current prices).

## 🧹 Clean up

```bash
aws sns list-subscriptions-by-topic --topic-arn arn:aws:sns:us-east-1:123456789012:my-alerts --region us-east-1
aws sns unsubscribe --subscription-arn <subscription-arn> --region us-east-1
aws sns delete-topic --topic-arn arn:aws:sns:us-east-1:123456789012:my-alerts --region us-east-1
```

Deleting a topic also removes its subscriptions. Remove any queues or alarms you created for fan-out tests.

## ⚠️ Common mistakes

- Not confirming an email or HTTPS subscription.
- Missing queue policy or Lambda permission, so delivery fails silently (check the DLQ and metrics).
- Filter policy typos, or using `Number` attributes as strings.
- Forgetting `FilterPolicyScope` when filtering on the body.
- Enabling raw message delivery without updating the consumer to handle the changed format.
- No DLQ on subscriptions.
- KMS-encrypted topic without letting the publishing service use the key.
- Using SNS as a store: messages are not kept for reading later.
- Letting SMS costs run wild.

## ✅ Check yourself

1. What is the difference between a topic and a subscription?
2. Why put an SQS queue between SNS and a slow worker?
3. What does a filter policy do?
4. (Architect) You need 10 consumers to each get every order in per-customer order. What do you choose?
5. (Architect) A subscriber says it received nothing for 2 hours. List your diagnostic steps.

<details><summary>Answers</summary>

1. A topic is the channel messages are published to. A subscription links an endpoint to a topic.
2. The queue buffers messages, gives retries and backpressure, and isolates the worker from topic delivery limits.
3. It selects which messages a subscription receives, based on message attributes or body fields, so others are filtered out.
4. SNS FIFO topic with message group ID = customer ID, subscribed by FIFO SQS queues (up to 100 subscriptions per FIFO topic). If you need more, rethink (for example EventBridge or Kinesis).
5. Check subscription confirmed and status, filter policy vs message attributes, `NumberOfNotificationsFilteredOut` / `Failed`, queue policy or Lambda permission, KMS permissions, delivery status logs, DLQ contents.
</details>

## 🎤 Interview questions

<details><summary>1. SNS vs SQS?</summary>
SNS is push, one-to-many, no storage. SQS is pull, buffered, one consumer per message. Often combined: SNS fan-out into SQS queues.
</details>

<details><summary>2. SNS vs EventBridge?</summary>
SNS is faster and higher throughput with simpler filtering and human channels (email, SMS, push). EventBridge has richer routing, AWS and SaaS event sources, schema registry, archive and replay, but lower throughput and latency.
</details>

<details><summary>3. How do you guarantee ordering?</summary>
Use a FIFO topic with message group IDs and FIFO queue subscribers. Standard topics are best-effort order.
</details>

<details><summary>4. How do you handle failed deliveries?</summary>
Retries (policy for HTTP/S; long retries for SQS/Lambda), subscription DLQ, alarms on failure metrics, idempotent consumers.
</details>

<details><summary>5. How do you secure a topic that S3 or CloudWatch publishes to?</summary>
A topic policy allowing the service principal with `aws:SourceArn`/`aws:SourceAccount` conditions, plus KMS key policy permissions if encrypted.
</details>

## 📚 Official docs

- [What is Amazon SNS?](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
- [SNS endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/sns.html)
- [Subscription filter policies](https://docs.aws.amazon.com/sns/latest/dg/sns-subscription-filter-policies.html)
- [SNS FIFO topics](https://docs.aws.amazon.com/sns/latest/dg/sns-fifo-topics.html)
- [SNS pricing](https://aws.amazon.com/sns/pricing/)

## 🔗 Related topics

- Previous: [075-sqs](../075-sqs/README.md)
- Next: [077-kinesis-streams](../077-kinesis-streams/README.md)
- Related: [074-eventbridge](../074-eventbridge/README.md), [078-event-driven-architectures](../078-event-driven-architectures/README.md), [090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md), [070-lambda-basics](../070-lambda-basics/README.md)
