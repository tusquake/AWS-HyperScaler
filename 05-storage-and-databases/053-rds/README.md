# 053. RDS

> Amazon RDS is a managed relational database service. AWS runs the servers, backups, patching and failover for MySQL, PostgreSQL, MariaDB, SQL Server, Oracle and Db2, so you only use the database.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~75 min | **Cost to practice:** Free or about $0.50 for a few hours on a small instance (new-account free plan credits may cover it; delete the instance at the end; check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Imagine **renting a fully staffed commercial kitchen**. You bring the recipes (tables and queries) and the customers (your app). The landlord handles the ovens, cleaning, inspections, spare ovens and the night guard.

If you instead built your own kitchen (a database on an EC2 server), you would also be the plumber, the electrician and the inspector.

| Kitchen analogy | RDS term |
|---|---|
| The rented kitchen | A **DB instance** |
| Your cookbook | The **database** (tables, rows) |
| Orders from the dining room | **SQL queries** |
| Identical standby kitchen in another building, ready to take over | **Multi-AZ standby** |
| A satellite kitchen that only prepares cold dishes | **Read replica** |
| Nightly photo of the whole kitchen | **Automated backup** |
| Rewind to exactly 2:15 pm | **Point-in-time restore** |
| Door with a staff badge | **Security group and IAM** |

> 💡 **Where the analogy breaks:** in your own kitchen you can fix the oven. In RDS you **cannot log in to the operating system** (no SSH, no root). You control the database through SQL, parameters and the RDS API. (RDS Custom is a special variant that allows OS access for some engines.)

---

## 🤔 Why does this exist?

- **Database administration is endless:** patch the OS and engine, tune, take backups, watch disk, build failover.
- **Untested backups fail on the worst day.** RDS backups and point-in-time restore are built in.
- **High availability is hard.** Multi-AZ gives synchronous copies and automatic failover as a setting.
- **Lift and shift.** Most existing apps already use MySQL, PostgreSQL, SQL Server or Oracle. No rewrite needed.
- **Security by default:** encryption, private networking, IAM and Secrets Manager integration.

---

## ⚡ In one minute

- **RDS = managed relational databases**: MySQL, MariaDB, PostgreSQL, SQL Server, Oracle, Db2.
- You create a **DB instance** (a server with a database engine), then databases and users inside it.
- **Multi-AZ** keeps a standby in another Availability Zone with automatic failover (typically one to two minutes for the instance type, faster for the cluster type).
- **Read replicas** spread read traffic, even to other Regions.
- **Automated backups** plus **PITR** let you rewind, with retention of 1 to 35 days.
- You scale **up** (bigger class), **out for reads** (replicas), and storage grows automatically if you turn on storage autoscaling.
- It has a **single writer**. If you need more write scale or faster failover, look at [Aurora](../054-aurora/README.md) or DynamoDB.
- Keep it in **private subnets**; connect through security groups, not the internet.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **DB instance** | One managed database server (compute, memory, storage, engine) |
| **DB instance class** | The size, such as `db.t4g.micro` or `db.r7g.large`. t = burstable, m = general purpose, r/x/z = memory optimized |
| **Engine** | The database software: MySQL, PostgreSQL, and so on |
| **Multi-AZ DB instance** | One primary plus one synchronous standby in a different AZ (standby is not readable) |
| **Multi-AZ DB cluster** | One writer plus two readable standbys in three AZs (MySQL and PostgreSQL) |
| **Failover** | Switching from a failed primary to the standby |
| **Read replica** | A read-only copy kept updated asynchronously |
| **Parameter group** | A named set of engine settings, like `max_connections` |
| **Option group** | Extra engine features for some engines (Oracle, SQL Server, MySQL) |
| **DB subnet group** | The list of subnets (in at least two AZs) where RDS may place the instance |
| **Storage autoscaling** | RDS grows the disk when it is nearly full, up to a maximum you set |
| **IOPS** | Input/output operations per second, a measure of disk speed |
| **PITR** (point-in-time restore) | Restore to a chosen second, using backups plus transaction logs |
| **WAL / binlog** | The change log the engine writes (PostgreSQL write-ahead log, MySQL binary log) |
| **RDS Proxy** | A managed connection pool in front of your database |
| **Blue/green deployment** | A staging copy of production for safe upgrades and switchover |
| **Performance Insights / Database Insights** | Tools that show database load and slow queries |
| **Maintenance window** | Weekly slot when RDS may apply patches |
| **Endpoint** | The DNS name your app connects to |

---

## 🟢 Level 1 - Beginner: the basics

### How RDS works under the hood

A DB instance is, at heart, an **EC2-like server running the database engine, with an EBS disk attached**, in a VPC that AWS manages for you. You never see the server, but this design explains almost everything about RDS:

1. **Storage is EBS.** Data lives on EBS volumes (gp3 or Provisioned IOPS io1/io2). The disk is replicated inside its AZ by EBS. See [037 EBS volumes](../../04-compute/037-ebs-volumes/README.md).
2. **Multi-AZ (instance type)** uses **synchronous replication** at the storage layer or engine layer: every committed write is written to the standby's disk in another AZ **before** the app is told "committed". That is why no data is lost on failover, and why writes are a little slower than Single-AZ.
3. **Failover** flips the DNS **endpoint** (a CNAME) from the old primary to the standby. Your app keeps using the same name. Connections break and must reconnect, which takes about one to two minutes for the instance type.
4. **Read replicas** use the engine's own **asynchronous replication** (stream the log to the replica). They can lag behind the primary by seconds, which is why you must not read your own just-written data from a replica without care.
5. **Backups** are daily storage snapshots plus continuous upload of transaction logs to S3. A restore picks a snapshot, then replays logs to the second you want. Restore creates a **new instance**.
6. **Patching** happens in the maintenance window. With Multi-AZ, RDS patches the standby first, fails over, then patches the old primary, so downtime is short.

```mermaid
flowchart LR
    App["App<br/>(EC2, Lambda, ECS)"] -->|"endpoint DNS name"| P["Primary<br/>AZ a"]
    P -->|"synchronous"| S["Standby<br/>AZ b"]
    P -.->|"asynchronous"| R["Read replica"]
    P --> B["Backups and logs in S3"]
```

### Which engine?

| Engine | Pick it when |
|---|---|
| **PostgreSQL** | New projects, rich SQL, JSON, extensions, geospatial, vector search with pgvector. A strong default |
| **MySQL / MariaDB** | Existing MySQL or LAMP apps, WordPress |
| **SQL Server** | .NET and Windows apps needing SQL Server features (license included in price, or bring your own on some editions) |
| **Oracle** | Existing Oracle apps (license included or bring your own license) |
| **Db2** | Existing IBM Db2 workloads |

Supported versions change often. Older engine versions go out of standard support; RDS offers paid **Extended Support** for some, so plan upgrades. Check the docs for current versions.

### Two flavors of Multi-AZ

| | Multi-AZ DB instance | Multi-AZ DB cluster |
|---|---|---|
| Copies | 1 primary + 1 standby | 1 writer + 2 readable standbys |
| Standby readable? | No | Yes (reader endpoint) |
| Failover | Typically 60-120 seconds | Typically around 35 seconds or less |
| Engines | All | MySQL and PostgreSQL |
| Replication | Synchronous | Semi-synchronous, commit when one reader has it |

### First hands-on: create a small PostgreSQL instance and connect

**Cost:** Free-tier eligible on `db.t3.micro` or `db.t4g.micro`, Single-AZ, if your plan covers it. Otherwise a few cents per hour. Delete at the end. Region: **us-east-1** (assumed in all examples).

**Console steps**

1. Open **Console, RDS, Create database**. Choose **Standard create**.
2. Engine: **PostgreSQL**. Template: **Free tier** (or **Sandbox**/**Dev/Test**).
3. Availability: **Single-AZ** (free tier does not cover Multi-AZ).
4. DB instance identifier: `demo-pg`. Master username: `postgres`.
5. Credentials: **Managed in AWS Secrets Manager** (recommended; AWS creates and rotates the password). For a lab you may also choose self-managed.
6. Instance class: `db.t4g.micro` (or `db.t3.micro`). Storage: **gp3, 20 GiB**.
7. Connectivity: your default VPC; **Public access: No**. Create a new security group `demo-pg-sg`.
8. Create database. Wait about 5-10 minutes.

✅ You should see the status turn from `Creating` to **Available** and an **endpoint** like `demo-pg.abc123xyz.us-east-1.rds.amazonaws.com`.

**The same with the CLI**

```bash
aws rds create-db-instance \
    --db-instance-identifier demo-pg \
    --engine postgres \
    --db-instance-class db.t4g.micro \
    --allocated-storage 20 \
    --storage-type gp3 \
    --master-username postgres \
    --manage-master-user-password \
    --no-publicly-accessible \
    --backup-retention-period 7 \
    --storage-encrypted \
    --region us-east-1
```

`--manage-master-user-password` makes RDS store the password in Secrets Manager. If a flag is rejected (classes and versions change), run `aws rds create-db-instance help` and use the Console, which shows only valid options.

```bash
aws rds describe-db-instances --db-instance-identifier demo-pg \
    --query "DBInstances[0].[DBInstanceStatus,Endpoint.Address]" --output text
```

**Connect.** With no public access, you must connect from inside the VPC: an EC2 instance in the same VPC (see [034 EC2](../../04-compute/034-ec2/README.md)) or through [Session Manager port forwarding](../../04-compute/039-ssm-session-manager/README.md). First let the EC2 instance's security group reach the database:

```bash
aws ec2 authorize-security-group-ingress \
    --group-id sg-0dbdbdbdbdbdbdbdb \
    --protocol tcp --port 5432 \
    --source-group sg-0appappappappappa
```

Then on the EC2 instance:

```bash
sudo dnf install -y postgresql16
psql "host=demo-pg.abc123xyz.us-east-1.rds.amazonaws.com port=5432 dbname=postgres user=postgres sslmode=require"
```

```sql
CREATE TABLE books (id SERIAL PRIMARY KEY, title TEXT NOT NULL, price NUMERIC(8,2));
INSERT INTO books (title, price) VALUES ('Learning SQL', 29.99), ('Cloud Basics', 19.50);
SELECT * FROM books;
```

✅ You should see 2 rows.

**What just happened?**

1. RDS launched a managed server in a private subnet, attached an encrypted gp3 volume, installed PostgreSQL and began automated backups.
2. The security group rule allowed only your app's security group to reach port 5432. This is the standard "app tier to DB tier" pattern. See [023 Security groups and NACLs](../../03-networking-vpc/023-security-groups-and-nacls/README.md).
3. Your SQL ran on a real, managed database. The data is on the EBS volume.

> 🔎 **Common first errors**
> - `connection timed out`: security group does not allow your source, or you are outside the VPC and public access is off.
> - `FATAL: password authentication failed`: wrong user or password. With managed passwords, read the secret in Secrets Manager.
> - `FATAL: no pg_hba.conf entry ... no encryption`: the server requires TLS; add `sslmode=require`.
> - `DBSubnetGroupDoesNotCoverEnoughAZs`: the subnet group needs subnets in at least two AZs.

---

## 🟡 Level 2 - Practitioner: using it for real

### Configuration you will meet

| Setting | Options | Guidance |
|---|---|---|
| **Deployment** | Single-AZ, Multi-AZ instance, Multi-AZ cluster | Production: Multi-AZ |
| **Instance class** | Burstable (t), general (m), memory (r, x) | t for dev; m or r for production. Graviton (g suffix) often cheaper |
| **Storage type** | gp3, io1/io2 (Provisioned IOPS) | gp3 by default; io2 for latency-critical heavy I/O |
| **Storage autoscaling** | On/off, max | Turn on. Storage can grow, never shrink |
| **Network** | VPC, subnet group, security groups, public access | Private subnets, public access off |
| **Backups** | Retention 0-35 days, window | At least 7 days. Setting 0 disables backups and PITR |
| **Encryption** | KMS key, at creation only | Always on; you cannot encrypt an existing unencrypted instance directly (snapshot, copy encrypted, restore) |
| **Maintenance window** | Day and hour | Pick a quiet time; defer major upgrades |
| **Auth** | Password, IAM database authentication, Kerberos (some) | Prefer Secrets Manager or IAM auth |
| **Parameter group** | Engine settings | Use a custom group; some parameters need a reboot |
| **Deletion protection** | On/off | On for production |
| **Monitoring** | Enhanced Monitoring, Performance Insights/Database Insights | Turn on for production |
| **Log exports** | Postgres, slow query, error logs to CloudWatch Logs | Enable slow query log |

### Scenario 1: a production-style setup (Multi-AZ, private, encrypted)

```bash
aws rds create-db-subnet-group \
    --db-subnet-group-name prod-db-subnets \
    --db-subnet-group-description "Private DB subnets" \
    --subnet-ids subnet-0aaa1111bbbb2222c subnet-0ddd3333eeee4444f

aws rds create-db-instance \
    --db-instance-identifier prod-orders \
    --engine postgres \
    --db-instance-class db.m7g.large \
    --allocated-storage 100 --max-allocated-storage 500 \
    --storage-type gp3 \
    --master-username dbadmin --manage-master-user-password \
    --multi-az \
    --db-subnet-group-name prod-db-subnets \
    --vpc-security-group-ids sg-0dbdbdbdbdbdbdbdb \
    --no-publicly-accessible \
    --storage-encrypted \
    --backup-retention-period 14 \
    --deletion-protection \
    --enable-performance-insights \
    --enable-cloudwatch-logs-exports postgresql upgrade
```

`--max-allocated-storage 500` turns on storage autoscaling up to 500 GiB. Subnets must be in different AZs. See [022 Subnets, route tables and gateways](../../03-networking-vpc/022-subnets-route-tables-and-gateways/README.md).

### Scenario 2: scale reads with a replica

Reports are slowing down the primary.

```bash
aws rds create-db-instance-read-replica \
    --db-instance-identifier prod-orders-replica1 \
    --source-db-instance-identifier prod-orders \
    --db-instance-class db.m7g.large
```

Point the reporting tool at the replica endpoint. Watch the `ReplicaLag` CloudWatch metric; seconds of lag are normal. A replica can be **promoted** to a standalone instance (a DR tool, or a way to split off a database). Cross-Region replicas give DR and local reads in another geography.

For applications, use a library or proxy to send writes to the primary endpoint and reads to the replica. Never assume a replica sees a write you just made.

### Scenario 3: connection storms and Lambda, use RDS Proxy

A database connection costs memory (PostgreSQL forks a process per connection). 1,000 Lambda functions each opening a connection can overwhelm a small instance. **RDS Proxy** keeps a pool of warm connections and multiplexes thousands of app connections onto a few. It also speeds up failover for your app (the proxy holds client connections and reconnects behind the scenes, cutting failover impact substantially). It requires IAM/Secrets Manager credentials and runs in your VPC. Costs are per vCPU-hour of the DB instance it fronts.

### Scenario 4: safe major-version upgrade with blue/green

A **blue/green deployment** creates a **green** copy of production (kept in sync via logical replication), you upgrade or change parameters on green, test, then **switch over**. Switchover typically takes under a minute. If something is wrong, you keep blue. It is the safest way to do major engine upgrades, schema-affecting parameter changes, and instance changes.

### Scenario 5: point-in-time restore after a mistake

Someone ran `DELETE FROM orders` at 14:07.

```bash
aws rds restore-db-instance-to-point-in-time \
    --source-db-instance-identifier prod-orders \
    --target-db-instance-identifier prod-orders-restored \
    --restore-time 2026-12-15T14:06:00Z
```

This creates a **new** instance at 14:06. You then copy the lost rows back (or switch the app). The original is never overwritten. The restore time must be within your retention window and no later than about five minutes ago (the "latest restorable time").

### Manual snapshots vs automated backups

| | Automated backups | Manual snapshots |
|---|---|---|
| Created | Daily plus logs | When you ask |
| Retention | 1-35 days | Until you delete them |
| Deleted with instance? | Yes (unless you keep them) | No |
| PITR | Yes | No (restore to snapshot time only) |
| Cross-Region/account copy | Via AWS Backup | Yes, copy and share |

Take a final snapshot before deleting a real database. For policy-based, cross-Region and locked backups, see [051 AWS Backup](../051-aws-backup/README.md).

### Integrations

| With | Why |
|---|---|
| **Secrets Manager** | Master password storage and automatic rotation |
| **IAM** | Database authentication with 15-minute tokens (`aws rds generate-db-auth-token`); manage who can create/delete instances. See [014 Roles and STS](../../02-iam-and-identity/014-roles-and-sts/README.md) |
| **KMS** | Encryption at rest |
| **CloudWatch** | Metrics, logs, alarms |
| **EventBridge / SNS** | RDS events (failover, backup, maintenance) |
| **Lambda** | Invoke functions from the database (Aurora and some engines), or connect through RDS Proxy |
| **S3** | Import and export (PostgreSQL and MySQL extensions, snapshot export to Parquet) |
| **DMS** | Migrate in or out. See [058 Database Migration Service](../058-database-migration-service/README.md) |
| **AWS Backup** | Central backup policy |

### Pricing model basics

| What you pay for | Notes |
|---|---|
| **Instance hours** | By class, engine and deployment (Multi-AZ roughly doubles instance cost) |
| **Storage** | Per GB-month; gp3 baseline performance included, extra IOPS/throughput billed; io1/io2 bill provisioned IOPS |
| **Backup storage** | Free up to the size of your provisioned storage within the Region, then per GB-month |
| **Data transfer** | Cross-AZ and cross-Region replication and out to the internet |
| **Licensing** | Included in the price for SQL Server and Oracle (License Included), or bring your own |
| **Extras** | RDS Proxy, Performance Insights beyond 7 days, Enhanced Monitoring, Extended Support |

Free Tier: for new accounts the current Free Tier uses a credit-based model; older accounts had 750 hours per month for 12 months. Free-tier RDS covers Single-AZ micro classes for MySQL, MariaDB, PostgreSQL and SQL Server Express. Always read [aws.amazon.com/rds/free](https://aws.amazon.com/rds/free/) for the current rules. Savings: **Reserved Instances** (1 or 3 years) for steady production.

### Monitoring: the metrics that matter

| CloudWatch metric | Meaning | Worry when |
|---|---|---|
| `CPUUtilization` | CPU used | Sustained over 80% |
| `FreeableMemory` | Free RAM | Close to zero, swapping |
| `FreeStorageSpace` | Disk left | Under 10-20% and autoscaling off |
| `DatabaseConnections` | Open connections | Near `max_connections` |
| `ReadIOPS` / `WriteIOPS`, `DiskQueueDepth` | Disk pressure | Queue depth rising, burst balance low |
| `BurstBalance` (gp2) / CPU credits (t class) | Credit pools for burstable | Falling to zero means throttling |
| `ReplicaLag` | Replica delay | Growing beyond seconds |

Use **Performance Insights** (now part of CloudWatch Database Insights) to see **DB load** broken down by SQL statement and wait event. This is the fastest way to find the one bad query.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| App cannot connect | Security group, subnet routing, DNS, TLS | Check SG source, test with `nc -vz endpoint 5432`, verify TLS mode |
| `too many connections` | Connection leak or no pooling | Add RDS Proxy or a pooler, raise `max_connections` carefully |
| Slow queries after growth | Missing index, bad plan | Use slow query log, `EXPLAIN ANALYZE`, Performance Insights |
| Disk full, instance `storage-full` | Autoscaling off, logs or WAL growing | Increase storage, turn on autoscaling, check replication slots |
| Failover happened | AZ issue or maintenance | Check RDS events; apps must retry and reconnect |
| `Free storage` stuck on replica | Long-running query blocks replay | Terminate the query, tune replica settings |
| Parameter change not applied | Pending reboot status | Reboot at a safe time |
| Burstable instance suddenly slow | CPU credits exhausted | Move to a non-burstable class or enable unlimited mode (extra cost) |

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

1. **Three-tier standard.** Public ALB, private app subnets, private DB subnets, Multi-AZ instance, security group chaining (ALB SG, app SG, DB SG).
2. **Read scaling.** Primary plus one to five replicas behind a reader endpoint or app-level routing. Cache hot reads in [ElastiCache](../056-elasticache-and-memorydb/README.md).
3. **Connection pooling.** RDS Proxy between serverless or containerized apps and the database.
4. **Cross-Region DR.** Cross-Region read replica (promote on disaster) or copied snapshots via AWS Backup. Understand RPO equals replication lag.
5. **Blue/green releases** for upgrades.
6. **Move to Aurora** when you hit read scale, failover time, or storage ceilings. Migrating from RDS PostgreSQL or MySQL to Aurora is supported by creating an Aurora read replica of the RDS instance, then promoting it.

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Single-AZ** | Cheapest | AZ failure means downtime, restore from backup | Dev and test only |
| **Multi-AZ DB instance** | Simple HA, any engine | Standby idle (not readable), failover 1-2 minutes | Standard production |
| **Multi-AZ DB cluster** | Faster failover, readable standbys, lower write latency with local storage options | MySQL/PostgreSQL only, newer, cost of 3 instances | Latency-sensitive HA, read offload |
| **Read replicas** | Read scale, DR across Regions | Async lag, manual promotion | Reporting, global reads |
| **RDS Custom** | OS and DB customization (Oracle, SQL Server) | You own more responsibility | Legacy apps needing OS access |
| **Aurora** | Better HA and scale | Different pricing, some feature differences | Higher scale needs. See [054](../054-aurora/README.md) |
| **EC2 self-managed** | Full control | You own everything | Rare. Unsupported engines or exotic tuning |

### HA, DR and SLA

- The Multi-AZ SLA is published on the RDS SLA page (a monthly uptime percentage with credits when missed). Read it for the current number and the exclusions. Single-AZ instances carry no meaningful HA.
- **Failover triggers:** AZ outage, primary host failure, storage failure, instance type change, OS patching, manual reboot with failover.
- **RPO/RTO summary:**

| Scenario | RPO | RTO |
|---|---|---|
| AZ failure with Multi-AZ | Near zero | About 1-2 min (instance) or under about 35 s (cluster) |
| Accidental data deletion | Seconds to minutes (PITR) | Tens of minutes to hours (restore plus app switch) |
| Region failure with cross-Region replica | Replication lag (seconds to minutes) | Minutes to tens of minutes (promote plus DNS) |
| Region failure with only snapshots | Last copied snapshot | Hours |

- Test failover on purpose: `aws rds reboot-db-instance --db-instance-identifier prod-orders --force-failover`. Verify your app reconnects.

### Security and IAM

- **Network:** private subnets only; DB security group allows only the app security group on the database port. No `0.0.0.0/0`. Deny public accessibility with an SCP or IAM condition where policy requires.
- **Encryption:** at rest (KMS, set at creation), in transit (`rds.force_ssl=1` on PostgreSQL, `require_secure_transport` on MySQL).
- **Credentials:** Secrets Manager with rotation, or IAM database authentication. Never put passwords in code or Git.
- **IAM separation:** engineers with `rds:ModifyDBInstance` are not the same as people with database login. Use tags and IAM conditions to limit who can delete production.
- **Auditing:** pgAudit (PostgreSQL), MariaDB audit plugin, SQL Server Audit, CloudTrail for API calls.
- **Deletion protection** and a **final snapshot** policy. Use SCPs ([016](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)) to block disabling backups or deleting production instances.
- **Patching:** keep minor version auto-upgrade on; plan majors with blue/green.

### Networking

- Subnet group spans at least two AZs; instances get private IPs. Connectivity from other VPCs: [peering](../../03-networking-vpc/028-vpc-peering/README.md) or [Transit Gateway](../../03-networking-vpc/029-transit-gateway/README.md); from on-premises via VPN or Direct Connect.
- Cross-AZ traffic between app and DB costs a small per-GB fee and adds sub-millisecond latency. It is usually worth it for HA.
- Use the **endpoint DNS name**, never an IP. IPs change on failover.
- DNS caching: set low TTLs or ensure your driver re-resolves after failover (JVM defaults can cache forever; set the networkaddress cache TTL).

### Cost levers

| Lever | Effect |
|---|---|
| Reserved Instances (1 or 3 year) | Large discount for steady load |
| Graviton classes | Often 10-20% cheaper at similar performance (test your workload) |
| Right-size from CloudWatch | Many databases are oversized |
| gp3 instead of io1 where possible | Cheaper IOPS |
| Stop dev instances (can be stopped up to 7 days at a time, then restarted automatically) | No instance charge while stopped, storage still billed |
| Fewer, bigger replicas vs many small | Depends on workload |
| Delete old manual snapshots | Snapshots bill per GB forever |
| Aurora Serverless v2 for spiky dev/test | See [054](../054-aurora/README.md) |
| Avoid Extended Support fees by upgrading engines | Significant per-vCPU-hour cost |

### Quotas and limits (examples, verify current values)

- Max storage per instance is up to 64 TiB for most engines (SQL Server 16 TiB; check each engine).
- Up to 15 read replicas for MySQL, MariaDB and PostgreSQL; Oracle and SQL Server have fewer or different options.
- Backup retention 0 to 35 days.
- DB instances per Region default quota is 40; adjust via Service Quotas ([010](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md)).
- Engine limits such as `max_connections` depend on instance memory.

### When NOT to use RDS

- You need more than one writer or very high write throughput: Aurora, DynamoDB or sharding.
- Millisecond failover or near-zero maintenance impact: Aurora with RDS Proxy, or distributed SQL.
- Key-value access at massive scale: [DynamoDB](../055-dynamodb/README.md).
- Heavy analytics: Redshift or Athena.
- Engine features that need OS access (use RDS Custom or EC2).
- Truly tiny, rarely used databases where a serverless option is cheaper.

### Alternatives and other clouds

| | AWS | Google Cloud | Azure |
|---|---|---|---|
| Managed relational | RDS | Cloud SQL | Azure Database for PostgreSQL/MySQL, Azure SQL Database |
| Cloud-native | Aurora | AlloyDB | Azure SQL Hyperscale |
| Proxy | RDS Proxy | Cloud SQL Auth Proxy / managed pooling | Built-in pooling options |

### Anti-patterns

- Public instance with a password-only login open to the world.
- Single-AZ production.
- Backup retention 0 "to save money".
- Never testing a restore or failover.
- `max_connections` raised blindly instead of fixing connection use.
- Putting analytics queries on the writer.
- Using a replica for reads that need to see just-written data.
- Ignoring engine end-of-support dates until Extended Support charges appear.
- Hard-coding the instance IP.

---

## 🌍 Real-world example

**A B2B invoicing SaaS** has 800 customers, a 180 GB PostgreSQL database, 400 queries per second at peak (90% reads), and an RPO of 5 minutes and RTO of 30 minutes.

**Design**

- RDS PostgreSQL, `db.r7g.xlarge`, **Multi-AZ instance**, gp3 300 GiB with autoscaling to 600 GiB, private subnets, KMS encryption, 14-day PITR.
- One **read replica** in the same Region for dashboards and exports.
- **RDS Proxy** because the app runs on ECS tasks that scale from 10 to 80.
- A **cross-Region read replica** in us-west-2 for DR (replication lag usually seconds, within the 5-minute RPO).
- AWS Backup copies daily snapshots to a separate backup account.
- Reserved Instance for the primary (1 year), saving about a third (check current rates).

```mermaid
flowchart LR
    ECS["ECS tasks 10-80"] --> PX["RDS Proxy"]
    PX --> W["Primary Multi-AZ<br/>us-east-1"]
    W --> SB["Standby AZ b"]
    W -.-> R1["Read replica<br/>dashboards"]
    W -.-> R2["Cross-Region replica<br/>us-west-2 DR"]
    W --> BK["Backups to backup account"]
```

**Numbers:** 400 qps is small for this class. CPU averages 25%, peak 55%. Monthly cost: instance Multi-AZ (2x the single price) plus one replica plus one cross-Region replica is about 4 instance-equivalents. The team compares with Aurora and decides to stay on RDS until read load triples.

**Reasoning:** the SaaS accepts a one to two minute failover. Proxy hides the reconnect from most requests. A regional disaster means promoting the replica (about 10 minutes including DNS), well inside the 30-minute RTO. Quarterly drills confirm it.

---

## 🧹 Clean up

Replace names with yours.

```bash
# delete the lab instance, no final snapshot (lab only; real data needs a final snapshot)
aws rds modify-db-instance --db-instance-identifier demo-pg --no-deletion-protection --apply-immediately
aws rds delete-db-instance --db-instance-identifier demo-pg --skip-final-snapshot --delete-automated-backups

# remove extras if you created them
aws rds delete-db-instance --db-instance-identifier prod-orders-replica1 --skip-final-snapshot
aws rds delete-db-subnet-group --db-subnet-group-name prod-db-subnets

# list leftover snapshots and the managed secret
aws rds describe-db-snapshots --snapshot-type manual --query "DBSnapshots[].DBSnapshotIdentifier"
```

Also stop or terminate the test EC2 instance, and remove the temporary security group rules. In a real system, always keep a final snapshot.

---

## ⚠️ Common mistakes

1. **Public accessibility turned on** with a weak password.
2. **Single-AZ in production.**
3. **Retention set to 0**, losing PITR.
4. **Thinking Multi-AZ standby is a read replica** (for the instance type it is not readable).
5. **Reading from a replica right after a write.**
6. **Hard-coding the IP address** instead of the endpoint name.
7. **Not setting a maintenance window** or ignoring pending maintenance.
8. **Letting storage fill** because autoscaling is off.
9. **Forgetting to delete the instance after the lab** (it bills hourly).
10. **Trying to shrink storage.** Not possible; you migrate to a new instance instead.

---

## ✅ Check yourself

**Beginner**

1. What do you manage in RDS, and what does AWS manage?
2. What is the difference between Multi-AZ and a read replica?
3. How do you restore to 14:06 yesterday?

<details><summary>Answers</summary>

1. You manage schema, queries, indexes, parameters, access and sizing. AWS manages hardware, OS, patching, backups, failover mechanics and monitoring infrastructure.
2. Multi-AZ is for high availability, with synchronous replication and automatic failover (the standby is not readable for the instance type). A read replica is for read scaling and DR, with asynchronous replication and manual promotion.
3. Use point-in-time restore. It creates a new instance at that time from the backup plus logs.
</details>

**Architect**

4. Your RPO is 1 minute across Regions for a MySQL app. Is an RDS cross-Region read replica enough?
5. Your lambda-based app exhausts DB connections. What do you change?

<details><summary>Answers</summary>

4. Probably not guaranteed: replica lag is asynchronous and varies. Consider Aurora Global Database (typically sub-second replication) or a design with an application-level durable log. Always measure lag and test promotion.
5. Add RDS Proxy (or a pooling layer), reuse connections outside the Lambda handler, limit concurrency, and consider moving to a serverless-friendly store.
</details>

---

## 🎤 Interview questions

1. **Explain what happens during a Multi-AZ failover.**
<details><summary>Answer</summary>RDS detects the failure, promotes the standby, and updates the endpoint DNS to point to it. Connections break and the app must reconnect. Typically 1-2 minutes for the instance type, no committed data lost because replication was synchronous.</details>

2. **Multi-AZ DB instance vs Multi-AZ DB cluster?**
<details><summary>Answer</summary>Instance: one non-readable standby, any engine, slower failover. Cluster: two readable standbys, MySQL/PostgreSQL only, faster failover and read offload.</details>

3. **How do you upgrade a major version with minimal risk?**
<details><summary>Answer</summary>Use a blue/green deployment: upgrade the green copy, test, switch over in about a minute, and keep blue for rollback. Take a snapshot first.</details>

4. **When would you choose Aurora over RDS?**
<details><summary>Answer</summary>When you need faster failover, up to 15 low-lag replicas, auto-growing shared storage, serverless capacity or a global database.</details>

5. **How do you secure an RDS instance?**
<details><summary>Answer</summary>Private subnets, security group chaining, encryption at rest and in transit, Secrets Manager or IAM auth, least privilege IAM, audit logging, deletion protection and SCP guardrails.</details>

6. **How do you stop a connection storm?**
<details><summary>Answer</summary>RDS Proxy or a pooler, connection reuse in the app, limits on concurrency, and sizing `max_connections` appropriately.</details>

---

## 📚 Official docs

- [What is Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
- [Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [Amazon RDS pricing](https://aws.amazon.com/rds/pricing/)
- [Amazon RDS Free Tier](https://aws.amazon.com/rds/free/)
- [AWS CLI: rds](https://docs.aws.amazon.com/cli/latest/reference/rds/index.html)

---

## 🔗 Related topics

- Previous: [052 Choosing a database](../052-choosing-a-database/README.md)
- Next: [054 Aurora](../054-aurora/README.md)
- Related: [037 EBS volumes](../../04-compute/037-ebs-volumes/README.md), [023 Security groups and NACLs](../../03-networking-vpc/023-security-groups-and-nacls/README.md), [051 AWS Backup](../051-aws-backup/README.md), [058 Database Migration Service](../058-database-migration-service/README.md)
