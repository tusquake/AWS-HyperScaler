# 107. Cost Optimization and Compute Optimizer

> Cost optimization is the habit of paying only for what you need. Compute Optimizer is the AWS tool that studies your usage and tells you which resources are too big, too small or idle.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** Free (Compute Optimizer basic is free; the optional enhanced metrics are a small per-resource hourly fee, so leave them off)

---

## 🧠 In plain English (real-world analogy)

Imagine you rent an apartment with **five bedrooms** but you live alone. You also leave all lights on, pay for a gym you never visit, and keep a storage unit full of boxes you forgot. A friendly **energy auditor** walks in, watches how you live for two weeks, then hands you a list: "Move to a one-bedroom, turn off these lights, cancel the gym, empty the storage unit."

That auditor is **Compute Optimizer** (plus other tools). The list is your **cost optimization** plan.

| Apartment analogy | AWS term |
|---|---|
| Five-bedroom apartment for one person | **Over-provisioned** EC2 instance |
| One-bedroom that is too small and noisy | **Under-provisioned** instance (slow, risky) |
| Lights left on in empty rooms | **Idle resources** |
| Storage unit of forgotten boxes | **Unattached EBS volumes**, old snapshots |
| Auditor watching for two weeks | **Look-back period** (default 14 days) |
| Auditor's recommendation list | **Findings and recommendations** |
| Cheaper utility plan | **Savings Plans** |
| Switching to efficient bulbs | Moving to **Graviton** instances |

> 💡 **Where the analogy breaks:** an auditor cannot crash your apartment by moving you. If you resize an instance badly, the app can slow down or go down. Always check performance risk first.

---

## 🤔 Why does this exist?

- **Cloud makes it easy to create and easy to forget.** A test server made for one afternoon can run for two years.
- **Guessing sizes is hard.** Engineers pick big instances "to be safe". Studies of real fleets often find that most instances use under 40% of CPU.
- **Costs grow silently** as teams and services multiply. Nobody owns the whole bill.
- **Good sizing needs data**, not opinions. Compute Optimizer uses machine learning on your actual CloudWatch metrics.
- **Waste hides in many places**: compute, storage, databases, networking, logs.

---

## ⚡ In one minute

- **Cost optimization** has a clear order: **turn off waste, right-size, pick cheaper models (Graviton, Spot, serverless), then commit (Savings Plans)**.
- **AWS Compute Optimizer** gives right-sizing recommendations for EC2, Auto Scaling groups, EBS volumes, Lambda, ECS services on Fargate, RDS and Aurora (and flags idle resources). Check the docs for the current list.
- It uses CloudWatch metrics, looking back 14 days by default (longer with paid "enhanced" metrics).
- Each finding is **Optimized**, **Over-provisioned**, **Under-provisioned** (or **Not optimized**/**Idle** for some types).
- **Cost Optimization Hub** collects many savings opportunities (right-sizing, idle, commitments) in one place.
- **Trusted Advisor** also has cost checks, and **Cost Explorer** shows where the money goes.
- Always validate a recommendation before applying it. Performance risk is shown for each option.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Right-sizing** | Changing a resource to the size that fits real usage. |
| **Over-provisioned** | Bigger than needed. You waste money. |
| **Under-provisioned** | Too small. Risk of slowness. |
| **Idle** | Barely used or not used at all. Candidate to stop or delete. |
| **Look-back period** | How much history is analyzed (14 days default, up to 93 days with enhanced metrics). |
| **Performance risk** | A score (0 to 5) for how likely a recommended option is to hurt performance. |
| **Finding** | The verdict for a resource (for example Over-provisioned). |
| **Enhanced infrastructure metrics** | Paid add-on that extends look-back and improves accuracy. |
| **Opt in** | You must enable Compute Optimizer for the account or organization first. |
| **Cost Optimization Hub** | One dashboard of savings opportunities across accounts and Regions. |
| **Trusted Advisor** | AWS checks across cost, security, performance, fault tolerance and limits. |
| **Graviton** | AWS-designed Arm CPUs, usually cheaper and faster per dollar than comparable x86. |
| **FinOps** | The practice of managing cloud money as a team (engineering plus finance). |
| **Tagging** | Labels like `team=checkout` that let you assign costs to owners. |

---

## 🟢 Level 1 - Beginner: the basics

### The cost optimization ladder (theory)

Think of five rungs. Always climb in this order, because each rung changes the size of the next.

1. **Stop waste.** Delete or stop things nobody uses.
2. **Right-size.** Make the resources the correct size.
3. **Choose the cheaper model.** Graviton, Spot, serverless, S3 storage classes, gp3 disks.
4. **Schedule.** Turn off dev and test at night and on weekends.
5. **Commit.** Buy Savings Plans or reservations for what is left.

If you commit first and right-size later, you may have bought a promise for servers you no longer need.

```mermaid
flowchart TD
  A[1. Stop waste] --> B[2. Right-size]
  B --> C[3. Cheaper models<br/>Graviton Spot serverless]
  C --> D[4. Schedule off-hours]
  D --> E[5. Commit<br/>Savings Plans]
```

### How Compute Optimizer works (under the hood)

1. You **opt in** (one click). Compute Optimizer gets read access through a **service-linked role** (a role AWS creates for it).
2. Each day it collects **CloudWatch metrics** for supported resources: CPU, memory (if you installed the CloudWatch agent), network, disk, and more.
3. It compares your usage pattern to the specs of many other instance types, and uses machine learning trained on a large set of real workloads to find better-fitting choices.
4. For each resource it assigns a **finding**, shows up to three recommended options, an estimated **monthly saving**, and a **performance risk**.
5. Recommendations refresh regularly. They are advice. Nothing changes until you act.

Important detail: **memory is not visible to EC2 by default.** The hypervisor does not see inside your server. Without the CloudWatch agent sending memory metrics, Compute Optimizer decides mostly on CPU, network and disk. That can cause under-sizing advice for memory-heavy apps. Install the agent to get better results.

### Findings you will see (EC2 example)

| Finding | Meaning | Typical action |
|---|---|---|
| **Optimized** | Size fits well | None |
| **Over-provisioned** | At least one resource (CPU, memory, network) could be smaller | Move down a size or family |
| **Under-provisioned** | At least one resource is too small | Move up, or investigate performance |
| **Idle** (where supported) | Very low usage throughout the look-back | Stop or delete after checking owner |

### First hands-on: turn it on and read a result

Cost to practice: **free**. Region example: **us-east-1**. If your account is new it may show "not enough data" for 24-48 hours, which is normal.

**Console steps**

1. Open **AWS Compute Optimizer** from the search bar.
2. Choose **Get started** (or **Opt in**). Accept the creation of the service-linked role.
3. Wait for the dashboard to load. It shows tiles for EC2, Auto Scaling groups, EBS, Lambda and so on.
4. Open **EC2 instances**. Click an instance.
5. Read **Finding**, **Current instance type**, the three **Recommended options**, **Performance risk** and **Estimated monthly savings**.

**CLI equivalents**

```bash
# Opt in this account (and only this account)
aws compute-optimizer update-enrollment-status --status Active

# Check status
aws compute-optimizer get-enrollment-status

# Get EC2 recommendations
aws compute-optimizer get-ec2-instance-recommendations \
  --region us-east-1 \
  --max-results 10
```

✅ **You should see:** an enrollment status of `Active`. Then either a list of `instanceRecommendations` with `finding` values like `OVER_PROVISIONED`, or an empty list in a brand-new account with no instances running for 30 hours.

**What just happened?** You gave Compute Optimizer permission to read your metrics. It started building a profile of each resource. Nothing was changed in your account.

---

## 🟡 Level 2 - Practitioner: using it for real

### What Compute Optimizer covers

| Resource | What it recommends |
|---|---|
| **EC2 instances** | Other instance types (including Graviton and newer generations) |
| **Auto Scaling groups** | Instance type for the group (single-instance-type groups) |
| **EBS volumes** | Volume type, size, IOPS and throughput (for example gp2 to gp3) |
| **Lambda functions** | Memory size |
| **ECS services on Fargate** | Task CPU and memory |
| **RDS and Aurora** | Instance class and storage |
| **Idle resources** | Idle EC2, EBS, ASG, RDS and others |
| **Commercial software licenses** | License usage (for example SQL Server on EC2) |

The service list grows over time. Check the Compute Optimizer user guide for the current set.

### Enhanced infrastructure metrics (optional paid)

- Default look-back is **14 days**. A monthly batch job that runs once on the 28th may be invisible, which can lead to bad advice.
- **Enhanced infrastructure metrics** extends the look-back to up to **93 days** and applies extra ML for better results. It costs a small amount per resource per hour (see the pricing page). Turn it on only for production fleets where the longer history matters.
- Another option is **external metrics ingestion** (for example from third-party monitoring tools) for memory data.

### Customizing the analysis

You can change **preferences**: CPU utilization headroom (for example 20%, 30% or 40%), the look-back period, preferred instance families, and whether to allow Graviton. A higher headroom means safer, larger recommendations.

### Mini scenario 1: find all over-provisioned instances (CLI)

```bash
aws compute-optimizer get-ec2-instance-recommendations \
  --filters name=Finding,values=Overprovisioned \
  --query 'instanceRecommendations[].[instanceArn,currentInstanceType,recommendationOptions[0].instanceType,recommendationOptions[0].performanceRisk]' \
  --output table
```

Typical output (fake):

```text
-------------------------------------------------------------------------------------------
|              GetEC2InstanceRecommendations                                              |
+----------------------------------------------------------+-----------+----------+-------+
|  arn:aws:ec2:us-east-1:123456789012:instance/i-0abc123   | m5.2xlarge| m6g.large|  1.0  |
|  arn:aws:ec2:us-east-1:123456789012:instance/i-0def456   | c5.4xlarge| c6g.xlarge| 2.0  |
+----------------------------------------------------------+-----------+----------+-------+
```

How to read it: the first server is an `m5.2xlarge` (8 vCPU, 32 GiB). Compute Optimizer suggests an `m6g.large` (2 vCPU, 8 GiB, Graviton) with a performance risk of 1 (very low). That is a big saving. But moving to Graviton means your software must run on Arm (see the checklist below).

### Mini scenario 2: gp2 to gp3 EBS

EBS **gp3** volumes are usually cheaper than **gp2** for the same size and give you a baseline of 3,000 IOPS regardless of size. Compute Optimizer recommends this often.

```bash
aws compute-optimizer get-ebs-volume-recommendations \
  --query 'volumeRecommendations[].[volumeArn,finding,currentConfiguration.volumeType]' \
  --output table

# Change the type online (no detach needed)
aws ec2 modify-volume --volume-id vol-0abc1234567890def --volume-type gp3
```

The change happens live. The volume goes into an "optimizing" state for a while, and you can only modify a volume once every 6 hours.

### Mini scenario 3: Lambda memory

In Lambda, **memory also sets CPU**. A function set to 1024 MB that peaks at 120 MB may be wasteful, but a function that is CPU-heavy may run faster (and cost the same or less) with more memory. Compute Optimizer shows a recommended memory size and the estimated duration and cost change. Apply with:

```bash
aws lambda update-function-configuration \
  --function-name my-function --memory-size 512
```

### The Graviton and Arm checklist

Before moving to Graviton instances (names with a `g`, such as `m7g`, `c7g`, `r7g`):

| Check | Why |
|---|---|
| Your language runtime supports arm64 (Java, Python, Node, Go, .NET) | Mostly yes today |
| Native libraries and binaries have arm64 builds | Native code is the usual blocker |
| Container images are multi-arch (`linux/arm64`) | Needed for ECS and EKS |
| AMI is arm64 | An x86 AMI will not run |
| Test performance with a load test | Usually good, verify |

### Other tools in the toolbox

| Tool | What it gives you |
|---|---|
| **Cost Optimization Hub** | Unified list of opportunities (idle, right-size, Savings Plans, RI) with estimated savings, de-duplicated across overlapping recommendations. |
| **Trusted Advisor** | Cost checks like idle load balancers, unassociated Elastic IPs, low-utilization instances. Full set needs a Business or higher support plan (or the newer unified plans; check the current plan page). |
| **Cost Explorer** | Where is the money going? By service, account, tag. |
| **Budgets** | Alerts before the bill surprises you. |
| **S3 Storage Lens, Intelligent-Tiering** | Find cold data and move it to cheaper classes. |
| **AWS Cost Anomaly Detection** | Machine-learning alerts for unusual spend. |
| **Instance Scheduler on AWS** | Solution that turns dev/test off at night. |

Enable Cost Optimization Hub:

```bash
aws cost-optimization-hub update-enrollment-status --status Active
aws cost-optimization-hub list-recommendations --max-results 10
```

(The Hub API is in us-east-1. Verify command names in the CLI help if your version is older: `aws cost-optimization-hub help`.)

### The idle-resource hunt (a manual checklist)

| Resource | How it wastes money | Check |
|---|---|---|
| Unattached EBS volumes | Billed per GB-month | Console: EC2 > Volumes > filter State = available |
| Old EBS snapshots and AMIs | Billed per GB-month | Check snapshot age, tag owners |
| Unassociated Elastic IPs | Public IPv4 addresses are charged per hour, whether used or not | EC2 > Elastic IPs |
| Idle load balancers | Hourly fee plus capacity units | Check request count metric |
| NAT gateways | Hourly plus per-GB data processing | Check bytes processed |
| Stopped EC2 instances | Compute stops but EBS still bills | Delete or snapshot, then terminate |
| Oversized RDS | Billed per hour whether used or not | Compute Optimizer for RDS |
| Verbose CloudWatch Logs | Ingestion and storage charges | Set retention periods |
| Cross-AZ and internet data transfer | Per-GB fees | Cost Explorer: usage type filter "DataTransfer" |

### Monitoring savings

- Tag resources you changed with `optimized=2026-12` and compare spend in Cost Explorer before and after.
- Use Compute Optimizer's **savings opportunity** summary on the dashboard to track "money left on the table".
- Review monthly. FinOps teams treat this as a recurring meeting, not a one-time cleanup.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| "Not enough data" | Resource younger than about 30 hours, or no CloudWatch metrics | Wait. Check the instance runs in a supported state. |
| No memory-based recommendation | CloudWatch agent not installed | Install it and publish `mem_used_percent`. |
| Recommendation caused slowness | Ignored performance risk, spiky load not in look-back | Roll back the instance type. Use enhanced metrics. |
| `OptInRequiredException` | Not enrolled | Run `update-enrollment-status`. |
| `AccessDeniedException` | IAM user lacks `compute-optimizer:*` or `organizations:*` read for org view | Add permissions. |
| ASG shows no recommendation | Mixed instance types or no scaling config supported | Use a single type per group or follow the docs. |
| Graviton instance will not start | AMI is x86 | Use an arm64 AMI. |

---

## 🔴 Level 3 - Architect: designing with it

### Build a FinOps operating model

Tools do not save money. People and process do. A mature model has:

1. **Visibility.** Everything tagged. Account structure maps to teams. Cost allocation tags activated. Dashboards for each owner.
2. **Accountability.** Each team sees its own bill and has a budget.
3. **Optimization loop.** Monthly review of Compute Optimizer, Cost Optimization Hub and Trusted Advisor findings. Ticket the top 10 by savings.
4. **Guardrails.** Policies that stop waste before it starts (see below).
5. **Commitments.** A central owner for Savings Plans and reservations (see the Savings Plans topic).

### Organization-wide setup

- Enable Compute Optimizer and Cost Optimization Hub from the **management account** (or the delegated administrator) so that findings across all member accounts appear in one place.
- Grant engineers read-only access to their own account's recommendations. Do not give broad permissions to change resources. Recommendations are advice. Changes go through your normal deployment pipeline.
- Export recommendations to **S3** (Compute Optimizer supports export) and query them with Athena for custom reports. This is how large companies track progress.

```bash
aws compute-optimizer export-ec2-instance-recommendations \
  --s3-destination-config bucket=my-bucket-123,keyPrefix=compute-optimizer/ \
  --include-member-accounts
```

(The destination bucket needs a policy allowing the Compute Optimizer service to write to it.)

### Trade-off table: the main levers

| Lever | Typical savings (varies widely) | Effort | Risk | Choose when |
|---|---|---|---|---|
| Delete idle resources | 100% of that resource | Low | Low (verify owner) | Always first |
| Right-size (same family) | 20-50% on that resource | Low | Low-medium | Over-provisioned, steady load |
| Graviton | Often 10-20% cheaper per hour with similar or better performance | Medium (test arm64) | Low-medium | Supported software stack |
| gp2 to gp3 | Roughly 20% cheaper per GB, plus tunable IOPS | Very low | Very low | Almost always |
| Spot Instances | Up to about 90% | Medium-high | Interruptions | Stateless, batch, CI, fault-tolerant |
| Auto Scaling | Variable | Medium | Medium | Spiky load |
| Scheduling (dev off at night) | Up to 65% for those environments | Low | Low | Non-prod |
| Serverless (Lambda, Fargate) | Depends on utilization | High (refactor) | Medium | Low or spiky usage |
| S3 Intelligent-Tiering and lifecycle | Large for cold data | Low | Low | Unknown access patterns |
| Savings Plans and RIs | 20-70% | Low | Financial | After the above, for steady usage |
| Architecture change (fewer NAT gateways, VPC endpoints) | Variable | Medium | Medium | Data-transfer-heavy |

Percentages are rules of thumb, not promises. Always test with your own numbers.

### Guardrails that prevent waste

| Guardrail | How |
|---|---|
| **Tag policies and SCPs requiring tags** | Organizations tag policies, plus `aws:RequestTag` conditions |
| **Budgets with actions** | Budgets can apply an IAM or SCP policy, or stop instances, when a threshold is crossed |
| **Instance type allow-list** | SCP denying very large or GPU instance types outside approved accounts |
| **Region restriction** | SCP with `aws:RequestedRegion` condition to avoid forgotten resources in unused Regions |
| **TTL on sandboxes** | Auto-cleanup tools (for example aws-nuke style or scheduled Lambdas with strong safeguards) with owner approval |
| **Lifecycle rules by default** | S3 lifecycle, log retention, snapshot retention via AWS Backup |

### Design patterns that are cheap by construction

- **Stateless + Auto Scaling + Spot mix** (for example an ASG with a mixed instances policy: a small On-Demand base plus Spot above it, covered by a Savings Plan for the base).
- **Event-driven serverless** for spiky or low-traffic backends.
- **VPC gateway endpoints for S3 and DynamoDB** (free) to avoid NAT data processing charges.
- **Caching** (CloudFront, ElastiCache) to cut origin compute and data transfer.
- **Data tiering** (hot in gp3 or S3 Standard, warm in S3 IA, cold in Glacier classes).
- **Single-AZ for non-critical, multi-AZ only where the SLA needs it.** Cross-AZ traffic is not free.

### Cost versus reliability: where not to cut

| Do not cut | Why |
|---|---|
| Multi-AZ for production databases | The saving is small compared to downtime cost |
| Backups and DR for critical data | Recovery is the whole point |
| Monitoring and security logging | Cheap compared to blind incidents |
| Performance headroom below ~20-30% on latency-sensitive systems | Spikes cause outages |

Rule: optimize **unit cost** (cost per order, per user, per request), not just the total. A bill that grows 10% while orders grow 40% is good news.

### Quotas and limits

- Compute Optimizer needs about **30 hours** of metrics before the first recommendation.
- Default look-back **14 days**, up to **93 days** with enhanced metrics.
- EBS: one modification per volume every **6 hours**.
- Recommendations are not available for resources in unsupported states, instance types, or Regions. Check the docs.
- Cost Optimization Hub and Compute Optimizer data are served from **us-east-1** APIs for some features, with resources from all enabled Regions.

### When NOT to follow a recommendation

- The workload has rare but huge peaks outside the look-back window (end-of-year batch).
- Licensing is per core, and the change would break license terms (check BYOL rules).
- Memory metrics are absent and the app is memory-bound.
- The change adds operational risk right before a major event (peak season freeze).
- The system is about to be retired anyway. Do not spend engineering time to save a little.

### Equivalents in other clouds

| Need | AWS | Google Cloud | Azure |
|---|---|---|---|
| Right-sizing advice | Compute Optimizer | Recommender (VM machine type, idle resources) | Azure Advisor |
| Central savings list | Cost Optimization Hub | Recommender hub / FinOps hub | Azure Advisor cost tab, Cost Management |
| Billing analytics | Cost Explorer, CUR | Billing reports, BigQuery export | Cost Management + Billing |
| Cheap interruptible | Spot | Spot VMs | Spot VMs |
| ARM CPUs | Graviton | Axion (Arm) and Tau T2A | Cobalt (Arm) |

### Anti-patterns

- Applying all recommendations blindly in production on Friday afternoon.
- Right-sizing without memory metrics.
- Cutting cost by removing redundancy and then paying for the outage.
- Treating optimization as a one-time project rather than a monthly habit.
- Buying Savings Plans before cleaning waste.
- Ignoring data-transfer and NAT costs, which often exceed compute savings.
- No tagging, so nobody owns the findings.

---

## 🌍 Real-world example

**Company:** a SaaS startup spending $48,000 per month on AWS across 6 accounts.

| Step | Action | Monthly effect |
|---|---|---|
| 1 | Cost Explorer showed top spend: EC2 $22k, RDS $9k, NAT and data transfer $6k, S3 $4k, other $7k | Baseline $48k |
| 2 | Deleted 140 unattached EBS volumes, 30 old snapshots sets, 12 idle load balancers, 9 stopped instances | -$2.3k |
| 3 | Compute Optimizer: 60 over-provisioned EC2 instances moved down one size; gp2 volumes changed to gp3 | -$3.6k |
| 4 | Moved stateless services to Graviton after multi-arch builds and a load test | -$2.2k |
| 5 | Dev/test environments scheduled off 8 pm-7 am and weekends | -$1.9k |
| 6 | Added S3 and DynamoDB gateway endpoints and fixed a cross-AZ chatty service | -$1.4k |
| 7 | Then (not before) bought a 1-year Compute Savings Plan at 80% of the new floor | -$3.3k |

Total: from $48k to about $33.3k per month (about 31% lower), with no customer-visible change. The order mattered: the Savings Plan was sized on the **already reduced** floor, so it was not wasted.

```mermaid
flowchart LR
  A[48k baseline] --> B[Delete waste<br/>45.7k]
  B --> C[Right-size and gp3<br/>42.1k]
  C --> D[Graviton<br/>39.9k]
  D --> E[Schedules<br/>38.0k]
  E --> F[Endpoints<br/>36.6k]
  F --> G[Savings Plan<br/>33.3k]
```

(Numbers are illustrative.)

---

## 🧹 Clean up

Compute Optimizer itself has no running cost in its basic form. To undo the lab:

```bash
# Opt out (only if you do not want to keep it)
aws compute-optimizer update-enrollment-status --status Inactive

# If you enabled Cost Optimization Hub
aws cost-optimization-hub update-enrollment-status --status Inactive
```

If you turned on **enhanced infrastructure metrics**, turn it off in the Compute Optimizer **Settings**, or per resource, to stop the small hourly fee. If you exported to S3, delete the bucket contents you no longer need.

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Right-sizing with no memory data | Under-size memory-bound apps | Install the CloudWatch agent |
| Trusting 14 days for monthly workloads | Misses the peak | Enhanced metrics or manual review |
| Moving to Graviton without testing | Failed start or slow native code | Multi-arch builds, load test |
| Skipping tags | No owners for savings | Enforce tags |
| Commitment first, clean-up later | Locked-in waste | Follow the ladder |
| Ignoring performance risk | Outages | Pick options with risk 0 to 1 first |
| Leaving enhanced metrics on everywhere | Small fees add up | Use on production only |
| Optimizing once | Waste returns | Monthly review |

---

## ✅ Check yourself

**Beginner**

1. What does "over-provisioned" mean?
2. Why should you install the CloudWatch agent on EC2 for Compute Optimizer?
3. What is the first rung of the cost optimization ladder?

**Architect**

4. Your finance team wants to buy a 3-year Savings Plan today. The fleet was never right-sized. What do you advise?
5. A recommendation says move from `m5.2xlarge` to `m6g.large` with performance risk 1. What do you check before applying?

<details>
<summary>Answers</summary>

1. The resource is bigger than the workload needs, so you pay for unused capacity.
2. EC2 does not report memory by default. The agent publishes memory metrics so recommendations are accurate.
3. Stop waste: delete or stop idle resources.
4. Delay. Right-size and remove waste first, measure the new floor, then buy a smaller, laddered commitment (preferably 1-year Compute SP).
5. Arm compatibility (AMI, binaries, container images), memory use (agent data), peaks outside the look-back window, license terms, and test with a load test and a rollback plan.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. What does Compute Optimizer do and how?</summary>

It reads CloudWatch metrics (14 days by default), compares them to available instance types using machine learning, and returns findings like Over-provisioned with up to three options, estimated savings and performance risk.
</details>

<details>
<summary>2. What is the order of cost optimization steps?</summary>

Remove waste, right-size, use cheaper models (Graviton, Spot, serverless, gp3), schedule non-prod, then commit with Savings Plans.
</details>

<details>
<summary>3. How do you stop recurring cost waste across 100 accounts?</summary>

Central visibility (tags, CUR, dashboards), guardrails (SCPs, budgets with actions, lifecycle defaults), a monthly review of Compute Optimizer and Cost Optimization Hub across the organization, and team-level budgets.
</details>

<details>
<summary>4. What are the risks of right-sizing automatically?</summary>

Performance regressions, missed peaks outside the look-back, missing memory data, license issues. Keep a human or a tested pipeline in the loop.
</details>

<details>
<summary>5. Name three hidden cost drivers besides EC2.</summary>

NAT gateway data processing, cross-AZ and internet data transfer, and unused EBS volumes or snapshots. Also public IPv4 addresses and verbose logs.
</details>

---

## 📚 Official docs

- [What is AWS Compute Optimizer?](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html)
- [AWS Cost Optimization Hub](https://docs.aws.amazon.com/cost-management/latest/userguide/cost-optimization-hub.html)
- [AWS Well-Architected: Cost Optimization pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
- [AWS Trusted Advisor](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html)
- [Compute Optimizer pricing](https://aws.amazon.com/compute-optimizer/pricing/)

---

## 🔗 Related topics

- Previous: [Savings Plans and Reserved Instances](../106-savings-plans-and-reserved-instances/README.md)
- Next: [Athena and Glue](../../13-data-and-analytics/108-athena-and-glue/README.md)
- Related: [Cost Explorer and CUR](../104-cost-explorer-and-cur/README.md)
- Related: [Budgets and alerts](../105-budgets-and-alerts/README.md)
- Related: [EBS volumes](../../04-compute/037-ebs-volumes/README.md)
- Related: [S3 storage classes](../../05-storage-and-databases/045-s3-storage-classes/README.md)
