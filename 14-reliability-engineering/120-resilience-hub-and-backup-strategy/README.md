# 120. Resilience Hub and Backup Strategy

> AWS Resilience Hub checks whether your application can meet its recovery goals, and a good backup strategy (AWS Backup, 3-2-1, immutable vaults, restore tests) makes sure you can actually recover your data.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** Resilience Hub has a free tier for a limited number of applications for new users (check the pricing page); AWS Backup lab with one small EBS or DynamoDB backup costs cents. Delete after.

## 🧠 In plain English (real-world analogy)

Think of a **home safety inspector** and a **fireproof safe**.

- The **inspector** (Resilience Hub) visits your house and says: "You told me you want to be back in your home within 4 hours of any disaster. Your basement has no sump pump and your only exit is blocked. You will **not** meet your goal. Here is a to-do list."
- The **fireproof safe** (backups) holds copies of your passports and deeds, in more than one place, with a lock the burglar cannot pick, and you **try opening it** once a year to check that the documents are really inside.

| Analogy | AWS term |
|---|---|
| Inspector visit | Resilience Hub assessment |
| "Be back within 4 hours" goal | Resilience policy (RTO and RPO) |
| Score out of 100 | Resilience score |
| To-do list | Recommendations (architecture, alarms, SOPs, tests) |
| Fireproof safe | AWS Backup vault |
| Safe in another house | Cross-Region and cross-account copy |
| Lock the burglar cannot pick | Vault Lock, logically air-gapped vault |
| Yearly try-opening the safe | Restore testing |

**Where the analogy breaks:** an inspector looks once. Resilience Hub keeps watching your application and flags **drift** (a change that broke your compliance). Also, a safe cannot be hacked from afar; cloud backups can be deleted by an attacker with stolen admin keys, which is why isolation matters.

## 🤔 Why does this exist?

- Teams write RTO and RPO numbers in documents, but nobody checks if the architecture can really reach them.
- Resilience gaps hide in details: a database without a cross-Region copy, an alarm that never fires, a runbook nobody tested.
- Backups fail silently. Many companies discover during an incident that backups were empty, expired, encrypted with a lost key, or deleted by the attacker.
- Dozens of services have their own backup features. One place to schedule, copy and monitor them (AWS Backup) saves effort.
- Ransomware targets backups first. You need copies that cannot be changed.

## ⚡ In one minute

- **Resilience Hub:** you define an application (from CloudFormation, Terraform state, AppRegistry, resource groups or EKS), attach a **resilience policy** (RTO and RPO for four disruption types), run an **assessment**, and get a **score**, **compliance status** and **recommendations**.
- It also recommends **alarms, SOPs (standard operating procedures) and FIS tests** ([119](../119-chaos-engineering-with-fis/README.md)).
- AWS announced a **next generation of Resilience Hub** in May 2026 with AI-assisted capabilities. The console and features are evolving; verify the current screens in the docs.
- **AWS Backup** is the central service to schedule, retain, copy, lock and report backups for many services (EBS, EC2, RDS, Aurora, DynamoDB, EFS, FSx, S3 and others).
- Classic rule: **3-2-1** (3 copies, 2 media types, 1 offsite). Modern version adds **1 immutable and 1 isolated** (3-2-1-1-0: zero errors after restore testing).
- **A backup is only real after a successful restore test.**

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Resilience policy | The target RTO and RPO for each disruption type. |
| Disruption types | Application, cloud infrastructure, Availability Zone, Region. |
| Assessment | A run that compares your architecture to the policy. |
| Resilience score | A number showing how well you follow recommendations. |
| Policy met / breached | Compliance results of an assessment. |
| AppComponent | A group of resources that fail together (e.g. primary and replica DB). |
| SOP | Standard operating procedure: tested recovery steps. |
| Drift | A change since the last good assessment that hurts compliance. |
| Backup plan | Rules: schedule, lifecycle, copy actions, vault. |
| Backup vault | Container for recovery points. |
| Recovery point | One backup. |
| Vault Lock | Makes backups undeletable for a retention period (governance or compliance mode). |
| Logically air-gapped vault | A special isolated vault, encrypted with AWS-owned keys, shareable for recovery. |
| Restore testing | Automated restore of sample recovery points to validate them. |
| Backup policy (Organizations) | A policy applying backup plans across accounts. |

## 🟢 Level 1 - Beginner: the basics

### How Resilience Hub thinks

```mermaid
flowchart LR
    A[Your app resources] --> B[Define application in Resilience Hub]
    P[Resilience policy: RTO and RPO] --> C[Run assessment]
    B --> C
    C --> D[Score, compliance, recommendations]
    D --> E[Fix gaps, add alarms, SOPs, FIS tests]
    E --> C
```

1. **Describe the application.** Resilience Hub reads your resources from CloudFormation stacks, Terraform state files in S3, an AppRegistry application, resource groups or an EKS cluster. It splits them into **AppComponents**.
2. **Choose a policy.** Policy targets RTO and RPO for each of four disruptions:

| Disruption | Meaning |
|---|---|
| Application | Software or data problem though infrastructure is healthy (bad deploy, corruption) |
| Cloud infrastructure | Local component failure |
| AZ | An Availability Zone is unavailable |
| Region | A whole Region is unavailable |

3. **Assess.** It checks configuration (Multi-AZ, backups, replicas, cross-Region copies) and estimates the RTO and RPO your design can reach.
4. **Compliance:** *Policy met*, *Policy breached*, *Not assessed* or *Changes detected*.
5. **Recommendations:** structural changes, alarms, SOPs, tests.

It evaluates **configuration** and estimates; it does not itself break anything. Use FIS to prove it ([119](../119-chaos-engineering-with-fis/README.md)).

### How AWS Backup thinks

```mermaid
flowchart LR
    R[Resources: EBS, RDS, DynamoDB, EFS, S3...] -->|tag or ID selection| BP[Backup plan: schedule and lifecycle]
    BP --> V1[(Vault in primary Region)]
    V1 -->|copy rule| V2[(Vault in DR Region or other account)]
    V1 -->|restore| R2[Restored resource]
```

- A **backup plan** has **rules**: how often (cron), when to start, how long to keep, when to move to cold storage, and where to copy.
- **Resource assignment** says which resources to protect, by ID or by tag (such as `backup=daily`). Tags make this automatic for new resources.
- Backups land in a **vault** as **recovery points**, encrypted with a KMS key.
- Many services use **snapshot-based** or **continuous** backups. Continuous backup (point-in-time recovery, PITR) is available for some resources such as RDS, S3 and DynamoDB, with the restore window up to 35 days.

### The 3-2-1 rule, then 3-2-1-1-0

| Number | Meaning in AWS terms |
|---|---|
| 3 | Three copies of data (live plus two backups) |
| 2 | Two different storage types or failure domains (for example live DB, AWS Backup vault, and S3 snapshot export) |
| 1 | One copy offsite: another Region |
| 1 (modern) | One copy immutable or air-gapped (Vault Lock, logically air-gapped vault, another account) |
| 0 | Zero errors after automated restore testing |

### First hands-on (one small lab)

Goal: make one on-demand backup of a small DynamoDB table with AWS Backup, then restore it. Cost: cents. Region: us-east-1.

**Console steps**

1. Create a tiny table `my-demo-table` with partition key `id` (on-demand capacity) and add one item ([055-dynamodb](../../05-storage-and-databases/055-dynamodb/README.md)).
2. AWS Backup console > **Create on-demand backup**. Resource type DynamoDB, select the table, retention 7 days, vault `Default`. AWS Backup may ask to create its default service role the first time.
3. Wait until status is `Completed`.
4. Choose the recovery point > **Restore**. New table name `my-demo-table-restored`.

**CLI equivalent**

```bash
aws backup start-backup-job \
  --backup-vault-name Default \
  --resource-arn arn:aws:dynamodb:us-east-1:123456789012:table/my-demo-table \
  --iam-role-arn arn:aws:iam::123456789012:role/service-role/AWSBackupDefaultServiceRole \
  --lifecycle DeleteAfterDays=7 \
  --region us-east-1

aws backup list-backup-jobs --by-resource-arn \
  arn:aws:dynamodb:us-east-1:123456789012:table/my-demo-table --region us-east-1
```

For restores, the metadata needed differs by resource type, so use the Console for this first time (`aws backup start-restore-job` requires `--metadata` values that you can read from `get-recovery-point-restore-metadata`).

✅ You should see: a backup job with state `COMPLETED`, a recovery point in the `Default` vault, and a new table `my-demo-table-restored` with your item.

**What just happened?** AWS Backup asked DynamoDB to create a backup, stored it as a recovery point in a vault encrypted by KMS, and later created a brand new table from it. You just did the most important thing: a restore test.

## 🟡 Level 2 - Practitioner: using it for real

### Resilience Hub in practice

**Typical workflow**

1. Create a **resilience policy**. Pick a tier template (for example Mission critical, Critical, Important, Core services, Non-critical) and adjust RTO and RPO. Check the console for current template names.
2. Add your application: choose the input source (CloudFormation stack, Terraform state, AppRegistry, resource group, EKS).
3. Map resources to AppComponents and set the policy.
4. Run an **assessment**.
5. Review the **resilience score**, the compliance for each disruption type, and the **recommendations**.
6. Apply fixes using IaC, then **re-assess**. Schedule daily assessments to catch drift.
7. Use the **operational recommendations**: CloudWatch alarms, SSM documents as SOPs, and FIS experiment templates. Run them.

**Cost and limits:** Resilience Hub is billed per application per month once beyond the free allowance (check the pricing page for the free allowance and current rate). Supported resource types are listed in the docs; unsupported resources are not assessed. Assessments only inspect configuration, so a green score is not a guarantee.

CLI starting points (documented in the `resiliencehub` CLI):

```bash
aws resiliencehub list-apps --region us-east-1
aws resiliencehub list-resiliency-policies --region us-east-1
aws resiliencehub start-app-assessment --app-arn <app-arn> \
  --app-version release --assessment-name weekly-check --region us-east-1
```

Create apps and policies in the Console the first time; the CLI parameters for `create-app` and `create-resiliency-policy` are longer JSON structures. Look up `aws resiliencehub help` offline for details.

### Mini scenario 1: Resilience Hub finds a gap

App: web tier (ASG across 2 AZs), RDS PostgreSQL Multi-AZ, S3 uploads. Policy: AZ RTO 5 min / RPO 0; Region RTO 4 hours / RPO 1 hour.

Assessment says:

| Disruption | Result | Reason |
|---|---|---|
| Infrastructure | Met | Multi-AZ RDS and ASG |
| AZ | Met | Instances in 2 AZs, Multi-AZ database |
| Region | Breached | No cross-Region backup copy and no replica |

Recommendation: add an AWS Backup copy rule to another Region (or a cross-Region read replica) and an SOP to restore. After applying and re-assessing, Region status becomes *Policy met*, with an estimated RTO of about 3 hours.

### Mini scenario 2: backup plan by tag

Write one plan and use tags so every new resource is protected automatically.

Plan (described): rule `daily` at 05:00 UTC, keep 35 days, copy to vault in us-west-2 kept 35 days; rule `monthly` keep 12 months, move to cold storage after 30 days where supported.

CLI sketch (documented commands):

```bash
aws backup create-backup-vault --backup-vault-name prod-vault --region us-east-1

cat > plan.json <<'EOF'
{
  "BackupPlanName": "daily-35d",
  "Rules": [{
    "RuleName": "daily",
    "TargetBackupVaultName": "prod-vault",
    "ScheduleExpression": "cron(0 5 * * ? *)",
    "StartWindowMinutes": 60,
    "CompletionWindowMinutes": 180,
    "Lifecycle": {"DeleteAfterDays": 35},
    "CopyActions": [{
      "DestinationBackupVaultArn": "arn:aws:backup:us-west-2:123456789012:backup-vault:dr-vault",
      "Lifecycle": {"DeleteAfterDays": 35}
    }]
  }]
}
EOF
aws backup create-backup-plan --backup-plan file://plan.json --region us-east-1

aws backup create-backup-selection --backup-plan-id PLANID123 --backup-selection '{
  "SelectionName": "tagged-backup-daily",
  "IamRoleArn": "arn:aws:iam::123456789012:role/service-role/AWSBackupDefaultServiceRole",
  "ListOfTags": [{"ConditionType":"STRINGEQUALS","ConditionKey":"backup","ConditionValue":"daily"}]
}' --region us-east-1
```

The destination vault `dr-vault` must already exist in us-west-2. See [011-tags-arns-and-naming](../../01-aws-fundamentals/011-tags-arns-and-naming/README.md) for tag discipline and [051-aws-backup](../../05-storage-and-databases/051-aws-backup/README.md) for the service basics.

### Mini scenario 3: immutable backups for ransomware

1. **Vault Lock** on `prod-vault`: set a minimum and maximum retention. In **compliance mode**, after the cooling-off period (minimum 3 days) nobody, not even the root user, can shorten retention or delete the vault lock. Governance mode lets privileged users remove it. Pick compliance only after testing: it is not reversible.
2. **Logically air-gapped vault**: a special vault that is locked in compliance mode, encrypted with AWS-owned keys, and can be shared through AWS Resource Access Manager (RAM) to another account for recovery or restore testing. Designed for cyber resilience; check which resource types are supported (supported list has been growing, including RDS, FSx and others).
3. Copy backups to a **separate backup account** in your AWS Organization, so the workload account's admin credentials cannot touch them ([128-landing-zone-and-multi-account-strategy](../../16-architecture-and-migration/128-landing-zone-and-multi-account-strategy/README.md)).

### Restore testing (automated)

AWS Backup **restore testing plans** run scheduled restores of a sample of recovery points into temporary resources, check them and delete them, then record pass or fail (and can run validation through an EventBridge and Lambda hook). It supports a growing list of resource types. This turns "we think backups work" into evidence, and gives you a **measured RTO** (the restore job duration).

### Reporting and compliance

- **AWS Backup Audit Manager** checks that backups follow your rules (frequency, retention, cross-Region copy, Vault Lock) and produces reports.
- **AWS Organizations backup policies** enforce a plan across accounts and OUs.
- Send **EventBridge** events for job failures to SNS or chat ([074](../../07-serverless-event-driven/074-eventbridge/README.md)).

### Pricing basics

| Item | Model |
|---|---|
| Backup storage | Per GB-month, varies by resource type and warm vs cold tier |
| Cross-Region and cross-account copy | Data transfer plus storage in destination |
| Restore | Per GB restored for some resource types |
| Restore testing | Per restore test plus the temporary resources |
| Audit Manager | Per control evaluation |
| Resilience Hub | Per application per month after free allowance |

Check current rates on the AWS Backup and Resilience Hub pricing pages.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Backup job `FAILED` with access denied | The backup role lacks permission or KMS key policy blocks | Use the AWS Backup service role, grant it on the KMS key |
| Resource not backed up | Tag mismatch, resource type not supported, or resource in a different Region | Check selection tags, supported resources |
| Copy job fails | Destination vault missing or in a Region not enabled, KMS key issue | Create the vault and key first, check Region opt-in |
| Cannot delete old backups | Vault Lock retention | Wait for retention, or test lock settings in a sandbox first |
| Resilience Hub shows no resources | Wrong input source or permissions | Grant the Resilience Hub role read access to the source (stack, S3 state file) |
| Policy breached after a deploy | Drift | Re-run assessment, review the drift report, fix IaC |
| Restore takes far longer than RTO | Large volume or cold tier retrieval | Measure with tests, use warm tier or continuous backups, redesign |

## 🔴 Level 3 - Architect: designing with it

### Backup strategy design

Start with a **data classification**:

| Class | Example | RPO | Retention | Design |
|---|---|---|---|---|
| Tier 0 | Payments DB | Minutes or less | 35 days + yearly | Continuous backup (PITR), cross-Region copy, logically air-gapped copy, restore test weekly |
| Tier 1 | Order history, S3 documents | Hours | 35 days + monthly | Daily backups, cross-Region copy, Vault Lock |
| Tier 2 | Internal tools | 24 hours | 14 to 30 days | Daily backup |
| Tier 3 | Dev data, caches | None | None | Rebuild from source |

### Design patterns

| Pattern | Idea |
|---|---|
| Central backup account | All workload accounts copy recovery points into a locked vault in one security-owned account |
| Backup policy at the org level | Enforce baseline for all accounts, apps add stricter rules |
| Two clocks | Operational retention (fast restore, 35 days) and compliance retention (years, cold) |
| Isolated recovery account (clean room) | Restore and scan in a separate account for malware before returning to production |
| Immutable plus replicated | Replication for speed (low RPO), immutable backups for safety |
| Tagging contract | Tags decide backup tier; Config or SCP requires the tag ([093](../../10-observability/093-aws-config/README.md)) |
| Resilience as code | Policies and assessments run in CI, a failing score blocks release |

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| AWS Backup | Central, many services, lock, audit, cross-account | Not every feature of each native service, per-service nuances | Default choice |
| Native service backups (RDS snapshots, DynamoDB PITR) | Deepest features | Scattered, uneven governance | A single service with special needs |
| Third-party backup | Multi-cloud, app-aware | Cost, extra access to trust | Hybrid or multi-cloud estates |
| Logically air-gapped vault | Strong ransomware protection, easy sharing for recovery | Fixed behaviours, supported resource types only | Critical data needing isolation |
| Vault Lock (compliance) | Regulatory immutability | Cannot be undone | Regulated retention |
| Resilience Hub | Policy-driven gap analysis, drift | Estimates, limited to supported resources | Structured resilience programmes |
| Manual architecture reviews | Deep judgement | Slow, not continuous | Complement, not replacement |

### HA, DR and SLA

- Backups give you **RPO of the backup interval** (or near zero with continuous backups) and an **RTO of the restore duration**. Restore time scales with data size. Test it.
- For short RTO you need replicas or standby ([118-disaster-recovery](../118-disaster-recovery/README.md)). Backups remain the safety net against corruption and deletion, which replication spreads.
- Use Resilience Hub to compare designs against policy, then use FIS to prove the estimates ([119](../119-chaos-engineering-with-fis/README.md)).
- AWS Backup has its own SLA; read the SLA page. Your obligation is restorability, which the SLA does not guarantee.

### Security and IAM

- Separate **who can back up** from **who can delete backups**. Deny `backup:DeleteRecoveryPoint`, `backup:DeleteBackupVault` and lock changes except for a break-glass role. Use SCPs ([016](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)).
- **KMS:** a vault key in the workload account that is deleted or has a broken policy makes backups unrecoverable. For cross-account copies use a key in the destination account. Use multi-Region keys when restoring in another Region ([096](../../11-security/096-kms/README.md)).
- Alert on backup deletion attempts through CloudTrail ([092](../../10-observability/092-cloudtrail/README.md)).
- Use MFA-protected break-glass access for the backup account.
- Encrypt in transit and at rest (default for AWS Backup).

### Networking

AWS Backup is a managed service and does not need a NAT or special routing for most resources. Cross-Region copy traffic uses AWS backbone but incurs transfer charges. For restored workloads in a recovery VPC, pre-build subnets, security groups and endpoints in IaC.

### Cost levers

1. Tier data and avoid backing up rebuildable data.
2. Use lifecycle: warm to cold where supported (cold tiers have minimum retention days, often 90 days; check per resource type).
3. Do not copy everything cross-Region; copy Tier 0 and 1.
4. Delete test restores and old plans.
5. Use incremental behaviour of snapshots (most are incremental) and avoid needless full backups.
6. Limit continuous backup to resources that need near-zero RPO.
7. Use Resilience Hub free allowance wisely and run assessments only on critical apps.

### Quotas and limits

AWS Backup has quotas: backup plans per Region, rules per plan, vaults per Region, concurrent jobs per resource type, and retention limits. Continuous backup retention window is up to 35 days. Some cold storage rules require a minimum of 90 days retention. Check the AWS Backup quotas page and Service Quotas ([010](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md)). Resilience Hub has quotas for apps, assessments and components; verify in docs.

### When NOT to use

- **Resilience Hub:** for tiny, non-critical, short-lived stacks where assessment overhead exceeds value; for resources it does not support (it will not tell you about them).
- **Backups for stateless compute:** rebuild from IaC and images.
- **Backup as your only HA plan:** it is slow. Combine with replication for short RTO.

### Alternatives and equivalents

| Concept | AWS | GCP | Azure |
|---|---|---|---|
| Central backup | AWS Backup | Backup and DR Service | Azure Backup, Backup center |
| Immutable vault | Vault Lock, logically air-gapped vault | Backup vault with retention lock | Immutable vaults, soft delete |
| Resilience assessment | Resilience Hub | Architecture Framework reviews | Azure Resiliency / Well-Architected Reliability review |
| Restore validation | Restore testing | (manual or scripted) | (manual or scripted) |

### Anti-patterns

- Backups in the same account, same Region, same admin as production, with no lock.
- No restore test, ever.
- Encryption key deleted or inaccessible in the recovery location.
- Backup plans by individual resource ID with no tagging, so new resources are unprotected.
- Treating a high resilience score as proof.
- Retention longer than needed ("keep everything forever") raising cost and legal exposure.
- Assuming S3 versioning is a backup strategy by itself without protecting deletes.

## 🌍 Real-world example

**Story:** A healthcare SaaS runs 60 AWS accounts. A security audit asks: "If an attacker gets admin in one workload account, can they destroy all patient data backups?"

Current state: RDS automated backups and snapshots in the same account, DynamoDB PITR on, no cross-account copies.

Design:

```mermaid
flowchart LR
    subgraph W[Workload account]
        DB[(RDS and DynamoDB)] --> BV[Local vault]
    end
    BV -->|copy rule daily| LAG[(Logically air-gapped vault, backup account)]
    LAG -->|RAM share| CR[Clean-room recovery account]
    CR --> RT[Restore testing weekly]
    RH[Resilience Hub assessment] -.-> DB
```

Numbers:

- 18 TB across 40 databases. Tier 0 is 4 TB (patient records): RPO 15 minutes using continuous backup plus daily copy to the air-gapped vault; Tier 1 is 14 TB with daily backup.
- Measured restore of the 4 TB Aurora cluster: about 2.5 hours, so the ransomware RTO is documented as 4 hours with buffer. Without testing they assumed "1 hour".
- Resilience Hub policy: Region RTO 4 hours / RPO 1 hour for the patient portal. First assessment: Breached (no cross-Region data). After adding the cross-Region copy: Met, estimated RTO 3.2 hours.
- Cost: backup storage rose about 22 percent. Leadership accepted because Tier 3 data (about 30 percent of volume) was removed from backup, which paid for part of it.
- Weekly restore tests found 2 failures in month 1: a KMS key policy that blocked the backup role in the clean-room account, and a table with an unsupported setting. Both were fixed before any real incident.

## 🧹 Clean up

```bash
aws dynamodb delete-table --table-name my-demo-table --region us-east-1
aws dynamodb delete-table --table-name my-demo-table-restored --region us-east-1
aws backup list-recovery-points-by-backup-vault --backup-vault-name Default --region us-east-1
aws backup delete-recovery-point --backup-vault-name Default \
  --recovery-point-arn <arn-from-list> --region us-east-1
```

Delete test backup plans and selections (`aws backup delete-backup-selection`, then `aws backup delete-backup-plan`), any custom vaults you made (a vault must be empty), and the Resilience Hub test application. Do **not** apply a compliance-mode Vault Lock in a lab account; it cannot be undone.

## ⚠️ Common mistakes

1. Never restoring a backup.
2. Putting backups where one stolen admin role can erase them.
3. Applying compliance-mode Vault Lock in a test.
4. Forgetting KMS keys and permissions for restore.
5. Relying on tags that teams forget to add.
6. Trusting the resilience score without testing.
7. Letting policy targets be fantasy numbers nobody can pay for.
8. Not monitoring backup job failures.

## ✅ Check yourself

**Beginner**

1. What is the 3-2-1 rule?
2. What does Resilience Hub compare your app against?
3. What is a recovery point?

**Architect**

4. How would you protect backups from a stolen admin credential?
5. A backup job succeeds but a restore fails. List three possible causes.

<details>
<summary>Answers</summary>

1. Three copies, on two kinds of storage, with one offsite. Modern guidance adds an immutable copy and zero restore errors.
2. A resilience policy with RTO and RPO targets for application, infrastructure, AZ and Region disruptions.
3. One backup stored in a backup vault at a point in time.
4. Copy to a separate account and Region, use Vault Lock or a logically air-gapped vault, deny delete actions through SCPs, protect KMS keys, and alert on delete attempts.
5. KMS key access missing, unsupported configuration or missing dependencies (parameter groups, subnets, security groups), IAM role lacking restore permissions, or restore blocked by quota or capacity.
</details>

## 🎤 Interview questions

<details>
<summary>1. What does AWS Resilience Hub do?</summary>
It evaluates an application's architecture against a resilience policy (RTO and RPO), produces a score, compliance status and recommendations, recommends alarms, SOPs and FIS tests, and detects drift.
</details>

<details>
<summary>2. How do you build a ransomware-resistant backup design on AWS?</summary>
Multiple copies in separate accounts and Regions, immutable storage with Vault Lock or a logically air-gapped vault, restricted delete permissions, KMS key protection, monitoring, and regular restore testing in a clean-room account.
</details>

<details>
<summary>2b. Why is a restore test more important than a backup job success?</summary>
A job only proves data was written. A restore proves the data is usable, the keys and permissions work, and gives a real RTO.
</details>

<details>
<summary>3. Backup versus replication: which do you use?</summary>
Both for different purposes. Replication gives low RPO and fast failover but copies corruption. Backups give point-in-time recovery and protection from deletion. Critical systems use both.
</details>

<details>
<summary>4. How do you make sure new resources are backed up?</summary>
Tag-based selections in AWS Backup plans, Organizations backup policies, and Config rules or SCPs that require backup tags.
</details>

<details>
<summary>5. What are the limits of Resilience Hub?</summary>
It assesses configuration of supported resources and estimates RTO and RPO. It does not prove recovery; combine it with FIS and real restore or failover tests.
</details>

## 📚 Official docs

- [What is AWS Resilience Hub?](https://docs.aws.amazon.com/resilience-hub/latest/userguide/what-is.html)
- [Resilience Hub concepts](https://docs.aws.amazon.com/resilience-hub/latest/userguide/concepts-terms.html)
- [AWS Backup: logically air-gapped vault](https://docs.aws.amazon.com/aws-backup/latest/devguide/logicallyairgappedvault.html)
- [What is AWS Backup?](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)
- [Disaster recovery options in the cloud](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)

## 🔗 Related topics

- Previous: [119-chaos-engineering-with-fis](../119-chaos-engineering-with-fis/README.md)
- Next: [121-sagemaker-overview](../../15-ai-and-machine-learning/121-sagemaker-overview/README.md)
- Related: [051-aws-backup](../../05-storage-and-databases/051-aws-backup/README.md), [118-disaster-recovery](../118-disaster-recovery/README.md), [096-kms](../../11-security/096-kms/README.md), [126-well-architected-framework](../../16-architecture-and-migration/126-well-architected-framework/README.md)
