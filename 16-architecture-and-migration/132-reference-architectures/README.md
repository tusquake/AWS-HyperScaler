# 132. Reference Architectures

> Proven blueprints for common AWS systems: a three-tier web app, serverless API, event-driven pipeline, container platform, data lake and a multi-region app. Use them as starting points, not scripture.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~70 min | **Cost to practice:** Free (reading, diagrams, offline CLI help) (delete at the end)

## 🧠 In plain English (real-world analogy)

A **reference architecture** is like a **house floor plan from a catalog**. You do not invent where the kitchen goes each time. Architects already know a "family home" plan works: kitchen near the dining room, bedrooms away from the street, plumbing stacked. You still adjust: more bedrooms, a ramp for a wheelchair, a colder climate.

| Analogy | Cloud meaning |
|---|---|
| Floor plan | Reference architecture diagram |
| Rooms | Tiers or components (web, app, data) |
| Plumbing and wiring | Networking, IAM, logging |
| Building code | Well-Architected pillars, compliance rules |
| Adjust for your family | Adapt for scale, cost, team skill |

**Where the analogy breaks:** a house is built once. A cloud design is changed weekly, so a reference plan must be easy to evolve.

## 🤔 Why does this exist?

- **Do not start from a blank page.** Most apps look like one of five or six shapes.
- **Avoid known pitfalls.** Reference designs bake in multi-AZ, least privilege and backups.
- **Common vocabulary** across teams: "it is a standard 3-tier" explains a lot in four words.
- **Faster reviews.** Compare your design to the pattern and discuss only the differences.
- **Teaching.** Seeing complete pictures makes individual services make sense.

## ⚡ In one minute

- Learn a small catalogue of patterns, and know when each fits.
- Every pattern answers the same questions: where does traffic enter, where does compute run, where does data live, how does it fail, how is it secured, what does it cost.
- Prefer managed services over self-run ones until you have a reason.
- Always add: multiple AZs, backups, logging, least-privilege IAM, tags, and alarms.
- Verify against the **Well-Architected Framework** and, for real projects, run a Well-Architected review.
- AWS publishes official architecture diagrams, Prescriptive Guidance and Solutions Library blueprints you can start from.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Tier | A layer: presentation (web), logic (app), data |
| Stateless | Server keeps nothing important between requests, so any copy can answer |
| Stateful | Holds data that must survive (databases) |
| Multi-AZ | Spread across several Availability Zones (separate data centers in a Region) |
| ALB | Application Load Balancer, spreads HTTP traffic |
| CDN | Content Delivery Network, caches near users (CloudFront) |
| Decoupling | Parts talk via queues or events so one failing does not break the other |
| Idempotent | Doing it twice has the same result as once |
| Blast radius | How much breaks when something fails |
| Control plane / data plane | Management actions vs the live traffic path |
| Pilot light / warm standby / active-active | DR styles, from cheapest to fastest |
| Well-Architected | AWS's framework of pillars for judging designs |

## 🟢 Level 1 - Beginner: the basics

### The shared skeleton

Almost every AWS design has the same layers:

1. **Edge**: DNS (Route 53), CDN (CloudFront), protection (AWS WAF, Shield).
2. **Entry**: load balancer or API gateway.
3. **Compute**: EC2, containers, or Lambda.
4. **Data**: database, cache, object storage.
5. **Glue**: queues, events, workflows.
6. **Foundation**: VPC, IAM, KMS (encryption keys), CloudWatch, CloudTrail.

How a request flows (under the hood): the browser asks DNS for your name, gets an edge location address, CloudFront serves cached content or forwards to your load balancer, which picks a healthy target in some AZ, which queries the database and returns. Health checks remove dead targets in seconds. That is why spreading across AZs matters: the load balancer reroutes around a failed AZ.

### Pattern 1: Classic three-tier web app

```mermaid
flowchart TB
  U[Users] --> R53[Route 53]
  R53 --> CF[CloudFront and WAF]
  CF --> ALB[Application Load Balancer]
  subgraph VPC
    subgraph AZ1[AZ a]
      W1[App servers in Auto Scaling group]
      DB1[(RDS primary)]
    end
    subgraph AZ2[AZ b]
      W2[App servers in Auto Scaling group]
      DB2[(RDS standby)]
    end
  end
  ALB --> W1
  ALB --> W2
  W1 --> DB1
  W2 --> DB1
  DB1 -. sync replication .-> DB2
  W1 --> S3[S3 for uploads]
```

- Public subnets: load balancer (and NAT gateway). Private subnets: app servers. Isolated subnets: database.
- Auto Scaling group adds or removes servers on load.
- RDS Multi-AZ keeps a synchronous standby in another AZ with automatic failover.
- Best for: classic business apps, lift-and-shift, teams who know servers.

### Pattern 2: Serverless API

```mermaid
flowchart LR
  U[Client] --> APIGW[API Gateway]
  APIGW --> L[Lambda functions]
  L --> DDB[(DynamoDB)]
  U --> COG[Cognito login]
  APIGW --> COG
  L --> SQS[SQS queue]
  SQS --> L2[Lambda worker]
```

- No servers to patch; pay per request; scales from zero.
- Cognito authenticates users, API Gateway validates tokens, Lambda runs code, DynamoDB stores data.
- Best for: spiky or small-to-medium APIs, fast starts, small teams.
- Watch: cold starts, 15-minute Lambda limit, connection limits to relational DBs (use RDS Proxy).

### Pattern 3: Event-driven pipeline

```mermaid
flowchart LR
  P[Producers] --> EB[EventBridge bus]
  EB --> Q1[SQS queue A]
  EB --> SF[Step Functions]
  Q1 --> W1[Worker]
  SF --> W2[Lambda steps]
  W1 --> D[(Database)]
  Q1 -. failures .-> DLQ[Dead-letter queue]
```

- Producers publish events and do not know who listens.
- Queues absorb bursts; dead-letter queues (DLQ) catch messages that keep failing.
- Best for: order processing, notifications, integration between teams.

### Pattern 4: Container platform

```mermaid
flowchart TB
  ALB[ALB] --> ECS[ECS service on Fargate or EKS pods]
  ECS --> RDS[(Aurora)]
  ECS --> ECR[(ECR images)]
  CI[CI pipeline] --> ECR
  CI --> ECS
```

- Images stored in ECR, run on ECS with Fargate (no servers) or EKS (Kubernetes).
- Best for: microservices, portable workloads, teams already on containers.

### Pattern 5: Data lake and analytics

```mermaid
flowchart LR
  S[Sources: apps, DBs, logs] --> F[Firehose or DMS]
  F --> RAW[S3 raw zone]
  RAW --> G[Glue ETL]
  G --> CUR[S3 curated zone]
  CUR --> A[Athena]
  CUR --> RS[Redshift]
  A --> QS[QuickSight]
  LF[Lake Formation permissions] -.-> CUR
```

- S3 is cheap, durable storage. Glue catalogs and transforms. Athena queries in place; Redshift for heavy warehouse work.
- Best for: analytics, BI, ML features.

### Pattern 6: Multi-Region active-passive or active-active

See the high availability topic. In short: Route 53 health checks or Application Recovery Controller steer traffic; data replicates with Aurora Global Database, DynamoDB global tables, S3 replication.

### First hands-on (free): read an official diagram, then draw your own

Cost: **$0**.

1. Open the AWS Architecture Center (link below) and pick "Web application" examples.
2. On paper write the six questions: entry, compute, data, failure, security, cost.
3. Offline CLI help to see how pieces are described:

```bash
aws elbv2 create-load-balancer help | head -30
aws autoscaling create-auto-scaling-group help | head -30
aws rds create-db-instance help | grep -i multi
```

✅ You should see options like `--multi-az` for RDS.

**What just happened?** You translated a picture into the API calls that would build it, which is how architects check that a design is real.

## 🟡 Level 2 - Practitioner: using it for real

### Choosing the pattern

| Question | Leans toward |
|---|---|
| Traffic spiky or near zero at night? | Serverless |
| Team knows Kubernetes already? | EKS |
| Need lift-and-shift of a legacy app? | Three-tier on EC2 |
| Many consumers of the same fact? | Event-driven |
| Long-running jobs over 15 minutes? | Containers or Batch, not Lambda |
| Analytics over large history? | Data lake |
| Strict sub-minute failover across Regions? | Active-active multi-Region (costly) |

### Mini scenario 1: tighten the three-tier

Problem: app servers have public IPs and the database allows 0.0.0.0/0.
Fix:
- Put app servers in private subnets, ALB in public.
- Security group chain: ALB SG allows 443 from the internet; app SG allows 8080 only from the ALB SG; DB SG allows 5432 only from the app SG.

```bash
aws ec2 authorize-security-group-ingress --group-id sg-0db5678 \
  --protocol tcp --port 5432 --source-group sg-0app1234 --region us-east-1
```

(`--group-id` is the database group that receives the rule; `--source-group` is the app group allowed in.) Referencing a group instead of an IP range means servers can scale without rule changes.

### Mini scenario 2: absorb a burst

Problem: a marketing email drives 20x traffic and the database falls over.
Fix: add CloudFront caching for read pages, put an SQS queue between the web tier and slow writes, add ElastiCache for hot reads, enable RDS Proxy or use read replicas. Set Auto Scaling to scale on request count per target rather than CPU only.

### Mini scenario 3: debug a 502/504 from the ALB

| Symptom | Cause | Fix |
|---|---|---|
| 502 Bad Gateway | Target closed the connection or sent a malformed response | Check app logs; match keep-alive timeouts (app timeout longer than ALB idle timeout) |
| 503 Service Unavailable | No healthy targets | Fix health check path and security group from the ALB |
| 504 Gateway Timeout | Target too slow | Check DB queries, raise timeouts, scale out |
| Targets "unhealthy" | Wrong health check port or path | Make a cheap `/health` endpoint |

### Integrations that appear in every pattern

- **Identity**: IAM roles for compute (instance profiles, task roles, Lambda execution roles), never access keys in code.
- **Secrets**: Secrets Manager or Parameter Store.
- **Encryption**: KMS keys for EBS, S3, RDS.
- **Observability**: CloudWatch logs and metrics, X-Ray or OpenTelemetry traces, alarms to SNS.
- **Deployment**: CloudFormation or CDK or Terraform, with a CI/CD pipeline.
- **Governance**: Organizations, SCPs, Config rules, tags.

### Pricing model basics per pattern

| Pattern | Main cost drivers | Levers |
|---|---|---|
| Three-tier | EC2 hours, RDS instance, NAT gateway hours and GB, ALB hours and LCU | Savings Plans, right-size, scale in at night, VPC endpoints instead of NAT for S3/DynamoDB |
| Serverless | Requests, duration x memory, API Gateway requests, DynamoDB capacity | Memory tuning, caching, on-demand vs provisioned |
| Event-driven | Requests to SQS/SNS/EventBridge, Lambda | Batch messages, filter events |
| Containers | Fargate vCPU-seconds or EC2 nodes, EKS control plane fee | Graviton, Spot, rightsizing |
| Data lake | S3 storage and requests, Glue DPU-hours, Athena bytes scanned, Redshift | Parquet and partitioning, lifecycle to colder classes |
| Multi-Region | Doubled compute, cross-Region transfer, replication | Warm standby instead of active-active |

Free tier note: new accounts since mid-2025 use a credit-based plan (check the current Free Tier page), so treat lab costs as small but real.

### Monitoring: the four golden signals for any pattern

Latency, traffic, errors, saturation. Put them on one CloudWatch dashboard per service, and alarm on user-visible symptoms (error rate, p99 latency) before causes (CPU).

## 🔴 Level 3 - Architect: designing with it

### How to use a reference architecture well

1. **Start from requirements, not diagrams**: availability target, RPO/RTO, data sensitivity, peak load, team size, budget, compliance.
2. **Pick the closest pattern** and list deltas.
3. **Walk the Well-Architected pillars** (Operational excellence, Security, Reliability, Performance efficiency, Cost optimization, Sustainability) and note gaps.
4. **Write down decisions** as short architecture decision records (ADRs) with the alternatives rejected.
5. **Prove with a load test and a failure test** before launch.

### Trade-off table across patterns

| Pattern | Pros | Cons | Choose when |
|---|---|---|---|
| Three-tier on EC2 | Familiar, full control | Patching, capacity management | Legacy, steady load |
| Serverless API | Low ops, scales to zero, pay per use | Cold starts, limits, vendor-specific | Spiky, small team |
| Event-driven | Decoupled, resilient, scalable | Harder to trace, eventual consistency | Many consumers, integration |
| Containers (ECS/Fargate) | Simple containers, no cluster ops | AWS-specific | Microservices without Kubernetes needs |
| Containers (EKS) | Portable ecosystem, flexible | Operational complexity, cost | Kubernetes skills, multi-cloud |
| Data lake | Cheap, flexible, open formats | Governance and quality work | Analytics at scale |
| Multi-Region active-active | Best resilience and latency | 2-3x cost, complex data conflicts | Strict RTO/RPO, global users |

### HA, DR and SLA reasoning

- Compute single points: one AZ. Fix: at least two (often three) AZs.
- Data single points: Multi-AZ RDS or Aurora (storage spread over three AZs), DynamoDB (replicated across AZs), S3 (multi-AZ durable).
- Composite availability: multiply availabilities of components in series. ALB 99.99% x EC2 fleet x RDS Multi-AZ x NAT will land around 99.9x percent. Do the arithmetic and compare with the SLA you promise. Check the published SLA per service on the AWS SLA pages.
- DR styles: backup and restore (cheapest, hours), pilot light, warm standby, active-active (minutes or seconds, highest cost).
- **Static stability**: design so recovery does not depend on control plane calls during an outage (keep spare capacity running rather than launching it during failure).

### Security and IAM across patterns

- Accounts as boundaries: separate prod, non-prod, logging, security accounts (see landing zone topic).
- Private subnets by default; VPC endpoints (PrivateLink or gateway endpoints) to reach AWS services without the internet.
- WAF on public entry points; Shield Standard is automatic, Advanced is optional.
- Least privilege: one role per workload; permissions boundaries and SCPs as guardrails.
- Encryption in transit (TLS via ACM) and at rest (KMS).
- Audit: CloudTrail org trail, Config, GuardDuty, Security Hub.

### Networking decisions

- CIDR planning, three AZs, subnets per tier.
- Egress: NAT gateway per AZ for resilience (cost trade-off) or a centralized egress VPC via Transit Gateway.
- Ingress: CloudFront plus ALB, or API Gateway; Global Accelerator for static anycast IPs and fast failover.

### Cost levers (architect view)

- Choose the right compute abstraction (Lambda for spiky, Fargate for steady small, EC2 + Savings Plans for steady large).
- Cross-AZ data transfer is billed; keep chatty services AZ-aware where it matters.
- NAT gateway data processing is a classic hidden cost: use gateway endpoints for S3 and DynamoDB.
- Storage tiers and lifecycle rules; delete unattached volumes and old snapshots.
- Tag everything for cost allocation.

### Quotas and limits to check

Lambda concurrency (account default is lower on new accounts, check Service Quotas), API Gateway throttling, ALB targets and rules, VPC per Region, Elastic IPs, EC2 vCPU by instance family, RDS instances, DynamoDB table throughput on provisioned mode, Fargate task counts.

### When NOT to copy a pattern

- Using Kubernetes for one small app with one developer.
- Multi-Region for an internal tool that can be down for an hour.
- Microservices for a team of three.
- A data lake for 20 GB that fits in one Postgres.

### Alternatives and equivalents

| Concept | AWS | GCP | Azure |
|---|---|---|---|
| Web tier | ALB + EC2 / ASG | Cloud Load Balancing + MIG | Application Gateway + VMSS |
| Serverless API | API Gateway + Lambda | API Gateway + Cloud Run / Functions | API Management + Functions |
| Events | EventBridge, SQS, SNS | Eventarc, Pub/Sub | Event Grid, Service Bus |
| Containers | ECS, EKS, Fargate | Cloud Run, GKE | Container Apps, AKS |
| Data lake | S3 + Glue + Athena | Cloud Storage + BigQuery | ADLS + Synapse/Fabric |
| Architecture library | Architecture Center | Cloud Architecture Center | Azure Architecture Center |

### Anti-patterns

- **Single AZ** production.
- **Shared database** between many services (hidden coupling).
- **Synchronous chain** of ten calls, each 99.9% (together about 99%).
- **Public database** endpoints.
- **Lambda calling Lambda** synchronously in a chain for orchestration (use Step Functions).
- **Cargo cult**: copying a diagram without the requirement that justified it.
- **Gold-plating** DR for non-critical systems.

## 🌍 Real-world example

**Story:** A ticketing startup sells 50,000 tickets in 10 minutes when a concert opens. Normal load is 20 requests per second; the spike is 3,000 per second.

Design chosen (pattern mix):
- CloudFront serves the static site and cached event pages (offloads about 90% of reads).
- API Gateway + Lambda handles browse and seat-hold calls.
- A "waiting room" queue (SQS) feeds purchase requests to workers at a controlled rate so payments are not overloaded.
- DynamoDB (on-demand) stores seat holds with TTL (a time-to-live so unpaid holds expire); Aurora PostgreSQL stores final orders.
- EventBridge triggers email and invoice workflows through Step Functions.
- Two AZs minimum (three for the database), multi-Region DR as warm standby for the order database only.

```mermaid
flowchart LR
  U[Fans] --> CF[CloudFront]
  CF --> API[API Gateway]
  API --> L[Lambda browse and hold]
  L --> D[(DynamoDB holds)]
  API --> Q[SQS purchase queue]
  Q --> W[Workers]
  W --> A[(Aurora orders)]
  W --> EB[EventBridge]
  EB --> SF[Step Functions emails and invoices]
```

Reasoning and numbers: the queue turns a 3,000/s spike into a steady 200/s for the payment provider (which limits at 250/s), so the 10-minute rush takes about 40 minutes of back-office processing, but users get an instant "you are in line". Monthly cost off-peak is roughly low hundreds of dollars because most pieces scale to zero; a fixed EC2 fleet sized for the peak would cost many times more. The trade-off accepted: eventual consistency on seat counts shown on the site, strict consistency at checkout.

## 🧹 Clean up

This topic is reading and diagrams. If you built any example stack:

```bash
aws cloudformation delete-stack --stack-name my-ref-arch-demo --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name my-ref-arch-demo --region us-east-1
```

Then check for leftovers that bill hourly: NAT gateways, load balancers, RDS instances, Elastic IPs, EBS volumes and snapshots.

## ⚠️ Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Copying a diagram without requirements | Over or under-built | Write targets first |
| One AZ | Outage when the AZ fails | Two or three AZs |
| NAT gateway for S3 traffic | Surprise bill | Gateway endpoints |
| No DLQ on queues | Poison messages loop forever | Add DLQ and alarms |
| Health check hits the database | Cascading failure | Shallow health checks |
| Skipping failure tests | Surprises in production | Game days, chaos tests |
| No tags | Cannot allocate cost | Tag policy |

## ✅ Check yourself

**Beginner**
1. What are the three tiers in a classic web app?
2. Why do we put the database in a private subnet?
3. What does a dead-letter queue do?

**Architect**
4. Your design chains five services in series with 99.9% each. What is the combined availability and what do you do?
5. When would you pick Fargate over EKS, and the reverse?

<details>
<summary>Answers</summary>

1. Presentation (web), application (logic), data (database).
2. So it has no direct internet path; only the app tier can reach it.
3. Holds messages that failed repeatedly so you can inspect them without blocking the queue.
4. About 99.5% (0.999^5). Reduce chain length, add redundancy or caching, use asynchronous decoupling, and set realistic SLOs.
5. Fargate for simple container services without Kubernetes needs; EKS when you need the Kubernetes ecosystem, portability or advanced scheduling.
</details>

## 🎤 Interview questions

<details>
<summary>1. Design a highly available web app on AWS.</summary>
Route 53, CloudFront and WAF, ALB across two or three AZs, Auto Scaling in private subnets, RDS Multi-AZ or Aurora, S3 for assets, ElastiCache for hot reads, CloudWatch alarms, backups, IaC. State RPO/RTO.
</details>

<details>
<summary>2. How do you decide between serverless and containers?</summary>
Spiky, event-driven, small team, short tasks: serverless. Steady load, long-running, custom runtime, existing container skills: containers. Compare cost at your volume.
</details>

<details>
<summary>3. How do you handle a traffic spike you cannot scale for?</summary>
Cache at the edge, queue writes, shed or throttle load, use waiting rooms, scale on leading signals, pre-warm.
</details>

<details>
<summary>4. What is static stability?</summary>
Designing so the system keeps working during a failure without needing to launch new resources or call the control plane, for example by over-provisioning across AZs.
</details>

<details>
<summary>5. What do you check before launch?</summary>
Well-Architected review, load test, failure injection, backup restore test, security review, alarms, runbooks, cost estimate.
</details>

## 📚 Official docs

- AWS Architecture Center: https://aws.amazon.com/architecture/
- Well-Architected Framework: https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html
- AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/
- AWS Solutions Library: https://aws.amazon.com/solutions/

## 🔗 Related topics

- Previous: [131. Migration strategies](../131-migration-strategies/README.md)
- Next: [133. Service mapping AWS, GCP, Azure](../133-service-mapping-aws-gcp-azure/README.md)
- Related: [Well-Architected framework](../126-well-architected-framework/README.md), [Choosing compute and services](../127-choosing-compute-and-services/README.md), [High availability and multi-region](../129-high-availability-and-multi-region/README.md), [Event-driven architectures](../../07-serverless-event-driven/078-event-driven-architectures/README.md)
