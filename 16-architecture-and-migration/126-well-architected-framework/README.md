# 126. Well-Architected Framework

> AWS's checklist of good design habits, grouped into six pillars. Use it to review a workload, find risks early and compare design choices in a common language.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** Free (the Well-Architected Tool has no charge)

---

## 🧠 In plain English (real-world analogy)

Think of **a building inspector's checklist for a house**. Before you move in, an inspector checks the foundation, wiring, fire exits, plumbing, heating costs and whether the roof will survive a storm. They do not tell you which paint colour to pick; they ask whether the house is safe, comfortable and affordable to live in.

| House inspection | Well-Architected |
|---|---|
| The inspector's checklist | The **Framework** (questions and best practices) |
| Sections: structure, electrical, fire, energy... | The six **pillars** |
| A defect they flag as serious | A **high risk issue (HRI)** |
| The inspection report | The **improvement plan** in the Well-Architected Tool |
| Special checklist for a pool or an old house | A **lens** (for example Serverless, SaaS, Generative AI) |
| Re-inspection after repairs | A **milestone** and review again |

> 💡 **Where the analogy breaks:** a house inspection is pass/fail by code. Well-Architected is not a certification. It is a conversation about trade-offs. You may knowingly accept a risk if the business agrees.

---

## 🤔 Why does this exist?

- **Teams repeat the same mistakes** (single points of failure, open buckets, no backups, runaway bills).
- **AWS reviewed thousands of customer workloads** and distilled lessons into reusable guidance.
- **A shared vocabulary:** engineers, managers and auditors can discuss risk the same way.
- **Trade-offs are explicit:** more reliability costs more; more security can slow delivery.
- **Early review is cheap:** fixing design in week 2 costs far less than fixing it after an outage.

---

## ⚡ In one minute

- Six pillars: **Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability**.
- You answer questions about a **workload** (an app or system that delivers business value), and get a list of risks.
- The free **AWS Well-Architected Tool** in the console records answers, flags **high** and **medium** risk issues, and builds an improvement plan.
- **Lenses** add focus for specific areas (Serverless, SaaS, Generative AI, Machine Learning, Data Analytics, and others).
- It is guidance, not law. Document accepted risks.
- In November 2026 AWS consolidated the six pillar whitepapers into one unified Framework document, added a **Cloud Foundations** section and moved workload content under **Cloud Workloads**. The six pillars remain the core idea.
- Do reviews at design time, before launch, and at least yearly.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Workload** | A set of resources and code that together deliver a business outcome |
| **Pillar** | One of the six quality areas |
| **Design principle** | A guiding rule inside a pillar |
| **Best practice** | A specific recommended action (for example "automate backups") |
| **Question** | A review prompt that checks one area with best practices as choices |
| **HRI / MRI** | High / Medium Risk Issue found by the review |
| **Lens** | An extension focused on a technology or industry |
| **Milestone** | A saved snapshot of review answers at a point in time |
| **Improvement plan** | The prioritised list of fixes from the review |
| **Shared responsibility** | AWS secures the cloud itself; you secure what you put in it |
| **Cloud Foundations** | Foundational capabilities to have before pillar-level work (new in the 2026 update) |
| **Framework Review (WAFR)** | The structured review process |

---

## 🟢 Level 1 - Beginner: the basics

### The six pillars

```mermaid
flowchart TB
    W["Your workload"] --> OE["Operational Excellence"]
    W --> SEC["Security"]
    W --> REL["Reliability"]
    W --> PE["Performance Efficiency"]
    W --> CO["Cost Optimization"]
    W --> SU["Sustainability"]
```

| Pillar | Core question | Everyday example |
|---|---|---|
| **Operational Excellence** | Can we run, observe and improve this safely? | Deploy with a pipeline, have dashboards and runbooks, learn from incidents |
| **Security** | Is data and access protected? | Least-privilege IAM, encryption, logging, MFA |
| **Reliability** | Does it keep working and recover from failure? | Multi-AZ, backups, health checks, tested recovery |
| **Performance Efficiency** | Do we use resources well to meet demand? | Right instance or serverless choice, caching, load testing |
| **Cost Optimization** | Do we avoid waste and spend where value is? | Right-sizing, tagging, Savings Plans, deleting idle resources |
| **Sustainability** | Do we minimise environmental impact? | Efficient instances, higher utilisation, less stored data |

### How it works under the hood

The Framework is built on a simple loop:

1. **Describe** the workload and its business goals (traffic, data sensitivity, downtime tolerance).
2. **Ask** questions per pillar. Each question lists best practices; you choose which you follow.
3. **Score** answers into risks. Missing critical practices become HRIs.
4. **Plan** improvements, ordered by risk and effort.
5. **Improve** and take a **milestone**. Repeat.

Why designed as questions instead of rules: every business has different needs. A hobby blog and a payment system should not use the same recovery targets. Questions make you state your needs and then check your design against them.

### Design principles across the pillars (short)

| Pillar | A few principles |
|---|---|
| Operational Excellence | Perform operations as code, make small reversible changes, learn from failure |
| Security | Strong identity foundation, traceability, protect data in transit and at rest, automate security |
| Reliability | Automatically recover, test recovery, scale horizontally, manage change with automation |
| Performance Efficiency | Democratize advanced tech, go global in minutes, use serverless, experiment often |
| Cost Optimization | Adopt a consumption model, measure efficiency, stop undifferentiated heavy lifting, analyse spend |
| Sustainability | Understand impact, set goals, maximise utilisation, use managed services, reduce downstream impact |

### Tool, console and CLI hands-on

**Cost:** free. **Region:** `us-east-1`.

**Console steps**
1. Open **AWS Well-Architected Tool**.
2. **Define workload:** name `my-shop`, environment `Production`, Region `us-east-1`, industry type, and a short description.
3. Choose the **AWS Well-Architected Framework** lens (add others if relevant).
4. Click **Start reviewing**, answer a few questions in one pillar (for example Security), and watch the risk counts update.
5. Open **Improvement plan** to read what to fix first.

**CLI** (documented commands)

```bash
aws wellarchitected list-lenses --region us-east-1

aws wellarchitected create-workload --region us-east-1 \
  --workload-name my-shop \
  --description "Sample shop for learning" \
  --environment PREPRODUCTION \
  --lenses wellarchitected \
  --review-owner "me@example.com" \
  --aws-regions us-east-1

aws wellarchitected list-workloads --region us-east-1
```

✅ **You should see** the lens list including `wellarchitected`, a returned `WorkloadId` and `WorkloadArn`, and the workload in the list.

**What just happened?** You created a record of a workload and attached a lens. Nothing in your account was changed; the tool only stores your answers and computes risk counts.

---

## 🟡 Level 2 - Practitioner: using it for real

### Running a good review

| Step | Tips |
|---|---|
| **Scope** | Review one workload, not "the whole company" |
| **People** | Architect, developer, operations, security, and a business owner |
| **Time** | Plan 2-4 hours per lens for a first pass; split by pillar |
| **Evidence** | Answer "yes" only when you can show it (a screenshot, a policy, a runbook) |
| **Notes** | Record why you chose "not applicable" or accepted a risk |
| **Output** | A short plan with owners and dates, not a 60-page report |

### What good practice looks like per pillar (AWS examples)

| Pillar | Practices and services |
|---|---|
| Operational Excellence | IaC ([CloudFormation](../../08-infrastructure-as-code/079-cloudformation/README.md)), CI/CD, [CloudWatch](../../10-observability/088-cloudwatch-metrics-and-dashboards/README.md), runbooks in Systems Manager, post-incident reviews |
| Security | [IAM](../../02-iam-and-identity/012-iam-fundamentals/README.md) least privilege, [Identity Center](../../02-iam-and-identity/017-identity-center-sso/README.md), [KMS](../../11-security/096-kms/README.md), [CloudTrail](../../10-observability/092-cloudtrail/README.md), [GuardDuty](../../11-security/100-guardduty-and-security-hub/README.md) |
| Reliability | Multi-AZ, [Auto Scaling](../../04-compute/041-auto-scaling-groups/README.md), backups, retries with backoff, tested [DR](../../14-reliability-engineering/118-disaster-recovery/README.md) |
| Performance Efficiency | Pick correct compute, caching ([CloudFront](../../03-networking-vpc/027-cloudfront-and-global-accelerator/README.md), ElastiCache), database fit, load tests |
| Cost Optimization | Tags, [Budgets](../../12-cost-management/105-budgets-and-alerts/README.md), [Savings Plans](../../12-cost-management/106-savings-plans-and-reserved-instances/README.md), right-sizing, lifecycle policies |
| Sustainability | Graviton instances, serverless, autoscaling, storage lifecycle, regional choice |

### Scenario 1: pre-launch review of a web app

A team plans a launch in 3 weeks. The review finds:

| Finding | Pillar | Risk | Fix |
|---|---|---|---|
| Single-AZ database | Reliability | High | Enable Multi-AZ, test failover |
| Root account has no MFA | Security | High | Enable MFA, stop using root |
| No alarms on errors or latency | Operational Excellence | Medium | Add CloudWatch alarms and an on-call route |
| Instances oversized by 3x | Cost | Medium | Right-size using Compute Optimizer |
| No load test | Performance | Medium | Run a test at 2x expected traffic |

They fix the two highs before launch and schedule the mediums, then save a **milestone** named "pre-launch".

### Scenario 2: review as part of a pipeline

Teams embed a lightweight check: infrastructure code scanning (for example cfn-guard or similar policy tools), AWS Config rules for drift, and Security Hub standards. These automate parts of the Security and Reliability questions so the human review focuses on design.

### Scenario 3: using lenses

| Lens | Use when |
|---|---|
| **Serverless Applications** | Lambda, API Gateway, DynamoDB apps |
| **SaaS** | Multi-tenant software products |
| **Generative AI / Machine Learning** | Bedrock, SageMaker workloads |
| **Data Analytics** | Lakes, warehouses, streaming |
| **Container Build / Financial Services / Government and others** | Domain-specific needs |

Custom lenses let your company add its own standards as questions in the same tool. Lens availability changes, so run `aws wellarchitected list-lenses` to see the current list.

### Supporting AWS services

| Service | Helps with |
|---|---|
| **Well-Architected Tool** | Reviews, milestones, reports, sharing |
| **Trusted Advisor** | Automated checks on cost, security, fault tolerance, performance, quotas |
| **AWS Config / Security Hub** | Continuous compliance against rules |
| **Compute Optimizer** | Right-sizing advice |
| **Resilience Hub** | Resiliency assessment against RTO/RPO targets (see [120](../../14-reliability-engineering/120-resilience-hub-and-backup-strategy/README.md)) |
| **Cost Explorer / Budgets** | Spend visibility and alerts |
| **Service Quotas** | Limit awareness |

### Pricing and monitoring

The Well-Architected Tool itself is free. You pay for resources you create while fixing risks. Track progress by comparing HRI counts across milestones and by sharing the workload with colleagues or an AWS partner/solutions architect (via the tool's sharing feature) for a review session.

### Troubleshooting a review

| Problem | Fix |
|---|---|
| Everyone answers "yes" to everything | Require evidence; sample-check two answers |
| Hundreds of risks, no progress | Fix only HRIs first; cap work in progress |
| Review never repeated | Schedule yearly and after big changes |
| Findings ignored | Give each item an owner and a date; track in your ticket system |
| Debates about pillar priority | Rank by business goals (see Architect section) |

---

## 🔴 Level 3 - Architect: designing with it

### Trade-offs between pillars

Pillars pull in different directions. A good architect makes the choice visible.

| Tension | Example | How to decide |
|---|---|---|
| Reliability vs Cost | Multi-Region active-active doubles spend | Tie to the cost of downtime per hour |
| Security vs Operational speed | Strict approvals slow releases | Automate guardrails (SCPs, policy as code) so safe paths are fast |
| Performance vs Cost | Over-provisioning avoids latency | Autoscale, cache and measure |
| Sustainability vs Performance | Highest-spec instances for peaks | Use utilisation targets and efficient silicon |
| Operational Excellence vs Time | Skipping runbooks to ship | Define a minimum "operable" bar for launch |

### Prioritising with business context

1. Write the workload's **tier**: how much downtime and data loss the business tolerates (RTO/RPO), data sensitivity, and expected growth.
2. Rank the pillars for this workload (for example, a trading system ranks Reliability and Security first; an internal batch job ranks Cost first).
3. Convert ranking into **targets** (SLOs, budgets, encryption requirements).
4. Review against targets, and accept documented risks where the business agrees.

### Architecture patterns that satisfy multiple pillars

| Pattern | Pillars helped |
|---|---|
| Stateless services behind a load balancer across AZs | Reliability, Performance, Cost |
| Managed and serverless services | Operational Excellence, Sustainability, Cost |
| Infrastructure as code and immutable deploys | Operational Excellence, Security, Reliability |
| Event-driven decoupling with queues | Reliability, Performance |
| Multi-account with guardrails ([128](../128-landing-zone-and-multi-account-strategy/README.md)) | Security, Operational Excellence |
| Caching and CDN | Performance, Cost, Sustainability |

### Governing reviews at scale

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Ad hoc reviews by team | Cheap, flexible | Inconsistent, forgotten | Small orgs |
| Scheduled reviews with the Tool and custom lens | Consistent, comparable | Needs a facilitator | Mid-size and many teams |
| Automated continuous checks plus periodic human review | Catches drift fast | Tooling effort | Large, regulated organisations |
| External partner review | Fresh eyes, expertise | Cost, scheduling | High-stakes launches |

Use Tool features such as **organisation-wide sharing**, **custom lenses**, **profiles** (priorities for a workload type) and **Jira/ticket integration** where available, and roll up risk counts for leadership.

### HA, DR and SLA from the Reliability view

- Start with the **SLA** you must meet; compute the composite availability of your chain (multiply component availabilities for serial dependencies).
- Choose a DR strategy by RTO/RPO: backup and restore, pilot light, warm standby, active-active (see [129](../129-high-availability-and-multi-region/README.md) and [118](../../14-reliability-engineering/118-disaster-recovery/README.md)).
- Test failure: game days and fault injection ([119](../../14-reliability-engineering/119-chaos-engineering-with-fis/README.md)).

### Security view

Apply defence in depth: identity, network, data, detection, response. Use multi-account isolation, SCPs, KMS, private connectivity, logging to a separate log-archive account, and incident response runbooks. Map your controls to your compliance frameworks using AWS Artifact and Security Hub standards.

### Cost view

Tag everything, allocate cost by team, use commitment discounts for steady load, Spot for fault-tolerant work, storage lifecycle policies, and review monthly. Measure **unit cost** (cost per order, per user) not just total spend.

### Sustainability view

Maximise utilisation, use managed and serverless services, pick efficient instance families, reduce data you store and move, and use the AWS Customer Carbon Footprint Tool in the billing console to track emissions.

### Quotas and limits

The Tool has limits such as the number of workloads and lens counts per account/Region; check the Well-Architected Tool quotas page rather than memorising them.

### When NOT to use it (or to use it lightly)

- As a compliance badge: it is not an audit or certification.
- On a throwaway prototype: a 30-minute informal check is enough.
- As a way to force every pillar to "green": some risks are knowingly accepted.

### Equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| Well-Architected Framework and Tool | Google Cloud Architecture Framework (Well-Architected Framework) | Azure Well-Architected Framework and Azure Advisor |
| Lenses | Architecture Center workload guides | Workload-specific guidance and assessments |

### Anti-patterns

- Treating it as a one-time launch gate.
- Reviewing without the people who run the system.
- Answering from memory without evidence.
- Fixing every medium risk before any high.
- Counting HRIs as a team performance score (people start hiding risks).
- Ignoring Operational Excellence and Sustainability because they feel soft.

---

## 🌍 Real-world example

**Scenario:** a growing online ticketing company before a major concert sale.

```mermaid
flowchart LR
    R["Review: 4 hours, 6 people"] --> F["Findings: 5 HRI, 14 MRI"]
    F --> P["Plan: fix 5 HRI in 2 weeks"]
    P --> M["Milestone: pre-sale"]
    M --> L["Load test at 3x expected traffic"]
    L --> Z["Sale day"]
```

- **Context:** a normal day has 2,000 requests per second at peak; the sale may reach 10x for 20 minutes. Downtime during the sale costs around 40,000 USD per minute in lost sales (their own estimate).
- **Findings:** a single-AZ cache, a database with no read replica, an alarm with no on-call, and a Savings Plan covering only 40% of steady compute.
- **Decisions:** they accepted the cost of a warm standby only for the sale week (reliability over cost, time-boxed), added a queue-based waiting room to protect the database, and scheduled scale-up.
- **Outcome:** the sale ran with no incident, and the review was repeated six months later with a lower HRI count (5 down to 1).

---

## 🧹 Clean up

The Tool is free, but remove practice data:

```bash
aws wellarchitected list-workloads --region us-east-1
aws wellarchitected delete-workload --region us-east-1 --workload-id 0123456789abcdef0123456789abcdef
```

Delete any resources you created while trying fixes (test instances, buckets).

---

## ⚠️ Common mistakes

| Mistake | Fix |
|---|---|
| Reviewing "everything" at once | One workload at a time |
| Answering optimistically | Ask for evidence |
| No follow-through | Owners, dates and a re-review |
| Treating it as certification | It is guidance and a risk conversation |
| Skipping business context | Start with RTO/RPO, data class, growth |
| Ignoring lenses | Add the lens that matches your technology |
| Using an old copy of the whitepapers | Use the current unified Framework |

---

## ✅ Check yourself

**Beginner**

1. Name the six pillars.
2. What is a high risk issue?
3. Is the Well-Architected Tool a paid service?

**Architect**

4. Give two examples of pillar trade-offs and how you would resolve them.
5. How would you run Well-Architected reviews across 40 teams?

<details>
<summary>Answers</summary>

1. Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability.
2. A finding where a critical best practice is not followed and the impact on the workload could be severe.
3. No. It is free; you pay only for resources you deploy.
4. Reliability vs cost (decide by downtime cost and RTO/RPO); security vs speed (automate guardrails so safe paths are fast). Document the accepted risk.
5. Use a consistent process: workload tiering, custom lens or profile, scheduled reviews with a facilitator, automated checks (Config, Security Hub, Trusted Advisor), shared risk dashboards and follow-up tracking.
</details>

---

## 🎤 Interview questions

<details>
<summary>1. What is the Well-Architected Framework?</summary>
AWS's collection of best practices, questions and design principles organised into six pillars, used to evaluate and improve workloads.
</details>

<details>
<summary>2. How do you use it in practice?</summary>
Define the workload, review it with the Well-Architected Tool, rank findings, build an improvement plan, record a milestone, and repeat.
</details>

<details>
<summary>3. What is a lens?</summary>
An extension of the framework for a specific domain such as serverless, SaaS or generative AI, adding targeted questions and best practices.
</details>

<details>
<summary>4. How does Well-Architected relate to the shared responsibility model?</summary>
AWS handles security and resilience of the cloud infrastructure; the framework guides what you do in your part: configuration, identity, data and operations.
</details>

<details>
<summary>5. Which pillar matters most?</summary>
It depends on the workload and business. Rank them with the owners, set targets and accept explicit trade-offs.
</details>

---

## 📚 Official docs

- [Well-Architected Framework release notes](https://docs.aws.amazon.com/wellarchitected/latest/framework/release-notes.html)
- [Announcing updates to the AWS Well-Architected Framework](https://aws.amazon.com/blogs/architecture/announcing-updates-to-the-aws-well-architected-framework-3/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Well-Architected Tool](https://docs.aws.amazon.com/wellarchitected/latest/userguide/intro.html)

---

## 🔗 Related topics

- Previous: [125 Pretrained AI services](../../15-ai-and-machine-learning/125-pretrained-ai-services/README.md)
- Next: [127 Choosing compute and services](../127-choosing-compute-and-services/README.md)
- Related: [128 Landing zone and multi-account strategy](../128-landing-zone-and-multi-account-strategy/README.md)
- Related: [129 High availability and multi-region](../129-high-availability-and-multi-region/README.md)
- Related: [Shared responsibility model](../../01-aws-fundamentals/009-shared-responsibility-model/README.md)
- Related: [Cost optimization and Compute Optimizer](../../12-cost-management/107-cost-optimization-and-compute-optimizer/README.md)
