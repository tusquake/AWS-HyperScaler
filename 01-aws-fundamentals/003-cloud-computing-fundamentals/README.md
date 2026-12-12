# 003. Cloud Computing Fundamentals

> Cloud computing means renting IT resources (servers, storage, databases) over the internet on demand and paying for what you use. This topic explains the core ideas behind every AWS service.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** Free (reading, thinking exercises and a few optional read-only commands)

## 🧠 In plain English (real-world analogy)

Think about **electricity**.

- Long ago, every factory built its own power plant. It was expensive, it needed experts, and it sat idle at night.
- Then power grids appeared. Factories plugged into a wall socket and paid for the units they used.
- Nobody asks "which generator does my electricity come from?" any more. They just use it.

Cloud computing is the same shift for computers. Instead of building your own data center, you plug into someone else's and pay by usage.

| Analogy | Cloud idea |
|---|---|
| Own power plant | On-premises data center |
| Wall socket | The cloud API (Console, CLI, SDK) |
| Electricity bill by the unit | Pay-as-you-go pricing |
| Flip a switch and get power instantly | On-demand self-service |
| The utility company serves millions of homes | Multi-tenancy and economies of scale |
| Choosing between a generator, solar panel or grid | Choosing IaaS, PaaS or SaaS |

**Where the analogy breaks:** electricity is the same everywhere. Cloud services differ a lot: every provider has different names, prices and features. Also, if your power fails you sit in the dark, but in the cloud *you* decide how many copies of your app to run in different places, so you can survive failures. That design work is yours.

## 🤔 Why does this exist?

- **Capacity guessing is painful.** In your own data center you must buy for your busiest day, and the servers sit idle the rest of the year.
- **Hardware is slow to get.** Procurement can take weeks or months. In the cloud it takes minutes.
- **Up-front money is a barrier.** Buying servers is a big "capital expense" (CapEx). The cloud turns it into a small, regular "operating expense" (OpEx).
- **Running infrastructure is not your product.** A bakery wants to sell bread, not repair air conditioners in a server room.
- **Scale and reach.** Providers buy hardware in huge amounts, so the unit cost is lower, and you can place your app near users around the world.

## ⚡ In one minute

- Cloud computing = **on-demand** IT resources, delivered over the network, **billed by usage**.
- The US standards body NIST describes five key traits: on-demand self-service, broad network access, resource pooling, rapid elasticity, and measured service.
- Three **service models**: IaaS (rent raw infrastructure), PaaS (rent a platform to run code), SaaS (use finished software).
- Three **deployment models**: public cloud, private cloud, hybrid (a mix).
- **Elasticity** means growing and shrinking automatically with demand. **Scalability** means the system can handle more load if you add resources.
- **High availability** means surviving failures. **Fault tolerance** goes further: no visible interruption at all.
- In AWS, security is shared: see [009-shared-responsibility-model](../009-shared-responsibility-model/README.md).

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| On-premises (on-prem) | Servers you own and run in your own building or rented rack. |
| Public cloud | Resources owned by a provider (AWS, Azure, Google Cloud) and shared by many customers, each isolated. |
| Private cloud | Cloud-style infrastructure used by just one organization. |
| Hybrid cloud | On-prem plus public cloud, connected together. |
| Multicloud | Using more than one public cloud provider. |
| IaaS | Infrastructure as a Service: you rent virtual machines, disks, networks. |
| PaaS | Platform as a Service: you bring code, the platform runs it. |
| SaaS | Software as a Service: finished apps like email or CRM. |
| FaaS / serverless | You upload a function, the provider runs it when needed, no servers to manage. |
| CapEx / OpEx | Up-front purchase cost vs ongoing pay-as-you-go cost. |
| Elasticity | Automatically adding and removing capacity as demand changes. |
| Scalability | Ability to handle growth. Vertical = bigger machine. Horizontal = more machines. |
| High availability (HA) | The system stays up when parts fail, usually by having spares in several places. |
| Fault tolerance | The system keeps working with no interruption even when a part fails. |
| Latency | How long one request takes to travel and be answered. |
| Multi-tenancy | Many customers share the same physical hardware, kept apart by software. |
| TCO | Total Cost of Ownership: all costs, not just the server price. |

## 🟢 Level 1 - Beginner: the basics

### The five traits of cloud (NIST)

| Trait | What it means | AWS example |
|---|---|---|
| On-demand self-service | You get resources yourself, with no phone call to sales | Launch a server from the Console in a minute |
| Broad network access | You reach everything over the network from any device | Console in a browser, CLI in a terminal |
| Resource pooling | The provider shares big pools of hardware among many customers | Your EC2 instance runs on a shared physical host |
| Rapid elasticity | Capacity grows and shrinks quickly, often automatically | Auto Scaling adds servers at noon, removes them at night |
| Measured service | Usage is measured and billed | You see per-second compute and per-GB storage on the bill |

### Service models: how much do you manage?

Picture making pizza.

| Model | Pizza analogy | You manage | Provider manages | AWS example |
|---|---|---|---|---|
| On-premises | Make everything at home | Everything | Nothing | Your own servers |
| IaaS | Buy a kitchen to rent | OS, runtime, app, data | Hardware, virtualization, network | Amazon EC2 |
| PaaS | Rent a kitchen with ingredients | App and data | OS, runtime, scaling | Elastic Beanstalk, RDS, App Runner |
| FaaS / serverless | Order slices as needed | Only your function code | Almost everything | AWS Lambda |
| SaaS | Eat at a restaurant | Just your usage and settings | Everything | Amazon Connect, WorkMail |

```mermaid
flowchart TB
    subgraph You["You manage (more control)"]
        A1["Application and data"]
        A2["Runtime and middleware"]
        A3["Operating system"]
    end
    subgraph Provider["Provider manages"]
        B1["Virtualization"]
        B2["Servers and storage"]
        B3["Network and data centers"]
    end
    A1 --> A2 --> A3 --> B1 --> B2 --> B3
```

Moving up the stack (IaaS to SaaS) means less work for you and less control. Neither is "best". A small team often picks the most managed option that still fits. A team with special needs picks lower levels.

### Deployment models

| Model | What it is | Typical reason |
|---|---|---|
| Public cloud | Provider's shared data centers (AWS) | Speed, scale, low entry cost |
| Private cloud | Cloud tooling inside your own data center | Strict control or old rules about where data lives |
| Hybrid cloud | Both, connected by VPN or a dedicated line | Gradual migration, data that must stay on site |
| Multicloud | Two or more public clouds | Avoid one vendor, use the best service of each, acquisitions |

AWS offers hybrid pieces too, such as AWS Outposts (AWS racks in your building). See [130-hybrid-and-multicloud](../../16-architecture-and-migration/130-hybrid-and-multicloud/README.md).

### Elasticity vs scalability (people mix these up)

- **Scalability** = the design *can* handle more load. Example: your app can run on 2 servers or on 20.
- **Elasticity** = it does so *automatically*, both up and down, following demand.

```text
Traffic over a day:           Servers (traditional)   Servers (elastic)
 night   low  ▁▁▁▁            10 servers always        2 servers
 noon    high ▇▇▇▇            10 servers always       10 servers
 night   low  ▁▁▁▁            10 servers always        2 servers
```

The elastic column pays less because you only run what you need.

### Vertical vs horizontal scaling

| Type | What you do | Pro | Con |
|---|---|---|---|
| Vertical (scale up) | Make one machine bigger | Simple, no code change | A ceiling exists, a restart is often needed, one big failure point |
| Horizontal (scale out) | Add more machines | Almost no ceiling, survives a single failure | App must work when it runs as many copies |

### Availability vs fault tolerance vs durability

| Term | Question it answers | Example |
|---|---|---|
| Availability | Is the service reachable right now? | "99.9% uptime" |
| Fault tolerance | Does it keep working with no blip when something breaks? | Mirrored disks and a hot standby |
| Durability | Will my data still exist later? | S3 is designed for 99.999999999% (11 nines) durability |
| Reliability | Does it do the right thing, consistently, and recover from failure? | The overall quality |

Availability and durability are different. A database can be unreachable for an hour (low availability) and still lose zero data (high durability).

### First hands-on: classify real services

**Cost:** free. Pen and paper (or this table). Nothing is created in AWS.

Sort each service into IaaS, PaaS, FaaS or SaaS. Answers are in the `details` block below.

1. Amazon EC2
2. AWS Lambda
3. Amazon RDS
4. Amazon S3
5. Amazon WorkDocs-style hosted office app (a finished product you log in to)

<details><summary>Answers</summary>

1. EC2 is IaaS: you rent a virtual machine and manage the OS.
2. Lambda is FaaS (serverless): you only supply code.
3. RDS is PaaS-like (managed database): AWS patches and backs up, you manage schema and data.
4. S3 is a managed storage service. People often call it IaaS storage or "fully managed". The label matters less than knowing who patches what: AWS does.
5. SaaS: finished software.

</details>

**Optional, if you already have an account** (see [005-setup-free-account-and-free-tier](../005-setup-free-account-and-free-tier/README.md)): run this read-only command in a terminal or CloudShell to see how many Regions your account can use. Region `us-east-1` is the default in this repo.

```bash
aws ec2 describe-regions --query "length(Regions)" --output text --region us-east-1
```

✅ You should see a single number (the count of Regions enabled for your account).

**What just happened?** The CLI sent one API request to AWS. "On-demand, measured, over the network" is exactly this: a request in, an answer out.

## 🟡 Level 2 - Practitioner: using it for real

### CapEx vs OpEx with real numbers

Imagine an online shop with predictable traffic of 4 servers, but a sale event of 20 servers for 3 days a year.

| | On-prem | Cloud |
|---|---|---|
| Servers bought | 20 (to survive the sale) | 0 |
| Normal days | 16 servers idle | 4 running |
| Sale days | 20 running | 20 running for 3 days |
| Hardware refresh | Every 3 to 5 years | Not your problem |
| Up-front cash | Large | Zero |

The exact dollar amounts depend on instance types and discounts, so use the AWS Pricing Calculator (`https://calculator.aws/`) to model your own case. The *shape* of the argument is what matters: you pay for the peak only while the peak lasts.

But cloud is **not always cheaper**. A steady 24/7 workload on a well-used on-prem server can cost less than on-demand cloud. The cloud wins when load varies, when speed matters, or when you would otherwise under-use hardware. You can also use discounts for steady workloads (see [106-savings-plans-and-reserved-instances](../../12-cost-management/106-savings-plans-and-reserved-instances/README.md)).

### The cloud benefits, honestly stated

| Benefit | What it really means | Catch |
|---|---|---|
| Agility | Try an idea in an afternoon | Easy to also create waste |
| Elasticity | Match cost to demand | App must be designed for it (stateless, loosely coupled) |
| Global reach | Deploy in many Regions | Data laws and latency need planning |
| Managed services | Less undifferentiated work | More lock-in and less control |
| Security tooling | Strong built-in tools | Misconfiguration is on you |
| Cost model | No big up-front spend | Bills can surprise you without guardrails |

### Cloud-native design ideas you will use everywhere

1. **Stateless compute.** Do not keep important data on one server's disk. Put it in a database or S3. Then any server can be replaced.
2. **Loose coupling.** Put a queue (like SQS) between parts so one slow part does not crash the others. See [075-sqs](../../07-serverless-event-driven/075-sqs/README.md).
3. **Automate everything.** Click-built setups cannot be repeated. Describe infrastructure in code. See [079-cloudformation](../../08-infrastructure-as-code/079-cloudformation/README.md).
4. **Design for failure.** Assume any part can disappear. Spread over several Availability Zones. See [004-global-infrastructure-regions-and-azs](../004-global-infrastructure-regions-and-azs/README.md).
5. **Pay attention to cost as a design input,** not an afterthought.
6. **Treat servers as cattle, not pets.** Pets have names and are nursed back to health. Cattle are numbered and replaced.

### Scenario 1: pick the service model

A startup needs: a website, a database, and nightly image resizing.

| Need | Option A (more control) | Option B (more managed) | Likely pick |
|---|---|---|---|
| Website | EC2 with Nginx (IaaS) | Elastic Beanstalk or App Runner (PaaS) | B for a small team |
| Database | MySQL on EC2 | Amazon RDS | B: backups and patching handled |
| Image resizing | Cron job on EC2 | Lambda triggered by S3 upload | B: pay only when images arrive |

Reasoning: a small team's scarcest resource is time. Pick the most managed option that meets the requirement, and move down a level only when you hit a real limit.

### Scenario 2: elasticity in numbers

A site gets 100 requests/second at night and 1,000/second at noon. One server handles 100 requests/second.

- Fixed fleet sized for the peak: 10 servers x 24 hours = 240 server-hours/day.
- Elastic fleet: assume 1 server for 10 hours of night, 10 servers for 6 hours of peak, a ramp averaging 5 servers for 8 hours: 10 + 60 + 40 = 110 server-hours/day.

That is roughly 54% fewer server-hours (110 vs 240) under these assumed numbers. In AWS this is done with Auto Scaling, covered in [041-auto-scaling-groups](../../04-compute/041-auto-scaling-groups/README.md).

### Scenario 3: spot the single point of failure

A one-server website: users go to the server, the server uses a database on the same server.

| Failure | Result |
|---|---|
| Server crashes | Site down |
| Disk dies | Data lost |
| Data center loses power | Site down |

Fix, step by step: (1) database becomes a managed service with a standby; (2) two web servers behind a load balancer; (3) place them in two different Availability Zones. Each step removes one single point of failure.

### Measuring availability: what "nines" mean

| Availability | Downtime per year (approx.) |
|---|---|
| 99% | about 3.65 days |
| 99.9% | about 8.8 hours |
| 99.99% | about 53 minutes |
| 99.999% | about 5 minutes |

Rule of thumb: for components in a chain (all must work), multiply their availabilities. Two 99.9% parts in a chain give about 99.8%. For redundant parts (any one is enough), the chance that all fail at once is much smaller.

### Common cloud economics levers (preview)

| Lever | Idea |
|---|---|
| Right-size | Use the smallest instance that does the job |
| Turn off when idle | Dev servers do not need to run at night |
| Commit for discounts | Savings Plans for steady use |
| Use spare capacity | Spot Instances for interruptible work |
| Pick managed services | Trade service fee for staff time |

### Troubleshooting mindset

| Symptom | Likely cause | First check |
|---|---|---|
| "The cloud is slow" | Wrong Region (far from users) or undersized instance | Where are users? What is CPU? |
| "Bill is much higher than planned" | Resources left running, data transfer, no budget alerts | Billing console, Cost Explorer. See [008-billing-and-cost-basics](../008-billing-and-cost-basics/README.md) |
| "App breaks when scaled to 2 servers" | State kept on one server (sessions, files) | Move state to a shared store |
| "Cannot reach my service" | Permissions or network rules | IAM and security groups |

## 🔴 Level 3 - Architect: designing with it

### Design principles that follow from cloud traits

| Trait | Principle | Practical rule |
|---|---|---|
| Elasticity | Scale horizontally | Prefer many small instances to one huge one |
| Pooling and multi-tenancy | Assume noisy neighbours and shared limits | Understand quotas ([010-service-quotas-and-limits](../010-service-quotas-and-limits/README.md)) |
| Measured service | Cost is a metric | Tag everything ([011-tags-arns-and-naming](../011-tags-arns-and-naming/README.md)) |
| On-demand | Treat infrastructure as disposable | Immutable deploys, rebuild instead of patch |
| Broad network access | The network is the perimeter | Zero trust, least privilege, encrypt in transit |

### Choosing the abstraction level: trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| IaaS (EC2) | Full control, any software, familiar | You patch, scale, secure the OS | Legacy apps, special OS or licences, tuning needs |
| Containers (ECS/EKS) | Portable, dense packing, fast deploys | Platform complexity (EKS especially) | Many services, teams know containers |
| PaaS (Beanstalk, App Runner) | Fast to start, less ops | Less control, fewer knobs | Simple web apps, small teams |
| Serverless (Lambda, Fargate) | Scale to zero, no servers to patch | Runtime limits, cold starts, cost at constant high load | Spiky or event-driven work |
| SaaS | Zero ops | Little customisation, data lives elsewhere | Commodity capabilities (email, CRM) |

### Reliability, HA and the SLA mindset

- **Define the target first.** "How many minutes of downtime per month can the business live with?" decides the whole design and its cost.
- **Each extra nine costs more.** Going from 99.9% to 99.99% usually means multi-AZ everywhere and no manual steps. Going to 99.999% often means multi-Region, which is hard and expensive.
- **An SLA is a refund promise, not a guarantee.** AWS publishes an SLA per service (for example, EC2 and S3 each have one). If AWS misses it, you get service credits, not your lost revenue back. Your *own* uptime target must be designed, not assumed.
- **Chain math matters.** A request touching five services in series has lower availability than any one of them.
- **Recovery numbers:** RTO (how fast you recover) and RPO (how much data you may lose). See [118-disaster-recovery](../../14-reliability-engineering/118-disaster-recovery/README.md).

### Security thinking in the cloud

- Security is shared, see [009-shared-responsibility-model](../009-shared-responsibility-model/README.md). The cloud does not make you secure by itself; most real breaches come from customer misconfiguration (open storage, leaked keys, over-broad permissions).
- Use **identity as the new perimeter**: every request is checked against IAM. See [012-iam-fundamentals](../../02-iam-and-identity/012-iam-fundamentals/README.md).
- Prefer **short-lived credentials** over long-lived keys.
- Log everything that matters (CloudTrail) and keep logs in a separate account.

### Cost levers at design time

1. Choose the right service model (managed saves staff time but charges a premium per hour).
2. Choose elasticity over peak provisioning.
3. Watch **data transfer**: moving data out of AWS, across Regions or sometimes across AZs costs money. Architect to keep chatty parts in the same AZ where the design allows.
4. Pick storage tiers by access pattern.
5. Add budgets and anomaly alerts on day one.

### Limits and when NOT to go all-in on cloud

- **Steady, predictable, huge workloads** can be cheaper on owned hardware (some companies have moved back for specific systems).
- **Strict data-residency or air-gapped needs** may need on-prem or sovereign offerings.
- **Ultra-low-latency local control** (factory floor, trading) may need edge or on-prem, possibly with AWS Outposts or Local Zones.
- **Team skill gap.** Lifting a messy on-prem app unchanged ("lift and shift") often keeps its problems and adds a cloud bill.

### Alternatives and equivalents

| Concept | AWS | Google Cloud | Azure |
|---|---|---|---|
| Virtual machines | EC2 | Compute Engine | Virtual Machines |
| Object storage | S3 | Cloud Storage | Blob Storage |
| Serverless functions | Lambda | Cloud Functions / Cloud Run functions | Azure Functions |
| Managed Kubernetes | EKS | GKE | AKS |
| Isolation unit | Account | Project | Subscription |

The concepts are the same everywhere. Names differ. See [133-service-mapping-aws-gcp-azure](../../16-architecture-and-migration/133-service-mapping-aws-gcp-azure/README.md).

### Anti-patterns

| Anti-pattern | Why it hurts | Better |
|---|---|---|
| Lift and shift forever | Pays cloud prices with on-prem design | Re-platform or refactor the hot spots |
| Pet servers (hand-configured, named) | Cannot rebuild or scale | Immutable images, IaC |
| Single AZ for production | One facility problem is an outage | At least two AZs |
| "Cloud = cheap" assumption | Idle and oversized resources add up | Budgets, tagging, review |
| Everything in one account | Blast radius and billing mess | Multi-account. See [007-accounts-and-organizations](../007-accounts-and-organizations/README.md) |
| Chasing multicloud without a reason | Doubles skills, costs and tooling | Multicloud only for a clear business reason |
| Ignoring exit and portability entirely | Lock-in surprises later | Decide consciously where lock-in is worth it |

## 🌍 Real-world example

**Story:** "PhotoPrint", a small company that prints photo books, ran 12 servers in a rented data center. Traffic is low most of the year but 8x higher during the two weeks before holidays.

**Before (on-prem):**

- 12 servers sized for the holiday peak, about 70% idle most of the year.
- A disk failure once took the site offline for 6 hours.
- A hardware refresh was due in 8 months.

**After (cloud-native design):**

```mermaid
flowchart LR
    U["Customers"] --> CF["CDN"]
    CF --> ALB["Load balancer"]
    ALB --> A1["Web servers, AZ a"]
    ALB --> A2["Web servers, AZ b"]
    A1 --> DB["Managed database, Multi-AZ"]
    A2 --> DB
    A1 --> S3["Object storage for photos"]
    A2 --> S3
    S3 --> L["Function: make thumbnails"]
```

**Reasoning:**

1. Web servers are **stateless** and in an Auto Scaling group across two AZs. Normal: 3 servers. Holiday: up to about 24. Scale down afterwards.
2. Photos moved from local disks to object storage. Servers are now disposable.
3. The database is managed with a standby in a second AZ, so one facility problem does not stop orders.
4. Thumbnails are made by a function triggered when a photo lands in storage. Zero cost when nobody uploads.

**Outcome (illustrative numbers):** idle capacity drops from roughly 70% to a small buffer, no capital purchase is needed for the refresh, and a single server or AZ problem no longer takes the shop down. The trade-off: the team must learn new tools and watch costs and data-transfer charges.

## 🧹 Clean up

This topic creates nothing in AWS. If you ran the optional command, nothing needs deleting.

If you try anything extra in your account later, find resources in the **Resource Explorer** or each service's console, and see [008-billing-and-cost-basics](../008-billing-and-cost-basics/README.md) to check the bill.

## ⚠️ Common mistakes

- Thinking "cloud" means "someone else's computer, so security is their job". Security is shared.
- Confusing **scalability** with **elasticity**, and **availability** with **durability**.
- Assuming the cloud is always cheaper without measuring usage.
- Putting everything in one Availability Zone and calling it highly available.
- Storing state (sessions, uploads) on a single server's disk.
- Treating a provider SLA as a guarantee of your own uptime.
- Learning service names before the concepts. Concepts transfer between clouds.
- Forgetting data transfer costs when designing across Regions.

## ✅ Check yourself

**Beginner**

1. What are the three service models, and which one gives you the most control?
2. What is the difference between elasticity and scalability?
3. Name two reasons a business might choose a hybrid cloud.

**Architect**

4. Your workload runs 24/7 at a flat, predictable load for 5 years. Make the case for and against moving to on-demand cloud, and name the AWS cost levers you would use.
5. A request passes serially through five services each with 99.9% availability. What is the approximate availability, and how would you improve it?

<details><summary>Answers</summary>

1. IaaS, PaaS and SaaS (with serverless/FaaS between PaaS and SaaS). IaaS gives the most control, and also the most work.
2. Scalability is the ability to handle more load by adding resources. Elasticity is doing that automatically and also shrinking when demand falls.
3. Data that must stay on site because of law or policy, and a gradual migration that cannot happen in one step. (Also low-latency local processing.)
4. For: speed, no hardware refresh, managed services, global reach. Against: no elasticity benefit, on-demand rates are higher than owned hardware at 100% use. Levers: Savings Plans or Reserved capacity for the steady base, right-sizing, managed services only where they save staff time, and a TCO comparison that includes people and refresh cost.
5. About 0.999^5 = 0.995, so roughly 99.5% (about 1.8 days of downtime a year). Improve by removing serial dependencies (cache, queue, graceful degradation), adding redundancy per tier across AZs, and using retries with timeouts.

</details>

## 🎤 Interview questions

<details><summary>1. What is cloud computing and what are its main characteristics?</summary>

On-demand delivery of IT resources over a network with usage-based pricing. NIST's traits: on-demand self-service, broad network access, resource pooling, rapid elasticity, measured service.

</details>

<details><summary>2. Explain IaaS, PaaS and SaaS with AWS examples.</summary>

IaaS: you manage OS and up (EC2). PaaS: you manage app and data, the platform runs it (Elastic Beanstalk, RDS). SaaS: you only use the software (Amazon Connect). Serverless (Lambda) sits between PaaS and SaaS in effort.

</details>

<details><summary>3. High availability vs fault tolerance?</summary>

HA: the system recovers quickly and stays mostly up, often with a short blip during failover. Fault tolerance: designed so a component failure causes no interruption, usually at higher cost and complexity.

</details>

<details><summary>4. When is the cloud not the right choice?</summary>

Very steady huge workloads where owned hardware is cheaper, strict air-gap or residency rules, ultra-low-latency local control, or when the team cannot yet operate it safely. Often the answer is hybrid.

</details>

<details><summary>5. Does an SLA mean your application will be available?</summary>

No. An SLA is a provider's commitment with service credits if missed. Your application availability depends on your own architecture (multi-AZ, health checks, failover) and on the chain of dependencies.

</details>

<details><summary>6. Why does design for failure matter?</summary>

At scale, components fail all the time. Designing with redundancy across AZs, stateless compute, retries and automation turns failures into non-events.

</details>

## 📚 Official docs

- [What is cloud computing? (AWS)](https://aws.amazon.com/what-is-cloud-computing/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Availability Zones, AWS fault isolation boundaries whitepaper](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/availability-zones.html)
- [AWS Pricing Calculator](https://calculator.aws/)
- [Shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/)

## 🔗 Related topics

- Previous: [002-why-aws-is-used](../002-why-aws-is-used/README.md)
- Next: [004-global-infrastructure-regions-and-azs](../004-global-infrastructure-regions-and-azs/README.md)
- Related: [001-what-is-aws](../001-what-is-aws/README.md), [009-shared-responsibility-model](../009-shared-responsibility-model/README.md), [008-billing-and-cost-basics](../008-billing-and-cost-basics/README.md), [126-well-architected-framework](../../16-architecture-and-migration/126-well-architected-framework/README.md)
