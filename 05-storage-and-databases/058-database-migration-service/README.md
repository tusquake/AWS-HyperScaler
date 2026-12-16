# 058. Database Migration Service (DMS)

> AWS DMS moves data from one database to another (same engine or different) while the source keeps running, so you can migrate to AWS, switch engines, or keep two stores in sync with little downtime.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** roughly $0-$2 if you use a tiny replication instance for an hour or two (delete it at the end; check the DMS pricing page)

---

## 🧠 In plain English (real-world analogy)

Imagine you are **moving a busy shop to a new building without closing for a day**.

1. First, a moving crew carries all the stock in boxes to the new shop (the **full load**).
2. While they carry, customers keep buying things in the old shop. So a clerk writes every sale on a notepad (the **change log**).
3. After the boxes arrive, the crew replays the notepad in the new shop, sale by sale, until both shops match (**CDC**, change data capture).
4. When the two are in sync, you flip the sign on the door: "We have moved." That flip is the **cutover**.

| Shop analogy | DMS term |
|---|---|
| Old shop / new shop | **Source endpoint** / **target endpoint** |
| The moving crew and their truck | **Replication instance** (or serverless capacity) |
| Carrying all the stock | **Full load** |
| The notepad of sales during the move | **Transaction log** read by **CDC** |
| The moving plan (which shelves go where) | **Table mappings** and **task settings** |
| The whole moving job | **Replication task** |
| Redesigning shelves for a different style of shop | **Schema conversion** (a separate step from data movement) |
| Flipping the door sign | **Cutover** |

> 💡 **Where the analogy breaks:** the crew moves the stock, but it does not redesign the shelves. DMS moves **data**. If you change engines (Oracle to PostgreSQL), the **schema** (tables, code, procedures) must be converted with another tool first. Also, DMS is not a backup tool and not a general data pipeline for analytics (though it can feed one).

---

## 🤔 Why does this exist?

- **Downtime is expensive.** A plain dump and restore of a 2 TB database can take many hours, during which the app must be off. DMS keeps the source live and syncs changes.
- **Engine changes are common.** Companies leave commercial engines (Oracle, SQL Server) for open-source ones (PostgreSQL, MySQL, Aurora). The data needs a safe route across.
- **Hand-written scripts break.** Copying rows with custom code misses edge cases: data types, large objects, restarts after failure, ordering of changes.
- **Hybrid reality.** Many companies keep data on-premises and in AWS at the same time. A continuous feed keeps them aligned.
- **Retry and monitoring built in.** DMS tracks progress, validates data, and resumes after a network drop.

---

## ⚡ In one minute

- **DMS = managed service that copies data between databases**, with optional continuous replication.
- The simple rule from AWS: **at least one endpoint (source or target) must be on an AWS service.** You cannot use DMS for on-premises to on-premises.
- A migration has three ideas: **full load** (copy what exists), **CDC** (copy changes after that), or **both** (full load plus CDC, the usual choice for low downtime).
- Work runs on a **replication instance** you size, or on **DMS Serverless**, which scales capacity for you.
- Same engine (for example MySQL to Aurora MySQL) is a **homogeneous** migration; different engine is **heterogeneous** and needs a **schema conversion** step first.
- DMS moves tables and rows. It does **not** convert stored procedures or triggers by itself; use **DMS Schema Conversion** (or the older AWS Schema Conversion Tool) for that.
- Always run **data validation** and a rehearsal cutover before the real one.
- You pay for the replication capacity while it runs, plus storage and data transfer. Stop it when done.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Endpoint** | A saved connection to a database (host, port, user, engine). You make one for the source and one for the target. |
| **Replication instance** | An EC2-like server, managed by AWS, that runs the migration work. You pick its size and storage. |
| **Replication task** | The job: which endpoints, which tables, and what type (full load, CDC, or both). |
| **Full load** | One-time copy of all existing rows in the chosen tables. |
| **CDC (change data capture)** | Reading the source database's transaction log to copy new inserts, updates and deletes. |
| **Transaction log** | The database's own diary of every change (binlog in MySQL, WAL in PostgreSQL, redo log in Oracle). CDC reads it. |
| **Table mappings** | Rules in JSON: include or exclude tables, rename schemas, filter rows. |
| **Task settings** | Tuning: how many tables to load in parallel, how LOBs are handled, error behaviour. |
| **LOB** | Large object (big text or binary column). Slow to move, needs special settings. |
| **Homogeneous / heterogeneous** | Same engine / different engine. |
| **Schema conversion** | Translating table definitions and code from one engine's dialect to another's. |
| **DMS Serverless** | Mode where DMS provisions and scales capacity for you, measured in DMS Capacity Units (DCUs). |
| **Premigration assessment** | A check that warns you about likely problems before you start. |
| **Validation** | DMS compares source and target rows after copying to find mismatches. |
| **Cutover** | The moment the app stops using the source and starts using the target. |

---

## 🟢 Level 1 - Beginner: the basics

### The big picture

```mermaid
flowchart LR
  SRC[(Source database)] -->|read rows and log| RI[Replication instance running a task]
  RI -->|write rows| TGT[(Target database)]
  RI -.->|logs and metrics| CW[CloudWatch]
```

The replication instance sits in the middle. It reads from the source, transforms lightly if you asked it to, and writes to the target. Your data goes **through** this instance (it is not stored there for long, only buffered).

### How it works under the hood

A task with "full load plus CDC" does three things in order:

1. **Start capturing changes.** Before copying anything, DMS marks a point in the source's transaction log. Changes from that point onward are cached (on the replication instance disk) so none are lost while the bulk copy runs.
2. **Full load.** DMS reads each table with normal `SELECT` queries and writes rows to the target. Several tables load in parallel (default is 8 tables at the same time; you can tune it).
3. **Apply cached changes, then stay live.** After the bulk copy, DMS replays the cached changes in order. From then on it reads new log entries continuously. The target trails the source by a small delay called **CDC latency** (often seconds).

**Why design it this way?** If you copied first and read the log later, rows changed during the copy would be wrong or missing. Capturing the starting point first guarantees a consistent end state.

**What DMS needs from the source:** for CDC, the source database must write detailed logs. For example:

| Source engine | Typical setting needed for CDC |
|---|---|
| MySQL / MariaDB | Binary logging on, row format (`binlog_format = ROW`), logs kept long enough |
| PostgreSQL | Logical replication enabled (`wal_level = logical`) and a replication slot |
| Oracle | Archive log mode on plus supplemental logging |
| SQL Server | Change tracking or MS-CDC enabled on the tables |
| MongoDB | Replica set / oplog access |

Always read the "Using X as a source" page for your engine in the DMS docs; the exact prerequisites differ and are the number one cause of failed first runs.

### What DMS does NOT do for you

- It creates tables and primary keys on the target for you, but only basic ones. **Secondary indexes, foreign keys, triggers, stored procedures, views, sequences** are generally not created (or not converted). Plan to create them yourself or use Schema Conversion.
- It does not tune the target. A target that is too small will slow the whole migration.
- It does not fix bad data. If the source has values the target type cannot hold, the task errors or truncates depending on settings.

### First hands-on (small lab, safe on a free-tier-sized account)

Goal: copy one small table from a source database to a target database using a task. To keep cost low, use two tiny databases (for example two RDS instances, see [053 RDS](../053-rds/README.md)) in us-east-1 (the default region in this repo). If you do not have databases yet, read the steps and run only the DMS parts later.

**Cost:** a `dms.t3.micro` replication instance is cheap per hour (check the pricing page; the free tier for DMS has existed for a limited time and number of hours on some accounts, so do not count on it). Delete it afterwards.

**Console steps**

1. Open the **DMS console**, choose **Replication instances**, then **Create replication instance**.
2. Name `my-repl-instance`, class `dms.t3.micro`, allocated storage 20 GB, pick the VPC where your databases live, **Multi-AZ off** for the lab, **Publicly accessible off**.
3. Under **Endpoints**, create a **source endpoint** (engine, server name, port, user, password from Secrets Manager or typed) and a **target endpoint**. Use **Test endpoint connection** on each.
4. Under **Database migration tasks**, **Create task**: choose the instance and both endpoints, migration type **Migrate existing data**, and in table mappings add a **selection rule** for schema `public` (or `%`) and table `customers`.
5. Start the task and watch **Table statistics**.

**CLI equivalent** (all commands are documented under `aws dms`):

```bash
# 1. Replication instance (region us-east-1)
aws dms create-replication-instance \
  --replication-instance-identifier my-repl-instance \
  --replication-instance-class dms.t3.micro \
  --allocated-storage 20 \
  --no-publicly-accessible \
  --region us-east-1

# 2. Wait until it is available
aws dms describe-replication-instances \
  --filters Name=replication-instance-id,Values=my-repl-instance \
  --query 'ReplicationInstances[0].ReplicationInstanceStatus'

# 3. Source and target endpoints
aws dms create-endpoint --endpoint-identifier my-source \
  --endpoint-type source --engine-name postgres \
  --server-name source-db.example.internal --port 5432 \
  --database-name appdb --username dms_user --password 'REPLACE_ME'

aws dms create-endpoint --endpoint-identifier my-target \
  --endpoint-type target --engine-name aurora-postgresql \
  --server-name my-aurora.cluster-abc123.us-east-1.rds.amazonaws.com \
  --port 5432 --database-name appdb --username dms_user --password 'REPLACE_ME'
```

Table mappings file `mappings.json`:

```json
{
  "rules": [
    {
      "rule-type": "selection",
      "rule-id": "1",
      "rule-name": "include-customers",
      "object-locator": { "schema-name": "public", "table-name": "customers" },
      "rule-action": "include"
    }
  ]
}
```

Create and start the task:

```bash
aws dms create-replication-task \
  --replication-task-identifier my-first-task \
  --source-endpoint-arn arn:aws:dms:us-east-1:123456789012:endpoint:SOURCEID \
  --target-endpoint-arn arn:aws:dms:us-east-1:123456789012:endpoint:TARGETID \
  --replication-instance-arn arn:aws:dms:us-east-1:123456789012:rep:INSTANCEID \
  --migration-type full-load \
  --table-mappings file://mappings.json

aws dms start-replication-task \
  --replication-task-arn arn:aws:dms:us-east-1:123456789012:task:TASKID \
  --start-replication-task-type start-replication
```

(Use your real ARNs from `describe-endpoints` and `describe-replication-instances`. Passwords on the command line end up in shell history; in real work use Secrets Manager. See the later security section.)

✅ **You should see:** the task status moves from `creating` to `ready` to `running` and then `load complete` (for full-load tasks it stops itself). In **Table statistics**, `customers` shows `Table completed` with a row count equal to the source.

**What just happened?** DMS opened a connection to the source, read all rows of one table, created the table on the target, and wrote the rows in batches. No changes were tracked because you chose full-load only.

---

## 🟡 Level 2 - Practitioner: using it for real

### Migration types

| Type (CLI name) | What it does | Use when |
|---|---|---|
| Full load (`full-load`) | Copy existing data once | Downtime is acceptable, or the source is read-only during migration |
| CDC only (`cdc`) | Copy changes starting from a position | Data was already loaded by another tool (for example a native dump or snapshot) |
| Full load plus CDC (`full-load-and-cdc`) | Copy all, then keep syncing | Near-zero-downtime cutover (most common) |

### The three kinds of "DMS" you will meet

1. **Provisioned replication instances.** You pick a class (`dms.t3`, `dms.r5`, `dms.r6i` families and others), storage, and Multi-AZ. Good control, you pay for it while it exists.
2. **DMS Serverless.** You set a minimum and maximum capacity in DCUs; DMS provisions and scales it, and you pay for the capacity used. Good for unpredictable or short jobs, less to size.
3. **Homogeneous data migrations.** A newer flavour for same-engine moves (for example PostgreSQL to PostgreSQL, MySQL to MySQL, MongoDB). It uses the engine's native tools under the hood (such as `pg_dump` and logical replication) and is managed through "Data migrations" in the console. It is often faster and keeps more objects (indexes, constraints) than the classic heterogeneous path. Check the docs for the engines currently supported.

### Schema conversion (for different engines)

When you change engines, run **DMS Schema Conversion** (in the console under "Schema conversion") or the older downloadable **AWS Schema Conversion Tool (SCT)**:

1. It connects to the source and reads tables, views, procedures, functions.
2. It produces a **conversion report**: what converted cleanly, what needs a human.
3. You apply the converted schema to the target **before** the data task. A common pattern is to create tables first, then load data, then add indexes and foreign keys after the load (faster).

Rule of thumb from experience: simple tables convert almost fully; heavy procedural code (Oracle PL/SQL packages) converts partially and needs real developer time. That human effort, not DMS runtime, is usually the longest part of an engine change.

### Task settings worth knowing

| Setting | Why it matters |
|---|---|
| `MaxFullLoadSubTasks` | How many tables load in parallel (default 8). Raise if source and target can take it. |
| Parallel load (table mappings `parallel-load`) | Split one huge table into ranges or partitions to load in parallel. |
| Target table preparation mode | `DO_NOTHING`, `DROP_AND_CREATE` (default), `TRUNCATE_BEFORE_LOAD`. Choose `TRUNCATE_BEFORE_LOAD` when you pre-created the schema. |
| LOB mode | Limited LOB mode (set a max size, fast) vs full LOB mode (any size, slow). Prefer limited when you know the max size. |
| Stop task after full load | Lets you add indexes and constraints before CDC starts applying. |
| Validation enabled | Compares source and target. Costs extra reads but catches silent corruption. |
| Error handling | What to do on duplicate keys or truncation: log, skip, or stop. Do not ignore errors blindly. |
| Batch apply | Applies CDC changes in batches for speed on busy targets, with trade-offs on ordering granularity. |

### Realistic mini scenarios

**Scenario A: MySQL on-premises to Aurora MySQL, near-zero downtime**

1. Build a network path: Site-to-Site VPN or Direct Connect to a VPC (see section 04 networking; the replication instance must reach both sides).
2. Turn on binlog (`ROW` format, retention of at least a day) on the source.
3. Create endpoints and a `full-load-and-cdc` task.
4. Let it run for days if needed. Watch `CDCLatencySource` and `CDCLatencyTarget` in CloudWatch.
5. Cutover: stop writes on the app, wait until latency is 0, run validation, point the app at Aurora, stop the task.

**Scenario B: Oracle to Aurora PostgreSQL (heterogeneous)**

1. Run **premigration assessment** and **Schema Conversion**; developers fix what is flagged.
2. Create the target schema without secondary indexes and foreign keys.
3. Run task with "stop after full load"; build indexes; then resume for CDC.
4. Test the app against PostgreSQL with real read traffic for weeks. Cut over only when query results and performance match.

**Scenario C: continuous feed to a data lake**

DMS can target Amazon S3 (CSV or Parquet files, with an operation column marking insert/update/delete), Kinesis Data Streams, Amazon MSK (Kafka), OpenSearch, DynamoDB, Redshift, and others. A task from RDS to S3 in Parquet is a classic way to feed analytics without touching production queries. Remember: this is a replication feed, not a full ETL tool.

### Integrations

| With | How |
|---|---|
| [RDS](../053-rds/README.md) and [Aurora](../054-aurora/README.md) | Most common targets; also valid sources |
| [DynamoDB](../055-dynamodb/README.md) | Target (for example from a relational source with mapping rules) |
| Amazon S3, Kinesis, MSK | Targets for lake and streaming feeds |
| Secrets Manager | Store endpoint credentials; the endpoint references the secret instead of a password |
| KMS | Encrypts replication instance storage and endpoint settings |
| CloudWatch and EventBridge | Metrics, logs, and event notifications on task state changes |
| VPC, VPN, Direct Connect | Network path to on-premises sources |

### Pricing model basics

You pay for:

- **Replication capacity**: instance hours for a provisioned instance (price depends on class and Multi-AZ), or DCU-hours for Serverless.
- **Storage** attached to the replication instance (log and cache space). Often small, but a long CDC backlog can fill it.
- **Data transfer**: moving data across Availability Zones or out of AWS is charged normally. Same-AZ transfer between the instance and targets is free. Migrating **into** AWS from the internet is free of inbound charges.
- Schema Conversion and validation are not separate large line items, but validation increases read load on both sides.

Levers: right-size the instance, use Serverless for bursty jobs, put the instance in the same AZ as the target, and **stop or delete** the task when the cutover is done.

### Monitoring

- **CloudWatch metrics:** `CDCLatencySource` (how far behind the task is at reading the source log), `CDCLatencyTarget` (how far behind at applying to the target), `FreeableMemory`, `FreeStorageSpace`, `CPUUtilization` on the instance.
- **Task logs** (enable CloudWatch Logs on the task). Turn on detailed debug only briefly because logs get huge.
- **Table statistics** page: inserts, updates, deletes, errors, validation state per table.
- **EventBridge / SNS** notifications for task failure.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Test endpoint connection fails | Security group or route does not allow the replication instance to reach the database | Allow the instance's security group on the DB port; check route tables and NACLs |
| `Endpoint test failed: password authentication failed` | Wrong user or password; or the user lacks needed rights | Fix credentials; grant replication privileges listed in the engine docs |
| CDC task stuck or fails to start | Source logging not set up (for example `wal_level` not `logical`) | Apply source prerequisites; restart DB if the parameter needs it |
| High `CDCLatencySource` | Source log read is slow or the instance is under-sized | Bigger instance, check network, reduce long-running transactions on source |
| High `CDCLatencyTarget` | Target is the bottleneck (indexes, small instance) | Enable batch apply, scale the target, drop secondary indexes until after load |
| Task fails on LOB columns | LOB size larger than limited-mode limit | Increase max LOB size or use full LOB mode for those tables |
| Replication instance out of storage | Large backlog of cached changes | Increase storage, clear the backlog by applying faster, shorten the migration window |
| Data mismatch found by validation | Truncation, type mapping, or changes not yet applied | Inspect mismatched rows; fix mappings; revalidate after latency drops to zero |
| PostgreSQL source disk filling | Replication slot retains WAL when the task is stopped | Resume or drop the slot when the task is abandoned |

---

## 🔴 Level 3 - Architect: designing with it

### A reference design for a low-downtime migration

```mermaid
flowchart LR
  subgraph OnPrem[On-premises data centre]
    SRC[(Source DB)]
  end
  subgraph AWS[AWS VPC private subnets]
    RI[DMS replication instance Multi-AZ]
    TGT[(Aurora or RDS target)]
    S3[(S3 for validation reports)]
  end
  SRC ---|Direct Connect or VPN| RI
  RI --> TGT
  RI --> CW[CloudWatch alarms]
  APP[Application] -. after cutover .-> TGT
```

Key decisions:

1. **Where does the replication instance live?** In the **target** VPC, in the same AZ as the target writer, with Multi-AZ if the migration runs for weeks.
2. **What is the network capacity?** Full load of N TB over a link of B Gbps takes at least N/B time at 100 percent utilization, and real links give 50-70 percent. For very large data (tens of TB) consider an offline bulk load (for example AWS Snowball Edge, see [050 DataSync and Transfer Family](../050-datasync-and-transfer-family/README.md) for the online alternative) followed by **CDC only** from a known log position.
3. **How do you prove correctness?** Plan for row counts plus DMS validation, plus application-level reconciliation reports.
4. **How do you go back?** Design a **rollback path**: reverse replication (a second task from target back to source) set up before cutover, or accept loss of writes made after cutover. Decide this on paper.

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| DMS full load only | Simple, cheap | Source must be quiet or downtime accepted | Small data, dev and test, maintenance window available |
| DMS full load plus CDC | Minutes of downtime, continuous sync | Needs log prerequisites, more moving parts | Production OLTP, downtime budget small |
| DMS Serverless | No sizing, scales with load | Less control, cost can surprise on constant heavy load | Spiky or short migrations, unclear sizing |
| Homogeneous data migration (native tools) | Faster, keeps indexes and constraints, simpler | Same engine only, supported engines list limited | PostgreSQL to PostgreSQL, MySQL to MySQL moves |
| Native replication (for example MySQL replica into RDS, PostgreSQL logical replication) | Free, exact engine semantics | You operate it yourself, fewer guard rails | You know the engine well and want zero extra service |
| Dump and restore (`pg_dump`, `mysqldump`) | Dead simple | Hours of downtime for big data | Small databases, test refreshes |
| Backup/snapshot restore into RDS or Aurora | Fast for same engine, supported paths | One-way point in time, then needs CDC for changes | Large same-engine migrations plus DMS CDC after |
| Application-level dual write | Complete control | Hard to get consistent, code changes | Rare; only when no log-based option exists |

### Heterogeneous migration architecture checklist

- **Assess first.** Count objects, lines of procedural code, unsupported features. Budget most effort for the schema and application SQL, not for DMS.
- **Data types and collation.** Case sensitivity, empty string versus NULL (Oracle treats them the same, PostgreSQL does not), date ranges, number precision. These cause silent bugs.
- **Sequences and identity columns.** After the load, reset target sequences above the highest source value or inserts will collide.
- **Time.** Run the target in parallel with real read traffic (shadow reads) before cutover.

### High availability, DR and SLA

- A **Multi-AZ replication instance** keeps a standby in another AZ with automatic failover, which matters for long CDC runs. DMS resumes from the last checkpoint after a failover.
- DMS is a **migration** service, not a DR system. For DR, use the target's own features (Aurora Global Database, RDS cross-Region replicas, backups; see [051 AWS Backup](../051-aws-backup/README.md)).
- Check the DMS page on the AWS SLA list for the current commitment; do not assume it covers your migration timeline.
- The task checkpoint lives in DMS metadata. If you delete the task you lose the position; keep the source logs long enough to restart.

### Security and IAM

- **Network:** put the replication instance in private subnets, not publicly accessible. Use security groups with rules limited to the DB ports on source and target.
- **Encryption:** TLS on endpoint connections (set SSL mode to `verify-full` where the engine supports it); KMS key for replication instance storage.
- **Credentials:** use **Secrets Manager** for endpoint secrets. Give the DMS endpoint an IAM role that can read only those secrets.
- **Service roles:** DMS needs specific roles such as `dms-vpc-role` (to manage network interfaces in your VPC) and `dms-cloudwatch-logs-role` (for logs) when using the CLI or APIs. The console creates them on first use.
- **Least privilege for DB users:** the source user needs read plus replication rights; the target user needs create and write rights. Do not use the master user in production.
- **Data classification:** the replication instance sees your data. Treat its logs as sensitive; avoid verbose logging on tables with personal data.
- **Audit:** CloudTrail records DMS API calls.

### Networking

- The instance needs a route to **both** endpoints. For on-premises sources, plan VPN or Direct Connect early; this is the long-lead item in most projects.
- Cross-AZ and cross-Region traffic costs money and adds latency; keep the instance close to the **target**.
- DNS: use stable DNS names for endpoints, not IP addresses, so failovers of RDS or Aurora do not break tasks.

### Cost levers

1. Smallest class that keeps CDC latency near zero. Resize before the big load, not after.
2. Delete the instance as soon as the cutover is stable. Idle instances bill hourly.
3. Use **Serverless** for jobs that run a few days with bursty load.
4. Turn on validation only for important tables or for a final pass.
5. Avoid cross-Region replication paths unless needed.

### Quotas and limits (check Service Quotas for current values)

Typical limits include a maximum number of replication instances, endpoints, and tasks per account per Region, a maximum allocated storage per instance, and a limit on the number of tables per task. These defaults can change; look at the **Service Quotas** console for "AWS Database Migration Service" and request increases early for large programs.

### When NOT to use DMS

- You need **ongoing ETL with complex transformations** (joins, aggregations): use AWS Glue, Kinesis, or an orchestration tool instead.
- You need **disaster recovery** or high availability of a live database: use native replication features.
- **Both endpoints are outside AWS**: not allowed.
- Same-engine, very large databases where a snapshot restore plus native replication is simpler and faster.
- You need backups: use [AWS Backup](../051-aws-backup/README.md) or native snapshots.

### Alternatives and cross-cloud equivalents

| Cloud | Service |
|---|---|
| AWS | Database Migration Service, Schema Conversion Tool |
| Google Cloud | Database Migration Service, Datastream (CDC into BigQuery and others) |
| Azure | Azure Database Migration Service, Data Migration Assistant |
| Open source | Debezium (Kafka-based CDC), pglogical, Flyway for schema (not data) |

### Anti-patterns

1. **Skipping the rehearsal.** The first cutover attempt is a dress rehearsal, not the real thing.
2. **Leaving tasks running after cutover.** They keep billing and can overwrite data if pointed the wrong way.
3. **Loading with all indexes and foreign keys in place.** It slows full load a lot; load first, add after.
4. **Using DMS as a long-term replication or DR product** without monitoring and ownership.
5. **Ignoring LOB settings.** The default can truncate data silently in limited mode.
6. **Starting CDC without enough source log retention.** The task cannot resume if the log it needs is gone.
7. **Not freezing schema changes** on the source during migration. Schema changes (DDL) are only partly replicated; plan a freeze.

---

## 🌍 Real-world example

**Story:** A mid-size retailer runs an on-premises MySQL 5.7 database, 1.2 TB, handling about 800 writes per second at peak. The licence and hardware refresh will cost more than moving to **Aurora MySQL**. They need less than 15 minutes of downtime on a Sunday night.

```mermaid
flowchart LR
  A[Week 1 Assess and build VPN] --> B[Week 2 Create Aurora and DMS task]
  B --> C[Week 2-3 Full load 1.2 TB about 20 hours]
  C --> D[Weeks 3-4 CDC latency under 5 s and validation]
  D --> E[Rehearsal cutover on a copy]
  E --> F[Sunday cutover about 10 min downtime]
  F --> G[Keep reverse task 2 weeks then delete]
```

**Numbers and reasoning:**

- Link: 1 Gbps Direct Connect, realistic 500 Mbps for the job. 1.2 TB at 500 Mbps is about 5.3 hours of pure transfer; with table-level overhead and index builds the team planned 20 hours.
- Replication instance: `dms.r5.xlarge`-class (a mid-size memory-optimized class), Multi-AZ, 200 GB storage, because 800 writes per second for 20 hours produces a large backlog (they sized for it rather than guessing).
- Aurora target: writer plus one reader, with the full-load task set to **stop after full load**; secondary indexes added then; CDC resumed. Index creation took 3 hours, during which cached changes accumulated safely.
- Validation: enabled on the 20 business-critical tables; found 0 mismatches after latency dropped to 0.
- Cutover (Sunday 02:00): put the app in read-only maintenance, wait for `CDCLatencyTarget` to hit 0, run last validation (3 minutes), flip the connection string in Secrets Manager, restart the app. Total downtime: about 10 minutes.
- Rollback: a reverse task Aurora to on-premises MySQL was prepared and ran for two weeks; it was never needed and then deleted.
- Cost: instance for about 4 weeks plus storage and transfer came to a small fraction of the avoided hardware refresh. (The team verified numbers with the pricing calculator rather than assuming.)

The lesson: the technology part took days; the **planning, rehearsal and rollback design** took the weeks.

---

## 🧹 Clean up

Delete in this order (tasks first, then endpoints, then instance). Use the Console or CLI:

```bash
aws dms stop-replication-task --replication-task-arn arn:aws:dms:us-east-1:123456789012:task:TASKID
aws dms delete-replication-task --replication-task-arn arn:aws:dms:us-east-1:123456789012:task:TASKID
aws dms delete-endpoint --endpoint-arn arn:aws:dms:us-east-1:123456789012:endpoint:SOURCEID
aws dms delete-endpoint --endpoint-arn arn:aws:dms:us-east-1:123456789012:endpoint:TARGETID
aws dms delete-replication-instance --replication-instance-arn arn:aws:dms:us-east-1:123456789012:rep:INSTANCEID
```

Also remove the test RDS databases from the lab (see [053 RDS](../053-rds/README.md)), CloudWatch log groups named like `dms-tasks-*`, and any PostgreSQL replication slot you created on a source you keep.

---

## ⚠️ Common mistakes

1. **Forgetting CDC prerequisites on the source** (binlog or `wal_level`), so the task cannot start.
2. **Assuming DMS converts schemas and procedures.** It does not; use Schema Conversion.
3. **Leaving foreign keys and triggers active on the target** during load, causing errors and slowness.
4. **Under-sizing the replication instance** (memory pressure leads to swapping and slow or failed tasks).
5. **Using the instance in a different AZ or Region from the target** and paying transfer plus latency.
6. **No rehearsal and no rollback plan.**
7. **Never validating data**, then finding mismatches after cutover.
8. **Passwords in CLI history.** Use Secrets Manager.
9. **Forgetting to delete** the replication instance and the PostgreSQL replication slot.

---

## ✅ Check yourself

**Beginner**

1. What is the difference between full load and CDC?
2. What must be true about the two endpoints of a DMS migration?
3. Name two things DMS usually does NOT migrate for you.

<details><summary>Answers</summary>

1. Full load copies all existing rows once. CDC reads the source's transaction log and copies new changes, so the target stays in sync.
2. At least one of the endpoints (source or target) must be on an AWS service. DMS cannot do on-premises to on-premises.
3. Stored procedures and triggers (needs schema conversion), and generally secondary indexes and foreign keys (create them yourself).
</details>

**Architect**

4. You must migrate a 30 TB Oracle database to Aurora PostgreSQL with under 20 minutes of downtime over a 1 Gbps link. Outline the plan and the main risk.
5. A CDC task has `CDCLatencyTarget` growing from 5 seconds to 40 minutes over two days. List how you diagnose and fix it.

<details><summary>Answers</summary>

4. Run schema assessment and conversion first. Bulk load offline or in parallel (30 TB over 1 Gbps takes days; use parallel load or an offline shipment), then CDC from a known position until latency is near zero, validate, rehearse, cut over, keep a reverse task for rollback. Main risk: application SQL and procedural code incompatibility and data type semantics, not the data copy itself.
5. Check if the bottleneck is source read (`CDCLatencySource`) or target apply (`CDCLatencyTarget`). Target: look at target CPU, IOPS, locks, secondary indexes; enable batch apply; scale the target or the instance. Check replication instance CPU, memory and storage. Look for long-running transactions on the source and large LOB rows. Fix, then confirm latency decays.
</details>

---

## 🎤 Interview questions

1. **How does DMS achieve near-zero downtime?**
   <details><summary>Answer</summary>It copies existing data while capturing the source's transaction log from a start point, then applies the cached and ongoing changes. The target catches up to within seconds, so the cutover only needs a short write freeze.</details>
2. **When do you need Schema Conversion in addition to DMS?**
   <details><summary>Answer</summary>When the source and target engines differ (heterogeneous). DMS moves data; Schema Conversion translates table definitions and database code like procedures and functions.</details>
3. **What are the options for sizing and operating DMS?**
   <details><summary>Answer</summary>Provisioned replication instances (you pick class, storage, Multi-AZ), DMS Serverless (capacity in DCUs, auto-scaled), and homogeneous data migrations that use native engine tools for same-engine moves.</details>
4. **How do you verify a migration was correct?**
   <details><summary>Answer</summary>Enable DMS data validation, compare row counts and checksums on key tables, run application-level reconciliation reports, and run read traffic against the target before cutover.</details>
5. **What can go wrong with PostgreSQL as a source after you stop the task?**
   <details><summary>Answer</summary>The logical replication slot keeps retaining WAL files, which can fill the source disk. Resume the task or drop the slot.</details>
6. **When would you not use DMS?**
   <details><summary>Answer</summary>For complex ongoing ETL, DR/HA, backup, or when both ends are outside AWS. Also for very large same-engine moves where snapshot restore plus native replication is simpler.</details>

---

## 📚 Official docs

- [What is AWS Database Migration Service](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html)
- [DMS terminology and concepts](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Introduction.html)
- [DMS pricing](https://aws.amazon.com/dms/pricing/)
- [AWS CLI reference: dms](https://docs.aws.amazon.com/cli/latest/reference/dms/index.html)

---

## 🔗 Related topics

- Previous: [057 Specialty databases](../057-specialty-databases/README.md)
- Next: [059 Container fundamentals](../../06-containers-and-kubernetes/059-container-fundamentals/README.md)
- Related: [053 RDS](../053-rds/README.md), [054 Aurora](../054-aurora/README.md), [055 DynamoDB](../055-dynamodb/README.md), [052 Choosing a database](../052-choosing-a-database/README.md)
