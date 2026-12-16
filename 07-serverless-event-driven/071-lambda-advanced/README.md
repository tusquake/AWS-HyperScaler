# 071. Lambda Advanced

> Make Lambda production-ready: concurrency control, cold-start fixes, versions and aliases, layers and containers, VPC and databases, error handling, plus newer modes (Managed Instances, durable functions).

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** about $0 to $0.10 (small functions, free tier; provisioned concurrency bills while on, so delete it)

> Region used in examples: **us-east-1**. Account id `123456789012` is a placeholder. Read [070-lambda-basics](../070-lambda-basics/README.md) first.

## 🧠 In plain English (real-world analogy)

Basic Lambda is a **taxi app**. Advanced Lambda is **running a taxi dispatch company** on top of it.

- You can **reserve** some cars for a VIP customer (reserved concurrency), so nobody else uses them.
- You can **keep engines running** at the stand so the first passengers do not wait (provisioned concurrency).
- You can take a **photo of a car that is already warmed up** and recreate it quickly (SnapStart).
- You label **route plans** v1, v2, v3 and a sign called "Live" that points to one of them (versions and aliases). Moving the sign shifts customers instantly.
- A **shared toolbox** in every car (layers) saves copying tools.
- A **lost-and-found office** (dead-letter queue) collects rides that failed.

| Analogy | Lambda term |
|---|---|
| Cars reserved for one customer | Reserved concurrency |
| Engines running at the stand | Provisioned concurrency |
| Photo of a warmed-up car | SnapStart snapshot |
| Route plans v1, v2 | Function versions |
| The "Live" sign | Alias |
| Shared toolbox | Layer |
| Lost-and-found | DLQ / on-failure destination |

**Where the analogy breaks:** real taxis cost money while parked. Reserved concurrency costs **nothing**; provisioned concurrency **does** (you pay to keep environments ready).

## 🤔 Why does this exist?

- Defaults are fine for demos. Production needs **predictable latency**, **protected downstream systems**, **safe releases** and **clear failure handling**.
- A burst of 5,000 invocations can crush a small database that Lambda calls. You need a throttle.
- Cold starts of seconds are not acceptable for some user-facing paths.
- Deploying straight to "live" is risky. You want gradual rollout and instant rollback.
- Some workloads are long, steady or heavy and need different compute than tiny functions.

## ⚡ In one minute

- **Reserved concurrency** = a guaranteed and capped slice of your account's concurrency for one function. Free.
- **Provisioned concurrency** = pre-initialised environments for near-zero cold start. Costs money.
- **SnapStart** = restore from a cached snapshot after init; big cold-start cut for supported runtimes (check which runtimes are supported).
- **Versions** are immutable; **aliases** point to versions and can **split traffic** (canary).
- **Layers** share libraries (up to 5 per function; counted in the 250 MB unzipped limit).
- **Container images** up to 10 GB for large dependencies.
- **VPC** access lets functions reach private resources; use **RDS Proxy** to protect databases from connection storms.
- **Errors:** async invocations retry; use **destinations** or **DLQ**. SQS/stream sources use **partial batch responses** and **bisect**.
- **Newer modes (docs as of Dec 2026):** **Lambda Managed Instances** (Lambda on your EC2 with multi-concurrency), **durable functions** (workflows up to one year with checkpoint/replay), Lambda Web Functions, and Lambda MicroVMs. Verify availability in your Region.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Reserved concurrency | Max concurrent runs for a function, also guaranteed from the account pool. |
| Provisioned concurrency | Environments kept initialised and ready. |
| SnapStart | Restoring from a saved snapshot of an initialised environment. |
| Version | A numbered, unchangeable snapshot of code + config. `$LATEST` is the editable one. |
| Alias | A named pointer (for example `prod`) to a version, optionally weighted across two. |
| Layer | A reusable archive of libraries or files mounted under `/opt`. |
| Extension | A helper process that runs alongside your function (monitoring, secrets caching). |
| RDS Proxy | A managed connection pool in front of RDS/Aurora. |
| DLQ | Dead-letter queue. Where failed events are parked. |
| Destination | A target (SQS, SNS, EventBridge, Lambda) for success or failure of async invokes. |
| Event source mapping (ESM) | Lambda-managed poller for SQS, Kinesis, DynamoDB Streams, Kafka, etc. |
| Idempotency | Doing it twice has the same result as once. |
| Response streaming | Sending response bytes as they are produced. |
| Capacity provider | Lambda Managed Instances construct that defines the VPC and instance settings where functions run. |
| Durable execution | A long-running, checkpointed run of a durable function. |
| Replay | Re-running code from the start while skipping steps already completed. |

## 🟢 Level 1 - Beginner: the basics

### Theory: concurrency is the master dial

**Concurrency** is how many function copies run at the same moment. Everything below is about controlling it.

```mermaid
flowchart TD
    A["Account concurrency pool: 1,000 per Region (default)"] --> R["Reserved: function A = 200 (guaranteed and capped)"]
    A --> U["Unreserved pool: 800 shared by all other functions"]
    R --> P["Provisioned: 50 of A's 200 kept warm"]
```

Rules to remember:

1. Your account has a pool (default 1,000 per Region; new accounts may start lower and grow with usage).
2. **Reserved concurrency** carves a piece out for one function. It can never exceed that, and nobody else can use it. Setting it to **0** turns a function off (useful as an emergency brake).
3. **Provisioned concurrency** sits **inside** the reserved or unreserved capacity and keeps environments warm.
4. AWS keeps at least **100** of the unreserved pool available for functions with no reservation.
5. When a function hits its limit, synchronous callers get **429 Throttled**. Async invocations are retried by Lambda for up to six hours. Queue sources slow down.

### Cold start versus warm, in numbers

| Runtime | Typical cold start | Warm call |
|---|---|---|
| Python / Node.js | A few hundred ms | Single-digit ms to tens of ms |
| Java / .NET (no SnapStart) | Often 1 to several seconds | Fast after warm |
| Container image | Similar, larger images slightly slower | Fast |

These are rough ranges; always measure your function. The `REPORT` log line shows `Init Duration` for cold starts.

### First hands-on: reserve concurrency and publish an alias

**Cost:** free (reserved concurrency and aliases are free).

**Console steps:**

1. Open your `hello-lambda` function (from the basics topic).
2. **Configuration -> Concurrency and recursion detection -> Edit** and set **Reserve concurrency** to `5`. Save.
3. **Versions -> Publish new version** with description `v1`.
4. **Aliases -> Create alias** named `prod`, pointing to version `1`.

**CLI steps:**

```bash
aws lambda put-function-concurrency --function-name hello-lambda \
  --reserved-concurrent-executions 5 --region us-east-1

aws lambda publish-version --function-name hello-lambda \
  --description v1 --region us-east-1

aws lambda create-alias --function-name hello-lambda --name prod \
  --function-version 1 --region us-east-1

aws lambda invoke --function-name hello-lambda:prod \
  --cli-binary-format raw-in-base64-out --payload '{"name":"Ana"}' out.json \
  --region us-east-1
```

**✅ You should see:**

- `put-function-concurrency` echoes `"ReservedConcurrentExecutions": 5`.
- `create-alias` returns an `AliasArn` ending in `:prod`.
- The invoke succeeds with `StatusCode: 200`.

**What just happened?**

- You capped the function to 5 simultaneous runs and froze the current code as version 1.
- Callers use `hello-lambda:prod`. Later you can point `prod` to version 2 without changing any caller.

## 🟡 Level 2 - Practitioner: using it for real

### Theory: versions and aliases (safe releases)

- `$LATEST` is the editable working copy. **Publishing** creates version `1`, `2`, `3` that never change.
- An **alias** is a pointer. Triggers (API Gateway, S3, EventBridge) point at the alias, not at `$LATEST`.
- An alias can hold **two versions with weights**: send 90% to v2 and 10% to v3. That is a **canary**. If errors rise, set the weight to 0 for instant rollback.
- With **AWS CodeDeploy** or **SAM**, you can automate this: `Linear10PercentEvery1Minute`, `Canary10Percent5Minutes`, with CloudWatch alarms that trigger automatic rollback.

```bash
aws lambda update-alias --function-name hello-lambda --name prod \
  --function-version 2 \
  --routing-config AdditionalVersionWeights={"3"=0.1} \
  --region us-east-1
```

(Here 90% go to version 2 and 10% to version 3.)

### Theory: provisioned concurrency

Normally Lambda starts environments **on demand**. With provisioned concurrency you tell Lambda "keep N environments initialised for this version or alias". Calls go to them first: no init delay.

- You pay for the **configured amount per GB-second** while it is on (whether or not it is used) plus a lower duration rate when it runs. See the pricing page (it lists the provisioned concurrency rates).
- It applies to a **version or alias**, not `$LATEST`.
- You can schedule it with **Application Auto Scaling** (for example higher on weekdays).
- Requests over the provisioned amount spill into normal on-demand environments (with cold starts).

```bash
aws lambda put-provisioned-concurrency-config \
  --function-name hello-lambda --qualifier prod \
  --provisioned-concurrent-executions 10 --region us-east-1

aws lambda get-provisioned-concurrency-config \
  --function-name hello-lambda --qualifier prod --region us-east-1
```

Status goes `IN_PROGRESS` then `READY`.

### Theory: SnapStart

For supported managed runtimes (check the current list on the SnapStart docs; Java was first, others have been added), Lambda **runs your init once when you publish a version**, takes a **snapshot** of the memory and disk state, and caches it. New environments are **restored** from the snapshot instead of running init again, cutting cold start substantially.

Things to handle:

- **Uniqueness:** random seeds, unique IDs and network connections created during init are cloned into every environment. Use runtime hooks (before-checkpoint and after-restore) to refresh them.
- It works with versions and aliases, not `$LATEST`.
- Pricing differs from provisioned concurrency: check the pricing page for snapshot cache and restore charges for your runtime.

### Layers

A layer is a zip mounted at `/opt` in the environment. Use it for shared libraries, custom runtimes, or tooling.

```bash
zip -r layer.zip python/        # libraries must be under python/ for the Python runtime
aws lambda publish-layer-version --layer-name my-libs \
  --zip-file fileb://layer.zip --compatible-runtimes python3.14 \
  --region us-east-1

aws lambda update-function-configuration --function-name hello-lambda \
  --layers arn:aws:lambda:us-east-1:123456789012:layer:my-libs:1 \
  --region us-east-1
```

Rules: up to **5 layers** per function; the function plus all layers must be at most **250 MB unzipped**. Layers do not work with container-image functions (put the libs in the image instead). Layers are versioned; update functions deliberately to new versions.

### Container images

Use when dependencies exceed 250 MB (ML libraries, native tools) or you want the same build pipeline as other containers.

1. Start from an AWS base image (for example from `public.ecr.aws/lambda/python`) or any image that implements the runtime interface.
2. Push to ECR in the same Region (see [060-ecr](../../06-containers-and-kubernetes/060-ecr/README.md)).
3. `aws lambda create-function --package-type Image --code ImageUri=123456789012.dkr.ecr.us-east-1.amazonaws.com/my-fn:1 --role ...`

Image limit 10 GB. Lambda caches image layers, so cold starts are usually acceptable even for big images.

### Scenario 1: protect a database with reserved concurrency and RDS Proxy

Problem: a spike of 2,000 invocations each opens a database connection. RDS (see [053-rds](../../05-storage-and-databases/053-rds/README.md)) has a connection limit and falls over.

Fix, three layers:

1. **Reserved concurrency = 50** on the function so the DB never sees more than 50 clients.
2. **RDS Proxy** pools and reuses connections; the function connects to the proxy endpoint.
3. **SQS** in front so excess work waits in the queue instead of being throttled and lost.

Because Lambda functions in a VPC need a route to the proxy, attach the function to private subnets and allow the security group path (function SG to proxy SG on the DB port).

### Scenario 2: error handling you can trust

**Asynchronous invokes** (S3, SNS, EventBridge, direct async):

| Setting | Default | Notes |
|---|---|---|
| Retries | 2 retries after the first failure | Configurable 0 to 2 |
| Max event age | 6 hours | Configurable down to 60 seconds |
| On failure | Event dropped | Set an **on-failure destination** (SQS, SNS, EventBridge, another Lambda) or a **DLQ** |
| On success | None | Optional destination |

```bash
aws lambda put-function-event-invoke-config \
  --function-name hello-lambda \
  --maximum-retry-attempts 1 --maximum-event-age-in-seconds 3600 \
  --destination-config '{"OnFailure":{"Destination":"arn:aws:sqs:us-east-1:123456789012:fn-failures"}}' \
  --region us-east-1
```

Destinations carry richer context (the error and request details) than a plain DLQ, so AWS prefers them for new designs.

**SQS event source mappings:**

- Enable `ReportBatchItemFailures` and return the IDs of failed messages, so successes are not retried.
- Put a **redrive policy** with `maxReceiveCount` (for example 5) on the queue so poison messages move to a DLQ.
- Queue **visibility timeout** should be at least 6 times the function timeout.
- Standard queues are at-least-once, so make your code idempotent.

**Stream sources (Kinesis, DynamoDB Streams):** a failing batch **blocks the shard** until it succeeds or expires. Enable `BisectBatchOnFunctionError`, `MaximumRetryAttempts`, `MaximumRecordAgeInSeconds`, and an on-failure destination. Watch `IteratorAge`.

### Event filtering

Do not invoke for events you ignore. Event source mappings support **filter criteria** (JSON patterns) so only matching records trigger the function. This cuts cost and noise.

```bash
aws lambda create-event-source-mapping --function-name hello-lambda \
  --event-source-arn arn:aws:sqs:us-east-1:123456789012:orders-queue \
  --filter-criteria '{"Filters":[{"Pattern":"{\"body\":{\"type\":[\"order\"]}}"}]}' \
  --region us-east-1
```

### Idempotency and Powertools

Retries and duplicate deliveries are normal. Use an **idempotency key** (for example the order ID), store it in DynamoDB with a conditional write, and skip work already done. **Powertools for AWS Lambda** (open source, for Python, TypeScript, Java and .NET) provides ready-made idempotency, structured logging, tracing and metrics.

### Extensions

Extensions are helper processes inside the environment that start before your code and can run after it. Uses: ship logs and metrics (observability vendors), cache secrets, fetch config. They add to init time and duration, and are billed as part of the function's duration.

### Response streaming

For functions behind a function URL (or supported setups), you can **stream** the response: the first bytes reach the client before the function finishes. Useful for large responses and AI text generation. Streamed responses can reach **200 MB** (instead of the 6 MB buffered limit), with a bandwidth cap beyond the first 6 MB.

### Pricing basics for this topic

| Feature | Cost model |
|---|---|
| Reserved concurrency | Free |
| Provisioned concurrency | Per GB-second configured (rounded to 5 minutes) plus reduced duration rate when active; requests as normal; no free tier |
| SnapStart | Charges for snapshot cache and restores depend on runtime; see pricing page |
| Layers | Free (storage counts toward code storage quota) |
| Container image | ECR storage, no extra Lambda fee |
| Managed Instances | EC2 instance price + 15% management fee (CPU types) + requests; Savings Plans apply to the EC2 part |
| Durable functions | Standard compute plus durable operations, data written and retention charges; waits do not bill compute |

Figures change. Check the Lambda pricing page for your Region.

### Monitoring and troubleshooting

Key metrics: `ConcurrentExecutions`, `UnreservedConcurrentExecutions`, `ProvisionedConcurrencyUtilization`, `ProvisionedConcurrencySpilloverInvocations`, `Throttles`, `AsyncEventAge`, `DeadLetterErrors`, `IteratorAge`, `PostRuntimeExtensionsDuration`.

| Symptom | Cause | Fix |
|---|---|---|
| `Throttles` rising | Hit reserved or account limit | Raise quota or reserve more; add a queue |
| `ProvisionedConcurrencySpilloverInvocations` > 0 | More traffic than provisioned | Increase provisioned amount or scale it with Application Auto Scaling |
| Cold starts despite provisioned concurrency | Calling `$LATEST` or an unconfigured alias | Invoke the alias or version that has it |
| DB `too many connections` | Per-invoke connections | RDS Proxy, reuse connections, cap concurrency |
| SQS messages reappearing | Visibility timeout shorter than function time | Raise visibility timeout |
| Stream consumer falling behind | Poison record or slow handler | Bisect, parallelization factor, fix handler, DLQ |
| `ResourceConflictException` during update | Another update in progress | Wait for `LastUpdateStatus` to be `Successful` |
| Layer works locally, import fails in Lambda | Wrong folder layout (`python/` for Python, `nodejs/node_modules/` for Node.js) | Restructure the zip |

## 🔴 Level 3 - Architect: designing with it

### Theory: how scaling really works

Lambda scales by creating environments. Per function the service adds up to **1,000 new environments every 10 seconds** (until it reaches your concurrency limit). Synchronous invocations per function can reach roughly **10 times** the concurrency value per second. For event sources:

| Source | Scaling behaviour |
|---|---|
| SQS standard | Lambda starts with a handful of pollers and scales up as the queue grows (up to a configured **maximum concurrency** if you set one) |
| SQS FIFO | Parallelism limited by message group IDs |
| Kinesis / DynamoDB Streams | One concurrent batch per shard by default; raise with **parallelization factor** (up to 10) |
| Kafka | Scales with partitions and consumers |
| API Gateway / function URL | One environment per in-flight request |

Use **maximum concurrency on the SQS event source mapping** (a per-mapping cap) to protect downstream systems without starving other functions through a reserved value.

### Choosing the compute mode

| Mode | What it is | Strengths | Limits | Choose when |
|---|---|---|---|---|
| Event Functions (classic) | Short-lived, one invocation per environment, multi-tenant Firecracker isolation | Zero idle cost, easy | Per-request pricing gets costly at huge steady volume | Bursty or event-driven work |
| Provisioned concurrency | Warm Event Function environments | Predictable latency | Standing cost | Latency-sensitive APIs |
| **Lambda Managed Instances** | Functions run on current-generation EC2 instances in your account, managed by Lambda via a **capacity provider**; multiple concurrent invocations per environment | EC2 hardware choices (Graviton, GPUs), EC2 pricing and Savings Plans, better utilisation for IO-heavy code | Instance-based billing, scales on utilisation (not zero), default 3 instances for AZ resilience, thread-safety matters, 15% management fee on EC2 price | High-volume, predictable traffic and specialised hardware |
| **Durable functions** | Normal Lambda code with checkpoint and replay (steps, waits) for runs up to one year | Write workflows in code, pay nothing while waiting | Code must be deterministic between checkpoints, operation and data limits, SDK needed | Multi-step business or AI workflows tied to app code |
| Step Functions | Standalone workflow service | Visual, 220+ integrations, zero code for glue | DSL, per-transition cost on Standard | Cross-service orchestration |
| Containers (ECS/EKS) | Long-lived processes | Any protocol, no time limit | You scale and operate | Steady services |

The docs state these newer modes are documented in the quotas page as of December 2026; **confirm Region availability** before designing around them.

### Durable functions in a little more depth

A durable function is a normal Lambda function wrapped by an SDK (available for JavaScript/TypeScript, Python, Java, Go, Rust, C#). The SDK gives you a context with **steps** (run business logic with retries, and checkpoint the result) and **waits** (suspend without compute cost).

Mental model: your code is replayed from the top after each wake-up; completed steps return their saved results instead of running again. Therefore code **between** steps must be deterministic (no random values or current time outside steps).

Quotas on the quotas page (December 2026): 30,000 durable operations per execution, 100 MB written per execution, 1 MB per operation payload, a regional cap on running executions, and a one-year maximum lifetime. Compare with Step Functions for each use case: code-first and app-coupled versus visual and integration-heavy. See [073-step-functions](../073-step-functions/README.md).

### Trade-off table: reducing cold starts

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Smaller package, lazy loading | Free | Engineering time | Always first |
| arm64 + more memory | Cheap, easy | Native libs need rebuild | Default |
| SnapStart | Big improvement, no standing cost beyond restore charges | Runtime support limits, uniqueness handling | Java and other supported runtimes |
| Provisioned concurrency | Eliminates cold starts for the provisioned amount | Standing cost, you size it | Strict latency SLOs |
| Managed Instances | No per-environment cold starts once capacity exists | Instance model | Steady high traffic |
| Keep-warm pings | Cheap | Brittle, only warms one environment per ping, not scalable | Avoid |

### HA, DR and deployment safety

- Lambda is multi-AZ by default; VPC-attached functions need subnets in at least two AZs.
- **Multi-Region active/passive:** same function deployed by IaC in two Regions, data replicated (DynamoDB global tables), Route 53 health checks or ARC for failover. See [118-disaster-recovery](../../14-reliability-engineering/118-disaster-recovery/README.md).
- **Safe deploys:** publish version -> shift alias with CodeDeploy canary -> CloudWatch alarm rollback. Keep the last two versions.
- **Backpressure:** SQS + max concurrency; never let producers call Lambda directly during a downstream outage.
- **Throttling storms:** one function can consume the whole pool. Give each critical function a **reservation** and leave headroom (the 100 unreserved minimum).
- **Recursion:** Lambda detects some recursive loops (for example SQS-to-Lambda-to-SQS) and stops them after about 16 iterations; do not depend on it.

### Security and IAM

- **Execution role per function**, with permission boundaries from platform teams (see [016-permissions-boundaries-and-scps](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)).
- **Resource-based policies** with `aws:SourceArn` and `aws:SourceAccount`. Be careful with `Principal: "*"` on function URLs.
- **Code signing configs** to enforce trusted artifacts.
- **KMS** customer-managed key for environment variables and for layers' encryption if required.
- **Secrets:** use the Parameter Store and Secrets Manager Lambda extension to cache secrets (fewer API calls).
- **Managed Instances:** capacity providers are the security boundary; plan separate providers for different trust zones.
- Private APIs: use VPC endpoints and resource policies.

### Networking

- A function in a VPC cannot reach the internet unless you add a NAT gateway; cost surprises come from NAT data processing. Prefer **VPC endpoints** (gateway endpoints for S3 and DynamoDB are free) for AWS APIs.
- ENI capacity: default **3,000 ENIs per VPC**, shared with other services. Lambda uses shared Hyperplane ENIs so large scale rarely needs one per environment, but subnet IP space still matters.
- Cross-account and cross-VPC access to databases: use RDS Proxy, PrivateLink or peering as appropriate.

### Cost levers

1. Measure with **Lambda Power Tuning** (open source) to find the memory with lowest cost.
2. **arm64** for lower GB-second price.
3. **Event filtering** and batching.
4. Cut **log volume** and set retention (logs can cost more than compute).
5. Use **Compute Savings Plans** for baseline Lambda spend.
6. Move predictable, constant, high-volume work to **Managed Instances**, containers or EC2 once the break-even is clear.
7. Avoid sync waits on slow downstreams (you pay for idle time); use async patterns or durable waits.
8. Delete unused **provisioned concurrency** and old versions/layers (code storage quota is 300 GB per Region for managed storage).

### Quotas and limits to know (from the current quotas page)

| Limit | Value |
|---|---|
| Concurrent executions | 1,000 default per Region (raisable to tens of thousands); new accounts reduced |
| Scaling rate per function | 1,000 environments per 10 seconds |
| Code storage (zip + layers, Lambda-managed) | 300 GB per Region (not increasable; use self-managed S3 storage beyond) |
| Layers per function | 5 |
| Package | 50 MB zipped upload / 250 MB unzipped; image 10 GB |
| Env vars | 4 KB |
| Resource policy | 20 KB |
| Payload | 6 MB sync, 200 MB streamed, 1 MB async |
| GetFunction API | 100 requests per second |
| Other control-plane APIs | 15 requests per second total |

Control-plane API limits matter for IaC and CI/CD with many functions: deploy in batches.

### When NOT to use these features

- Provisioned concurrency for rarely used functions (pay for nothing).
- Layers for container-image functions (not supported) or for secrets.
- RDS Proxy for a function that rarely connects (extra cost).
- Managed Instances for spiky, low-volume traffic.
- Durable functions if a simple SQS retry or Step Functions graph already fits.
- Reserved concurrency set so high it starves others.

### Alternatives and equivalents

| AWS | GCP | Azure |
|---|---|---|
| Provisioned concurrency | Min instances (Cloud Run) | Always-ready instances (Functions Premium) |
| SnapStart | Startup CPU boost / min instances | Flex Consumption always-ready |
| Aliases with weights | Cloud Run traffic splitting | Deployment slots |
| Durable functions | Workflows (service) | Durable Functions (Azure) |
| RDS Proxy | Cloud SQL connectors / Auth Proxy | Azure SQL connection pooling |
| Layers | Not equivalent (bundle deps) | Not equivalent |

### Anti-patterns

- Triggers pointing at `$LATEST` in production.
- Reserved concurrency 0 left on by mistake after an emergency stop.
- Keep-warm cron jobs instead of provisioned concurrency.
- Unbounded retries with no DLQ.
- Assuming exactly-once delivery.
- A database connection per invocation.
- Deploying 200 functions at once through the control-plane limit.
- One huge layer shared by 100 functions with breaking changes.

## 🌍 Real-world example

**Story:** "TicketFlow" sells concert tickets. Normal load is 20 requests per second. At on-sale time it jumps to 3,000 per second for 10 minutes.

**Before:** an API on Lambda with a Postgres database. At on-sale the database hit 500 connections and refused logins, and Java cold starts took 3 seconds.

**Changes:**

1. Java function enabled with **SnapStart**; cold start fell to a few hundred milliseconds.
2. **Provisioned concurrency** of 200 on the `prod` alias, raised by a scheduled scaling action 15 minutes before the on-sale.
3. **RDS Proxy** and **reserved concurrency of 400** so the DB sees a controlled load.
4. Writes go through **SQS** with `MaximumConcurrency` 100 and a DLQ; the API returns "accepted" and the client polls.
5. Deployments use **CodeDeploy canary 10% for 5 minutes** with alarms on 5xx and latency.

```mermaid
flowchart LR
    C["Clients"] --> AG["API Gateway"]
    AG --> A["alias prod (200 provisioned)"]
    A --> Q["SQS (max concurrency 100)"]
    Q --> W["Worker Lambda (reserved 400)"]
    W --> P["RDS Proxy"]
    P --> DB["Aurora PostgreSQL"]
    Q -. "poison messages" .-> DLQ["DLQ + alarm"]
```

**Cost reasoning (illustrative, verify with the pricing page):** provisioned concurrency for 200 x 1 GB for 30 minutes on on-sale days is small compared with running a 200-environment fleet all month. The queue prevents lost orders and lets the database run at a steady load.

## 🧹 Clean up

Provisioned concurrency bills while on. Delete it first.

```bash
aws lambda delete-provisioned-concurrency-config --function-name hello-lambda \
  --qualifier prod --region us-east-1
aws lambda delete-function-concurrency --function-name hello-lambda --region us-east-1
aws lambda delete-alias --function-name hello-lambda --name prod --region us-east-1
aws lambda delete-function --function-name hello-lambda --region us-east-1
aws lambda delete-layer-version --layer-name my-libs --version-number 1 --region us-east-1
```

Also delete test event source mappings, SQS queues, RDS Proxy, ECR images and CloudWatch log groups you created. If you tried Managed Instances, delete the **capacity provider** so Lambda terminates its EC2 instances.

## ⚠️ Common mistakes

1. **Triggers on `$LATEST`.**
2. **Forgetting provisioned concurrency is billed** while it exists.
3. **Reserved concurrency set to 0 or too low**, silently throttling production.
4. **No `ReportBatchItemFailures`**, so a single bad SQS message retries the whole batch.
5. **Visibility timeout lower than function timeout.**
6. **DB connection per invocation** with no proxy or cap.
7. **SnapStart without refreshing uniqueness-sensitive state.**
8. **Layer folder layout wrong.**
9. **Non-idempotent handlers.**
10. **Ignoring control-plane limits** in large deployments.

## ✅ Check yourself

**Beginner**

1. What does reserved concurrency do, and does it cost money?
2. What is the difference between a version and an alias?
3. Name two ways to reduce cold-start impact.

<details><summary>Answers</summary>

1. It guarantees and caps the number of concurrent executions for one function. It is free.
2. A version is an immutable snapshot; an alias is a named pointer to a version (or two weighted versions).
3. Provisioned concurrency, SnapStart (where supported), smaller packages, more memory, arm64.

</details>

**Architect**

4. Design a way to stop a traffic spike from overwhelming a relational database behind Lambda.
5. When would you choose Lambda Managed Instances over default Lambda?

<details><summary>Answers</summary>

4. SQS buffer with event source mapping maximum concurrency, reserved concurrency on the worker, RDS Proxy for connection pooling, DLQ for poison messages, and alarms on queue age.
5. For high-volume predictable traffic, when you need specific EC2 hardware (GPUs, Graviton families, high bandwidth) or want EC2 Savings Plans and multi-concurrency efficiency; not for spiky low-volume work that benefits from scale-to-zero.

</details>

## 🎤 Interview questions

<details><summary>1. Reserved vs provisioned concurrency?</summary>
Reserved sets a guaranteed and maximum concurrency for a function (free). Provisioned keeps environments pre-initialised to avoid cold starts and costs money. Provisioned lives within the function's available concurrency.
</details>

<details><summary>2. How do you do a safe deployment on Lambda?</summary>
Publish an immutable version, shift an alias gradually (weighted alias or CodeDeploy canary/linear), alarm on errors and latency, and roll back by moving the alias.
</details>

<details><summary>3. What happens when an async invocation fails?</summary>
Lambda retries (default 2 retries, up to the max event age of 6 hours), then drops the event unless you configured a DLQ or on-failure destination.
</details>

<details><summary>4. How does SnapStart work?</summary>
Lambda initialises the function when you publish a version, snapshots memory and disk, and restores new environments from that snapshot, avoiding repeated init. You handle state that must be unique.
</details>

<details><summary>5. How do you handle partial failures in an SQS batch?</summary>
Enable ReportBatchItemFailures and return only the failed message IDs; also configure a DLQ and make processing idempotent.
</details>

<details><summary>6. What are durable functions and when use them over Step Functions?</summary>
Lambda functions with checkpoint-and-replay that can run up to a year and pause without compute cost. Use them when workflow logic is tightly coupled to application code and you prefer code over a graph DSL; use Step Functions for visual orchestration across many AWS services.
</details>

## 📚 Official docs

- [Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)
- [Lambda runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html)
- [Lambda durable functions](https://docs.aws.amazon.com/lambda/latest/dg/durable-functions.html)
- [Lambda Managed Instances](https://docs.aws.amazon.com/lambda/latest/dg/lambda-managed-instances.html)
- [Lambda pricing](https://aws.amazon.com/lambda/pricing/)

## 🔗 Related topics

- Previous: [070-lambda-basics](../070-lambda-basics/README.md)
- Next: [072-api-gateway](../072-api-gateway/README.md)
- Related: [073-step-functions](../073-step-functions/README.md), [075-sqs](../075-sqs/README.md), [053-rds](../../05-storage-and-databases/053-rds/README.md), [085-codepipeline-and-codedeploy](../../09-cicd/085-codepipeline-and-codedeploy/README.md)
