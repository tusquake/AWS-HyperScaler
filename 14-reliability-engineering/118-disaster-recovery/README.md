# 118. Disaster Recovery on AWS

> Disaster recovery (DR) is your plan and setup to get a workload running again after a big failure, using four strategies from cheap backups to full multi-Region active/active, chosen by RTO and RPO.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** Free to read. The optional lab copies a tiny S3 object across Regions (a few cents). Delete after.

## 🧠 In plain English (real-world analogy)

You run a **bakery** in one city. A fire could destroy it. What do you do?

1. **Backup and restore:** you keep the recipes in a safe in another town. After a fire you rent a kitchen, buy ovens, and start over. Cheap, but you reopen in days.
2. **Pilot light:** in another town you keep a small rented kitchen with the **gas pilot light on**. Ovens are off but fittings exist. Turn them on and scale up in hours.
3. **Warm standby:** a **small, working** second bakery runs every day at 20 percent capacity. After a fire you hire staff and scale up in minutes.
4. **Multi-site active/active:** **two full bakeries** serve customers all the time. If one burns, the other keeps going with almost no pause. Most expensive.

| Analogy | AWS DR strategy |
|---|---|
| Recipes in a safe | Backup and restore (AWS Backup, S3 replication, snapshots) |
| Pilot light on | Pilot light (data replicated, compute off) |
| Small working bakery | Warm standby (scaled-down full copy) |
| Two full bakeries | Multi-site active/active |

**Where the analogy breaks:** a bakery fire is obvious. In IT, a "disaster" can be silent: a bad deploy, a deleted table, a ransomware attack, or a Regional service impairment. Copies that replicate instantly will also replicate the damage.

## 🤔 Why does this exist?

- Single data centres (and single AZs, and sometimes single Regions) can fail: power, floods, network cuts, a big software bug.
- Humans delete things. Attackers encrypt things.
- Regulations often require a tested recovery capability.
- High availability (HA) handles small failures automatically (one server, one AZ). DR handles **large** ones (a Region, an account, data corruption). They are different tools.

## ⚡ In one minute

- **RTO (Recovery Time Objective):** how long you can be down. **RPO (Recovery Point Objective):** how much data you can lose, measured in time.
- Four AWS strategies, from cheap and slow to costly and fast: **backup and restore, pilot light, warm standby, multi-site active/active**.
- Choose by RTO and RPO and by cost, not by what sounds modern.
- Within one Region, multiple AZs already protect against a data centre loss. DR planning is mainly about **Region loss, data corruption, account compromise and human error**.
- **Everything must be code** (CloudFormation, CDK, Terraform), so the recovery site can be built quickly and the same way every time.
- **A DR plan you have never tested is a hope, not a plan.**
- Prefer **data plane** actions (like Route 53 health checks) to **control plane** actions (like creating resources) during a real disaster, because data planes are designed for higher availability.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| DR | Disaster recovery. |
| HA | High availability: staying up through small failures automatically. |
| RTO | Maximum acceptable downtime. |
| RPO | Maximum acceptable data loss, as a time window. |
| Failover | Switching traffic to the recovery site. |
| Failback | Returning to the original site after it recovers. |
| Pilot light | Minimal always-on core (data) with compute switched off. |
| Warm standby | Scaled-down but running full environment. |
| Active/active | Multiple Regions serve live traffic at the same time. |
| Control plane | APIs that create or change resources (e.g. RunInstances). |
| Data plane | APIs and systems that do the real work (e.g. serving a DNS answer). |
| Point-in-time recovery (PITR) | Restore data to an exact moment. |
| Immutable backup | A backup that cannot be changed or deleted (Backup Vault Lock, S3 Object Lock). |
| Game day | A planned practice of a failure and recovery. |

## 🟢 Level 1 - Beginner: the basics

### RTO and RPO in pictures

```mermaid
flowchart LR
    A[Last good copy] -->|RPO: data lost between here and disaster| B[Disaster]
    B -->|RTO: time to be back up| C[Service restored]
```

Example: backups every hour, disaster at 10:45, last backup 10:00.

- Data lost: 45 minutes. Your RPO is at best 1 hour (the backup interval).
- If it takes 3 hours to rebuild and restore, your RTO is about 3 hours.

Ask the business: "How many minutes of orders can we lose? How many hours can we be down?" Then price the answer. People say "zero and zero" until they see the bill.

### The four strategies

```mermaid
flowchart TD
    subgraph BR[Backup and restore]
        B1[Backups copied to another Region]
    end
    subgraph PL[Pilot light]
        P1[Data replicated live]
        P2[Servers off]
    end
    subgraph WS[Warm standby]
        W1[Data replicated live]
        W2[Small fleet running]
    end
    subgraph AA[Active active]
        A1[Region A serves traffic]
        A2[Region B serves traffic]
    end
```

| Strategy | RTO | RPO | Cost | How it works |
|---|---|---|---|---|
| Backup and restore | Hours or more | Hours (backup interval) | $ | Copy backups and code to another Region. Rebuild from IaC and restore data after disaster. |
| Pilot light | Tens of minutes to hours | Minutes or less (continuous replication) | $$ | Databases replicate continuously. App servers exist as code or switched-off templates. Start and scale after disaster. |
| Warm standby | Minutes | Seconds to minutes | $$$ | A scaled-down full copy runs and can take traffic immediately. Scale up on failover. |
| Multi-site active/active | Near zero | Near zero (async replication) | $$$$ | Every Region serves users. Loss of one Region shifts traffic to the others. |

The AWS whitepaper presents these four. Numbers above are typical bands, not promises; your actual RTO and RPO come from testing.

### What is already protected by default?

- **S3** keeps data in at least 3 AZs in one Region (for Standard classes). That does not protect against Region loss or deletion.
- **Multi-AZ RDS / Aurora** survive an AZ failure with automatic failover. Not a Region loss.
- **EBS** is replicated inside one AZ only. If the AZ is lost, the volume may be unavailable. Snapshots are stored in S3 (regional).

So a "backup in the same Region" is not DR for a Region-wide event.

### Small lab: copy a backup to another Region

Cost: pennies. Source Region us-east-1, DR Region us-west-2. All names are fake.

**Console steps**

1. S3 > Create bucket `my-bucket-123-src` in us-east-1 and `my-bucket-123-dr` in us-west-2. Turn on **Versioning** on both.
2. On the source bucket: Management > Replication rules > Create rule. Apply to all objects. Destination: `my-bucket-123-dr`. Let the console create the IAM role.
3. Upload a small file to the source bucket.

**CLI equivalent for the upload and check**

```bash
aws s3api put-bucket-versioning --bucket my-bucket-123-src \
  --versioning-configuration Status=Enabled --region us-east-1
aws s3api put-bucket-versioning --bucket my-bucket-123-dr \
  --versioning-configuration Status=Enabled --region us-west-2
echo "hello dr" > note.txt
aws s3 cp note.txt s3://my-bucket-123-src/note.txt --region us-east-1
aws s3api head-object --bucket my-bucket-123-dr --key note.txt --region us-west-2
```

Replication rules need a role and a configuration file; the Console is simpler for a first time. See [048-s3-replication-and-performance](../../05-storage-and-databases/048-s3-replication-and-performance/README.md).

✅ You should see: after a short delay (usually seconds to minutes, unless you use Replication Time Control) the `head-object` call returns metadata, and for the source object `ReplicationStatus` shows `COMPLETED`.

**What just happened?** S3 copied the new object asynchronously to the other Region. This is continuous data replication, one building block of DR. It does not copy deletes by default and it is not a point-in-time backup, so you still want versioning and backups.

## 🟡 Level 2 - Practitioner: using it for real

### Data replication options by service

| Service | DR feature | Notes |
|---|---|---|
| S3 | Cross-Region Replication (CRR), S3 RTC for a time target | Needs versioning. Replicates new objects; use Batch Replication for existing ones. |
| RDS (MySQL, PostgreSQL, etc.) | Cross-Region read replica, cross-Region automated backups, snapshot copy | Promote replica on failover (a few minutes, not automatic). |
| Aurora | **Global Database** | Storage-level replication, typical lag under a second, promote a secondary Region in about a minute or less per AWS docs. Check limits on secondaries. |
| DynamoDB | **Global Tables**, PITR, on-demand backups | Multi-Region, multi-writer, last-writer-wins. |
| ElastiCache | Global Datastore | For supported engines. Check docs. |
| EBS / EC2 | Snapshots copied cross-Region, AMI copy, **AWS Elastic Disaster Recovery (DRS)** | DRS uses block-level continuous replication with a pilot light style staging area. |
| EFS | Replication to another Region, AWS Backup | Set the replication configuration. |
| Redshift | Cross-Region snapshot copy | Check the current options for Multi-AZ. |
| Containers | ECR cross-Region replication | Images must exist in the DR Region. |
| Secrets and keys | Secrets Manager multi-Region replicas, KMS multi-Region keys | Needed to decrypt data after failover ([096](../../11-security/096-kms/README.md), [097](../../11-security/097-secrets-manager-and-parameter-store/README.md)). |

### Traffic management for failover

| Tool | How it fails over | Plane |
|---|---|---|
| Route 53 health checks + failover routing | Automatic DNS switch when health check fails | Data plane (highly reliable) |
| **Application Recovery Controller (ARC)** routing controls | Manual or scripted on/off "switches" that drive Route 53 health checks | Data plane |
| ARC **zonal shift** and **autoshift** | Move traffic away from an impaired AZ for supported load balancers and resources | Within a Region |
| ARC **Region switch** | Orchestrated plans for multi-Region application recovery (check current docs for support) | Plans |
| Global Accelerator | Fixed anycast IPs, health-based routing, traffic dials | Dial change is a control plane call |
| CloudFront origin groups | Per-request failover to a second origin | Edge |

Why DNS TTL matters: if your record has a 300 second TTL, some users keep the old IP for up to 5 minutes after you switch. Lower TTLs for failover records (60 seconds is common). See [025-route53](../../03-networking-vpc/025-route53/README.md).

Automatic failover is risky: a false alarm causes a needless failover, and failing back can be painful. Many teams use automated detection with a **human decision** and a one-button, scripted failover.

### Mini scenario 1: backup and restore for a small app

App: one EC2 web server plus an RDS PostgreSQL database. RPO 24 hours, RTO 8 hours is acceptable.

1. Use AWS Backup ([051-aws-backup](../../05-storage-and-databases/051-aws-backup/README.md)) with a daily plan, a copy action to us-west-2, and retention 35 days.
2. Keep the infrastructure as CloudFormation or Terraform in git.
3. Copy the AMI or use an image pipeline so the image exists in the DR Region.
4. Write a runbook: deploy the stack in us-west-2, restore the RDS snapshot, update DNS.
5. Practice twice a year and time it.

### Mini scenario 2: pilot light with Aurora Global Database

```mermaid
flowchart LR
    U[Users] --> R53[Route 53 failover]
    R53 --> ALB1[ALB us-east-1]
    ALB1 --> APP1[ECS service running]
    APP1 --> A1[(Aurora primary)]
    A1 -->|storage replication| A2[(Aurora secondary us-west-2)]
    R53 -.-> ALB2[ALB us-west-2]
    ALB2 -.-> APP2[ECS service desired count 0]
    APP2 -.-> A2
```

- Aurora Global Database copies data continuously (RPO is typically seconds).
- The ECS service in the DR Region exists with `desiredCount` 0 (switched off). Failover steps: promote secondary (the managed failover or switchover options are documented for Aurora Global Database), scale ECS up, flip Route 53.
- Because scaling is a control plane action, pre-check Service Quotas in the DR Region so you can really reach production capacity ([010](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md)).

### Mini scenario 3: protect against ransomware and deletion

Replication copies bad changes too. Add **immutable, isolated backups**:

- AWS Backup **Vault Lock** (compliance or governance mode) so backups cannot be deleted early.
- Copy backups to a **separate account** (a "logically air-gapped" or isolated vault) so a stolen admin role in the workload account cannot erase them.
- S3 Object Lock plus versioning for critical buckets.
- Test restores into a clean account.

See [120-resilience-hub-and-backup-strategy](../120-resilience-hub-and-backup-strategy/README.md).

### Pricing basics

You pay for the pieces you keep running:

| Strategy | Main costs |
|---|---|
| Backup and restore | Backup storage, cross-Region copy and transfer |
| Pilot light | Above plus always-on DB replicas, replication transfer, small staging resources |
| Warm standby | Above plus a running scaled-down fleet, NAT, load balancer |
| Active/active | Roughly the cost of full copies, plus global data replication and complexity |

Cross-Region data transfer is billed per GB. Check the pricing pages for each service. Elastic Disaster Recovery charges per source server per hour plus staging storage and compute; check the current price.

### Monitoring and testing

- Alarm on replication lag (`AuroraGlobalDBReplicationLag`, S3 replication metrics, DynamoDB `ReplicationLatency`).
- Alarm on failed backup jobs in AWS Backup (EventBridge events).
- **Test restores** on a schedule. A backup you never restored may be unusable.
- Run **game days**, including failback. Record the actual RTO and RPO.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| S3 replication not working | Versioning off, role missing permissions, KMS-encrypted objects without key access | Enable versioning, fix role, add KMS permissions on both keys |
| Restored DB cannot be decrypted | KMS key exists only in the source Region | Use a multi-Region key or a key in the DR Region |
| Failover scale-up fails | Service quota too low in DR Region, capacity shortage | Raise quotas ahead, use On-Demand Capacity Reservations for critical capacity |
| Users still hit the old Region | Long DNS TTL or clients caching | Lower TTL, use Global Accelerator |
| DR environment missing a config | Manual changes in primary not replicated | Everything as code, drift detection ([093-aws-config](../../10-observability/093-aws-config/README.md)) |
| Failover works, failback hard | Data diverged, no plan | Plan failback as a separate runbook and test it |

## 🔴 Level 3 - Architect: designing with it

### Choosing a strategy

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Backup and restore | Cheapest, simple | Slow, restore may be untested | Non-critical systems, dev/test, RTO of hours to a day |
| Pilot light | Low cost, fast data recovery | Compute must be started, scale-up depends on quotas and capacity | RTO tens of minutes to a couple of hours |
| Warm standby | Fast, can test continuously with real traffic slices | Pays for a second fleet, config drift risk | Business-critical, RTO of minutes |
| Active/active | Lowest RTO and RPO | Highest cost and complexity, data conflict design | Revenue-critical, global, near-zero RTO |
| Multi-AZ only | Simple, covers a data centre loss | No Region protection | Most systems whose risk tolerance accepts a rare Region event |
| Elastic Disaster Recovery | Works for on-prem, other clouds and EC2 servers, low steady cost | Server-level only, not for managed DBs like RDS | Lift-and-shift servers needing DR |

Tier your applications (for example Tier 0 to Tier 3) and assign a strategy to each. Do not use one expensive pattern for everything.

### Data design for multi-Region

Three common write patterns (from the AWS whitepaper):

- **Write global:** one primary Region takes writes. Easiest. Failover needs promotion (Aurora Global Database fits).
- **Write local:** write in the nearest Region (DynamoDB global tables). Needs conflict handling; DynamoDB uses last-writer-wins.
- **Write partitioned:** each key or customer belongs to one home Region. Avoids conflicts, needs routing logic.

Async replication means a small non-zero RPO. If you truly need RPO zero you need synchronous replication across distance, which costs latency and is rarely offered as a managed feature across Regions.

### Static stability and control plane dependence

During a Regional impairment, control plane APIs can be slow or throttled. Strong DR designs are **statically stable**: the recovery capacity is already running (warm or hot standby), and failover only changes routing via data plane features. Pilot light depends on starting resources and auto scaling, which are control plane actions. That is a trade-off you must accept knowingly.

### HA, DR and SLA math

- Multi-AZ gives high availability within a Region. Two Regions in active/active can in theory reach higher availability than either, but shared dependencies (global IAM, DNS provider, your own deploy pipeline) limit the real figure.
- Define RTO and RPO per application in writing and link them to your SLOs ([116](../116-sli-slo-sla-and-error-budgets/README.md)).
- Tools such as AWS Resilience Hub can evaluate whether your architecture is likely to meet the targets ([120](../120-resilience-hub-and-backup-strategy/README.md)).

### Security and IAM

- Use a separate AWS account for the DR Region or for backups (AWS recommends a different account for isolation in the whitepaper). See [128-landing-zone-and-multi-account-strategy](../../16-architecture-and-migration/128-landing-zone-and-multi-account-strategy/README.md).
- Keep break-glass access that works even if your identity provider or IAM Identity Center home Region is impaired. IAM Identity Center is Regional; plan for it. Test it.
- Replicate KMS keys (multi-Region keys) and secrets with care for who can use them.
- Protect backups with Vault Lock and restricted delete permissions (SCPs, [016](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)).
- Make sure the DR copy has the same security controls (encryption, logging, WAF), not weaker ones.

### Networking

- Pre-build the DR VPC with non-overlapping CIDRs if you will ever connect Regions ([021-vpc](../../03-networking-vpc/021-vpc/README.md), [029-transit-gateway](../../03-networking-vpc/029-transit-gateway/README.md) inter-Region peering).
- Pre-create VPN or Direct Connect paths to the DR Region for hybrid workloads ([032-direct-connect](../../03-networking-vpc/032-direct-connect/README.md)).
- Pre-issue ACM certificates in the DR Region (they are Regional, except CloudFront which uses us-east-1) ([098](../../11-security/098-acm-certificates/README.md)).

### Cost levers

1. Tier workloads; do not give everything warm standby.
2. Use lifecycle rules and cheaper storage classes for backups.
3. Keep DR compute minimal and use Savings Plans only for always-on parts ([106](../../12-cost-management/106-savings-plans-and-reserved-instances/README.md)).
4. Use On-Demand Capacity Reservations only for tier 0 where capacity risk is unacceptable (they cost money while idle).
5. Replicate only what you need (not dev data).
6. Delete test failover environments after game days.

### Quotas and limits

- Service quotas are per Region. The DR Region must have the same quotas as production. Check EC2 vCPU, EIPs, load balancers, RDS instances, Lambda concurrency and so on.
- Aurora Global Database has a limit on the number of secondary Regions (documented as up to 5 secondary Regions; verify current number). S3 bi-directional replication numbers, DynamoDB global table Region availability, and EBS snapshot copy concurrency also have limits. Check each service's docs.

### When NOT to over-invest

- Dev, test and rebuildable data (cache, derived data). Rebuild from the source instead.
- Apps whose business impact of a Region outage is lower than the DR cost. Accept the risk and document it.

### Alternatives and equivalents

| Concept | AWS | GCP | Azure |
|---|---|---|---|
| Server DR | Elastic Disaster Recovery | Backup and DR Service, Migrate to VMs | Azure Site Recovery |
| Managed backup | AWS Backup | Backup and DR | Azure Backup |
| Global database | Aurora Global DB, DynamoDB Global Tables | Spanner multi-region, AlloyDB cross-region replicas | Cosmos DB multi-region, SQL failover groups |
| Global traffic | Route 53, Global Accelerator | Cloud DNS, global load balancer | Traffic Manager, Front Door |
| Failover control | Application Recovery Controller | (manual/Traffic Director patterns) | (Traffic Manager manual) |

### Anti-patterns

- "We have backups" with no tested restore.
- Backups in the same account and Region as production only.
- DR runbook stored only in the failed Region.
- Manual console setup in production, so DR cannot be rebuilt.
- Relying on auto scaling or new instance launches as the only recovery path when capacity may be tight.
- Treating replication as backup.
- Declaring RTO 5 minutes and never rehearsing.
- Forgetting external dependencies (SaaS, DNS, identity, CI/CD) in the plan.

## 🌍 Real-world example

**Story:** An insurance company runs a claims portal in us-east-1. Business says: RTO 30 minutes, RPO 5 minutes for claims data; RTO 24 hours for reporting.

Design (tiered):

```mermaid
flowchart TD
    subgraph E[us-east-1 primary]
        A1[ALB and ECS] --> D1[(Aurora primary)]
    end
    subgraph W[us-west-2 DR]
        A2[ALB and ECS at 20 percent] --> D2[(Aurora secondary)]
    end
    D1 -->|Global Database| D2
    DNS[Route 53 plus ARC routing control] --> A1
    DNS -.-> A2
    S3E[(S3 documents)] -->|CRR with RTC| S3W[(S3 replica)]
    BK[(AWS Backup vault in separate account)]
    D1 -.-> BK
```

- Claims portal: **warm standby**. Aurora Global Database lag is usually under a second, so RPO is far under 5 minutes. ECS runs at about 20 percent in us-west-2, ready to scale to 100 percent.
- Documents: S3 CRR with replication time control for a time-bound replication target.
- Reporting: **backup and restore** only, using AWS Backup copies in an isolated account; rebuilt from CloudFormation in under a day.
- Failover steps: IC declares DR, run the failover script: promote the Aurora secondary, scale ECS desired count from 6 to 30, flip the ARC routing control. The last game day measured 18 minutes end to end, within the 30 minute target.
- Cost: the warm standby adds about 35 percent to the claims platform cost, while backup-only for reporting adds under 5 percent. Business accepted this after seeing the quote, which is the point of RTO/RPO conversations.
- Surprise found in the game day: the DR Region's EC2 vCPU quota was too low to scale to 30 tasks' worth of hosts. They raised it in advance.

## 🧹 Clean up

Empty and delete the lab buckets, and remove the replication rule:

```bash
aws s3 rm s3://my-bucket-123-src --recursive --region us-east-1
aws s3 rm s3://my-bucket-123-dr --recursive --region us-west-2
aws s3 rb s3://my-bucket-123-src --region us-east-1
aws s3 rb s3://my-bucket-123-dr --region us-west-2
```

Versioned buckets keep old versions and delete markers; if `rb` fails, empty the version history from the Console (Empty bucket) first. Also delete the IAM replication role the Console created, and any Aurora, AWS Backup or Elastic Disaster Recovery resources you experimented with.

## ⚠️ Common mistakes

1. Confusing HA with DR.
2. Never testing a restore or failover.
3. Replicating corruption and deletions instantly, with no point-in-time backup.
4. Forgetting KMS keys, secrets, certificates and quotas in the DR Region.
5. Long DNS TTLs.
6. Backups only in the production account.
7. Choosing RTO and RPO without business input or cost numbers.
8. No failback plan.

## ✅ Check yourself

**Beginner**

1. What do RTO and RPO measure?
2. Name the four DR strategies in AWS's model from cheapest to most expensive.
3. Why is a multi-AZ database not a full DR plan?

**Architect**

4. Why prefer data plane operations during failover?
5. How do you protect backups from ransomware if an admin role is stolen?

<details>
<summary>Answers</summary>

1. RTO is how long you can be down. RPO is how much data (in time) you can lose.
2. Backup and restore, pilot light, warm standby, multi-site active/active.
3. It protects against AZ failure only. A Region-wide event, deletion or corruption still hurts.
4. Data planes are designed for higher availability than control planes, which may be throttled or impaired in a disaster.
5. Immutable backups with Vault Lock, copies in a separate isolated account, restricted delete permissions and tested restores.
</details>

## 🎤 Interview questions

<details>
<summary>1. A client wants RTO 15 minutes and RPO 1 minute for a database-backed app. What do you propose?</summary>
Warm standby (or hot standby) in a second Region, Aurora Global Database or DynamoDB global tables, Route 53 or ARC for failover, tested game days. Confirm cost and that dependencies and quotas support it.
</details>

<details>
<summary>2. Difference between pilot light and warm standby?</summary>
Pilot light cannot serve requests until compute is started and scaled. Warm standby already runs a scaled-down working copy that can take traffic at once.
</details>

<details>
<summary>3. How would you protect against accidental deletion in a replicated setup?</summary>
Versioning, point-in-time recovery, AWS Backup with retention and Vault Lock, delete marker handling, MFA delete or Object Lock, plus restricted IAM.
</details>

<details>
<summary>4. What is AWS Elastic Disaster Recovery?</summary>
A service that continuously replicates servers (on-prem, other clouds or EC2) at block level to a low-cost staging area in AWS and launches recovery instances on demand. It follows the pilot light idea.
</details>

<details>
<summary>5. How do you validate a DR plan?</summary>
Regular game days, restore tests, measured RTO and RPO, quota checks in the DR Region, drift detection, and updating runbooks after each test.
</details>

## 📚 Official docs

- [Disaster recovery options in the cloud (whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)
- [AWS Resilience Hub: What is it?](https://docs.aws.amazon.com/resilience-hub/latest/userguide/what-is.html)
- [AWS Elastic Disaster Recovery](https://docs.aws.amazon.com/drs/latest/userguide/what-is-drs.html)
- [Application Recovery Controller](https://docs.aws.amazon.com/r53recovery/latest/dg/what-is-route53-recovery.html)

## 🔗 Related topics

- Previous: [117-incident-management](../117-incident-management/README.md)
- Next: [119-chaos-engineering-with-fis](../119-chaos-engineering-with-fis/README.md)
- Related: [051-aws-backup](../../05-storage-and-databases/051-aws-backup/README.md), [054-aurora](../../05-storage-and-databases/054-aurora/README.md), [025-route53](../../03-networking-vpc/025-route53/README.md), [129-high-availability-and-multi-region](../../16-architecture-and-migration/129-high-availability-and-multi-region/README.md)
