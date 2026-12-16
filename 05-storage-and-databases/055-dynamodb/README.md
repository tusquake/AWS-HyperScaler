# 055. DynamoDB

> Amazon DynamoDB is a serverless NoSQL database that gives single-digit-millisecond reads and writes at any scale. You design tables around the questions you ask, and AWS handles servers, scaling and replication.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~80 min | **Cost to practice:** Free to a few cents (there is an always-free allowance of 25 GB storage plus 25 provisioned read and 25 write capacity units; on-demand lab traffic costs fractions of a cent; delete the table at the end)

---

## 🧠 In plain English (real-world analogy)

Imagine a **giant coat-check** at a stadium with thousands of cloakrooms. You hand over a coat and get a **ticket number**. Later you show the ticket and the attendant walks straight to the right hook. It does not matter whether there are 100 coats or 100 million, because the ticket tells them exactly which cloakroom and hook.

That is DynamoDB: **fast lookup by key**, at any size. The trade-off: the attendant cannot answer "find every red coat with a torn sleeve". For that question you would have had to organize the hooks by color when you hung them up (an index), or search the whole stadium (a scan, slow and expensive).

| Coat-check | DynamoDB term |
|---|---|
| Stadium with many cloakrooms | A **table** spread over many **partitions** |
| Ticket number | **Partition key** (and optional **sort key**) |
| The coat and its tag | An **item** with **attributes** |
| Which cloakroom the ticket points to | The **hash** of the partition key |
| Organizing a second set of hooks by color | A **secondary index** |
| Searching every hook | A **Scan** |
| Number of attendants on shift | **Capacity** (read/write throughput) |

> 💡 **Where the analogy breaks:** real coat-checks do not copy each coat to three buildings. DynamoDB stores every item in three Availability Zones automatically, and can copy tables to other Regions.

---

## 🤔 Why does this exist?

- **Relational databases hit a scaling wall.** Joins and global transactions are hard to spread across many servers.
- **Amazon.com's shopping cart** and other high-traffic services needed predictable single-digit-millisecond latency during huge spikes. DynamoDB descends from that need.
- **Operations are heavy.** Patching, sharding, failover, capacity planning. DynamoDB has no servers, no versions and no maintenance windows.
- **Spiky traffic is expensive** on fixed-size servers. On-demand mode scales instantly and charges per request.
- **Global apps** need multi-Region data with local reads and writes. Global tables do that.

---

## ⚡ In one minute

- **DynamoDB = serverless key-value and document database.** No servers, no patching, no instance sizes.
- Data is stored in **tables** of **items** (like rows, but each item can have different attributes).
- Every item has a **primary key**: a **partition key**, optionally plus a **sort key**.
- Two **capacity modes**: **on-demand** (pay per request) and **provisioned** (pay for capacity you set, with auto scaling).
- Reads are **eventually consistent** by default; **strongly consistent** reads are optional.
- **Indexes** (GSI and LSI) let you query by other attributes.
- **No joins.** You model data around your access patterns, often putting several entity types in one table.
- Extras: **TTL** (auto-expire items), **Streams** (change feed), **transactions**, **PITR**, **global tables**, **DAX** cache.
- Item size limit is **400 KB**. It is not for big blobs: put files in S3 and the pointer in DynamoDB.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Table** | A collection of items. No fixed schema except the key |
| **Item** | One record, a set of attributes (max 400 KB) |
| **Attribute** | A field in an item (string, number, binary, boolean, list, map, set, null) |
| **Partition key (PK)** | The attribute whose hash decides which storage partition holds the item |
| **Sort key (SK)** | Optional second key part. Items with the same PK are stored sorted by SK |
| **Composite primary key** | PK + SK together, unique per item |
| **Partition** | A slice of the table's storage and throughput, managed by DynamoDB |
| **RCU / WCU** | Read / Write Capacity Unit, the provisioned throughput units |
| **On-demand** | Capacity mode: pay per read and write request, no planning |
| **Provisioned** | Capacity mode: you set RCU and WCU, optionally with auto scaling |
| **GSI** (Global Secondary Index) | An alternate key (own PK/SK) over the table, with its own capacity |
| **LSI** (Local Secondary Index) | Same PK, different SK. Must be created with the table |
| **Query** | Reads items with one PK value (and optional SK condition). Efficient |
| **Scan** | Reads the whole table. Expensive. Avoid in production paths |
| **Eventually consistent read** | May return data a moment old. Half the cost |
| **Strongly consistent read** | Returns the latest committed write |
| **TTL** | Time to Live: DynamoDB deletes items after a timestamp you store |
| **Streams** | Ordered log of item changes, kept for 24 hours |
| **Global table** | A table replicated across Regions (multi-active) |
| **PITR** | Point-in-time recovery, restore to any second in the last 1-35 days |
| **DAX** | DynamoDB Accelerator, an in-memory cache for DynamoDB |
| **Condition expression** | A check that must be true for a write to succeed |
| **Single-table design** | Putting several kinds of entities into one table using generic key names |

---

## 🟢 Level 1 - Beginner: the basics

### How DynamoDB works under the hood

1. **A request arrives** at the DynamoDB **request router** (a fleet of stateless servers). It authenticates you with IAM and checks your throughput.
2. The router takes your **partition key**, runs it through a **hash function**, and the hash value tells it which **partition** (a storage node group) owns that item. This is why lookups are fast at any size: it is math, not a search.
3. Each partition has **three replicas in three AZs**. One is the **leader**. Writes go to the leader and are acknowledged once **two of the three** replicas have them, so the data is durable. Strongly consistent reads go to the leader; eventually consistent reads may use any replica (which is why they are cheaper and may be slightly stale).
4. As data or traffic grows, DynamoDB **splits partitions automatically** and rebalances. A partition holds about 10 GB, and can serve up to about **3,000 read units and 1,000 write units per second**. Your table's total throughput is the sum across partitions, **if traffic is spread evenly**.
5. Items with the **same partition key** stay together and, with a sort key, are stored in **sorted order**. That makes "all orders for customer 42 in March" one efficient Query.

Why this design? Hash-partitioning gives near-linear horizontal scale and stable latency. The price is that you must **choose keys that spread traffic** and **know your queries in advance**, because only the key (and indexes) can be searched efficiently.

```mermaid
flowchart LR
    A["App"] -->|"request"| R["Request router<br/>IAM + throttling"]
    R -->|"hash(partition key)"| P1["Partition 1"]
    R --> P2["Partition 2"]
    R --> P3["Partition 3"]
    P1 --- Z["3 replicas<br/>in 3 AZs"]
```

### Primary key choices

| Key type | Looks like | Use when |
|---|---|---|
| **Partition key only** | `userId` | Simple lookup by one ID |
| **Partition + sort key** | `customerId` + `orderDate` | One-to-many data, range queries within a group |

**A good partition key has many distinct values and spreads traffic evenly** (a user ID, an order ID). A bad one has few values or one very popular value (a `status` flag, today's date).

### Item example

```json
{
  "customerId": { "S": "C-1001" },
  "orderId":    { "S": "2026-12-01#O-77" },
  "total":      { "N": "59.90" },
  "items":      { "L": [ { "S": "book" }, { "S": "pen" } ] }
}
```

DynamoDB's low-level JSON tags each value with a type (`S` string, `N` number, `L` list, `M` map, `BOOL`). SDKs hide this for you.

### Capacity modes

| | On-demand | Provisioned |
|---|---|---|
| You set | Nothing | RCU and WCU (optionally auto scaling) |
| You pay | Per read/write request | Per capacity unit per hour, used or not |
| Best for | New, spiky, unpredictable | Steady, predictable traffic (cheaper at steady high load) |
| Throttling | Only if you exceed previous peak by a lot, too fast | When you exceed provisioned |

What is one unit?

- **1 RCU** = one strongly consistent read per second of up to **4 KB** (two eventually consistent reads).
- **1 WCU** = one write per second of up to **1 KB**.
- Transactional reads and writes cost **double**. Bigger items cost more units (rounded up to the next 4 KB for reads, 1 KB for writes).

You can switch a table between modes (with a limit on how often, check the docs).

### First hands-on: create a table, write, read, query

**Cost:** essentially free. On-demand lab traffic of a few requests costs fractions of a cent. Region: **us-east-1**.

**Console steps**

1. Open **Console, DynamoDB, Tables, Create table**.
2. Table name `Orders`. Partition key `customerId` (String). Sort key `orderId` (String).
3. Table settings: **Customize settings**, Capacity mode **On-demand**.
4. Create table. It becomes **Active** in seconds.
5. Open the table, **Explore table items, Create item**. Add an item with `customerId = C-1001`, `orderId = 2026-12-01#O-77`, plus a `total` number attribute.

✅ You should see the item in the list.

**Same with the CLI**

```bash
aws dynamodb create-table \
    --table-name Orders \
    --attribute-definitions AttributeName=customerId,AttributeType=S AttributeName=orderId,AttributeType=S \
    --key-schema AttributeName=customerId,KeyType=HASH AttributeName=orderId,KeyType=RANGE \
    --billing-mode PAY_PER_REQUEST \
    --region us-east-1

aws dynamodb wait table-exists --table-name Orders

aws dynamodb put-item --table-name Orders --item '{
  "customerId": {"S": "C-1001"},
  "orderId": {"S": "2026-12-01#O-77"},
  "total": {"N": "59.90"}
}'

aws dynamodb put-item --table-name Orders --item '{
  "customerId": {"S": "C-1001"},
  "orderId": {"S": "2026-12-05#O-81"},
  "total": {"N": "12.00"}
}'

aws dynamodb get-item --table-name Orders \
    --key '{"customerId":{"S":"C-1001"},"orderId":{"S":"2026-12-01#O-77"}}'

aws dynamodb query --table-name Orders \
    --key-condition-expression "customerId = :c AND begins_with(orderId, :m)" \
    --expression-attribute-values '{":c":{"S":"C-1001"},":m":{"S":"2026-12"}}'
```

✅ You should see `get-item` return one item, and `query` return both December orders with `"Count": 2`.

**What just happened?**

1. `create-table` told DynamoDB the key shape only. No other columns are declared.
2. `put-item` hashed `C-1001`, found the partition, and wrote to three replicas.
3. `query` used the key: one partition, items sorted by `orderId`, filtered by prefix. That is fast and cheap, because it read only matching items.

> 🔎 **Common first errors**
> - `ValidationException: One or more parameter values were invalid: Missing the key ... in the item`: your item lacks the partition or sort key.
> - `ResourceNotFoundException`: wrong table name or Region.
> - `ValidationException: Query condition missed key schema element`: a Query must have an equality condition on the partition key.
> - `AccessDeniedException`: your IAM user lacks `dynamodb:PutItem` and similar actions on that table's ARN.

---

## 🟡 Level 2 - Practitioner: using it for real

### The golden rule: model for your access patterns

Relational thinking: design tables first, write queries later. DynamoDB thinking: **list your queries first, then design keys to answer them with Query and GetItem**.

Example access patterns for an online shop:

| # | Pattern | Answer with |
|---|---|---|
| 1 | Get a customer's profile | GetItem, PK = `CUST#1001`, SK = `PROFILE` |
| 2 | List a customer's orders, newest first | Query PK = `CUST#1001`, SK begins_with `ORDER#`, `ScanIndexForward=false` |
| 3 | Get one order with its lines | Query PK = `ORDER#77` (order and lines share a PK) |
| 4 | Find orders by status for fulfilment | GSI: PK = `status`, SK = `createdAt` (watch for hot keys) |
| 5 | Look up customer by email | GSI: PK = `email` |

This is **single-table design**: one table holds customers, orders and order lines, using generic key names (`PK`, `SK`) and prefixes. It lets one Query return related items in one round trip, replacing a SQL join. It is powerful but harder to read and change. Using several tables is perfectly valid for simpler needs.

### Secondary indexes

| | GSI | LSI |
|---|---|---|
| Keys | Any PK and optional SK | Same PK as table, different SK |
| Create when | Anytime | Only at table creation |
| Consistency | Eventually consistent only | Strong or eventual |
| Capacity | Own throughput (provisioned) or on-demand | Shares the table's |
| Size limit | None | 10 GB per partition key value (item collection) |
| Default quota | 20 per table | 5 per table |

An index is a **copy of the data** projected (all attributes, keys only, or selected ones). Writes to the table update the index and are billed for it. Keep projections small to save cost.

```bash
aws dynamodb update-table --table-name Orders \
    --attribute-definitions AttributeName=status,AttributeType=S AttributeName=createdAt,AttributeType=S \
    --global-secondary-index-updates '[{"Create":{
        "IndexName":"status-createdAt-index",
        "KeySchema":[{"AttributeName":"status","KeyType":"HASH"},{"AttributeName":"createdAt","KeyType":"RANGE"}],
        "Projection":{"ProjectionType":"ALL"}}}]'
```

(For a provisioned table, also pass `ProvisionedThroughput` for the index.)

### Scenario 1: conditional writes and optimistic locking

Prevent two writers from overwriting each other, or from creating a duplicate:

```bash
# create only if it does not exist
aws dynamodb put-item --table-name Orders \
    --item '{"customerId":{"S":"C-1002"},"orderId":{"S":"2026-12-06#O-90"},"version":{"N":"1"}}' \
    --condition-expression "attribute_not_exists(customerId)"

# update only if version matches (optimistic locking)
aws dynamodb update-item --table-name Orders \
    --key '{"customerId":{"S":"C-1002"},"orderId":{"S":"2026-12-06#O-90"}}' \
    --update-expression "SET #s = :new, version = version + :one" \
    --condition-expression "version = :expected" \
    --expression-attribute-names '{"#s":"status"}' \
    --expression-attribute-values '{":new":{"S":"SHIPPED"},":one":{"N":"1"},":expected":{"N":"1"}}'
```

A failed condition returns `ConditionalCheckFailedException`. Your code reads again and retries. This pattern is the standard way to get safe concurrent updates without locks.

### Scenario 2: TTL for sessions

Store `expiresAt` as a number of **epoch seconds**. Enable TTL on that attribute:

```bash
aws dynamodb update-time-to-live --table-name Sessions \
    --time-to-live-specification "Enabled=true,AttributeName=expiresAt"
```

DynamoDB deletes expired items in the background, typically within a few days of expiry (not at the exact second), and does not charge write capacity for TTL deletes. Filter out expired items in your reads if exactness matters.

### Scenario 3: Streams and Lambda (react to changes)

Turn on **DynamoDB Streams** (24-hour change log) and connect a Lambda function: every insert, update or delete triggers code. Typical uses: send a welcome email on new customer, update a search index, keep an aggregate counter, replicate to another store.

```bash
aws dynamodb update-table --table-name Orders \
    --stream-specification StreamEnabled=true,StreamViewType=NEW_AND_OLD_IMAGES
```

Alternatively use **Kinesis Data Streams for DynamoDB** (longer retention, multiple consumers).

### Scenario 4: transactions

`TransactWriteItems` writes up to **100 items** across tables atomically (all or nothing), for example moving money between two accounts or creating an order and decrementing stock. They cost **2x** the normal write units and use condition checks. Use them where needed, not everywhere.

### Reads: consistency and costs

| Read type | Cost per 4 KB | Notes |
|---|---|---|
| Eventually consistent | 0.5 RCU | Default |
| Strongly consistent | 1 RCU | Use after you write and must read your own write. Not available on GSIs or global-table remote replicas |
| Transactional | 2 RCU | `TransactGetItems` |

Query reads **only** the items under one partition key value. Scan reads the **entire** table and you pay for everything scanned, even when a filter hides most of it. **FilterExpression is applied after reading**, so it does not reduce cost.

### Batch and pagination

- `BatchWriteItem` up to **25** put or delete requests per call; `BatchGetItem` up to **100** items. Handle `UnprocessedItems` by retrying with backoff.
- A Query or Scan returns at most **1 MB** per call. Use `LastEvaluatedKey` to fetch the next page.

### Integrations

| With | Why |
|---|---|
| **Lambda** | Triggers from Streams; serverless backends |
| **API Gateway / AppSync** | Direct REST or GraphQL backends |
| **S3** | Export to S3 (full or incremental) and import from S3 |
| **Redshift zero-ETL, OpenSearch ingestion** | Analytics and search without custom pipelines |
| **DAX** | Microsecond cached reads for eventually consistent reads |
| **AWS Backup** | Central backup. See [051 AWS Backup](../051-aws-backup/README.md) |
| **IAM** | Table, index and even item/attribute-level access via condition keys. See [015 Policies and JSON](../../02-iam-and-identity/015-policies-and-json/README.md) |
| **VPC gateway endpoint** | Private, free path from your VPC. See [030 PrivateLink and VPC endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md) |
| **KMS** | Encryption at rest (AWS owned, AWS managed or customer managed key) |

### Pricing model basics

| Item | How billed |
|---|---|
| **On-demand** | Per million read request units and write request units |
| **Provisioned** | Per RCU-hour and WCU-hour provisioned, with optional reserved capacity for steady load |
| **Storage** | Per GB-month (first 25 GB always free). **Standard-IA table class** is cheaper for storage but costlier for requests |
| **Indexes** | Storage plus write/read units for each GSI |
| **Backups** | PITR per GB-month; on-demand backups per GB-month; restore per GB |
| **Streams, global tables** | Stream read requests; replicated write units for each replica Region |
| **Data transfer** | Between Regions and out to the internet |

AWS lowered on-demand prices significantly in late 2024; check [aws.amazon.com/dynamodb/pricing](https://aws.amazon.com/dynamodb/pricing/) for the current numbers. Always-free: 25 GB storage, 25 provisioned WCU and 25 RCU (enough for roughly 200 million requests a month according to the docs).

**Quick estimate (on-demand):** 10 million writes of 1 KB each = 10 million write request units; 50 million eventually consistent reads of 4 KB = 25 million read request units. Multiply by the published per-million prices. Use the pricing calculator for accuracy.

### Monitoring

| CloudWatch metric | Meaning |
|---|---|
| `ConsumedReadCapacityUnits` / `ConsumedWriteCapacityUnits` | What you use |
| `ThrottledRequests`, `ReadThrottleEvents`, `WriteThrottleEvents` | You exceeded capacity or hit a hot partition |
| `SuccessfulRequestLatency` | Latency per operation |
| `SystemErrors` (5xx), `UserErrors` (4xx) | Service vs your errors |
| `ReplicationLatency` | Global tables lag |
| `TimeToLiveDeletedItemCount` | TTL activity |

Turn on **CloudWatch Contributor Insights** for DynamoDB to see your hottest partition keys.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ProvisionedThroughputExceededException` | Over provisioned capacity or a hot key | Raise capacity, use on-demand, fix key design, add jitter and retry (SDKs retry automatically) |
| Throttling with low overall usage | **Hot partition**: one PK receiving too much traffic | Use a higher-cardinality key, write sharding (`PK#0..N`), cache with DAX |
| Query returns fewer items than expected | 1 MB page limit | Paginate with `LastEvaluatedKey` |
| Scan is costly and slow | Full table read | Use Query on a key or GSI; export to S3 for analytics |
| `ValidationException: Item size has exceeded the maximum` | Item over 400 KB | Store large data in S3, keep a pointer |
| GSI is behind the table | GSIs update asynchronously | Expect small delays; write-throttled GSIs can throttle the table |
| Strongly consistent read on a GSI fails | Not supported | Use table reads or accept eventual |
| `TransactionCanceledException` | A condition failed or conflict | Inspect `CancellationReasons` |

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

1. **Single-table design** for entity-rich, latency-sensitive services; **multi-table** for simpler or evolving domains and team clarity.
2. **Adjacency list** (store edges as items: `PK=USER#1, SK=FOLLOWS#USER#2`) for many-to-many relations.
3. **Write sharding** for very hot keys: append a suffix `PK#0..9` on write and fan out reads across suffixes.
4. **Sparse indexes:** only items having the index key attribute appear in the GSI (for example only `status=PENDING` items carry `pendingSince`), giving a cheap "work queue" view.
5. **Counters and aggregates** using atomic `ADD` updates, or Streams plus Lambda for rollups.
6. **Event-sourced / outbox**: write the state and an event in one transaction; Streams publish downstream.
7. **Large objects**: S3 plus a DynamoDB item containing the S3 key and metadata.
8. **Time series:** partition by entity plus time bucket (`SENSOR#7#2026-12`), TTL to expire, export old data to S3.
9. **Caching:** DAX for read-heavy hot keys with microsecond reads; application cache in [ElastiCache](../056-elasticache-and-memorydb/README.md) when you need richer semantics.

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **On-demand** | Zero planning, instant scaling, scale to zero cost for idle | Higher per-request price at steady high load | New or spiky apps, unknown traffic |
| **Provisioned + auto scaling** | Cheaper at steady load, reserved capacity discounts | Needs tuning, throttling if misjudged | Predictable traffic |
| **Single table** | One round trip for related data, fewer tables | Steeper learning, harder to change access patterns | Known stable access patterns |
| **Multiple tables** | Simpler, per-table settings and IAM | More round trips | Independent entities, small apps |
| **GSI** | Flexible alternate queries | Extra cost, eventual consistency | Secondary access pattern |
| **Global tables** | Multi-Region active-active, local latency | Replication cost, conflict handling | Global users, strict availability |
| **DAX** | Microsecond reads, no app cache logic | Eventually consistent only, cluster cost | Read-heavy, hot keys |
| **Aurora instead** | Joins, ad hoc SQL | Scaling limits | Flexible queries. See [054](../054-aurora/README.md) |

### HA, DR and SLA

- Single-Region tables replicate synchronously across **three AZs**, with a published **99.99% availability SLA** for standard tables.
- **Global tables** give a **99.999% availability SLA** and multi-Region, multi-active replication. Default replication is asynchronous with **last-writer-wins** conflict resolution (typically sub-second to a few seconds of replication latency). AWS has also introduced a multi-Region strong consistency mode for global tables; check the docs for current availability, trade-offs and supported Regions.
- **PITR** (1 to 35 days, per-second granularity) and **on-demand backups**, with AWS Backup for scheduling, cross-Region and cross-account copies. Restores create new tables and do not consume capacity during the backup.
- RPO and RTO: PITR RPO is about seconds, RTO is minutes to hours depending on table size. Global tables offer near-zero RTO because there is nothing to fail over: the app just uses another Region's endpoint.

### Security and IAM

- **Authentication is IAM only.** No passwords. Use roles for compute ([014 Roles and STS](../../02-iam-and-identity/014-roles-and-sts/README.md)).
- **Fine-grained access:** use condition keys such as `dynamodb:LeadingKeys` to restrict a user to items whose partition key equals their ID, and `dynamodb:Attributes` to limit attributes.

```json
{
  "Effect": "Allow",
  "Action": ["dynamodb:GetItem", "dynamodb:Query", "dynamodb:PutItem"],
  "Resource": "arn:aws:dynamodb:us-east-1:123456789012:table/Orders",
  "Condition": {
    "ForAllValues:StringEquals": { "dynamodb:LeadingKeys": ["${cognito-identity.amazonaws.com:sub}"] }
  }
}
```

- **Resource-based policies** and **Block Public Access** are supported on tables.
- **Encryption at rest is always on** (AWS owned key by default; choose KMS for control and audit). In transit via HTTPS.
- **Client-side encryption** with the AWS Database Encryption SDK for sensitive attributes.
- **Deletion protection** can be enabled per table; use it in production. Add SCPs to block deletes.
- **Audit:** CloudTrail logs control-plane and (optionally) data-plane events.

### Networking

- DynamoDB is a **regional public service endpoint**. From private subnets use a **gateway VPC endpoint for DynamoDB** (no hourly cost, keeps traffic on the AWS network, lets you restrict via endpoint policy), or an interface endpoint (PrivateLink) when you need on-premises access via VPN or Direct Connect. Without an endpoint, private subnets would send traffic out through a [NAT gateway](../../03-networking-vpc/024-nat-gateway/README.md), which adds data processing charges.
- Global tables replicate over AWS's backbone.

### Cost levers

| Lever | Effect |
|---|---|
| Choose the right capacity mode (and re-evaluate) | Often the biggest saving |
| Provisioned with auto scaling plus reserved capacity for baseline | Big discount for steady load |
| Standard-IA table class for rarely read data | Lower storage price |
| TTL to delete old data | No capacity charge and less storage |
| Project only needed attributes into GSIs | Smaller index storage and writes |
| Shorter attribute names matter at huge scale | Names count toward item size |
| Eventually consistent reads | Half the read cost |
| Batch operations and fewer round trips | Lower latency |
| Avoid Scans; export to S3 for analytics | Avoids full-table read cost |
| Gateway VPC endpoint | Avoids NAT data processing charges |
| Compress large values | Smaller items, fewer units |

### Quotas and limits (verify current values)

- Item size: 400 KB. Partition key value max 2 KB; sort key max 1 KB.
- Per partition: about 3,000 RCU and 1,000 WCU, about 10 GB. Per-table default quotas are high (for example 40,000 read and write units in provisioned mode per table by default; raise via Service Quotas, see [010](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md)).
- Transactions: up to 100 items per transaction.
- GSIs: 20 per table by default; LSIs: 5 per table.
- Query/Scan page: 1 MB.
- BatchWriteItem 25, BatchGetItem 100.
- Streams retention 24 hours.
- PITR window 1 to 35 days.
- Table names unique per Region per account.

### When NOT to use DynamoDB

- You need ad hoc queries, many joins and flexible reporting: use SQL ([Aurora](../054-aurora/README.md), [RDS](../053-rds/README.md)).
- Your access patterns are unknown or constantly changing, and the team is new to NoSQL.
- You need large objects (over 400 KB): S3.
- You need complex aggregations: Redshift or Athena (export or zero-ETL).
- You need an in-memory microsecond store as primary: [MemoryDB](../056-elasticache-and-memorydb/README.md).
- Strict relational integrity, foreign keys, constraints across entities.

### Alternatives and other clouds

| | AWS | Google Cloud | Azure |
|---|---|---|---|
| Serverless key-value / document | DynamoDB | Firestore, Bigtable | Cosmos DB (NoSQL API) |
| Wide-column | Keyspaces | Bigtable | Cosmos DB Cassandra API |
| MongoDB-compatible | DocumentDB | (Atlas partner) | Cosmos DB for MongoDB |
| Global multi-writer | DynamoDB global tables | Spanner, Firestore multi-region | Cosmos DB multi-region writes |

### Anti-patterns

- **Hot keys:** a `date` or `status` partition key.
- **Using Scan** as a regular query.
- **Treating it like SQL**: normalizing everything and doing joins in app code with N+1 calls.
- **Huge items** or unbounded lists inside an item (an ever-growing array).
- **Too many GSIs**, each doubling write cost.
- **Ignoring pagination.**
- **Low-cardinality GSI keys** creating hot index partitions that throttle the main table.
- **Relying on TTL for exact-time deletion.**
- **Not designing for access patterns before building.**
- **Using strongly consistent reads everywhere.**

---

## 🌍 Real-world example

**A mobile game** with 8 million monthly players stores player profiles, inventory and match results. Peak is Friday evening, 20 times the Monday morning load.

**Access patterns**

| Pattern | Design |
|---|---|
| Load a player at login | GetItem `PK=PLAYER#id, SK=PROFILE` |
| Show inventory | Query `PK=PLAYER#id, SK begins_with ITEM#` |
| Recent matches for a player | Query `PK=PLAYER#id, SK begins_with MATCH#` reverse |
| Leaderboard | Not in DynamoDB: ElastiCache sorted set |
| Match results for analytics | Streams to Kinesis Firehose to S3, queried by Athena |
| Expire session tokens | TTL on `expiresAt` |

**Decisions**

- One table `Game`, **on-demand** mode because of 20x swings.
- Sessions in a separate `Sessions` table with TTL.
- **Global tables** in us-east-1 and eu-west-1 so players in Europe get local reads and writes (last-writer-wins is acceptable because a player is mostly in one Region at a time).
- PITR on, AWS Backup daily copy to a separate account.
- Gateway VPC endpoint in each VPC.

```mermaid
flowchart LR
    G["Game servers"] --> D["DynamoDB table Game<br/>on-demand"]
    G --> L["ElastiCache leaderboard"]
    D -->|"Streams"| K["Kinesis Firehose"] --> S["S3"] --> A["Athena analytics"]
    D <-->|"global table"| D2["eu-west-1 replica"]
```

**Numbers (illustrative):** 8M players, 5% concurrent at peak = 400k players. Each makes about 1 request per second to DynamoDB, which is about 400k requests per second at peak, comfortably within what DynamoDB serves with no planning. A request is a 1 KB read or write. At night load drops to about 20k per second. On-demand billing follows this curve, so they pay for requests used, not for a peak-sized cluster.

**Reasoning:** key-based access fits perfectly, the load is spiky, and operations staff is small. Anything needing ranking or analytics goes to purpose-built services fed by Streams.

---

## 🧹 Clean up

```bash
aws dynamodb update-table --table-name Orders --no-deletion-protection-enabled
aws dynamodb delete-table --table-name Orders
aws dynamodb delete-table --table-name Sessions   # if you created it
aws dynamodb list-tables --region us-east-1
```

On-demand tables with no traffic cost almost nothing but storage; still delete them. Also remove any Lambda trigger, stream consumer or backup recovery points you created.

---

## ⚠️ Common mistakes

1. **Choosing a low-cardinality partition key** (hot partition).
2. **Using Scan in the request path.**
3. **Believing FilterExpression reduces cost.** It filters after reading.
4. **Forgetting pagination** (1 MB per call).
5. **Creating too many GSIs** and paying for every write several times.
6. **Using DynamoDB when you need joins** and ad hoc analytics.
7. **Storing big blobs** in items.
8. **Expecting TTL to delete at the exact second.**
9. **Assuming strongly consistent reads work on a GSI.**
10. **Not using a gateway VPC endpoint** and paying NAT charges for DynamoDB traffic.

---

## ✅ Check yourself

**Beginner**

1. What is the difference between a partition key and a sort key?
2. What is the difference between Query and Scan?
3. Name the two capacity modes.

<details><summary>Answers</summary>

1. The partition key decides where the item is stored (by hash). The sort key keeps items with the same partition key in sorted order and, together with the partition key, makes the primary key unique.
2. Query reads only items with one partition key value (and optional sort condition), efficient. Scan reads the whole table, expensive.
3. On-demand (pay per request) and provisioned (set RCU/WCU, often with auto scaling).
</details>

**Architect**

4. Your table throttles even though consumed capacity is well below provisioned. Why, and what do you do?
5. A product needs "orders by status" at 5,000 writes/s but 95% of orders are `PENDING`. What is the risk and a fix?

<details><summary>Answers</summary>

4. A hot partition: one partition key value is receiving a disproportionate share, exceeding the per-partition limit (about 1,000 WCU or 3,000 RCU). Find it with Contributor Insights, choose a higher-cardinality key or shard the key, cache hot reads with DAX, or move to on-demand (which also has per-partition limits).
5. A GSI with `status` as partition key puts most writes on one index partition, throttling and back-pressuring the table. Use a sparse index (only items still pending carry the attribute), shard the key (`PENDING#0..9`), or use a queue (SQS) for the work queue pattern.
</details>

---

## 🎤 Interview questions

1. **How does DynamoDB achieve consistent performance at scale?**
<details><summary>Answer</summary>It hash-partitions data by partition key across many storage nodes, replicates each partition across three AZs, and splits partitions automatically. Request routing is a hash computation, not a search, so latency stays stable as data grows.</details>

2. **When do you use a GSI vs an LSI?**
<details><summary>Answer</summary>GSI for a different partition key, added any time, eventually consistent, own capacity. LSI for an alternate sort key under the same partition key, created only with the table, supports strong consistency, 10 GB limit per key value.</details>

3. **How do you handle a hot partition?**
<details><summary>Answer</summary>Redesign for higher cardinality, add a shard suffix and fan out reads, cache with DAX, spread traffic with randomization, and use Contributor Insights to find offenders.</details>

4. **On-demand vs provisioned?**
<details><summary>Answer</summary>On-demand for spiky or unknown traffic with no planning. Provisioned with auto scaling (and reserved capacity) for steady predictable traffic, which is cheaper at sustained load.</details>

5. **How do you implement optimistic locking?**
<details><summary>Answer</summary>Keep a version attribute, update with a condition expression that the version equals the value you read, increment it, and retry on `ConditionalCheckFailedException`.</details>

6. **How do global tables resolve conflicts, and what is the availability SLA?**
<details><summary>Answer</summary>By default last-writer-wins using timestamps across Regions; the global tables SLA is 99.999%. Check docs for newer strong-consistency options.</details>

---

## 📚 Official docs

- [What is Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [DynamoDB core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html)
- [Best practices for DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html)
- [DynamoDB pricing](https://aws.amazon.com/dynamodb/pricing/)
- [AWS CLI: dynamodb](https://docs.aws.amazon.com/cli/latest/reference/dynamodb/index.html)

---

## 🔗 Related topics

- Previous: [054 Aurora](../054-aurora/README.md)
- Next: [056 ElastiCache and MemoryDB](../056-elasticache-and-memorydb/README.md)
- Related: [052 Choosing a database](../052-choosing-a-database/README.md), [051 AWS Backup](../051-aws-backup/README.md), [030 PrivateLink and VPC endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md), [057 Specialty databases](../057-specialty-databases/README.md)
