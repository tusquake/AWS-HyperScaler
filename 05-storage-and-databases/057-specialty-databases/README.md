# 057. Specialty Databases

> Besides relational and key-value, AWS has purpose-built databases: DocumentDB (documents), Neptune (graphs), Keyspaces (Cassandra), Timestream for InfluxDB (time series), OpenSearch (search) and Aurora DSQL (global SQL).

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~70 min | **Cost to practice:** Cents with Keyspaces on-demand (the lab); DocumentDB, Neptune and InfluxDB bill hourly for instances, so only create them for short tests (check the pricing pages)

---

## 🧠 In plain English (real-world analogy)

You have already met the filing cabinet (relational) and the coat-check (DynamoDB). Specialty databases are **specialist tools in a workshop**:

- A **photo album of loose documents**: each page can look different (DocumentDB).
- A **corkboard with string** joining photos of people: who knows whom (Neptune).
- A **huge ledger with rows spread across many clerks**, where each clerk owns a range of rows (Keyspaces, Cassandra style).
- A **thermometer log**: one reading per minute, forever, mostly asking "what was it last week?" (time series).
- A **library card catalog with every word indexed** (OpenSearch).
- A **bank with branches in many countries that all accept deposits** and agree later (Aurora DSQL).

| Tool | Database | Shape of data |
|---|---|---|
| Photo album of loose pages | **DocumentDB** | JSON documents |
| Corkboard with string | **Neptune** | Nodes and edges |
| Clerks owning row ranges | **Keyspaces** | Wide-column tables |
| Thermometer log | **Timestream for InfluxDB** | Time series points |
| Card catalog | **OpenSearch Service** | Indexed text and logs |
| Multi-country bank | **Aurora DSQL** | Relational, distributed |

> 💡 **Where the analogy breaks:** each tool can sometimes do another's job (you can store a graph in SQL tables), but it gets slow or painful as it grows. "Specialty" means the engine's internals are built around one shape of question.

---

## 🤔 Why does this exist?

- **One engine cannot be best at everything.** Deep graph traversals in SQL need many self-joins, each slower than the last. A graph engine follows pointers.
- **Apps already speak these APIs.** Teams running MongoDB, Cassandra or InfluxDB can move to AWS and keep their drivers and queries.
- **Operations are the pain.** Running a Cassandra or Mongo cluster means rolling upgrades, repair and capacity planning.
- **Scale shapes differ.** Sensor data arrives at millions of points per second and is mostly appended, never updated.
- **Search and relevance** (typo tolerance, scoring, facets) need an inverted index, which relational engines do poorly.

---

## ⚡ In one minute

- **DocumentDB** = MongoDB-API-compatible document database (instance-based, cluster with shared storage like Aurora).
- **Neptune** = graph database (queries in Gremlin, openCypher, SPARQL), plus **Neptune Analytics** for graph analytics and vector search.
- **Keyspaces (for Apache Cassandra)** = serverless, CQL-compatible wide-column store.
- **Timestream** = time series. **Timestream for LiveAnalytics is closed to new customers**; new designs use **Timestream for InfluxDB**, or DynamoDB and S3.
- **OpenSearch Service** (and OpenSearch Serverless) = search, log analytics, and vector search.
- **Aurora DSQL** = serverless, distributed, PostgreSQL-compatible SQL with multi-Region active-active.
- **QLDB (ledger database) has ended**; AWS recommends Aurora PostgreSQL with audit tables for such needs.
- Pick a specialty database only when data shape or API compatibility clearly demands it.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Document** | A JSON-like record (nested fields, arrays) |
| **Collection** | A group of documents (like a table) in MongoDB terms |
| **MongoDB API compatible** | Speaks the MongoDB wire protocol, but is not MongoDB itself |
| **Node / vertex** | A thing in a graph (a person, a product) |
| **Edge** | A relationship between nodes (FOLLOWS, BOUGHT) |
| **Property graph** | Nodes and edges with key-value properties. Queried with Gremlin or openCypher |
| **RDF / SPARQL** | Another graph model (triples) and its query language |
| **Traversal** | Walking edges to answer "friends of friends" |
| **Gremlin / openCypher** | Graph query languages |
| **Wide-column store** | Rows with a partition key and many columns, spread across nodes (Cassandra) |
| **CQL** (Cassandra Query Language) | SQL-like language for Cassandra |
| **Partition key / clustering key** | Chooses the node / orders rows inside a partition (Cassandra) |
| **Time series** | Measurements ordered by time |
| **Tag / field (InfluxDB)** | Tags are indexed labels; fields are the measured values |
| **Retention policy** | How long data is kept before deletion |
| **Inverted index** | A word-to-documents index that makes text search fast |
| **Shard (OpenSearch)** | A slice of an index spread over nodes |
| **Optimistic concurrency control (OCC)** | Transactions proceed without locks and check for conflicts at commit (Aurora DSQL) |
| **Active-active** | Multiple Regions accept writes at once |
| **Vector search** | Finding items by meaning using embeddings (lists of numbers) |

---

## 🟢 Level 1 - Beginner: the basics

### The map

```mermaid
flowchart TD
    Q["What shape is my data?"] --> J{"JSON documents,<br/>MongoDB app?"}
    J -->|"yes"| DDB["DocumentDB"]
    Q --> G{"Relationships are<br/>the main question?"}
    G -->|"yes"| N["Neptune"]
    Q --> C{"Cassandra app or<br/>huge write-heavy wide tables?"}
    C -->|"yes"| K["Keyspaces"]
    Q --> T{"Metrics over time?"}
    T -->|"yes"| TS["Timestream for InfluxDB"]
    Q --> S{"Text search, logs,<br/>vectors?"}
    S -->|"yes"| O["OpenSearch"]
    Q --> D{"Global SQL with<br/>multi-Region writes?"}
    D -->|"yes"| DSQL["Aurora DSQL"]
```

### 1. DocumentDB (MongoDB compatibility)

A **document database** stores each record as a JSON-like document. There is no rigid schema: one product might have `{name, price, sizes: [...]}` and another `{name, price, battery: {...}}`.

**Under the hood:** DocumentDB's architecture resembles Aurora. Compute instances are separated from a **distributed storage layer** that keeps **six copies of data across three AZs** and grows automatically (up to 128 TiB per cluster in current versions; check docs). You get a **primary** instance and up to **15 replicas**. It implements the MongoDB API (specific versions such as 4.0, 5.0, 8.0 compatibility) but is **not MongoDB**: some operators and features differ or are missing. There is also an **elastic cluster** option that shards data across many nodes for very large write scale.

Why use it: your team has a MongoDB app, uses `pymongo` or Mongoose, and wants managed HA and backups without running replica sets.

### 2. Neptune (graph)

In a relational database, "friends of friends of friends" needs a self-join per level. The cost grows quickly with depth. A **graph database** stores each node with direct references to its edges, so a traversal **follows pointers** and its cost depends on the neighborhood you visit, not on total table size.

**Under the hood:** Neptune uses the same style of **shared, six-way replicated storage** across three AZs, with one writer and up to 15 readers. It stores data as a property graph (Gremlin and openCypher) or RDF (SPARQL). **Neptune Analytics** is a separate memory-optimized engine for graph algorithms (PageRank, community detection) and vector similarity at scale.

Use cases: social networks, fraud rings, recommendation engines, knowledge graphs, network and IT dependency maps, identity graphs.

### 3. Keyspaces (for Apache Cassandra)

Cassandra is a **wide-column** database built for huge write throughput and linear scale. Data is split by **partition key** over many nodes (each partition is replicated). Within a partition, rows are sorted by **clustering keys**. You query by partition key; there are no joins.

**Under the hood:** Keyspaces is serverless. You do not see nodes. It runs a **CQL-compatible** API on top of AWS-managed storage with replication across three AZs. You choose **on-demand** or **provisioned** capacity (like DynamoDB). It supports CQL (via `cqlsh` and Cassandra drivers).

Use when you already run Cassandra, or want Cassandra's data model without operating it. If you are starting fresh, DynamoDB is often simpler and more feature-rich on AWS.

### 4. Timestream for InfluxDB (time series)

A **time series database** stores measurements with timestamps: CPU every 10 seconds, temperature every minute. Its internals favor append-only writes, time-based partitioning, compression of similar values, and fast queries over time ranges with downsampling (average per hour).

**Important status note (verify in docs):**

- **Timestream for LiveAnalytics** (the original serverless service) is **not open to new customers** (announced 2025). Existing users can continue; AWS suggests migrating.
- **Timestream for InfluxDB** is a managed **InfluxDB** (open-source time series engine) running on instances, available to new customers.
- Other options: DynamoDB with time-based sort keys and TTL, or S3 plus Athena for long-term storage, or Amazon Managed Service for Prometheus for infrastructure metrics.

### 5. OpenSearch Service (search and analytics)

Search engines build an **inverted index**: for each word, a list of documents containing it. That makes "find all documents containing *refund* and *damaged*, ranked by relevance" fast. OpenSearch (a fork of Elasticsearch) also powers **log analytics** and **vector search** (semantic similarity for AI).

Two flavors: **managed domains** (you pick instance types, shards, replicas) and **OpenSearch Serverless** (collections that scale by OpenSearch Compute Units, OCUs).

### 6. Aurora DSQL (distributed SQL, newer)

Aurora DSQL is a **serverless, distributed relational database** that speaks PostgreSQL. It stores data across multiple AZs and can run **multi-Region clusters** where each Region accepts reads and writes (active-active) with strong consistency. It uses **optimistic concurrency control**: transactions do not lock; if two conflict, one fails at commit and must retry. It supports a **subset** of PostgreSQL features (no foreign key constraints enforced in the early versions, some extensions unsupported, limits on transaction size). Check the current documentation before choosing it.

### 7. QLDB has ended

Amazon QLDB (a ledger database with an immutable history) reached end of support in 2025. For an audit-style, tamper-evident history use **Aurora PostgreSQL** with an append-only table design and database activity streams, or DynamoDB with Streams and S3 Object Lock for copies.

### First hands-on: a Keyspaces table (cheap and serverless)

We choose Keyspaces for the lab because it has no hourly instance charge. **On-demand** billing charges per request and storage. A dozen requests cost a fraction of a cent. Region **us-east-1**.

**Console steps**

1. Open **Console, Amazon Keyspaces, Keyspaces, Create keyspace**. Name `demo_ks`. Keyspace is replicated in a single Region. Create.
2. **Create table** in `demo_ks`. Name `events`. Columns: `id` (text), `ts` (timestamp), `msg` (text). Partition key `id`, clustering column `ts` (descending). Capacity mode: **On-demand**. Create.

✅ You should see the table with status **Active**.

**CLI equivalent**

```bash
aws keyspaces create-keyspace --keyspace-name demo_ks --region us-east-1

aws keyspaces create-table \
    --keyspace-name demo_ks \
    --table-name events \
    --schema-definition 'allColumns=[{name=id,type=text},{name=ts,type=timestamp},{name=msg,type=text}],partitionKeys=[{name=id}],clusteringKeys=[{name=ts,orderBy=DESC}]' \
    --capacity-specification throughputMode=PAY_PER_REQUEST

aws keyspaces get-table --keyspace-name demo_ks --table-name events \
    --query status
```

**Use it with CQL.** In **CloudShell** or any shell with `cqlsh`, connect over TLS on port 9142 using the service endpoint `cassandra.us-east-1.amazonaws.com` and service-specific credentials (created in IAM under your user, "Security credentials, Credentials for Amazon Keyspaces") or the SigV4 plugin with IAM roles. Follow the "Using cqlsh to connect" page in the official docs for the exact setup, including the Starfield root certificate. Then:

```sql
INSERT INTO demo_ks.events (id, ts, msg) VALUES ('sensor-1', toTimestamp(now()), 'boot');
INSERT INTO demo_ks.events (id, ts, msg) VALUES ('sensor-1', toTimestamp(now()), 'temp ok');
SELECT * FROM demo_ks.events WHERE id = 'sensor-1';
```

✅ You should see both rows for `sensor-1`, newest first.

(The Console also includes a **CQL editor** under Keyspaces, which avoids installing `cqlsh`.)

**What just happened?**

1. You defined a **partition key** (`id`) and a **clustering key** (`ts`). All events for one sensor live together, sorted by time.
2. The query by `id` hit one partition. A query without the partition key would need `ALLOW FILTERING` (a full scan) and is discouraged.
3. You did no server sizing: Keyspaces scaled and billed per request.

> 🔎 **Common first errors**
> - `Unable to connect ... SSL`: Keyspaces needs TLS and the right root certificate. Follow the docs.
> - `Unauthorized` / `Authentication failed`: wrong service-specific credentials, or the IAM user lacks Keyspaces permissions (`cassandra:*` actions).
> - `Cannot execute this query as it might involve data filtering`: you filtered on a non-key column. Query by partition key.
> - Table in `CREATING` state: wait a few seconds; Keyspaces creates tables asynchronously.

---

## 🟡 Level 2 - Practitioner: using it for real

### DocumentDB in practice

**Create (Console is easiest; CLI shown for shape):**

```bash
aws docdb create-db-subnet-group \
    --db-subnet-group-name docdb-subnets \
    --db-subnet-group-description "DocDB private subnets" \
    --subnet-ids subnet-0aaa1111bbbb2222c subnet-0ddd3333eeee4444f

aws docdb create-db-cluster \
    --db-cluster-identifier demo-docdb \
    --engine docdb \
    --master-username docdbadmin \
    --manage-master-user-password \
    --db-subnet-group-name docdb-subnets \
    --vpc-security-group-ids sg-0dbdbdbdbdbdbdbdb \
    --storage-encrypted

aws docdb create-db-instance \
    --db-instance-identifier demo-docdb-1 \
    --db-instance-class db.t4g.medium \
    --engine docdb \
    --db-cluster-identifier demo-docdb
```

(Instance classes and password options vary by version; run `aws docdb create-db-cluster help`.) As with Aurora, a cluster has no compute until you add an instance.

**Connect** with the `mongosh` shell from an EC2 instance in the VPC, using TLS and the Amazon global CA bundle:

```bash
mongosh --tls --host demo-docdb.cluster-abc123.us-east-1.docdb.amazonaws.com:27017 \
    --tlsCAFile global-bundle.pem --username docdbadmin
```

```javascript
db.products.insertOne({ name: "Trail Shoe", price: 89.9, sizes: [8, 9, 10], specs: { weight: "280g" } })
db.products.createIndex({ name: 1 })
db.products.find({ price: { $lt: 100 } })
```

**Practical points:**

- Use the connection string with `replicaSet=rs0&readPreference=secondaryPreferred&retryWrites=false` (DocumentDB does not support retryable writes in some versions; follow the current doc).
- Check compatibility of operators and features before migrating a MongoDB app. Use the AWS **DocumentDB compatibility tool** and DMS for migration ([058](../058-database-migration-service/README.md)).
- Indexes matter a lot. Check `explain()` plans.
- Sizing: memory should hold your **working set** and indexes.

### Neptune in practice

Create a cluster (instances or serverless):

```bash
aws neptune create-db-cluster \
    --db-cluster-identifier demo-neptune \
    --engine neptune \
    --serverless-v2-scaling-configuration MinCapacity=1,MaxCapacity=4 \
    --vpc-security-group-ids sg-0dbdbdbdbdbdbdbdb \
    --db-subnet-group-name neptune-subnets

aws neptune create-db-instance \
    --db-instance-identifier demo-neptune-1 \
    --db-cluster-identifier demo-neptune \
    --engine neptune \
    --db-instance-class db.serverless
```

Query with **openCypher** over HTTPS from inside the VPC:

```bash
curl -X POST https://demo-neptune.cluster-abc123.us-east-1.neptune.amazonaws.com:8182/openCypher \
    -d "query=CREATE (a:Person {name:'Ana'})-[:FOLLOWS]->(b:Person {name:'Raj'}) RETURN a,b"

curl -X POST https://demo-neptune.cluster-abc123.us-east-1.neptune.amazonaws.com:8182/openCypher \
    -d "query=MATCH (p:Person {name:'Ana'})-[:FOLLOWS*1..3]->(q) RETURN q.name"
```

If IAM database authentication is on (recommended), sign requests with SigV4 (for example `awscurl`). The pattern `-[:FOLLOWS*1..3]->` means "follow 1 to 3 hops". In SQL that would be three self-joins.

Neptune ML and vector search add graph neural networks and similarity inside Neptune Analytics.

### Keyspaces in practice

- **Data modeling is query-first** (like DynamoDB). One table per query pattern, duplicating data as needed.
- **Capacity modes:** on-demand (pay per request) or provisioned with auto scaling. Cassandra consistency levels `LOCAL_QUORUM` is supported for writes and reads; stick with documented levels.
- **TTL** per row or column, **PITR** (35 days), multi-Region replication available. Check feature support: not every Cassandra feature exists (for example some lightweight transaction and materialized view behavior differs).
- Migrate from Cassandra with `cqlsh COPY`, or the AWS-provided migration tooling.

### OpenSearch in practice

Typical flows:

1. **Application search:** index product documents; users search by text with filters and facets.
2. **Log analytics:** CloudWatch Logs or Firehose delivers to OpenSearch; dashboards show errors.
3. **Vector search:** store embeddings from Bedrock and run k-NN queries for retrieval-augmented generation (RAG).

```bash
curl -XPUT "https://search-demo-abc.us-east-1.es.amazonaws.com/products/_doc/1" \
     -H 'Content-Type: application/json' \
     -d '{"name":"Trail Shoe","desc":"lightweight running shoe","price":89.9}'

curl "https://search-demo-abc.us-east-1.es.amazonaws.com/products/_search?q=running"
```

(Requests are signed or authorized via fine-grained access control; a domain placed in a VPC has no public endpoint.) OpenSearch is a **search index, not your database of record**. Keep the source of truth in a database and sync into OpenSearch (for example with DynamoDB zero-ETL or Streams).

### Timestream for InfluxDB in practice

You create a **DB instance** (instance class, storage, optionally Multi-AZ), then use InfluxDB's standard API with a token:

```text
# Line protocol: measurement,tag=value field=value timestamp
cpu,host=web-1 usage=0.43 1766000000000000000
```

Queries use Flux or InfluxQL. Set a **retention** (bucket retention) so old data deletes itself, and downsample to coarser buckets for long-term trends. For metrics of AWS resources themselves, CloudWatch is simpler. For Kubernetes and Prometheus, see Amazon Managed Service for Prometheus.

### Aurora DSQL in practice

```bash
aws dsql create-cluster --region us-east-1
```

(Run `aws dsql help` to confirm current commands; features and options are evolving.) You then connect with a PostgreSQL client using a **short-lived IAM authentication token** instead of a password. Application code must **retry** transactions that fail with serialization conflicts, because DSQL uses optimistic concurrency. Keep transactions small and avoid hot rows.

### Integrations summary

| Database | Key integrations |
|---|---|
| DocumentDB | DMS migration, Lambda, CloudWatch, Secrets Manager, AWS Backup, change streams |
| Neptune | S3 bulk loader, Neptune ML (SageMaker), Bedrock knowledge graphs, Streams, CloudWatch |
| Keyspaces | IAM auth (SigV4), Lambda, CloudWatch, AWS Backup via PITR, VPC endpoint |
| Timestream InfluxDB | Telegraf agents, Grafana, S3, CloudWatch |
| OpenSearch | Firehose, CloudWatch Logs, DynamoDB zero-ETL, Bedrock, Lambda, Cognito |
| Aurora DSQL | IAM tokens, CloudWatch, AWS Backup (check), PostgreSQL drivers |

### Pricing models

| Service | What you pay for |
|---|---|
| **DocumentDB** | Instance-hours, storage GB-month, I/O requests (or I/O-optimized), backup beyond free, data transfer. Elastic clusters: per vCPU-hour of shard capacity |
| **Neptune** | Instance-hours or NCU-hours (serverless), storage, I/O, backups. Neptune Analytics: per m-NCU-hour |
| **Keyspaces** | On-demand: per read/write request unit. Provisioned: per capacity-hour. Plus storage, PITR, multi-Region replication |
| **Timestream for InfluxDB** | Instance-hours, storage, Multi-AZ replica |
| **OpenSearch** | Instance-hours, EBS storage, UltraWarm/cold storage; Serverless: OCU-hours plus storage |
| **Aurora DSQL** | Distributed Processing Units (DPUs) consumed plus storage (check current model on pricing page) |

All differ per Region. See each pricing page, and set budgets and alarms: [008 Billing and cost basics](../../01-aws-fundamentals/008-billing-and-cost-basics/README.md).

### Monitoring and troubleshooting

| Service | Watch | Common problems |
|---|---|---|
| DocumentDB | CPU, `FreeableMemory`, `BufferCacheHitRatio`, connections, replica lag | Missing indexes, working set bigger than RAM, unsupported MongoDB operator, retryable writes setting |
| Neptune | CPU, `MainRequestQueuePendingRequests`, cache hit ratio, slow query log | Deep unbounded traversals, supernodes (nodes with millions of edges), missing limits |
| Keyspaces | Consumed capacity, throttles (`WriteThrottleEvents`), system errors | Hot partitions, `ALLOW FILTERING` scans, large partitions |
| InfluxDB | CPU, disk, write errors | High cardinality tags causing memory blowup |
| OpenSearch | Cluster status (green/yellow/red), JVM memory pressure, disk, search latency | Too many shards, yellow status from unassigned replicas, mapping explosion, red = missing primary shard |
| Aurora DSQL | Conflict/retry rates, latency, DPUs | Transaction conflicts from hot rows, transaction size limits |

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

1. **Polyglot with a system of record.** One authoritative store (Aurora or DynamoDB), plus derived stores: OpenSearch for search, Neptune for recommendations, S3 for analytics. Feed them by **change data capture** (DynamoDB Streams, DMS, Debezium, zero-ETL), never by dual writes from the app.
2. **Fraud graph.** Payments in Aurora; each transaction also appears as edges (card, device, address, account) in Neptune. A real-time check traverses 2-3 hops for suspicious shared devices.
3. **Catalog service on documents.** DocumentDB or DynamoDB for flexible product attributes. Search through OpenSearch.
4. **IoT telemetry pipeline.** IoT Core to Kinesis, hot data in InfluxDB or DynamoDB (last 7 days), cold data in S3 Parquet queried with Athena.
5. **Global active-active SQL** with Aurora DSQL when strong consistency across Regions and SQL are both required.
6. **RAG with vector search.** Embeddings in OpenSearch (or Aurora PostgreSQL pgvector, Neptune Analytics, DocumentDB, MemoryDB), retrieved before calling an LLM.
7. **Cassandra migration.** Dual-write or CDC into Keyspaces, verify, cut over.

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **DocumentDB** | MongoDB API, managed HA, 6-way storage | Not full MongoDB, no multi-Region writes (global clusters are read-only secondaries), instance-based | Existing MongoDB apps with compatible features |
| **DynamoDB (instead of DocumentDB)** | Serverless, scale, global tables | Different API, key-based modeling | New apps, huge scale |
| **MongoDB Atlas on AWS (partner)** | Real MongoDB, all features | Third-party billing and integration | Need full MongoDB features |
| **Neptune** | Deep traversals fast, multiple query languages | Specialized skills, instance cost | Relationship-centric queries |
| **SQL recursive queries** | No new tech | Slow beyond a few hops at scale | Small graphs, shallow |
| **Keyspaces** | Serverless Cassandra API | Feature subset, cost at high steady throughput | Cassandra migrations |
| **DynamoDB (instead of Keyspaces)** | Richer AWS integration | Rewrite from CQL | New builds |
| **InfluxDB (Timestream)** | Native InfluxDB tools | Instance-based, you size it | Existing InfluxDB/Telegraf stack |
| **CloudWatch metrics** | No servers | Not for custom high-cardinality analytics | AWS operational metrics |
| **OpenSearch** | Search, logs, vectors in one | Cluster operations, shard planning, not transactional | Search and log analytics |
| **Aurora DSQL** | Multi-Region active-active SQL, serverless | Newer, PostgreSQL subset, OCC retries | Global SQL |

### HA, DR and SLA

| Service | In-Region | Cross-Region |
|---|---|---|
| DocumentDB | Storage 6 copies/3 AZs; replicas for failover (typically under 30 seconds) | Global clusters (read replicas in other Regions) |
| Neptune | Same shared-storage model, replicas | Global Database (read-only secondaries) |
| Keyspaces | 3 AZ replication | Multi-Region replication (active-active) |
| InfluxDB | Multi-AZ option with a standby | Backups and manual rebuild |
| OpenSearch | Multi-AZ with standby, replicas per shard | Cross-cluster replication, snapshots to S3 |
| Aurora DSQL | Multi-AZ by design | Multi-Region clusters (active-active) with witness Region |

Each service publishes its own SLA. Read it, and note that SLAs often require Multi-AZ configurations.

### Security and IAM

- **All of them live in your VPC or behind IAM:** keep them in private subnets, security group chains, no public access ([023 Security groups and NACLs](../../03-networking-vpc/023-security-groups-and-nacls/README.md)).
- **Encrypt at rest (KMS) and in transit (TLS)**; DocumentDB and Neptune enforce TLS options via parameter groups, Keyspaces requires TLS.
- **Authentication:** Keyspaces and DSQL use IAM (SigV4 or tokens); Neptune supports IAM DB authentication; DocumentDB uses database users with passwords (store in Secrets Manager, rotate); OpenSearch uses fine-grained access control plus IAM or SAML; InfluxDB uses tokens (store in Secrets Manager).
- **Least privilege:** scope IAM actions and tag conditions ([014 Roles and STS](../../02-iam-and-identity/014-roles-and-sts/README.md)).
- **Audit logging:** DocumentDB audit logs, Neptune audit logs, CloudTrail, OpenSearch audit logs, to CloudWatch Logs.
- **Data classification:** specialty stores often hold copies of sensitive data (search indexes of PII). Treat them as in scope for compliance and deletion requests (GDPR erase must reach every copy).

### Networking

- Instance-based services (DocumentDB, Neptune, OpenSearch VPC domains, InfluxDB) expose private endpoints in your subnets; use peering, Transit Gateway or VPN to reach them ([029](../../03-networking-vpc/029-transit-gateway/README.md)).
- **Keyspaces** and **DSQL** are regional service endpoints; use **VPC interface endpoints (PrivateLink)** to keep traffic private ([030](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)).
- Keep applications and data in the same Region, and in the same AZ for the lowest latency where possible.

### Cost levers

| Lever | Applies to |
|---|---|
| Serverless / on-demand modes | Neptune Serverless, Keyspaces on-demand, OpenSearch Serverless, DSQL |
| Right-size instances from metrics | DocumentDB, Neptune, OpenSearch, InfluxDB |
| Graviton instance classes | DocumentDB, Neptune, OpenSearch |
| Reserved instances | DocumentDB, Neptune, OpenSearch (steady load) |
| I/O-Optimized vs Standard | DocumentDB, Neptune |
| UltraWarm / cold tiers and index lifecycle | OpenSearch logs |
| TTL and retention | Keyspaces, InfluxDB, OpenSearch (ISM policies) |
| Delete unused clusters, snapshots | All |
| Fewer shards, correct shard size (10-50 GB) | OpenSearch |
| Avoid duplicating data without a reason | All |

### Quotas and limits (verify current values)

- DocumentDB: up to 15 replicas per cluster, storage up to 128 TiB; document size 16 MB.
- Neptune: up to 15 read replicas; storage up to 128 TiB.
- Keyspaces: row size limit (about 1 MB), partition size guidance, per-table throughput quotas. Request increases in Service Quotas.
- OpenSearch: per-domain instance limits, shard-per-node guidance, JVM heap about half of RAM up to ~31 GB.
- Aurora DSQL: limits on transaction size, rows modified per transaction and transaction duration; check current docs.
- Request raises via Service Quotas ([010](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md)).

### When NOT to use specialty databases

- You can solve it well with PostgreSQL (JSONB for documents, recursive CTEs for small graphs, full-text search, pgvector). **Fewer databases means fewer things to run.** Use them until a measured limit appears.
- You are starting fresh and DynamoDB fits: skip DocumentDB and Keyspaces.
- You need real MongoDB features such as certain aggregation stages or multi-document transaction behavior: Atlas or self-managed MongoDB on EC2.
- Graph with shallow joins and small size: SQL.
- Tiny search needs: PostgreSQL full-text search is enough.
- A closed or ended service (QLDB, Timestream LiveAnalytics for new customers).

### Alternatives and other clouds

| Need | AWS | Google Cloud | Azure |
|---|---|---|---|
| Documents | DocumentDB, DynamoDB | Firestore, MongoDB Atlas | Cosmos DB (NoSQL / MongoDB API) |
| Graph | Neptune | (partner or self-managed, Spanner Graph) | Cosmos DB Gremlin API |
| Wide column | Keyspaces, DynamoDB | Bigtable | Cosmos DB Cassandra API |
| Time series | Timestream for InfluxDB | Bigtable, BigQuery | Azure Data Explorer |
| Search | OpenSearch | Elastic on GCP, Vertex AI Search | Azure AI Search |
| Global SQL | Aurora DSQL | Spanner | Cosmos DB for PostgreSQL / Azure SQL |

### Anti-patterns

- Adding a specialty database "because it is the right tool" before a measured need.
- Dual-writing to multiple stores from the app with no reconciliation.
- Using OpenSearch as the primary store.
- Unbounded graph traversals (`*` with no depth limit) and super-nodes.
- Cassandra-style wide partitions growing forever (add time bucketing).
- High-cardinality tags in InfluxDB (a unique ID as a tag).
- OpenSearch with thousands of tiny shards.
- Assuming "MongoDB compatible" means every MongoDB feature works.
- Ignoring that DSQL transactions can fail on conflict and need retries.
- Running a lab cluster over a weekend.

---

## 🌍 Real-world example

**A marketplace** sells 2 million products and has 5 million users. Needs: fast shopping, search with typo tolerance, "people also bought" recommendations, and fraud detection.

| Need | Store | Why |
|---|---|---|
| Orders, payments, users (system of record) | Aurora PostgreSQL | Transactions and joins |
| Product catalog with variable attributes | DynamoDB (flexible items) | Key lookups, spiky traffic |
| Search box, filters, autocomplete | OpenSearch (3 data nodes, replicas, Multi-AZ) | Inverted index relevance |
| Recommendations and fraud rings | Neptune Serverless | Graph traversals of 2-3 hops |
| Product embedding search ("similar to this photo") | OpenSearch k-NN | Vector search |
| Click and clickstream analytics | S3 plus Athena | Cheap scans |

```mermaid
flowchart LR
    APP["App"] --> A["Aurora PostgreSQL<br/>system of record"]
    APP --> D["DynamoDB catalog"]
    D -->|"Streams"| L["Lambda"] --> OS["OpenSearch<br/>search + vectors"]
    A -->|"CDC (DMS)"| N["Neptune<br/>graph"]
    APP -->|"search"| OS
    APP -->|"recommend / fraud"| N
```

**Numbers:** 2 million products at about 2 KB each is about 4 GB of catalog, tiny. Search index with embeddings (1,024 floats, about 4 KB each) adds about 8 GB. Neptune holds 5M users and 40M edges (purchases, devices), fitting in a few `db.r6g.xlarge`-class instances or a serverless range of 2-16 NCU. A fraud check traverses user, device and card in under 50 ms.

**Reasoning:** every derived store is rebuildable from Aurora and DynamoDB through CDC, so a lost or corrupted OpenSearch or Neptune cluster can be recreated. The team started with only Aurora and PostgreSQL full-text search, and adopted OpenSearch when search relevance became a business need, and Neptune when fraud rules needed multi-hop checks.

---

## 🧹 Clean up

```bash
# Keyspaces lab
aws keyspaces delete-table --keyspace-name demo_ks --table-name events
aws keyspaces delete-keyspace --keyspace-name demo_ks

# DocumentDB (if created)
aws docdb delete-db-instance --db-instance-identifier demo-docdb-1
aws docdb delete-db-cluster --db-cluster-identifier demo-docdb --skip-final-snapshot
aws docdb delete-db-subnet-group --db-subnet-group-name docdb-subnets

# Neptune (if created)
aws neptune delete-db-instance --db-instance-identifier demo-neptune-1 --skip-final-snapshot
aws neptune delete-db-cluster --db-cluster-identifier demo-neptune --skip-final-snapshot

# Aurora DSQL (if created): use the Console or:
aws dsql delete-cluster --identifier <cluster-identifier>
```

For OpenSearch and InfluxDB created in the Console, delete the domain or DB instance there. Check for leftover snapshots, ENIs, security groups, IAM service-specific credentials (delete them in IAM) and test EC2 clients. Lab only: use real final snapshots for real data.

---

## ⚠️ Common mistakes

1. **Choosing a specialty database before PostgreSQL has been proven insufficient.**
2. **Assuming "MongoDB compatible" means "is MongoDB".**
3. **Using OpenSearch as a primary database.**
4. **Unbounded graph traversals** and super-nodes.
5. **Querying Cassandra-style tables without the partition key.**
6. **Making user IDs tags in InfluxDB** (cardinality explosion).
7. **Too many small OpenSearch shards** and single-node "production" domains (status stays yellow).
8. **Picking Timestream LiveAnalytics or QLDB for a new build** without checking status.
9. **Forgetting retries** with Aurora DSQL's optimistic concurrency.
10. **Leaving clusters running** after a lab. They bill by the hour.

---

## ✅ Check yourself

**Beginner**

1. Which database fits "friends of friends of friends" questions?
2. What is the difference between DocumentDB and MongoDB?
3. Why does Keyspaces want you to query by partition key?

<details><summary>Answers</summary>

1. A graph database such as Neptune.
2. DocumentDB implements the MongoDB API on AWS's own storage engine. It is compatible with many MongoDB features, but not identical, and not all features exist.
3. Data is distributed by partition key across nodes, so a query with the key goes to one place. Without it, the system must scan many partitions.
</details>

**Architect**

4. A team wants OpenSearch as the only store for orders. What do you say and recommend?
5. How do you keep a Neptune graph and an Aurora database consistent?

<details><summary>Answers</summary>

4. OpenSearch is eventually consistent, has no transactional guarantees and is built around search, not as a system of record. Keep orders in Aurora or DynamoDB and index into OpenSearch by CDC.
5. Treat Aurora as the source of truth and feed Neptune using CDC (DMS or events). Make the pipeline idempotent, monitor lag, and be able to rebuild the graph from the source.
</details>

---

## 🎤 Interview questions

1. **When would you choose DocumentDB over DynamoDB?**
<details><summary>Answer</summary>When migrating an existing MongoDB application whose features are compatible, and you want to keep the API and drivers. For new serverless, huge-scale key-based workloads DynamoDB is usually better.</details>

2. **Why do graph databases beat SQL for deep relationship queries?**
<details><summary>Answer</summary>They store adjacency directly, so traversals follow pointers with cost proportional to the visited neighborhood, whereas SQL needs a join per hop over large tables.</details>

3. **What happened to Timestream for LiveAnalytics and QLDB?**
<details><summary>Answer</summary>Timestream for LiveAnalytics stopped accepting new customers in 2025, with Timestream for InfluxDB as the AWS path for new users; QLDB reached end of support in 2025. Always check service availability before designing.</details>

4. **How do you design OpenSearch for logs?**
<details><summary>Answer</summary>Time-based indices (daily), index lifecycle policies to move to warm and cold tiers and delete, right-sized shards (10-50 GB), replicas for HA, Multi-AZ with standby, and fine-grained access control.</details>

5. **What is different about transactions in Aurora DSQL?**
<details><summary>Answer</summary>Optimistic concurrency control: no locks during the transaction, conflicts detected at commit, so applications must retry failed transactions and keep them small.</details>

---

## 📚 Official docs

- [What is Amazon DocumentDB](https://docs.aws.amazon.com/documentdb/latest/developerguide/what-is.html)
- [What is Amazon Neptune](https://docs.aws.amazon.com/neptune/latest/userguide/intro.html)
- [What is Amazon Keyspaces](https://docs.aws.amazon.com/keyspaces/latest/devguide/what-is-keyspaces.html)
- [What is Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)
- [What is Amazon Timestream](https://docs.aws.amazon.com/timestream/latest/developerguide/what-is-timestream.html)
- [Choosing an AWS database service](https://aws.amazon.com/getting-started/decision-guides/databases-on-aws-how-to-choose)

(Check each service's page for current availability and any "closed to new customers" notices.)

---

## 🔗 Related topics

- Previous: [056 ElastiCache and MemoryDB](../056-elasticache-and-memorydb/README.md)
- Next: [058 Database Migration Service](../058-database-migration-service/README.md)
- Related: [052 Choosing a database](../052-choosing-a-database/README.md), [055 DynamoDB](../055-dynamodb/README.md), [054 Aurora](../054-aurora/README.md), [030 PrivateLink and VPC endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)
