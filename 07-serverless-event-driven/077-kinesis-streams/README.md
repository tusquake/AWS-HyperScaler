# 077. Amazon Kinesis Data Streams

> Kinesis Data Streams is a managed, ordered, replayable log of records: many producers write in real time and many consumers read at their own position, for logs, clickstreams, IoT and analytics.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Not in the free tier. A stream bills by the hour while it exists (roughly a few cents an hour; check the pricing page). Delete it the same day, for a total of a few cents.

## 🧠 In plain English (real-world analogy)

Imagine a **conveyor belt in a parcel sorting hub that never stops, with several parallel lanes**.

- Workers place parcels (**records**) on the belt. A label on each parcel (the **partition key**) decides which **lane** (**shard**) it goes onto. Parcels with the same label always use the same lane, so their order is kept.
- The parcels are **not removed** when someone reads them. They stay on a long tape that is kept for 24 hours (or longer, up to a year).
- Several teams stand beside the belt. Each team keeps its own **bookmark** (the **checkpoint**) of where it has read up to. The billing team can be at parcel 900 while the analytics team is at parcel 400.
- If a team makes a mistake, it can **rewind** its bookmark and read the tape again.

| Analogy | Kinesis term |
|---|---|
| Parcel | Record |
| Lane | Shard |
| Label on parcel | Partition key |
| Position number on the lane | Sequence number |
| The tape kept for days | Retention period |
| A team with a bookmark | Consumer (with checkpoint) |
| A team with a private fast lane | Enhanced fan-out consumer |

**Where the analogy breaks:** real parcels are physical and can only be at one place. Here every consumer gets its own copy of the read. Reading never removes a record.

## 🤔 Why does this exist?

- **Real-time data is endless.** Clicks, sensor readings, logs and trades arrive constantly, thousands per second.
- **You need order.** Events for the same user or device must be seen in order.
- **Many readers.** Fraud detection, dashboards, archiving and alerting all want the same data, each at its own speed.
- **Replay.** After a bug you want to reprocess yesterday's data.
- **Queues delete messages; streams keep them.** SQS cannot give multiple independent readers or replay. A stream can.
- **Do not run Kafka yourself.** Kinesis gives a managed log without brokers to patch.

## ⚡ In one minute

- A **data stream** has **shards**. Each **provisioned** shard takes **1 MB/s or 1,000 records/s in** and gives **2 MB/s or 2,000 records/s out** (shared among classic consumers).
- Each record has a **partition key** (hashed to pick the shard), a **data blob** (up to **10 MiB** before base64, per current docs; older material says 1 MB), and gets a **sequence number**.
- Records are kept **24 hours by default**, extendable to **365 days**. Extended retention costs extra.
- Capacity modes: **On-demand** (AWS scales for you, pay per GB and per stream-hour) and **Provisioned** (you choose shards, pay per shard-hour and per PUT payload unit). On-demand also has an **Advantage** flavor with extra features and different pricing (check docs).
- Consumers: Lambda, Managed Service for Apache Flink, KCL apps, plain SDK. **Enhanced fan-out (EFO)** gives each registered consumer its own **2 MB/s per shard** pushed over HTTP/2.
- Ordering is **per shard (per partition key)**, not across the whole stream.
- Delivery is **at least once**: consumers must handle duplicates.
- Not to be confused with **Kinesis Data Firehose (now Amazon Data Firehose)**, which loads streams into S3, Redshift, OpenSearch and more with no consumers to write.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Stream | The named log you write to and read from. |
| Shard | One lane of the stream with fixed capacity. |
| Record | One item: partition key + data + sequence number. |
| Partition key | String you choose; its hash picks the shard. |
| Hash key range | The slice of the 128-bit hash space a shard owns. |
| Sequence number | Increasing ID per record inside a shard. |
| Retention | How long records stay readable (24 h to 365 days). |
| Producer | Anything writing records (SDK, KPL, agent, IoT). |
| Consumer | Anything reading records. |
| KPL / KCL | Kinesis Producer Library / Kinesis Client Library: helpers for batching writes and for shared, checkpointed reads. |
| Shard iterator | A pointer used to read from a position in a shard. |
| `TRIM_HORIZON` / `LATEST` / `AT_TIMESTAMP` | Where to start reading: oldest, newest, or a time. |
| Checkpoint | A saved "I have processed up to here" bookmark (KCL stores it in DynamoDB). |
| Enhanced fan-out | Dedicated read throughput per consumer, pushed to you. |
| Hot shard | One shard getting far more traffic than others. |
| Resharding | Splitting or merging shards to change capacity. |

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

1. A producer calls `PutRecord` or `PutRecords` with a **partition key** and data.
2. Kinesis computes an **MD5 hash** of the key. The 128-bit hash space is divided among the shards. The record is stored in the shard that owns that hash. Same key means same shard means ordered.
3. The shard stores the record durably across three Availability Zones and assigns a **sequence number**.
4. A consumer asks for a **shard iterator** at a position, then calls `GetRecords` in a loop (or subscribes with EFO and gets pushed records).
5. The record stays until retention expires, whether or not anyone read it.

Why designed this way: a log with fixed-size shards makes capacity **predictable** and ordering **cheap**. The cost of this design is that **you** must pick good partition keys and handle capacity per shard.

```mermaid
flowchart LR
    P1["Producer A"] --> S["Data stream"]
    P2["Producer B"] --> S
    subgraph S["Stream: clicks"]
        H1["Shard 1"]
        H2["Shard 2"]
        H3["Shard 3"]
    end
    S --> C1["Lambda: alerts"]
    S --> C2["Flink: analytics"]
    S --> C3["Firehose: S3 archive"]
```

### Provisioned vs on-demand

| | Provisioned | On-demand |
|---|---|---|
| You set | Number of shards | Nothing (AWS scales) |
| Scaling | You call `UpdateShardCount` or auto-scale it yourself | Automatic; default 4 MB/s write capacity, scales to far more (up to 10 GB/s write in us-east-1, us-west-2, eu-west-1 per docs) |
| Billing | Per shard-hour + per million PUT payload units | Per stream-hour + per GB written and read |
| Best for | Steady, predictable load | Spiky or unknown load, simple ops |
| Switch | Can switch modes twice per 24 hours per stream | same |

### First hands-on lab (cost: a few cents, delete after)

Region: **us-east-1**.

**Console steps**
1. **Kinesis** > **Data streams** > **Create data stream**.
2. Name `my-clicks`, capacity mode **Provisioned**, **1** shard. Create.
3. Wait until the status is **Active**.
4. Use **CloudShell** for the next commands.

**CLI**

```bash
aws kinesis create-stream --stream-name my-clicks --shard-count 1 --region us-east-1
aws kinesis wait stream-exists --stream-name my-clicks --region us-east-1

# write two records (data is base64 in CLI v2: use --cli-binary-format raw-in-base64-out)
aws kinesis put-record --stream-name my-clicks --partition-key user-1 \
  --data '{"page":"/home"}' --cli-binary-format raw-in-base64-out --region us-east-1
aws kinesis put-record --stream-name my-clicks --partition-key user-1 \
  --data '{"page":"/cart"}' --cli-binary-format raw-in-base64-out --region us-east-1

# read from the start
SHARD=$(aws kinesis list-shards --stream-name my-clicks --region us-east-1 \
        --query 'Shards[0].ShardId' --output text)
IT=$(aws kinesis get-shard-iterator --stream-name my-clicks --shard-id $SHARD \
     --shard-iterator-type TRIM_HORIZON --region us-east-1 --query ShardIterator --output text)
aws kinesis get-records --shard-iterator $IT --region us-east-1
```

✅ **You should see:** each `put-record` returns `ShardId` and a `SequenceNumber`. `get-records` returns two records with `Data` base64-encoded (decode with `base64 --decode`), the later one with a higher sequence number, plus `NextShardIterator` and `MillisBehindLatest`.

**What just happened?** Both records used key `user-1`, so they landed in the same shard in order. Reading did not remove them: run `get-records` again from `TRIM_HORIZON` and you will see them again.

## 🟡 Level 2 - Practitioner: using it for real

### Capacity maths (provisioned)

Each shard: **write 1 MB/s or 1,000 records/s**, **read 2 MB/s** (shared by all non-EFO consumers), **5 `GetRecords` calls per second**.

Example: 5,000 events per second, each 2 KB:

- Writes: 5,000 x 2 KB = 10 MB/s, 5,000 records/s. By bytes you need 10 shards, by records 5 shards. Take the larger: **10 shards**, plus headroom (say 12).
- Reads: 12 shards give 12 x 2 = 24 MB/s of shared read capacity. Three classic consumers that each read everything need 3 x 10 = 30 MB/s. That is more than 24, so they get throttled. Use **enhanced fan-out** (2 MB/s per shard **per consumer**, so 24 MB/s each).

If you exceed limits you get **`ProvisionedThroughputExceededException`**. The fix is more shards, a better key, retries with backoff and batching.

### Choosing a partition key

| Key choice | Effect |
|---|---|
| High-cardinality (user ID, device ID, order ID) | Even spread. Ordered per user. |
| Low-cardinality (country, event type) | **Hot shards**. One shard saturates while others idle. |
| Random UUID | Perfect spread, **no** per-entity order |
| Same key for everything | One shard gets it all |

If a few keys are hot, add a **random suffix** (`user-1#0..9`) and merge in the consumer (you lose strict order for that key).

### Writing records well

- Use **`PutRecords`** (up to **500 records** and 10 MiB per call) and check `FailedRecordCount`: failed records must be retried by you. They are not an overall error.
- The **KPL** batches and aggregates many small records into one for you (and the KCL de-aggregates). It adds a little latency (`RecordMaxBufferedTime`).
- Records over 1 MB are now allowed up to 10 MiB, but treat that as exceptional (burst capacity). For big blobs use S3 and put the key in the record.
- IoT devices can use AWS IoT Core rules to write to a stream.

### Reading records: your options

| Consumer | How | Good for |
|---|---|---|
| **Lambda** (event source mapping) | Lambda polls shards for you, one batch at a time per shard (parallelization factor up to 10) | Simple processing, alerts |
| **KCL application** (Java, with multi-language daemon) | Balances shards across workers, checkpoints in DynamoDB | Custom long-running apps (ECS/EC2) |
| **Managed Service for Apache Flink** | SQL/Java/Python stream processing | Windows, joins, aggregations |
| **Amazon Data Firehose** | Fully managed delivery to S3/Redshift/OpenSearch/Splunk/HTTP | Archive without code |
| **Plain SDK** | `GetRecords` loop | Learning, tools |

**Shared vs enhanced fan-out:**

| | Shared throughput (`GetRecords`) | Enhanced fan-out |
|---|---|---|
| Read capacity | 2 MB/s per shard shared by all consumers | 2 MB/s per shard **per registered consumer** |
| Method | Pull (HTTP, ~200 ms typical latency) | Push over HTTP/2 (~70 ms typical) |
| Consumers limit | no registration | up to 20 registered (more on On-demand Advantage) |
| Cost | included | per consumer-shard-hour + per GB |

### Lambda as consumer

```bash
aws lambda create-event-source-mapping --function-name process-clicks \
  --event-source-arn arn:aws:kinesis:us-east-1:123456789012:stream/my-clicks \
  --starting-position LATEST --batch-size 100 \
  --maximum-batching-window-in-seconds 5 \
  --bisect-batch-on-function-error \
  --maximum-retry-attempts 3 \
  --destination-config '{"OnFailure":{"Destination":"arn:aws:sqs:us-east-1:123456789012:clicks-failures"}}'
```

Important behavior: **one bad record blocks its shard.** Lambda retries the batch until success or until the records expire. So set:

- `MaximumRetryAttempts` (a finite number),
- `BisectBatchOnFunctionError` (splits the batch to isolate the bad record),
- an **on-failure destination** (SQS or SNS) so failed batches are saved,
- `FunctionResponseTypes: ReportBatchItemFailures` to checkpoint partway.

Watch the **`IteratorAge`** metric: it is how old the last processed record is. A growing iterator age means the consumer is falling behind, and if it nears the retention period you will **lose data**.

### Resharding (provisioned)

- `UpdateShardCount` with `UNIFORM_SCALING` doubles or halves shards. Or `SplitShard` / `MergeShards` for hot or cold shards.
- When a shard splits, the parent shard becomes **closed**. Consumers must finish reading the parent **before** reading the children to keep order (the KCL does this).
- Limits exist on how often and how far you can scale in one go (check `UpdateShardCount` docs).
- On-demand mode does this for you.

### Retention, encryption and access

```bash
aws kinesis increase-stream-retention-period --stream-name my-clicks \
  --retention-period-hours 168 --region us-east-1
aws kinesis start-stream-encryption --stream-name my-clicks \
  --encryption-type KMS --key-id alias/aws/kinesis --region us-east-1
```

- Retention: 24 hours default, up to 8,760 hours (365 days). Beyond 24 hours costs extra; beyond 7 days is long-term retention priced differently.
- **Server-side encryption** with KMS is optional and recommended.
- IAM: `kinesis:PutRecord(s)` for producers; `kinesis:GetRecords`, `GetShardIterator`, `DescribeStream`, `ListShards` for consumers; `SubscribeToShard` for EFO.
- Resource policies can allow cross-account access.

### Pricing model

| You pay for | Provisioned | On-demand |
|---|---|---|
| Capacity | Per shard-hour | Per stream-hour |
| Writes | Per million PUT payload units (each 25 KB chunk) | Per GB ingested |
| Reads | Free (standard) | Per GB retrieved |
| Extended retention | Per shard-hour (24 h to 7 days) and long-term per GB-month | Per GB-month |
| Enhanced fan-out | Per consumer-shard-hour + per GB retrieved | per GB retrieved |
| Data transfer | Standard AWS rates across Regions/Internet | same |

There is no free tier. Check the Kinesis Data Streams pricing page for current numbers. Rule of thumb: provisioned is cheaper at steady high load; on-demand wins for spiky or small/unknown load.

### Monitoring and troubleshooting

| Metric | Meaning | Alarm idea |
|---|---|---|
| `IncomingBytes` / `IncomingRecords` | Write volume | Near 80 percent of capacity |
| `WriteProvisionedThroughputExceeded` | Writer throttled | Greater than 0 for several minutes |
| `ReadProvisionedThroughputExceeded` | Reader throttled | Greater than 0 |
| `GetRecords.IteratorAgeMilliseconds` | Consumer lag | Above 50 percent of retention |
| `GetRecords.Success`, `PutRecords.FailedRecords` | Health | Failed greater than 0 |
| Enhanced shard-level metrics | Per-shard hot spot detection | Turn on with `enable-enhanced-monitoring` |

| Symptom | Cause | Fix |
|---|---|---|
| `ProvisionedThroughputExceededException` on write | Shard at 1 MB/s or 1,000 rec/s, or hot key | Add shards, change key, batch, backoff |
| One shard busy, others idle | Hot key | Better key or split hot shard |
| Consumer falling behind (high iterator age) | Slow processing | Parallelization factor, more KCL workers, EFO, faster code |
| Lambda stuck on same records | Poison record blocks shard | Bisect, max retries, on-failure destination |
| Duplicate records | Producer retries or consumer restart | Idempotent processing, dedupe key |
| `ExpiredIteratorException` | Iterator older than 5 minutes | Get a new one |
| Reads return empty but lag exists | Reading wrong position, `LATEST` vs `TRIM_HORIZON` | Use `TRIM_HORIZON` or `AT_TIMESTAMP` |
| `PutRecords` partial failure | Some records throttled | Retry only the failed entries |

## 🔴 Level 3 - Architect: designing with it

### Design patterns

| Pattern | Idea |
|---|---|
| **Lambda architecture-lite / Kappa** | One stream is the source of truth; stream processors build views; replay to rebuild. |
| **Stream to S3 data lake** | Firehose (or Kinesis to S3 delivery) writes Parquet; Athena queries it (see the data and analytics section of this repo). |
| **Real-time aggregation** | Flink windows compute per-minute metrics into DynamoDB or OpenSearch. |
| **Fan-out with EFO** | Each team registers a consumer for isolated throughput. |
| **Ordering per entity** | Partition key = entity ID. |
| **Change data capture** | DynamoDB Streams or DMS CDC to Kinesis for downstream sync. |
| **Dead-letter on failure** | Lambda on-failure destination to SQS; replay from there. |
| **Claim check** | Large payloads in S3; stream carries pointers. |
| **Buffer for databases** | Stream absorbs spikes ahead of a database consumer (ordered, unlike SQS standard). |

### Kinesis vs the alternatives

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Kinesis Data Streams | Ordered per key, replay, many readers, managed, deep AWS integrations | Shard planning (provisioned), per-shard limits, 365-day max retention | Real-time AWS-native streaming |
| SQS ([075-sqs](../075-sqs/README.md)) | Simple, per-message delete/retry, DLQ, scales without partitions | No replay, one consumer group, no strict order on standard | Work queues |
| SNS ([076-sns](../076-sns/README.md)) | Fan-out push | No retention | Notifications |
| EventBridge ([074-eventbridge](../074-eventbridge/README.md)) | Routing and filtering | No ordering, lower throughput | Event routing |
| Amazon MSK (Kafka) | Kafka API and ecosystem, long retention, large messages | You manage more (sizing, versions) | Existing Kafka skills or tools |
| Amazon Data Firehose | Zero-code delivery to S3 and others | Near real time (buffering seconds to minutes), no custom consumers | Just load data into storage |

### Reliability, HA and SLA

- Data is replicated synchronously across **three AZs** in the Region. Check the SLA page for the current commitment.
- Consumers are **at least once**. Design idempotent writes (conditional put keyed by sequence number or business ID).
- Producers should retry with backoff; use `PutRecords` and re-send only failed entries.
- **Lag is the main reliability risk:** if consumers stay behind longer than retention, data is lost. Alarm on iterator age at 50 percent of retention; consider longer retention for important streams.
- **DR across Regions:** Kinesis has no built-in cross-Region replication. Options: producers write to two Regions; a Lambda or Flink app copies from the primary; or Firehose to S3 with S3 cross-Region replication ([048-s3-replication-and-performance](../../05-storage-and-databases/048-s3-replication-and-performance/README.md)) for archival recovery.
- Test resharding and consumer scale-out before launch.

### Security and IAM

- Least-privilege per role: producers only `PutRecord(s)` on one stream ARN; consumers read-only; EFO consumers need `SubscribeToShard` on the consumer ARN.
- **Encrypt with KMS** (customer managed key when you need audit/rotation control); grant producers/consumers key use.
- **VPC endpoint** (interface, PrivateLink) so private workloads use Kinesis without NAT.
- Cross-account access via stream resource policy or role assumption.
- CloudTrail logs control-plane calls (see [092-cloudtrail](../../10-observability/092-cloudtrail/README.md)); records themselves are not logged. Do not put secrets or unmasked PII in records.

### Cost levers

- **Right mode:** provisioned for steady heavy load; on-demand for spiky or low. Reevaluate with real metrics (you can switch twice per day).
- **Aggregate small records** with KPL to use PUT payload units efficiently (each unit is 25 KB).
- **Compress** payloads (gzip or snappy) if consumers can decompress.
- **Retention:** keep 24 hours unless you must replay; extended retention adds up.
- **EFO** is billed per consumer: use it only for consumers that need isolation.
- **Delete test streams**: an idle stream still bills hourly.
- Land cold data in S3 via Firehose and keep the stream short-lived.

### Quotas and limits (from the current docs)

| Item | Value |
|---|---|
| Provisioned shard write | 1 MB/s or 1,000 records/s |
| Provisioned shard read | 2 MB/s or 2,000 records/s (shared), 5 `GetRecords` calls/s |
| Record data payload | up to 10 MiB before base64 (intermittent large records use burst capacity) |
| `PutRecords` | up to 500 records per request, 10 MiB per request |
| `GetRecords` | up to 10,000 records and 10 MB per call |
| Retention | 24 hours to 365 days |
| Registered EFO consumers | 20 per stream (Provisioned and On-demand Standard), 50 on On-demand Advantage |
| On-demand streams per account | default 50 (raise via support) |
| Provisioned shard quota | default 20,000 in us-east-1, us-west-2, eu-west-1; 1,000 or 6,000 elsewhere (adjustable) |
| On-demand throughput | default write 4 MB/s, scales up to 10 GB/s write / 20 GB/s read in the big three Regions, 200 MB/s write elsewhere |
| Mode switch | twice per 24 hours per stream |
| Shard iterator lifetime | 5 minutes |
| `CreateStream` | 5 TPS per account, max 5 streams in CREATING state |

### When NOT to use Kinesis Data Streams

- You just want a **work queue** with retries and DLQ: SQS is simpler and cheaper.
- You want only to **load data into S3 or Redshift**: use Firehose alone.
- You need **content routing** to many targets: EventBridge.
- Very low volume with sporadic events: an on-demand stream still has an hourly charge; SQS or EventBridge is cheaper.
- You need **Kafka protocol compatibility** or retention longer than a year: MSK.
- Sending **push notifications** to people: SNS.

### Equivalents

| AWS | GCP | Azure |
|---|---|---|
| Kinesis Data Streams | Pub/Sub (with ordering keys) / Dataflow sources | Event Hubs |
| Managed Service for Apache Flink | Dataflow | Stream Analytics / Azure Databricks |
| Firehose | Pub/Sub to BigQuery / Cloud Storage subscriptions | Event Hubs Capture |
| MSK | Managed Kafka (Google Cloud Managed Service for Apache Kafka) | Event Hubs Kafka endpoint |

### Anti-patterns

- **Low-cardinality partition key** (hot shard).
- **Ignoring `FailedRecordCount`** on `PutRecords` (silent data loss).
- **Forgetting consumer lag alarms.**
- **Lambda consumer with infinite retries** and no failure destination.
- **Many classic consumers sharing 2 MB/s** instead of EFO.
- **Using Kinesis as a database**: it is a log, not a query engine.
- **One stream per tiny event type** (cost and ops) instead of one stream with a type field.
- **Resharding without considering parent/child ordering.**

## 🌍 Real-world example

**Story:** "RideNow" tracks 60,000 vehicles that each send a GPS ping every 2 seconds. That is 30,000 records per second, about 300 bytes each, so about 9 MB/s.

Sizing: by bytes 9 shards, by record count 30 shards (30,000 / 1,000). **Records per second is the limiting factor**, so 30 shards, or 36 with headroom. Aggregating 10 pings per record (KPL) at the device gateway cuts it to 3,000 records/s and about 9 MB/s: then 9 to 10 shards. Same data, about a quarter of the shards.

```mermaid
flowchart LR
    V["60,000 vehicles"] --> G["Gateway (KPL aggregation)"]
    G -->|"key = vehicleId"| K["Kinesis: gps, 12 shards, 24 h retention"]
    K -->|EFO| F["Flink: geofence alerts"]
    K -->|EFO| D["Lambda: update live map in DynamoDB"]
    K --> FH["Firehose to S3 Parquet"]
    FH --> A["Athena: trip analytics"]
    D -.failed batches.-> Q["SQS failure queue"]
```

Reasoning:
- Key = `vehicleId` keeps each vehicle's pings in order and spreads load over 60,000 values (no hot shard).
- Three independent consumers each need full read speed, so **EFO**.
- Retention 24 hours is enough because archival goes to S3. Iterator age alarm at 12 hours.
- Lambda failures go to SQS, so one bad ping never blocks a shard.
- Cost shape: 12 shards x 24 h x 30 days is about 8,640 shard-hours a month plus PUT units plus EFO charges. Compare with on-demand using the pricing page before deciding. Because load is steady (rush hours rise, but not wildly), provisioned is likely cheaper.

## 🧹 Clean up

```bash
aws kinesis delete-stream --stream-name my-clicks --region us-east-1 --enforce-consumer-deletion
aws kinesis describe-stream-summary --stream-name my-clicks --region us-east-1   # expect ResourceNotFoundException
aws lambda delete-event-source-mapping --uuid <uuid>   # only if you created one
```

An idle stream keeps billing hourly until deleted. Also remove any KCL DynamoDB tables and Firehose streams you made.

## ⚠️ Common mistakes

- Choosing a low-cardinality partition key.
- Not checking `FailedRecordCount` after `PutRecords`.
- Sizing only by MB/s and forgetting the 1,000 records/s limit.
- Letting consumers fall behind until records expire.
- Poison record blocking a Lambda shard.
- Expecting order across shards.
- Expecting reads to delete records.
- Using shared throughput with several consumers and being throttled.
- Forgetting the stream bills hourly even with no traffic.
- Not making consumers idempotent.

## ✅ Check yourself

1. What decides which shard a record goes to?
2. Do records disappear after a consumer reads them?
3. What is the default retention and the maximum?
4. (Architect) 20,000 records/s of 500 bytes each. How many provisioned shards at minimum, and what would you do to reduce them?
5. (Architect) Your Lambda consumer's iterator age keeps rising. Give four possible actions.

<details><summary>Answers</summary>

1. The MD5 hash of the partition key, mapped to the shard that owns that hash range.
2. No. They stay until retention expires. Each consumer tracks its own position.
3. 24 hours default; up to 365 days (extra cost).
4. Bytes: 10 MB/s needs 10 shards. Records: 20,000 / 1,000 = 20 shards. Minimum 20. Aggregate records with KPL (for example 10 per record) to cut the record rate, then bytes dominate at about 10 shards. Or use on-demand.
5. Increase parallelization factor, optimize function speed, increase batch size, add shards (split) so more parallel readers exist, use EFO, fix a poison record with bisect and max retries.
</details>

## 🎤 Interview questions

<details><summary>1. Kinesis Data Streams vs SQS?</summary>
Streams retain records, preserve order per partition key, allow many independent consumers and replay. SQS deletes messages after processing, has per-message retry and DLQ, and one consumer group per queue. Streams need capacity planning; SQS scales automatically.
</details>

<details><summary>2. What is a hot shard and how do you fix it?</summary>
One shard receiving more than its share because of a skewed partition key. Use a higher-cardinality key, add a random suffix, or split the shard.
</details>

<details><summary>3. Shared vs enhanced fan-out?</summary>
Shared: all consumers split 2 MB/s per shard with pull. EFO: each registered consumer gets its own 2 MB/s per shard, pushed via HTTP/2, at extra cost.
</details>

<details><summary>4. Provisioned or on-demand?</summary>
Provisioned for steady, predictable heavy workloads (cheaper). On-demand for spiky or unknown traffic and less operations. You can switch twice a day.
</details>

<details><summary>5. How do you guarantee no data loss?</summary>
Retry failed `PutRecords` entries, encrypt and replicate across AZs (built in), alarm on iterator age, set retention longer than your worst outage, idempotent consumers, on-failure destinations, and archive to S3.
</details>

<details><summary>6. What is the difference between Data Streams and Firehose?</summary>
Data Streams is a log you build consumers for, with replay. Firehose is a no-code delivery service that buffers and loads into S3, Redshift, OpenSearch and more.
</details>

## 📚 Official docs

- [What is Amazon Kinesis Data Streams?](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)
- [Quotas and limits](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html)
- [Kinesis Data Streams pricing](https://aws.amazon.com/kinesis/data-streams/pricing/)
- [Using Lambda with Kinesis](https://docs.aws.amazon.com/lambda/latest/dg/with-kinesis.html)

## 🔗 Related topics

- Previous: [076-sns](../076-sns/README.md)
- Next: [078-event-driven-architectures](../078-event-driven-architectures/README.md)
- Related: [075-sqs](../075-sqs/README.md), [074-eventbridge](../074-eventbridge/README.md), [071-lambda-advanced](../071-lambda-advanced/README.md), [048-s3-replication-and-performance](../../05-storage-and-databases/048-s3-replication-and-performance/README.md)
