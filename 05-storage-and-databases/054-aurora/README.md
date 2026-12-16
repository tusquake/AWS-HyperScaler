# 054. Aurora

> Amazon Aurora is AWS's cloud-built relational database, compatible with MySQL and PostgreSQL. It keeps data in a shared, self-healing storage layer and adds fast failover, many readers and a serverless option.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~75 min | **Cost to practice:** Cents to a couple of dollars. Aurora Serverless v2 with a low or zero minimum capacity keeps lab cost small. Delete the cluster at the end (check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Normal databases (including RDS) are like a **bookshop where each shop owns its own warehouse**. If the shop fails, the warehouse has to be copied or reattached before a new shop can open.

Aurora is like **a chain of shops that all share one huge, automatically duplicated central warehouse**:

- The warehouse keeps **six copies** of every book, in three buildings (AZs). It repairs itself when a shelf collapses.
- One **main shop** (writer) takes new books in. Up to **fifteen branch shops** (readers) lend books out, all reading from the same warehouse.
- If the main shop burns down, a branch shop becomes the main shop in seconds, because it already sees the same warehouse. No copying.

| Analogy | Aurora term |
|---|---|
| Shared central warehouse | **Cluster volume** (shared storage) |
| Main shop | **Writer instance** |
| Branch shops | **Reader instances (Aurora Replicas)** |
| Shop that grows and shrinks its staff by customer count | **Aurora Serverless v2** (ACUs) |
| Warehouse in a second country | **Aurora Global Database** |
| Instant duplicate of the whole warehouse for testing | **Fast clone** |
| Phone number that always rings the main shop | **Cluster (writer) endpoint** |

> 💡 **Where the analogy breaks:** in real life branch shops are not synchronized with each other, but Aurora readers share storage, so they usually lag the writer by only milliseconds (tens of milliseconds typically).

---

## 🤔 Why does this exist?

- **Classic databases tie compute and storage together.** To add a replica you copy all data, which takes hours for big databases.
- **Failover on classic setups is slow** because the standby must catch up and DNS must flip.
- **Storage limits and manual disk growth** cause outages.
- **Commercial databases are expensive.** Aurora aims for commercial-grade availability at open-source prices.
- **Unpredictable workloads** are expensive on fixed-size servers. Serverless v2 scales in fractions of a second.

---

## ⚡ In one minute

- **Aurora = MySQL- and PostgreSQL-compatible database with a distributed storage layer.**
- Data is stored **six ways across three AZs** in one **cluster volume** that grows automatically up to 128 TiB.
- A **cluster** has one **writer** and up to **15 readers**, all on the same storage.
- **Failover** is typically around 30 seconds or less (and can be faster with RDS Proxy or the AWS JDBC wrapper drivers).
- **Aurora Serverless v2** scales compute in small steps (**ACUs**) and can scale to **zero** (auto-pause) on newer engine versions.
- **Global Database** replicates to other Regions with typically under one second of lag.
- Two pricing modes: **Standard** (pay per I/O) and **I/O-Optimized** (no I/O charges, higher instance and storage prices).
- Extras: fast cloning, backtrack (MySQL), Data API, zero-ETL to Redshift, blue/green deployments, Aurora Limitless and Aurora DSQL for extreme scale.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Cluster** | The whole Aurora database: shared storage plus one or more instances |
| **Cluster volume** | The shared, replicated, auto-growing storage |
| **Writer instance** | The one instance that accepts writes (it can also read) |
| **Aurora Replica / reader instance** | Read-only instance attached to the same storage |
| **Cluster endpoint** | DNS name that always points to the current writer |
| **Reader endpoint** | DNS name that load-balances across readers (connection-level) |
| **Custom endpoint** | A group of instances you pick, for example "big reporting readers" |
| **Instance endpoint** | A specific instance (use rarely) |
| **ACU** (Aurora Capacity Unit) | A unit of serverless capacity, roughly 2 GiB memory plus matching CPU and network |
| **Promotion tier** | Priority (0-15) deciding which reader becomes the writer on failover |
| **Quorum** | Majority needed to accept a write: 4 of 6 copies for writes, 3 of 6 for reads |
| **Protection group** | A 10 GiB chunk of the volume replicated six ways |
| **Redo log** | The log of changes. Aurora ships logs to storage, not whole pages |
| **Fast clone** | Copy-on-write copy of a cluster in minutes, costing only changed data |
| **Backtrack** | Rewind a cluster to a point in time without restoring (Aurora MySQL) |
| **Global Database** | One primary Region plus up to five read-only secondary Regions |
| **I/O-Optimized** | Pricing mode with no per-request I/O charge |
| **Data API** | HTTPS endpoint to run SQL without a persistent connection |
| **Auto-pause** | Serverless v2 pausing compute after inactivity when minimum capacity is 0 ACUs |

---

## 🟢 Level 1 - Beginner: the basics

### How Aurora works under the hood

This is the key idea of Aurora, so read it slowly.

**In a normal database (like RDS)**, the engine writes data pages to disk, and a separate log. For high availability, a copy of all this is shipped to another server's disk. That is a lot of network traffic, and the standby holds its own full copy.

**In Aurora**, the database engine (compute) is **separate from storage**. The compute node does not write pages. It only sends the **redo log** (small records of "what changed") to the storage layer. The storage layer, spread across hundreds of storage nodes, does the heavy work:

1. The volume is cut into **10 GiB protection groups**. Each is stored as **six copies** on storage nodes in **three AZs** (two per AZ).
2. A write is **acknowledged when 4 of the 6 copies** confirm it (write quorum). A read needs 3 of 6 (read quorum). So you can lose a whole AZ (two copies) and still read **and** write, or an AZ plus one more node and still read.
3. Storage nodes **rebuild pages from the log on demand** and **repair** damaged copies from healthy ones in the background (self-healing). Small 10 GiB pieces repair in seconds.
4. **Readers attach to the same volume.** They do not need their own copy of the data. They only keep a buffer cache and get updates about changed pages from the writer. That is why adding a replica takes minutes, not hours, and why lag is tiny.
5. **Failover** means promoting a reader to writer. Nothing needs copying. It only needs to recover state and flip the endpoint, hence tens of seconds.

```mermaid
flowchart TB
    subgraph COMPUTE["Compute (instances)"]
        W["Writer"]
        R1["Reader 1"]
        R2["Reader 2"]
    end
    W -->|"redo log only"| ST
    R1 -->|"reads pages"| ST
    R2 -->|"reads pages"| ST
    subgraph ST["Cluster volume: 6 copies across 3 AZs"]
        A["AZ a<br/>2 copies"]
        B["AZ b<br/>2 copies"]
        C["AZ c<br/>2 copies"]
    end
```

**Why this design?** The network is the bottleneck in cloud databases. Sending only the log, instead of pages, cuts I/O a lot. Pushing storage work to a distributed storage fleet makes durability and recovery independent of any one compute server. The trade-off is that Aurora is proprietary: you cannot run it yourself, and some engine internals differ from community MySQL and PostgreSQL.

### Aurora vs RDS in one table

| | RDS (Multi-AZ instance) | Aurora |
|---|---|---|
| Storage | EBS per instance, you pick size or autoscale | Shared cluster volume, grows automatically to 128 TiB |
| Copies of data | 2 (primary + standby) | 6 (across 3 AZs) |
| Max readers | Up to 15 replicas (MySQL/PostgreSQL), own copies | Up to 15, shared storage |
| Failover | About 1-2 minutes | Typically around 30 seconds or less |
| Replica lag | Seconds, can grow | Usually milliseconds |
| Serverless | No (instance classes only) | Serverless v2 |
| Engines | Many | MySQL- and PostgreSQL-compatible only |
| Cost | Lower at small, steady load | Often higher base, better at scale |

### Endpoints, simply

```mermaid
flowchart LR
    APP["App"] -->|"writes: cluster endpoint"| W["Writer"]
    APP -->|"reads: reader endpoint"| RR{"Reader endpoint"}
    RR --> R1["Reader 1"]
    RR --> R2["Reader 2"]
```

- **Cluster endpoint**: `mycluster.cluster-abc123.us-east-1.rds.amazonaws.com`
- **Reader endpoint**: `mycluster.cluster-ro-abc123.us-east-1.rds.amazonaws.com`

The reader endpoint balances **connections**, not queries, so long-lived pools may spread unevenly. Use DNS refresh or a driver that handles it.

### Serverless v2 in plain words

Instead of choosing `db.r7g.large`, you choose a **range of ACUs**, for example **minimum 0.5 and maximum 8**. Aurora scales compute up and down continuously within that range, in steps as small as 0.5 ACU, while queries run. 1 ACU is about 2 GiB of memory. You pay per ACU-second used. With **minimum 0 ACU** (supported on newer engine versions), the database **pauses** after a period of inactivity and costs only storage, then **resumes** on the next connection (resume takes a few seconds, so the first request is slower). Check the docs for the supported versions and pause timing.

### First hands-on: create a small Aurora Serverless v2 PostgreSQL cluster

**Cost:** Serverless v2 bills per ACU-second plus storage. At a low minimum, a few hours cost cents to a dollar or so. Delete when done. Region: **us-east-1**.

**Console steps**

1. Open **Console, RDS, Create database**, **Standard create**, engine **Aurora (PostgreSQL Compatible)**.
2. Templates: **Dev/Test**. Cluster identifier `demo-aurora`.
3. Credentials: master user `postgres`, **Managed in AWS Secrets Manager**.
4. Instance configuration: **Serverless v2**. Capacity range: minimum **0** (or 0.5 if you prefer no pause), maximum **2** ACU.
5. Availability: **Don't create an Aurora Replica** (dev only).
6. Connectivity: default VPC, **Public access: No**, new security group.
7. Create database.

(Newer consoles also offer a quick "Express" style create. Use Standard create so you see every setting.)

✅ You should see a cluster with one **Writer** instance with class **Serverless**, status **Available**, after about 5-10 minutes.

**Same with the CLI**

```bash
aws rds create-db-cluster \
    --db-cluster-identifier demo-aurora \
    --engine aurora-postgresql \
    --master-username postgres \
    --manage-master-user-password \
    --serverless-v2-scaling-configuration MinCapacity=0.5,MaxCapacity=2 \
    --storage-encrypted \
    --region us-east-1

aws rds create-db-instance \
    --db-instance-identifier demo-aurora-writer \
    --db-cluster-identifier demo-aurora \
    --engine aurora-postgresql \
    --db-instance-class db.serverless
```

For auto-pause use `MinCapacity=0` plus a `SecondsUntilAutoPause` value (see `aws rds create-db-cluster help`; this needs a supported engine version). A cluster is **empty** until you add an instance, which is why there are two commands.

**Connect** from an EC2 instance in the same VPC after allowing port 5432 from its security group (same pattern as [053 RDS](../053-rds/README.md)):

```bash
psql "host=demo-aurora.cluster-abc123.us-east-1.rds.amazonaws.com dbname=postgres user=postgres sslmode=require"
```

```sql
SELECT version();
CREATE TABLE ping (id serial PRIMARY KEY, at timestamptz DEFAULT now());
INSERT INTO ping DEFAULT VALUES;
SELECT * FROM ping;
```

✅ You should see a PostgreSQL version string and one row.

**What just happened?**

1. AWS created the shared cluster volume (replicated six ways) and a serverless writer attached to it.
2. The cluster endpoint pointed you to the writer.
3. As your query ran, the writer scaled between 0.5 and 2 ACU as needed, and you will be billed per ACU-second.

> 🔎 **Common first errors**
> - Cluster exists but no endpoint to connect: you did not create an instance in the cluster.
> - `connection refused` or timeout: security group, or paused cluster waking up (retry in a few seconds).
> - Min capacity 0 rejected: your engine version does not support auto-pause. Use 0.5 or choose a newer version.

---

## 🟡 Level 2 - Practitioner: using it for real

### Configuration you will meet

| Setting | Options | Guidance |
|---|---|---|
| **Engine** | Aurora MySQL or Aurora PostgreSQL | Pick by your app. Versions track community releases with a delay |
| **Instance type** | Provisioned (db.r7g, db.r8g and newer, db.t4g for dev) or Serverless v2 | Provisioned for steady load, serverless for variable |
| **Readers** | 0 to 15 | At least one in another AZ for production HA |
| **Promotion tier** | 0-15 per instance | Give tier 0 to the reader you want promoted |
| **Storage config** | Aurora Standard or I/O-Optimized | Choose by I/O spend (see below) |
| **Backup retention** | 1-35 days | Continuous, PITR on by default |
| **Encryption** | KMS, at creation | Always on |
| **Backtrack (MySQL)** | Rewind window up to 72 hours | Great for "oops" fixes in dev and prod, billed for change records |
| **Parameter groups** | Cluster-level and instance-level | Cluster parameters apply to all instances |
| **Deletion protection** | On/off | On in production |
| **Database Insights / Performance Insights** | Query load analysis | On |
| **RDS Data API** | HTTPS SQL access | For Lambda without VPC connections (check engine and version support) |

### Standard vs I/O-Optimized

| | Aurora Standard | Aurora I/O-Optimized |
|---|---|---|
| Instance price | Lower | Higher (a premium on instance cost) |
| Storage price | Lower | Higher |
| Read/write I/O | Billed per million requests | **No I/O charge** |
| Best when | I/O under roughly a quarter of your Aurora bill | I/O at or above roughly 25% of the bill, or you need predictable cost |

You can switch between them, with limits on how often (check docs). Look at the CloudWatch `VolumeReadIOPs` and `VolumeWriteIOPs` and your bill's I/O share to decide.

### Scenario 1: production cluster with two readers across AZs

```bash
aws rds create-db-cluster \
    --db-cluster-identifier prod-shop \
    --engine aurora-postgresql \
    --master-username dbadmin --manage-master-user-password \
    --db-subnet-group-name prod-db-subnets \
    --vpc-security-group-ids sg-0dbdbdbdbdbdbdbdb \
    --backup-retention-period 14 \
    --storage-encrypted \
    --deletion-protection

aws rds create-db-instance --db-instance-identifier prod-shop-1 \
    --db-cluster-identifier prod-shop --engine aurora-postgresql \
    --db-instance-class db.r7g.large --availability-zone us-east-1a --promotion-tier 0

aws rds create-db-instance --db-instance-identifier prod-shop-2 \
    --db-cluster-identifier prod-shop --engine aurora-postgresql \
    --db-instance-class db.r7g.large --availability-zone us-east-1b --promotion-tier 1
```

The first instance created becomes the writer; later ones are readers. Test failover:

```bash
aws rds failover-db-cluster --db-cluster-identifier prod-shop
```

✅ You should see the writer role move to another instance within about half a minute. Your app should reconnect through the cluster endpoint.

### Scenario 2: mixed fleet, provisioned writer, serverless readers

A shop has a steady write load but spiky reporting. Keep a **provisioned** writer (predictable), and add **Serverless v2 readers** with a wide ACU range that scale with report load and shrink after. Serverless v2 and provisioned instances can live in one cluster. Set promotion tiers so a serverless reader can take over if needed (a high max ACU keeps it capable).

### Scenario 3: fast clones for testing

```bash
aws rds restore-db-cluster-to-point-in-time \
    --source-db-cluster-identifier prod-shop \
    --db-cluster-identifier prod-shop-test-clone \
    --restore-type copy-on-write \
    --use-latest-restorable-time
```

A clone appears in minutes regardless of size, sharing storage pages until either side changes them (copy-on-write), so it costs only the changed data plus new instances. Use it for schema-migration rehearsals and load tests. Remember to add an instance to the clone and delete it afterwards.

### Scenario 4: Aurora Global Database for DR

You add a secondary cluster in another Region. Storage-level replication ships log records with typical lag under a second. If the primary Region fails, you **promote** a secondary (managed failover, with a "switchover" option for planned moves and "failover" for outages). Secondary clusters are read-only and can serve local reads at low latency. Up to five secondary Regions. Plan the application layer too: DNS, caches, and any non-database state.

### Scenario 5: Data API and Lambda

Lambda functions that open and close connections suffer. With the **RDS Data API**, a function calls an HTTPS endpoint (`aws rds-data execute-statement`) and Aurora handles connections. It adds some latency and per-request cost, but removes VPC plumbing and connection storms. For high throughput, RDS Proxy is usually better.

### Integrations

| With | What for |
|---|---|
| **RDS Proxy** | Pooling and faster, smoother failover |
| **Secrets Manager** | Managed master password and rotation |
| **IAM** | Database authentication tokens |
| **Lambda** | Run functions from the database (Aurora MySQL/PostgreSQL features), or from app |
| **S3** | Import and export data, snapshot export to Parquet |
| **Redshift (zero-ETL)** | Replicate to Redshift automatically for analytics |
| **Bedrock and pgvector** | Vector search in Aurora PostgreSQL for AI apps |
| **CloudWatch, EventBridge** | Metrics, logs, event rules |
| **AWS Backup** | Central policies. See [051 AWS Backup](../051-aws-backup/README.md) |
| **DMS** | Migrations in. See [058 Database Migration Service](../058-database-migration-service/README.md) |

### Pricing model basics

| Component | How billed |
|---|---|
| **Provisioned instances** | Per instance-hour, by class |
| **Serverless v2** | Per ACU-hour (billed per second), within your min and max. Zero ACU auto-pause means no compute charge while paused |
| **Storage** | Per GB-month of actual use (it grows and, since a few years, shrinks when you delete data) |
| **I/O** | Per million requests on Standard; none on I/O-Optimized |
| **Backup storage** | Free up to the cluster volume size, then per GB-month |
| **Backtrack** | Per million change records |
| **Global Database** | Replicated write I/O plus cross-Region transfer |
| **Data API, Proxy** | Per request / per vCPU-hour of the fronted instance |

Check [aws.amazon.com/rds/aurora/pricing](https://aws.amazon.com/rds/aurora/pricing/). Reserved Instances apply to provisioned instances (and Database Savings Plans may apply to serverless usage; check current rules). For new accounts, Free Tier credits can cover small experiments, but always set a billing alarm: see [008 Billing and cost basics](../../01-aws-fundamentals/008-billing-and-cost-basics/README.md).

### Monitoring

| Metric | What it tells you |
|---|---|
| `ServerlessDatabaseCapacity`, `ACUUtilization` | How many ACUs in use. If near max, raise max |
| `CPUUtilization`, `FreeableMemory` | Instance pressure |
| `AuroraReplicaLag` | Reader delay (ms) |
| `VolumeBytesUsed` | Storage consumed |
| `VolumeReadIOPs`, `VolumeWriteIOPs` | Billable I/O on Standard |
| `DatabaseConnections` | Connection pressure |
| `AuroraGlobalDBReplicationLag` | Cross-Region lag |
| `DBLoad` (Performance Insights) | Sessions waiting, by wait event and SQL |

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Surprise I/O bill | Chatty queries, no indexes, big scans | Find top SQL in Performance Insights; add indexes; consider I/O-Optimized |
| Serverless stuck at max ACU | Real load, or runaway query | Raise max, fix query |
| First query after idle is slow or fails | Auto-pause resume | Retry with backoff, set a minimum above 0 for latency-sensitive apps |
| Apps still talk to old writer after failover | DNS caching or connections to instance endpoint | Use cluster endpoint, shorten DNS TTL, use wrapper drivers |
| Reader endpoint load uneven | Long-lived pooled connections | Recycle connections periodically, or use RDS Proxy reader endpoint |
| Replica restarts under load | Memory pressure on readers handling long queries with conflicts | Check `hot_standby_feedback` and conflict settings, size readers |
| Cannot change instance class quickly | Normal | Scale by failover: add bigger reader, promote |

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

1. **Standard HA.** One writer, at least one reader in a different AZ, promotion tiers set, cluster endpoint for writes, reader endpoint or RDS Proxy reader endpoint for reads.
2. **Read-heavy scale-out.** Up to 15 readers, custom endpoints for separate workloads (reporting vs API reads), Serverless v2 readers for bursts.
3. **Global app, regional reads.** Global Database with local reader endpoints, write forwarding (where supported) so secondaries can accept writes forwarded to the primary.
4. **Multi-tenant SaaS.** One cluster per tier or noisy tenant, Serverless v2 so small tenants cost little, or Aurora Limitless/sharding for huge tenants.
5. **Dev/test cost control.** Serverless v2 with auto-pause, clone-from-prod pipelines, delete clones nightly.
6. **Analytics offload.** Zero-ETL to Redshift or exports to S3 so reports do not hit OLTP.
7. **Extreme scale options.** **Aurora Limitless Database** (PostgreSQL-compatible horizontal sharding for write scale) and **Aurora DSQL** (serverless, multi-Region active-active, PostgreSQL-compatible). Both are newer and have feature subsets, so check limits, supported SQL features and regions before committing.

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Aurora provisioned** | Predictable, Reserved discounts, max performance | Pay for idle capacity | Steady 24x7 workloads |
| **Aurora Serverless v2** | Fine-grained scaling, scale to zero (newer versions), no capacity planning | Per-ACU price higher than the equivalent provisioned at steady load, scale limits of max ACU | Variable, unknown, dev/test, multi-tenant |
| **RDS Multi-AZ** | Cheaper at small scale, more engines | Slower failover, fewer replicas | Small to medium apps |
| **Aurora Global Database** | Low RPO and RTO cross-Region, local reads | Cost of full secondary clusters, single write Region | DR and global read apps |
| **Aurora DSQL** | Active-active multi-Region, serverless | New, feature limits, different concurrency model (optimistic) | Global writes, high availability SQL |
| **DynamoDB** | Limitless scale, serverless | Different data model | Key-value patterns. See [055](../055-dynamodb/README.md) |

### HA, DR and SLA

- **Within a Region:** storage survives the loss of an AZ plus. Compute failover needs a reader; **without a reader, Aurora must create a new instance** which takes much longer (several minutes). Always run at least one reader in another AZ for production.
- **Failover time:** typically around 30 seconds or less for the instance promotion, plus DNS propagation. With RDS Proxy or AWS wrapper drivers, application-visible disruption can be a few seconds.
- **Global Database:** typical lag under 1 second (RPO about 1 second). Cross-Region managed failover usually completes in a minute or so (RTO), plus app and DNS changes. Verify the current numbers in the docs.
- **Backups:** continuous, stored in S3, PITR within retention. For long-term and cross-account copies use AWS Backup with Vault Lock.
- **SLA:** the Aurora SLA page lists the monthly uptime percentage for Multi-AZ clusters (a cluster with instances in two or more AZs) and for Global Database. Read the current terms.

| Failure | Behavior |
|---|---|
| Writer instance crash | Reader promoted, around 30 s |
| Storage node loss | Transparent, repaired from other copies |
| AZ loss | Storage continues (4/6 quorum); reader in another AZ promoted |
| Region loss | Promote Global Database secondary |
| Human error (bad DELETE) | Backtrack (MySQL), PITR to new cluster, or fast clone from a past time |

### Security and IAM

- Same fundamentals as RDS: private subnets, security groups, KMS encryption at rest (set at creation; encrypt an existing unencrypted cluster by snapshot copy), TLS in transit, Secrets Manager or IAM auth. See [053 RDS](../053-rds/README.md) and [014 Roles and STS](../../02-iam-and-identity/014-roles-and-sts/README.md).
- **Database Activity Streams** push an encrypted stream of database activity to Kinesis for auditing, outside the DBA's control (useful for compliance).
- **IAM database authentication** gives 15-minute tokens; combine with IAM roles for services. Cap connection rate.
- **Guardrails with SCPs:** deny `rds:DeleteDBCluster` without a tag, deny public accessibility, require encryption.
- **Cross-account snapshot sharing** is encrypted with a customer managed key that you must share.
- Deletion protection plus a **final snapshot** requirement.

### Networking

- Cluster lives in a DB subnet group across 2+ AZs. Use security group chaining.
- Prefer same-AZ routing between app and reader where possible to cut latency and cross-AZ transfer, but never at the cost of HA.
- Cross-Region Global Database uses dedicated infrastructure for storage replication, not your VPC links.
- Reach from other VPCs or on-premises via peering, Transit Gateway, VPN or Direct Connect, or expose privately with PrivateLink on a proxy. See [029 Transit Gateway](../../03-networking-vpc/029-transit-gateway/README.md).

### Cost levers

| Lever | Effect |
|---|---|
| Serverless v2 with right min/max | Pay only for what you use. Set min low in dev, higher in prod to avoid scale lag |
| Auto-pause (min 0) for dev/test | Zero compute when idle |
| I/O-Optimized if I/O is 25%+ of bill | Removes unpredictable I/O charge |
| Reserved Instances / Savings Plans | Discount for steady provisioned load |
| Graviton instances | Better price-performance |
| Fewer readers outside peak | Fast to add and remove readers because storage is shared |
| Delete old clones and snapshots | Avoid accumulation |
| Cache hot reads | Reduce I/O |
| Fix bad queries | Biggest saver of all |

### Quotas and limits (verify current values)

- Cluster volume maximum: 128 TiB (some versions and Limitless differ).
- Up to 15 Aurora Replicas per cluster.
- Serverless v2 maximum capacity per instance: up to 256 ACU (check current); minimum 0 to 0.5 depending on version.
- Up to 5 secondary Regions in a Global Database.
- Instance and cluster counts per Region are limited by Service Quotas. See [010](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md).
- Some features are limited by engine and version (Backtrack is MySQL only; parallel query is MySQL only).

### When NOT to use Aurora

- Tiny, steady workloads where a `db.t4g.micro` RDS instance is much cheaper.
- You need an engine Aurora does not offer (Oracle, SQL Server, Db2, MariaDB): use RDS.
- You need to run the same DB on-premises or on another cloud without changes.
- Pure key-value at massive scale: DynamoDB.
- Heavy analytical scans: Redshift.
- You must have community-version behavior in every detail (some extensions and settings differ).

### Alternatives and other clouds

| | AWS | Google Cloud | Azure |
|---|---|---|---|
| Cloud-native relational (MySQL/PG) | Aurora | AlloyDB (PostgreSQL), Cloud SQL | Azure SQL Hyperscale, Azure Database for PostgreSQL |
| Global relational | Aurora Global DB, DSQL | Spanner | Cosmos DB / Azure SQL geo-replication |
| Serverless relational | Aurora Serverless v2 | AlloyDB (no scale to zero), Cloud SQL (no) | Azure SQL serverless |

### Anti-patterns

- Production cluster with only a writer (no reader).
- Using the instance endpoint for application traffic.
- Setting Serverless min ACU equal to max (you lose elasticity) or min too low for a latency-sensitive app (cold buffer cache, slow scale).
- Running Standard with huge I/O spend without checking I/O-Optimized.
- Ignoring that reader endpoint balances connections, not queries.
- Using Aurora as an analytics engine for multi-TB scans.
- Leaving clones running.
- Treating failover as "zero downtime". It is short, but clients must retry.

---

## 🌍 Real-world example

**A fitness app** has 4 million users. Traffic peaks 6-9 am and 5-8 pm, with a 12x difference between quiet night load and the evening peak. It was on RDS PostgreSQL `db.r6g.4xlarge` Multi-AZ, sized for peak. Failovers took around 90 seconds, and the reporting team kept overloading the primary.

**Redesign**

- Aurora PostgreSQL, provisioned writer `db.r7g.2xlarge` (steady writes), reserved for 1 year.
- Three **Serverless v2 readers** with range 2-32 ACU spread over AZs a, b and c. A **custom endpoint** `api-readers` for the app, another `reporting-readers` for dashboards with its own 2-32 ACU reader.
- **RDS Proxy** in front to smooth connections and failovers.
- **I/O-Optimized**, because monthly I/O was 38% of the old-style bill.
- **Global Database** with a secondary in eu-west-1 for European users' reads and DR (target RPO 1-2 seconds, RTO under 5 minutes).

```mermaid
flowchart LR
    APP["App (ECS)"] --> PX["RDS Proxy"]
    PX --> W["Writer db.r7g.2xlarge"]
    PX --> R["API readers: Serverless v2 x3"]
    BI["BI dashboards"] --> RR["Reporting reader<br/>Serverless v2"]
    W --- VOL[("Cluster volume 6 copies")]
    R --- VOL
    RR --- VOL
    VOL -.->|"Global Database<br/>~1 s lag"| EU["eu-west-1 secondary"]
```

**Numbers (illustrative):** Nights run at 2 ACU per reader, evening peaks at 24 ACU. Average ACU is a third of the peak, so serverless readers cost roughly the average, not the peak. Failover dropped to about 20-30 seconds and, with Proxy, requests saw a few seconds of retries. Reporting no longer affects customers because it has its own reader.

**Reasoning:** steady writes belong on provisioned, predictable and reserved capacity. Spiky reads belong on elastic readers. Aurora's shared storage is what makes adding and removing readers fast.

---

## 🧹 Clean up

Delete instances first, then the cluster. Replace names with yours.

```bash
aws rds delete-db-instance --db-instance-identifier demo-aurora-writer --skip-final-snapshot
aws rds modify-db-cluster --db-cluster-identifier demo-aurora --no-deletion-protection --apply-immediately
aws rds delete-db-cluster --db-cluster-identifier demo-aurora --skip-final-snapshot

# clones or extra readers
aws rds delete-db-instance --db-instance-identifier prod-shop-2 --skip-final-snapshot
```

Then check for manual snapshots and the Secrets Manager secret (RDS-managed secrets are removed with the cluster), and stop any test EC2 instance. Lab only: for real data keep a final snapshot.

---

## ⚠️ Common mistakes

1. **A cluster with no reader** in production. Failover then takes minutes.
2. **Connecting to instance endpoints.**
3. **Not checking I/O share** and overpaying on Standard (or the reverse).
4. **Min ACU 0 on latency-sensitive apps**, causing slow first requests.
5. **Forgetting a cluster needs at least one instance** to be usable.
6. **Treating the reader endpoint as a query-level load balancer.**
7. **Assuming Aurora is a drop-in** for every extension or parameter. Test.
8. **Leaving fast clones running** for weeks.
9. **No DNS TTL control or driver retry logic**, so apps hang after failover.
10. **Skipping deletion protection** and final snapshots.

---

## ✅ Check yourself

**Beginner**

1. What is stored six times, and across how many AZs?
2. What is an ACU?
3. Which endpoint do you use for writes?

<details><summary>Answers</summary>

1. The cluster volume data: six copies across three AZs.
2. Aurora Capacity Unit, the unit of Serverless v2 capacity, about 2 GiB of memory with matching CPU and networking.
3. The cluster (writer) endpoint.
</details>

**Architect**

4. Why can Aurora add a read replica in minutes while classic RDS can take much longer for big databases?
5. When do you choose I/O-Optimized?

<details><summary>Answers</summary>

4. Replicas attach to the same shared storage, so no data is copied. Classic replicas need their own full copy of the data.
5. When I/O charges are about a quarter or more of the total Aurora bill, or you need predictable costs. Compare using real metrics and the pricing page.
</details>

---

## 🎤 Interview questions

1. **Explain Aurora's storage architecture.**
<details><summary>Answer</summary>Compute and storage are separate. The writer sends redo logs to a distributed storage layer with 10 GiB protection groups replicated six ways across three AZs, using 4-of-6 write and 3-of-6 read quorums. Storage self-heals and grows automatically to 128 TiB. Readers attach to the same volume.</details>

2. **What happens when the writer fails?**
<details><summary>Answer</summary>Aurora promotes a reader (by promotion tier), typically in around 30 seconds or less, and updates the cluster endpoint DNS. If no reader exists, it must create a new instance, which takes longer.</details>

3. **Provisioned vs Serverless v2?**
<details><summary>Answer</summary>Provisioned is cheaper at steady high load and supports Reserved pricing. Serverless v2 scales in 0.5 ACU steps (with optional scale to zero), best for variable or unknown workloads, with a higher per-capacity price.</details>

4. **How would you design cross-Region DR for Aurora?**
<details><summary>Answer</summary>Global Database with a secondary Region, test managed failover, handle DNS and application config, measure lag, back up with AWS Backup copies, and rehearse.</details>

5. **How does Aurora differ from Aurora DSQL?**
<details><summary>Answer</summary>Aurora uses a single-writer cluster (with Global Database for cross-Region). DSQL is a serverless, distributed, multi-Region active-active PostgreSQL-compatible database with a different concurrency model and feature subset.</details>

6. **How do you cut an unexpectedly high Aurora I/O bill?**
<details><summary>Answer</summary>Find top queries in Performance Insights, add indexes, cache reads, fix scans, and consider I/O-Optimized if I/O is a large share.</details>

---

## 📚 Official docs

- [What is Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
- [Using Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html)
- [Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/)
- [AWS CLI: rds](https://docs.aws.amazon.com/cli/latest/reference/rds/index.html)

---

## 🔗 Related topics

- Previous: [053 RDS](../053-rds/README.md)
- Next: [055 DynamoDB](../055-dynamodb/README.md)
- Related: [052 Choosing a database](../052-choosing-a-database/README.md), [056 ElastiCache and MemoryDB](../056-elasticache-and-memorydb/README.md), [051 AWS Backup](../051-aws-backup/README.md), [058 Database Migration Service](../058-database-migration-service/README.md)
