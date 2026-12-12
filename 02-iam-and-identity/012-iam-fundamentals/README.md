# 012. IAM Fundamentals

> IAM (Identity and Access Management) decides who can sign in to your AWS account and what they are allowed to do. Every AWS request passes through it, so you learn it first.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (IAM, STS and Identity Center have no charge)

---

## 🧠 In plain English (real-world analogy)

Think of a **large office building with a security desk**.

- The **building owner** (the root user) has the master key to everything. You lock that key in a safe and almost never use it.
- **Staff badges** are identities. Each badge says who you are.
- A **rule book** (policy) says which doors each badge may open: "Accounting badge opens floors 2 and 3 only."
- Visitors and contractors get a **day pass** that expires tonight. That is a role with temporary credentials.
- The guard checks the badge **every time** you touch a door. Nobody is trusted because they were allowed yesterday.

| Office analogy | IAM term |
|---|---|
| Building owner's master key | **Root user** |
| A staff member's badge | **IAM user** (or an Identity Center user) |
| A department (accounting, IT) | **IAM group** |
| A day pass anyone with permission may wear for a while | **IAM role** |
| The rule book | **IAM policy** (JSON document) |
| The guard checking at each door | **IAM evaluation engine** |
| Floors and rooms | **AWS resources** (S3 buckets, EC2 servers...) |
| Opening a door, reading a file | **Action** (`s3:GetObject`) |

> 💡 **Where the analogy breaks:** in a building the guard stands at doors. In AWS **every API call** is a "door", and the answer is computed from several policy layers at once. Also, **no one has any access by default**. A new user can do nothing until you attach a policy.

---

## 🤔 Why does this exist?

- **Sharing one password is dangerous.** IAM gives each person and program their own identity, so you can see who did what.
- **Least privilege.** A reporting script should read data, not delete databases. IAM lets you grant only what is needed.
- **Programs need identities too.** A web server must read S3 without a human typing a password. Roles solve this with short-lived credentials.
- **Companies need guardrails.** Auditors ask "who can touch customer data?" IAM, CloudTrail and Access Analyzer answer it.
- **It is the control point for everything.** A mistake in IAM is the most common root cause of cloud breaches.

---

## ⚡ In one minute

- IAM is **global** (not tied to a Region), **free**, and **eventually consistent** (changes can take a few seconds to spread).
- **Authentication** = proving who you are. **Authorization** = deciding what you may do.
- Main building blocks: **root user, users, groups, roles, policies**.
- **Default is deny.** You need an explicit **Allow**, and an explicit **Deny** always wins.
- Humans should use **IAM Identity Center** (single sign-on with temporary credentials). Programs should use **roles**. Long-lived access keys are the last resort.
- Protect the **root user** with MFA (a passkey or security key is best) and do not create root access keys.
- Everything you do is a signed API call, recorded in **CloudTrail**.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Principal** | Whoever makes a request: a user, role, AWS service or an anonymous caller |
| **Identity** | A principal that lives inside IAM (user, group, role) |
| **Root user** | The email-and-password owner identity made when the account is created; has full power |
| **IAM user** | A long-term identity with a name, optional password and optional access keys |
| **Group** | A collection of users that share permissions (users only; groups cannot nest) |
| **Role** | An identity with permissions but no password; someone **assumes** it to get temporary credentials |
| **Policy** | A JSON document listing allowed or denied actions on resources |
| **Action** | An API operation like `ec2:StartInstances` |
| **Resource** | The thing acted on, named by its ARN |
| **Condition** | An extra test in a policy (source IP, MFA used, tag value...) |
| **Authentication** | Proving identity (password, MFA, key signature) |
| **Authorization** | Checking permission for the action |
| **MFA** | Multi-factor authentication: a second proof such as a passkey, security key or authenticator app code |
| **Access key** | An access key ID plus secret used by CLI and SDK; long-term and risky |
| **Temporary credentials** | Access key + secret + session token that expire (from STS) |
| **STS** | Security Token Service, the service that issues temporary credentials |
| **Identity Center** | IAM Identity Center: central sign-in for people across many accounts |
| **CloudTrail** | The service that logs API calls |

---

## 🟢 Level 1 - Beginner: the basics

### The big picture

```mermaid
flowchart LR
    P["Principal<br/>(person, app, service)"] -->|"1. signs a request"| A["Authentication<br/>who are you?"]
    A -->|"2. identity known"| Z["Authorization<br/>policy check"]
    Z -->|"Allow"| R["AWS resource<br/>(S3, EC2...)"]
    Z -->|"Deny / no match"| X["AccessDenied"]
```

Two questions are always asked, in order:

1. **Who is this?** (authentication)
2. **Is this identity allowed to do this action on this resource right now?** (authorization)

### The five building blocks

| Block | What it is | Who uses it |
|---|---|---|
| **Root user** | Account owner. Cannot be restricted by normal IAM policies. | Almost no one, only for a few special tasks |
| **IAM user** | Named identity with long-term credentials | Legacy and special cases; people should prefer Identity Center |
| **IAM group** | Bucket of users, attach policies once | Organizing IAM users |
| **IAM role** | Identity with no permanent password, assumed to get temporary keys | Servers, Lambda functions, federated people, other accounts |
| **IAM policy** | JSON rules attached to an identity or a resource | Everyone |

### Root user: a short list of rules

- It is created when you sign up and logs in with the **email and password**.
- It can do **everything**, including closing the account.
- **Do this once, on day one:**
  1. Turn on **MFA** (AWS now requires MFA for root users; a passkey or hardware key is the strongest choice).
  2. Do **not** create root access keys. If some exist, delete them.
  3. Use a **shared mailbox** and a strong, unique password in a password manager.
  4. Create a normal admin identity (Identity Center user is recommended) and use that for daily work.
  5. Use root only for the few tasks that require it (for example changing the account's email or closing the account; the docs list them under "Tasks that require root user credentials").

### How a request is decided (simple version)

```text
Is there an explicit Deny anywhere?              -> DENIED
Is there an Allow that applies?                  -> ALLOWED
Otherwise (nobody said yes)                      -> DENIED  (the "implicit deny")
```

Remember: **Deny beats Allow, and silence means no.**

### First hands-on: see who you are and look around IAM

**Cost:** free. Region: IAM is global; for other services we use **us-east-1**. We will not create anything yet.

**Console steps**

1. Sign in to the console. Click your name at the top right. You will see your **account ID** and your sign-in identity.
2. Search for **IAM** and open it. Look at the **Security recommendations** panel on the dashboard. It will warn about root MFA and access keys.
3. Click **Account settings** (or **Dashboard**) and set an **account alias** (for example `my-lab-acme`). It gives you a friendlier sign-in URL.
4. Open **Policies** and search for `ReadOnlyAccess`. Click it, then the **{} JSON** tab to read a real policy.

✅ You should see a policy with `"Effect": "Allow"` and long lists of actions.

**Same with the CLI**

```bash
# Who am I? Works with any credentials.
aws sts get-caller-identity
# Example result:
# {
#   "UserId": "AIDAEXAMPLE1234567890",
#   "Account": "123456789012",
#   "Arn": "arn:aws:iam::123456789012:user/lab-user"
# }

# Account-level IAM numbers (users, roles, policies, MFA, root keys)
aws iam get-account-summary

# What did AWS write in the ReadOnlyAccess policy?
aws iam get-policy --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
```

In `get-account-summary`, check `AccountMFAEnabled` (should be `1`) and `AccountAccessKeysPresent` (should be `0`, which means no root access keys).

**What just happened?**

- `get-caller-identity` is the **"whoami"** of AWS. Use it every time you are unsure which account or role your terminal is using.
- You read an **AWS managed policy**. It lives in a pseudo account called `aws`, so its ARN is `arn:aws:iam::aws:policy/...`.
- You did not change anything, so no cost and no risk.

### Try your first denial (safe)

If you are signed in as a limited identity, try something it should not do:

```bash
aws iam list-users
```

Possible error:

```text
An error occurred (AccessDenied) when calling the ListUsers operation: User: arn:aws:iam::123456789012:user/lab-user
is not authorized to perform: iam:ListUsers on resource: arn:aws:iam::123456789012:user/
because no identity-based policy allows the iam:ListUsers action
```

Read it left to right: **who** (the ARN), **what action** (`iam:ListUsers`), **on what**, and **why** ("no identity-based policy allows"). That sentence tells you exactly what is missing.

---

## 🟡 Level 2 - Practitioner: using it for real

### Policy types at a glance

| Policy type | Attached to | Purpose |
|---|---|---|
| **Identity-based** | User, group, role | Say what the identity can do |
| **Resource-based** | A resource (S3 bucket, SQS queue, KMS key, role trust policy) | Say who may use the resource, including other accounts |
| **Permissions boundary** | User or role | A ceiling on what identity policies can grant |
| **SCP** (service control policy) | Org, OU or account | A ceiling on all principals in the account |
| **RCP** (resource control policy) | Org, OU or account | A ceiling on what can be done to resources in the account |
| **Session policy** | A temporary session | Further narrows a role session |
| **ACL** | Some resources (legacy) | Old cross-account sharing; avoid |

Details of the JSON are in the policies topic. For now remember: **permissions boundaries, SCPs, RCPs and session policies never grant anything. They only limit.**

### How evaluation combines them

```mermaid
flowchart TD
    S["Request arrives"] --> D{"Any explicit Deny?<br/>(identity, resource, boundary, SCP, RCP, session)"}
    D -->|yes| N["DENY"]
    D -->|no| O{"Org SCP / RCP allow it?<br/>(if account is in an org)"}
    O -->|no| N
    O -->|yes| R{"Resource policy allows?<br/>(same account: enough by itself)"}
    R -->|yes| Y["ALLOW"]
    R -->|no| B{"Boundary and session policy allow it<br/>AND identity policy allows?"}
    B -->|yes| Y
    B -->|no| N
```

Simplified from the AWS "policy evaluation logic" page. Key facts from it:

- In the **same account**, an allow from either the identity-based policy or the resource-based policy is enough (the result is the union), unless something denies.
- A **permissions boundary** gives the **intersection** with identity policies.
- With an organization, an action must be allowed by the identity policy **and** SCPs (and RCPs where they apply). An explicit deny anywhere overrides.
- For **cross-account** access both sides must allow: the resource's policy and the caller's identity policy.

### Scenario 1: set up a safe admin and stop using root

Plan for a new learning account:

1. Turn on **MFA for root** (console: account menu, **Security credentials**).
2. Enable **IAM Identity Center** (recommended for people) and create yourself a user with the `AdministratorAccess` permission set. See the Identity Center topic.
3. Use that sign-in for everything. Store root credentials away.

If you only want a quick lab and are not using Identity Center yet, an IAM admin user is acceptable **in a throwaway account**, as long as it has MFA and no unused access keys:

```bash
aws iam create-user --user-name lab-admin
aws iam attach-user-policy --user-name lab-admin \
    --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
aws iam create-login-profile --user-name lab-admin \
    --password 'Use-A-Long-Random-Pass-1!' --password-reset-required
```

(Use your own long password; do not reuse anything real. The next topic goes deeper into users and groups.)

### Scenario 2: give a server access to S3 without keys

An EC2 server must read one bucket. Do **not** put access keys on the server. Use a **role** with an **instance profile** (the wrapper that attaches a role to EC2).

Steps in outline (details in the roles topic):

1. Create a role with a **trust policy** that lets `ec2.amazonaws.com` assume it.
2. Attach a **permissions policy** that allows `s3:GetObject` on `arn:aws:s3:::my-bucket-123/*`.
3. Launch the instance with that role.
4. The AWS SDK on the server finds temporary credentials automatically and refreshes them.

### Scenario 3: see what is going on

```bash
# Credential report: every user, password age, MFA, key age (takes a moment to generate)
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text | base64 --decode > cred-report.csv

# Which services has a role actually used? (helps to cut permissions)
aws iam generate-service-last-accessed-details \
    --arn arn:aws:iam::123456789012:role/app-role
# then: aws iam get-service-last-accessed-details --job-id <JobId from above>

# Who did what? last 10 console sign-ins and IAM events
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventSource,AttributeValue=iam.amazonaws.com \
    --max-results 10
```

The credential report is the quick audit: look for users with passwords but no MFA, and access keys older than 90 days.

### Integrations

| Service | How IAM connects |
|---|---|
| **CloudTrail** | Logs every IAM and API call; the source of truth for investigations |
| **IAM Access Analyzer** | Finds public or cross-account access and unused permissions; validates policies |
| **AWS Organizations** | SCPs and RCPs as guardrails across accounts |
| **IAM Identity Center** | Workforce sign-in with temporary role sessions |
| **KMS, S3, SQS, SNS, Lambda** | Resource-based policies |
| **EC2, ECS, EKS, Lambda** | Roles deliver temporary credentials to your code |
| **Config / Security Hub** | Rules such as "root has MFA", "no unused keys" |
| **CloudWatch / EventBridge** | Alarms and notifications on risky IAM events (root login, policy change) |

### Pricing model

- **IAM, STS and IAM Identity Center are free.** You pay only for the AWS resources your identities use.
- **IAM Access Analyzer**: external access findings are free. Unused access analysis and custom policy checks are paid. Check the pricing page.
- CloudTrail's first copy of management events is free in the event history; storing a trail in S3 costs the S3 storage. Extra trails and data events cost money.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `AccessDenied ... no identity-based policy allows` | Missing allow | Add the action and resource to a policy |
| `AccessDenied ... with an explicit deny in a service control policy` | An SCP blocks it | Ask the org admin; check the exact SCP |
| `... explicit deny in an identity-based policy` | A Deny statement matched | Find and fix the Deny (or its condition) |
| Newly created user cannot do anything | Default deny | Attach a policy |
| Change not working yet | IAM is eventually consistent | Wait a few seconds; do not rely on IAM changes inside hot code paths |
| `InvalidClientTokenId` / `SignatureDoesNotMatch` | Wrong, deleted or mistyped access key | `aws configure list`; check which key the CLI uses |
| `ExpiredToken` | Temporary credentials expired | Sign in again or refresh the role session |
| Works in console but not CLI | Different identities | Run `aws sts get-caller-identity` |
| Decoding an `Encoded authorization failure message` | Some services return an encoded message | `aws sts decode-authorization-message --encoded-message <text>` (needs `sts:DecodeAuthorizationMessage`) |

---

## 🔴 Level 3 - Architect: designing with it

### Identity strategy for an organization

```mermaid
flowchart TD
    IdP["Company identity provider<br/>(Okta, Entra ID, Google)"] --> IC["IAM Identity Center<br/>(management / delegated admin)"]
    IC -->|"permission sets"| A1["Account: prod"]
    IC -->|"permission sets"| A2["Account: dev"]
    IC -->|"permission sets"| A3["Account: security"]
    A1 --> WR["Workload roles<br/>(ECS task, Lambda, EC2)"]
    CI["CI/CD (OIDC federation)"] -->|"assume role"| A1
    SCP["SCPs / RCPs at the Organization"] -.guardrails.-> A1
    SCP -.guardrails.-> A2
```

| Principal type | Recommended identity | Credentials |
|---|---|---|
| Employees | Identity Center (federated from your IdP) | Temporary, MFA by IdP |
| Applications on AWS | Role (instance profile, task role, execution role, Pod Identity or IRSA) | Temporary, auto-rotated |
| CI/CD outside AWS | OIDC federation to a role (GitHub Actions, GitLab) or IAM Roles Anywhere | Temporary |
| Third-party SaaS | Cross-account role with an **external ID** | Temporary |
| Legacy tools that cannot use roles | IAM user with access keys, restricted by conditions | Long-term; rotate, monitor, plan to remove |
| Break-glass | A few emergency IAM users or roles, MFA, alarmed | Sealed credentials, tested yearly |

### Design principles

1. **Account boundary first.** An account is the strongest isolation unit. Put prod in its own account.
2. **Temporary credentials everywhere.** If a human has a long-lived key, ask why.
3. **Least privilege as a journey.** Start with AWS managed policies, observe usage with last-accessed data and CloudTrail, then tighten with Access Analyzer generated policies.
4. **Layer guardrails.** SCPs for "never" rules (leave the org, disable CloudTrail, use unapproved Regions), permission boundaries for delegated admin, identity policies for the actual grants.
5. **Separate duties.** The people who deploy are not those who can change logging or security settings.
6. **Detect, don't just prevent.** Alarm on root login, policy changes, access key creation, console login without MFA.
7. **Everything as code.** IAM in Terraform or CloudFormation, reviewed in pull requests, with policy validation in CI.

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| IAM users per person | Simple for one account | Long-term keys, sprawl, no SSO, hard offboarding | Tiny lab accounts only |
| Identity Center | One login, temporary access, many accounts | Needs setup, requires an IdP choice | Default for any team |
| Direct SAML/OIDC federation to IAM | Full control per account | You maintain it per account | Special cases, not covered by Identity Center |
| One broad role per team | Few things to manage | Over-privileged | Early stage, replace soon |
| Many fine-grained roles | Least privilege | Role and policy quota pressure, complexity | Regulated workloads |
| ABAC with tags | Scales with few policies | Needs strong tag governance | Many teams and projects |
| Permissions boundaries | Safe delegation | Hard to debug | Developer self-service role creation |

### Security essentials

- **Root:** MFA with phishing-resistant method, no keys, alert on any root use. In organizations, newer centralized root access management lets you remove root credentials from member accounts and perform privileged root tasks centrally (check the current docs for availability and steps).
- **Conditions that help:** `aws:MultiFactorAuthPresent`, `aws:SourceIp` or `aws:SourceVpce`, `aws:PrincipalOrgID` (restrict resource access to your organization), `aws:RequestedRegion`, `aws:SecureTransport`.
- **Confused deputy:** when a service acts on your behalf (for example CloudTrail writing to S3), use `aws:SourceArn` and `aws:SourceAccount` in trust and resource policies, and an **external ID** for third parties.
- **Data perimeter:** combine SCPs, RCPs and VPC endpoint policies so that only your identities access your resources from your network.
- **Privilege escalation paths** to review: `iam:PassRole` with broad resources, `iam:CreatePolicyVersion`, `iam:AttachUserPolicy`, `iam:PutRolePolicy`, `sts:AssumeRole` on admin roles, `lambda:UpdateFunctionCode` plus an admin execution role. Treat these actions like admin.
- **Detect:** GuardDuty (unusual API use), Security Hub, Config rules (`iam-root-access-key-check`, `mfa-enabled-for-iam-console-users`), Access Analyzer findings.

### Limits worth knowing (defaults)

| Item | Default | Adjustable |
|---|---|---|
| Roles per account | 1,000 | Up to 10,000 |
| Groups per account | 300 | Up to 500 |
| Customer managed policies per account | 1,500 | Up to 10,000 |
| Managed policies per role / user | 20 / 10 | Up to 25 / 20 |
| Managed policy size | 6,144 characters | No |
| Inline policy total per user / group / role | 2,048 / 5,120 / 10,240 characters | No |
| Role trust policy length | 2,048 characters | Up to 8,192 |
| STS requests | 600 per second per account per Region (shared across several calls) | Via Support |
| Role max session duration | 1 to 12 hours; role chaining capped at 1 hour | Per role setting |

### HA, DR and the "global" service

- IAM has a **single control plane in us-east-1**, with data replicated to every Region. Reads (authentication, authorization) are served locally and are very resilient. **Changes** (creating users, roles, policies) depend on the control plane, so in a major us-east-1 event you may be unable to make IAM changes.
- Design for that: **do not create IAM resources in a hot path** of your application. Pre-create roles, use pre-provisioned break-glass access, and keep emergency credentials that do not need the control plane to work.
- STS has **regional endpoints**. Use them (`AWS_STS_REGIONAL_ENDPOINTS=regional` in the CLI/SDK, which is the default in recent SDKs and CLI v2) so a call is local and does not depend on one Region.
- IAM is **eventually consistent**. Pipelines that create a role and immediately use it need retry logic.

### When NOT to use plain IAM users and policies

- For thousands of **customers** of your own app. Use **Amazon Cognito** or your own identity system, not IAM users.
- For **fine-grained, per-record business permissions** ("this user may see invoice 42"). Use app-level authorization (and maybe Amazon Verified Permissions).
- For secrets storage. Use Secrets Manager or Parameter Store.

### Equivalents

| Concept | AWS | Google Cloud | Azure |
|---|---|---|---|
| Workforce SSO | IAM Identity Center | Cloud Identity / Workforce Identity Federation | Microsoft Entra ID |
| Workload identity | IAM role, instance profile | Service account | Managed identity |
| Permission document | IAM policy (JSON, allow and deny) | IAM policy binding of roles to members (plus deny policies) | Azure RBAC role assignments |
| Org-wide guardrails | SCP, RCP | Organization Policy | Azure Policy and management group RBAC |
| Scope | Account | Project | Subscription / Resource group |

Different model: AWS uses **policy documents** with explicit Deny and complex evaluation. GCP and Azure assign **predefined roles** at a scope.

### Anti-patterns

- Using root for daily work or creating root access keys.
- `"Action": "*", "Resource": "*"` attached "temporarily" and forgotten.
- Access keys in source code, AMIs, container images or chat messages.
- One shared admin user with a shared password.
- Giving `iam:*` to developers without a permissions boundary.
- Never reviewing unused users, roles and keys.
- Trusting a role to `"Principal": {"AWS": "*"}` without strict conditions.

---

## 🌍 Real-world example

**Story:** A 40-person startup starts with one AWS account and 12 IAM users, each with admin and long-term keys. After a laptop theft, they decide to fix IAM in a week.

```mermaid
flowchart LR
    B["Before: 1 account, 12 admin users, keys on laptops, root keys exist"] --> M["Move: 3 accounts (prod, dev, security) in Organizations"]
    M --> S["Identity Center + company IdP, 3 permission sets"]
    S --> W["Workloads use roles (ECS task roles, Lambda roles)"]
    W --> G["SCP guardrails + CloudTrail org trail + Access Analyzer"]
    G --> A["After: 0 human access keys, root MFA, alarms on root use"]
```

**Decisions and numbers**

| Decision | Reason | Outcome |
|---|---|---|
| Delete the 12 IAM users and root keys after migrating | Long-lived keys are the main leak risk | 0 human keys remain; the credential report shows no keys older than 90 days |
| Permission sets: `Admin` (security team, 4 people), `PowerDev` (dev account only), `ReadOnly` (everyone for prod) | Different jobs, different blast radius | Developers can no longer change prod directly |
| Workloads moved to task and execution roles | No keys in config files | Found and rotated 9 keys that had been in a private repo |
| SCP: deny leaving org, disabling CloudTrail, and non-approved Regions | "Never" rules | A mis-clicked Region launch was blocked on day 3 |
| EventBridge rule: alert on root sign-in and on `CreateAccessKey` | Detect abuse fast | One alert in 6 months, a developer creating a key, which led to a conversation |
| Cost | IAM, STS and Identity Center are free | Added cost was only the org CloudTrail storage (a few dollars per month) |

---

## 🧹 Clean up

This topic created nothing, except the optional `lab-admin` user and alias.

```bash
# Remove the lab admin user (order matters: login profile, policies, then user)
aws iam delete-login-profile --user-name lab-admin
aws iam detach-user-policy --user-name lab-admin \
    --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
aws iam delete-user --user-name lab-admin

# Remove the alias if you set one
aws iam delete-account-alias --account-alias my-lab-acme

# Delete a local credential report copy
rm -f cred-report.csv
```

Deleting an IAM user fails if any access keys, MFA devices or group memberships remain. Remove those first (the error message tells you which).

---

## ⚠️ Common mistakes

| Mistake | Fix |
|---|---|
| Using the root user every day | Create an admin through Identity Center; lock root away with MFA |
| Creating access keys "just to test" and leaving them | Prefer Identity Center / roles; delete unused keys |
| Thinking an `Allow` in a boundary or SCP grants access | They only set the maximum; an identity or resource policy must also allow |
| Attaching `AdministratorAccess` to every developer | Use job-based permission sets and least privilege |
| Putting credentials on an EC2 server | Use an instance profile |
| Forgetting that Deny wins | Search for Deny statements first when debugging |
| No MFA on IAM users with console access | Require MFA; consider a policy that denies actions without MFA |
| Changing IAM and expecting it instantly | Eventual consistency; add retries and waits |
| Sharing one IAM user between people | One identity per person, so logs mean something |

---

## ✅ Check yourself

**Beginner**

1. What is the difference between authentication and authorization?
2. Which identity should you avoid for everyday work, and why?
3. What happens when no policy mentions an action?

**Architect**

4. A role has an Allow for `s3:*` but its permissions boundary allows only `s3:GetObject`. What can the role do on S3?
5. How should a CI system outside AWS deploy to your account without long-lived keys?

<details>
<summary>Answers</summary>

1. Authentication proves who you are. Authorization decides what that identity may do.
2. The root user. It has unlimited power, cannot be restricted by normal IAM policies, and a leak is catastrophic.
3. It is denied (implicit deny).
4. Only `s3:GetObject`. The effective permission is the intersection of the identity policy and the boundary.
5. Use OIDC federation (or IAM Roles Anywhere) so the CI job exchanges its token for temporary credentials of a narrowly scoped role, with a trust policy restricted to the exact repository and branch.
</details>

---

## 🎤 Interview questions

<details>
<summary>1. Explain IAM users, groups, roles and policies in one minute.</summary>

Users are long-term identities for a person or app. Groups collect users to share policies. Roles are identities without credentials that are assumed to get temporary credentials, used by services, federated people and other accounts. Policies are JSON documents that allow or deny actions on resources and attach to identities or resources.
</details>

<details>
<summary>2. How does AWS evaluate a request?</summary>

It authenticates the caller, collects all policies that apply, and decides. Any explicit deny wins. Otherwise the request needs an allow, and it must also pass any SCP, RCP, permissions boundary and session policy. No allow means an implicit deny.
</details>

<details>
<summary>3. Why prefer roles over access keys?</summary>

Role credentials are temporary and rotate automatically, so a leak expires quickly. Access keys are long-lived, easy to leak in code or logs, and need manual rotation.
</details>

<details>
<summary>4. How do you secure a new AWS account?</summary>

MFA on root, no root keys, an account alias, Identity Center for people, CloudTrail on, billing alarms, a guardrail SCP if in an organization, and a review with Access Analyzer and the credential report.
</details>

<details>
<summary>5. Is IAM regional?</summary>

No. IAM is a global service: users, roles and policies exist account-wide. The control plane lives in us-east-1 with data replicated to every Region, so do not make IAM changes part of a hot path.
</details>

<details>
<summary>6. What is a permissions boundary and when would you use it?</summary>

A managed policy that sets the maximum permissions an identity-based policy can grant to a user or role. Use it to let developers create their own roles safely without being able to exceed an agreed ceiling.
</details>

---

## 📚 Official docs

- [What is IAM?](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [IAM and AWS STS quotas](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html)
- [Methods to assume a role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use.html)

---

## 🔗 Related topics

- Previous: [011 Tags, ARNs and naming](../../01-aws-fundamentals/011-tags-arns-and-naming/README.md)
- Next: [013 Users and groups](../013-users-and-groups/README.md)
- [014 Roles and STS](../014-roles-and-sts/README.md)
- [015 Policies and JSON](../015-policies-and-json/README.md)
- [017 Identity Center (SSO)](../017-identity-center-sso/README.md)
- [020 Access Analyzer and least privilege](../020-access-analyzer-and-least-privilege/README.md)
- [009 Shared responsibility model](../../01-aws-fundamentals/009-shared-responsibility-model/README.md)
