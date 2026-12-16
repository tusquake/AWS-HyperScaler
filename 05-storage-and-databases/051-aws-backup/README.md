# 051. AWS Backup

> AWS Backup is one central place to schedule, store, copy, lock and restore backups for many AWS services (EBS, RDS, DynamoDB, EFS, S3 and more) using rules instead of scripts.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Cents if you back up a tiny EBS volume or DynamoDB table once and delete the recovery point (backup storage is billed per GB-month, check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Think of a **company that keeps important documents**. Without a policy, every department photocopies papers whenever it remembers, and keeps the copies in its own drawer. Some copies are old, some missing, and nobody can prove it.

With AWS Backup, the company hires a **records office**:

- A **written policy** says "copy these papers every night, keep them 35 days, then archive for a year".
- The office has **locked cabinets** (vaults) in the main building and a **second building** in another city.
- A **label system** decides which papers are covered ("everything marked IMPORTANT").
- Once a quarter, they **test a restore** to prove the copies are readable.

| Analogy | AWS Backup term |
|---|---|
| Records office | **AWS Backup** service |
| Written policy | **Backup plan** |
| One line of the policy (what time, how long) | **Backup rule** |
| Locked cabinet | **Backup vault** |
| One saved copy | **Recovery point** |
| "Everything marked IMPORTANT" | **Resource assignment** (by tag or ID) |
| Cabinet in another city | **Cross-Region / cross-account copy** |
| Cabinet that can never be opened early, even by the boss | **Vault Lock** |
| Quarterly proof the copies work | **Restore testing** |

> 💡 **Where the analogy breaks:** the records office does not make the documents. Each AWS service still takes the real snapshot. AWS Backup orchestrates, stores and governs, and uses each service's own backup mechanism underneath.

---

## 🤔 Why does this exist?

- **Every service has its own backup method.** EBS has snapshots, RDS has automated backups, DynamoDB has on-demand backups, EFS has its own. Managing 6 different schedules by hand leads to gaps.
- **Auditors ask for proof.** "Show me every production resource is backed up daily and kept 90 days." One tool can report this.
- **Ransomware and mistakes.** If an attacker or a tired admin deletes the backups with the data, you lose everything. A locked vault stops that.
- **Disaster recovery needs copies far away.** Copies in another Region and another account survive account compromise and Region outages.
- **Tag-based automation.** New resources with the right tag get backed up automatically, with no ticket and no forgotten server.

---

## ⚡ In one minute

- **AWS Backup = centralized, policy-based backup** for many AWS services and some on-premises workloads.
- You build a **backup plan** with **rules** (schedule, retention, copies), and assign resources by **tag** or ID.
- Backups are stored as **recovery points** in a **backup vault**, encrypted with KMS.
- You can **copy** recovery points to another Region and another account, automatically.
- **Vault Lock** makes backups immutable (cannot be deleted before retention ends). Compliance mode cannot be reversed after its cooling-off period.
- **Restore testing** and **reporting** help prove recoverability.
- Some services support **continuous backup** with point-in-time restore (for example RDS, Aurora, S3, DynamoDB, and others; check the supported resources page).
- It is not a replacement for good architecture. You still define RPO and RTO (recovery targets).

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Backup plan** | The policy: a set of rules |
| **Backup rule** | Schedule + window + vault + lifecycle + copy actions |
| **Backup vault** | A container where recovery points are stored and protected |
| **Recovery point** | One backup of one resource at one moment |
| **Backup job / restore job / copy job** | The running operations |
| **Resource assignment (selection)** | Which resources a plan covers, by ARN or tags, using an IAM role |
| **Lifecycle** | When to move a recovery point to cold storage and when to delete it |
| **Cold storage** | Cheaper tier for recovery points kept at least 90 days (for supported resources) |
| **PITR** (point-in-time recovery) | Restore to any second inside a window, using continuous backups |
| **RPO** (Recovery Point Objective) | How much data you can afford to lose, measured in time |
| **RTO** (Recovery Time Objective) | How long you can afford to be down |
| **Vault Lock** | Write-once-read-many (WORM) protection on a vault |
| **Governance vs Compliance mode** | Governance can be removed by people with permission; Compliance cannot after the grace period |
| **Logically air-gapped vault** | Special vault, encrypted with AWS-owned keys, shareable for recovery with another account |
| **Backup policy (Organizations)** | A policy pushed from the management account to all member accounts. See [007 Accounts and Organizations](../../01-aws-fundamentals/007-accounts-and-organizations/README.md) |
| **Opt-in** | Some services must be enabled in AWS Backup settings before they are backed up |

---

## 🟢 Level 1 - Beginner: the basics

### How AWS Backup works under the hood

AWS Backup sits on top of the services. It does not copy bytes from your database itself. Instead:

1. At the scheduled time, AWS Backup **asks the service to take a backup** (for EBS, it asks for a snapshot; for DynamoDB, it triggers a backup; for RDS, a DB snapshot).
2. The service creates the backup. AWS Backup records it as a **recovery point** inside the vault you chose.
3. Backups are **incremental** where the service supports it, so only changed blocks are stored after the first full copy.
4. At the lifecycle time, AWS Backup **moves** (to cold) or **deletes** the recovery point.
5. If a **copy action** exists, it starts a **copy job** to another vault, maybe in another Region or account.
6. A **restore** asks the service to create a new resource from the recovery point. It does not overwrite the original. You get a new volume, new table, new DB instance.

```mermaid
flowchart LR
    T["Tag: backup=daily"] --> PL["Backup plan<br/>rule: 02:00 daily, keep 35 days"]
    PL --> J["Backup job"]
    J --> EBS["EBS volume"]
    J --> RDS["RDS database"]
    J --> DDB["DynamoDB table"]
    J --> V["Backup vault<br/>(us-east-1)"]
    V -->|"copy job"| V2["Vault in another Region<br/>or account"]
```

Why this design? Each service already knows how to snapshot itself safely and consistently. AWS Backup adds the missing "management layer" (schedules, retention, copies, locking, reporting) on top, so you manage everything the same way.

### Two timing windows you must know

| Window | Meaning | Default |
|---|---|---|
| **Start within** | How long after the scheduled time the job may wait to start (if resources are busy) | 1 hour |
| **Complete within** | Total time allowed to finish, or the job is marked expired | 7 days |

### Which services are covered?

The list grows, and it includes (check the current feature availability page): Amazon EBS, EC2, S3, EFS, FSx, RDS, Aurora, DynamoDB, DocumentDB, Neptune, Redshift, Storage Gateway, Timestream, CloudFormation stacks, VMware workloads on-premises, and more. Not every service supports every feature (for example cross-account copy, continuous backup, or cold storage).

### Cost basics for beginners

You pay mainly for **backup storage per GB-month** (different price per service and for warm vs cold), plus **restore** charges for some services, **cross-Region data transfer**, and fees on some features. There is no charge to create a plan or a vault. See the pricing page.

### First hands-on: back up one DynamoDB table (or an EBS volume) with a plan

**Cost:** A tiny table backed up once costs a fraction of a cent. Region: **us-east-1** (assumed for all examples).

We use an on-demand DynamoDB table because it needs no servers. If you prefer, use a small EBS volume instead.

**Step 0: create a tiny table** (see [055 DynamoDB](../055-dynamodb/README.md) for details)

```bash
aws dynamodb create-table \
    --table-name demo-backup-table \
    --attribute-definitions AttributeName=id,AttributeType=S \
    --key-schema AttributeName=id,KeyType=HASH \
    --billing-mode PAY_PER_REQUEST \
    --tags Key=backup,Value=daily \
    --region us-east-1

aws dynamodb put-item --table-name demo-backup-table \
    --item '{"id":{"S":"1"},"name":{"S":"Alice"}}'
```

**Step 1 (Console): create a vault**

1. Open **Console, AWS Backup, Backup vaults, Create backup vault**.
2. Name `demo-vault`. Encryption key: the AWS managed key for Backup (aws/backup) is fine for a lab.
3. Create.

**Step 2: create a plan**

1. **Backup plans, Create backup plan, Build a new plan**.
2. Plan name `demo-plan`. Rule name `daily`.
3. Backup vault: `demo-vault`. Frequency: **Daily**. Start within 1 hour, complete within 3 hours.
4. Retention: **Delete after 7 days**.
5. Create plan.

**Step 3: assign resources**

1. In the plan, **Assign resources**. Name `by-tag`. IAM role: **Default role** (AWS Backup creates `AWSBackupDefaultServiceRole`).
2. Resource selection: **Include specific resource types**, choose **DynamoDB**, or **Tags**: key `backup`, value `daily`.
3. Assign.

**Step 4: do not wait until tomorrow, run an on-demand backup**

1. **Protected resources**, or **Backup vaults, demo-vault, Create on-demand backup**.
2. Resource type **DynamoDB**, table `demo-backup-table`, **Create on-demand backup now**, retention 7 days, role default.

**Same on-demand backup with the CLI:**

```bash
aws backup create-backup-vault --backup-vault-name demo-vault

aws backup start-backup-job \
    --backup-vault-name demo-vault \
    --resource-arn arn:aws:dynamodb:us-east-1:123456789012:table/demo-backup-table \
    --iam-role-arn arn:aws:iam::123456789012:role/service-role/AWSBackupDefaultServiceRole \
    --lifecycle DeleteAfterDays=7

aws backup list-backup-jobs --by-resource-type DynamoDB
```

✅ You should see a job go from `CREATED` to `RUNNING` to `COMPLETED`, and a **recovery point** appear in `demo-vault`.

**Step 5: restore it into a new table**

Console: **Backup vaults, demo-vault, select the recovery point, Restore**. Give a new table name `demo-backup-restored`.

✅ You should see a restore job `COMPLETED`, and `aws dynamodb scan --table-name demo-backup-restored` shows Alice.

**What just happened?**

1. AWS Backup asked DynamoDB for a backup and recorded it as a recovery point.
2. Restore created a **new** table from it. The original stayed untouched.
3. You used an IAM role so AWS Backup, not you, had permission to act on the table.

> 🔎 **Common first errors**
> - `Insufficient privileges to perform this action` or job `FAILED` with an access message: the IAM role lacks backup permissions on that service. Use the default role, or attach `AWSBackupServiceRolePolicyForBackup`.
> - Resource not protected: the tag key or value does not match exactly (tags are case sensitive).
> - Job `EXPIRED`: it could not start or finish within the windows. Widen the windows, or check that the resource is not mid-maintenance.

---

## 🟡 Level 2 - Practitioner: using it for real

### Anatomy of a backup rule

| Setting | Meaning | Guidance |
|---|---|---|
| **Schedule** | Frequency, or a cron expression | Match your RPO. Daily is common. Hourly for important data |
| **Start / complete window** | Timing windows | Nightly start 02:00 is fine, set completion generously |
| **Target vault** | Where recovery points land | Different vaults for different retention and lock rules |
| **Lifecycle** | Move to cold after N days, delete after M days | Cold must be at least 90 days before delete, check support |
| **Continuous backup (PITR)** | Restore to any second in the last up to 35 days | Turn on for databases where minutes of loss hurt |
| **Copy to another vault** | Region and account | Needed for DR and ransomware defense |
| **Recovery point tags** | Tags added to recovery points | Helps cost allocation |
| **Indexing** (for S3 and EBS) | Search backup contents | Optional |

### A backup plan as JSON

You can create plans from a file. This is realistic and uses documented fields:

```json
{
  "BackupPlanName": "prod-daily-35d",
  "Rules": [
    {
      "RuleName": "daily-0200",
      "TargetBackupVaultName": "prod-vault",
      "ScheduleExpression": "cron(0 2 * * ? *)",
      "StartWindowMinutes": 60,
      "CompletionWindowMinutes": 360,
      "Lifecycle": { "DeleteAfterDays": 35 },
      "CopyActions": [
        {
          "DestinationBackupVaultArn": "arn:aws:backup:us-west-2:123456789012:backup-vault:prod-vault-dr",
          "Lifecycle": { "DeleteAfterDays": 35 }
        }
      ]
    }
  ]
}
```

```bash
aws backup create-backup-plan --backup-plan file://plan.json
```

It prints a `BackupPlanId`. Then assign resources by tag. The `file://selection.json` looks like this:

```json
{
  "SelectionName": "tag-backup-prod",
  "IamRoleArn": "arn:aws:iam::123456789012:role/service-role/AWSBackupDefaultServiceRole",
  "ListOfTags": [
    { "ConditionType": "STRINGEQUALS", "ConditionKey": "backup", "ConditionValue": "prod" }
  ]
}
```

```bash
aws backup create-backup-selection \
    --backup-plan-id <plan-id> \
    --backup-selection file://selection.json
```

The destination vault in another Region must exist first. Tag strategy is covered in [011 Tags, ARNs and naming](../../01-aws-fundamentals/011-tags-arns-and-naming/README.md).

### Scenario 1: tier your resources with tags

Create three plans and use a tag `backup-tier`:

| Tag value | Rule | Retention | Copy |
|---|---|---|---|
| `gold` | Hourly continuous + daily | 35 days | Cross-Region and cross-account |
| `silver` | Daily | 30 days | Cross-Region |
| `bronze` | Weekly | 4 weeks | None |

Dev teams just add a tag when they create a resource. Nobody files a ticket. A **tag policy** in AWS Organizations helps keep values clean.

### Scenario 2: protect against a compromised account

Attackers with admin access delete backups first. Defense:

1. Create a vault **in a separate, tightly controlled backup account**.
2. Add a copy action from workload accounts into that vault (cross-account copy).
3. Apply **Vault Lock in compliance mode** with minimum retention 30 days.
4. Use a **vault access policy** that denies `DeleteRecoveryPoint` for everyone except a break-glass role (governance mode only).

Cross-account copy needs AWS Organizations and a setting enabled in the management account. See [007](../../01-aws-fundamentals/007-accounts-and-organizations/README.md) and [019 Cross-account access](../../02-iam-and-identity/019-cross-account-access/README.md).

### Vault Lock in detail

```bash
aws backup put-backup-vault-lock-configuration \
    --backup-vault-name prod-vault \
    --min-retention-days 7 \
    --max-retention-days 365 \
    --changeable-for-days 3
```

- Without `--changeable-for-days` the lock is in **governance mode**: users with the right IAM permission can still change or remove it.
- With `--changeable-for-days` (minimum 3) it enters a **cooling-off** period, then becomes **compliance mode**: nobody, not even AWS Support or the root user, can delete the vault or shorten retention. Test in a sandbox first, because mistakes are permanent.

### Scenario 3: Organizations-wide backup policy

In the management account, create a **backup policy** that says "every account in OU Production gets plan X with tag Y". Member accounts cannot weaken it. It also creates the vault and role automatically. This gives you backup coverage without visiting each account.

### Restore testing and reporting

- **Restore testing plans** periodically restore a random (or specific) recovery point to a temporary resource, run a validation window (your own checks, for example via Lambda and EventBridge), then delete it. It proves backups are usable, and gives you a restore time measurement (a real-world RTO).
- **Audit Manager and Backup reports** list jobs, coverage and compliance. Use frameworks to answer "are all production RDS instances backed up daily?"
- **Backup Audit Manager frameworks** check controls such as minimum frequency and retention.

### Integrations

| Service | How |
|---|---|
| **KMS** | Vault encryption. Recovery points keep the original resource's encryption for some services. Copies across accounts need key sharing. See [047 S3 security and encryption](../047-s3-security-and-encryption/README.md) for keys |
| **EventBridge / SNS** | Notifications for job failure: `BACKUP_JOB_FAILED`, `COPY_JOB_FAILED`, `RESTORE_JOB_COMPLETED` |
| **CloudWatch** | Metrics for jobs and alarms on failures |
| **CloudTrail** | Records who changed plans, vaults, restores |
| **CloudFormation / Terraform** | Define plans as code |
| **EBS, RDS, DynamoDB** | Core protected resources: [037 EBS volumes](../../04-compute/037-ebs-volumes/README.md), [038 EBS snapshots](../../04-compute/038-ebs-snapshots/README.md), [053 RDS](../053-rds/README.md), [055 DynamoDB](../055-dynamodb/README.md) |

Example EventBridge pattern for failures:

```json
{
  "source": ["aws.backup"],
  "detail-type": ["Backup Job State Change"],
  "detail": { "state": ["FAILED", "EXPIRED"] }
}
```

### Pricing model basics

| Item | How billed |
|---|---|
| **Warm backup storage** | Per GB-month, rate depends on the service (EBS, RDS, EFS and so on differ) |
| **Cold storage** | Cheaper per GB-month; minimum 90 days retention, supported for specific resource types |
| **Restore** | Per GB restored for some services (for example EFS, S3), free for others |
| **Cross-Region copy** | Data transfer out plus storage in the destination |
| **Continuous backup** | Storage of the continuous change log for the retention period |
| **Restore testing** | Per test, plus the temporary resource's cost |
| **Vault Lock, plans, vaults** | No extra charge |

Check [aws.amazon.com/backup/pricing](https://aws.amazon.com/backup/pricing/) for exact rates. EBS snapshots made by AWS Backup are billed on the Backup page rates and count as backup storage.

### Monitoring and troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Resource not backed up | Service not opted in under **Settings, Service opt-in** | Enable the service |
| Job `FAILED`: access denied | Role missing permissions or KMS key policy blocks | Fix role and key policy |
| Cross-account copy fails | Destination vault policy missing, or key not shared | Add vault access policy allowing the source account, share the KMS key |
| Job `EXPIRED` | Start window too short or resource busy | Increase windows |
| Cost climbing | Retention too long, copies in many Regions, forgotten manual recovery points | Review lifecycle, list recovery points by age |
| Cannot delete a recovery point | Vault Lock retention not reached | Wait, or (governance mode) use an authorized role |
| Cannot restore to a different AZ | Wrong parameters | Use the restore metadata and set the AZ/subnet explicitly |

Useful commands:

```bash
aws backup list-backup-jobs --by-state FAILED --by-created-after 2026-12-01T00:00:00Z
aws backup list-recovery-points-by-backup-vault --backup-vault-name prod-vault
aws backup describe-recovery-point --backup-vault-name prod-vault --recovery-point-arn <arn>
```

---

## 🔴 Level 3 - Architect: designing with it

### Start from RPO and RTO

| Requirement | Meaning | Backup design |
|---|---|---|
| RPO 24 hours | Lose up to a day | Daily backup |
| RPO 15 minutes | Lose up to 15 minutes | Continuous backup (PITR), or Multi-AZ plus frequent snapshots |
| RTO 4 hours | Back online in 4 hours | Backup and restore may fit, test the restore time |
| RTO 5 minutes | Almost no downtime | Backups are not enough; you need replication or active-active (global tables, Aurora global database) |

Backups protect against **data loss and corruption**. High availability (Multi-AZ) protects against **infrastructure failure**. They are different tools. A Multi-AZ database happily replicates a bad `DELETE` to its standby in milliseconds.

### The four DR strategies and where Backup fits

| Strategy | RTO | RPO | Cost | AWS Backup role |
|---|---|---|---|---|
| **Backup and restore** | Hours | Hours | Lowest | Main tool |
| **Pilot light** | Tens of minutes | Minutes | Low | Provides data copies in the DR Region |
| **Warm standby** | Minutes | Seconds-minutes | Medium | Safety net against corruption |
| **Multi-site active/active** | Near zero | Near zero | Highest | Still needed for logical errors and ransomware |

Even active-active needs backups, because replication copies mistakes.

### Design patterns

1. **Central backup account.** Workload accounts push copies to a dedicated backup account with a locked vault. The backup account has very few human users.
2. **Tag-driven tiers** (gold/silver/bronze), enforced with Organizations backup policies and tag policies.
3. **Dual copy.** Local vault for fast restores (same Region) and remote vault (another Region) for disaster.
4. **Logically air-gapped vault** for ransomware recovery. Recovery points can be shared to a clean recovery account to restore even if the original account is lost.
5. **Test and prove.** Restore testing plans plus Audit Manager frameworks produce evidence for compliance.

### Trade-off table: backup approaches

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **AWS Backup** | Central, cross-service, lock, reports, Organizations integration | Per-service feature gaps, extra storage cost | Many services, compliance needs |
| **Native snapshots (EBS, RDS automated backups)** | Simple, no extra service | Scattered, hard to audit, no unified lock | One service, small team |
| **Custom scripts (Lambda, cron)** | Total control | You maintain them, fail silently | Almost never |
| **Third-party backup tool** | Multi-cloud, app-aware features | License cost, integration effort | Hybrid estates or special apps |
| **Replication only** | Fast failover | Copies corruption and deletes | Never alone |

### Immutability: Vault Lock vs alternatives

| Option | Strength | Notes |
|---|---|---|
| Vault access policy (deny delete) | Medium | Can be edited by admins with permission |
| Vault Lock governance | Medium-high | Removable by permitted users |
| Vault Lock compliance | Very high | Cannot be undone after cooling-off. Wrong settings can lock you in to costs |
| Logically air-gapped vault | Very high | Isolated, shareable for recovery. Check supported resources |
| Separate account + SCP deny | High | Use [016 Permissions boundaries and SCPs](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md) to stop deletes in the organization |

### HA and the SLA mindset

- AWS Backup is a regional service. During a Region outage, you restore from the **copy in another Region**. Keep vaults, KMS keys and IAM roles ready there.
- Pre-create the destination vault and keys in the DR Region. A restore cannot start without them.
- Document and automate the restore runbook (Step Functions or Systems Manager runbook) and practice it.
- Check the SLA page for the current service commitments.

### Security and IAM

- Separate roles: one for **backup** (`AWSBackupServiceRolePolicyForBackup`), one for **restore** (`AWSBackupServiceRolePolicyForRestores`), and a very restricted human role to delete.
- Use **customer managed KMS keys** for production vaults so you control who can decrypt. Grant the AWS Backup role use of the key.
- Deny `backup:DeleteBackupVault`, `backup:DeleteRecoveryPoint`, `backup:PutBackupVaultAccessPolicy` and lock changes for everyone except break-glass roles using an SCP.
- For cross-account copy, the destination vault policy must name the source account or Organization. Example concept: allow `backup:CopyIntoBackupVault` from `aws:PrincipalOrgID`.
- Turn on CloudTrail data and management event logging, and alarm on lock or vault changes.

### Networking

Backups run inside the services' own infrastructure; you generally do not route backup traffic through your VPC. Cross-Region copy uses the AWS backbone and incurs data transfer charges. For VMware on-premises, a Backup gateway appliance in your network sends data to AWS (egress via public or VPC endpoint, see [030](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)).

### Cost levers

| Lever | Effect |
|---|---|
| Right-size retention (do you need 7 years of dev data?) | Biggest saver |
| Cold storage for long retention (90 days minimum) | Lower per-GB price for supported services |
| Avoid copying everything to many Regions | Cuts transfer and storage |
| Lower frequency for non-critical data | Fewer recovery points |
| Exclude temp volumes and scratch tables | Do not back up what you can rebuild |
| Tag recovery points for cost allocation | Visibility |
| Clean up orphaned manual recovery points | Often forgotten, bills forever |
| Use incremental, not frequent full | Automatic for most services |

### Quotas and limits (check the current docs)

- Number of backup plans and vaults per account per Region, rules per plan, and selections per plan are limited. Defaults are generous but finite.
- Concurrent copy jobs are limited per destination Region and per resource.
- Maximum continuous backup (PITR) retention is 35 days.
- Cold storage minimum is 90 days from the move, for supported resource types.
- Request increases in **Service Quotas**. See [010](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md).

### When NOT to use it

- You only have one EBS volume and no audit need: lifecycle manager (Data Lifecycle Manager) for EBS snapshots is simpler.
- A service already offers better native PITR that you must tune deeply (some RDS engine features).
- You need application-consistent backups of complex apps beyond what the service gives (use app-aware tools).
- Backup is not an archive or a data lake. For long-term access, use S3 lifecycle, see [046 S3 lifecycle and versioning](../046-s3-lifecycle-and-versioning/README.md).

### Alternatives and other clouds

| Need | AWS | Google Cloud | Azure |
|---|---|---|---|
| Central backup service | AWS Backup | Backup and DR Service | Azure Backup |
| Immutable vaults | Vault Lock | Backup vault with enforced retention (bunker-style) | Immutable vaults |
| EBS-only lifecycle | Data Lifecycle Manager | Snapshot schedules | Backup policies for managed disks |

### Anti-patterns

- Same-account, same-Region backups only. One bad actor or one Region event erases everything.
- Never testing a restore.
- Backing up everything with 10-year retention "to be safe".
- Compliance-mode Vault Lock set in production without a sandbox test.
- Relying on Multi-AZ as a backup.
- Forgetting KMS key policies in the DR Region.
- No alarms on failed jobs. Silent failure is the classic outage.

---

## 🌍 Real-world example

**An online retailer** runs 40 EC2 and EBS volumes, 3 RDS PostgreSQL databases, 12 DynamoDB tables and one EFS file system in a production account. Requirements: RPO 15 minutes for the order database, RPO 24 hours for everything else, 35 days retention, survive loss of the production account, and pass an annual audit.

**Design**

- Tag `backup-tier=gold` on the order database, `silver` on the rest of production.
- **Gold plan:** continuous backup (PITR, 35 days) plus a daily rule. Daily copy to a vault in us-west-2 and into a separate **backup account** vault with compliance Vault Lock (min 35 days).
- **Silver plan:** daily at 02:00, 35 days, copy to the backup account.
- An Organizations backup policy enforces both plans so no one can switch them off.
- A **restore testing plan** restores one RDS snapshot and one DynamoDB table monthly, validates row counts with a Lambda, and publishes results.
- EventBridge sends failed jobs to a Slack channel via SNS.

```mermaid
flowchart LR
    subgraph PROD["Production account us-east-1"]
        R["RDS, DynamoDB, EBS, EFS<br/>tagged gold / silver"] --> V1["Local vault"]
    end
    V1 -->|"copy"| V2["Vault us-west-2"]
    V1 -->|"copy"| V3["Backup account vault<br/>Compliance Vault Lock"]
    V3 --> RT["Monthly restore test"]
```

**Numbers:** 6 TB total protected. Incremental daily change is about 2 percent (120 GB). After the first full backup the storage grows modestly, but with 35 retention days and three copies the backup storage bill is roughly three times a single copy. The team accepts that for the safety, and drops dev data from the plan to save 30 percent.

**Reasoning:** gold data has a tight RPO, so continuous backup. The locked copy in another account answers the "account compromised" risk. Restore testing gives a measured RTO (RDS restore took 41 minutes), which becomes the number in the DR plan.

---

## 🧹 Clean up

Recovery points must be deleted before the vault can be deleted. In the lab:

```bash
# list recovery points in the vault
aws backup list-recovery-points-by-backup-vault --backup-vault-name demo-vault

# delete each recovery point (use the ARN from the list)
aws backup delete-recovery-point \
    --backup-vault-name demo-vault \
    --recovery-point-arn <recovery-point-arn>

# delete the vault and the plan
aws backup delete-backup-vault --backup-vault-name demo-vault
aws backup delete-backup-selection --backup-plan-id <plan-id> --selection-id <selection-id>
aws backup delete-backup-plan --backup-plan-id <plan-id>

# delete lab tables
aws dynamodb delete-table --table-name demo-backup-table
aws dynamodb delete-table --table-name demo-backup-restored
```

If you used EBS or RDS, also delete the restored resources. Do not apply compliance Vault Lock to lab vaults, because you will not be able to remove them.

---

## ⚠️ Common mistakes

1. **Assuming Multi-AZ equals backup.**
2. **Not testing restores.** A backup you have never restored is a hope.
3. **Keeping all backups in the same account and Region.**
4. **Forgetting to share the KMS key** for cross-account copies.
5. **Tag typos.** `Backup=Daily` does not match `backup=daily`.
6. **Opening Vault Lock in compliance mode too early.**
7. **Not opting in a service** under Settings.
8. **Ignoring failed job alerts.**
9. **Backing up scratch data** and paying for it for years.
10. **Assuming restore overwrites the original.** It always creates a new resource.

---

## ✅ Check yourself

**Beginner**

1. What is a backup plan, and what is a recovery point?
2. Does a restore overwrite your existing database?
3. How can a resource join a backup plan automatically?

<details><summary>Answers</summary>

1. A plan is the policy made of rules (schedule, retention, copies). A recovery point is one stored backup of one resource at one moment, held in a vault.
2. No. It creates a new resource (new volume, table or DB instance).
3. Assign by tag. Any resource with the matching tag is picked up by the selection.
</details>

**Architect**

4. Your RPO is 5 minutes and the account must survive an attacker with admin rights. What do you design?
5. Why are backups still needed with Aurora global database or DynamoDB global tables?

<details><summary>Answers</summary>

4. Continuous backup (PITR) where supported plus a replica or frequent snapshot strategy, and a copy action into a separate backup account whose vault has compliance Vault Lock and an SCP denying deletion. Keys and roles in the DR Region. Test restores.
5. Replication copies bad writes and deletions to every replica. Backups give a point in the past to go back to.
</details>

---

## 🎤 Interview questions

1. **What is the difference between a backup and high availability?**
<details><summary>Answer</summary>HA keeps the service running through infrastructure failure by keeping a live copy. Backups keep history so you can recover from deletion, corruption and ransomware. You need both.</details>

2. **How would you defend backups against ransomware?**
<details><summary>Answer</summary>Cross-account copies to a locked-down backup account, Vault Lock (compliance), logically air-gapped vault, SCPs denying deletes, separate KMS keys, alarms and tested restore runbooks.</details>

3. **What does Vault Lock compliance mode guarantee?**
<details><summary>Answer</summary>After the cooling-off period, nobody including root can delete recovery points before retention ends or remove the lock. It is designed for regulations such as WORM requirements.</details>

4. **How do you measure RTO realistically?**
<details><summary>Answer</summary>Run restore tests (restore testing plans) and time them, including the application reconnect and validation steps.</details>

5. **How can you enforce backups across 200 accounts?**
<details><summary>Answer</summary>Organizations backup policies from the management account (or delegated admin), tag policies for consistency, and Audit Manager frameworks to report compliance.</details>

---

## 📚 Official docs

- [What is AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)
- [Backup plans and rules](https://docs.aws.amazon.com/aws-backup/latest/devguide/about-backup-plans.html)
- [AWS Backup Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html)
- [AWS Backup pricing](https://aws.amazon.com/backup/pricing/)
- [AWS CLI: backup](https://docs.aws.amazon.com/cli/latest/reference/backup/index.html)

(Check features per service on the "Feature availability by resource" page before designing.)

---

## 🔗 Related topics

- Previous: [050 DataSync and Transfer Family](../050-datasync-and-transfer-family/README.md)
- Next: [052 Choosing a database](../052-choosing-a-database/README.md)
- Related: [038 EBS snapshots](../../04-compute/038-ebs-snapshots/README.md), [053 RDS](../053-rds/README.md), [055 DynamoDB](../055-dynamodb/README.md), [007 Accounts and Organizations](../../01-aws-fundamentals/007-accounts-and-organizations/README.md)
