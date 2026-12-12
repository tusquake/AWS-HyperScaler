# 007. AWS Accounts and Organizations

> An AWS account is the basic container for resources, billing and security. AWS Organizations groups many accounts under one roof with shared billing, guardrails and central control.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (Organizations itself has no charge; a second account costs nothing until you create resources in it)

---

## 🧠 In plain English (real-world analogy)

Think of **a shopping mall**. Each shop (an **AWS account**) has its own door, its own keys, its own cash register and its own electricity meter. What happens inside one shop does not leak into the next.

The **mall management** (AWS **Organizations**) pays one combined utility bill, groups shops into floors (food court, fashion), and enforces building rules ("no open flames anywhere"). Management can set rules for every shop, but it does not run the shops.

| Mall analogy | AWS term |
|---|---|
| One shop | An **AWS account** (has a 12-digit account ID) |
| The mall owner's office | The **management account** |
| Other shops | **Member accounts** |
| A floor (food court, fashion) | An **Organizational Unit (OU)** |
| The whole mall | The **organization** (one **root**) |
| Building rules that no shop can break | **Service control policies (SCPs)** |
| One combined electricity bill | **Consolidated billing** |
| Master key held by the shop owner | The account **root user** |

> 💡 **Where the analogy breaks:** in a mall the owner can walk into any shop. In AWS the management account has **no automatic access** inside member accounts. It can only limit them (with SCPs) and see their bills. Access has to be granted on purpose (for example with a role).

---

## 🤔 Why does this exist?

- **Strongest wall AWS offers:** an account is the hardest security and billing boundary. A mistake or a hacker in the "dev" account cannot touch "prod" unless you built a bridge.
- **Quotas are per account.** Giving each team or environment its own account stops one team from eating another team's limits.
- **Clean bills:** one account per app or per environment makes "who spent this?" trivial.
- **Guardrails at scale:** with 50 accounts you cannot check each by hand. Organizations lets you say "nobody may leave these Regions" once.
- **Savings sharing:** combined usage can unlock volume discounts, and Savings Plans or Reserved Instances can be shared across accounts.

---

## ⚡ In one minute

- An **account** = a container for resources + a billing unit + a security boundary. Identified by a 12-digit ID.
- Every account starts with one **root user** (the email you signed up with). Protect it with MFA and do not use it daily.
- **AWS Organizations** is a free service that links accounts into a tree: **root, OUs, accounts**.
- One account is the **management account** (pays the bill). The rest are **member accounts**.
- **SCPs** set the maximum permissions an account can ever have. They never grant anything by themselves.
- **Consolidated billing** gives you one invoice for all accounts, free.
- Best practice: many small accounts (per environment, per workload), not one giant account.
- Keep the management account almost empty: no workloads in it.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Account** | A container for AWS resources with its own ID, billing and root user |
| **Account ID** | 12-digit number, like `123456789012` (not a secret, but do not post it needlessly) |
| **Root user** | The all-powerful identity created with the account (email + password) |
| **Organization** | The set of accounts you manage together |
| **Management account** | The account that created the organization; pays all bills |
| **Member account** | Any other account in the organization |
| **Root (of the org)** | The top of the tree. Not the same as the root user! |
| **OU** | Organizational Unit: a folder that holds accounts or other OUs |
| **SCP** | Service control policy: a guardrail that limits what accounts can do |
| **Delegated administrator** | A member account trusted to run an AWS service for the whole org (for example security tooling) |
| **Trusted access** | Permission you give an AWS service to work across your org |
| **Consolidated billing** | One bill and shared discounts across accounts |
| **All features** | Organizations mode that enables SCPs and other policies (the default today) |
| **Control Tower** | AWS service that sets up a ready-made multi-account environment with guardrails |

---

## 🟢 Level 1 - Beginner: the basics

### What an account really is

When you sign up you get **one account**. Everything you create (servers, buckets, databases) lives in it. Two accounts can have a bucket with the same name idea, but different owners and different bills.

An account has:

1. A **12-digit ID** (find it in the console, top right menu).
2. A **root user** (email address you registered).
3. **Account settings**: alternate contacts, enabled Regions, payment method (for standalone accounts).
4. Its own **IAM** users, roles and policies. IAM is covered in [012 IAM fundamentals](../../02-iam-and-identity/012-iam-fundamentals/README.md).

### The tree picture

```mermaid
flowchart TD
    R["Organization root"] --> M["Management account<br/>(billing + org admin only)"]
    R --> OU1["OU: Security"]
    R --> OU2["OU: Workloads"]
    OU1 --> A1["Log archive account"]
    OU1 --> A2["Audit account"]
    OU2 --> OU3["OU: Prod"]
    OU2 --> OU4["OU: Non-prod"]
    OU3 --> A3["shop-prod account"]
    OU4 --> A4["shop-dev account"]
    OU4 --> A5["shop-test account"]
```

- An SCP attached to **OU: Workloads** affects every account below it.
- Maximum nesting is **5 levels of OUs** under the root (see quotas below).

### Root user rules (do these first)

| Do | Why |
|---|---|
| Turn on **MFA** for the root user | Anyone with the root password owns everything |
| Use a **shared mailbox** you control as root email (for example `aws-root@yourcompany.example`) | A person leaving must not take the account with them |
| Do **not** create root access keys | They cannot be limited by IAM |
| Use root only for the few tasks that need it | See "Tasks that require root user credentials" in the IAM docs |

### Why not just use one account?

| One big account | Many accounts |
|---|---|
| One typo in a policy can expose prod | Prod is behind its own wall |
| Hard to tell who spent what | Bill per account |
| Shared quotas and noisy neighbours | Quotas per account |
| Dev people can accidentally touch prod | Dev people have no path into prod |

### First hands-on: create an organization and a member account

**Cost:** free. Use a **sandbox account**. You will become the management account of a new organization.

> ⚠️ Use region **us-east-1** for the CLI examples. Organizations is a global service hosted in us-east-1.

**Console steps**

1. Sign in with an admin identity (not the root user if you can avoid it). Open **AWS Organizations**.
2. Choose **Create an organization**. AWS enables **all features** by default.
3. You get an email asking to **verify your email address**. Click the link (unverified organizations can be limited).
4. Choose **Add an AWS account, Create an AWS account**. Give it a name `lab-dev` and a **unique email** (many providers support plus-addressing such as `you+lab-dev@example.com`).
5. Leave the IAM role name as `OrganizationAccountAccessRole` (default).

✅ You should see the new account listed with status **Pending**, then it appears in the account list with a 12-digit ID in a minute or two.

**Same with commands**

```bash
aws organizations create-organization --feature-set ALL --region us-east-1

aws organizations create-account \
    --email you+lab-dev@example.com \
    --account-name lab-dev \
    --role-name OrganizationAccountAccessRole

# Check progress (use the Id returned by the previous command)
aws organizations describe-create-account-status \
    --create-account-request-id car-examplef1234567890

aws organizations list-accounts --output table
```

✅ After success, `list-accounts` shows two accounts: your management account and `lab-dev`, both `ACTIVE`.

**What just happened?**

1. AWS created an **organization** with you as the management account.
2. It created a brand-new account and put a role named `OrganizationAccountAccessRole` inside it. That role trusts your management account, so admins there can switch into the new account.
3. The new account has **no resources and no cost**.

> 🔎 **Common first errors**
> - `ConstraintViolationException: ACCOUNT_NUMBER_LIMIT_EXCEEDED`: default limit is small (10 accounts for many new organizations). Ask for an increase in Service Quotas (us-east-1).
> - `EMAIL_ALREADY_EXISTS`: that email is already used by another AWS account. Every account needs a unique email.
> - `AWSOrganizationsNotInUseException`: you have not created an organization yet.
> - `AccessDeniedException`: your identity is not allowed to call Organizations (or you are in a member account, not the management account).

---

## 🟡 Level 2 - Practitioner: using it for real

### Organizing with OUs

Group accounts by **what rules they share**, not by your company chart. Typical layout (the AWS multi-account guidance uses a similar shape):

| OU | Holds | Typical rules |
|---|---|---|
| **Security** | Log archive, audit/security tooling accounts | Very strict; almost nobody logs in |
| **Infrastructure** | Shared networking, shared services | Limited admins |
| **Workloads / Prod** | Production accounts | Deny risky actions, limited Regions |
| **Workloads / Non-prod** | Dev, test, staging | Looser, budget limits |
| **Sandbox** | Individual experiments | Spend limits, auto-cleanup |
| **Suspended** | Closed or retired accounts | Deny everything |

### Scenario 1: create OUs and move an account

```bash
ROOT_ID=$(aws organizations list-roots --query 'Roots[0].Id' --output text)

aws organizations create-organizational-unit \
    --parent-id "$ROOT_ID" --name Workloads

# note the OU id from the output, e.g. ou-ab12-abcd1234
aws organizations move-account \
    --account-id 123456789012 \
    --source-parent-id "$ROOT_ID" \
    --destination-parent-id ou-ab12-abcd1234

aws organizations list-accounts-for-parent --parent-id ou-ab12-abcd1234
```

✅ You should see the account listed under the OU.

### Scenario 2: a guardrail with an SCP (limit Regions)

An SCP never grants permissions. It sets a **ceiling**. The effective permission is what IAM allows **and** what every SCP above allows.

First, check SCPs are enabled (new organizations with all features usually have `FullAWSAccess` attached to every level):

```bash
aws organizations list-policies --filter SERVICE_CONTROL_POLICY
```

Create a "deny outside us-east-1 and us-west-2" policy. Save as `region-guardrail.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyOutsideAllowedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "sts:*",
        "support:*",
        "budgets:*",
        "ce:*",
        "cloudfront:*",
        "route53:*",
        "route53domains:*",
        "waf:*",
        "wafv2:*",
        "globalaccelerator:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["us-east-1", "us-west-2"]
        }
      }
    }
  ]
}
```

The `NotAction` list excludes **global services** whose endpoints live in us-east-1, otherwise you would lock yourself out of IAM and billing views. Test on a sandbox OU first.

```bash
aws organizations create-policy \
    --name region-guardrail \
    --description "Deny use of non-approved Regions" \
    --type SERVICE_CONTROL_POLICY \
    --content file://region-guardrail.json

aws organizations attach-policy \
    --policy-id p-examplepolicy1 \
    --target-id ou-ab12-abcd1234
```

✅ You should see: in an account under that OU, launching an EC2 instance in `eu-west-1` fails with an explicit deny error such as `An error occurred (UnauthorizedOperation) ... with an explicit deny in a service control policy`.

> 💡 SCPs do **not** affect the management account, and they do not affect service-linked roles. That is another reason to keep workloads out of the management account.

### Scenario 3: switch into a member account

From the management account (as an admin who may call `sts:AssumeRole`):

```bash
aws sts assume-role \
    --role-arn arn:aws:iam::123456789012:role/OrganizationAccountAccessRole \
    --role-session-name my-admin-session
```

It returns temporary keys. In the console use the account menu, **Switch role**, enter the account ID and role name. For people at scale, use IAM Identity Center instead of manual role switching: [017 Identity Center](../../02-iam-and-identity/017-identity-center-sso/README.md). For the mechanics of roles see [014 Roles and STS](../../02-iam-and-identity/014-roles-and-sts/README.md).

### Policy types in Organizations

| Policy type | What it does |
|---|---|
| **Service control policy (SCP)** | Limits maximum permissions of principals in accounts |
| **Resource control policy (RCP)** | Limits maximum permissions on **resources** in accounts (for example stop sharing outside the org) |
| **Declarative policy** | Enforces a baseline for a service config (for example block public EBS snapshots) across the org |
| **Tag policy** | Defines tag keys and allowed values |
| **Backup policy** | Sets backup plans centrally |
| **AI services opt-out policy** | Controls whether AWS AI services may store your content |

Always confirm the current list in the Organizations docs; AWS keeps adding types.

### Integrating with other services

- **Billing:** consolidated billing is on by default in an organization. See [008 Billing and cost basics](../008-billing-and-cost-basics/README.md).
- **IAM Identity Center:** one place to give people access to many accounts.
- **CloudTrail:** an **organization trail** records every account into one bucket. See [092 CloudTrail](../../10-observability/092-cloudtrail/README.md).
- **Security Hub, GuardDuty, Config:** can be switched on for the whole organization with a **delegated administrator** account, so you do not log in to the management account to manage them.
- **RAM (Resource Access Manager):** share subnets, Transit Gateways and more across accounts or the whole org.
- **Control Tower:** automates a landing zone. See [128 Landing zone and multi-account strategy](../../16-architecture-and-migration/128-landing-zone-and-multi-account-strategy/README.md).

### Quotas worth knowing (verified against the Organizations quota page)

| Item | Default |
|---|---|
| Accounts in an organization | 10 for many new orgs; adjustable, can grow very large on request |
| OU nesting | 5 levels under the root |
| OUs per organization | 2,000 |
| SCPs attached per root / OU / account | 10 |
| SCP document size | 10,240 characters |
| Concurrent account creations | 5 |
| Tags on a root, OU or account | 50 |
| Minimum age before removing a created account | 4 days (in supported Regions) |
| Invitation expiry | 15 days |

Only the management account can request the account-count increase, and the quota is requested in **us-east-1**.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Cannot remove a member account | It has no payment method or contact info set (standalone requirements) | Complete the account's sign-up info (billing, contact) or sign in as that account and finish it |
| SCP seems to do nothing | Attached to the wrong OU, or the management account (SCPs do not apply there) | Check `list-policies-for-target` and where the account actually sits |
| Everything denied after a new SCP | Policy used `Deny` without excluding global services or the roles you need | Detach SCP from the management side, fix, reattach. Test in a sandbox OU first |
| `You can't create account` | Hit the account limit or 5 concurrent creations | Request an increase or wait |
| Closing an account blocked | You must meet the closure limits (see quota page) | Close in smaller batches; an account stays counted until post-closure period ends |

---

## 🔴 Level 3 - Architect: designing with it

### Design principles

1. **Account per workload per environment** (for example `shop-prod`, `shop-dev`). The account is the unit of blast radius.
2. **Separate by function:** security logging, audit, networking, shared services, workloads, sandboxes.
3. **Management account is sacred:** no workloads, minimal humans, strong MFA, SCP exempt, so treat access like the keys to the vault.
4. **Delegate administration:** put Security Hub, GuardDuty, IAM Identity Center administration and similar in dedicated accounts using delegated administrators.
5. **Guardrails as code:** SCPs, RCPs and declarative policies in version control and applied by pipeline.
6. **Vend accounts through automation** (Control Tower Account Factory, Account Factory for Terraform, or your own pipeline) so every new account is born with logging, baselines and budgets.

### Account strategy trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Single account** | Simple, no cross-account setup | No isolation, shared quotas, tangled bill | Personal learning, tiny prototypes |
| **Account per environment** (dev/test/prod) | Good isolation, simple to explain | Teams still share an account within an environment | Small company, few teams |
| **Account per workload per environment** | Smallest blast radius, clean cost and quota | More accounts to manage, needs automation | Most serious organizations |
| **Account per tenant (SaaS customer)** | Strong tenant isolation, per-tenant cost | Very many accounts; need vending, quotas, networking plans | Regulated or high-isolation B2B SaaS |
| **Multiple organizations** | Complete separation (for example acquired company) | Duplicate governance, billing transfer needed | Mergers, legal separation, regulated segments |

### SCP design patterns

| Pattern | Idea |
|---|---|
| **Deny list (default)** | Keep `FullAWSAccess`, add Deny statements for things you forbid. Easy and low risk |
| **Allow list** | Remove `FullAWSAccess`, allow only listed services. Very strict, heavy to maintain |
| **Protect the guardrails** | Deny actions that disable CloudTrail, GuardDuty, Config, or leave the organization |
| **Region lock** | Deny non-approved Regions (with global-service exceptions) |
| **Protect security roles** | Deny changing roles tagged or named for security tooling |
| **Deny root user** | Deny all actions when `aws:PrincipalArn` is a root user, in member accounts |
| **Data perimeter** | RCPs and SCPs together keep your data inside the org (`aws:PrincipalOrgID` conditions) |

Evaluation rule to remember: a request is allowed only if **no explicit deny exists anywhere** and **every level** (root, each OU, the account SCP) **allows** it **and** an IAM policy or resource policy allows it. More in [016 Permissions boundaries and SCPs](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md).

### HA, DR and SLA

- Organizations is a **global control plane** hosted in us-east-1. It manages configuration; it is **not in the data path** of your workloads, so an Organizations disruption does not stop running apps. It may block creating accounts or editing policies.
- Make **break-glass access** to member accounts that does not depend on a single identity provider, for example an emergency IAM role with hardware MFA, stored and tested.
- **Back up your governance:** keep SCPs, OU layout and account lists in code. Rebuilding an organization from memory is painful.
- If you operate across Regions, SCP and organization policy are global: one bad SCP hits all Regions at once. Use a staged rollout (sandbox OU, then non-prod, then prod).

### Security and IAM

- **Management account:** hardware MFA on root, no daily users, alerts on any sign-in, tight SCP-free admin set. Consider an alarm on root sign-in (CloudTrail plus EventBridge).
- **Centralized root access management:** Organizations can centrally manage member-account root credentials (remove them and perform privileged root tasks via short sessions). Check the current IAM docs for the feature name and steps before adopting it.
- **Cross-account access:** use roles with `sts:AssumeRole` and conditions like `aws:PrincipalOrgID`. See [019 Cross-account access](../../02-iam-and-identity/019-cross-account-access/README.md).
- **Account contact info:** keep security and billing alternate contacts up to date (AWS sends security notices there).

### Cost levers

- Organizations itself is **free**.
- **Volume tiering and commitments combine** across accounts (S3 tiers, data-transfer tiers, Savings Plans sharing). Check the billing docs for how sharing is configured.
- **Sandbox OU + budgets** avoid surprise bills from experiments.
- Many accounts do not cost more by themselves, but each account may need baseline services (CloudTrail, Config, GuardDuty) that do cost. Plan a "per-account baseline cost".

### Limits and when NOT to over-split

- Default account limit and 5 concurrent creations slow big migrations. Ask for increases early.
- Some services have separate account limits (for example Security Hub and Macie support up to 10,000 accounts in an org).
- **Do not create accounts for every microservice** in a small company. Operational overhead (networking, identity, logging) grows with account count. Group by blast radius and team ownership.
- Cross-account networking adds design work (Transit Gateway, RAM-shared subnets, PrivateLink).

### Alternatives and equivalents

| AWS | GCP | Azure |
|---|---|---|
| Account | **Project** | **Subscription** |
| Organizations + OUs | **Organization + Folders** | **Management groups** |
| SCP | **Organization Policy** | **Azure Policy** (deny effect) |
| Consolidated billing | **Billing account** | **Billing account / enrollment** |
| Control Tower | **Landing zone / Cloud Foundation Toolkit** | **Azure Landing Zones** |

Key difference: a GCP project is lightweight and cheap to make many of; AWS accounts are heavier because each has its own root user, contact info and baseline.

### Anti-patterns

- Running production in the **management account**.
- One shared account for "all dev and prod".
- Using the **root user** for daily work or creating its access keys.
- Giving every admin `AdministratorAccess` in every account instead of scoped permission sets.
- Applying a new SCP straight to the root of the organization without testing.
- Creating accounts by hand with personal emails (people leave, emails bounce).
- Forgetting that an account **closed** still counts against the limit for a while.

---

## 🌍 Real-world example

**Company:** "ShopFast", 40 engineers, an online store with web, API and data teams. Before: one AWS account, one $9,000 monthly bill nobody could explain, and a developer once deleted the wrong database.

**After (6 weeks of work):**

```mermaid
flowchart TD
    ROOT["Org root"] --> MGMT["Management<br/>(billing only)"]
    ROOT --> SEC["OU Security"]
    ROOT --> INF["OU Infrastructure"]
    ROOT --> WL["OU Workloads"]
    ROOT --> SB["OU Sandbox"]
    SEC --> LOG["log-archive"]
    SEC --> AUD["security-tooling"]
    INF --> NET["network-hub"]
    WL --> P["shop-prod"]
    WL --> S["shop-staging"]
    WL --> D["shop-dev"]
    WL --> DP["data-prod"]
    SB --> SBX["per-engineer sandboxes"]
```

**Decisions and reasoning**

| Decision | Why |
|---|---|
| Prod, staging and dev in separate accounts | A dev mistake can no longer touch customer data |
| `log-archive` account with an org-wide CloudTrail | Logs cannot be tampered with by workload admins |
| SCP: deny disabling CloudTrail and GuardDuty, region lock to 2 Regions | Cuts attack surface; no surprise charges in unused Regions |
| Sandbox OU with a $50/engineer budget | Experiments are safe and cheap |
| Identity Center for all humans | No long-lived IAM users |

**Numbers:** 9 accounts instead of 1. Bill is now split per account, so the team found $1,800/month of forgotten dev resources in the first week. The extra baseline cost (logging, Config, GuardDuty in 9 accounts) was roughly a few hundred dollars per month. A real production mistake that would have deleted a table was blocked because the engineer had no permissions in the prod account.

---

## 🧹 Clean up

A member account with no resources costs nothing, but remove lab clutter anyway.

```bash
# Detach and delete the lab SCP
aws organizations detach-policy --policy-id p-examplepolicy1 --target-id ou-ab12-abcd1234
aws organizations delete-policy --policy-id p-examplepolicy1

# Move the account back, then delete the empty OU
aws organizations move-account --account-id 123456789012 \
    --source-parent-id ou-ab12-abcd1234 --destination-parent-id "$ROOT_ID"
aws organizations delete-organizational-unit --organizational-unit-id ou-ab12-abcd1234

# Close the lab member account (needs the account's own details; takes effect with a post-closure waiting period)
aws organizations close-account --account-id 123456789012
```

Closing is **not instantly reversible**: AWS keeps a post-closure period during which you can reopen it. Read the closing docs first. You do not have to delete the organization; it is free.

---

## ⚠️ Common mistakes

| Mistake | Fix |
|---|---|
| Thinking SCPs grant access | They only limit. You still need IAM allows |
| Locking yourself out with a broad Deny | Always exclude global services; test in a sandbox OU |
| Running workloads in the management account | Keep it for billing and org admin only |
| Using real personal email for each account | Use group mailboxes or plus-addressing under a company domain |
| Confusing the **organization root** with the **root user** | One is the top of the tree, the other is a login |
| Forgetting to verify the management account email | Unverified orgs can have features restricted |
| Not enabling trusted access before using org-wide services | Enable it in the service's settings or via the Organizations console |

---

## ✅ Check yourself

**Beginner**

1. What is an AWS account, in one sentence?
2. What is the difference between the management account and a member account?
3. Do SCPs give users permissions?

**Architect**

4. Why should the management account hold no workloads?
5. You must stop all accounts from using Regions outside the EU, but keep IAM and billing working. How do you design the SCP?

<details>
<summary>Answers</summary>

1. A container for resources that is also a billing unit and a security boundary, identified by a 12-digit ID.
2. The management account created the organization, pays the bills and administers policies. Member accounts hold the workloads and are subject to SCPs.
3. No. SCPs only set the maximum. A principal needs an IAM (or resource) policy allow as well, and no deny in any SCP.
4. SCPs do not apply to it, and compromise of it would give an attacker control of the whole organization. Keep it small and locked down.
5. A Deny with `NotAction` listing global services (IAM, Organizations, STS, billing and similar) and a condition `StringNotEquals` on `aws:RequestedRegion` with your EU Regions. Test on a sandbox OU, then roll out in stages.
</details>

---

## 🎤 Interview questions

<details>
<summary>1. Why use multiple AWS accounts?</summary>

Isolation (security and blast radius), separate quotas, clean cost attribution, different compliance scopes, and simpler guardrails per environment.
</details>

<details>
<summary>2. How does the SCP evaluation work together with IAM?</summary>

A request must be allowed by IAM identity or resource policy **and** by SCPs at every level between the root and the account, and not be explicitly denied anywhere. SCPs filter; they do not grant.
</details>

<details>
<summary>3. What does consolidated billing give you?</summary>

One bill for all accounts, combined usage for volume discounts, and sharing of Savings Plans and Reserved Instances. It is free.
</details>

<details>
<summary>4. How would you give 200 engineers access to 30 accounts safely?</summary>

IAM Identity Center connected to the company identity provider, groups mapped to permission sets, assigned per account or OU. No long-lived IAM users.
</details>

<details>
<summary>5. What is a delegated administrator?</summary>

A member account designated to manage an AWS service (such as GuardDuty or Security Hub) for the whole organization, so you do not need to use the management account.
</details>

<details>
<summary>6. How do you roll out a risky SCP?</summary>

Write it in code, review it, attach it first to a sandbox OU, check CloudTrail for denies, then non-prod, then prod. Keep a break-glass path and a rollback (detach).
</details>

---

## 📚 Official docs

- [What is AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
- [Quotas and service limits for AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_reference_limits.html)
- [What is AWS Billing and Cost Management (consolidated billing)](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-what-is.html)
- [Organizing Your AWS Environment Using Multiple Accounts (whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)

---

## 🔗 Related topics

- Previous: [006 Console, CLI and CloudShell](../006-console-cli-and-cloudshell/README.md)
- Next: [008 Billing and cost basics](../008-billing-and-cost-basics/README.md)
- [016 Permissions boundaries and SCPs](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)
- [017 Identity Center (SSO)](../../02-iam-and-identity/017-identity-center-sso/README.md)
- [019 Cross-account access](../../02-iam-and-identity/019-cross-account-access/README.md)
- [128 Landing zone and multi-account strategy](../../16-architecture-and-migration/128-landing-zone-and-multi-account-strategy/README.md)
