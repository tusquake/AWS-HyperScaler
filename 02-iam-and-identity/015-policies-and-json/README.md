# 015. IAM Policies and JSON

> A policy is a JSON document that says who may do what on which resource, under which conditions. Every AWS permission decision is made by reading policies.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (IAM has no charge; the lab uses the policy simulator and one test policy that you delete)

## 🧠 In plain English (real-world analogy)

Think of **rules for a library**.

- A rule card says: "Members may **borrow** **books** from the **main floor**, but only **before 8 pm**."
- Another card says: "Nobody may borrow **rare manuscripts**." That one wins over the others.
- If **no card** mentions something, the answer is **no**.
- The librarian reads **all** the cards that apply, then decides.

An AWS policy is that card, written in a strict format (JSON) so a computer can read it exactly.

| Analogy | Policy element |
|---|---|
| "May" or "may not" | `Effect`: `Allow` or `Deny` |
| "Borrow" | `Action` such as `s3:GetObject` |
| "Books on the main floor" | `Resource` (an ARN) |
| "Members" | `Principal` (who), only in resource policies |
| "Before 8 pm" | `Condition` |
| No card = no | Implicit deny |
| Rare manuscripts rule wins | Explicit deny always wins |

**Where the analogy breaks:** a librarian uses judgment. AWS uses **exact string matching** with fixed rules, so a missing `/*` or a wrong ARN gives a silent "no", with no kind advice.

## 🤔 Why does this exist?

- You need to say **precisely** what each person and program may do, not just "admin" or "no access".
- **Least privilege** (give only what is needed) requires fine detail: this action, on this resource, only from this network.
- Rules must be **machine-readable** and **version-controlled**, so teams can review them like code.
- Many services must interpret the same permission language. One policy language works across all of AWS (over 400 services).
- Security teams need to **deny** dangerous things even when other policies allow them.

## ⚡ In one minute

- A policy is JSON with a `Version` and a list of `Statement` objects.
- Each statement has `Effect` (Allow/Deny), `Action`, `Resource`, and optionally `Condition` (and `Principal` for resource-based policies).
- Default is **deny**. An **explicit Deny always wins**. Otherwise you need an explicit Allow.
- Always write `"Version": "2012-10-17"`. This is the current policy language version, not a date of your policy.
- Policy **types**: identity-based, resource-based, permissions boundaries, SCPs, RCPs, session policies, ACLs.
- **Managed policies** (AWS-managed or customer-managed) are reusable. **Inline policies** are embedded in one identity.
- Test before shipping: the **IAM Policy Simulator**, **Access Analyzer policy validation** and `aws iam simulate-principal-policy`.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Policy | A JSON document of permissions |
| Statement | One rule inside a policy |
| Effect | `Allow` or `Deny` |
| Action | An API operation, written `service:Operation`, like `ec2:StartInstances` |
| Resource | What the action is on, written as an ARN |
| Principal | Who the rule applies to (used in resource-based policies and trust policies) |
| Condition | An extra test, such as source IP or MFA |
| Identity-based policy | Attached to a user, group or role |
| Resource-based policy | Attached to a resource such as an S3 bucket or KMS key |
| Implicit deny | No rule matched, so access is denied |
| Explicit deny | A rule that says `Deny`. Overrides all allows |
| Wildcard | `*` means "any characters"; `?` means "one character" |
| Sid | Statement ID. An optional label for a statement |
| ARN | Amazon Resource Name, the unique ID of a resource |
| Policy variable | A placeholder like `${aws:username}` filled in at request time |
| AWS managed policy | Prebuilt by AWS, such as `ReadOnlyAccess` |
| Customer managed policy | A reusable policy you write and version |
| Inline policy | A policy embedded directly in one user, group or role |

## 🟢 Level 1 - Beginner: the basics

### Anatomy of a policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadMyBucket",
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

Line by line:

| Part | Meaning |
|---|---|
| `Version` | The policy language version. Use `2012-10-17` so you get all features (such as policy variables) |
| `Statement` | A list of rules. One or many |
| `Sid` | Optional name. Handy in reviews |
| `Effect` | `Allow` or `Deny` |
| `Action` | What API calls this covers |
| `Resource` | Which things. Here: the bucket itself (for `ListBucket`) and everything inside (`/*`) for `GetObject` |

Why two resources? `s3:ListBucket` acts on the **bucket** ARN. `s3:GetObject` acts on **object** ARNs (bucket ARN plus `/*`). This is the most common beginner mistake. If you list only `my-bucket-123/*`, listing fails.

### How AWS decides (the theory)

When a request arrives, AWS gathers all the policies that apply and asks, in order:

1. Is there any **explicit Deny** that matches? If yes: **denied**. Stop.
2. Do **Organizations controls** (SCPs, RCPs) allow it? If not: **denied**.
3. Does a **permissions boundary** (if set) allow it? If not: **denied**.
4. Does a **session policy** (if used) allow it? If not: **denied**.
5. Does an **identity-based or resource-based policy** allow it? If yes: **allowed**.
6. Otherwise: **implicit deny**.

(The exact path differs slightly for cross-account and for resource policies that name a principal directly. See the evaluation-logic page in the docs for the full flow chart.)

```mermaid
flowchart TD
    A["Request arrives"] --> B{"Any explicit Deny?"}
    B -- Yes --> X["DENIED"]
    B -- No --> C{"SCP / RCP allow?"}
    C -- No --> X
    C -- Yes --> D{"Permission boundary allow? (if set)"}
    D -- No --> X
    D -- Yes --> E{"Identity or resource policy Allow?"}
    E -- Yes --> OK["ALLOWED"]
    E -- No --> X
```

Three golden rules:

- **Default deny.** Nothing is allowed until a policy says so.
- **Explicit deny beats everything.**
- **Allows from different places add up** (union) within the same account, but **limits intersect** (SCPs, boundaries, session policies cut the result down).

### The policy types, side by side

| Type | Attached to | Grants permission? | Purpose |
|---|---|---|---|
| Identity-based | User, group, role | Yes | Say what this identity may do |
| Resource-based | S3 bucket, SQS queue, KMS key, role trust... | Yes (can name other accounts) | Say who may use this resource |
| Permissions boundary | User or role | **No**, only limits | Cap the maximum an identity can have |
| Service control policy (SCP) | Organization root, OU, account | **No**, only limits | Guardrail across accounts |
| Resource control policy (RCP) | Organization root, OU, account | **No**, only limits | Guardrail on resources in accounts |
| Session policy | A role or federated session | **No**, only limits | Narrow one session |
| ACL | S3 objects, buckets (legacy) | Yes | Old and mostly avoid |

See [016-permissions-boundaries-and-scps](../016-permissions-boundaries-and-scps/README.md) for the "limit" family.

### Managed vs inline

| Kind | Reusable? | Versioned? | Use when |
|---|---|---|---|
| AWS managed | Yes, many identities | AWS updates it | Quick starts, job-function roles (like `ReadOnlyAccess`) |
| Customer managed | Yes | Yes, up to 5 versions, with rollback | Your standard policies. Default choice |
| Inline | No, one identity | No | A strict one-to-one link, like a role that must have exactly this policy |

Size limits (check the IAM quotas page): inline policy per user 2,048 characters, per group 5,120, per role 10,240 characters; a managed policy up to 6,144 characters. White space does not count. Big policies need splitting or wildcards used with care.

### First hands-on: write, validate and test a policy

**Cost:** Free. IAM is global.

**Goal:** write a policy that allows listing and reading one bucket, then prove it with the simulator.

**Console steps:**

1. IAM > **Policies** > **Create policy** > **JSON** tab.
2. Paste the policy from "Anatomy" above. The editor shows **validation** warnings and suggestions.
3. Name it `demo-read-my-bucket`. Create.
4. Open **Policy simulator** (link in IAM or search "IAM policy simulator"). Select a role or user, choose the S3 service, pick `GetObject`, run.

**Command steps:**

```bash
cat > demo-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "ReadMyBucket",
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:ListBucket"],
    "Resource": ["arn:aws:s3:::my-bucket-123", "arn:aws:s3:::my-bucket-123/*"]
  }]
}
EOF

# Ask Access Analyzer to check the policy for errors and warnings (no resources created)
aws accessanalyzer validate-policy \
  --policy-document file://demo-policy.json \
  --policy-type IDENTITY_POLICY

# Create it as a customer managed policy
aws iam create-policy \
  --policy-name demo-read-my-bucket \
  --policy-document file://demo-policy.json
```

✅ **You should see** from `validate-policy`: `"findings": []` for a clean policy. From `create-policy`: JSON with `"Arn": "arn:aws:iam::123456789012:policy/demo-read-my-bucket"`.

Now simulate it against a role (use any role in your account, here `demo-role`, after attaching the policy):

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/demo-role \
  --action-names s3:GetObject s3:PutObject \
  --resource-arns arn:aws:s3:::my-bucket-123/file.txt
```

✅ **You should see** `EvalDecision` of `allowed` for `s3:GetObject` and `implicitDeny` for `s3:PutObject`.

**What just happened?** The validator checked grammar and common mistakes. The simulator ran the same evaluation logic that real requests use, without making a real request. `implicitDeny` means "no statement allowed it", which is the safe default.

## 🟡 Level 2 - Practitioner: using it for real

### Each element in depth

**Action**

- Format: `service-prefix:ActionName`, for example `ec2:RunInstances`.
- Wildcards: `s3:Get*` (all actions starting with Get), `iam:*` (everything in IAM, very powerful).
- Reference lists of actions per service: the **Service Authorization Reference** in the docs. It also tells you which resource types and condition keys each action supports.
- `NotAction`: "everything except". Used with `Deny` in guardrails. With `Allow` it is dangerous because it also allows every future action.

**Resource**

- ARN format: `arn:partition:service:region:account-id:resource`. Example: `arn:aws:sqs:us-east-1:123456789012:my-queue`.
- Some actions do not support resource-level limits and need `"Resource": "*"`. The Service Authorization Reference shows this.
- `NotResource` is the inverse; use with care.

**Principal** (resource-based policies and trust policies)

```json
"Principal": { "AWS": "arn:aws:iam::222222222222:role/partner-reader" }
"Principal": { "Service": "lambda.amazonaws.com" }
"Principal": "*"   // everyone, including anonymous. Must be paired with strong Conditions
```

**Condition**

Format: `"Operator": { "condition-key": "value" }`.

| Operator | Meaning | Example |
|---|---|---|
| `StringEquals` / `StringLike` | Exact / wildcard match | `s3:prefix` matches `home/*` |
| `ArnLike` / `ArnEquals` | Match ARNs | `aws:SourceArn` |
| `IpAddress` / `NotIpAddress` | CIDR source IP | `aws:SourceIp` |
| `Bool` | true/false | `aws:SecureTransport` |
| `DateGreaterThan` | Time limits | `aws:CurrentTime` |
| `NumericLessThan` | Numbers | `s3:max-keys` |
| `Null` | Is the key present | Require a tag |
| `ForAllValues:` / `ForAnyValue:` | Set operators for multi-value keys | Tag keys lists |
| `...IfExists` | Pass if the key is absent | Optional conditions |

Common **global condition keys** (usable in any service):

| Key | Use |
|---|---|
| `aws:PrincipalOrgID` | Is the caller in my Organization |
| `aws:PrincipalTag/<key>` | Tag on the caller (ABAC) |
| `aws:ResourceTag/<key>` | Tag on the resource (ABAC) |
| `aws:RequestedRegion` | Limit to certain Regions |
| `aws:SourceIp`, `aws:SourceVpc`, `aws:SourceVpce` | Network origin |
| `aws:MultiFactorAuthPresent` | MFA used in this session |
| `aws:SecureTransport` | TLS used |
| `aws:CalledVia` | Request came through another service |
| `aws:username` | Caller's user name (users only) |

Important: `aws:SourceIp` is **not** reliable when a request comes through an AWS service on your behalf, because the source is then the service. Prefer `aws:SourceVpc` or `aws:SourceVpce` for private access.

**Policy variables**

```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject"],
  "Resource": "arn:aws:s3:::my-bucket-123/home/${aws:username}/*"
}
```

Each user is restricted to their own folder with one shared policy.

### Mini scenario 1: require MFA for dangerous actions (deny pattern)

Allow broad rights, but deny terminating instances without MFA.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyTerminateWithoutMFA",
      "Effect": "Deny",
      "Action": "ec2:TerminateInstances",
      "Resource": "*",
      "Condition": { "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" } }
    }
  ]
}
```

`BoolIfExists` matters. Long-term access keys have no MFA key at all, so a plain `Bool` test would skip them and the deny would not apply.

### Mini scenario 2: tag-based access (ABAC)

Developers may start and stop only instances that carry their team's tag.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["ec2:StartInstances", "ec2:StopInstances"],
    "Resource": "arn:aws:ec2:us-east-1:123456789012:instance/*",
    "Condition": {
      "StringEquals": { "aws:ResourceTag/team": "${aws:PrincipalTag/team}" }
    }
  }]
}
```

One policy works for every team. Add a person to a team by tagging their role or SSO session. No new policy needed.

### Mini scenario 3: lock a bucket to your Organization and to TLS

A **resource-based** policy on the bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyNonTLS",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": ["arn:aws:s3:::my-bucket-123", "arn:aws:s3:::my-bucket-123/*"],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    },
    {
      "Sid": "AllowOrgRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket-123/*",
      "Condition": { "StringEquals": { "aws:PrincipalOrgID": "o-exampleorgid" } }
    }
  ]
}
```

`Principal: "*"` here is safe because the `Condition` limits it to your Organization. Without the condition it would make data public (S3 Block Public Access would also stop it).

### Same-account vs cross-account evaluation

| Case | Need |
|---|---|
| Same account | Identity policy **or** resource policy allows (either is enough), no deny |
| Cross-account | **Both**: caller's identity policy allows **and** the resource policy in the other account allows (or the caller assumes a role there) |
| IAM user-to-KMS key | KMS is special: the key policy must allow IAM to use identity policies, or name the principal directly |

See [019-cross-account-access](../019-cross-account-access/README.md).

### Tools to write and check policies

| Tool | Use |
|---|---|
| Visual editor in the Console | Click to build a statement; good for learning |
| Policy validation (Access Analyzer) | Syntax, security warnings, best practices |
| Policy generation (Access Analyzer) | Build a policy from CloudTrail activity of a role |
| Custom policy checks (Access Analyzer) | Test "does this change grant new access?" in CI (`check-no-new-access`) |
| Policy simulator | Test allow or deny for given actions |
| IAM Access Advisor | See which services an identity used last |
| CloudTrail + error text | Find the exact denied action |
| Service Authorization Reference | Actions, resources and condition keys per service |
| `aws iam get-policy-version` | Read a managed policy |

### Versions and rollback

Customer managed policies keep up to **5 versions**. One is the "default".

```bash
aws iam create-policy-version \
  --policy-arn arn:aws:iam::123456789012:policy/demo-read-my-bucket \
  --policy-document file://demo-policy-v2.json --set-as-default

aws iam list-policy-versions \
  --policy-arn arn:aws:iam::123456789012:policy/demo-read-my-bucket

aws iam set-default-policy-version \
  --policy-arn arn:aws:iam::123456789012:policy/demo-read-my-bucket --version-id v1
```

When you hit 5 versions, delete one before creating another.

### Troubleshooting

| Error / symptom | Cause | Fix |
|---|---|---|
| `An error occurred (AccessDenied) ... is not authorized to perform: s3:ListBucket on resource: "arn:aws:s3:::my-bucket-123" because no identity-based policy allows the s3:ListBucket action` | No allow, or resource ARN missing the bucket-level ARN | Add the bucket ARN (without `/*`) for `ListBucket` |
| `... with an explicit deny in a service control policy` | An SCP blocks it | Ask the Organization admin; not fixable in the account |
| `... with an explicit deny in an identity-based policy` | A Deny statement matched | Find and refine the Deny or its condition |
| `MalformedPolicyDocument: Policy document should not specify a principal` | `Principal` in an identity policy | Remove it; use only in resource policies |
| `MalformedPolicyDocument: Has prohibited field Resource` | `Resource` in a trust policy | Trust policies have no `Resource` |
| `MalformedPolicyDocument: Syntax errors in policy` | Missing comma, bracket or quote | Validate JSON first (`jq . file.json`) |
| `LimitExceeded: Cannot exceed quota for PolicySize` | Policy too large | Split, use wildcards carefully, or use customer managed policies |
| `Policy statement resource does not match the action` (validator) | Wrong resource type for action | Check the Service Authorization Reference |
| Works for one user, not another | Boundary, SCP or session policy limits the second | Use the simulator with each principal |
| Change not effective yet | IAM eventual consistency | Wait seconds, retry |

Decode a coded denial message:

```bash
aws sts decode-authorization-message --encoded-message <long-string-from-error>
```

## 🔴 Level 3 - Architect: designing with it

### Design patterns

| Pattern | Idea | Benefit |
|---|---|---|
| Job-function roles | Few roles (admin, developer, read-only, billing) via Identity Center | Simple to reason about |
| Customer managed policy library | Reusable, versioned, reviewed in Git | Consistency |
| Deny-list guardrails in SCPs | Block Regions, disabling logs, leaving the Org | Safe even for admins |
| ABAC | Tags on principals and resources | Scales without more policies |
| Data perimeter | `aws:PrincipalOrgID`, `aws:SourceVpce`, RCPs | Only my identities, from my network, reach my data |
| Policy as code | Policies in IaC with CI checks | Review, test and audit |

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Fine-grained resource ARNs | Strong least privilege | More maintenance, size limits | Sensitive data and production |
| Wildcards (`s3:*`, `Resource: *`) | Fast, short | Over-permissive | Prototypes in sandboxes only |
| AWS managed policies | Zero maintenance | Often broader than needed; AWS changes them | Starting point, read-only roles |
| Customer managed policies | Precise, versioned | You maintain them | Production standard |
| Inline policies | Tied to one identity | Hard to find and reuse | Rare, tightly coupled cases |
| RBAC (role per job) | Easy to audit | Role explosion | Small and mid teams |
| ABAC (tags) | Scales, few policies | Needs strict tagging and tag-edit controls | Many projects, many teams |

### Writing least-privilege policies in practice

1. **Start from need.** List what the workload really calls (use CloudTrail or Access Analyzer policy generation).
2. **Scope resources** to ARNs and prefixes. Use `Condition` for the rest.
3. **Add guardrails** with Deny statements for dangerous actions (`iam:*`, leaving logs off).
4. **Validate** (Access Analyzer), **test** (simulator) and **review** (pull request).
5. **Shrink over time.** Use last-accessed data and unused access findings to remove what is never used (see [../020-access-analyzer-and-least-privilege/README.md](../020-access-analyzer-and-least-privilege/README.md)).

### Security pitfalls

- **Privilege escalation paths.** Permissions that let a user change their own permissions: `iam:PutUserPolicy`, `iam:AttachRolePolicy`, `iam:CreatePolicyVersion`, `iam:PassRole` with a powerful role, `iam:UpdateAssumeRolePolicy`, `lambda:UpdateFunctionCode` on a privileged function. Treat these as admin-level.
- **`NotAction` with `Allow`.** Grants everything except the list, including future services.
- **`Principal: "*"` without conditions.** Public.
- **Missing `aws:SecureTransport`**, allowing plain HTTP.
- **Condition key misuse.** Using `StringEquals` on a multi-value key; forgetting `IfExists`; relying on `aws:SourceIp` through service calls.
- **Tag-edit rights in ABAC.** If a user can change their own tag, they can grant themselves access. Protect `iam:TagRole`, `iam:TagUser` and resource tag actions.
- **Wildcard in `iam:PassRole`.**

### Limits and quotas (verify current values)

| Item | Typical value |
|---|---|
| Managed policy size | 6,144 characters |
| Inline policy sizes | user 2,048; group 5,120; role 10,240 |
| Managed policies attached per identity | 10 (adjustable up to 20) |
| Policy versions | 5 |
| Customer managed policies per account | 1,500 (adjustable) |
| Session policy size | 2,048 characters |
| Packed policy size effects | Many session tags plus policies can cause `PackedPolicyTooLarge` |
| SCP size | 5,120 characters |

If you outgrow size limits, **consolidate with ABAC and conditions** instead of many near-duplicate statements. Also, shorter wildcards save space but reduce clarity.

### Performance, HA and DR angle

- Policy evaluation is part of the **data plane** and is highly available. Changes are **eventually consistent** across Regions in seconds.
- Keep policies in IaC and in version control so you can **recreate** IAM in a new account or after an incident.
- Test denial paths in staging. A bad Deny SCP at the root can lock out everyone in the Organization. Roll out to a test OU first.

### Cost levers

IAM policies cost nothing. The costs are risk and time. Automation (policy generation, unused access analyzers, CI checks) lowers review time. Note that the **unused access** analyzer is a paid feature priced per resource analyzed; external access analysis has no charge (check pricing).

### When NOT to use identity policies

- To give another account access to an S3 bucket at scale, a **resource-based policy** or **role assumption** is cleaner.
- For organization-wide rules that nobody should override, use **SCPs or RCPs**, not identity policies.

### Alternatives and equivalents

| Idea | AWS | Google Cloud | Azure |
|---|---|---|---|
| Permission document | IAM policy (JSON) | IAM policy binding (member + role) | Role assignment + role definition |
| Deny | Explicit Deny in policy | IAM deny policies | Deny assignments |
| Org guardrail | SCP / RCP | Organization policy | Azure Policy / management group |
| Conditional access | `Condition` block | IAM Conditions (CEL) | ABAC conditions on role assignments |
| Reusable permission set | Customer managed policy | Custom role | Custom role |

A big difference: Google Cloud binds a **role** to a **member** on a resource, while AWS policies state **actions** directly and can include conditions of many kinds.

### Anti-patterns

- `"Action": "*", "Resource": "*"` for anything but a short-lived admin role.
- Copy-pasting AWS managed `AdministratorAccess` to "make it work".
- Writing one giant inline policy per user.
- Not testing Deny policies before applying them at the organization level.
- Dropping `Version` and losing policy variable support.
- Hard-coding account IDs in many policies instead of using variables or Organization conditions.
- Letting developers create IAM roles with no boundary.

## 🌍 Real-world example

A data team needs a job (a Lambda function) that reads CSV files from `s3://acme-raw-data/incoming/` and writes results to `s3://acme-clean-data/out/`.

**First attempt (bad):** the function uses `AmazonS3FullAccess`. It works, but could read payroll files in another bucket and delete anything.

**Better:** a customer managed policy.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "ReadIncoming", "Effect": "Allow", "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::acme-raw-data/incoming/*" },
    { "Sid": "ListIncoming", "Effect": "Allow", "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::acme-raw-data",
      "Condition": { "StringLike": { "s3:prefix": "incoming/*" } } },
    { "Sid": "WriteOut", "Effect": "Allow", "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::acme-clean-data/out/*" }
  ]
}
```

Plus a guardrail from the Organization: an SCP denying `s3:DeleteBucket` and requiring TLS.

```mermaid
flowchart LR
    L["Lambda role"] -->|"GetObject incoming/*"| R["acme-raw-data"]
    L -->|"PutObject out/*"| C["acme-clean-data"]
    SCP["SCP: no DeleteBucket"] -.limits.-> L
```

**Numbers and result:** before, the role could touch about 140 buckets. After, exactly 2 prefixes. Access Analyzer policy generation (from 30 days of CloudTrail) confirmed the function only used `GetObject`, `ListBucket` and `PutObject`. One year later an access key from another system leaked, but it had no path into these buckets. That is least privilege paying off.

## 🧹 Clean up

```bash
aws iam delete-policy \
  --policy-arn arn:aws:iam::123456789012:policy/demo-read-my-bucket
rm -f demo-policy.json demo-policy-v2.json
```

If you attached the policy to a role first, detach it before deleting:

```bash
aws iam detach-role-policy --role-name demo-role \
  --policy-arn arn:aws:iam::123456789012:policy/demo-read-my-bucket
```

A managed policy cannot be deleted while attached, and any extra non-default versions must be deleted first (`delete-policy-version`).

## ⚠️ Common mistakes

- Forgetting the bucket ARN (without `/*`) for `s3:ListBucket`.
- Putting `Principal` in an identity policy or `Resource` in a trust policy.
- Using `Version` dates other than `2012-10-17`.
- Believing an Allow in one policy can beat a Deny in another. It cannot.
- Using `StringEquals` with wildcards (it does not expand them; use `StringLike`).
- Using `Bool` instead of `BoolIfExists` in MFA denies.
- Forgetting that SCPs, boundaries and session policies only **limit**, never grant.
- Granting `iam:*` or `iam:PassRole *` carelessly.
- Not validating JSON before applying (trailing commas).
- Editing the "default version" of a policy without a test.

## ✅ Check yourself

**Beginner**

1. What happens if no policy mentions an action?
2. Which wins: an Allow in one policy or a Deny in another?
3. Why does `s3:ListBucket` need a different `Resource` than `s3:GetObject`?

**Architect**

4. Why can ABAC be dangerous, and how do you protect it?
5. Your SCP denies `iam:CreateUser`, yet an admin with `AdministratorAccess` cannot create users. Why?

<details>
<summary>Answers</summary>

1. Implicit deny: it is blocked.
2. The Deny always wins.
3. `ListBucket` acts on the bucket (`arn:aws:s3:::name`), while `GetObject` acts on objects (`arn:aws:s3:::name/*`).
4. If people can edit the tags that grant access, they can give themselves permission. Restrict tag actions on principals and resources (with explicit denies and conditions), and monitor tag changes.
5. SCPs limit permissions for all identities in the account, so the admin's allow is cut down. The explicit or implicit deny at the SCP layer applies.
</details>

## 🎤 Interview questions

1. **Explain how IAM evaluates a request.**
   <details><summary>Answer</summary>Default deny. An explicit Deny anywhere ends in deny. Then Organization policies, permissions boundaries and session policies must allow (they only limit). Then an identity-based or resource-based allow grants access. Otherwise implicit deny.</details>

2. **Identity-based vs resource-based policy?**
   <details><summary>Answer</summary>Identity-based policies attach to users, groups and roles and say what they can do. Resource-based policies attach to resources, name a `Principal`, and can grant access to other accounts directly.</details>

3. **What is the difference between a permissions boundary and an SCP?**
   <details><summary>Answer</summary>A boundary caps one user or role. An SCP caps every principal in an account or OU. Neither grants permission.</details>

4. **How would you write a policy that lets users manage only their own access keys?**
   <details><summary>Answer</summary>Use the `${aws:username}` policy variable in the Resource ARN, for example `arn:aws:iam::123456789012:user/${aws:username}`, with actions such as `iam:CreateAccessKey` and `iam:DeleteAccessKey`.</details>

5. **Why avoid NotAction with Allow?**
   <details><summary>Answer</summary>It grants every action except those listed, including new actions added later. It is hard to reason about and often too broad.</details>

6. **How do you test a policy safely?**
   <details><summary>Answer</summary>Validate with Access Analyzer, run the policy simulator or `simulate-principal-policy`, use custom policy checks in CI, test in a sandbox account, and review in a pull request.</details>

## 📚 Official docs

- [Policies and permissions in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [IAM JSON policy elements reference](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html)
- [Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html)
- [IAM and AWS STS quotas](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html)
- [Testing IAM policies with the policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)

## 🔗 Related topics

- Previous: [014. Roles and STS](../014-roles-and-sts/README.md)
- Next: [016. Permissions boundaries and SCPs](../016-permissions-boundaries-and-scps/README.md)
- Related: [012. IAM fundamentals](../012-iam-fundamentals/README.md)
- Related: [019. Cross-account access](../019-cross-account-access/README.md)
- Related: [020. Access Analyzer and least privilege](../020-access-analyzer-and-least-privilege/README.md)
- Related: [047. S3 security and encryption](../../05-storage-and-databases/047-s3-security-and-encryption/README.md)
