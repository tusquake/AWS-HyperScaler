# 010. Service Quotas and Limits

> Service quotas are the built-in caps AWS puts on your account (how many VPCs, vCPUs, roles and so on). Learn to see them, watch them and raise them before they block a launch.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~40 min | **Cost to practice:** Free (Service Quotas itself has no charge; we only read quotas and open one optional request)

---

## 🧠 In plain English (real-world analogy)

Think of a **hotel that gives every new guest a room key card with limits**. On day one you may order 5 meals to the room, borrow 2 bicycles and use 1 parking spot. The hotel is not being mean. It wants to protect itself from a stolen card and to keep enough bikes for everyone. If you show you are a regular guest, the front desk raises your limits.

| Hotel analogy | AWS term |
|---|---|
| The hotel's default rules for new guests | **Default quota** |
| Your personal raised limit after asking the front desk | **Applied quota** |
| A rule the hotel can never change (the building only has 12 floors) | **Hard limit** (not adjustable) |
| The front desk | **Service Quotas** service (and AWS Support for some limits) |
| A sign saying "you are using 4 of 5 bikes" | **Usage and utilization** |
| A text message to you when you use 80% of your allowance | **CloudWatch alarm on a quota** |

> 💡 **Where the analogy breaks:** in a hotel the limits are about the guest. In AWS most limits are **per account and per Region**. Raising a limit in us-east-1 does nothing in eu-west-1. Also, some limits are not "yours" to change at all, they are the design of the service.

---

## 🤔 Why does this exist?

- **Protects you from surprise bills.** A leaked key or a bug in a loop cannot launch 10,000 servers if the account is capped at a few dozen vCPUs.
- **Protects AWS capacity.** New accounts start small. AWS raises limits as an account shows normal use.
- **Protects the service.** APIs have request rates, and resources have sizes, so one noisy customer cannot hurt others.
- **Forces a design conversation.** If you need 50,000 of something, AWS wants to know, and you should probably check whether another design is better.
- **It is the number one "why did my deploy fail?" surprise** in new projects. Learning it early saves a bad evening.

---

## ⚡ In one minute

- A **quota** (also called a **limit**) is the maximum for a resource or action, like "VPCs per Region: 5".
- Quotas are usually **per account and per Region**. A few are **global** (for example IAM roles per account).
- Some quotas are **adjustable** (you can ask for more). Others are **hard limits** (you cannot).
- **Service Quotas** is the central place to **view** quotas, **see usage**, **request increases** and set **alarms**.
- Some limits are **not** in Service Quotas and need an **AWS Support** case (STS request rate is one example).
- New accounts have low defaults. Request increases **days before** a launch, not minutes before.
- Quotas are not the same as **throttling** (too many API calls per second) or **capacity errors** (AWS has no spare hardware right now).

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Quota / limit** | Maximum allowed value for something (resources or request rates) |
| **Default quota** | The starting value AWS gives every account |
| **Applied quota** | Your current value after an increase (can be higher than the default) |
| **Adjustable** | You may request a higher value |
| **Hard limit** | Fixed by design; cannot be raised |
| **Quota code** | A stable ID like `L-1216C47A` used by the CLI |
| **Service code** | The short service name for the CLI, like `ec2` or `vpc` |
| **Utilization** | Percent of the quota you are using (150 of 200 is 75%) |
| **Throttling** | AWS rejects calls because you are calling too fast (HTTP 429 or `ThrottlingException`) |
| **Insufficient capacity** | AWS lacks free hardware in that zone right now; not a quota problem |
| **Quota request template** | An Organizations feature that auto-requests increases for new accounts |
| **Service-linked limit in vCPUs** | EC2 quotas count vCPUs per instance family group, not number of instances |

---

## 🟢 Level 1 - Beginner: the basics

### Where limits come from

```mermaid
flowchart LR
    A["You: launch 20 instances"] --> B{"Under quota?"}
    B -->|yes| C["Request succeeds"]
    B -->|no| D["Error: LimitExceeded / VcpuLimitExceeded"]
    D --> E["Open Service Quotas, request increase"]
    E --> F["AWS reviews: auto-approve or asks questions"]
    F --> A
```

### Three kinds of "you hit a ceiling"

| What you see | What it is | What to do |
|---|---|---|
| `VcpuLimitExceeded`, `LimitExceededException`, `ServiceQuotaExceededException` | **Quota** (resource count) | Request an increase |
| `ThrottlingException`, `RequestLimitExceeded`, HTTP 429 | **API rate** limit | Retry with exponential backoff and jitter; slow down; maybe request a rate increase |
| `InsufficientInstanceCapacity` | **Capacity** in that AZ | Try another AZ, another instance type, or capacity reservations |

Mixing these up wastes hours. Read the error name first.

### A few real defaults to know

These are typical defaults. They differ by account age and can change, so always check your own account.

| Item | Typical default | Adjustable? |
|---|---|---|
| VPCs per Region | 5 | Yes |
| Elastic IP addresses per Region | 5 | Yes |
| Internet gateways per Region | 5 (matches VPCs) | Yes |
| IAM roles per account | 1,000 | Yes (up to 10,000) |
| IAM customer managed policies per account | 1,500 | Yes (up to 10,000) |
| IAM managed policies attached to a role | 20 | Yes (up to 25) |
| IAM managed policies attached to a user | 10 | Yes (up to 20) |
| Customer managed policy size | 6,144 characters | **No** |
| Role trust policy length | 2,048 characters | Yes (up to 8,192) |
| S3 buckets per account | 10,000 by default in recent years (check) | Yes |
| EC2 On-Demand Standard (A, C, D, H, I, M, R, T, Z) vCPUs | Varies, often small on new accounts | Yes |

Source for IAM numbers: the IAM quotas page. EC2 and S3 defaults vary, so open the console to see yours.

> 💡 EC2 quotas are measured in **vCPUs**, not instances. A `m5.xlarge` has 4 vCPUs. A quota of 32 vCPUs means eight of them, or two `m5.4xlarge` (16 vCPUs each).

### First hands-on: look at your quotas

**Cost:** free. We only read. (Default Region for examples: **us-east-1**.)

**Console steps**

1. In the search bar type **Service Quotas** and open it. (Direct link style: `console.aws.amazon.com/servicequotas`.)
2. Click **AWS services** in the left menu.
3. Search for **Amazon Virtual Private Cloud (Amazon VPC)** and open it.
4. Find **VPCs per Region**. Look at the columns: **Applied account-level quota value**, **AWS default quota value**, **Adjustable**.

✅ You should see `5` as the default, and `Yes` under Adjustable.

5. Go back and open **Amazon Elastic Compute Cloud (Amazon EC2)**. Search for `Running On-Demand Standard`. Note the value. This is your vCPU cap for the most common instance families.

**Same with the CLI**

```bash
# make sure you are in the right Region
export AWS_DEFAULT_REGION=us-east-1

# 1. List every service that has quotas
aws service-quotas list-services --query 'Services[].ServiceCode' --output text | tr '\t' '\n' | head -20

# 2. List VPC quotas
aws service-quotas list-service-quotas --service-code vpc \
    --query 'Quotas[].{Name:QuotaName,Value:Value,Adjustable:Adjustable,Code:QuotaCode}' \
    --output table

# 3. Get one quota: EC2 "Running On-Demand Standard instances" (vCPUs)
aws service-quotas get-service-quota --service-code ec2 --quota-code L-1216C47A
```

✅ You should see JSON or a table. For the EC2 call, a `Quota` object with `QuotaName`, `Value` (for example `32.0`), `Unit`, `Adjustable: true`, `GlobalQuota: false`.

If a quota code is rejected, look it up from the list command (`list-service-quotas --service-code ec2`). Codes are stable, but always trust your own listing.

**What just happened?**

- You asked the central quota catalog what your account may use.
- `GlobalQuota: false` means the value applies only to **this Region**.
- Nothing was created and nothing cost money.

---

## 🟡 Level 2 - Practitioner: using it for real

### The anatomy of a quota

```bash
aws service-quotas get-service-quota --service-code ec2 --quota-code L-1216C47A \
    --query 'Quota.{Name:QuotaName,Applied:Value,Adjustable:Adjustable,Global:GlobalQuota,Unit:Unit,Period:Period}'
```

| Field | Meaning |
|---|---|
| `Value` | Current applied value |
| `Adjustable` | Can you ask for more? |
| `GlobalQuota` | True means account-wide, not per Region |
| `Unit` | `None`, `Count`, `Second`, `Megabytes` etc. |
| `Period` | Present on rate quotas (for example per second) |
| `UsageMetric` | CloudWatch metric that tracks use (when supported) |

Compare to the AWS default:

```bash
aws service-quotas get-aws-default-service-quota --service-code ec2 --quota-code L-1216C47A \
    --query 'Quota.Value'
```

### Scenario 1: raise a quota before a launch

You plan a load test with 300 vCPUs of `c6i` servers. Your current EC2 Standard quota is 128 vCPUs.

```bash
# Ask for 384 vCPUs in us-east-1
aws service-quotas request-service-quota-increase \
    --service-code ec2 \
    --quota-code L-1216C47A \
    --desired-value 384
```

Check the status:

```bash
aws service-quotas list-requested-service-quota-change-history-by-quota \
    --service-code ec2 --quota-code L-1216C47A \
    --query 'RequestedQuotas[].{Id:Id,Status:Status,Desired:DesiredValue,Created:Created}' \
    --output table
```

Statuses you will meet: `PENDING`, `CASE_OPENED` (AWS Support is reviewing), `APPROVED`, `DENIED`, `CASE_CLOSED`, `NOT_APPROVED`, `INVALID_REQUEST`.

Tips for fast approval:

1. Ask for a **realistic** number (what you will use in the next months), not a huge one.
2. Request **early**. Small increases are often automatic in minutes; big ones can take days.
3. If a case opens, **answer it** and describe the workload (instance types, Regions, why).
4. Add a **business reason** in the support case when asked.
5. Remember it is **per Region**. Request in each Region you will use.

### Scenario 2: get warned before you run out

Service Quotas can watch usage for supported quotas and alarm at a threshold.

Console steps:

1. Service Quotas, **AWS services**, choose the service, choose a quota that shows a usage graph.
2. Scroll to **Amazon CloudWatch alarms**, click **Create**.
3. Pick a threshold (for example 80% of the quota) and a notification topic (SNS).

The usage numbers come from the **`AWS/Usage`** CloudWatch namespace. You can also build the alarm yourself:

```bash
aws cloudwatch list-metrics --namespace AWS/Usage --max-items 5
```

There is also **Service Quotas automatic management**, which can notify you when quotas near their limit and (if you opt in) can raise some automatically. Check the current docs page for what it supports.

AWS Trusted Advisor also has "Service Limits" checks that flag usage above 80% for supported services (some Trusted Advisor checks need a paid Support plan).

### Scenario 3: new accounts in an organization

A company creates dozens of accounts. Each new account starts with low defaults, and a team gets stuck on day one. Fix it with a **quota request template** (Organizations feature):

```bash
# Add a request to the template (applies to NEW accounts created later)
aws service-quotas put-service-quota-increase-request-into-template \
    --service-code ec2 --quota-code L-1216C47A \
    --aws-region us-east-1 --desired-value 256

# Turn the template on (needs trusted access / the management account or delegated admin)
aws service-quotas associate-service-quota-template
```

Only run these in a lab organization. Also read the docs: the template is applied when accounts join or are created, not retroactively.

### Integrating quotas into your delivery

| Tool | How to use it |
|---|---|
| **CloudWatch alarm on `AWS/Usage`** | Page the team at 80% |
| **Terraform / CloudFormation** | `aws_servicequotas_service_quota` resource can manage an increase request as code |
| **CI preflight check** | Before a big deploy, call `get-service-quota`, compare with the plan |
| **Runbook** | List the 10 quotas your system is closest to, with owners |
| **Load test** | Always run it in a **non-production** account with the same raised quotas as production |

### Pricing model

- **Service Quotas has no fee.** Raising a quota does not cost anything by itself.
- You pay for the **resources** you then create. A higher cap is permission to spend, not a charge.
- A low cap is actually a **cost control**. Do not raise quotas "just in case" in a sandbox account.

### Monitoring and troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `VcpuLimitExceeded` launching EC2 | vCPU quota for that family group | Request more, or use a different instance family group (check which quota it uses) |
| `You have requested more instances (N) than your current instance limit` | Old-style message for the same thing | Same |
| `AddressLimitExceeded` | 5 Elastic IPs per Region | Release unused EIPs or request more |
| `VpcLimitExceeded` | 5 VPCs per Region | Delete unused VPCs (check the default VPC and old labs) or request more |
| `LimitExceededException: Cannot exceed quota for PoliciesPerRole: 10` (or 20 on roles) | Managed policy attachments | Merge policies, or request the increase up to the maximum |
| `LimitExceeded: Cannot exceed quota for ACLSizePerRole` or "policy too large" | Policy size limits | Hard limit; split policies or use wildcards and tags carefully |
| Request stuck in `CASE_OPENED` | Support is reviewing | Reply to the case; give detail |
| Increase approved but still failing | Wrong Region, or the quota is for a different family group | Re-check the quota code and Region |

---

## 🔴 Level 3 - Architect: designing with it

### Quotas are a design constraint, like latency

An architect lists, for each service in the design, **which quota will bite first** and what the plan is. Typical first walls:

| Area | Quota that often bites | Design response |
|---|---|---|
| Compute | EC2 vCPUs per family group, Spot vCPUs separate | Request ahead; spread across Regions; use Auto Scaling with several instance types |
| Networking | VPCs per Region (5), route table entries (50 default, adjustable), security groups per interface (5 default), rules per group (60) | Use shared VPCs, Transit Gateway, prefix lists; do not make a VPC per app |
| IAM | Roles (1,000), policy size, STS request rate | Use roles with ABAC, avoid per-user roles; cache credentials |
| Lambda | Concurrent executions per Region (1,000 default, adjustable); burst scaling rate | Reserve concurrency, request increase, queue in front |
| API Gateway / DynamoDB / SQS | Request rates, throughput, partition limits | Backoff, batching, on-demand capacity modes, sharding keys |
| S3 | Bucket count; request rates per prefix are very high and scale | Prefix design rarely matters now, but check |
| Organizations | Accounts per organization (default 10 on new organizations, adjustable) | Ask before an account-vending project |

Numbers above are examples; **verify in the console**.

### Quota hierarchy and sharing

```mermaid
flowchart TD
    A["AWS default quota"] --> B["Your account applied quota (per Region)"]
    B --> C["Resource-level quota (some services, for example per domain)"]
    B --> D["Org quota template for new accounts"]
    E["Hard limit: design of the service"] -.->|cannot exceed| B
```

- **Account-level** is most common.
- **Resource-level** exists for some services (the docs use "instances per OpenSearch domain" as an example). Newer CLI versions (2.13.20 or later) are needed to see them.
- A **quota is shared by everything in the account and Region**. A runaway dev job can eat the vCPUs production needs. This is a strong reason to **split production and non-production into separate accounts** (see accounts and organizations).

### Blast-radius and failover planning

- In a **Region failover** you need the **same quota in the DR Region**. Many teams fail a DR test because the standby Region has the default 5 VPCs and 32 vCPUs. Put "mirror quotas to the DR Region" in the DR checklist and test it.
- **Auto Scaling at peak** may need 2x capacity during a rolling deploy (old and new both running). Include that in the number.
- **Capacity is not quota.** Having quota does not guarantee hardware. For critical launches use **On-Demand Capacity Reservations** (see instance types and purchasing options).
- **Throttling** is part of normal life. Use SDK retries (they have exponential backoff by default), jitter, and queues to flatten spikes.

### Trade-offs: how to handle a limit

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Request an increase | Simple, no redesign | Delay, may be denied, cost exposure | A reasonable, evidence-based need |
| Spread across accounts | More headroom and isolation | More accounts to manage | Per-account quotas bite (IAM roles, accounts as boundary) |
| Spread across Regions | Also improves resilience | Complex data and routing | You need global presence anyway |
| Redesign around the limit | Often cleaner | Engineering time | The limit is a hard limit or signals a bad pattern |
| Use a different service | Removes the limit | Migration cost | The service is the wrong fit (for example 100,000 IAM users instead of Cognito) |

### Governance and security angles

- **Quotas as guardrails.** Keep sandbox accounts at default so a stolen key cannot launch a huge fleet. Do not blindly raise everything.
- **Who may raise quotas?** Permissions `servicequotas:RequestServiceQuotaIncrease` and `servicequotas:Get*`/`List*`. Restrict the request action to a platform team or a break-glass role, because raising limits increases blast radius of a compromise.
- **Audit.** Quota increase calls appear in CloudTrail.
- **Cryptomining defence.** Attackers who steal keys often try to launch big GPU fleets. Low GPU instance quotas are a free defence. Alarm on any increase request for GPU families.
- **Infrastructure as code.** Manage important increases in Terraform or CloudFormation so they are reviewed and repeatable across accounts.

### Hard limits you cannot raise (examples)

| Limit | Value | Note |
|---|---|---|
| Customer managed policy size | 6,144 characters (white space not counted) | Split into several policies |
| Inline policy aggregate size | User 2,048, group 5,120, role 10,240 characters | Prefer managed policies |
| Tag key / value length | 128 / 256 characters | See tags topic |
| Tags per resource | 50 user tags | |
| IAM role name length | 64 characters | |
| Lambda function timeout | 15 minutes | Use Step Functions or containers beyond that |
| S3 single object size | 5 TB | Use multipart upload (parts up to 5 GB) |

Hard limits drive architecture decisions, so know the ones in your services' docs pages ("Quotas" sections).

### When NOT to just raise the quota

- You have a leak (unattached volumes, forgotten NAT gateways). Fix the waste first.
- You are asking for a number you do not need, "just in case".
- The pattern is wrong (one VPC per developer, one IAM user per customer). Redesign.

### Alternatives and equivalents

| Cloud | Equivalent |
|---|---|
| AWS | **Service Quotas** (plus Support cases for some limits) |
| Google Cloud | **Quotas and system limits** in the console (IAM and Admin, Quotas), quota increase requests |
| Azure | **Quotas** (Subscription, Usage + quotas) and "Request quota increase" |

Same idea in all three clouds: soft per-project limits that you raise on request.

### Anti-patterns

- Finding out about a quota **during** an incident.
- Raising quotas in a shared account with no budget alarms.
- Treating throttling errors with tight retry loops (makes it worse).
- Assuming DR Regions have the same quotas as the primary.
- One giant account holding every workload so every team competes for one quota pool.

---

## 🌍 Real-world example

**Story:** A ticketing company expects 20x traffic for a concert sale. The web tier is an Auto Scaling group of `c6i.2xlarge` (8 vCPUs each). Normal size is 10 instances (80 vCPUs). Peak plan is 120 instances (960 vCPUs). The account quota for On-Demand Standard vCPUs is 256.

```mermaid
flowchart LR
    P["Capacity plan: 120 x 8 vCPU = 960 vCPUs"] --> C["Compare to quota 256"]
    C --> R["Request 1,200 (peak + 25% deploy headroom)"]
    R --> W["Wait / answer Support case (5 days before)"]
    W --> T["Load test in staging account with same quota"]
    T --> A["CloudWatch alarm at 80% of 1,200 = 960"]
    A --> D["Mirror quota in DR Region (eu-west-1)"]
```

**Reasoning and numbers**

| Step | Decision | Why |
|---|---|---|
| Peak math | 120 x 8 = 960 vCPUs, plus 25% for rolling deploys = 1,200 | Old and new instances overlap during a deploy |
| Request lead time | 5 days before | Large increases may need Support review |
| Separate accounts | Staging has its own quota | The load test cannot starve production |
| Alarm at 80% (960 vCPUs) | Tells ops they are near the planned peak | Early warning, not a surprise |
| DR Region | Same request in the standby Region | A failover during the sale would otherwise fail with `VcpuLimitExceeded` |
| Capacity reservation | Reserved 60 instances for the first hour | Quota does not guarantee capacity |

**Result:** the sale ran at 104 instances (832 vCPUs). The alarm fired once at 960 during a rehearsal, which led them to cap Auto Scaling at 140 instances. No quota error occurred. Cost of the extra headroom: zero (a quota is only a ceiling).

---

## 🧹 Clean up

Reading quotas costs nothing. If you opened a lab increase request or a lab alarm:

```bash
# See your open requests
aws service-quotas list-requested-service-quota-change-history \
    --query 'RequestedQuotas[?Status==`PENDING`||Status==`CASE_OPENED`]'

# Delete a lab alarm you created (replace the name)
aws cloudwatch delete-alarms --alarm-names my-quota-alarm-ec2-vcpu
```

You cannot "cancel" a quota request from the CLI. If a Support case was opened, close it from the Support Center. If you raised a limit you no longer need, you can often request a lower value or just leave it; it costs nothing, but remember it widens the blast radius of a compromised key.

---

## ⚠️ Common mistakes

| Mistake | Fix |
|---|---|
| Assuming a quota is global when it is per Region | Check `GlobalQuota`; request in every Region you use |
| Counting instances instead of vCPUs for EC2 | Convert: instances x vCPUs per instance |
| Requesting an increase the day of a launch | Request days or weeks early |
| Confusing throttling with a quota | Read the error name; use backoff for throttling |
| Forgetting DR Region quotas | Mirror them and test failover |
| Raising everything in a sandbox | Keep sandboxes small; it is free protection |
| Using one account for dev, test and prod | Separate accounts so quotas are not shared |
| Hitting policy size limits with huge inline policies | Use managed policies, tags (ABAC) and wildcards with care |
| Hard-coding quota codes without checking | List them from your account; confirm before scripts |

---

## ✅ Check yourself

**Beginner**

1. What does "adjustable" mean for a quota?
2. Your EC2 launch fails with `VcpuLimitExceeded`. Is it a quota, throttling or a capacity problem?
3. Does raising a quota cost money?

**Architect**

4. Why do DR tests often fail with limit errors, and how do you prevent it?
5. A team asks to raise the EC2 quota to 5,000 vCPUs "just in case" in a shared dev account. What do you say?

<details>
<summary>Answers</summary>

1. AWS lets you request a higher value for it. Non-adjustable quotas are hard limits.
2. A quota (resource limit). Throttling would be `ThrottlingException` or HTTP 429. A capacity problem is `InsufficientInstanceCapacity`.
3. No. You only pay for the resources you create. A higher quota just allows more.
4. The standby Region still has default quotas. Mirror the quotas (ideally as code), alarm on usage, and include a "scale to full size" step in DR drills.
5. No. Base the number on a capacity plan, keep a lower cap in dev as a cost and security guardrail, and use budgets and alarms. Isolate prod in its own account so the quota pool is not shared.
</details>

---

## 🎤 Interview questions

<details>
<summary>1. What is the difference between a quota, throttling and a capacity error?</summary>

A quota is a configured cap on resources or rates for your account. Throttling is AWS rejecting calls because you exceed an API request rate (retry with backoff). A capacity error means AWS has no free hardware of that type in that zone right now, so try another AZ or type, or use a capacity reservation.
</details>

<details>
<summary>2. How do you find out you are near a quota before it fails?</summary>

Use the Service Quotas usage graphs and CloudWatch alarms on the `AWS/Usage` namespace (alarm at around 80%), Trusted Advisor service limit checks, and CI preflight checks that compare planned usage to `get-service-quota`.
</details>

<details>
<summary>3. Why are quotas a reason to use multiple accounts?</summary>

Most quotas are per account, so separate accounts give each environment or team its own pool. A runaway dev job cannot use up production capacity, and the blast radius of a leak is smaller.
</details>

<details>
<summary>4. How would you give every new account a sensible starting quota?</summary>

Use a Service Quotas request template in AWS Organizations so chosen increases are automatically requested for new accounts, and manage extra increases as code.
</details>

<details>
<summary>5. A quota is not adjustable. What are your options?</summary>

Redesign around it (split resources, use more accounts or Regions, change the pattern) or choose another service. Hard limits are design inputs.
</details>

<details>
<summary>6. How do quotas help security?</summary>

Low default limits cap what an attacker with stolen keys can launch (for example GPU fleets for cryptomining). Restrict who can request increases and alarm on increase requests.
</details>

---

## 📚 Official docs

- [What is Service Quotas?](https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html)
- [IAM and AWS STS quotas](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html)
- [Requesting a quota increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html) (linked from the IAM quotas page)

---

## 🔗 Related topics

- Previous: [009 Shared responsibility model](../009-shared-responsibility-model/README.md)
- Next: [011 Tags, ARNs and naming](../011-tags-arns-and-naming/README.md)
- [007 Accounts and organizations](../007-accounts-and-organizations/README.md)
- [008 Billing and cost basics](../008-billing-and-cost-basics/README.md)
- [004 Global infrastructure: Regions and AZs](../004-global-infrastructure-regions-and-azs/README.md)
- [035 Instance types and purchasing options](../../04-compute/035-instance-types-and-purchasing-options/README.md)
