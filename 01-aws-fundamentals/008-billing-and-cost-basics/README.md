# 008. Billing and Cost Basics

> How AWS charges you, how to see where the money goes, and the few guardrails (budgets, alerts, tags) that stop a surprise bill. Set these up on day one.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** Free (budgets and the Console views used here do not cost money; check the Budgets pricing page for action-enabled budgets beyond the free ones)

## 🧠 In plain English (real-world analogy)

AWS billing works like **utilities at home**: electricity, water and gas.

- You do not buy a power plant. You pay for the **units you use**, measured by a meter.
- Each utility has its own **rate** (cents per unit), and some have a free small allowance.
- If you leave a tap running while on holiday, the **bill** is big, even though you did nothing that day.
- You can set a **spending alert** with your provider, and you can look at a **usage chart** to see which room uses the most.
- A long-term **contract** (fixed price plan) is cheaper per unit if you promise steady use.

| Analogy | AWS term |
|---|---|
| The meter | Usage record (hours, GB, requests) |
| The rate card | Pricing page / price per unit |
| The monthly bill | Invoice |
| The tap left running | A forgotten resource (idle EC2, NAT Gateway, load balancer) |
| The spending alert | AWS Budgets alert |
| The usage chart by room | Cost Explorer grouped by service or tag |
| The fixed-price plan | Savings Plans / Reserved Instances |

**Where the analogy breaks:** home meters are slow and obvious. In AWS you can start thousands of "taps" with one command, and some meters (data transfer, requests) are invisible until the bill arrives. Also, billing data lags: charges can appear several hours later, and some appear a day or more later.

## 🤔 Why does this exist?

- Cloud turns a one-time purchase into **continuous spending**. Someone has to track it.
- Teams share accounts, so you need to know **who or what** caused a cost.
- Prices differ by service, Region and usage type. You need a way to read them.
- Mistakes (a loop that calls an API millions of times) get expensive in minutes. Alerts catch these.
- Finance teams need forecasts, chargeback and invoices. Engineers need the same data in a technical form.

## ⚡ In one minute

- You pay for what you **use**, billed per second, per hour, per GB or per request depending on the service. **No upfront cost** on the default model (On-Demand).
- **Free Tier** exists but changed in 2025. Accounts created after mid-July 2025 get a **Free plan** (credits and limits for up to six months, then upgrade) or a **Paid plan**. Older accounts have the older 12-month and always-free offers. Check [the Free Tier page](https://aws.amazon.com/free/) for your account type.
- First day: **turn on billing alerts** and create a **zero-spend or small monthly Budget**.
- **Cost Explorer** is the chart tool. **Budgets** sends alerts. **Cost and Usage Report (CUR / Data Exports)** is the raw data for deep analysis.
- **Tags** (labels like `project=shop`) must be **activated as cost allocation tags** before they appear in billing.
- Biggest early surprises: **NAT Gateway**, **public IPv4 addresses**, **data transfer out**, **idle load balancers**, **unattached EBS volumes**, and **running instances**.
- Pricing levers later: right-size, Savings Plans, Spot, storage tiers, deleting idle things.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| On-Demand | Pay the normal price per unit with no promise |
| Free Tier | Free usage or credits for new accounts. Rules depend on account creation date |
| Credits | Prepaid balance that is used up before you pay by card |
| Billing and Cost Management | The Console home for bills, budgets and cost tools |
| Invoice | The monthly document that you pay |
| Cost Explorer | Charts and filters of past and forecast cost |
| AWS Budgets | Set a spend or usage limit and get alerts or run actions |
| Cost and Usage Report (CUR) | A very detailed file of every line of cost, stored in S3. Newer tool: Data Exports |
| Cost allocation tag | A tag you activate so it shows up as a column in cost data |
| Cost Anomaly Detection | A machine-learning monitor that flags unusual spend |
| Savings Plans | A 1 or 3 year promise of $/hour spend for a lower rate |
| Reserved Instance (RI) | An older, more specific commitment for instances or databases |
| Spot | Spare capacity at a big discount that can be taken back |
| Data transfer | Bytes moving between places. Often the hidden cost |
| Consolidated billing | One bill for many accounts in an Organization |
| Blended / unblended / amortized cost | Different ways to show discounts and upfront fees |
| Payer account | The management account that pays the bill |

## 🟢 Level 1 - Beginner: the basics

### How AWS measures and bills (the theory)

Every AWS service is **metered**. When you use it, the service writes tiny usage records: "instance i-0abc ran 1 hour", "bucket my-bucket-123 stored 5 GB for 1 day", "10,000 requests made". These are gathered per account, priced using the **rate for that service, Region and usage type**, and summed into a monthly bill.

Three simple ideas explain almost every bill:

| Idea | Meaning | Example |
|---|---|---|
| **Compute is time** | You pay while it exists or runs | EC2 per second (60-second minimum) |
| **Storage is size over time** | GB-month | S3 Standard per GB-month |
| **Network is bytes moved** | Usually free in, paid out | Data transfer out to the internet |

And a fourth that creeps up: **requests and operations** (API calls, queries, messages).

```mermaid
flowchart LR
    S["Services meter your usage"] --> U["Usage records"]
    U --> P["Price = rate x quantity"]
    P --> CUR["Cost and Usage data"]
    CUR --> CE["Cost Explorer (charts)"]
    CUR --> B["Budgets (alerts)"]
    CUR --> INV["Monthly invoice"]
    TAG["Cost allocation tags"] --> CUR
```

Why it is designed this way: pay-as-you-go lets a student and a bank use the same service. The cost of that freedom is that the **customer** must watch usage.

### Where costs hide (the "common surprise" list)

| Thing | Why surprising | How to notice |
|---|---|---|
| NAT Gateway | Charged per hour plus per GB processed, even idle | Cost Explorer: service "EC2-Other", usage type contains `NatGateway` |
| Public IPv4 address | Charged per hour for every public IPv4 since early 2024, even if attached to a running resource | Usage type `PublicIPv4:InUseAddress` or idle address |
| Elastic Load Balancer | Hourly charge plus capacity units | Service "Elastic Load Balancing" |
| Stopped EC2 instance | Compute stops, but **EBS disks and Elastic IPs still cost** | EBS line in Cost Explorer |
| Unattached EBS volume / old snapshot | Billed for GB-month while sitting there | List volumes with state `available` |
| Data transfer out | Free in, paid out; cross-AZ and cross-Region also cost | Usage type `DataTransfer-Out-Bytes` |
| CloudWatch Logs | Ingestion per GB, plus storage | Chatty application logs |
| RDS / Aurora / OpenSearch / MSK | Billed per hour while running, even with no traffic | Database services at the top of the chart |

### Your first look at billing

**Cost:** Free.

**Console steps:**

1. Sign in as the root user for the first time only, or as an admin. Open the account menu, choose **Billing and Cost Management** (root, or an IAM user with billing access enabled).
2. As root, open **Account** and turn on **IAM user and role access to Billing information** so that admins need not use root for billing.
3. Open **Bills**: shows charges by service for a month. Open **Free tier** (or **Credits**): shows what is left.
4. Open **Billing preferences** and enable **PDF invoice by email**, **Free Tier usage alerts**, and **CloudWatch billing alerts** if you plan to use that older alarm method.

**Command steps** (read-only, needs billing and Cost Explorer permissions; Cost Explorer API calls cost about $0.01 each, so keep usage low). The Cost Explorer API lives in `us-east-1`.

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-12-01,End=2026-12-16 \
  --granularity MONTHLY \
  --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE \
  --region us-east-1
```

✅ **You should see** JSON with a `ResultsByTime` list, and one entry per service with an `Amount` and `Unit` of `USD`. A fresh account may show only tiny numbers or zero.

**What just happened?** The CLI asked the **Cost Explorer** service for cost grouped by service. `End` is exclusive. Data is not real-time: today's costs may be incomplete.

### Make a Budget (the most important first step)

**Console steps:**

1. Billing and Cost Management > **Budgets** > **Create budget**.
2. Choose the **Use a template (simplified)** option > **Monthly cost budget**.
3. Name `monthly-guardrail`. Amount `10` (USD) for a learning account.
4. Add your email. Create.

You now get an email when forecasted or actual spend crosses the thresholds. The "Zero spend budget" template alerts you as soon as you spend more than a tiny amount. That is perfect for a free-plan learner.

**CLI version** (replace the account id; needs two JSON files; schema is in the docs):

```bash
aws budgets create-budget \
  --account-id 123456789012 \
  --budget file://budget.json \
  --notifications-with-subscribers file://notifications.json
```

Use the Console the first time; the JSON is long and easy to mistype.

## 🟡 Level 2 - Practitioner: using it for real

### Reading the pricing model for a service

Every pricing page answers the same four questions. Ask them for every new service:

1. **What is the unit?** (hour, GB-month, million requests, vCPU-second)
2. **Is there a free allowance?** (always-free tier, or the account credits)
3. **What are the extra dimensions?** (Region, instance size, storage class, data transfer, IOPS)
4. **Is there a commitment discount?** (Savings Plans, reservations, volume tiers)

Use the **AWS Pricing Calculator** (calculator.aws) to estimate before you build. Save the estimate and share it with the team.

### Cost tools: which one when

| Tool | Answers | Use it for |
|---|---|---|
| Bills page | "What was my invoice made of?" | Month end |
| Cost Explorer | "Which service, account, tag or Region grew?" | Weekly review, trend |
| Budgets | "Tell me when it goes over X" | Guardrail, alerts |
| Cost Anomaly Detection | "Something odd happened yesterday" | Catching spikes |
| Data Exports (CUR 2.0) / legacy CUR | "Give me every line item" | Deep analysis in Athena or a BI tool |
| Cost Optimization Hub / Compute Optimizer | "What can I shrink or change?" | Rightsizing ideas |
| Trusted Advisor | "Any obvious waste or risk?" | Checks (some need a support plan) |
| Billing Conductor | Custom billing groups, pro forma rates | Resellers and chargeback |

### Mini scenario 1: tags make cost explainable

Your account has three apps. You want cost per app.

1. Define a tag standard: `app`, `env`, `owner`.
2. Apply tags at creation time (for example `aws ec2 create-tags` or a tag specification in IaC).
3. In Billing and Cost Management > **Cost allocation tags**, **activate** `app`, `env`, `owner`. This is a separate step. Tags only start appearing in cost data **after** activation, and they do **not** back-fill old data (up to 24 hours before they show).
4. In Cost Explorer, **Group by: Tag > app**.

```bash
aws ec2 create-tags --resources i-0abc1234567890def \
  --tags Key=app,Value=shop Key=env,Value=dev Key=owner,Value=team-a
```

Untagged resources show as an empty tag value. Aim for the "untagged" slice to shrink every month. Details in [011-tags-arns-and-naming](../011-tags-arns-and-naming/README.md).

### Mini scenario 2: a budget that actually acts

You want an email at 80% of $50, and a hard stop on a sandbox at 100%.

- Create a monthly cost budget of $50.
- Add alert at **80% actual** and **100% forecasted**, sent to an SNS topic and email.
- Add a **budget action** (Budgets feature): at 100%, attach an IAM or SCP policy that denies launching new resources, or stop specific EC2 instances. Actions need an IAM role that Budgets can use.

Important: Budgets **do not stop spending by themselves**. Without an action, they only notify. And because data lags, a cap can be exceeded before an alert arrives.

### Mini scenario 3: Cost Anomaly Detection

Turn on a **monitor** for "AWS services" and subscribe to an alert at an impact threshold such as $20. It uses machine learning on your usage history and sends a message that names the service, account and a likely cause. The service itself is free; you pay only for resources it reads (check the page for current terms).

### Understanding common discount models

| Model | You promise | Discount idea | Flexibility | Risk |
|---|---|---|---|---|
| On-Demand | Nothing | None | Total | Highest unit price |
| Compute Savings Plan | $X per hour for 1 or 3 years | Large discount on EC2, Fargate, Lambda | Any instance family, Region, OS | Paying for unused commitment |
| EC2 Instance Savings Plan | $X per hour for one family in one Region | Larger discount | Less flexible | Lock-in to a family |
| Reserved Instance | A specific instance (or DB) | Similar to savings plans | Low | Idle reservation |
| Spot | Nothing, but can be interrupted | Often a very large discount | Workload must tolerate interruption | Interruption |
| Free Tier / credits | Account type rules | 100% off up to a limit | Time and amount limited | Surprise once credits end |

Exact percentages change; read the Savings Plans page. Details in [035-instance-types-and-purchasing-options](../../04-compute/035-instance-types-and-purchasing-options/README.md).

### Data transfer, simply

| Path | Typical charge |
|---|---|
| Internet **into** AWS | Free |
| AWS **out** to internet | Charged per GB after a monthly free allowance (check the page) |
| Between AZs in one Region | Charged per GB (both directions) |
| Between Regions | Charged per GB |
| Same AZ, private IP | Free |
| Through a NAT Gateway | Per GB processing **plus** the transfer cost |
| S3/DynamoDB through a Gateway VPC endpoint | No endpoint charge |

Design hint: keep chatty services in the same AZ when you can, use VPC endpoints to avoid NAT fees, and put a CDN (CloudFront) in front of heavy downloads.

### Monitoring cost like you monitor systems

- Check Cost Explorer **weekly** until you trust your setup.
- Create a **CloudWatch billing alarm** or a Budget; billing metrics live in `us-east-1`.
- Use the **Free Tier usage** page to see percent used.
- Add cost to your dashboards (a "cost per customer" metric is gold).

### Troubleshooting

| Symptom / message | Meaning | Fix |
|---|---|---|
| `AccessDeniedException ... User is not authorized to perform: ce:GetCostAndUsage` | IAM user lacks Cost Explorer access, or billing access for IAM is off | Enable IAM access to billing (root), grant `ce:*` read actions |
| Cost Explorer says "You have not enabled Cost Explorer" | First use | Open Cost Explorer once to enable; data fills in about 24 hours |
| Tag does not appear in Cost Explorer | Not activated, or no usage yet | Activate it in Cost allocation tags; wait up to 24 hours |
| Bill higher than expected with nothing running | Hidden resources: NAT, EIP, EBS, snapshots, other Regions | Use Cost Explorer grouped by Region and usage type |
| Budget never emailed | Email not confirmed or threshold wrong | Check subscriptions; test with a lower threshold |
| Charges after "closing" resources | Resources in another Region, or delete failed | Check each Region; **Resource Explorer** or Tag Editor can find them |
| Free plan account locked or limited | Free plan credits ran out or plan expired | Upgrade to Paid plan or close the account |

## 🔴 Level 3 - Architect: designing with it

### FinOps design for a multi-account company

FinOps means the practice of managing cloud money as an engineering habit, shared by engineering and finance.

```mermaid
flowchart TD
    ORG["Management (payer) account"] --> A1["Prod accounts"]
    ORG --> A2["Dev accounts"]
    ORG --> A3["Shared services"]
    ORG --> CUR["Data Exports to S3 (central)"]
    CUR --> ATH["Athena / QuickSight dashboards"]
    ORG --> BU["Budgets per account and per team"]
    ORG --> AN["Anomaly Detection"]
```

Key design choices:

| Decision | Options | Pros | Cons | Choose when |
|---|---|---|---|---|
| Cost boundary | Account per team/env vs tags only | Accounts give hard separation and simple cost reports | More accounts to manage | Medium and large companies |
| Showback vs chargeback | Show costs vs bill teams | Showback is easy and social | Chargeback needs accurate tagging | Start with showback |
| Commitment strategy | None / Compute Savings Plan / Instance SP / RI | Compute SP is flexible | Needs usage forecasting | Steady baseline load |
| Where to put commitments | Payer account (sharing on) | Discounts shared across accounts | Cost attribution gets harder | Most organizations |
| Reporting | Cost Explorer only vs Data Exports + Athena | Data Exports gives line-item truth | Needs setup and skills | Once spend is material |

### Cost guardrails by layer

1. **Preventive:** Service Control Policies (SCPs) block expensive or unneeded services and Regions (see [../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)).
2. **Detective:** Budgets, Anomaly Detection, tag compliance reports.
3. **Corrective:** Budget actions, Lambda that stops dev instances at night, lifecycle rules in S3.
4. **Quota as a cost cap:** low [Service Quotas](../010-service-quotas-and-limits/README.md) in sandbox accounts limit how big a mistake can get.

### The cost levers (roughly in order of payoff)

| Lever | Example |
|---|---|
| Delete idle | Old snapshots, unattached volumes, unused load balancers, idle NAT |
| Right-size | Move an oversized instance to a smaller one (Compute Optimizer suggests) |
| Schedule | Stop dev/test at night and weekends |
| Pick the right model | Serverless for spiky, containers for steady, Graviton (Arm) instances for better price/performance |
| Storage tiers | S3 lifecycle to Infrequent Access / Glacier; gp3 instead of gp2 |
| Network design | VPC endpoints, same-AZ affinity, CloudFront caching |
| Commit | Compute Savings Plans for the stable baseline (aim for the portion you are sure to use) |
| Spot | Batch, CI, stateless workers |
| Support plan | Pay only for the level you need |

### Quotas and limits that matter for billing

- Cost Explorer: up to 13 months of history (up to 38 months can be enabled with multi-year data; check current docs). Forecast looks about 12 months ahead.
- Budgets: a number of budgets are free; action-enabled budgets have a per-day charge beyond the free allowance. Check the pricing page.
- Data lags: expect hours of delay; invoices finalize early the next month.
- Tag limits: up to 50 user-defined tags per resource; keys case-sensitive.

### Security and access

- Billing data can reveal business information. Give **read-only** billing access to many, **write** access to few.
- Use IAM actions such as `ce:*`, `budgets:*`, `aws-portal` legacy permissions have been replaced by fine-grained `billing:*`, `account:*`, `payments:*`. (If you still see `aws-portal:*` in policies, plan to migrate; check the migration guide.)
- Restrict who can change payment methods and close accounts. Keep the root user locked with MFA.

### When NOT to over-engineer

- A personal learning account only needs a **Budget** and a habit of cleaning up. Do not set up CUR + Athena.
- Do not buy a 3-year commitment before you have 3 to 6 months of stable usage.

### Alternatives and equivalents

| Idea | AWS | Google Cloud | Azure |
|---|---|---|---|
| Cost charts | Cost Explorer | Billing reports | Cost Management |
| Alerts | Budgets | Budgets and alerts | Budgets |
| Raw data | Data Exports / CUR | Billing export to BigQuery | Cost exports |
| Commitment discounts | Savings Plans / RIs | Committed use discounts | Reservations / Savings plans |
| Spare capacity | Spot | Spot VMs | Spot VMs |
| Free offer | Free Tier / credits | Free trial credits | Free account |

### Anti-patterns

- No budget at all on a personal account.
- Relying on memory to delete things. Use a clean-up script or IaC destroy.
- Tagging only after the bill is large, because past data cannot be re-tagged in reports.
- Buying a commitment to hit a discount number without checking utilization.
- Using NAT Gateways for heavy S3 traffic instead of a Gateway endpoint.
- Giving every engineer billing write access.

## 🌍 Real-world example

A small SaaS team runs one `prod` and one `dev` account with a monthly bill of about $3,200.

**Week 1 review:** Cost Explorer grouped by service shows EC2-Other at $610. Drilling into usage type shows **NAT Gateway data processing**: the app pulls images from S3 through a NAT Gateway.

**Fix:** they add an S3 **Gateway VPC endpoint** (no hourly charge) and move backup copies to a smaller instance class. NAT cost drops by about $480 a month.

**Next:** dev instances run 24/7 but are used 10 hours a day on weekdays. A schedule that stops them at 19:00 saves roughly 65% of their compute. About $300 a month.

**Then:** after four months of steady use they buy a Compute Savings Plan covering about 70% of baseline hourly compute, leaving headroom.

```mermaid
flowchart LR
    B["Bill: $3,200"] --> F1["Gateway endpoint: -$480"]
    B --> F2["Dev schedule: -$300"]
    B --> F3["Savings Plan on baseline: roughly -$350"]
    F1 --> N["New bill about $2,070"]
    F2 --> N
    F3 --> N
```

**Reasoning:** the biggest wins were not clever. They came from looking at the right chart weekly, tagging by `env`, and fixing the network path.

## 🧹 Clean up

Budgets created here are free for the first ones; delete extras to avoid action-budget fees.

```bash
aws budgets describe-budgets --account-id 123456789012
aws budgets delete-budget --account-id 123456789012 --budget-name monthly-guardrail
```

Also, in the Console: Cost Anomaly Detection > delete test monitors you do not need. Remove any resources you created while learning, in every Region you used.

## ⚠️ Common mistakes

- Assuming "stopped" means "free". Disks and Elastic IPs still bill.
- Not knowing Free Tier rules changed in 2025 and expecting the old 12-month offers on a new account.
- Thinking Budgets cap spending. They notify unless you add an action.
- Forgetting to **activate** tags for cost allocation.
- Reading the bill only at month end.
- Leaving resources in a Region you do not normally look at.
- Using the root user daily just to see billing.
- Ignoring data transfer when designing across AZs and Regions.
- Buying commitments for a workload that is about to be moved or retired.

## ✅ Check yourself

**Beginner**

1. Name three things that can cost money even when an EC2 instance is stopped.
2. What is the difference between Cost Explorer and Budgets?
3. Why might a new tag not appear in your cost report?

**Architect**

4. You need cost per product team across 40 accounts. What is your design?
5. When is a Compute Savings Plan better than Spot, and when is it not?

<details>
<summary>Answers</summary>

1. EBS volumes, Elastic IP / public IPv4 addresses, snapshots (and any attached NAT Gateway or load balancer).
2. Cost Explorer shows and analyzes past and forecast cost. Budgets alerts you (and can run actions) when cost or usage crosses a threshold.
3. Tags must be activated as cost allocation tags, and they apply only going forward after activation (up to about 24 hours to show).
4. Use an Organization with consolidated billing; account per team or environment; mandatory tags enforced by SCP or tag policy; Data Exports to a central S3 bucket queried in Athena; showback dashboards; budgets per account.
5. Savings Plans fit a steady baseline that must stay reliable and want flexibility across instance types. Spot fits interruption-tolerant, flexible work at deeper discounts. They combine: Savings Plan for the baseline, Spot for the burst.
</details>

## 🎤 Interview questions

1. **How would you stop a surprise bill in a new account?**
   <details><summary>Answer</summary>Budgets with alerts (zero-spend or small monthly), Cost Anomaly Detection, MFA on root, billing alerts, tags, Region restriction with SCPs, and a regular clean-up habit.</details>

2. **Why can NAT Gateway be an expensive surprise?**
   <details><summary>Answer</summary>It charges per hour and per GB processed, in addition to data transfer. Traffic to S3 or DynamoDB should use Gateway endpoints instead.</details>

3. **Explain Savings Plans vs Reserved Instances.**
   <details><summary>Answer</summary>Both trade a 1 or 3 year commitment for a lower rate. Compute Savings Plans commit to a dollar amount per hour with flexibility across families, Regions and services. RIs commit to specific resource attributes and are less flexible.</details>

4. **What is the difference between blended, unblended and amortized cost?**
   <details><summary>Answer</summary>Unblended is the actual charge on the day. Blended averages rates across an Organization. Amortized spreads upfront commitment fees across the term. Use amortized to see true daily cost of commitments.</details>

5. **How do you attribute cost in a shared account?**
   <details><summary>Answer</summary>Enforce tags, activate cost allocation tags, use Data Exports with Athena, and consider split cost allocation for container workloads. Better: separate accounts.</details>

## 📚 Official docs

- [What is AWS Billing and Cost Management?](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-what-is.html)
- [Managing costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [Exploring data with AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [Using cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)
- [AWS Free Tier](https://aws.amazon.com/free/)
- [AWS Pricing Calculator](https://calculator.aws/)

## 🔗 Related topics

- Previous: [007. Accounts and Organizations](../007-accounts-and-organizations/README.md)
- Next: [009. Shared responsibility model](../009-shared-responsibility-model/README.md)
- Related: [005. Free account and Free Tier](../005-setup-free-account-and-free-tier/README.md)
- Related: [011. Tags, ARNs and naming](../011-tags-arns-and-naming/README.md)
- Related: [035. Instance types and purchasing options](../../04-compute/035-instance-types-and-purchasing-options/README.md)
- Related: [024. NAT Gateway](../../03-networking-vpc/024-nat-gateway/README.md)
