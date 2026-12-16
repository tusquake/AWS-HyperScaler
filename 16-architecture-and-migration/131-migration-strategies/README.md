# 131. Migration Strategies

> The 7 Rs are seven ways to move an application to AWS, from "turn it off" to "rebuild it". Learn how to pick one per app, plan the phases, and avoid the classic failures.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (reading and offline CLI help only) (delete at the end)

## 🧠 In plain English (real-world analogy)

You are moving house. You do NOT treat every item the same:

- Old magazines: **throw away** (Retire).
- Grandma's piano: too tricky right now, **leave it** in the old house (Retain).
- The sofa: put it on the truck as-is (Rehost).
- The whole apartment, same layout, into an identical apartment in a new building (Relocate).
- The old TV: sell it and **buy a new one** that does more (Repurchase).
- The bed: move it but **swap the old mattress** for a better one (Replatform).
- The kitchen: **tear it out and design a new one** for how you cook today (Refactor).

| Analogy | The R | One line |
|---|---|---|
| Throw away | Retire | Switch it off |
| Leave it | Retain | Keep where it is for now |
| Move as-is | Rehost | "Lift and shift" |
| Same apartment, new building | Relocate | Move at platform level (for example VMware to VMware on AWS) |
| Buy new | Repurchase | Replace with SaaS or a new product |
| New mattress | Replatform | Small tweaks to use managed services |
| New kitchen | Refactor | Re-architect to cloud-native |

**Where the analogy breaks:** a house move happens once. A migration has users who keep using the app during the move, and data that changes every second.

## 🤔 Why does this exist?

- **Hundreds of apps, one deadline.** A data center lease ends or hardware reaches end of life. You need a repeatable decision per app.
- **Not every app deserves the same effort.** Rebuilding everything is slow and risky. Lift-and-shifting everything wastes the cloud.
- **Risk control.** Starting with easy apps builds skills before touching the scary ones.
- **Cost.** Many servers are idle. Retiring them is the cheapest migration of all.
- **Shared language.** "We will rehost app A and replatform app B" tells everyone the plan.

## ⚡ In one minute

- AWS names **seven strategies (the 7 Rs)**: Retire, Retain, Rehost, Relocate, Repurchase, Replatform, Refactor (re-architect).
- Choose **per application**, not per company.
- For large migrations AWS guidance favours rehost, relocate, replatform and retire first, then modernize after landing. Refactor during a big migration is the riskiest.
- Typical phases: **Assess, Mobilize, Migrate and modernize**.
- Key services: Application Discovery Service, Application Migration Service (MGN), Database Migration Service (DMS), DataSync, and AWS Transform (newer AI-assisted modernization). Names and availability change, so check the docs.
- Build a **landing zone** (safe multi-account base) BEFORE moving workloads.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Workload / application | A thing the business runs, often many servers |
| Portfolio | The list of all your applications |
| Discovery | Finding what you actually have and how it connects |
| Dependency mapping | Which server talks to which |
| Cutover | The moment users switch from old to new |
| Replication | Continuously copying data to the new place |
| Rollback | Going back to the old system if the cutover fails |
| Wave | A group of apps migrated together |
| Landing zone | A pre-built, governed set of AWS accounts to land into |
| TCO | Total Cost of Ownership, the full cost over years |
| RPO / RTO | How much data you can lose / how long you can be down |
| Zombie / idle app | App with almost no CPU, memory or traffic |
| MAP | Migration Acceleration Program, AWS funding and guidance |
| AWS Prescriptive Guidance | AWS library of migration patterns |

## 🟢 Level 1 - Beginner: the basics

### The seven strategies, in detail

| R | Also called | What changes | Typical use | Effort | Risk |
|---|---|---|---|---|---|
| Retire | Decommission | App is turned off | Zombie apps, no inbound traffic for 90 days (AWS's own example threshold) | Lowest | Low (check who still uses it) |
| Retain | Revisit | Nothing yet | Compliance, recent upgrade, hardware dependency, mainframe needing a plan | None now | Defers problem |
| Rehost | Lift and shift | Same app, now on EC2 | Fast exit from a data center | Low | Low-Med |
| Relocate | Hypervisor-level lift | Move platform as a unit (VMware to VMC style, or an RDS instance to another account/VPC) | Big VMware estates, account/Region moves | Low | Low |
| Repurchase | Drop and shop | Replace with SaaS | CRM, email, HR systems | Medium (data and training) | Medium |
| Replatform | Lift, tinker and shift | Swap parts for managed services (SQL Server to RDS, VMs to containers) | Cut ops work and licence cost | Medium | Medium |
| Refactor | Re-architect | Rewrite for cloud-native | Monolith blocking growth, mainframe | Highest | Highest |

### How it works under the hood (mental model)

A migration is three flows running at the same time:

1. **Information flow**: discover what exists, how busy it is, what talks to what.
2. **Data flow**: copy disks and databases to AWS and keep them in sync.
3. **Traffic flow**: switch users from old to new (DNS change, load balancer weights, gateway swap).

For **rehost with Application Migration Service (MGN)**: you install an agent on each source server. The agent does continuous block-level replication of disks to a small staging area in your AWS account (low-cost staging instances and EBS volumes). When ready you launch a **test instance**, check it, then a **cutover instance**. Because replication is continuous, downtime is the short window of the final sync and DNS switch, often minutes. Afterwards you finalize the cutover so staging resources are cleaned up.

For **databases with DMS**: it runs a replication instance (or serverless capacity) that does a **full load** of existing data, then **change data capture (CDC)** to stream new changes. You cut over when lag is near zero. For different engines (Oracle to PostgreSQL), schema conversion is a separate step (DMS Schema Conversion or the older Schema Conversion Tool).

### Simple diagram

```mermaid
flowchart LR
  A[Assess: discover and score apps] --> B[Mobilize: landing zone and plan waves]
  B --> C[Migrate: replicate and cut over]
  C --> D[Modernize: optimize after landing]
  A -. each app gets an R .-> B
```

### The decision tree (simple version)

```mermaid
flowchart TD
  S[Start with one app] --> Q1{Still needed?}
  Q1 -- No --> RET[Retire]
  Q1 -- Yes --> Q2{Can it move now?}
  Q2 -- No --> RTN[Retain]
  Q2 -- Yes --> Q3{SaaS available?}
  Q3 -- Yes --> REP[Repurchase]
  Q3 -- No --> Q4{Need code or design change?}
  Q4 -- Heavy --> REF[Refactor]
  Q4 -- Light --> RPL[Replatform]
  Q4 -- None --> RHO[Rehost or Relocate]
```

### First hands-on (free, offline)

Cost: **$0**. This lab is paperwork, which is where migrations are won. Region for any later command: us-east-1.

1. Make a small spreadsheet of 8 imaginary apps with columns: name, users, CPU average, last inbound connection, database engine, SaaS alternative?, compliance limits.
2. Apply the decision tree above to each and write the R.
3. Check what CLI tooling exists (offline help only):

```bash
aws mgn help | head -30
aws dms help | head -30
aws discovery help | head -30
```

✅ You should see command lists such as `describe-source-servers` (mgn), `create-replication-instance` (dms), and `start-data-collection-by-agent-ids` (discovery). If a command group is missing, update your CLI.

**What just happened?** You practiced the core skill: classify each app, then pick tools. Tools come after the decision, not before.

## 🟡 Level 2 - Practitioner: using it for real

### The three phases in practice

**1. Assess**
- Run **discovery**: Application Discovery Service agents or agentless collectors capture CPU, memory, network and dependencies. Third-party tools are also common.
- Build the **business case**: current TCO versus AWS TCO (Pricing Calculator, plus your real power, space, licences, staff).
- Score each app: business value, technical fit, risk, size, compliance. Tag with a candidate R.
- Find zombies: AWS guidance mentions low sustained CPU/memory (for example under 5%) or no inbound connections for 90 days as retire signals.

**2. Mobilize**
- Build the **landing zone**: multi-account structure (AWS Organizations, Control Tower), identity (IAM Identity Center), network, logging, guardrails. See the landing zone topic.
- Train people, define a **migration factory** (repeatable process and automation), decide the wave plan.
- Pilot with 1-3 low-risk apps to prove the process.

**3. Migrate and modernize**
- Move in **waves** grouped by dependencies and business calendar (no cutovers at quarter end).
- After landing, **optimize**: right-size, use Savings Plans, adopt managed services, then modernize in later sprints.

### Mini scenario 1: rehost a web server with MGN

High-level steps (Console path first):
1. Console: **Application Migration Service** > initialize the service (creates required IAM roles and the replication settings template).
2. Install the replication agent on the source server (the console gives an installer command with a one-time token).
3. Watch the server in **Source servers** go from "Initial sync" to "Ready for testing".
4. **Launch test instance**, validate the app, mark "Ready for cutover".
5. **Launch cutover instance**, switch DNS, then **Finalize cutover**.

Offline-safe CLI to inspect later:

```bash
aws mgn describe-source-servers --region us-east-1
aws mgn start-test --source-server-ids s-1234567890abcdef0 --region us-east-1
```

Typical problems:

| Symptom | Cause | Fix |
|---|---|---|
| Stuck at "Initial sync" | Source cannot reach replication servers on TCP 1500 or MGN endpoints on 443 | Open the documented ports/firewall rules |
| Slow replication | Source disk is busy or link is thin | Schedule, add bandwidth, or use a dedicated link |
| Test instance boots but app fails | Hard-coded IPs or old DNS names | Use post-launch actions, update config, test in a non-prod VPC |

### Mini scenario 2: replatform a SQL Server database to RDS

1. Create the target RDS for SQL Server instance (sized from discovery data).
2. Create a DMS replication task: full load plus CDC.
3. Compare row counts and sample data.
4. Freeze writes, wait for CDC lag to hit zero, switch the app connection string, keep the source read-only for a week as a rollback.

```bash
aws dms describe-replication-tasks --region us-east-1
aws dms describe-table-statistics --replication-task-arn <TASK_ARN> --region us-east-1
```

Error you might see: `Last Error Task ... failed ... Cannot connect to source`. Fix: check security groups/firewall, credentials, and that the source allows replication (for example CDC prerequisites on the source engine).

### Mini scenario 3: retire first

A bank lists 600 servers. Discovery shows 90 have under 5% CPU and no inbound connections for 90 days. Owners confirm 70 can go. Retiring them reduces the wave sizes by 12% with zero migration cost. Always do a "scream test": power the server off for a few weeks before deleting.

### Moving data in bulk

| Data size and link | Option |
|---|---|
| Small to medium, good network | DataSync, S3 CLI/Transfer Family |
| Large, ongoing | DataSync over Direct Connect |
| Huge, poor network | Physical transfer devices (check Snow family availability; AWS has been retiring parts of it for new customers) |
| Databases | DMS |

Rule of thumb: 1 TB over a 1 Gbps link at realistic 80% efficiency takes roughly 3 hours; 100 TB takes about 12 days. Do the maths before choosing.

### Pricing model basics

- Migration tools: Application Migration Service has no charge for the service during the first period per server (AWS documents a free usage window per server; you pay for staging resources like EBS and small instances). DMS bills replication instance hours or serverless capacity plus storage. Check each pricing page.
- **Double running cost** is the big hidden cost: you pay for old AND new during the overlap. Plan short waves.
- AWS **MAP** (Migration Acceleration Program) can give credits and funding for eligible migrations. Ask your account team.
- Levers: retire first, right-size from real utilization (not from the old server size), Savings Plans after steady state.

### Monitoring and troubleshooting a migration

- Track per wave: servers replicated, lag, test pass rate, cutover duration, rollback count.
- CloudWatch for target health; DMS exposes CDC latency metrics (for example `CDCLatencySource`, `CDCLatencyTarget`).
- Keep a runbook with named owners and a rollback decision time ("if not healthy by 02:00, roll back").

## 🔴 Level 3 - Architect: designing with it

### Trade-off table

| Strategy | Pros | Cons | Choose when |
|---|---|---|---|
| Retire | Saves 100% of cost | Hidden users surprise you | Zombie or duplicate apps |
| Retain | No risk now | Keeps old costs, hybrid complexity | Compliance, mainframe, hardware ties |
| Rehost | Fast, repeatable, low skill need | Carries old inefficiency, may cost more than on-prem | Deadline-driven exit |
| Relocate | Minimal change, quick | Limited cloud benefits | Big VMware estates, account moves |
| Repurchase | Less to run, new features | Data migration, training, integration | Commodity apps |
| Replatform | Good return for moderate work | Needs testing, compat risk | Databases, Windows to Linux, VMs to containers |
| Refactor | Best long-term agility and scale | Slow, costly, risky | Strategic differentiating apps |

### Patterns

1. **Migration factory**: standard runbooks, templates and automation so wave 20 is cheaper than wave 1.
2. **Rehost, then modernize**: land fast, optimize in a controlled second pass. AWS guidance for large programs recommends this over refactoring mid-migration.
3. **Strangler fig**: put a gateway (API Gateway or a load balancer) in front of the old app, peel features into new services one by one, retire the old core last.
4. **Database first or last?** Often move app and DB together if latency-sensitive; otherwise keep the DB on-prem briefly over Direct Connect. Chatty app-to-DB across 20 ms links hurts.
5. **Wave design**: by dependency groups, not by team. A graph of "talks to" is your tool.
6. **Parallel run and reversible cutover**: weighted Route 53 or ALB target groups, old kept warm.

### Failure modes to design against

- **Hidden dependencies** (a cron job on a forgotten server). Mitigate with dependency mapping and traffic capture.
- **Licence traps** (per-core Oracle/SQL licences, Windows/SQL on dedicated hosts). Check licence terms before choosing R.
- **Data cutover** too slow; use CDC.
- **Cost surprise** from oversized lifts. Right-size using 2-4 weeks of real metrics, including month-end peaks.
- **Skills gap**: the team cannot operate it afterwards. Budget training.
- **Lift and forget**: no modernize phase, so cloud costs stay higher than on-prem.

### HA/DR and SLA

Migration is a chance to fix resilience: land in multiple AZs, add backups (AWS Backup), define RPO/RTO per app, and test a restore before cutover. Keep the source system for a defined rollback window, then retire it with a recorded sign-off.

### Security and IAM

- Migration tools need broad permissions briefly: use dedicated roles, scoped, time-limited, and audited with CloudTrail.
- Encrypt replicated data (EBS and DMS encryption with KMS keys).
- Keep source credentials out of code; use Secrets Manager.
- Classify data before moving; regulated data may need specific Regions or accounts.

### Networking

- Prepare connectivity first: Direct Connect or VPN, DNS forwarding, matching CIDRs with no overlap, firewall rules for replication ports.
- Test throughput early; replication traffic competes with business traffic. Use throttling/bandwidth limits where offered.

### Cost levers

Retire, right-size, Graviton and managed services during replatform, license-included versus BYOL (bring your own licence) review, Savings Plans after stabilization, storage tiering, schedule non-prod off at night.

### Quotas and limits

Check Service Quotas for EC2 vCPU in the target Region BEFORE a big wave (new accounts start low), MGN source servers per account, DMS tasks and instances, and EBS volume limits. Request increases days ahead.

### When NOT to migrate (or not that way)

- App retires within 12 months anyway.
- Hardware dependent or unsupported OS with no vendor path: retain and isolate.
- Refactoring a stable, low-change app "because cloud native". The business case is often negative.

### Alternatives and equivalents

| AWS | GCP | Azure |
|---|---|---|
| Application Migration Service | Migrate to Virtual Machines | Azure Migrate |
| DMS | Database Migration Service | Azure Database Migration Service |
| Application Discovery Service | Migration Center | Azure Migrate discovery |
| DataSync / Snow family | Storage Transfer Service / Transfer Appliance | Azure Data Box / Storage Mover |
| Prescriptive Guidance / MAP | Cloud Adoption Framework (Google) | Cloud Adoption Framework |

### Anti-patterns

- One strategy for every app ("lift everything" or "rewrite everything").
- Skipping discovery and trusting an old spreadsheet.
- Migrating without a landing zone, then reorganizing accounts with live workloads.
- No rollback plan.
- Cutovers on Friday night with no owners awake.
- Measuring success by servers moved instead of business outcomes and cost.

## 🌍 Real-world example

**Story:** A retailer must leave a data center in 14 months. Portfolio: 320 apps, about 1,100 servers.

| Decision | Count | Notes |
|---|---|---|
| Retire | 55 apps | Found by discovery, scream test for 4 weeks |
| Retain | 15 apps | Mainframe and plant-floor systems |
| Repurchase | 20 apps | HR, email, ticketing to SaaS |
| Rehost | 170 apps | MGN, in 12 waves |
| Replatform | 50 apps | SQL Server to RDS, VMs to containers |
| Refactor | 10 apps | Only the ones that drive revenue (checkout, pricing) |

Numbers: pilot wave of 15 servers took 6 weeks. Factory waves later took 2 weeks for 80 servers. After right-sizing, compute cost came in 30% under the first estimate because source servers averaged 12% CPU. Budget held a 6-month "dual running" allowance and a 2-week rollback window per wave.

```mermaid
flowchart LR
  P[Portfolio 320 apps] --> RT[Retire 55]
  P --> RN[Retain 15]
  P --> RP[Repurchase 20]
  P --> RH[Rehost 170]
  P --> PL[Replatform 50]
  P --> RF[Refactor 10]
  RH --> M[Optimize and modernize later]
  PL --> M
```

Reasoning: spend the least effort on most apps, concentrate engineering on the few that matter, and avoid mixing big redesigns into a deadline-driven move.

## 🧹 Clean up

The practice lab in Level 1 is offline. If you tried a real migration lab:

```bash
aws mgn describe-source-servers --region us-east-1
# Finalize or archive source servers in the Console, then:
aws dms delete-replication-task --replication-task-arn <TASK_ARN> --region us-east-1
aws dms delete-replication-instance --replication-instance-arn <INSTANCE_ARN> --region us-east-1
```

Also terminate test or cutover EC2 instances and delete leftover EBS volumes and snapshots. Staging resources bill by the hour.

## ⚠️ Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Skipping retire | Paying to migrate junk | Discovery and scream test |
| Refactor everything | Missed deadlines | Land first, modernize second |
| Sizing from old servers | Overspend | Size from utilization data |
| No landing zone | Messy, insecure accounts | Build it in Mobilize |
| Ignoring licences | Legal and cost surprise | Review early |
| Weak rollback | Long outages | Keep source, set decision time |
| vCPU quota too low | Wave blocked | Request increases early |

## ✅ Check yourself

**Beginner**
1. Name the seven Rs.
2. What is the difference between rehost and replatform?
3. Why do we use replication with change data capture for databases?

**Architect**
4. A deadline is 12 months away with 500 apps. How do you split the strategies and why?
5. How do you decide between rehost and repurchase for a CRM?

<details>
<summary>Answers</summary>

1. Retire, Retain, Rehost, Relocate, Repurchase, Replatform, Refactor.
2. Rehost changes nothing in the app; replatform makes small changes to use managed services or a newer OS.
3. Full load copies old data, CDC streams new changes so the final cutover downtime is tiny.
4. Retire and repurchase where possible, rehost the bulk, replatform databases where easy, refactor only strategic apps, retain what cannot move. Modernize after landing.
5. If a good SaaS exists and data/integration effort is acceptable, repurchase reduces ops forever. Rehost only if the vendor has no SaaS or timing is tight.
</details>

## 🎤 Interview questions

<details>
<summary>1. Explain the 7 Rs.</summary>
Retire, Retain, Rehost (lift and shift), Relocate (move at platform level), Repurchase (SaaS), Replatform (small optimizations), Refactor (re-architect). Chosen per application.
</details>

<details>
<summary>2. What are the phases of a large migration?</summary>
Assess, Mobilize (landing zone, people, pilots), Migrate and modernize in waves.
</details>

<details>
<summary>3. How do you minimise downtime?</summary>
Continuous replication (MGN, DMS CDC), tested cutover runbook, lower DNS TTL before cutover, weighted routing, rollback plan.
</details>

<details>
<summary>4. Why not refactor everything?</summary>
It is the costliest and riskiest R, delays the exit, and many apps do not need it. Modernize after landing, based on value.
</details>

<details>
<summary>5. What hidden costs appear?</summary>
Dual running, data transfer, licences, training, oversized instances, staging resources not cleaned up.
</details>

## 📚 Official docs

- Migration strategies (7 Rs): https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html
- Prescriptive Guidance large migration guide: https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/
- Application Migration Service: https://docs.aws.amazon.com/mgn/
- Database Migration Service: https://docs.aws.amazon.com/dms/

## 🔗 Related topics

- Previous: [130. Hybrid and multicloud](../130-hybrid-and-multicloud/README.md)
- Next: [132. Reference architectures](../132-reference-architectures/README.md)
- Related: [Landing zone and multi-account strategy](../128-landing-zone-and-multi-account-strategy/README.md), [Database Migration Service](../../05-storage-and-databases/058-database-migration-service/README.md), [DataSync and Transfer Family](../../05-storage-and-databases/050-datasync-and-transfer-family/README.md), [Disaster recovery](../../14-reliability-engineering/118-disaster-recovery/README.md)
