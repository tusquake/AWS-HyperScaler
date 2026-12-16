# 047. S3 Security and Encryption

> How to decide who can touch your S3 data (IAM, bucket policies, Block Public Access) and how to keep it unreadable to anyone who should not see it (encryption with S3 keys or KMS keys).

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~65 min | **Cost to practice:** nearly free. AWS KMS customer-managed keys cost about a dollar a month each plus request fees; schedule deletion of the lab key at the end (check the KMS pricing page)

---

## 🧠 In plain English (real-world analogy)

Think of **a bank's safe-deposit room**.

- The **building** has a guard at the front door who checks a list of who may come in (**IAM identity policies**).
- Each **vault** also has its own rules posted on the door (**bucket policy**).
- A big master switch says "**no one gets in from the street, ever**" (**Block Public Access**).
- Inside each safe deposit box, your papers are **sealed in an envelope**. Even if someone broke in, they would only see sealed envelopes (**encryption at rest**).
- The seal can be made by the bank with its own key (**SSE-S3**), or by a **separate key room** that logs every time someone asks for a key (**SSE-KMS**), or you can seal it at home and the bank never sees what is inside (**client-side encryption**).
- A temporary **visitor pass** lets someone open one box for ten minutes (**presigned URL**).
- A **CCTV and logbook** records everything (**CloudTrail and access logs**).

| Bank analogy | S3 / AWS term |
|---|---|
| Guard with a guest list | **IAM** policies on users and roles |
| Rules on the vault door | **Bucket policy** |
| "Nobody from the street" switch | **Block Public Access (BPA)** |
| Sealed envelope | **Server-side encryption** |
| Key room with a logbook | **AWS KMS** (Key Management Service) |
| Visitor pass | **Presigned URL** |
| Private side entrance for staff only | **VPC endpoint / Access Point** |
| Tamper-proof sealed box that cannot be opened for 7 years | **Object Lock** |

> 💡 **Where the analogy breaks:** in a bank, the guard and vault rules are checked one after another. In AWS, all policies are evaluated **together**, and a single **explicit Deny** anywhere beats every Allow.

---

## 🤔 Why does this exist?

- **S3 buckets are reachable from the internet** by design. Without controls, misconfiguration leaks data. Public buckets are a classic cause of breaches.
- **Different people need different access:** an app may only read one prefix; an auditor reads everything; a partner uploads only.
- **Data at rest must be protected** by law and by customer contracts (HIPAA, PCI DSS, GDPR and others expect encryption).
- **You need proof:** who read or deleted what, and when.
- **Mistakes and insiders happen,** so protection against deletion and tampering matters as much as protection against outsiders.

---

## ⚡ In one minute

- **Secure by default now:** Block Public Access on, **ACLs disabled** (Bucket owner enforced), **SSE-S3 encryption** on every new object.
- Access = **IAM policy + bucket policy + (access point / VPC endpoint policy) + BPA + SCPs**, evaluated together. **Explicit deny always wins.** Within one account, an allow in either the identity policy or the bucket policy is enough. Across accounts, **both sides** must allow.
- Encryption options: **SSE-S3** (default, free), **SSE-KMS** (your own KMS key, audit trail), **DSSE-KMS** (two layers), **SSE-C** (you supply the key per request; AWS has been restricting it on new buckets, check current status), and **client-side** encryption.
- Use **S3 Bucket Keys** with SSE-KMS to cut KMS request costs by a large amount.
- Use **TLS** always (`aws:SecureTransport`), **VPC endpoints** for private paths, **IAM Access Analyzer** to find unintended access, **Macie** to find sensitive data, **CloudTrail data events** to audit.
- **Object Lock + versioning** protect against deletion and ransomware.
- Roles, not long-lived keys. Never put credentials in code.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Principal** | The "who": a user, role, service, or account making a request |
| **IAM identity policy** | A permission document attached to a user, group, or role |
| **Resource-based policy** | A permission document attached to the resource (for example a bucket policy) |
| **Bucket policy** | JSON policy on a bucket, can allow other accounts and set conditions |
| **Explicit deny** | A `Deny` statement. Always beats `Allow` |
| **Block Public Access (BPA)** | Four switches that stop public ACLs and policies; applies at account and bucket level |
| **ACL** | Old per-object permission lists. Disabled by default now |
| **Object Ownership** | Setting that decides who owns uploaded objects. `BucketOwnerEnforced` disables ACLs |
| **SSE** | Server-side encryption: S3 encrypts when it stores and decrypts when you read |
| **KMS (Key Management Service)** | AWS service that creates and guards encryption keys and logs their use |
| **KMS key (KMS CMK)** | The master key. **AWS managed** (`aws/s3`) or **customer managed** (you control the policy and rotation) |
| **Envelope encryption** | A unique data key encrypts the object; the KMS key encrypts that data key |
| **Bucket Key** | A bucket-level key derived from your KMS key that reduces KMS calls |
| **Encryption context** | Extra labelled data bound to an encryption for extra safety and audit |
| **Access Point** | A named endpoint with its own policy for one application or team, attached to a bucket |
| **VPC endpoint** | A private route from your VPC to S3, optionally with its own policy |
| **Object Lock** | WORM protection: retention periods and legal holds |
| **Presigned URL** | A time-limited link signed by credentials |
| **SCP** | Service control policy in AWS Organizations that sets guardrails for whole accounts |

---

## 🟢 Level 1 - Beginner: the basics

### How S3 decides "allowed or denied" (the mental model)

Every request carries an identity (a signed request) or is anonymous. S3 then evaluates **in this spirit**:

1. **Start from "deny by default".** Nothing is allowed unless a policy allows it.
2. **Gather every relevant policy:** the caller's IAM policies, the bucket policy, access point policy, VPC endpoint policy, permissions boundaries, session policies, and organization SCPs.
3. **Look for an explicit Deny.** If any policy says Deny for this action, the request is **denied**. End of story.
4. **Block Public Access** can override allows that would make data public.
5. **Look for an Allow.**
   - **Same account:** an Allow in the identity policy **or** the bucket policy is enough.
   - **Different account:** the caller's account must allow it in an identity policy **and** the bucket policy must allow that principal.
6. If neither, the request is denied.

```mermaid
flowchart TD
    R["Request to S3"] --> D{"Any explicit Deny?<br/>(IAM, bucket policy, SCP, endpoint)"}
    D -->|yes| X["DENIED"]
    D -->|no| P{"Would it make data public<br/>and BPA is on?"}
    P -->|yes| X
    P -->|no| A{"Allowed by identity policy<br/>or bucket policy?<br/>(cross-account needs both)"}
    A -->|yes| OK["ALLOWED"]
    A -->|no| X
```

### The three layers of protection

| Layer | Question it answers | Main tools |
|---|---|---|
| **Access control** | Who can do what? | IAM, bucket policies, Block Public Access, access points |
| **Data protection** | What if someone gets the raw bytes? | Encryption at rest and in transit, Object Lock, versioning |
| **Detection** | Did something bad or unexpected happen? | CloudTrail, access logs, Macie, GuardDuty, Access Analyzer |

### Block Public Access: the safety net

Four settings, on by default for new buckets:

| Setting | Stops |
|---|---|
| `BlockPublicAcls` | New public ACLs |
| `IgnorePublicAcls` | Existing public ACLs from having effect |
| `BlockPublicPolicy` | Bucket policies that grant public access |
| `RestrictPublicBuckets` | Public policies from working at all (only AWS services and authorised users get through) |

Set them at the **account level** to cover every bucket, current and future:

```bash
aws s3control put-public-access-block --account-id 123456789012 \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

### Encryption at rest: your choices

| Option | Who holds the key | Audit trail | Cost | Typical use |
|---|---|---|---|---|
| **SSE-S3** (`AES256`) | S3 manages everything | No per-use key log | Free | Default for all; good baseline |
| **SSE-KMS** (`aws:kms`) | A KMS key you choose (AWS managed or customer managed) | Yes: every use is logged in CloudTrail | KMS key and request fees | Regulated data, key-level access control, revocation |
| **DSSE-KMS** (`aws:kms:dsse`) | KMS, two independent layers | Yes | Higher | Special compliance needs |
| **SSE-C** | You supply the key with each request; S3 never stores it | Your own | Free | Rare; AWS has been disabling it by default on new buckets, check current docs before relying on it |
| **Client-side** | You encrypt before upload | Your own | Your effort | S3 must never see plaintext |

Since January 2023, S3 automatically encrypts **all new objects** with SSE-S3 if you do nothing, at no extra cost. Encryption in transit is separate: use HTTPS.

### How envelope encryption works (so SSE-KMS makes sense)

1. You upload an object with SSE-KMS requested.
2. S3 asks KMS for a fresh **data key** under your KMS key. KMS returns it in two forms: plaintext and encrypted.
3. S3 encrypts the object with the plaintext data key, then **throws the plaintext key away** and stores the **encrypted** data key next to the object.
4. To read, S3 sends the encrypted data key to KMS. KMS checks that the caller is allowed to use the KMS key, decrypts the data key, and S3 decrypts the object.

Why this design? The big KMS key never leaves KMS, and each object has its own key, so a leak of one data key exposes only one object. It also means **reading a SSE-KMS object needs two permissions: S3 `GetObject` and KMS `Decrypt`**. Missing the KMS permission is the most common SSE-KMS error.

### First hands-on: secure a bucket in four moves

**Cost:** SSE-KMS with the AWS managed key `aws/s3` has no monthly key fee, only request fees (tiny). The customer managed key used later costs about a dollar a month if left running. Region: **us-east-1**.

**Console steps**

1. Open your bucket (`my-bucket-123`), **Permissions** tab.
2. Confirm **Block public access** says **On** for all four settings.
3. Confirm **Object Ownership** is **Bucket owner enforced** (ACLs disabled).
4. In **Properties**, find **Default encryption**. Note it is **SSE-S3**. Choose **Edit**, select **SSE-KMS**, pick **AWS managed key (aws/s3)**, keep **Bucket Key enabled**, and save.
5. Upload a small file and check the object's **Server-side encryption** field.

✅ **You should see** the object listed with encryption **SSE-KMS** and the key ARN of `aws/s3`.

**Same with the CLI**

```bash
# See the block public access status
aws s3api get-public-access-block --bucket my-bucket-123

# See ownership controls (expect BucketOwnerEnforced)
aws s3api get-bucket-ownership-controls --bucket my-bucket-123

# Set default encryption to SSE-KMS with the AWS managed key and a bucket key
aws s3api put-bucket-encryption --bucket my-bucket-123 --server-side-encryption-configuration '{
  "Rules": [{
    "ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "aws:kms"},
    "BucketKeyEnabled": true
  }]
}'

aws s3api get-bucket-encryption --bucket my-bucket-123

# Upload and verify
echo "secret" > secret.txt
aws s3 cp secret.txt s3://my-bucket-123/secret.txt
aws s3api head-object --bucket my-bucket-123 --key secret.txt
```

✅ **You should see** `"ServerSideEncryption": "aws:kms"` and an `SSEKMSKeyId` in the `head-object` output.

**What just happened?**

- You verified the two big guards: no public access, and no ACL confusion.
- You switched the default for **new** uploads to KMS. Existing objects keep their old encryption until you re-copy them.
- With a Bucket Key, S3 asks KMS for one bucket-level key for a period and uses it to create object data keys itself, cutting KMS calls (and cost) by a large factor.

---

## 🟡 Level 2 - Practitioner: using it for real

### Writing bucket policies that work

A bucket policy has `Effect`, `Principal`, `Action`, `Resource`, and optional `Condition`. Remember the two kinds of resource ARNs:

- `arn:aws:s3:::my-bucket-123` for bucket-level actions (`s3:ListBucket`, `s3:GetBucketPolicy`).
- `arn:aws:s3:::my-bucket-123/*` for object-level actions (`s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`).

**Pattern 1: force TLS**

```json
{
  "Sid": "DenyHTTP",
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": ["arn:aws:s3:::my-bucket-123", "arn:aws:s3:::my-bucket-123/*"],
  "Condition": {"Bool": {"aws:SecureTransport": "false"}}
}
```

**Pattern 2: only allow uploads that use SSE-KMS**

```json
{
  "Sid": "RequireKmsEncryption",
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:PutObject",
  "Resource": "arn:aws:s3:::my-bucket-123/*",
  "Condition": {"StringNotEquals": {"s3:x-amz-server-side-encryption": "aws:kms"}}
}
```

Careful: a request that sets no encryption header may be denied by this policy even though default encryption would have applied. Test with your real clients.

**Pattern 3: restrict to your AWS Organization**

```json
{
  "Sid": "OnlyOurOrg",
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": ["arn:aws:s3:::my-bucket-123", "arn:aws:s3:::my-bucket-123/*"],
  "Condition": {"StringNotEquals": {"aws:PrincipalOrgID": "o-exampleorgid"}}
}
```

Be careful with this one: it also blocks AWS service principals (like CloudTrail or log delivery) unless you exempt them (for example with `aws:PrincipalIsAWSService`). Always test before you attach a broad deny, or you can lock yourself and services out.

**Pattern 4: only through a specific VPC endpoint**

```json
{
  "Sid": "OnlyFromVpce",
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": ["arn:aws:s3:::my-bucket-123", "arn:aws:s3:::my-bucket-123/*"],
  "Condition": {"StringNotEquals": {"aws:SourceVpce": "vpce-0abc1234def567890"}}
}
```

(Include an exception for admin roles, or you will lose console access to the bucket.)

Apply a policy:

```bash
aws s3api put-bucket-policy --bucket my-bucket-123 --policy file://policy.json
aws s3api get-bucket-policy --bucket my-bucket-123
```

### SSE-KMS in practice

Create a customer managed key (the Console is easiest: **KMS, Customer managed keys, Create key**, symmetric, encrypt and decrypt). With the CLI:

```bash
aws kms create-key --description "S3 lab key" --region us-east-1
aws kms create-alias --alias-name alias/s3-lab-key --target-key-id <KeyId-from-output> --region us-east-1
```

Set it as the bucket default:

```bash
aws s3api put-bucket-encryption --bucket my-bucket-123 --server-side-encryption-configuration '{
  "Rules": [{
    "ApplyServerSideEncryptionByDefault": {
      "SSEAlgorithm": "aws:kms",
      "KMSMasterKeyID": "arn:aws:kms:us-east-1:123456789012:key/<KeyId>"
    },
    "BucketKeyEnabled": true
  }]
}'
```

**Permissions needed** by a role that reads and writes this data:

| Action | S3 permission | KMS permission |
|---|---|---|
| Upload | `s3:PutObject` | `kms:GenerateDataKey` (and `kms:Encrypt` for some flows) |
| Download | `s3:GetObject` | `kms:Decrypt` |
| Copy | both | both |

The **KMS key policy** must also allow the role (or delegate to IAM). A frequent cross-account failure: the bucket policy allows another account, but the KMS key policy does not, so reads fail with `AccessDenied` on KMS.

**Costs and limits to remember:** each KMS request is billed, and KMS has per-second request quotas that vary by Region and key type. High-traffic buckets without Bucket Keys can hit `ThrottlingException` from KMS. Bucket Keys fix most of that.

### Access Points: giving each team its own door

A bucket with ten teams can end up with a huge policy. **Access points** are named endpoints (`arn:aws:s3:us-east-1:123456789012:accesspoint/analytics`) with their own policy and optional VPC restriction. The bucket policy can simply delegate to access points, and each team's policy stays small.

```bash
aws s3control create-access-point --account-id 123456789012 --name analytics --bucket my-bucket-123
aws s3 ls s3://arn:aws:s3:us-east-1:123456789012:accesspoint/analytics/
```

(For the exact flags, run `aws s3control create-access-point help`.)

A newer related feature, **S3 Access Grants**, maps directory identities (such as users in IAM Identity Center or your corporate directory) to S3 locations, giving temporary credentials at a prefix level.

### Mini scenario 1: a partner needs to drop files in, nothing else

- Create a partner IAM role (or a role they assume cross-account).
- Policy: `s3:PutObject` on `arn:aws:s3:::my-bucket-123/partner-uploads/*` only; no `GetObject`, no `ListBucket`.
- Bucket policy denies unencrypted transport.
- A lifecycle rule moves received files out after processing.

### Mini scenario 2: lock down a data lake bucket to the corporate network

- Block Public Access on (default).
- Bucket policy: deny unless `aws:SourceVpce` matches your endpoint **or** the caller is an admin role or AWS service principal needed (log delivery, replication).
- Gateway VPC endpoint with an endpoint policy limiting buckets reachable from your VPC (prevents data exfiltration to someone else's bucket).

### Mini scenario 3: make data tamper-proof for 7 years

```bash
# Object Lock must be on at bucket creation (recommended). Example: new bucket with lock enabled
aws s3api create-bucket --bucket my-bucket-123-vault --object-lock-enabled-for-bucket

# Default retention: 7 years in COMPLIANCE mode
aws s3api put-object-lock-configuration --bucket my-bucket-123-vault --object-lock-configuration '{
  "ObjectLockEnabled": "Enabled",
  "Rule": {"DefaultRetention": {"Mode": "COMPLIANCE", "Years": 7}}
}'
```

**Careful:** compliance mode cannot be undone, not even by the root user, until retention ends. Do **not** try this with real money-costing data you may need to delete. For a lab, use **Governance** mode with a 1-day retention (`"Mode": "GOVERNANCE", "Days": 1`) and a tiny file.

Retention modes:

| Mode | Who can remove it |
|---|---|
| **Governance** | Users with `s3:BypassGovernanceRetention` |
| **Compliance** | Nobody, until the retention period ends |
| **Legal hold** | Anyone with `s3:PutObjectLegalHold`, no expiry, independent of retention |

### Monitoring and detection

| Tool | What it tells you | Notes |
|---|---|---|
| **CloudTrail management events** | Bucket-level changes (policy edits, encryption changes) | On by default in the event history |
| **CloudTrail data events** | Who read, wrote or deleted each object | Optional and billed per event. Enable for sensitive buckets |
| **S3 server access logs** | Request logs delivered to another bucket | Cheap, best effort delivery |
| **IAM Access Analyzer for S3** | Buckets shared publicly or with other accounts | Findings list |
| **Amazon Macie** | Scans for sensitive data (personal information, keys) | Per-GB scanned pricing |
| **GuardDuty S3 Protection** | Suspicious access patterns | Subscription based |
| **AWS Config rules** | Detects non-compliant settings (for example bucket not encrypted, public) | Managed rules available |
| **Security Hub** | Aggregated benchmark checks | Org-wide |

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `AccessDenied` on `GetObject` with SSE-KMS | Missing `kms:Decrypt`, or the key policy blocks the role | Add KMS permission; fix key policy |
| `AccessDenied` after attaching an org-wide deny | The deny also catches AWS service principals | Exempt service principals with a condition |
| Cannot attach a public policy | BPA `BlockPublicPolicy` on | Intended. Use CloudFront OAC or presigned URLs |
| Cross-account upload works but owner cannot read | Old ACL-based setup | Use bucket owner enforced and a bucket policy |
| `KMS.ThrottlingException` | High KMS request rate | Enable Bucket Keys, request a quota increase, spread keys |
| `InvalidArgument` on PUT with `x-amz-server-side-encryption` | Mismatched header or key ID | Match the bucket's settings |
| Locked yourself out with a deny policy | Deny applies to you too | Use the root user to fix the policy (root can edit bucket policy), and test denies with a narrow scope first |
| Object Lock delete fails | Retention or legal hold active | Wait for retention end, or use governance bypass with permission |

---

## 🔴 Level 3 - Architect: designing with it

### A layered security model for S3

```mermaid
flowchart TD
    O["Organization SCPs<br/>guardrails: no public, encryption required, deny delete in prod"] --> A["Account-level Block Public Access"]
    A --> B["Bucket: BPA, Owner enforced, bucket policy"]
    B --> E["Encryption: SSE-KMS + Bucket Key"]
    B --> N["Network: gateway endpoint + endpoint policy + SourceVpce condition"]
    B --> L["Object Lock + versioning + replication"]
    B --> M["Detection: CloudTrail data events, Macie, GuardDuty, Access Analyzer, Config"]
```

### Choosing an encryption strategy

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **SSE-S3** | Free, zero management, default | No key-level audit or separation of duty | General data without key-level requirements |
| **SSE-KMS, AWS managed key** | Audit trail via CloudTrail, no key admin | Cannot customise policy or share cross-account | Simple audit need in one account |
| **SSE-KMS, customer managed key** | Full control of policy, rotation, grants, revocation, cross-account sharing | Key admin work, KMS cost, throttling to plan for | Regulated data, multi-account sharing |
| **Per-tenant KMS keys** | Strong tenant isolation, per-tenant revocation | Many keys and cost | SaaS with strict isolation |
| **DSSE-KMS** | Two layers for compliance regimes | Higher cost | Specific mandates |
| **Client-side encryption** | Provider never sees plaintext | You manage keys, breaks server-side features (Athena, Macie, replication of meaning) | Highest sensitivity data |
| **SSE-C** | You hold keys | Operational burden, restricted on new buckets | Rare legacy |

### Identity strategy

- **Humans:** use IAM Identity Center with permission sets, not IAM users with long-lived keys.
- **Applications:** IAM roles for EC2, ECS tasks, EKS (Pod Identity or IRSA), and Lambda execution roles.
- **Cross-account:** the data account owns the bucket; consumers assume a role there, or access via bucket policy plus consumer IAM policies. Prefer role assumption plus **external ID** for third parties.
- **Fine-grained analytic access:** Lake Formation or S3 Access Grants.
- **Anonymous public content:** CloudFront with OAC, never a public bucket.
- **Attribute-based access (ABAC):** use object and principal tags in conditions so policies scale with team count.

### Org-level guardrails (SCPs and account settings)

Examples worth enforcing centrally:

- Deny `s3:PutBucketPublicAccessBlock` removal and `s3:PutAccountPublicAccessBlock` changes outside a security role.
- Deny `s3:PutBucketPolicy` that would allow public access (BPA already covers this).
- Deny creating buckets without encryption or outside approved Regions.
- Deny `s3:DeleteObjectVersion` and `s3:PutLifecycleConfiguration` on protected buckets.
- Require `aws:SecureTransport`.

### HA, DR and SLA from a security angle

- Replicate to a **separate account and Region** so account compromise does not delete both copies. Replicated KMS data needs a **key in the destination Region** (or a multi-Region key); the replication role needs permission on both keys.
- Protect against **destructive deletion**: versioning, Object Lock, no `DeleteObjectVersion` for apps, MFA Delete for the root path.
- KMS is a dependency: if a key is disabled or scheduled for deletion, **all data encrypted with it becomes unreadable**. Key deletion has a mandatory waiting period of 7 to 30 days; treat it as a high-risk action and alert on it.
- Keep break-glass access documented and tested.

### Networking

| Mechanism | What it gives you | Cost |
|---|---|---|
| **Gateway VPC endpoint** | Private route to S3 inside a Region, endpoint policy, no NAT data charges for S3 traffic | Free |
| **Interface endpoint (PrivateLink)** | Private IPs inside your VPC; reachable from on-premises over VPN or Direct Connect | Hourly plus per-GB |
| **Bucket policy with `aws:SourceVpce` / `aws:SourceVpc`** | Block access from outside your network | Free |
| **Access point with VPC-only network origin** | Same idea at the access point level | Free |
| **CloudFront + OAC** | Public delivery with a private origin | CloudFront pricing |

### Compliance mapping (typical)

| Need | S3 features |
|---|---|
| Encryption at rest and in transit | SSE-S3 or KMS, `aws:SecureTransport` |
| Audit | CloudTrail data events, server access logs, Config |
| WORM and retention | Object Lock compliance mode |
| Data residency | Choose Region, SCP to deny other Regions, no cross-Region replication |
| Sensitive data discovery | Macie |
| Separation of duties | Separate key administrators from key users; separate accounts for logs |

### Cost levers

1. **Bucket Keys** on SSE-KMS (large reduction of KMS request cost).
2. **Prefer SSE-S3** when you do not need key-level audit.
3. **Selective CloudTrail data events** (only sensitive buckets, filter on read or write).
4. **Macie scope** limited to buckets that need scanning, with sampling.
5. **Gateway endpoints** instead of NAT gateways for S3 traffic.
6. **Customer managed keys per environment**, not per bucket, unless isolation demands it.

### Quotas and limits

| Item | Note |
|---|---|
| Bucket policy size | 20 KB |
| Access points per account per Region | Quota exists (default in the thousands; check) |
| KMS request rates | Shared per account and Region, varies by key type; see KMS quotas |
| Lifecycle, Object Lock, replication | Each has its own limits; see the relevant docs |
| Presigned URL expiry | Up to 7 days with long-term IAM user credentials; shorter with role sessions (bounded by the session) |

### Alternatives and equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| IAM + bucket policy | IAM + uniform bucket-level access | Azure RBAC + SAS |
| SSE-S3 / SSE-KMS | Google-managed keys / Cloud KMS CMEK | Microsoft-managed keys / customer-managed keys |
| Object Lock | Bucket Lock retention | Immutable storage |
| Block Public Access | Public access prevention | Disable anonymous access |
| Presigned URL | Signed URL | SAS token |

### Anti-patterns

- **Public buckets** for convenience.
- **Using ACLs** instead of policies.
- **Long-lived IAM user access keys** in application code or CI.
- **Wildcard policies** (`s3:*` on `*`).
- **One giant bucket policy** that nobody can read; use access points.
- **Broad deny conditions** without exempting AWS service principals and break-glass roles.
- **SSE-KMS without Bucket Keys** on high-volume buckets.
- **No CloudTrail data events on crown-jewel buckets.**
- **Deleting the KMS key** (or letting its policy block everyone) while data still depends on it.
- **Believing encryption replaces access control.** SSE protects data at rest, not from an authorised caller.
- **Relying on S3 Select** or SSE-C features that are restricted for new customers or buckets, without checking current status.

---

## 🌍 Real-world example

**Story:** a healthcare analytics company stores patient-adjacent records in S3 and must prove encryption, controlled access and 6-year retention.

```mermaid
flowchart LR
    Apps["Analytics roles (VPC)"] -->|"Gateway endpoint"| AP["Access point: analytics<br/>VPC-only"]
    AP --> B["Bucket: BPA on, Owner enforced<br/>SSE-KMS + Bucket Key<br/>Versioning + Object Lock"]
    B -->|"CRR"| R["Vault bucket<br/>(DR account, second Region)"]
    B --> T["CloudTrail data events"] --> SIEM["Security account"]
    B --> MAC["Macie weekly scans"]
```

**Numbers:** 120 TB of data and about 40 million read requests a day. Without Bucket Keys the SSE-KMS request charges would have been significant (tens of millions of KMS calls a day) and they hit KMS throttling in tests; with Bucket Keys KMS calls dropped by roughly 99 percent in their measurement. Object Lock compliance mode with a 6-year default retention satisfied the retention rule. The replica account has no human write access, so even a compromise of the production account cannot delete both copies.

**Reasoning:** layers (SCP, BPA, endpoint, policy, encryption, lock, replication, detection) mean no single mistake exposes the data. Cost is controlled by Bucket Keys, selective data events, and gateway endpoints instead of NAT.

---

## 🧹 Clean up

```bash
# Remove test objects (use the console Empty button if versioning or lock is on)
aws s3 rm s3://my-bucket-123 --recursive

# Remove a lab bucket policy
aws s3api delete-bucket-policy --bucket my-bucket-123

# Delete the lab bucket
aws s3 rb s3://my-bucket-123

# Schedule deletion of the lab KMS key (7 days is the minimum waiting period) and delete its alias
aws kms delete-alias --alias-name alias/s3-lab-key --region us-east-1
aws kms schedule-key-deletion --key-id <KeyId> --pending-window-in-days 7 --region us-east-1

# Remove the account-level BPA only if you changed it for the lab (you normally should NOT)
rm -f secret.txt
```

Compliance-mode Object Lock objects **cannot be deleted** until retention ends; do not use compliance mode in a lab. For governance mode you need `s3:BypassGovernanceRetention` to delete early. Delete any access points (`aws s3control delete-access-point`) and the vault bucket from the Object Lock example if you created it.

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Turning off Block Public Access to "make it work" | Data leak | Presigned URLs or CloudFront OAC |
| Forgetting KMS permissions with SSE-KMS | `AccessDenied` that looks like an S3 problem | Grant `kms:Decrypt` and `GenerateDataKey` and fix the key policy |
| No Bucket Key on busy buckets | KMS cost and throttling | Enable Bucket Keys |
| Attaching a broad Deny without testing | Locks out admins and AWS services | Test on a sandbox bucket; add exemptions |
| Using IAM users with long-lived keys | Keys leak | Roles and Identity Center |
| Mixing bucket and object ARNs | Silent denies | `bucket` for bucket actions, `bucket/*` for objects |
| Compliance Object Lock in a test | Irreversible | Use governance in labs |
| Deleting a KMS key too early | Data permanently unreadable | Disable first, wait, then schedule deletion |
| Assuming default encryption re-encrypts old objects | It only applies to new uploads | Re-copy or use Batch Operations |
| Skipping data event logging on sensitive buckets | No proof of who read what | Enable CloudTrail data events |

---

## ✅ Check yourself

**Beginner**

1. What three security defaults do new S3 buckets have today?
2. Which wins: an explicit Deny or an Allow?
3. Why can a user with `s3:GetObject` still get `AccessDenied` on an SSE-KMS object?

**Architect**

4. A partner in another AWS account must read a prefix of an SSE-KMS encrypted bucket. List everything that must allow it.
5. Design protection so even a fully compromised production account cannot erase the only copy of audit data.

<details>
<summary>Answers</summary>

1. Block Public Access on, ACLs disabled (bucket owner enforced), and default SSE-S3 encryption for new objects.
2. An explicit Deny always wins.
3. SSE-KMS also needs permission to use the KMS key (`kms:Decrypt`), and the KMS key policy must allow the caller.
4. The partner's IAM policy (allow `s3:GetObject` on the prefix and `kms:Decrypt`), the bucket policy (allow the partner role or account), the KMS key policy (allow the partner), and no SCP, access point, VPC endpoint, or Block Public Access setting blocking it.
5. Cross-account and cross-Region replication to a locked-down archive account, versioning with Object Lock in compliance mode, no delete permissions for the source account in the destination, KMS key in the destination account, SCP guardrails, and CloudTrail logs sent to a separate security account.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. How does S3 evaluate access when there are multiple policies?</summary>

All applicable policies are evaluated together. Any explicit Deny wins. Otherwise an Allow is needed: within one account, an identity policy or bucket policy allow is enough; across accounts, both must allow. Block Public Access and SCPs can further restrict.
</details>

<details>
<summary>2. SSE-S3 vs SSE-KMS vs client-side?</summary>

SSE-S3: S3 manages keys, free, default. SSE-KMS: you control a KMS key, get audit logs and fine access control, pay KMS costs. Client-side: you encrypt before upload, so AWS never sees plaintext, at the cost of managing keys and losing server-side features.
</details>

<details>
<summary>3. What are S3 Bucket Keys?</summary>

A bucket-level key generated from your KMS key that S3 uses to create data keys for objects, greatly reducing calls to KMS and the associated cost and throttling.
</details>

<details>
<summary>4. How do you stop data exfiltration from inside a VPC?</summary>

Use a gateway VPC endpoint with an endpoint policy that lists only approved buckets, a bucket policy restricting `aws:SourceVpce`, no direct internet path, and logging.
</details>

<details>
<summary>5. What is Object Lock and how do modes differ?</summary>

WORM protection requiring versioning. Governance mode allows privileged bypass, compliance mode permits no deletion or shortening for any user until retention ends, and legal hold locks indefinitely until removed.
</details>

<details>
<summary>6. How do you give the public access to content safely?</summary>

Keep the bucket private with BPA on and serve through CloudFront using Origin Access Control, or give time-limited presigned URLs for specific objects.
</details>

---

## 📚 Official docs

- [Security best practices for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [Blocking public access to your Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [Protecting data with encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingEncryption.html)
- [Locking objects with Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [AWS KMS pricing](https://aws.amazon.com/kms/pricing/)

---

## 🔗 Related topics

- Previous: [046. S3 Lifecycle and Versioning](../046-s3-lifecycle-and-versioning/README.md)
- Next: [048. S3 Replication and Performance](../048-s3-replication-and-performance/README.md)
- Related: [044. Amazon S3](../044-s3/README.md)
- Related: [030. PrivateLink and VPC Endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)
- Related: [051. AWS Backup](../051-aws-backup/README.md)
