# 005. Setup: Free Account and Free Tier

> How to open a safe AWS account, lock the root user, understand the Free Tier plans (free plan vs paid plan, credits, always-free), and set alerts so practice never surprises you.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (creating an account and setting alerts costs nothing; a payment method or verification may be required)

## 🧠 In plain English (real-world analogy)

Opening an AWS account is like **renting a flat in a big building with a prepaid starter card**.

- The **root user** is the landlord's master key. It opens every door and can cancel the lease. You use it once, then lock it in a safe.
- You then cut **everyday keys** (an admin identity) that open only what you need.
- The **Free Tier** is a welcome card with a little credit and a few always-free perks (a small free allowance of some services). When the card runs out, either the lease ends (free plan) or you start paying normal rates (paid plan).
- **Billing alerts** are the doorbell that rings when the meter starts running faster than you expected.

| Analogy | AWS term |
|---|---|
| The flat | AWS account |
| Master key | Root user (email and password) |
| Everyday key | IAM Identity Center user or IAM role |
| Second lock on the master key | MFA (multi-factor authentication) |
| Welcome card with credit | Free Tier credits |
| Perks that never expire | Always Free offers |
| Meter alarm | AWS Budgets and Free Tier usage alerts |

**Where the analogy breaks:** in a flat the landlord pays for the building. In AWS you can create very expensive things with one command. The Free Tier does not stop you from creating costly resources on the **paid** plan, so the alarms and the clean-up habit are your job.

## 🤔 Why does this exist?

- **Learning needs real hands-on.** Reading is not enough; you must click and type commands.
- **AWS wants you to try before you commit.** A free plan removes the fear of a surprise bill.
- **Accounts need a secure start.** Most account compromises begin with a weak root user or leaked keys. A setup checklist prevents that.
- **Cost control is a skill.** Starting with alerts builds the habit early.

## ⚡ In one minute

- Sign-up needs: an email address, an account name, a password, a phone number and a **payment method** (AWS says you must add a valid payment method to finish the standard sign-up; check the sign-up screen, because AWS has been changing this flow).
- New customers receive **USD $100 in credits** on sign-up and can **earn up to $100 more** by completing activities (so up to $200).
- You choose a **Free plan** or a **Paid plan**.
  - **Free plan:** ends after **6 months** or when credits are used, whichever is first. No charges while on it, and access to some services is limited. After it ends, the account is closed, and AWS keeps your content for **90 days** before permanent deletion, unless you upgrade to Paid within that window.
  - **Paid plan:** full access to all services. You pay normal prices beyond your credits. Account stays open.
- **Always Free** offers (like a monthly allowance for Lambda, DynamoDB, SQS, SNS and others) are separate and continue while the service offers them.
- **First 3 jobs after sign-up:** turn on MFA for root, create a non-root admin identity, create a budget.
- Check the live rules on the AWS Free Tier page before you rely on any number. They changed in 2025 and may change again.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Root user | The original owner identity of the account, tied to the sign-up email. Has unlimited power. |
| MFA | Multi-factor authentication: a second proof (phone app, passkey, security key) besides the password. |
| IAM Identity Center | The recommended way for people to sign in to AWS accounts with single sign-on. See [017-identity-center-sso](../../02-iam-and-identity/017-identity-center-sso/README.md). |
| Free plan | New-account plan with no charges but limited services and a 6-month or credit-based end. |
| Paid plan | Pay-as-you-go plan with full service access; credits apply first. |
| Credits | Prepaid money from AWS that is applied to eligible charges before your payment method is charged. |
| Always Free | Monthly free allowances that do not expire for specific services. |
| Short-term trial | A free usage allowance for a limited time on specific services (available on the paid plan). |
| Billing and Cost Management | The console area for bills, credits, budgets and Cost Explorer. |
| AWS Budgets | Tool to set a spending or usage limit and get alerts. |
| Account ID | Your 12-digit account number. Example in this repo: 123456789012. |
| Account alias | An optional friendly name for the sign-in URL. |
| Sandbox account | An account used only for practice and safe to break. |

## 🟢 Level 1 - Beginner: the basics

### Two sign-up experiences (know the difference)

AWS now has two ways to sign up, as described in the AWS Account Management guide:

| | Sign up for AWS (new) | Sign up for AWS (advanced) |
|---|---|---|
| Login | An existing login you own (an AWS Builder ID based flow) | Root user email and password |
| Structure | A "project" with a managed account and preconfigured defaults | A standard standalone AWS account |
| Region choice | Limited, set from your contact info | Choose any, including opt-in Regions |
| Permissions | Managed for you, less fine-grained control | Full IAM control |
| Good for | Getting started quickly | Learning real AWS account structure, regulated needs, this repo's exercises |

This repo teaches the **standard (advanced) account** because it matches the real world that you will meet at work: root user, IAM, Organizations and so on. Check the sign-up page for what is offered to you today.

### Before you start (checklist)

| Need | Tip |
|---|---|
| A dedicated email | Use a new address you control, not a shared inbox that people can lose. Plus-addressing (`you+aws-lab@example.com`) can give a separate email for a second account if your provider supports it. |
| A strong, unique password | Use a password manager. 8 to 128 characters, mix of character types, not equal to the account name or email. |
| A phone | For identity verification by SMS or call. |
| A payment method | Debit or credit card accepted by your region. Some countries have local rules; India accounts are with AWS India and may involve a one-time code and a small refundable verification charge. |
| An MFA method | An authenticator app, a passkey or a hardware key. |

### Create the account (Console steps)

**Cost:** free to create. Region: you will mostly use `us-east-1`.

1. Open `https://aws.amazon.com/` and choose **Create an AWS Account** (or go to the sign-up page).
2. Enter the root user email and an account name. Verify the email with the code sent.
3. Set a strong password.
4. Choose a plan: **Free plan** (recommended for learning) or **Paid plan** (needed for services the free plan blocks).
5. Enter contact details and accept the customer agreement after reading it.
6. Add billing information and a payment method.
7. Verify your phone number.
8. Choose a Support plan. For learning choose the **Basic (free)** support option if it is offered. Do not buy paid support for practice.
9. Choose **Complete sign up**. Activation can take a few minutes up to 24 hours. You get an email when it is ready.

✅ You should see a confirmation page, then an email, then you can sign in to the Console at `https://console.aws.amazon.com/`.

### Immediately secure the root user (do all four)

1. Sign in as the **root user**. Open the account menu (your name at top right) and choose **Security credentials**.
2. **Assign MFA** to the root user: choose **Assign MFA device** and follow the prompts (authenticator app, passkey or security key). Register more than one MFA method if the console allows it, so a lost phone does not lock you out.
3. Confirm there are **no access keys** for root. Never create root access keys.
4. Sign out. From now on do not use root for daily work.

Root should be used only for a short list of tasks that need it (for example closing the account, changing the support plan, or restoring IAM permissions if you lock yourself out). See [007-accounts-and-organizations](../007-accounts-and-organizations/README.md) for the root rules in detail.

### Create an everyday admin identity

For a single personal learning account, the recommended path is **IAM Identity Center** (single sign-on for people). Console steps in outline (full detail in [017-identity-center-sso](../../02-iam-and-identity/017-identity-center-sso/README.md)):

1. Open **IAM Identity Center** and choose **Enable**. (Choose the Region carefully, because Identity Center lives in one Region. `us-east-1` is fine for practice.)
2. Create a **user** for yourself with your email.
3. Create a **permission set** (for example `AdministratorAccess` for your sandbox, or a narrower one such as `PowerUserAccess`).
4. **Assign** your user and the permission set to your account.
5. Use the **AWS access portal URL** to sign in. Save it.

Alternative for the simplest beginner start: create an IAM user with the console and an `AdministratorAccess` policy plus MFA. This works for learning but AWS recommends Identity Center for people. See [013-users-and-groups](../../02-iam-and-identity/013-users-and-groups/README.md).

### Set a first budget

1. Open the **Billing and Cost Management** console, choose **Budgets**, then **Create budget**.
2. Choose the **Zero spend budget** template (it alerts you as soon as spend goes above the free level) or **Monthly cost budget** with a small amount such as $10.
3. Enter your email for alerts. Create the budget.

✅ You should see the budget listed with status OK.

Budgets are free to monitor. The first two **action-enabled** budgets each month are free; extra action-enabled budgets cost a small daily fee (AWS pricing page says $0.10 per day each). A basic alert-only budget costs nothing.

### First hands-on: verify who you are and what Free Tier says

**Cost:** free. Use CloudShell (see [006-console-cli-and-cloudshell](../006-console-cli-and-cloudshell/README.md)) or a terminal with the CLI configured.

```bash
# Who am I and which account?
aws sts get-caller-identity

# Which Regions will I use? (default Regions are always on)
aws configure set region us-east-1
aws configure list
```

Expected output of the first command (placeholders, yours will differ):

```json
{
    "UserId": "AIDAEXAMPLEEXAMPLE",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/my-admin"
}
```

In the Console, open **Billing and Cost Management** home and look at:

- the **Free Tier** page (credit balance, expiry date, usage against limits),
- **Cost and usage** widgets,
- **Credits** (paid plan accounts).

**What just happened?** `get-caller-identity` is a harmless way to confirm which account and identity your commands will use. It needs no permissions and is the first thing to run when something seems off.

## 🟡 Level 2 - Practitioner: using it for real

### How the Free Tier is built (as of the AWS docs I checked)

| Part | What you get | Notes |
|---|---|---|
| Sign-up credits | USD $100 | For new customers, on either plan |
| Activity credits | Up to USD $100 more | By completing guided activities |
| Always Free | Monthly allowances for specific services | Examples listed in AWS docs include Lambda, DynamoDB, SQS, SNS, CloudWatch, KMS requests, Step Functions, X-Ray, Cognito and others. Limits differ per service. |
| Short-term trials | Limited-time allowances on selected services | Paid plan only |
| Free plan duration | 6 months or until credits run out | Then the account closes; content retained 90 days |
| Credit expiry | Credits expire 12 months after account creation (per AWS FAQ) | Use them or lose them |

Old rules (the classic 12-month free tier with 750 hours of a small EC2 instance) applied to accounts created **before July 15, 2025**, according to AWS announcements. Accounts created later follow the credit-based model above. If you read an older blog that promises "750 hours free for 12 months", check whether it applies to you.

AWS says a person who has had an AWS account before may not be eligible for the free plan or credits.

### Free plan vs paid plan: which one should you choose?

| Situation | Choose | Why |
|---|---|---|
| Pure learning, never want a bill | Free plan | AWS promises no charges while on it |
| You need a blocked service (for example Savings Plans, some marketplace items) | Paid plan | Full access |
| You will join AWS Organizations, set up Control Tower or enrol in a partner program | Paid plan | AWS docs say the free plan **automatically upgrades** to paid in those cases |
| You want to practice [007-accounts-and-organizations](../007-accounts-and-organizations/README.md) | Paid plan (with budgets) | Creating an organization upgrades a free plan account |
| Production workloads | Paid plan | Free plan is not for production |

Important: **upgrade is one-way.** You cannot go back to the free plan from paid. Upgrading is done at the Billing console's **Upgrade plan** page.

### Tracking usage and credits

| Where | What it shows |
|---|---|
| Billing console home | Credit balance, expiry, days remaining (free plan) |
| Billing console, Free Tier page | Usage against always-free and trial limits |
| Free Tier usage alerts (email) | Sent at 85% of a Free Tier limit by default for individual accounts |
| Billing preferences | Turn alerts on or off; set the alert email |
| Free Tier API | Programmatic access (tracking costs nothing) |

The Free Tier API has an AWS CLI namespace; run `aws freetier help` in your terminal to see the available subcommands in your CLI version before using any.

For the management account of an AWS Organization, Free Tier alerts are not turned on automatically; opt in under **Billing preferences, Alert preferences**.

### Scenario 1: a safe week-one routine

| Day | Do | Result |
|---|---|---|
| 1 | Create account, MFA on root, Identity Center admin, $10 budget | Safe base |
| 2 | Run the read-only commands in this repo | Learn CLI |
| 3 | Create one small resource per topic (S3 bucket, a t-class instance for 1 hour) | Real practice |
| 3 | Run the clean-up commands in the same sitting | Nothing left running |
| 7 | Check **Billing, Bills** and **Free Tier** page | Habit of looking |

### Scenario 2: understanding a surprise charge

You get an email: "You have exceeded 85% of your Free Tier usage for Amazon EC2." Investigate:

1. Billing console, **Free Tier** page: which usage type is high?
2. Open the service (EC2) in **every Region** you used. Resources hide in other Regions. The Console's **Tag Editor** or each Region's EC2 page helps. In the CLI:

```bash
for r in $(aws ec2 describe-regions --query "Regions[].RegionName" --output text); do
  echo "== $r"
  aws ec2 describe-instances --region "$r" \
    --query "Reservations[].Instances[?State.Name!='terminated'].[InstanceId,InstanceType,State.Name]" \
    --output text
done
```

3. Stop or terminate what you do not need (see Clean up).
4. Look for the usual silent costs: **public IPv4 addresses** (charged hourly, including ones you do not use), **NAT gateways** (hourly plus per GB), **load balancers**, **unattached EBS volumes** and **snapshots**, **Elastic IPs not attached**, **RDS instances** that are stopped but billed for storage.

### Scenario 3: separate learning from real work

Do not run a client's production in your personal learning account. Create a second account later under an organization. The reasoning: blast radius, billing clarity and clean closure. See [007-accounts-and-organizations](../007-accounts-and-organizations/README.md).

### Secure the account: the Level 2 checklist

| Item | Action |
|---|---|
| Root | MFA on, no access keys, email is a mailbox you control |
| People | Identity Center, MFA on each user |
| Programs | Roles, not long-lived keys. See [018-access-keys-and-best-practices](../../02-iam-and-identity/018-access-keys-and-best-practices/README.md) |
| Alerts | Budget, Free Tier alerts, billing contact email |
| Contacts | Fill the **alternate contacts** (billing, operations, security) in Account settings |
| Logging | CloudTrail event history is on by default (90 days). See [092-cloudtrail](../../10-observability/092-cloudtrail/README.md) |

### Troubleshooting sign-up and access

| Problem | Likely cause | Fix |
|---|---|---|
| Card declined during sign-up | Card does not support online or international payments, or the bank blocks the verification charge | Call your bank, try another card |
| Verification call or SMS never arrives | Wrong number, carrier filter | Retry, try call vs SMS, check country code |
| Account stuck "being activated" | Normal for a short time, up to 24 hours | Wait, check spam for the email, contact AWS Support if longer |
| "You are not authorized to perform this action" | Using a user without the right policy | Check permission set or policy |
| Locked out after MFA phone loss | No backup MFA | Use the account recovery process on the sign-in page; register two MFA devices in future |
| Cannot find a service | Free plan limits access to a subset of services | Upgrade to paid plan if you really need it |
| Free plan account closed | 6 months passed or credits used | Upgrade within 90 days to recover content |

## 🔴 Level 3 - Architect: designing with it

### Account strategy at the very start

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| One personal account for everything | Simple | No isolation, a mistake can touch everything, cannot practice Organizations | First week of learning only |
| One sandbox account plus a second for real work | Clean separation | Two bills to watch | Individuals and freelancers |
| Organization with management account plus workload accounts | Industry norm, guardrails with SCPs | Upgrades free plan, more setup | Teams, companies, serious labs |
| Landing zone via Control Tower | Pre-built best practice | Opinionated, costs for some enabled services | Companies that want a fast, governed start. See [128-landing-zone-and-multi-account-strategy](../../16-architecture-and-migration/128-landing-zone-and-multi-account-strategy/README.md) |

Rule: **the management account of an organization runs no workloads.** It holds billing and governance only.

### Cost governance from day one

- Put a **budget with email and chat alerts** on every account, including sandboxes.
- Use **budget actions** (in Budgets) to attach a restrictive policy or stop instances when a threshold is crossed. Remember that the first two action-enabled budgets per month are free (per the Budgets pricing page).
- Tag by `owner`, `environment`, `ttl` (time to live), and have a nightly job delete resources whose `ttl` has passed.
- Use **AWS Cost Anomaly Detection** for unusual spend. See [105-budgets-and-alerts](../../12-cost-management/105-budgets-and-alerts/README.md).
- Use a **hard cap** only where AWS offers one. Note that classic budgets alert, they do not block. A spend-limit feature appears in the new-style sign-up experience for the paid plan; verify the current docs.

### Security architecture of the first account

| Layer | Control | Why |
|---|---|---|
| Identity | Root locked; Identity Center for humans; roles for workloads | Removes long-lived secrets |
| Detection | CloudTrail on, GuardDuty on (free trial then charged) | Catch misuse early |
| Prevention | SCPs once an organization exists; deny leaving approved Regions | Limits blast radius |
| Recovery | Alternate security contact; separate log archive account | You can investigate after an incident |
| Region hygiene | Disable unused opt-in Regions (they are off by default) | Smaller attack surface |

Common real-world attack: leaked access keys on a public repository lead to crypto-mining instances in many Regions within minutes. Defenses: no long-lived keys, MFA, budgets, GuardDuty and an SCP that restricts Regions and expensive instance families.

### Quotas and limits that bite new accounts

- New accounts often have **lower quotas** for EC2 vCPUs and similar. A first big GPU instance may fail until you request an increase. See [010-service-quotas-and-limits](../010-service-quotas-and-limits/README.md).
- The free plan blocks services that could burn credits quickly. If a Console page says the service is not available on your plan, that is the reason.
- Credits apply to eligible usage. Some purchases (for example Marketplace software or upfront reservations) may not be covered. Read the credit terms.

### Free Tier is not an architecture

Do not design a system around free allowances. They exist for learning and tiny workloads. For real workloads model the bill with the AWS Pricing Calculator and treat the Free Tier as a rounding error. See [008-billing-and-cost-basics](../008-billing-and-cost-basics/README.md).

### Alternatives and equivalents

| Offer | AWS | Google Cloud | Azure |
|---|---|---|---|
| Starter credit | Up to $200 in credits (new accounts) | Credit for new customers (check current offer) | Credit for new customers (check current offer) |
| Perpetual free tier | Always Free allowances | Always-free products | Always-free services |
| Identity for people | IAM Identity Center | Cloud Identity / Workforce Identity | Microsoft Entra ID |
| Cost alerts | Budgets | Budgets and alerts | Cost Management budgets |
| Account container | Account | Project | Subscription |

### Anti-patterns

| Anti-pattern | Why it hurts | Better |
|---|---|---|
| Using the root user daily | Unlimited power, no least privilege | Identity Center admin |
| Root access keys | Cannot be limited, high impact if leaked | Delete them, never create |
| No MFA | Password theft means full compromise | MFA everywhere, phishing-resistant for admins |
| Committing keys to Git | Bots scan public repos within minutes | Roles, SSO, secret scanning |
| Practicing without a budget | Surprise bills | Budget on day one |
| Leaving resources running "to finish later" | Hourly charges | Clean up in the same session |
| Learning in the production account | Risk to real systems | Separate sandbox account |
| Trusting an old blog's free-tier rules | Rules changed in 2025 | Read the current AWS Free Tier page |

## 🌍 Real-world example

**Story:** Maya, a junior developer, wants to learn AWS for a new job and has a $0 budget.

**Plan and reasoning**

1. She signs up with a dedicated email and chooses the **Free plan**: no surprise bill while learning. Credits: $100 from sign-up, plus she completes a few guided activities to earn extra credit (reaching up to $200 in total).
2. She turns on **MFA on root** with an authenticator app **and** a passkey as a backup, then signs out of root.
3. She enables **IAM Identity Center**, creates herself an admin user and uses the access portal to sign in.
4. She creates a **zero-spend budget** plus a $10 monthly budget with email alerts.
5. She follows the repo topics, doing each hands-on in `us-east-1` and running the clean-up section in the same sitting.

```mermaid
flowchart LR
    S["Sign up: Free plan"] --> M["MFA on root"]
    M --> I["Identity Center admin"]
    I --> B["Budgets and alerts"]
    B --> L["Learn: build then clean up"]
    L --> C{"Month 5: needs a blocked service<br/>or wants Organizations?"}
    C -->|Yes| U["Upgrade to Paid plan"]
    C -->|No| E["Plan ends at 6 months or when credits run out"]
    E --> U2["Upgrade within 90 days to keep data"]
```

**Outcome (illustrative):** by month 4 she has used a little over half her credits, has never been charged, and has a clear picture of what services cost. In month 5 she wants to practice multi-account setup, so she upgrades to the paid plan on purpose (AWS says joining Organizations upgrades the account anyway), keeps her budget, and her remaining credits still apply.

## 🧹 Clean up

Creating the account and a budget costs nothing. Keep them. For anything you created while practicing:

1. Delete budgets you do not want (Budgets console, select, **Delete**). A basic alert budget is free so it is fine to keep.
2. Terminate test EC2 instances, release unattached Elastic IPs, delete unattached volumes and old snapshots, delete NAT gateways and load balancers. Each service topic has exact commands. Example:

```bash
# List running instances in us-east-1
aws ec2 describe-instances --region us-east-1 \
  --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].InstanceId" --output text
```

3. **If you want to close the account entirely:** sign in as the root user, open the Account page and choose **Close account**. After closing, AWS keeps the account for a period in a suspended state (check the current guidance on closing and reopening an account). Delete or export what you need first. Closing does not remove the need to check for leftover charges.

## ⚠️ Common mistakes

- Skipping MFA on the root user.
- Creating root access keys.
- Using the root user as the daily login.
- Assuming "free tier" means "cannot be charged" on the paid plan. It does not; only the free plan blocks charges.
- Joining Organizations or Control Tower and not realizing it upgrades a free plan to paid.
- Forgetting resources in other Regions.
- Leaving a NAT gateway, load balancer or public IPv4 address running.
- Not setting a budget, or setting it to an email nobody reads.
- Reading old "12 months free, 750 hours" advice that may not apply to new accounts.
- Using a shared email that a colleague can lose, so nobody can recover the account.

## ✅ Check yourself

**Beginner**

1. Name the first three security steps after you create an AWS account.
2. What is the difference between the Free plan and the Paid plan?
3. What does "Always Free" mean?

**Architect**

4. A new company asks whether to start on the free plan or the paid plan and how to structure accounts. What do you recommend and why?
5. An engineer's access key was leaked and instances appear in 10 Regions. What do you do in the first hour, and what controls would have prevented it?

<details><summary>Answers</summary>

1. Turn on MFA for the root user (and delete or never create root keys), create a non-root admin identity (Identity Center preferred), set a budget with alerts.
2. Free plan: up to 6 months or until credits are used, no charges, limited services, account closes at the end unless upgraded (content kept for 90 days). Paid plan: all services, pay-as-you-go after credits, no automatic closure, can use short-term trials.
3. Specific services keep a monthly free allowance that does not expire (for example certain Lambda, DynamoDB or SQS usage). Limits differ per service and can change.
4. Paid plan, because production needs all services and the free plan auto-upgrades with Organizations or Control Tower anyway. Use a management account with no workloads, separate accounts for prod, non-prod, security and logging, Identity Center, SCPs, budgets per account. See 007 and 128.
5. Deactivate and delete the key, revoke active sessions (attach a deny policy with a token-issue-time condition), terminate rogue instances in all Regions, check CloudTrail for what else the key did, rotate anything the key could read, open an AWS Support case, notify security. Prevention: no long-lived keys (use roles and SSO), MFA, secret scanning, an SCP limiting Regions and instance types, GuardDuty and budget alerts.

</details>

## 🎤 Interview questions

<details><summary>1. What do you do immediately after creating an AWS account?</summary>

Protect root with a strong unique password and MFA, ensure no root access keys exist, enable IAM Identity Center (or at minimum an IAM admin with MFA), fill alternate contacts, enable billing alerts and a budget, and turn on CloudTrail and optionally GuardDuty.

</details>

<details><summary>2. When should you use the root user?</summary>

Only for tasks that require it, such as closing the account, changing the account root email or support plan, restoring IAM access when locked out, or certain billing settings. Everything else uses non-root identities.

</details>

<details><summary>3. How does the current AWS Free Tier work for new customers?</summary>

New accounts get $100 sign-up credit and can earn up to $100 more, on a free plan (6 months or until credits are used, limited services, no charges) or a paid plan (all services, charged beyond credits). Always Free allowances apply to specific services. Always check the live Free Tier page.

</details>

<details><summary>4. How would you prevent a runaway bill in a sandbox account?</summary>

Budgets with alerts and actions, Free Tier alerts, an SCP restricting Regions and expensive services, tag-based automatic cleanup, no long-lived keys, and a habit of cleaning up. Consider a dedicated sandbox account that can be closed.

</details>

<details><summary>5. Why use IAM Identity Center rather than IAM users for people?</summary>

It gives single sign-on across accounts, short-lived credentials, central user management, permission sets, and easy MFA. IAM users have long-lived passwords and keys that are harder to manage at scale.

</details>

<details><summary>6. What silent costs surprise beginners?</summary>

Public IPv4 addresses, NAT gateways, load balancers, unattached EBS volumes and snapshots, data transfer out, idle RDS instances, and resources forgotten in other Regions.

</details>

## 📚 Official docs

- [AWS Free Tier plans (Billing user guide)](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html)
- [Tracking your AWS Free Tier usage](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/tracking-free-tier-usage.html)
- [Sign up for AWS (advanced), Account Management guide](https://docs.aws.amazon.com/accounts/latest/reference/getting-started.html)
- [Compare sign-up options](https://docs.aws.amazon.com/accounts/latest/reference/sign-up-for-aws.html)
- [AWS Budgets pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/)
- [AWS Free Tier page](https://aws.amazon.com/free/)

## 🔗 Related topics

- Previous: [004-global-infrastructure-regions-and-azs](../004-global-infrastructure-regions-and-azs/README.md)
- Next: [006-console-cli-and-cloudshell](../006-console-cli-and-cloudshell/README.md)
- Related: [007-accounts-and-organizations](../007-accounts-and-organizations/README.md), [008-billing-and-cost-basics](../008-billing-and-cost-basics/README.md), [017-identity-center-sso](../../02-iam-and-identity/017-identity-center-sso/README.md), [105-budgets-and-alerts](../../12-cost-management/105-budgets-and-alerts/README.md)
