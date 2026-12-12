# 002. Why AWS is used

> The real reasons companies pick AWS (speed, scale, reach, breadth, pricing options) and the honest cases where it is not the best choice.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~35 min | **Cost to practice:** Free (reading, a pricing calculator and read-only commands)

## 🧠 In plain English (real-world analogy)

Why do some people use taxis and ride-hailing apps instead of buying a car?

- A car has a big up-front cost, and it sits in the garage most of the day.
- A taxi is there when you need it, and you pay for the trip.
- For a long daily commute, owning might be cheaper.
- For a trip to another country, a local ride is far easier than shipping your own car.

AWS is the taxi fleet **plus** the garage, the mechanic and a worldwide network of cities.

| Analogy | AWS idea |
|---|---|
| Hailing a taxi in a minute | Launching a server in a minute |
| Paying per trip | Pay-as-you-go |
| Big fleet during rush hour, small at night | Auto scaling |
| Same taxi app in every city | Same API in every Region |
| Monthly pass for the daily commute | Savings Plans and Reserved capacity |
| Owning a car for a steady long commute | Staying on premises when it is cheaper |

**Where the analogy breaks:** a taxi never loses your data. In the cloud, the provider keeps the hardware running, but **you** must back up, secure and design your own application.

## 🤔 Why does this exist?

Companies choose AWS because of problems that were painful before the cloud:

- **Slow procurement.** Getting a server took weeks and budget meetings. Now it is minutes.
- **Capacity guessing.** You had to buy for the busiest day of the year. Now you scale with demand.
- **Heavy up-front cost.** Capital spend (CAPEX) became operating spend (OPEX): no huge cheque first.
- **Hard global growth.** A new country meant a new data center. Now it is a Region choice.
- **Undifferentiated work.** Replacing disks and patching firmware does not make your product better.

## ⚡ In one minute

- **Speed:** infrastructure in minutes lets teams experiment and ship faster.
- **Elasticity:** scale up for a launch, scale down afterwards, pay for what ran.
- **Breadth:** a very large service catalog (over 200 services) so you rarely need to build basics yourself.
- **Global reach:** many Regions and hundreds of edge locations for CDN and DNS.
- **Maturity:** launched in 2006, large ecosystem, many partners, tools, courses and hires.
- **Security and compliance:** AWS holds many certifications (for example SOC, ISO 27001, PCI DSS), which helps your own audits. You still do your part.
- **Not always cheapest:** steady, predictable, large workloads can be cheaper on premises. The cloud wins on flexibility.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| CAPEX | Capital expenditure: big up-front purchases (servers). |
| OPEX | Operating expenditure: ongoing pay-as-you-go costs. |
| Elasticity | Growing and shrinking automatically with demand. |
| Scalability | Ability to handle more load by adding resources. |
| High availability (HA) | The system keeps working when a part fails. |
| TCO | Total cost of ownership: everything you really pay, including people and power. |
| Lock-in | Cost and effort of moving away from a provider later. |
| Compliance | Following laws and standards (GDPR, HIPAA, PCI DSS...). |
| Data residency | Rules about which country data must stay in. |
| Hybrid cloud | Some workloads on premises, some in the cloud, connected. |
| Multi-cloud | Using more than one cloud provider. |
| Managed service | A service where AWS runs the boring parts for you. |

## 🟢 Level 1 - Beginner: the basics

### The six classic benefits

AWS itself talks about six benefits of cloud computing. In plain words:

| Benefit | Plain meaning | Example |
|---|---|---|
| Trade fixed expense for variable expense | Pay as you use, no big purchase | A startup spends 50 USD in month one, not 50,000 |
| Benefit from massive economies of scale | AWS buys hardware in huge quantity, prices fall | Storage gets cheaper over time |
| Stop guessing capacity | Scale to real demand | Add servers for a sale, remove after |
| Increase speed and agility | New resources in minutes | Test an idea over lunch |
| Stop spending money on data centers | Focus on your product | No cooling bills |
| Go global in minutes | Deploy near users | Launch in Frankfurt for EU customers |

### The "before and after" picture

```mermaid
flowchart LR
    subgraph Before["On premises"]
        A1["Plan and budget"] --> A2["Order servers"] --> A3["Wait weeks"] --> A4["Install and cable"] --> A5["Run, patch, replace"]
    end
    subgraph After["AWS"]
        B1["Click or run a command"] --> B2["Running in minutes"] --> B3["Pay per use"]
    end
```

### What AWS runs vs what you run

| Task | On premises | On AWS |
|---|---|---|
| Buy and rack servers | You | AWS |
| Power, cooling, physical security | You | AWS |
| Network hardware | You | AWS |
| Operating system patching | You | You (EC2) or AWS (managed services) |
| Your application code | You | You |
| Your data and who can read it | You | You |

The details of this split are in [009-shared-responsibility-model](../009-shared-responsibility-model/README.md).

### First hands-on: estimate the cost of a simple app

**Cost:** free. The AWS Pricing Calculator does not create anything.

1. Open `https://calculator.aws/`.
2. Click **Create estimate**.
3. Search **Amazon EC2**, click **Configure**. Choose Region **US East (N. Virginia)**, a small Linux instance (for example `t3.micro`), 1 instance, 100 percent utilization. Click **Save and add service**.
4. Add **Amazon S3**: Standard storage 50 GB, a modest number of requests. Save.
5. Add **Amazon RDS** for PostgreSQL, a small instance, Single-AZ. Save.
6. Click **My estimate** and read the **monthly total** and the breakdown.

✅ You should see a monthly estimate broken down per service, and a yearly total. Now change RDS from Single-AZ to Multi-AZ and watch the number roughly double for the database line.

**What just happened?** You modeled a real architecture in minutes without buying anything. This is one of the big reasons the cloud is used: **cost is visible and testable before you commit**. The numbers are estimates; the calculator uses current public prices at the time you open it, so we do not quote them here.

## 🟡 Level 2 - Practitioner: using it for real

### Typical reasons by company type

| Company | Main reason for AWS |
|---|---|
| Startup | Speed, no up-front cost, ability to scale if it succeeds |
| Enterprise | Data center exit, global footprint, many compliance certifications |
| Media or gaming | Huge bursts of traffic, CDN, global reach |
| Bank or healthcare | Audit tooling, encryption, compliance programs, private connectivity |
| Data and AI team | Elastic compute, data lakes, managed ML and generative AI services |
| Public sector | Specialized partitions such as GovCloud (US) |

### Mini scenario 1: the launch-day spike

A ticketing site normally has 200 visitors a minute. A concert goes on sale and traffic jumps to 20,000 per minute for 30 minutes.

On premises you would need 100 times more servers for half an hour. On AWS:

```bash
# An Auto Scaling group keeps the right number of servers (details in topic 041)
aws autoscaling describe-auto-scaling-groups \
    --auto-scaling-group-names my-web-asg \
    --query "AutoScalingGroups[].[DesiredCapacity,MinSize,MaxSize]"
```

A scaling policy raises `DesiredCapacity` when CPU is high, and lowers it after. You pay for the extra servers only for that hour.

### Mini scenario 2: should we move to AWS? A simple TCO view

| Cost item | On premises | AWS |
|---|---|---|
| Hardware purchase | Large, up front | None |
| Data center space, power, cooling | Yes | Included in price |
| Staff to replace disks, swap parts | Yes | AWS |
| Staff to design, secure, tune | Yes | Yes (different skills) |
| Spare capacity for peaks | Always paid | Only when used |
| Software licenses | Yours | Yours or bundled (license-included options) |
| Data leaving to the internet | Part of bandwidth | Charged per GB |
| Migration project | None | One-time effort |

**Lesson:** compare **all** lines, not just the server price. People costs and idle capacity often decide the answer. Use the AWS Pricing Calculator and, for big estates, a migration assessment tool.

### Mini scenario 3: proving compliance

An auditor asks, "Who changed the firewall rule last Tuesday?" On AWS you can answer from logs:

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventName,AttributeValue=AuthorizeSecurityGroupIngress \
    --max-results 5
```

CloudTrail keeps recent management events for 90 days by default in the event history. For longer retention you create a trail that writes to S3. AWS also provides compliance reports in **AWS Artifact** (Console search: Artifact), where you can download certifications such as SOC reports.

### Common reasons people say "AWS" and what they really mean

| They say | They usually mean |
|---|---|
| "AWS is cheap" | Cheap to start. Total cost depends on design. |
| "AWS is reliable" | AWS runs reliable parts. You must design for failure. |
| "AWS is secure" | The platform is secure. Your configuration decides your security. |
| "AWS has everything" | A very wide catalog, but you must choose and combine well. |

### Monitoring the benefit

Track a few numbers to know the move is paying off:

- Time to provision a new environment (before and after).
- Cost per customer or per order, not just the total bill.
- Availability (percent uptime) and incident count.
- Utilization of resources (idle servers are wasted money).

### Troubleshooting a "why is it so expensive?" surprise

1. Open **Billing and Cost Management -> Cost Explorer** and group by **Service**.
2. Group by **Usage type** to spot data transfer or NAT gateway charges.
3. Check for forgotten resources: stopped instances still charge for their disks and Elastic IPs.
4. Set a **Budget** with an email alert so it never happens silently again. See [008-billing-and-cost-basics](../008-billing-and-cost-basics/README.md).

## 🔴 Level 3 - Architect: designing with it

### The decision: cloud, hybrid or on premises?

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| All in AWS | Speed, elasticity, least hardware work | Ongoing bill, skills needed, lock-in | New products, variable demand |
| Hybrid (on premises plus AWS) | Keep sensitive or legacy systems, move gradually | Two worlds to run and connect | Long migrations, data-gravity, latency to factory floor |
| On premises only | Predictable cost for steady load, full control | Slow to change, capacity guesses | Very stable, very large, specialized workloads |
| Multi-cloud | Negotiating power, best-of-breed, resilience to provider issues | Complexity, lowest common denominator, more skills | Regulated needs, M&A, a clear reason |

### Lock-in: be honest about it

Every choice locks you in somewhere (a database engine, a language, a vendor). On AWS:

- **Low lock-in:** virtual machines, containers, open-source databases (PostgreSQL, MySQL), S3-compatible APIs.
- **Higher lock-in:** DynamoDB, Lambda event wiring, proprietary ML services, deep IAM integration.

Architect's rule: **accept lock-in where the benefit is large** (managed, serverless) and **avoid it where moving would be painful and the benefit small**. A fully portable design usually costs more in complexity than it saves. Write down the exit plan for your most critical services.

### Why large companies stay: the AWS "flywheel" and ecosystem

- Most third-party tools, security products and SaaS vendors integrate with AWS first.
- A large talent pool exists, so hiring is easier.
- AWS Marketplace lets you buy software billed through your AWS account.
- Programs for partners, training and credits.

### Reliability and the SLA mindset

Each AWS service publishes its own Service Level Agreement (SLA), for example a stated monthly uptime percentage for EC2 across multiple AZs. SLAs give you **service credits**, not your lost revenue. So architects design for failure instead of trusting the number:

- Use more than one AZ for important workloads.
- Use health checks and automatic recovery.
- For critical systems, plan Region-level disaster recovery (backup and restore, pilot light, warm standby, active-active). Pick by how much downtime and data loss the business accepts (RTO and RPO).

### Cost levers an architect pulls

| Lever | Effect |
|---|---|
| Right-size instances | Stop paying for unused CPU and memory |
| Savings Plans / Reserved capacity | Large discount for steady usage, in exchange for commitment |
| Spot capacity | Deep discount for interruptible jobs |
| Storage classes and lifecycle rules | Move cold data to cheaper tiers |
| Serverless | Pay only per request or per millisecond |
| Reduce data transfer | Keep traffic inside an AZ or Region, use CDN and VPC endpoints |
| Delete idle resources | Zero cost beats any discount |

### When AWS is NOT the best fit

- A very small, stable site: a simple VPS provider may cost much less.
- A 24x7 flat, huge workload with expert on-premises staff: owning can win.
- Strict sovereignty requirements that no available Region meets. (AWS has been building sovereign cloud offerings, check current availability.)
- A team that only needs one SaaS product that already exists.
- You need a very specific feature that another cloud does better. Decide by workload, not by habit.

### Equivalents

| Strength | AWS | GCP | Azure |
|---|---|---|---|
| Market position | Largest, broadest catalog | Strong in data, AI, Kubernetes | Strong with Microsoft shops and enterprises |
| Typical entry point | EC2, S3 | Compute Engine, Cloud Storage | VMs, Blob Storage, Entra ID |
| Network model | VPC is regional | VPC is global | VNet is regional |

### Anti-patterns

- Moving to the cloud "because everyone does" with no goal.
- Re-hosting with no change, then being surprised by the bill.
- Skipping governance (accounts, tagging, budgets) until it is messy.
- Building a "cloud-agnostic" layer that nobody asked for.
- Assuming the SLA protects the business.

## 🌍 Real-world example

**Story:** "FinLeaf", a 40-person fintech, wants to launch in two countries within six months.

**Options considered:**

| | Build own data center | Colocation rack | AWS |
|---|---|---|---|
| Time to first environment | 4 to 6 months | 6 to 10 weeks | Same day |
| Up-front spend | Very high | Medium | Near zero |
| Extra country later | New site | New contract | New Region or edge setup |
| Compliance help | Build your own | Build your own | Certifications and reports available |

**Decision:** AWS, with two accounts per environment (dev and prod), a main Region close to customers and a second Region for disaster recovery backups.

```mermaid
flowchart TD
    Org["AWS Organization"] --> Dev["Dev account"]
    Org --> Prod["Prod account"]
    Org --> Sec["Security / log archive account"]
    Prod --> R1["Region 1: live app in 3 AZs"]
    Prod --> R2["Region 2: backups and standby"]
    Prod --> Sec
```

**Result after a year (illustrative):** launch in country one at month 3 and country two at month 7; infrastructure cost grew from a few hundred USD a month to a few thousand as customers grew, while revenue grew faster. The team spent its time on product features rather than hardware. They also hit one lesson: data transfer between Regions was a hidden cost, so they moved a chatty analytics job into the same Region as its data.

## 🧹 Clean up

Nothing was created. If you saved an estimate in the Pricing Calculator, it is only a saved document. You can delete it from **My estimates** or ignore it. No cost.

## ⚠️ Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Comparing only server price to server price | Misses people, power, idle capacity | Use full TCO |
| Expecting the SLA to cover business loss | Credits are small | Design for failure |
| "Lift and shift" and stop there | Costs high, benefits low | Modernize the parts that matter |
| Ignoring data transfer charges | Large surprise bills | Model traffic in the calculator |
| No governance at the start | Messy accounts, no cost visibility | Org, tagging, budgets from day one |
| Going multi-cloud without a reason | Double the skills, double the complexity | Pick one primary cloud unless forced |

## ✅ Check yourself

**Beginner**

1. What does "trade fixed expense for variable expense" mean?
2. Name two benefits of AWS for a startup.
3. Is data coming into AWS from the internet generally charged?

**Architect**

4. A company has a very steady workload that runs at 90 percent utilization all year on its own servers. What would you check before recommending AWS?
5. How do you balance using DynamoDB (high lock-in) with a portability goal?

<details>
<summary>Answers</summary>

1. Instead of buying hardware up front (fixed cost), you pay for usage as it happens (variable cost).
2. Fast start with no up-front cost, and the ability to scale if demand grows. Also access to many managed services.
3. Generally no. Data transfer in is free; data out to the internet and some cross-Region or cross-AZ traffic is charged.
4. Compare full TCO, including commitment discounts (Savings Plans), staffing, hardware refresh cycles and migration cost. A steady, high-utilization workload may be cheaper on premises or may be fine on AWS with commitments. Also check compliance, latency and the value of agility.
5. Accept lock-in when the managed benefit is large. Keep business logic in portable code, isolate data access behind a clear layer, keep exports and backups in open formats, and document an exit plan.

</details>

## 🎤 Interview questions

<details>
<summary>1. Why would a company move to AWS?</summary>

Speed of provisioning, elasticity, pay-as-you-go cost, global reach, a broad managed service catalog, and offloading hardware work. The answer should also mention that benefits depend on good design.
</details>

<details>
<summary>2. What is the difference between CAPEX and OPEX in this context?</summary>

CAPEX is up-front spending on assets like servers. OPEX is ongoing spending, which is how cloud services are billed. The cloud shifts spend from CAPEX to OPEX.
</details>

<details>
<summary>3. Is AWS always cheaper than on premises?</summary>

No. It is cheaper for variable or growing demand and when you include staffing and idle capacity. Steady, high-utilization, large workloads can be cheaper on premises. It must be compared with a full TCO analysis.
</details>

<details>
<summary>4. What is vendor lock-in and how do you manage it?</summary>

It is the cost of moving away from a provider. Manage it by choosing open standards where cheap to do so, isolating provider-specific code, keeping portable backups, and consciously accepting lock-in where the managed benefit is large.
</details>

<details>
<summary>5. How can AWS help with compliance?</summary>

It provides audited certifications and reports (via AWS Artifact), encryption and logging tools (KMS, CloudTrail, Config), and regional choice for data residency. You are still responsible for configuring your workloads correctly.
</details>

<details>
<summary>6. What does an SLA actually give you?</summary>

A defined availability target and service credits if it is missed. It does not repay business losses, so you still architect for failure.
</details>

## 📚 Official docs

- [Six advantages of cloud computing](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html)
- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS Artifact (compliance reports)](https://aws.amazon.com/artifact/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [AWS Service Level Agreements](https://aws.amazon.com/legal/service-level-agreements/)

## 🔗 Related topics

- Previous: [001-what-is-aws](../001-what-is-aws/README.md)
- Next: [003-cloud-computing-fundamentals](../003-cloud-computing-fundamentals/README.md)
- [008-billing-and-cost-basics](../008-billing-and-cost-basics/README.md)
- [009-shared-responsibility-model](../009-shared-responsibility-model/README.md)
- [007-accounts-and-organizations](../007-accounts-and-organizations/README.md)
