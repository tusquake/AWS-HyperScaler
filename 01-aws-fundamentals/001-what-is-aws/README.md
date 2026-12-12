# 001. What is AWS?

> Amazon Web Services (AWS) is a huge menu of rented computing services (servers, storage, databases, networks, AI) that you use over the internet and pay for only while you use them.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~40 min | **Cost to practice:** Free (only reading and a few read-only commands; the optional hands-on creates nothing that costs money)

## 🧠 In plain English (real-world analogy)

Think of AWS as a **giant shared kitchen and warehouse district** that you can rent from by the minute.

- You do not build your own kitchen. You walk in, pick the oven you need, cook, and walk out.
- You pay for the minutes the oven was on. When you leave, the bill stops.
- The district has thousands of different stations: ovens, fridges, delivery trucks, security guards, even robot chefs.
- The district has many locations around the world. You pick the one closest to your customers.
- The district owner keeps the building safe. You are still responsible for locking **your own** food cabinet.

| Analogy | AWS term |
|---|---|
| The whole district | AWS (the cloud provider) |
| One station (oven, fridge, truck) | A **service** (EC2, S3, Lambda...) |
| A district in a city | A **Region** (for example `us-east-1`) |
| Your rented cabinet and key | Your **AWS account** and your IAM permissions |
| Paying per minute | Pay-as-you-go pricing |
| The district's front desk | The AWS Management Console, CLI and APIs |

**Where the analogy breaks:** a real shared kitchen is one building. AWS is hundreds of services built on the same foundations, and most of them are controlled by **API calls** (small web requests). The Console is just a friendly front end for those same calls.

## 🤔 Why does this exist?

Amazon had to build very strong internal computing systems to run its own shop. Around 2006 it started renting the same building blocks to other companies. That is how AWS began (S3 and EC2 launched in 2006).

- **Buying servers is slow.** Ordering, shipping and installing hardware takes weeks. In AWS you get a server in about a minute.
- **Guessing capacity is expensive.** Buy too few servers and the site falls over on a big day. Buy too many and money sits idle. AWS lets you scale up and down.
- **Running data centers is hard.** Power, cooling, networking, spare parts and security guards are not your core business.
- **Going global is hard.** Opening a data center in another country is a big project. In AWS it is a drop-down menu.
- **Small teams can use big-company tools.** A student can use the same database technology as a bank.

## ⚡ In one minute

- AWS is a **cloud provider**: you rent building blocks instead of buying hardware.
- It offers **well over 200 services** across compute, storage, databases, networking, security, analytics, machine learning and more. You will use a handful of them every day.
- Everything runs in **Regions** (geographic areas) made of **Availability Zones** (separate data center groups). See [004-global-infrastructure-regions-and-azs](../004-global-infrastructure-regions-and-azs/README.md).
- You talk to AWS through the **Console** (web page), the **CLI** (terminal) or **SDKs** (code). All of them call the same APIs.
- You pay **as you go**. Many services also offer discounts for commitment.
- Security is a **shared responsibility**: AWS secures the cloud, you secure what you put in it. See [009-shared-responsibility-model](../009-shared-responsibility-model/README.md).
- AWS is the largest cloud provider by market share. Its main rivals are Microsoft Azure and Google Cloud.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Cloud computing | Renting computing power over the internet instead of owning it. |
| AWS account | The container for your resources, bills and permissions. |
| Service | One product, such as S3 (file storage) or EC2 (virtual servers). |
| Region | A geographic area with several data center groups, like `us-east-1` (N. Virginia). |
| Availability Zone (AZ) | One or more separate data centers inside a Region, like `us-east-1a`. |
| Resource | One thing you created: a bucket, a server, a database. |
| API | A web address and format that programs use to ask AWS to do something. |
| Console | The AWS website where you click around. |
| CLI | The `aws` command-line tool. |
| SDK | A code library (Python `boto3`, JavaScript, Java...) that calls the API. |
| IaaS / PaaS / SaaS | Infrastructure, Platform, Software "as a Service": how much AWS manages for you. |
| Pay-as-you-go | You are billed for actual usage, not a fixed purchase. |

## 🟢 Level 1 - Beginner: the basics

### The main families of services

You do not need to learn 200 services. Learn the **families** first. Each family is a shelf in the warehouse.

| Family | What it is for | Famous examples |
|---|---|---|
| Compute | Running your code | EC2 (virtual servers), Lambda (functions), ECS/EKS (containers) |
| Storage | Keeping files and disks | S3 (objects), EBS (disks), EFS (shared files) |
| Databases | Keeping structured data | RDS, Aurora, DynamoDB |
| Networking | Connecting things safely | VPC, Route 53 (DNS), CloudFront (CDN), ELB (load balancers) |
| Security and identity | Who can do what | IAM, KMS, GuardDuty, WAF |
| Management | Watching and controlling | CloudWatch, CloudTrail, Organizations, CloudFormation |
| Analytics and AI | Learning from data | Athena, Glue, SageMaker AI, Bedrock |
| Integration | Connecting parts of apps | SQS, SNS, EventBridge, Step Functions |

You will meet each of these later in this repo. This first topic is the map, not the territory.

### How you use AWS

```mermaid
flowchart LR
    You["You or your app"] -->|"Console click, CLI command, SDK call"| API["AWS API endpoint"]
    API --> Auth["Check: who are you? allowed?"]
    Auth --> Svc["The service does the work"]
    Svc --> Res["Resource created or changed"]
```

Every request goes through the same three steps:

1. **Authenticate:** AWS checks who you are (a user, a role, an access key).
2. **Authorize:** AWS checks your permissions (IAM policies). See [012-iam-fundamentals](../../02-iam-and-identity/012-iam-fundamentals/README.md).
3. **Act:** the service does the work, and (if enabled) writes a record to a log.

### Three ways to rent compute (IaaS, PaaS, SaaS)

| Model | You manage | AWS manages | AWS example |
|---|---|---|---|
| IaaS (Infrastructure) | OS, runtime, app, data | Hardware, virtualization | EC2 |
| PaaS (Platform) | App and data | OS, runtime, scaling | Elastic Beanstalk, Lambda, RDS |
| SaaS (Software) | Just use it | Everything | Amazon WorkMail, Amazon Connect |

More managed means less work and less control. Neither is "better". You choose per workload.

### How AWS charges you (the 30-second version)

You are billed for three kinds of things:

1. **Compute time:** per second or per hour that a server runs.
2. **Storage:** per GB per month stored.
3. **Data transfer:** data going **out** to the internet, or between Regions and sometimes AZs, costs money. Data coming **in** from the internet is generally free.

Details are in [008-billing-and-cost-basics](../008-billing-and-cost-basics/README.md). The free options for new accounts are in [005-setup-free-account-and-free-tier](../005-setup-free-account-and-free-tier/README.md).

### First hands-on: look at AWS without creating anything

**Cost:** free. We only read public pages and, if you already have an account, run read-only commands.

**Part A: no account needed.**

1. Open the AWS service catalog page: `https://aws.amazon.com/products/`.
2. Click two or three categories (for example Compute, Storage) and read the one-line description of each service.
3. Open the Regions page: `https://aws.amazon.com/about-aws/global-infrastructure/` and find the Region closest to you.

✅ You should see the services grouped by category, and a world map with Regions marked.

**Part B: if you already have an account (see topic 005 to create one).**

Sign in to the Console and notice three things in the top bar:

- The **account name** (top right).
- The **Region selector** (next to it). Choose **US East (N. Virginia) us-east-1**. This repo uses `us-east-1` in all examples.
- The **search bar** (top left). Type `S3` and press Enter.

Then in a terminal (or CloudShell, see [006-console-cli-and-cloudshell](../006-console-cli-and-cloudshell/README.md)), run these read-only commands:

```bash
# Who am I?
aws sts get-caller-identity

# Which Regions can this account use?
aws ec2 describe-regions --query "Regions[].RegionName" --output text

# Which Availability Zones are in us-east-1?
aws ec2 describe-availability-zones --region us-east-1 \
    --query "AvailabilityZones[].ZoneName" --output text
```

✅ You should see something like this for the first command (your account id will differ):

```json
{
    "UserId": "AIDAEXAMPLEEXAMPLE12",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/my-user"
}
```

**What just happened?** `sts get-caller-identity` asked AWS "who am I?" and AWS answered with your account number and your identity. It is the best "is my CLI set up correctly?" test. The next two commands asked the EC2 API for facts about the global map. You created nothing, so nothing is billed.

## 🟡 Level 2 - Practitioner: using it for real

### Service categories you will use in a typical app

Almost every real application on AWS looks like this. Learn this one picture well.

```mermaid
flowchart TD
    U["Users"] --> CF["CloudFront (CDN)"]
    CF --> ALB["Application Load Balancer"]
    ALB --> App["EC2 / ECS / Lambda (your code)"]
    App --> DB[("RDS or DynamoDB (database)")]
    App --> S3[("S3 (files)")]
    App --> Q["SQS queue (background jobs)"]
    CW["CloudWatch (logs, metrics, alarms)"] -.-> App
    IAM["IAM (permissions)"] -.-> App
```

### Ways to talk to AWS, compared

| Method | Best for | Watch out for |
|---|---|---|
| Console | Learning, exploring, one-off checks | Clicks cannot be repeated or reviewed |
| CLI | Quick tasks, scripts, automation | Needs credentials set up safely |
| SDKs (boto3 etc.) | Calling AWS from your application code | Use roles, never hard-code keys |
| Infrastructure as Code (CloudFormation, CDK, Terraform) | Repeatable environments | Learning curve, state handling |

Rule of thumb: **explore in the Console, then write it down as code.**

### Mini scenario 1: "Which service should I use?"

A friend asks you to host a personal photo gallery. Walk through the map:

| Need | Choice | Why |
|---|---|---|
| Store the photos | S3 | Cheap, durable file storage |
| Serve them fast worldwide | CloudFront in front of S3 | Caches copies near viewers |
| Resize photos on upload | Lambda triggered by S3 | Runs only when a photo arrives |
| Store titles and tags | DynamoDB | Simple, scales without servers |
| Watch for errors | CloudWatch | Logs and alarms |

No virtual server was needed at all. That is a typical "serverless" answer. You will learn each of these in later topics.

### Mini scenario 2: "Show me what I am already running"

A new teammate joins and asks what exists in the account. Safe, read-only commands:

```bash
# Instances in us-east-1
aws ec2 describe-instances --region us-east-1 \
    --query "Reservations[].Instances[].[InstanceId,State.Name,InstanceType]" \
    --output table

# S3 buckets (S3 is global in listing, buckets live in a Region)
aws s3 ls

# Spend so far this month (needs Cost Explorer enabled; see topic 008)
aws ce get-cost-and-usage \
    --time-period Start=2026-12-01,End=2026-12-12 \
    --granularity MONTHLY --metrics UnblendedCost
```

If the first command prints an empty table, the account has no EC2 instances in that Region. Remember that resources are **per Region**: always check the Region in the top bar or the `--region` flag.

### Mini scenario 3: a common first error

```text
An error occurred (UnauthorizedOperation) when calling the DescribeInstances operation:
You are not authorized to perform this operation.
```

Meaning: you are signed in, but your identity has no permission for that action. Fix: ask the account admin for the right IAM policy, or if it is your own account, attach a policy to the user or role. This is covered in [015-policies-and-json](../../02-iam-and-identity/015-policies-and-json/README.md).

Another very common one:

```text
Unable to locate credentials. You can configure credentials by running "aws configure".
```

Meaning: the CLI has no credentials. Fix: use `aws configure sso` (recommended for people) or CloudShell. See topic 006.

### The AWS pricing model in four ideas

| Idea | Meaning | Example |
|---|---|---|
| On demand | Pay for what you use, no commitment | EC2 per second |
| Commitment discounts | Promise steady usage for 1 or 3 years, pay less | Savings Plans, Reserved Instances |
| Spare capacity | Use unused capacity at a big discount, can be interrupted | EC2 Spot |
| Free options | Always-free amounts and new-account credits | Lambda monthly free requests; see topic 005 |

Prices differ by Region and change over time. Always check the pricing page of the service, or use the AWS Pricing Calculator (`https://calculator.aws/`).

### Monitoring and troubleshooting basics

- **CloudWatch** collects metrics, logs and alarms.
- **CloudTrail** records "who called which API and when". It is your audit trail.
- **AWS Health Dashboard** shows AWS-side problems and planned maintenance for your account.
- Most "it does not work" problems are one of: wrong Region, missing permission, wrong network rule, or a service quota. Check them in that order.

## 🔴 Level 3 - Architect: designing with it

### What makes AWS an "architecture" topic

At architect level the question is no longer "what is S3?" but "what is the shape of the whole system, and what happens when one part fails?" AWS gives you the **Well-Architected Framework** with six pillars as a thinking checklist:

| Pillar | Question it asks |
|---|---|
| Operational excellence | Can we run, watch and improve this safely? |
| Security | Is access least-privilege, and is data protected? |
| Reliability | What happens when something breaks? |
| Performance efficiency | Are we using the right kind and size of resource? |
| Cost optimization | Are we paying only for value? |
| Sustainability | Are we using resources efficiently? |

### The structure of AWS you must design around

| Layer | Scope | Failure it protects against |
|---|---|---|
| Resource (instance, volume) | One thing | Not much; assume it can die |
| Availability Zone | Separate data center group | Power, cooling, a building problem |
| Region | Geographic area, independent | A whole-Region event, law or latency needs |
| Account | Billing and security boundary | A mistake or breach blast radius |
| Edge locations | Many cities, CDN and DNS | Slow users far from your Region |

Design rules that follow from this:

1. **Spread across at least two AZs** for anything that must stay up.
2. **Use multiple accounts** to separate production from test and to limit blast radius. See [007-accounts-and-organizations](../007-accounts-and-organizations/README.md).
3. **Pick Regions on purpose:** latency, law (data residency), service availability, price.
4. **Treat servers as replaceable.** Keep data in managed services, not on one machine's disk.

### Trade-offs: how much to let AWS manage

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Virtual servers (EC2) | Full control, any software | You patch, scale, secure the OS | Legacy apps, special needs |
| Containers (ECS, EKS, Fargate) | Portable, good density | Cluster concepts to learn | Microservices, steady workloads |
| Serverless (Lambda, DynamoDB, S3) | No servers, scales to zero, low ops | Limits (time, size), vendor-specific | Spiky or event-driven work |
| Managed databases (RDS, Aurora) | Backups, patching, failover built in | Less low-level control, cost | Most relational needs |
| Self-managed on EC2 | Maximum control | You own backups, HA, upgrades | Rarely; only with a clear reason |

### Security and cost at the top level

- **Security:** turn on MFA for the root user and use IAM Identity Center for people. Prefer roles over long-lived keys. Enable CloudTrail in all Regions. See [012-iam-fundamentals](../../02-iam-and-identity/012-iam-fundamentals/README.md) and [017-identity-center-sso](../../02-iam-and-identity/017-identity-center-sso/README.md).
- **Networking:** keep databases in private subnets. Use security groups as the main firewall.
- **Cost levers:** right-size, shut off what is idle, use commitment discounts for steady load, use Spot for fault-tolerant work, put caches and CDNs in front of heavy reads, and watch data transfer.
- **Quotas:** every service has default limits per Region. Plan increases before launches. See [010-service-quotas-and-limits](../010-service-quotas-and-limits/README.md).

### When NOT to use AWS (or the public cloud)

- A tiny, steady workload on one cheap VPS may cost far less elsewhere.
- Strict rules that forbid any third-party hosting (rare, but they exist).
- Workloads that need very special hardware you can only get on premises.
- A team with no one to learn it and no budget to keep it secure. Cloud makes mistakes faster too.

### Equivalents on other clouds

| AWS | Google Cloud | Azure |
|---|---|---|
| EC2 | Compute Engine | Virtual Machines |
| S3 | Cloud Storage | Blob Storage |
| Lambda | Cloud Functions / Cloud Run functions | Azure Functions |
| RDS / Aurora | Cloud SQL / AlloyDB | Azure SQL / Database for PostgreSQL |
| IAM | Cloud IAM | Microsoft Entra ID + Azure RBAC |
| VPC (regional) | VPC (global) | Virtual Network (regional) |
| CloudWatch | Cloud Monitoring and Logging | Azure Monitor |

Concepts transfer well. The names and some defaults differ. If you know the GCP side, see [the GCP sibling repo](../../../GCP-HyperScaler/README.md).

### Anti-patterns

- One giant account for everything.
- Using the root user for daily work.
- Choosing a Region randomly, then discovering a needed service is not there.
- Lifting an on-premises design as is and expecting savings.
- Hard-coded access keys in source code.
- Never looking at the bill until the month ends.

## 🌍 Real-world example

**Story:** "Brightleaf", a small online plant shop, runs a single rented server in a hosting company. Black Friday traffic is 20 times normal. In 2025 the site crashed for three hours during the sale.

**Move to AWS, step by step:**

1. Static images and the product pages go to **S3** behind **CloudFront**. Most visitors are now served from a nearby cache.
2. The web app runs on **ECS with Fargate** across **two AZs** behind an **Application Load Balancer**.
3. Orders go to **Aurora PostgreSQL** with a standby in a second AZ.
4. Order emails are queued in **SQS** and sent by a **Lambda** function, so a slow email provider never blocks a checkout.
5. **CloudWatch alarms** page the team if the error rate rises.

```mermaid
flowchart LR
    V["Visitors"] --> CF["CloudFront"]
    CF --> S3[("S3 images")]
    CF --> ALB["ALB"]
    ALB --> F1["Fargate tasks AZ-a"]
    ALB --> F2["Fargate tasks AZ-b"]
    F1 --> DB[("Aurora primary AZ-a")]
    F2 --> DB
    DB -.-> DBS[("Aurora standby AZ-b")]
    F1 --> Q["SQS"]
    Q --> L["Lambda: send email"]
```

**Numbers (illustrative, not a quote):** normal month about 400 USD, Black Friday week adds roughly 150 USD because tasks scale from 2 to 12 and back. The old plan was to buy a server 10 times bigger for the whole year.

**Reasoning:** the shop pays for the peak only during the peak. A single-AZ failure no longer takes the shop down. The team can rebuild the whole environment from code in a new account if needed.

## 🧹 Clean up

This topic's hands-on created nothing. If you followed along elsewhere:

```bash
# Confirm nothing is running in us-east-1
aws ec2 describe-instances --region us-east-1 \
    --query "Reservations[].Instances[?State.Name!='terminated'].InstanceId" --output text

aws s3 ls
```

Both should print nothing. Then check **Billing and Cost Management -> Bills** in the Console for any surprise charge.

## ⚠️ Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Thinking "free tier" means "free forever" | Surprise bills after credits or time run out | Read topic 005; set a budget alert |
| Working in the wrong Region | Resources "disappear" | Always check the Region selector |
| Using the root user daily | One leaked password is a total loss | Create an admin via IAM Identity Center |
| Forgetting resources running | Slow, silent charges | Tag everything, clean up, use budgets |
| Learning every service at once | Overwhelm | Learn the families, then go deep one at a time |
| Treating the Console as the source of truth | No history, no repeatability | Move to infrastructure as code |

## ✅ Check yourself

**Beginner**

1. What is the difference between a Region and an Availability Zone?
2. Name the three ways to interact with AWS.
3. What does "pay-as-you-go" mean?

**Architect**

4. Why should production and test run in separate AWS accounts?
5. A team wants to move a steady, always-on server unchanged to AWS and expects big savings. What would you tell them?

<details>
<summary>Answers</summary>

1. A Region is a geographic area (like N. Virginia). An AZ is one or more separate data centers inside a Region. A Region has several AZs (at least three).
2. Console (web), CLI (terminal) and SDKs (code). Infrastructure as code tools also work through the API.
3. You are billed for the resources you actually use (time, storage, data moved) rather than buying hardware up front.
4. Accounts are strong security and billing boundaries. A mistake or breach in test cannot touch production, permissions are simpler, and costs are easy to split.
5. A plain "lift and shift" often saves little and can cost more. Savings come from right-sizing, commitment discounts (Savings Plans), managed services, and scaling down when idle. Re-design where it pays off.

</details>

## 🎤 Interview questions

<details>
<summary>1. What is cloud computing and why would a company use AWS?</summary>

Cloud computing is renting computing resources over the internet with pay-as-you-go pricing. Companies use AWS for speed (resources in minutes), elasticity (scale up and down), global reach, a wide service catalog and not having to run data centers.
</details>

<details>
<summary>2. What are the main service families on AWS?</summary>

Compute (EC2, Lambda, containers), storage (S3, EBS, EFS), databases (RDS, Aurora, DynamoDB), networking (VPC, Route 53, CloudFront, ELB), security and identity (IAM, KMS), management (CloudWatch, CloudTrail, Organizations), analytics and AI, and application integration (SQS, SNS, EventBridge).
</details>

<details>
<summary>3. Explain IaaS, PaaS and SaaS with AWS examples.</summary>

IaaS gives you raw infrastructure (EC2). PaaS manages the platform so you bring only code and data (Elastic Beanstalk, Lambda, RDS). SaaS is a finished application you just use (Amazon Connect, WorkMail).
</details>

<details>
<summary>4. How does every AWS request get processed?</summary>

The request hits an API endpoint, AWS authenticates the caller, evaluates IAM policies to authorize it, then the service performs the action. CloudTrail can record the call.
</details>

<details>
<summary>5. Name the six pillars of the Well-Architected Framework.</summary>

Operational excellence, security, reliability, performance efficiency, cost optimization and sustainability.
</details>

<details>
<summary>6. How would you make an application survive the loss of a data center?</summary>

Run it in at least two Availability Zones: a load balancer in front, compute in both AZs, and a database with a Multi-AZ standby. Keep state out of individual servers.
</details>

## 📚 Official docs

- [What is AWS?](https://aws.amazon.com/what-is-aws/)
- [AWS products and services](https://aws.amazon.com/products/)
- [AWS global infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [AWS Free Tier (Billing docs)](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier.html)

## 🔗 Related topics

- Previous: this is the first topic.
- Next: [002-why-aws-is-used](../002-why-aws-is-used/README.md)
- [003-cloud-computing-fundamentals](../003-cloud-computing-fundamentals/README.md)
- [004-global-infrastructure-regions-and-azs](../004-global-infrastructure-regions-and-azs/README.md)
- [009-shared-responsibility-model](../009-shared-responsibility-model/README.md)
- [012-iam-fundamentals](../../02-iam-and-identity/012-iam-fundamentals/README.md)
