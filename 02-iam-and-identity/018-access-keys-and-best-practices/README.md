# 018. Access Keys and Best Practices

> Access keys are long-lived passwords for programs. They are the number one way AWS accounts get breached, so learn how they work, how to avoid them, and how to handle the ones you cannot avoid.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** Free (IAM has no charge). The hands-on creates one IAM user and one key and deletes them again.

## 🧠 In plain English (real-world analogy)

Think of **keys to a building**.

- An **access key** is like a physical key you cut and hand over. Anyone holding it can walk in. It works at 3 AM from any country. It works until someone takes it back.
- **Temporary credentials** are like a visitor badge that stops working at 6 PM, and the system prints a new one each time you prove who you are.
- A key that was photographed and posted on a public notice board is as good as stolen. This is exactly what happens when a key lands in a public Git repository.

| Analogy | AWS term |
|---|---|
| Physical key you cut | **Long-term access key** (access key ID + secret access key) |
| Visitor badge that expires | **Temporary credentials** from STS (access key ID + secret + session token) |
| Key shop that hands out badges | **AWS STS** (Security Token Service) |
| Locking the master key in a safe | **Root user** credentials with MFA, rarely used |
| Checking when each key was last used | **Access key last used** data and the **credential report** |
| Changing the lock | **Rotation** |

**Where the analogy breaks:** a stolen physical key needs someone to be nearby. A stolen access key is used by bots from anywhere, usually within minutes of being published.

## 🤔 Why does this exist?

- Programs cannot type passwords or tap an MFA code. They need a **machine-friendly** way to prove who they are. Access keys were the original answer (and they still exist because many tools only know them).
- Developers need to run `aws` commands from laptops and scripts.
- Third-party tools outside AWS need a way in.
- Over time AWS added better ways (roles, Identity Center, OIDC) because keys are risky: they do not expire, are easy to copy, and often end up in code, chat and screenshots.

So the topic has two halves: **how keys work**, and **how to avoid needing them**.

## ⚡ In one minute

- An access key has two parts: an **access key ID** (it starts with `AKIA` for long-term keys, and is not secret) and a **secret access key** (secret, shown only once).
- IDs starting with `AKIA` are **long-term** keys of an IAM user (or root). IDs starting with `ASIA` are **temporary** keys that also need a **session token**.
- An IAM user can have at most **two** access keys, so you can rotate without downtime.
- **Best practice:** use IAM Identity Center for people and IAM roles for workloads. Create IAM user keys only when nothing else works.
- If you must use keys: least privilege, rotate, monitor last-used, never put them in code or Git, never create them for the root user.
- If a key leaks: **deactivate first, investigate second, delete third**, and check CloudTrail for what it did.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Access key ID | The public half of an access key. Identifies the key. |
| Secret access key | The private half. Like a password. Shown once at creation. |
| Session token | An extra value that proves a temporary credential is still valid. |
| Long-term credential | Valid until you delete or deactivate it (IAM user key, root key). |
| Temporary credential | Valid for minutes to hours, issued by STS. |
| STS | Security Token Service. Issues temporary credentials. |
| IAM role | An identity with no permanent keys; it is assumed to get temporary ones. |
| Instance profile | A wrapper that lets an EC2 instance use a role. |
| Credential report | A CSV listing every IAM user and the age and use of their passwords and keys. |
| Rotation | Replacing an old key with a new one on a schedule. |
| Credential provider chain | The order in which the CLI and SDKs look for credentials (env vars, config files, SSO, container, instance). |
| IAM Roles Anywhere | Lets servers outside AWS get temporary credentials using an X.509 certificate. |
| Secrets scanning | Tools that search code and repos for leaked keys. |

## 🟢 Level 1 - Basics: how keys work

### What a key looks like

In this repo we never print a realistic key. In your own account, a pair looks like this (shape only, fake values):

```text
Access key ID:      AKIA + 16 more capital letters and digits   (example shape: AKIA<16-CHARACTERS>)
Secret access key:  40 characters of letters, digits, / and +    (example shape: <40-CHARACTER-SECRET>)
```

AWS's own documentation uses clearly fake example keys. Never paste real keys into notes, docs or chat.

### How the CLI finds credentials (the provider chain)

The CLI and SDKs look in this order and use the first match (simplified):

1. Command-line options like `--profile`.
2. Environment variables: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`.
3. A named profile in `~/.aws/credentials` and `~/.aws/config` (may use SSO, `role_arn`, or keys).
4. Container credentials (ECS and EKS give tasks and pods their role credentials).
5. EC2 instance metadata (the instance profile role).

This is why a program running on EC2 or ECS needs **no keys in code**: the platform supplies a role.

```mermaid
flowchart TD
    A["Your code calls AWS"] --> B{"Env vars set?"}
    B -- "yes" --> Use["Use them"]
    B -- "no" --> C{"Profile or SSO configured?"}
    C -- "yes" --> Use
    C -- "no" --> D{"Running in ECS/EKS/Lambda?"}
    D -- "yes" --> Use
    D -- "no" --> E{"EC2 instance profile?"}
    E -- "yes" --> Use
    E -- "no" --> Fail["Unable to locate credentials"]
```

### The safest options, ranked

| Rank | For | Use |
|---|---|---|
| 1 | Code on AWS (EC2, ECS, EKS, Lambda) | **IAM roles** (instance profile, task role, execution role, Pod Identity) |
| 2 | People | **IAM Identity Center** and `aws sso login` |
| 3 | CI/CD (GitHub, GitLab, etc.) | **OIDC federation** to an IAM role |
| 4 | Servers outside AWS | **IAM Roles Anywhere** (certificate based) |
| 5 | Third party tool with no other option | **IAM user access key**, least privilege, rotated, monitored |
| Never | The root user | **No access keys for root.** Delete any that exist. |

### First hands-on: create, use, rotate and delete a key (about 15 minutes)

**Cost:** free. **Region:** IAM is global; commands below use `us-east-1` where a Region matters. **Use a sandbox account only.** You will need an admin identity already signed in (via the Console, CloudShell or SSO).

**Console steps**

1. Open the IAM console, **Users**, **Create user**. Name: `key-demo-user`. Do **not** enable console access. Choose **Next**, then attach the policy `AmazonS3ReadOnlyAccess`. Create the user.
2. Open the user, tab **Security credentials**, section **Access keys**, **Create access key**.
3. Pick a use case. The console shows alternatives (CLI with Identity Center, compute service roles) and recommends them. For this lab choose **Command Line Interface (CLI)**, tick the confirmation, continue.
4. Copy the **Access key ID** and **Secret access key** (the console shows the secret only now). Do not paste them anywhere that is saved or shared.

**CLI equivalents (run as an admin identity):**

```bash
aws iam create-user --user-name key-demo-user
aws iam attach-user-policy \
  --user-name key-demo-user \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

aws iam create-access-key --user-name key-demo-user
```

✅ You should see JSON of this shape (values hidden here on purpose):

```json
{
  "AccessKey": {
    "UserName": "key-demo-user",
    "AccessKeyId": "<ACCESS_KEY_ID_1>",
    "Status": "Active",
    "SecretAccessKey": "<SECRET_ACCESS_KEY_1>",
    "CreateDate": "2026-12-12T10:00:00+00:00"
  }
}
```

**Use it from a separate named profile.** Store it with the CLI so the secret is not typed into your shell history:

```bash
aws configure --profile key-demo
# AWS Access Key ID: (paste)
# AWS Secret Access Key: (paste)
# Default region name: us-east-1
# Default output format: json

aws sts get-caller-identity --profile key-demo
aws s3 ls --profile key-demo
```

✅ `get-caller-identity` shows `"Arn": "arn:aws:iam::123456789012:user/key-demo-user"`. A user ARN, not an assumed role, tells you this is a long-term key.

**Inspect and rotate** (admin side). Replace `<ACCESS_KEY_ID_1>` with your real key ID (the ID is not secret, the secret half is):

```bash
aws iam list-access-keys --user-name key-demo-user

aws iam get-access-key-last-used --access-key-id <ACCESS_KEY_ID_1>

# Rotation: create the second key, switch the app to it, then retire the first
aws iam create-access-key --user-name key-demo-user
aws iam update-access-key --user-name key-demo-user \
  --access-key-id <ACCESS_KEY_ID_1> --status Inactive
# watch for failures for a few days, then:
aws iam delete-access-key --user-name key-demo-user \
  --access-key-id <ACCESS_KEY_ID_1>
```

**What just happened?** An IAM user can hold two keys at once. That is the trick for rotating with zero downtime: create key 2, deploy it, make key 1 **Inactive** (reversible), watch for errors, then **delete** key 1 (permanent).

## 🟡 Level 2 - Practitioner: handling keys for real

### Where keys leak (and how to prevent each)

| Leak path | Example | Prevention |
|---|---|---|
| Public Git repo | `.env` or `config.py` committed | Pre-commit secret scanning, GitHub push protection, `.gitignore`, use roles |
| Container images | `ENV AWS_SECRET_ACCESS_KEY=...` in a Dockerfile | Use task roles, build-time secrets |
| Logs and error messages | Debug logging prints environment | Redact; do not log env vars |
| Chat and tickets | "Here's the key, try it" | Never share; use SSO |
| Screenshots | Console shows the secret once | Close the dialog; never screenshot it |
| Shared laptops, old CI settings | Forgotten credentials | Short-lived credentials, periodic review |
| Third party plugins | Plugin asks for broad keys | Dedicated user with minimal policy |

### Mini scenario 1: replace a laptop key with Identity Center

Before: a developer has `~/.aws/credentials` with an `AKIA` key for the `dev` account from three years ago.

After:

```bash
aws configure sso          # follow prompts, create a profile
aws sso login --profile dev
export AWS_PROFILE=dev
aws sts get-caller-identity
```

Then admins deactivate and delete the old key (see the rotation commands above) once `get-access-key-last-used` shows no activity. Details of the SSO side are in [017-identity-center-sso](../017-identity-center-sso/README.md).

### Mini scenario 2: an EC2 app that reads S3, with no keys

Instead of putting keys on the instance, attach a role.

Save this trust policy as `ec2-trust.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```

Then:

```bash
aws iam create-role --role-name app-s3-reader \
  --assume-role-policy-document file://ec2-trust.json
aws iam attach-role-policy --role-name app-s3-reader \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

aws iam create-instance-profile --instance-profile-name app-s3-reader
aws iam add-role-to-instance-profile \
  --instance-profile-name app-s3-reader --role-name app-s3-reader
```

Launch the instance with that instance profile (see [034-ec2](../../04-compute/034-ec2/README.md)). Inside it, `aws s3 ls` works with no `aws configure`. The SDK reads temporary credentials from the instance metadata service and refreshes them automatically. Require **IMDSv2** on the instance so a bug like SSRF cannot easily steal those credentials.

### Mini scenario 3: a key leaked. What do you do?

You get a GitHub alert or an AWS Health event: "Your access key was found publicly." AWS may also attach a quarantine managed policy (named like `AWSCompromisedKeyQuarantineV3`, version may differ) to the user to limit damage. Do this, in order:

1. **Deactivate** the key (do not delete yet, you may need the ID for the investigation):

```bash
aws iam update-access-key --user-name key-demo-user \
  --access-key-id <ACCESS_KEY_ID_1> --status Inactive
```

2. **Find out what it did.** In CloudTrail event history filter by **Access key** = the key ID, for the whole exposure period. Search every Region, especially ones you never use (attackers love quiet Regions to mine crypto).
3. **Look for persistence:** new IAM users, roles, access keys, login profiles, or changed trust policies; new EC2 instances, Lambda functions, large S3 transfers.
4. **Remove attacker-made resources,** rotate anything that was readable (database passwords, other keys, secrets).
5. **Delete the key** once you are sure, then replace it with a safer pattern.
6. **Follow up:** open an AWS Support case if charges appeared; they often help with unauthorised usage. Add secret scanning so it cannot happen again.

Useful read-only commands:

```bash
aws iam list-access-keys --user-name key-demo-user

aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=<ACCESS_KEY_ID_1> \
  --max-results 50 --region us-east-1
```

### Find risky credentials across the account

Credential report (a CSV of all users and credential age):

```bash
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text | base64 --decode > report.csv
```

Open `report.csv` and look for: `password_last_used` very old, `mfa_active = false`, `access_key_1_active = true` with `access_key_1_last_used_date` old or `N/A`, and any access keys on the `<root_account>` row (there should be none).

Also check:

```bash
aws iam get-account-summary          # AccountAccessKeysPresent should be 0 (root keys)
aws iam list-users
```

### AWS tools that help

| Tool | What it does |
|---|---|
| IAM credential report | Account-wide CSV of credential age and use |
| IAM last-used data | Per-key last use, service and Region |
| IAM Access Analyzer unused access findings | Flags unused roles, keys and permissions (see [020-access-analyzer-and-least-privilege](../020-access-analyzer-and-least-privilege/README.md)) |
| AWS Config managed rules (such as `access-keys-rotated`, `iam-user-mfa-enabled`, `iam-root-access-key-check`) | Continuous checks |
| Security Hub and GuardDuty | Alerts on suspicious use, exposed credentials, unusual API calls (see [100-guardduty-and-security-hub](../../11-security/100-guardduty-and-security-hub/README.md)) |
| CloudTrail | Who used which key, when, from where |
| Git secret scanning (GitHub, GitLab, pre-commit tools) | Block leaks before they leave your laptop |

### Pricing basics

IAM has no charge. Costs appear around it: CloudTrail beyond the free management-event history, GuardDuty, Config rules and Security Hub are paid services (some with free trial periods; check each pricing page). A leaked key's real cost is the bill an attacker generates, which can reach thousands of dollars within hours.

### Troubleshooting

| Error | Meaning | Fix |
|---|---|---|
| `Unable to locate credentials` | Nothing in the provider chain | `aws sso login`, set profile, or attach a role |
| `InvalidClientTokenId: The security token included in the request is invalid` | Wrong or deleted key, or a typo | Check key ID, `aws configure list`, make sure the key is Active |
| `SignatureDoesNotMatch` | Wrong secret, extra spaces, or wrong clock | Re-enter secret, sync system time |
| `ExpiredToken` | Temporary credentials expired | Re-run `aws sso login` or re-assume the role |
| `AccessDenied ... is not authorized to perform` | Key works, permissions missing | Fix the policy; see [015-policies-and-json](../015-policies-and-json/README.md) |
| `LimitExceeded: Cannot exceed quota for AccessKeysPerUser: 2` | Two keys already exist | Delete or deactivate one first |
| Old env vars override your profile | `AWS_ACCESS_KEY_ID` still exported | `unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN` |

## 🔴 Level 3 - Architect: designing a key-free (or key-minimal) estate

### The target model

```mermaid
flowchart TD
    subgraph People
        P["Engineers"] --> IC["IAM Identity Center + MFA"]
    end
    subgraph Workloads_on_AWS
        W["EC2 / ECS / EKS / Lambda"] --> R["IAM roles (instance profile, task role, Pod Identity)"]
    end
    subgraph CI_CD
        G["GitHub Actions / GitLab"] --> O["OIDC provider + IAM role"]
    end
    subgraph Outside_AWS
        S["On-premises servers"] --> RA["IAM Roles Anywhere + certificate"]
    end
    IC --> STS["STS: temporary credentials"]
    R --> STS
    O --> STS
    RA --> STS
    Rare["Rare: legacy IAM user key"] -.-> Mon["Monitor + rotate + alarm"]
```

### Design choices

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Identity Center + roles for everything | No long-term keys, central off-boarding | Setup effort, dependency on IdP | Default for all new accounts |
| IAM user with access key | Works everywhere, simple | Never expires, leaks, rotation burden | Only when a tool supports nothing else |
| OIDC federation for CI | No stored secrets, per-repo conditions | Needs trust policy care | All CI/CD on supported platforms |
| IAM Roles Anywhere | Temporary creds for non-AWS servers | Needs a PKI (private CA or your own) | On-premises or other-cloud servers |
| Secrets Manager rotating a third party's key | Automated rotation | Extra service cost | You must hold a key for a SaaS |
| Cross-account role assumption | One trust, short sessions | Needs trust policy design | Multi-account access (see [019-cross-account-access](../019-cross-account-access/README.md)) |

### Enforce it with guardrails (not just advice)

1. **SCP: deny creating long-term keys for people.** Example for workload OUs (keep an exception for a break-glass or automation role):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyCreateAccessKeys",
      "Effect": "Deny",
      "Action": ["iam:CreateAccessKey", "iam:CreateUser", "iam:CreateLoginProfile"],
      "Resource": "*",
      "Condition": {
        "ArnNotLike": {
          "aws:PrincipalArn": "arn:aws:iam::*:role/PlatformBreakGlass"
        }
      }
    }
  ]
}
```

Test before attaching widely. See [016-permissions-boundaries-and-scps](../016-permissions-boundaries-and-scps/README.md).

2. **Condition keys on key use.** For the rare IAM user that must exist, restrict where its key works:

```json
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {
    "NotIpAddress": { "aws:SourceIp": ["203.0.113.0/24"] },
    "Bool": { "aws:ViaAWSService": "false" }
  }
}
```

A leaked key used from the wrong IP is then useless. (203.0.113.0/24 is a documentation range. Use your real egress range. The `aws:ViaAWSService` check avoids breaking calls AWS makes on your behalf.)

3. **Require MFA for sensitive actions** with `aws:MultiFactorAuthPresent` on IAM users who must exist.
4. **Config rules and Security Hub standards** (AWS Foundational Security Best Practices) to flag keys older than 90 days, users without MFA and root keys.
5. **Delete root access keys** and secure root with MFA. Prefer the newer centralized root access management for member accounts so member accounts do not need root credentials at all.
6. **Block secrets at the source:** GitHub secret scanning with push protection, pre-commit hooks, CI scanning, and scanning of container images.

### Rotation design for unavoidable keys

| Item | Practice |
|---|---|
| Storage | AWS Secrets Manager or Parameter Store (SecureString) or the platform's secret store, never in repo or image |
| Rotation interval | 90 days or less; shorter for higher risk |
| Process | Create key 2, deploy, verify via last-used, deactivate key 1, wait, delete key 1 |
| Automation | Secrets Manager rotation Lambda for supported secret types, or a scheduled pipeline |
| Ownership | A tag on the user (`owner`, `system`) so someone is paged when a key is old |
| Evidence | Credential report exported monthly; Config rule history |

### Detection and response at scale

- **Organization CloudTrail** to a locked-down log archive account. Alarm on: `CreateAccessKey`, `CreateUser`, `AttachUserPolicy` with admin policies, `ConsoleLogin` without MFA, use of root, API calls from new countries.
- **GuardDuty** findings related to credentials, for example IAM credentials used from an unusual location or credentials from one instance used elsewhere (credential exfiltration).
- **Automated containment:** an EventBridge rule on the GuardDuty finding triggers a Lambda that attaches an explicit-deny policy to the user or revokes role sessions.
- **Revoking role sessions:** for roles, you can attach a deny based on `aws:TokenIssueTime` to invalidate sessions issued before a time. The console offers "Revoke active sessions" which does this.

### Limits to remember

- Two access keys per IAM user.
- Temporary credentials: role sessions default to 1 hour (configurable per role up to its max session duration, up to 12 hours; role chaining is limited to 1 hour).
- Access key last-used data tells you the last use date, service and Region, with some delay, so do not rely on it for real-time decisions.
- IAM is a global, eventually consistent control plane: newly created keys and policy changes can take seconds to propagate.

### When NOT to use IAM user access keys

Almost always. Use them only when no better path exists: a SaaS product that only accepts keys, legacy software that cannot use the credential provider chain, or a temporary break-glass credential kept in a sealed process. Even then, keep least privilege, conditions, rotation and alarms.

### Equivalents on other clouds

| AWS | Google Cloud | Azure |
|---|---|---|
| IAM user access key | Service account key (JSON), also discouraged | Service principal client secret |
| IAM role with instance profile | Attached service account | Managed identity |
| STS temporary credentials | Short-lived tokens, impersonation | Entra ID tokens |
| OIDC federation for CI | Workload Identity Federation | Workload identity federation |
| IAM Roles Anywhere | Workload Identity Federation with X.509 | Certificate credentials for service principals |
| Credential report | IAM Recommender, Policy Intelligence | Entra ID access reviews and sign-in logs |

All three clouds push away from static keys toward federation and workload identity.

### Anti-patterns

- Root user access keys.
- One shared IAM user and key used by a whole team or many services.
- Keys with `AdministratorAccess` "just to make it work".
- Never rotating, never checking last-used.
- Keys baked into AMIs, container images, mobile apps or front-end JavaScript.
- Sharing keys over chat or email.
- Using the same key in dev and prod.
- Disabling GuardDuty or CloudTrail "to save money".

## 🌍 Real-world example

**Story:** "PixelMarket", a small online store, finds a surprise 4,300 USD bill in a Region the team never uses. A developer had pushed a `docker-compose.yml` with an access key to a public repository 9 hours earlier. Bots found it and launched GPU instances for crypto mining in `ap-southeast-2`.

**Response timeline:**

1. 14:05: AWS emails a notice about an exposed key. The key is **deactivated** within 10 minutes.
2. 14:30: CloudTrail filtered by that access key ID across all Regions shows `RunInstances` (38 instances), `CreateUser` (one new user `support-bot`), and `CreateAccessKey` for that user.
3. 14:50: the new user and its key are removed, the instances terminated, security groups and unusual Lambda functions checked.
4. 15:30: a support case asks for a review of the unauthorised usage charges.

**Fix for the future:**

- Replace developer keys with IAM Identity Center. Delete all human IAM users.
- The app (on ECS) uses a task role. No key anywhere.
- GitHub secret scanning with push protection is turned on organisation-wide.
- An SCP denies `iam:CreateAccessKey` except for one platform role, and denies activity outside the two approved Regions.
- A budget alert at 50 USD per day and a GuardDuty alarm notify the on-call channel.

```mermaid
flowchart LR
    Leak["Key pushed to public repo"] --> Bot["Bots scan and use it in minutes"]
    Bot --> Bill["Unexpected EC2 in unused Region"]
    Bill --> Detect["AWS notice + budget alert"]
    Detect --> Contain["Deactivate key"]
    Contain --> Investigate["CloudTrail by key ID, all Regions"]
    Investigate --> Fix["Roles + SSO + SCP + secret scanning"]
```

**Numbers (illustrative):** damage 4,300 USD for 9 hours before detection. After changes: zero long-term human keys and a daily budget alert that would catch the same event in under an hour, limiting exposure to a few hundred dollars at most.

**Reasoning:** the cheapest control is not having the key. The next cheapest is catching it fast.

## 🧹 Clean up

Delete everything created in the hands-on:

```bash
# Remove the key(s) first
aws iam list-access-keys --user-name key-demo-user
aws iam delete-access-key --user-name key-demo-user --access-key-id <ACCESS_KEY_ID_1>

# Detach policy and delete the user
aws iam detach-user-policy --user-name key-demo-user \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam delete-user --user-name key-demo-user

# Remove the demo CLI profile from your machine
# Edit ~/.aws/credentials and ~/.aws/config and remove the [key-demo] sections
```

If you did the instance profile scenario:

```bash
aws iam remove-role-from-instance-profile \
  --instance-profile-name app-s3-reader --role-name app-s3-reader
aws iam delete-instance-profile --instance-profile-name app-s3-reader
aws iam detach-role-policy --role-name app-s3-reader \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam delete-role --role-name app-s3-reader
```

Also delete `ec2-trust.json` and `report.csv`, and clear the shell history if you ever typed a secret. If you created a second key during the rotation practice, delete it too.

## ⚠️ Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Creating root user access keys | Total account takeover if leaked | Delete them; use SSO and roles |
| Keys in Git, images, or front-end code | Found by bots in minutes | Roles, secrets managers, scanning |
| One key shared by many people or apps | No accountability, impossible to rotate | One identity per person or workload |
| Deleting a leaked key before investigating | You lose the chance to inspect the key's state and may miss the user's other keys | Deactivate first, then investigate, then delete |
| Looking only in your main Region | Attackers use quiet Regions | Check all Regions or use an organization trail |
| Keys never rotated, never reviewed | Stale access lives forever | Use credential report and Config rules |
| Believing `AKIA` and `ASIA` are the same | Temporary keys need the session token | `ASIA` needs `AWS_SESSION_TOKEN` too |
| Typing secrets on a shared machine | Shell history keeps them | Use SSO or roles; clear history |

## ✅ Check yourself

**Beginner**

1. What are the two parts of an access key and which one is secret?
2. What does an access key ID starting with `ASIA` tell you?
3. Why does AWS allow two access keys per IAM user?

**Architect**

4. Name four key-free ways to authenticate (people, AWS workloads, CI/CD, servers outside AWS).
5. A key was found on a public repository. List the response steps in order.

<details>
<summary>Answers</summary>

1. The access key ID (not secret) and the secret access key (secret).
2. It is a temporary credential issued by STS. It needs a session token as well and expires.
3. So you can rotate with no downtime: create a second key, switch the application, then deactivate and delete the first.
4. People: IAM Identity Center. AWS workloads: IAM roles (instance profile, task role, Pod Identity). CI/CD: OIDC federation to an IAM role. Servers outside AWS: IAM Roles Anywhere.
5. Deactivate the key, search CloudTrail by access key ID in all Regions, look for persistence (new users, keys, roles, instances), remove attacker resources and rotate exposed secrets, delete the key, contact AWS Support about charges, then add preventive controls (roles, SCP, secret scanning, alarms).

</details>

## 🎤 Interview questions

<details>
<summary>1. Why are long-term access keys considered risky?</summary>

They do not expire, are easy to copy, often end up in code, logs and chat, and work from anywhere. A leaked key can be abused by automated bots within minutes. Temporary credentials limit the damage window.
</details>

<details>
<summary>2. How would you give an application on ECS access to DynamoDB without keys?</summary>

Define a task IAM role with a least-privilege policy for the table and set it as the task role in the task definition. The container's SDK gets temporary credentials from the ECS container credentials endpoint automatically.
</details>

<details>
<summary>3. How do you rotate an IAM user access key without downtime?</summary>

Create the second key, update the application to use it, confirm the old key is no longer used (`get-access-key-last-used`), set the old key to Inactive, wait to see if anything breaks, then delete it.
</details>

<details>
<summary>4. How would you audit an account for risky credentials?</summary>

Generate the IAM credential report, check root keys and MFA in `get-account-summary`, review last-used dates, enable Access Analyzer unused access findings, and use Config rules and Security Hub checks continuously.
</details>

<details>
<summary>5. How does a GitHub Actions workflow deploy to AWS without stored secrets?</summary>

It requests an OIDC token from GitHub, calls STS `AssumeRoleWithWebIdentity` against an IAM role whose trust policy trusts the GitHub OIDC provider with conditions on repository and branch, and receives short-lived credentials. See [086-github-actions-with-oidc](../../09-cicd/086-github-actions-with-oidc/README.md).
</details>

<details>
<summary>6. What preventive controls can you apply at the Organization level?</summary>

SCPs to deny creating IAM users and access keys (with a break-glass exception), region restrictions, required MFA conditions, Config conformance packs and Security Hub standards, GuardDuty everywhere, and an organization CloudTrail.
</details>

## 📚 Official docs

- [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [What is IAM Identity Center?](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
- [IAM tutorial: delegate access across accounts using roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html)

## 🔗 Related topics

- Previous: [017-identity-center-sso](../017-identity-center-sso/README.md)
- Next: [019-cross-account-access](../019-cross-account-access/README.md)
- [012-iam-fundamentals](../012-iam-fundamentals/README.md)
- [014-roles-and-sts](../014-roles-and-sts/README.md)
- [097-secrets-manager-and-parameter-store](../../11-security/097-secrets-manager-and-parameter-store/README.md)
- [086-github-actions-with-oidc](../../09-cicd/086-github-actions-with-oidc/README.md)
