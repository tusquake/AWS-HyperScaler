# 111. Kinesis Firehose and MSK

> Amazon Data Firehose (formerly Kinesis Data Firehose) delivers streaming data into S3, Redshift, OpenSearch and more with no code. Amazon MSK is managed Apache Kafka for building real-time streaming platforms.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Firehose lab is cents; an MSK cluster is billed per broker-hour and is the costly part (a minimum Provisioned cluster is several dollars per day, so create it only if needed and delete it at once; check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Picture a **city's water system**. Rain, rivers and factories all produce water continuously. You do not want to carry buckets one by one.

- **Firehose** is a **delivery truck service with scheduled pickups**: pipes feed a holding tank, and every minute or when the tank is full, a truck delivers a batch to a warehouse (S3), a factory (Redshift) or a search shop (OpenSearch). You do not drive the truck, you just point to the address.
- **MSK (Kafka)** is the **city's main pipe network with many taps**. Water (events) flows through named pipes (**topics**), many neighborhoods (consumers) can tap in at their own pace, and each tap remembers exactly how much it has drunk (**offset**). Water stays in the pipe for days so a new neighborhood can replay it.

| Water analogy | Streaming term |
|---|---|
| Rain/river/factory output | **Producers** (apps, devices, logs) |
| Holding tank with timed truck pickups | **Firehose buffer** (size and time) |
| Delivery address | **Destination** (S3, Redshift, OpenSearch, Iceberg, HTTP...) |
| Named pipe | **Kafka topic** |
| Pipe split into parallel lanes | **Partitions** |
| Each neighborhood's meter reading | **Consumer offset** |
| Group of neighborhoods sharing the water fairly | **Consumer group** |
| Pump station | **Kafka broker** |
| Water kept for days in the pipe | **Retention** |

> 💡 **Where the analogy breaks:** Firehose is **delivery-oriented** (near real-time, batch-y, not for custom consumers). Kafka is a **platform**: many independent consumers can read the same data at different times, and it keeps order within a partition.

---

## 🤔 Why does this exist?

- **Data arrives continuously.** Clicks, logs, IoT readings, payments. Waiting for nightly batch loads means stale insights.
- **Writing one file per event to S3 is a disaster** (millions of tiny files). Something must batch, compress and convert.
- **Systems need to be decoupled.** If a producer talks straight to five consumers, every change breaks something. A durable log in the middle fixes this.
- **Replay matters.** After a bug, you want to re-run the last 3 days of events.
- **Running Kafka yourself is hard:** brokers, ZooKeeper/KRaft, upgrades, replication, patching, disks. MSK runs it for you.

---

## ⚡ In one minute

- **Amazon Data Firehose**: fully managed, no-code **delivery** from sources to destinations with buffering, optional transformation (Lambda), format conversion (to Parquet/ORC), and compression. Near real-time, not sub-second.
- Sources: **Direct PUT** (SDK/agent), **Kinesis Data Streams**, **Amazon MSK**, plus AWS service integrations (CloudWatch Logs, WAF logs, IoT and others).
- Destinations: **S3**, **Redshift**, **OpenSearch Service/Serverless**, **Apache Iceberg tables**, **Splunk**, **HTTP endpoints** (Datadog and others), **Snowflake**.
- **Amazon MSK**: managed **Apache Kafka** (open source protocol, so existing Kafka clients work). Types: **Provisioned** (Standard or Express brokers) and **MSK Serverless**. Plus **MSK Connect** (managed Kafka Connect).
- **Kinesis Data Streams** (see the previous streaming topic) is the AWS-native alternative to Kafka.
- Choose **Firehose** to land data in a store with minimal work. Choose **MSK** when you need Kafka compatibility, multiple consumers, replay, and stream processing.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Event / record / message** | One small piece of data, like a click or a log line. |
| **Stream** | A continuous flow of events. |
| **Producer / consumer** | Program that writes events / reads events. |
| **Delivery stream (Firehose)** | The Firehose pipeline you create: source to destination. |
| **Buffer hints** | Size (MB) and interval (seconds) at which Firehose flushes a batch. |
| **Dynamic partitioning** | Firehose groups data into S3 folders by field values (for example `customer_id`). |
| **Record format conversion** | JSON to Parquet or ORC using a Glue table schema. |
| **Backup / error prefix** | S3 location for failed or raw records. |
| **Kafka cluster** | Set of brokers that store and serve topics. |
| **Broker** | One Kafka server. |
| **Topic** | A named feed of events. |
| **Partition** | A slice of a topic. Gives parallelism and ordering within the slice. |
| **Replication factor** | How many brokers keep a copy of each partition (typically 3). |
| **Leader / follower** | One replica handles reads/writes (leader), others copy (followers). |
| **Offset** | Position of a record within a partition. |
| **Consumer group** | Consumers sharing a topic's partitions so each record is processed once per group. |
| **Retention** | How long Kafka keeps records (time or size). |
| **MSK Connect** | Managed Kafka Connect: move data between Kafka and other systems (S3, databases) with connectors. |
| **KRaft** | Kafka's newer built-in metadata management replacing ZooKeeper. |
| **Schema Registry** | Stores event schemas (AWS Glue Schema Registry works with MSK). |

---

## 🟢 Level 1 - Beginner: the basics

### Firehose: the mental model

Firehose is a **managed buffer with a delivery agent**.

1. Producers send records to the delivery stream (up to 1,000 KiB per record).
2. Firehose **buffers** records until either the **size** or the **time** threshold is reached, whichever comes first.
3. Optionally it **transforms** (Lambda), **converts format** (JSON to Parquet), **compresses**, and **partitions**.
4. It **delivers** a batch to the destination. If delivery fails, it retries for a period and then writes the batch to an **error S3 prefix**.

Why buffering? Destinations like S3 and Redshift are efficient with **big batches**. A buffer turns a trickle of tiny records into reasonably sized files. The trade-off is **latency**: delivery is "near real-time" (from seconds up to about 15 minutes depending on buffer settings), not instant.

```mermaid
flowchart LR
  P1[Apps and SDK] --> FH[Firehose<br/>delivery stream]
  P2[Kinesis Data Stream] --> FH
  P3[MSK topic] --> FH
  FH -->|optional| L[Lambda transform]
  L --> FH
  FH -->|batch every N MB or N sec| S3[(S3 Parquet)]
  FH --> RS[(Redshift)]
  FH --> OS[(OpenSearch)]
  FH -->|failed records| ERR[(S3 error prefix)]
```

### Firehose settings that matter

| Setting | Meaning | Notes |
|---|---|---|
| **Buffer size** | Flush when this many MB are collected | Console range for S3 is about 1-128 MiB; for Iceberg about 1-128 MiB. Check current docs. |
| **Buffer interval** | Flush after this many seconds | 0-900 seconds (lower values mean lower latency and more small files; zero buffering is possible for some destinations) |
| **Compression** | GZIP, Snappy, ZIP, Hadoop-Snappy | Saves S3 cost |
| **Format conversion** | JSON to Parquet/ORC | Needs a Glue table schema |
| **Prefix** | S3 folder pattern with timestamps | Example `logs/year=!{timestamp:yyyy}/month=!{timestamp:MM}/` |
| **Encryption** | SSE with KMS for the stream, S3 | Recommended |
| **Error output prefix** | Where failed records go | Always set |

### First hands-on: Firehose to S3 (Direct PUT)

**Cost to practice:** a few cents. **Region:** us-east-1.

**Console steps**

1. Open **Amazon Data Firehose** > **Create Firehose stream**.
2. **Source:** Direct PUT. **Destination:** Amazon S3.
3. **Name:** `demo-stream`.
4. **S3 bucket:** create or choose `my-bucket-123`. Prefix `demo/`. Error prefix `demo-errors/`.
5. **Buffer:** size 1 MiB, interval 60 seconds (smallest practical for the demo).
6. Let Firehose create a new **IAM role** for S3 access. Create the stream.

**CLI: send records**

```bash
aws firehose put-record \
  --delivery-stream-name demo-stream \
  --record '{"Data":"eyJ1c2VyIjoiYWxpY2UiLCJhY3Rpb24iOiJjbGljayJ9Cg=="}'
```

(The `Data` is Base64 for `{"user":"alice","action":"click"}` plus a newline. The CLI v2 may expect Base64 or use `--cli-binary-format raw-in-base64-out`; check `aws firehose put-record help` for the version you use.)

Send a few more, wait about 60-120 seconds.

```bash
aws s3 ls s3://my-bucket-123/demo/ --recursive
```

✅ **You should see:** an object path like `demo/2026/12/16/14/demo-stream-1-2026-12-16-14-05-33-<uuid>`. Download it to see your lines in a single file.

**What just happened?** Firehose held your records in its buffer until the interval ended, then wrote them as one S3 object. If you sent 10 records over a minute, you get one file, not 10.

### MSK: the mental model

Kafka is a **distributed commit log**.

- A **topic** is split into **partitions**. Each partition is an append-only ordered log stored on a **leader broker**, copied to **follower** brokers.
- Producers append records. A record with a **key** always goes to the same partition (so events for one customer stay in order).
- Consumers read by **offset** and track their position. Records are **not deleted when read**. They are deleted by **retention** (time or size).
- A **consumer group** shares the partitions: with 6 partitions and 3 consumers, each takes 2. More consumers than partitions leaves extras idle.

```mermaid
flowchart LR
  PR[Producers] --> T[Topic orders<br/>partitions 0 1 2]
  T --> B1[Broker 1 leader p0]
  T --> B2[Broker 2 leader p1]
  T --> B3[Broker 3 leader p2]
  B1 -. replicate .-> B2
  B2 -. replicate .-> B3
  B3 -. replicate .-> B1
  T --> G1[Consumer group A<br/>billing service]
  T --> G2[Consumer group B<br/>analytics]
```

Why Kafka is designed this way: sequential disk writes and reads are very fast, partitions give horizontal scale, replication gives durability, and keeping data for a retention period lets new consumers replay history.

### MSK options

| Option | What it is | When |
|---|---|---|
| **MSK Provisioned: Standard brokers** | You choose broker instance type, count (across 3 or 2 AZs) and storage | Full control, any config |
| **MSK Provisioned: Express brokers** | Brokers that scale faster, no storage to size, higher throughput per broker, no maintenance windows, 3-AZ only | New workloads that want less operations |
| **MSK Serverless** | No brokers to size, capacity scales automatically, pay for throughput and storage | Spiky or unknown workloads, simple needs (more limited configs; check current limits) |
| **MSK Connect** | Managed Kafka Connect workers with connectors | Moving data in and out without code |

### First hands-on (read, do not create unless you want to pay)

Creating an MSK cluster takes 15-30 minutes and bills per broker-hour. For learning, do this safely:

1. Console: **Amazon MSK** > **Create cluster** > **Quick create**. Look at the defaults: 3 brokers across 3 AZs, a Kafka version, instance type, storage. Read the **estimated cost** panel. Cancel without creating (or create **MSK Serverless**, delete within the hour).
2. If you do create a small cluster, connect from a client EC2 instance in the same VPC (MSK is not reachable from the internet by default).

CLI to see what exists:

```bash
aws kafka list-clusters-v2
aws kafka describe-cluster-v2 --cluster-arn <arn>
aws kafka get-bootstrap-brokers --cluster-arn <arn>
```

✅ **You should see:** a bootstrap broker string per auth type, like `b-1.mycluster.abc123.c2.kafka.us-east-1.amazonaws.com:9098` (port 9098 is IAM auth, 9096 SASL/SCRAM, 9094 TLS).

**What just happened?** `get-bootstrap-brokers` returned the addresses clients use as their first contact point. Kafka clients then learn the full broker list on their own.

---

## 🟡 Level 2 - Practitioner: using it for real

### Firehose: transformation, conversion, partitioning

**Lambda transform:** Firehose invokes your function with a batch of records. Your function returns each with `result` of `Ok`, `Dropped` or `ProcessingFailed`, plus transformed `data`.

```python
import base64, json

def handler(event, context):
    out = []
    for r in event["records"]:
        item = json.loads(base64.b64decode(r["data"]))
        item["processed"] = True
        data = base64.b64encode((json.dumps(item) + "\n").encode()).decode()
        out.append({"recordId": r["recordId"], "result": "Ok", "data": data})
    return {"records": out}
```

**Format conversion:** needs a Glue database and table that defines the schema. Firehose converts the incoming JSON to Parquet. Fields not in the schema are dropped. Malformed records go to the error prefix.

**Dynamic partitioning:** extract keys (for example with `jq` expressions or Lambda) and write to `s3://bucket/customer_id=1234/dt=2026-12-16/`. Useful for Athena. It has an extra per-GB charge.

**Iceberg destination:** Firehose can write directly into Apache Iceberg tables (with Glue catalog) so the data is query-ready, with insert, update and delete operations by record configuration.

### Firehose pricing model

- **Ingestion:** per GB ingested (rounded up in 5 KB units per record for Direct PUT, so tiny records cost more than their size).
- **Add-ons:** format conversion per GB, dynamic partitioning per GB and per object, VPC delivery per GB-hour, and Lambda/CloudWatch costs separately.
- **No hourly fee** and no capacity to provision. It scales automatically (default quotas apply).

Check the pricing page for rates. Key lever: **batch records in the producer** (put-record-batch up to 500 records or 4 MiB), and avoid tiny records.

### Firehose from other sources

| Source | How |
|---|---|
| **Kinesis Data Streams** | Firehose reads the stream as a consumer. Good for fan-out: one stream, one consumer for real-time apps and Firehose for archive. |
| **MSK** | Firehose reads from topics (needs access to the cluster, via VPC and permissions). |
| **CloudWatch Logs / subscription filters** | Stream logs to S3 and OpenSearch. |
| **AWS WAF, Network Firewall, Route 53 resolver logs** | Direct logging to Firehose |
| **IoT Core rules, EventBridge Pipes** | Route into Firehose |

### MSK in practice

**Create a cluster (CLI outline; usually via console or IaC):**

```bash
aws kafka create-cluster-v2 \
  --cluster-name demo-msk \
  --provisioned file://provisioned.json
```

where `provisioned.json` has `BrokerNodeGroupInfo` (instance type such as `kafka.m7g.large`, client subnets in 3 AZs, security groups, storage in GiB), `NumberOfBrokerNodes`, `KafkaVersion`, and `ClientAuthentication`. Use `aws kafka create-cluster-v2 help` and the docs for the exact JSON. Express brokers use broker types like `express.m7g.large`.

**Create a topic and produce/consume** from an EC2 client with the Kafka CLI (IAM auth with the AWS MSK IAM auth library):

```bash
kafka-topics.sh --create --topic orders --partitions 6 \
  --replication-factor 3 --bootstrap-server $BS --command-config client.properties
kafka-console-producer.sh --topic orders --bootstrap-server $BS --producer.config client.properties
kafka-console-consumer.sh --topic orders --from-beginning --bootstrap-server $BS --consumer.config client.properties
```

### Authentication options (choose one or more)

| Method | Port (typical) | Notes |
|---|---|---|
| **IAM access control** | 9098 (TLS) / 9198 public | Use IAM roles and policies per topic and group. Best on AWS. |
| **SASL/SCRAM** | 9096 | Username and password in Secrets Manager |
| **mTLS** | 9094 | Client certificates (ACM Private CA) |
| **Unauthenticated** | 9092 / 9094 | Do not use in production |

Encryption in transit (TLS) and at rest (KMS) are on by default for new clusters.

### Key topic design choices

| Choice | Guidance |
|---|---|
| **Partitions** | More partitions give more parallelism but more overhead. Plan by target throughput and max consumer count. Increasing later is possible but changes key-to-partition mapping. Reducing is not possible. |
| **Replication factor** | 3 in production, with `min.insync.replicas=2` and producers using `acks=all` |
| **Retention** | Based on replay needs (for example 7 days). With **tiered storage** you can keep older data cheaply in managed storage. |
| **Key** | Choose a key that spreads load evenly and groups related events (customer ID). A hot key creates a hot partition. |
| **Compaction** | Keep only the latest value per key (state topics). |
| **Message size** | Default max ~1 MB. Send large blobs to S3 and put the pointer in Kafka. |

### MSK Connect example idea

Use the **S3 sink connector** to continuously write a topic to S3 as Parquet, with no consumer code. Or a **Debezium** source connector to capture changes from a database (change data capture) into Kafka. You supply connector plugins in S3, set worker capacity (MCUs, autoscaled or fixed), and an IAM role.

### Monitoring

| Service | Look at |
|---|---|
| **Firehose** | CloudWatch: `IncomingBytes`, `IncomingRecords`, `DeliveryToS3.Success`, `DeliveryToS3.DataFreshness` (age of the oldest record not yet delivered), `ThrottledRecords`. Alarm on freshness. |
| **MSK** | CloudWatch: `CpuUser`, `KafkaDataLogsDiskUsed`, `UnderReplicatedPartitions`, `OfflinePartitionsCount`, `MaxOffsetLag` (consumer lag via monitoring level `PER_TOPIC_PER_PARTITION`), `BytesInPerSec`. Open monitoring with Prometheus is available. |
| **Both** | CloudTrail for API calls; broker logs to CloudWatch Logs or S3 |

**Consumer lag** is the most important streaming health metric: how far behind a consumer is. Growing lag means consumers are too slow or stuck.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Firehose delivers nothing | Buffer not yet filled or IAM role lacks S3 permissions | Wait for interval, check role and destination errors in CloudWatch Logs |
| Firehose records in error prefix with `Lambda.FunctionError` or `DataFormatConversion.InvalidSchema` | Bad transform or schema mismatch | Fix function or Glue schema; reprocess from error prefix |
| `ThrottledRecords` | Exceeding stream quota | Request a quota increase, batch with `PutRecordBatch` |
| Tiny S3 files | Short buffer interval, many dynamic partitions | Increase buffer, reduce partition cardinality |
| Kafka client times out | Client not in VPC, security group blocks 9092-9098, wrong auth port | Check network path, security group rules, bootstrap string for the right auth type |
| `UnderReplicatedPartitions` > 0 | Broker down, overloaded or being patched | Check broker CPU/disk, scale, wait for recovery |
| Disk full on Standard brokers | Retention too long or throughput grew | Increase storage (auto-scaling storage policy), enable tiered storage, shorten retention |
| Consumer lag rising | Slow consumers, rebalances, hot partition | Add consumers (up to partition count), fix processing, rebalance keys |
| `TopicAuthorizationException` | IAM policy lacks `kafka-cluster:` permissions | Add Connect, DescribeTopic, ReadData, WriteData and group permissions |

---

## 🔴 Level 3 - Architect: designing with it

### Choosing a streaming service

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Firehose** | Zero ops, scales automatically, simple, cheap for landing data | Near real-time only, no custom consumers, no replay | Land logs and events in S3, Redshift, OpenSearch, Iceberg |
| **Kinesis Data Streams** | AWS-native, on-demand mode, tight Lambda integration, replay up to 365 days | Proprietary API, shard limits | AWS-native apps, simple fan-out |
| **MSK Provisioned (Standard)** | Kafka compatibility, full config control, rich ecosystem | You size and operate brokers (less than DIY) | Existing Kafka, high throughput, many consumers |
| **MSK Express** | Faster scaling (AWS claims up to 20x faster than Standard), up to 3x throughput per broker, no storage sizing | 3-AZ only, selected instance sizes, newer | New Kafka workloads wanting less ops |
| **MSK Serverless** | No capacity planning | More limited configuration and per-partition quotas (check current docs) | Spiky, small to medium, simple |
| **SQS / SNS / EventBridge** | Simple messaging and routing | Not a log with replay and ordering at scale | Task queues, notifications, event routing |
| **Managed Service for Apache Flink** | Stateful stream processing, windows, joins | Needs Flink skills | Real-time aggregation and analytics |
| **Self-managed Kafka on EC2/EKS** | Total control | You do everything | Rare; special needs |

### Reference architecture: lambda-free streaming lakehouse

```mermaid
flowchart LR
  APP[Apps and services] --> K[(MSK or Kinesis<br/>event backbone)]
  DB[(Aurora)] -->|Debezium via MSK Connect| K
  K --> FL[Managed Flink<br/>real-time aggregates]
  K --> FH[Firehose]
  FL --> DDB[(DynamoDB or OpenSearch<br/>live views)]
  FH --> LAKE[(S3 Iceberg lake)]
  LAKE --> ATH[Athena and Redshift]
  K --> SVC[Microservice consumers]
```

Pattern: one durable **event backbone**, many independent consumers: real-time processors, microservices, and an archive path to the lake through Firehose or Connect.

### Capacity planning for MSK (Standard)

1. **Throughput:** estimate MB/s in and out. Kafka writes are replicated (RF 3), so cluster network = in x 3 for replication traffic, plus consumers.
2. **Storage:** `daily GB x retention days x replication factor`. Example: 200 GB/day x 7 days x 3 = 4.2 TB (add 30-50% headroom). Enable **storage auto-scaling** and consider **tiered storage** (only the hot tail on broker disks).
3. **Brokers:** choose instance size by throughput and partition count (each broker has a partition-per-broker comfort limit; check the Kafka best practices for your instance size). Spread across 3 AZs, broker count a multiple of 3.
4. **Partitions:** target consumers x headroom (for example 24 partitions for up to 24 parallel consumers).
5. **Graviton brokers** (`kafka.m7g.*`) give better price-performance.

Express brokers remove step 2 (storage is elastic and priced by usage) and simplify step 3.

### HA, DR and SLA

- **In-cluster HA:** 3 AZs, RF=3, `min.insync.replicas=2`, `acks=all`, rack-aware replica placement (MSK does this). Survive the loss of one AZ with no data loss and no outage.
- **Firehose HA:** regional managed service. If a destination is down, Firehose retries (for example up to 24 hours for S3 via backup, depending on destination settings) and stores failures in S3.
- **Cross-Region DR for Kafka:** **MSK Replicator** (managed) or MirrorMaker 2 replicates topics and consumer group offsets to another cluster/Region. Decide active-passive or active-active. RPO is seconds to minutes (replication lag). RTO is how long clients take to switch bootstrap servers.
- **Firehose DR:** deploy the same stream in the second Region, or archive to S3 with Cross-Region Replication.
- **Ordering and exactly-once:** Kafka offers idempotent producers and transactions. End-to-end exactly-once needs care. Most designs use **at-least-once** delivery with **idempotent consumers** (dedupe keys).
- Check the SLA pages of MSK and Firehose for current commitments.

### Security and IAM

- **Network:** MSK sits in your VPC private subnets. Access via security groups, VPC peering/Transit Gateway, or PrivateLink (**multi-VPC private connectivity**) for other VPCs and accounts. Public access exists but should be avoided.
- **IAM access control** for per-topic least privilege:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["kafka-cluster:Connect", "kafka-cluster:DescribeTopic", "kafka-cluster:ReadData"],
      "Resource": [
        "arn:aws:kafka:us-east-1:123456789012:cluster/demo-msk/*",
        "arn:aws:kafka:us-east-1:123456789012:topic/demo-msk/*/orders"
      ]
    },
    {
      "Effect": "Allow",
      "Action": ["kafka-cluster:AlterGroup", "kafka-cluster:DescribeGroup"],
      "Resource": "arn:aws:kafka:us-east-1:123456789012:group/demo-msk/*/billing-*"
    }
  ]
}
```

- **Encryption:** KMS at rest (customer-managed key for regulated data), TLS in transit enforced.
- **Firehose IAM:** a service role that can write to the destination, read Glue schemas, invoke Lambda, use KMS. Producers need `firehose:PutRecord` and `PutRecordBatch` only.
- **Data governance:** do not put PII in topic names or keys. Use Glue Schema Registry for contracts and compatibility checks.
- **Audit:** CloudTrail (control plane) and broker logs. Kafka data-plane access logs come from IAM access control events through CloudTrail data events where supported; check docs.

### Cost levers

| Service | Levers |
|---|---|
| **Firehose** | Aggregate small records before sending, avoid format conversion if Athena can convert later, prefer larger buffers, limit dynamic partitions, compress |
| **MSK Provisioned** | Graviton brokers, right-size by CPU and network, tiered storage and shorter hot retention, delete idle dev clusters. Commitment discounts for MSK are limited, so check the pricing page for current options |
| **MSK Serverless / Express** | Pay by throughput, storage and partitions, ideal for spiky. Compare against a right-sized Standard cluster for steady heavy use |
| **Data transfer** | **Cross-AZ replication and consumer traffic costs money.** Enable follower fetching (`client.rack`) so consumers read from a replica in their own AZ |
| **Connect** | Autoscale workers, stop unused connectors |

### Quotas and limits to know (verify in Service Quotas)

| Item | Notes |
|---|---|
| Firehose record size | Up to 1,000 KiB per record before encoding |
| Firehose throughput | Default per-stream quotas for records/sec and MB/sec vary by Region (adjustable) |
| PutRecordBatch | Up to 500 records and 4 MiB per call |
| Firehose buffer | Size and interval ranges per destination (for S3, interval up to 900 seconds) |
| Firehose delivery streams per Region | Default limit (adjustable) |
| MSK brokers per cluster | Hundreds, depending on type and quota (default limit adjustable) |
| MSK partitions per broker | Recommended ceilings by instance size (for example a few hundred to a couple thousand) |
| Kafka message size | Default ~1 MB (configurable, but keep small) |
| Express brokers | Only 3 AZs; selected instance sizes; cannot convert Standard to Express in place (create a new cluster and migrate) |

### When NOT to use these

- **Firehose:** you need sub-second latency, custom consumers, ordered replay, or complex routing. Use Kinesis Data Streams or MSK.
- **MSK:** a few messages per second and simple queueing. Use SQS or SNS or EventBridge. Kafka's complexity is not free.
- **MSK:** team has no Kafka skills and a Kinesis-compatible design would do.
- **Firehose to S3 with tiny buffers** for exact-time analytics: use a stream processor or direct store.

### Cross-cloud equivalents

| Need | AWS | Google Cloud | Azure |
|---|---|---|---|
| Managed Kafka | MSK | Managed Service for Apache Kafka | Event Hubs (Kafka-compatible endpoint), HDInsight Kafka |
| Native streaming | Kinesis Data Streams | Pub/Sub | Event Hubs |
| Delivery to storage | Firehose | Dataflow templates, Pub/Sub subscriptions to BigQuery/GCS | Event Hubs Capture, Stream Analytics |
| Stream processing | Managed Flink | Dataflow | Stream Analytics, Fabric Real-Time Intelligence |

### Anti-patterns

- Putting one record per Firehose call with tiny payloads (cost and throttling).
- Expecting Firehose to be real time.
- Kafka with 2 brokers, RF 2 and `acks=1` for important data.
- One hot key for all traffic.
- Creating a huge number of partitions "just in case".
- Public MSK endpoints with unauthenticated access.
- Ignoring consumer lag until the disk fills.
- Treating Kafka as the permanent database (retention is limited; archive to S3).

---

## 🌍 Real-world example

**Company:** a ride-hailing app with 2 million trips a day. Each trip produces about 200 events (GPS pings, status changes), about 400 million events a day, average 0.5 KB, so roughly 200 GB per day.

**Design:**

1. Mobile gateways write events to an **MSK Express** cluster (topic `trip-events`, 48 partitions, key = `trip_id`, RF 3 across 3 AZs).
2. **Consumers:** (a) pricing service (real-time), (b) a **Managed Flink** app computing surge pricing per city grid every 10 seconds, (c) a fraud service.
3. **Archive path:** **MSK Connect S3 sink** or **Firehose reading the topic** writes Parquet to S3 partitioned by hour with a 128 MiB or 5-minute buffer, about 20 GB per day after compression and conversion.
4. Athena and Redshift query the lake for analysis. Retention in Kafka: 3 days (the lake is the long-term memory).

**Numbers (illustrative):** 200 GB/day is about 2.3 MB/s on average, peak maybe 10 MB/s: small for Kafka, so a minimal 3-broker cluster suffices. Standard-broker storage need: 200 GB x 3 days x 3 replicas = 1.8 TB. For the archive path, 200 GB/day ingest at Firehose-like per-GB pricing is tens of dollars per day, so Connect with an S3 sink may be cheaper at this volume (compare both). Consumer lag alarms fire at more than 60 seconds for pricing.

```mermaid
flowchart LR
  M[Mobile gateways] --> K[(MSK topic trip-events<br/>48 partitions RF 3)]
  K --> PR[Pricing service]
  K --> FL[Managed Flink<br/>surge grid]
  K --> FR[Fraud service]
  K --> C[MSK Connect S3 sink]
  C --> L[(S3 Parquet by hour)]
  L --> A[Athena Redshift]
```

Reasoning: Kafka gives several independent consumers and replay; the lake is the cheap long-term store; sinks (Firehose or Connect) avoid writing archive code.

---

## 🧹 Clean up

```bash
# Firehose
aws firehose delete-delivery-stream --delivery-stream-name demo-stream

# MSK (this is the costly one)
aws kafka list-clusters-v2
aws kafka delete-cluster --cluster-arn <cluster-arn>

# S3 objects from the lab
aws s3 rm s3://my-bucket-123 --recursive
aws s3 rb s3://my-bucket-123
```

Also delete the IAM role Firehose created, any MSK Connect connectors and custom plugins, any client EC2 instance, security groups, and the Secrets Manager secret if you used SASL/SCRAM. Check **Billing > Bills** the next day for leftovers.

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Expecting Firehose to be instant | Buffer delays | Use Data Streams or Kafka for low latency |
| Tiny records per call | Rounded billing and throttling | Batch records |
| No error prefix | Lost bad records | Always set and monitor |
| Too few partitions | Cannot scale consumers | Plan for growth |
| Hot partition key | One broker overloaded | Spread keys or add a salt |
| RF=1 or `acks=1` | Data loss on broker failure | RF=3, `acks=all`, `min.insync.replicas=2` |
| Leaving a dev MSK cluster running | Daily cost | Delete, or use Serverless |
| Public cluster, open security group | Data exposure | Private subnets, IAM auth |
| Ignoring lag metrics | Silent delays | Alarms on `MaxOffsetLag` |
| Cross-AZ consumers everywhere | Data transfer cost | Follower fetching |

---

## ✅ Check yourself

**Beginner**

1. Why does Firehose have a buffer?
2. What is a Kafka partition?
3. Name two Firehose destinations.

**Architect**

4. You need three independent teams to consume the same events and replay last week. Firehose or MSK? Why?
5. How do you survive an AZ failure with MSK?

<details>
<summary>Answers</summary>

1. To batch many small records into larger deliveries, which suits S3 and Redshift and lowers cost. Trade-off: latency up to the buffer interval.
2. An ordered, append-only slice of a topic, stored on a leader broker and copied to followers. Partitions provide parallelism.
3. S3, Redshift, OpenSearch, Apache Iceberg tables, Splunk, HTTP endpoint, Snowflake.
4. MSK (or Kinesis Data Streams). Kafka keeps data for the retention period and lets each consumer group read independently with its own offsets. Firehose only delivers to a destination.
5. Use 3 AZs, replication factor 3, `min.insync.replicas=2`, producers with `acks=all`, and more consumers or brokers than a single-AZ loss would exhaust. Plan capacity so two AZs can carry the load.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. Firehose vs Kinesis Data Streams?</summary>

Firehose is a managed delivery service with buffering to destinations, no consumers or replay. Data Streams is a real-time stream with shards, custom consumers and replay. They combine well: Data Streams as the backbone, Firehose as the archive consumer.
</details>

<details>
<summary>2. Why choose MSK over Kinesis?</summary>

Kafka compatibility and ecosystem (Connect, Kafka Streams, existing clients), fine-grained control, high throughput per partition, and portability. Kinesis is simpler and more AWS-native.
</details>

<details>
<summary>3. How do you guarantee ordering in Kafka?</summary>

Ordering is guaranteed within a partition. Use a key so related events always go to the same partition, and keep one consumer per partition within a group.
</details>

<details>
<summary>4. Explain consumer lag and why it matters.</summary>

Lag is the number of records (or time) a consumer is behind the latest offset. Growing lag means processing is slower than production. It signals SLA risk and eventual data loss if retention expires.
</details>

<details>
<summary>5. How do you do cross-Region DR for MSK?</summary>

Use MSK Replicator or MirrorMaker 2 to copy topics and consumer offsets to a cluster in another Region, and have clients able to switch bootstrap servers. RPO equals replication lag.
</details>

<details>
<summary>6. Standard vs Express vs Serverless?</summary>

Standard offers the most control and requires sizing. Express offers faster scaling, higher throughput per broker and less maintenance in 3-AZ clusters. Serverless removes capacity management but has tighter limits and fewer config options.
</details>

---

## 📚 Official docs

- [What is Amazon Data Firehose?](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html)
- [Set up the Firehose stream for Apache Iceberg](https://docs.aws.amazon.com/firehose/latest/dev/apache-iceberg-stream.html)
- [What is Amazon MSK?](https://docs.aws.amazon.com/msk/latest/developerguide/what-is-msk.html)
- [Amazon MSK Express brokers](https://docs.aws.amazon.com/msk/latest/developerguide/msk-broker-types-express.html)
- [Best practices for Standard and Express brokers](https://docs.aws.amazon.com/msk/latest/developerguide/bestpractices-intro.html)
- [Amazon Data Firehose pricing](https://aws.amazon.com/firehose/pricing/)

---

## 🔗 Related topics

- Previous: [EMR](../110-emr/README.md)
- Next: [Lake Formation](../112-lake-formation/README.md)
- Related: [Kinesis Data Streams](../../07-serverless-event-driven/077-kinesis-streams/README.md)
- Related: [Athena and Glue](../108-athena-and-glue/README.md)
- Related: [Event-driven architectures](../../07-serverless-event-driven/078-event-driven-architectures/README.md)
- Related: [Data platform architectures](../115-data-platform-architectures/README.md)
