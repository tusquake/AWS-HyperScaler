# 052. Choosing a Database

> AWS offers more than a dozen database services. This module teaches the questions to ask (data shape, access pattern, scale, consistency) so you can pick the right one instead of guessing.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** Free (the lab only reads documentation and lists engine versions)

---

## 🧠 In plain English (real-world analogy)

Think of **storage furniture**. You would not put shoes in a filing cabinet, or contracts in a shoe rack. Each piece is great at one thing:

- A **filing cabinet with labeled folders** keeps tidy, related papers (relational database).
- A **coat-check counter** hands you your coat instantly when you show your ticket number (key-value database).
- A **box of loose folders, each different** keeps flexible documents (document database).
- A **whiteboard of connected sticky notes with string** shows who knows whom (graph database).
- A **fridge** is fast to grab from but small, and things spoil (in-memory cache).
- A **warehouse with a forklift** holds huge piles to analyze all at once (data warehouse).

| Furniture | Database type | AWS service examples |
|---|---|---|
| Filing cabinet | Relational (SQL) | RDS, Aurora |
| Coat-check counter | Key-value / wide table | DynamoDB |
| Loose folders | Document | DocumentDB |
| Sticky notes and string | Graph | Neptune |
| Fridge | In-memory cache | ElastiCache, MemoryDB |
| Timeline ledger | Time series | Timestream for InfluxDB |
| Search index | Search | OpenSearch Service |
| Warehouse | Analytics | Redshift, Athena |

> 💡 **Where the analogy breaks:** furniture does not move itself. A good architecture often uses **several** databases at once ("polyglot persistence"), with each doing what it does best, and the application or a pipeline moves data between them.

---

## 🤔 Why does this exist?

AWS has many databases because **no single database is best at everything**:

- **Different data shapes.** Orders and customers fit tables. A social graph fits nodes and edges. Clickstream fits time-ordered events.
- **Different access patterns.** "Fetch one item by ID in 3 ms, 100,000 times a second" is a different problem from "scan 5 billion rows and sum them".
- **Different scale limits.** A single-writer SQL server hits a ceiling. Some NoSQL systems were built to have none.
- **Different consistency needs.** A bank ledger cannot show stale balances. A "likes" counter can be a second late.
- **Cost.** The wrong engine can cost 10 times more, or hit a wall and need a rewrite.

The AWS philosophy is "purpose-built databases": pick the right tool per job, and let AWS run it.

---

## ⚡ In one minute

- Start with **how you read and write the data**, not with the product name.
- **Need SQL, joins, transactions, known schema?** RDS or Aurora.
- **Need massive scale, single-digit-millisecond key lookups, serverless?** DynamoDB.
- **Need microseconds and temporary data?** ElastiCache (cache) or MemoryDB (durable in-memory).
- **Need relationships (who follows whom)?** Neptune. **MongoDB-compatible documents?** DocumentDB.
- **Need big analytics and reports?** Redshift or Athena over S3, not your OLTP database.
- **Need full-text search?** OpenSearch Service.
- Some older services are closed to new customers or ended (for example QLDB ended support in 2025, and Timestream for LiveAnalytics stopped accepting new customers in 2025). Always check the service page before choosing.
- When unsure, **PostgreSQL on RDS or Aurora** is a safe, flexible default, and DynamoDB is the default for simple, huge-scale key access.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Relational database** | Data in tables with rows and columns, linked by keys, queried with SQL |
| **SQL** (Structured Query Language) | The language for asking relational databases questions |
| **NoSQL** | "Not only SQL": key-value, document, graph, wide-column stores |
| **OLTP** (Online Transaction Processing) | Many small reads and writes: shop orders, logins |
| **OLAP** (Online Analytical Processing) | Few huge read queries scanning lots of data: reports |
| **ACID** | Atomic, Consistent, Isolated, Durable: the guarantees of a safe transaction |
| **BASE** | "Basically Available, Soft state, Eventually consistent": relaxed rules for scale |
| **Eventual consistency** | After a write, other readers may briefly see the old value, then all agree |
| **Strong consistency** | After a write, every read sees it immediately |
| **Schema** | The fixed structure of tables. "Schema-less" means items can differ |
| **Partition key** | The value used to spread data across many servers |
| **Vertical scaling** | Make one server bigger |
| **Horizontal scaling** | Add more servers |
| **Latency** | Time for one request to complete |
| **Throughput** | How many requests per second |
| **Polyglot persistence** | Using different database types for different parts of one system |
| **CAP theorem** | During a network split, a distributed system must choose consistency or availability |

---

## 🟢 Level 1 - Beginner: the basics

### The big idea: data shape and access pattern

Before you choose, answer these seven questions about your workload:

1. **What does the data look like?** Tables? Documents? Connections? Events over time?
2. **How do you read it?** By one key? By many filters and joins? Full scans for reports?
3. **How much data and how fast does it grow?** GBs, TBs, PBs?
4. **How many requests per second, and how spiky?**
5. **How fast must a read be?** Milliseconds? Microseconds? Minutes are OK?
6. **How correct must it be?** Strong consistency and transactions, or eventual is fine?
7. **Who runs it?** Do you want zero servers (serverless) or control over engine settings?

### The decision map

```mermaid
flowchart TD
    A["What is your data and access pattern?"] --> B{"Tables, joins,<br/>transactions, SQL?"}
    B -->|"yes"| C{"Need cloud-native scale,<br/>fast failover, many replicas?"}
    C -->|"yes"| D["Aurora"]
    C -->|"no or need Oracle/SQL Server/Db2"| E["RDS"]
    B -->|"no"| F{"Key lookups at huge scale,<br/>serverless?"}
    F -->|"yes"| G["DynamoDB"]
    F -->|"no"| H{"Special shape?"}
    H -->|"relationships"| I["Neptune"]
    H -->|"MongoDB documents"| J["DocumentDB"]
    H -->|"microsecond cache"| K["ElastiCache / MemoryDB"]
    H -->|"search"| L["OpenSearch"]
    H -->|"analytics"| M["Redshift / Athena"]
```

### Meet the families

| Family | AWS service | One-line summary | Topic |
|---|---|---|---|
| Relational | **RDS** | Managed MySQL, MariaDB, PostgreSQL, SQL Server, Oracle, Db2 | [053](../053-rds/README.md) |
| Relational (cloud-native) | **Aurora** | MySQL and PostgreSQL compatible, shared distributed storage, fast failover | [054](../054-aurora/README.md) |
| Key-value / document | **DynamoDB** | Serverless, single-digit millisecond at any scale | [055](../055-dynamodb/README.md) |
| In-memory | **ElastiCache** (Valkey, Redis OSS, Memcached), **MemoryDB** | Microsecond reads, caching or durable in-memory primary | [056](../056-elasticache-and-memorydb/README.md) |
| Document (MongoDB-compatible) | **DocumentDB** | JSON documents, MongoDB API compatible | [057](../057-specialty-databases/README.md) |
| Graph | **Neptune** | Billions of relationships, queries in Gremlin, openCypher, SPARQL | 057 |
| Wide-column | **Keyspaces** | Managed Apache Cassandra compatible | 057 |
| Time series | **Timestream for InfluxDB** | Metrics and events over time | 057 |
| Global SQL | **Aurora DSQL** | Distributed, serverless, Postgres-compatible SQL (newer service) | 054 and 057 |
| Search | **OpenSearch Service** | Full-text search and log analytics | 057 |
| Analytics | **Redshift**, **Athena** | Data warehouse and SQL on S3 | other sections |

### SQL vs NoSQL in plain words

| | SQL (relational) | NoSQL (like DynamoDB) |
|---|---|---|
| Structure | Fixed tables | Flexible items |
| Questions | Any question later, with joins | Design for known questions up front |
| Scale | Bigger machine, plus read replicas | Spread across many machines |
| Transactions | Rich, built in | Supported, with limits |
| Learning curve | Familiar to many | New way of modeling |
| Typical limit | One writer node | Query flexibility |

A very common mistake is choosing NoSQL "because it scales" when the app needs joins and ad hoc queries. The opposite mistake is putting 1 million writes per second on a single SQL primary.

### Under the hood: why these differences exist

- **Relational engines** store rows in pages on one disk (or shared storage). The **query planner** can join any tables because all data is reachable by one engine. One node must coordinate every write to guarantee ACID, so writes scale vertically.
- **DynamoDB** splits a table into **partitions** by hashing the partition key. A request goes straight to the right partition. No joins means no cross-partition coordination, so it scales horizontally with steady latency.
- **In-memory stores** keep data in RAM, so there is no disk wait. But RAM is expensive and limited, so you keep a hot subset.
- **Column stores** (Redshift) keep each column together on disk. Summing one column over a billion rows reads only that column. Great for OLAP, terrible for single-row updates.
- **Graph stores** keep adjacency (links) next to each node, so "friends of friends of friends" follows pointers instead of doing deep self-joins.

### First hands-on: explore, no cost

This lab teaches you to see what is available, with no resources created. Default Region: **us-east-1**.

**Step 1: see which database engines RDS supports right now**

```bash
aws rds describe-db-engine-versions \
    --query "DBEngineVersions[].Engine" --output text \
    --region us-east-1 | tr '\t' '\n' | sort -u
```

✅ You should see a list such as `aurora-mysql`, `aurora-postgresql`, `mariadb`, `mysql`, `oracle-ee`, `postgres`, `sqlserver-ex` and others.

**Step 2: list PostgreSQL versions you can pick**

```bash
aws rds describe-db-engine-versions --engine postgres \
    --query "DBEngineVersions[].EngineVersion" --output text --region us-east-1
```

**Step 3: check DynamoDB is empty in your account**

```bash
aws dynamodb list-tables --region us-east-1
```

**Step 4 (paper exercise, 10 minutes):** classify each workload below using the seven questions.

| Workload | Your pick | Why |
|---|---|---|
| Online shop: customers, orders, products, reports by month | | |
| Shopping cart for 50M users, only fetched by user ID | | |
| Social "who follows whom" and recommendations | | |
| Leaderboard that updates 100k times a second | | |
| 5 years of sales data for BI dashboards | | |

<details><summary>Suggested answers</summary>

- Shop: Aurora or RDS PostgreSQL (joins, transactions, reports on a replica).
- Cart: DynamoDB (key lookup by user ID, huge scale, spiky).
- Social graph: Neptune (relationship traversal).
- Leaderboard: ElastiCache or MemoryDB with sorted sets.
- Sales history for BI: Redshift or Athena on S3 data lake, fed from the OLTP database.
</details>

**What just happened?**

1. You learned that the engine list is **data you can query**, not something to memorize.
2. You practised the habit: describe the workload first, then match a service.

> 🔎 **Common first errors**
> - `Unable to locate credentials`: configure the CLI first, see [006 Console, CLI and CloudShell](../../01-aws-fundamentals/006-console-cli-and-cloudshell/README.md).
> - `AccessDenied` on `rds:DescribeDBEngineVersions`: your IAM user lacks read permission. Use an administrator sandbox or attach a read-only policy.

---

## 🟡 Level 2 - Practitioner: using it for real

### The comparison cheat sheet

| Service | Model | Scales | Consistency | Typical latency | You manage |
|---|---|---|---|---|---|
| **RDS** | Relational | Up (bigger instance), reads out (replicas) | Strong on primary | Low ms | Instance size, parameters, schema |
| **Aurora** | Relational | Up, reads out (up to 15 replicas), serverless option | Strong on writer | Low ms | Cluster, capacity range |
| **DynamoDB** | Key-value, document | Out, automatically | Eventual by default, strong optional | Single-digit ms | Key design, capacity mode |
| **ElastiCache** | In-memory | Out via shards, up via node size | Eventual (replication) | Microseconds to sub-ms | Nodes or serverless limits |
| **MemoryDB** | In-memory, durable | Out | Strong on primary, durable log | Microsecond reads, single-digit ms writes | Nodes |
| **DocumentDB** | Document (Mongo API) | Reads out, storage auto | Strong on primary | Low ms | Instances |
| **Neptune** | Graph | Reads out | Strong on primary | Low ms on traversals | Instances or serverless |
| **Keyspaces** | Wide-column | Out | Tunable | Single-digit ms | Mostly nothing (serverless) |
| **Redshift** | Columnar warehouse | Out, serverless option | Strong | Seconds | Workgroups or clusters |
| **OpenSearch** | Search index | Out | Eventual | ms to 100s of ms | Domains or serverless |

(Latency figures are typical, not guarantees.)

### Scenario 1: a typical web app

A small startup builds an e-commerce site.

- **Orders, customers, inventory:** Aurora PostgreSQL (joins, transactions).
- **Session data and product page cache:** ElastiCache for Valkey in front of the database.
- **Search box:** OpenSearch fed from the database.
- **Reports:** nightly export to S3, queried by Athena.

Result: four services, each simple, instead of one overloaded database. The cost is more moving parts and a pipeline to keep search and reports fresh. Start with just Aurora, and add the others when a real bottleneck appears.

### Scenario 2: IoT telemetry

10,000 sensors send a reading every second.

- Ingest: Kinesis or IoT Core.
- Recent window (last 24 h) for dashboards: Timestream for InfluxDB, or DynamoDB with a time-based sort key and TTL.
- Long-term: write to S3 in Parquet, query with Athena.

Note: **Timestream for LiveAnalytics** is closed to new customers as of 2025 per AWS notices, so new designs use **Timestream for InfluxDB** or DynamoDB plus S3. Check the current status in the docs.

### Scenario 3: game leaderboard and player profile

- **Player profile and inventory:** DynamoDB (key by player ID, spiky, global tables for multi-Region).
- **Live leaderboard:** ElastiCache Valkey sorted sets (ZADD, ZREVRANGE).
- **Match history analytics:** S3 and Athena or Redshift.

### Questions that separate good choices from bad

| Question | If the answer is... | Lean toward |
|---|---|---|
| Do you need ad hoc queries nobody has thought of yet? | Yes | Relational |
| Is every read "by key"? | Yes | DynamoDB |
| Multi-item transactions across tables? | Yes, many | Relational (DynamoDB has transactions but with limits) |
| Traffic from 0 to 100k rps in minutes? | Yes | DynamoDB on-demand |
| Must keep an existing Oracle or SQL Server app unchanged? | Yes | RDS (or RDS Custom) for that engine |
| Is the data temporary or rebuildable? | Yes | Cache (ElastiCache) |
| Need to survive a Region loss with writes in both Regions? | Yes | DynamoDB global tables, Aurora DSQL, or careful design |
| Mostly reading billions of rows to aggregate? | Yes | Warehouse, not OLTP |

### The migration angle

If you are moving an existing database to AWS, the engine often stays the same at first (lift and shift to RDS), then you modernize parts. See [058 Database Migration Service](../058-database-migration-service/README.md). Heterogeneous migrations (Oracle to PostgreSQL) use the Schema Conversion tool plus DMS.

### Pricing models side by side

| Service | You pay for |
|---|---|
| RDS | Instance hours (by class), storage GB-month, IOPS (some types), backup storage above free amount, data transfer |
| Aurora | Instance hours or ACU hours (serverless), storage and I/O (Standard) or no I/O charge (I/O-Optimized) |
| DynamoDB | On-demand: per read and write request. Provisioned: per capacity unit hour. Plus storage, and add-ons |
| ElastiCache | Node hours, or serverless: data stored (GB-hours) and compute units (ECPUs) |
| MemoryDB | Node hours, data written |
| DocumentDB, Neptune | Instance hours, storage, I/O |
| Redshift | Provisioned node hours, or serverless RPU-hours |

Always check pricing pages: they differ by Region. New accounts can use the current Free Tier credits for experiments. Some always-free items exist (for example DynamoDB has an always-free allowance, see [055](../055-dynamodb/README.md)).

### Monitoring and troubleshooting: signs you chose wrong

| Symptom | Likely mismatch |
|---|---|
| Writer CPU at 100%, reads fine | Write-heavy load on a single-writer SQL database. Scale up, shard, or reconsider |
| `ProvisionedThroughputExceededException` all day | Bad DynamoDB partition key (hot key) or wrong capacity mode |
| Cache hit rate under 50% | You are caching the wrong things, or the working set is bigger than memory |
| Reports slowing down orders | Analytics running on the OLTP primary. Move to a read replica or warehouse |
| Table scans in DynamoDB cost a fortune | You used DynamoDB like SQL. Redesign keys and indexes |
| Constant schema migrations and joins in a document database | Data is actually relational |

---

## 🔴 Level 3 - Architect: designing with it

### A repeatable selection method

1. **Write the access patterns.** List every query: "get order by ID", "list orders for customer in date range", "sum revenue by day". Include frequency and latency target.
2. **Quantify.** Data size now and in 3 years. Peak and average requests per second. Read/write ratio. Item size.
3. **State non-functional needs.** Consistency, RPO/RTO, compliance (encryption, residency), multi-Region.
4. **Shortlist two options.** Reject any that cannot meet a hard requirement.
5. **Prototype with realistic data.** Load test the top access patterns.
6. **Estimate cost** at 1x and 10x scale.
7. **Record the decision** (an ADR) and the conditions that would make you revisit it.

### Trade-off table: the main OLTP choices

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **RDS (Postgres/MySQL)** | Familiar, rich SQL, simple, many engines incl. commercial | Single writer, scale up limits, failover in about a minute or two | Typical business apps, lift and shift |
| **Aurora** | Fast failover, up to 15 read replicas, shared storage up to 128 TiB, serverless v2, global database | Higher cost than plain RDS in steady low load, AWS lock-in features | Production relational at scale, need HA and read scale |
| **Aurora DSQL** | Multi-Region active-active SQL, serverless | Newer, feature subset of PostgreSQL, check limits and compatibility | Global SQL with high availability, if features fit |
| **DynamoDB** | Virtually unlimited scale, serverless, global tables, 99.999% with global tables | Must design for access patterns, no joins, query flexibility low | Known patterns, huge or spiky scale |
| **DocumentDB** | MongoDB-API compatibility | Not real MongoDB (feature gaps), instance-based | Migrating MongoDB apps with compatible features |
| **Self-managed on EC2** | Full control, any version or engine | You own backups, HA, patching | Rare: unsupported engines or extreme tuning |

### Consistency, availability and the CAP trade-off

- A single-primary SQL database gives **strong consistency** but a **single write point**: if the primary fails, writes pause until failover.
- **DynamoDB** reads are **eventually consistent by default** (half the cost) and **strongly consistent** on request within a Region. **Global tables** are multi-active and replicate asynchronously, so cross-Region reads may be stale and concurrent writes to the same item in two Regions use last-writer-wins by default (check docs for newer multi-Region strong consistency options).
- For money movement, prefer a single authoritative store with transactions, and use events for downstream copies.

### HA, DR and SLA across services

| Service | In-Region HA | Cross-Region DR options |
|---|---|---|
| RDS | Multi-AZ instance or Multi-AZ cluster | Cross-Region read replica, snapshot copy, AWS Backup |
| Aurora | Storage replicated 6 ways across 3 AZs, replicas for failover | Global database (low RPO, fast promote) |
| DynamoDB | Replicated across 3 AZs | Global tables, PITR, backups |
| ElastiCache | Multi-AZ with replicas | Global Datastore (Valkey/Redis) |
| MemoryDB | Multi-AZ transaction log | Multi-Region option, check availability |

Each service has its own SLA published on its SLA page. Do not memorize percentages; read the current page and note the conditions (such as needing Multi-AZ).

### Security and IAM

- **Never open a database to the internet.** Put databases in private subnets, and allow access only from the app's security group. See [023 Security groups and NACLs](../../03-networking-vpc/023-security-groups-and-nacls/README.md).
- **Authentication:** relational engines support IAM database authentication (short-lived tokens) and Secrets Manager rotation. DynamoDB uses IAM only (no passwords).
- **Encryption:** at rest with KMS, in transit with TLS. Choose customer managed keys when you need control and audit.
- **Least privilege:** per-service roles, use [014 Roles and STS](../../02-iam-and-identity/014-roles-and-sts/README.md) and resource policies.
- **Audit:** CloudTrail for control plane, database engine logs and activity streams for data access where available.

### Networking

- Relational engines live inside your VPC subnets (subnet groups). DynamoDB and S3 are regional services accessed through public endpoints or **gateway VPC endpoints** (free) to keep traffic off the internet. See [030 PrivateLink and VPC endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md).
- Keep app and database in the same AZ where possible to cut cross-AZ latency and transfer cost, but spread replicas across AZs for HA.
- For hybrid, connect via VPN or Direct Connect.

### Cost levers

| Lever | Applies to |
|---|---|
| Reserved Instances / Savings Plans (database) | RDS, Aurora, ElastiCache, MemoryDB, Redshift (check eligibility) |
| Graviton instances (db.r7g, db.m7g and newer) | Often better price-performance |
| Serverless for variable load | Aurora Serverless v2, DynamoDB on-demand, ElastiCache Serverless |
| Right-size from metrics | All instance-based |
| Caching in front of the database | Cuts expensive read capacity |
| Storage tuning (gp3 over io1 where fits) | RDS |
| TTL and archiving old rows to S3 | DynamoDB, RDS |
| Move reports off OLTP | Avoid overprovisioning the primary |

### Quotas and limits (examples, verify before designing)

- DynamoDB item size limit is 400 KB.
- RDS has per-engine max storage (tens of TiB depending on engine) and per-Region instance count limits.
- Aurora storage grows automatically to 128 TiB.
- Many limits can be raised via **Service Quotas**. See [010 Service quotas and limits](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md).

### When NOT to use a given type

- Do not use DynamoDB when you cannot enumerate your queries or need many ad hoc joins.
- Do not use relational as a cache, queue or giant blob store (use ElastiCache, SQS, S3).
- Do not run analytics on your OLTP primary.
- Do not use a cache as the only copy of important data (except MemoryDB, which is durable).
- Do not adopt a graph or document database just for novelty. Use one when the shape truly matches.
- Do not choose a service that is closed to new customers.

### Alternatives and other clouds

| Need | AWS | Google Cloud | Azure |
|---|---|---|---|
| Managed relational | RDS | Cloud SQL | Azure SQL Database, Azure Database for PostgreSQL/MySQL |
| Cloud-native relational | Aurora | AlloyDB | Azure SQL Hyperscale |
| Global relational | Aurora DSQL, Aurora global database | Spanner | Cosmos DB for PostgreSQL / Azure SQL |
| Key-value / document | DynamoDB | Firestore, Bigtable | Cosmos DB |
| Cache | ElastiCache, MemoryDB | Memorystore | Azure Cache for Redis |
| Warehouse | Redshift | BigQuery | Synapse / Fabric |
| Graph | Neptune | (partner or self-managed) | Cosmos DB Gremlin API |

For the GCP view see the sibling repo's Cloud SQL module (`GCP-HyperScaler`).

### Anti-patterns

- **The default hammer:** using one database for everything.
- **Resume-driven design:** picking a trendy database without a requirement.
- **Premature polyglot:** adding five databases before you have 1,000 users.
- **Hot partition:** a DynamoDB key such as `date` or `status` that sends all traffic to one partition.
- **One giant table for OLTP and reports** on the same instance.
- **Ignoring data gravity:** putting the database in a Region far from the app.
- **No exit plan:** relying on proprietary features without understanding the migration cost.

---

## 🌍 Real-world example

**A ride-sharing startup** has 2 million users, 300k rides per day, peak 1,500 ride requests per minute.

| Need | Chosen service | Reason |
|---|---|---|
| Users, payments, drivers (transactions, joins) | Aurora PostgreSQL, 1 writer + 2 readers | Strong consistency, financial correctness, read scale |
| Live driver locations, updated every 3 seconds | ElastiCache for Valkey with geospatial commands | Microsecond lookups, temporary data |
| Ride history lookups by ride ID | DynamoDB on-demand | Key access, spikes on Friday night, no capacity planning |
| Driver-rider fraud rings | Neptune (later, phase 2) | Graph traversal |
| Business dashboards | S3 data lake plus Athena, nightly from Aurora | Keeps OLTP clean |

```mermaid
flowchart LR
    APP["Ride app"] --> A["Aurora PostgreSQL<br/>users, payments"]
    APP --> V["ElastiCache Valkey<br/>live locations"]
    APP --> D["DynamoDB<br/>ride history"]
    A -->|"nightly export"| S["S3 data lake"] --> AT["Athena dashboards"]
```

**Numbers:** 300k rides/day is about 3.5 rides per second on average, trivial for Aurora. Location updates are 50k drivers x 1 update per 3 s, about 17k writes/s, impossible to justify on the SQL primary but easy for in-memory. Ride history lookups at peak are about 300 per second, and the DynamoDB bill is small because on-demand charges per request.

**Reasoning:** each store handles the pattern it is best at. They started with Aurora only for 18 months, and added the others only when metrics justified them.

---

## 🧹 Clean up

The lab created nothing. If you tried the optional exercises from other modules, remove those resources there. To be safe, confirm nothing is left:

```bash
aws rds describe-db-instances --query "DBInstances[].DBInstanceIdentifier" --region us-east-1
aws dynamodb list-tables --region us-east-1
```

Both should return empty lists in a fresh sandbox.

---

## ⚠️ Common mistakes

1. **Choosing by popularity** instead of access patterns.
2. **Picking NoSQL to "scale"** before you have a scaling problem.
3. **Picking relational for a 500k writes/s key-value workload.**
4. **Using the database as a queue.** Use SQS or Kinesis.
5. **Running reports on the production primary.**
6. **Ignoring that a service may be closed to new customers** or renamed. Check the docs.
7. **Starting with five databases** when one would do for now.
8. **Skipping a load test** of the top three queries.
9. **Not recording why** you chose it, so the team cannot revisit.

---

## ✅ Check yourself

**Beginner**

1. Name one workload that fits DynamoDB and one that fits a relational database.
2. What does ACID guarantee?
3. Why is a cache not a database of record?

<details><summary>Answers</summary>

1. DynamoDB: shopping cart by user ID at huge scale. Relational: orders with joins and reports.
2. Atomic (all or nothing), Consistent (valid state), Isolated (concurrent transactions do not interfere), Durable (committed data survives crashes).
3. Memory can be lost or evicted, so data must exist somewhere durable (except MemoryDB, which has a durable log).
</details>

**Architect**

4. A team wants DynamoDB for a reporting product with 40 different filter combinations. What do you say?
5. Design the data layer for a global app needing low-latency writes in two Regions.

<details><summary>Answers</summary>

4. DynamoDB needs access patterns designed in advance; 40 flexible filters push toward SQL or OpenSearch, or a warehouse. If keeping DynamoDB for the operational side, export to S3 or use zero-ETL to a warehouse for reporting.
5. Options: DynamoDB global tables (multi-active, accept last-writer-wins), or Aurora DSQL (multi-Region active-active SQL, check feature fit), or Aurora global database with a single write Region and read locality. Choose by conflict tolerance, SQL needs and RPO/RTO.
</details>

---

## 🎤 Interview questions

1. **How do you choose between RDS and DynamoDB?**
<details><summary>Answer</summary>By access patterns. Ad hoc queries, joins and complex transactions favor RDS. Known key-based access, huge or spiky scale and serverless operation favor DynamoDB.</details>

2. **What is polyglot persistence and its downside?**
<details><summary>Answer</summary>Using several databases, each best at its job. The downside is more operational surface, data synchronization and skill requirements.</details>

3. **When does Aurora beat plain RDS?**
<details><summary>Answer</summary>When you need faster failover, more read replicas, auto-growing shared storage, serverless capacity or global replication, and the cost is justified.</details>

4. **How do you handle reporting without hurting production?**
<details><summary>Answer</summary>Use a read replica for light reports, or export or zero-ETL to S3 or Redshift, and query with Athena or Redshift.</details>

5. **What is a hot partition and how do you avoid it?**
<details><summary>Answer</summary>One partition key receiving most traffic. Use high-cardinality keys, add a random or calculated suffix for very hot keys, and spread writes.</details>

---

## 📚 Official docs

- [Choosing an AWS database service (decision guide)](https://aws.amazon.com/getting-started/decision-guides/databases-on-aws-how-to-choose)
- [What is Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
- [What is Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [What is Amazon ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html)
- [Using Aurora Serverless](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html)

---

## 🔗 Related topics

- Previous: [051 AWS Backup](../051-aws-backup/README.md)
- Next: [053 RDS](../053-rds/README.md)
- Related: [054 Aurora](../054-aurora/README.md), [055 DynamoDB](../055-dynamodb/README.md), [056 ElastiCache and MemoryDB](../056-elasticache-and-memorydb/README.md), [057 Specialty databases](../057-specialty-databases/README.md), [058 Database Migration Service](../058-database-migration-service/README.md)
