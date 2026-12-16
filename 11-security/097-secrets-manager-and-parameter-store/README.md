# 097. Secrets Manager and Parameter Store

> Secrets Manager stores and automatically rotates sensitive values like database passwords and API keys. Parameter Store (in Systems Manager) holds configuration and cheap secrets in a simple tree.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** Under $1 (Secrets Manager is about $0.40 per secret per month, prorated; standard Parameter Store parameters are free; delete everything at the end; check the pricing pages)

All examples use **us-east-1** and the fake account id `123456789012`.

---

## 🧠 In plain English (real-world analogy)

Think of two places in an office.

1. A **locked safe with a security guard** (Secrets Manager). Only people on the guest list may open it. The guard writes down who opened it, and even **changes the combination every month** and tells the right people. It costs a little for each safe.
2. A **well-organised filing cabinet** (Parameter Store). Folders like `/shop/prod/` and `/shop/dev/` hold settings: timeouts, feature flags, URLs. Some drawers have a lock (SecureString). It is simple and mostly free, but it will not change combinations for you.

You would never leave the bank password on a sticky note on the monitor (hard-coded in code). You keep it in the safe, and staff ask the guard when they need it.

| Office analogy | AWS term |
|---|---|
| Safe with a guard | **Secrets Manager** secret |
| Guest list | **IAM** policy and **resource policy** |
| Guard changes combinations on schedule | **Automatic rotation** |
| Combination history (current, previous) | **Versions and staging labels** (`AWSCURRENT`, `AWSPREVIOUS`) |
| Filing cabinet folders | **Parameter Store hierarchy** (`/shop/prod/db-url`) |
| Locked drawer | **SecureString** parameter (encrypted with KMS) |
| Locksmith who makes the physical locks | **KMS** keys |
| Visitor book | **CloudTrail** logs |

> 💡 **Where the analogy breaks:** the safe and the cabinet do not stop a person who already has permission and copies the value. Anyone allowed to read the secret can leak it, so least privilege and short-lived access still matter.

---

## 🤔 Why does this exist?

- **Hard-coded secrets leak.** Passwords in source code, config files or container images end up in Git history, logs and screenshots.
- **Shared long-lived passwords never get changed**, because changing them breaks apps. Rotation needs automation.
- **Different environments need different values** (dev, staging, prod) without code changes.
- **Audit.** "Who read the production database password last week?" must be answerable.
- **Centralised control.** Revoke access in one place instead of redeploying apps.
- **Config is not secret but still needs a home.** Feature flags, URLs and sizes belong in Parameter Store, not in code.

---

## ⚡ In one minute

- **AWS Secrets Manager:** stores secrets (up to **64 KB**: 65,536 bytes), encrypts with **KMS**, supports **automatic rotation** (built-in for RDS and other databases, custom Lambda for anything else), **versioning**, **resource policies**, and **multi-Region replication**. Price: **$0.40 per secret per month** plus **$0.05 per 10,000 API calls**.
- **SSM Parameter Store:** stores **parameters** in a path hierarchy. Types: `String`, `StringList`, `SecureString` (KMS encrypted). **Standard tier is free** (up to 10,000 parameters, 4 KB each); **advanced tier** has higher limits (100,000 parameters, 8 KB, policies like expiration) and is billed.
- **Rotation is the big difference:** Secrets Manager rotates for you; Parameter Store does not.
- Apps fetch secrets **at run time** using IAM (never keys in code), usually from ECS, EKS, Lambda or EC2 roles.
- Both integrate with **ECS task definitions, Lambda, CloudFormation, EKS, CodeBuild** and more.
- Rule of thumb: **secrets that need rotation or cross-account sharing, use Secrets Manager. Plain config and low-risk secrets, use Parameter Store.**

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Secret** | A sensitive value (password, API key, certificate, JSON of credentials) stored in Secrets Manager |
| **Secret version** | One saved value of the secret, identified by a version id and labels |
| **Staging label** | A tag on a version: `AWSCURRENT` (live), `AWSPREVIOUS` (last), `AWSPENDING` (being rotated in) |
| **Rotation** | Changing the secret value on a schedule and updating the target system |
| **Rotation Lambda** | A function that performs the four rotation steps |
| **Managed rotation** | Rotation run by the AWS service for you (for example RDS master user secrets) |
| **Resource policy** | Policy attached to the secret itself; used for cross-account access |
| **Replica secret** | A copy of a secret in another region |
| **Recovery window** | 7 to 30 days between "delete" and permanent removal |
| **Parameter** | One configuration item in Parameter Store (name + value + type) |
| **Hierarchy / path** | Names like `/app/prod/db/host` that group parameters |
| **SecureString** | A parameter whose value is encrypted with KMS |
| **Standard / Advanced tier** | Parameter Store size/count/feature levels; advanced costs money |
| **Parameter policy** | Advanced-tier feature, such as expiration or notification |
| **Dynamic reference** | CloudFormation syntax that pulls a secret or parameter at deploy time |
| **Caching client** | Library that caches secrets locally to cut API calls and latency |
| **Systems Manager (SSM)** | AWS service family; Parameter Store is one of its capabilities |

---

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

A secret in Secrets Manager is not stored as plain text. When you create it:

1. You pick a **KMS key** (default `aws/secretsmanager`, or your own customer managed key).
2. Secrets Manager asks KMS for a **data key**, encrypts your secret value with it, and stores the **ciphertext** (envelope encryption, as in the KMS topic).
3. When an application calls `GetSecretValue`, the service checks **IAM and the resource policy**, asks KMS to decrypt the data key (KMS checks **its** policy too), and returns the plaintext over TLS.
4. Every call is logged in **CloudTrail**.

So reading a secret needs **two permissions**: `secretsmanager:GetSecretValue` on the secret, and `kms:Decrypt` on the key (if you use a customer managed key; the default AWS managed key allows it through the service automatically).

Parameter Store works the same way for `SecureString`: the value is encrypted with a KMS key, and reading with decryption needs `ssm:GetParameter` plus `kms:Decrypt`.

```mermaid
flowchart LR
    APP["App role<br/>(ECS task, Lambda, EC2)"] -->|"GetSecretValue"| SM["Secrets Manager"]
    SM -->|"checks IAM +<br/>resource policy"| SM
    SM -->|"Decrypt data key"| KMS["KMS key"]
    SM -->|"plaintext over TLS"| APP
    ROT["Rotation Lambda<br/>on schedule"] -->|"change password"| DB[("Database")]
    ROT -->|"store new version"| SM
    SM -.->|"log"| CT["CloudTrail"]
```

### How rotation works (the clever part)

Rotation uses **staging labels** so there is never a moment with no valid password:

1. **createSecret:** create a new version with a new random password, labelled `AWSPENDING`.
2. **setSecret:** the rotation function changes the password in the **database** to the new value.
3. **testSecret:** the function logs in with the new password to prove it works.
4. **finishSecret:** move the label `AWSCURRENT` to the new version (the old version becomes `AWSPREVIOUS`).

Apps that ask for `AWSCURRENT` get the new password. Apps that cached the old one for a few minutes may still work for a while if the database still accepts the previous credentials (this depends on the rotation strategy; see Level 3).

### Secrets Manager vs Parameter Store

| | Secrets Manager | Parameter Store |
|---|---|---|
| Main purpose | Secrets that need lifecycle (rotation) | Configuration and simple secrets |
| Automatic rotation | **Yes** (built-in for RDS, Redshift, DocumentDB; Lambda for others) | No (you build it) |
| Cost | $0.40/secret/month + $0.05 per 10,000 calls | Standard tier free; advanced tier billed; higher-throughput option billed |
| Max size | 64 KB | 4 KB standard, 8 KB advanced |
| Count limit | Very high (check quota) | 10,000 standard, 100,000 advanced per account per region |
| Cross-account | Yes, resource policy | Advanced tier sharing via AWS RAM (standard no) |
| Multi-Region replication | **Built in** | No (copy yourself) |
| Versioning | Yes (staging labels) | Yes (version numbers, labels, history up to 100 versions) |
| Hierarchy | Names with slashes (flat otherwise) | **Yes**, true path hierarchy, `get-parameters-by-path` |
| Encryption | Always KMS | Optional (SecureString) |

### First hands-on: store a secret and read it

**Cost:** one secret for under an hour is a few cents or less. Parameter Store standard is free.

**Console steps: Secrets Manager**

1. Open **Secrets Manager** in us-east-1, **Store a new secret**.
2. **Secret type:** Other type of secret. Add key/value pairs `username` = `appuser` and `password` = `S3cr3t-Demo-Only` (fake, for the lab).
3. **Encryption key:** default `aws/secretsmanager`. Next.
4. **Secret name:** `demo/my-app/db`. Next.
5. **Rotation:** leave off for this lab. Next, then **Store**.

**CLI**

```bash
# Create
aws secretsmanager create-secret \
  --name demo/my-app/db \
  --description "Demo database login" \
  --secret-string '{"username":"appuser","password":"S3cr3t-Demo-Only"}' \
  --region us-east-1

# Read
aws secretsmanager get-secret-value \
  --secret-id demo/my-app/db \
  --query SecretString --output text \
  --region us-east-1

# Update (creates a new version, moves AWSCURRENT)
aws secretsmanager put-secret-value \
  --secret-id demo/my-app/db \
  --secret-string '{"username":"appuser","password":"N3w-Demo-Only"}' \
  --region us-east-1

# List versions and labels
aws secretsmanager list-secret-version-ids --secret-id demo/my-app/db --region us-east-1
```

Note: typing secrets on the command line leaves them in your shell history. For real secrets, read them from a file with `--secret-string file://secret.json` and clean the file, or let the service generate the value (`get-random-password`, or the RDS managed option).

**Parameter Store**

```bash
# A plain config value
aws ssm put-parameter --name /demo/my-app/log-level --value INFO --type String --region us-east-1

# An encrypted value (uses the default aws/ssm key unless you pass --key-id)
aws ssm put-parameter --name /demo/my-app/api-key --value "demo-key-123" \
  --type SecureString --region us-east-1

# Read (add --with-decryption for SecureString)
aws ssm get-parameter --name /demo/my-app/api-key --with-decryption \
  --query Parameter.Value --output text --region us-east-1

# Read the whole folder
aws ssm get-parameters-by-path --path /demo/my-app --with-decryption --recursive --region us-east-1
```

✅ **You should see:**

- `get-secret-value` returns the JSON string, and the response includes `VersionStages: ["AWSCURRENT"]`.
- After `put-secret-value`, `list-secret-version-ids` shows two versions: the new one `AWSCURRENT` and the old one `AWSPREVIOUS`.
- `get-parameter` without `--with-decryption` shows scrambled text for a SecureString; with it, the plain value.
- `get-parameters-by-path` returns both parameters under `/demo/my-app`.

**What just happened?**

- Values were encrypted with KMS and stored. They come back only to callers with the right IAM permissions.
- Each secret update kept the old value as `AWSPREVIOUS`. This is what makes safe rotation and rollback possible.
- The hierarchy in Parameter Store let you fetch all config of one app in one call.

---

## 🟡 Level 2 - Practitioner: using it for real

### Reading secrets from your app

| Compute | Recommended way |
|---|---|
| **ECS (EC2 or Fargate)** | In the task definition, `secrets` with `valueFrom` pointing to the secret ARN (or a JSON key) or the parameter name. The **task execution role** needs read permission. The value is injected as an environment variable at **container start** |
| **Lambda** | SDK call `GetSecretValue` at cold start with **caching**, or the **Parameters and Secrets Lambda Extension** (a layer that caches locally over localhost). The function role needs permission |
| **EKS** | **Secrets Store CSI Driver** with the AWS provider mounting secrets as files, or **External Secrets Operator** syncing to Kubernetes Secrets. Use **EKS Pod Identity** or **IRSA** for access |
| **EC2** | Instance profile role plus SDK or CLI call at startup |
| **CodeBuild / CodePipeline** | Environment variables of type `SECRETS_MANAGER` or `PARAMETER_STORE` |
| **CloudFormation** | Dynamic references `{{resolve:secretsmanager:...}}` and `{{resolve:ssm:...}}`. Better still: let the resource generate the secret (see below) |

ECS example fragment (task definition):

```json
"secrets": [
  { "name": "DB_PASSWORD", "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:demo/my-app/db-AbCdEf:password::" },
  { "name": "LOG_LEVEL",  "valueFrom": "arn:aws:ssm:us-east-1:123456789012:parameter/demo/my-app/log-level" }
]
```

The `...:password::` suffix pulls just the `password` key from the JSON secret. The execution role needs `secretsmanager:GetSecretValue` (and `kms:Decrypt` for a customer managed key) and `ssm:GetParameters`.

### Mini scenario 1: rotate an RDS password automatically

Easiest path: let **RDS manage the master user password** in Secrets Manager.

```bash
aws rds create-db-instance \
  --db-instance-identifier my-demo-db \
  --engine postgres --db-instance-class db.t4g.micro \
  --allocated-storage 20 \
  --master-username dbadmin \
  --manage-master-user-password \
  --region us-east-1
```

RDS creates a secret, rotates it automatically (default every 7 days), and keeps it in sync. You do not write a Lambda. (RDS costs money; this is shown for the shape of the command, see the RDS topic. Delete it right after if you try it.)

For other databases or your own users, enable rotation on the secret and choose a **rotation Lambda** (AWS provides templates, created from the serverless application repository) and a schedule:

```bash
aws secretsmanager rotate-secret \
  --secret-id demo/my-app/db \
  --rotation-lambda-arn arn:aws:lambda:us-east-1:123456789012:function:my-rotation-fn \
  --rotation-rules AutomaticallyAfterDays=30 \
  --region us-east-1
```

The rotation Lambda must reach the database (same VPC or a route) **and** reach Secrets Manager (VPC endpoint or NAT). This is the most common cause of rotation failures.

### Mini scenario 2: single-user vs alternating-users rotation

| Strategy | How it works | Trade-off |
|---|---|---|
| **Single user** | Changes the password for one user | Brief window where cached old passwords fail |
| **Alternating users** | Keeps two database users (`app_a`, `app_b`), rotates one while the other stays valid | No failure window; needs a separate superuser secret and two users |

Choose alternating users for apps that cache credentials or cannot retry on auth failures.

### Mini scenario 3: configuration tree in Parameter Store

```
/shop/prod/db/host
/shop/prod/db/port
/shop/prod/feature/new-checkout      = true
/shop/dev/db/host
```

App reads `/shop/${ENV}/` at start:

```bash
aws ssm get-parameters-by-path --path /shop/prod --recursive --with-decryption \
  --query "Parameters[].{Name:Name,Value:Value}" --output table --region us-east-1
```

IAM can then grant `ssm:GetParametersByPath` on `arn:aws:ssm:us-east-1:123456789012:parameter/shop/prod/*` to the prod role only, and dev roles only `/shop/dev/*`. That gives environment isolation with one policy line.

Public parameters from AWS are also in Parameter Store, for example the latest Amazon Linux AMI id under `/aws/service/ami-amazon-linux-latest/...`, which is handy in templates.

### Mini scenario 4: cross-account secret

Account A stores the secret with a **customer managed KMS key**. To let account B read it:

1. Secret **resource policy** allows the role in account B `secretsmanager:GetSecretValue`.
2. **KMS key policy** allows that role `kms:Decrypt` (the default `aws/secretsmanager` key cannot be shared).
3. Role in account B has an IAM policy allowing the same actions.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::111122223333:role/my-consumer-role" },
    "Action": "secretsmanager:GetSecretValue",
    "Resource": "*"
  }]
}
```

```bash
aws secretsmanager put-resource-policy --secret-id demo/my-app/db \
  --resource-policy file://policy.json --region us-east-1
```

### Mini scenario 5: multi-Region secret

```bash
aws secretsmanager replicate-secret-to-regions \
  --secret-id demo/my-app/db \
  --add-replica-regions Region=eu-west-1 \
  --region us-east-1
```

The replica is read-only, updated automatically when the primary changes (and rotation replicates too). Each replica is billed as a secret. Use for DR and multi-region apps.

### IAM policy for an app (least privilege)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:us-east-1:123456789012:secret:demo/my-app/db-*"
    },
    {
      "Effect": "Allow",
      "Action": ["ssm:GetParameter", "ssm:GetParametersByPath"],
      "Resource": "arn:aws:ssm:us-east-1:123456789012:parameter/demo/my-app/*"
    }
  ]
}
```

Secret ARNs end with a random six-character suffix (`-AbCdEf`), so use a wildcard `-*` after the name in IAM policies.

### Parameter Store tiers and features

| Feature | Standard | Advanced |
|---|---|---|
| Max parameters per account per region | 10,000 | 100,000 |
| Max value size | 4 KB | 8 KB |
| Parameter policies (expiration, expiry notification, no-change notification) | No | Yes |
| Share across accounts (via AWS RAM) | No | Yes |
| Data types `url`, `json`, `jsonc` | No | Yes |
| Cost | Free | Charged per advanced parameter per month and per API call; check pricing |
| Tier change | Can upgrade to advanced | Cannot downgrade (delete and recreate) |

Throughput (requests per second) is a separate setting: the default is modest, and a paid **higher throughput** option exists. Check the Systems Manager quotas page for current numbers.

### Integrations

| With | How |
|---|---|
| **KMS** | Encryption of secrets and SecureStrings; customer managed key for control and sharing |
| **IAM** | Identity and resource policies; use roles, never keys |
| **RDS / Aurora / Redshift / DocumentDB** | Managed master user passwords; rotation templates |
| **Lambda** | Caching extension; rotation functions |
| **ECS / EKS** | Injection and CSI driver |
| **CloudFormation / CDK / Terraform** | Generate secrets (`GenerateSecretString`), dynamic references |
| **EventBridge** | Events on secret changes and rotation |
| **CloudTrail** | Every read and write logged |
| **Config / Security Hub** | Rules like "rotation enabled", "secret unused for N days" |
| **GuardDuty** | Detects anomalous `GetSecretValue` use patterns |

### Cost model

**Secrets Manager**
- **$0.40 per secret per month** (prorated; replicas count separately).
- **$0.05 per 10,000 API calls.**
- Rotation versions are not separately charged; the rotation Lambda and database access costs are.
- New accounts on the credit-based free plan may get credits applicable to Secrets Manager; check the pricing page.
- Pricing examples from the AWS page: a small production app with 15 secrets and about 4,000 API calls per month is about $6 per month.

**Parameter Store**
- Standard parameters: **no charge**.
- Advanced parameters and higher throughput: charged. KMS requests for SecureStrings are billed by KMS.

Levers: cache secrets in your app (fewer API calls), do not create a secret per request or per user, store non-sensitive config in Parameter Store standard, delete unused secrets.

### Monitoring and troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `AccessDeniedException` on `GetSecretValue` | IAM, resource policy, or KMS permission missing | Check all three (identity policy, resource policy, `kms:Decrypt` on the key) |
| ECS task fails to start: `ResourceInitializationError: unable to pull secrets` | Execution role lacks permission, or no network path to Secrets Manager/SSM | Grant to **execution role**; add VPC endpoint or NAT |
| Rotation fails | Lambda cannot reach DB or Secrets Manager; wrong template for the engine; database user lacks `ALTER USER` rights | Check Lambda logs, VPC config/security groups, endpoint, secret structure |
| App fails right after rotation | App cached the old password | Retry on auth failure with a fresh `GetSecretValue`, use caching client with short TTL, use alternating-users rotation |
| `ParameterNotFound` | Wrong name/path or region | Names are case-sensitive and region-specific |
| `ThrottlingException` | Too many API calls, or low default throughput on Parameter Store | Cache, batch with `GetParameters`/`GetParametersByPath`, enable higher throughput |
| Cannot delete a secret immediately | Recovery window applies | Use `--recovery-window-in-days` (min 7) or `--force-delete-without-recovery` (dangerous) |
| Standard parameter value too big | 4 KB limit | Move to advanced tier or store in S3 and keep a pointer |
| Cross-account access denied | Using the AWS managed key | Use a customer managed key and share it |

Monitoring tips: alarm on rotation failures (EventBridge event `RotationFailed`), on `DeleteSecret`, on unusual spikes of `GetSecretValue`, and on secrets with rotation disabled (Config rule).

---

## 🔴 Level 3 - Architect: designing with it

### Decision guide: where does each thing belong?

| Value | Put it in | Why |
|---|---|---|
| Database passwords, API keys of third parties that can be rotated | **Secrets Manager** | Rotation, versioning, audit |
| TLS certificates and private keys for AWS services | **ACM** | Managed issuance and renewal (see the ACM topic) |
| Non-sensitive config (URLs, flags, sizes, ARNs) | **Parameter Store (String)** | Free, hierarchical |
| Sensitive config that rarely changes (a license key) | **Parameter Store SecureString** | Free tier, good enough |
| Encryption keys | **KMS** | Never store key material as a secret |
| Short-lived credentials for AWS | **IAM roles / STS** | No stored secret at all |
| Per-user secrets (passwords of end users) | Not here: use **Cognito** or hashed passwords in a database | Scale, security model |
| Large files, certificates bundles >64 KB | **S3 + KMS** | Size limits |
| Dynamic database credentials per session | Consider **RDS IAM authentication** or a vault with dynamic secrets | Avoid long-lived passwords entirely |

**Best secret is no secret.** Prefer **IAM roles** for AWS-to-AWS access, **IAM database authentication** (RDS and Aurora, token valid 15 minutes) where feasible, and workload identity (IRSA, Pod Identity, OIDC for CI) over stored credentials.

### Trade-offs table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Secrets Manager | Rotation, replication, resource policies, rich audit | Per-secret and per-call cost | Credentials with lifecycle needs |
| Parameter Store (standard) | Free, hierarchy, simple | No rotation, no cross-account, 4 KB | Config and low-risk secrets |
| Parameter Store (advanced) | Bigger, policies, sharing | Paid; cannot downgrade | Large configs, expiry policies |
| Environment variables set at deploy | Simple | Visible in console/process lists; stale until redeploy; leak risk | Non-sensitive values only |
| Kubernetes Secrets (base64) alone | Native | Not encrypted by default (enable envelope encryption), hard to rotate | Only together with External Secrets/CSI sourcing from AWS |
| External vault (HashiCorp Vault) | Dynamic secrets, multi-cloud | You run it (or pay HCP) | Multi-cloud, short-lived dynamic credentials |
| IAM database authentication | No stored password | Token handling, connection rate limits, engine support | Apps connecting to RDS/Aurora with supported drivers |
| Secrets in code or Git (even encrypted blobs) | None | Leaks, hard to rotate | Never (use SOPS only with strong KMS control, if at all) |

### Rotation design

- **Idempotent, tested rotation.** Test rotation in non-prod; run `rotate-secret` manually before relying on schedules.
- **Clients must tolerate rotation.** Use the **Secrets Manager caching client** with a short refresh, and retry once on authentication failure after refetching.
- **Alternating users** for zero-downtime on critical apps.
- **Rotate the right cadence.** 30 days is common; compliance may require 90 or less. More frequent rotation raises the chance of a failure at 3 am, so invest in alarms.
- **Rotation Lambda in the right place.** Same VPC as the database, VPC endpoint for `secretsmanager`, security group allowing Lambda to the DB port, the Lambda not exposed to the internet.
- **Master secrets.** Keep a separate, tightly controlled admin secret used only by rotation of user secrets.
- **Non-database secrets** (third-party API keys) need a custom rotation Lambda that calls the vendor's API. If the vendor cannot rotate programmatically, set a calendar and alarm instead.

### HA, DR and the multi-region story

- Secrets Manager is a **regional** service, highly available within the region. During a regional event, apps in that region lose access to secrets (and Parameter Store too).
- **Replicate secrets** to your DR region so apps there read the local replica. Replicas are read-only until promoted; they follow rotation automatically.
- Parameter Store has no built-in replication. Use EventBridge plus Lambda or IaC pipelines to deploy parameters to the DR region.
- **Cache** secrets in the app (with a TTL) so a brief service blip does not break running workloads. Cache in memory only, not on disk.
- **KMS dependency:** if you use a customer managed key, a multi-Region key allows replicas to decrypt in the other region.
- Service SLA: check the Secrets Manager and Systems Manager SLA pages for current commitments.

### Security and IAM

- **Least privilege per secret.** Grant `GetSecretValue` on specific secret ARNs (wildcard the six-character suffix), not `secretsmanager:*` on `*`.
- **Separate roles** for readers (apps), writers (pipelines), and administrators (rotation owners).
- **Tag-based access control** (ABAC): `Condition: aws:ResourceTag/env = ${aws:PrincipalTag/env}` keeps dev roles away from prod secrets.
- **Use a customer managed KMS key** for sensitive secrets, enabling key-policy control, cross-account sharing and independent audit.
- **Block reads from outside your network** with `aws:SourceVpc`/`aws:SourceVpce` conditions when using VPC endpoints.
- **Deny the dangerous actions** via SCP or permission boundaries: `secretsmanager:DeleteSecret` and `PutResourcePolicy` (to stop public resource policies); Secrets Manager validates policies and blocks broad public access by default, but review anyway.
- **Never log secret values.** Scrub application logs and error messages; disable debug logging of environment variables; remember CloudTrail logs the **API call**, not the value.
- **Avoid passing secrets via command-line arguments** (visible in process lists) or Terraform state in clear text; encrypt state and restrict access.
- **Detect:** GuardDuty and CloudTrail alarms on unusual `GetSecretValue` callers, Access Analyzer for external sharing, Config rules for rotation and unused secrets.
- **Incident response playbook:** when a secret leaks, rotate immediately (`rotate-secret --rotate-immediately`), check CloudTrail for who read it, and review exposure.

### Cost levers

| Lever | Effect |
|---|---|
| Cache secrets in the app or Lambda extension | Cuts API calls (the $0.05 per 10,000 can add up at scale) |
| One secret holding a JSON with several related keys (for example all DB fields) | Fewer $0.40 secrets (balance with least privilege) |
| Parameter Store standard for non-rotating config | Free |
| Delete unused secrets (use `LastAccessedDate` to find them) | Saves $0.40 each per month |
| Avoid replicating every secret to every region | Each replica is billed |
| Use RDS managed master password | No Lambda to build and run |
| Do not create secrets per user or per request | Cost and limits explode |

### Limits and facts to know

- Secret value max size: **65,536 bytes** (64 KB).
- Parameter Store: standard 10,000 parameters, 4 KB; advanced 100,000 parameters, 8 KB; hierarchy depth up to 15 levels (check docs); up to 100 versions of history per parameter.
- Deletion recovery window: **7 to 30 days** (default 30).
- Secrets Manager API request quotas per region are in the thousands per second for `GetSecretValue`; check Service Quotas, and request increases if needed.
- Secret name max length 512 characters; allowed characters are letters, numbers, and `/_+=.@-`.
- Rotation interval minimum 1 day (rotation windows can be specified); the schedule uses cron or rate style rules.
- Staging labels: a version can have multiple labels; each label is on only one version at a time.

### When NOT to use these

- **Secrets Manager for plain configuration** (waste of $0.40 each and a heavier API).
- **Parameter Store for secrets that must rotate automatically**, unless you build the rotation.
- For **per-request or per-user credentials**, use identity services (Cognito, IAM roles, tokens).
- **In extreme-throughput paths**: do not call `GetSecretValue` on every request; cache it.
- For **encryption keys or certificates' private keys**: use KMS and ACM.

### Equivalents in other clouds

| AWS | GCP | Azure |
|---|---|---|
| Secrets Manager | Secret Manager | Azure Key Vault (secrets) |
| Parameter Store | Runtime Configurator (retired) / Secret Manager + config in code or Parameter Manager | Azure App Configuration |
| Automatic rotation (Lambda) | Rotation via Pub/Sub notifications and Cloud Functions | Key Vault rotation policy / Event Grid and Functions |
| Resource policy cross-account | IAM on secret, cross-project | Key Vault access policies / RBAC, cross-tenant |

### Anti-patterns

- Secrets in Git, Docker images, AMIs, Lambda environment variables in plain text, or Terraform variables committed to repos.
- One shared secret used by every service in every environment.
- Never rotating "because it might break something".
- Rotation with no alarm on failure, then a surprise expiry.
- `GetSecretValue` on every request without caching.
- Granting `secretsmanager:*` on `*` to application roles.
- Using the default AWS managed key and then needing cross-account sharing.
- Putting secrets in container environment variables defined in plain text in task definitions (use `secrets` references).
- Logging environment variables at startup.
- Storing huge JSON blobs and fetching the whole object when you need one field.

---

## 🌍 Real-world example

**BookNest** (fictional) runs an ECS Fargate API with an Aurora PostgreSQL database and a third-party email API. Before: database password in a task definition environment variable (visible to any developer with ECS read access), identical in dev and prod, unchanged for 3 years.

After:

```mermaid
flowchart LR
    subgraph PROD["Prod account"]
        T["ECS task<br/>execution role"] -->|"valueFrom secret ARN"| SM["Secrets Manager<br/>prod/booknest/db<br/>(RDS managed, rotates 7 days)"]
        T -->|"valueFrom parameter"| PS["Parameter Store<br/>/booknest/prod/*"]
        SM --> K["Customer managed KMS key"]
        SM -.-> R["Replica in us-west-2"]
        EM["Third-party email API key<br/>secret + custom rotation Lambda<br/>every 90 days"] --> SM
    end
    CT["CloudTrail + EventBridge"] --> AL["Alarm: RotationFailed,<br/>DeleteSecret, unusual GetSecretValue"]
```

Reasoning and numbers:

- Aurora master password is **RDS managed** in Secrets Manager (rotates every 7 days, no custom Lambda). App uses a separate **alternating users** secret for its own DB login, rotated every 30 days.
- 12 secrets in prod, 12 in staging: 24 x $0.40 = about $9.60 per month, plus a replica for the 3 critical prod secrets (+$1.20), plus API calls well under $1 because the app **caches** for 5 minutes. All feature flags and URLs (about 60 values) live in **Parameter Store standard**, which is free.
- IAM: prod execution role can read only `prod/booknest/*` secrets and `/booknest/prod/*` parameters; dev roles cannot see prod at all (tag-based and path-based policies).
- Incident check: a developer accidentally printed env vars in logs. Because secrets were referenced (not literal), the log contained only the injected values for that task, which were rotated immediately with `rotate-secret --rotate-immediately`; CloudTrail showed no unauthorised reads.
- Result: no human knows the production DB password; rotation happens without deployments; audit evidence exists for every read.

---

## 🧹 Clean up

```bash
# Secrets Manager: delete with the minimum recovery window (secret stops being billed once deleted)
aws secretsmanager delete-secret --secret-id demo/my-app/db \
  --recovery-window-in-days 7 --region us-east-1
# Or remove immediately (cannot be undone):
# aws secretsmanager delete-secret --secret-id demo/my-app/db --force-delete-without-recovery --region us-east-1

# Parameter Store
aws ssm delete-parameters \
  --names /demo/my-app/log-level /demo/my-app/api-key --region us-east-1

# If you replicated a secret, remove the replica first
aws secretsmanager remove-regions-from-replication --secret-id demo/my-app/db \
  --remove-replica-regions eu-west-1 --region us-east-1

# If you created an RDS test instance, delete it and its snapshot to stop charges
aws rds delete-db-instance --db-instance-identifier my-demo-db --skip-final-snapshot --region us-east-1
```

A secret scheduled for deletion is not billed while it waits, but it remains restorable (`restore-secret`) until the window ends. Delete any KMS key you created for this lab as shown in the KMS topic. Remove your local `secret.json` files.

---

## ⚠️ Common mistakes

1. **Hard-coding secrets** in code, images or plain environment variables.
2. **Forgetting `kms:Decrypt`** (or the execution role vs task role confusion in ECS).
3. **Rotation Lambda with no network path** to the database or to Secrets Manager.
4. **Apps caching the old password forever** after rotation.
5. **Using the AWS managed key** and then needing cross-account sharing.
6. **IAM policy missing the `-*` suffix** on the secret ARN.
7. **Calling `GetSecretValue` on every request** (cost and throttling).
8. **Using Secrets Manager for non-secret config**, paying per item.
9. **Typing real secrets in the terminal** and leaving them in shell history.
10. **Not setting alarms** on rotation failure or secret deletion.

---

## ✅ Check yourself

**Beginner**

1. Name two differences between Secrets Manager and Parameter Store.
2. What do `AWSCURRENT` and `AWSPREVIOUS` mean?
3. What two permissions does an app need to read a KMS-encrypted secret?

<details><summary>Answers</summary>

1. Secrets Manager supports automatic rotation, replication and resource policies and costs $0.40 per secret per month; Parameter Store standard is free, has a path hierarchy, and no built-in rotation. (Also: size limits 64 KB vs 4 KB.)
2. Staging labels: `AWSCURRENT` marks the live version; `AWSPREVIOUS` marks the last one, kept for rollback and smooth rotation.
3. `secretsmanager:GetSecretValue` on the secret and `kms:Decrypt` on the key (the default AWS managed key allows this through the service).
</details>

**Architect**

4. Design secret management for a multi-account organisation with a DR region, where cross-account services need access.
5. Rotation of a database password caused a 2 minute outage in your app. What would you change?

<details><summary>Answers</summary>

4. Use Secrets Manager with customer managed KMS keys (multi-Region where needed), per-environment naming and tag-based IAM, resource policies and key policies for cross-account roles, replicate critical secrets to the DR region, RDS managed rotation where possible, caching clients, EventBridge alarms for rotation failures and deletes, SCPs to block public policies and deletion, and IaC to deploy parameters to DR since Parameter Store has no replication.
5. Move to alternating-users rotation so one valid credential always exists, use the caching client with a short TTL and retry-on-auth-failure with a refetch, ensure connection pools refresh, test rotation in staging, and alarm on rotation and auth-failure metrics.
</details>

---

## 🎤 Interview questions

<details><summary>1. When would you choose Parameter Store over Secrets Manager?</summary>

For configuration and low-risk secrets that do not need automatic rotation or cross-account sharing, especially when cost matters: standard parameters are free and offer a path hierarchy. Use Secrets Manager when rotation, replication or resource policies are required.
</details>

<details><summary>2. How does Secrets Manager rotation avoid downtime?</summary>

It uses staging labels. A new version is created as `AWSPENDING`, the database password is changed and tested, then `AWSCURRENT` moves to the new version while the old becomes `AWSPREVIOUS`. With alternating-users rotation, a valid credential always exists.
</details>

<details><summary>3. How do containers get secrets securely on ECS?</summary>

In the task definition's `secrets` section, referencing the secret ARN or parameter name. The task execution role needs read permission, and the value is injected at start, never stored in the definition. For EKS, use the Secrets Store CSI driver or External Secrets with Pod Identity/IRSA.
</details>

<details><summary>4. How do you share a secret across accounts?</summary>

Use a customer managed KMS key and a secret resource policy allowing the external role, plus the key policy allowing `kms:Decrypt`, plus the external role's IAM permissions. The default AWS managed key cannot be shared.
</details>

<details><summary>5. How would you reduce Secrets Manager API costs at scale?</summary>

Cache secrets in the app with a TTL, use the Lambda extension or caching client, avoid per-request fetches, and consolidate related values.
</details>

<details><summary>6. What is better than storing a database password at all?</summary>

Not having one: IAM database authentication, IAM roles, workload identity (IRSA/Pod Identity, OIDC federation), and short-lived credentials.
</details>

---

## 📚 Official docs

- [AWS Secrets Manager pricing](https://aws.amazon.com/secrets-manager/pricing/)
- [What is AWS Secrets Manager?](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [Choosing parameter tiers in Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-advanced-parameters.html)
- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [secretsmanager (AWS CLI reference)](https://docs.aws.amazon.com/cli/latest/reference/secretsmanager/index.html)

---

## 🔗 Related topics

- Previous: [096 KMS](../096-kms/README.md)
- Next: [098 ACM certificates](../098-acm-certificates/README.md)
- Related: [RDS](../../05-storage-and-databases/053-rds/README.md)
- Related: [ECS overview](../../06-containers-and-kubernetes/061-ecs-overview/README.md)
- Related: [Lambda basics](../../07-serverless-event-driven/070-lambda-basics/README.md)
- Related: [Access keys and best practices](../../02-iam-and-identity/018-access-keys-and-best-practices/README.md)
