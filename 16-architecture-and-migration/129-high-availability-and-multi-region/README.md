# 129. High Availability and Multi-Region

> How to keep an AWS system running through failures: spread across Availability Zones for high availability, and across Regions when you must survive a whole-Region problem. Includes the trade-offs and costs.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free to read; a small two-AZ lab costs cents to a few dollars (delete afterwards). Multi-Region labs cost more

---

## 🧠 In plain English (real-world analogy)

Think of **a hospital's power supply**. One generator in the basement is a risk. So the hospital has two generators in separate rooms (survive a room fire), plus a contract for a mobile generator from another city (survive a regional blackout). Each extra layer costs more, and you only buy as much as the hospital needs for its most critical wards.

| Hospital analogy | AWS term |
|---|---|
| Two generators in different rooms | **Multi-AZ** high availability |
| Mobile generator from another city | **Multi-Region** disaster recovery |
| Automatic switch that moves the load | **Failover** (health checks, DNS, load balancers) |
| How long the ward can be dark | **RTO** (recovery time objective) |
| How many hours of patient notes you can lose | **RPO** (recovery point objective) |
| Practising a blackout drill | **Game day / failover test** |

> 💡 **Where the analogy breaks:** power is simple to share. Data must be copied between sites, and copying takes time. That delay is why zero data loss across continents is hard and costly.

---

## 🤔 Why does this exist?

- **Things fail:** disks, servers, networks, whole data centres, bad deploys, and occasionally a Region-wide service event.
- **Downtime costs money and trust.** A shopping site might lose thousands of dollars a minute.
- **Customers expect always-on.** Contracts and SLAs state availability targets.
- **AWS builds the pieces,** but **you** must use them correctly. A single instance in a single AZ is not highly available by default.
- **Some industries require** geographic redundancy or tested recovery.

---

## ⚡ In one minute

- **HA** = survive component and AZ failures automatically, within one Region (use **at least 2 AZs**, ideally 3 for quorum systems).
- **DR / multi-Region** = survive an entire Region becoming unavailable, with a defined **RTO** and **RPO**.
- Four DR strategies, cheapest to most robust: **Backup and restore, Pilot light, Warm standby, Multi-site active-active**.
- Prefer **static stability**: design so recovery does not depend on control-plane actions during the incident (pre-provisioned capacity, data-plane health checks).
- **Most workloads need multi-AZ, few need active-active multi-Region.** Do the cheap, high-value things first.
- **Test failover.** An untested plan is a hope, not a plan.
- AWS's own shared model: AWS makes the infrastructure resilient; you make your **workload** resilient.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Region** | A geographic area with multiple isolated AZs |
| **Availability Zone (AZ)** | One or more data centres with independent power, cooling and network inside a Region |
| **HA** | High availability |
| **DR** | Disaster recovery |
| **RTO** | Max acceptable time to restore service |
| **RPO** | Max acceptable data loss measured in time |
| **SLA / SLO** | Contractual / internal availability target |
| **Failover / failback** | Switch to the backup / return to the primary |
| **Active-active / active-passive** | Both sites serve traffic / only one does |
| **Control plane / data plane** | The APIs that change resources / the path that runs your traffic |
| **Static stability** | System keeps working without needing new resources to be created |
| **Blast radius** | How much is affected when something fails |
| **Quorum** | Majority of nodes needed to agree (why odd numbers of AZs help) |
| **Replication lag** | Delay before a copy has the latest data |
| **Split brain** | Two sites both think they are the primary |

---

## 🟢 Level 1 - Beginner: the basics

### Nines of availability

| Availability | Downtime per year (about) |
|---|---|
| 99% | 3.65 days |
| 99.9% | 8.8 hours |
| 99.95% | 4.4 hours |
| 99.99% | 52 minutes |
| 99.999% | 5 minutes |

Each extra nine costs far more than the last. Ask the business what an hour of downtime costs before choosing.

### Level 1: one Region, many AZs

```mermaid
flowchart TB
    U["Users"] --> R53["Route 53"]
    R53 --> ALB["Application Load Balancer (spans AZs)"]
    subgraph A["AZ a"]
      I1["App instance / task"]
      DB1[("DB primary")]
    end
    subgraph B["AZ b"]
      I2["App instance / task"]
      DB2[("DB standby")]
    end
    ALB --> I1
    ALB --> I2
    DB1 -.->|"synchronous replication"| DB2
```

### How it works under the hood

1. **AZ isolation:** each AZ has its own power and network. A fire or outage in one AZ should not affect another. AZs in a Region are connected with low-latency links (a few milliseconds or less), which makes **synchronous replication** (wait for both copies before confirming a write) practical.
2. **Health checks:** the load balancer sends a small request to each target every few seconds. If targets fail repeatedly, traffic stops going to them.
3. **Auto Scaling:** if an instance dies, a group replaces it in any healthy AZ.
4. **Database failover:** Multi-AZ RDS keeps a synchronous standby in another AZ. If the primary fails, AWS flips the DNS name to the standby (about 1-2 minutes for RDS Multi-AZ instance deployments; faster for Aurora and Multi-AZ DB cluster deployments).
5. **Stateless apps:** if your app keeps user sessions in server memory, losing the server loses sessions. Store state in a shared service (DynamoDB, ElastiCache, a database).

Why it works: **redundancy** (more than one of everything) plus **detection** (health checks) plus **automation** (replace and redirect). If any of the three is missing, you do not have HA.

### Services that are already multi-AZ

| Service | HA story |
|---|---|
| S3, DynamoDB, SQS, SNS, EventBridge, Lambda | Regional, multi-AZ by design |
| ELB, NAT Gateway* | ELB spans AZs you enable; a NAT Gateway lives in one AZ (create one per AZ) |
| RDS | Multi-AZ option you must enable |
| Aurora | Storage replicated across 3 AZs; add replicas in other AZs for compute failover |
| EC2, EBS | Single AZ: you must spread instances yourself; EBS volumes are tied to one AZ |
| EFS | Regional (multi-AZ) by default |

### First hands-on: a 2-AZ web tier (small lab)

**Cost:** cents if cleaned within an hour. **Region:** `us-east-1`. Needs a VPC with 2 public subnets in different AZs (the default VPC works).

**Console**
1. Create a **Launch template** (small instance, simple user data that serves a page with the hostname).
2. Create an **Auto Scaling group** across two subnets in different AZs, min 2, desired 2.
3. Attach a new **Application Load Balancer** and target group with a health check path `/`.
4. Browse the ALB DNS name and refresh: you should see two different hostnames/AZs alternate.
5. Terminate one instance: traffic keeps flowing, and the group launches a replacement.

**CLI: see where your subnets sit**

```bash
aws ec2 describe-subnets --region us-east-1 \
  --query "Subnets[].{id:SubnetId,az:AvailabilityZone,cidr:CidrBlock}" --output table

aws elbv2 describe-target-health --region us-east-1 \
  --target-group-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/my-tg/0123456789abcdef
```

✅ **You should see** targets in two AZs, state `healthy`. After you terminate one, its state goes to `unhealthy` or `draining`, then a new target registers.

**What just happened?** The ALB detected the missing instance with health checks and stopped sending it traffic, and Auto Scaling noticed the group was below desired capacity and launched a new instance in a healthy AZ.

---

## 🟡 Level 2 - Practitioner: using it for real

### RTO and RPO: decide first

| Tier | Example | RTO | RPO | Typical strategy |
|---|---|---|---|---|
| Low | Internal wiki | Hours to days | Hours | Backup and restore |
| Medium | Customer portal | 30-60 min | Minutes | Pilot light or warm standby |
| High | Payments | Minutes | Seconds | Warm standby or active-active |
| Critical | Trading engine | Seconds | Near zero | Active-active with careful design |

### The four DR strategies

```mermaid
flowchart LR
    A["Backup and restore<br/>cheapest, slowest"] --> B["Pilot light<br/>data live, compute off"]
    B --> C["Warm standby<br/>small scaled-down copy running"]
    C --> D["Active-active<br/>full capacity in 2+ Regions"]
```

| Strategy | What runs in Region B | RTO | RPO | Cost |
|---|---|---|---|---|
| **Backup and restore** | Only backups copied across Regions | Hours | Hours (depends on backup frequency) | Lowest |
| **Pilot light** | Data replicated; core infrastructure defined as code but compute off | 10s of minutes | Minutes | Low |
| **Warm standby** | A scaled-down but working copy | Minutes | Seconds to minutes | Medium |
| **Active-active** | Full copy serving traffic | Near zero | Near zero to seconds | Highest, plus design complexity |

### Data replication options

| Data service | Cross-Region feature | Notes |
|---|---|---|
| **S3** | Cross-Region Replication (CRR), Multi-Region Access Points | Asynchronous; versioning required; replication time control (RTC) gives a published 15-minute target for most objects |
| **DynamoDB** | **Global tables** | Multi-Region, multi-active; default is eventual consistency with last-writer-wins; check docs for newer strong-consistency multi-Region options |
| **Aurora** | **Global Database** | Storage-level replication with typically about 1 second lag; managed switchover and failover; one writer Region |
| **RDS** | Cross-Region read replicas, automated backups replication | Promotion is manual or scripted |
| **ElastiCache** | Global Datastore (Redis/Valkey) | Secondary Regions are read-only |
| **EBS / EC2** | Snapshot copy, AWS Elastic Disaster Recovery (DRS), AMI copy | DRS continuously replicates servers |
| **Secrets, parameters, KMS** | Secrets Manager replication, KMS multi-Region keys | Needed so recovery can decrypt data |
| **ECR** | Replication rules | Images must exist in the recovery Region |
| **Backups** | AWS Backup cross-Region and cross-account copy | Use vault lock for ransomware protection |

### Traffic routing options

| Tool | How it helps |
|---|---|
| **Route 53 health checks + failover routing** | DNS flips to a secondary when a health check fails (data plane, highly available) |
| **Route 53 latency / weighted / geolocation** | Active-active distribution |
| **Route 53 Application Recovery Controller (ARC)** | Routing controls are on/off switches (with safety rules) behind health checks to fail over reliably, using a highly available data-plane API. Check the docs for which ARC features are currently available to new customers |
| **CloudFront with origin groups** | Automatic failover between two origins |
| **AWS Global Accelerator** | Static anycast IPs, quick traffic shift between Regional endpoints, not dependent on DNS TTL |
| **Application-level (client retries, multi-endpoint SDKs)** | Resilient clients |

DNS caching: clients and resolvers may cache answers for the **TTL**. Use a low TTL (for example 60 seconds) on failover records, knowing that some clients ignore it.

### Scenario 1: warm standby with Aurora Global Database

1. Primary Region `us-east-1`: app on ECS Fargate (6 tasks), Aurora cluster writer + 2 replicas.
2. Secondary `us-west-2`: Fargate service with 1-2 tasks (scaled down), Aurora secondary cluster replicating (lag about a second).
3. Route 53 failover records with health checks on the primary ALB.
4. On disaster: promote the secondary cluster (managed failover) and scale ECS up; Route 53 shifts traffic.

CLI (placeholders; check the docs for the failover vs switchover difference):

```bash
aws rds describe-global-clusters --region us-east-1
aws rds failover-global-cluster --region us-east-1 \
  --global-cluster-identifier my-global-db \
  --target-db-cluster-identifier arn:aws:rds:us-west-2:123456789012:cluster:my-secondary
```

✅ After failover the secondary cluster becomes writable (check `describe-global-clusters` for roles). `failover-global-cluster` is for unplanned events and can lose a little unreplicated data; a planned switchover keeps data in sync.

### Scenario 2: pilot light for a legacy app

Daily AMI copies and continuous database replication to a second Region; CloudFormation templates for the VPC and app tier kept ready. In an outage, run the stack, launch from AMIs, and point DNS. Plan RTO at about 1-2 hours and prove it with a drill.

### Scenario 3: AZ failure without an outage

A DynamoDB-backed API on Lambda needs nothing extra for an AZ failure: Lambda, API Gateway and DynamoDB are multi-AZ. A containerised service on Fargate must run tasks in at least two AZs; set the service's subnets across AZs and use enough tasks that losing one AZ still leaves capacity (so with 3 AZs, run 50% extra headroom, or at least enough to cover one AZ loss).

### Capacity for AZ loss (the "N+1" math)

If you need 6 units of capacity and use 2 AZs, run 6 in each AZ so you still have 6 when one fails (100% overprovision). With 3 AZs, run 3 per AZ (9 total) and you survive one AZ loss with 6 (50% overprovision). More AZs mean cheaper redundancy.

### Monitoring and testing

- **Metrics:** ALB `HealthyHostCount` and `UnHealthyHostCount` per AZ, `TargetResponseTime`, 5xx rates, RDS `ReplicaLag` / Aurora global `AuroraGlobalDBReplicationLag`.
- **Alarms** on replication lag exceeding your RPO.
- **Synthetic canaries** ([CloudWatch Synthetics](../../10-observability/094-synthetics-and-canaries/README.md)) from outside the Region.
- **Fault injection:** AWS FIS can stop instances, throttle APIs or simulate AZ-impacting events ([119](../../14-reliability-engineering/119-chaos-engineering-with-fis/README.md)).
- **Resilience Hub** assesses your application against RTO/RPO targets ([120](../../14-reliability-engineering/120-resilience-hub-and-backup-strategy/README.md)).
- Run **game days** at least twice a year, and record real RTO/RPO achieved.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| All traffic goes to one AZ | Load balancer cross-zone off with uneven targets, or only one AZ enabled | Enable cross-zone and the second AZ's subnet |
| Outage when one AZ fails | NAT Gateway or database in one AZ only | One NAT per AZ, Multi-AZ database |
| Failover works but app errors | Hard-coded endpoint, cached connections, missing secrets in the other Region | Use the cluster endpoint, retry logic, replicate secrets and KMS keys |
| DNS failover slow | High TTL, health check interval too long | Lower TTL, faster health checks, or use Global Accelerator |
| Standby cannot scale up | Quota or capacity in the DR Region | Pre-raise quotas, reserve capacity (On-Demand Capacity Reservations) |
| Replica far behind | Heavy writes, network, undersized replica | Right-size, monitor lag, reduce write bursts |
| Restored data unreadable | KMS key not available in the DR Region | Use multi-Region keys or copy with the destination key |

---

## 🔴 Level 3 - Architect: designing with it

### Principles

1. **Start from business impact.** Cost of downtime per hour, data sensitivity, legal need. Set RTO/RPO per workload tier.
2. **Prefer the simplest strategy that meets the targets.** Multi-AZ for most; warm standby for important; active-active only with a clear return.
3. **Avoid dependencies on the control plane during recovery.** Control-plane APIs (create, modify resources) are less resilient than data planes (serve traffic, health checks). Pre-provision capacity, keep failover to data-plane actions (Route 53 health checks, ARC routing controls, Global Accelerator weights).
4. **Reduce blast radius** with **cell-based architecture** and shuffle sharding: split customers across independent copies so one failure affects a small slice.
5. **Fail small, recover fast:** timeouts, retries with exponential backoff and jitter, circuit breakers, bulkheads, load shedding.
6. **Idempotency:** retries must not double-charge. Use idempotency keys.
7. **Test regularly,** including failback.

### Choosing a strategy

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Multi-AZ only** | Simple, cheap, covers most failures | Not a Region-wide failure | Most workloads |
| **Backup and restore (cross-Region)** | Lowest cost | RTO of hours, RPO of hours | Low-tier systems, compliance backups |
| **Pilot light** | Low cost, fast data | Manual-ish startup, drift risk | Medium-tier, tolerable minutes to hour |
| **Warm standby** | Faster recovery, testable continually | Pay for standby, config drift | Important systems |
| **Active-active** | Best RTO/RPO, uses both Regions | Hardest: data conflicts, cost 2x, testing complexity | Critical, global, latency-sensitive |
| **Multi-cloud DR** | Provider independence | Highest complexity and cost, lowest common denominator | Rare regulatory or strategic need |

### Active-active data design

Writes in two Regions risk **conflicts**. Options:

| Approach | How | Trade-off |
|---|---|---|
| **Single writer Region** (Aurora Global) | Others read; failover promotes | Simple, RPO near seconds, write latency for far users |
| **Multi-writer with conflict resolution** (DynamoDB global tables) | Last-writer-wins by default | Works for idempotent or partitioned data; not for strict global invariants (inventory, balances) unless using designs/consistency modes that guarantee it (check docs) |
| **Region affinity** | Each user/tenant homed in one Region, replicated for DR | Avoids conflicts, needs routing by home Region |
| **Event sourcing and replay** | Append events, replicate, rebuild state | Complex, powerful |

Be honest about **CAP-style trade-offs**: across Regions the network round trip is tens to hundreds of milliseconds, so strict synchronous consistency has a latency price.

### Security and IAM in multi-Region

- Use **multi-Region KMS keys** or Region-specific keys with copy procedures.
- Replicate **Secrets Manager** secrets and **ACM** certificates (ACM certificates are Regional; request one in each Region, and CloudFront requires us-east-1).
- Keep **IAM** global but test roles in the DR Region. Service quotas and SCP Region restrictions can **block DR**: ensure the DR Region is allowed in your SCPs ([128](../128-landing-zone-and-multi-account-strategy/README.md)).
- Isolate backups in a separate account with vault lock to survive ransomware and account compromise.

### Networking

- Cross-Region connectivity: **Transit Gateway inter-Region peering**, VPC peering, or Cloud WAN; private DNS must resolve in both.
- Overlapping CIDRs break peering, so plan address space centrally (IPAM).
- Cross-Region data transfer is billed; replication traffic is a real cost line.
- Do not rely on one NAT Gateway, one VPN or one Direct Connect link: use redundant connections and ideally a VPN backup.

### SLA composition

For serial dependencies multiply availabilities. Example: ALB (99.99%) x ECS (99.99%) x Aurora Multi-AZ (99.99%) is about 99.97%. Parallel redundancy improves it: two independent Regions each at 99.9% give about 99.9999% on paper, but in practice shared dependencies (DNS, deployments, bad code, config) cap real availability. A bad deployment hits both Regions unless you stagger rollouts, so use **progressive deployment by Region/cell**.

### Cost levers

- Right-size the standby; use scale-up-on-failover with capacity reservations for the minimum needed.
- Use **Savings Plans** for the always-on baseline, **Spot** for non-critical standby workers.
- Replicate only what is needed (not logs of low value); use S3 replication filters and storage-class lifecycle in the target.
- Compare cost of downtime vs cost of the DR strategy explicitly. Active-active often costs roughly double compute plus data transfer.
- Turn off non-production DR rehearsals when finished.

### Quotas and limits

Check per-Region service quotas for instances, vCPUs, load balancers, EIPs and Aurora/RDS instances in the DR Region. Request increases **before** the incident. Account for per-service replication limits (for example the number of global table replicas, global cluster secondary Regions, S3 replication rules); verify current values in docs.

### When NOT to go multi-Region

- The workload tolerates hours of downtime (restore from backup is fine).
- The team cannot test and operate it; an untested active-active is less reliable than a well-run multi-AZ.
- Data residency rules forbid copying data out of the Region.
- The dominant failure cause is software bugs or human error, which multi-Region does not fix; invest in deployment safety and backups instead.

### Equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| AZs and Regions | Zones and Regions | Availability Zones and Regions (paired regions) |
| Route 53 failover / ARC | Cloud DNS routing policies / Cloud Load Balancing | Traffic Manager / Front Door |
| Global Accelerator | Global external load balancer (anycast) | Azure Front Door |
| Aurora Global Database | Spanner multi-region / Cloud SQL cross-region replicas | Azure SQL failover groups / Cosmos DB multi-region |
| DynamoDB global tables | Spanner / Firestore multi-region | Cosmos DB multi-region writes |
| AWS Elastic Disaster Recovery | Backup and DR Service | Azure Site Recovery |

### Anti-patterns

- Treating Multi-AZ as DR for a Region-wide event.
- Single points of failure hidden in the design: one NAT, one cache node, one queue consumer, one DNS provider, one CI/CD pipeline.
- Failover plans that need the console (and the human) during the outage.
- Never testing failback, or restoring backups.
- Active-active without solving write conflicts.
- Stale infrastructure in the DR Region (drift, old AMIs, missing quotas, expired certificates).
- Backups in the same account and Region as production only.

---

## 🌍 Real-world example

**Scenario:** an online banking web app with a 99.95% SLO and a 15-minute RTO / 1-minute RPO target.

```mermaid
flowchart TB
    U["Customers"] --> GA["Global Accelerator / Route 53"]
    GA --> E1["us-east-1: ALB + Fargate (full)"]
    GA -.->|"failover"| E2["us-west-2: ALB + Fargate (25% size)"]
    E1 --> A1[("Aurora writer + 2 readers (3 AZs)")]
    E2 --> A2[("Aurora secondary (read-only)")]
    A1 ==>|"global replication, about 1 s lag"| A2
    E1 --> S1[("S3 + CRR")]
    S1 ==> S2[("S3 replica")]
```

- **Design:** warm standby. Primary runs 12 Fargate tasks across 3 AZs (so 8 are enough to survive a lost AZ with headroom). The standby runs 3 tasks, scaling to 12 on failover. Aurora Global Database meets the roughly 1 second RPO. Route 53 health checks and Global Accelerator provide failover.
- **Why not active-active:** the bank must keep a single ordering of ledger writes, which pushes toward a single writer; the 15-minute RTO is met by warm standby at about 40% extra cost, versus about 100% extra for active-active.
- **Cost reasoning:** the standby plus replication costs about 35-45% over a single-Region setup. Downtime is estimated at 25,000 dollars per hour, so one avoided 4-hour outage pays for months of standby.
- **Drills:** twice a year they fail over for real in a maintenance window, achieving about 9 minutes RTO. One drill exposed a missing KMS multi-Region key and an expired certificate in the standby Region, both fixed.

---

## 🧹 Clean up

Delete lab resources to stop charges.

```bash
# Delete the Auto Scaling group (terminates its instances)
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name my-web-asg \
  --force-delete --region us-east-1

# Delete the load balancer and target group (replace ARNs)
aws elbv2 delete-load-balancer --region us-east-1 \
  --load-balancer-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/my-alb/0123456789abcdef
aws elbv2 delete-target-group --region us-east-1 \
  --target-group-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/my-tg/0123456789abcdef
```

- Delete the launch template, any NAT gateways and Elastic IPs.
- If you created Aurora Global clusters or cross-Region replicas, remove the secondary cluster first, then the global cluster, then the primary:

```bash
aws rds remove-from-global-cluster --region us-east-1 \
  --global-cluster-identifier my-global-db \
  --db-cluster-identifier arn:aws:rds:us-west-2:123456789012:cluster:my-secondary
```

- Delete S3 replication rules and replica buckets, and DR-region copies of snapshots and AMIs.

---

## ⚠️ Common mistakes

| Mistake | Fix |
|---|---|
| One AZ, one instance in production | Always 2+ AZs |
| One NAT Gateway for all AZs | One per AZ |
| Calling Multi-AZ "disaster recovery" | It handles AZ failures, not Region loss |
| RTO/RPO never defined | Agree with the business first |
| Untested failover | Schedule game days |
| Forgetting KMS, secrets, certificates, quotas in the DR Region | Include them in the plan |
| High DNS TTL | Use 60 seconds or Global Accelerator |
| Same-account backups only | Cross-account, cross-Region, vault lock |
| Failover steps needing the console | Automate and rely on data-plane actions |

---

## ✅ Check yourself

**Beginner**

1. What does Multi-AZ protect against, and what does it not?
2. What are RTO and RPO?
3. Name the four DR strategies from cheapest to most expensive.

**Architect**

4. Why prefer data-plane failover over control-plane during an incident?
5. When would you refuse to build active-active?

<details>
<summary>Answers</summary>

1. Protects against loss of an instance or AZ; it does not protect against a Region-wide event, bad deployments, or data corruption.
2. RTO: how long you can be down. RPO: how much data (in time) you can lose.
3. Backup and restore, pilot light, warm standby, multi-site active-active.
4. Control-plane APIs (create or modify) can be impaired during large events and require humans or automation to run; data-plane mechanisms (health checks, DNS, Global Accelerator, pre-provisioned capacity) keep working and are more predictable.
5. When RTO/RPO targets are met by cheaper options, when write conflicts cannot be resolved, when the team cannot test it, or when the cost exceeds the downtime cost.
</details>

---

## 🎤 Interview questions

<details>
<summary>1. HA versus DR?</summary>
HA keeps the system running through component and AZ failures automatically within a Region. DR restores service after a larger disaster, often across Regions, according to RTO and RPO.
</details>

<details>
<summary>2. Explain the four DR strategies.</summary>
Backup and restore (restore from copies), pilot light (data replicated, compute off), warm standby (scaled-down running copy), active-active (full capacity in multiple Regions), trading cost against recovery time and data loss.
</details>

<details>
<summary>3. How does Aurora Global Database help DR?</summary>
It replicates storage to secondary Regions with typically about one second of lag, allowing quick promotion of a secondary cluster as the new writer, giving low RPO and minute-level RTO.
</details>

<details>
<summary>4. How do you make a multi-Region failover reliable?</summary>
Pre-provision capacity, keep config and secrets replicated, use health-check based or routing-control based traffic shifting, test regularly and monitor replication lag against RPO.
</details>

<details>
<summary>5. What are common hidden single points of failure?</summary>
A single NAT Gateway, one-AZ database or cache, a single DNS or identity provider, shared CI/CD pipeline, one-region KMS keys and expired certificates in the standby.
</details>

<details>
<summary>6. How do you handle write conflicts across Regions?</summary>
Use a single writer, partition data by home Region, or accept last-writer-wins for idempotent data; for strict invariants use designs with consistent writes or avoid multi-writer.
</details>

---

## 📚 Official docs

- [AWS Well-Architected Framework (reliability and DR guidance)](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Framework release notes](https://docs.aws.amazon.com/wellarchitected/latest/framework/release-notes.html)
- [Control behavior and guidance (Control Tower)](https://docs.aws.amazon.com/controltower/latest/controlreference/control-behavior.html)

---

## 🔗 Related topics

- Previous: [128 Landing zone and multi-account strategy](../128-landing-zone-and-multi-account-strategy/README.md)
- Next: [130 Hybrid and multicloud](../130-hybrid-and-multicloud/README.md)
- Related: [Disaster recovery](../../14-reliability-engineering/118-disaster-recovery/README.md)
- Related: [Regions and AZs](../../01-aws-fundamentals/004-global-infrastructure-regions-and-azs/README.md)
- Related: [Route 53](../../03-networking-vpc/025-route53/README.md)
- Related: [Aurora](../../05-storage-and-databases/054-aurora/README.md)
