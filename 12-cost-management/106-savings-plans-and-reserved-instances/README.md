# 106. Savings Plans and Reserved Instances

> Savings Plans and Reserved Instances are discounts you earn by promising AWS a steady amount of usage for 1 or 3 years. You use them once your workload is stable and you want to pay less than On-Demand prices.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** Free (the lab only reads recommendations; do NOT click Purchase)

---

## 🧠 In plain English (real-world analogy)

Think of a **gym membership versus paying per visit**. Paying per visit (On-Demand) is flexible but expensive if you go every day. A one-year membership (commitment) is much cheaper per visit, but you pay for it even on days you stay home.

A **Reserved Instance (RI)** is like a membership for one specific gym, one specific machine, and one specific time slot. A **Savings Plan** is like a membership that says "I will spend $10 an hour at any gym in the chain" and it works wherever you actually go.

| Gym analogy | AWS term |
|---|---|
| Paying per visit | **On-Demand** pricing |
| "I promise to spend $X per hour" | **Savings Plan** (a dollar-per-hour commitment) |
| "I promise to use this exact machine" | **Reserved Instance** (a commitment to a specific instance configuration) |
| 1-year or 3-year contract | **Term** |
| Paying all upfront, part, or monthly | **Payment option** (All, Partial, No Upfront) |
| Unused membership hours are lost | **Unused commitment** (you still pay) |
| Selling your membership to someone else | **RI Marketplace** (RIs only, not Savings Plans) |

> 💡 **Where the analogy breaks:** you cannot cancel or sell a Savings Plan. Once bought, the commitment stays for the whole term. Also, the discount is applied automatically to your bill. You never "show your card".

---

## 🤔 Why does this exist?

- **AWS wants predictable revenue.** It gives you a lower price in exchange for a promise. It can plan data center capacity better.
- **Most real workloads have a steady base.** A web app might always need 10 servers, even if peak needs 30. Paying On-Demand for the base wastes money.
- **On-Demand is a premium for flexibility.** If you do not need that flexibility, you are overpaying by roughly 30-70%.
- **Old RIs were too rigid.** Savings Plans were created so that a change of instance family, region or even service (EC2 to Fargate) does not destroy your discount.

---

## ⚡ In one minute

- **On-Demand** = pay per second/hour, no promise, highest price.
- **Savings Plans (SP)** = commit to $/hour for 1 or 3 years. Everything up to that amount gets a discounted rate.
- **Reserved Instances (RI)** = commit to a specific instance type in specific region/OS (EC2) or a database engine/class (RDS and others) for 1 or 3 years.
- Typical discounts: up to about 66% (Compute SP), up to about 72% (EC2 Instance SP and 3-year RIs). Exact numbers depend on instance, term and payment. Check the pricing page.
- Anything above your commitment is billed On-Demand. Anything below is wasted.
- **Rule of thumb:** commit to the steady floor of your usage, not the peak.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **On-Demand** | Standard price. No contract. Pay for what you run. |
| **Commitment** | The promise: for Savings Plans a dollar-per-hour figure (for example $5/hour). |
| **Term** | Length of the promise: 1 year or 3 years. |
| **Payment option** | **All Upfront** (best discount), **Partial Upfront**, **No Upfront** (monthly, smallest discount). |
| **Compute Savings Plan** | Flexible plan that covers EC2, Fargate and Lambda across families, sizes and Regions. |
| **EC2 Instance Savings Plan** | Cheaper plan tied to one instance family in one Region (for example m7g in us-east-1). |
| **Database Savings Plan** | 1-year no-upfront dollar-per-hour plan for managed databases (Aurora, RDS, DynamoDB and more). |
| **SageMaker AI Savings Plan** | Commitment plan for SageMaker AI usage. |
| **Reserved Instance (RI)** | Older, more rigid discount tied to specific instance attributes. |
| **Standard RI** | Bigger discount, limited changes, can be sold on the RI Marketplace. |
| **Convertible RI** | Smaller discount, can be exchanged for other convertible RIs of equal or greater value. |
| **Coverage** | Percent of your eligible usage that is covered by commitments. |
| **Utilization** | Percent of your commitment that you actually used. Aim for near 100%. |
| **Normalization factor** | How RI size flexibility counts a larger instance (a large counts as 2 smalls, and so on). |
| **Payer account** | The AWS Organizations management account that receives the bill. |

---

## 🟢 Level 1 - Beginner: the basics

### How AWS bills compute (the theory)

Every hour, AWS adds up what you ran. Each running resource has a **list price** (On-Demand). Your bill is the sum of usage times price. Commitment discounts do not change what you run. They change the **price applied to usage after the fact**.

Think of it as two steps at the end of each hour:

1. AWS computes the On-Demand cost of each eligible resource.
2. AWS applies your Savings Plans and RIs to the usage that benefits most (highest discount first). Whatever is left over is charged at On-Demand.

So there is no "attach this plan to that server" action. You never touch your EC2 instances. This is why buying a plan is a pure finance decision. It cannot break your application.

```mermaid
flowchart LR
  U[Hourly usage<br/>EC2 Fargate Lambda] --> M{Matches a<br/>commitment?}
  M -- yes --> D[Discounted rate<br/>Savings Plan or RI]
  M -- no --> O[On-Demand rate]
  D --> B[Monthly bill]
  O --> B
```

### Savings Plans: how a $ commitment works

Suppose you buy a Compute Savings Plan for **$5 per hour** (this is the **discounted** dollars you commit to spend, not On-Demand dollars).

- In an hour where your eligible usage costs $7 at the discounted rate, AWS charges $5 against the plan and the other $2 at the discounted/On-Demand rate that applies to what is left.
- In an hour where your usage costs only $3 at discounted rates, you still pay $5. The extra $2 is **wasted**.

That is the whole risk: **you pay the commitment every hour, used or not.**

### Types at a glance

| Option | Covers | Flexibility | Best-case discount (approx.) |
|---|---|---|---|
| **Compute Savings Plan** | EC2 (any family, size, Region, OS), Fargate, Lambda | Highest | up to about 66% |
| **EC2 Instance Savings Plan** | One EC2 instance family in one Region | Medium (size and OS can change) | up to about 72% |
| **Database Savings Plan** | Aurora, RDS, DynamoDB, ElastiCache, DocumentDB, Neptune, Keyspaces, Timestream, DMS, and OpenSearch Service | High across engines and Regions | up to about 35% (1-year, no upfront only) |
| **SageMaker AI Savings Plan** | SageMaker AI instance usage | High across families and components | up to about 64% |
| **Standard RI** | One instance config | Low | similar to EC2 Instance SP |
| **Convertible RI** | Exchangeable config | Medium | lower than Standard |

Numbers are the maximums AWS publishes in its documentation. Your real discount depends on instance, Region, OS, term and payment. Always check the pricing page or the recommendation shown in the console.

### What is NOT covered

- **Spot Instances** already have their own discount. Savings Plans do not make them cheaper.
- Amazon EKS **control plane** fees (the cluster fee) are not discounted. The EC2 nodes under it are.
- Data transfer, storage (S3, EBS), and most other services are not covered by compute plans.
- Older database generations may not be eligible for Database Savings Plans. Check current rules.

### Your first look (read-only lab)

Cost to practice: **free**. You will only look at recommendations. Do not purchase.

**Console steps (us-east-1 is the example, but billing is global)**

1. Sign in with a user who has Billing access (the root user or an admin with billing permission activated).
2. Open **Billing and Cost Management**.
3. In the left menu under **Savings Plans**, choose **Recommendations**.
4. Pick **Compute Savings Plans**, **1-year**, **No upfront**, **Based on the past 30 days**.
5. Read the card: recommended hourly commitment, estimated monthly savings, and **estimated savings percentage**.

**CLI equivalent**

```bash
aws ce get-savings-plans-purchase-recommendation \
  --savings-plans-type COMPUTE_SP \
  --term-in-years ONE_YEAR \
  --payment-option NO_UPFRONT \
  --lookback-period-in-days THIRTY_DAYS
```

(Cost Explorer APIs live in us-east-1. The first call may cost $0.01 per API request on some accounts. That is tiny but not zero.)

✅ **You should see:** either a JSON `SavingsPlansPurchaseRecommendation` with `HourlyCommitmentToPurchase` and `EstimatedMonthlySavingsAmount`, or an empty list/"no recommendations" message if the account has little steady compute usage. A new empty sandbox account will usually show nothing.

**What just happened?** AWS Cost Explorer looked at your past hourly usage, found the steady floor, and calculated how much you would have saved if you had committed to that floor. It did not buy anything.

---

## 🟡 Level 2 - Practitioner: using it for real

### How the discount is applied (under the hood)

Every hour, billing runs a matching engine. In plain words:

1. **Reservations first.** Standard and Convertible RIs that match an instance exactly (or by size flexibility) are applied first.
2. **Then Savings Plans, best discount first.** EC2 Instance and SageMaker plans (more specific) go before Compute plans. Within a plan type, AWS applies the commitment to the usage with the highest savings percentage first.
3. **Leftover** is billed On-Demand.

Because of this ordering, buying an EC2 Instance Savings Plan and a Compute Savings Plan together works naturally. The specific one eats its matching usage, the flexible one catches the rest.

**Size flexibility for RIs.** Linux/shared-tenancy RIs within an instance family in a Region apply across sizes using a **normalization factor** (for example a `large` counts as 4 units, an `xlarge` as 8). One `m5.xlarge` RI can cover two `m5.large` instances. Windows and some other combinations do not get size flexibility.

### RIs for databases

For databases you can still buy **RDS/ElastiCache/OpenSearch/Redshift Reserved Instances**. They are tied to engine, instance class and Region (RDS size flexibility exists for most open-source engines). Newer **Database Savings Plans** are the simpler alternative for many cases, with these key constraints to remember:

- 1-year term only, no upfront only.
- Latest instance generations (check the current docs for the exact eligibility rule).
- Serverless usage (Aurora Serverless v2, DynamoDB on-demand and so on) is also covered, with a bigger discount than provisioned.

### Choosing a payment option

| Option | What you pay | Discount | Cash-flow |
|---|---|---|---|
| No Upfront | Hourly charge across the term | Lowest | Best (no big bill) |
| Partial Upfront | About half upfront, rest hourly | Middle | Medium |
| All Upfront | Whole amount at purchase | Highest | Worst up front |

The gap between No Upfront and All Upfront is often a few percentage points. If your finance team values cash, No Upfront is a fine default.

### Mini scenario 1: right-sizing the commitment

Your steady EC2 spend, at discounted rates, per hour over the last 30 days looks like this:

| Hour of day | Spend ($/hour) |
|---|---|
| Night (00-06) | 4.20 |
| Day (07-18) | 9.80 |
| Evening (19-23) | 6.10 |

The **minimum** hourly spend is about $4.20. A safe commitment is around **$4 per hour**. Committing $9 per hour would be wasteful at night (you would pay $9 for $4.20 of use).

A slightly bolder approach: commit near the **20th-30th percentile** of your hourly usage. Under that line you waste nothing. AWS's recommender chooses a commitment by simulating the past and picking the value that maximizes savings, and you can check the "hourly commitment" curve in the console to see the effect.

### Mini scenario 2: purchase with the CLI

Many teams use the console. The CLI needs a plan offering ID first.

```bash
# 1) Find an offering (read-only)
aws savingsplans describe-savings-plans-offerings \
  --plan-types Compute \
  --payment-options "No Upfront" \
  --durations 31536000 \
  --currencies USD

# 2) Purchase (THIS COSTS REAL MONEY AND CANNOT BE UNDONE)
aws savingsplans create-savings-plan \
  --savings-plan-offering-id <offering-id-from-step-1> \
  --commitment 4.0
```

Always double check `--commitment` is dollars **per hour**. Typing 40 instead of 4.0 is an expensive typo. AWS has a return window described below, but do not rely on it.

### Return window and queued purchases

- A Savings Plan you bought by mistake can be **returned within 7 days** of purchase **and** within the same calendar month. After that it cannot be cancelled. There are usage limits on how many returns you can do, so check the current docs.
- You can **queue** a purchase for a future date (for example the first day of next month) so that you do not buy into the middle of the month and lose the return window.
- RIs cannot be returned. Standard RIs can be sold on the **RI Marketplace** (you need a US bank account and some other requirements to be a seller).

### Integrations with other AWS services

| Service | How it connects |
|---|---|
| **AWS Organizations** | Plans bought in the management account (or a member) are **shared** across all accounts in the organization by default. You can turn sharing off per account in billing preferences. |
| **Cost Explorer** | Reports for **Coverage** and **Utilization**, plus recommendations. |
| **AWS Budgets** | You can create **Savings Plans utilization** and **coverage** budgets with alerts. |
| **Cost and Usage Report (CUR)** | Fields show which line items were covered by which plan. |
| **Compute Optimizer** | Right-size first, then commit. See the Compute Optimizer topic. |
| **EKS, ECS, EMR** | The EC2 instances underneath count. Fargate counts for Compute SP. |
| **Lambda** | Covered by Compute SP (duration and provisioned concurrency, not requests). |

### Monitoring: coverage and utilization

Two numbers decide whether you are doing well:

| Metric | Meaning | Healthy range |
|---|---|---|
| **Utilization** | Used commitment / purchased commitment | 95-100% |
| **Coverage** | Covered usage / eligible usage | 60-85% for most steady workloads |

Console: **Billing and Cost Management > Savings Plans > Utilization report** and **Coverage report**.

CLI:

```bash
aws ce get-savings-plans-utilization \
  --time-period Start=2026-11-01,End=2026-12-01

aws ce get-savings-plans-coverage \
  --time-period Start=2026-11-01,End=2026-12-01
```

Set a budget alert if utilization drops below, say, 90%.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Utilization 60% | Over-committed, or workload shrank or migrated to Spot | Stop buying more. Let it run. Shift other workloads to use it (Compute SP is flexible). |
| Coverage low but utilization 100% | Under-committed | Add a small extra plan in steps. |
| RI shows "unused" but you run the instance | Mismatch of Region, platform (Linux vs Windows), tenancy or AZ scope | Check RI attributes. Zonal RIs only apply in one AZ. |
| No recommendation appears | Not enough history, or usage too spiky | Wait 30 days of usage or change lookback window. |
| Discount not visible in another account | Sharing turned off, or plan bought in a different organization | Check Billing preferences for discount sharing. |
| `AccessDenied` on Savings Plans pages | Missing IAM permissions or billing access not activated for IAM users | Enable "IAM user and role access to Billing information" in account settings and add `savingsplans:*` and `ce:*` permissions. |

---

## 🔴 Level 3 - Architect: designing with it

### Decision framework

1. **Right-size first.** Committing before cleaning wastes money for years. Use Compute Optimizer, delete idle resources, move batch to Spot.
2. **Measure the stable floor.** Use at least 30-60 days of hourly data, and think about seasonal peaks and migrations planned in the term.
3. **Buy the flexible kind first.** Start with Compute Savings Plans for your floor.
4. **Layer specifics.** Add EC2 Instance SPs only for families you are sure to keep (databases on EC2, big stable fleets).
5. **Use Database Savings Plans for managed data stores** if you may change engines or Regions.
6. **Ladder purchases.** Buy 1-year plans in monthly or quarterly chunks so they expire at different times. This avoids a cliff and lets you adjust.
7. **Review every month.** Utilization and coverage are your scorecard.

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **On-Demand** | Zero commitment | Highest price | New, spiky or short-lived workloads |
| **Compute Savings Plan** | Flexible across family, Region, OS, service (EC2, Fargate, Lambda) | Lower max discount than EC2 Instance SP | Default for most organizations, container and serverless mixes |
| **EC2 Instance Savings Plan** | Higher discount | Locked to one family and Region | Stable fleet on a known family |
| **Database Savings Plan** | Covers many database services, engine and Region flexible | 1-year only, no upfront only, newer generations only, lower discount | Modern managed-database estates |
| **Standard RI** | Large discount, marketplace resale | Rigid | Older services without a Savings Plan (for example some Redshift, OpenSearch, ElastiCache cases) |
| **Convertible RI** | Can be exchanged | Lower discount, exchange rules | Rare now; Compute SP is usually better |
| **Spot Instances** | Deepest discount | Interruptions | Fault-tolerant batch, CI, stateless workers |
| **Capacity Reservations** | Guarantee capacity in an AZ | Pay even if unused; no discount by itself | Must-have capacity during events or DR (combine with a Savings Plan for price) |

### Key architect insight: discounts are not capacity

Savings Plans and **regional** RIs give **price**, not **guaranteed capacity**. A **zonal** RI does reserve capacity in one AZ. For guaranteed capacity use **On-Demand Capacity Reservations** (and apply a Savings Plan to bring the price down). This matters for disaster recovery: if your DR Region has no reserved capacity, it may not have the servers when everyone fails over at once.

### Organization-level strategy

- **Centralize purchasing** in the management account or a dedicated FinOps account so that commitments are pooled across all accounts. Pooling raises utilization.
- Use **Cost allocation** (tags and cost categories) and the CUR to charge teams for their share. See the Cost Explorer and CUR topic.
- Decide a **showback or chargeback** model for discounts. Without one, a team that migrated away from EC2 is blamed for "wasting" a plan bought for everyone.
- **Reserved Instance and Savings Plans sharing** can be disabled per account if a legal entity must keep its discount separate.
- Beware of **migration events**: moving EC2 to Lambda or containers is fine under Compute SP, but moving to a service not covered (for example a SaaS or S3 heavy architecture) strands the commitment.

### Risk management

| Risk | Mitigation |
|---|---|
| Workload shrinks or is decommissioned | Commit to only 60-80% of the floor. Ladder 1-year terms. |
| Architecture shifts to Graviton or newer families | Use Compute SP (family agnostic) rather than EC2 Instance SP. |
| Moves to Spot or serverless | Compute SP covers Fargate and Lambda. Plan the mix. |
| Price drops (AWS cuts On-Demand prices) | Commitments are in dollars, so a price cut means you get more usage per dollar. Shorter terms limit regret. |
| Over-buying due to a one-off spike | Use at least 30-60 days of data and look at the minimum hourly spend, not the average. |
| Accounting treatment | All Upfront is a prepaid asset. Talk to finance. |

### Security and IAM

Controlling who can buy is important: a single mistyped purchase can be a six-figure obligation.

- Require a special role for purchases. Give only that role `savingsplans:CreateSavingsPlan` and `ec2:PurchaseReservedInstancesOffering` and similar.
- Use an **SCP** (Service Control Policy, an Organizations guardrail) to deny purchase actions in all accounts except the FinOps account.
- Give normal engineers read-only: `savingsplans:Describe*`, `ce:Get*`.
- CloudTrail records purchases. Alert on `CreateSavingsPlan` events with EventBridge.

Example SCP (deny purchases outside the FinOps account is done by attaching it to all other OUs):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyCommitmentPurchases",
      "Effect": "Deny",
      "Action": [
        "savingsplans:CreateSavingsPlan",
        "ec2:PurchaseReservedInstancesOffering",
        "rds:PurchaseReservedDBInstancesOffering"
      ],
      "Resource": "*"
    }
  ]
}
```

### Quotas and limits to know

- Savings Plans have a purchase limit that depends on your account history and a **queued purchases** limit. Check Service Quotas or the Savings Plans user guide for current values.
- RI purchase limits per Region per month exist for new accounts.
- Savings Plans terms: 1 or 3 years (Database Savings Plans: 1 year only).
- Commitment is per hour in USD, with up to 2 decimals.

### When NOT to use commitments

- Proofs of concept, short projects (under 6-9 months of use).
- Workloads about to be migrated to a service not covered by the plan.
- Usage that is almost all Spot.
- Companies with no cost visibility. Fix tagging and right-sizing first.
- Break-even idea: with a 30% discount, you must use the commitment at least about 70% of hours to come out ahead versus On-Demand.

### Alternatives and equivalents

| Concept | AWS | Google Cloud | Azure |
|---|---|---|---|
| Flexible dollar commitment | Compute Savings Plan | Flexible committed use discounts (spend-based) | Azure Savings Plan for compute |
| Resource commitment | Reserved Instances / EC2 Instance SP | Resource-based committed use discounts | Azure Reservations |
| Automatic discount for steady use | None (you must buy) | Sustained use discounts (on some older machine types) | None |
| Deep discount for interruptible | Spot | Spot VMs | Spot VMs |

### Anti-patterns

- Buying 3-year All Upfront for everything in month one.
- Committing at the **average** instead of the **minimum** hourly usage.
- Buying EC2 Instance SPs before moving to Graviton, then moving.
- Not monitoring utilization after purchase.
- Letting each team buy their own plans (low pooled utilization).
- Using commitments to hide waste (the idle servers are still idle).

---

## 🌍 Real-world example

**Company:** an online retailer with 40 AWS accounts. Monthly compute bill was about $120,000, all On-Demand.

1. **Clean first.** Compute Optimizer found over-sized instances. Right-sizing and deleting idle dev servers cut the bill to about $95,000 (a 21% drop with no commitment).
2. **Measure the floor.** Hourly spend at On-Demand rates never dropped below about $85 per hour, which was roughly $62,000 per month. After applying a ~30% discount, the floor at discounted rates was around $60 per hour.
3. **Commit.** The FinOps team bought a **Compute Savings Plan of $55 per hour (1-year, No Upfront)**, a bit under the floor. They also queued a second $15 per hour plan for three months later, to ladder.
4. **Result.** Utilization stayed at 98%. Coverage reached about 68% of eligible usage. Monthly savings were about $15,000 (roughly $180,000 per year).
5. **Review.** In month 4 the team moved 20% of workloads to Fargate. Because a Compute plan covers Fargate, utilization stayed at 97%. A pure EC2 Instance plan would have dropped.

```mermaid
flowchart TD
  A[Right-size with<br/>Compute Optimizer] --> B[Measure hourly floor<br/>30-60 days]
  B --> C[Buy Compute SP<br/>about 80% of floor]
  C --> D[Monitor coverage<br/>and utilization]
  D --> E{Utilization<br/>below 90%?}
  E -- yes --> F[Pause buying<br/>shift workloads in]
  E -- no --> G[Ladder another<br/>small plan]
  G --> D
```

Reasoning: the order (clean, measure, commit, review) protects against paying for waste, and the ladder keeps the option to change course.

---

## 🧹 Clean up

The lab was read-only, so nothing is running. To be safe:

1. In **Billing and Cost Management > Savings Plans > Inventory**, confirm the list is empty (or lists only what you intended).
2. If you accidentally bought one, open it in **Inventory** and look for the **Return** option. It is only available within 7 days and within the same calendar month. If it is not available, contact AWS Support.
3. Check **Savings Plans > Purchase** for any **queued** purchases and delete them.

```bash
aws savingsplans describe-savings-plans
aws savingsplans describe-savings-plans --states queued
```

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Committing before right-sizing | You lock in waste | Clean, then commit |
| Committing to peak usage | Pay for idle hours | Commit to the floor |
| Choosing a 3-year All Upfront by default | Big cash, little room to change | Start 1-year No Upfront |
| Ignoring utilization | Silent waste | Budget alert under 90% |
| Buying EC2 Instance SP during a migration | Stranded plan | Use Compute SP |
| Expecting capacity guarantees | Plans only change price | Use Capacity Reservations |
| Forgetting RI exchanges and sales rules | Stuck RIs | Know Standard vs Convertible |
| Assuming Savings Plans cover Spot or EKS fee | They do not | Read the coverage list |
| Per-team purchases | Low pooled use | Central FinOps purchasing |

---

## ✅ Check yourself

**Beginner**

1. What is the main difference between On-Demand and a Savings Plan?
2. What happens if you commit $5/hour but only use $3/hour of eligible compute?
3. Which Savings Plan covers EC2, Fargate and Lambda?

**Architect**

4. Your fleet's hourly spend swings between $40 and $100. How much do you commit, and why?
5. You plan to migrate from m5 to Graviton next quarter. Which plan type and why?

<details>
<summary>Answers</summary>

1. On-Demand has no commitment and the highest price. A Savings Plan trades a 1 or 3-year hourly dollar commitment for a lower price.
2. You still pay $5 for that hour. The unused $2 is wasted.
3. The Compute Savings Plan.
4. Commit near the floor, around $40 at discounted rates, perhaps 80-90% of it. Cover the rest by On-Demand or a later small plan. Committing to $100 wastes money in all low hours.
5. A Compute Savings Plan, because it ignores instance family. An EC2 Instance SP would be tied to m5 and would strand.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. Savings Plans vs Reserved Instances?</summary>

Savings Plans commit to dollars per hour and apply automatically across eligible usage. RIs commit to a specific instance configuration. Savings Plans are more flexible. RIs still matter for some services and for resale on the marketplace (Standard RIs).
</details>

<details>
<summary>2. How do you decide how much to commit?</summary>

Right-size first, then look at at least 30-60 days of hourly usage. Commit to the stable floor (often 70-90% of it), and ladder future purchases.
</details>

<details>
<summary>3. Do Savings Plans guarantee capacity?</summary>

No. They only change price. Zonal RIs or On-Demand Capacity Reservations guarantee capacity.
</details>

<details>
<summary>4. What happens to unused commitment?</summary>

You still pay it. It is a sunk cost for the term, so utilization monitoring matters.
</details>

<details>
<summary>5. How would you protect against accidental large purchases?</summary>

Limit purchase permissions to a FinOps role, use an SCP to deny the actions elsewhere, alert on CloudTrail purchase events, and queue purchases for the start of the month to keep the return window.
</details>

<details>
<summary>6. Which plan if a team is moving from EC2 to Fargate and Lambda?</summary>

Compute Savings Plan, because it covers all three and ignores family, Region and OS.
</details>

---

## 📚 Official docs

- [What are Savings Plans?](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html)
- [Savings Plans types](https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html)
- [Savings Plans FAQs](https://aws.amazon.com/savingsplans/faq/)
- [Database Savings Plans pricing](https://aws.amazon.com/savingsplans/database-pricing)
- [Reserved Instances for EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-reserved-instances.html)

---

## 🔗 Related topics

- Previous: [Budgets and alerts](../105-budgets-and-alerts/README.md)
- Next: [Cost optimization and Compute Optimizer](../107-cost-optimization-and-compute-optimizer/README.md)
- Related: [Cost Explorer and CUR](../104-cost-explorer-and-cur/README.md)
- Related: [Instance types and purchasing options](../../04-compute/035-instance-types-and-purchasing-options/README.md)
- Related: [Aurora](../../05-storage-and-databases/054-aurora/README.md)
- Related: [Disaster recovery](../../14-reliability-engineering/118-disaster-recovery/README.md)
