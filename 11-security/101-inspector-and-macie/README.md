# 101. Inspector and Macie

> Inspector scans your servers, container images and Lambda functions for known software vulnerabilities. Macie scans your S3 buckets for sensitive data like names, card numbers and keys.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** Both have a free trial (Inspector 15 days, Macie 30 days at the time of writing); then usage-based. Roughly $0-$3 for a short lab if you disable them after (check the pricing pages)

---

## 🧠 In plain English (real-world analogy)

Imagine you own an **apartment building**.

- **Inspector is the building inspector** who walks every flat looking for known defects: "this lock model was recalled", "this wiring is from a batch with a known fire risk". He checks **the building itself** (software with known flaws).
- **Macie is the privacy auditor** who opens the **storage lockers** (S3 buckets) and looks for things that should be handled carefully: passports, bank cards, medical records. She checks **what you store**, and whether the locker door is wide open.

| Building | AWS |
|---|---|
| Recalled lock model | A **CVE** (Common Vulnerabilities and Exposures: a public ID for a known software flaw) |
| Inspector's report | **Inspector finding** with a score |
| Storage lockers | **S3 buckets** |
| Passports in a locker | **Sensitive data** such as PII (personally identifiable information) |
| Privacy auditor's report | **Macie finding** |

> 💡 **Where the analogy breaks:** an inspector visits once in a while. Inspector scans **continuously**: it rescans when a new CVE is published or when you change a resource, without you asking.

---

## 🤔 Why does this exist?

- **New vulnerabilities appear daily** (thousands of CVEs a month). No team can track them manually across hundreds of servers and images.
- **Old images and forgotten servers** keep running with flaws long after the fix exists.
- **Data sprawl:** developers copy production data into test buckets, logs capture emails and tokens, and nobody remembers where the sensitive data is.
- **Rules like GDPR, HIPAA and PCI** require you to know where regulated data lives.
- **Fix the right things first:** a long list of 5,000 findings is useless without ranking.

---

## ⚡ In one minute

- **Amazon Inspector** = automated **vulnerability management**. Scans **EC2 instances, ECR container images, and Lambda functions** (code and dependencies). Continuous, no manual scan jobs.
- It outputs findings with an **Inspector score** (adjusted for your environment, such as whether the resource is reachable from the internet) and info like **EPSS** (a public estimate of how likely a flaw is to be exploited).
- **Amazon Macie** = **sensitive-data discovery for S3**. It also reports on bucket security posture (public, unencrypted, shared).
- Both integrate with **Security Hub** and **EventBridge**, and both support **AWS Organizations** with a delegated administrator.
- Both are **Regional** and **pay per use** after a free trial.
- They **find**; they do not **fix or block**.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **CVE** | A public ID for a known vulnerability, for example CVE-2024-12345 |
| **CVSS** | A 0-10 severity score for a CVE |
| **EPSS** | Estimated probability that a CVE is exploited in the wild |
| **SBOM** (software bill of materials) | A list of all packages inside a piece of software |
| **SSM Agent** | AWS Systems Manager agent on an instance; Inspector uses it to read the installed package list |
| **Agent-based vs agentless scan** | Agent-based reads packages through SSM Agent. Agentless (hybrid mode) reads EBS snapshots of the volumes |
| **Package vulnerability / code vulnerability / network reachability** | Types of Inspector finding |
| **Suppression rule** | Hide findings you have accepted |
| **PII** | Personally identifiable information (name, email, national ID...) |
| **Managed data identifier** | A built-in Macie detector (credit card number, AWS secret key, passport number...) |
| **Custom data identifier** | Your own regular-expression detector (for example employee ID `EMP-\d{6}`) |
| **Sensitive data discovery job** | A Macie scan you run on chosen buckets |
| **Automated sensitive data discovery** | Macie continuously samples objects across all your buckets |
| **Policy finding / sensitive data finding** | Macie alerts about bucket settings vs about data inside objects |

---

## 🟢 Level 1 - Beginner: the basics

### How Inspector works

```mermaid
flowchart LR
    EC2["EC2 instances<br/>(SSM Agent or agentless)"] --> INS["Inspector"]
    ECR["ECR images"] --> INS
    LAM["Lambda functions + layers"] --> INS
    CVE["CVE database<br/>(updated constantly)"] --> INS
    INS --> F["Findings + score"]
    F --> SH["Security Hub / EventBridge"]
```

Steps behind the scenes:

1. **Inventory:** Inspector learns what software is installed (package names and versions) on each resource.
2. **Match:** it compares that list against its database of vulnerabilities. If `openssl 3.0.2` has a known flaw fixed in `3.0.7`, that is a finding.
3. **Score:** the base CVSS score is adjusted. Is the resource reachable from the internet? Is the flaw exploitable? This is the **Inspector score**.
4. **Continuous:** a new CVE is published tomorrow? Inspector re-matches your existing inventory automatically. A new image is pushed to ECR? It is scanned on push. A new Lambda version is deployed? Scanned too.

### What each target needs

| Target | How scanned | Requirement |
|---|---|---|
| **EC2** | Agent-based: SSM Agent reads packages. Agentless: Inspector reads EBS snapshots | Instance managed by Systems Manager (role with `AmazonSSMManagedInstanceCore`) for agent-based |
| **ECR images** | On push and continuously while in the repo | Basic or enhanced scanning must be set to **enhanced** (Inspector-powered) |
| **Lambda functions** | Standard scanning (dependencies) and optional **code scanning** (insecure code such as injection and hardcoded secrets) | Function must have been invoked or updated recently (scanned within a rolling window) |
| **Code repositories** (newer) | Scans source code in connected repositories | Check the current docs for supported providers |

### How Macie works

Macie uses **pattern matching and machine learning** to read the **content** of objects in S3 (text, JSON, CSV, parquet, PDF, Office files, compressed archives) and find sensitive data. It also checks **bucket-level facts** (public access, encryption, replication outside the organization).

```mermaid
flowchart LR
    S3["S3 buckets"] --> M["Macie"]
    DI["Managed + custom<br/>data identifiers"] --> M
    M --> P["Policy findings<br/>(bucket is public etc.)"]
    M --> SD["Sensitive data findings<br/>(object has card numbers)"]
    SD --> RES["Discovery results in S3<br/>(report)"]
    P --> SH["Security Hub / EventBridge"]
    SD --> SH
```

Macie does not copy your data. It reads objects, records **where** the sensitive data is (object key and line or cell location) and **what type**, but **does not store the sensitive values** themselves in the findings by default (you can retrieve a limited set of samples if you configure it).

### First hands-on: enable both and read a finding

**Cost:** free trials; disable at the end. **Region:** us-east-1. Do this in a sandbox account, preferably with at least one EC2 instance (managed by SSM) and one small test bucket.

**Console steps (Inspector)**
1. Open **Amazon Inspector**, choose **Get started**, then **Enable Inspector**.
2. Check scan types: EC2, ECR, Lambda. Open **Findings** after a few minutes. If you have nothing running, the list is empty, and that is fine.

**CLI (Inspector)**
```bash
aws inspector2 enable --resource-types EC2 ECR LAMBDA --region us-east-1
aws inspector2 batch-get-account-status --region us-east-1
aws inspector2 list-findings --max-results 5 --region us-east-1
```

✅ **You should see:** account status with each resource type `ENABLED`, and later findings such as `CVE-2023-xxxx - openssl` with a severity like `HIGH`.

**Console steps (Macie)**
1. Open **Amazon Macie**, **Get started**, **Enable Macie**.
2. Make a test file with fake data (never real data!), for example `fake.csv` with a line `John Doe,4111111111111111` (a well-known test card number) and upload it to `my-bucket-123`.
3. Choose **Jobs**, **Create job**, select `my-bucket-123`, scope **One-time job**, managed data identifiers **Recommended**, and run.

**CLI (Macie)**
```bash
aws macie2 enable-macie --region us-east-1
aws macie2 create-classification-job --region us-east-1 \
  --name test-job --job-type ONE_TIME \
  --s3-job-definition '{"bucketDefinitions":[{"accountId":"123456789012","buckets":["my-bucket-123"]}]}'
aws macie2 list-findings --region us-east-1
```

✅ **You should see:** after the job completes (minutes), a sensitive data finding like `SensitiveData:S3Object/Financial` for the credit card number, with severity Medium or High.

**What just happened?** Macie opened the object, found a pattern that passes a credit card checksum, and recorded the type and location. Inspector built a package inventory and compared it against its CVE database.

---

## 🟡 Level 2 - Practitioner: using it for real

### Inspector in more detail

**Finding types**

| Type | Meaning | Typical fix |
|---|---|---|
| **Package vulnerability** | An installed package or dependency has a CVE | Patch or upgrade; rebuild image |
| **Code vulnerability** | Lambda code issue (injection, weak crypto, hardcoded secret) | Change the code |
| **Network reachability** | An EC2 port is reachable from the internet through security groups, route tables and gateways | Tighten security groups |

**Understanding the score.** Inspector shows the original CVSS score and a **Inspector score** adjusted for context. Also shown: whether a **fix is available**, whether the CVE is in the **CISA KEV** list (known exploited vulnerabilities), and EPSS. Triage order that works: exploited in the wild first, then internet-reachable and high score, then fix available, then the rest.

**Container images.**
- Set ECR registry scanning to **enhanced** scanning. Inspector scans images when pushed and **rescans continuously** for new CVEs for a configurable period (lifetime of the image in the repo or 30 or 180 days).
- Inspector also reports images **in use** (running on ECS or EKS), so you can ignore flaws in images no longer deployed.
- Add a **CI/CD scan** step with the Inspector scan plugin or the SBOM generator, to fail a build before the image is pushed. See [Deploy to ECS and EKS](../../09-cicd/087-deploy-to-ecs-and-eks/README.md).

**Agentless EC2 scanning.** In **hybrid mode**, instances without SSM Agent are scanned by snapshotting their volumes (you never install anything). Good for legacy servers. Note: it scans on a periodic schedule (not instant like agent-based).

**Suppression and filtering.**
```bash
aws inspector2 create-filter --name accept-dev-low --action SUPPRESS --region us-east-1 \
  --filter-criteria '{"severity":[{"comparison":"EQUALS","value":"LOW"}],"resourceTags":[{"comparison":"EQUALS","key":"env","value":"dev"}]}'
```

**SBOM export.** Inspector can export a software bill of materials in CycloneDX or SPDX formats to S3, for audit and supply-chain reviews.

### Macie in more detail

**Two ways to scan**

| Mode | What | Cost style | Choose when |
|---|---|---|---|
| **Automated sensitive data discovery** | Samples objects across ALL buckets daily and gives a heat map of risk | Per GB of data monitored and sampled; cheaper broad view | First pass and ongoing monitoring |
| **Targeted discovery jobs** | Full scan of selected buckets or objects (one-time or scheduled) | Per GB inspected | Deep dive on high-risk buckets, compliance evidence |

**Bucket posture (policy findings):** `Policy:IAMUser/S3BucketPublic`, `S3BucketEncryptionDisabled`, `S3BucketSharedExternally`, `S3BlockPublicAccessDisabled`, and so on. Macie keeps an inventory of all buckets with these flags.

**Custom data identifier** example (employee IDs):
```bash
aws macie2 create-custom-data-identifier --region us-east-1 \
  --name employee-id --regex 'EMP-[0-9]{6}' \
  --keywords employee staff --maximum-match-distance 50
```

**Allow lists** ignore known test data (specific text or regex) so jobs stop flagging it.

### Realistic scenarios

**Scenario 1: patch Tuesday for EC2.** Inspector flags `CVE-2024-xxxx` in `libcurl` on 30 instances. You use **Systems Manager Patch Manager** to patch the fleet, tag-targeted, in a maintenance window. Next scan: findings close automatically (status `CLOSED`). No manual closing.

**Scenario 2: logs with secrets.** Macie finds `SensitiveData:S3Object/Credentials` in an application-log bucket (a developer logged an AWS secret key). Actions: rotate the key immediately ([Access keys](../../02-iam-and-identity/018-access-keys-and-best-practices/README.md)), fix the logging code, delete or redact the objects, and add a Macie job on that bucket weekly.

**Scenario 3: route findings to the right team.** EventBridge rule on `Inspector2 Finding` with severity `CRITICAL` and a package-vulnerability type triggers a Lambda that creates a ticket assigned from the resource's `team` tag.

```bash
aws events put-rule --name inspector-critical --region us-east-1 \
  --event-pattern '{"source":["aws.inspector2"],"detail-type":["Inspector2 Finding"],"detail":{"severity":["CRITICAL"],"status":["ACTIVE"]}}'
```

### Integrations

| With | How |
|---|---|
| **Security Hub** | Both send findings automatically ([GuardDuty and Security Hub](../100-guardduty-and-security-hub/README.md)) |
| **EventBridge** | Event per finding for automation |
| **Systems Manager** | SSM Agent feeds inventory; Patch Manager fixes |
| **ECR / ECS / EKS** | Image scanning and "image in use" mapping |
| **Organizations** | Delegated admin, auto-enable for new accounts |
| **KMS** | Macie result reports must be encrypted with a KMS key you own ([KMS](../096-kms/README.md)) |
| **S3** | Macie inventory and results in S3; see [S3 security and encryption](../../05-storage-and-databases/047-s3-security-and-encryption/README.md) |

### Pricing model

- **Inspector:** per **EC2 instance scanned per month**, per **container image initial scan and rescans**, per **Lambda function per month** (code scanning priced separately). 15-day free trial. Price scales with the number of resources, not with the number of findings.
- **Macie:** a small fee for the **bucket inventory and posture** per bucket, plus per-GB for **sensitive data inspection** (jobs and automated discovery). Large buckets with tens of TB can be expensive to fully scan. Free trial for 30 days.
- Levers: scope jobs to specific prefixes and object types; use automated discovery rather than scanning everything; skip huge media buckets (videos, images) with object-criteria filters or exclusions; delete stale ECR images; scan only images in production repos with lifecycle policies.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| EC2 instance shows "Unmanaged EC2 instance" | No SSM Agent or no instance profile | Install agent, attach role with `AmazonSSMManagedInstanceCore`, or use hybrid agentless |
| ECR images not scanned | Registry still on basic scanning | Switch to enhanced scanning |
| Lambda not scanned | Function not invoked or updated recently, or unsupported runtime | Check supported runtimes and activity |
| Macie job "Complete" with no findings | No sensitive data, or objects of unsupported type or too large, or encryption with a key Macie cannot use | Check job statistics: classifiable vs unclassifiable objects |
| Macie `AccessDenied` on objects | Bucket policy or KMS key policy blocks the Macie service-linked role | Allow it in the policy |
| Too many findings | Dev/test noise | Filters and suppression rules; fix by environment tags |

---

## 🔴 Level 3 - Architect: designing with it

### Vulnerability management as a pipeline

```mermaid
flowchart LR
    DEV["Build: SBOM + CI scan"] --> ECR["ECR (enhanced scanning)"]
    ECR --> RUN["ECS / EKS / Lambda / EC2"]
    RUN --> INS["Inspector: continuous"]
    INS --> SH["Security Hub (central)"]
    SH --> EB["EventBridge"]
    EB --> TKT["Ticket with owner + SLA"]
    TKT --> FIX["Patch / rebuild / redeploy"]
    FIX --> INS
```

The principle: **shift left** (catch it in CI), **continuous** (new CVEs hit old images), **prioritise by exploitability**, **close the loop** (findings auto-close when fixed).

### Data protection design with Macie

- **Know your data classes** (public, internal, confidential, regulated) and map them to buckets and tags.
- Use Macie to **verify** the design: a "public" bucket should have zero sensitive findings.
- Multi-account: central security account (delegated admin) runs jobs across member accounts; results land in a central, encrypted bucket with Object Lock.
- **Remediation:** EventBridge triggers a Lambda that applies Block Public Access, moves the object to a quarantine bucket with restricted access, or tags it.
- Data residency: Macie is Regional, and jobs run in the bucket's Region. Results stay in the Region you choose for the discovery results bucket.

### Design options

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Inspector (native)** | Zero-agent options, continuous, AWS-integrated, auto-close | Only AWS compute types (plus some code repos) | AWS workloads on EC2, ECR, Lambda |
| **Third-party scanner** (Trivy, Snyk, Prisma, Qualys, Tenable) | Multi-cloud, on-prem, IaC and licence scanning | Licence cost, integration effort | Hybrid and multi-cloud |
| **Open source in CI** (Trivy, Grype) | Free, fast shift-left | No continuous rescan of deployed assets | Pair with Inspector |
| **Macie** | Native S3 discovery, managed identifiers | S3 only; per-GB cost on large data | S3-heavy data lakes |
| **Third-party DSPM** | Covers many data stores (RDS, Snowflake, SaaS) | Cost, access to data | Data estates beyond S3 |
| **Manual regex scripts** | Cheap | Fragile, no ML or checksums, no maintenance | Almost never |

### Security and IAM

- **Least privilege for admins:** security staff get `inspector2:*` and `macie2:*` on the security account only; developers get read of their own findings (use tag-based access where supported).
- **SCP** protecting against `inspector2:Disable` and `macie2:DisableMacie` in member accounts.
- **Macie service-linked role** needs access to the buckets; if you use SSE-KMS, the key policy must allow the role to decrypt, otherwise objects are "unclassifiable".
- Treat **Macie results as sensitive**: they say where regulated data lives. Encrypt and restrict.
- Inspector's agentless scan reads snapshots with its own mechanism; EBS snapshot permissions are not shared outside AWS.

### HA, DR and SLA

- Both are Regional managed services, so enable them in every active Region. Findings are not automatically copied across Regions; use Security Hub aggregation.
- Because they are **detective** services, an outage does not stop your workloads, but you lose visibility. Keep Security Hub and exports to S3 for record keeping.
- For DR, store exports (SBOMs, Macie reports) in a bucket with cross-Region replication.

### Limits and quotas (check current values)

| Item | Note |
|---|---|
| Inspector EC2 scan trigger | Continuous for agent-based; agentless at intervals (about every 24 hours) |
| Inspector ECR rescan duration | Configurable (for example 30 or 180 days, or lifetime) |
| Macie job object size limits | Per-object size limits exist by file type (very large files are partially sampled or skipped) |
| Macie custom data identifiers | Limited per account (a few hundred) |
| Macie sample retrieval | Limited samples per finding |

### Cost levers

- **Inspector:** deactivate scanning in accounts with no workloads; clean up unused ECR images; keep dev accounts on the same coverage but accept suppression of low findings; avoid scanning ephemeral instances you cannot patch (rebuild the image instead).
- **Macie:** scope by prefix, object age and size; use automated discovery as the broad layer; exclude media/archive buckets; run recurring jobs only on buckets that change; watch the **Usage** page for per-bucket cost.
- Use a **budget alert** on both services ([Budgets and Alerts](../../12-cost-management/105-budgets-and-alerts/README.md)).

### When NOT to use

- **Inspector** will not find zero-day or misconfiguration issues; it does not replace [GuardDuty](../100-guardduty-and-security-hub/README.md), [Config](../../10-observability/093-aws-config/README.md) or penetration tests. It does not scan on-prem servers or non-AWS clouds.
- **Macie** will not scan RDS, DynamoDB or EBS. If your sensitive data is in databases, you need another approach. Do not run Macie on petabytes of video or backup blobs.
- Neither fixes anything; you need a process.

### Alternatives and equivalents

| Cloud | Vulnerability scanning | Sensitive data discovery |
|---|---|---|
| **Google Cloud** | Artifact Analysis, Security Command Center vulnerability assessment, Container Threat Detection | Sensitive Data Protection (formerly Cloud DLP) |
| **Azure** | Microsoft Defender for Cloud (vulnerability assessment, Defender for Containers) | Microsoft Purview |
| **Neutral** | Trivy, Grype, Snyk, Qualys, Tenable, Wiz | BigID, Varonis, Cyera |

### Anti-patterns

- Enabling and never **triaging**; findings rot into a 10,000-item backlog.
- Scanning only in production and not in CI.
- Treating all CVSS 9+ findings as equal; **ignore reachability and exploitability** and burn out the team.
- Running Macie on every bucket in full, every week.
- Storing Macie results unencrypted in a shared bucket.
- Patching long-lived servers by hand instead of **rebuilding immutable images**.

---

## 🌍 Real-world example

**Story:** a health-tech company ran 120 EC2 instances, 40 ECS services and 85 Lambda functions across 6 accounts, plus 300 S3 buckets. An auditor asked: "Show me where patient data lives and prove critical vulnerabilities are fixed within 14 days."

**Setup:**
1. Inspector enabled organization-wide (delegated admin), enhanced ECR scanning, hybrid agentless for 25 legacy instances.
2. Macie automated discovery across all buckets, plus targeted jobs on 12 buckets flagged "likely sensitive".
3. All findings to Security Hub; EventBridge sends Critical and exploited-in-the-wild findings to the ticket system with a 14-day SLA and the owning team from tags.

```mermaid
flowchart LR
    ORG["6 accounts"] --> INS["Inspector"]
    ORG --> MAC["Macie"]
    INS --> SH["Security Hub"]
    MAC --> SH
    SH --> EB["EventBridge"]
    EB --> T["Tickets with SLA + owner"]
```

**Result:** the first scan found 1,900 findings; after filtering to internet-reachable and exploited CVEs, about 60 needed action in week one. Macie found patient identifiers in 2 unexpected buckets (a data-science scratch bucket and a log bucket) which were cleaned up and secured. Monthly cost was roughly a few hundred dollars (dominated by Macie jobs on the large buckets), and the Macie scope tuning later cut that by about 40%. Reasoning: broad cheap discovery first, deep scans only where the risk is.

---

## 🧹 Clean up

```bash
aws inspector2 disable --resource-types EC2 ECR LAMBDA --region us-east-1
aws macie2 disable-macie --region us-east-1
aws events remove-targets --rule inspector-critical --ids 1 --region us-east-1
aws events delete-rule --name inspector-critical --region us-east-1
aws s3 rm s3://my-bucket-123/fake.csv
```
Also delete test buckets, instances and any discovery-results bucket you created.

---

## ⚠️ Common mistakes

1. Enabling and **not assigning owners** to findings.
2. Expecting EC2 scans without **SSM Agent** or hybrid mode.
3. Leaving ECR on **basic** scanning.
4. Scanning **huge media buckets** with Macie and getting a big bill.
5. Putting **real sensitive data** in a lab bucket.
6. Not letting Macie decrypt **KMS-encrypted** objects.
7. Prioritising by **CVSS alone**.
8. Thinking Inspector covers **misconfigurations** or runtime threats.
9. Forgetting these are **Regional**.

---

## ✅ Check yourself

**Beginner**

1. What does Inspector scan?
2. What does Macie scan?
3. Do these services fix problems automatically?

<details><summary>Answers</summary>

1. EC2 instances, ECR container images and Lambda functions (plus code in newer options).
2. Content and security settings of S3 buckets.
3. No. They report findings. You (or your automation) must patch, rebuild or secure.
</details>

**Architect**

4. How would you prioritise 5,000 Inspector findings?
5. How can you cut Macie cost on a 2 PB data lake?

<details><summary>Answers</summary>

4. Exploited in the wild (CISA KEV) and high EPSS first, then internet-reachable resources, high Inspector score, and fix available; suppress dev and accepted risks; assign owners by tags.
5. Use automated sampling for broad coverage; run targeted jobs only on prefixes likely to hold sensitive data and on new or changed objects; exclude media and binary formats; monitor the Usage page.
</details>

---

## 🎤 Interview questions

<details><summary>1. How does Inspector find new vulnerabilities in already-running servers?</summary>

It keeps an inventory of installed packages and re-evaluates it against the vulnerability database whenever a new CVE is added, so existing resources get new findings without a manual scan.
</details>

<details><summary>2. Agent-based vs agentless EC2 scanning?</summary>

Agent-based uses SSM Agent for near-real-time inventory. Agentless reads EBS snapshots on a schedule, needs no agent, and suits legacy or locked-down servers.
</details>

<details><summary>3. What does a Macie policy finding tell you vs a sensitive data finding?</summary>

Policy findings describe bucket security settings (public, unencrypted, shared). Sensitive data findings describe what was found inside objects.
</details>

<details><summary>4. How do you stop vulnerable images reaching production?</summary>

Scan in CI (fail on critical), use ECR enhanced scanning, admission policies on EKS, and block deployment of images with unresolved critical findings.
</details>

<details><summary>5. Why can Macie report "unclassifiable" objects?</summary>

Unsupported file type, object too large, or encrypted with a KMS key the Macie role cannot use.
</details>

---

## 📚 Official docs

- [What is Amazon Inspector](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html)
- [Amazon Inspector pricing](https://aws.amazon.com/inspector/pricing/)
- [What is Amazon Macie](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html)
- [Amazon Macie pricing](https://aws.amazon.com/macie/pricing/)
- [AWS CLI `inspector2`](https://docs.aws.amazon.com/cli/latest/reference/inspector2/index.html)
- [AWS CLI `macie2`](https://docs.aws.amazon.com/cli/latest/reference/macie2/index.html)

---

## 🔗 Related topics

- Previous: [100. GuardDuty and Security Hub](../100-guardduty-and-security-hub/README.md)
- Next: [102. Network Firewall](../102-network-firewall/README.md)
- Related: [S3 Security and Encryption](../../05-storage-and-databases/047-s3-security-and-encryption/README.md), [KMS](../096-kms/README.md), [Deploy to ECS and EKS](../../09-cicd/087-deploy-to-ecs-and-eks/README.md), [AWS Config](../../10-observability/093-aws-config/README.md)
