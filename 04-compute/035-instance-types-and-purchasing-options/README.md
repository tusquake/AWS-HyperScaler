# 035. Instance Types and Purchasing Options

> Instance types decide how big and what shape your EC2 server is; purchasing options decide how you pay for it (On-Demand, Savings Plans, Spot and more).

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** Free (mostly reading and pricing calculators); the optional Spot lab costs a few cents

## 🧠 In plain English (real-world analogy)

Think of **getting around a city**.

- You can take a **taxi** whenever you want. It costs the most, but you commit to nothing. (On-Demand)
- You can sign a **one-year or three-year car lease**. Cheaper per day, but you pay even on days you do not drive. (Reserved Instances, Savings Plans)
- You can use a **ride-share with a "cheap seat if one is free" deal**. Very cheap, but the driver may ask you to get out with two minutes' notice. (Spot)
- You can **buy your own parking space** so there is always a place for you. (Capacity Reservation)
- You can **buy a whole building** so nobody else shares walls. (Dedicated Host)

And the vehicle itself comes in shapes: a small bike, a family car, a lorry, a racing car. That is the **instance type**.

| Analogy | AWS term |
|---|---|
| Vehicle shape and size | Instance family and size (`m7i.large`) |
| Taxi | On-Demand |
| Lease | Reserved Instance / Savings Plan |
| Cheap seat that can be taken back | Spot Instance |
| Your own parking space | On-Demand Capacity Reservation |
| Whole building | Dedicated Host |

**Where the analogy breaks:** you can mix all of these in the same fleet at the same time, and AWS applies commitments (Savings Plans) automatically to whatever matches. You do not "assign" a lease to a specific car.

## 🤔 Why does this exist?

- Workloads are different. A web server needs balanced CPU and memory. A database cache needs lots of RAM. A video encoder needs fast CPUs. A machine-learning job needs GPUs. One size cannot fit all, so AWS offers hundreds of types.
- Usage patterns are different too. A steady 24/7 service, a nightly batch job and a one-time experiment should not all pay the same price.
- AWS has spare capacity at most times. Selling it cheaply (Spot) is good for AWS and customers.
- Customers who promise steady use give AWS predictable income. Discounts reward that promise.

## ⚡ In one minute

- An instance type name looks like `m7g.xlarge`: **family** (m), **generation** (7), **extra letters** (g = Graviton/Arm), **size** (xlarge).
- Families: **general purpose** (M, T), **compute optimized** (C), **memory optimized** (R, X, z), **storage optimized** (I, D), **accelerated** (P, G, Inf, Trn), **HPC** (Hpc).
- **On-Demand:** pay per second, no commitment, full price.
- **Savings Plans / Reserved:** commit to 1 or 3 years for a lower price.
- **Spot:** big discount, can be interrupted with a 2-minute warning. Use for fault-tolerant work.
- **Dedicated Hosts/Instances and Capacity Reservations** solve licensing and guaranteed-capacity needs.
- The cheapest instance is the one you right-sized: measure first, then buy commitments for the stable base.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Instance family | A group of types built for a purpose (M, C, R...). |
| Generation | The number after the letter (m5, m6, m7). Newer is usually faster and cheaper per unit. |
| Size | nano, micro, small, medium, large, xlarge, 2xlarge... Each step up roughly doubles vCPU and RAM. |
| Graviton | AWS's own Arm CPUs (suffix `g`). |
| vCPU | One virtual CPU (usually a hardware thread). |
| Burstable | T-family: earns CPU credits when idle, spends them when busy. |
| On-Demand | Pay by the second, no promise. |
| Savings Plan | A promise to spend $X per hour for 1 or 3 years in return for a discount. |
| Reserved Instance (RI) | An older commitment tied to a specific type/Region. |
| Spot Instance | Spare capacity sold at a discount; can be reclaimed. |
| Spot interruption notice | A 2-minute warning before AWS takes a Spot instance back. |
| Capacity Reservation | You pay to hold capacity in one AZ; it does not give a discount by itself. |
| Dedicated Host | A whole physical server for you, so you can use host-bound licences. |
| Compute Optimizer | AWS tool that recommends better instance sizes from your usage. |
| Normalization factor | A way to compare sizes inside a family (large = 4, xlarge = 8...). |

## 🟢 Level 1 - Beginner: the basics

### How to read an instance name

```text
   m  7  g  d  .  2xlarge
   |  |  |  |     |
   |  |  |  |     +-- size (bigger = more vCPU and RAM)
   |  |  |  +-------- extra capability (d = local NVMe disk, n = faster network, e = extra memory/storage)
   |  |  +----------- processor (none = Intel, a = AMD, g = Graviton/Arm)
   |  +-------------- generation (newer = better price/performance)
   +----------------- family (what it is good at)
```

### The families in plain words

| Family | Letter(s) | Strength | Typical use |
|---|---|---|---|
| General purpose | M, T | Balanced CPU and memory | Web servers, small databases, app servers |
| Compute optimized | C | More CPU per GB of RAM | Batch, video encoding, game servers, ad serving |
| Memory optimized | R, X, z | Lots of RAM | In-memory databases, caches, big analytics, SAP HANA |
| Storage optimized | I, D, H | Very fast or very large local disks | NoSQL stores, data warehouses, log processing |
| Accelerated computing | P, G, Inf, Trn, F | GPUs and AI chips, FPGAs | ML training and inference, graphics |
| HPC | Hpc | Tightly coupled compute | Simulations, weather |

Sizes inside a family scale in a predictable way:

| Size | vCPU | Memory (for an M family, 4 GiB per vCPU) |
|---|---|---|
| medium | 1 | 4 GiB |
| large | 2 | 8 GiB |
| xlarge | 4 | 16 GiB |
| 2xlarge | 8 | 32 GiB |
| 4xlarge | 16 | 64 GiB |

C types typically give about 2 GiB per vCPU and R types about 8 GiB per vCPU. Exact sizes vary by generation; always check the instance type page (see Official docs).

### How AWS offers these under the hood

AWS builds server racks with different hardware ratios: some racks have many CPU cores per GB of RAM, some have huge RAM, some have GPUs. When you ask for a type, the placement system finds a host built for that family and carves a slice. A bigger size means a bigger slice (or the whole host for `.metal`). Because the physical hardware is fixed, a type may not be available in every AZ or Region, and capacity of the hottest types (GPUs) can run out.

### Intel, AMD or Graviton?

| Choice | Notes |
|---|---|
| Intel (no letter) | Widest software compatibility. |
| AMD (`a`) | Usually a bit cheaper than Intel for similar power. |
| Graviton (`g`) | Arm-based. Often the best price/performance. Your software must be built for Arm (arm64). Most Linux software, containers and languages (Java, Python, Node, Go) run fine. |

### The five purchasing options

```mermaid
flowchart TD
    A[Need to run an EC2 instance] --> B{Can the work be interrupted?}
    B -- Yes --> S[Spot: up to about 90 percent off]
    B -- No --> C{Is usage steady for 1 to 3 years?}
    C -- Yes --> SP[Savings Plan or Reserved: about 30 to 70 percent off]
    C -- No --> OD[On-Demand: full price, no commitment]
    OD --> D{Need guaranteed capacity or licence rules?}
    SP --> D
    D -- Capacity --> CR[Capacity Reservation]
    D -- Licence or compliance --> DH[Dedicated Host or Instance]
```

| Option | What you promise | Discount (rough) | Risk |
|---|---|---|---|
| On-Demand | Nothing | 0% | Highest price |
| Savings Plans | $/hour for 1 or 3 years | Up to about 72% (varies) | Pay even if you use less |
| Reserved Instances | A specific type/Region for 1 or 3 years | Up to about 72% (varies) | Less flexible |
| Spot | Nothing (but you can be interrupted) | Up to about 90% | Loss of the instance |
| Dedicated Host | Pay for the whole host | Depends | Higher cost, but licence savings |

Discount figures are marketing ceilings; real savings depend on type, Region and term. Always check the pricing page and the Pricing Calculator.

### Hands-on lab (about 10 minutes, no cost)

**Region: `us-east-1`.**

Goal: compare two types, see the discount choices, and look at a Spot price history. All of this is read-only and free.

#### Console steps

1. Open **EC2** then **Instance Types** (left menu). Use the filter: vCPUs `2`, Memory `8 GiB`. See `m7i.large`, `m7g.large`, `t3.large`.
2. Click `m7g.large`. Look at **Architecture** (arm64), **Network performance**, **EBS bandwidth**, and **On-Demand price**.
3. Open **EC2** then **Spot Requests** then **Pricing history**. Pick `m7g.large`. Compare prices across AZs.
4. Open the **AWS Pricing Calculator** (calculator.aws), add EC2, and compare On-Demand with a 1-year no-upfront Compute Savings Plan.

#### CLI steps

```bash
# Describe an instance type
aws ec2 describe-instance-types --instance-types m7g.large \
  --query 'InstanceTypes[0].[InstanceType,VCpuInfo.DefaultVCpus,MemoryInfo.SizeInMiB,ProcessorInfo.SupportedArchitectures]' \
  --output text

# Find types with 2 vCPU and 8 GiB
aws ec2 describe-instance-types \
  --filters "Name=vcpu-info.default-vcpus,Values=2" "Name=memory-info.size-in-mib,Values=8192" \
  --query 'InstanceTypes[].InstanceType' --output text

# Which AZs offer a type
aws ec2 describe-instance-type-offerings --location-type availability-zone \
  --filters Name=instance-type,Values=m7g.large --region us-east-1 \
  --query 'InstanceTypeOfferings[].Location' --output text

# Recent Spot prices
aws ec2 describe-spot-price-history --instance-types m7g.large \
  --product-descriptions "Linux/UNIX" --max-items 5 --region us-east-1
```

✅ **You should see:**

- `m7g.large  2  8192  arm64`.
- A list of 2 vCPU/8 GiB types such as `m5.large`, `m6i.large`, `m7g.large`.
- Several AZs such as `us-east-1a`, `us-east-1b`.
- Spot prices that are a fraction of the On-Demand price and that differ per AZ.

**What just happened?** You asked the EC2 catalogue API for facts. Spot prices are set by supply and demand within each AZ and type "pool"; they change slowly (AWS stopped the old bidding system in 2017), so you no longer bid. You can still set a **maximum price**, but the default (the On-Demand price) is the recommended choice.

## 🟡 Level 2 - Practitioner: using it for real

### Choosing a type step by step

1. **Know your bottleneck.** Is the app CPU-bound, memory-bound, disk-bound or network-bound? Use CloudWatch (CPU, and memory via the CloudWatch agent), or `top`/`vmstat` on a test box.
2. **Pick the family** that matches (see the table above).
3. **Pick the newest generation** available in your Region (generally better price per unit).
4. **Try Graviton** if your software supports Arm.
5. **Load test** one size, then scale out (more small) or up (bigger) based on results.
6. **Run Compute Optimizer** after 14+ days of metrics to get right-sizing hints.

Scale **up** (bigger instance) is simple but has a ceiling and needs a restart. Scale **out** (more instances) is more resilient and works with Auto Scaling ([041](../041-auto-scaling-groups/README.md)).

### Burstable T types in practice

| Mode | Behaviour | Cost note |
|---|---|---|
| Standard | Throttled to baseline once credits are gone | Predictable cost |
| Unlimited (default on T3/T4g/T3a) | Keeps full speed and charges for surplus credits | Can cost more than an `m` type if CPU is always high |

Rule: if average CPU is above about 40% for long periods, an M or C type is usually cheaper and calmer.

### Savings Plans in detail

A **Savings Plan** is a commitment: "I will spend at least $10 per hour on compute for 1 year." Any usage inside the commitment is billed at the lower rate. Extra usage is billed On-Demand.

| Plan type | Applies to | Flexibility | Discount |
|---|---|---|---|
| Compute Savings Plan | EC2 any family/size/Region/OS/tenancy, Fargate, Lambda | Highest | Lower |
| EC2 Instance Savings Plan | One family in one Region (any size, OS, AZ) | Medium | Higher |
| SageMaker Savings Plan | SageMaker usage | Service specific | Varies |

Payment options: **No upfront**, **Partial upfront**, **All upfront**. More upfront gives a slightly larger discount.

Example (illustrative numbers only; check current rates): if an `m7i.large` costs $0.10 per hour On-Demand and a 1-year Compute Savings Plan gives about 28% off, the effective rate is about $0.072 per hour. Running 24/7 for a year (8,760 hours) saves about $245 per instance.

```bash
# See what AWS recommends
aws ce get-savings-plans-purchase-recommendation \
  --savings-plans-type COMPUTE_SP --term-in-years ONE_YEAR \
  --payment-option NO_UPFRONT --lookback-period-in-days THIRTY_DAYS
```

(Needs Cost Explorer enabled; the same data is in the Billing console under Savings Plans, Recommendations.)

### Reserved Instances and the Reserved Instance Marketplace

RIs come as **Standard** (bigger discount, fixed type) and **Convertible** (swap to other types). They still exist, but AWS steers new commitments to Savings Plans. RIs can be **zonal** (also reserve capacity in one AZ) or **regional** (flexible size and AZ within the family). Unused Standard RIs can be sold on the RI Marketplace.

### Spot Instances in practice

Spot gives you spare capacity. AWS may take it back with a **2-minute interruption notice** when it needs capacity or when the Spot price rule triggers. Good for:

- Batch and data processing, CI/CD runners
- Stateless web tiers behind a load balancer (mixed with On-Demand)
- Big data (EMR, Spark), rendering, test fleets
- Containers on EKS/ECS

Bad for: single databases, anything that cannot checkpoint or restart.

**Rules for Spot success**

1. **Diversify:** allow many instance types and AZs (at least 10 types if you can). More pools = fewer interruptions.
2. **Use the `price-capacity-optimized` allocation strategy** (the recommended one for Spot in Auto Scaling groups and EC2 Fleet).
3. **Handle the interruption.** Check the metadata path `/latest/meta-data/spot/instance-action` (IMDSv2 token needed), or listen for the EventBridge event "EC2 Spot Instance Interruption Warning".
4. **Make work restartable** (checkpoints, queues with visibility timeouts).
5. **Use capacity rebalance** in Auto Scaling groups so a replacement starts when a "rebalance recommendation" arrives.

Request Spot from the CLI:

```bash
aws ec2 run-instances \
  --image-id ami-0123456789abcdef0 \
  --instance-type m7g.large \
  --instance-market-options 'MarketType=spot,SpotOptions={SpotInstanceType=one-time}' \
  --subnet-id subnet-0abc1234def567890 \
  --count 1
```

Error you may see:

- `MaxSpotInstanceCountExceeded` : you hit the Spot vCPU quota. Raise it in Service Quotas.
- `SpotMaxPriceTooLow` / `capacity-not-available` : no spare capacity in that pool. Try another type or AZ.

### Capacity Reservations

An **On-Demand Capacity Reservation (ODCR)** holds capacity of a given type in one AZ. You pay the On-Demand rate whether or not you use it. Savings Plans/regional RIs still discount the usage. Use it before a launch event, for DR, or for scarce GPU types. Cancel it when done.

```bash
aws ec2 create-capacity-reservation \
  --instance-type m7i.large --instance-platform Linux/UNIX \
  --availability-zone us-east-1a --instance-count 4
```

For GPU and ML training, look at **Capacity Blocks for ML**: you reserve GPU instances for a future date and a set number of days. Pricing is set per block and can change; check the page.

### Dedicated Hosts and Dedicated Instances

| Option | What it is | Use for |
|---|---|---|
| Dedicated Instance | Your instances run on hardware not shared with other accounts | Compliance that bans sharing |
| Dedicated Host | A whole physical server with visible sockets and cores | Bring-your-own per-core/per-socket licences (some Windows Server, SQL Server, Oracle) and host affinity |

Dedicated costs more. Check licence terms with your vendor first, because rules differ and change.

### Mini scenario: mixed fleet for a web tier

A web tier needs 6 instances baseline and bursts to 20.

- 6 instances on a Compute Savings Plan (baseline).
- Up to 14 more on **Spot** with 8 instance types across 3 AZs.
- An Auto Scaling group with a **mixed instances policy**: On-Demand base 6, then 100% Spot above base.

```json
{
  "MixedInstancesPolicy": {
    "InstancesDistribution": {
      "OnDemandBaseCapacity": 6,
      "OnDemandPercentageAboveBaseCapacity": 0,
      "SpotAllocationStrategy": "price-capacity-optimized"
    }
  }
}
```

More on this in [041-auto-scaling-groups](../041-auto-scaling-groups/README.md) and [040-launch-templates](../040-launch-templates/README.md).

### Mini scenario: right-sizing

Compute Optimizer flags an `m5.2xlarge` (8 vCPU, 32 GiB) using 12% CPU and 6 GiB RAM. It suggests `m7g.large` (2 vCPU, 8 GiB). Test it in staging, then switch. Effect: about a quarter of the size and a cheaper generation: a large saving with little risk.

### Pricing model basics

- On-Demand rates differ per Region, OS (Linux cheapest; Windows and RHEL/SUSE add a licence fee), and tenancy.
- Spot, Savings Plans and RIs change only the compute rate. EBS, data transfer and IPv4 stay the same.
- The Free Tier for EC2 changed in 2025 for new accounts (credit-based). Check the Free Tier page to see whether your account gets credits or the older 750-hour offer.
- Use **Cost Explorer**, **AWS Budgets** and **Cost Anomaly Detection** to watch spend.

### Monitoring and troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "Insufficient capacity" on launch | Type not available in that AZ now | Try another AZ/size; use ODCR for guarantees |
| Spot instance vanished | Interruption | Handle the 2-minute notice, diversify |
| Bill higher than planned | Unlimited T-mode surplus, idle instances, unattached IPs | Cost Explorer by usage type, Compute Optimizer |
| Savings Plan "utilization" under 100% | Committed too much | Lower future commits; use Savings Plans utilization report |
| App will not start on Graviton | x86-only binaries | Rebuild for arm64, use multi-arch containers |
| Launch fails with "Unsupported" | Type not offered in that AZ | `describe-instance-type-offerings`, choose another subnet |

Monitor with CloudWatch metrics (`CPUUtilization`, `CPUCreditBalance`), Cost and Usage Report (CUR), and the Savings Plans coverage and utilization reports.

## 🔴 Level 3 - Architect: designing with it

### Build a commitment strategy in layers

```mermaid
flowchart TB
    subgraph L3[Top layer: spiky and temporary]
      SP1[Spot and On-Demand]
    end
    subgraph L2[Middle layer: predictable, changes slowly]
      SP2[1-year Compute Savings Plan]
    end
    subgraph L1[Base layer: always on for years]
      SP3[3-year EC2 Instance Savings Plan or Standard RI]
    end
    L1 --> L2 --> L3
```

Guidelines:

- Commit only to your **minimum steady usage** (look at the lowest 30-day hourly spend), usually 60-80% of the baseline.
- Prefer **Compute Savings Plans** when you are migrating to new generations, containers, Fargate or Lambda.
- Use **EC2 Instance** plans or Standard RIs only for very stable, family-specific workloads.
- Review monthly. Buy in small steps (laddering) rather than one giant purchase.
- Central teams buy in the **management account**; discounts are shared across the organization (can be turned off per account).

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| On-Demand | Max flexibility | Highest price | New, unknown or short workloads |
| Compute Savings Plan | Flexible across family, Region, Fargate, Lambda | Smaller discount than EC2 plan | Fleets that change often |
| EC2 Instance Savings Plan | Bigger discount | Locked to a family and Region | Stable, known workloads |
| Standard RI | Biggest discount (zonal can reserve capacity) | Rigid; sold on a marketplace if unused | Very stable, long-term |
| Spot | Cheapest | Interruptions | Fault-tolerant jobs |
| Capacity Reservation | Guaranteed capacity | Paid even if unused | Launch events, DR, GPUs |
| Dedicated Host | Licence reuse, compliance | Expensive, complex | BYOL, regulation |
| Graviton | Cheaper per unit | Needs arm64 builds | New services, containers |

### Capacity and availability thinking

- **Capacity is per instance type, per AZ.** Being flexible on type and AZ is the strongest protection against "insufficient capacity" errors.
- **Spot + On-Demand fallback:** use an Auto Scaling group or EC2 Fleet with several pools so a Spot shortage falls back to On-Demand.
- **Reserved capacity for DR:** if your DR plan needs 50 instances in another Region within minutes, hold ODCRs there. Otherwise you compete with everyone else in a Regional event.
- **SLA:** purchasing option does not change the EC2 SLA terms, but Spot has no availability promise at all.

### Security and governance

- Use **Service Control Policies (SCPs)** to deny expensive or unapproved instance types (for example, deny `p5.*` outside the ML account) and to restrict Regions.
- Use **IAM condition keys** such as `ec2:InstanceType` and `ec2:Region` to limit who can launch what.
- Require tags on launch (tag policies and `aws:RequestTag`) so every instance has an owner and cost centre.
- Dedicated tenancy and Nitro Enclaves for compliance.

Example policy fragment that only allows small types:

```json
{
  "Effect": "Deny",
  "Action": "ec2:RunInstances",
  "Resource": "arn:aws:ec2:*:*:instance/*",
  "Condition": {
    "StringNotLike": { "ec2:InstanceType": ["t3.*", "t4g.*", "m7g.large"] }
  }
}
```

### Networking angle

Network bandwidth scales with size. Small types have "up to" burst bandwidth; larger sizes have a sustained rate. EBS bandwidth is also capped per type. If a database is slow, check **EBS-optimized throughput and IOPS limits of the instance** as well as the volume's limits ([037](../037-ebs-volumes/README.md)).

### Cost levers (ranked)

1. **Turn off what is not used** (schedules, delete orphaned resources).
2. **Right-size** (Compute Optimizer).
3. **Move to the newest generation / Graviton.**
4. **Spot** for every tolerant workload.
5. **Savings Plans** for the stable base.
6. **Cut data transfer and public IPv4 use.**
7. **Review licence costs** (BYOL, Linux instead of Windows, open-source databases).

### Quotas and limits

- vCPU-based **On-Demand quotas** per family group per Region, and a separate **Spot vCPU** quota. New or small accounts start low, and GPU families may start at zero.
- Quota increases can take hours to days; ask early.
- **Savings Plans:** commitments cannot be cancelled (a narrow return window exists soon after purchase for small plans; read the current Savings Plans user guide for the rule).
- ODCR limits per Region and per type; some types require approval.

### When NOT to buy commitments

- The workload is a pilot or may move to serverless within a year.
- Usage is unpredictable (use On-Demand/Spot, or a very small plan).
- You are about to switch architecture (for example, to containers on Fargate; a Compute Savings Plan still helps there).

### Alternatives and other clouds

| AWS | GCP | Azure |
|---|---|---|
| On-Demand | On-demand (pay as you go) | Pay as you go |
| Savings Plans / RIs | Committed Use Discounts; automatic Sustained Use Discounts on some types | Reservations, Azure Savings Plan |
| Spot | Spot VMs | Spot VMs |
| Capacity Reservation | Reservations | Capacity Reservations |
| Dedicated Host | Sole-tenant nodes | Dedicated Host |
| Graviton | Axion / Tau T2A (Arm) | Cobalt (Arm) |

### Anti-patterns

- Buying a 3-year All-Upfront plan for a workload that will be rewritten next quarter.
- Running Spot with a single instance type and a single AZ.
- Using an oversized type "to be safe" and never reviewing it.
- Staying on old generations because "it works".
- Standing up GPU capacity with On-Demand during peak demand without a reservation.
- Using Dedicated Hosts without checking that the licence actually needs them.
- Forgetting that a Savings Plan covers compute only, not EBS or data transfer.

## 🌍 Real-world example

**Company:** an image-processing startup. Two workloads:

1. **API tier:** always on, 10 instances of `m6i.xlarge`, steady 24/7.
2. **Thumbnail workers:** run from a queue, anywhere from 0 to 200 instances, each job 2 to 4 minutes.

**Before:** everything On-Demand. Monthly compute about $9,000.

```mermaid
flowchart LR
    U[Uploads] --> Q[SQS queue]
    Q --> W[Worker ASG on Spot, 12 instance types]
    U --> API[API ASG, 10 baseline on Savings Plan]
    W --> S3[(S3 results)]
    API --> S3
```

**Changes and reasoning:**

- API tier: moved to Graviton `m7g.xlarge` (about 15-20% cheaper per unit of work in their test) and covered by a 1-year Compute Savings Plan sized to 10 instances. Saving roughly 35-40% on that tier.
- Workers: moved to Spot across 12 instance types and 3 AZs. Jobs are idempotent: if an instance is interrupted, the message returns to the queue after the visibility timeout and another worker finishes it. Saving about 65-70% on that tier.
- Added AWS Budgets alerts and Compute Optimizer reviews each month.

**Result:** monthly compute fell from about $9,000 to about $4,500 (illustrative). Risk was low because the commitment only covers the stable API base, and the interruptible part is on Spot.

## 🧹 Clean up

If you ran the Spot or Capacity Reservation examples:

```bash
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0
aws ec2 cancel-capacity-reservation --capacity-reservation-id cr-0123456789abcdef0
```

Do **not** buy a Savings Plan to practise: it cannot be cancelled. Use the Pricing Calculator and the Recommendations page instead.

## ⚠️ Common mistakes

- **Buying commitments before measuring** (or before right-sizing).
- **Over-committing** to 100% of peak instead of the steady base.
- **Spot with no interruption handling.**
- **Believing Spot needs a bid.** It does not (since 2017).
- **Choosing by price alone** and forgetting Arm compatibility or licence costs.
- **Mixing up Capacity Reservation and Savings Plan:** one holds capacity, the other discounts price.
- **Leaving T instances in unlimited mode** with constant high CPU.
- **Ignoring Spot vCPU quotas** until the job fails.
- **Not tagging**, so no one can see which team uses which plan.

## ✅ Check yourself

**Beginner**

1. What does `c7g.2xlarge` tell you?
2. Which purchase option can be interrupted with 2 minutes' notice?
3. What is the main difference between On-Demand and a Savings Plan?

**Architect**

4. Your fleet changes instance families every quarter and also uses Fargate. Which commitment fits?
5. How do you reduce the chance of Spot interruptions for a large batch job?

<details>
<summary>Answers</summary>

1. Compute-optimized family, generation 7, Graviton (Arm) processor, size 2xlarge (8 vCPU).
2. Spot Instances.
3. On-Demand has no promise and full price. A Savings Plan commits you to an hourly spend for 1 or 3 years in return for a lower price.
4. A Compute Savings Plan, because it applies across families, Regions, Fargate and Lambda.
5. Diversify across many instance types and AZs, use the price-capacity-optimized strategy, enable capacity rebalancing, and checkpoint work.
</details>

## 🎤 Interview questions

<details>
<summary>1. Savings Plans vs Reserved Instances?</summary>

Both discount in return for a 1 or 3-year commitment. Savings Plans commit to dollars per hour and are more flexible (especially Compute plans across family, Region and service). RIs commit to a specific configuration; zonal RIs also reserve capacity. AWS recommends Savings Plans for new commitments.
</details>

<details>
<summary>2. How would you run a batch workload cheaply and safely?</summary>

Spot Instances in an Auto Scaling group or EC2 Fleet with many instance types and AZs, price-capacity-optimized strategy, work pulled from a queue, idempotent tasks and checkpoints, plus handling of the 2-minute notice.
</details>

<details>
<summary>3. When do you use a Dedicated Host?</summary>

When licences are per-socket or per-core and need a visible physical server, or when regulation needs single-tenant hardware with host-level control.
</details>

<details>
<summary>4. What is the difference between a Capacity Reservation and a Savings Plan?</summary>

A Capacity Reservation guarantees capacity in one AZ but gives no discount. A Savings Plan gives a discount but no capacity guarantee. They can be combined.
</details>

<details>
<summary>5. How do you choose an instance type for a new app?</summary>

Identify the bottleneck (CPU, memory, I/O, network), pick the matching family and latest generation, test Graviton, load test, start modest, then use Compute Optimizer and monitoring to tune.
</details>

## 📚 Official docs

- [Amazon EC2 instance types](https://aws.amazon.com/ec2/instance-types/)
- [Amazon EC2 pricing](https://aws.amazon.com/ec2/pricing/)
- [Savings Plans User Guide](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html)
- [Spot Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html)
- [On-Demand Capacity Reservations](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-capacity-reservations.html)
- [AWS Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html)

## 🔗 Related topics

- Previous: [034-ec2](../034-ec2/README.md)
- Next: [036-amis-and-user-data](../036-amis-and-user-data/README.md)
- Related: [040-launch-templates](../040-launch-templates/README.md), [041-auto-scaling-groups](../041-auto-scaling-groups/README.md), [043-aws-batch](../043-aws-batch/README.md)
