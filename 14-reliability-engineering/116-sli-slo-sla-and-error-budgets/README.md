# 116. SLIs, SLOs, SLAs and Error Budgets

> A simple way to measure how reliable your service is, promise a target, and decide how much risk you can still take, using CloudWatch and other AWS tools to track it.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** Free to read. The optional lab uses a few CloudWatch alarms and metric queries, roughly $0.10 per alarm per month, so delete them after.

## 🧠 In plain English (real-world analogy)

Think of a **pizza delivery shop**.

- The shop measures: "What fraction of pizzas arrived in under 30 minutes?" That measurement is the **SLI**.
- The owner sets a goal: "95 percent of pizzas should arrive in under 30 minutes each month." That goal is the **SLO**.
- The shop prints on the menu: "Late by 30 minutes? Your pizza is free." That promise with a penalty is the **SLA**.
- If 5 percent of pizzas may be late without breaking the goal, that 5 percent is the **error budget**. Late pizzas "spend" the budget. When the budget is nearly gone, the shop stops risky changes (new oven, new menu) and fixes delivery first.

| Analogy | Reliability term |
|---|---|
| Fraction delivered under 30 min | SLI (Service Level Indicator) |
| 95 percent target | SLO (Service Level Objective) |
| Free pizza promise | SLA (Service Level Agreement) |
| Allowed 5 percent late | Error budget |
| Stop risky changes when budget is low | Error budget policy |

**Where the analogy breaks:** a pizza is late or on time once. In software one request can be partially slow, retried, or right for one user and wrong for another, so you must define "good" very carefully.

## 🤔 Why does this exist?

- "Make it 100 percent reliable" is impossible and extremely expensive. Each extra nine costs far more than the one before.
- Without numbers, developers and operations argue: developers want to ship fast, operations want stability.
- Users do not care about CPU. They care about "does the page load and work?"
- Teams alarm on everything and get pager fatigue. Good SLOs focus alerts on what hurts users.
- Business needs a shared language: "we promise 99.9 percent" is clear to everyone.

## ⚡ In one minute

- **SLI** = a number measuring user-visible quality (for example, percent of successful requests).
- **SLO** = the target for an SLI over a time window (for example, 99.9 percent over 30 days).
- **SLA** = a contract with consequences (credits, penalties). It is usually looser than the internal SLO.
- **Error budget** = 100 percent minus the SLO. At 99.9 percent over 30 days you may be "bad" for about 43 minutes.
- Burn rate alerts tell you how fast you are spending the budget. They beat simple threshold alerts.
- AWS gives you the tools (CloudWatch, Application Signals, Synthetics, ALB metrics) and publishes its own SLAs per service. Your app's reliability is limited by how you combine them.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| SLI | A measured ratio of good events to valid events. |
| SLO | The target value for the SLI over a window. |
| SLA | A contract, often with service credits. |
| Error budget | How much unreliability the SLO allows. |
| Burn rate | Speed of budget use. 1 means you will use exactly the budget over the window. |
| Window | The time period, e.g. rolling 28 or 30 days. |
| Availability | Fraction of time (or requests) the service works. |
| Latency percentile | p50, p95, p99: the time under which that share of requests finishes. |
| Golden signals | Latency, traffic, errors, saturation. |
| Toil | Repetitive manual operational work. |
| MTTR | Mean time to recover. |
| Service credit | Money back from AWS if it misses its SLA. |

## 🟢 Level 1 - Beginner: the basics

### Pick the right SLI

Good SLIs are about **what the user sees**, and written as a ratio:

> SLI = good events / valid events x 100

| Service type | Good SLIs |
|---|---|
| Web or API | Availability (non-5xx responses / all requests), latency (requests under 300 ms / all requests) |
| Data pipeline | Freshness (data updated within 1 hour), correctness, completeness |
| Storage | Durability, request success |
| Batch job | Finished on time |
| Queue consumer | Messages processed within N seconds |

Bad SLIs: CPU 70 percent, memory use, number of pods. These are causes, not user pain. Use them for debugging, not as SLOs.

### The nines table

| SLO | Error budget per 30 days | Per year |
|---|---|---|
| 99 percent | 7 h 12 min | 3 d 15 h |
| 99.5 percent | 3 h 36 min | 1 d 19 h |
| 99.9 percent | 43 min 12 s | 8 h 46 min |
| 99.95 percent | 21 min 36 s | 4 h 23 min |
| 99.99 percent | 4 min 19 s | 52 min |
| 99.999 percent | 26 s | 5 min |

Math: 30 days = 43,200 minutes. 0.1 percent of that is 43.2 minutes. Always do this math for your team.

### How the pieces connect

```mermaid
flowchart LR
    U[Users] --> A[ALB]
    A --> S[Service]
    A -->|metrics| CW[CloudWatch]
    S -->|metrics and logs| CW
    CW --> SLI[SLI calculation]
    SLI --> SLO[SLO target and window]
    SLO --> EB[Error budget remaining]
    EB --> AL[Burn rate alerts]
    EB --> POL[Policy: ship or fix]
```

### SLI vs SLO vs SLA, one table

| | SLI | SLO | SLA |
|---|---|---|---|
| What | A measurement | An internal goal | An external contract |
| Example | 99.93 percent of requests succeeded | 99.9 percent per 30 days | 99.5 percent or you get a credit |
| Who cares | Engineers | Engineers and product | Customers and legal |
| Miss means | Data point | Slow down features, fix reliability | Money or contract trouble |

The SLA should be **looser** than the SLO so you notice problems before a penalty.

### First hands-on (small)

Goal: compute an availability SLI for an Application Load Balancer using CloudWatch metrics. Cost: nearly free for a few queries. Region: us-east-1.

**Console steps**

1. Open CloudWatch > Metrics > All metrics > ApplicationELB > Per AppELB metrics.
2. Select `RequestCount` and `HTTPCode_Target_5XX_Count` for your load balancer.
3. Choose the **Graphed metrics** tab, add a math expression:
   `100 * (1 - m2/m1)` where m1 is RequestCount and m2 is the 5XX count.
4. Set statistic to Sum and period to 5 minutes.

**CLI equivalent** using a documented command (`get-metric-data`). Save this as `queries.json`:

```json
[
  {"Id":"req","MetricStat":{"Metric":{"Namespace":"AWS/ApplicationELB","MetricName":"RequestCount","Dimensions":[{"Name":"LoadBalancer","Value":"app/my-alb/50dc6c495c0c9188"}]},"Period":300,"Stat":"Sum"},"ReturnData":false},
  {"Id":"err","MetricStat":{"Metric":{"Namespace":"AWS/ApplicationELB","MetricName":"HTTPCode_Target_5XX_Count","Dimensions":[{"Name":"LoadBalancer","Value":"app/my-alb/50dc6c495c0c9188"}]},"Period":300,"Stat":"Sum"},"ReturnData":false},
  {"Id":"sli","Expression":"100 * (1 - err / req)","Label":"availability_percent"}
]
```

```bash
aws cloudwatch get-metric-data \
  --metric-data-queries file://queries.json \
  --start-time 2026-12-15T00:00:00Z --end-time 2026-12-16T00:00:00Z \
  --region us-east-1
```

✅ You should see: a `MetricDataResults` array where `availability_percent` values are mostly 100 and dip when errors happened.

**What just happened?** CloudWatch collected counts from the load balancer automatically. The math expression turned two raw counts into a ratio, which is your SLI. If there are periods with zero requests the division has no data; handle that in alarms with the "treat missing data" setting.

## 🟡 Level 2 - Practitioner: using it for real

### Write an SLO as a sentence

A complete SLO has five parts:

> "99.9 percent of HTTP requests to `/checkout` return a non-5xx response in under 500 ms, measured at the ALB, over a rolling 30 days."

If any part is missing (what, how good, where measured, window) people will argue later.

### Ways to measure on AWS

| Method | Measures | Notes |
|---|---|---|
| ALB / API Gateway / CloudFront metrics | Server-side success and latency | Easy and free with the service. Good starting point. |
| **CloudWatch Application Signals** | Service-level SLOs for apps, with auto-collected latency, availability and fault metrics | Lets you create SLOs, see error budget and burn rate in the console. Works with ECS, EKS, EC2, Lambda (check current supported platforms and languages). |
| CloudWatch Synthetics canaries ([094](../../10-observability/094-synthetics-and-canaries/README.md)) | Outside-in checks of your endpoint | Catches problems before real users do, and low traffic periods. |
| Real user monitoring (CloudWatch RUM) | Browser experience | Measures what users really see. |
| Custom metrics (EMF) | Business events | Good for queue age, job freshness. |
| Logs Insights queries ([089](../../10-observability/089-cloudwatch-logs-and-insights/README.md)) | Ad hoc SLI from logs | Slower and costlier than metrics for constant use. |

Application Signals names: you can define an SLI on a built-in metric or on any CloudWatch metric, choose a period-based or request-based goal, and pick a rolling or calendar interval. Check the current docs for options before building.

### Burn rate alerting (the practical bit)

A burn rate of 1 means "at this speed we use the whole budget exactly at the end of the window". Burn rate 14.4 means a 30-day budget would be gone in 2 days. Multi-window alerts reduce noise:

| Alert | Burn rate | Long window | Short window | Meaning | Action |
|---|---|---|---|---|---|
| Page now | 14.4 | 1 hour | 5 min | 2 percent of monthly budget gone in 1 hour | Wake someone |
| Page | 6 | 6 hours | 30 min | 5 percent in 6 hours | Wake someone |
| Ticket | 1 | 3 days | 6 hours | 10 percent in 3 days | Fix in working hours |

(These numbers come from the well-known Google SRE workbook. They are a good default, adjust to your risk.) The short window makes the alert **reset quickly** once the problem is fixed.

### Mini scenario 1: alarm on error ratio

Create an alarm using a math expression on the error ratio (CloudWatch supports metric-math alarms through `put-metric-alarm` with `--metrics`):

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name my-api-error-ratio-high \
  --metrics '[
    {"Id":"e","MetricStat":{"Metric":{"Namespace":"AWS/ApplicationELB","MetricName":"HTTPCode_Target_5XX_Count","Dimensions":[{"Name":"LoadBalancer","Value":"app/my-alb/50dc6c495c0c9188"}]},"Period":300,"Stat":"Sum"},"ReturnData":false},
    {"Id":"r","MetricStat":{"Metric":{"Namespace":"AWS/ApplicationELB","MetricName":"RequestCount","Dimensions":[{"Name":"LoadBalancer","Value":"app/my-alb/50dc6c495c0c9188"}]},"Period":300,"Stat":"Sum"},"ReturnData":false},
    {"Id":"ratio","Expression":"100 * e / r","Label":"error_percent","ReturnData":true}
  ]' \
  --comparison-operator GreaterThanThreshold \
  --threshold 1 --evaluation-periods 3 --datapoints-to-alarm 3 \
  --treat-missing-data notBreaching \
  --alarm-actions arn:aws:sns:us-east-1:123456789012:oncall-topic \
  --region us-east-1
```

This pages when the error ratio is above 1 percent for 15 minutes. See [090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md).

### Mini scenario 2: latency SLI

Use a percentile, not an average. An average hides the slow tail.

- ALB metric `TargetResponseTime` supports `p95` and `p99` statistics.
- SLI idea: "percent of requests under 500 ms". If you have no direct count, use a Logs Insights or Application Signals latency SLO, or emit a custom metric counting slow requests.
- A p99 SLO of 1 second means 1 in 100 users may wait longer. Pick percentiles to match user impact.

### Mini scenario 3: error budget policy

Write it down and have leadership sign it. Example:

| Budget remaining | Policy |
|---|---|
| Above 50 percent | Ship normally |
| 10 to 50 percent | Extra review for risky changes, prioritise reliability bugs |
| Under 10 percent | Feature freeze except fixes, run a postmortem |
| Exhausted | Freeze until budget recovers, reliability work first |

The policy matters more than the dashboard. Without consequences, SLOs are decoration.

### Understanding AWS's own SLAs

- Each AWS service publishes an SLA, for example EC2 region-level, S3, RDS Multi-AZ. Each says a monthly uptime percentage and what **service credits** you get if AWS misses it (a percentage of that month's bill for the service, and you must file a claim with support).
- Look up current numbers on each service's SLA page. Do not copy numbers from memory.
- SLA credits are not compensation for your lost revenue. Never treat them as insurance.

### Composite availability

If your service needs A and B **in series**, availability multiplies:

> 99.9 percent x 99.9 percent = 99.8 percent

If you have two independent copies **in parallel** (either works), failure needs both to fail:

> 1 - (0.001 x 0.001) = 99.9999 percent, in theory.

Real parallel designs are lower because of shared dependencies, bad deploys and correlated failures. This is why a chain of five 99.9 percent dependencies cannot honestly promise 99.9 percent.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| SLI shows 100 percent while users complain | Measuring at the wrong place (behind a cache, healthy checks only) | Measure at the edge or add synthetic and RUM checks |
| Alarm flaps at night | Low traffic, one error is a high ratio | Use minimum request count, longer windows, `treat-missing-data` setting |
| Budget burns but nobody noticed | Only static CPU alarms | Add burn-rate alarms |
| SLO always 99.999 percent | Target too loose or SLI counts easy requests (health checks) | Exclude health checks, measure real user journeys |
| Teams ignore SLOs | No policy | Add error budget policy with management sign-off |

## 🔴 Level 3 - Architect: designing with it

### Choosing targets

Start from the user and business, not from what you currently achieve.

1. List critical user journeys (login, checkout, search).
2. Set an SLO per journey, not one for the entire system.
3. Check cost: each extra nine usually requires multi-AZ, then multi-Region, more testing and more people.
4. Compare to your dependency's SLA (the ceiling you cannot beat without redundancy).
5. Review quarterly. Tighten if you always beat it by a lot, loosen if the team burns out.

### Reliability ladder and what each nine costs

| Target | Typical design | Extra effort |
|---|---|---|
| 99 percent | Single instance, backups | Low |
| 99.9 percent | Multi-AZ, auto scaling, health checks, automated deploys | Moderate |
| 99.95 to 99.99 percent | Multi-AZ everywhere, tested failover, canary deploys, no single points, strong observability | High |
| 99.999 percent | Multi-Region active/active, chaos testing, 24x7 on-call, careful data design | Very high. Few systems need it |

See [129-high-availability-and-multi-region](../../16-architecture-and-migration/129-high-availability-and-multi-region/README.md).

### Design patterns

| Pattern | What it gives |
|---|---|
| SLOs per tier (gold, silver, bronze) | Right-size spend per service importance |
| Internal SLO tighter than SLA by a margin | Early warning before penalties |
| Dependency SLOs | Each team publishes SLOs for what others depend on |
| Graceful degradation | Return cached or partial data instead of failing, protects the SLI |
| Load shedding and rate limits | Keep core journeys healthy during overload |
| Canary and progressive deploys | Limit blast radius, protect budget ([085-codepipeline-and-codedeploy](../../09-cicd/085-codepipeline-and-codedeploy/README.md)) |
| Cell-based architecture | Failure in one cell hits a slice of users only |

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Server-side SLIs (ALB, API GW) | Easy, cheap, accurate counts | Misses DNS, CDN, client issues | Start here |
| Application Signals SLOs | Console SLO, burn rate, service map | Needs instrumentation and supported platform | Services on ECS, EKS, Lambda you can instrument |
| Synthetic canaries | Works at zero traffic, outside-in | Only tests scripted paths | Critical journeys, low traffic |
| RUM | True user view | Cost, privacy work | Public web apps |
| Third-party SLO tools | Rich features | Extra cost and data flow | Multi-cloud, many teams |
| Request-based SLO | Fair for uneven traffic | Needs good count metrics | Most APIs |
| Time-based SLO ("good minutes") | Simple to explain | Weak at low traffic | SLAs expressed in time |

### Security and IAM

- Dashboards and SLO definitions are sensitive operational data. Limit write access to the service owners; give read access broadly.
- Use IAM roles for alarm actions and SNS publish only; do not share user keys with on-call tools.
- Log changes to alarms and SLOs through CloudTrail so a silenced alarm can be traced ([092-cloudtrail](../../10-observability/092-cloudtrail/README.md)).

### Cross-account and multi-Region measurement

- Use **CloudWatch cross-account observability** to see metrics from many workload accounts in one monitoring account.
- A monitoring tool living only in the Region that fails cannot tell you the Region failed. Put a second set of canaries and alarms in another Region.

### Cost levers

| Lever | Note |
|---|---|
| Use built-in service metrics | Free and already collected |
| Limit high-resolution custom metrics | They cost more per metric |
| Avoid one alarm per container | Alarm on service-level SLIs |
| Canary frequency | Every minute costs about 5 times more than every 5 minutes |
| Retention of logs used for SLIs | Move SLIs to metrics, shorten log retention |

### Quotas and limits

CloudWatch has quotas on alarms per Region, metric math queries, and API request rates (`GetMetricData` and `PutMetricData`). Check Service Quotas and CloudWatch docs for current limits. Application Signals SLOs have their own limits per account. Verify on the docs page.

### When NOT to use strict SLOs

- Prototype or internal tool with a handful of users.
- A system where no one will act on a breach.
- Metrics so sparse that percentages swing wildly. Use a longer window or count-based thresholds.

### Equivalents

| Concept | AWS | GCP | Azure |
|---|---|---|---|
| SLO tooling | CloudWatch Application Signals | Cloud Monitoring SLO monitoring | Azure Monitor (no native SLO object; use workbooks and alerts) |
| Synthetic checks | CloudWatch Synthetics | Cloud Monitoring uptime checks | Application Insights availability tests |
| Provider SLA | Per service SLA pages | Per service SLA pages | Per service SLA pages |

### Anti-patterns

- 100 percent target.
- SLOs based on CPU or memory.
- SLO equal to the SLA, so any miss costs money.
- Averages for latency.
- Hundreds of SLOs nobody reads. Prefer a few that matter.
- Counting health-check traffic as good requests.
- No policy and no owner for the budget.

## 🌍 Real-world example

**Story:** A ticketing company runs a checkout API on ECS behind an ALB. Marketing promises customers "always on". Engineering cannot say how reliable it really is, and gets paged 20 times a week for CPU alarms.

Steps they took:

1. Picked one journey: `POST /checkout`.
2. SLI 1: non-5xx ratio at the ALB. SLI 2: percent of requests under 800 ms.
3. SLO: 99.9 percent availability and 99 percent under 800 ms, rolling 30 days. Budget: 43 minutes of full outage per month.
4. Built burn-rate alerts (14.4 / 1h, 6 / 6h, ticket at 1 / 3d). CPU alarms were demoted to dashboards.
5. Agreed a policy: under 10 percent budget left means a deploy freeze.

```mermaid
flowchart TD
    D[Deploy v2] --> B{Burn rate alert?}
    B -- no --> OK[Keep shipping]
    B -- yes --> R[Auto rollback via CodeDeploy alarm]
    R --> P[Postmortem and budget review]
    P --> F[Fix reliability first]
```

Result: pages dropped from 20 to about 3 per week. In month 2 a bad release burned 60 percent of the budget in 3 hours; the fast alert fired, rollback ran in 4 minutes, and the freeze policy kicked in. Their SLA to big customers is 99.5 percent, deliberately looser than the 99.9 percent SLO.

## 🧹 Clean up

Delete any alarms and canaries from the labs:

```bash
aws cloudwatch delete-alarms --alarm-names my-api-error-ratio-high --region us-east-1
```

In the Console, delete test dashboards and any Application Signals SLOs you created. If you created synthetic canaries, delete them and their S3 artifacts.

## ⚠️ Common mistakes

1. Measuring what is easy instead of what users feel.
2. Using averages instead of percentiles.
3. Setting the SLO at the current performance instead of the need.
4. Not excluding health checks and bot traffic.
5. Alerting on causes instead of burn rate.
6. Having no consequence when the budget is spent.
7. Ignoring dependency SLAs when promising a number.
8. Treating AWS service credits as business protection.

## ✅ Check yourself

**Beginner**

1. What is the difference between an SLI and an SLO?
2. If your SLO is 99.9 percent over 30 days, about how many minutes of downtime are allowed?
3. Why is CPU a poor SLI?

**Architect**

4. Your API depends on three services in series, each with a 99.9 percent SLA. What is the best you can honestly promise without redundancy?
5. Why set an internal SLO tighter than the external SLA?

<details>
<summary>Answers</summary>

1. The SLI is the measurement. The SLO is the target for that measurement over a window.
2. About 43 minutes.
3. It is a cause, not user experience. High CPU may be fine, and users can suffer with low CPU.
4. About 99.7 percent (0.999 cubed), likely lower with your own code.
5. To get warning and fix issues before they breach the contract and cost money.
</details>

## 🎤 Interview questions

<details>
<summary>1. Explain SLI, SLO, SLA and error budget to a non-technical manager.</summary>
SLI is what we measure, SLO is what we aim for, SLA is what we promise with a penalty, and the error budget is how much failure we can afford before we must stop and fix reliability.
</details>

<details>
<summary>2. How would you set up SLO alerting on AWS?</summary>
Define SLIs from ALB or Application Signals metrics, set the SLO, create multi-window burn-rate alarms in CloudWatch that notify SNS or an incident tool, and back them with synthetic canaries.
</details>

<details>
<summary>3. What is a burn rate?</summary>
How fast the error budget is being consumed compared to the allowed pace. Burn rate 1 spends the whole budget exactly over the window.
</details>

<details>
<summary>4. Product wants 99.999 percent. How do you respond?</summary>
Ask which user journey needs it, show the cost of each nine and the dependency ceiling, propose tiered SLOs, and agree an error budget policy.
</details>

<details>
<summary>5. How do you avoid noisy alerts at low traffic?</summary>
Use ratio alerts with a minimum request count, longer windows, multi-window burn rates, and synthetic checks for continuous signal.
</details>

## 📚 Official docs

- [CloudWatch Application Signals SLOs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-ServiceLevelObjectives.html)
- [Amazon CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [Reliability pillar, Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [AWS Service Level Agreements](https://aws.amazon.com/legal/service-level-agreements/)

## 🔗 Related topics

- Previous: [115-data-platform-architectures](../../13-data-and-analytics/115-data-platform-architectures/README.md)
- Next: [117-incident-management](../117-incident-management/README.md)
- Related: [088-cloudwatch-metrics-and-dashboards](../../10-observability/088-cloudwatch-metrics-and-dashboards/README.md), [090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md), [094-synthetics-and-canaries](../../10-observability/094-synthetics-and-canaries/README.md), [126-well-architected-framework](../../16-architecture-and-migration/126-well-architected-framework/README.md)
