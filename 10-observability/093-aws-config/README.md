# 093. AWS Config

> AWS Config records what your AWS resources look like and how they change over time, and checks them against rules (for example "no open SSH", "all S3 buckets encrypted") so you can prove compliance.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** A few cents to a couple of dollars if you record everything for a day in a busy account (billed per recorded item and per rule evaluation; turn it off at the end; check the pricing page)

All examples use **us-east-1** and the fake account id `123456789012`.

---

## 🧠 In plain English (real-world analogy)

Think of a **building inspector with a camera and a checklist**.

- The camera takes a photo of every room whenever something changes ("the fire door was propped open at 10:02").
- The checklist says what is allowed ("fire doors must be closed", "every cupboard locked").
- The inspector reports which rooms **comply** and which do not, and can keep the full photo album so you can see how a room looked last March.

AWS Config does this for your cloud resources. It does not build or change anything by default; it **observes, remembers and judges**.

| Inspector analogy | AWS Config term |
|---|---|
| Camera on every room | The **configuration recorder** |
| One photo of one room | A **configuration item (CI)** |
| Photo album over time | **Configuration history / timeline** |
| The checklist | **Config rules** |
| "Pass" / "Fail" stamp | **COMPLIANT** / **NON_COMPLIANT** |
| A standard checklist bundle (for example PCI) | A **conformance pack** |
| The inspector auto-fixes the door | **Remediation** (via Systems Manager Automation) |
| One head-office report from many buildings | An **aggregator** |
| "Show me all rooms with a blue door" | **Advanced query** (SQL-like) |

> 💡 **Where the analogy breaks:** Config looks at **configuration** (settings, tags, relationships), not at traffic or data. It can tell you a security group allows port 22 from anywhere, but not who connected over it. For "who did it", use CloudTrail.

---

## 🤔 Why does this exist?

- **"What did this look like last week?"** Resources change constantly. Config keeps the history.
- **"Is everything following our rules?"** Manual checking does not scale to thousands of resources.
- **Audits** need evidence: point-in-time configuration and a record of compliance.
- **Drift and surprises.** Someone opens a port in the console at 5 pm on Friday; Config flags it within minutes.
- **Impact analysis.** Relationships show what depends on what (this instance uses that security group, that subnet, that volume).
- **Inventory.** A searchable list of every resource across accounts and regions.

---

## ⚡ In one minute

- Config has three jobs: **record** (configuration items), **evaluate** (rules), **remediate** (fix automatically or manually).
- You turn it on per **region** by starting a **configuration recorder** and choosing a delivery **S3 bucket** (and optionally an SNS topic).
- It records resource configuration and **relationships**, and keeps history.
- **Managed rules** (AWS-written) cover hundreds of common checks; you can add **custom rules** (Lambda, or a Guard policy-as-code rule).
- **Conformance packs** deploy a whole set of rules (and remediations) as one unit, and are available for many frameworks.
- **Aggregators** give one multi-account, multi-region view.
- Pricing is based on **configuration items recorded** and **rule evaluations** (and conformance pack evaluations); recording scope and frequency are your main cost levers.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Resource** | Anything Config can track: EC2 instance, S3 bucket, IAM role, security group, VPC... |
| **Configuration item (CI)** | A snapshot of one resource: its settings, tags, relationships, and metadata, at one moment |
| **Configuration recorder** | The part that detects changes and writes CIs. One per region per account |
| **Delivery channel** | Where Config sends snapshots and history: an S3 bucket, plus an optional SNS topic |
| **Continuous recording** | A new CI every time something changes |
| **Daily recording** | At most one CI per resource per day (cheaper) |
| **Config rule** | A check that evaluates a resource's configuration |
| **Managed rule** | A rule written and maintained by AWS, like `s3-bucket-public-read-prohibited` |
| **Custom rule** | Your own logic: Lambda function or **Guard** (CloudFormation Guard policy-as-code) |
| **Evaluation trigger** | Run on **configuration change** or **periodically** (1, 3, 6, 12 or 24 hours) |
| **Compliance** | `COMPLIANT`, `NON_COMPLIANT`, `NOT_APPLICABLE`, `INSUFFICIENT_DATA` |
| **Remediation action** | A Systems Manager Automation document that fixes a non-compliant resource |
| **Conformance pack** | A packaged set of rules and remediation actions deployed together |
| **Aggregator** | A view collecting data from multiple accounts and regions |
| **Advanced query** | SQL-like language over the current resource configuration |
| **Relationship** | A link between resources (instance to volume, to security group) |
| **Organization rule / pack** | A rule or pack deployed to all accounts in an AWS Organization |

---

## 🟢 Level 1 - Beginner: the basics

### How Config works under the hood

1. You **start the recorder** in a region. It subscribes to change notifications for the resource types you picked.
2. When a resource changes (you modify a security group), the service tells Config.
3. Config builds a **configuration item**: the full current settings plus the **diff** from the previous one, and the relationships.
4. The CI is stored and added to the resource **timeline**. It is also written to your S3 bucket and can be sent to SNS.
5. If a **rule** is triggered by change on that resource type, Config runs the rule's logic. The result is a **compliance status** stored by Config.
6. If a **remediation** is attached, Config can call a Systems Manager Automation document to fix it (manual or automatic).

A key thing: Config does not poll everything all the time. For most resources it reacts to **change events**, and takes a periodic snapshot for others.

```mermaid
flowchart LR
    R["Your resources<br/>EC2, S3, IAM, SG..."] -->|"change"| REC["Config recorder"]
    REC --> CI["Configuration item<br/>settings + relationships"]
    CI --> H[("History + S3 bucket")]
    CI --> RU["Config rules"]
    RU -->|"COMPLIANT / NON_COMPLIANT"| ST["Compliance dashboard"]
    ST -->|"non-compliant"| RM["Remediation<br/>(SSM Automation)"]
    ST -.-> EB["EventBridge / SNS"]
```

### What you get

- **Resource inventory:** a searchable list of resources and their settings.
- **Timeline:** for each resource, every change with a diff.
- **Compliance dashboard:** how many rules and resources are compliant.
- **Notifications:** SNS or EventBridge events when compliance changes.

### First hands-on: turn on Config and add two rules

**Cost:** Config charges per configuration item recorded and per rule evaluation. In a small sandbox this is cents. Stop the recorder in the clean-up.

**Console steps**

1. Open **AWS Config** in **us-east-1**. Choose **1-click setup** or **Get started**.
2. **Settings:** choose **Record all current and future resource types** for the lab (for real use you will narrow this; see Level 3). Include global resources such as IAM only in **one** region.
3. **Delivery method:** create a new S3 bucket (for example `my-config-logs-123456789012`) and let Config create its service-linked role.
4. **Rules:** pick managed rules `s3-bucket-public-read-prohibited` and `restricted-ssh` (checks security groups for unrestricted SSH) and choose **Next**, **Confirm**.
5. Open **Resources** or **Dashboard** after a few minutes.

**CLI (service-linked role, recorder, delivery channel, rules)**

```bash
# Bucket for Config (needs a bucket policy allowing config.amazonaws.com; console does it for you)
aws s3api create-bucket --bucket my-config-logs-123456789012 --region us-east-1

aws iam create-service-linked-role --aws-service-name config.amazonaws.com

aws configservice put-configuration-recorder \
  --configuration-recorder name=default,roleARN=arn:aws:iam::123456789012:role/aws-service-role/config.amazonaws.com/AWSServiceRoleForConfig \
  --recording-group allSupported=true,includeGlobalResourceTypes=true \
  --region us-east-1

aws configservice put-delivery-channel \
  --delivery-channel name=default,s3BucketName=my-config-logs-123456789012 \
  --region us-east-1

aws configservice start-configuration-recorder \
  --configuration-recorder-name default --region us-east-1

# Add two managed rules
aws configservice put-config-rule --region us-east-1 --config-rule '{
  "ConfigRuleName": "s3-bucket-public-read-prohibited",
  "Source": { "Owner": "AWS", "SourceIdentifier": "S3_BUCKET_PUBLIC_READ_PROHIBITED" }
}'
aws configservice put-config-rule --region us-east-1 --config-rule '{
  "ConfigRuleName": "restricted-ssh",
  "Source": { "Owner": "AWS", "SourceIdentifier": "INCOMING_SSH_DISABLED" }
}'
```

(The `recording-group` flags can differ by CLI version because recording options have evolved. Run `aws configservice put-configuration-recorder help` to check, or use the console.)

**Make something non-compliant to see it work.** Add an inbound rule on a *test* security group allowing SSH (port 22) from `0.0.0.0/0`. Do this only in a throwaway security group, and remove it right after.

✅ **You should see:**

- Within a few minutes the rule shows **Non-compliant resources: 1** for `restricted-ssh`.
- Under **Resources**, the security group shows a **timeline** with the change and a diff of the ingress rule.
- A `.json.gz` snapshot or history file in your S3 bucket.

**What just happened?**

- The recorder noticed the security group changed and created a CI.
- The rule ran against the new CI and judged it `NON_COMPLIANT`.
- Config did not block or fix anything. It only observed and judged (until you add remediation).

---

## 🟡 Level 2 - Practitioner: using it for real

### Recording options (what is recorded and how often)

| Choice | Meaning | When |
|---|---|---|
| **All current and future resource types** | Records everything supported, including new types AWS adds | Small accounts, learning, strict audit |
| **Specific resource types** | Only the types you list | Cost control, focused rules |
| **Exclusion by resource type** | Everything except types you exclude (noisy, high-churn types) | Large accounts |
| **Continuous recording** | A CI at every change | Where history matters (IAM, security groups, S3) |
| **Daily recording** | At most one CI per day per resource | Noisy resources where daily history is enough (for example some compute or network interface types) |
| **Global resources (IAM)** | Recorded in the home region; do not record in every region | Avoid duplicate cost |

You can mix: continuous for security-critical types, daily for high-churn ones. Verify the current options in the "Recording AWS Resources" documentation.

### Types of rules

| Rule type | Written by | Triggered by | Typical use |
|---|---|---|---|
| **Managed rule** | AWS | Change and/or periodic | Common checks (encryption, public access, tags) |
| **Custom rule (Lambda)** | You | Change and/or periodic | Complex logic or calls to other APIs |
| **Custom policy rule (Guard)** | You (policy-as-code language) | Change | Simple logic without managing Lambda |
| **Service-linked rule** | Another AWS service (for example Security Hub, Firewall Manager) | Managed by that service | Created for you; do not edit |
| **Proactive rule (evaluate before deploy)** | AWS/You | CloudFormation hooks and API | Block non-compliant resources before creation (check current support) |

Detective rules judge **after** a resource exists. Proactive evaluation can check a CloudFormation template **before** it deploys. Neither replaces **preventive** controls such as IAM policies and service control policies.

### Mini scenario 1: required tags

Rule `required-tags` (managed identifier `REQUIRED_TAGS`) checks that resources have tags such as `Owner` and `CostCenter`.

```bash
aws configservice put-config-rule --region us-east-1 --config-rule '{
  "ConfigRuleName": "required-tags-prod",
  "Source": { "Owner": "AWS", "SourceIdentifier": "REQUIRED_TAGS" },
  "InputParameters": "{\"tag1Key\":\"Owner\",\"tag2Key\":\"CostCenter\"}",
  "Scope": { "ComplianceResourceTypes": ["AWS::EC2::Instance","AWS::S3::Bucket"] }
}'
```

Output you will read in the console: `NON_COMPLIANT` for resources missing a tag. This feeds cost allocation reports (clean tags make Cost Explorer useful).

### Mini scenario 2: auto-remediate a public S3 bucket

Attach an automatic remediation that calls an AWS-owned Systems Manager Automation runbook to turn public access off.

```bash
aws configservice put-remediation-configurations --region us-east-1 \
  --remediation-configurations '[{
    "ConfigRuleName": "s3-bucket-public-read-prohibited",
    "TargetType": "SSM_DOCUMENT",
    "TargetId": "AWS-DisableS3BucketPublicReadWrite",
    "Automatic": true,
    "MaximumAutomaticAttempts": 3,
    "RetryAttemptSeconds": 60,
    "Parameters": {
      "AutomationAssumeRole": { "StaticValue": { "Values": ["arn:aws:iam::123456789012:role/my-config-remediation-role"] } },
      "S3BucketName": { "ResourceValue": { "Value": "RESOURCE_ID" } }
    }
  }]'
```

Points to know:

- The remediation role must trust `ssm.amazonaws.com` and have the S3 permissions the runbook needs.
- Start with **manual** remediation (Automatic false) so people review it. Switch to automatic only when you trust the rule.
- Remediation is **at most N attempts**; a stubborn resource ends as non-compliant with a failure record.
- Remember S3 now blocks public access by default for new buckets; this rule catches legacy buckets or deliberate changes.

### Mini scenario 3: inventory query

Advanced queries run SQL-like statements over the **current** configuration:

```bash
aws configservice select-resource-config --region us-east-1 --expression "
SELECT resourceId, resourceType, configuration.instanceType
WHERE resourceType = 'AWS::EC2::Instance'
  AND configuration.instanceType = 't2.micro'"
```

Typical uses: "all unencrypted EBS volumes", "all RDS instances in a public subnet", "every resource using this IAM role". Use `select-aggregate-resource-config` with an aggregator for many accounts.

### Mini scenario 4: history of one resource

```bash
aws configservice get-resource-config-history \
  --resource-type AWS::EC2::SecurityGroup \
  --resource-id sg-0123456789abcdef0 \
  --limit 5 --region us-east-1
```

You get a list of CIs with `configurationItemCaptureTime` and the full configuration at each time. Combined with CloudTrail (`who`), you have a full story: what changed, when, by whom.

### Conformance packs

A conformance pack is a YAML template (like CloudFormation) bundling rules and remediation actions. AWS offers **sample packs** for frameworks and best-practice sets (for example operational best practices for CIS, PCI DSS, HIPAA, NIST). You deploy one as a unit to an account/region, or to an **organization** from the management/delegated administrator account.

```bash
aws configservice put-conformance-pack --region us-east-1 \
  --conformance-pack-name my-baseline \
  --template-s3-uri s3://my-config-logs-123456789012/packs/baseline.yaml
```

Packs report one **compliance score** and are billed per conformance-pack evaluation (a rule evaluation inside a pack is billed at the pack rate). Check the pricing page.

### Notifications

- **EventBridge:** Config emits events such as "Config Rules Compliance Change" and "Config Configuration Item Change". Route them to SNS, Lambda, chat or a ticketing tool.
- **SNS on the delivery channel:** sends every CI notification. This is chatty; prefer EventBridge rules with filters.

### Integrations

| With | How |
|---|---|
| **CloudTrail** | CloudTrail links "who did it" to Config's "what changed" |
| **Systems Manager** | Remediation runbooks; Config can also record SSM managed instance inventory |
| **Security Hub** | Uses Config rules for many compliance checks (Config must be on) |
| **EventBridge / SNS** | Alerting on compliance change |
| **S3 / Athena** | Query delivered history and snapshots |
| **CloudFormation / Control Tower** | Deploy rules and packs as code; Control Tower detective guardrails use Config rules |
| **Organizations** | Organization-wide rules, packs, and aggregators |
| **Audit Manager** | Evidence for audits |

### Cost model (what you pay for)

- **Configuration items recorded:** a charge per item for continuous recording, a lower charge per item for daily recording.
- **Config rule evaluations:** a charge per evaluation, with volume tiers.
- **Conformance pack evaluations:** a per-evaluation charge.
- **Custom rule Lambda, SSM Automation, S3 storage, and SNS** are billed by their own services.
- **Advanced queries and aggregators** have little or no extra charge (check the page).

Because each change creates a billable CI, **high-churn resource types can dominate the bill** (for example network interfaces, security group churn in autoscaling setups, frequently changing IAM session resources). See cost levers below.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Recorder will not start | No delivery channel, or bucket policy denies Config | Create delivery channel; fix bucket policy for `config.amazonaws.com` |
| Rules show "No results" | Recorder is off, or resource type not recorded | Start the recorder; record that type |
| Rule says `INSUFFICIENT_DATA` | Custom rule/Lambda not reporting | Check the Lambda logs and that it calls `PutEvaluations` |
| Surprise bill | Recording everything continuously in a busy account | Exclude noisy types, use daily recording, review the bill per resource type |
| Duplicate IAM records | Global resources recorded in every region | Record global resource types in one region only |
| Remediation failed | Automation role lacks permissions, or resource policy blocks | Check the SSM Automation execution history and role |
| Can't see other accounts | No aggregator or missing authorization | Create an aggregator; authorize the source accounts or use Organizations |
| Rule not evaluating on time | Periodic trigger interval is long | Choose a shorter periodic frequency or a change trigger |

---

## 🔴 Level 3 - Architect: designing with it

### Where Config sits in a governance model

| Control type | Examples | AWS tools |
|---|---|---|
| **Preventive** (stop it happening) | Can't create public S3 buckets | SCPs, IAM policies, permission boundaries, S3 Block Public Access |
| **Proactive** (check before deploy) | Template rejected if unencrypted | CloudFormation Guard, Config proactive evaluation, CI pipeline checks |
| **Detective** (find it afterwards) | Report non-compliant resources | **AWS Config**, Security Hub, GuardDuty |
| **Responsive** (fix after finding) | Auto-close the port | Config remediation, EventBridge plus Lambda |

Config is the **detective and responsive** layer. Use it to confirm that preventive controls actually hold and to catch what slipped through.

### Multi-account reference design

```mermaid
flowchart TD
    subgraph ORG["Organization"]
        W1["Workload account 1<br/>recorder + rules"]
        W2["Workload account 2<br/>recorder + rules"]
        LA["Log archive account<br/>central S3 bucket"]
        SEC["Security / audit account<br/>delegated administrator<br/>aggregator"]
    end
    W1 --> LA
    W2 --> LA
    W1 --> SEC
    W2 --> SEC
    SEC --> D["Org-wide compliance<br/>dashboard, queries"]
    SEC --> SH["Security Hub / EventBridge"]
```

- Enable Config in **every account and every region you use** (and consider unused regions too, so rogue resources are detected). Use **Control Tower**, StackSets or Organizations integration to roll it out.
- Use a **delegated administrator** account for the **aggregator** and organization rules/packs.
- Deliver history to a central bucket in the log archive account.
- Deploy **organization conformance packs** from the delegated admin so new accounts inherit them.
- Keep a human-reviewed **exceptions process** (rules need an escape hatch, such as a tag `config-exempt=ticket-1234` handled by the rule logic).

### Trade-offs table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Record everything, continuous | Complete history, simple | Expensive at scale | Small accounts, strict regulatory need |
| Record selected types | Lower cost | Gaps in history | Large estates with defined risk types |
| Daily recording for noisy types | Cheap, still some history | Misses intermediate changes | Compute/network types where daily is enough |
| Managed rules | No code, maintained by AWS | Fixed logic | Most standard checks |
| Custom Lambda rules | Any logic | You maintain code, errors, cost | Special business rules |
| Guard custom policy rules | No Lambda, declarative | Limited to config data | Tagging and setting checks |
| Auto-remediation | Fast fix | Can break running systems | Low-risk fixes (public access off, tags) |
| Manual remediation | Human control | Slow | High-risk changes (security group on prod DB) |
| Conformance packs | Standard frameworks, one deploy | Opinionated; evaluation costs | Compliance programmes |
| Security Hub standards (uses Config) | One pane, scoring | Needs Config on, extra cost | Security-centric reporting |

### Reliability and limits

- Config is **regional**. The recorder, rules and history exist per region. Plan one rollout per region.
- **Delivery to S3** is eventually consistent. Compliance state is eventually updated, not instant (usually minutes).
- Rule evaluations from Lambda have timeouts; a failing Lambda yields stale or insufficient results. Monitor with alarms.
- Quotas (check current values): rules per region per account, conformance packs per account, aggregator count, resources per query. Default rule quota is on the order of a thousand; packs and organization rules have their own quotas.
- Config does not support every resource type. Check the supported resources list before promising coverage.
- Retention: configuration history can be kept in Config for a retention period you set (up to 7 years, minimum 30 days) and indefinitely in S3 based on your lifecycle rules.

### Security and IAM

- Config uses the **service-linked role** `AWSServiceRoleForConfig`. Do not replace it with broad roles.
- The S3 bucket policy must allow `config.amazonaws.com` (`s3:GetBucketAcl`, `s3:ListBucket`, `s3:PutObject` with `bucket-owner-full-control`), scoped by `aws:SourceAccount`.
- CIs contain configuration details, which can be sensitive (for example environment variables of Lambda functions, user data, policy documents). Treat the bucket as sensitive, encrypt it with KMS, restrict access.
- Protect the recorder: SCP deny on `config:StopConfigurationRecorder`, `config:DeleteConfigurationRecorder`, `config:DeleteConfigRule` for non-admin principals, so nobody can switch compliance monitoring off.
- Remediation roles are powerful. Give each runbook a role with the least privilege it needs.
- Only the delegated admin should create organization rules and packs.

### Cost levers

| Lever | Effect |
|---|---|
| Exclude noisy, low-value resource types | Often the biggest saving |
| Daily instead of continuous for high-churn types | Fewer CIs |
| Record global (IAM) resources in one region | Avoid duplicates |
| Choose periodic rule triggers only where needed | Fewer evaluations than change triggers on busy types |
| Scope rules to specific resource types or tags | Fewer evaluations |
| Retire unused rules and packs | Direct saving |
| Disable Config in regions you never use (with an SCP blocking the region) | No spend; control risk through region restriction |
| Review cost per rule and per type in Cost Explorer | Find the culprit |

### When NOT to use Config

- You need **real-time prevention**; use SCPs, IAM and guardrails.
- You need **audit of API actions**; that is CloudTrail.
- You only need **configuration inspection of a few resources**; the console and CLI may be enough.
- In very high-churn environments where per-change pricing outweighs value, record selectively.
- For **in-guest compliance** (OS packages, file settings); use Systems Manager, Inspector, or a configuration management tool.

### Equivalents in other clouds

| AWS | GCP | Azure |
|---|---|---|
| AWS Config (recorder, rules) | Cloud Asset Inventory + Security Command Center / Organization Policy | Azure Policy + Resource Graph + Change tracking |
| Conformance packs | Security Command Center posture / compliance frameworks | Azure Policy initiatives, Defender for Cloud regulatory compliance |
| Advanced queries | Asset Inventory search / BigQuery export | Azure Resource Graph (KQL) |
| Remediation (SSM Automation) | Config Controller / Cloud Functions | Azure Policy remediation tasks |

### Anti-patterns

- Turning Config on only in one region and thinking the account is covered.
- Recording every resource type continuously in a large account with no review.
- Auto-remediating risky changes (closing ports on production databases) without safeguards.
- Rules with no owner, so non-compliant findings pile up unread.
- Using Config as the only control and no preventive guardrails.
- No SCP protecting the recorder; an admin disables it and the compliance picture goes dark.
- Treating compliance counts as security (all green does not mean secure, only that those rules pass).

---

## 🌍 Real-world example

**HealthPlus** (fictional) has 25 AWS accounts, with rules from HIPAA: encrypted storage, no public databases, MFA on admin users.

Initial state: an auditor found three unencrypted EBS volumes and one public RDS snapshot, by manual spreadsheets, taking 3 weeks per audit.

Design:

```mermaid
flowchart LR
    ACC["25 accounts<br/>Config recorder on"] --> AGG["Aggregator in<br/>security account"]
    ACC --> PACK["Org conformance pack<br/>HIPAA baseline"]
    PACK --> NC["Non-compliant findings"]
    NC --> EB["EventBridge"]
    EB --> SNS["SNS to security team"]
    EB --> FIX["Auto-remediate:<br/>snapshot public to private"]
    AGG --> Q["Advanced queries for auditors"]
```

Reasoning and numbers:

- Recorder: **continuous** for IAM, S3, RDS, EBS, security groups, KMS; **daily** for network interfaces and some high-churn types. This cut recorded CIs by about 45% versus recording everything continuously (estimated from a one-month pilot).
- An organization conformance pack of about 40 rules; 2 auto-remediations (turn off public snapshot sharing, enforce tag), the rest alert-only.
- Preventive SCP blocks `rds:ModifyDBSnapshotAttribute` with public restore, so Config catches only what slips through.
- Monthly Config cost for the organization came to a few hundred dollars; audit preparation dropped from 3 weeks to 2 days, because auditors run aggregated queries and read timelines directly.

---

## 🧹 Clean up

```bash
# Delete rules (names from your lab)
aws configservice delete-config-rule --config-rule-name s3-bucket-public-read-prohibited --region us-east-1
aws configservice delete-config-rule --config-rule-name restricted-ssh --region us-east-1
aws configservice delete-config-rule --config-rule-name required-tags-prod --region us-east-1

# Delete conformance pack if you created one
aws configservice delete-conformance-pack --conformance-pack-name my-baseline --region us-east-1

# Stop the recorder, delete the delivery channel and recorder
aws configservice stop-configuration-recorder --configuration-recorder-name default --region us-east-1
aws configservice delete-delivery-channel --delivery-channel-name default --region us-east-1
aws configservice delete-configuration-recorder --configuration-recorder-name default --region us-east-1

# Remove the throwaway SSH rule you added to the test security group, then
# empty and delete the bucket (this deletes the history permanently)
aws s3 rm s3://my-config-logs-123456789012 --recursive
aws s3api delete-bucket --bucket my-config-logs-123456789012 --region us-east-1
```

Recording keeps billing as long as the recorder is on, so stopping it is the key step.

---

## ⚠️ Common mistakes

1. **Recording everything continuously without checking cost**, then being surprised.
2. **Recording global resources in every region**, creating duplicate IAM records.
3. **Enabling Config in one region only.**
4. **Using auto-remediation too early** on risky changes.
5. **Expecting rules to prevent**; they detect.
6. **Forgetting the bucket policy** for Config.
7. **Not protecting the recorder** with an SCP.
8. **No aggregator**, so compliance across accounts is unknown.
9. **Rules without ownership or exception process.**
10. **Confusing Config with CloudTrail.**

---

## ✅ Check yourself

**Beginner**

1. What does a configuration item contain?
2. What does a Config rule return?
3. Does Config stop a non-compliant change from happening?

<details><summary>Answers</summary>

1. A snapshot of one resource at a point in time: its settings, tags, relationships, and metadata.
2. A compliance status for each evaluated resource: COMPLIANT, NON_COMPLIANT, NOT_APPLICABLE or INSUFFICIENT_DATA.
3. No. Config is detective. It records and evaluates after the change. Use IAM, SCPs and other guardrails to prevent, and remediation to fix.
</details>

**Architect**

4. Your Config bill doubled after a migration to containers. What do you check and change?
5. Design a multi-account compliance setup with centralised reporting.

<details><summary>Answers</summary>

4. Use Cost Explorer by usage type to see which resource types produce the most configuration items (high-churn network interfaces, ENIs, security group associations). Exclude them or switch to daily recording, remove unnecessary periodic rules, and scope rules by resource type.
5. Enable Config in every account and used region (via Control Tower or StackSets), deliver to a central log archive bucket, create an aggregator in a delegated security account, deploy organization conformance packs, send compliance events to EventBridge, add SCPs that protect the recorder, and a documented exception process.
</details>

---

## 🎤 Interview questions

<details><summary>1. What is the difference between AWS Config and CloudTrail?</summary>

CloudTrail records API calls (who did what). Config records the resulting configuration state and its history and evaluates compliance. Use both: Config shows what changed, CloudTrail shows who changed it.
</details>

<details><summary>2. How does AWS Config evaluate rules?</summary>

On configuration change (when a matching resource changes) or on a periodic schedule. Managed rules are AWS-written; custom rules use Lambda or Guard. Results are stored as compliance per resource.
</details>

<details><summary>3. What are conformance packs?</summary>

Collections of Config rules and remediation actions defined in a template and deployed as one unit, including across an organization. They map to standards like PCI or CIS.
</details>

<details><summary>4. How do you automatically fix a non-compliant resource?</summary>

Attach a remediation action to the rule that runs a Systems Manager Automation document with an assume-role, set automatic or manual, and cap retry attempts. Start manual for risky actions.
</details>

<details><summary>5. How do you control Config costs?</summary>

Exclude noisy resource types, use daily recording for high-churn types, record global resources in one region, scope rules, and review usage by type.
</details>

<details><summary>6. How do you get a view across 100 accounts?</summary>

Create an aggregator in a delegated administrator account using Organizations, and use organization rules and conformance packs and `select-aggregate-resource-config` queries.
</details>

---

## 📚 Official docs

- [What is AWS Config?](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)
- [AWS Config rules](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config.html)
- [Conformance packs](https://docs.aws.amazon.com/config/latest/developerguide/conformance-packs.html)
- [AWS Config pricing](https://aws.amazon.com/config/pricing/)

---

## 🔗 Related topics

- Previous: [092 CloudTrail](../092-cloudtrail/README.md)
- Next: [094 Synthetics and canaries](../094-synthetics-and-canaries/README.md)
- Related: [Cloud security: GuardDuty and Security Hub](../../11-security/100-guardduty-and-security-hub/README.md)
- Related: [Accounts and organizations](../../01-aws-fundamentals/007-accounts-and-organizations/README.md)
- Related: [Landing zone and multi-account strategy](../../16-architecture-and-migration/128-landing-zone-and-multi-account-strategy/README.md)
- Related: [Permissions boundaries and SCPs](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)
