# 128. Landing Zone and Multi-Account Strategy

> A landing zone is a secure, pre-configured multi-account AWS foundation (accounts, guardrails, logging, identity). Build it first so every workload starts safe and governed.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Organizations is free; Control Tower itself has no extra fee but the services it enables (Config, CloudTrail logs in S3, and so on) cost money. Use a sandbox and read the pricing page first

---

## 🧠 In plain English (real-world analogy)

Think of **a company campus with separate buildings, security gates and a shared utility plant**. Finance is in its own locked building, engineering has labs, visitors have a guest hall. Every building uses the same fire code, the same badge system, and all cameras report to one security office. If a fire starts in one building, it does not spread.

| Campus analogy | AWS term |
|---|---|
| Whole campus owned by one company | **AWS Organization** |
| A building | An **AWS account** |
| A zone (labs, finance, visitors) | An **Organizational Unit (OU)** |
| Campus-wide rules ("no open flames") | **Service Control Policies (SCPs)** |
| Central security office watching all cameras | **Log Archive and Audit accounts** |
| One badge works in allowed buildings | **IAM Identity Center** |
| A standard building template, built in an hour | **Account Factory / account vending** |
| The campus master plan | The **landing zone** |

> 💡 **Where the analogy breaks:** real buildings are expensive and slow to build. AWS accounts are free and created in minutes, so you should use many of them.

---

## 🤔 Why does this exist?

- **An account is the strongest isolation boundary in AWS** for security, billing, quotas and blast radius. One big shared account mixes everything.
- **Different teams and environments** (dev, test, prod) need different permissions and spend limits.
- **Governance must be automatic:** you cannot manually check hundreds of resources. Guardrails prevent bad actions at the organization level.
- **Compliance and audit** need central, tamper-resistant logs.
- **Scale:** adding a team should take hours, not weeks of ad hoc setup.
- **Cost clarity:** account-level billing makes chargeback easy.

---

## ⚡ In one minute

- **Multi-account strategy:** many AWS accounts under one **Organization**, grouped into **OUs**.
- **Landing zone:** the baseline setup: account structure, networking, identity, logging, security and guardrails.
- **AWS Control Tower** builds and governs a landing zone for you (opinionated and managed). You can also build a custom one with Organizations, CloudFormation or Terraform.
- Core accounts: **management**, **Log Archive**, **Audit** (called Security in some setups), plus shared services (network, tooling) as you grow.
- **SCPs** set the maximum permissions; they never grant by themselves. **RCPs** (resource control policies) limit what can be done to your resources.
- Use **IAM Identity Center** for people, **roles** for workloads. Avoid IAM users.
- Keep workloads out of the management account.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **AWS Organizations** | Service to group accounts and apply policies and consolidated billing |
| **Management account** | The top account that owns the organization (keep it nearly empty) |
| **Member account** | Any other account in the organization |
| **OU** | Organizational unit: a folder of accounts |
| **SCP** | Service control policy: a guardrail on what principals in accounts can do |
| **RCP** | Resource control policy: guardrail on what can be done to resources |
| **Declarative policy** | Policy that enforces baseline service configuration (for example block public AMI sharing) |
| **Delegated administrator** | A member account trusted to administer a service for the organization |
| **Control Tower** | Managed service to set up and govern a landing zone |
| **Control (guardrail)** | A rule: preventive (SCP-based), detective (AWS Config), or proactive (CloudFormation hooks) |
| **Account Factory** | Standardised way to create new accounts |
| **AFT** | Account Factory for Terraform |
| **Drift** | Landing zone settings changed outside Control Tower |
| **Identity Center** | Central sign-in and permission sets for people |

---

## 🟢 Level 1 - Beginner: the basics

### Why many accounts?

| Reason | Example |
|---|---|
| **Security isolation** | A breach in dev cannot touch prod |
| **Blast radius** | A runaway script can only exhaust one account's quotas |
| **Billing** | Per-account cost per team or product |
| **Quotas** | Service quotas are per account and Region |
| **Compliance scope** | Keep regulated data in one small account |
| **Different guardrails** | Sandbox is relaxed; prod is strict |

### A typical structure

```mermaid
flowchart TB
    ROOT["Organization root"] --> SEC["OU: Security"]
    ROOT --> INF["OU: Infrastructure"]
    ROOT --> WL["OU: Workloads"]
    ROOT --> SB["OU: Sandbox"]
    ROOT --> SU["OU: Suspended"]
    ROOT --> MG["Management account"]
    SEC --> LA["Log Archive account"]
    SEC --> AU["Audit / Security tooling account"]
    INF --> NET["Network account"]
    INF --> SH["Shared services account"]
    WL --> DEV["App1-dev"]
    WL --> PROD["App1-prod"]
    SB --> S1["Developer sandboxes"]
```

AWS prescriptive guidance for multi-account environments uses a similar OU pattern (Security, Infrastructure, Workloads, Sandbox, Policy Staging, Suspended and others). You do not need all on day one.

### How it works under the hood

1. **Organizations** stores a tree: a **root**, OUs under it, accounts inside OUs.
2. You attach **policies** to the root, an OU or an account. Policies **inherit downward**.
3. For an action to be allowed, **every level** from the root down to the account must allow it (SCP), and the identity's own IAM policy must allow it too. SCPs are a ceiling, not a grant.
4. **Control Tower** adds a layer: it creates the Log Archive and Audit accounts, turns on organization-wide CloudTrail and AWS Config, sets up IAM Identity Center, applies mandatory controls, and gives you Account Factory.
5. Controls come in three behaviours: **preventive** (stop it, implemented with SCPs, RCPs or declarative policies), **detective** (find it, AWS Config rules), and **proactive** (check CloudFormation templates before creating resources, via CloudFormation hooks).

Why designed this way: central rules cannot be bypassed by an account admin, and logs go to an account the workload teams cannot edit, which preserves evidence.

### First hands-on: look at your organization (safe)

**Cost:** free. Use a sandbox account. Creating an organization is a lasting change to that account, so only do it in a throwaway or training setup and read the Organizations docs first.

**Console**
1. Open **AWS Organizations** and **Get started** / create an organization (from a management account).
2. Create an OU named `Sandbox`.
3. Open **Policies > Service control policies** and look at the default `FullAWSAccess` policy.

**CLI**

```bash
aws organizations describe-organization
aws organizations list-roots
aws organizations create-organizational-unit --parent-id r-ab12 --name Sandbox
aws organizations list-organizational-units-for-parent --parent-id r-ab12
aws organizations list-accounts
```

(`r-ab12` is a placeholder root ID; copy yours from `list-roots`.)

✅ **You should see** your organization ID (like `o-exampleorgid`), the root ID, the new OU with an ID like `ou-ab12-abcd1234`, and your accounts listed with `Status: ACTIVE`.

**What just happened?** You created a folder in the account tree. The default policy `FullAWSAccess` allows everything, so nothing is blocked yet.

---

## 🟡 Level 2 - Practitioner: using it for real

### Service control policies in practice

SCPs filter permissions. They do **not** apply to the management account's own users and do not apply to service-linked roles.

Example: deny leaving approved Regions (note the exempt global services, so the policy does not break IAM or Organizations):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyOutsideApprovedRegions",
    "Effect": "Deny",
    "NotAction": ["iam:*", "organizations:*", "route53:*", "cloudfront:*", "support:*", "sts:*"],
    "Resource": "*",
    "Condition": {
      "StringNotEquals": { "aws:RequestedRegion": ["us-east-1", "us-west-2"] }
    }
  }]
}
```

Example: protect the CloudTrail and Config setup from tampering:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "ProtectLogging",
    "Effect": "Deny",
    "Action": ["cloudtrail:StopLogging", "cloudtrail:DeleteTrail", "config:StopConfigurationRecorder", "config:DeleteConfigurationRecorder"],
    "Resource": "*"
  }]
}
```

Create and attach with the CLI:

```bash
aws organizations create-policy --name DenyOutsideRegions \
  --description "Limit Regions" --type SERVICE_CONTROL_POLICY \
  --content file://deny-regions.json

aws organizations attach-policy --policy-id p-examplepolicyid --target-id ou-ab12-abcd1234
```

✅ In a member account in that OU, trying to launch an EC2 instance in `eu-west-1` should return an `AccessDenied` error mentioning "explicit deny in a service control policy".

**Strategy for SCPs:** start with a **deny-list** (keep `FullAWSAccess`, add specific denies). An **allow-list** (remove FullAWSAccess, list allowed services) is stricter but harder to maintain. Test in a Sandbox OU first, because a bad SCP can lock people out. There are size and attachment limits on SCPs; check the Organizations quotas page.

### Resource control policies and declarative policies

| Policy type | Controls | Example |
|---|---|---|
| **SCP** | What your principals can do | Deny leaving approved Regions |
| **RCP** | Who can access your resources | Deny S3 access from outside your organization (data perimeter) |
| **Declarative policy** | Baseline service settings enforced at the control plane | Block public access settings for EBS snapshots/AMIs, enforce IMDSv2 |
| **Tag and backup policies** | Tag compliance, backup plans | Require a `CostCenter` tag |

Together with VPC endpoint policies they form a **data perimeter**: trusted identities, trusted resources, expected networks.

### Setting up Control Tower (overview)

| Step | What happens |
|---|---|
| Pick the **home Region** | This Region hosts Control Tower; choosing it is hard to change later, so pick carefully |
| Choose governed Regions | Where controls apply |
| Foundational OU (Security) and additional OU | Created for you |
| Log Archive and Audit accounts | Created with email addresses you provide (use group mailboxes, not personal) |
| Identity | IAM Identity Center is set up by default |
| Mandatory controls | Applied automatically |
| Launch time | Often 30-60 minutes |

Check the current Control Tower docs and landing zone version before launching, because the set of controls and options changes.

```bash
aws controltower list-landing-zones
aws controltower list-enabled-controls --target-identifier arn:aws:organizations::123456789012:ou/o-exampleorgid/ou-ab12-abcd1234
```

### Account vending (creating accounts safely)

| Method | Notes |
|---|---|
| **Control Tower Account Factory** | Console or Service Catalog based; sets baselines |
| **Account Factory for Terraform (AFT)** | GitOps pipeline: commit an account request, AFT creates and customises it |
| **Customizations for Control Tower (CfCT)** | Apply your own CloudFormation and SCPs across accounts/OUs |
| **Custom with Organizations API** | `aws organizations create-account` plus your own pipeline |

```bash
aws organizations create-account \
  --email aws-app1-dev@example.com \
  --account-name app1-dev
aws organizations describe-create-account-status --create-account-request-id car-exampleid
```

Each account needs a unique email. Use plus-addressing or group aliases and manage them centrally. Newly created accounts get an `OrganizationAccountAccessRole` (or Control Tower role) that the management account can assume.

### People and access

- Use **IAM Identity Center** with your identity provider (Okta, Entra ID, Google) for workforce access. Define **permission sets** (for example `ReadOnly`, `Developer`, `Admin`) and assign groups to accounts.
- Workloads use **IAM roles**, never long-lived keys.
- Root user: enable MFA, store credentials offline, and use **centralized root access management** to remove root credentials from member accounts where available.

### Central services pattern

| Concern | Where it lives |
|---|---|
| Organization CloudTrail and Config aggregator | Log Archive / Audit accounts |
| Security Hub, GuardDuty, Inspector administration | Delegated administrator = Audit/Security account |
| Networking (Transit Gateway, egress, DNS) | Network account, shared with AWS RAM |
| CI/CD pipelines, artifact repos | Shared services/tooling account |
| Backups (AWS Backup vault locking) | A central backup account for isolation |
| Billing and budgets | Management account, with per-account budgets |

### Monitoring and cost

- Consolidated billing means one bill with per-account breakdown; use **Cost Explorer**, tags and **Budgets** per OU or account.
- Enable **AWS Config** and **Security Hub** aggregation for compliance posture.
- Alarm on guardrail changes via CloudTrail and EventBridge.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `AccessDenied ... explicit deny in a service control policy` | SCP on the account's path blocks the action | Find the SCP via `aws organizations list-policies-for-target`; adjust or request an exception |
| Cannot create a new account: limit exceeded | Account quota in the Organization | Request an increase through Service Quotas / Support |
| Control Tower shows **drift** | Someone moved accounts or edited managed resources | Use "Re-register OU" or repair the landing zone in the console |
| Account creation stuck | Email already used, or pipeline error | Check status with `describe-create-account-status` |
| Cannot close an account | Rules on closure and a 90-day post-closure period | Move to Suspended OU, apply deny-all SCP, then close |
| SCP does not affect admin in management account | SCPs do not restrict the management account | Keep workloads out of it |

---

## 🔴 Level 3 - Architect: designing with it

### OU and account design principles

1. **Group by policy needs, not org chart.** OUs exist to attach different guardrails (for example Prod vs Sandbox), not to mirror teams.
2. **Keep the tree shallow.** SCP inheritance gets hard to reason about with deep nesting.
3. **One workload per account, one environment per account** is the usual unit for production systems. Smaller teams may group several small apps per account.
4. **Keep the management account empty:** no workloads, minimal users; SCPs do not apply to it.
5. **Separate security and log accounts** that workload admins cannot modify.
6. **Plan for exit:** a Suspended OU with a deny-all SCP for accounts being closed.

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Control Tower landing zone** | Fast, opinionated, managed, updates, built-in controls | Less flexible, some constraints (home Region, structure), drift handling | Most new multi-account setups |
| **Control Tower + AFT/CfCT** | Opinionated base plus your customisations as code | More moving parts | Mature teams wanting GitOps vending |
| **Custom landing zone (Organizations + IaC, or open-source patterns such as Landing Zone Accelerator)** | Full control, tailor to compliance regimes | Build and maintain it yourself | Complex regulation, unusual structure |
| **Single account** | Simple | No isolation, shared quotas, huge blast radius | Personal learning only |
| **Account per environment per app** | Strong isolation, clear cost | More accounts to manage | Standard production practice |
| **Shared dev account, separate prod** | Fewer accounts | Noisy neighbours in dev | Small teams, low risk |

### Reference architecture

```mermaid
flowchart TB
    subgraph Org["AWS Organization"]
      M["Management account (billing, Organizations only)"]
      subgraph Sec["Security OU"]
        L["Log Archive: CloudTrail, Config, flow logs"]
        A["Audit / Security tooling: Security Hub, GuardDuty admin"]
      end
      subgraph Infra["Infrastructure OU"]
        N["Network: Transit Gateway, egress, Route 53 resolver"]
        S["Shared services: CI/CD, artifacts"]
      end
      subgraph Prod["Workloads Prod OU"]
        P1["Team A prod"]
        P2["Team B prod"]
      end
      subgraph NonProd["Workloads NonProd OU"]
        D1["Team A dev/test"]
      end
    end
    ID["IAM Identity Center + IdP"] --> Org
    P1 --> L
    P2 --> L
    P1 --> N
```

### HA, DR and resilience of the foundation

- The control plane (Organizations, Identity Center) is global or home-Region based. Plan **break-glass access**: an emergency IAM role or user in key accounts with tightly monitored, MFA-protected credentials, independent of the identity provider.
- Replicate **logs** to a second Region or account, with S3 Object Lock and versioning for tamper resistance.
- Keep landing zone **as code** so it can be rebuilt. Control Tower's home Region matters: if the home Region has an outage, you may be unable to vend new accounts, but running workloads are unaffected.
- Practice an **account compromise** drill: how do you isolate an account (deny-all SCP), preserve evidence and restore?

### Security and IAM design

| Layer | Controls |
|---|---|
| **Identity** | Identity Center, MFA, short sessions, no IAM users, permission sets by job function |
| **Preventive** | SCPs (Regions, services, protect security tooling), RCPs (data perimeter), declarative policies |
| **Detective** | Config conformance packs, Security Hub standards, GuardDuty, Access Analyzer organization analyzer |
| **Responsive** | EventBridge auto-remediation, runbooks, isolated forensics account |
| **Data** | KMS key policies with organization conditions, S3 Block Public Access at account level, bucket policies using `aws:PrincipalOrgID` |
| **Network** | Central egress inspection, private endpoints, no public subnets in most accounts |

### Networking

Use a hub-and-spoke model: a **Network account** with Transit Gateway shared via **AWS RAM** to workload accounts, centralised egress and inspection, and a shared DNS (Route 53 Resolver rules). Avoid overlapping CIDR ranges by using a central **IPAM** plan. See [Transit Gateway](../../03-networking-vpc/029-transit-gateway/README.md).

### Cost and governance levers

- Use **account-level and tag-based** cost allocation; enforce tags with tag policies and SCPs (deny create without tag).
- **Budgets with actions** per account.
- Sandbox accounts with auto-cleanup (for example scheduled nuke tools) and tight budgets.
- Centralise **Savings Plans and Reserved Instance** sharing at the organization to improve utilisation.
- Consolidate logging cost: lifecycle log buckets into cheaper storage classes.

### Quotas and limits

| Item | Notes (verify current values) |
|---|---|
| Accounts per organization | Default is limited and can be increased by request |
| OU nesting depth | Up to 5 levels below the root |
| SCP size and attachments | Document size limit and a cap on policies per target |
| Control Tower governed accounts/OUs | Documented limits; large estates need planning |
| Account creation rate | Throttled; batch vending carefully |
| Per-account service quotas | Each new account starts with default quotas; automate quota requests |

### When NOT to use Control Tower

- You need a heavily customised structure that fights its opinions (consider Landing Zone Accelerator or custom).
- You are a tiny team with one product and no compliance needs: Organizations with 3-4 accounts and a few SCPs may be enough.
- You rely on unsupported Regions for governance.

### Equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| Organizations and OUs | Resource hierarchy (organization, folders, projects) | Management groups and subscriptions |
| SCPs | Organization policies | Azure Policy / deny assignments |
| Control Tower | Google Cloud landing zone / Cloud Foundation Toolkit | Azure Landing Zones (Cloud Adoption Framework) |
| Identity Center | Cloud Identity / Workforce Identity Federation | Microsoft Entra ID |
| Account Factory | Project factory | Subscription vending |

### Anti-patterns

- Running workloads in the management account.
- A single "prod" account for the whole company.
- Deeply nested OU trees with overlapping SCPs nobody understands.
- IAM users with long-lived keys across accounts.
- SCPs applied to the root with no Sandbox testing.
- Personal email addresses on root users of accounts.
- No log immutability or no central logging.
- Treating the landing zone as "done" and never reviewing controls and drift.

---

## 🌍 Real-world example

**Scenario:** a fintech with 60 engineers and a regulator asking for evidence of separation of duties.

```mermaid
flowchart LR
    PR["Engineer opens account request (Git PR)"] --> AFT["AFT pipeline"]
    AFT --> NA["New account in Workloads/Prod OU"]
    NA --> BL["Baseline: logging, GuardDuty, Config, budget, IAM roles"]
    BL --> SCP["Guardrails: Regions, tamper protection, data perimeter"]
    SCP --> RDY["Ready in about 30 min"]
```

- **Before:** one shared account, 14 admins, no central logs, an engineer accidentally deleted a production bucket.
- **After:** 12 accounts at first: management, log archive, audit, network, shared tooling, and dev/prod for three products. Grew to about 40 accounts a year later.
- **Controls:** SCPs restrict to two Regions, block disabling CloudTrail/GuardDuty, and require encryption on S3 and EBS (via declarative policy and detective controls). Production accounts permit only a deployment role from the pipeline plus a read-only role for engineers; break-glass access is alarmed.
- **Cost reasoning:** the extra accounts cost nothing by themselves; central logging and Config added a predictable monthly line which they reduced with lifecycle rules. Budgets per account caught a runaway test in a sandbox within a day.
- **Outcome:** account vending dropped from about two weeks of tickets to about 30 minutes, and audit evidence was a single query across the Log Archive.

---

## 🧹 Clean up

Accounts and organizations are long-lived, so clean up with care.

```bash
# Remove a practice OU (it must be empty)
aws organizations delete-organizational-unit --organizational-unit-id ou-ab12-abcd1234

# Detach and delete a test SCP
aws organizations detach-policy --policy-id p-examplepolicyid --target-id ou-ab12-abcd1234
aws organizations delete-policy --policy-id p-examplepolicyid
```

- If you launched **Control Tower** in a sandbox, decommission the landing zone from the console (**Landing zone settings > Decommission**), which does not delete accounts or logs. Then close extra practice accounts from the Organizations console (closure rules and a waiting period apply) and delete log buckets you no longer need.
- Check **Config** and **CloudTrail** costs afterwards.

---

## ⚠️ Common mistakes

| Mistake | Fix |
|---|---|
| Choosing the Control Tower home Region casually | Decide with compliance and latency in mind; it is hard to change |
| Workloads in the management account | Keep it empty |
| Applying an untested SCP at the root | Test in Sandbox OU first |
| Forgetting global services in a Region-deny SCP | Use `NotAction` exemptions |
| Using personal emails for accounts | Group mailboxes with ownership |
| No break-glass access | Create and monitor emergency roles |
| Ignoring drift | Review Control Tower status regularly |
| Overly deep OU nesting | Keep it shallow |

---

## ✅ Check yourself

**Beginner**

1. Why use more than one AWS account?
2. What does an SCP do, and does it grant permissions?
3. Which two accounts does Control Tower create for logging and auditing?

**Architect**

4. Design the OU structure for a company with regulated and unregulated products.
5. How do you give people access to 30 accounts without IAM users?

<details>
<summary>Answers</summary>

1. Isolation of security, blast radius, billing, quotas and compliance scope.
2. It sets the maximum permissions for principals in the account; it never grants permissions on its own.
3. The Log Archive account and the Audit account.
4. Security OU (log archive, audit), Infrastructure OU (network, shared), separate Workloads OUs for regulated and non-regulated with stricter SCPs on the regulated one, a Sandbox OU, and a Suspended OU. Keep the tree shallow.
5. IAM Identity Center with groups and permission sets assigned to accounts, federated to the company identity provider.
</details>

---

## 🎤 Interview questions

<details>
<summary>1. What is a landing zone?</summary>
A well-architected, multi-account baseline with identity, networking, logging, security controls and account vending, so new workloads start governed.
</details>

<details>
<summary>2. Control Tower versus a custom landing zone?</summary>
Control Tower is faster and managed with built-in controls but opinionated. Custom (or Landing Zone Accelerator) gives flexibility at the cost of building and maintaining it.
</details>

<details>
<summary>3. How do SCPs work with IAM policies?</summary>
Effective permission is the intersection: the action must be allowed by SCPs at every level and by the principal's IAM policy. An explicit deny anywhere wins.
</details>

<details>
<summary>4. What are the three control behaviours in Control Tower?</summary>
Preventive (blocks, using SCPs/RCPs/declarative policies), detective (AWS Config rules), and proactive (CloudFormation hooks checking templates before provisioning).
</details>

<details>
<summary>5. How would you handle a compromised account?</summary>
Move to an isolation OU with a deny-all SCP, revoke sessions, preserve logs and snapshots in the security account, investigate with CloudTrail, then rebuild from code.
</details>

<details>
<summary>6. Why not put workloads in the management account?</summary>
SCPs do not restrict it and it holds the keys to the organization; any compromise has maximum impact.
</details>

---

## 📚 Official docs

- [Control Tower: how controls work](https://docs.aws.amazon.com/controltower/latest/userguide/how-controls-work.html)
- [Control Tower control behavior and guidance](https://docs.aws.amazon.com/controltower/latest/controlreference/control-behavior.html)
- [Preventive controls](https://docs.aws.amazon.com/controltower/latest/controlreference/preventive-controls.html)
- [Management and Governance Cloud Environment Guide: controls](https://docs.aws.amazon.com/wellarchitected/latest/management-and-governance-guide/controls.html)
- [Using controls in a Control Tower landing zone (Prescriptive Guidance)](https://docs.aws.amazon.com/prescriptive-guidance/latest/designing-control-tower-landing-zone/controls.html)

---

## 🔗 Related topics

- Previous: [127 Choosing compute and services](../127-choosing-compute-and-services/README.md)
- Next: [129 High availability and multi-region](../129-high-availability-and-multi-region/README.md)
- Related: [Accounts and Organizations](../../01-aws-fundamentals/007-accounts-and-organizations/README.md)
- Related: [Permissions boundaries and SCPs](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)
- Related: [IAM Identity Center](../../02-iam-and-identity/017-identity-center-sso/README.md)
- Related: [Transit Gateway](../../03-networking-vpc/029-transit-gateway/README.md)
