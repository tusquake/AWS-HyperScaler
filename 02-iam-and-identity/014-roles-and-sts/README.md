# 014. IAM Roles and STS

> An IAM role is an identity with no password that anyone (or any service) you trust can temporarily "put on". STS hands out the short-lived credentials that make it work.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** Free (IAM and STS have no charge; the lab creates one role and deletes it)

## 🧠 In plain English (real-world analogy)

Think of a **hotel staff badge room**.

- There is a **cabinet of badges**: "Housekeeping", "Kitchen", "Manager". Each badge opens certain doors.
- A badge is **not a person**. Anyone allowed to borrow it can wear it for a shift.
- At the front desk, a clerk checks your ID: "Are you on the list for the Kitchen badge?" That list is the **trust policy**.
- The badge opens only certain doors. That is the **permissions policy**.
- The badge has an **expiry time**, printed on it. After your shift it stops working. You never keep it.
- The desk writes your **name and time** on a sheet when you borrow a badge, so there is an audit trail.

| Analogy | AWS term |
|---|---|
| The badge | IAM role |
| The list of who may borrow it | Trust policy (assume role policy) |
| The doors it opens | Permissions policy |
| The front desk clerk | AWS STS (Security Token Service) |
| Borrowing the badge | `AssumeRole` |
| The expiry time | Session duration |
| The sign-out sheet | CloudTrail log with the session name |

**Where the analogy breaks:** a hotel badge is one object. In AWS, when you assume a role, STS creates a **new set of temporary keys** for you. The role itself stays in the cabinet unchanged, and many people can wear it at once, each with their own separate session.

## 🤔 Why does this exist?

- Long-lived access keys get **leaked**. A key that expires in an hour is far safer.
- A server or Lambda function needs permissions, but **cannot type a password**. A role gives it credentials automatically.
- Companies have **many accounts**. Staff must reach another account without a second login. Roles let them cross.
- Third parties (a monitoring vendor) need limited access that you can **cut off** without sharing secrets.
- **Least privilege** works better when you grant "just this job's access" for a short time, rather than permanent rights.

## ⚡ In one minute

- A **role** is an identity with permissions but **no long-term credentials** (no password, no access key).
- A role has two policy parts: a **trust policy** (who can assume it) and **permissions policies** (what it can do).
- **STS** (Security Token Service) issues **temporary credentials**: an access key ID, a secret key and a **session token**. Keys starting with `ASIA` are temporary.
- Default session length for `AssumeRole` is **1 hour**. It can be **15 minutes to 12 hours**, up to the role's maximum session duration (1 to 12 hours).
- **Role chaining** (a role assuming another role) limits the session to **1 hour** maximum.
- Who uses roles: **EC2** (instance profile), **Lambda** (execution role), **ECS/EKS** tasks and pods, **people via SSO**, **other AWS accounts**, **CI/CD systems** using OIDC.
- The Console action "switch role" is just `AssumeRole` with clicks.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Role | An identity with permissions that others can assume |
| Principal | Anyone or anything that can make a request: a user, role, service or account |
| Trust policy | Resource policy on a role that says who may assume it |
| Permissions policy | Identity policy on a role that says what it may do |
| STS | AWS Security Token Service. Issues temporary credentials |
| AssumeRole | The API call that returns temporary credentials for a role |
| Session | One period of using the temporary credentials |
| Session token | Third part of temporary credentials. Required with the key pair |
| Role session name | A label you give your session; it appears in logs |
| Instance profile | The container that attaches a role to an EC2 instance |
| Service role | A role that an AWS service assumes to act for you |
| Service-linked role | A special role owned by a service, with a fixed policy |
| External ID | A shared secret value to prevent the confused deputy problem |
| Federation | Using an outside identity (company login, Google) to get AWS access |
| OIDC / SAML | Standards for federated login |
| Max session duration | The longest a role session may last (1 to 12 hours) |

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

A role is a **definition** stored in IAM. It does not hold keys. When a trusted caller asks to use it, STS does this:

1. **Check the caller.** Is this a valid, signed request from a known identity (user, role, federated identity)?
2. **Check the role's trust policy.** Does it list the caller as allowed to assume it, with conditions met (for example MFA, external ID)?
3. **Check the caller's own permission** (for same-account use, either side may grant; for cross-account use, **both** the trust policy and the caller's identity policy must allow `sts:AssumeRole`).
4. **Mint temporary credentials**, valid for the chosen time, and return them.
5. The caller signs future requests with those credentials. AWS then evaluates the **role's permissions policy**, **not the caller's original permissions**.

That last point surprises people: once you assume a role, you **give up** your original permissions for that session and act as the role.

```mermaid
sequenceDiagram
    participant U as Caller (user or service)
    participant S as STS
    participant R as Role (trust + permissions)
    participant X as AWS service (for example S3)
    U->>S: AssumeRole(role ARN, session name)
    S->>R: Check trust policy
    R-->>S: Caller is trusted
    S-->>U: Temporary keys + session token (expires)
    U->>X: Request signed with temporary keys
    X->>R: Evaluate role permissions
    X-->>U: Allowed or denied
```

Why designed like this? Short-lived keys limit damage. Separating "who may become this" from "what it can do" lets you change each without touching the other.

### The two policies on every role

**Trust policy** (who can assume). Example: let the EC2 service assume the role.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Permissions policy** (what it can do). Example: read one bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::my-bucket-123",
        "arn:aws:s3:::my-bucket-123/*"
      ]
    }
  ]
}
```

The trust policy is a **resource-based policy attached to the role**. The `Principal` element appears only in resource-based policies. Policies are covered fully in [015-policies-and-json](../015-policies-and-json/README.md).

### Who can wear a role? Types of trusted principals

| Trusted principal | Use |
|---|---|
| AWS service (`ec2.amazonaws.com`, `lambda.amazonaws.com`) | A service runs code as the role |
| IAM user or role in the **same** account | Developer or admin switching roles |
| Another **account** (`arn:aws:iam::222222222222:root`) | Cross-account access |
| SAML provider | Company login (Active Directory) |
| OIDC provider | GitHub Actions, EKS service accounts, mobile login |
| IAM Identity Center | People signing in with SSO get a role in each account |

### Kinds of roles you meet

| Kind | Who creates it | Notes |
|---|---|---|
| Customer-managed role | You | Most common |
| Service role | You, for a service (for example CodeBuild) | The service assumes it on your behalf |
| Service-linked role | The service | Fixed name and policy; you cannot edit the policy. Example: `AWSServiceRoleForElasticLoadBalancing` |
| Identity Center permission set role | Identity Center | Created in each account, names start with `AWSReservedSSO_` |
| Instance profile role | You | The role sits inside an instance profile for EC2 |

### First hands-on: create a role and use it from the CLI

**Cost:** Free. IAM is global; any Region works. Default example Region `us-east-1`.

**Goal:** create a role that your own user can assume to **read S3 buckets**, then assume it and prove the identity changed.

**Console steps:**

1. IAM > **Roles** > **Create role**.
2. Trusted entity type: **AWS account** > **This account**. Next.
3. Permissions: search `AmazonS3ReadOnlyAccess`, tick it. Next.
4. Role name `demo-s3-reader`. Create role.
5. Open the role and note its **ARN**.

**Command steps** (CloudShell is fine). Replace `123456789012` with your account ID. First find your own ARN:

```bash
aws sts get-caller-identity
```

Create a trust file naming your account (this version trusts any principal **in your account** that has permission to call AssumeRole):

```bash
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::123456789012:root" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role \
  --role-name demo-s3-reader \
  --assume-role-policy-document file://trust.json

aws iam attach-role-policy \
  --role-name demo-s3-reader \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

Now assume it. (IAM changes can take a few seconds to spread. If you get AccessDenied, wait 10 seconds and retry. Your own identity also needs `sts:AssumeRole` permission; an admin has it.)

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/demo-s3-reader \
  --role-session-name my-lab-session
```

✅ **You should see** JSON like:

```text
{
  "Credentials": {
    "AccessKeyId": "ASIAEXAMPLEEXAMPLE",
    "SecretAccessKey": "....",
    "SessionToken": "....",
    "Expiration": "2026-12-16T15:04:05+00:00"
  },
  "AssumedRoleUser": {
    "AssumedRoleId": "AROAEXAMPLE:my-lab-session",
    "Arn": "arn:aws:sts::123456789012:assumed-role/demo-s3-reader/my-lab-session"
  }
}
```

Use those credentials (treat them as secrets, even if short-lived). Easier: let the CLI do it with a profile. Add to `~/.aws/config`:

```ini
[profile s3reader]
role_arn = arn:aws:iam::123456789012:role/demo-s3-reader
source_profile = default
role_session_name = my-lab-session
```

```bash
aws sts get-caller-identity --profile s3reader
aws s3 ls --profile s3reader
aws s3 mb s3://my-bucket-123-demo --profile s3reader   # should fail
```

✅ **You should see:** the first command shows an `assumed-role/demo-s3-reader/...` ARN. `s3 ls` works. The `mb` (make bucket) command fails with:

```text
An error occurred (AccessDenied) when calling the CreateBucket operation: User: arn:aws:sts::123456789012:assumed-role/demo-s3-reader/my-lab-session is not authorized to perform: s3:CreateBucket
```

**What just happened?**

- STS checked your caller against the trust policy and issued temporary keys.
- With the profile, the CLI called `AssumeRole` for you and refreshed the keys automatically.
- Your identity became the **role** (`assumed-role/...`). You got the role's read-only power and lost your own admin power for that command. That is least privilege in action.

## 🟡 Level 2 - Practitioner: using it for real

### The credentials, in detail

| Part | Looks like | Notes |
|---|---|---|
| Access key ID | starts `ASIA` | `AKIA` means a long-term IAM user key; `ASIA` means temporary |
| Secret access key | long random string | Used to sign requests |
| Session token | very long string | **Must** be sent with the other two |
| Expiration | timestamp | After this, calls fail with `ExpiredToken` |

Session length rules:

| Method | Default | Range |
|---|---|---|
| `AssumeRole` | 1 hour | 15 minutes up to the role's max (1 to 12 hours) |
| Role chaining | 1 hour | Fixed max of 1 hour |
| Console role switch | 1 hour | Limited by the role max and your own session |
| `AssumeRoleWithSAML` / `AssumeRoleWithWebIdentity` | 1 hour | 15 minutes up to the role max |
| EC2 instance profile | Rotated automatically about every 6 hours | Managed for you |

Set the maximum on a role:

```bash
aws iam update-role --role-name demo-s3-reader --max-session-duration 7200
```

### STS API calls you should know

| Call | Who calls it | Purpose |
|---|---|---|
| `AssumeRole` | IAM identity | Same-account or cross-account role |
| `AssumeRoleWithSAML` | Federated user | Company login (SAML) |
| `AssumeRoleWithWebIdentity` | Federated app | OIDC login (GitHub, EKS pods) |
| `GetSessionToken` | IAM user | Temporary keys, mainly to add MFA to a user |
| `GetFederationToken` | IAM user (custom broker) | Legacy custom federation |
| `GetCallerIdentity` | Anyone | "Who am I?" No permission needed |
| `DecodeAuthorizationMessage` | Admin | Decode the coded part of some AccessDenied errors |

### Session features

- **Session name:** pick something meaningful (a username or ticket ID). It appears in CloudTrail as part of the ARN.
- **Session policy:** an extra inline policy passed when assuming. Result = **intersection** of the role's permissions and the session policy. Useful to narrow access for one task. Limited to 2,048 characters of plain text, and up to 10 managed policy ARNs.
- **Session tags:** key-value tags passed during assume; used in conditions for attribute-based access control (ABAC).
- **Source identity:** a value that stays through role chains and shows the original person in logs.
- **MFA:** require it with `aws:MultiFactorAuthPresent` in the trust policy, and pass `--serial-number` and `--token-code`.

Example trust policy requiring MFA for a human:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::123456789012:root" },
    "Action": "sts:AssumeRole",
    "Condition": { "Bool": { "aws:MultiFactorAuthPresent": "true" } }
  }]
}
```

### Mini scenario 1: an EC2 app that reads from S3 with no keys

1. Create a role trusting `ec2.amazonaws.com`, with S3 read permission (as in Level 1).
2. Attach it to an instance. When you use the Console, it creates the **instance profile** for you. With the CLI, create the profile and add the role:

```bash
aws iam create-instance-profile --instance-profile-name app-profile
aws iam add-role-to-instance-profile --instance-profile-name app-profile --role-name app-role
aws ec2 associate-iam-instance-profile \
  --instance-id i-0abc1234567890def \
  --iam-instance-profile Name=app-profile
```

3. Inside the instance, the SDK reads credentials from the **instance metadata service (IMDS)** at `169.254.169.254` and refreshes them for you. Your code needs no keys.

Prefer **IMDSv2** (token-based) and block IMDSv1 on new instances so a web flaw cannot easily steal the role keys.

### Mini scenario 2: a Lambda execution role

Every Lambda function needs an **execution role**. The trust policy names `lambda.amazonaws.com`. At minimum it needs permission to write logs (`AWSLambdaBasicExecutionRole`). Add only what the function needs, for example `dynamodb:PutItem` on one table.

```bash
aws iam create-role --role-name my-fn-role \
  --assume-role-policy-document file://lambda-trust.json
aws iam attach-role-policy --role-name my-fn-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
```

See [../../07-serverless-event-driven/070-lambda-basics/README.md](../../07-serverless-event-driven/070-lambda-basics/README.md).

### Mini scenario 3: GitHub Actions deploys without stored keys

Use OIDC federation. In IAM, create an **OIDC identity provider** for `token.actions.githubusercontent.com`, then a role whose trust policy limits **which repository and branch** may assume it:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": { "token.actions.githubusercontent.com:aud": "sts.amazonaws.com" },
      "StringLike": { "token.actions.githubusercontent.com:sub": "repo:my-org/my-repo:ref:refs/heads/main" }
    }
  }]
}
```

Always include a `sub` condition. A trust policy that accepts any repository is a classic vulnerability.

### The PassRole permission

When you give a role **to a service** (for example launching an EC2 instance with a role, or creating a Lambda with an execution role), you need `iam:PassRole` on that role. This stops a low-privilege user from handing a powerful role to a resource they control. Restrict it with `Resource` and the `iam:PassedToService` condition.

```json
{
  "Effect": "Allow",
  "Action": "iam:PassRole",
  "Resource": "arn:aws:iam::123456789012:role/app-role",
  "Condition": { "StringEquals": { "iam:PassedToService": "ec2.amazonaws.com" } }
}
```

### Monitoring and audit

- **CloudTrail** records `AssumeRole` events (in the account that owns the role) with the caller, role, session name and source IP.
- Every later call shows the session ARN `assumed-role/<role>/<session-name>`. Meaningful session names make investigations quick.
- IAM **Access Advisor** shows the last time a role used each service, so you can trim permissions.

### Troubleshooting

| Error / symptom | Cause | Fix |
|---|---|---|
| `AccessDenied ... is not authorized to perform: sts:AssumeRole on resource: arn:aws:iam::123456789012:role/demo-s3-reader` | Trust policy does not list you, or your identity policy does not allow AssumeRole (cross-account needs both) | Fix the trust `Principal`; add `sts:AssumeRole` to your policy |
| `An error occurred (ValidationError) ... Cannot exceed the maximum session duration` / `DurationSeconds exceeds the MaxSessionDuration` | Asked for longer than the role allows | Lower duration or raise `--max-session-duration` |
| `DurationSeconds exceeds the 1 hour session limit for roles assumed by role chaining` | Chained roles are capped at 1 hour | Use a shorter duration |
| `ExpiredToken` / `The security token included in the request is expired` | Credentials timed out | Assume again or refresh the profile |
| `InvalidClientTokenId` | Wrong or deleted key, or mixed key and token | Unset stale `AWS_*` variables |
| `MalformedPolicyDocument: Invalid principal in policy` | The named user or role was deleted or misspelled (stored as a unique ID) | Fix ARN; recreate trust |
| Works in console but not CLI | Env variables override the profile | `env | grep AWS_`; `aws configure list` |
| Instance cannot get credentials | No instance profile, IMDS hop limit too low in a container, or IMDS disabled | Attach profile; set hop limit 2 for containers |
| `AccessDenied` after role change | IAM eventual consistency | Wait and retry |

## 🔴 Level 3 - Architect: designing with it

### Design patterns

| Pattern | How | Why |
|---|---|---|
| Humans -> SSO -> role per account | Identity Center creates roles in each account | No IAM users; central control |
| Workload -> its own role | One role per app or function, least privilege | Small blast radius |
| Central tooling role | A deploy role in each account trusts the CI account | One pipeline, many accounts |
| Break-glass role | Rarely used admin role, MFA required, alarms on use | Emergency access |
| Permission boundary on delegated roles | Caps what a delegated admin can create | Safe self-service (see [016](../016-permissions-boundaries-and-scps/README.md)) |
| ABAC with session tags | Match `aws:PrincipalTag` to `aws:ResourceTag` | Scale without writing a policy per project |

### Trade-offs: how workloads get credentials

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| IAM role (instance, task, execution) | Automatic, rotated, no secrets | Tied to AWS compute | Anything running on AWS |
| IAM Roles Anywhere | Roles for on-premises servers via X.509 certificates | Needs a private CA | Servers outside AWS |
| OIDC federation | No stored keys for CI/CD and Kubernetes | Trust policy must be tight | GitHub, GitLab, EKS |
| IAM user access keys | Works anywhere | Long-lived, leak risk, rotation burden | Last resort |
| EKS Pod Identity / IRSA | Per-pod roles | Setup work | Kubernetes workloads (see [../../06-containers-and-kubernetes/067-eks-security-irsa-and-pod-identity/README.md](../../06-containers-and-kubernetes/067-eks-security-irsa-and-pod-identity/README.md)) |

### Security design

- **Tight trust policies.** Name exact principals. Avoid `"Principal": "*"` without strong conditions. For service principals add `aws:SourceArn` and `aws:SourceAccount` to prevent the **confused deputy** problem (a service tricked into acting for someone else's resource).
- **Short sessions** for powerful roles. Admin sessions of 1 hour are easier to defend than 12.
- **Separate roles by job**, not one "AdminEverything".
- **Deny the dangerous:** use SCPs or boundaries to block creating users, access keys, or editing the IAM trust policies in workload accounts.
- **Log and alert** on `AssumeRole` by unusual principals, and on use of break-glass roles.
- **Role name stability:** a trust policy referencing a role stores a unique ID. If you delete and recreate a role with the same name, old references break (they show as `AROA...` IDs).

### Limits to know (verify in Service Quotas and IAM quotas)

| Limit | Typical default |
|---|---|
| Roles per account | 1,000 (adjustable) |
| Managed policies attached to a role | 10 (adjustable up to 20) |
| Trust policy size | 2,048 characters by default (adjustable up to 4,096) |
| Role max session duration | 1 to 12 hours |
| Role chaining session | 1 hour fixed |
| Session policy size | 2,048 characters plain text |
| Role name length | 64 characters |
| Instance profiles per account | 1,000 (adjustable) |

Big organizations hit the **trust policy size** limit when listing many accounts. Use `aws:PrincipalOrgID` instead of listing every account.

### HA, DR and the control plane

- IAM is a **global** service with its control plane in `us-east-1`. Data plane calls (using credentials already issued) keep working during many problems.
- STS has **regional endpoints**. Use the endpoint in your Region (`sts.us-east-1.amazonaws.com` or others) for lower latency and to avoid depending on a single Region. Make sure STS is enabled for opt-in Regions.
- Design your **break-glass**: keep an emergency path that does not depend on your identity provider being up.

### Cost levers

IAM roles and STS are **free**. The "cost" is operational: more roles mean more review work. Use Access Analyzer and generated policies to keep them lean (see [../020-access-analyzer-and-least-privilege/README.md](../020-access-analyzer-and-least-privilege/README.md)).

### When NOT to use a role

- When a **resource-based policy** is simpler. For one-way, same-purpose access (for example an S3 bucket policy letting another account read), a resource policy lets the caller keep their own identity and logs. (Trade-off: you lose the "switch identity" boundary.)
- When a user just needs to read something in their own account. Give them a direct identity policy via a group or permission set.

### Alternatives and equivalents

| Idea | AWS | Google Cloud | Azure |
|---|---|---|---|
| Identity for workloads | IAM role | Service account | Managed identity |
| Temporary credentials | STS | Short-lived tokens / impersonation | Entra tokens |
| Switch identity | `AssumeRole` | Service account impersonation | Not direct; use role assignments |
| Federation for CI | OIDC provider + role | Workload Identity Federation | Federated credentials |

### Anti-patterns

- Putting long-lived access keys on an EC2 instance that already could have a role.
- One shared role for all apps.
- Trust policy with `Principal: {"AWS": "*"}` and no condition.
- GitHub OIDC role without a `sub` condition.
- Allowing `iam:PassRole` on `*`.
- Setting every role to 12-hour sessions "to avoid re-login".
- Using the role session name `session` everywhere, so logs are useless.
- Role chaining three levels deep, making audits hard.

## 🌍 Real-world example

A company has four accounts: `shared-tools`, `dev`, `staging`, `prod`. The pipeline lives in `shared-tools`.

**Flow:**

1. A developer pushes code. CodeBuild (in `shared-tools`) runs with its **service role**.
2. To deploy to `prod`, it assumes `prod-deployer`, a role in the prod account whose trust policy lists only the CodeBuild role ARN. No external ID is needed, because both accounts belong to the same company.
3. `prod-deployer` can update only the CloudFormation stacks tagged `app=shop` (ABAC), and its permission boundary blocks any IAM user or key creation.
4. The session lasts 1 hour (default). CloudTrail in prod shows `AssumeRole` from the CodeBuild role with session name `build-4821`.

```mermaid
flowchart LR
    DEV["Developer push"] --> CB["CodeBuild role (shared-tools)"]
    CB -->|"AssumeRole, 1 hour"| PD["prod-deployer role (prod)"]
    PD --> CFN["CloudFormation stack app=shop"]
    PD --> CT["CloudTrail: session build-4821"]
```

**Numbers:** 40 deployments a day, 40 short sessions, **zero** stored keys. In the old design, one admin key was shared in a CI secret for 3 years and was never rotated.

**Reasoning:** the trust policy answers "who may deploy", the permissions policy answers "what can a deploy touch", and the short session limits time. Each piece is separately reviewable.

## 🧹 Clean up

```bash
aws iam detach-role-policy --role-name demo-s3-reader \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam delete-role --role-name demo-s3-reader
rm -f trust.json
```

Also delete the `[profile s3reader]` block from `~/.aws/config`. If you did the EC2 example, remove the instance profile (`remove-role-from-instance-profile`, then `delete-instance-profile`) and terminate the instance.

## ⚠️ Common mistakes

- Thinking the **trust policy** controls permissions. It controls only **who can assume**.
- Forgetting that cross-account needs **both** sides to allow: the role's trust and the caller's `sts:AssumeRole`.
- Keeping admin power and role power in mind at once. After assuming, you have only the role's permissions.
- Leaving `Principal: "*"` in a trust policy.
- Missing the **instance profile** step for EC2 (the Console hides it; the CLI does not).
- Forgetting `iam:PassRole` when a service must use the role.
- Storing temporary credentials in a file as if permanent.
- Using the same session name for everyone.
- Hitting the 1-hour limit on chained roles and being surprised.

## ✅ Check yourself

**Beginner**

1. What is the difference between a role and an IAM user?
2. What are the two policies on a role, and what does each do?
3. How can you tell temporary keys from long-term keys?

**Architect**

4. Your trust policy lists 60 account IDs and hits the size limit. What do you do?
5. Why should a GitHub Actions role always have a `sub` condition?

<details>
<summary>Answers</summary>

1. A user has long-term credentials and represents one person or app. A role has none; you assume it and get temporary credentials.
2. The trust policy says who can assume the role. The permissions policy says what the role can do.
3. Temporary keys start with `ASIA` and come with a session token and an expiry. Long-term user keys start with `AKIA`.
4. Use `aws:PrincipalOrgID` (or a list of organizational units) as a condition, so any account in your Organization is trusted, then narrow with tags or roles.
5. Without it, any repository using the same OIDC provider could assume your role. The `sub` claim limits it to your repo and branch.
</details>

## 🎤 Interview questions

1. **What does `sts:AssumeRole` return and how long does it last?**
   <details><summary>Answer</summary>Temporary credentials (access key ID, secret key, session token) plus expiry. Default 1 hour; 15 minutes up to the role's max session (1 to 12 hours). Chained roles are capped at 1 hour.</details>

2. **How do EC2 instances get credentials from a role?**
   <details><summary>Answer</summary>Through an instance profile that contains the role. The SDK fetches and refreshes temporary credentials from the instance metadata service. Use IMDSv2.</details>

3. **What is the confused deputy problem and how do you prevent it?**
   <details><summary>Answer</summary>A trusted party (a service or vendor) is tricked into using its access on behalf of someone else's resource. Prevent with an external ID for third parties and `aws:SourceArn` / `aws:SourceAccount` conditions for services.</details>

4. **Difference between a service role and a service-linked role?**
   <details><summary>Answer</summary>A service role is one you create and manage for a service to assume. A service-linked role is predefined by the service, with a fixed policy you cannot change, and is created or deleted through the service.</details>

5. **Why use roles instead of IAM user keys for CI/CD?**
   <details><summary>Answer</summary>No long-lived secret to leak or rotate, short sessions, scoped trust by repo and branch, and clear audit through session names.</details>

6. **What does iam:PassRole protect against?**
   <details><summary>Answer</summary>Privilege escalation: a user creating a resource (like EC2 or Lambda) with a more powerful role than they could use themselves.</details>

## 📚 Official docs

- [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [AssumeRole API reference](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)
- [Temporary security credentials in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [Confused deputy problem](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html)
- [Configure OpenID Connect in AWS for GitHub Actions](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)

## 🔗 Related topics

- Previous: [013. Users and groups](../013-users-and-groups/README.md)
- Next: [015. Policies and JSON](../015-policies-and-json/README.md)
- Related: [012. IAM fundamentals](../012-iam-fundamentals/README.md)
- Related: [019. Cross-account access](../019-cross-account-access/README.md)
- Related: [017. Identity Center (SSO)](../017-identity-center-sso/README.md)
- Related: [067. EKS security: IRSA and Pod Identity](../../06-containers-and-kubernetes/067-eks-security-irsa-and-pod-identity/README.md)
