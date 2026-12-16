# 020. IAM Access Analyzer and Least Privilege

> Access Analyzer finds who outside your account can reach your resources, spots permissions nobody uses, and helps you write tighter policies, so you reach least privilege with evidence, not guesses.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** Free for the external access analyzer and policy validation; unused access analysis is charged per IAM role or user analyzed per month (check the pricing page; a few roles cost pennies; delete it after the lab)

## 🧠 In plain English (real-world analogy)

Picture a **building manager auditing keys** to an office block.

- One check: **"Which keys exist that open doors for people outside our company?"** (an outside cleaner, an old contractor). This is **external access findings**.
- Another check: **"Which keys have not opened any door in 90 days?"** Those keys are probably not needed. This is **unused access findings**.
- A third help: **"Watch what a person actually uses for a month, then print a key that opens only those doors."** This is **policy generation**.
- A fourth: **"Before cutting a new master key, check that it does not open the vault."** This is **custom policy checks**.

| Analogy | Access Analyzer feature |
|---|---|
| Keys that open for outsiders | External access analyzer (findings) |
| Keys that were never used | Unused access analyzer (findings) |
| Print a key from observed use | Policy generation from CloudTrail |
| Check a new key before cutting | Policy validation and custom policy checks |
| The building boundary | Zone of trust (your account or Organization) |

**Where the analogy breaks:** a key either opens a door or not. In AWS, "access" depends on conditions (IP, tags, time), so the analyzer uses **mathematical reasoning (automated reasoning)** to prove whether outside access is possible, rather than just sampling past traffic.

## 🤔 Why does this exist?

- Permissions pile up. Nobody removes them. After two years, roles have far more access than they use.
- A single wrong bucket policy or role trust can expose data. Humans miss it in big accounts.
- Auditors ask "who can access this and why?". Hand answers are slow and often wrong.
- Writing least-privilege policies by hand is hard. People give up and use `*`.
- Security work should happen **before** deployment (in code review), not after a breach.

## ⚡ In one minute

- **IAM Access Analyzer** is a set of tools inside IAM. Main parts: **external access findings**, **unused access findings**, **policy validation**, **custom policy checks**, **policy generation**. A newer **internal access** analysis (who inside your organization can reach critical resources) also exists; check the docs for its availability.
- You create an **analyzer** with a **zone of trust**: your **account** or your whole **Organization**. Anything outside the zone that can access a resource becomes a **finding**.
- Supported resources include S3 buckets, IAM roles, KMS keys, Lambda functions and layers, SQS queues, Secrets Manager secrets, SNS topics, EBS snapshots, ECR repositories, EFS file systems, RDS snapshots and others (check the docs for the full list).
- **Unused access** finds unused roles, unused access keys, unused passwords, and unused permissions, based on a tracking period you set (1 to 365 days).
- The **external access** analyzer has **no charge**. **Unused access** is billed per analyzed IAM role and user per month.
- Combine it with **IAM last accessed information**, **CloudTrail** and **policy generation** to shrink permissions with confidence.
- It is a **detective** tool. It reports; you fix. Pair it with SCPs/RCPs and boundaries for **preventive** control.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Least privilege | Give only the permissions needed, for only as long as needed |
| Analyzer | A running instance of Access Analyzer in a Region |
| Zone of trust | The accounts you trust (one account, or an Organization) |
| Finding | A report about one risky or unused item |
| Active / Archived / Resolved | Finding states: needs action, intentionally accepted, or fixed |
| Archive rule | A rule that auto-archives findings you know are fine |
| External access | A principal outside the zone of trust can reach the resource |
| Unused access | A role, key, password or permission not used within the period |
| Tracking period | How many days without use counts as "unused" (default 90) |
| Policy validation | Checks a policy for errors, warnings and suggestions |
| Custom policy check | A test (for example "does this add new access?") you can run in CI |
| Policy generation | Builds a policy from CloudTrail activity |
| Automated reasoning | Math-based proof about all possible requests |
| Last accessed information | Data on when a service or action was last used by an identity |
| CloudTrail | The log of API calls that powers generation |
| Delegated administrator | A member account that runs the analyzer for the whole Organization |

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

**External access analysis** does not watch traffic. It reads resource policies and related settings (bucket policies, role trust policies, KMS key policies, ACLs, Block Public Access, VPC conditions) and uses **automated reasoning** to answer: "Is there **any possible request** from outside my zone of trust that these policies would allow?" Because it reasons over all possibilities, it can find access that has **never been used** yet.

Think of the process:

1. You create an analyzer in a Region with a zone of trust.
2. The analyzer scans supported resources **in that Region** (IAM roles are global, so they appear in the analyzer of any Region, shown once per analyzer).
3. It generates **findings** for resources that allow outside principals. Each finding says who, what action, and the conditions.
4. It re-scans when policies change (usually within about 30 minutes) and **updates or resolves** findings.

**Unused access analysis** is different. It uses **service and action last accessed data** (from IAM) and sign-in and key-use information, for the tracking period you choose. It reports roles never assumed, keys never used and permissions never exercised.

```mermaid
flowchart LR
    R["Resource policies and role trust policies"] --> AR["Automated reasoning"]
    AR --> EF["External access findings"]
    LA["IAM last accessed data (tracking period)"] --> UA["Unused access findings"]
    CT["CloudTrail activity"] --> PG["Policy generation"]
    EF --> FIX["You fix, archive, or accept"]
    UA --> FIX
    PG --> NP["New least-privilege policy"]
    FIX --> EB["EventBridge alerts (optional)"]
```

Why designed this way: automated reasoning gives **proof** instead of guesses, and separating "external" from "unused" lets you answer two different questions: "Who can get in?" and "What do we hold that we do not need?".

### Zone of trust: which type of analyzer

| Analyzer type | Zone of trust | Use |
|---|---|---|
| Account (external access) | This account | Single-account setups |
| Organization (external access) | All accounts in the Organization | Security team in the management or delegated administrator account |
| Account unused access | This account | Single-account cleanup |
| Organization unused access | All accounts in the Organization | Central cleanup |

For an Organization analyzer, access between your own accounts is **not** a finding. Access from an **outside** account or public access is.

### First hands-on: create an analyzer and read a finding

**Cost:** Free for the external access analyzer. Region: `us-east-1`. **Analyzers are per Region**, so create one in every Region you use.

**Console steps:**

1. Open **IAM** > **Access Analyzer** (left menu) > **Create analyzer**.
2. Choose **External access analysis**. Zone of trust: **Current account**. Name `account-analyzer`. Create.
3. After a minute open **Findings**. For a brand new account it may be empty. That is a good sign.

**To create something to find (optional, safe):** make a role that trusts an outside account, then look at the finding. The trust names a made-up account number, so nobody can really use it.

```bash
cat > trust-outside.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::999999999999:root" },
    "Action": "sts:AssumeRole"
  }]
}
EOF
aws iam create-role --role-name analyzer-demo-outside \
  --assume-role-policy-document file://trust-outside.json
```

**Command steps:**

```bash
# Create the analyzer (ACCOUNT = zone of trust is this account)
aws accessanalyzer create-analyzer \
  --analyzer-name account-analyzer \
  --type ACCOUNT

# Get its ARN
aws accessanalyzer list-analyzers --query "analyzers[].arn"

# List findings (replace the ARN)
aws accessanalyzer list-findings-v2 \
  --analyzer-arn arn:aws:access-analyzer:us-east-1:123456789012:analyzer/account-analyzer
```

✅ **You should see** (after a few minutes) a finding for the role `analyzer-demo-outside` with `resourceType` `AWS::IAM::Role`, `status` `ACTIVE`, and a principal of account `999999999999`. A public S3 bucket would show `isPublic: true`.

**What just happened?** The analyzer read the role's **trust policy**, saw an outside account could assume the role, and reported it. It did not matter that nobody actually used it. This is the power of reasoning over policies.

### Reading a finding

A finding has:

| Field | Meaning |
|---|---|
| Resource | What can be reached (ARN) |
| External principal | Who from outside (account ID, `*` for public, federated user) |
| Access / actions | What they can do (read, write, list, or specific actions in newer finding types) |
| Condition | Limits like `aws:SourceIp` that might narrow access |
| Public | Whether the whole internet can reach it |
| Status | Active, archived, resolved |

Your options for each finding:

1. **Fix it:** the access is unintended. Edit the policy, remove the trust. The finding becomes **Resolved** after the next scan.
2. **Accept it:** the access is intended (a known vendor). **Archive** it, ideally with an **archive rule** so the same pattern is handled automatically.

## 🟡 Level 2 - Practitioner: using it for real

### Feature 1: External access findings at scale

- Turn on an **Organization analyzer** from the **management account** or a **delegated administrator** (recommended: the security account).
- Create analyzers in **every Region you use**. Findings are per Region, and resources like S3 buckets live in one Region.
- Create **archive rules** for known good patterns, for example "principal account is our vendor `999999999999`".

```bash
aws accessanalyzer create-archive-rule \
  --analyzer-name account-analyzer \
  --rule-name known-vendor \
  --filter '{"principal.AWS": {"eq": ["999999999999"]}}'
```

Keep archive rules narrow. A broad archive rule hides real problems.

### Feature 2: Unused access findings

Creates an analyzer that looks for things nobody uses. You set a **tracking period**.

```bash
aws accessanalyzer create-analyzer \
  --analyzer-name unused-analyzer \
  --type ACCOUNT_UNUSED_ACCESS \
  --configuration '{"unusedAccess":{"unusedAccessAge":90}}'
```

Finding types:

| Finding | Meaning | Typical action |
|---|---|---|
| Unused role | Role not assumed during the period | Delete or disable the role |
| Unused access key | Key not used | Deactivate, then delete |
| Unused password | Console password not used | Remove login profile |
| Unused permission (service level) | Policy allows a service never called | Remove that service from the policy |
| Unused permission (action level) | Policy allows actions never called | Narrow the policy (recommendations are provided) |

For unused permissions, the Console offers **recommended policies**: a smaller version of the existing policy. Review before applying.

List them:

```bash
aws accessanalyzer list-findings-v2 \
  --analyzer-arn arn:aws:access-analyzer:us-east-1:123456789012:analyzer/unused-analyzer \
  --filter '{"findingType": {"eq": ["UnusedIAMRole"]}}'
```

Important: unused access works on **observed** usage in the tracking period. A role used only for a yearly job needs a long enough period or an exception. Do not delete on a 90-day finding alone for rare workloads.

### Feature 3: Policy generation from CloudTrail

You have a role with broad permissions. You want a tight policy that matches what it really does.

Prerequisites: **CloudTrail enabled** (a trail that records management events; data events for services such as S3 need data event logging), and some period of normal use.

**Console steps:** IAM > Roles > pick the role > **Permissions** tab > **Generate policy based on CloudTrail events** > choose the time range (up to 90 days) > pick a trail and a **service role** that Access Analyzer can use to read it > Generate.

**CLI sketch:**

```bash
aws accessanalyzer start-policy-generation \
  --policy-generation-details principalArn=arn:aws:iam::123456789012:role/data-job \
  --cloud-trail-details file://cloudtrail-details.json

aws accessanalyzer get-generated-policy --job-id <job-id>
```

(`cloudtrail-details.json` names the trail ARN, start and end time and an access role; see the docs for the exact shape.)

The result is a **draft** policy. It contains actions seen in logs. It may need:

- **Resource scoping.** Generated policies often use `*` for resources the log did not identify. Tighten them.
- **Missing actions.** Rare paths not exercised in the window will be absent. Add after review.
- **Dependent actions.** The tool adds placeholders and comments for actions where it could not map details.

Treat it as a starting point, then validate.

### Feature 4: Policy validation

Checks any policy against grammar and 100+ best-practice checks. Finding types: **ERROR**, **SECURITY_WARNING**, **WARNING**, **SUGGESTION**.

```bash
aws accessanalyzer validate-policy \
  --policy-document file://my-policy.json \
  --policy-type IDENTITY_POLICY
```

Other `--policy-type` values: `RESOURCE_POLICY`, `SERVICE_CONTROL_POLICY`, `RESOURCE_CONTROL_POLICY`. Example finding: `PASS_ROLE_WITH_STAR_IN_RESOURCE` (you allowed `iam:PassRole` on `*`).

### Feature 5: Custom policy checks (policy review in CI)

Two checks, both free to run from the API/CLI:

| Check | Question |
|---|---|
| `check-no-new-access` | "Does the new version of this policy grant **more** than the old one?" |
| `check-access-not-granted` | "Does this policy grant any of these **forbidden actions**?" (such as `iam:PassRole`, `s3:DeleteBucket`) |

```bash
aws accessanalyzer check-no-new-access \
  --existing-policy-document file://old.json \
  --new-policy-document file://new.json \
  --policy-type IDENTITY_POLICY
```

Result `PASS` or `FAIL`. Put it in a pull request pipeline so risky policies are caught **before** merge. Also available as a CloudFormation hook and a CDK/Terraform CI step through scripts.

### Feature 6: Last accessed data (IAM itself)

Without Access Analyzer, IAM still tells you what was used:

```bash
aws iam generate-service-last-accessed-details \
  --arn arn:aws:iam::123456789012:role/data-job
aws iam get-service-last-accessed-details --job-id <job-id>
```

Action-level last accessed is available for a set of services (for example S3 management events, EC2, IAM, Lambda). Tracking covers about 400 days of service data and a shorter window for action data (check the docs for the current numbers).

### Mini scenario 1: an alert when a bucket goes public

1. Organization analyzer on.
2. Access Analyzer sends findings to **EventBridge** (event "Access Analyzer Finding").
3. An EventBridge rule routes active findings with `isPublic = true` to an SNS topic or a Lambda that opens a ticket.

```mermaid
flowchart LR
    AA["Access Analyzer finding"] --> EB["EventBridge rule: isPublic true"]
    EB --> SNS["SNS email / chat"]
    EB --> LF["Lambda: ticket or auto-fix"]
```

Also, **Security Hub** can ingest findings, so you see them with everything else.

### Mini scenario 2: shrinking an over-privileged role

A deployment role has `AdministratorAccess`. Goal: reduce it in four steps.

1. Check the unused access finding: "unused permissions: 38 of 41 services".
2. Run **policy generation** for 30 days of normal deployments.
3. Review the draft. Scope resources, add a missing rollback action.
4. Test in staging. Swap the managed admin policy for the new customer managed policy. Keep the old policy detached (not deleted) for a week as a roll-back.

### Mini scenario 3: blocking risky policy changes in CI

Pipeline step on every pull request that edits IAM policy JSON:

```bash
aws accessanalyzer validate-policy --policy-document file://policy.json --policy-type IDENTITY_POLICY
aws accessanalyzer check-access-not-granted \
  --policy-document file://policy.json --policy-type IDENTITY_POLICY \
  --access '[{"actions":["iam:PassRole","iam:CreateAccessKey"]}]'
```

If a result is `FAIL`, the merge is blocked.

### Monitoring and cost

- Count of **active findings** is a metric to track and trend toward zero.
- Review **archived** findings every quarter. Archive rules drift.
- Costs: external access analyzer and policy validation have no charge; custom policy checks charge per API call (check the page); unused access is charged per analyzed role/user per month; policy generation has no extra charge beyond CloudTrail costs. Always confirm on the pricing page.

### Troubleshooting

| Symptom / message | Cause | Fix |
|---|---|---|
| `ConflictException: Analyzer already exists` | Only one external analyzer per zone per Region is allowed (one account analyzer or one org analyzer) | Reuse or delete the old one |
| `AccessDeniedException ... not authorized to perform: access-analyzer:CreateAnalyzer` | Missing permission | Add `access-analyzer:*` actions and `iam:CreateServiceLinkedRole` (the service-linked role `AWSServiceRoleForAccessAnalyzer` is created for you) |
| No findings for a bucket you know is shared | Analyzer is in a different Region | Create the analyzer in the bucket's Region |
| Finding stays Active after fixing | Not yet re-scanned | Wait ~30 minutes or use the Console **Rescan** option |
| Policy generation fails with "CloudTrail trail not found or lacks access" | The access role cannot read the bucket or trail | Fix the role's permissions to CloudTrail and the S3 log bucket |
| Generated policy full of `*` | Events lacked resource details (no data events) | Enable data events for key services, or scope by hand |
| Unused access analyzer shows nothing | Not enough tracking history yet | Wait for the tracking period |
| `validate-policy` returns `ERROR` `INVALID_ACTION` | Typo in action name | Check the Service Authorization Reference |
| Cross-account findings for your own Organization | Analyzer zone of trust is only the account | Create an Organization analyzer |

## 🔴 Level 3 - Architect: designing with it

### The least-privilege lifecycle

Least privilege is **not a one-time task**. Run it as a loop:

```mermaid
flowchart LR
    S["Start narrow (scoped policy from code)"] --> D["Deploy"]
    D --> O["Observe (CloudTrail, last accessed)"]
    O --> A["Analyze (Access Analyzer unused and external)"]
    A --> R["Refine (generate policy, remove unused)"]
    R --> G["Guard (SCP, boundary, CI checks)"]
    G --> D
```

| Phase | Tools |
|---|---|
| Design | Job-function roles, ABAC, boundaries (see [016](../016-permissions-boundaries-and-scps/README.md)) |
| Prevent | SCPs, RCPs, permissions boundaries, CI custom checks |
| Detect | External access analyzer, Security Hub, Config |
| Reduce | Unused access analyzer, generated policies |
| Respond | EventBridge, tickets, auto-remediation Lambda |
| Prove | Findings history, reports, CloudTrail |

### Architecture for an Organization

- **Delegated administrator:** designate your **security** account as the Access Analyzer delegated administrator. Create the **Organization external analyzer** and **Organization unused access analyzer** there, in **every enabled Region**.
- **Aggregate** findings in Security Hub (delegated admin) and push to a ticketing system.
- Run **CI checks** in the pipeline repositories (policy-as-code).
- Use **SCPs** to prevent disabling or deleting analyzers (`access-analyzer:DeleteAnalyzer`), and to deny creating wide external trust.
- Use **RCPs** to enforce the data perimeter: only your Organization's principals may access your S3, SQS, KMS, Secrets Manager. The analyzer then verifies it.

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Account analyzer | Simple, no Organization needed | No central view; one per Region per account | One or two accounts |
| Organization analyzer | Central, covers new accounts automatically | Needs delegated admin setup; per-Region | Any multi-account setup (default choice) |
| Unused access analyzer | Finds real shrink targets | Priced per role/user; needs tracking time; rare-use roles misreported | Mature environments with many roles |
| Policy generation | Evidence-based policies | Depends on CloudTrail coverage; draft only | Shrinking one big role |
| Custom policy checks in CI | Prevents regression | Needs pipeline integration and curated "forbidden" list | Policy-as-code teams |
| Manual reviews | Human judgment | Slow, inconsistent | Final approval, not discovery |
| Third-party CSPM tools | Broader (multi-cloud) | Cost, data leaves AWS | Multi-cloud estates |

### Security design points

- The analyzer itself needs only read access. Give security teams **read** and a **small** set of people the right to create or delete analyzers and archive rules.
- **Archive rules are dangerous.** A rule like "archive all findings from account X" is a permanent blind spot. Review them. Tag and expire them.
- **Alert on analyzer deletion** and on new public findings. Treat "public" findings as incidents.
- **Findings reveal architecture.** Restrict who can see them.
- **Do not treat "no findings" as "secure".** The analyzer sees policies and supported resource types. It does not see network exposure (open security groups), application bugs or unsupported services. Pair with Config, Inspector and Network Access Analyzer.
- Know the **limits of automated reasoning**: findings for conditions it cannot fully resolve may show as possible access with notes.

### Limits and quotas (verify)

| Item | Typical |
|---|---|
| Analyzers per Region | One external access analyzer per zone type (account or org) per Region; unused access analyzers are limited in number (check Service Quotas) |
| Archive rules per analyzer | 100 |
| Policy generation range | Up to 90 days of CloudTrail |
| CloudTrail data needed | Management events; data events for S3 object-level and similar |
| Unused access tracking period | 1 to 365 days |
| Findings latency | Policy changes reflected in roughly 30 minutes |
| Supported resource types | Grows over time, so check the docs |

### HA and DR

- Access Analyzer is Regional. A Regional outage affects its findings in that Region only; your resources and policies keep working.
- Keep **infrastructure-as-code** for analyzers and archive rules so they can be recreated in a new Region or after an account re-creation.
- Archive and findings **history** is not a long-term audit store. Export findings (Security Hub, S3 via EventBridge) if you need long retention.

### Cost levers

- External access analysis: free. Run it everywhere.
- Unused access: scope it to accounts and roles where it matters (prod, big roles). The charge is per role/user analyzed per month, so large accounts with thousands of roles need a budget view first.
- Prefer CI checks that call `check-no-new-access` sparingly (per policy change, not every commit).
- Avoid CloudTrail data events for everything just to improve generated policies. Enable them for the services that matter.

### When NOT to rely on it

- As your only preventive control. It reports; it does not stop.
- To judge network exposure.
- To justify deleting a role used rarely (disaster recovery, annual tax job) based on one 90-day window.
- For resource types it does not support. Use other checks.

### Alternatives and equivalents

| Idea | AWS | Google Cloud | Azure |
|---|---|---|---|
| External access findings | IAM Access Analyzer | Policy Analyzer / Security Command Center | Defender for Cloud, Entra Permissions Management |
| Unused permissions | Unused access analyzer | IAM Recommender | Entra Permissions Management |
| Generate least-privilege policy | Policy generation | IAM Recommender / policy suggestions | Access reviews, PIM insights |
| Policy checks in CI | Custom policy checks | Policy Simulator (test) | Azure Policy compliance tests |
| Third-party | Wiz, Prisma Cloud, Orca, others | same | same |

### Anti-patterns

- Creating an analyzer in only one Region and calling it done.
- Auto-archiving everything to hit a "zero findings" goal.
- Applying generated policies straight to production without a test.
- Deleting "unused" roles used only for disaster recovery.
- Never reviewing archive rules.
- Skipping CloudTrail, then wondering why policy generation is empty.
- Running the unused access analyzer across all accounts without checking the monthly cost.
- Treating least privilege as a project rather than a continuous loop.

## 🌍 Real-world example

**Company:** a fintech with 35 accounts, 2,400 IAM roles and four old contractor engagements.

**Week 1:** security creates an **Organization external access analyzer** in the security account, in 6 enabled Regions. Result: 112 active findings. Triage:

| Finding group | Count | Decision |
|---|---|---|
| Roles trusting a former contractor's account | 9 | Delete the trust (fix) |
| Buckets shared to a known analytics vendor | 31 | Archive rule narrowed to the vendor ID and specific buckets |
| Snapshots shared to unknown accounts | 6 | Investigated; 4 deleted, 2 kept |
| KMS keys shared with a partner | 12 | Accepted, documented, reviewed quarterly |
| Public bucket (static site) | 1 | Intended, but moved behind CloudFront with OAC |
| Rest | 53 | Cleaned over three sprints |

**Month 2:** turn on the **unused access analyzer** (90 days) for production accounts only (about 600 roles). Findings: 190 unused roles, 340 unused keys, and 70 roles with large unused permission sets. After owner confirmation, they delete 150 roles and deactivate 300 keys. Cost of the analyzer for the scope: a small monthly amount, verified against the pricing page before enabling.

**Month 3:** a pipeline step runs `validate-policy` and `check-access-not-granted` (forbidding `iam:*` style escalation actions) for every policy change. In the first quarter it blocks 14 risky changes.

```mermaid
flowchart LR
    ORG["35 accounts"] --> OA["Org analyzer (security account)"]
    OA --> SH["Security Hub"]
    OA --> EB["EventBridge"]
    EB --> TK["Ticket for new public finding"]
    CI["Pipeline checks"] --> BLK["Block risky policy PRs"]
    OA --> UA["Unused access analyzer (prod only)"]
```

**Reasoning:** start free with external access (high value, no cost), add unused access where scale justifies cost, and keep it from regressing with CI checks plus SCP guardrails. The audit later could answer "who outside our company can reach our data?" in minutes with a report from the analyzer.

## 🧹 Clean up

```bash
# Delete the demo role
aws iam delete-role --role-name analyzer-demo-outside
rm -f trust-outside.json

# Delete analyzers you created for the lab (unused access analyzers cost money)
aws accessanalyzer delete-analyzer --analyzer-name unused-analyzer
aws accessanalyzer delete-analyzer --analyzer-name account-analyzer
```

Repeat in each Region where you created an analyzer. Check **Access Analyzer > Analyzers** in the Console. Keep the free external analyzer if you want continuous protection.

## ⚠️ Common mistakes

- Creating an analyzer only in one Region.
- Forgetting that findings are per analyzer and per zone of trust. An account analyzer reports your own Organization's other accounts as "external".
- Over-broad archive rules.
- Deleting roles just because they are "unused" for 90 days.
- Applying a generated policy without scoping resources.
- Not enabling CloudTrail data events when needed.
- Assuming "no findings" means "safe".
- Leaving unused access analyzers running in a sandbox and being surprised by cost.
- Not blocking `access-analyzer:DeleteAnalyzer` for ordinary admins.

## ✅ Check yourself

**Beginner**

1. What is a zone of trust?
2. Name two kinds of findings Access Analyzer can create.
3. Does the external access analyzer need real traffic to find a problem?

**Architect**

4. Where should the Organization analyzer live and why?
5. A role looks unused for 90 days. What do you check before deleting it?

<details>
<summary>Answers</summary>

1. The account or Organization you trust. Access from outside that zone becomes a finding.
2. External access findings (outside principals can reach a resource) and unused access findings (unused roles, keys, passwords, permissions). Also policy validation findings.
3. No. It reasons over policies, so it finds possible access even when nobody used it.
4. In a security account designated as delegated administrator (not the management account), so security owns the tooling and the management account stays minimal. Create it in every enabled Region.
5. Whether it is used rarely (disaster recovery, yearly jobs), who owns it, and whether it appears in CloudTrail over a longer period. Disable or detach first, then delete after a waiting period.
</details>

## 🎤 Interview questions

1. **How does Access Analyzer find external access without watching traffic?**
   <details><summary>Answer</summary>It uses automated reasoning on resource and trust policies and related settings to prove whether any outside principal could access a resource under any request.</details>

2. **Difference between external and unused access analysis?**
   <details><summary>Answer</summary>External asks who outside my zone of trust can reach my resources, based on policies. Unused asks which roles, keys, passwords and permissions have not been used during a tracking period, based on usage data.</details>

3. **How do you create a least-privilege policy for an existing role?**
   <details><summary>Answer</summary>Use unused-access findings and last accessed data to see what is unused, run policy generation from CloudTrail activity to draft a policy, scope resources, test in staging, and replace the broad policy with a roll-back plan.</details>

4. **How would you stop risky IAM changes before they reach production?**
   <details><summary>Answer</summary>Run `validate-policy` and custom policy checks (`check-no-new-access`, `check-access-not-granted`) in CI, plus SCPs and permissions boundaries as preventive guardrails.</details>

5. **What are limitations of Access Analyzer?**
   <details><summary>Answer</summary>It is detective, Regional, limited to supported resource types, does not see network exposure, depends on CloudTrail for generation, and unused findings depend on the tracking period.</details>

## 📚 Official docs

- [What is IAM Access Analyzer?](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [Using IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [IAM best practices (apply least-privilege permissions)](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [IAM Access Analyzer pricing](https://aws.amazon.com/iam/access-analyzer/pricing/)
- [AWS CLI reference: accessanalyzer](https://docs.aws.amazon.com/cli/latest/reference/accessanalyzer/index.html)

## 🔗 Related topics

- Previous: [019. Cross-account access](../019-cross-account-access/README.md)
- Next: [021. VPC](../../03-networking-vpc/021-vpc/README.md)
- Related: [015. Policies and JSON](../015-policies-and-json/README.md)
- Related: [016. Permissions boundaries and SCPs](../016-permissions-boundaries-and-scps/README.md)
- Related: [014. Roles and STS](../014-roles-and-sts/README.md)
- Related: [009. Shared responsibility model](../../01-aws-fundamentals/009-shared-responsibility-model/README.md)
