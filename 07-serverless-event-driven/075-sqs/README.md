# 075. Amazon SQS (Simple Queue Service)

> SQS is a fully managed message queue: producers drop messages in, workers pull them out at their own pace, so parts of your system stay decoupled and can absorb traffic spikes.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (the free tier includes 1 million requests per month; check the pricing page). Delete the queues at the end.

## 🧠 In plain English (real-world analogy)

Picture a **busy restaurant kitchen with an order rail**.

- Waiters clip paper tickets (**messages**) on the rail (**queue**). They do not wait for the chef.
- Cooks (**consumers**) take a ticket when they are free. While a cook is working on it, the ticket is marked "in progress" so another cook does not grab it.
- When the dish is done, the cook throws the ticket away (**delete**).
- If the cook drops the dish and walks off, after a few minutes the ticket reappears on the rail for someone else (**visibility timeout** ends).
- A ticket that keeps failing is moved to a "problem" pile for the manager (**dead-letter queue**).

| Analogy | SQS term |
|---|---|
| Ticket | Message |
| Order rail | Queue |
| Waiter | Producer |
| Cook | Consumer |
| "In progress" mark | Visibility timeout |
| Throw ticket away when done | DeleteMessage |
| Problem pile | Dead-letter queue (DLQ) |

**Where the analogy breaks:** a rail is one physical place. SQS spreads messages over many servers. A standard queue may give a ticket twice and out of order. A real rail never does.

## 🤔 Why does this exist?

- **Spikes.** A sale starts and 50,000 orders arrive in a minute, but your database handles 500 a second. A queue absorbs the spike and the workers drain it.
- **Failures.** If the email service is down for an hour, messages wait safely instead of being lost.
- **Decoupling.** The producer does not need to know who consumes, how many workers exist, or how fast they are.
- **Scaling.** Add more workers when the queue grows. Remove them when it empties.
- **Slow work.** Image resizing or PDF building should not block a web request.

## ⚡ In one minute

- A queue stores messages (up to **1 MiB** each, kept **4 days** by default, up to **14 days**).
- Consumers **poll**: they call `ReceiveMessage`, process, then call `DeleteMessage`. If they do not delete, the message returns after the **visibility timeout** (default 30 s, max 12 h).
- **Standard queue**: nearly unlimited throughput, at-least-once delivery, best-effort ordering.
- **FIFO queue**: strict order per **message group**, exactly-once processing (deduplication in a 5-minute window). Name ends in `.fifo`.
- Use **long polling** (`WaitTimeSeconds` up to 20) to cut cost and empty responses.
- Add a **dead-letter queue** and alarm on it.
- You pay per request (a request can carry up to 10 messages in a batch). The first million a month is free.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Queue | A named buffer that holds messages. |
| Producer / Consumer | Sends messages / receives and processes them. |
| Visibility timeout | Time a received message is hidden from other consumers. |
| Receipt handle | A ticket string you get on receive and use to delete. Changes every receive. |
| Long polling | Receive call that waits up to 20 s for a message. |
| Short polling | Receive returns immediately, may be empty. |
| DLQ | Dead-letter queue: where messages go after too many failed receives. |
| `maxReceiveCount` | Number of receives before a message moves to the DLQ. |
| Message group ID | In FIFO, messages with the same ID are processed in order. |
| Deduplication ID | In FIFO, same ID within 5 minutes is dropped. |
| Delay queue | Queue where new messages are hidden for 0 to 15 minutes. |
| Idempotent | Safe to run twice with the same result. |
| Redrive | Moving messages from a DLQ back to the source queue. |
| SSE | Server-side encryption of messages at rest. |

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

SQS stores each message **redundantly across multiple servers and Availability Zones** in a Region. That is why it is so durable.

1. **Send:** producer calls `SendMessage`. SQS stores copies and returns a `MessageId`.
2. **Receive:** a consumer calls `ReceiveMessage` (up to 10 messages). SQS picks messages and starts their **visibility timeout** clock. Each message gets a fresh **receipt handle**.
3. **Process:** the consumer does the work.
4. **Delete:** the consumer calls `DeleteMessage` with the receipt handle. The message is gone for good.
5. If step 4 never happens (crash, slow work), the timeout ends and the message becomes visible again. Another consumer gets it. This is why you may see a message **more than once**.

Why standard queues can duplicate and reorder: messages are spread across many servers. When you poll, SQS samples some servers. A message can briefly sit on a server not sampled, so a later one can arrive first. For a rare duplicate, one copy may not be deleted before another is delivered. Trading strict order for massive scale is the design choice. FIFO makes the opposite trade.

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as SQS queue
    participant C as Consumer
    P->>Q: SendMessage
    C->>Q: ReceiveMessage (long poll)
    Q-->>C: message + receipt handle (hidden 30 s)
    C->>C: process
    C->>Q: DeleteMessage
    Note over Q: if no delete, message reappears after timeout
```

### Standard vs FIFO

| Feature | Standard | FIFO |
|---|---|---|
| Throughput | Nearly unlimited | 300 API calls/s per partition (3,000 msgs/s with batching); high throughput mode far higher (up to tens of thousands per second per Region, region dependent) |
| Ordering | Best effort | Strict within a message group |
| Delivery | At least once | Exactly-once processing (dedup window 5 min) |
| Name | any | must end in `.fifo` |
| Per-message delay | Yes | Only per queue (not per message) |
| Use for | Most workloads | Order matters, no duplicates allowed |

Standard also has an optional **fair queues** feature, which uses `MessageGroupId` on a standard queue to stop one noisy tenant from starving others. Check the docs for availability.

### First hands-on lab (cost: about $0)

Region: **us-east-1**.

**Console steps**
1. Open **SQS** > **Create queue**.
2. Type **Standard**, name `my-first-queue`. Keep defaults. Create.
3. **Send and receive messages** > type `hello` > **Send message**.
4. Click **Poll for messages**. Open the message to see the body. Delete it.

**CLI**

```bash
aws sqs create-queue --queue-name my-first-queue --region us-east-1
# returns QueueUrl, for example:
# https://sqs.us-east-1.amazonaws.com/123456789012/my-first-queue

QUEUE_URL=https://sqs.us-east-1.amazonaws.com/123456789012/my-first-queue

aws sqs send-message --queue-url $QUEUE_URL --message-body "hello" --region us-east-1

aws sqs receive-message --queue-url $QUEUE_URL --wait-time-seconds 10 \
  --max-number-of-messages 1 --region us-east-1

aws sqs delete-message --queue-url $QUEUE_URL \
  --receipt-handle "<ReceiptHandle from receive>" --region us-east-1
```

✅ **You should see:** `send-message` returns `MessageId` and `MD5OfMessageBody`. `receive-message` returns `Body: hello` and a long `ReceiptHandle`. After delete, another receive prints nothing.

**What just happened?** The message sat in the queue. Receiving hid it for 30 seconds. Deleting removed it. If you had not deleted, it would have come back after 30 seconds, and `ApproximateReceiveCount` would be 2.

## 🟡 Level 2 - Practitioner: using it for real

### The settings that matter

| Setting | Default | Range | Why you care |
|---|---|---|---|
| Visibility timeout | 30 s | 0 s to 12 h | Set to **at least your processing time** (AWS suggests 6x the Lambda timeout for Lambda consumers). Too short causes duplicates. |
| Message retention | 4 days | 60 s to 14 days | How long unprocessed messages live. |
| Delivery delay | 0 | 0 to 15 min | Hide new messages briefly. |
| Receive wait time | 0 (short poll) | 0 to 20 s | Set 20 for long polling. |
| Max message size | 1 MiB | 1 byte to 1 MiB | Larger: use the Extended Client Library (payload in S3, up to 2 GB). |
| `maxReceiveCount` (redrive) | none | 1 to 1000 | After this many receives go to the DLQ. |
| Message attributes | none | up to 10 | Metadata beside the body, usable by filters downstream. |

### Short vs long polling

| | Short | Long |
|---|---|---|
| Empty responses | Common | Rare |
| Cost | Higher (more empty calls) | Lower |
| Latency | May miss messages on a sampled server subset | Queries all servers |
| Set with | `WaitTimeSeconds=0` | `WaitTimeSeconds=1..20` |

**Always use long polling** unless you have a reason not to.

### Dead-letter queues

```bash
aws sqs create-queue --queue-name my-orders-dlq --region us-east-1

aws sqs set-queue-attributes --queue-url $QUEUE_URL --region us-east-1 \
  --attributes '{"RedrivePolicy":"{\"deadLetterTargetArn\":\"arn:aws:sqs:us-east-1:123456789012:my-orders-dlq\",\"maxReceiveCount\":\"5\"}"}'
```

- A DLQ for a standard queue must be standard; for FIFO it must be FIFO.
- Set the DLQ **retention to 14 days** (messages keep their original enqueue time, so a short retention can delete them fast).
- Alarm on `ApproximateNumberOfMessagesVisible` > 0 on the DLQ.
- **DLQ redrive:** in the Console choose **Start DLQ redrive** to move messages back after you fix the bug. The API is `StartMessageMoveTask`.

### Batching

`SendMessageBatch`, `ReceiveMessage` (up to 10) and `DeleteMessageBatch` handle up to 10 messages per call. One request can carry up to 10 messages, so batching cuts the bill by up to 10x and raises throughput.

### Scenario 1: buffer between API and database

A web API writes orders. A worker group inserts them into a database that handles about 200 writes per second.

- API: `SendMessage` (a few ms) and returns `202 Accepted`.
- Workers: poll in batches of 10, insert, delete.
- Traffic spikes to 2,000 per second for two minutes: the queue grows to about 216,000 messages, workers drain it in about 18 minutes. No errors, no database overload.

### Scenario 2: Lambda as consumer (event source mapping)

Lambda polls SQS for you.

```bash
aws lambda create-event-source-mapping --function-name process-orders \
  --event-source-arn arn:aws:sqs:us-east-1:123456789012:my-first-queue \
  --batch-size 10 --maximum-batching-window-in-seconds 5 \
  --function-response-types ReportBatchItemFailures
```

- Lambda starts with a few pollers and scales up with queue depth (see [071-lambda-advanced](../071-lambda-advanced/README.md) for concurrency).
- If the function throws, the **whole batch** returns to the queue unless you enable **partial batch response** (`ReportBatchItemFailures`) and return the IDs that failed. Do that.
- Set the **queue visibility timeout to at least 6 times the function timeout** (AWS guidance) and configure the DLQ on the **queue**, not the function.
- Use `ScalingConfig.MaximumConcurrency` to cap Lambda so you do not overload a downstream database.

Handler sketch (Python) with partial failures:

```python
def handler(event, context):
    failures = []
    for rec in event["Records"]:
        try:
            process(rec["body"])
        except Exception:
            failures.append({"itemIdentifier": rec["messageId"]})
    return {"batchItemFailures": failures}
```

### Scenario 3: SNS to SQS fan-out

One SNS topic ([076-sns](../076-sns/README.md)) feeds several queues: one for email, one for billing, one for analytics. Each team has its own queue, its own DLQ, its own pace. The queue needs a **queue policy** that lets the topic send:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "sns.amazonaws.com" },
    "Action": "sqs:SendMessage",
    "Resource": "arn:aws:sqs:us-east-1:123456789012:billing-queue",
    "Condition": { "ArnEquals": { "aws:SourceArn": "arn:aws:sns:us-east-1:123456789012:orders-topic" } }
  }]
}
```

### FIFO in practice

```bash
aws sqs create-queue --queue-name my-orders.fifo --region us-east-1 \
  --attributes FifoQueue=true,ContentBasedDeduplication=true

aws sqs send-message --queue-url https://sqs.us-east-1.amazonaws.com/123456789012/my-orders.fifo \
  --message-body '{"orderId":"42"}' --message-group-id customer-7 --region us-east-1
```

- Messages with the same `MessageGroupId` are delivered **in order, one consumer at a time**. Different groups run in parallel. So parallelism = number of distinct groups.
- A single hot group (for example everything in one group ID) caps you at one-consumer speed. Choose a key with many values (customer ID, order ID).
- If a message in a group keeps failing it **blocks that group** until it moves to the DLQ.

### Security basics

- **Encryption at rest** is on by default with SQS-managed keys (SSE-SQS). You can choose a KMS key (SSE-KMS) for audit and key control.
- **In transit:** use HTTPS. You can enforce with `aws:SecureTransport` in the queue policy.
- Access: IAM policy on the caller **or** a queue policy. Same-account needs either; cross-account needs both sides.

### Pricing model

| You pay for | Notes |
|---|---|
| Requests | Per million requests. First 1 million per month free. Each 64 KB chunk of payload counts as one request. |
| Standard vs FIFO | FIFO costs more per request. |
| Data transfer out | Standard AWS data transfer rates. In-Region to EC2 or Lambda is free. |
| SSE-KMS | KMS request charges |
| Extended client | S3 costs for large payloads |

Levers: long polling, batching, right-sized visibility timeout. Check the SQS pricing page for current per-million prices.

### Monitoring and troubleshooting

Key CloudWatch metrics:

| Metric | Meaning | Alarm idea |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Backlog waiting | Growing for 10 min |
| `ApproximateAgeOfOldestMessage` | How long the oldest waits | Above your SLA |
| `ApproximateNumberOfMessagesNotVisible` | In flight | Near 120,000 (standard) limit |
| `NumberOfMessagesSent` / `Deleted` | Flow | Sent much more than deleted |
| DLQ `ApproximateNumberOfMessagesVisible` | Poison messages | Greater than 0 |

| Symptom | Cause | Fix |
|---|---|---|
| Same message processed many times | Visibility timeout shorter than work time, or no delete | Raise timeout, call `ChangeMessageVisibility`, delete after success, make idempotent |
| `OverLimit` error on receive | Too many in-flight messages (120,000 standard / 20,000 FIFO) | Delete faster, add consumers |
| `AccessDenied` | Missing IAM or queue policy | Fix policy; for SSE-KMS add key permissions |
| `InvalidParameterValue` on FIFO send | Missing `MessageGroupId` | Add it |
| Messages disappear | Retention expired or DLQ with short retention | Raise retention |
| Empty receives but backlog exists | Short polling sampling | Use long polling |
| Lambda errors but queue keeps refilling | No partial batch response | Return `batchItemFailures` |

## 🔴 Level 3 - Architect: designing with it

### Design patterns

| Pattern | Idea |
|---|---|
| **Queue-based load leveling** | Queue absorbs bursts so the backend runs at steady speed. |
| **Competing consumers** | Many workers read one queue for horizontal scale. |
| **Fan-out (SNS + SQS)** | Topic to many queues, each with independent consumption. |
| **Claim check** | Store the big payload in S3, send the key in SQS. |
| **Priority** | Use separate queues per priority; consumers poll high first. SQS has no built-in priority. |
| **Request-reply** | Temporary reply queues or a correlation ID, usually better handled by APIs. |
| **Delay / retry with backoff** | Send back with `DelaySeconds` or `ChangeMessageVisibility` growing each time. |
| **Idempotent receiver** | Store processed IDs (DynamoDB conditional write) to ignore duplicates. |
| **Scale on backlog per instance** | Auto Scaling policy on `ApproximateNumberOfMessagesVisible / running instances`. |

### SQS vs the other options

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| SQS standard | Simple, huge scale, cheap, pull-based buffering | Duplicates, no order | Default for work queues |
| SQS FIFO | Order and dedup | Lower throughput, cost, group blocking | Financial steps, per-entity order |
| SNS ([076-sns](../076-sns/README.md)) | Push to many | No buffering by itself | Broadcast |
| EventBridge ([074-eventbridge](../074-eventbridge/README.md)) | Content routing | Not a buffer | Routing many event types |
| Kinesis ([077-kinesis-streams](../077-kinesis-streams/README.md)) | Ordered, replayable, multiple readers | Shard management, no per-message delete/redrive | Streams and analytics |
| Amazon MQ (ActiveMQ/RabbitMQ) | Standard protocols (AMQP, MQTT) | You size brokers | Lift and shift existing apps |
| MSK (Kafka) | Huge ecosystem | Operational weight | Kafka skills/needs |

Key difference from Kinesis: SQS **deletes** messages after processing and each message goes to one consumer; streams **retain** records for many readers who track their own position.

### Reliability, HA and SLA

- Messages are stored across multiple AZs in a Region automatically. No setup.
- The service is regional; for **DR** across Regions you must replicate yourself (producer dual-write, or SNS/EventBridge to queues in two Regions). SQS has no built-in cross-Region replication.
- Check the SLA page for the current uptime commitment.
- Design the consumer to be **idempotent** because even FIFO can redeliver after a visibility timeout in the processing, only the send side is deduplicated.

### Security and IAM

- Least-privilege IAM: producers get only `sqs:SendMessage` on one queue ARN; consumers get `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:ChangeMessageVisibility`, `sqs:GetQueueAttributes`.
- Queue policies for cross-account and service principals (SNS, EventBridge, S3). Always add `aws:SourceArn` or `aws:SourceAccount` conditions to prevent the confused deputy problem.
- SSE-KMS: the producer and consumer roles need `kms:GenerateDataKey` and `kms:Decrypt`. Service principals (SNS, EventBridge) also need access to the key.
- Use a **VPC interface endpoint** (PrivateLink) so private workloads reach SQS without a NAT gateway.
- Do not put secrets in message bodies.

### Cost levers

- Long polling (up to 20 s) to avoid empty receives.
- Batch of 10 for send, receive and delete.
- Many consumers polling an idle queue cost money: scale to zero with Lambda or use scaling on backlog.
- Compress or use claim check to keep each message within 64 KB chunks (each chunk is billed as a request).
- Avoid FIFO unless you need it.

### Quotas and limits (verified on docs; check for updates)

| Item | Value |
|---|---|
| Message size | up to 1 MiB (1,048,576 bytes) |
| Retention | 60 s to 14 days, default 4 days |
| Visibility timeout | 0 s to 12 h, default 30 s |
| Delay | 0 to 15 min |
| Batch | 10 messages per request |
| Message attributes | 10 per message |
| In-flight messages | about 120,000 standard, 20,000 FIFO |
| Queue name | up to 80 chars |
| FIFO (default mode) | 300 API calls/s per partition per action, 3,000 msgs/s with batching |
| FIFO high throughput | Region dependent, e.g. up to 70,000 TPS non-batched in us-east-1 (docs) |
| Standard throughput | Nearly unlimited |
| Dedup window (FIFO) | 5 minutes |
| Queues per account | no practical limit |

### When NOT to use SQS

- **Multiple independent consumers need the same message** without SNS/EventBridge in front: use SNS fan-out or a stream.
- **Replay** of history: use Kinesis or Kafka.
- **Sub-millisecond latency** or **request/response**: call the service directly.
- **Strict global order**: a single FIFO group is a bottleneck; reconsider the design.
- **Huge payloads**: use S3 plus a pointer.

### Equivalents

| AWS | GCP | Azure |
|---|---|---|
| SQS standard | Pub/Sub (pull subscription) | Storage Queues / Service Bus queues |
| SQS FIFO | Pub/Sub with ordering keys | Service Bus sessions |
| SQS DLQ | Pub/Sub dead letter topic | Service Bus dead-letter sub-queue |

### Anti-patterns

- **Polling an empty queue in a tight loop** with short polling.
- **Visibility timeout shorter than processing time.**
- **No DLQ**, so a poison message loops forever and burns money.
- **One FIFO group ID for everything.**
- **Using a queue as a database** (query, update messages).
- **Relying on order in standard queues.**
- **Retry storms:** consumers hammering a failing downstream. Use backoff and a concurrency cap.
- **DLQ with short retention** that silently deletes evidence.

## 🌍 Real-world example

**Story:** "PhotoPress" lets users upload photos that must be resized into 4 sizes. Normal load is 20 uploads a minute. On a viral day it is 3,000 a minute.

```mermaid
flowchart LR
    U["Upload to S3"] -->|event| Q["SQS: resize-jobs"]
    Q --> L["Lambda resizers (max concurrency 50)"]
    L --> O["S3 thumbnails"]
    Q -.5 failures.-> D["DLQ (14 days) + alarm"]
```

Settings and reasoning:
- Resize takes about 8 s, Lambda timeout 30 s, so queue **visibility timeout = 180 s** (6x).
- Batch size 5, partial batch failures on.
- Max concurrency 50 protects a licensed image library that allows 50 parallel calls.
- Capacity: 50 concurrent resizers at 8 s each handle about 6 jobs per second (about 375 a minute). At 3,000 a minute the backlog grows by about 2,600 jobs a minute, then drains after the spike. Nothing is lost; users just wait longer for thumbnails. Raise the concurrency cap (if the library allows) to shorten that wait.
- Cost: even a full day at that peak is about 4.3 million uploads, each about 3 requests (send, receive, delete), roughly 13 million requests, a few dollars at published rates (check the pricing page).
- A corrupted file fails 5 times, goes to the DLQ, and an alarm pages a developer, who fixes the code and redrives.

## 🧹 Clean up

```bash
aws sqs delete-queue --queue-url https://sqs.us-east-1.amazonaws.com/123456789012/my-first-queue --region us-east-1
aws sqs delete-queue --queue-url https://sqs.us-east-1.amazonaws.com/123456789012/my-orders-dlq --region us-east-1
aws sqs delete-queue --queue-url https://sqs.us-east-1.amazonaws.com/123456789012/my-orders.fifo --region us-east-1
```

An idle queue costs nothing, but remove event source mappings and alarms you created too. (`aws lambda delete-event-source-mapping --uuid <uuid>`).

## ⚠️ Common mistakes

- Forgetting `DeleteMessage`, so everything is processed again and again.
- Using the message `Id` instead of the **receipt handle** to delete.
- Visibility timeout lower than the work time.
- No DLQ; or DLQ on the Lambda function instead of the queue.
- Not using partial batch responses with Lambda.
- Assuming order or exactly-once on a standard queue.
- Putting all FIFO messages in one group.
- Missing queue policy when SNS/EventBridge/S3 send to the queue.
- Forgetting KMS permissions with SSE-KMS.
- Polling with short polling at scale.

## ✅ Check yourself

1. What happens to a message if the consumer crashes before deleting it?
2. What is long polling and why use it?
3. When would you pick FIFO over standard?
4. (Architect) A Lambda consumer processes 1 message in 100 slowly and the same messages appear repeatedly. Diagnose and fix.
5. (Architect) You need three teams each to process every order, at their own pace. Design it.

<details><summary>Answers</summary>

1. After the visibility timeout expires it becomes visible again and another consumer receives it (receive count goes up). After `maxReceiveCount` it goes to the DLQ.
2. A receive call waits up to 20 seconds for a message. It reduces empty responses, cost and latency issues of short polling.
3. When order within a key and deduplication matter and throughput fits FIFO limits.
4. Visibility timeout is shorter than function time or retries. Set queue timeout to at least 6x function timeout, enable partial batch response, add DLQ with `maxReceiveCount`, make handler idempotent.
5. SNS topic with three SQS subscriptions (fan-out), each with own DLQ and consumers. Optionally EventBridge for filtering.
</details>

## 🎤 Interview questions

<details><summary>1. Standard vs FIFO?</summary>
Standard: huge throughput, at-least-once, best-effort order. FIFO: order per message group, dedup within 5 minutes, limited throughput (higher in high throughput mode), name ends in `.fifo`.
</details>

<details><summary>2. How does the visibility timeout work?</summary>
A received message is hidden for the timeout. If deleted, it is gone. If not, it reappears. You can extend with `ChangeMessageVisibility`. Max 12 hours.
</details>

<details><summary>3. How do you handle poison messages?</summary>
A DLQ via a redrive policy with `maxReceiveCount`, alarms on DLQ depth, 14-day retention, fix then redrive.
</details>

<details><summary>4. How do you scale consumers?</summary>
Auto Scaling on backlog per instance, or Lambda event source mapping which scales with queue depth, with a max concurrency cap.
</details>

<details><summary>5. SQS vs Kinesis?</summary>
SQS: messages are consumed and deleted, one consumer per message, no ordering in standard. Kinesis: ordered records per shard retained for replay, many consumers each with their own position.
</details>

<details><summary>6. How to send a 5 MB payload?</summary>
Claim check: put it in S3 and send the object key, or use the SQS Extended Client Library which does this for payloads up to 2 GB.
</details>

## 📚 Official docs

- [What is Amazon SQS?](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [SQS message quotas](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html)
- [Visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [Dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [SQS pricing](https://aws.amazon.com/sqs/pricing/)

## 🔗 Related topics

- Previous: [074-eventbridge](../074-eventbridge/README.md)
- Next: [076-sns](../076-sns/README.md)
- Related: [070-lambda-basics](../070-lambda-basics/README.md), [071-lambda-advanced](../071-lambda-advanced/README.md), [077-kinesis-streams](../077-kinesis-streams/README.md), [078-event-driven-architectures](../078-event-driven-architectures/README.md)
