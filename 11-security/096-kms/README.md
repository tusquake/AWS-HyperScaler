# 096. AWS KMS (Key Management Service)

> AWS KMS creates and guards the encryption keys that protect your data in S3, EBS, RDS, Secrets Manager and hundreds of other services. You control who can use each key, and every use is logged.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** About $1 per customer managed key per month, prorated hourly (so cents for a short lab), plus tiny request charges; schedule the key for deletion at the end

All examples use **us-east-1** and the fake account id `123456789012`.

---

## 🧠 In plain English (real-world analogy)

Think of a **bank with a vault of master keys**, where you are never allowed to take a master key out of the building.

You bring a locked box of valuables to the bank's counter and say: "Please lock this with key number 7." The bank uses key 7 inside the vault, hands the locked box back, and never shows you key 7. Later you bring the box back and say: "Please unlock it." The bank checks your ID against the rules for key 7, unlocks it, and writes the visit in the visitor book.

A huge safe (your data) is too heavy to carry to the counter. So instead you use a **small personal padlock key** (a data key) to lock the safe at home, and ask the bank to lock **that small key** with the master key. You store the locked small key next to the safe. That trick is called **envelope encryption**.

| Bank analogy | KMS term |
|---|---|
| Master key inside the vault, never leaves | **KMS key** (stays inside hardware security modules) |
| The counter staff checking your ID against rules | **Key policy** and IAM |
| Small padlock key you use at home | **Data key** |
| Small key locked with the master key | **Encrypted data key** |
| Locking a safe at home with the small key, then lock the small key at the bank | **Envelope encryption** |
| Visitor book | **CloudTrail** logs of KMS calls |
| The label "key number 7" | **Key ID**, **ARN**, or **alias** |

> 💡 **Where the analogy breaks:** a bank vault is one building. KMS keys are regional and replicated for durability, and you can create **multi-Region keys** that are the same key material in several regions. Also, KMS never "holds" your data. It only locks and unlocks small pieces of data and keys.

---

## 🤔 Why does this exist?

- **Encryption is only as safe as its keys.** If keys sit in a config file next to the data, the encryption is useless. KMS keeps keys in tamper-resistant hardware and never gives out the raw key.
- **Compliance.** Regulations (PCI DSS, HIPAA, GDPR, SOC) expect key management, rotation, separation of duties and audit trails.
- **One consistent way to encrypt** across AWS. S3, EBS, RDS, DynamoDB, Lambda environment variables, Secrets Manager, CloudTrail, SQS, SNS and more all integrate with KMS.
- **Access control and audit in one place.** "Who can decrypt customer data?" becomes a policy you can read and a log you can query.
- **Revocation.** Disable or delete a key and the data it protects becomes unreadable. This is a powerful (and dangerous) control.

---

## ⚡ In one minute

- A **KMS key** (older name: customer master key, CMK) is a logical key. The raw key material lives inside FIPS-validated hardware and **never leaves unencrypted**.
- Three flavours: **AWS owned keys** (invisible, free, used by default by some services), **AWS managed keys** (`aws/s3`, `aws/ebs`..., created for you, rotated every year, you cannot edit their policy), and **customer managed keys** (you create them, you set the policy, rotation, deletion, and sharing).
- Directly, KMS encrypts/decrypts only small data (**up to 4 KB**). For bigger data use **envelope encryption** with **data keys** (`GenerateDataKey`). AWS services do this for you.
- Access = **key policy** (required, the primary control) plus **IAM policies** and **grants**. If the key policy does not allow it, IAM alone cannot.
- Keys have **aliases** like `alias/my-app-key`.
- **Automatic rotation** (for symmetric customer managed keys) creates new key material on a schedule (default every year) while keeping old material to decrypt old data.
- Deleting a key is **scheduled with a 7 to 30 day waiting period**. After it is gone, data encrypted under it is unrecoverable.
- Pricing: **$1 per customer managed key per month**, plus per-request charges, with a monthly free tier of requests (check the pricing page).

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **KMS key** | The logical encryption key resource in KMS (formerly called CMK) |
| **Key material** | The actual secret bytes of the key, kept inside KMS hardware |
| **Symmetric key** | One key both encrypts and decrypts (AES-256-GCM). The default and what most services use |
| **Asymmetric key** | A public/private pair (RSA or elliptic curve) for encrypt/decrypt or sign/verify |
| **HMAC key** | Key used to generate and verify message authentication codes |
| **AWS owned key** | Key owned and managed by an AWS service, not visible in your account |
| **AWS managed key** | Key in your account created by a service (`aws/s3`); AWS manages policy and rotation |
| **Customer managed key** | Key you create and control |
| **Key policy** | Resource policy on the key, the main permission document |
| **Grant** | A temporary, delegated permission to use a key (used by services like EBS) |
| **Alias** | A friendly name (`alias/my-app`) that points to a key |
| **Data key** | A key generated by KMS for you to encrypt big data locally |
| **Envelope encryption** | Encrypting data with a data key, then encrypting the data key with a KMS key |
| **Encryption context** | Extra key-value text you must supply again on decrypt; it binds ciphertext to its purpose and shows in logs |
| **Key rotation** | Replacing the key material on a schedule |
| **Multi-Region key** | A set of related keys with the same material in different regions (ids start `mrk-`) |
| **Key state** | Enabled, Disabled, PendingDeletion, PendingImport, Unavailable |
| **HSM** | Hardware security module, tamper-resistant key hardware |
| **Custom key store** | KMS keys backed by your own CloudHSM cluster or an external key manager |
| **ViaService** | A policy condition limiting key use to calls made through a specific AWS service |

---

## 🟢 Level 1 - Beginner: the basics

### What KMS does (and does not do)

KMS offers a small set of operations on keys:

| Operation | What it does |
|---|---|
| `Encrypt` / `Decrypt` | Lock/unlock up to 4 KB of data directly |
| `GenerateDataKey` | Give you a data key in two forms: plaintext, and encrypted under your KMS key |
| `ReEncrypt` | Move ciphertext from one KMS key to another without exposing plaintext |
| `Sign` / `Verify` | Digital signatures (asymmetric keys) |
| `GenerateMac` / `VerifyMac` | HMAC operations |
| `CreateGrant` | Delegate usage |

It does **not** store your data or secrets. It only protects keys and performs crypto operations on request.

### How envelope encryption works (the most important idea)

Calling KMS for every byte of a 10 GB file would be slow and impossible (4 KB limit). So:

1. Your app (or the AWS service) asks KMS: **`GenerateDataKey`** with your KMS key id.
2. KMS returns **two copies of a fresh data key**: one **plaintext**, one **encrypted** under your KMS key.
3. The app encrypts the big data locally with the **plaintext data key** (fast, AES), then **throws the plaintext key away from memory**.
4. The app stores the **encrypted data key** right beside the encrypted data.
5. To read later: send the encrypted data key to KMS **`Decrypt`**. KMS checks permissions, returns the plaintext data key, and the app decrypts the data.

Result: the KMS key never leaves KMS, big data is encrypted at full speed, and controlling access to the one KMS key controls access to all data under it.

```mermaid
flowchart LR
    APP["App or AWS service"] -->|"1 GenerateDataKey"| KMS["KMS<br/>holds the KMS key in HSMs"]
    KMS -->|"2 plaintext key + encrypted key"| APP
    APP -->|"3 encrypt data locally"| ENC["Encrypted data<br/>+ encrypted data key"]
    ENC -->|"4 later: send encrypted data key"| KMS
    KMS -->|"5 plaintext key (after policy check)"| APP
```

When you tick "encrypt with KMS" on an S3 bucket, EBS volume or RDS database, the service does all of these steps for you.

### The three kinds of keys

| | AWS owned | AWS managed | Customer managed |
|---|---|---|---|
| Visible in your account | No | Yes (`aws/s3` etc.) | Yes |
| You edit the key policy | No | No | **Yes** |
| Rotation | AWS decides | Every year, automatic | Automatic (configurable) or on demand, or manual |
| Cost | Free | No monthly fee; requests billed | **$1 per key per month** plus requests |
| Cross-account sharing | No | No | **Yes** |
| Disable / delete | No | No | **Yes** |
| Audit in CloudTrail | No | Yes | Yes |
| Use when | Default, no control needed | Quick start, simple needs | You need control, sharing, compliance |

### First hands-on: create a key, encrypt, decrypt

**Cost:** one customer managed key costs $1 a month, prorated hourly, so about a few cents for the lab. Requests are tiny.

**Console steps**

1. Open **KMS** in us-east-1, **Customer managed keys**, **Create key**.
2. **Key type:** Symmetric. **Key usage:** Encrypt and decrypt. Choose **Next**.
3. **Alias:** `my-first-key`. Description: "Learning key". Next.
4. **Key administrators:** choose your IAM user or role (admins manage the key but this does not let them use it for crypto unless you also allow it). Next.
5. **Key users:** choose the same principal for the lab. Next, review, **Finish**.

**CLI**

```bash
# 1. Create the key and an alias
aws kms create-key --description "Learning key" --region us-east-1
# note the KeyId in the output, for example 1234abcd-12ab-34cd-56ef-1234567890ab

aws kms create-alias \
  --alias-name alias/my-first-key \
  --target-key-id 1234abcd-12ab-34cd-56ef-1234567890ab \
  --region us-east-1

# 2. Encrypt a small text (CLI v2 expects base64 text by default, so use fileb or --cli-binary-format)
echo -n "my secret note" > note.txt
aws kms encrypt \
  --key-id alias/my-first-key \
  --plaintext fileb://note.txt \
  --query CiphertextBlob --output text \
  --region us-east-1 > note.enc.b64

# 3. Decrypt it back
aws kms decrypt \
  --ciphertext-blob fileb://<(base64 --decode < note.enc.b64) \
  --query Plaintext --output text \
  --region us-east-1 | base64 --decode
```

(On shells without process substitution, decode to a file first: `base64 --decode < note.enc.b64 > note.enc` then use `--ciphertext-blob fileb://note.enc`. On macOS, use `base64 -D` for decoding if `--decode` is not accepted.)

✅ **You should see:**

- `create-key` returns a `KeyMetadata` block with `KeyState: Enabled`, `KeySpec: SYMMETRIC_DEFAULT`, `KeyUsage: ENCRYPT_DECRYPT`.
- `encrypt` returns a long base64 string (`CiphertextBlob`) that looks nothing like your text.
- `decrypt` prints `my secret note`. You did not need to say which key to use; for symmetric keys the ciphertext carries the key id.

**What just happened?**

- You created a logical key in KMS and gave it a friendly alias.
- KMS encrypted your text with key material you never see. The result can only be unlocked by KMS, and only if policy allows it.
- Both calls were recorded in **CloudTrail** as `Encrypt` and `Decrypt` events.

---

## 🟡 Level 2 - Practitioner: using it for real

### How access works: key policy first

KMS is different from most AWS services. **A KMS key is not usable unless its key policy allows it** (directly, or by delegating to IAM).

Every default key policy has a statement like this:

```json
{
  "Sid": "EnableIAMPolicies",
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::123456789012:root" },
  "Action": "kms:*",
  "Resource": "*"
}
```

This does **not** mean "the root user can do everything". It means "this account may use IAM policies to grant access to this key". Without this statement, IAM permissions alone would have no effect on the key.

Three ways to grant use:

| Method | How | Best for |
|---|---|---|
| **Key policy only** | Principals named in the key policy | Cross-account, tight control |
| **Key policy + IAM policy** | Key policy delegates to IAM; IAM policies grant `kms:Decrypt` on the key ARN | Normal in-account use |
| **Grants** | Programmatic temporary permissions | AWS services acting on your behalf (EBS, RDS), short-lived access |

A sample **key policy** with separation of duties (administrators can manage, but not use; users can use, but not manage):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableIAMPolicies",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::123456789012:root" },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "KeyAdministrators",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::123456789012:role/my-key-admin" },
      "Action": [
        "kms:Create*", "kms:Describe*", "kms:Enable*", "kms:List*", "kms:Put*",
        "kms:Update*", "kms:Revoke*", "kms:Disable*", "kms:Get*", "kms:Delete*",
        "kms:TagResource", "kms:UntagResource", "kms:ScheduleKeyDeletion", "kms:CancelKeyDeletion"
      ],
      "Resource": "*"
    },
    {
      "Sid": "KeyUsers",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::123456789012:role/my-app-role" },
      "Action": [ "kms:Encrypt", "kms:Decrypt", "kms:ReEncrypt*", "kms:GenerateDataKey*", "kms:DescribeKey" ],
      "Resource": "*"
    }
  ]
}
```

Apply with `aws kms put-key-policy --key-id <id> --policy-name default --policy file://policy.json`. Careful: a bad policy can lock everyone out (including you). Always keep an admin path.

### Using KMS with other AWS services

| Service | What you choose | Notes |
|---|---|---|
| **S3** | SSE-KMS with a KMS key; **S3 Bucket Keys** reduce KMS requests | New objects are encrypted with SSE-S3 by default; choose SSE-KMS for audit and control |
| **EBS** | Encrypt volume with KMS key | Snapshots inherit; sharing needs key sharing |
| **RDS / Aurora** | Choose key at creation time | Cannot change key of an existing unencrypted DB without snapshot copy |
| **DynamoDB** | AWS owned (default), AWS managed, or customer managed | |
| **Secrets Manager** | Default `aws/secretsmanager` or your key | Customer managed key needed for cross-account secrets |
| **Lambda** | Encrypt environment variables | |
| **CloudTrail / CloudWatch Logs** | Encrypt logs with CMK | Key policy must allow the service |
| **SQS / SNS** | SSE-KMS | Producers/consumers need key permissions |

For service use, add the condition **`kms:ViaService`** to key-policy statements so the key can be used only through that service:

```json
"Condition": {
  "StringEquals": { "kms:ViaService": "s3.us-east-1.amazonaws.com" }
}
```

### Mini scenario 1: envelope encrypt a file

```bash
# Ask KMS for a data key
aws kms generate-data-key \
  --key-id alias/my-first-key \
  --key-spec AES_256 \
  --region us-east-1
# returns Plaintext (base64), CiphertextBlob (base64), KeyId
```

Your app encrypts the file with the `Plaintext` key (for example using the AWS Encryption SDK, `openssl`, or a library), saves the `CiphertextBlob` with the encrypted file, and **erases the plaintext key**. In real code, use the **AWS Encryption SDK** (it does this correctly, including key caching and format) rather than hand-rolling crypto.

### Mini scenario 2: encryption context

The encryption context is extra non-secret data that must match on decrypt. It prevents someone from taking a ciphertext from one place and decrypting it in another.

```bash
aws kms encrypt --key-id alias/my-first-key \
  --plaintext fileb://note.txt \
  --encryption-context tenant=acme,purpose=invoice \
  --query CiphertextBlob --output text --region us-east-1
# decrypt must pass the exact same --encryption-context or it fails
```

Because the context appears in CloudTrail logs, never put secrets in it. You can also write policy conditions on it (`kms:EncryptionContext:tenant`).

### Mini scenario 3: rotation

```bash
# Turn on automatic rotation, every 365 days (customer managed symmetric key)
aws kms enable-key-rotation --key-id alias/my-first-key --region us-east-1
aws kms get-key-rotation-status --key-id alias/my-first-key --region us-east-1
```

Facts:

- Rotation creates **new key material**, while **old material is kept** so older ciphertext still decrypts. The key id, ARN and alias do **not** change, so applications are unaffected.
- The default period is one year; a custom rotation period (a range from 90 days up to several years) and on-demand rotation exist for symmetric keys. Check the current rotation documentation for exact limits.
- Rotation adds a charge for the first and second rotations ($1/month each, prorated); later rotations are not billed.
- **Not all key types rotate automatically.** Asymmetric, HMAC, imported-material and custom-key-store keys do not use automatic rotation. For those, create a new key and point the alias at it (**manual rotation**).
- Rotation does **not re-encrypt existing data**. Existing data keys stay encrypted under the old material, which KMS still holds.

### Mini scenario 4: share a key with another account

Account `123456789012` owns the key; account `111122223333` needs to decrypt.

1. In the **key policy**, add the other account (or a role in it) as a principal with the needed actions.
2. In account `111122223333`, an **IAM policy** on the role must also allow `kms:Decrypt` on the key ARN. Both sides must allow it for cross-account access.
3. Cost of requests is billed to the account making the calls.

Only **customer managed keys** can be shared. AWS managed keys cannot be used across accounts, which is why services like cross-account encrypted S3 replication or snapshot sharing require a customer managed key.

### Aliases

```bash
aws kms list-aliases --region us-east-1
aws kms update-alias --alias-name alias/my-app-key --target-key-id <new-key-id> --region us-east-1
```

Use aliases in application config so you can change the key behind the name (manual rotation) without code changes. Do not rely on aliases for security: control access by key ARN and policy conditions (`kms:ResourceAliases` exists but understand the pitfalls before using it).

### Multi-Region keys

A **multi-Region key** has a primary and replicas with the **same key id and material** (ids start with `mrk-`) in different regions. Encrypt in one region, decrypt in another without calling across regions. Use for global tables, cross-region disaster recovery, and global data encryption. Each replica is separately managed and billed as a key; policies are per replica.

```bash
aws kms create-key --multi-region --description "Global key" --region us-east-1
aws kms replicate-key --key-id mrk-1234abcd12ab34cd56ef1234567890ab \
  --replica-region eu-west-1 --region us-east-1
```

### Troubleshooting

| Symptom (error) | Likely cause | Fix |
|---|---|---|
| `AccessDeniedException ... not authorized to perform kms:Decrypt` | Key policy or IAM policy does not allow it, or a condition fails | Check both key policy and role policy; check `kms:ViaService`, encryption context |
| `KMSInvalidStateException ... key is disabled / pending deletion` | Key state is not Enabled | Enable it or cancel deletion |
| `InvalidCiphertextException` | Wrong key, wrong encryption context, corrupted data, or wrong region | Decrypt in the same region (unless multi-Region), match context |
| S3 upload fails with `kms:GenerateDataKey` denied | Uploader lacks permission on the key | Grant `kms:GenerateDataKey` and `kms:Decrypt` to the uploader |
| `ThrottlingException` / rate exceeded | KMS request quota per region reached | Use S3 Bucket Keys, data key caching, request quota increase, reduce chatty calls |
| Cannot share encrypted snapshot | Encrypted with AWS managed key | Re-encrypt with a customer managed key and share the key |
| Locked out after a policy edit | Key policy removed all admin access | Contact AWS Support (the account root can still change the key policy if the root statement remains) |
| Service cannot use key | Key policy missing service principal or grant | Add permissions for the service (see service docs) |
| Cross-region decrypt fails | Single-Region key | Use multi-Region key or copy/re-encrypt data in destination region |

### Monitoring

- **CloudTrail** logs every KMS API call (`Encrypt`, `Decrypt`, `GenerateDataKey`, `DisableKey`, `ScheduleKeyDeletion`, `PutKeyPolicy`). Build alarms (via EventBridge or metric filters) on `ScheduleKeyDeletion`, `DisableKey`, `PutKeyPolicy`, and a burst of `AccessDenied`.
- **CloudWatch metrics** for KMS cover things like key rotation and import expiration (see docs). Request rates are visible in Service Quotas and CloudTrail.
- **AWS Config** has managed rules such as `cmk-backing-key-rotation-enabled` to check rotation.
- **Security Hub** and **IAM Access Analyzer** flag keys shared externally.

### Cost model

- **$1 per customer managed key per month** (prorated hourly), same for symmetric, asymmetric, HMAC keys. Multi-Region replicas count as separate keys.
- **Request charges** per 10,000 API calls (for example symmetric operations about $0.03 per 10,000; asymmetric signing costs more). A monthly free tier of 20,000 requests exists (not covering some asymmetric operations).
- **Rotation:** $1/month for each of the first two rotations, then free.
- **Free:** AWS managed and AWS owned keys have no monthly fee (requests to AWS managed keys are still billed); keys in PendingDeletion state are not billed.
- **Custom key stores** add CloudHSM or external-store costs.
- Check the KMS pricing page for current figures.

---

## 🔴 Level 3 - Architect: designing with it

### Key hierarchy and design questions

| Question | Options |
|---|---|
| How many keys? | One per **data classification**, per **application**, or per **team/environment**. Not one per object. |
| Whose key? | AWS owned (no control) vs AWS managed vs customer managed |
| Where do keys live? | Same account as workload, or a central security account that shares keys |
| Who administers and who uses? | Separate roles: key administrators, key users, auditors |
| Which region? | Single-Region by default; multi-Region only where required |
| How do you rotate? | Automatic for symmetric; manual with alias swap for others |

**Rule of thumb:** one customer managed key per **application per environment** (for example `prod-orders-s3`, `prod-orders-rds`) balances blast radius, cost ($1/month is cheap) and administration. Do not use one giant shared key for the organisation; one policy mistake would affect everything.

### Trade-offs table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| AWS owned keys | Free, zero effort | No control, no visibility, no key-level audit | Low-sensitivity data |
| AWS managed keys (`aws/s3`) | Easy, rotated yearly, audit in CloudTrail | Policy not editable, cannot share cross-account, cannot disable | Quick compliance start inside one account |
| Customer managed key | Full control, cross-account, disable/delete, custom policy, rotation options | $1/key, policy management risk, request costs and throttling | Regulated data, shared data, strong separation of duties |
| Multi-Region key | Same key across regions, fast DR and global apps | Replicas are separate resources, policies per region | Cross-region replication/DR |
| Imported key material (BYOK) | You hold a copy of the key, can expire/delete material | You must secure and manage the original; no automatic rotation | Policies demanding customer-generated keys |
| Custom key store (CloudHSM) | Single-tenant HSM you control, FIPS 140-2 level 3 | Cost (HSM cluster), availability is on you | Strict regulatory HSM requirements |
| External key store (XKS) | Keys never in AWS | Latency, dependency on your key manager, complexity | Data sovereignty rules requiring keys outside AWS |
| Client-side encryption (Encryption SDK + KMS) | Data encrypted before it reaches AWS service | App complexity | Zero-trust of service-side encryption |
| SSE-S3 instead of SSE-KMS | No KMS cost, no throttling | No per-key audit or policy | Public-ish or low-risk data |

### Reliability, HA and DR

- KMS is a **regional, highly available** service; keys are **durable** (key material is stored encrypted in multiple AZs). AWS publishes an SLA for KMS (check the SLA page for the current percentage).
- **Deleting a key is irreversible after the waiting period** (7 to 30 days). The waiting period is a safety net; the key is unusable immediately (PendingDeletion). Always alarm on `ScheduleKeyDeletion` and consider **disabling** first to see what breaks.
- **KMS is on the data path.** If a service encrypted with a KMS key cannot reach KMS, decrypting stops (for example new EBS attach or RDS restart). Design for this: use **S3 Bucket Keys**, data key caching in the Encryption SDK, and enough quota.
- **DR across regions:** a single-Region key in a failed region means encrypted data there is unavailable. Use **multi-Region keys** or re-encrypt data into a destination-region key during replication (S3 CRR and snapshot copy allow specifying a destination key).
- **Quotas on request rates** per account per region (shared across all keys and services, symmetric requests in the thousands per second; check the quotas page, as limits differ by region). High-throughput S3, DynamoDB or Lambda workloads can hit throttles. Mitigate with Bucket Keys, caching, and quota increases.

### Security and IAM design

1. **Separation of duties.** Key administrators cannot use keys for crypto (remove `Encrypt/Decrypt` from them), and users cannot change policy.
2. **Least privilege on key policies.** Name specific roles, not whole accounts, where possible. Avoid `Principal: "*"` unless guarded by strict conditions (`aws:PrincipalOrgID`, `kms:ViaService`, `kms:CallerAccount`).
3. **Use conditions**: `kms:ViaService` (only via S3, for example), `kms:EncryptionContext:*`, `aws:PrincipalOrgID` for organisation-wide sharing.
4. **Prevent key destruction.** SCPs that deny `kms:ScheduleKeyDeletion`, `kms:DisableKey` and `kms:PutKeyPolicy` except for a break-glass security role.
5. **Central security account** owns sensitive keys, shares with workload accounts, and logs everything to a protected log account.
6. **Grants hygiene.** Review `list-grants`; retire grants when no longer needed.
7. **Do not log or store plaintext data keys.** Zero them in memory after use.
8. **Cross-account** needs both sides' permission. Test with the actual service.
9. **Asymmetric keys** for signing: restrict `Sign` to the signing service role, and publish only the public key.
10. **Monitor**: EventBridge rules on KMS administrative events, GuardDuty and Access Analyzer for anomalous use or external sharing.

### The "crypto-shredding" pattern

Encrypt each tenant's data with its own key (or a data key wrapped by a per-tenant key). To delete the tenant permanently, delete the key. Data in backups becomes unreadable too. Trade-off: number of keys ($1 each) and complexity; for many tenants use **envelope encryption with per-tenant data keys wrapped by one KMS key per environment**, storing tenant data keys in your own table, and add encryption context `tenant=<id>`.

### Cost levers

| Lever | Effect |
|---|---|
| **S3 Bucket Keys** | Cut KMS request costs and throttling for S3 SSE-KMS dramatically (often up to about 99% fewer requests) |
| Data key caching (Encryption SDK) | Fewer `GenerateDataKey` calls |
| One key per app/env, not per object or user | Keeps monthly key fees low |
| Use AWS managed keys where policy control is unnecessary | No monthly fee |
| Avoid unnecessary multi-Region replicas | Each is a $1 key |
| Schedule deletion for unused keys | Stop the $1/month charge (but verify no data depends on it) |
| Avoid asymmetric signing per request at high volume | Higher per-request price |

### Limits and facts to know

- Direct `Encrypt`: plaintext up to **4,096 bytes**. Larger data needs envelope encryption.
- Key policy document size limit: 32 KB.
- Aliases per key and per account/region have quotas (check Service Quotas).
- Customer managed keys per account per region: default quota in the thousands (check).
- Key deletion waiting period: **7 to 30 days** (default 30).
- Rotation: automatic for symmetric customer managed keys; AWS managed keys rotate every year automatically; a custom rotation period option exists for customer managed keys (check current documented range); on-demand rotation possible with limits.
- Disabled or pending-deletion keys cannot encrypt or decrypt.
- A key's **region cannot be changed**; use multi-Region keys when you need the same key in several regions.
- Key state is recorded in CloudTrail; key usage by services appears with the service as caller and through grants.

### When NOT to use KMS directly

- To store **application secrets** (database passwords). Use **Secrets Manager** or **Parameter Store** (they use KMS underneath).
- To encrypt **big data in app code by calling Encrypt repeatedly**. Use envelope encryption.
- When you need **line-rate crypto at extreme throughput** per object (for example millions of requests per second) without caching; plan quotas or use data keys.
- Where you need **keys fully outside AWS**: consider XKS or on-premises HSMs, with latency trade-offs.
- For **TLS certificates**: use ACM, which manages certificate private keys.

### Equivalents in other clouds

| AWS | GCP | Azure |
|---|---|---|
| KMS (customer managed key) | Cloud KMS (CryptoKey) | Azure Key Vault (keys) |
| CloudHSM / custom key store | Cloud HSM | Azure Key Vault Managed HSM / Dedicated HSM |
| External key store (XKS) | Cloud External Key Manager (EKM) | Key Vault with external HSM integrations |
| Multi-Region keys | Multi-region key rings (location choice) | Key Vault with geo-replication/paired regions |
| Envelope encryption + data keys | Same pattern, `Encrypt` on DEKs | Same pattern, wrap/unwrap key operations |

### Anti-patterns

- One shared key for the whole organisation, with a broad policy.
- Leaving the default "all IAM principals in the account" trust unreviewed, so anyone with `kms:*` in IAM can use the key.
- Key administrators also being key users (no separation of duties).
- Scheduling deletion of a key without checking dependent data (S3 objects, snapshots, secrets).
- Not alarming on `DisableKey`, `ScheduleKeyDeletion` and `PutKeyPolicy`.
- Hand-rolled crypto instead of the Encryption SDK.
- Putting sensitive data in encryption context.
- Using SSE-KMS on a very high request rate S3 workload without Bucket Keys, then hitting throttles.
- Sharing encrypted snapshots or AMIs encrypted with AWS managed keys (impossible) at the last minute.
- Disabling rotation "because it is extra cost" (the cost is small) or assuming rotation re-encrypts data (it does not).

---

## 🌍 Real-world example

**PayLane** (fictional) processes card tokens for 200 merchants. Requirements: encrypt everything at rest, separate duties, and delete a merchant's data on request.

Design:

```mermaid
flowchart TD
    subgraph SEC["Security account"]
        K1["prod-payments-s3 key"]
        K2["prod-payments-rds key"]
        K3["prod-payments-secrets key"]
    end
    subgraph APP["Workload account"]
        S3[("S3 bucket<br/>SSE-KMS + Bucket Key")]
        RDS[("Aurora<br/>encrypted with K2")]
        SM["Secrets Manager<br/>encrypted with K3"]
        APPR["App role"]
    end
    K1 --> S3
    K2 --> RDS
    K3 --> SM
    APPR -->|"Decrypt via service only"| K1
    CT["CloudTrail"] --> AL["EventBridge alarm on<br/>DisableKey, ScheduleKeyDeletion,<br/>PutKeyPolicy"]
```

- **Three customer managed keys** in a central security account, each with a key policy: admins (security team) cannot decrypt, the app role can use the key only `ViaService` for S3, RDS or Secrets Manager.
- **S3 Bucket Keys on**, reducing KMS requests from about 40 million a month to well under 1 million, cutting request cost and avoiding throttling at peak 3,000 requests/second.
- **Automatic rotation** on, yearly.
- An **SCP** blocks `kms:ScheduleKeyDeletion` and `kms:DisableKey` except for the break-glass role.
- Per-merchant card-token blobs use **envelope encryption** with a per-merchant data key wrapped by the `prod-payments-s3` key with encryption context `merchant=<id>`. Merchant deletion removes their data key row, making their blobs permanently unreadable (crypto-shredding), including in backups.
- Cost: three keys at $1/month each = $3 per month for key fees, plus request charges of a few dollars. The audit evidence came directly from CloudTrail and Config rules.

---

## 🧹 Clean up

KMS keys cannot be deleted instantly. You schedule deletion with a waiting period (minimum 7 days). The key becomes unusable and stops being billed while in `PendingDeletion`.

```bash
# Remove the alias first
aws kms delete-alias --alias-name alias/my-first-key --region us-east-1

# Schedule deletion of the key (7 days is the minimum)
aws kms schedule-key-deletion \
  --key-id 1234abcd-12ab-34cd-56ef-1234567890ab \
  --pending-window-in-days 7 \
  --region us-east-1

# Changed your mind within the window?
aws kms cancel-key-deletion --key-id 1234abcd-12ab-34cd-56ef-1234567890ab --region us-east-1

# Multi-Region replicas: schedule deletion for each replica (and the primary last)
# Also delete local files used in the lab
rm -f note.txt note.enc note.enc.b64
```

Before scheduling deletion, make sure nothing important was encrypted with this key. After the waiting period, anything encrypted only under this key is permanently unreadable.

---

## ⚠️ Common mistakes

1. **Deleting a key that still protects data.** Irreversible after the waiting period.
2. **Forgetting both sides for cross-account** (key policy and IAM).
3. **Locking yourself out** with a key policy edit.
4. **Assuming rotation re-encrypts existing data.** It does not.
5. **Using SSE-KMS on busy S3 without Bucket Keys**, leading to cost and throttling.
6. **Mixing admin and user roles** on a key.
7. **Using AWS managed keys, then needing to share snapshots or secrets across accounts.**
8. **Putting secrets in the encryption context** (it is logged).
9. **Decrypting in the wrong region** with a single-Region key.
10. **Not alarming on `ScheduleKeyDeletion`/`DisableKey`.**

---

## ✅ Check yourself

**Beginner**

1. What is envelope encryption and why is it used?
2. What is the difference between AWS managed and customer managed keys?
3. How large can the plaintext be for a direct `Encrypt` call?

<details><summary>Answers</summary>

1. You encrypt data locally with a data key, then encrypt the data key with a KMS key and store both. It lets you protect large data quickly while the KMS key never leaves KMS.
2. AWS managed keys are created and managed by AWS for a service (policy not editable, yearly rotation, not shareable). Customer managed keys are created by you, with editable policy, optional rotation settings, cross-account sharing, and disable/delete, at $1 per month per key.
3. Up to 4 KB (4,096 bytes).
</details>

**Architect**

4. A team wants a single KMS key for all accounts and all data. How do you respond?
5. A key was scheduled for deletion by mistake 3 days ago (30-day window). What do you do, and how do you prevent it in future?

<details><summary>Answers</summary>

4. Recommend keys per application and environment (and data classification), with separation of duties and tight key policies, to limit blast radius and permit different access patterns. One shared key means one misconfiguration or deletion hits everything. The extra cost ($1/month per key) is trivial.
5. Cancel the deletion with `cancel-key-deletion` (the key goes to Disabled, so re-enable it), then investigate via CloudTrail. Prevent it with SCPs denying `ScheduleKeyDeletion`/`DisableKey` except for a break-glass role, EventBridge alarms on those events, and a mandatory disable-first procedure with a waiting period of 30 days.
</details>

---

## 🎤 Interview questions

<details><summary>1. Explain envelope encryption and how KMS is used in it.</summary>

The app calls `GenerateDataKey`, receives plaintext and encrypted copies of a data key, encrypts data locally with the plaintext key, discards it, and stores the encrypted data key with the data. To decrypt, it asks KMS to decrypt the data key, then decrypts the data locally.
</details>

<details><summary>2. How are KMS permissions evaluated?</summary>

The key policy is mandatory and primary. IAM policies only take effect if the key policy allows the account to delegate to IAM (the `root` statement). Grants and conditions (`kms:ViaService`, encryption context) refine it. Cross-account access requires both the key policy and the caller's IAM policy to allow.
</details>

<details><summary>3. What does key rotation do and what does it not do?</summary>

It creates new key material under the same key id and keeps old material to decrypt older data. It does not re-encrypt existing data, and it does not apply to all key types (asymmetric, HMAC, imported-material keys need manual rotation).
</details>

<details><summary>4. How do you reduce KMS costs and throttling with S3?</summary>

Enable S3 Bucket Keys so S3 uses a bucket-level key derived from your KMS key and makes far fewer KMS calls, and consider SSE-S3 for data that does not need key-level control.
</details>

<details><summary>5. When do you use multi-Region keys?</summary>

When you need to encrypt in one region and decrypt in another without cross-region calls: DR, global tables, active-active apps. Replicas share material and key id but have separate policies and billing.
</details>

<details><summary>6. What protects against accidental or malicious key deletion?</summary>

The 7 to 30 day waiting period, disabling before deleting, SCPs, restricted admin roles, EventBridge alarms on `ScheduleKeyDeletion` and `DisableKey`, and CloudTrail review.
</details>

---

## 📚 Official docs

- [KMS pricing](https://aws.amazon.com/kms/pricing/)
- [AWS Key Management Service developer guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [Key policies in AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html)
- [Rotating AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)
- [kms (AWS CLI reference)](https://docs.aws.amazon.com/cli/latest/reference/kms/index.html)

---

## 🔗 Related topics

- Previous: [095 Managed Prometheus, Grafana and OpenTelemetry](../../10-observability/095-managed-prometheus-grafana-and-opentelemetry/README.md)
- Next: [097 Secrets Manager and Parameter Store](../097-secrets-manager-and-parameter-store/README.md)
- Related: [S3 security and encryption](../../05-storage-and-databases/047-s3-security-and-encryption/README.md)
- Related: [EBS snapshots](../../04-compute/038-ebs-snapshots/README.md)
- Related: [CloudTrail](../../10-observability/092-cloudtrail/README.md)
- Related: [Policies and JSON](../../02-iam-and-identity/015-policies-and-json/README.md)
