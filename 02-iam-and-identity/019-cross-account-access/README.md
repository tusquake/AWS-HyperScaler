# 019. Cross-Account Access

> How one AWS account safely lets people or services from another account use its resources, using role assumption, resource-based policies, Organizations conditions and sharing tools.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** Free if you have two accounts (IAM, STS and S3 bucket policies cost nothing; a tiny S3 object costs a fraction of a cent)

## 🧠 In plain English (real-world analogy)

Two **companies** share a **business park**. Company A has a locked storage room. Company B's staff sometimes need something from it.

There are two ways to let them in:

1. **Visitor badge (role).** Company A prints a "visitor" badge that opens only the storage room. A says on a list: "Company B's receptionist may pick up this badge." B's staff walk over, get the badge, and while wearing it they are **Company A's visitor**, not B's employee. The badge expires.
2. **Standing instruction at the door (resource policy).** Company A tells the door guard: "Let the person with this exact name from Company B open this door." B's staff keep their own ID and walk in as themselves.

Either way, **both companies must agree**: A must say yes, and B must let its own staff go and ask.

| Analogy | AWS term |
|---|---|
| The two companies | Two AWS accounts |
| Company A's storage room | A resource (S3 bucket, KMS key, queue) in the trusting account |
| The visitor badge | IAM role in the trusting account |
| The list of who can pick up the badge | Role trust policy |
| Company B letting its staff go ask | Identity policy allowing `sts:AssumeRole` |
| Standing instruction at the door | Resource-based policy |
| Code word to prove it is the right visitor | External ID |

**Where the analogy breaks:** AWS has a third option, the **business park manager** (AWS Organizations and Resource Access Manager). With it, A can say "any company in this park may enter", with no per-company list.

## 🤔 Why does this exist?

- Good AWS design uses **many accounts**: prod, dev, security, logging, per team. They must still work together.
- Central teams (security, networking, shared tools) need to reach **into** workload accounts.
- **Third parties** (a monitoring vendor, a managed service provider) need limited access, without a shared password.
- Data must be **shared** (a data lake in one account, analysts in another) without copying it everywhere.
- Each account is a strong **security boundary** by default. Nothing crosses it unless both sides explicitly allow. That is safe, but too strict to use, so controlled ways to cross are needed.

## ⚡ In one minute

- By default, one account **cannot** touch another account's resources. An account is a hard boundary.
- Three main ways to cross: **(1) assume a role** in the other account, **(2) a resource-based policy** that names the outside principal, **(3) resource sharing** (AWS RAM, or service-specific sharing like AMI, snapshot, Transit Gateway).
- **Cross-account needs two yeses:** the **trusting** account (owns the resource) and the **trusted** account (owns the caller) must both allow it.
- A role gives the caller a **new identity** (they lose their own permissions during the session). A resource policy lets them **keep their own identity**.
- Use **external IDs** for third parties to stop the **confused deputy** problem.
- Inside an Organization, use `aws:PrincipalOrgID` so you need not list every account.
- Not every service supports resource policies. Roles work for everything.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Trusting account | The account that owns the resource and grants access |
| Trusted account | The account whose users or roles are allowed in |
| Trust policy | The policy on a role that lists who may assume it |
| Resource-based policy | A policy attached to a resource (bucket, key, queue...) with a `Principal` |
| AssumeRole | API to get temporary credentials for a role |
| External ID | A secret label the third party must present when assuming a role |
| Confused deputy | A trusted party tricked into using its access for the wrong customer |
| AWS Organizations | Service that groups accounts under one parent |
| `aws:PrincipalOrgID` | Condition key: the caller's Organization ID |
| `aws:PrincipalOrgPaths` | Condition key: the caller's OU path |
| AWS RAM | Resource Access Manager, shares some resources between accounts |
| Role chaining | A role assuming another role (limited to 1 hour sessions) |
| Account ID | The 12-digit number that names an account |
| Root of an account (in a Principal) | `arn:aws:iam::ACCOUNT:root` means "the whole account", not the root user |

## 🟢 Level 1 - Beginner: the basics

### The key idea: an account is a wall

Each AWS account is a separate container with its own IAM, its own bill and its own resources. A user in account `111111111111` has **zero** rights in account `222222222222` unless account 2 grants them. Even an Administrator in account 1 is a stranger in account 2.

When account 2 (the trusting account) lets account 1 in, it writes a rule. And account 1 must also allow its own identity to use that rule. Two locks, two keys.

```mermaid
flowchart LR
    subgraph A1["Account 111111111111 (trusted: the caller)"]
        U["Alice (user or role)"]
        P1["Identity policy: allow sts:AssumeRole on the role in Account 2"]
    end
    subgraph A2["Account 222222222222 (trusting: owns the resource)"]
        R["Role: ReadReports"]
        T["Trust policy: allow Account 1"]
        B["S3 bucket: reports"]
    end
    U --> P1
    P1 -->|"1. AssumeRole"| T
    T --> R
    R -->|"2. temporary credentials act as the role"| B
```

### Method 1: assume a role (most common)

Steps:

1. **Account 2** creates a role with permissions (for example read the reports bucket) and a **trust policy** naming account 1 (or one specific user or role in account 1).
2. **Account 1** gives its user or role permission to call `sts:AssumeRole` on that role's ARN.
3. The caller calls `AssumeRole`, gets temporary credentials, and acts **as the role in account 2**.

Why a role? You get a clear, short session, a clear audit trail (`assumed-role/ReadReports/alice`), and the other account owns the permission list.

Read more about roles in [014-roles-and-sts](../014-roles-and-sts/README.md).

### Method 2: resource-based policy

Some resources carry their own policy. Account 2 puts a policy on its bucket that names a principal from account 1:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowAccount1Read",
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111111111111:role/analyst" },
    "Action": ["s3:GetObject"],
    "Resource": "arn:aws:s3:::reports-bucket-222/*"
  }]
}
```

Account 1 must still allow the `analyst` role to call `s3:GetObject` on that bucket in its identity policy. The caller keeps its own identity and its own other permissions. That is handy when a user needs both their own account's resources and the other account's, in one call.

Services that support resource-based policies include S3, SQS, SNS, KMS, Lambda, Secrets Manager, ECR, API Gateway and others. Not all do (for example, EC2 instances do not).

### Method 3: sharing features

| Feature | What it shares |
|---|---|
| AWS RAM (Resource Access Manager) | Subnets, Transit Gateway, Route 53 Resolver rules, License Manager, and more |
| AMI / EBS snapshot sharing | Machine images and snapshots to named accounts |
| ECR repository policy | Container images to other accounts |
| S3 Access Points and Lake Formation | Data lake style sharing |
| Organizations integrations | Delegated administrator for security services |

### Which method when?

| Need | Best fit |
|---|---|
| Admin or deploy tool must act inside another account | Role assumption |
| One-way read or write of a single resource | Resource policy |
| Share network pieces (subnets, TGW) | RAM |
| Third party vendor | Role with external ID |
| Everyone in my company's Organization may read | Resource policy with `aws:PrincipalOrgID` |

### First hands-on: assume a role across two accounts

**Cost:** Free (IAM only). You need **two accounts**. If you only have one, use an AWS Organizations member account, or read through and run the steps against the same account (trusting itself), which still shows the mechanics.

Account names here: **trusting** `222222222222` (owns the role) and **trusted** `111111111111` (the caller). Default Region `us-east-1`.

**Step 1: in the trusting account (222222222222), create the role.**

```bash
cat > trust-cross.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111111111111:root" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role --role-name cross-s3-reader \
  --assume-role-policy-document file://trust-cross.json

aws iam attach-role-policy --role-name cross-s3-reader \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

`arn:aws:iam::111111111111:root` here means "the whole account 111111111111", **not** its root user. It still requires that account's own policies to allow the user to assume.

**Step 2: in the trusted account (111111111111), allow a user or role to assume it.** Attach to your user or role:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "sts:AssumeRole",
    "Resource": "arn:aws:iam::222222222222:role/cross-s3-reader"
  }]
}
```

**Step 3: assume it.**

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::222222222222:role/cross-s3-reader \
  --role-session-name alice-from-acct1

# or with a CLI profile in ~/.aws/config
# [profile acct2-reader]
# role_arn = arn:aws:iam::222222222222:role/cross-s3-reader
# source_profile = default

aws sts get-caller-identity --profile acct2-reader
aws s3 ls --profile acct2-reader
```

**Console way:** sign in to account 1, click your name (top right) > **Switch role**, enter the account ID, role name `cross-s3-reader` and a display name.

✅ **You should see:** `get-caller-identity` returns `"Account": "222222222222"` and an `assumed-role/cross-s3-reader/alice-from-acct1` ARN. The `s3 ls` lists **account 2's** buckets.

**What just happened?** STS checked two things: account 2's trust policy allows account 1; account 1's policy lets Alice call `AssumeRole` on that exact ARN. Both passed, so STS issued credentials. While using them, Alice is in account 2 and has none of her own permissions.

## 🟡 Level 2 - Practitioner: using it for real

### How AWS evaluates cross-account requests (theory)

| Situation | What must allow |
|---|---|
| Same account, identity policy only | Identity policy |
| Same account, resource policy names the principal ARN | Resource policy alone is enough |
| **Cross-account**, using a resource policy | Resource policy in account 2 **and** identity policy in account 1 |
| **Cross-account**, using `AssumeRole` | Trust policy in account 2, identity policy in account 1; then the role's permissions in account 2 |
| Any case | No explicit deny in any applicable policy, SCP, boundary or session policy |

Note the special handling when the **resource policy names a role or user** in the same account, versus naming a whole account root. If you name an **account root** (`...:root`), the other account's admins must delegate rights through identity policies. If you name a **specific role ARN**, in the **same** account that alone can be enough; cross-account it is still two-sided.

Extra rule for **KMS**: key policies are the main control. If the key policy does not allow the account (or the principal), identity policies alone will not work. Cross-account KMS use needs the key policy to allow the external principal **and** the external principal's own IAM policy to allow `kms:Decrypt` and similar.

```mermaid
flowchart TD
    Q["Cross-account request"] --> A{"Trusting side allows? (trust policy or resource policy)"}
    A -- No --> D["Denied"]
    A -- Yes --> B{"Caller's own account allows? (identity policy)"}
    B -- No --> D
    B -- Yes --> C{"Any explicit Deny or SCP / boundary block?"}
    C -- Yes --> D
    C -- No --> OK["Allowed"]
```

### Mini scenario 1: a vendor needs read access (external ID)

A monitoring company wants to read your CloudWatch metrics. They give you **their account ID** (`999999999999`) and an **external ID** (a unique string per customer, such as `cust-7f3a91`).

Your trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::999999999999:root" },
    "Action": "sts:AssumeRole",
    "Condition": { "StringEquals": { "sts:ExternalId": "cust-7f3a91" } }
  }]
}
```

Why? Imagine the vendor serves 1,000 customers with one account. Without an external ID, a malicious customer could ask the vendor to access **your** role by guessing your role ARN (the **confused deputy** attack). The external ID is unique per customer and is stored on your side, so the vendor must present the right one for the right customer.

Rules for external IDs: the vendor generates it, not you; it is not a password (it is not secret in the strong sense), but it must be unique per customer; and you should also limit what the role can do.

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/vendor-monitor \
  --role-session-name vendor-session \
  --external-id cust-7f3a91
```

### Mini scenario 2: share a bucket with your whole Organization

Without listing 60 accounts, use a condition:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "OrgRead",
    "Effect": "Allow",
    "Principal": "*",
    "Action": ["s3:GetObject", "s3:ListBucket"],
    "Resource": ["arn:aws:s3:::shared-datasets-222", "arn:aws:s3:::shared-datasets-222/*"],
    "Condition": { "StringEquals": { "aws:PrincipalOrgID": "o-a1b2c3d4e5" } }
  }]
}
```

Anyone in the Organization **whose own identity policy also allows S3 reads** can use it. New accounts that join are covered automatically. `Principal: "*"` is safe here only because the condition limits it. Always check with Access Analyzer that the result is not public.

Narrow it further with `aws:PrincipalOrgPaths` to one OU, or `aws:PrincipalArn` patterns.

### Mini scenario 3: central logging with a cross-account KMS key and bucket

A `log-archive` account holds an S3 bucket encrypted with a KMS key. Many workload accounts write logs.

- Bucket policy allows `s3:PutObject` from the Organization (`aws:PrincipalOrgID`), requires TLS and `bucket-owner-full-control` is not needed when ACLs are disabled (the bucket owner owns all objects by default now).
- KMS key policy allows `kms:GenerateDataKey` and `kms:Encrypt` for principals in the Organization.
- Workload roles allow the same actions in their own identity policy.

This is the same two-sided logic, repeated for two resources (bucket and key).

### Mini scenario 4: share subnets with AWS RAM

A network account owns a VPC. Application accounts need to launch instances **into its subnets** (a "shared VPC" design).

1. In the network account, enable **sharing with AWS Organizations** in RAM (one time).
2. Create a **resource share**, add the subnets, add the accounts or OUs as principals.
3. In app accounts, the subnets appear in the EC2 launch wizard. They can launch resources, but cannot modify the subnet or route tables.

```bash
aws ram create-resource-share --name shared-subnets \
  --resource-arns arn:aws:ec2:us-east-1:222222222222:subnet/subnet-0abc1234 \
  --principals arn:aws:organizations::333333333333:ou/o-a1b2c3d4e5/ou-ab12-cdef3456
```

(ARNs are placeholders. The principal can also be an account ID or an Organization ARN.)

### Delegated administrators (a variation)

Security and ops services can nominate a **delegated administrator** account inside an Organization (GuardDuty, Security Hub, Config, IPAM, and more). Then that one account manages the service for all others, without using the management account. It uses service-linked roles and service principals behind the scenes. See [007-accounts-and-organizations](../../01-aws-fundamentals/007-accounts-and-organizations/README.md).

### Observability and audit

- **CloudTrail** in the trusting account logs `AssumeRole` with the source account and session name. The caller's account also logs the call.
- Name sessions meaningfully (`alice-ticket-482`). Require the `sts:RoleSessionName` condition if you want to force it.
- **IAM Access Analyzer** (external access analyzer) lists every resource shared outside your zone of trust, such as roles trusted by other accounts, and shows whether they are in your Organization or truly external. See [020](../020-access-analyzer-and-least-privilege/README.md).
- **Access Advisor** shows last-used information on cross-account roles. Remove the ones that are never used.

### Troubleshooting

| Symptom / message | Cause | Fix |
|---|---|---|
| `AccessDenied: User: arn:aws:iam::111111111111:user/alice is not authorized to perform: sts:AssumeRole on resource: arn:aws:iam::222222222222:role/cross-s3-reader` | Alice's own policy lacks `sts:AssumeRole`, or the trust policy does not list account 1 | Fix **both** sides; check the exact role ARN |
| Trust policy accepted but still denied | A boundary or SCP in account 1 blocks `sts:AssumeRole` | Check Organizations SCPs and boundaries |
| `MalformedPolicyDocument: Invalid principal in policy: "AWS":"arn:aws:iam::111111111111:user/bob"` | The user does not exist (typo or deleted) | Check the ARN; resource policies check principals at save time |
| `AccessDenied` using S3 with a resource policy | The caller has no identity permission, or an explicit deny | Add `s3:GetObject` in the caller's account |
| `AccessDenied` with `kms:Decrypt` in cross-account S3 reads | The KMS key policy does not allow the caller | Update the key policy and the caller's IAM |
| `An error occurred (AccessDenied) ... sts:ExternalId` mismatch | External ID missing or wrong | Pass `--external-id` exactly |
| Role session cannot call another role for more than 1 hour | Role chaining cap | Shorten the duration or avoid chaining |
| Works from CLI, not from Console | Console switch role has no external ID field in some setups | Use the CLI or a deep link per the docs |
| Switch role link fails | Role not trusted or session expired | Re-check trust and sign in again |
| Objects uploaded cross-account not readable by bucket owner | Legacy ACL ownership | Use bucket owner enforced (ACLs disabled), the default for new buckets |

## 🔴 Level 3 - Architect: designing with it

### Design: the multi-account trust map

```mermaid
flowchart TD
    ORG["Management account"] --> SEC["Security OU: audit, log-archive"]
    ORG --> INF["Infrastructure OU: network, shared-tools"]
    ORG --> WL["Workload OUs: dev, stage, prod"]
    SEC -->|"read-only audit role in every account"| WL
    INF -->|"RAM shared subnets and TGW"| WL
    TOOLS["shared-tools: CI/CD"] -->|"AssumeRole deployer"| WL
    WL -->|"write logs"| SEC
```

Principles:

- **Direction of trust matters.** Prefer **workload accounts trust central accounts narrowly** (audit, deploy), and avoid central accounts trusting workload accounts widely.
- **One role per job**, named consistently across accounts (`OrgAuditReadOnly`, `OrgDeployer`) so tooling is simple.
- **Never trust the management account for daily work.** Keep it nearly empty.
- **Limit blast radius.** A compromised prod-deployer should not reach dev, and vice versa.

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Assume role | Clear audit, short sessions, any service | Caller leaves own identity; role chaining limits | Admin, deploy, audit, vendor access |
| Resource-based policy | Caller keeps own identity; no session setup | Only on supporting services; policy size limits | Data sharing (S3, SQS, KMS) |
| `aws:PrincipalOrgID` condition | No per-account list; auto-covers new accounts | Trusts the whole Organization | Internal shared data and services |
| Named account principals | Explicit, tight | Does not scale; policy size limit | A few partners |
| AWS RAM | Native sharing of network and platform objects | Only supported resource types | Subnets, TGW, resolver rules |
| Copy the data | Full isolation | Cost, staleness, more to secure | Regulatory separation |
| Single account, many VPCs | Simple | Weak blast-radius control | Small teams |

### Security design

- **Always scope the trust.** Prefer a specific role ARN over `...:root`. Using `root` delegates the decision to the other account's admins.
- **Third parties:** external ID + least privilege + short sessions + `aws:SourceIp` only if calls come directly from them; log and review.
- **Condition on identity, not only account:** `aws:PrincipalArn` or `aws:PrincipalTag` lets you narrow without listing roles.
- **Add org-wide data perimeter:** use **SCPs** to prevent your identities from accessing resources outside your Organization (`aws:ResourceOrgID`), and **RCPs** (resource control policies) to prevent outside identities from accessing your resources, even if a bucket policy is wrong.
- **Block public and external by default:** S3 Block Public Access; Access Analyzer alerts on any new external grant.
- **Protect the trust policies themselves.** Deny `iam:UpdateAssumeRolePolicy` for everyone except the platform team (SCP or boundary).
- **Protect KMS.** Keys shared cross-account are high-risk; use grants or tight key policy; enable key rotation.
- **Session design:** use `sts:SourceIdentity` so the real person stays visible across chained roles.

### Limits to check

| Limit | Value to verify |
|---|---|
| Trust policy size | 2,048 characters by default (adjustable to 4,096) |
| Role session | 1 to 12 hours; chaining 1 hour |
| Roles per account | 1,000 default (adjustable) |
| Bucket policy size | 20 KB |
| KMS key policy size | 32 KB |
| RAM | Quotas on shares and principals per share; check Service Quotas |
| Organizations | Default account limit is an adjustable quota |

For many accounts, **organization conditions** are the main way to avoid the size limits.

### HA and DR

- Cross-account roles are **IAM objects**, global in the account. They survive Regional failure, but STS endpoints are regional. Use the closest regional endpoint, and have a second Region ready in your tools.
- Put a **break-glass** path in the target accounts that does not depend on the central identity provider or the central tools account being up.
- For DR, replicate data into a **separate account** (not only a separate Region) so a compromise of the primary account cannot delete backups. AWS Backup supports cross-account copies and Vault Lock.

### Cost levers

Cross-account access itself is free. Remember the side costs: **data transfer** between accounts in different Regions or AZs is billed as usual; **KMS requests** in the key-owning account are charged there; **CloudTrail** data events in each account; and RAM-shared Transit Gateway attachments are billed to the account owning the attachment, with data processing charges as documented.

### When NOT to cross accounts

- Do not share across accounts only to avoid copying a small dataset. If the dataset is tiny and separation is strict (regulatory), copy it.
- Avoid chains of three or more cross-account hops. They are hard to audit.
- Do not trust "everyone in the Organization" for secrets or production data. Narrow with OU paths or tags.

### Alternatives and equivalents

| Idea | AWS | Google Cloud | Azure |
|---|---|---|---|
| Boundary | Account | Project / folder / organization | Subscription / management group |
| Another boundary's identity gets access | Role trust or resource policy | Grant an IAM role to an outside principal; service account impersonation | Guest users, Azure Lighthouse, role assignment across subscriptions in a tenant |
| Org-wide rule | SCP / RCP | Organization policy | Azure Policy |
| Share network | RAM shared subnets | Shared VPC | Virtual network peering / shared VNet subnets (limited) |

In Google Cloud and Azure, accounts are not as hard a boundary as in AWS. Resources in different projects of one organization can be granted access with a simple role binding.

### Anti-patterns

- Trusting `arn:aws:iam::ACCOUNT:root` for powerful roles "because it is easy".
- `Principal: "*"` in a trust policy without conditions.
- Giving vendors a role without an external ID or session name rule.
- Embedding long-term IAM user keys in another account instead of roles.
- Allowing the central tooling account `AdministratorAccess` everywhere.
- Never reviewing which external principals have access.
- Using the management account for workloads.
- Sharing a KMS key across accounts without a rotation or monitoring plan.

## 🌍 Real-world example

**Company:** a retail firm with 24 accounts in one Organization. Analysts in the `analytics` account must query order data stored in a `data-lake` account, and a SaaS vendor must read cost data.

**Design:**

| Need | Mechanism | Detail |
|---|---|---|
| Analysts read the lake | Bucket policy in `data-lake` with `aws:PrincipalOrgPaths` for the analytics OU + KMS key policy for the same OU | Analysts keep their identity; Athena queries run in their account |
| CI deploys to prod | `prod-deployer` role trusted only by the CI role ARN in `shared-tools` | Session 1 hour; session name equals the build ID |
| Cost vendor | Role with `sts:ExternalId`, read-only to Cost Explorer and CUR bucket | External ID unique to the firm; reviewed quarterly |
| Central audit | `OrgAuditReadOnly` role in each account, trusted by the `audit` account | Used by Security Hub and Access Analyzer |
| Guardrail | SCP blocks `iam:UpdateAssumeRolePolicy` except for `OrgPlatformAdmin`; RCP denies S3 access from outside the Organization | Stops accidental or malicious external trust |

```mermaid
flowchart LR
    AN["analytics account (analysts)"] -->|"bucket policy + KMS key policy (OrgPaths)"| DL["data-lake account (S3 + KMS)"]
    CI["shared-tools (CI role)"] -->|"AssumeRole, 1 hour"| PR["prod account (deployer)"]
    V["Vendor account"] -->|"AssumeRole + ExternalId"| CE["cost-read role"]
    AU["audit account"] -->|"OrgAuditReadOnly"| ALL["all 24 accounts"]
```

**Numbers:** 24 accounts, 5 central roles per account, 1 trust policy per role. Before the redesign there were 61 access keys across accounts for tooling; after, zero. An Access Analyzer scan found 2 old roles trusting an unknown external account from a former contractor, which were deleted in a day.

**Reasoning:** use resource policies and Organization conditions for data (low friction), roles for people and pipelines (clear audit), RAM for shared infrastructure, and Organization-level guardrails to protect the trust model itself.

## 🧹 Clean up

In the **trusting** account:

```bash
aws iam detach-role-policy --role-name cross-s3-reader \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam delete-role --role-name cross-s3-reader
rm -f trust-cross.json
```

In the **trusted** account, remove the `sts:AssumeRole` statement you added and the `[profile acct2-reader]` block in `~/.aws/config`. If you made a RAM share, delete it with `aws ram delete-resource-share --resource-share-arn <arn>`.

## ⚠️ Common mistakes

- Fixing only one side. Cross-account always needs both.
- Thinking `...:root` in a principal means the root user. It means the whole account.
- Forgetting the KMS key policy when data is encrypted with a customer managed key.
- Using wildcards in trust principals.
- Forgetting external IDs for third parties.
- Expecting an assumed role to keep your original permissions.
- Granting `iam:PassRole` or `sts:AssumeRole` on `*`.
- Never auditing external access, so old partner trusts stay forever.
- Hitting the trust policy size limit by listing accounts instead of using Organization conditions.
- Role chaining beyond what the 1-hour limit allows.

## ✅ Check yourself

**Beginner**

1. Why can an Administrator in account A still not read account B's bucket?
2. Name the two things that must be allowed for cross-account `AssumeRole`.
3. What does `arn:aws:iam::111111111111:root` mean in a trust policy?

**Architect**

4. When do you choose a resource policy over role assumption?
5. How do you prevent anyone outside your Organization from reaching your S3 data, even if a bucket policy is too wide?

<details>
<summary>Answers</summary>

1. An account is a hard boundary. Admin rights apply inside their own account only. Account B must grant access.
2. The trust policy on the role in the trusting account, and an identity policy in the caller's account that allows `sts:AssumeRole` on that role.
3. The whole account 111111111111 (any principal in it that its own admins permit). It does not mean its root user.
4. When the caller must keep their own identity and permissions, for example to copy between buckets in two accounts, and the service supports resource policies. Roles are better for administration, deployments and audit.
5. Use a Resource Control Policy (RCP) and a bucket policy with `aws:PrincipalOrgID`, plus S3 Block Public Access and Access Analyzer. The RCP is an Organization-level cap that overrides a loose bucket policy.
</details>

## 🎤 Interview questions

1. **How does cross-account access work in AWS?**
   <details><summary>Answer</summary>Either the caller assumes a role in the target account (trust policy plus caller's `sts:AssumeRole` permission), or the target resource has a resource-based policy naming the caller and the caller's identity policy also allows the action. Both accounts must allow.</details>

2. **What is the confused deputy problem and the fix for third-party access?**
   <details><summary>Answer</summary>A third party that serves many customers could be tricked into using its access against another customer's role. Use a unique external ID per customer in the trust policy condition `sts:ExternalId`. For services, use `aws:SourceArn` and `aws:SourceAccount`.</details>

3. **How do you grant all accounts in an Organization access to a bucket?**
   <details><summary>Answer</summary>A bucket policy with `Principal: "*"` and the condition `aws:PrincipalOrgID`, plus S3 Block Public Access on. Narrow with `aws:PrincipalOrgPaths` if only some OUs need it.</details>

4. **What is AWS RAM for?**
   <details><summary>Answer</summary>Sharing supported resources, such as subnets, Transit Gateway, and resolver rules, to other accounts or an Organization without copying or role switching.</details>

5. **How would you audit who outside your account has access?**
   <details><summary>Answer</summary>IAM Access Analyzer external access analysis (zone of trust = account or Organization), CloudTrail `AssumeRole` events, and Access Advisor last-used data to remove stale trusts.</details>

6. **Why are KMS keys special in cross-account access?**
   <details><summary>Answer</summary>The key policy is the primary access control. Cross-account use needs the key policy to allow the external principal and the external principal's IAM policy to allow the KMS actions.</details>

## 📚 Official docs

- [Cross account resource access in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies-cross-account-resource-access.html)
- [Providing access to AWS accounts owned by third parties (external ID)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_third-party.html)
- [AssumeRole API reference](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [What is AWS Resource Access Manager?](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html)
- [Building a data perimeter on AWS (whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/building-a-data-perimeter-on-aws/building-a-data-perimeter-on-aws.html)

## 🔗 Related topics

- Previous: [018. Access keys and best practices](../018-access-keys-and-best-practices/README.md)
- Next: [020. Access Analyzer and least privilege](../020-access-analyzer-and-least-privilege/README.md)
- Related: [014. Roles and STS](../014-roles-and-sts/README.md)
- Related: [016. Permissions boundaries and SCPs](../016-permissions-boundaries-and-scps/README.md)
- Related: [007. Accounts and Organizations](../../01-aws-fundamentals/007-accounts-and-organizations/README.md)
- Related: [047. S3 security and encryption](../../05-storage-and-databases/047-s3-security-and-encryption/README.md)
