# 041. Auto Scaling Groups

> An Auto Scaling group keeps the right number of EC2 instances running across Availability Zones, replacing unhealthy ones and adding or removing capacity as demand changes.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Roughly $0.02 to $0.10 (two tiny instances for under an hour, and a load balancer if you add one); delete at the end

## 🧠 In plain English (real-world analogy)

Think of a **supermarket that opens checkout lanes based on queue length**.

- The manager sets rules: "always keep at least 2 lanes open, never more than 10".
- If the queue gets long, another lane opens. If the queue is short, a lane closes.
- If a cashier suddenly falls ill, the manager brings in a replacement so the number of open lanes stays right.
- The shop has branches in several buildings (AZs), and the manager spreads the lanes across them so a power cut in one building does not close everything.
- Each lane is set up the same way, from a standard checklist (the launch template).

| Analogy | AWS term |
|---|---|
| The manager | Auto Scaling group (ASG) |
| Checkout lane | EC2 instance |
| Standard setup checklist | Launch template ([040](../040-launch-templates/README.md)) |
| Minimum and maximum lanes | Min size and max size |
| How many lanes we want right now | Desired capacity |
| Queue length | A metric (CPU, requests per target, queue depth) |
| Rule "open a lane when queue is long" | Scaling policy |
| Checking a cashier is well | Health check |
| Different buildings | Availability Zones |

**Where the analogy breaks:** lanes open in about a minute or several, not instantly. An instance must launch, boot, run user data and pass health checks. That delay (warm-up) is the main thing to design around.

## 🤔 Why does this exist?

- A fixed number of servers is either too few (slow site at peak) or too many (money wasted at night).
- Servers fail. Someone must notice and replace them, ideally without a person being woken.
- Traffic spikes are unpredictable (a news story, a sale).
- You want servers spread across AZs automatically for resilience.
- You need a safe way to roll out new images and settings.

## ⚡ In one minute

- An **Auto Scaling group (ASG)** is a managed fleet of EC2 instances built from a **launch template**.
- You set **min**, **max** and **desired** capacity. The group launches or terminates instances to match desired, always within min and max.
- It spreads instances across the **subnets/AZs** you choose and rebalances.
- **Health checks** (EC2 status, and optionally load balancer health) replace unhealthy instances.
- **Scaling policies** change desired capacity automatically: **target tracking** (easiest), **step**, **simple**, **scheduled** and **predictive**.
- **Instance refresh** rolls out a new template version across the fleet.
- The ASG itself is **free**; you pay for the instances and other resources.
- It works best with **stateless** instances behind a **load balancer**.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| ASG | Auto Scaling group: the fleet manager. |
| Desired capacity | The number of instances the group is trying to have right now. |
| Min / Max size | The lowest and highest the group may go. |
| Launch template | The recipe for each instance ([040](../040-launch-templates/README.md)). |
| Scaling policy | A rule that changes desired capacity. |
| Target tracking | "Keep average CPU near 50%": AWS does the maths. |
| Step scaling | Different sizes of change depending on how far over a threshold you are. |
| Scheduled action | Change capacity at set times. |
| Predictive scaling | Forecasts load from history and scales ahead of time. |
| Cooldown / warm-up | Time to wait so a new instance's effect shows up before scaling again. |
| Health check grace period | Time after launch before health checks can fail an instance. |
| Instance refresh | Rolling replacement of instances to pick up changes. |
| Lifecycle hook | A pause point at launch or terminate for custom actions. |
| Warm pool | Pre-initialised spare instances for faster scale-out. |
| Termination policy | Rule for which instance to remove first. |
| Instance protection | Flag that stops an instance being removed on scale-in. |
| Target group | The load balancer's list of targets that an ASG registers instances into. |
| Capacity rebalance | Replace Spot instances at risk before they are interrupted. |

## 🟢 Level 1 - Beginner: the basics

### How an ASG works under the hood

An ASG is a **control loop**. Every minute or so it compares **what you want** with **what exists** and fixes the difference.

1. You define min, max, desired, the launch template and subnets.
2. The group launches instances until the count equals **desired**, spreading them across AZs.
3. It checks the health of each instance. If one is **unhealthy**, it terminates it and launches a replacement.
4. If a scaling policy changes **desired**, the loop launches or terminates instances to match.
5. If the AZs become unbalanced (for example after an AZ outage), it **rebalances**: launches in the under-used AZ first, then terminates in the over-used one.
6. When scaling in, it picks instances by its **termination policy**, and (with a load balancer) waits for connections to drain first.

```mermaid
flowchart LR
    CW[CloudWatch metric: CPU or requests] --> POL[Scaling policy]
    POL -->|changes desired capacity| ASG[Auto Scaling group]
    ASG -->|launch or terminate| EC2[Instances across AZs]
    EC2 -->|register| TG[Target group]
    ALB[Load balancer] --> TG
    TG -->|health status| ASG
```

### Min, max, desired explained

| Setting | Example | Meaning |
|---|---|---|
| Min | 2 | Never fewer than 2. Gives HA (2 AZs). |
| Max | 6 | Never more than 6. A cost safety cap. |
| Desired | 2 | The target count right now. Scaling policies change this. |

If desired is 2 and one instance dies, the group launches another. If CPU rises and a policy sets desired to 4, it launches two more. Max stops runaway cost; min keeps you available.

### Health checks

| Type | How it checks | Notes |
|---|---|---|
| EC2 (default) | The EC2 status checks | Detects dead hardware or OS, not a stuck app |
| ELB | Load balancer target health | Detects app failures. Turn on when you use a load balancer |
| VPC Lattice | Lattice target group health | For Lattice users |
| Custom | You call `SetInstanceHealth` | For your own checks |

The **health check grace period** (default 300 seconds) gives a new instance time to boot before health checks can mark it bad. Set it to a bit more than your boot-to-ready time.

### Hands-on lab (about 15 minutes)

**Region: `us-east-1`.** **Cost:** two `t3.micro` instances for under an hour, about a cent. We skip a load balancer to keep cost near zero. Needs a launch template: use `web-server-lt` from [040](../040-launch-templates/README.md) (or any template with an AMI, type and no subnet).

Goal: create a group of 2, kill an instance and watch it heal, then scale to 3.

#### Console steps

1. **EC2** then **Auto Scaling Groups** then **Create Auto Scaling group**.
2. Name `my-first-asg`. Choose the launch template `web-server-lt`, version **Default**. Next.
3. **Network:** VPC = default; select **two or three subnets in different AZs**. Next.
4. **Load balancing:** No load balancer for now. **Health checks:** keep EC2. Next.
5. **Group size:** Desired `2`, Min `2`, Max `4`. **Scaling policies:** None for now. Next.
6. Skip notifications. Add tag `Name=asg-instance` with **Tag new instances**. Create.

#### CLI steps

```bash
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name my-first-asg \
  --launch-template LaunchTemplateName=web-server-lt,Version='$Default' \
  --min-size 2 --max-size 4 --desired-capacity 2 \
  --vpc-zone-identifier "subnet-0abc1234def567890,subnet-0def4567abc123890" \
  --tags Key=Name,Value=asg-instance,PropagateAtLaunch=true

aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names my-first-asg \
  --query 'AutoScalingGroups[0].Instances[].[InstanceId,AvailabilityZone,LifecycleState,HealthStatus]' \
  --output table
```

Now test healing. Terminate one instance by hand:

```bash
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0
aws autoscaling describe-scaling-activities --auto-scaling-group-name my-first-asg --max-items 3
```

Then change desired:

```bash
aws autoscaling set-desired-capacity --auto-scaling-group-name my-first-asg --desired-capacity 3
```

✅ **You should see:**

- Two instances in different AZs, state `InService`, health `Healthy`.
- After the manual termination, a scaling activity `Launching a new EC2 instance` with the reason "an instance was taken out of service in response to an EC2 health check" (within a minute or two).
- After setting desired to 3, a third instance appears.

**What just happened?**

1. The group's loop saw the count (1) below desired (2) after you killed an instance, and launched a replacement from the launch template.
2. You changed desired by hand; scaling policies do the same thing automatically.
3. Instances were spread across the subnets you selected, one per AZ first.

You can see the history in **Activity** tab of the group.

## 🟡 Level 2 - Practitioner: using it for real

### Scaling policies: choosing

| Policy | How it works | Choose when |
|---|---|---|
| **Target tracking** | You pick a metric and a target ("CPU 50%", "1,000 requests per target"). ASG creates alarms and adjusts proportionally. | Default choice for most fleets |
| **Step scaling** | You define alarm thresholds and how many instances to add at each step. | You need fine control or non-proportional response |
| **Simple scaling** | Old style: one alarm, one change, then wait for cooldown. | Rarely; prefer step |
| **Scheduled** | Set min/max/desired at given times (cron). | Known patterns (business hours, a launch at 09:00) |
| **Predictive** | Machine-learning forecast from up to 14 days of history; scales ahead of load. | Regular daily/weekly cycles with slow-booting instances |

Target tracking example (keep average CPU about 50%):

```bash
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name my-first-asg \
  --policy-name cpu50 \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": { "PredefinedMetricType": "ASGAverageCPUUtilization" },
    "TargetValue": 50.0
  }'
```

For web apps behind an Application Load Balancer, a better metric is **requests per target**:

```bash
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name my-first-asg \
  --policy-name rps-per-target \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ALBRequestCountPerTarget",
      "ResourceLabel": "app/my-alb/0123456789abcdef/targetgroup/my-tg/0123456789abcdef"
    },
    "TargetValue": 500.0
  }'
```

How target tracking behaves: it **scales out quickly** when the metric is above target and **scales in slowly** (it avoids flapping). It creates CloudWatch alarms for you; do not edit or delete them.

Choose a metric that **changes in proportion to the number of instances** (CPU, requests per target, queue length per instance). A metric like "total requests" does not shrink as you add instances, so target tracking cannot use it.

### Queue-based scaling (backlog per instance)

For workers reading from SQS, scale on **backlog per instance** (visible messages divided by running instances), not CPU. Publish a custom metric (or use metric math) and track a target like "100 messages per instance". This keeps queue wait times steady.

### Scheduled actions

```bash
aws autoscaling put-scheduled-update-group-action \
  --auto-scaling-group-name my-first-asg \
  --scheduled-action-name weekday-morning \
  --recurrence "0 8 * * 1-5" \
  --min-size 4 --desired-capacity 4
```

Cron times are in UTC unless you give `--time-zone`. Scheduled actions and target tracking can coexist: schedule raises the **floor**, target tracking handles the rest.

### Warm-up, cooldown and grace period

| Setting | Purpose | Tip |
|---|---|---|
| Health check grace period | Do not mark new instances unhealthy while booting | Slightly above boot-to-ready time |
| Default instance warm-up | Time before a new instance's metrics count toward the group average | Prevents over-scaling; match start-up time |
| Default cooldown | Wait after a simple-scaling action | Not used by target tracking in the same way |
| Warm pool | Keep pre-initialised stopped or running spare instances | Cuts scale-out time when boot is slow |

Too short a warm-up makes the group think load is still high (the new instance is not yet working) and launch too many. Too long makes it slow to react.

### Load balancer integration

Attach the ASG to a **target group** (Application or Network Load Balancer) so new instances register automatically and removed ones are **deregistered with connection draining**.

```bash
aws autoscaling attach-load-balancer-target-groups \
  --auto-scaling-group-name my-first-asg \
  --target-group-arns arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/my-tg/0123456789abcdef

aws autoscaling update-auto-scaling-group --auto-scaling-group-name my-first-asg \
  --health-check-type ELB --health-check-grace-period 180
```

Set the target group's **deregistration delay** (default 300 seconds) to match how long your longest requests take.

### Instance refresh (rolling updates)

After you change the launch template (new AMI or settings):

```bash
aws autoscaling start-instance-refresh \
  --auto-scaling-group-name my-first-asg \
  --preferences '{"MinHealthyPercentage":90,"InstanceWarmup":120,"CheckpointPercentages":[20,100],"CheckpointDelay":300}'

aws autoscaling describe-instance-refreshes --auto-scaling-group-name my-first-asg
```

- **MinHealthyPercentage** (for example 90) caps how many may be replaced at once.
- **Checkpoints** pause after a fraction (20%) so you can check the new instances.
- **Automatic rollback** and **alarm-based failure detection** can stop and revert a bad rollout (configure alarm specifications in the refresh preferences; see the instance refresh doc for the exact fields).
- Also available: **skip matching** (do not replace instances already on the desired version) and **maximum healthy percentage** for surge-style (launch before terminate).

### Lifecycle hooks

A hook **pauses** an instance in `Pending:Wait` (launch) or `Terminating:Wait` (terminate) so custom work can happen: register with a service, pull config, drain a job, upload logs. Notify through EventBridge, SNS or SQS, then call `complete-lifecycle-action` to continue (or let the timeout decide `CONTINUE` or `ABANDON`).

```bash
aws autoscaling put-lifecycle-hook \
  --auto-scaling-group-name my-first-asg \
  --lifecycle-hook-name drain-on-terminate \
  --lifecycle-transition autoscaling:EC2_INSTANCE_TERMINATING \
  --heartbeat-timeout 300 --default-result CONTINUE
```

### Mixed instances and Spot

```json
{
  "LaunchTemplate": {
    "LaunchTemplateSpecification": { "LaunchTemplateId": "lt-0123456789abcdef0", "Version": "$Default" },
    "Overrides": [
      { "InstanceType": "m7g.large" }, { "InstanceType": "m6g.large" },
      { "InstanceType": "c7g.xlarge" }, { "InstanceType": "m7i.large" }
    ]
  },
  "InstancesDistribution": {
    "OnDemandBaseCapacity": 2,
    "OnDemandPercentageAboveBaseCapacity": 25,
    "SpotAllocationStrategy": "price-capacity-optimized"
  }
}
```

This says: 2 instances On-Demand always, then 25% On-Demand and 75% Spot above that, picking Spot pools that are cheap and deep. Overrides are different instance types (or use `InstanceRequirements` from the template, see [040](../040-launch-templates/README.md)). Mixing x86 and Arm in one group needs matching AMIs per type, which overrides can supply. Turn on **Capacity Rebalancing** so the group launches a replacement when AWS signals a Spot instance is at elevated interruption risk. More in [035](../035-instance-types-and-purchasing-options/README.md).

### Termination policies

Default policy: balance AZs first, then choose instances using the oldest launch template/configuration, then closest to the next billing hour. Other choices: `OldestInstance`, `NewestInstance`, `OldestLaunchTemplate`, `AllocationStrategy`. Combine with **instance scale-in protection** for instances processing long jobs.

### Suspend processes (for debugging)

You can suspend processes like `Launch`, `Terminate`, `HealthCheck`, `ReplaceUnhealthy`, `AZRebalance`, `AlarmNotification`, `ScheduledActions`. Useful while investigating a broken instance (suspend `ReplaceUnhealthy`), but **always resume**: a forgotten suspension is a classic outage.

```bash
aws autoscaling suspend-processes --auto-scaling-group-name my-first-asg --scaling-processes ReplaceUnhealthy
aws autoscaling resume-processes  --auto-scaling-group-name my-first-asg --scaling-processes ReplaceUnhealthy
```

### Mini scenario 1: web tier behind an ALB

Min 2, max 12, three AZs. Target tracking on `ALBRequestCountPerTarget` = 800. Health check type ELB with a 180-second grace period. Deregistration delay 60 seconds. Result: the fleet grows during traffic peaks and shrinks overnight; unhealthy instances are replaced automatically.

### Mini scenario 2: batch workers from SQS

Min 0, max 30. Scale on "messages per instance" = 50. Lifecycle hook on terminate gives a worker 120 seconds to finish the current job. Scale-in protection while a job is running (the worker sets it through the API). Cost at idle: zero instances.

### Mini scenario 3: scheduled peak plus target tracking

Every weekday at 08:00 UTC a sales team starts. Schedule raises min to 6 at 07:45. Target tracking handles anything above. At 19:00 a schedule lowers min back to 2. Instances are already running when the rush arrives, avoiding slow-start pain.

### Integrations

| Service | Role |
|---|---|
| Launch templates | The instance recipe ([040](../040-launch-templates/README.md)) |
| ALB / NLB target groups | Traffic distribution and health |
| CloudWatch | Metrics, alarms, logs |
| SQS / SNS / EventBridge | Queue scaling, notifications, lifecycle events |
| Systems Manager | Patching, sessions ([039](../039-ssm-session-manager/README.md)) |
| EC2 Image Builder | New AMIs for refresh |
| CloudFormation / Terraform | Define groups as code; `UpdatePolicy` for rolling updates |
| ECS / EKS | Capacity providers and node groups are ASGs underneath |
| AWS Backup / DLM | Not typically; keep instances stateless |
| Application Auto Scaling | A sibling for non-EC2 targets (ECS, DynamoDB, Lambda concurrency) |

### Pricing model

- **No charge for Auto Scaling groups or scaling policies.**
- You pay for instances (per the purchase option), EBS, load balancers, public IPv4, data transfer, CloudWatch detailed monitoring if enabled (basic monitoring is on by default for ASG metrics; group metrics collection is free).
- Predictive scaling is available with no extra fee (you pay for the capacity it launches); check the pricing page for the current statement.
- Warm pools: you pay for stopped instances' EBS, and for running instances if you keep them running.
- Cost control levers: max size cap, schedules, right-sized types, Spot, scale-in policy.

### Monitoring

Enable **group metrics** (`GroupDesiredCapacity`, `GroupInServiceInstances`, `GroupTotalInstances`, `GroupPendingInstances`, `GroupTerminatingInstances`, `GroupMinSize`, `GroupMaxSize`):

```bash
aws autoscaling enable-metrics-collection --auto-scaling-group-name my-first-asg --granularity "1Minute"
```

Watch also: instance CPU, target group `HealthyHostCount` and `TargetResponseTime`, `UnHealthyHostCount`, ASG **Activity history**. Alert when `GroupInServiceInstances` is below min for more than a few minutes, and when the group sits **at max** (you need a higher cap or a faster app).

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Instances launch then terminate repeatedly | Health check fails (grace period too short, app not ready, SG blocks LB) | Increase grace period; check app logs; allow ALB to instances in SG |
| `Launching a new EC2 instance: Failed ... InsufficientInstanceCapacity` | No capacity for that type in that AZ | Add instance types/AZs; use mixed policy |
| `You have requested more instances than your current vCPU limit` | Service quota | Request quota increase |
| `Failed ... The security group does not exist` / `Invalid IAM Instance Profile` | Deleted resources referenced by template | Fix the template and use a new version |
| `Client.InternalError: Client error on launch` | Encrypted volume/KMS permissions for the Auto Scaling service-linked role | Allow the role `AWSServiceRoleForAutoScaling` on the KMS key |
| Group does not scale in | A policy or schedule keeps desired high; scale-in protection; min reached | Check policies, protection, and alarm state |
| Over-scales on spike | Warm-up too short, metric not proportional | Set warm-up; use a better metric |
| Not spreading across AZs | Only one subnet, or AZ imbalance during capacity issues | Add subnets in more AZs; check activity |
| Instance refresh stuck | Health or min-healthy never met | Check warm-up, health, checkpoints; cancel and fix |
| User data not applied after template change | Instances not replaced | Run instance refresh |

## 🔴 Level 3 - Architect: designing with it

### Reference architecture

```mermaid
flowchart TD
    U[Users] --> R53[Route 53]
    R53 --> ALB[Application Load Balancer in public subnets]
    ALB --> TG[Target group]
    subgraph ASG[Auto Scaling group min 3 max 30 across 3 AZs]
      A1[Instance AZ-a]
      A2[Instance AZ-b]
      A3[Instance AZ-c]
    end
    TG --> A1
    TG --> A2
    TG --> A3
    A1 --> DB[(Aurora or RDS Multi-AZ)]
    A2 --> DB
    A3 --> DB
    CW[CloudWatch] --> POL[Target tracking and scheduled actions]
    POL --> ASG
    LT[Launch template and golden AMI] --> ASG
```

### Capacity design

1. **Min = enough to survive an AZ loss.** With 3 AZs and N instances per AZ, losing one AZ leaves 2N. If peak load needs 6 instances, set the floor to 9 (3 per AZ) so the remaining 6 can carry it.
2. **Max = cost and quota cap.** Set it from business tolerance and the vCPU quota, not "infinity".
3. **Headroom:** target tracking at 50-60% CPU leaves room for spikes while new instances boot.
4. **Boot time budget:** total time = launch (about 30 s) + OS boot + user data + app start + health-check pass. Bake AMIs ([036](../036-amis-and-user-data/README.md)) to shrink it. Use warm pools if still slow.
5. **Burst tolerance:** if load can jump 5x in 2 minutes and boot takes 4 minutes, scaling alone cannot save you: use a larger floor, predictive or scheduled scaling, caching/CDN, or a queue to absorb spikes.

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Target tracking | Simple, self-tuning | Less control; reacts after load rises | Most cases |
| Step scaling | Precise control | More tuning, more alarms | Spiky or special metrics |
| Scheduled | Predictable, ahead of time | Must know the pattern | Business-hour apps |
| Predictive | Scales before load | Needs history; regular patterns only | Daily/weekly cycles with slow boot |
| Warm pool | Fast scale-out | Extra cost, complexity | Slow-booting apps |
| Mixed On-Demand/Spot | Big saving | Interruptions | Stateless tiers |
| Single-type group | Simple | Capacity risk, no Spot diversity | Licensed or special cases |
| ASG on EC2 | Full control | You manage nodes | General compute |
| ECS/Fargate or EKS Auto Mode | No node management | Different model, cost per unit | Containers |
| Lambda | Scale to zero, instant | Time limits, model change | Event-driven short tasks |
| Elastic Beanstalk | Managed ASG for you ([042](../042-elastic-beanstalk/README.md)) | Less flexible | Simple web apps |

### HA, SLA and failure modes

- **AZ failure:** the ASG launches replacements in remaining AZs automatically (AZ rebalancing). This only works if **max size** and **quotas** allow the extra instances and the other AZs have capacity. During a large event, capacity in the surviving AZs can be tight: flexible instance types and (for tier-1) capacity reservations help.
- **Bad deployment:** instance refresh with checkpoints, alarms and rollback; or blue/green with two groups.
- **Bad AMI or template:** instances fail health checks and get replaced in a loop. Guard with a **launch failure** alarm on `GroupPendingInstances` stuck high and activity failures; ASG has a built-in safeguard that may pause after repeated launch failures (for example "Unhealthy Launch" behaviour); check the current docs for details.
- **Dependency failure:** if the database is down, ELB health checks may fail all instances, and the ASG will replace them uselessly. Keep health check endpoints shallow (check the process, not the database) or use grace and alarms to avoid a replacement storm.
- **Thundering herd:** a mass replacement can overload downstream systems; limit with `MinHealthyPercentage` and warm-up.
- **Control plane vs data plane:** running instances keep serving traffic even if the Auto Scaling control plane has problems; you just cannot scale. Keep enough headroom for the "static stability" pattern (do not rely on launching capacity during an outage).
- **SLA:** the ASG service is part of the Amazon EC2 SLA family; verify the current wording on the AWS SLA pages.

### Security and IAM

- **Service-linked role** `AWSServiceRoleForAutoScaling` is created for you; it needs permissions to launch instances, pass your instance role, and use KMS keys for encrypted volumes.
- **Who can change the group** (`autoscaling:UpdateAutoScalingGroup`, `autoscaling:StartInstanceRefresh`, `autoscaling:SetDesiredCapacity`) controls production size and rollout: treat it as production-change access. Use tags (`autoscaling:ResourceTag`) to scope.
- **`iam:PassRole`** applies to the launch template's instance profile.
- **Instance role:** least privilege; no admin policies.
- **Security groups:** instances accept traffic only from the load balancer's security group. No SSH; use [039](../039-ssm-session-manager/README.md).
- **Encryption:** EBS encryption with a customer managed key requires key policy access for the service-linked role.
- **Guardrails:** SCPs and IAM conditions on `ec2:RunInstances` apply to ASG launches through the template ([040](../040-launch-templates/README.md)).
- **Patch** by replacing instances (new AMI + refresh), not by hand.

### Networking

- Use **private subnets** for instances, public subnets for the load balancer. Spread across **at least two, ideally three** AZs.
- Subnets must have enough free IPs for scale-out (a /24 holds about 251 usable addresses per AZ; plan for max size plus pod/ENI use).
- Outbound: NAT gateway or VPC endpoints for package/AWS access ([030](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)).
- **Cross-AZ traffic costs money.** ELB cross-zone balancing is on by default for ALB (no charge for ALB inter-AZ traffic) but data between instances and databases across AZs is charged; keep chatty calls AZ-local where possible.
- Dual-stack or IPv6 reduces public IPv4 charges.

### Cost levers

| Lever | Detail |
|---|---|
| Cap max size | Protects against runaway scale (bugs, attacks) |
| Right-size and newest generation | Compute Optimizer; Graviton |
| Spot above a base | Often the largest saving |
| Schedules for non-prod | Scale to 0 at night and weekends |
| Savings Plan on the base | Commit to the always-on floor only ([035](../035-instance-types-and-purchasing-options/README.md)) |
| Scale-in sensitivity | Target tracking scales in slowly; tune for faster shrink if safe |
| Delete orphaned LBs and volumes | Keep `DeleteOnTermination` true |
| Use a queue to flatten spikes | Fewer instances for the same work |
| Protect against attacks | WAF and rate limits so you do not autoscale to serve bots |

### Quotas and limits

- **Groups per Region:** default 500 (adjustable).
- **Launch templates and launch configurations:** quotas apply (templates per Region in the thousands).
- **Scaling policies per group:** 50 by default.
- **Scheduled actions per group:** 125.
- **Lifecycle hooks per group:** 50.
- **Instances per group:** limited by EC2 vCPU quotas, not by a fixed ASG count; max size can be large.
- **Target groups per group:** 5 (default).
- **Lifecycle hook timeout:** up to 48 hours or 100 times the heartbeat timeout, whichever is smaller.
- **Instance refresh:** one active refresh at a time per group.
- Check the **Auto Scaling quotas** page for current defaults; they change.

### When NOT to use an ASG

- A single stateful pet server: an ASG of 1 can auto-recover it, but state must live elsewhere (or use EC2 auto recovery, [034](../034-ec2/README.md)).
- Fully containerised platforms with orchestrators: use ECS/EKS-native scaling (Karpenter or Cluster Autoscaler on EKS, capacity providers on ECS) which manage nodes for you (their node groups still use ASGs under the hood).
- Event-driven, spiky, short tasks: Lambda.
- Workloads that need very quick, large bursts: pre-provision, CDN, queues, or serverless.
- Licensed software tied to specific hosts (Dedicated Hosts need host resource groups and license configurations).

### Alternatives and other clouds

| AWS | GCP | Azure |
|---|---|---|
| Auto Scaling group | Managed Instance Group (MIG) with autoscaler | Virtual Machine Scale Set (VMSS) |
| Target tracking | Autoscaler target utilization | Autoscale rules / target metrics |
| Predictive scaling | Predictive autoscaling | Predictive autoscale |
| Scheduled actions | Autoscaler schedules | Scheduled autoscale profiles |
| Instance refresh | MIG rolling update | VMSS rolling upgrade |
| Warm pools | Standby/stopped VM pool in MIG | Scale-in policy and standby pool for VMSS Flex |
| Lifecycle hooks | MIG instance lifecycle (limited) / shutdown scripts | Scheduled events + scale-in notification |
| Capacity Rebalancing | Spot VM preemption notice | Spot eviction notice |

### Anti-patterns

- Putting state (sessions, uploads, databases) on the instances.
- Min size 1 and a single AZ for a production service.
- Scaling on a metric that does not drop when instances are added.
- Health checks that depend on the database or a third party.
- Grace period shorter than boot time (kill loops).
- Leaving suspended processes on after debugging.
- No max cap (a bug or DDoS scales you to the quota).
- Using `$Latest` in production templates.
- Manually patching instances in a group.
- Ignoring Spot diversification.
- Not testing an AZ failure (game day).

## 🌍 Real-world example

**Company:** an online ticket seller. Normal traffic is 300 requests per second; on-sale events jump to 4,000 in under 3 minutes. Previously a fixed fleet of 30 `m5.xlarge` instances ran 24/7 and still fell over on big sales.

**Redesign with an ASG:**

```mermaid
flowchart LR
    CF[CloudFront and WAF] --> ALB[ALB]
    ALB --> ASG[ASG: min 6, max 60, 3 AZs, mixed On-Demand and Spot]
    ASG --> CACHE[(ElastiCache)]
    ASG --> DB[(Aurora)]
    SCHED[Scheduled action 15 min before each on-sale: min 40] --> ASG
    TT[Target tracking: 600 requests per target] --> ASG
    Q[SQS queue for order processing] --> W[Worker ASG scales on backlog per instance]
```

**Numbers and reasoning:**

- Each web instance (`c7g.xlarge`) handles about 120 requests per second at 60% CPU. 4,000 requests per second needs about 34 instances, plus 20% headroom, so about 40.
- Boot-to-healthy is 70 seconds (baked AMI, tiny user data), but scaling from 6 to 40 on demand would be too slow for a 3-minute spike. So a **scheduled action** lifts min to 40 fifteen minutes before each announced sale, and **target tracking** handles surprises above that.
- Base 6 On-Demand on a Compute Savings Plan; everything above is 70% Spot across 10 instance types and 3 AZs with Capacity Rebalancing.
- Order processing is decoupled with SQS so the worker ASG scales by backlog and is not tied to the website peak.
- Monthly compute fell by roughly 40% versus the fixed 30-instance fleet (illustrative), while the sale-day p95 latency stayed below 400 ms. An AZ failure game day showed a replacement of lost capacity in about 4 minutes, with the load balancer shifting traffic immediately.

## 🧹 Clean up

Delete the group (this terminates its instances), then anything you attached:

```bash
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name my-first-asg --force-delete
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names my-first-asg   # should be empty or shutting down
aws ec2 delete-launch-template --launch-template-name web-server-lt                     # optional
```

If you created a load balancer and target group, delete them too (**EC2** then **Load Balancers**; then **Target Groups**), and release any Elastic IPs. Check **EC2** then **Instances** and **Volumes** once more, in every Region you used.

## ⚠️ Common mistakes

- **Min 1, single AZ** for a "highly available" app.
- **Grace period shorter than boot time**, causing launch-terminate loops.
- **EC2 health check only** while using a load balancer (the app can be dead and the instance still "healthy").
- **Scaling on a non-proportional metric.**
- **Changing the launch template and expecting old instances to change.**
- **No max size or a huge max** with no cost guard.
- **Forgetting to resume suspended processes.**
- **Storing state on instances.**
- **Too few instance types** for Spot, leading to interruptions and capacity errors.
- **Subnets too small** to scale out.
- **Deep health checks** that take down the fleet when a dependency fails.

## ✅ Check yourself

**Beginner**

1. What do min, max and desired mean?
2. What does an ASG do when an instance becomes unhealthy?
3. Why spread an ASG across several AZs?

**Architect**

4. Traffic spikes 8x in two minutes and your boot time is four minutes. What can you do?
5. Why can an ELB health check that queries the database cause an outage?

<details>
<summary>Answers</summary>

1. Min is the lowest allowed count, max the highest, desired the number the group is trying to run now (scaling policies change desired within min and max).
2. It terminates it and launches a replacement from the launch template.
3. To survive an AZ failure: the other AZs keep serving while the group launches replacement capacity.
4. Scale ahead of time: scheduled or predictive scaling, a higher floor, a warm pool, a faster-booting baked AMI, and absorb spikes with caching, a CDN or a queue.
5. If the database fails, every instance fails its health check, and the group terminates and replaces them all (a replacement storm) without fixing anything. Keep health checks shallow and alert on dependencies separately.
</details>

## 🎤 Interview questions

<details>
<summary>1. Explain target tracking vs step scaling.</summary>

Target tracking keeps a metric near a target value and the service manages the alarms and the amount of change proportionally. Step scaling uses your own alarms and step adjustments for different breach sizes, giving more control but more tuning.
</details>

<details>
<summary>2. How do you deploy a new AMI to an ASG with no downtime?</summary>

Create a new launch template version, point the group at it, and run an instance refresh with a minimum healthy percentage, warm-up, checkpoints and alarms/rollback. Or use blue/green with two groups.
</details>

<details>
<summary>3. What are lifecycle hooks for?</summary>

Pausing instances during launch or termination to run custom actions such as registering, configuring, draining jobs or saving logs, then continuing when complete or when the timeout expires.
</details>

<details>
<summary>4. How do you make an ASG cost-efficient?</summary>

Base capacity on Savings Plans, extra on Spot with many instance types, right-size and use Graviton, schedule non-prod down, cap max size, and use proportional metrics so it scales in.
</details>

<details>
<summary>5. What happens to a group if an AZ fails?</summary>

Instances in that AZ fail, the group launches replacements in the remaining AZs (rebalancing) within min/max and quota limits, and the load balancer stops sending traffic to the failed AZ. Capacity availability in other AZs and headroom determine how smoothly this goes.
</details>

<details>
<summary>6. Why might an ASG not scale in?</summary>

A scheduled action or minimum is holding desired high, scale-in protection, target tracking metric still above target, scale-in disabled in the policy, or the group is at min.
</details>

## 📚 Official docs

- [What is Amazon EC2 Auto Scaling?](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Scaling policies and target tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)
- [Instance refresh](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-instance-refresh.html)
- [Auto Scaling groups with multiple instance types and purchase options](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-mixed-instances-groups.html)
- [Predictive scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-predictive-scaling.html)
- [Amazon EC2 Auto Scaling quotas](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-quotas.html)

## 🔗 Related topics

- Previous: [040-launch-templates](../040-launch-templates/README.md)
- Next: [042-elastic-beanstalk](../042-elastic-beanstalk/README.md)
- Related: [034-ec2](../034-ec2/README.md), [035-instance-types-and-purchasing-options](../035-instance-types-and-purchasing-options/README.md), [036-amis-and-user-data](../036-amis-and-user-data/README.md), [039-ssm-session-manager](../039-ssm-session-manager/README.md)
