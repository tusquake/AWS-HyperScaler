# 009. Shared Responsibility Model

> AWS secures the cloud itself (buildings, hardware, core software). You secure what you put in the cloud (data, access, configuration). Knowing the line stops most security mistakes.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~35 min | **Cost to practice:** Free (the lab only reads settings and uses AWS Artifact, which has no charge for reports)

## 🧠 In plain English (real-world analogy)

Think of **renting an apartment in a big building**.

- The **landlord** owns the building: walls, roof, elevators, the main door, fire alarms, the water pipes to your unit.
- **You** control your flat: whether you lock your door, who you give a key to, what you keep inside, and whether you leave the window open.
- If a thief walks in because **you left the door unlocked**, that is not the landlord's fault. If the roof collapses, it is not yours.
- If you rent a **furnished** apartment, the landlord also looks after the furniture. If you rent an **empty** one, you look after more.

| Analogy | AWS term |
|---|---|
| Building, roof, main door | AWS data centers, hardware, network, hypervisor |
| Your door lock and keys | IAM users, roles, passwords, MFA |
| What you keep inside | Your data |
| Window left open | A public S3 bucket, an open security group |
| Furnished vs empty flat | Managed service (RDS) vs self-managed (database on EC2) |
| Rental agreement | AWS Customer Agreement and service terms |
| Building inspection report | AWS compliance reports in AWS Artifact |

**Where the analogy breaks:** in a building, you can see the door. In the cloud, "doors" are settings on thousands of resources, and a single wrong checkbox can expose a million records. Also, the line moves **depending on the service**, which a normal lease does not.

## 🤔 Why does this exist?

- Cloud is a partnership. Neither side can see or control everything, so **someone must be named** for each job.
- Without a clear line, people assume "AWS handles security" and leave things open. Most cloud breaches come from **customer configuration**, not from AWS hardware failing.
- Auditors need to know **who is responsible** for a control (encryption, patching, physical access) to approve a system.
- It helps you choose services: the more managed the service, the less you carry.
- It clarifies legal duties like privacy laws, where you remain the **data controller** even if AWS stores the data.

## ⚡ In one minute

- AWS = security **of** the cloud. You = security **in** the cloud.
- AWS covers: physical data centers, power, cooling, hardware, the network backbone, the virtualization layer, and the managed service software it runs.
- You cover: your data, who can access it (IAM), how you configure services, encryption choices, network rules, your own code, and the guest operating system on EC2.
- The line **moves with the service type**: EC2 (you patch the OS), RDS (AWS patches the engine, you manage users and data), Lambda (AWS manages the runtime, you manage code and permissions), S3 (AWS runs storage, you set access and encryption).
- Some duties are **shared** (patching, configuration, awareness and training).
- AWS gives you **tools** (IAM, KMS, GuardDuty, Config, Security Hub) and **proof** (compliance reports in Artifact), but you must turn them on and use them.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Security **of** the cloud | What AWS protects: facilities, hardware, global network, core software |
| Security **in** the cloud | What you protect: data, identities, configs, guest OS, apps |
| Shared controls | Duties where both sides play a part, such as patching |
| Inherited controls | Controls you get from AWS automatically (physical security) |
| Customer-specific controls | Controls only you can do (your IAM rules) |
| Hypervisor | Software that lets many virtual servers share one machine. AWS uses the Nitro system |
| Guest OS | The operating system you install in your own virtual server |
| Data classification | Labelling data by sensitivity (public, internal, secret) |
| Compliance | Following a standard or law (SOC 2, ISO 27001, PCI DSS, HIPAA) |
| AWS Artifact | A free portal with AWS audit reports and agreements |
| Encryption at rest / in transit | Scrambling data when stored / while it moves |
| Misconfiguration | A setting that is wrong or too open |
| Attack surface | All the ways someone could try to get in |

## 🟢 Level 1 - Beginner: the basics

### The two halves

```mermaid
flowchart TD
    subgraph CUST["Customer: security IN the cloud"]
        D["Your data"]
        I["Identity and access (IAM)"]
        C["Service configuration"]
        N["Network rules (security groups)"]
        E["Encryption choices"]
        G["Guest OS and your code"]
    end
    subgraph AWSX["AWS: security OF the cloud"]
        S["Managed service software"]
        H["Hypervisor and virtualization"]
        HW["Hardware and storage"]
        NW["Global network"]
        F["Data centers, power, guards"]
    end
    CUST --- AWSX
```

How to remember it: **AWS guards the building. You guard what is in your rooms.**

### The responsibility depends on the service type

The more AWS manages, the less you do. Think of three tiers:

| Tier | Example services | AWS manages | You manage |
|---|---|---|---|
| **Infrastructure** (IaaS) | EC2, EBS, VPC | Hardware, hypervisor, network | Guest OS patches, firewall (security groups), apps, data, IAM |
| **Container / managed platform** | RDS, ECS on Fargate, EKS (control plane), Elastic Beanstalk | Hardware, OS, engine or platform patches, control plane | Data, access control, config, network rules, app code, container images |
| **Abstracted / serverless** | S3, DynamoDB, Lambda, SQS | Nearly everything below your data and code | Data, IAM and bucket/resource policies, encryption settings, code |

Even in the most managed tier, **data and access are always yours**.

### Examples: who patches what?

| Task | EC2 | RDS | Lambda | S3 |
|---|---|---|---|---|
| Replace broken hardware | AWS | AWS | AWS | AWS |
| Patch the host / hypervisor | AWS | AWS | AWS | AWS |
| Patch the guest OS | **You** | AWS | AWS | n/a |
| Patch the database engine | **You** (if self-installed) | AWS (you schedule the window) | n/a | n/a |
| Update the language runtime | **You** | n/a | Mostly AWS (you must upgrade deprecated runtimes) | n/a |
| Control who can read data | **You** | **You** | **You** | **You** |
| Choose to encrypt | **You** | **You** | **You** | **You** (S3 encrypts new objects by default; you choose the key type) |
| Back up data | **You** | Shared (AWS offers backups; you configure them) | n/a | **You** (versioning, replication) |

### First hands-on: read AWS's side and check your side

**Cost:** Free. Region: `us-east-1` (Artifact is global).

**Part A - Console: see AWS's proof**

1. Search the Console for **AWS Artifact**.
2. Open **Reports**. Browse for "SOC 2" or "ISO 27001". You may need to accept a short confidentiality agreement before downloading.
3. This is the evidence for the "of the cloud" half. Auditors use these to show AWS controls.

**Part B - CLI: check your side**

```bash
# 1. Is any bucket public? Check the account-wide S3 Block Public Access setting
aws s3control get-public-access-block --account-id 123456789012

# 2. Does the root user have MFA? (summary counts; look at AccountMFAEnabled)
aws iam get-account-summary --query "SummaryMap.AccountMFAEnabled"

# 3. Any security group open to the world on SSH?
aws ec2 describe-security-groups \
  --filters "Name=ip-permission.from-port,Values=22" "Name=ip-permission.cidr,Values=0.0.0.0/0" \
  --query "SecurityGroups[].[GroupId,GroupName]" --output table
```

✅ **You should see:** a block of four `true` values for Block Public Access (new accounts have it on), `1` for MFA once you enabled it, and an empty table if no group exposes SSH to the world.

If Block Public Access is missing, you may see `NoSuchPublicAccessBlockConfiguration`. That means it was never set on the account. Create it in the S3 Console under **Block Public Access settings for this account**.

**What just happened?** You checked three classic "customer side" items: data exposure, identity protection and network rules. None of these are AWS's job to fix for you.

## 🟡 Level 2 - Practitioner: using it for real

### How AWS keeps its side (the theory)

Knowing what AWS does helps you trust it, and also shows what it will **not** do:

- **Physical:** data centers have layered access control, cameras, guards and no public signage. Disks are destroyed according to standards (NIST 800-88) when retired. You cannot visit; auditors use reports.
- **Hardware and virtualization:** the **Nitro System** moves virtualization into dedicated hardware and has no operator access to customer memory on EC2. That protects instances from the host.
- **Isolation:** your VPC and data are separated from other customers by software and hardware controls.
- **Network:** traffic between AWS data centers and Regions is encrypted at the physical layer where it leaves AWS-controlled facilities (check the current whitepaper for wording).
- **Operations:** AWS patches managed services, monitors them and responds to incidents. You get status through the AWS Health Dashboard.

What AWS does **not** do: read your data, fix your IAM mistakes, tell you your bucket is public unless you enable tools, or decide your compliance level.

### Controls: inherited, shared, customer-specific

| Type | Meaning | Example |
|---|---|---|
| Inherited | Fully AWS. You rely on it | Physical access, environmental controls |
| Shared | Both have a part | Patch management (AWS patches infrastructure; you patch guest OS and apps); configuration management; awareness and training |
| Customer-specific | Fully you | Data classification, encryption key policy, application logging, user access reviews |

### Mini scenario 1: a public bucket

A developer turns off Block Public Access and adds a bucket policy with `"Principal": "*"`. Customer data leaks.

- Whose fault? **Customer.** The service worked as configured.
- AWS's help: S3 now blocks public access by default, shows warnings and offers **IAM Access Analyzer** findings. These only help if somebody reads them.
- Fixes: re-enable Block Public Access at account level, enforce it with an SCP, use Access Analyzer and AWS Config rule `s3-bucket-public-read-prohibited`.

See [../../05-storage-and-databases/047-s3-security-and-encryption/README.md](../../05-storage-and-databases/047-s3-security-and-encryption/README.md).

### Mini scenario 2: an unpatched EC2 web server

A server runs an old OS with a known flaw. An attacker gets in.

- Guest OS patching is **yours**.
- Tools: **Systems Manager Patch Manager** schedules patches. **Amazon Inspector** scans EC2 instances, container images in ECR and Lambda functions for known vulnerabilities. Prefer replacing instances from a freshly built AMI over patching in place.
- Reduce the load: use a managed service (Fargate, Lambda, RDS) so AWS owns more of the stack.

### Mini scenario 3: a leaked access key

A key is pushed to a public repo. Within minutes bots find it.

- **Yours:** you created the key and exposed it. AWS may notice and notify you, and can attach a quarantine policy to some leaked keys, but that is a courtesy.
- Do: deactivate the key, review CloudTrail for activity, rotate, and move to roles. See [../../02-iam-and-identity/018-access-keys-and-best-practices/README.md](../../02-iam-and-identity/018-access-keys-and-best-practices/README.md).

### Security services that help you carry your half

| Need | Service | What it does |
|---|---|---|
| Who did what | CloudTrail | Logs API activity |
| Is my config compliant | AWS Config | Tracks resource settings and rules |
| Threats | GuardDuty | Detects suspicious behavior from logs and traffic |
| Central findings | Security Hub | Collects and scores findings from many tools |
| Vulnerabilities | Inspector | Scans EC2, ECR images and Lambda |
| Sensitive data in S3 | Macie | Finds personal data |
| Keys | KMS | Create and control encryption keys |
| Secrets | Secrets Manager / Parameter Store | Hold passwords and API keys |
| Web attacks | WAF and Shield | Filter requests, protect from DDoS |
| External access | IAM Access Analyzer | Finds resources shared outside your zone of trust |
| Proof | Artifact | AWS audit reports and agreements |

These are tools. **Turning them on is your job.**

### Responsibility in common compliance cases

| Requirement | AWS provides | You must do |
|---|---|---|
| PCI DSS | A PCI-compliant infrastructure and attestation | Build a compliant app, scope your cardholder data, use the right services |
| HIPAA | A BAA (business associate addendum) and HIPAA-eligible services | Sign the BAA, use only eligible services, encrypt, control access |
| GDPR | Data processing terms and Region choice | Decide where data lives, handle subject requests, protect personal data |
| SOC 2 | Reports for AWS's controls | Prove your own controls, referencing AWS's report for inherited ones |

AWS being compliant does **not** make your application compliant.

### Troubleshooting a "whose problem is this" question

| Situation | Ask | Likely owner |
|---|---|---|
| Service endpoint is down in a Region | Check AWS Health Dashboard | AWS |
| Instance cannot be reached | Security group, route, NACL, OS firewall | You |
| Data exposed publicly | Bucket policy, ACLs, public access block, IAM | You |
| Slow disk or network | Instance type limits, volume IOPS | Usually you (sizing); AWS if Health shows an event |
| Managed DB failed over | AWS handled it; app must reconnect and retry | Shared |
| Lambda runtime deprecated | AWS announces; you must upgrade the function | You |
| AccessDenied error | Policy | You |

## 🔴 Level 3 - Architect: designing with it

### Design principle: choose the service tier on purpose

Every time you pick a service, you also pick **how much security work you keep**. A good architect writes this down.

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Self-managed (software on EC2) | Full control, any version, custom setup | You patch, back up, harden, monitor, scale | You need a feature managed services lack |
| Managed (RDS, ElastiCache, OpenSearch Service) | AWS patches and backs up; faster ops | Less control, upgrade windows, limited extensions | Default for databases and caches |
| Serverless (Lambda, DynamoDB, S3, Fargate) | Smallest customer surface; scales; pay per use | Limits, vendor shape, cold starts, cost at scale | Event-driven and variable workloads |
| Dedicated or isolated (Dedicated Hosts, Nitro Enclaves, CloudHSM) | Strong isolation, compliance fit | Cost, operational effort | Regulatory or licensing needs |

### Layered defense for the customer half

1. **Identity first:** MFA, SSO, least privilege, no long-lived keys, SCPs as guardrails. See [../../02-iam-and-identity/012-iam-fundamentals/README.md](../../02-iam-and-identity/012-iam-fundamentals/README.md).
2. **Data:** classify, encrypt with KMS (customer-managed keys when you need key control and audit), restrict access, back up, version.
3. **Network:** private subnets, security groups, VPC endpoints, WAF in front of public apps.
4. **Compute:** immutable AMIs, patch pipeline, Inspector, minimal images, IMDSv2 only.
5. **Detection:** CloudTrail org trail, GuardDuty, Config, Security Hub in a delegated security account.
6. **Response:** runbooks, isolation steps, forensics account, practiced drills.

```mermaid
flowchart LR
    ID["Identity"] --> DA["Data"]
    DA --> NET["Network"]
    NET --> CMP["Compute"]
    CMP --> DET["Detection"]
    DET --> RSP["Response"]
```

### Multi-account design makes the line visible

Use separate accounts for prod, dev, logging and security, joined in an Organization (see [../007-accounts-and-organizations/README.md](../007-accounts-and-organizations/README.md)). Benefits:

- A breach in one account has a small **blast radius**.
- SCPs enforce rules even if an admin makes a mistake.
- Logs go to a **log archive account** that workload admins cannot edit.
- Auditors see a clean boundary of what is in scope.

### HA, DR and the shared model

- AWS provides **Regions and AZs** (the building blocks). **You** must design across them. A single-AZ app is your design decision, not an AWS failure, if that AZ is lost.
- AWS publishes SLAs for services, usually with a **service credit** remedy. It does not cover your downtime from a bad design. Read each service SLA for its monthly uptime percentage and the architecture it assumes.
- Backups and restores are yours to schedule and **test**. See [../../05-storage-and-databases/051-aws-backup/README.md](../../05-storage-and-databases/051-aws-backup/README.md).

### Limits and legal edges

- Customer data stays in the Region you choose unless you move or replicate it. AWS does not move your content out of the Region for its own purposes (see the Data Privacy FAQ).
- AWS may request access to your content only as the law requires, or with your support request; check the current terms.
- You may run **security testing** on many of your own resources without prior approval, within the AWS policy for penetration testing. Some activities (DDoS simulation, DNS zone walking against AWS-owned hosts) have rules. Read the policy first.
- Report abuse or vulnerabilities through AWS's security reporting channel, not public posts.

### Cost levers

- Moving a duty to AWS (managed service) usually raises the unit price but lowers labor and risk.
- Detection services (GuardDuty, Macie, Inspector, Config) are billed by usage. Start with the most valuable, and use free trials to size them.
- KMS keys, CloudTrail data events and Config recorders all add cost; scope them with intent.

### When NOT to rely on the model blindly

- "AWS is compliant, so we are" is false. You still must pass your own audit.
- Do not assume defaults are safe for **your** data. Newer defaults (S3 blocking public access, ACLs disabled, default encryption on S3, IMDSv2 on new launch templates in some cases) are good, but older resources and custom configs may differ.
- Do not trust a default security group or default VPC for production.

### Alternatives and equivalents

| Idea | AWS | Google Cloud | Azure |
|---|---|---|---|
| Name of the model | Shared Responsibility Model | Shared responsibility / shared fate | Shared responsibility |
| Audit reports portal | AWS Artifact | Compliance Reports Manager | Service Trust Portal |
| Central findings | Security Hub | Security Command Center | Microsoft Defender for Cloud |
| Threat detection | GuardDuty | Security Command Center threat detection | Defender for Cloud |
| Config compliance | AWS Config | Organization Policy / Cloud Asset Inventory | Azure Policy |

Google Cloud uses the phrase "shared fate" for its own extra help, like secure blueprints. The base idea is the same.

### Anti-patterns

- "The cloud is secure by default, we need no security team."
- Treating security group `0.0.0.0/0` on SSH, RDP or databases as "temporary".
- Running a database on EC2 and never patching it, when RDS would have done it.
- Putting secrets in user data, code or AMIs.
- Sharing the root user among team members.
- Not enabling CloudTrail or log retention, then being unable to investigate.
- Using one account for everything, so one mistake touches everything.

## 🌍 Real-world example

A clinic app stores patient notes. The team wonders what they must do to be "HIPAA ready" on AWS.

**What AWS gives:** a signed BAA, HIPAA-eligible services (S3, RDS, Lambda...), physical and infrastructure controls, and audit reports in Artifact.

**What the team must do:**

| Area | Decision | Reason |
|---|---|---|
| Services | Use only eligible services listed by AWS | Others are out of scope |
| Data at rest | S3 SSE-KMS with a customer-managed key; RDS encryption on | Key control and audit |
| Data in transit | TLS on every hop; enforce `aws:SecureTransport` in bucket policy | Prevent plaintext |
| Access | Identity Center, MFA, least privilege roles, no keys | Limit who can see notes |
| Logging | Org CloudTrail to a locked log account; S3 access logs | Prove who read data |
| Detection | GuardDuty, Macie on the bucket, Config rules | Catch leaks early |
| Backup | AWS Backup with cross-Region copy, restore test each quarter | Recover from mistakes |

```mermaid
flowchart LR
    APP["Clinic app (private subnets)"] --> RDS["RDS (encrypted)"]
    APP --> S3["S3 notes (KMS key)"]
    S3 --> MAC["Macie scans"]
    ALL["All accounts"] --> CT["CloudTrail to log account"]
    ALL --> GD["GuardDuty to security account"]
```

**Result:** at audit time the team shows AWS's SOC and HIPAA reports for inherited controls, then their own evidence (IAM reviews, encryption config, logs, restore test) for customer controls. The line is clear and the audit is smooth.

## 🧹 Clean up

Nothing was created. If you changed account settings (for example turned on Block Public Access), keep them on. If you downloaded Artifact reports, store them according to the confidentiality terms you accepted and delete local copies when done.

## ⚠️ Common mistakes

- Believing "AWS secures everything".
- Thinking a managed service removes **all** your duties. Data and access stay yours.
- Skipping MFA on the root and admin users.
- Leaving a security group open to the internet for convenience.
- Not enabling logs and detection, then having no evidence.
- Assuming encryption is automatic for every service and every key policy.
- Missing runtime or engine end-of-support notices and running unsupported versions.
- Confusing AWS compliance reports with your own certification.

## ✅ Check yourself

**Beginner**

1. In one sentence, what does AWS secure, and what do you secure?
2. For EC2, who patches the guest operating system? For RDS?
3. Who is responsible if a public S3 bucket leaks data?

**Architect**

4. How does choosing Fargate or Lambda over EC2 change your responsibility?
5. How do you prove compliance to an auditor for a workload on AWS?

<details>
<summary>Answers</summary>

1. AWS secures the cloud (facilities, hardware, virtualization, managed service software). You secure what you put in the cloud (data, identity, configuration, guest OS, code).
2. EC2: you. RDS: AWS patches the OS and engine on a schedule; you pick the window, versions and manage database users.
3. You. Access settings and bucket policy are customer configuration.
4. AWS takes over host and often runtime or container host patching, reducing your patching work. You still own code, dependencies, IAM, data and network rules.
5. Use AWS Artifact reports for inherited controls and your own evidence (IAM reviews, config rules, logs, encryption settings, test results) for the controls that are yours or shared.
</details>

## 🎤 Interview questions

1. **Explain the shared responsibility model.**
   <details><summary>Answer</summary>AWS is responsible for security of the cloud (physical, hardware, network, virtualization, managed service software). Customers are responsible for security in the cloud (data, IAM, configuration, guest OS, applications). The split depends on the service type.</details>

2. **How does the model differ between EC2 and Lambda?**
   <details><summary>Answer</summary>With EC2 you manage guest OS, patches, firewall and software. With Lambda AWS manages the OS and runtime infrastructure; you manage code, dependencies, permissions and event sources.</details>

3. **Name inherited, shared and customer-specific controls with an example each.**
   <details><summary>Answer</summary>Inherited: physical security. Shared: patch management or configuration management. Customer-specific: data classification, IAM access reviews.</details>

4. **A customer says "AWS is SOC 2 certified, so we do not need an audit". Respond.**
   <details><summary>Answer</summary>AWS's report covers AWS's controls only. Your application, IAM, data handling and configuration are in your scope and need your own evidence.</details>

5. **What tools help you keep your side of the line?**
   <details><summary>Answer</summary>IAM and Identity Center, KMS, CloudTrail, Config, GuardDuty, Security Hub, Inspector, Macie, Access Analyzer, WAF and Shield, backup tools, and SCPs through Organizations.</details>

## 📚 Official docs

- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [Security pillar of the Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [What is AWS Artifact?](https://docs.aws.amazon.com/artifact/latest/ug/what-is-aws-artifact.html)
- [AWS Security Best Practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS Penetration Testing policy](https://aws.amazon.com/security/penetration-testing/)

## 🔗 Related topics

- Previous: [008. Billing and cost basics](../008-billing-and-cost-basics/README.md)
- Next: [010. Service quotas and limits](../010-service-quotas-and-limits/README.md)
- Related: [007. Accounts and Organizations](../007-accounts-and-organizations/README.md)
- Related: [012. IAM fundamentals](../../02-iam-and-identity/012-iam-fundamentals/README.md)
- Related: [047. S3 security and encryption](../../05-storage-and-databases/047-s3-security-and-encryption/README.md)
- Related: [020. Access Analyzer and least privilege](../../02-iam-and-identity/020-access-analyzer-and-least-privilege/README.md)
