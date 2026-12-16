# 117. Incident Management

> How to detect, respond to, fix and learn from outages on AWS: on-call, roles, runbooks, status updates and blameless postmortems, plus the AWS tools that help (CloudWatch, SNS, Chatbot, SSM, OpsCenter).

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** Free to read. The optional lab uses one SNS topic and one alarm (pennies). Delete after.

## 🧠 In plain English (real-world analogy)

Think of a **hospital emergency room**.

- A **triage nurse** decides how serious each patient is (severity).
- One **doctor leads** the case and gives orders (incident commander).
- Other staff **do the work**: operate, run tests (responders).
- Someone **talks to the family** (communications lead).
- A **checklist** exists for common emergencies (runbook).
- Afterwards the hospital holds a **review** to improve the process, not to blame the nurse (blameless postmortem).

| Analogy | Incident term |
|---|---|
| Triage | Severity classification (SEV1, SEV2...) |
| Lead doctor | Incident Commander (IC) |
| Team doing treatment | Responders / subject matter experts |
| Talking to the family | Communications lead, status page |
| Emergency checklist | Runbook / playbook |
| Case review | Postmortem (also "COE", correction of errors) |

**Where the analogy breaks:** in a hospital, the patient is stable while the doctors work. In an outage, money and trust are leaking every minute, and the "patient" is a system with thousands of moving parts that nobody fully understands.

## 🤔 Why does this exist?

- Systems fail. The only question is how fast you notice, how calmly you fix it and whether you learn.
- Without roles, ten engineers join a call and all debug the same thing while nobody updates customers.
- Without runbooks, the fix lives in one tired person's head at 3 am.
- Without postmortems, the same failure repeats.
- Customers and regulators expect clear communication and root cause explanations.

## ⚡ In one minute

- The incident lifecycle: **detect, triage, respond, mitigate, resolve, review**.
- **Mitigate first, find the root cause later.** Roll back, fail over, scale up, turn off the feature flag.
- Roles: **Incident Commander**, **Operations lead**, **Communications lead**, **Scribe**.
- Detection comes from alarms ([090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md)), SLO burn rates ([116](../116-sli-slo-sla-and-error-budgets/README.md)) and canaries.
- AWS tools: CloudWatch, EventBridge, SNS, **AWS Chatbot / Amazon Q Developer in chat applications**, Systems Manager (Automation runbooks, OpsCenter), CloudTrail, Config, X-Ray.
- **AWS Systems Manager Incident Manager is closed to new customers since 7 November 2025.** AWS points new users to OpsCenter or partner tools such as PagerDuty or Jira Service Management. Existing users can keep using it.
- Every serious incident ends with a **blameless postmortem** and tracked action items.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Incident | An unplanned event that hurts or may hurt users. |
| Severity (SEV) | How bad it is. SEV1 = critical, SEV3 = minor. |
| On-call | The person responsible for answering alerts right now. |
| Pager | Tool that wakes the on-call (PagerDuty, Opsgenie, and similar). |
| IC | Incident Commander: runs the response, makes decisions. |
| Runbook | Written steps for a known problem. |
| Playbook | Broader guide to handle a type of incident. |
| Mitigation | An action that stops user pain, even if root cause is unknown. |
| MTTD / MTTA / MTTR | Mean time to detect / acknowledge / recover. |
| RCA | Root cause analysis. |
| COE | Correction of Errors, Amazon's name for a postmortem. |
| Blameless | Focus on system and process, not on punishing a person. |
| War room | The shared call or chat channel for the incident. |
| Status page | Public or internal page showing current service health. |

## 🟢 Level 1 - Beginner: the basics

### The lifecycle

```mermaid
flowchart LR
    D[Detect] --> T[Triage and declare]
    T --> R[Respond and mitigate]
    R --> V[Verify recovery]
    V --> C[Close and communicate]
    C --> P[Postmortem]
    P --> A[Action items]
    A -.-> D
```

1. **Detect:** an alarm, a customer message, a canary failure.
2. **Triage:** how many users, how bad? Pick a severity. Declare an incident.
3. **Respond:** open the war room, assign roles.
4. **Mitigate:** stop the bleeding with the safest fast action.
5. **Verify:** metrics return to normal. Watch for a while.
6. **Communicate and close.**
7. **Review:** write the postmortem within a few days.

### Severity table (example, adapt it)

| Level | Definition | Response |
|---|---|---|
| SEV1 | Major outage or data loss, many users, money loss | Page now, all hands, exec update every 30 min |
| SEV2 | Major feature broken or serious slowness | Page on-call, update every hour |
| SEV3 | Minor issue, workaround exists | Ticket, fix in business hours |
| SEV4 | Cosmetic | Backlog |

Be generous when unsure. You can lower severity later; it is hard to raise it late.

### Roles in simple words

| Role | Job | Does NOT do |
|---|---|---|
| Incident Commander | Keeps the big picture, assigns tasks, decides | Type commands at the keyboard |
| Ops lead / responders | Investigate and run fixes | Talk to customers |
| Communications lead | Updates stakeholders and status page on a schedule | Debug |
| Scribe | Writes a timeline with times | Debug |

In a small team one person may wear two hats, but never IC and main debugger together on a big incident.

### First hands-on (small): an alarm that notifies you

Cost: SNS email is nearly free, alarm about $0.10 per month. Region: us-east-1.

**Console steps**

1. SNS > Topics > Create topic > Standard > name `oncall-demo`.
2. Create subscription: protocol Email, your address. Confirm via the email link.
3. CloudWatch > Alarms > Create alarm. Pick any metric, for example EC2 `StatusCheckFailed` for a test instance, and choose the topic as the action.

**CLI equivalent**

```bash
aws sns create-topic --name oncall-demo --region us-east-1
aws sns subscribe \
  --topic-arn arn:aws:sns:us-east-1:123456789012:oncall-demo \
  --protocol email --notification-endpoint me@example.com --region us-east-1

aws cloudwatch put-metric-alarm \
  --alarm-name demo-high-5xx \
  --namespace AWS/ApplicationELB --metric-name HTTPCode_Target_5XX_Count \
  --dimensions Name=LoadBalancer,Value=app/my-alb/50dc6c495c0c9188 \
  --statistic Sum --period 60 --evaluation-periods 3 \
  --threshold 10 --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:us-east-1:123456789012:oncall-demo \
  --region us-east-1
```

To test the notification path without breaking anything, set the alarm state by hand (documented command):

```bash
aws cloudwatch set-alarm-state --alarm-name demo-high-5xx \
  --state-value ALARM --state-reason "drill" --region us-east-1
```

✅ You should see: an email from `AWS Notifications` with subject starting `ALARM: "demo-high-5xx"`. CloudWatch will flip the state back on the next evaluation.

**What just happened?** CloudWatch changed the alarm state, then sent a message to the SNS topic, and SNS delivered it to the email. This is the simplest alert path. Real teams replace email with a pager tool or chat.

### Good first-response habits

1. Acknowledge the alert so others know you have it.
2. Check **what changed**: deploys, config changes, traffic spikes. Most incidents follow a change.
3. Roll back first if a recent deploy is suspect.
4. Post a short update: "Investigating elevated 5xx on checkout since 14:05 UTC. Next update 14:35."
5. Write timestamps as you go.

## 🟡 Level 2 - Practitioner: using it for real

### How an alert travels (theory)

```mermaid
flowchart LR
    M[Metric or log or canary] --> A[CloudWatch alarm]
    A --> EB[EventBridge or SNS]
    EB --> PD[Pager tool]
    EB --> CB[Chat: Slack or Teams via AWS Chatbot]
    EB --> SSM[SSM Automation runbook]
    EB --> OC[OpsCenter OpsItem]
    PD --> OCall[On-call engineer]
```

- CloudWatch alarms publish **state change events** to EventBridge ([074-eventbridge](../../07-serverless-event-driven/074-eventbridge/README.md)) and can notify SNS ([076-sns](../../07-serverless-event-driven/076-sns/README.md)) directly.
- **AWS Chatbot** (now branded as Amazon Q Developer in chat applications) posts notifications to Slack, Microsoft Teams or Amazon Chime and can run limited AWS CLI commands from chat according to IAM guardrails. Check the current name and supported channels in the docs.
- **SSM Automation** runs approved runbooks, such as "restart instances behind this target group" or "snapshot a volume". This turns a manual checklist into a one-click or automatic action.
- **OpsCenter** tracks **OpsItems**: one work item per operational issue, with related resources, runbooks and history. CloudWatch alarms and EventBridge rules can create OpsItems automatically.

### About Incident Manager (important change)

AWS Systems Manager Incident Manager used to provide escalation plans, on-call schedules, response plans and a chat channel in one place. AWS **closed it to new customers on 7 November 2025** and has stopped adding features. If you already use it you can continue. For new setups, AWS suggests:

| Need | Options |
|---|---|
| Track operational issues on AWS | Systems Manager OpsCenter |
| Paging, schedules, escalation | A partner tool such as PagerDuty, or Jira Service Management |
| Chat notifications and commands | AWS Chatbot / Amazon Q Developer in chat applications |

If you inherit an account using Incident Manager, plan a migration. AWS publishes migration guides.

### Mini scenario 1: automatic mitigation with a runbook

Problem: a memory leak makes one EC2 service hang every few days.

1. Alarm on a health metric.
2. EventBridge rule on the alarm state change triggers SSM Automation using the AWS-owned runbook `AWS-RestartEC2Instance` (verify the runbook exists in your Region before relying on it).
3. SNS also notifies the on-call so a human knows it happened.

Automatic mitigation buys time, but you still need a ticket to fix the leak.

### Mini scenario 2: running the call

A real SEV2 at 14:05: checkout errors rise.

| Time | What happens |
|---|---|
| 14:05 | Alarm pages on-call (Priya). She acknowledges in 2 minutes. |
| 14:08 | Priya declares SEV2, opens channel `#inc-2026-1216-checkout`, becomes IC, asks Sam to be ops lead and Lee to handle comms. |
| 14:12 | Sam finds a deploy at 14:00. Dashboards show errors started 14:02. |
| 14:15 | IC decides: roll back. Sam triggers the CodeDeploy rollback ([085](../../09-cicd/085-codepipeline-and-codedeploy/README.md)). |
| 14:22 | Errors drop. Watch for 15 minutes. |
| 14:40 | Resolved. Lee posts the final update. |
| Next day | Postmortem drafted. |

Notice that nobody searched for the root cause before the rollback. That is mitigate first.

### Evidence you will need (AWS tools)

| Question | Tool |
|---|---|
| What changed in the account? | CloudTrail ([092](../../10-observability/092-cloudtrail/README.md)), AWS Config timeline ([093](../../10-observability/093-aws-config/README.md)) |
| Which service is slow? | X-Ray / Application Signals traces ([091](../../10-observability/091-xray-and-tracing/README.md)) |
| What do the errors say? | CloudWatch Logs Insights ([089](../../10-observability/089-cloudwatch-logs-and-insights/README.md)) |
| Is it AWS itself? | AWS Health Dashboard (account-specific events) and the public service health page |
| Network problem? | VPC Flow Logs, Reachability Analyzer ([033](../../03-networking-vpc/033-vpc-flow-logs-and-reachability-analyzer/README.md)) |

Example Logs Insights query for a spike:

```
fields @timestamp, @message
| filter @message like /ERROR/
| stats count() as errors by bin(1m)
| sort @timestamp desc
```

Use the **AWS Health Dashboard** early. If AWS has an event in your Region you can stop looking for a bug in your code. You can also subscribe to Health events through EventBridge.

### Writing a runbook

A good runbook has:

1. **Title and trigger:** which alarm leads here.
2. **Impact:** what users see.
3. **Quick checks:** 3 to 5 commands or dashboard links.
4. **Mitigations:** ordered from safest to riskiest.
5. **Escalation:** who to call and when.
6. **Verification:** how to know it is fixed.
7. **Owner and last-tested date.**

Test runbooks in game days (see [119-chaos-engineering-with-fis](../119-chaos-engineering-with-fis/README.md)). An untested runbook is a guess.

### Writing the postmortem

Blameless means: assume everyone acted reasonably with what they knew. Ask "why did the system allow this?" not "who did this?".

Template sections:

| Section | Content |
|---|---|
| Summary | Two sentences: what, how long, who was hurt |
| Impact | Users, requests, money, SLO budget burned |
| Timeline | Timestamps from detection to resolution |
| Root cause(s) | Technical and process causes (use "5 whys") |
| What went well / badly / lucky | Honest lists |
| Action items | Specific, owned, dated, prioritised |
| Lessons | Short |

Action items are the point. A postmortem without tracked, completed actions is theatre. The Amazon COE style also asks "how can we prevent this class of failure, not just this one".

### Troubleshooting the process

| Symptom | Cause | Fix |
|---|---|---|
| Alert storms | Many noisy alarms | Alarm on SLO burn, use composite alarms, group alerts |
| Nobody knows who is IC | No role assignment | IC announces it in the first 5 minutes |
| Slow detection | Customers report first | Add canaries and SLO alerts |
| Same incident repeats | Postmortem actions never done | Track in a backlog with an owner, review monthly |
| SNS emails not arriving | Subscription pending confirmation, spam, or no permission | Confirm subscription, check topic policy |
| Chatbot commands denied | IAM guardrail too tight | Adjust the channel role and guardrail policies |

CloudWatch **composite alarms** combine several alarms with AND / OR so you page once for a real problem, not ten times.

## 🔴 Level 3 - Architect: designing with it

### Designing an incident programme

| Element | Decision |
|---|---|
| On-call model | Follow-the-sun across time zones, or a single rotation with fair compensation. Limit load per person. |
| Escalation | Primary, secondary after 5 to 10 minutes, then manager. |
| Severity scale | Tied to SLO burn and customer impact, documented. |
| Tooling | Pager tool, chat, status page, ticketing, runbook repository. |
| Access | Break-glass role for emergencies, logged ([018-access-keys-and-best-practices](../../02-iam-and-identity/018-access-keys-and-best-practices/README.md)). |
| Training | Game days, shadow shifts, postmortem reading club. |

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Partner pager (PagerDuty, etc.) | Mature schedules and escalation, integrations | License cost, another vendor | Most teams, new accounts |
| OpsCenter + SNS + Chatbot | AWS-native, low cost | No built-in scheduling and escalation like a pager tool | Small teams, AWS-only |
| Incident Manager (existing customers) | Integrated with SSM, response plans | Closed to new customers, no new features | Only if already adopted; plan migration |
| Auto remediation | Fast, no human | Can mask root cause, can cause loops | Well-understood, safe, reversible fixes |
| Manual-only response | Predictable | Slow, relies on people | New or risky systems |

### Multi-account and multi-Region concerns

- Run alarms in each workload account and forward events to a central operations account via EventBridge cross-account buses, or use CloudWatch cross-account observability.
- Your incident tooling must survive the incident. Do not host runbooks only in a system that depends on the failing Region. Keep a copy in another Region or outside AWS (a wiki, a repo mirror).
- Keep a second communication path (phone bridge, SMS) in case chat is down.
- Keep emergency IAM access that does not rely on the same identity provider path that may be broken. Test it and alarm on its use.

### Security incidents

Security incidents follow the same shape but add: isolate (security group quarantine, revoke sessions), preserve evidence (snapshots, logs), involve legal, and rotate credentials. Detection comes from GuardDuty and Security Hub ([100-guardduty-and-security-hub](../../11-security/100-guardduty-and-security-hub/README.md)). Use a separate security runbook set and a restricted channel.

### Quotas and limits

- SNS, EventBridge and CloudWatch have API rate limits and per-account quotas (alarms per Region, SNS message rates, SMS spending limit). SMS sending needs account setup and has a monthly spend cap by default. Check Service Quotas ([010](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md)).
- During a large AWS event, control-plane APIs may be throttled or unavailable. Runbooks should favour data-plane actions where possible (for example Route 53 health-check based failover rather than editing records).

### Cost levers

Incident tooling is cheap compared with downtime. The main costs are pager licences, retaining logs long enough for investigation, and engineering time. Reduce waste by deleting noisy alarms, using composite alarms and keeping dashboards focused.

### When NOT to run a formal incident

- A routine ticket with a clear owner and no user impact.
- A planned maintenance window.
- Do not declare SEV1 for every blip, or people stop responding. Do not hide a real SEV1 to protect a metric either.

### Equivalents

| Concept | AWS | GCP | Azure |
|---|---|---|---|
| Alerting | CloudWatch alarms, SNS | Cloud Monitoring alerting | Azure Monitor alerts |
| Chat ops | AWS Chatbot / Amazon Q in chat apps | Cloud Monitoring Slack channel | Teams integration via Action groups |
| Runbook automation | SSM Automation | Workflows, Cloud Run jobs | Azure Automation runbooks |
| Work items | OpsCenter | (third party) | Azure Boards, ServiceNow |
| Provider health | AWS Health Dashboard | Personalized Service Health | Azure Service Health |

### Anti-patterns

- Hero culture: one person fixes everything and burns out.
- Blame in postmortems.
- Debugging before mitigating.
- No status updates for hours.
- Runbooks that are 30 pages long and never tested.
- Pager alerts nobody can act on.
- Giving everyone admin during incidents with no audit.

## 🌍 Real-world example

**Story:** A media company's video API goes down on a Saturday at 02:10 UTC.

```mermaid
flowchart TD
    A[02:10 Burn rate alarm] --> B[02:12 Pager wakes on-call]
    B --> C[02:15 SEV1 declared, IC assigned]
    C --> D[02:20 Health Dashboard shows no AWS event]
    D --> E[02:25 CloudTrail shows security group edit at 02:05]
    E --> F[02:30 Revert group, traffic recovers]
    F --> G[03:00 Verify and close]
    G --> H[Mon: Postmortem and actions]
```

Numbers and reasoning:

- Impact: 50 minutes of 40 percent errors. At about 8,000 requests per second, roughly 7 million failed requests. The monthly 99.9 percent budget (43 minutes) was fully burned.
- MTTD: 2 minutes thanks to burn-rate alerts. MTTR: 20 minutes from page to mitigation.
- Root cause: an engineer used a manual console edit to open a port, accidentally removing a rule the load balancer needed.
- Blameless findings: manual console changes were allowed in production, and no AWS Config rule flagged the change.
- Actions: (1) restrict production changes to infrastructure as code pipelines, (2) add an AWS Config rule and an EventBridge alert on security group changes, (3) add a runbook "check CloudTrail for recent network changes", (4) drill it quarterly.

## 🧹 Clean up

```bash
aws cloudwatch delete-alarms --alarm-names demo-high-5xx --region us-east-1
aws sns delete-topic --topic-arn arn:aws:sns:us-east-1:123456789012:oncall-demo --region us-east-1
```

Also remove any test OpsItems, Chatbot channel configurations and EventBridge rules you created.

## ⚠️ Common mistakes

1. Searching for root cause while users are still down.
2. No single decision maker, so everyone argues.
3. Silence: stakeholders find out from customers.
4. Alerting on everything and burning out the team.
5. Skipping postmortems for "small" incidents that repeat.
6. Assuming Incident Manager is available to new accounts.
7. Hosting the runbook only inside the system that failed.
8. Forgetting to check the AWS Health Dashboard.

## ✅ Check yourself

**Beginner**

1. What does "mitigate first" mean?
2. Name the four common incident roles.
3. What is a blameless postmortem?

**Architect**

4. Why should incident tooling not depend only on the primary Region?
5. When is automatic remediation a bad idea?

<details>
<summary>Answers</summary>

1. Stop the user impact quickly (roll back, fail over, scale) before hunting the root cause.
2. Incident Commander, operations lead, communications lead, scribe.
3. A review that looks at how the system and process allowed the failure, without punishing individuals, ending in tracked actions.
4. If that Region fails, the alarms, runbooks and chat integrations may fail with it. Keep a second path in another Region or outside AWS.
5. When the fix is risky, not reversible, or hides a deeper bug, or can loop and make things worse.
</details>

## 🎤 Interview questions

<details>
<summary>1. Walk me through how you handle a SEV1 at 3 am.</summary>
Acknowledge, assess impact, declare and assign roles, check recent changes, mitigate (often rollback), communicate on a schedule, verify, then schedule a blameless postmortem.
</details>

<details>
<summary>2. What AWS services help with detection and response?</summary>
CloudWatch alarms and Logs, EventBridge, SNS, AWS Chatbot, SSM Automation and OpsCenter, CloudTrail, Config, X-Ray, Health Dashboard, GuardDuty.
</details>

<details>
<summary>3. What happened to Systems Manager Incident Manager?</summary>
It closed to new customers on 7 November 2025 with no new features. Existing users can continue; new users are pointed to OpsCenter or partners such as PagerDuty and Jira Service Management.
</details>

<details>
<summary>4. How do you reduce alert fatigue?</summary>
Alert on user-facing SLO burn, use composite alarms, remove alerts with no action, tune thresholds, route low urgency to tickets.
</details>

<details>
<summary>5. What makes a good postmortem action item?</summary>
Specific, owned by a named team, has a due date, is prioritised and tracked until done.
</details>

## 📚 Official docs

- [Incident Manager availability change](https://docs.aws.amazon.com/incident-manager/latest/userguide/incident-manager-availability-change.html)
- [CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [AWS Systems Manager Automation](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-automation.html)
- [Reliability pillar: failure management](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)

## 🔗 Related topics

- Previous: [116-sli-slo-sla-and-error-budgets](../116-sli-slo-sla-and-error-budgets/README.md)
- Next: [118-disaster-recovery](../118-disaster-recovery/README.md)
- Related: [090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md), [092-cloudtrail](../../10-observability/092-cloudtrail/README.md), [076-sns](../../07-serverless-event-driven/076-sns/README.md), [119-chaos-engineering-with-fis](../119-chaos-engineering-with-fis/README.md)
