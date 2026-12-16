# 105. Budgets and Alerts

> AWS Budgets lets you set a spending or usage limit and get alerts (or automatic actions) when you are close to it. It is your first line of defence against a surprise bill.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~40 min | **Cost to practice:** Free (budgets without actions are free; the first two action-enabled budgets are free, check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Think of **a monthly spending allowance for your phone data plan**.

- You decide: "I will use at most 10 GB." Your phone warns you at **80%**, again at **100%**, and your carrier may even **slow your speed** after that.
- Even better, your phone can **predict**: "At this pace you will hit 10 GB on the 18th." That is a **forecast alert**, and it arrives before you overspend.

| Phone plan | AWS Budgets |
|---|---|
| Monthly allowance | **Budget amount** |
| "You've used 80%" text | **Actual** alert threshold |
| "At this pace you'll run out" text | **Forecasted** alert threshold |
| Carrier slows your speed | **Budget action** (apply policy, stop instances) |
| Family plan, per-person limits | Budgets per **account, tag or service** |

> 💡 **Where the analogy breaks:** a phone plan can hard-stop data. **An AWS budget does NOT stop spending by itself.** It alerts, and it can trigger actions you configured, but billing data arrives with a delay (up to about 8-24 hours), so you can overshoot before the alert arrives.

---

## 🤔 Why does this exist?

- **Cloud spend is elastic.** A leaked key, an infinite loop or a forgotten cluster can cost thousands in days.
- **Bills arrive after the fact.** You want a warning **during** the month, not on the invoice.
- **Teams need their own limits.** Each project or account should know its allowance.
- **Commitments need monitoring.** If you bought Savings Plans or Reserved Instances, you must check they are actually used.
- **Beginners need a safety net.** Setting a small budget is the first thing every new account should do.

---

## ⚡ In one minute

- **AWS Budgets** tracks **cost, usage, Savings Plans coverage/utilization, and Reserved Instance coverage/utilization** against targets.
- **Alerts** go to **email, Amazon SNS, or AWS Chatbot** (Slack, Teams) at thresholds on **actual** or **forecasted** spend.
- **Budget actions** can **apply an IAM policy or SCP, or stop EC2/RDS instances** when a threshold is reached (automatic or after approval).
- Budgets can be **filtered** by service, account, Region, tag, usage type, and more.
- Budgets are **monitoring tools, not hard caps**. Data lags.
- **Pricing:** budgets without actions are free; action-enabled budgets are free for the first two, then a small daily fee each.
- Related alert tools: **Cost Anomaly Detection** (unusual spend), **Free Tier usage alerts**, and the older **CloudWatch billing alarm**.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Budget** | A target amount (cost or usage) for a time period, with optional filters |
| **Period** | Daily, monthly, quarterly or annually |
| **Fixed / planned / auto-adjusting budget** | A single amount / amounts that vary by month / a target based on past spend that moves automatically |
| **Threshold** | The point that triggers an alert, as a percent of budget or an absolute amount |
| **Actual vs forecasted** | Spend so far vs predicted spend by period end |
| **Notification** | The alert sent when a threshold is crossed |
| **Subscriber** | Who receives it: email address or SNS topic |
| **Budget action** | An automatic response (IAM policy, SCP, stop instances) |
| **Execution role** | The IAM role Budgets assumes to perform the action |
| **Cost filter** | Narrows what the budget counts (service, tag...) |
| **Cost type** | Which charges count: tax, support, credits, refunds, upfront, discounts |
| **Utilization / coverage** | How much of your commitment is used / how much of your usage is covered |
| **AWS Chatbot** | A service that posts AWS notifications into Slack or Microsoft Teams |
| **Management account** | The Organization payer account |

---

## 🟢 Level 1 - Beginner: the basics

### How budgets work (theory)

Billing produces usage and cost data several times a day. Budgets compares the data against your budget and evaluates your **thresholds**. When one is crossed (for the first time in the period), it sends the notification and, if configured, triggers the action.

```mermaid
flowchart LR
    BILL["Billing data<br/>(updated up to ~3x a day)"] --> BUD["AWS Budgets<br/>compare to thresholds"]
    BUD -->|"80% actual"| E["Email"]
    BUD -->|"100% forecasted"| SNS["SNS topic"]
    SNS --> CB["Chatbot: Slack"]
    SNS --> L["Lambda: custom response"]
    BUD -->|"100% actual"| ACT["Action: apply deny policy<br/>or stop instances"]
```

Important facts:
- Budgets are checked **a few times per day** (data updates up to about three times a day, so an alert can arrive hours after the cause).
- A threshold notifies **once** when crossed per period (it re-arms when the new period starts).
- **Forecasted** alerts need a few weeks of history (roughly 5 weeks of usage) before the forecast is available.

### The three budget types you will use first

| Type | Question it answers | Example |
|---|---|---|
| **Cost budget** | "Will I spend more than $X?" | $20 per month for the whole account |
| **Usage budget** | "Will I use more than N units?" | 750 hours of EC2 per month, 100 GB of S3 |
| **Savings Plans / RI budget** | "Am I using what I paid for?" | Alert if Savings Plans utilization falls below 95% |

### First hands-on: a monthly cost budget with email alerts

**Cost:** free. **Region:** Budgets is a global service (console is under Billing and Cost Management; CLI calls use `us-east-1`).

**Console steps**
1. Open **Billing and Cost Management**, then **Budgets**, then **Create budget**.
2. Choose **Use a template (simplified)** and then **Monthly cost budget** (or **Customize (advanced)** for more control).
3. Budget name `monthly-cap`, amount **$20**, your email address. **Create budget**.
4. Open the budget and look at **Alert thresholds**. The template adds alerts like 85% actual, 100% actual and 100% forecasted.

**CLI**
```bash
cat > budget.json <<'EOF'
{
  "BudgetName": "monthly-cap",
  "BudgetLimit": { "Amount": "20", "Unit": "USD" },
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST"
}
EOF

cat > notifications.json <<'EOF'
[
  {
    "Notification": {
      "NotificationType": "ACTUAL",
      "ComparisonOperator": "GREATER_THAN",
      "Threshold": 80,
      "ThresholdType": "PERCENTAGE"
    },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "me@example.com" } ]
  },
  {
    "Notification": {
      "NotificationType": "FORECASTED",
      "ComparisonOperator": "GREATER_THAN",
      "Threshold": 100,
      "ThresholdType": "PERCENTAGE"
    },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "me@example.com" } ]
  }
]
EOF

aws budgets create-budget \
  --account-id 123456789012 \
  --budget file://budget.json \
  --notifications-with-subscribers file://notifications.json \
  --region us-east-1

aws budgets describe-budgets --account-id 123456789012 --region us-east-1
```

✅ **You should see:** `describe-budgets` lists `monthly-cap` with `CalculatedSpend` showing `ActualSpend` and a `ForecastedSpend` (forecast may be missing in a brand-new account). Email subscribers get a confirmation-less direct email when a threshold is crossed.

**What just happened?** You gave billing a target of $20 and two tripwires: one at 80% of actual spend ($16), one if the **predicted** month-end spend goes above $20. The forecast alert is the early warning; the actual alert is the "you are already there" warning.

### Also set these on day one

| Tool | What it does | Where |
|---|---|---|
| **Free Tier usage alerts** | Email when you approach free-tier limits (and, for new credit-based plans, when credits run low; see [Setup Free Account and Free Tier](../../01-aws-fundamentals/005-setup-free-account-and-free-tier/README.md)) | Billing preferences |
| **Cost Anomaly Detection** | ML alert on unusual spend | [Cost Explorer and CUR](../104-cost-explorer-and-cur/README.md) |
| **Billing alarm (legacy)** | CloudWatch alarm on `EstimatedCharges` metric (us-east-1 only, needs "Receive billing alerts" enabled) | CloudWatch; Budgets is more flexible |

---

## 🟡 Level 2 - Practitioner: using it for real

### Filters and cost types

A budget counts what you tell it to:

| Setting | Example |
|---|---|
| **Filter by service** | Only Amazon EC2 |
| **Filter by linked account** | Only the `dev` account |
| **Filter by tag** | `team=payments` (tag must be an activated cost allocation tag) |
| **Filter by Region, usage type, instance type** | us-east-1 only |
| **Cost types** | Include or exclude tax, support, credits, refunds, upfront RI fees, other subscription costs; choose **unblended** or **amortized** or **net** |

Decide about **credits**: if your free credits are applied, the budget (when it excludes credits) can show a high number even though you pay $0. Pick the view that matches your goal: "what is the real money I pay?" (include credits and discounts) or "what is my gross usage?" (exclude credits).

### Planned and auto-adjusting budgets

| Budget | How | Use when |
|---|---|---|
| **Fixed** | Same amount every period | Stable workloads |
| **Planned** | Different amount per month (you enter 12 values) | Seasonal business, planned ramp-ups |
| **Auto-adjusting** | Amount = baseline derived from your past spend (for example last 6 months) with an optional growth margin | You want "alert if I exceed my own normal" |

### Budget actions (automatic response)

An **action** runs when a threshold is crossed. Three kinds:

| Action | What it does | Example |
|---|---|---|
| **Apply an IAM policy** | Attaches a policy to users, groups or roles | Attach `DenyEC2Launch` to the `developers` group |
| **Apply a Service Control Policy (SCP)** | Attaches an SCP to an OU or account (management account only) | Deny creating new expensive resources in the sandbox OU |
| **Target running instances** | Stops specific **EC2** or **RDS** instances (by IDs, in a Region) | Stop dev instances at 100% |

Each action has:
- **Threshold** (when it fires),
- **Execution role** (IAM role that Budgets assumes; trust policy allows `budgets.amazonaws.com`),
- **Approval mode:** automatic or manual approval (a person confirms in the console),
- **Reverse** option: you can **reset** the action to undo it (detach policy, start instances).

Example deny policy to attach (blocks launching new compute, does not touch what already runs):
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": ["ec2:RunInstances", "ec2:StartInstances", "rds:CreateDBInstance", "rds:StartDBInstance"],
    "Resource": "*"
  }]
}
```
This is **soft containment**: it stops new spend sources, but running instances keep running (and keep billing). Combine with the stop-instances action for dev environments.

Create an action by CLI (sketch; verify field names with `aws budgets create-budget-action help`):
```bash
aws budgets create-budget-action \
  --account-id 123456789012 --budget-name monthly-cap \
  --notification-type ACTUAL \
  --action-type APPLY_IAM_POLICY \
  --action-threshold ActionThresholdValue=100,ActionThresholdType=PERCENTAGE \
  --definition 'IamActionDefinition={PolicyArn=arn:aws:iam::123456789012:policy/DenyEC2Launch,Groups=[developers]}' \
  --execution-role-arn arn:aws:iam::123456789012:role/BudgetsActionRole \
  --approval-model AUTOMATIC \
  --subscribers SubscriptionType=EMAIL,Address=me@example.com \
  --region us-east-1
```

### Three realistic scenarios

**Scenario 1: new learner's account safety net.** Budget $10 per month, alerts at 50% actual, 80% actual, 100% forecasted to email. The forecast alert often fires first, giving days of warning.

**Scenario 2: per-team budgets in an Organization.** In the management account create one budget per team using the `team` tag filter, subscribed to the team's SNS topic, which feeds Slack through AWS Chatbot. Each team sees its own burn; finance gets a summary budget for the whole bill.

**Scenario 3: protect Savings Plans value.** Savings Plans **utilization budget** with threshold 95%: if utilization drops (workload moved or shrunk), you get alerted while you can still fix it. Add a **coverage budget** at 70% to see unpurchased opportunity. See [Savings Plans and Reserved Instances](../106-savings-plans-and-reserved-instances/README.md).

### SNS and Chatbot setup

To send to **SNS**, the topic needs a policy allowing `budgets.amazonaws.com` to publish:
```json
{
  "Sid": "AWSBudgetsSNSPublishingPermissions",
  "Effect": "Allow",
  "Principal": { "Service": "budgets.amazonaws.com" },
  "Action": "SNS:Publish",
  "Resource": "arn:aws:sns:us-east-1:123456789012:budget-alerts"
}
```
Then add the topic ARN as an SNS subscriber in the notification. Connect **AWS Chatbot** to that topic for Slack or Teams. For custom logic, subscribe a Lambda function to the topic (for example create a ticket or page someone). See [SNS](../../07-serverless-event-driven/076-sns/README.md).

### Pricing model

- **Budgets without actions:** free, no matter how many (within the quota).
- **Action-enabled budgets:** the first two are free each month; after that about **$0.10 per action-enabled budget per day** (regardless of how many actions per budget). Check the pricing page.
- **SNS, Chatbot, Lambda** triggered by alerts have their own (tiny) pricing.
- No charge for the data itself. **CloudWatch billing alarms** are cheap but you pay standard alarm pricing after the free allowance.

### Monitoring the budgets themselves

- A budget's **health status** and **Last updated** time show data freshness.
- Use **EventBridge**? Budgets notifications go to SNS and email; for event-driven flows put SNS in front of Lambda.
- Review budgets after changes: new accounts, new services, new commitments.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No email arrived | Address typo, spam folder, SNS subscription unconfirmed, or the threshold was not crossed | Check the budget page; confirm SNS subscription; check the filters |
| SNS notification not delivered | SNS topic policy lacks Budgets publish permission | Add the policy shown above |
| Forecast alert never fires | Not enough history (new account) | Use actual-spend alerts until you have about 5 weeks of data |
| Budget shows $0 | Filter too narrow, tag not activated as cost allocation tag, or credits excluded | Remove the filter and re-add; activate tag key |
| Action did not run | Execution role missing trust or permissions, or action stuck "Pending approval" | Fix role trust (`budgets.amazonaws.com`); approve in console |
| Action ran but spend continues | Policy only blocks new launches; running resources keep costing | Add stop-instance action; clean up |
| "Budget already exists" | Names are unique per account | Pick another name |
| Alert came too late | Billing data lags | Lower thresholds; use forecast alerts and Anomaly Detection |
| Cannot create actions in a member account for an SCP | SCP actions only work from the management account | Create them there |

---

## 🔴 Level 3 - Architect: designing with it

### A layered cost-guardrail design

```mermaid
flowchart TB
    L1["Layer 1: Preventive<br/>SCPs, tag policies, Service Quotas, approved instance types"]
    L2["Layer 2: Detective<br/>Budgets (actual + forecast), Anomaly Detection"]
    L3["Layer 3: Responsive<br/>Budget actions, SNS to Lambda, on-call"]
    L4["Layer 4: Review<br/>Monthly FinOps review, Cost Explorer, CUR"]
    L1 --> L2 --> L3 --> L4
```

Budgets belong to layers 2 and 3. They work best with preventive guardrails (do not allow GPU instances in the sandbox at all) and regular human review.

### Design options

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **One account-wide budget** | Trivial | No attribution, alerts too late | Personal or learning accounts |
| **Budget per account** | Clear ownership, simple | Many budgets to manage | Account-per-team or per-environment |
| **Budget per tag or cost category** | Works inside shared accounts | Depends on tagging quality | Shared accounts with good tags |
| **Budget per service** | Catches service-specific runaway (for example NAT, data transfer) | More noise | Known cost hotspots |
| **Budget actions (policy / stop)** | Automatic containment | Risk of breaking workloads | Sandboxes, dev, training accounts |
| **Anomaly Detection** | Learns normal, no thresholds to tune | Alert only | Production |
| **Custom guard via Lambda on SNS** | Any response (quarantine, ticket, scale down) | You build and test it | Complex policies |
| **Hard cap by closing the account / deleting resources** | Absolute | Data loss, dangerous | Only for disposable training accounts, with explicit consent |

### Provisioning at scale

- Create budgets with **infrastructure as code** (CloudFormation `AWS::Budgets::Budget`, Terraform `aws_budgets_budget`) as part of your **account vending** process, so every new account is born with a budget, an SNS topic and a Chatbot channel.
- Use **StackSets** to deploy the SNS topic policy and execution role to all accounts.
- Standardise naming: `<team>-<env>-monthly`.
- Default budget for new sandbox accounts: low (for example $50) with automatic IAM policy action at 100%.

### Security and IAM

- **Who can create or edit budgets:** `budgets:*` actions. Restrict `budgets:ModifyBudget` and `DeleteBudget` so engineers cannot silence their own alerts; allow `ViewBudget` widely for transparency.
- **Execution role for actions:** least privilege. For IAM-policy actions it needs `iam:AttachUserPolicy`, `iam:DetachUserPolicy` (and group/role equivalents) limited to the **specific policy ARN** via a condition; for instance stop actions `ec2:StopInstances`, `rds:StopDBInstance` and `ssm:StartAutomationExecution` style permissions as documented. Trust policy principal: `budgets.amazonaws.com`.
- **Attacker-minded view:** an attacker with admin can delete budgets or detach actions; protect with SCPs and alert on `DeleteBudget` through CloudTrail ([CloudTrail](../../10-observability/092-cloudtrail/README.md)).
- **SNS topics** should be encrypted and have restrictive policies; do not leak amounts publicly.
- Billing access for IAM users must be enabled at the account level (root setting) and by permissions.

### HA, DR and SLA

- Budgets is a managed global-ish service; there is no HA design for you. The risk is **data delay** and **missed notifications**, not downtime.
- Reliability tips: send alerts to **two channels** (email plus SNS to chat), to a **group mailbox**, not a single person. Test the path (lower a threshold temporarily).
- Keep budget definitions in Git so they can be recreated.
- For DR of the alerting chain, remember SNS is Regional; the topic lives in the Region you choose (us-east-1 is typical).

### Limits and quotas (check current values in the Budgets docs)

| Item | Note |
|---|---|
| Budgets per account | Thousands allowed (default limit is high; check) |
| Notifications per budget | Up to 10 |
| Subscribers per notification | Up to 10 (email and SNS combined) |
| Actions per budget | Up to 10 |
| Data refresh | Up to about 3 times per day |
| Forecast | Needs enough usage history |
| Actions on SCP | Management account only |

### Cost levers

- Use plain notification budgets where possible (free); keep **action-enabled budgets** for sandboxes and critical guardrails (beyond two, a small per-day fee each; in a large estate use a few well-chosen ones or filters).
- Put the real savings into **right-sizing, scheduling and commitments**; Budgets itself only tells you the truth. See [Cost Optimization and Compute Optimizer](../107-cost-optimization-and-compute-optimizer/README.md).
- A cheap and effective pattern: schedule dev environments off outside working hours; the budget never trips.

### When NOT to rely on Budgets

- If you need a **hard stop** within minutes: billing data lags, so a runaway job can overspend before the action fires. Use preventive controls (Service Quotas, SCPs, restricted IAM, instance limits) and automatic resource limits (for example Lambda reserved concurrency, ASG max size).
- For real-time spike detection of a particular resource, use **CloudWatch metrics and alarms** on the resource.
- Budgets do not understand **business** value; a rising bill may be healthy growth. Track unit costs.

### Alternatives and equivalents

| Cloud | Equivalent |
|---|---|
| **Google Cloud** | Cloud Billing budgets and alerts (with Pub/Sub for programmatic responses, which can disable billing on a project) |
| **Azure** | Azure Cost Management budgets with action groups |
| **Neutral** | FinOps platforms, custom Lambda or Cloud Function guards, Kubecost for clusters |

### Anti-patterns

- A single budget for everything with a single email owner.
- **No forecast alert**, only actual (you hear after the money is gone).
- Alerts that go to a shared inbox nobody reads.
- Using **automatic stop** actions on production.
- Assuming a budget will **cap** your bill.
- Budget excludes credits and nobody remembers why it "shows $900" when the real bill is $0.
- Creating budgets by hand in 80 accounts (drift).
- No test of the alert path until the real incident.

---

## 🌍 Real-world example

**Story:** a company ran a training programme with 60 sandbox accounts under one OU. A learner left a GPU instance and a NAT gateway running over a long weekend; the account burned about $430 before anyone noticed. The programme owner wanted a guardrail without blocking learning.

**Design:**
1. **Account vending** (CloudFormation StackSet) creates in each new account: an SNS topic `budget-alerts`, an execution role, and a budget `sandbox-monthly` of **$50**.
2. Alerts: 50% actual (email learner), 80% actual (email learner and instructor), **100% forecasted** (email plus Chatbot channel).
3. **Action at 100% actual (automatic):** attach an IAM policy that denies launching EC2, RDS, EKS and NAT creation to the learner role. Another action stops tagged EC2 instances.
4. An **SCP** limits instance types to small ones and blocks unused Regions (preventive).
5. Weekly **Anomaly Detection** summary for the whole OU.

```mermaid
flowchart LR
    ACC["60 sandbox accounts<br/>$50 budget each"] --> B["AWS Budgets"]
    B -->|"80% actual"| M["Email learner + instructor"]
    B -->|"100% forecast"| CH["SNS -> Chatbot channel"]
    B -->|"100% actual"| A["Action: deny launches + stop instances"]
    SCP["SCP: small types only, allowed Regions"] -.-> ACC
```

**Result:** over the next cohort the maximum overspend in any account was about $62, and the forecast alert often fired in the first week with time to react. Total spend per learner dropped from about $85 to about $30. Reasoning: preventive limits reduce the damage possible, forecasts give early warning, and actions contain the rest, all for free or near-free tooling.

---

## 🧹 Clean up

Budgets cost nothing unless you have more than two action-enabled budgets, but remove test items:
```bash
aws budgets delete-budget-action --account-id 123456789012 --budget-name monthly-cap --action-id <action-id> --region us-east-1
aws budgets delete-budget --account-id 123456789012 --budget-name monthly-cap --region us-east-1
aws sns delete-topic --topic-arn arn:aws:sns:us-east-1:123456789012:budget-alerts --region us-east-1
rm budget.json notifications.json
```
Keep one real safety-net budget on your own account: it is free.

---

## ⚠️ Common mistakes

1. Believing a budget **caps** spending.
2. Only **actual** alerts, no **forecasted**.
3. Alerts to a **single person's** inbox.
4. SNS topic **policy missing** for `budgets.amazonaws.com`.
5. Tag-filtered budget with a tag that was **never activated**.
6. Excluding **credits or tax** without realising the difference to the invoice.
7. **Auto-stopping production** resources.
8. Never **testing** the alert and action path.
9. Forgetting forecasts need **history**.
10. Not protecting budgets from deletion by the people they monitor.

---

## ✅ Check yourself

**Beginner**

1. Does an AWS budget stop spending at the limit?
2. What is the difference between an actual and a forecasted alert?
3. Name two places budget alerts can be sent.

<details><summary>Answers</summary>

1. No. It alerts, and can run configured actions, but data is delayed and it is not a hard cap.
2. Actual fires after the spend has crossed the threshold; forecasted fires when the predicted spend for the period will cross it.
3. Email and SNS (which can feed Slack through AWS Chatbot or a Lambda function).
</details>

**Architect**

4. How do you give every new account a budget automatically, and make sure teams cannot delete it?
5. A budget action attached a deny policy, yet the bill keeps growing. Why, and what next?

<details><summary>Answers</summary>

4. Include the budget, SNS topic and execution role in the account vending pipeline (CloudFormation StackSets or Terraform), and use an SCP that denies `budgets:DeleteBudget` and `ModifyBudget` for non-admin roles, with CloudTrail alerts on changes.
5. A deny on new launches does not stop running resources. Add a stop-instance action for dev, identify the top cost via Cost Explorer or anomaly root cause, and shut down or resize the running items; for the future add preventive limits.
</details>

---

## 🎤 Interview questions

<details><summary>1. How would you prevent a surprise bill in a new account?</summary>

Budget with actual and forecasted alerts, Free Tier usage alerts, Anomaly Detection, MFA and no root access keys, SCPs and quotas limiting expensive services, and a clean-up habit.
</details>

<details><summary>2. What can a budget action do?</summary>

Apply an IAM policy or an SCP, or stop specific EC2 or RDS instances, automatically or after approval, using an execution role.
</details>

<details><summary>3. Budgets vs Cost Anomaly Detection?</summary>

Budgets compare against a threshold you set. Anomaly Detection learns normal patterns and flags unusual deviations without thresholds.
</details>

<details><summary>4. Why might a tag-filtered budget show zero?</summary>

The tag key has not been activated as a cost allocation tag, resources are untagged, or activation happened recently.
</details>

<details><summary>5. How do you route budget alerts to Slack?</summary>

Send the notification to an SNS topic (with a policy allowing budgets.amazonaws.com), then connect AWS Chatbot to that topic and the Slack channel.
</details>

---

## 📚 Official docs

- [Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [Best practices for AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-best-practices.html)
- [AWS Budgets pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/)
- [Control your costs with free tier budgets](https://aws.amazon.com/getting-started/hands-on/control-your-costs-free-tier-budgets)
- [AWS CLI `budgets`](https://docs.aws.amazon.com/cli/latest/reference/budgets/index.html)

---

## 🔗 Related topics

- Previous: [104. Cost Explorer and CUR](../104-cost-explorer-and-cur/README.md)
- Next: [106. Savings Plans and Reserved Instances](../106-savings-plans-and-reserved-instances/README.md)
- Related: [Billing and Cost Basics](../../01-aws-fundamentals/008-billing-and-cost-basics/README.md), [Setup Free Account and Free Tier](../../01-aws-fundamentals/005-setup-free-account-and-free-tier/README.md), [SNS](../../07-serverless-event-driven/076-sns/README.md), [Permissions Boundaries and SCPs](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)
