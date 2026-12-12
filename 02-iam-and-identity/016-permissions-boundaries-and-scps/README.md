# 016. Permissions Boundaries and SCPs

> Permissions boundaries and Service Control Policies (SCPs) are guardrails that set the maximum permissions an identity or a whole account can ever have, no matter what other policies say.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (IAM and Organizations have no charge). The SCP hands-on needs an AWS Organization with at least one member account; the boundary hands-on works in a single account.

## 🧠 In plain English (real-world analogy)

Think of a **big company with a corporate rulebook** and an **office manager with a budget card**.

- The company (headquarters) says: "No employee in any branch may ever sign a contract above 10,000 dollars." That rule applies to every branch, even if a branch manager writes a note saying "go ahead".
- A branch manager can hire a new assistant and give them a card. But headquarters says: "Any card you hand out must have a spending cap of 500 dollars." The manager can hand out cards, but cannot hand out a card without the cap.
- Neither the rulebook nor the cap **gives** anyone money. They only say how high the limit can go. Someone still has to actually load the card.

| Analogy | AWS term |
|---|---|
| Headquarters rulebook that covers every branch | **Service Control Policy (SCP)** attached to an Organization, OU or account |
| One branch office | A member **AWS account** |
| The cap on a card handed out by the manager | **Permissions boundary** on an IAM user or role |
| Money actually loaded on the card | **Identity-based policy** (the policy that really grants access) |
| "No contracts above 10,000, ever" | An SCP **Deny** statement |
| Headquarters' own staff | The **management account** (SCPs do not apply to it) |

**Where the analogy breaks:** in real life a rulebook might be bypassed by a friendly boss. In AWS the guardrail is enforced by the platform on every single API call. Not even the root user of a member account can step over an SCP.

## 🤔 Why does this exist?

- **Admins of an account are powerful.** Someone with `iam:*` in an account can create new admins. Without a ceiling, one mistake in one account can open everything.
- **You want rules that nobody inside an account can remove.** "Never leave our approved Regions" or "never turn off CloudTrail" must hold even if a developer has `AdministratorAccess`.
- **Delegation needs a safety net.** You want developers to create their own IAM roles (so you are not a bottleneck) but you do not want them to create a role more powerful than themselves.
- **Compliance.** Auditors like a short list of "this can never happen here" controls that are easy to read and prove.
- **Blast radius.** If an access key leaks, the damage is capped by the guardrails, not only by the key owner's own policy.

## ⚡ In one minute

- A guardrail **never grants** permissions. It only **limits** what other policies can grant.
- **SCP** = a guardrail on a whole **account** (or OU, or the whole Organization). Needs AWS Organizations with "all features" enabled.
- **Permissions boundary** = a guardrail on one **IAM user or role** inside an account.
- Effective permission = the **intersection** (overlap) of: SCP, boundary, and identity policy (and session policy if used). An explicit Deny anywhere wins.
- SCPs do **not** affect the **management account**, and do not affect **service-linked roles**.
- SCPs **do** affect the root user of member accounts.
- A newer sibling exists: **Resource Control Policies (RCPs)**. SCPs limit what your identities can do. RCPs limit what can be done **to your resources**, even by outsiders.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Guardrail | A rule that sets a ceiling on permissions without granting any. |
| SCP (Service Control Policy) | An Organizations policy that sets the maximum permissions for IAM users and roles in member accounts. |
| RCP (Resource Control Policy) | An Organizations policy that sets the maximum permissions on resources in member accounts. |
| Permissions boundary | A managed policy attached to a user or role that caps what its identity policies can allow. |
| OU (Organizational Unit) | A folder of accounts inside an Organization. SCPs can attach to it. |
| Root (of the Organization) | The top of the OU tree. Not the same as the account root user. |
| Management account | The account that owns the Organization and its bill. SCPs do not restrict it. |
| FullAWSAccess | The default SCP that allows everything. It is attached to every OU and account when you start. |
| Allow list / deny list | Two SCP styles: block everything except what you list, or allow everything except what you list. |
| Implicit deny | Denied only because nothing allowed it. |
| Explicit deny | A `Deny` statement. It overrides any Allow. |
| Session policy | An extra policy passed when a role is assumed. It can only narrow permissions. |
| Service-linked role | A role created by an AWS service. SCPs cannot restrict it. |

## 🟢 Level 1 - Beginner: the basics

### Step 1: remember how normal permissions work

By default AWS denies everything. A person can do something only if some **policy allows it**. That policy is usually attached to their user or role (an **identity-based policy**). See [015-policies-and-json](../015-policies-and-json/README.md).

Guardrails add a second question. Before AWS says yes, it also asks: "Is this action **inside the ceiling**?"

```mermaid
flowchart TD
    Req["API request: s3:DeleteBucket"] --> SCP{"Allowed by SCP?"}
    SCP -- "No" --> Deny1["DENIED"]
    SCP -- "Yes" --> PB{"Allowed by permissions boundary?"}
    PB -- "No" --> Deny2["DENIED"]
    PB -- "Yes" --> ID{"Allowed by identity policy?"}
    ID -- "No" --> Deny3["DENIED"]
    ID -- "Yes" --> OK["ALLOWED"]
```

All layers must say yes. If any layer says no (or has an explicit Deny), the answer is no. (Resource-based policies add a few special cases, covered in Level 3.)

### Step 2: the overlap picture

Imagine three circles. The only place you can act is where all three overlap.

| Policy | Example content |
|---|---|
| SCP | Allow everything except actions outside `us-east-1` and `eu-west-1` |
| Permissions boundary | Allow only `s3:*`, `dynamodb:*`, `logs:*` |
| Identity policy | Allow `s3:*`, `ec2:*`, `iam:*` |
| **Effective** | `s3:*` in the two Regions. `ec2:*` is cut by the boundary. `iam:*` is cut by the boundary. `dynamodb:*` is not granted by the identity policy so it is not allowed. |

### Step 3: the two kinds of guardrail, side by side

| | Permissions boundary | SCP |
|---|---|---|
| Applies to | One IAM user or role | Every IAM user and role in member accounts (including each account's root user) |
| Lives in | The account | AWS Organizations |
| Who sets it | Account admins (or people they delegate to) | Organization administrators (management account) |
| Typical use | "Developers may create roles, but only capped ones" | "Nobody in the Production OU may leave our approved Regions" |
| Grants permission? | No | No |

### Hands-on A: a permissions boundary (single account, free)

**Region:** IAM is global, but this repo uses `us-east-1` for examples. **Cost:** free.

**Goal:** create a role whose boundary only allows S3 read, then prove that an extra admin policy cannot beat the boundary.

**Console steps**

1. Open the IAM console, choose **Policies**, then **Create policy**.
2. Choose the **JSON** tab and paste:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:Get*", "s3:List*"],
      "Resource": "*"
    }
  ]
}
```

3. Name it `S3ReadOnlyBoundary` and create it.
4. Go to **Roles**, **Create role**, choose **AWS account**, **This account**, and attach the managed policy `AdministratorAccess` (we want to see the boundary beat it).
5. On the last step, open **Set permissions boundary**, choose **Use a permissions boundary to control the maximum role permissions**, and select `S3ReadOnlyBoundary`.
6. Name the role `boundary-demo-role` and create it.

**CLI equivalent** (assumes your caller can use IAM; replace `123456789012` with your account id):

```bash
# 1. Create the boundary policy
cat > boundary.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:Get*", "s3:List*"], "Resource": "*" }
  ]
}
EOF

aws iam create-policy \
  --policy-name S3ReadOnlyBoundary \
  --policy-document file://boundary.json

# 2. Trust policy: let principals in this account assume the role
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::123456789012:root" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

# 3. Create the role WITH the boundary
aws iam create-role \
  --role-name boundary-demo-role \
  --assume-role-policy-document file://trust.json \
  --permissions-boundary arn:aws:iam::123456789012:policy/S3ReadOnlyBoundary

# 4. Give it a very generous identity policy
aws iam attach-role-policy \
  --role-name boundary-demo-role \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```

**Test it without assuming the role,** using the policy simulator from the CLI:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/boundary-demo-role \
  --action-names s3:ListAllMyBuckets ec2:RunInstances
```

✅ You should see `s3:ListAllMyBuckets` with `"EvalDecision": "allowed"` and `ec2:RunInstances` with `"EvalDecision": "implicitDeny"`, and in the matched details a note that the permissions boundary did not allow it.

**What just happened?** The role has `AdministratorAccess`, which allows everything. But the boundary only allows S3 read. AWS takes the overlap, so the role can only read S3. The boundary did not give S3 access by itself. The identity policy did. The boundary only removed what was outside the cap.

### Hands-on B: read about SCPs safely (no changes)

If you have an Organization, look first, do not change anything yet:

```bash
aws organizations describe-organization
aws organizations list-roots
aws organizations list-policies --filter SERVICE_CONTROL_POLICY
```

✅ You should see the default policy named `FullAWSAccess`. Every account starts under it. That is why nothing is blocked until you add a Deny or replace the allow.

## 🟡 Level 2 - Practitioner: using it for real

### How SCPs are evaluated

SCPs inherit down the tree. An account only has the permissions allowed by **every** level above it.

```mermaid
flowchart TD
    Root["Organization root: FullAWSAccess"] --> OUProd["OU Production: FullAWSAccess + DenyLeaveApprovedRegions"]
    Root --> OUDev["OU Sandbox: FullAWSAccess + DenyExpensiveServices"]
    OUProd --> A1["Account prod-web"]
    OUProd --> A2["Account prod-data"]
    OUDev --> A3["Account dev-alice"]
    Root --> Mgmt["Management account (NOT restricted by SCPs)"]
```

Key facts (from the AWS Organizations docs):

- SCPs are available only if the organization has **all features** enabled (not just consolidated billing).
- SCPs affect only **member** accounts. They have no effect on users and roles in the **management account**. This includes member accounts that act as delegated administrators.
- SCPs affect the **root user** of each member account.
- SCPs do **not** affect service-linked roles.
- SCPs do not affect principals from **outside** your organization that reach your resources through a resource policy (that is what RCPs are for).
- If you disable the SCP policy type in a root, all SCP attachments are lost and only the default `FullAWSAccess` returns. They are not automatically recoverable.
- Do not remove `FullAWSAccess` unless you replace it with another policy that allows actions, or every action in member accounts fails.

### Two SCP strategies

| Strategy | How it works | Pros | Cons | Choose when |
|---|---|---|---|---|
| **Deny list** (recommended starting point) | Keep `FullAWSAccess`. Add Deny statements for things you forbid. | Easy to adopt, new services keep working, small policies | You must remember to deny new risky things | Most organizations |
| **Allow list** | Remove `FullAWSAccess`. Attach an SCP that allows only listed services. | Very tight control | Easy to break things, every new service needs an update, size limits | Highly regulated or very small workloads |

### Mini scenario 1: stay inside approved Regions

Policy name `DenyOutsideApprovedRegions`. It denies everything outside `us-east-1` and `eu-west-1`, except a few global services that live in `us-east-1` behind the scenes.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyOutsideApprovedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "route53:*",
        "cloudfront:*",
        "support:*",
        "sts:*",
        "budgets:*",
        "ce:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["us-east-1", "eu-west-1"]
        }
      }
    }
  ]
}
```

Why `NotAction`? Some services are global. Their API calls are recorded in `us-east-1`, so a blanket region rule would break them. The exact list of global services to exempt changes over time, so check the AWS example SCP page and test in a sandbox OU first.

Create and attach it with the CLI (run in the management account):

```bash
aws organizations create-policy \
  --name DenyOutsideApprovedRegions \
  --description "Block activity outside us-east-1 and eu-west-1" \
  --type SERVICE_CONTROL_POLICY \
  --content file://deny-regions.json

# Attach to a test OU first (ou-abcd-12345678 is a fake id)
aws organizations attach-policy \
  --policy-id p-abcd1234 \
  --target-id ou-abcd-12345678
```

✅ You should see the policy summary with an `Id` like `p-abcd1234`. After attaching, an EC2 call in `ap-south-1` from a member account fails:

```text
An error occurred (UnauthorizedOperation) when calling the DescribeInstances operation:
You are not authorized to perform this operation. User: arn:aws:sts::222233334444:assumed-role/Admin/alice
is not authorized to perform: ec2:DescribeInstances with an explicit deny in a service control policy
```

The phrase **"explicit deny in a service control policy"** is how you recognise an SCP problem.

### Mini scenario 2: protect the security baseline

Stop anyone in member accounts from turning off audit logging or leaving the Organization:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProtectCloudTrail",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail",
        "cloudtrail:UpdateTrail"
      ],
      "Resource": "*"
    },
    {
      "Sid": "NoLeavingOrg",
      "Effect": "Deny",
      "Action": "organizations:LeaveOrganization",
      "Resource": "*"
    },
    {
      "Sid": "NoRootUserActions",
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringLike": { "aws:PrincipalArn": "arn:aws:iam::*:root" }
      }
    }
  ]
}
```

The last statement blocks daily use of the member account root user. If you need an exception for a recovery task, use the newer **centralized root access** feature of IAM instead of keeping root credentials (see [012-iam-fundamentals](../012-iam-fundamentals/README.md)). A real baseline SCP would exempt your break-glass or pipeline roles with a `StringNotLike` condition on `aws:PrincipalArn`.

### Mini scenario 3: let developers create roles, safely (permissions boundary delegation)

Goal: a `DeveloperRole` may create roles and attach policies, but every role it creates must carry the boundary `DevBoundary`, and it must not be able to remove the boundary.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CreateRolesOnlyWithBoundary",
      "Effect": "Allow",
      "Action": [
        "iam:CreateRole",
        "iam:PutRolePermissionsBoundary",
        "iam:AttachRolePolicy",
        "iam:DetachRolePolicy",
        "iam:PutRolePolicy",
        "iam:DeleteRolePolicy"
      ],
      "Resource": "arn:aws:iam::123456789012:role/app-*",
      "Condition": {
        "StringEquals": {
          "iam:PermissionsBoundary": "arn:aws:iam::123456789012:policy/DevBoundary"
        }
      }
    },
    {
      "Sid": "NeverTouchTheBoundaryItself",
      "Effect": "Deny",
      "Action": [
        "iam:DeleteRolePermissionsBoundary",
        "iam:CreatePolicyVersion",
        "iam:DeletePolicy",
        "iam:DeletePolicyVersion",
        "iam:SetDefaultPolicyVersion"
      ],
      "Resource": [
        "arn:aws:iam::123456789012:policy/DevBoundary",
        "arn:aws:iam::123456789012:role/app-*"
      ]
    }
  ]
}
```

Reading it: the first statement lets developers create and change roles named `app-*` **only if** they set the right boundary. The second stops them editing the boundary policy or stripping it off. If they forget the boundary, the call fails with `AccessDenied`. This is the pattern in the official IAM docs for delegating user and role creation.

### Debugging checklist: "Why is this denied?"

| Check | How |
|---|---|
| Is there a Deny from an SCP? | Error text says "explicit deny in a service control policy". CloudTrail shows the denied event. |
| Is the action simply not allowed by the SCP allow list? | Error says "implicit deny" or "no service control policy allows". |
| Is a permissions boundary blocking? | Error says "no permissions boundary allows". |
| Is the identity policy missing the permission? | Error says "no identity-based policy allows". |
| Which accounts/OUs have which SCPs? | `aws organizations list-policies-for-target --target-id ou-... --filter SERVICE_CONTROL_POLICY` |
| What would happen? | IAM policy simulator, or `aws iam simulate-principal-policy` (it understands boundaries; for SCPs use Organizations tooling and test in a sandbox OU). |

Modern AWS error messages state the policy type that caused the deny. Read the whole message before guessing.

### Integrations and monitoring

- **CloudTrail** records denied calls with `errorCode` `AccessDenied`. Search them when you roll out a new SCP.
- **IAM service last accessed data** (visible in the Organizations section of the IAM console) shows which services an account really uses. Use it to refine SCPs.
- **AWS Config** and **Security Hub** can detect missing guardrails (for example CloudTrail turned off) as a second line of defence. See [093-aws-config](../../10-observability/093-aws-config/README.md).
- **Infrastructure as code:** manage SCPs in CloudFormation, CDK or Terraform and review changes in pull requests. A bad SCP can lock a whole OU.

### Pricing basics

IAM, permissions boundaries, SCPs and RCPs have **no extra charge**. You pay only for the resources and services you use. The real cost of guardrails is operational: a mistake can stop deployments.

## 🔴 Level 3 - Architect: designing with it

### Full evaluation logic in one table

For a request inside one account, AWS combines these. A request is allowed only if the needed pieces say yes and nothing says explicit Deny.

| Layer | Needs an explicit Allow? | Can it grant on its own? | Notes |
|---|---|---|---|
| SCP (every level above the account) | Yes, at every level (allow via `FullAWSAccess` or your own Allow) | No | Skipped for management account |
| RCP | Yes (default `RCPFullAWSAccess`) | No | Limits resources, supported services only |
| Permissions boundary | Yes, if one is attached | No | Applies to that user or role only |
| Session policy | Yes, if one was passed | No | Narrow-only, set at assume-role time |
| Identity-based policy | Yes | Yes | The usual grant |
| Resource-based policy | Sometimes | Yes (same account), see below | Bucket policies, key policies, etc. |

Important subtle rules (from the IAM docs):

- **Same account, resource policy that names an IAM user ARN:** the grant is **not** limited by an implicit deny in the user's boundary or identity policy. The boundary does not block it.
- **Resource policy naming a role ARN:** it **is** limited by the role's boundary.
- **Resource policy naming an assumed-role session ARN:** grants straight to the session and is **not** limited by the boundary or session policy.
- An **explicit Deny** in a boundary or SCP always wins, even over a resource policy.
- Cross-account access needs an Allow on **both** sides: the resource policy in the owner account and an identity policy in the caller account. The caller account's SCPs and the owner account's RCPs both apply. See [019-cross-account-access](../019-cross-account-access/README.md).

### Where each tool fits

| Need | Best tool | Why |
|---|---|---|
| "No account may ever leave our Regions" | SCP | Org-wide, cannot be removed by account admins |
| "Nobody may disable CloudTrail or GuardDuty" | SCP | Protects the security baseline |
| "Developers may create roles but capped" | Permissions boundary | Delegation inside an account |
| "A CI pipeline role may only touch ECS" | Identity policy plus boundary | Defence in depth for a powerful role |
| "Our S3 data may only be read by our Organization" | RCP (or bucket policy with `aws:PrincipalOrgID`) | Protects the resource from outside principals |
| "This one session needs less power" | Session policy | Temporary narrowing on assume-role |
| "Give someone permission" | Identity-based policy | Guardrails do not grant |

### SCPs versus RCPs

| | SCP | RCP |
|---|---|---|
| Controls | What **your principals** can do | What can be done **to your resources** |
| Affects outsiders reaching your resources? | No | Yes |
| Typical rule | Region lock, deny dangerous actions | Data perimeter: only org principals may access S3, KMS, STS, SQS, Secrets Manager and similar supported services |
| Applies to management account? | No | No (member accounts only) |

Together with VPC endpoint policies, SCPs and RCPs form a **data perimeter**: trusted identities, trusted resources, expected networks.

### Design patterns

1. **Layered OU design.** Root gets minimal global guardrails. OUs like Security, Infrastructure, Workloads-Prod, Workloads-Sandbox get tighter ones. Put accounts in OUs by risk. See [007-accounts-and-organizations](../../01-aws-fundamentals/007-accounts-and-organizations/README.md).
2. **Deny-list baseline with exceptions by principal.** Deny dangerous actions for everyone except a named break-glass role, using `ArnNotLike` on `aws:PrincipalArn`.
3. **Sandbox OU with tight cost rules.** Deny expensive instance families, deny non-approved Regions, deny leaving the Org, deny creating IAM users with keys.
4. **Boundary on every delegated role.** Platform team owns the boundary policy and denies edits to it. Teams own their own roles within it.
5. **Pipeline roles with boundaries.** Even your CI deployment role gets a boundary so a leaked token cannot create admin roles.
6. **Roll out safely.** Test in a sandbox OU. Move accounts in one by one. Watch CloudTrail for denies. Keep a rollback (detach policy) ready from the management account, which is not restricted by SCPs.

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| SCP deny list | Simple, safe default | Must update for new risks | Almost always |
| SCP allow list | Strongest | Brittle, size limit, constant upkeep | Regulated, narrow workloads |
| Permissions boundary | Enables safe delegation | Adds complexity, easy to forget on creation | Teams self-serve roles |
| Many small SCPs | Easy to read, reusable | Hit the limit on attached policies per target | Moderate estates |
| One big SCP | Fewer attachments | Hits size limit, hard to review | Rarely |
| Account-level SCPs | Precise exceptions | Does not scale, hard to audit | Exceptions only |
| RCPs | Protect against outside access | Only some services supported | Data perimeter work |

### HA, DR and limits

- SCPs are an **AWS-managed control plane feature**. They are evaluated on every call. There is nothing for you to make highly available, but the management account that edits them is a single point of administration. Protect it with MFA, a small team and CloudTrail.
- **Break-glass:** keep a tested path to fix a bad SCP: log in to the **management account** (which SCPs never restrict) and detach the policy.
- **Quotas to know** (check Service Quotas / Organizations quotas for current values): maximum size of an SCP document (5,120 characters, and whitespace counts), maximum number of SCPs attached directly to one root, OU or account (5 by default per target), number of policies per organization, and maximum OU nesting depth (5 levels below root). Boundaries: one managed policy per user or role, and managed policy size limits apply (6,144 characters).
- Because the per-target attachment limit is small, use **OU inheritance** rather than attaching many policies to one account.

### Security and IAM notes

- Protect the guardrails themselves. Deny `organizations:DetachPolicy`, `organizations:DeletePolicy` and `organizations:UpdatePolicy` to everyone except a small admin role. (The management account is exempt from SCPs, so protect it with IAM instead.)
- Do **not** run workloads in the management account. It is not restricted by SCPs and is the most powerful account.
- Boundaries do not stop `iam:PassRole` abuse by themselves. Restrict `iam:PassRole` to specific role ARNs and services.
- Use `aws:PrincipalOrgID` and `aws:PrincipalOrgPaths` conditions to build org-aware rules.
- Log: CloudTrail organization trail so guardrail denials are visible centrally.

### When NOT to use them

- **Do not use SCPs as your only access control.** They never grant. Without identity policies nobody can do anything.
- **Do not use boundaries when an SCP does the job** across the entire account. Fewer layers are easier to debug.
- **Do not build a giant allow list SCP** if a deny list would work. It will break the first time AWS launches a service you need.
- **Do not use SCPs for things that need the management account**, since they do not apply there.

### Equivalents on other clouds

| AWS | Google Cloud | Azure |
|---|---|---|
| SCP | Organization Policy constraints and IAM deny policies | Azure Policy (deny effects) plus management group RBAC deny assignments |
| Permissions boundary | IAM deny policies, IAM conditions, Principal Access Boundary policies | Limited roles in Privileged Role Administrator delegation, conditions on role assignments |
| RCP | Organization Policy (resource constraints), VPC Service Controls | Azure Policy on resources, private endpoints |
| OU | Folder | Management group |

Concepts line up well. AWS's SCP is closest to GCP Organization Policy plus deny policies, and Azure Policy plus management groups.

### Anti-patterns

- Attaching a brand new SCP to the Organization root on a Friday without testing.
- Removing `FullAWSAccess` without a replacement allow policy (everything breaks).
- Using one account-specific SCP per account instead of OUs.
- Forgetting that the management account is exempt, then running workloads there.
- Letting delegated admins edit the boundary policy they live under.
- Setting a boundary and expecting it to also grant access.
- Building a region lock without exempting global services (IAM, STS, Route 53, CloudFront, and similar), which then breaks login or deployments.
- Using SCPs to hide cost problems instead of using budgets and tags.

## 🌍 Real-world example

**Story:** "Northwind Pay", a payments start-up, has 14 AWS accounts. A regulator requires "all customer data stays in the EU" and "audit logging cannot be disabled by anyone in a workload account". The platform team has 3 people. About 60 developers need to create their own IAM roles for services.

**Design:**

1. Organizations with all features. OUs: `Security`, `Infrastructure`, `Workloads-Prod`, `Workloads-NonProd`, `Sandbox`.
2. SCP **DenyOutsideEU** on `Workloads-Prod` and `Workloads-NonProd`. Allowed Regions: `eu-west-1` and `eu-central-1`. Global services exempted with `NotAction`. Tested first in `Sandbox` for one week.
3. SCP **ProtectSecurityBaseline** on the Organization root: deny `cloudtrail:StopLogging`, `cloudtrail:DeleteTrail`, `guardduty:DeleteDetector`, `config:StopConfigurationRecorder`, `organizations:LeaveOrganization`, except for a `PlatformBreakGlass` role.
4. Developers use IAM Identity Center permission sets (see [017-identity-center-sso](../017-identity-center-sso/README.md)). The `Developer` permission set can create roles named `svc-*` only with boundary `DevBoundary`, and cannot change the boundary.
5. `DevBoundary` allows only the services the company uses (S3, DynamoDB, SQS, Lambda, CloudWatch Logs) and denies `iam:*` for users, access key creation, and any Region outside the EU.

```mermaid
flowchart TD
    Org["Organization root: ProtectSecurityBaseline"] --> Prod["OU Workloads-Prod: DenyOutsideEU"]
    Org --> NonProd["OU Workloads-NonProd: DenyOutsideEU"]
    Org --> Sbx["OU Sandbox: DenyOutsideEU + DenyBigInstances"]
    Prod --> P1["prod-payments"]
    Prod --> P2["prod-ledger"]
    Dev["Developer in prod-payments"] --> Role["Creates role svc-checkout with boundary DevBoundary"]
    Role --> Cap["Effective rights = SCP and DevBoundary and role policy"]
```

**Result and numbers (illustrative):** in the first month CloudTrail showed about 40 denied calls to `us-east-1` that were actually harmless global-service calls from a monitoring tool. The team added that service to the `NotAction` exemptions. After that, zero developer tickets for "can I have an IAM role" because boundaries let teams self-serve, and the audit passed with a two-page explanation: three SCPs and one boundary policy.

**Reasoning:** guardrails are cheap (free), do not slow developers, and replace manual reviews with rules the platform enforces on every call.

## 🧹 Clean up

Hands-on A created a role and two policies. Remove them (IAM is free, but keep the account tidy):

```bash
aws iam detach-role-policy \
  --role-name boundary-demo-role \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

aws iam delete-role-permissions-boundary --role-name boundary-demo-role
aws iam delete-role --role-name boundary-demo-role

aws iam delete-policy \
  --policy-arn arn:aws:iam::123456789012:policy/S3ReadOnlyBoundary
```

If you attached a test SCP:

```bash
aws organizations detach-policy --policy-id p-abcd1234 --target-id ou-abcd-12345678
aws organizations delete-policy --policy-id p-abcd1234
```

Also delete the local files `boundary.json` and `trust.json`.

## ⚠️ Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Thinking a boundary or SCP grants access | Users still get `AccessDenied` | Always attach an identity policy that allows the action too |
| Expecting SCPs to restrict the management account | They do not | Keep workloads out of it; protect it with IAM and MFA |
| Removing `FullAWSAccess` with no replacement | All actions fail in member accounts | Keep it, or add an explicit allow SCP first |
| Region-lock SCP without `NotAction` for global services | Logins, DNS and CDN calls break | Exempt global services and test in a sandbox OU |
| Letting delegated admins edit the boundary policy | They can remove their own ceiling | Add explicit Deny on editing or removing the boundary |
| Forgetting service-linked roles are exempt | You think you blocked a service but its SLR still works | Use other controls (resource policies, deny actions on the service) |
| Attaching to the root first | Org-wide outage if wrong | Test on a sandbox OU, then move outward |
| Hitting the SCP size limit | Cannot save the policy | Strip whitespace, split into several policies, use wildcards wisely |
| Debugging with only the identity policy | The deny is elsewhere | Read the error text; check SCP, boundary, session policy |

## ✅ Check yourself

**Beginner**

1. Does an SCP ever grant a permission? Does a permissions boundary?
2. Which accounts are not affected by SCPs?
3. A role has `AdministratorAccess` and a boundary that only allows `s3:*`. Can it start an EC2 instance?

**Architect**

4. You want developers to create their own roles safely. Which two mechanisms do you combine, and what must you deny?
5. An S3 bucket in your Organization must never be readable by principals from outside the Organization, even if a developer writes a permissive bucket policy. Which control do you reach for?

<details>
<summary>Answers</summary>

1. No to both. They only set a maximum. Identity-based (or resource-based) policies grant.
2. The management account (and its users and roles). Also service-linked roles are not restricted, and principals from outside the organization are not covered by SCPs.
3. No. The effective permissions are the overlap. EC2 is outside the boundary, so it is denied.
4. A permissions boundary on the created roles, plus an identity policy for developers that allows `iam:CreateRole` and related actions only when the `iam:PermissionsBoundary` condition matches. Also deny editing or deleting the boundary policy and removing the boundary from roles.
5. A Resource Control Policy (RCP) that denies access unless `aws:PrincipalOrgID` matches (or a bucket policy with the same condition, but an RCP cannot be overridden by account admins). Combine with S3 Block Public Access.

</details>

## 🎤 Interview questions

<details>
<summary>1. What is the difference between an SCP and an IAM policy?</summary>

An IAM policy attached to an identity or resource can grant permissions. An SCP is an Organizations policy that only sets the maximum permissions for IAM users and roles in member accounts. It never grants. Effective permissions are the overlap of both.
</details>

<details>
<summary>2. What is a permissions boundary and when would you use one?</summary>

A managed policy attached to a user or role that caps what its identity policies can allow. Use it to delegate IAM administration (for example let developers create roles) while guaranteeing those roles cannot exceed a ceiling you control.
</details>

<details>
<summary>3. Which principals and tasks are not restricted by SCPs?</summary>

Users and roles in the management account, service-linked roles, and a few special root-user tasks such as registering for Enterprise support or certain CloudFront trusted signer functions. SCPs also do not directly affect principals outside the organization.
</details>

<details>
<summary>4. How do you safely roll out a new SCP?</summary>

Write it as a deny list, review with service last accessed data and CloudTrail, attach to a sandbox OU first, move a few accounts in, watch denied calls, then widen. Never attach an untested SCP at the root. Keep a rollback ready from the management account.
</details>

<details>
<summary>5. When would you choose an allow-list SCP over a deny-list SCP?</summary>

When the workload is small and highly regulated and you want only an explicit list of services to be usable. It is stronger but brittle: every new service or action needs an update and you can hit size limits. Most organizations use a deny list.
</details>

<details>
<summary>6. What do RCPs add that SCPs cannot do?</summary>

RCPs control access to resources, including access by principals outside your organization. They let you enforce a data perimeter, for example "only principals from my org may access these S3 buckets", which an SCP alone cannot enforce because SCPs only restrict your own principals.
</details>

## 📚 Official docs

- [Service control policies (SCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [Permissions boundaries for IAM entities](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)
- [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Resource control policies (RCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html)

## 🔗 Related topics

- Previous: [015-policies-and-json](../015-policies-and-json/README.md)
- Next: [017-identity-center-sso](../017-identity-center-sso/README.md)
- [012-iam-fundamentals](../012-iam-fundamentals/README.md)
- [014-roles-and-sts](../014-roles-and-sts/README.md)
- [007-accounts-and-organizations](../../01-aws-fundamentals/007-accounts-and-organizations/README.md)
- [020-access-analyzer-and-least-privilege](../020-access-analyzer-and-least-privilege/README.md)
