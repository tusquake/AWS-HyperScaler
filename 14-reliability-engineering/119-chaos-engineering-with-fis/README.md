# 119. Chaos Engineering with AWS Fault Injection Service (FIS)

> AWS Fault Injection Service (FIS) lets you safely break things on purpose, such as stopping instances or failing a database, to prove your app survives before a real failure does it for you.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** FIS bills per action-minute (a few cents for a short test). The test EC2 instance costs a few cents per hour. Total roughly under $0.50 if cleaned up the same day.

## 🧠 In plain English (real-world analogy)

A building has a **fire alarm and sprinklers**. Do you trust them? The smart move is a **fire drill**: you trigger a small, controlled alarm on a quiet morning, watch who panics, and fix the broken door that did not open.

Chaos engineering is the **fire drill for software**.

- You state a **hypothesis**: "If one web server dies, users will not notice."
- You **inject a fault**: stop one server.
- You **watch**: error rate, latency.
- You have a **kill switch**: if users start suffering, the drill stops at once.
- You **learn and fix**.

| Analogy | FIS term |
|---|---|
| Fire drill plan | Experiment template |
| Trigger the alarm | Action |
| Which floor | Target |
| Emergency stop | Stop condition (CloudWatch alarm) |
| The drill happening | Experiment |
| Written drill role card | IAM experiment role |

**Where the analogy breaks:** in a fire drill nobody gets burned. FIS carries out **real actions on real resources**. If your design is weak, real users in production can feel it. That is why you start in test and keep guardrails.

## 🤔 Why does this exist?

- Systems have hidden weaknesses: a missing retry, a wrong timeout, a single point of failure no one noticed.
- Architecture diagrams show what should happen. Only failure shows what does happen.
- Failover plans that are never exercised often fail when needed (see [118-disaster-recovery](../118-disaster-recovery/README.md)).
- Doing it yourself with scripts is risky: no audit trail, no safe stop, no permission control. FIS adds a managed, audited and permission-controlled way.
- Practising failure builds team confidence and sharpens runbooks ([117-incident-management](../117-incident-management/README.md)).

## ⚡ In one minute

- FIS runs **experiments** built from a reusable **experiment template**: **actions**, **targets**, **stop conditions**, and an **IAM role**.
- Actions exist for EC2, ECS, EKS, RDS, EBS, ElastiCache, DynamoDB, network, API errors, SSM and more.
- **Stop conditions** are CloudWatch alarms. If one fires, FIS halts the experiment.
- You pay per action-minute, per target account. Check the FIS pricing page for rates.
- Always follow the cycle: **steady state, hypothesis, experiment, observe, improve**.
- Start in a **non-production** environment, with a small **blast radius**, and with alarms that can stop the drill.
- FIS can also be reached from **AWS Resilience Hub** ([120](../120-resilience-hub-and-backup-strategy/README.md)).

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Chaos engineering | Testing a system by injecting failures to build confidence. |
| Steady state | The normal healthy behaviour you can measure (e.g. 0.1 percent errors). |
| Hypothesis | Your prediction of what will happen during the fault. |
| Blast radius | How much could be affected if the experiment goes wrong. |
| Experiment template | The blueprint (JSON) of an experiment. |
| Experiment | One run of a template. |
| Action | A fault such as `aws:ec2:stop-instances`. |
| Target | The resources an action hits, picked by ID, tags or filters. |
| Stop condition | CloudWatch alarm that stops the experiment. |
| Experiment role | IAM role FIS assumes to carry out actions. |
| Scenario | A prebuilt set of actions for a common event such as an AZ power interruption (check the console's scenario library for current ones). |
| Game day | A team exercise with a planned failure. |
| Fault injection | Deliberately causing failure. |
| Safeguard | Extra check to prevent harm, such as stop conditions and tags. |

## 🟢 Level 1 - Beginner: the basics

### The five steps of a chaos experiment

```mermaid
flowchart LR
    A[1 Define steady state] --> B[2 Write hypothesis]
    B --> C[3 Inject fault with FIS]
    C --> D[4 Observe metrics]
    D --> E[5 Fix and repeat]
    E -.-> A
```

1. **Steady state:** pick user-facing metrics (success rate, p99 latency, orders per minute).
2. **Hypothesis:** "Stopping one of three web instances will keep success above 99.5 percent."
3. **Inject:** run the FIS experiment.
4. **Observe:** compare metrics to steady state.
5. **Improve:** if the hypothesis failed, you found a bug cheaply. Fix and run again.

### How FIS works under the hood

```mermaid
flowchart LR
    You[You or pipeline] -->|start-experiment| FIS[FIS service]
    FIS -->|assume role| Role[IAM experiment role]
    Role --> T[Targets: EC2, ECS, RDS, network...]
    CW[CloudWatch alarm] -->|stop condition fires| FIS
    FIS --> Log[Logs and CloudTrail]
```

- You start an experiment from a **template**.
- FIS **assumes the IAM role** you named and calls the service APIs to perform the action on the target (for example `StopInstances`). Because it uses a role you control, you decide exactly what FIS may touch.
- Some actions need an agent: for EC2 and ECS stress or network faults, FIS uses **SSM Agent** or the ECS task sidecar path (`aws:ssm:send-command` documents) to run faults inside the machine. Check the action's prerequisites in the docs.
- During the run, FIS watches **stop conditions**. A CloudWatch alarm in ALARM state makes FIS stop the experiment and, for actions with rollback behaviour, restore state where supported (for example instances stopped for a duration are started again).
- Every call shows up in CloudTrail ([092](../../10-observability/092-cloudtrail/README.md)).

### Example actions (IDs are real; verify the full list with `aws fis list-actions`)

| Area | Action ID | Effect |
|---|---|---|
| EC2 | `aws:ec2:stop-instances`, `aws:ec2:terminate-instances` | Stop or terminate instances |
| EC2 | `aws:ec2:send-spot-instance-interruptions` | Simulate Spot interruption notice |
| EC2 API | `aws:ec2:api-insufficient-instance-capacity-error` | Simulate no capacity |
| ECS | `aws:ecs:stop-task`, `aws:ecs:task-cpu-stress`, `aws:ecs:task-network-latency` | Kill tasks, stress, add latency |
| EKS | `aws:eks:pod-delete`, `aws:eks:pod-network-latency` | Delete pods, delay network |
| RDS | `aws:rds:failover-db-cluster`, `aws:rds:reboot-db-instances` | Force a failover or reboot |
| Network | `aws:network:disrupt-connectivity` | Block traffic for a subnet (for example to simulate an AZ network loss) |
| API faults | `aws:fis:inject-api-internal-error`, `...-throttle-error`, `...-unavailable-error` | Make AWS API calls from a role fail |
| Generic | `aws:fis:wait`, `aws:ssm:send-command`, `aws:ssm:start-automation-execution` | Pause, or run your own scripts |

### First hands-on (one small lab)

**Goal:** stop one tagged EC2 instance for 5 minutes and watch it come back. Use a **throwaway** instance only. Region: us-east-1.

Cost: a t3.micro for an hour plus a few action-minutes. Delete after.

**Prepare**

1. Launch a `t3.micro` EC2 instance and tag it `chaos-ready=true` ([034-ec2](../../04-compute/034-ec2/README.md)). Note: a plain instance will not auto-recover from `stop`; FIS restarts it because we ask it to (`startInstancesAfterDuration`).
2. Create a CloudWatch alarm to use as stop condition. For the lab you can use any alarm, for example one on a metric that stays OK. A stop condition is **required** unless you explicitly choose `none`, which is not recommended.
3. Create the IAM role. Trust policy lets `fis.amazonaws.com` assume it:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "fis.amazonaws.com"},
    "Action": "sts:AssumeRole"
  }]
}
```

Permissions policy (minimum for this lab):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["ec2:StopInstances", "ec2:StartInstances", "ec2:DescribeInstances"],
    "Resource": "*"
  }]
}
```

(In real accounts, restrict `Resource` to tagged instances using a condition on `aws:ResourceTag/chaos-ready`.)

**Create the template (Console)**: FIS console > Experiment templates > Create. Add action `aws:ec2:stop-instances`, duration 5 minutes, target by tag `chaos-ready=true`, mode `COUNT(1)`. Add the stop condition alarm and the role.

**CLI equivalent.** Save as `template.json`:

```json
{
  "description": "Stop one chaos-ready instance for 5 minutes",
  "targets": {
    "ec2-instances": {
      "resourceType": "aws:ec2:instance",
      "resourceTags": {"chaos-ready": "true"},
      "selectionMode": "COUNT(1)"
    }
  },
  "actions": {
    "stop-instance": {
      "actionId": "aws:ec2:stop-instances",
      "description": "Stop selected instance",
      "parameters": {"startInstancesAfterDuration": "PT5M"},
      "targets": {"Instances": "ec2-instances"}
    }
  },
  "stopConditions": [
    {"source": "aws:cloudwatch:alarm",
     "value": "arn:aws:cloudwatch:us-east-1:123456789012:alarm:my-stop-alarm"}
  ],
  "roleArn": "arn:aws:iam::123456789012:role/my-fis-role",
  "tags": {"Name": "stop-one-instance"}
}
```

```bash
aws fis create-experiment-template --cli-input-json file://template.json --region us-east-1
aws fis start-experiment --experiment-template-id EXT123EXAMPLE --region us-east-1
aws fis get-experiment --id EXP123EXAMPLE --region us-east-1
```

✅ You should see: the experiment state goes `initiating`, `running`, then `completed`. In the EC2 console the instance shows `stopping`, `stopped`, and 5 minutes later `running` again.

**What just happened?** FIS assumed your role, found instances with the tag, chose one at random (`COUNT(1)`), called `StopInstances`, waited 5 minutes, and called `StartInstances`. If your alarm had fired, FIS would have halted the experiment. Every API call is in CloudTrail under the FIS role session.

## 🟡 Level 2 - Practitioner: using it for real

### Template building blocks in detail

| Part | Options and notes |
|---|---|
| Targets | Select by `resourceArns`, `resourceTags`, `filters` (for example a particular AZ or state). `selectionMode`: `ALL`, `COUNT(n)`, `PERCENT(n)`. |
| Actions | Run **sequentially** using `startAfter`, or **in parallel**. Each has a duration for time-based faults. |
| Stop conditions | CloudWatch alarms (up to the documented limit per template). Choose alarms on user-facing metrics. |
| Role | One role per template or per team. Least privilege. |
| Logging | Send experiment logs to CloudWatch Logs or S3. |
| Report | You can configure experiment reports for evidence (check docs for availability). |
| Safe mode | A safeguard to prevent experiments during a window (check current docs). |

### Mini scenario 1: web tier survives losing an instance

Set up: ALB, an Auto Scaling group of 3 instances in 3 AZs ([041-auto-scaling-groups](../../04-compute/041-auto-scaling-groups/README.md)).

- Hypothesis: "Terminating 1 of 3 instances keeps ALB 5xx under 0.5 percent and a replacement launches in under 5 minutes."
- Action: `aws:ec2:terminate-instances`, target filtered by the ASG tag, `COUNT(1)`.
- Stop condition: alarm on ALB 5xx above 5 percent.
- Observe: dashboard of `HealthyHostCount`, 5xx, p99 latency.
- Typical finding: health check grace period is too long, so traffic reaches a booting instance. Fix the grace period and the health check path.

### Mini scenario 2: database failover

Hypothesis: "Forcing an Aurora writer failover causes less than 60 seconds of errors and the app reconnects without a restart."

- Action: `aws:rds:failover-db-cluster` targeting the cluster.
- Typical finding: the app caches the writer IP or uses a long DNS TTL, or the connection pool does not retry. Fix with the cluster endpoint, short TTL, retries with backoff and jitter ([054-aurora](../../05-storage-and-databases/054-aurora/README.md)).

### Mini scenario 3: simulate an AZ going dark

Use the network action `aws:network:disrupt-connectivity` on the subnets of one AZ for 10 minutes. This blocks traffic of subnets in that AZ so you can see if the rest of the stack carries the load. Check the action parameters (scope `all`, `availability-zone`, etc.) in the docs before using. Also the **scenario library** in the console offers prebuilt scenarios such as an AZ availability or power interruption experiment; look at the current list in the FIS console as these evolve.

### Mini scenario 4: dependency failure without breaking AWS

`aws:fis:inject-api-throttle-error` and `...-unavailable-error` make API calls fail for a role you choose (supported services only). Use them to test how your code handles `ThrottlingException` or a dependency being unavailable, for example when calling DynamoDB or EC2 APIs. Verify supported services in the docs.

### Integrations

| Service | How it connects |
|---|---|
| CloudWatch | Stop conditions, dashboards, synthetic canaries ([094](../../10-observability/094-synthetics-and-canaries/README.md)) as continuous steady-state checks |
| EventBridge | Experiment state change events |
| SSM | Run custom failure scripts or Automation |
| CodePipeline / CI | Run experiments after deploy as a gate ([085](../../09-cicd/085-codepipeline-and-codedeploy/README.md)) |
| Resilience Hub | Recommends and runs FIS experiments based on your RTO and RPO policy ([120](../120-resilience-hub-and-backup-strategy/README.md)) |
| EKS | Pod faults via the FIS pod actions; needs service account and RBAC setup |
| CloudTrail | Audit trail of every fault |
| X-Ray / Application Signals | See which hop broke ([091](../../10-observability/091-xray-and-tracing/README.md)) |

### Pricing model

- You are charged **per action-minute**, based on how long each action runs and on the number of target accounts (multi-account experiments). Check the FIS pricing page for the current rate.
- Short experiments cost cents. Long soak tests with many actions cost more.
- You also pay for any resources you create for the test and for CloudWatch alarms and logs.

### Monitoring and evidence

- Build a **dashboard** with the steady-state metrics before you start; screenshot or export it for the report.
- Turn on experiment logging to CloudWatch Logs.
- Keep a short written record: hypothesis, result, surprise, fix, owner. This becomes input to your postmortem culture.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Experiment status `failed` with an `AccessDenied` reason | Role lacks permission for the action | Add the specific permission listed in the action's docs to the experiment role |
| Targets resolved to zero resources | Tag mismatch or filter wrong, wrong Region | Verify tags and Region; use `get-experiment` target info |
| Experiment stopped early | A stop condition alarm went to ALARM | Check whether alarm is too sensitive, or you found a real problem |
| EC2 or ECS stress action does nothing | SSM Agent missing, instance role lacks SSM permissions, task sidecar not configured | Install and register SSM Agent, attach `AmazonSSMManagedInstanceCore` ([039](../../04-compute/039-ssm-session-manager/README.md)) |
| Stop condition rejected | Alarm in another Region, or in INSUFFICIENT_DATA | Use an alarm in the same Region; make sure it has data |
| Stopped instance never returns | You did not set `startInstancesAfterDuration` | Start manually, update template |

## 🔴 Level 3 - Architect: designing with it

### Where chaos fits in a reliability programme

```mermaid
flowchart TD
    A[Set SLOs] --> B[Design for failure]
    B --> C[Resilience Hub assessment]
    C --> D[Chaos experiments in staging]
    D --> E[Fix gaps]
    E --> F[Game day in production with guardrails]
    F --> G[Continuous experiments in pipeline]
    G --> A
```

See [116-sli-slo-sla-and-error-budgets](../116-sli-slo-sla-and-error-budgets/README.md): the error budget tells you **when** you can afford an experiment in production. If the budget is nearly spent, pause chaos.

### Maturity ladder

| Stage | What you do |
|---|---|
| 1 | Manual game day in dev, one fault, team watches |
| 2 | Repeatable FIS templates in staging, stop conditions, written hypotheses |
| 3 | Experiments after each major release in a pipeline |
| 4 | Controlled production experiments in low traffic windows |
| 5 | Continuous, automated experiments with automatic rollback |

Do not skip stages.

### Design patterns

| Pattern | Idea |
|---|---|
| Template library as code | Store FIS templates in CloudFormation, CDK or Terraform and version them ([079](../../08-infrastructure-as-code/079-cloudformation/README.md)) |
| Tag-based opt-in | Only resources tagged `chaos-ready=true` can be targeted; IAM conditions enforce it |
| Central experiment account | Use FIS multi-account experiments with a management account and target account roles |
| Steady-state via canaries | Synthetics canaries give continuous user-view health during the test |
| Progressive blast radius | `COUNT(1)`, then `PERCENT(25)`, then a full AZ |
| Pre-mortem | Use experiments to rehearse the failures you fear most before launch |

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| AWS FIS | Native, IAM controlled, audited, stop conditions, many AWS actions | AWS-only targets (plus SSM for inside-host) | AWS-centred workloads |
| Chaos Mesh / Litmus on Kubernetes | Rich Kubernetes faults, open source | You run it and secure it | Heavy Kubernetes teams, multi-cloud |
| Gremlin / commercial tools | Rich UI, multi-platform | License cost, an agent to trust | Large orgs wanting a product |
| Home-grown scripts | Total control | No guardrails, poor audit | Avoid except for tiny tests |
| Resilience Hub driven tests | Tied to RTO and RPO policy | Needs defined application | Compliance-driven resilience evidence |

### HA, DR and SLA link

Chaos engineering **verifies** HA and DR claims. Examples:

- Prove a Multi-AZ design with an AZ-level fault.
- Prove cross-Region failover by running a game day that actually shifts traffic ([118](../118-disaster-recovery/README.md)).
- Measure real RTO and RPO and compare them to policy.

FIS does not itself provide SLA. It provides evidence.

### Security and IAM

- The **experiment role** is powerful: it can stop or break resources. Restrict it with least privilege, resource tags and conditions, and limit who can pass it (`iam:PassRole`).
- Separate permissions: who can **create** templates, who can **start** experiments, who can **edit** stop conditions. Prefer a small group.
- Use SCPs ([016](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)) to block FIS in accounts that must never run it (for example, regulated production), or allow it only in specific OUs.
- Experiments are audited in CloudTrail. Alert on experiment starts in production so on-call is not surprised.
- Never use production data accounts without data owner sign-off.

### Networking considerations

Network faults such as `aws:network:disrupt-connectivity` change NACL-style behaviour on subnets for a period. Make sure other critical traffic (for example SSM connectivity you need to debug) is not unintentionally cut, and understand the scope parameter before running it. Keep a manual path to end the experiment (`stop-experiment`).

### Cost levers

1. Short durations.
2. Run in staging that is scaled down but topologically similar.
3. Clean up test resources after a game day.
4. Avoid duplicate alarms and verbose logs.
5. Schedule experiments, not leave long-running faults.

### Quotas and limits

FIS has quotas such as the number of templates, actions per template, targets per template, concurrent experiments, and stop conditions. These values change. Check the FIS quotas page and Service Quotas before building large libraries or running many experiments in parallel.

### When NOT to use chaos engineering

- A system with no monitoring: you will not see what happened.
- A system that already fails often in normal conditions: fix basics first.
- During peak business events or when the error budget is exhausted.
- If no one is ready to watch and respond.
- On shared resources that other teams depend on without telling them.

### Equivalents

| Concept | AWS | GCP | Azure |
|---|---|---|---|
| Managed fault injection | FIS | (no native equivalent; Chaos Mesh, Gremlin, Litmus) | Azure Chaos Studio |
| Resilience assessment | Resilience Hub | Cloud Architecture Center guidance | Azure Resilience / Chaos Studio |

### Anti-patterns

- Running in production first, with no stop conditions.
- Experiments without a hypothesis (just "breaking stuff").
- Surprising the on-call team.
- Using `none` as the stop condition.
- Over-powerful experiment role (`*:*`).
- Finding problems and never fixing them.
- Running chaos as a one-time event instead of a habit.

## 🌍 Real-world example

**Story:** A payments company runs a web tier and an API tier on ECS Fargate with Aurora, across 3 AZs, at about 2,000 requests per second. They claim "we survive an AZ loss". Nobody has tested it.

Game day plan:

```mermaid
flowchart LR
    S[Steady state: success at least 99.95 percent, p99 under 400 ms] --> H[Hypothesis: AZ loss keeps success above 99.5 percent]
    H --> F[FIS: disrupt subnets in AZ-a for 10 min, plus Aurora failover if writer is there]
    F --> O[Observe dashboard and canaries]
    O --> R[Result and fixes]
```

What happened:

1. Template: `aws:network:disrupt-connectivity` on the AZ-a private subnets for 10 minutes, and `aws:ecs:stop-task` on a sample of tasks. Stop condition: success rate alarm below 98 percent.
2. Results: success dipped to 97.2 percent for 90 seconds, then recovered. The alarm at 98 percent stopped the experiment early, as designed.
3. Root causes found: (a) the ALB deregistration delay was 300 seconds so connections stuck to dead targets, (b) one service pinned its database connection to the writer IP, (c) the Fargate service had only 2 tasks per AZ, so the survivors were overloaded.
4. Fixes: deregistration delay 30 seconds, use cluster endpoint with retries, scale to 4 tasks minimum with target tracking.
5. Rerun: the lowest success rate dropped from 97.2 percent to 99.7 percent. Hypothesis confirmed.
6. Cost of the whole exercise: a few dollars of FIS action-minutes plus staff time. The first real AZ event six months later caused no customer-visible incident.

## 🧹 Clean up

```bash
aws fis list-experiment-templates --region us-east-1
aws fis delete-experiment-template --id EXT123EXAMPLE --region us-east-1
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0 --region us-east-1
aws cloudwatch delete-alarms --alarm-names my-stop-alarm --region us-east-1
```

Also delete the IAM role `my-fis-role` and any logging buckets or log groups you created. Confirm no experiment is still `running`:

```bash
aws fis list-experiments --region us-east-1
```

## ⚠️ Common mistakes

1. No stop condition, or a stop condition on the wrong metric.
2. Running first in production.
3. No hypothesis or steady-state metrics, so you cannot judge the result.
4. Overly broad targets (`ALL`) on the first run.
5. Missing SSM Agent for in-host actions.
6. Forgetting to tell the on-call and stakeholders.
7. Experiment role with admin rights.
8. Running chaos when the error budget is already spent.

## ✅ Check yourself

**Beginner**

1. What is the difference between an experiment template and an experiment?
2. What is a stop condition?
3. Why write a hypothesis?

**Architect**

4. How do you make sure only approved resources can be hit by FIS?
5. How would you decide whether to run a production experiment this week?

<details>
<summary>Answers</summary>

1. A template is the reusable blueprint (actions, targets, stop conditions, role). An experiment is one run of it.
2. A CloudWatch alarm that makes FIS stop the experiment when a threshold is crossed.
3. It gives a clear pass or fail and teaches you something regardless of the outcome.
4. Tag-based opt-in plus IAM conditions on the experiment role, `iam:PassRole` limits, SCPs, and reviewed templates in version control.
5. Check the error budget, recent incidents, monitoring and on-call readiness, change freeze calendars, and prior staging results. If the budget is low or the team is not ready, skip it.
</details>

## 🎤 Interview questions

<details>
<summary>1. What is chaos engineering and why do it?</summary>
Deliberately injecting controlled failures to learn how a system behaves, to find weaknesses before real incidents and to verify resilience claims.
</details>

<details>
<summary>2. How does FIS keep experiments safe?</summary>
IAM role scoping, targets selected by tags and filters, stop conditions on CloudWatch alarms, logging and CloudTrail audit, and the ability to stop manually.
</details>

<details>
<summary>3. Give an example of a good first experiment.</summary>
Terminate one instance in a multi-instance Auto Scaling group in staging, with a hypothesis about error rate and recovery time, and an ALB 5xx alarm as the stop condition.
</details>

<details>
<summary>4. How is FIS priced?</summary>
Per action-minute per target account, with no upfront fee. Short experiments are very cheap. Check the pricing page for current rates.
</details>

<details>
<summary>5. How does FIS relate to Resilience Hub?</summary>
Resilience Hub assesses an application against RTO and RPO policies and recommends fixes and FIS experiments to validate them.
</details>

## 📚 Official docs

- [What is AWS Fault Injection Service?](https://docs.aws.amazon.com/fis/latest/userguide/what-is.html)
- [FIS actions reference](https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html)
- [FIS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/fis/)
- [Reliability pillar: test reliability](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/test-reliability.html)

## 🔗 Related topics

- Previous: [118-disaster-recovery](../118-disaster-recovery/README.md)
- Next: [120-resilience-hub-and-backup-strategy](../120-resilience-hub-and-backup-strategy/README.md)
- Related: [041-auto-scaling-groups](../../04-compute/041-auto-scaling-groups/README.md), [090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md), [116-sli-slo-sla-and-error-budgets](../116-sli-slo-sla-and-error-budgets/README.md), [129-high-availability-and-multi-region](../../16-architecture-and-migration/129-high-availability-and-multi-region/README.md)
