# 086. GitHub Actions with OIDC

> OIDC lets a GitHub Actions workflow prove who it is to AWS and receive short-lived credentials, so you never store AWS access keys in GitHub. This is the recommended way to deploy from GitHub.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (IAM and OIDC providers cost nothing; the lab only lists S3 buckets)

---

## 🧠 In plain English (real-world analogy)

Imagine a **hotel with a guest-room key system**.

The old way: you mail a copy of the master key to every contractor who might need a room. The key never expires. If one contractor loses it, anyone can walk in.

The OIDC way: contractors show a **company badge** at the front desk. The desk checks with the badge's issuer ("is this badge real, and is this person from the plumbing team working today?"). If yes, the desk prints a **room key valid for one hour** for one specific room. After an hour it stops working.

| Hotel | OIDC with AWS |
|---|---|
| Contractor | A GitHub Actions workflow run |
| Company badge | The **OIDC token** (a signed JSON Web Token, JWT) from GitHub |
| Badge issuer | GitHub's identity provider `token.actions.githubusercontent.com` |
| Front desk | **AWS STS** (Security Token Service) |
| Desk's list of trusted issuers | The IAM **OIDC identity provider** |
| Rules like "only plumbing team, only Tuesday" | The role's **trust policy conditions** |
| One-hour room key | **Temporary credentials** |
| Which rooms the key opens | The role's **permission policy** |

> 💡 **Where the analogy breaks:** the badge contains claims (repo name, branch, environment) that you can match in rules. A careless rule such as "any badge from this issuer" would let any GitHub repo in the world into your account. The conditions are the safety.

---

## 🤔 Why does this exist?

- **Stored access keys leak.** They end up in logs, forks, old backups, laptops. A leaked key can work for years.
- **Rotation is painful.** Rotating keys across many repos is manual work that people skip.
- **No secret to steal.** With OIDC, GitHub holds nothing long-lived for AWS; each run asks for a fresh token.
- **Fine-grained trust.** You can allow only `main` of one repository to deploy to production.
- **Audit trail.** CloudTrail shows the role session name and the GitHub identity for each call.

---

## ⚡ In one minute

- **OIDC = OpenID Connect**, an identity layer built on OAuth 2.0 that issues signed tokens.
- You create an **IAM OIDC identity provider** for `https://token.actions.githubusercontent.com` once per account.
- You create an **IAM role** whose **trust policy** lets that provider's tokens assume it through `sts:AssumeRoleWithWebIdentity`, with conditions on the token's **audience (`aud`)** and **subject (`sub`)**.
- In the workflow you set `permissions: id-token: write` and use the official action `aws-actions/configure-aws-credentials` with `role-to-assume`.
- Credentials last about an hour by default (role session duration is configurable within the role's limits).
- Always add a `sub` condition. GitHub's own docs say you must define at least one condition so untrusted repositories cannot get tokens.
- The same pattern works for GitLab, Bitbucket and others with their own provider URLs.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **OIDC** | OpenID Connect: a standard way to get a signed identity token |
| **IdP** | Identity provider: the service that issues tokens (here, GitHub) |
| **JWT** | JSON Web Token: a signed text token with claims, readable by anyone, trustworthy because of its signature |
| **Claim** | A field in the token (`sub`, `aud`, `iss`, `repository`, `ref`) |
| **`aud`** | Audience: who the token is meant for; for AWS this is `sts.amazonaws.com` |
| **`sub`** | Subject: who the token is about, for example `repo:my-org/my-repo:ref:refs/heads/main` |
| **STS** | AWS Security Token Service, hands out temporary credentials |
| **AssumeRoleWithWebIdentity** | The STS call that swaps a web/OIDC token for AWS credentials |
| **Trust policy** | The role's rules about who may assume it |
| **Permission policy** | The role's rules about what it may do after assumed |
| **Session name** | A label for the assumed-role session; appears in CloudTrail |
| **Environment** (GitHub) | A named deploy target (like `production`) that can have approval rules |
| **Reusable workflow** | A workflow another workflow can call; can appear in the token's claims |

---

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

1. **One-time setup in AWS:** you register GitHub as a trusted OIDC provider and create a role that trusts it with conditions.
2. **A workflow starts** in GitHub. Because the job has `id-token: write`, GitHub's runner is allowed to ask GitHub's OIDC service for a token.
3. **The action requests a token** with audience `sts.amazonaws.com`. GitHub signs a JWT with its private key. The token says things like: `iss` = GitHub, `sub` = `repo:my-org/my-repo:ref:refs/heads/main`, `aud` = `sts.amazonaws.com`.
4. **The action calls STS** `AssumeRoleWithWebIdentity` with the token and the role ARN. No AWS credentials are needed for this call; the token itself is the proof.
5. **AWS verifies the token.** It fetches GitHub's public signing keys (from GitHub's published OIDC configuration), checks the signature, the issuer against your registered provider, the audience and expiry, and then evaluates the trust policy conditions (for example `sub` matches).
6. **STS returns temporary credentials** (access key, secret, session token). The action exports them as environment variables for the rest of the job.
7. **Later steps** (`aws s3 ls`, `cdk deploy`, `sam deploy`, `docker push`) use them. They expire on their own.

**Why signature verification instead of a shared secret?** The token is signed with GitHub's private key. AWS only needs GitHub's public keys, so no shared secret exists anywhere. Note: AWS verifies the identity provider using its library of trusted root certificate authorities, so a certificate thumbprint is no longer something you have to maintain for GitHub's provider (the IAM console may still show the field for some flows; check the current IAM docs).

```mermaid
sequenceDiagram
  participant W as GitHub workflow
  participant G as GitHub OIDC service
  participant S as AWS STS
  participant A as AWS service (S3, ECR...)
  W->>G: Request ID token (aud = sts.amazonaws.com)
  G-->>W: Signed JWT (sub = repo and branch)
  W->>S: AssumeRoleWithWebIdentity(JWT, role ARN)
  S->>S: Verify signature, aud, sub vs trust policy
  S-->>W: Temporary credentials (about 1 hour)
  W->>A: Calls with temporary credentials
```

### The pieces you create

**1. The OIDC provider (once per AWS account).**
- Provider URL: `https://token.actions.githubusercontent.com`
- Audience: `sts.amazonaws.com`

**2. The role with a trust policy.** Replace `123456789012`, `my-org` and `my-repo`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:my-org/my-repo:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

**3. A permission policy** on that role, as small as possible (for the lab, read-only S3 listing).

**4. The workflow:**

```yaml
name: deploy
on:
  push:
    branches: [main]

permissions:
  id-token: write   # allow requesting the OIDC token
  contents: read    # allow checkout

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-demo
          aws-region: us-east-1
      - run: aws sts get-caller-identity
```

> Security tip from GitHub's docs: pin third-party actions to a full commit SHA rather than a moving tag, and check the action's README for the newest major version (the docs example pins `aws-actions/configure-aws-credentials` to a commit SHA).

### Hands-on lab (one small lab)

**Region:** `us-east-1`. **Cost:** free. **Needs:** an AWS account where you may create IAM resources (use a sandbox), a GitHub repo you own.

**Console steps:**
1. IAM, **Identity providers**, **Add provider**, type **OpenID Connect**.
2. Provider URL `https://token.actions.githubusercontent.com`, Audience `sts.amazonaws.com`. Add provider.
3. Open the new provider, **Assign role**, **Create a new role**, **Web identity**. Choose the provider, audience, then enter GitHub organization (`my-org`), repository (`my-repo`) and optionally branch (`main`).
4. Attach `AmazonS3ReadOnlyAccess` (lab only) and name the role `github-actions-demo`.
5. Add the workflow above to `.github/workflows/deploy.yml` in your repo and push to `main`.

**CLI steps (alternative):**

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com
```

(If the CLI or your CLI version asks for a thumbprint, see the current IAM documentation for GitHub; recent behavior does not require you to compute it.)

Save the trust policy JSON above as `trust.json`, then:

```bash
aws iam create-role --role-name github-actions-demo \
  --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name github-actions-demo \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

✅ **You should see:** in the GitHub **Actions** tab a green run; the `aws sts get-caller-identity` step prints an `Arn` like `arn:aws:sts::123456789012:assumed-role/github-actions-demo/GitHubActions`.

**What just happened?** The runner got a signed token from GitHub, AWS checked it against your provider and trust policy, and gave the workflow one-hour credentials for the role. No key was ever saved in GitHub.

---

## 🟡 Level 2 - Practitioner: using it for real

### Writing the `sub` condition (the most important line)

GitHub's `sub` claim format depends on what triggered the run. The common shapes (from GitHub's documentation):

| You want to allow | `sub` value | Operator |
|---|---|---|
| One branch | `repo:my-org/my-repo:ref:refs/heads/main` | `StringEquals` |
| A deployment environment | `repo:my-org/my-repo:environment:production` | `StringEquals` |
| Pull requests | `repo:my-org/my-repo:pull_request` | `StringEquals` |
| Tags | `repo:my-org/my-repo:ref:refs/tags/v*` | `StringLike` |
| Anything in one repo | `repo:my-org/my-repo:*` | `StringLike` (use only for low-risk roles) |

GitHub also documents an **immutable subject claim** format for repositories created after a certain date or that opt in, which includes IDs, for example `repo:octo-org@123456/octo-repo@456789:ref:refs/heads/octo-branch`. Check GitHub's current docs for which format your repos use, because it affects your trust policy strings. IDs protect against someone re-creating a deleted repo name to impersonate it.

Multiple allowed subjects use a list:

```json
"StringLike": {
  "token.actions.githubusercontent.com:sub": [
    "repo:my-org/my-repo:ref:refs/heads/main",
    "repo:my-org/my-repo:environment:production"
  ]
}
```

### Scenario A: deploy a static site to S3 and invalidate CloudFront

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  publish:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-site-publisher
          aws-region: us-east-1
          role-session-name: gha-${{ github.run_id }}
      - run: aws s3 sync ./public s3://my-bucket-123-site --delete
      - run: aws cloudfront create-invalidation --distribution-id EXAMPLEID --paths "/*"
```

Trust policy `sub`: `repo:my-org/my-site:environment:production`. Then GitHub's **environment protection rules** (required reviewers) gate the deployment before the token can even match.

Permission policy: only `s3:PutObject`, `s3:DeleteObject`, `s3:ListBucket` on that bucket and `cloudfront:CreateInvalidation` on that distribution.

### Scenario B: separate roles for plan and apply

| Role | Trusts `sub` | Can do |
|---|---|---|
| `gha-terraform-plan` | `repo:my-org/infra:pull_request` | Read-only plus state read |
| `gha-terraform-apply` | `repo:my-org/infra:environment:prod` | Write permissions, after approval |

PR code (which anyone with write access can change) never receives write permissions.

### Scenario C: build and push an image to ECR

```yaml
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-ecr-push
          aws-region: us-east-1
      - uses: aws-actions/amazon-ecr-login@v2
      - run: |
          docker build -t 123456789012.dkr.ecr.us-east-1.amazonaws.com/web:${{ github.sha }} .
          docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/web:${{ github.sha }}
```

Continue to deployment in [../087-deploy-to-ecs-and-eks/README.md](../087-deploy-to-ecs-and-eks/README.md). Registry details: [../../06-containers-and-kubernetes/060-ecr/README.md](../../06-containers-and-kubernetes/060-ecr/README.md).

### Useful checks

```bash
# Is the provider registered?
aws iam list-open-id-connect-providers

# Inspect a role's trust policy
aws iam get-role --role-name github-actions-demo --query Role.AssumeRolePolicyDocument

# See who assumed the role (CloudTrail event name AssumeRoleWithWebIdentity)
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRoleWithWebIdentity \
  --max-results 5 --region us-east-1
```

### Integrations

- **IAM and STS:** see [../../02-iam-and-identity/014-roles-and-sts/README.md](../../02-iam-and-identity/014-roles-and-sts/README.md).
- **CloudTrail** records each assumption with the web identity subject ([../../10-observability/092-cloudtrail/README.md](../../10-observability/092-cloudtrail/README.md)).
- **CDK, SAM, Terraform** run in the workflow with the assumed role.
- **Cross-account:** the OIDC role lives in a deploy account and then assumes further roles, or create the OIDC provider per target account (see [../../02-iam-and-identity/019-cross-account-access/README.md](../../02-iam-and-identity/019-cross-account-access/README.md)).

### Pricing model

- IAM, OIDC providers, roles and STS calls are **free**.
- You pay for what the workflow does in AWS, plus GitHub Actions minutes (GitHub's pricing, free quota depends on plan).

### Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `Credentials could not be loaded, please check your action inputs: Could not load credentials from any providers` | Workflow lacks `id-token: write` | Add `permissions: id-token: write` at workflow or job level |
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Trust policy `sub` or `aud` does not match | Print the real subject (see tip below) and fix the condition; check provider and role are in the same account |
| `No OpenIDConnect provider found in your account for https://token.actions.githubusercontent.com` | Provider not created in this account | Create it |
| `Incorrect token audience` | `aud` in the policy is not `sts.amazonaws.com` (or action `audience` input changed) | Match them |
| Works on `main`, fails on a pull request | PR `sub` is `...:pull_request`, not a branch ref | Add the pull_request subject or use a different role |
| Works in the repo, fails in a reusable workflow or fork | Different `sub`/claims | Inspect claims; GitHub can customize the subject template |
| `AccessDenied` on the first real call | Permission policy too small | Read the denied action and add exactly that |
| Environment name mismatch | Case or typo | Match the environment name exactly |

**Tip to see the real `sub`:** temporarily have a step decode the token claims on a test repo (without printing the whole token in public logs), or read the failed `AssumeRoleWithWebIdentity` event in CloudTrail, which shows the web identity subject.

### Monitoring

Create a CloudWatch Logs or EventBridge rule on CloudTrail `AssumeRoleWithWebIdentity` events for production roles to alert on unusual subjects or times. See [../../10-observability/089-cloudwatch-logs-and-insights/README.md](../../10-observability/089-cloudwatch-logs-and-insights/README.md).

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

- **One role per purpose and environment.** `gha-<repo>-<env>-<function>` with a tight permission policy and tight `sub`.
- **Environment-based trust.** Tie production roles to GitHub **environments** with required reviewers and branch restrictions, then match `sub` on the environment.
- **Central deploy roles in a tooling account**, chaining to target accounts with `sts:AssumeRole`. Pros: one OIDC provider to govern. Cons: role chaining limits session to 1 hour and the chain needs careful policies.
- **Provider per account** (managed with IaC or StackSets) so each account's trust is self-contained.
- **Permissions boundaries** and **service control policies (SCPs)** cap what any pipeline role can ever do (see [../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)).
- **Reusable workflows** owned by a platform team; consider conditions on the `job_workflow_ref` claim so only approved workflow files can assume production roles (verify claim names in GitHub's OIDC reference).

### Trade-off table: how do pipelines get AWS access?

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **OIDC federation to IAM role** | No stored secret, short-lived, conditions on repo and branch | Setup, careful `sub` rules | Default for GitHub, GitLab, Bitbucket |
| **IAM user access keys in GitHub secrets** | Easy | Long-lived, leaks, rotation burden | Almost never; legacy only |
| **Self-hosted runner on EC2 with instance role** | No token exchange, private network access | You run and secure the runners; any job on the runner shares the role | Need private VPC access and strong runner hygiene |
| **CodeBuild/CodePipeline (AWS-native)** | Service roles, no external trust | Different developer experience | AWS-centric orgs |
| **IAM Roles Anywhere** | For workloads outside AWS with X.509 certificates | Needs PKI | On-premises servers (not needed for GitHub-hosted runners) |

### HA, DR and SLA

AWS STS is a regional service with a global endpoint; use regional endpoints (the action defaults are fine) to reduce cross-region dependence. During an AWS or GitHub outage the pipeline fails but running apps are unaffected. Keep a **break-glass** path (for example an IAM Identity Center role for engineers) to deploy a hotfix. See [../../02-iam-and-identity/017-identity-center-sso/README.md](../../02-iam-and-identity/017-identity-center-sso/README.md).

### Security and IAM (deep)

- **Always constrain `sub`**, and prefer exact `StringEquals` over wildcards. A wildcard `repo:my-org/*` lets every current and future repo in the org assume the role.
- **Beware repo renames and recreation.** If a repo is deleted and the name re-registered by someone else, the old name might match. Use immutable subject claims with IDs where available.
- **Pull requests from forks** do not get an OIDC token by default for untrusted code; do not weaken that. Never trust `pull_request_target` with write roles.
- **Limit session duration** on the role (`MaxSessionDuration`) and request only as long as needed.
- **Least privilege:** deploy roles should not be able to modify IAM broadly. If they must create roles, attach a **permissions boundary** requirement.
- **Pin actions** by commit SHA; third-party actions run with the credentials in the job.
- **Protect the workflow files:** code owners and branch protection on `.github/workflows/`. Anyone who can change a workflow on an allowed branch can use the role.
- **Separate roles for untrusted and trusted triggers** (PR vs main).
- **Audit:** CloudTrail alerts, IAM Access Analyzer to find unused permissions ([../../02-iam-and-identity/020-access-analyzer-and-least-privilege/README.md](../../02-iam-and-identity/020-access-analyzer-and-least-privilege/README.md)).

### Networking

GitHub-hosted runners come from public GitHub IP ranges and cannot reach private VPC resources. If the deploy needs private access (for example a database migration), use a self-hosted runner in your VPC, or have the workflow trigger CodeBuild inside the VPC, or use an SSM session approach. Avoid opening security groups to GitHub's IP ranges as they are broad.

### Cost levers

AWS side is free. Reduce GitHub minutes by caching, skipping unchanged paths and cancelling superseded runs.

### Quotas and limits

| Item | Note |
|---|---|
| IAM OIDC providers per account | Limited (the default is on the order of a hundred; check IAM quotas) |
| Role trust policy size | Limited in characters; use `StringLike` lists sparingly and split roles |
| Session duration | Default 1 hour for web identity; chained role sessions are limited to 1 hour |
| Roles per account | Default quota in the hundreds to thousands; check IAM quotas |

### When NOT to use OIDC

- The CI system cannot issue OIDC tokens (rare, older systems): use short-lived credentials from another mechanism.
- Workloads outside AWS with their own identity (servers on-premises): consider IAM Roles Anywhere.

### Equivalents on other clouds

| AWS | GCP | Azure |
|---|---|---|
| IAM OIDC provider plus role | Workload Identity Federation | Federated credentials on a Microsoft Entra app registration |
| `AssumeRoleWithWebIdentity` | `sts.googleapis.com` token exchange | OIDC token exchange for an access token |

### Anti-patterns

- No `sub` condition (any GitHub repo could assume the role).
- Wildcard `repo:my-org/*:*` on a production role.
- Attaching `AdministratorAccess` to the deploy role.
- Long-lived keys kept "just in case" after moving to OIDC.
- Reusing one role for PRs and production.
- Unpinned third-party actions.

---

## 🌍 Real-world example

**Story:** A startup with 14 repositories used one IAM user with access keys copied into every repo's secrets. A contractor's laptop was lost; the team had to rotate keys in all 14 repos at night and could not prove whether the key had been used.

**Fix:**

```mermaid
flowchart LR
  GH[GitHub repo: main branch] -->|OIDC token| STS[AWS STS]
  STS -->|trust policy sub = main| R1[Role: gha-api-deploy]
  PR[GitHub pull request] -->|OIDC token| STS
  STS -->|trust policy sub = pull_request| R2[Role: gha-api-readonly]
  R1 --> ECS[ECS service deploy]
  R2 --> PLAN[Read-only checks]
```

**Numbers (illustrative):**
- One OIDC provider per account (3 accounts). About 28 roles (a PR role and a deploy role per repo), all created with IaC.
- Long-lived keys removed: 0 secrets to rotate, down from 14.
- Each deploy gets a one-hour credential; CloudTrail shows the repo and branch in every session, answering "who did this?" in minutes.
- Cost: AWS side zero; setup took about two days including IaC templates.

**Reasoning:** removing the secret removes the leak; narrow `sub` rules turn each repository into its own identity with only the rights it needs.

---

## 🧹 Clean up

```bash
aws iam detach-role-policy --role-name github-actions-demo \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam delete-role --role-name github-actions-demo
aws iam delete-open-id-connect-provider \
  --open-id-connect-provider-arn arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com
```

Only delete the provider if no other role in the account uses it. Then remove the demo workflow file from the GitHub repo.

---

## ⚠️ Common mistakes

1. **Forgetting `permissions: id-token: write`.**
2. **No `sub` condition**, or `repo:my-org/*` on powerful roles.
3. **Branch rules that do not match PR runs**, causing "Not authorized" errors.
4. **Typo in environment or repo name** (case sensitive).
5. **Keeping old IAM user keys** active after the migration.
6. **Over-broad permission policy** because "it's only CI".
7. **Wrong account:** provider in one account, role ARN from another.
8. **Using unpinned third-party actions** that run with your credentials.

---

## ✅ Check yourself

**Beginner**

1. What does OIDC replace in your GitHub secrets?
2. What does the workflow need in `permissions` for OIDC to work?
3. What is the `aud` for AWS?

<details><summary>Answers</summary>

1. Long-lived AWS access key ID and secret access key.
2. `id-token: write` (and usually `contents: read` for checkout).
3. `sts.amazonaws.com`.

</details>

**Architect**

4. Your trust policy uses `repo:my-org/*`. What is the risk, and what do you change?
5. How do you let PRs run read-only checks but only `main` deploy?

<details><summary>Answers</summary>

4. Any repo in the org (including new or compromised ones) can assume the role. Use `StringEquals` with the exact repo and branch or environment, and use immutable subject claims with IDs where available.
5. Two roles: a read-only role trusted by `...:pull_request` and a write role trusted only by `...:ref:refs/heads/main` or `...:environment:production`, with environment approvals and branch protection.

</details>

---

## 🎤 Interview questions

<details><summary>1. Explain how GitHub Actions authenticates to AWS with OIDC.</summary>

The workflow requests a signed JWT from GitHub, sends it to STS `AssumeRoleWithWebIdentity`, AWS validates the signature and matches conditions in the role's trust policy, and returns temporary credentials.

</details>

<details><summary>2. Why is OIDC better than access keys?</summary>

No stored secret, credentials are short-lived, access can be limited by repo, branch and environment, and CloudTrail attributes each session.

</details>

<details><summary>3. What goes in the trust policy and what goes in the permission policy?</summary>

Trust policy: who may assume the role (the OIDC provider, with `aud` and `sub` conditions). Permission policy: what the role may do after assumption.

</details>

<details><summary>4. How do you stop a pull request from deploying to production?</summary>

Use a production role trusted only for the main branch or a protected environment, and give PR runs a separate read-only role. Add branch protection and environment reviewers.

</details>

<details><summary>5. How do you reach a private database from a GitHub-hosted workflow?</summary>

You cannot directly. Use a self-hosted runner in the VPC, run the step in CodeBuild in the VPC, or use an approved bastion or SSM path.

</details>

---

## 📚 Official docs

- [GitHub Docs: Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [IAM: Create an OpenID Connect identity provider](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)
- [IAM: Create a role for OIDC (web identity)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html)
- [aws-actions/configure-aws-credentials](https://github.com/aws-actions/configure-aws-credentials)

---

## 🔗 Related topics

- Previous: [../085-codepipeline-and-codedeploy/README.md](../085-codepipeline-and-codedeploy/README.md)
- Next: [../087-deploy-to-ecs-and-eks/README.md](../087-deploy-to-ecs-and-eks/README.md)
- Related: [../083-cicd-concepts/README.md](../083-cicd-concepts/README.md), [../../02-iam-and-identity/014-roles-and-sts/README.md](../../02-iam-and-identity/014-roles-and-sts/README.md), [../../02-iam-and-identity/018-access-keys-and-best-practices/README.md](../../02-iam-and-identity/018-access-keys-and-best-practices/README.md), [../../02-iam-and-identity/019-cross-account-access/README.md](../../02-iam-and-identity/019-cross-account-access/README.md)
