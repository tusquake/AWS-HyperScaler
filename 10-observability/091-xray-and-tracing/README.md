# 091. X-Ray and Distributed Tracing

> AWS X-Ray (now moving to OpenTelemetry-based instrumentation) follows one request as it travels through many services, so you can see where time is lost or where an error began.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** Usually free (small trace volume stays in the free tier; check the X-Ray pricing page). Delete the Lambda and role at the end

All examples use **us-east-1** and the fake account id `123456789012`.

---

## 🧠 In plain English (real-world analogy)

Imagine you send a **parcel with a tracking sticker** through a delivery network: pickup truck, sorting hub, plane, local van, doorstep. At every stop someone scans the sticker and writes down the time. When the parcel is late, you open the tracking page and see: "the plane leg took 2 minutes, but the sorting hub kept it for 9 hours".

A request in a modern app is the same. It passes through a load balancer, an API, a Lambda function, a database, maybe a queue and another service. Logs from each service sit in different places. **Tracing** is the tracking sticker that ties them together.

| Parcel analogy | Tracing term |
|---|---|
| The whole journey of one parcel | A **trace** |
| The tracking number on the sticker | The **trace ID** |
| One stop (hub scan in, scan out) | A **segment** in X-Ray, or a **span** in OpenTelemetry |
| A smaller step inside a stop | A **subsegment** (X-Ray) or a child span |
| Handing the sticker to the next carrier | **Context propagation** (passing the trace ID in HTTP headers) |
| Counting only every 20th parcel to save effort | **Sampling** |
| A map of all carriers and how busy each is | The **service map** (trace map) |
| Notes on the parcel ("fragile", "customer=gold") | **Annotations** and **metadata** (attributes in OpenTelemetry) |

> 💡 **Where the analogy breaks:** parcels get scanned by employees. In software, **your code or an agent must create the scans** (instrumentation). If a service never passes the trace ID on, the trail goes dark at that point.

---

## 🤔 Why does this exist?

- **Logs and metrics cannot answer "where was this one slow request spending its time?"** Metrics say latency is high. Logs say what each service saw. A trace shows the path and the timings together.
- **Microservices hide the culprit.** A single page load may call 8 services. Without tracing you guess.
- **Errors cascade.** A database timeout becomes an API 500 becomes a user-facing failure. A trace shows the first domino.
- **Finding dependencies.** The service map shows what actually calls what, which is often different from what the diagram on the wiki says.
- **Performance work needs numbers.** You can only reduce latency if you know which hop costs most.

---

## ⚡ In one minute

- A **trace** = the full path of one request. It is made of **segments/spans** (one per service or operation).
- X-Ray collects traces, draws a **service map**, lets you filter and view a **timeline** of each trace.
- Many AWS services emit trace data for you when you turn on tracing: **Lambda** (active tracing), **API Gateway**, **Step Functions**, **App Mesh/ECS/EKS** via agents, **SNS/SQS** context passing, and more.
- **Important change:** the X-Ray SDKs and daemon entered **maintenance mode on 25 February 2026**. AWS now recommends **OpenTelemetry (OTel)**, for example the **AWS Distro for OpenTelemetry (ADOT)** or CloudWatch Application Signals, with traces still viewable in the CloudWatch console and the X-Ray APIs.
- **Sampling** keeps cost and overhead down. Default X-Ray rule: first request each second plus a small percent of the rest.
- Trace data is kept for **30 days**.
- Cost is per trace recorded, retrieved and scanned. Check the pricing page for the free tier and rates.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Trace** | All the data about one request across all services |
| **Trace ID** | Unique id, in X-Ray format like `1-5f84c7a1-sample1234567890abcdef012` |
| **Segment** | The work one service did for the request |
| **Subsegment** | A smaller piece inside a segment, like one database call |
| **Span** | The OpenTelemetry word for the same idea (a server span maps to an X-Ray segment, other spans to subsegments) |
| **Annotation** | A key-value tag that is **indexed**, so you can search on it |
| **Metadata** | Extra key-value data that is stored but **not searchable** |
| **Sampling** | Recording only a fraction of requests |
| **Service map / trace map** | A graph of services with latency, error and fault rates |
| **Fault / Error / Throttle** | Fault = server-side 5xx, Error = client-side 4xx, Throttle = 429 |
| **Daemon** | The old X-Ray background process that received UDP segments and uploaded them in batches |
| **OpenTelemetry (OTel)** | An open standard for traces, metrics and logs, with SDKs and a Collector |
| **ADOT** | AWS Distro for OpenTelemetry: AWS-supported build of OTel |
| **Collector** | A process that receives telemetry, processes it, and exports it somewhere |
| **W3C Trace Context** | The standard HTTP header (`traceparent`) for passing trace ids |
| **Application Signals** | CloudWatch feature that auto-discovers services and tracks SLOs using OTel data |
| **Group / Insight** | A saved filter (group); an automatically detected anomaly (insight) |

---

## 🟢 Level 1 - Beginner: the basics

### How tracing works under the hood

Follow one request through the system:

1. A user calls your **API Gateway**. API Gateway (with tracing on) makes a **trace ID** and adds it to a header (`X-Amzn-Trace-Id`).
2. API Gateway calls a **Lambda function**. The header travels with the call. Lambda sees it and creates its own segment under the same trace.
3. Inside Lambda, your code calls **DynamoDB**. The instrumented AWS SDK creates a **subsegment** for that call.
4. Each service reports its pieces to the tracing backend. They arrive out of order, from different places.
5. X-Ray **stitches them together by trace ID** and parent/child links, and draws the timeline and the map.

The key idea is **context propagation**: every hop must pass the trace ID to the next hop. If one hop forgets, the trace splits in two.

```mermaid
flowchart LR
    U["User"] --> AG["API Gateway<br/>creates trace ID"]
    AG -->|"header carries trace ID"| L["Lambda<br/>segment"]
    L -->|"subsegment"| D[("DynamoDB")]
    L -->|"subsegment"| H["Downstream HTTP API"]
    AG -.->|"reports"| X["X-Ray / CloudWatch traces"]
    L -.->|"reports"| X
```

### Why sampling exists

Recording every request is expensive and adds overhead. At 1,000 requests per second you would store 86 million traces a day. Sampling decides **at the start of the request** whether to record it, and that decision travels with the trace ID so all services agree.

The default X-Ray sampling rule records the **first request each second** and **5% of additional requests**. You can add your own rules, for example "sample 100% of `/checkout`, 1% of `/health`". In OpenTelemetry you pick a sampler (parent-based, trace-id ratio, or tail sampling in the Collector).

### What you see in the console

In the CloudWatch console under **Application Signals** and **Traces** (the X-Ray console experience now lives inside CloudWatch):

- **Trace map:** circles for services. Colour shows health: green OK, orange errors (4xx), red faults (5xx), purple throttles.
- **Traces list:** filter by response time, status code, annotation, URL.
- **Trace details:** a timeline (waterfall) with each segment and subsegment as a bar. You instantly see the long bar.

### First hands-on: trace a Lambda function

**Cost:** free tier covers this tiny test. Lambda also has its free tier.

**Console steps**

1. Open **Lambda** in us-east-1. Choose **Create function**, **Author from scratch**, name `my-trace-demo`, a current Python or Node.js runtime, default execution role.
2. After it is created, go to the **Configuration** tab, then **Monitoring and operations tools**, then **Edit**.
3. Turn on **Active tracing** (under AWS X-Ray). Save. (This adds permission for the function role to send trace data.)
4. In the **Test** tab, create a test event and choose **Test** three or four times.
5. Open **CloudWatch**, then **Traces** (or **Trace map**). Wait about a minute. You should see a service map with `my-trace-demo`.

**AWS CLI**

```bash
# Turn on active tracing for an existing function
aws lambda update-function-configuration \
  --function-name my-trace-demo \
  --tracing-config Mode=Active \
  --region us-east-1

# Invoke it a few times
for i in 1 2 3; do
  aws lambda invoke --function-name my-trace-demo \
    --region us-east-1 /tmp/out.json
done

# Read recent trace summaries (last 10 minutes)
aws xray get-trace-summaries \
  --start-time $(date -u -d '10 minutes ago' +%s) \
  --end-time $(date -u +%s) \
  --region us-east-1
```

(On macOS use `date -u -v-10M +%s` instead of `-d`.)

✅ **You should see:**

- In the console: a trace map with a client node pointing at your Lambda function, showing average latency and request counts.
- In the CLI: JSON with `TraceSummaries`, each having an `Id`, `Duration` and `ResponseTime`.
- Each trace has at least two segments: the Lambda **service** and the Lambda **function** (invocation, plus initialization on cold starts).

**What just happened?**

- Active tracing told Lambda to sample and report segments to the tracing backend on your behalf. No code change was needed for this basic view.
- To see **inside** your code (calls to DynamoDB, HTTP, custom steps) you must instrument your code. That is the next level.

---

## 🟡 Level 2 - Practitioner: using it for real

### The big shift: X-Ray SDK to OpenTelemetry

AWS has stated (X-Ray developer guide, "Migrating from X-Ray instrumentation to OpenTelemetry") that:

- The **X-Ray SDKs and X-Ray daemon entered maintenance mode on 25 February 2026**. AWS limits releases to security fixes.
- New and existing apps should **use OpenTelemetry** for instrumentation: OTel SDKs or AWS Distro for OpenTelemetry (ADOT).
- For collection, use the **OpenTelemetry Collector** or the **CloudWatch agent** (version 1.300025.0 and later can collect OTel traces) instead of the X-Ray daemon.
- Your **console experience stays the same**: traces still show in CloudWatch Traces and Trace Map, and are readable through the X-Ray APIs.

For learning, the concepts are identical; only names change:

| X-Ray concept | OpenTelemetry concept |
|---|---|
| X-Ray recorder | Tracer provider and tracers |
| Segment | Server span |
| Subsegment | Other spans |
| Annotations / metadata | Span attributes (attributes become metadata by default; list keys in `aws.xray.annotations` to make them searchable annotations) |
| X-Ray sampling rules | OTel samplers (remote X-Ray sampler is available in some languages) |
| X-Ray daemon | OTel Collector or CloudWatch agent |
| X-Ray trace header | W3C Trace Context (and X-Ray propagator for AWS services) |

### Ways to get traces in

| Method | Effort | Notes |
|---|---|---|
| **Active tracing** on Lambda, API Gateway, Step Functions | One checkbox | Gives service-level segments, not code-level detail |
| **Lambda layer for OpenTelemetry** (auto-instrumentation) | Low: add a layer and env vars | AWS recommends the Application Signals Lambda layer; set `OTEL_AWS_APPLICATION_SIGNALS_ENABLED=false` to use tracing only |
| **ADOT auto-instrumentation** (Java, Python, Node.js, .NET) | Low: agent or env vars | No code changes |
| **OTel SDK, manual spans** | Medium | You create custom spans for business steps |
| **CloudWatch agent / OTel Collector** on EC2, ECS, EKS | Medium | Receives OTLP on ports 4317 (gRPC) and 4318 (HTTP) |
| **Legacy X-Ray SDK** | Low but in maintenance mode | Fine for existing apps; plan to migrate |

### Mini scenario 1: custom span in Python with OpenTelemetry

Concept sketch (package names are from the OpenTelemetry project; check the current ADOT docs for versions):

```python
from opentelemetry import trace

tracer = trace.get_tracer("shop.checkout")

def charge_card(order_id, amount):
    with tracer.start_as_current_span("charge-card") as span:
        span.set_attribute("order.id", order_id)
        span.set_attribute("order.amount", amount)
        # call the payment provider here
        return True
```

In the trace this shows as a child span named `charge-card`, with the attributes attached. Add `order.id` to the `aws.xray.annotations` list if you want to **search** traces by order id.

### Mini scenario 2: running the OTel Collector with an X-Ray exporter

A minimal Collector config (from the AWS migration guide pattern):

```yaml
extensions:
  awsproxy:
    endpoint: 127.0.0.1:2000   # needed for X-Ray sampling rules
  health_check:

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 127.0.0.1:4317
      http:
        endpoint: 127.0.0.1:4318

processors:
  batch:

exporters:
  awsxray:
    region: us-east-1

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [awsxray]
  extensions: [awsproxy, health_check]
```

The task or instance role needs the `xray:PutTraceSegments` permission (and `xray:GetSamplingRules`, `xray:GetSamplingTargets` if using remote sampling). On ECS, stop any old X-Ray daemon container first to avoid port conflicts, and store the config in Systems Manager Parameter Store as the AWS guide shows.

### Mini scenario 3: find the slow hop

Support says checkout takes 6 seconds for some users.

1. In **Traces**, filter: `responsetime > 5 AND http.url CONTAINS "/checkout"`.
2. Open the slowest trace. The waterfall shows 5.2 s spent in one subsegment: a call to an internal `inventory-service`.
3. Click that subsegment. Its metadata shows a retry loop: three timeouts of 1.5 s each.
4. Fix: lower the timeout, add a circuit breaker, scale the inventory service. Verify the trace map shows latency dropped.

Without tracing, you would have compared logs from four services by timestamps.

### Filter expressions you will use

| Goal | Filter |
|---|---|
| Slow requests | `responsetime > 3` |
| Server faults | `fault = true` |
| Client errors | `error = true` |
| One service | `service("my-trace-demo")` |
| By annotation | `annotation.order_id = "A-1001"` |
| Combine | `service("api") AND responsetime > 2 AND http.status = 500` |

(Annotations must exist as annotations, not plain metadata, to be filterable.)

### Integrations

| Service | How tracing works |
|---|---|
| **Lambda** | Active tracing, or OTel layer |
| **API Gateway** | Enable tracing on the stage |
| **Step Functions** | Enable X-Ray tracing on the state machine |
| **ECS / EKS** | Run a Collector or CloudWatch agent as a sidecar/daemon; app sends OTLP to it |
| **Elastic Beanstalk** | Option to enable the daemon; migrate to the CloudWatch agent (`.ebextensions` pattern) |
| **SNS / SQS** | Trace headers can be passed through messages so consumers join the same trace |
| **CloudWatch Synthetics** | Canaries with active tracing show up on the trace map |
| **Application Signals** | Uses OTel data to build service maps and SLOs |
| **EventBridge, CloudWatch alarms** | Alarm on latency or fault-rate metrics produced from traces |
| **Managed Grafana** | X-Ray is a supported data source |

### Pricing model

You pay for:

- **Traces recorded** (stored after sampling).
- **Traces retrieved** and **scanned** (when you search and open traces, and when analytics run).
- Extra features (Insights notifications) may carry small charges.

There is a monthly **free tier** for recorded and retrieved/scanned traces. Check the X-Ray pricing page for current numbers. Sampling is your main cost lever: record 100% of errors and slow requests, a small percent of the rest.

### Monitoring and troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No traces at all | Tracing not enabled; role lacks permission | Enable Active tracing; ensure role has `xray:PutTraceSegments` (the AWS managed policy `AWSXRayDaemonWriteAccess` covers it) |
| Trace splits into two traces | A hop did not propagate the header | Make sure HTTP clients are instrumented; propagate `X-Amzn-Trace-Id` or W3C `traceparent` |
| Missing subsegments for DB calls | SDK call not instrumented | Add the instrumentation library for that client |
| Traces appear late | Batching in the collector | Normal; wait ~1 minute |
| Only some requests traced | Sampling | Expected. Adjust the sampling rule if you need more |
| Collector fails to start on ECS | Port conflict with old daemon | Stop the X-Ray daemon container |
| Can't filter by my field | It is metadata, not an annotation | Add the key to `aws.xray.annotations` (OTel) or use an annotation (SDK) |
| AccessDenied sending traces | Task/instance role missing X-Ray permissions | Add the policy to the role |

---

## 🔴 Level 3 - Architect: designing with it

### Where tracing fits among the three pillars

| Pillar | Answers | AWS service |
|---|---|---|
| **Metrics** | Is something wrong? How much? | CloudWatch metrics |
| **Logs** | What did one component say? | CloudWatch Logs |
| **Traces** | Where did this request go and where did time go? | X-Ray / CloudWatch Traces, Application Signals |

Good practice: **put the trace ID in every log line** so you can jump from a trace to the exact logs (CloudWatch links these when set up), and from an alarm to a trace.

### Design choices

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| X-Ray SDK + daemon (legacy) | Simple, already in many apps | Maintenance mode, AWS-only | Existing apps you will migrate later |
| ADOT / OTel to X-Ray backend | Vendor neutral, auto-instrumentation, future focus of AWS | Slightly more setup, learn Collector | New builds, migrations |
| Application Signals + OTel | Auto service map, SLOs, correlation | More cost and onboarding | Teams that want SLOs out of the box |
| OTel Collector to a third-party backend | No lock-in, multi-cloud | You operate the pipeline and the backend | Multi-cloud or existing vendor |
| Lambda active tracing only | Zero code, zero setup | Little code-level detail | Simple serverless APIs, first look |
| Tail sampling in a Collector | Keep 100% of slow/error traces, drop boring ones | Collector must hold whole traces in memory, scaling is trickier | High volume with cost pressure |

### Sampling strategy (an architect decision)

- **Head sampling** (decide at the start): cheap and simple, but you may drop the one trace that failed.
- **Tail sampling** (decide after the whole trace arrives, in the Collector): keeps all errors and slow traces. Needs all spans of a trace to reach the same Collector instance, which means load balancing by trace id.
- A common mix: 100% for rare, important endpoints (checkout, payments), 1-5% elsewhere, 100% of errors via tail sampling.
- Sampling decisions must be **consistent** across services (parent-based sampling), or you get half-traces.

### Propagation across async boundaries

Synchronous calls carry headers easily. Queues are harder:

- SQS/SNS: include the trace header as a message attribute (the AWS SDK instrumentation and Lambda integration can do this). A consumer then **links** to the producer's trace.
- Long async chains (Step Functions, EventBridge, Kinesis) can produce many separate traces. Use **span links** or a business correlation id in annotations/attributes.
- Third parties that drop headers break the chain. Log the correlation id on both sides.

### Reliability and failure modes

- Tracing is a **best-effort** path: SDK/agent send data asynchronously, so tracing outages must never fail a request. Check that your instrumentation fails open.
- Collector as a **single point**: run multiple Collector replicas (DaemonSet on EKS, sidecar on ECS) and set queue limits so memory does not blow up.
- Data is kept **30 days**. For longer analysis export metrics derived from traces (latency, error rate) to CloudWatch metrics, or ship spans to S3 through a Collector.
- Overhead: tracing costs CPU and memory (usually small percent). Measure under load before enabling 100% sampling.

### Security and privacy

- **Do not put sensitive data in annotations, metadata or attributes** (card numbers, emails, tokens, full request bodies). Traces are readable by anyone with `xray:Get*` or CloudWatch trace permissions.
- IAM: writers need `xray:PutTraceSegments` and `xray:PutTelemetryRecords`; readers need `xray:GetTraceSummaries`, `xray:BatchGetTraces`, `xray:GetServiceGraph`. Use the AWS managed policies `AWSXrayWriteOnlyAccess` and `AWSXrayReadOnlyAccess` as starting points and narrow them.
- X-Ray data is **encrypted at rest** by default; you can switch to a customer managed KMS key (`aws xray put-encryption-config`).
- For multi-account setups, use CloudWatch **cross-account observability** to view traces from source accounts in one monitoring account.
- Collectors in private subnets reach X-Ray through a **VPC endpoint** (PrivateLink). See the PrivateLink topic.

### Cost levers

| Lever | Effect |
|---|---|
| Lower base sampling rate | Directly less data recorded |
| Reduce span count per trace (do not span every tiny function) | Smaller traces, less cost, easier reading |
| Tail sampling | Keeps value (errors, slow) and drops noise |
| Shorter filter windows and narrower queries | Fewer traces scanned |
| Avoid tracing health checks and noisy bots | Often 30%+ of traffic is useless to trace |
| Keep attribute values small | Less stored data |

### Limits to know

- Trace data retention: 30 days.
- Segment document size limit (about 64 KB per segment document) and a limit on annotations per segment (50 indexed annotations). Check the quotas page for current values.
- Traces are limited in age for sending: segments for a trace must be sent within a limited window (about 30 days) of the start; very old timestamps are rejected.
- Sampling rule count and API rates are quota-controlled per region.

### When NOT to use it

- **Single monolith with one database**: logs and APM-style profiling may be enough.
- **Batch jobs** where the unit of work is a file, not a request: use logs and metrics plus a job id.
- **Regulated data in payloads** where you cannot guarantee scrubbing.
- When you need features of full APM suites (code profiling, RUM sessions, deep UI analytics); consider those tools, or add **CloudWatch RUM**.

### Equivalents in other clouds

| AWS | GCP | Azure |
|---|---|---|
| X-Ray / CloudWatch Traces | Cloud Trace | Application Insights (Azure Monitor) distributed tracing |
| ADOT | OpenTelemetry (Google exporters) | Azure Monitor OpenTelemetry Distro |
| Application Signals | Service monitoring / SLOs in Cloud Monitoring | Application Map / Smart detection |

### Anti-patterns

- Tracing with 100% sampling in a high-traffic service "to be safe", then turning it off when the bill arrives.
- Putting personal data in annotations.
- Starting new projects on the maintenance-mode SDK without a migration plan.
- Spans for every function call (thousands per request) instead of meaningful operations.
- Not propagating headers over queues, so async flows are invisible.
- Relying on traces without correlated logs (no trace id in log lines).

---

## 🌍 Real-world example

**Ride Hail Co** has 14 services. Customers complain: "booking sometimes takes 8 to 10 seconds". The dashboard shows average latency of 420 ms, p99 of 9.1 s.

```mermaid
flowchart LR
    A["Mobile app"] --> G["API Gateway"]
    G --> B["booking-lambda"]
    B --> P["pricing-service on ECS"]
    B --> M["matching-service on EKS"]
    M --> R[("Redis")]
    M --> Q["SQS driver-notify"]
    P --> D[("DynamoDB")]
```

Approach:

1. Instrument all services with ADOT auto-instrumentation; run the CloudWatch agent as the OTel receiver. Sample 5% of normal traffic and keep 100% of traces slower than 2 s using tail sampling.
2. Filter `responsetime > 5`. All slow traces share one pattern: `matching-service` span `redis.get` takes 4 to 7 s.
3. Trace metadata shows the Redis node was failing over, and the client retried with long timeouts.
4. Fix: lower the Redis client timeout to 200 ms, fall back to a database read, and add an alarm on p99 of that span.

Numbers: tracing overhead about 3% CPU; trace volume about 2.5 million recorded traces/month, a modest bill compared with the incident cost. p99 dropped from 9.1 s to 1.2 s. The investigation took 40 minutes instead of days.

---

## 🧹 Clean up

```bash
# Delete the demo Lambda function
aws lambda delete-function --function-name my-trace-demo --region us-east-1

# Delete its log group (created automatically)
aws logs delete-log-group \
  --log-group-name /aws/lambda/my-trace-demo --region us-east-1

# Delete the execution role if you created one only for the demo
aws iam detach-role-policy --role-name my-trace-demo-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name my-trace-demo-role
```

If you attached an inline X-Ray policy to the role, remove it first with `aws iam list-role-policies` and `aws iam delete-role-policy`. Trace data expires by itself after 30 days.

---

## ⚠️ Common mistakes

1. **Expecting code-level detail from active tracing alone.** It shows services, not your internal calls.
2. **Forgetting IAM permissions** for the function, task or instance role.
3. **Tracing everything at 100%** and being surprised by cost.
4. **Dropping headers** in a proxy, queue or third-party hop.
5. **Putting secrets or personal data** into annotations and metadata.
6. **Starting new apps on the legacy SDK/daemon**, which is in maintenance mode.
7. **Running the old X-Ray daemon and a new Collector on the same ports.**
8. **Using metadata when you needed searchable annotations.**
9. **No trace id in logs**, so you cannot jump between logs and traces.
10. **Reading averages instead of tail latency.** Check p95 and p99 traces.

---

## ✅ Check yourself

**Beginner**

1. What is a trace, and what is a segment?
2. Why does X-Ray use sampling?
3. What is the difference between an annotation and metadata?

<details><summary>Answers</summary>

1. A trace is the full journey of one request through all services. A segment is the piece of work one service did within that trace.
2. Recording every request costs money and adds overhead. Sampling records a representative subset (for example the first request each second plus 5% of the rest by default).
3. Annotations are indexed key-value pairs you can search and filter by. Metadata is extra data stored but not searchable.
</details>

**Architect**

4. Your company standardises on OpenTelemetry. How should you plan the move from the X-Ray SDK and daemon?
5. Design a sampling strategy for a high-traffic shop that must always keep failed checkouts.

<details><summary>Answers</summary>

4. The X-Ray SDKs and daemon are in maintenance mode (since 25 February 2026). Replace SDK calls with OTel SDKs or ADOT auto-instrumentation language by language, replace the daemon with the CloudWatch agent or OTel Collector (stop the daemon first to avoid port conflicts), keep X-Ray propagation for AWS services, keep using the same console and APIs, roll out service by service, and verify traces and annotations still appear.
5. Use parent-based head sampling at a low base rate (for example 1-5%), 100% for `/checkout` routes, and tail sampling in a replicated Collector layer (routing by trace id) to keep 100% of traces with errors or high latency. Keep attributes free of personal data, and add alarms on error rate and p99.
</details>

---

## 🎤 Interview questions

<details><summary>1. What problem does distributed tracing solve?</summary>

It shows the path and timing of one request across many services, so you can find which hop is slow or failing. Metrics tell you something is wrong; logs show per-service detail; traces connect them.
</details>

<details><summary>2. How does a trace stay connected across services?</summary>

Context propagation: a trace ID (and parent span ID) travels in headers like `X-Amzn-Trace-Id` or W3C `traceparent`. Each service adds its span with that trace ID and parent, and the backend assembles the tree.
</details>

<details><summary>3. What is the status of the X-Ray SDK and what replaces it?</summary>

The X-Ray SDKs and daemon are in maintenance mode (since 25 February 2026): only security fixes. AWS recommends OpenTelemetry (ADOT or OTel SDKs) with the CloudWatch agent or OTel Collector. Traces are still viewed in CloudWatch and via X-Ray APIs.
</details>

<details><summary>4. Head vs tail sampling?</summary>

Head sampling decides at the start of a request; it is cheap but can miss rare failures. Tail sampling decides after the trace completes, so it can keep all errors and slow traces, but needs a Collector that sees whole traces.
</details>

<details><summary>5. How do you trace through an SQS queue?</summary>

Pass the trace context as a message attribute at the producer and read it in the consumer so the consumer's span is linked to the producer's trace. Many AWS SDK integrations and Lambda do this; otherwise add span links and a business correlation id.
</details>

<details><summary>6. How would you keep tracing cost under control?</summary>

Lower base sampling, skip health checks, tail-sample for errors and latency, avoid excessive spans, keep attributes small, and narrow queries.
</details>

---

## 📚 Official docs

- [What is AWS X-Ray?](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html)
- [Migrating from X-Ray instrumentation to OpenTelemetry](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-migration.html)
- [CloudWatch Synthetics canaries (mentions X-Ray tracing integration)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html)
- [AWS X-Ray pricing](https://aws.amazon.com/xray/pricing/)

---

## 🔗 Related topics

- Previous: [090 CloudWatch alarms](../090-cloudwatch-alarms/README.md)
- Next: [092 CloudTrail](../092-cloudtrail/README.md)
- Related: [095 Managed Prometheus, Grafana and OpenTelemetry](../095-managed-prometheus-grafana-and-opentelemetry/README.md)
- Related: [094 Synthetics and canaries](../094-synthetics-and-canaries/README.md)
- Related: [Lambda basics](../../07-serverless-event-driven/070-lambda-basics/README.md)
- Related: [API Gateway](../../07-serverless-event-driven/072-api-gateway/README.md)
