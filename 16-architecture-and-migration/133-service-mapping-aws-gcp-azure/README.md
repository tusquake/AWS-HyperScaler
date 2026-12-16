# 133. Service Mapping: AWS, GCP, Azure

> A cheat sheet that maps each AWS service to its closest Google Cloud and Azure equivalent, plus the key differences so you do not assume they behave the same.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** Free (reading only) (delete at the end)

## 🧠 In plain English (real-world analogy)

Imagine three big supermarket chains. All sell "milk", "bread" and "frozen pizza", but the aisle names, package sizes and store brands differ. If you move from one to another, you can find the milk fast if you have a **translation sheet**. But "whole milk" in one store may be 3.25% fat and 3.5% in another. Close, not identical.

| Analogy | Cloud meaning |
|---|---|
| Supermarket chain | AWS, Google Cloud (GCP), Microsoft Azure |
| Product (milk) | A capability (virtual machine, object storage) |
| Store brand name | Service name (EC2, Compute Engine, Virtual Machines) |
| Fat percentage differs | Limits, defaults, pricing and behaviour differ |

**Where the analogy breaks:** supermarkets sell finished goods. Clouds also differ in the underlying model: how accounts, networks, identity and regions are organized. Those differences cause the real bugs.

## 🤔 Why does this exist?

- **Hiring and moving teams**: people with GCP or Azure skills learn AWS faster with a map.
- **Multi-cloud and acquisitions**: you inherit a second cloud and must talk across it.
- **Vendor evaluation**: compare like with like.
- **Interviews and certs**: questions often ask "which service is the AWS equivalent of X".
- **Avoid false friends**: some names look alike but behave differently (for example a VPC is regional on AWS but global on GCP).

## ⚡ In one minute

- Most core services have a direct counterpart; names differ.
- The **big conceptual differences** are in the foundation: account/project/subscription hierarchy, VPC scope, IAM model, and default behaviours.
- Higher-level and AI services diverge the most. Check the docs, not just the table.
- Use this page as a **starting point** then verify limits and features in each provider's docs. Names and products change often (for example Google Anthos is now GKE Enterprise; Azure AD is now Microsoft Entra ID; AWS Single Sign-On is now IAM Identity Center).
- Do not copy designs one-to-one. Redesign around each cloud's strengths.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Account (AWS) | The main container for resources and billing boundary |
| Project (GCP) | GCP's container for resources, under folders |
| Subscription (Azure) | Azure's billing and resource container, under management groups |
| Region / zone | Geographic area / data center group within it (AWS "AZ", GCP "zone", Azure "availability zone") |
| VPC / VNet | Your private network (AWS VPC, GCP VPC, Azure Virtual Network) |
| IAM | Identity and Access Management, who can do what |
| Managed service | The provider runs the servers for you |
| Serverless | You deploy code or containers without managing servers, pay by use |
| Equivalent | Closest match, not an exact twin |
| Entra ID | Microsoft's identity service (formerly Azure Active Directory) |

## 🟢 Level 1 - Beginner: the basics

### Foundation concepts first (where the surprises are)

| Concept | AWS | GCP | Azure |
|---|---|---|---|
| Top-level grouping | Organization, Organizational Units, Accounts | Organization, Folders, Projects | Tenant, Management Groups, Subscriptions, Resource Groups |
| Billing boundary | Account (consolidated billing via Organizations) | Billing account linked to projects | Subscription (under billing account) |
| Network scope | VPC is **regional**; subnets are per AZ | VPC is **global**; subnets are regional | VNet is **regional**; subnets span the VNet's zones |
| Identity for people | IAM Identity Center, IAM users (discouraged) | Cloud Identity, Google Workspace | Microsoft Entra ID |
| Identity for workloads | IAM roles | Service accounts | Managed identities, service principals |
| Policy guardrails | SCPs, permission boundaries | Organization Policy, IAM deny | Azure Policy, RBAC |
| Naming of zones | us-east-1a (mapped per account) | us-central1-a | East US zone 1 |
| Resource IDs | ARN | Resource name / self link | Resource ID path |

### Everyday services

| Capability | AWS | GCP | Azure |
|---|---|---|---|
| Virtual machines | EC2 | Compute Engine | Virtual Machines |
| Auto scaling VMs | Auto Scaling Groups | Managed Instance Groups | VM Scale Sets |
| Object storage | S3 | Cloud Storage | Blob Storage |
| Block disks | EBS | Persistent Disk / Hyperdisk | Managed Disks |
| Shared file storage | EFS, FSx | Filestore | Azure Files, NetApp Files |
| Relational DB (managed) | RDS, Aurora | Cloud SQL, AlloyDB, Spanner | Azure SQL, Database for PostgreSQL/MySQL |
| NoSQL key-value | DynamoDB | Bigtable, Firestore | Cosmos DB, Table Storage |
| In-memory cache | ElastiCache, MemoryDB | Memorystore | Azure Cache for Redis / Managed Redis |
| Load balancer | ELB (ALB, NLB, GWLB) | Cloud Load Balancing | Load Balancer, Application Gateway, Front Door |
| DNS | Route 53 | Cloud DNS | Azure DNS |
| CDN | CloudFront | Cloud CDN | Front Door / CDN |
| Functions | Lambda | Cloud Run functions | Azure Functions |
| Containers (simple) | ECS + Fargate, App Runner | Cloud Run | Container Apps, Container Instances |
| Kubernetes | EKS | GKE | AKS |
| Container registry | ECR | Artifact Registry | Container Registry (ACR) |
| Queue | SQS | Pub/Sub, Cloud Tasks | Service Bus queues, Storage Queues |
| Pub/sub | SNS | Pub/Sub | Service Bus topics, Event Grid |
| Event bus | EventBridge | Eventarc | Event Grid |
| Workflow | Step Functions | Workflows | Logic Apps, Durable Functions |
| API front door | API Gateway | API Gateway, Apigee | API Management |

### How to read a mapping (mental model)

```mermaid
flowchart LR
  N[Need: run a container] --> A[AWS: ECS on Fargate]
  N --> G[GCP: Cloud Run]
  N --> Z[Azure: Container Apps]
  A --> D{Check differences}
  G --> D
  Z --> D
  D --> L[Limits, pricing unit, scaling to zero, networking model]
```

Always ask the same four questions after finding the twin: how is it **priced**, what are its **limits**, how does it **scale** (to zero or not), and how does it sit in the **network**.

### First hands-on (free): build your own cheat sheet

Cost: **$0**.

1. Pick the 10 AWS services you know best from this repo.
2. Fill a 3-column table with the GCP and Azure counterpart from the lists here.
3. For each pair, open both docs pages and write ONE difference.
4. Check offline CLI naming style, which also differs:

```bash
aws s3 help | head -15
# GCP:   gcloud storage (if installed)    Azure: az storage (if installed)
```

✅ You should see AWS groups commands as `aws <service> <action>`; GCP uses `gcloud <product> <group> <verb>` and Azure uses `az <group> <verb>`.

**What just happened?** You moved from memorizing names to noticing differences, which is the real skill.

## 🟡 Level 2 - Practitioner: using it for real

### More services

| Capability | AWS | GCP | Azure |
|---|---|---|---|
| Data warehouse | Redshift | BigQuery | Synapse Analytics / Microsoft Fabric |
| Serverless SQL on files | Athena | BigQuery (external tables) | Synapse serverless / Fabric |
| ETL / catalog | Glue | Dataflow, Data Fusion, Dataplex | Data Factory, Purview |
| Streaming | Kinesis, MSK | Pub/Sub, Dataflow, Managed Kafka | Event Hubs |
| Hadoop/Spark | EMR | Dataproc | HDInsight, Databricks, Fabric |
| Search | OpenSearch Service | (Elastic partner), Vertex AI Search | Azure AI Search |
| BI | QuickSight | Looker | Power BI |
| ML platform | SageMaker AI | Vertex AI | Azure Machine Learning |
| Generative AI models | Bedrock | Vertex AI (Gemini, Model Garden) | Azure AI Foundry / Azure OpenAI |
| Pretrained AI | Rekognition, Textract, Transcribe, Polly | Vision AI, Document AI, Speech | Azure AI Services |

### Operations and security

| Capability | AWS | GCP | Azure |
|---|---|---|---|
| Metrics, logs, alarms | CloudWatch | Cloud Monitoring and Logging | Azure Monitor, Log Analytics |
| Audit log | CloudTrail | Cloud Audit Logs | Activity Log |
| Config tracking | AWS Config | Cloud Asset Inventory | Azure Resource Graph, Policy |
| Tracing | X-Ray | Cloud Trace | Application Insights |
| Secrets | Secrets Manager, Parameter Store | Secret Manager | Key Vault |
| Key management | KMS, CloudHSM | Cloud KMS, Cloud HSM | Key Vault, Managed HSM |
| Certificates | ACM | Certificate Manager | Key Vault certificates, App Service certs |
| Web firewall | WAF | Cloud Armor | WAF on Front Door / App Gateway |
| DDoS | Shield | Cloud Armor | DDoS Protection |
| Threat detection | GuardDuty | Security Command Center | Defender for Cloud |
| Posture view | Security Hub | Security Command Center | Defender for Cloud |
| Vulnerability scan | Inspector | Security Command Center / Artifact scanning | Defender for Cloud |
| Auth for apps | Cognito | Identity Platform | Entra External ID (formerly B2C) |
| IaC native | CloudFormation, CDK | Deployment Manager (being retired in favor of Infrastructure Manager), Config Connector | Bicep, ARM templates |
| IaC common | Terraform / OpenTofu | Terraform | Terraform |
| CI/CD | CodeBuild, CodePipeline (CodeCommit closed to new customers) | Cloud Build, Cloud Deploy | Azure DevOps, GitHub Actions |
| Cost tools | Cost Explorer, Budgets | Billing reports, Budgets | Cost Management |

### Networking and hybrid

| Capability | AWS | GCP | Azure |
|---|---|---|---|
| Private link to services | PrivateLink, VPC endpoints | Private Service Connect | Private Link / Private Endpoint |
| Hub routing | Transit Gateway | Network Connectivity Center | Virtual WAN, hub VNet |
| VNet peering | VPC peering | VPC peering | VNet peering |
| VPN | Site-to-Site VPN | Cloud VPN | VPN Gateway |
| Dedicated line | Direct Connect | Cloud Interconnect | ExpressRoute |
| NAT | NAT Gateway | Cloud NAT | NAT Gateway |
| Firewall | Security groups, NACLs, Network Firewall | VPC firewall rules, Cloud NGFW | NSG, Azure Firewall |
| Global accelerator | Global Accelerator | Premium tier + global LB | Front Door |
| On-prem extension | Outposts | Google Distributed Cloud | Azure Local / Azure Arc |

### Mini scenario 1: "I know GCP, what is the AWS way?"

A GCP engineer says: "I create one VPC and subnets in every Region, then use firewall tags." On AWS:
- You create **one VPC per Region** (VPCs do not span Regions). Connect them with peering or Transit Gateway.
- Subnets live in a single AZ.
- Firewalling is via **security groups** (attached to network interfaces, stateful) and optional NACLs (stateless, per subnet), not tags on VMs.
- Permissions for compute use **IAM roles** attached through instance profiles rather than service account keys.

### Mini scenario 2: translating a pipeline

A team has a GCP flow: Pub/Sub topic, Cloud Run service, BigQuery. AWS version: SNS/SQS or EventBridge, ECS Fargate or Lambda, then Redshift or Athena over S3. Differences to plan for: Pub/Sub is one product for topic and subscription (with global endpoints) whereas AWS splits fan-out (SNS) and queueing (SQS); BigQuery is serverless storage plus compute while Redshift has provisioned or serverless options with different tuning.

### Mini scenario 3: translating errors

| Concept | AWS message | What it means | Fix |
|---|---|---|---|
| Permission | `AccessDenied` / `UnauthorizedOperation` | IAM policy or SCP blocks | Check role policy, SCP, resource policy |
| GCP twin | `403 PERMISSION_DENIED` | Missing IAM role binding | Add role to principal |
| Azure twin | `AuthorizationFailed` | Missing RBAC role assignment | Assign role at the right scope |

### Pricing model comparison basics

| Topic | AWS | GCP | Azure |
|---|---|---|---|
| Commitment discounts | Savings Plans, Reserved Instances | Committed use discounts, sustained use (on some) | Reservations, Savings Plans |
| Spot capacity | Spot Instances | Spot VMs | Spot VMs |
| Egress | Charged per GB out, tiered | Charged per GB, tiers by network service tier | Charged per GB out, with free allowance |
| Free offer | Check the current Free Tier (credit-based for new accounts since 2025) | Free tier plus trial credit | Free account with credit, plus always-free services |

Exact prices change. Always use each provider's calculator.

## 🔴 Level 3 - Architect: designing with it

### Where the "twins" really differ (false friends)

| Area | AWS | GCP | Azure | Why it matters |
|---|---|---|---|---|
| VPC scope | Regional | Global | Regional | Multi-Region design is simpler on GCP, needs peering/TGW on AWS |
| Account isolation | Account is the strongest boundary | Project (shares org-level policies) | Subscription | Blast radius and quotas |
| Default egress path | Needs IGW or NAT | Default internet route exists | Default outbound access being retired for new VNets (check docs) | Security posture |
| Message services | SQS vs SNS vs EventBridge | Pub/Sub does both | Service Bus vs Event Grid vs Event Hubs | Pattern choice |
| Managed DB scale | Aurora regional with up to 15 readers | Spanner global, strongly consistent | Cosmos DB multi-model global | Consistency and cost |
| Serverless containers | Fargate (per task) / App Runner | Cloud Run (per request, scales to zero) | Container Apps (scales to zero) | Cost model |
| Identity default | Role assumption with STS | Service account impersonation | Managed identity | Credential hygiene |
| Quota handling | Per account per Region | Per project | Per subscription per Region | Plan increases |

### Design guidance when translating

1. **Translate the requirement, not the service.** "Reliable message delivery with fan-out" may be SNS+SQS on AWS.
2. **Respect the cloud's native model**: accounts and Organizations on AWS, not one big project style.
3. **Check limits and consistency guarantees** of the twin: for example DynamoDB, Bigtable, Cosmos DB differ in consistency and query models.
4. **Rebuild IAM**, do not port it. Roles, trust policies and SCPs are AWS concepts.
5. **Re-evaluate cost.** Serverless-to-serverless moves can change cost profiles sharply (per-request vs per-vCPU-second).
6. **Pilot the riskiest component first** (usually the database or the identity).

### Trade-offs when staying multi-cloud with equivalents

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Use native services per cloud | Best features and integration | Two skill sets, rewriting | Different teams own different clouds |
| Use portable layer (Kubernetes, Postgres, Kafka, Terraform) | Easier moves | You run more yourself, lowest common denominator | Real portability requirement |
| SaaS data platform spanning clouds | One experience | Vendor dependency, egress | Analytics heavy orgs |
| Pick one primary cloud | Simplest, cheapest | Concentration risk | Most companies |

### HA/DR, security, networking, cost: translation notes

- **HA**: AWS "AZ", GCP "zone", Azure "availability zone". Always check which services are zone-redundant by default (for example S3 and DynamoDB are multi-AZ by default; some others need configuration).
- **Security**: map shared responsibility the same way, but read each cloud's defaults (S3 now blocks public access and disables ACLs by default for new buckets, a stricter default than many older setups).
- **Networking**: IP planning matters across clouds; avoid overlapping CIDRs. Cross-cloud links are via VPN or partner interconnects, and cost egress.
- **Cost**: unit differences (per-second vs per-minute vs per-request) make like-for-like comparison tricky. Use a workload model, not a list price.

### Quotas and limits

Never assume limits map one to one. Examples to look up: maximum object size, max items per queue message (SQS 1 MiB currently for standard messages, check docs), function timeout (Lambda 15 minutes; other clouds differ), request rate limits per API. Use Service Quotas on AWS, Quotas page on GCP, and Usage + quotas on Azure.

### When NOT to rely on a mapping table

- For compliance claims: read each provider's compliance pages.
- For pricing: use calculators.
- For performance: benchmark your workload.
- For brand-new services: tables lag. Read the docs.

### Anti-patterns

- Assuming identical consistency or durability numbers.
- Lift-and-shifting IAM policies or service account designs verbatim.
- Choosing a cloud because "it has the same services" without checking the five that matter to you.
- Keeping an old table: product names retire (check the date of any cheat sheet).

## 🌍 Real-world example

**Story:** A company acquired a startup that runs on GCP. Parent is on AWS. They decide to keep the startup on GCP for 18 months and unify later.

- Identity: one corporate identity provider federates into both clouds (IAM Identity Center for AWS, Cloud Identity federation for GCP).
- Observability: OpenTelemetry collectors send to one backend; cloud-native logs stay local.
- Network: a site-to-site VPN between AWS Transit Gateway and Cloud VPN for the first months, upgraded to a partner interconnect when traffic reaches 2 TB per day.
- Data: the startup's BigQuery tables are exported to S3 in Parquet nightly for joint analytics via Athena; the team prices the egress first (about 2 TB per day of transfer, which turns out cheaper than running a duplicate pipeline).
- Decision after a year: move the startup's Cloud Run services to ECS Fargate (similar model) but keep BigQuery, because rewriting 400 analyst queries costs more than the license saved.

```mermaid
flowchart LR
  subgraph AWS
    TGW[Transit Gateway] --- APP[Parent apps]
    ATH[Athena over S3]
  end
  subgraph GCP
    CVPN[Cloud VPN] --- CR[Startup services]
    BQ[BigQuery]
  end
  TGW <-- IPsec VPN --> CVPN
  BQ -- nightly Parquet export --> ATH
  IDP[One identity provider] --> AWS
  IDP --> GCP
```

Reasoning: use the mapping to see which parts are cheap to move (stateless containers) and which are expensive (data warehouse with deep SQL), and move only where the numbers justify it.

## 🧹 Clean up

Nothing was created. If you made practice spreadsheets or notes, keep them. If you opened trial accounts on other clouds to compare, close them or set budgets to avoid charges.

## ⚠️ Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Treating twins as identical | Surprising limits or costs | Read both docs |
| Porting IAM one to one | Insecure or broken | Redesign with roles/SCPs |
| Ignoring VPC scope differences | Wrong network design | Plan per-Region VPCs on AWS |
| Using outdated product names | Wrong docs and searches | Check current names |
| Ignoring egress | Big bills in multi-cloud | Model data flows |
| Comparing list prices | Misleading | Model real workloads |

## ✅ Check yourself

**Beginner**
1. What is the AWS equivalent of GCP Cloud Storage and Azure Blob Storage?
2. What is the Azure name for AWS IAM roles for workloads?
3. Which cloud has a global VPC by default?

**Architect**
4. Why is "same service name list" not enough to move a system between clouds?
5. How would you map GCP Pub/Sub to AWS?

<details>
<summary>Answers</summary>

1. Amazon S3.
2. Managed identities (and service principals).
3. GCP. AWS and Azure virtual networks are regional.
4. Limits, consistency, pricing units, scaling to zero, identity and network models all differ, and they decide cost and correctness.
5. Fan-out: SNS or EventBridge; queueing and buffering: SQS; streaming ordered data: Kinesis or MSK. Pick by delivery, ordering and retention needs.
</details>

## 🎤 Interview questions

<details>
<summary>1. Compare VPCs on AWS and GCP.</summary>
AWS VPCs are regional with subnets per AZ and connect across Regions via peering or Transit Gateway. GCP VPCs are global with regional subnets.
</details>

<details>
<summary>2. What is the Azure equivalent of Direct Connect?</summary>
ExpressRoute. GCP: Cloud Interconnect.
</details>

<details>
<summary>3. How do the account hierarchies differ?</summary>
AWS: Organization, OUs, accounts. GCP: Organization, folders, projects. Azure: tenant, management groups, subscriptions, resource groups.
</details>

<details>
<summary>4. When is multi-cloud justified?</summary>
Acquisitions, specific best-of-breed services, regulatory exit plans, customer demands. Not just to avoid lock-in.
</details>

<details>
<summary>5. How do you translate serverless container platforms?</summary>
Cloud Run to Fargate or App Runner (Container Apps on Azure); check scale-to-zero behaviour and per-request vs per-second billing.
</details>

## 📚 Official docs

- AWS products overview: https://aws.amazon.com/products/
- Google Cloud to AWS services comparison: https://cloud.google.com/docs/get-started/aws-azure-gcp-service-comparison
- AWS Global Infrastructure: https://aws.amazon.com/about-aws/global-infrastructure/
- Azure to AWS comparison: https://learn.microsoft.com/en-us/azure/architecture/aws-professional/services

## 🔗 Related topics

- Previous: [132. Reference architectures](../132-reference-architectures/README.md)
- Next: [134. Certification roadmap](../134-certification-roadmap/README.md)
- Related: [Choosing compute and services](../127-choosing-compute-and-services/README.md), [Hybrid and multicloud](../130-hybrid-and-multicloud/README.md), [What is AWS](../../01-aws-fundamentals/001-what-is-aws/README.md), [VPC](../../03-networking-vpc/021-vpc/README.md)
