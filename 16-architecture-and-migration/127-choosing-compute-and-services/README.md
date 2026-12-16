# 127. Choosing Compute and Services

> A practical decision guide for picking the right AWS compute, database, storage, messaging and integration services for a workload, using clear questions instead of guesswork.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** Free (this is a thinking and design module; no resources required)

---

## 🧠 In plain English (real-world analogy)

Think of **choosing how to get around a city**. Walking is free and flexible but slow. A bike is cheap. A taxi comes on demand and you pay per ride. A leased car is yours to tune but you maintain it. A bus is cheap per person but runs on fixed routes. No one option is "best". It depends on the distance, the load, the budget and how much driving you want to do.

| Transport analogy | AWS equivalent |
|---|---|
| Owning and maintaining a car | **EC2** (you manage the server) |
| Hiring a driver with your car | **ECS/EKS on EC2** (managed orchestration, your nodes) |
| Taxi that bills per ride | **Lambda** (pay per request) |
| Ride-share where the company handles the car | **Fargate** (serverless containers) |
| Bus on a fixed route | **Batch** or scheduled jobs |
| Checking a route map before leaving | This module's decision guide |

> 💡 **Where the analogy breaks:** you can switch transport every trip. In cloud, switching compute models later can mean rewriting code, so the first choice matters more.

---

## 🤔 Why does this exist?

- **AWS has 200+ services.** Beginners freeze; experts pick favourites out of habit.
- **Wrong choices are expensive:** Kubernetes for a tiny app, or Lambda for a 20-hour job.
- **Needs differ:** latency, traffic shape, team skills, compliance, budget.
- **Managed vs. control** is the biggest trade-off, and it moves over time as services mature.
- **A repeatable method** makes design reviews faster and decisions explainable.

---

## ⚡ In one minute

- **Start from the workload**, not the service: how does it get traffic, how big, how long does it run, what state does it keep, who operates it?
- Rule of thumb: **prefer the most managed option that meets your needs**, drop down to more control only with a reason.
- Compute ladder (more managed to more control): **Lambda, ECS Express Mode / Fargate, ECS on EC2, EKS (Auto Mode), EC2**.
- Pick the **data store by access pattern**: relational (RDS/Aurora), key-value (DynamoDB), object (S3), cache (ElastiCache), search (OpenSearch), analytics (Redshift/Athena).
- Decouple with **SQS/SNS/EventBridge** so parts scale and fail independently.
- Check **service availability status** before choosing: AWS has closed some services to new customers (for example App Runner closed to new customers on April 30, 2026, with ECS Express Mode as the recommended path).
- Decide with a **scorecard** and write the decision down (an ADR).

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Workload** | The application or system you are designing for |
| **Stateless / stateful** | Keeps no data between requests / keeps data that must survive |
| **Serverless** | You do not manage servers; scaling and patching are handled for you |
| **Container** | Packaged app plus dependencies |
| **Orchestrator** | Software that runs and heals containers (ECS, Kubernetes) |
| **Fargate** | Serverless compute engine for containers |
| **Cold start** | Delay when a scaled-to-zero function or service starts |
| **Throughput / latency** | Work per second / time per request |
| **Access pattern** | How your app reads and writes data |
| **Vendor lock-in** | Cost of moving away from a provider-specific service |
| **TCO** | Total cost of ownership, including people time |
| **ADR** | Architecture Decision Record, a short written decision |

---

## 🟢 Level 1 - Beginner: the basics

### The four questions

Before any service name, answer these:

1. **Shape of traffic:** steady, spiky, or occasional? Scheduled?
2. **Run time:** milliseconds, minutes, or hours?
3. **State:** is it stateless (easy) or does it hold data in memory or on disk?
4. **Team:** who runs it at 3 a.m., and what do they know?

### Compute: the main options

```mermaid
flowchart TB
    Q{"What are you running?"} --> F["Short event-driven code"]
    Q --> C["A containerised app"]
    Q --> V["Needs full OS control or special hardware"]
    Q --> B["Big batch or HPC jobs"]
    F --> L["Lambda"]
    C --> X["ECS Express Mode / ECS on Fargate"]
    C --> K["EKS if you need Kubernetes"]
    V --> E["EC2"]
    B --> BA["AWS Batch"]
```

| Service | What it is | Good for | Not great for |
|---|---|---|---|
| **Lambda** | Run code per event, scale automatically, pay per request and duration | APIs, file processing, glue code, schedules | Jobs longer than 15 minutes, steady heavy CPU, large local state |
| **ECS Express Mode** | Give a container image, get a load-balanced HTTPS service with sensible defaults built on ECS | Simple web services and APIs; the path AWS recommends for new App Runner style needs | Very custom networking or complex multi-service setups (use full ECS) |
| **ECS on Fargate** | Containers without managing servers | Most container workloads | Very specialised hardware, DaemonSets or privileged needs |
| **ECS on EC2** | Containers on your own instances | Cost-tuned steady fleets, GPUs, custom AMIs | More operations |
| **EKS** | Managed Kubernetes control plane (Auto Mode can also manage nodes) | Teams standardised on Kubernetes, portability, rich ecosystem | Small teams new to Kubernetes |
| **EC2** | Virtual servers | Lift-and-shift, licensed software, special OS or hardware, GPUs | Anything simple enough for a managed option |
| **Elastic Beanstalk** | Upload code, AWS builds the environment | Quick PaaS-style web apps | New builds where containers or serverless fit better |
| **Lightsail** | Simple VPS with fixed price | Small sites, learning | Large or complex systems |
| **AWS Batch** | Queue and run batch jobs on EC2/Fargate/Spot | Rendering, simulations, ETL | Interactive APIs |
| **App Runner** | Source/image to web service | Existing customers only (closed to new customers on April 30, 2026) | New projects: use ECS Express Mode instead |

> Check each service's page for the current status, since AWS retires or closes services over time.

### Quick-pick table

| You have... | Start with |
|---|---|
| A small API with unpredictable traffic | Lambda + API Gateway (or Lambda function URL) |
| A containerised web app, small team | ECS Express Mode or ECS on Fargate behind an ALB |
| Many microservices, team knows Kubernetes | EKS |
| A legacy app needing a Windows server | EC2 |
| Nightly 2-hour data job | AWS Batch or ECS scheduled task on Fargate (not Lambda) |
| A static website | S3 + CloudFront |

### How it works under the hood: why serverless is not magic

Lambda keeps your code in a **micro virtual machine** that AWS starts on demand. The first call after idle pays a **cold start** (hundreds of milliseconds to seconds depending on runtime and size). Warm calls reuse the environment. Scale comes from starting more copies. That is why Lambda is great for bursts but each copy has limits on time, memory and concurrency.

Fargate runs each container task in its own isolated micro VM with the CPU and memory you request, so you do not patch hosts. EC2-based options share hosts that you size, patch and pack, which is cheaper at high steady utilisation but needs work.

### First hands-on: decide, do not deploy

**Cost:** free. Take this fictional app: "photo-share", users upload photos, thumbnails are made, users browse a feed.

1. Fill in the four questions: traffic spiky, thumbnails take 1-2 seconds, feed API is stateless, team of 3 with no Kubernetes skills.
2. Choose: S3 for photos, Lambda triggered by S3 uploads for thumbnails, API Gateway + Lambda (or Fargate) for the feed, DynamoDB for metadata, CloudFront for delivery.
3. Write two sentences on why not EKS ("team has no Kubernetes skills and load is spiky").

✅ **You should have** a one-paragraph decision with named trade-offs. That paragraph is the real skill.

Optional CLI to list what you could choose between in your Region:

```bash
aws ec2 describe-instance-types --region us-east-1 \
  --filters Name=current-generation,Values=true Name=vcpu-info.default-vcpus,Values=2 \
  --query "InstanceTypes[].InstanceType" --output text
```

**What just happened?** You practised the method: constraints first, then service, then reasons.

---

## 🟡 Level 2 - Practitioner: using it for real

### Data store chooser

| Need | Service | Key idea |
|---|---|---|
| Relational with transactions, existing SQL app | **RDS** or **Aurora** | Aurora for higher scale and faster failover; RDS for simplicity and engine variety |
| Key-value or document at any scale, single-digit ms | **DynamoDB** | Design tables around access patterns |
| Files, images, backups, data lake | **S3** | Cheapest durable storage; classes and lifecycle |
| Shared file system for many servers | **EFS / FSx** | POSIX (EFS), Windows or Lustre (FSx) |
| Block disk for one instance | **EBS** | Attached to EC2 |
| Cache, sessions, leaderboards | **ElastiCache / MemoryDB** | In-memory speed |
| Full-text search and logs analytics | **OpenSearch** | Search and aggregations |
| Warehouse analytics | **Redshift** | Columnar SQL at scale |
| Query data lake files with SQL | **Athena + Glue** | Serverless, pay per data scanned |
| Graph, time series, ledger, wide-column | Neptune, Timestream, QLDB-style alternatives, Keyspaces | Specialty; check current availability |
| Vectors for AI | Aurora pgvector, OpenSearch, S3 Vectors | See [123](../../15-ai-and-machine-learning/123-rag-with-bedrock-knowledge-bases/README.md) |

See [Choosing a database](../../05-storage-and-databases/052-choosing-a-database/README.md) for a deeper walkthrough.

### Messaging and integration chooser

| Need | Service |
|---|---|
| Buffer work, retry, smooth spikes | **SQS** |
| Fan out one message to many subscribers | **SNS** |
| Route events by rules between services and SaaS | **EventBridge** |
| Ordered, replayable stream of records | **Kinesis Data Streams** / MSK |
| Orchestrate multi-step workflows with retries | **Step Functions** |
| Expose HTTP APIs with auth and throttling | **API Gateway** / ALB |

### Networking and edge chooser

| Need | Service |
|---|---|
| Spread HTTP traffic and route by path | **Application Load Balancer** |
| Layer 4 / static IP / extreme throughput | **Network Load Balancer** |
| Global content caching | **CloudFront** |
| Global static-IP entry and fast failover | **Global Accelerator** |
| DNS and health-based routing | **Route 53** |
| Private link to AWS services | **VPC endpoints / PrivacyLink** |

### Decision scorecard (use it for real choices)

Score each candidate 1-5 on each row, weighted by importance, for the workload.

| Criterion | What to ask |
|---|---|
| **Operational load** | Who patches, scales, upgrades? |
| **Scalability** | Can it handle 10x? Scale to zero? |
| **Latency** | Cold starts, network hops |
| **Cost shape** | Idle cost, per-request cost, steady-state cost |
| **Limits** | Time, memory, payload, connections |
| **Skills** | Team knowledge, hiring |
| **Portability** | Lock-in risk, exit plan |
| **Compliance** | Region, certification, data residency |
| **Ecosystem** | Tooling, observability, IaC support |

### Scenario 1: API with variable traffic

Traffic: 50 requests per minute at night, 3,000 per minute in the evening. Code is stateless, response in 100 ms.

| Option | Verdict |
|---|---|
| Lambda + API Gateway | Great: scales with traffic, near-zero at night. Watch cold starts and database connection counts (use RDS Proxy or DynamoDB) |
| Fargate (2-10 tasks) behind ALB | Good: predictable latency, pay for always-on tasks (minimum 2 for HA) |
| EC2 Auto Scaling | Works but more to manage |
| EKS | Overkill unless Kubernetes is already your platform |

Pick Lambda if latency tolerance allows cold starts; Fargate/Express Mode if you want steady latency and standard containers.

### Scenario 2: monolith lift-and-shift

A Java app that needs 16 GB RAM, local disk caching and a licensed library. Choose EC2 in an Auto Scaling group across two AZs behind an ALB, with EBS and an AMI pipeline. Later, containerise gradually (strangler pattern).

### Scenario 3: GPU and ML inference

Real-time model hosting: SageMaker endpoints or ECS/EKS on GPU EC2. Spiky and large foundation models: Bedrock (no GPUs to manage). Batch scoring overnight: AWS Batch or SageMaker batch transform with Spot.

### Pricing models to compare

| Model | You pay | Best for |
|---|---|---|
| On-demand | Per second/hour | Unknown or short-lived |
| Savings Plans / Reserved | Commitment for lower rate | Steady baseline |
| Spot | Deep discount, interruptible | Batch, stateless, fault-tolerant |
| Per request (Lambda, API Gateway) | Requests and duration | Low or spiky usage |
| Per GB-month and per request (S3, DynamoDB on-demand) | Storage and operations | Variable data |

A rule: **serverless wins at low or spiky utilisation; provisioned wins at high steady utilisation.** The break-even point depends on request size and duration, so compute it with the pricing calculator for your numbers.

### Monitoring and troubleshooting of bad choices

| Symptom | Likely mismatch | Consider |
|---|---|---|
| Lambda timeouts at 15 minutes | Job too long | Fargate task, Batch, Step Functions |
| Lambda opens too many DB connections | Per-invocation connections | RDS Proxy, DynamoDB, or move to containers |
| Fargate bill high at steady 24x7 load | Paying serverless premium | EC2 with Savings Plan |
| DynamoDB queries need many ad hoc filters | Wrong data model for access | Relational or OpenSearch |
| Team drowning in Kubernetes upgrades | Over-engineered platform | ECS or EKS Auto Mode |

---

## 🔴 Level 3 - Architect: designing with it

### The managed-to-control spectrum

```mermaid
flowchart LR
    A["Lambda"] --> B["ECS Express Mode / Fargate"] --> C["ECS on EC2"] --> D["EKS (Auto Mode)"] --> E["EKS self-managed nodes"] --> F["EC2 you run"]
```

Moving right: more control, portability and tuning, more operations and skills. Moving left: fewer knobs, faster delivery, more provider coupling. A strong default is **move left until something blocks you**.

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Lambda | Zero idle, auto scale, minimal ops | 15-min limit, cold start, per-function limits, harder local state | Event-driven, spiky, glue |
| Fargate / ECS Express Mode | No servers, simple, standard containers | Premium over packed EC2, less hardware choice | General services, small teams |
| ECS on EC2 | Cheaper at high utilisation, GPU options | You manage capacity | Steady heavy loads with platform skills |
| EKS | Kubernetes API, ecosystem, portability | Complexity, upgrade burden, control plane fee | Existing Kubernetes skills, multi-cloud intent, rich operators |
| EC2 | Maximum control | Maximum operations | Legacy, special needs |
| Multi-service mix | Best fit each part | More to learn and observe | Mature teams |

### Patterns

| Pattern | Shape |
|---|---|
| **Serverless web** | CloudFront, S3 (static), API Gateway, Lambda, DynamoDB |
| **Container web** | CloudFront, ALB, Fargate services across 2+ AZs, Aurora, ElastiCache |
| **Event-driven** | EventBridge routing to SQS queues and Lambda consumers |
| **Strangler migration** | Route new paths to new services at the load balancer while the legacy app shrinks |
| **Cell-based** | Independent copies (cells) of the stack serving subsets of customers to limit blast radius |
| **Data tiering** | Hot in DynamoDB/Aurora, warm in S3 Standard-IA, cold in Glacier classes |

### Reliability and SLA thinking

- **Compose availability:** serial components multiply (99.9% x 99.9% = 99.8%). Decoupling with queues and caching improves effective availability.
- Use **at least 2 AZs** for anything important. Stateless tiers make this cheap; stateful tiers need replication (Multi-AZ RDS, Aurora, DynamoDB is multi-AZ by design).
- Check each service's published SLA when setting a target.
- Choose services with **built-in resilience** over DIY when the SLA matters.

### Security and IAM

- Prefer **IAM roles** attached to compute (Lambda execution role, ECS task role, EKS Pod Identity) over keys.
- Smaller managed surface means fewer patches: serverless reduces your responsibility.
- Private subnets, VPC endpoints, security groups per tier, and KMS everywhere sensitive.
- Pick services that meet compliance scope (check AWS Services in Scope in AWS Artifact).

### Networking considerations

- Lambda in a VPC, Fargate tasks and EKS pods all consume IP addresses and use ENIs. Plan CIDR ranges.
- NAT gateway data charges can exceed compute cost. Use VPC endpoints (S3 gateway endpoint is free) and keep traffic same-AZ where possible.
- Cross-AZ data transfer is billed; design chatty services with this in mind.

### Cost levers

| Lever | Applies to |
|---|---|
| Right-size and use Graviton | EC2, Fargate, Lambda, RDS (often better price-performance) |
| Savings Plans for steady baseline | EC2, Fargate, Lambda (compute plans) |
| Spot for fault-tolerant work | Batch, EKS/ECS workers, CI runners |
| Scale to zero off-hours | Dev and test environments |
| Move steady heavy Lambda to containers | Break-even analysis |
| Storage classes and lifecycle | S3 |
| Reduce data transfer and NAT | Endpoints, caching, CDN |

### Quotas and limits that drive choices

| Service | Limits that matter (verify current values) |
|---|---|
| Lambda | Max timeout 15 minutes; memory up to 10 GB; regional concurrency quota (adjustable) |
| API Gateway | Integration timeout and payload size limits |
| Fargate | Per-task CPU/memory combinations; task launch rate quotas |
| EKS | Pods per node depend on ENI/IP limits (unless using prefix delegation or custom networking) |
| EC2 | vCPU-based service quotas per instance family |
| DynamoDB | Item size limit, partition throughput behaviour |

Always confirm numbers on the Service Quotas page or docs, because they change.

### When NOT to over-engineer

- Single-purpose small app: one Fargate service or one Lambda is enough.
- Do not pick Kubernetes "because everyone does".
- Do not build multi-Region active-active for an internal tool.
- Do not use five databases when one relational store would do.

### Alternatives and equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| Lambda | Cloud Run functions | Azure Functions |
| ECS / Fargate / Express Mode | Cloud Run | Azure Container Apps |
| EKS | GKE | AKS |
| EC2 | Compute Engine | Virtual Machines |
| Batch | Cloud Batch | Azure Batch |
| Elastic Beanstalk | App Engine | App Service |
| SQS / SNS / EventBridge | Pub/Sub / Eventarc | Service Bus / Event Grid |

### Anti-patterns

- Resume-driven design (picking trendy tools for skill-building rather than need).
- One size fits all: everything on Lambda or everything on Kubernetes.
- Ignoring the cost of people time in TCO.
- Choosing by benchmark blog post rather than your measured workload.
- Ignoring service lifecycle notices.
- Not writing down decisions, so they cannot be revisited.

---

## 🌍 Real-world example

**Scenario:** a startup builds a food-ordering platform with a team of five.

```mermaid
flowchart LR
    U["Mobile and web"] --> CF["CloudFront"]
    CF --> ALB["ALB"]
    ALB --> API["Order API on Fargate (3 tasks, 2 AZs)"]
    API --> AUR[("Aurora PostgreSQL Multi-AZ")]
    API --> SQS["SQS: order events"]
    SQS --> LM["Lambda: notifications and receipts"]
    API --> EC[("ElastiCache: menus")]
    LM --> SNS["SNS: SMS and email"]
```

- **Constraints:** 200 orders per minute at the lunch peak, near zero at 3 a.m., no Kubernetes expertise, needs payments-grade reliability, small budget.
- **Choices and why:** Fargate for the API (steady containers, no servers); Aurora for transactional orders; SQS plus Lambda for spiky side work (receipts, notifications), where Lambda's pay-per-use fits; ElastiCache for the menu read load; CloudFront for images.
- **Rejected:** EKS (skills and ops load), pure Lambda for the API (cold start worries on checkout latency and DB connections), DynamoDB for orders (reporting needs relational queries).
- **Numbers:** three always-on Fargate tasks cost far less than hiring an on-call platform engineer; a Compute Savings Plan covering the baseline cut compute cost after three months of measured usage.
- **Revisit:** at 10x traffic they will re-score EC2/EKS and a read replica, using their ADR as the starting point.

---

## 🧹 Clean up

This module creates no resources. If you tried the optional CLI, nothing needs removing. If you built any experiment while reading, delete it:

```bash
aws cloudformation delete-stack --stack-name my-practice-stack --region us-east-1
```

Also check Billing for stray resources from earlier labs.

---

## ⚠️ Common mistakes

| Mistake | Fix |
|---|---|
| Choosing a service before stating requirements | Write constraints first |
| Overusing Kubernetes | Use ECS or serverless unless you need Kubernetes |
| Lambda for long jobs | Fargate, Batch or Step Functions |
| Ignoring data transfer and NAT costs | Use endpoints, same-AZ calls |
| Single AZ in production | Spread across at least 2 AZs |
| Not checking service lifecycle | Read the availability pages |
| No decision record | Write an ADR |

---

## ✅ Check yourself

**Beginner**

1. Which service suits a 20-second image-resize triggered by an upload?
2. Which service buffers work so a spike does not overwhelm a database?
3. What is a cold start?

**Architect**

4. When would you pick EKS over ECS?
5. A steady 24x7 service costs more on Fargate than expected. What do you evaluate?

<details>
<summary>Answers</summary>

1. Lambda triggered by S3 events (well within the 15-minute limit).
2. SQS.
3. The delay when a serverless environment starts fresh after being idle or scaling out.
4. When you need the Kubernetes API, ecosystem and portability, and the team has the skills; otherwise ECS is simpler.
5. Compare with EC2 and a Savings Plan or Compute Savings Plan on Fargate, right-size tasks, consider Graviton, and compare TCO including operational effort.
</details>

---

## 🎤 Interview questions

<details>
<summary>1. How do you choose between Lambda, Fargate and EC2?</summary>
Use the four questions: traffic shape, run time, state and team. Lambda for short event-driven spiky work, Fargate for containers without servers, EC2 for control or special hardware or cost at high steady utilisation.
</details>

<details>
<summary>2. ECS or EKS?</summary>
ECS is simpler and AWS-native. EKS offers Kubernetes standards, portability and ecosystem at the cost of complexity. Choose by team skills and requirements.
</details>

<details>
<summary>3. How do you choose a database?</summary>
By access pattern, consistency needs, scale, and query flexibility. Relational for joins and transactions, DynamoDB for known key access at huge scale, S3 for objects, and so on.
</details>

<details>
<summary>4. How do you reduce lock-in?</summary>
Use open standards (containers, SQL, Kubernetes) where it pays, isolate provider-specific code behind interfaces, and accept lock-in deliberately where the managed benefit is large.
</details>

<details>
<summary>5. What is the serverless break-even?</summary>
The point where steady high utilisation makes provisioned capacity cheaper than per-use pricing. Calculate with your request rate, duration and memory.
</details>

---

## 📚 Official docs

- [AWS App Runner availability change](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html)
- [Amazon ECS Express Mode overview](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/express-service-overview.html)
- [Announcing Amazon ECS Express Mode](https://aws.amazon.com/about-aws/whats-new/2025/11/announcing-amazon-ecs-express-mode)
- [AWS service lifecycle](https://aws.amazon.com/products/lifecycle)

---

## 🔗 Related topics

- Previous: [126 Well-Architected Framework](../126-well-architected-framework/README.md)
- Next: [128 Landing zone and multi-account strategy](../128-landing-zone-and-multi-account-strategy/README.md)
- Related: [ECS vs EKS vs App Runner](../../06-containers-and-kubernetes/069-ecs-vs-eks-vs-app-runner/README.md)
- Related: [Choosing a database](../../05-storage-and-databases/052-choosing-a-database/README.md)
- Related: [Lambda basics](../../07-serverless-event-driven/070-lambda-basics/README.md)
- Related: [EC2](../../04-compute/034-ec2/README.md)
