# 070. Lambda Basics

> AWS Lambda runs your code only when something happens (a request, a file upload, a message) and bills you only for the milliseconds it runs. No servers to manage.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** $0 on a typical account (one million requests and 400,000 GB-seconds a month are free; check the pricing page for your account type)

> Region used in examples: **us-east-1**. Account id `123456789012` is a placeholder.

## 🧠 In plain English (real-world analogy)

Think of a **taxi** versus **owning a car**.

- Owning a car (an EC2 server): you pay for it every day, even when it sits in the garage. You also wash it, fuel it and service it.
- Taking a taxi (Lambda): you pay only for the ride. When no one calls, there is no cost. If 1,000 people call at once, 1,000 taxis show up.
- The taxi company handles the cars, drivers, fuel and repairs. You only say **where to go** (your code) and **who is calling** (the trigger).

| Analogy | Lambda term |
|---|---|
| A request for a ride | An event |
| The taxi | An execution environment |
| The driver's instructions | Your function code (the handler) |
| Paying per minute of the ride | Paying per millisecond of duration |
| Taxis appearing on demand | Automatic scaling |
| The first taxi taking a bit longer to arrive | Cold start |

**Where the analogy breaks:** a taxi can drive for hours. A Lambda invocation is limited (up to 30 minutes per the current quotas page; it used to be 15 minutes, and Managed Instances allow longer for async work). Also, taxis are not shared between passengers at the same moment, which matches Lambda's one-request-at-a-time model per environment, but Lambda reuses a "warm" taxi for the next ride to save startup time.

## 🤔 Why does this exist?

- A small job (resize an image, send a welcome email) does not need a server running 24 hours a day.
- Servers need patching, scaling rules, capacity planning and security updates. That is work that does not make your product better.
- Traffic is often **spiky**: quiet at night, huge at launch. Fixed servers are either wasted or overwhelmed.
- Many AWS events (an S3 upload, a queue message, a schedule) need "a little code to react". Lambda is the glue.
- Billing by use makes experiments and tiny workloads almost free.

## ⚡ In one minute

- A **Lambda function** is your code plus settings (memory, timeout, permissions).
- Lambda is **event-driven**: something triggers it, it runs, it stops.
- You pick a **runtime** (Python, Node.js, Java, .NET, Ruby, or a custom/OS-only runtime for Go, Rust and others). Runtime identifiers look like `python3.14` and `nodejs24.x`.
- Memory is **128 MB to 10,240 MB**. More memory also gives more CPU (about one vCPU at 1,769 MB).
- Timeout limit: **1,800 seconds (30 minutes)** per the current quotas page (older material says 15 minutes). Functions on Lambda Managed Instances invoked asynchronously can run up to 90 minutes.
- Billing: **requests + duration (GB-seconds)**. Always-free tier of 1 million requests and 400,000 GB-seconds per month (see pricing page).
- Lambda scales automatically, with a default account concurrency quota of **1,000** simultaneous executions in a Region (new accounts may start lower).
- The first call to a new environment is a **cold start**; later calls reuse it (**warm**).
- Lambda needs an **execution role** (IAM) to call other AWS services.

> Naming note: the AWS docs now call classic functions **Lambda Event Functions** to separate them from newer modes such as **Lambda Managed Instances**, **Lambda Web Functions** and **durable functions**. This topic covers Event Functions. See [071-lambda-advanced](../071-lambda-advanced/README.md) for the rest.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Function | Your code plus its configuration, stored in Lambda. |
| Handler | The entry point: the function Lambda calls with each event. |
| Event | A JSON document describing what happened (an HTTP request, an S3 upload). |
| Context | An object with info about this invocation (request id, time left). |
| Runtime | The language environment that runs your handler. |
| Trigger / event source | The thing that starts the function (API Gateway, S3, SQS, EventBridge...). |
| Invocation | One run of your function for one event (or one batch). |
| Execution environment | A small, isolated, secure sandbox where your code runs. |
| Cold start | Time to create a new environment and run your initialization code. |
| Warm | An already-created environment reused for the next event. |
| Execution role | The IAM role your function uses to call AWS. |
| Resource-based policy | Says who may call (invoke) your function. |
| Concurrency | How many copies of your function run at the same moment. |
| Layer | A zip of shared libraries you attach to functions. |
| Version / alias | A frozen copy of your function; a named pointer such as `prod`. |
| CloudWatch Logs | Where your function's output goes. |
| Throttle | Lambda refusing a call because a concurrency limit was hit. |

## 🟢 Level 1 - Beginner: the basics

### Theory: what happens inside Lambda

Lambda runs on a huge fleet of AWS-managed machines. You never see them. When an event arrives, this is the story:

1. **A trigger sends an event** to the Lambda service.
2. Lambda checks for a **free, warm execution environment** for that function version.
3. If none exists, Lambda creates one: it downloads your code, starts the **runtime**, and runs your **initialization code** (everything outside the handler). This is the cold start.
4. Lambda passes the **event** and **context** to your **handler**. Your code runs.
5. Your handler returns a result (or an error). Lambda records logs and metrics.
6. The environment stays **frozen but alive** for some time (minutes, not guaranteed) so the next event is fast.
7. If many events arrive at once, Lambda creates many environments in parallel. Each one handles **one event at a time** in the classic model.

```mermaid
flowchart LR
    T["Trigger: S3 upload / HTTP / queue / schedule"] --> L["Lambda service"]
    L --> W{"Warm environment free?"}
    W -->|"Yes"| H["Run handler"]
    W -->|"No"| C["Create environment: download code, start runtime, run init"]
    C --> H
    H --> R["Result + logs to CloudWatch"]
```

Why designed like this: strong **isolation** (each environment is a micro virtual machine using AWS's Firecracker technology), **fast scale** (create many small environments), and **pay-per-use** (an idle environment costs you nothing).

### Three ways to invoke

| Style | Who waits | Examples | If it fails |
|---|---|---|---|
| Synchronous | Caller waits for the result | API Gateway, function URL, SDK `Invoke` | The caller gets the error |
| Asynchronous | Lambda queues the event and returns "accepted" | S3, SNS, EventBridge | Lambda retries twice by default, then can send to a DLQ or on-failure destination |
| Poll-based (event source mapping) | Lambda reads from a source for you | SQS, Kinesis, DynamoDB Streams, Kafka | Retries per source rules; failures can go to a DLQ or be reported per item |

### The handler

Python example. Save as `lambda_function.py`:

```python
import json

# Code OUTSIDE the handler runs once per environment (cold start).
GREETING = "Hello"

def lambda_handler(event, context):
    name = event.get("name", "world")
    print(f"Request id {context.aws_request_id}, {context.get_remaining_time_in_millis()} ms left")
    return {
        "statusCode": 200,
        "body": json.dumps({"message": f"{GREETING}, {name}!"}),
    }
```

`lambda_function.lambda_handler` means "file `lambda_function`, function `lambda_handler`".

### First hands-on: create and run a function

**Cost:** free for this lab on a normal account (a few invocations).

**Console steps:**

1. Open Lambda in us-east-1. Click **Create function**.
2. Choose **Author from scratch**. Name `hello-lambda`. Runtime **Python 3.14** (or a currently supported runtime). Architecture `arm64` (cheaper per GB-second; check pricing) or `x86_64`.
3. Leave the default execution role (a basic role that writes logs). Click **Create function**.
4. Paste the code above into the editor. Click **Deploy**.
5. Click **Test**, create a test event `{"name": "Ana"}`, click **Test** again.

**CLI steps** (documented commands):

```bash
# 1. Execution role (trust policy lets Lambda assume it)
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "lambda.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF
aws iam create-role --role-name hello-lambda-role \
  --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name hello-lambda-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

# 2. Package and create
zip function.zip lambda_function.py
aws lambda create-function \
  --function-name hello-lambda \
  --runtime python3.14 \
  --handler lambda_function.lambda_handler \
  --role arn:aws:iam::123456789012:role/hello-lambda-role \
  --zip-file fileb://function.zip \
  --region us-east-1

# 3. Invoke
aws lambda invoke --function-name hello-lambda \
  --cli-binary-format raw-in-base64-out \
  --payload '{"name":"Ana"}' out.json --region us-east-1
cat out.json
```

(The role may take about 10 seconds to become usable; if `create-function` says the role cannot be assumed, wait and retry.)

**✅ You should see:**

- Console: **Execution result: succeeded** with the response `{"statusCode": 200, "body": "{\"message\": \"Hello, Ana!\"}"}`.
- CLI: `out.json` has the same content, and the command prints `"StatusCode": 200`.
- In the log output: `REPORT RequestId: ... Duration: 1.5 ms Billed Duration: ... Memory Size: 128 MB Max Memory Used: ...`. The **Init Duration** appears only on cold starts.

**What just happened?**

- You uploaded a zip. Lambda stored it, created an environment on first call, ran your handler and billed you for the duration, rounded to the millisecond.
- The execution role let Lambda write logs to CloudWatch Logs under `/aws/lambda/hello-lambda`.

### Where logs go

Anything you `print()` appears in **CloudWatch Logs**, in a log group named `/aws/lambda/<function-name>`. Each environment writes to its own log stream. Read recent logs:

```bash
aws logs tail /aws/lambda/hello-lambda --since 10m --region us-east-1
```

## 🟡 Level 2 - Practitioner: using it for real

### Theory: the lifecycle phases

Each environment goes through phases. Knowing them explains cold starts and billing.

| Phase | What happens | Billed? |
|---|---|---|
| Init | Extensions start, runtime starts, your code **outside the handler** runs | Yes. Initialization code is billed as part of duration (check the pricing page for current rules for your function type) |
| Invoke | Your handler runs for each event | Yes, per ms |
| Shutdown | Environment is retired after being idle for a while | No |

Because the environment is **reused**, you should create expensive things (database clients, SDK clients, loaded models) **outside the handler**, so warm calls skip them.

```python
import boto3, os
# Created once per environment, reused by warm invocations
s3 = boto3.client("s3")
BUCKET = os.environ["BUCKET"]

def lambda_handler(event, context):
    obj = s3.get_object(Bucket=BUCKET, Key=event["key"])
    return {"size": obj["ContentLength"]}
```

Do **not** keep per-request state in global variables as if it were safe: a warm environment may serve many different requests over time (one at a time), so never store one user's data in a global for the next user.

### Configuration you will set

| Setting | Notes |
|---|---|
| Memory | 128 to 10,240 MB. CPU scales with memory. More memory often **lowers** cost when it shortens duration enough |
| Timeout | Default 3 seconds. Set it just above the worst expected time. Maximum 1,800 s (30 min) |
| Architecture | `x86_64` or `arm64` (Graviton). arm64 is usually cheaper per GB-second and often faster |
| Environment variables | Total up to 4 KB. For secrets use Secrets Manager or Parameter Store, not plain variables |
| Ephemeral storage `/tmp` | 512 MB to 10,240 MB |
| Execution role | Least privilege: only what the function calls |
| VPC | Optional. Attach only if the function must reach private resources (RDS, internal services) |
| Layers | Up to 5 per function |
| Package size | 50 MB zipped (direct upload), 250 MB unzipped including layers; container images up to 10 GB |

### Deployment packages

| Type | Use |
|---|---|
| `.zip` archive | Simple functions. Upload via console, CLI or S3 |
| Container image (up to 10 GB, from ECR) | Big dependencies (ML libraries), custom tooling, same image pipeline as other containers (see [060-ecr](../../06-containers-and-kubernetes/060-ecr/README.md)) |

Runtimes: supported managed runtimes include Node.js 22/24/26, Python 3.11 to 3.15, Java 8/11/17/21/25, .NET 10, Ruby 3.3 to 4.0 and `provided.al2023` for compiled languages such as Go and Rust (as of December 2026). Amazon Linux 2 reached end of life on June 30, 2026; runtimes on it (for example `java8.al2`, `python3.11`) have scheduled deprecation dates in 2027. **Check the runtimes page for the exact dates before choosing.** Prefer Amazon Linux 2023 based runtimes for new work.

### Scenario 1: react to an S3 upload (async)

Goal: when an image lands in `my-bucket-123/uploads/`, write a thumbnail to `thumbs/`.

1. Create the function with a role that allows `s3:GetObject` on `uploads/*` and `s3:PutObject` on `thumbs/*` (see [015-policies-and-json](../../02-iam-and-identity/015-policies-and-json/README.md)).
2. Add an S3 event notification for `ObjectCreated` with prefix `uploads/` pointing to the function. S3 adds a resource-based permission so it may invoke the function.
3. **Important:** never write output into the same prefix that triggers the function, or you create an infinite loop and a big bill.

```bash
aws lambda add-permission --function-name make-thumb \
  --statement-id s3invoke --action lambda:InvokeFunction \
  --principal s3.amazonaws.com \
  --source-arn arn:aws:s3:::my-bucket-123 \
  --source-account 123456789012
```

The `--source-account` and `--source-arn` pair prevents someone else's bucket with the same name from invoking your function (the "confused deputy" problem).

### Scenario 2: a public HTTPS endpoint with a function URL

A **function URL** gives a function a dedicated HTTPS endpoint with no API Gateway.

```bash
aws lambda create-function-url-config --function-name hello-lambda \
  --auth-type AWS_IAM --region us-east-1
```

`AWS_IAM` requires signed requests. `NONE` makes it public (anyone with the URL can call it): only use that with care. For full API features (auth, throttling, stages, API keys) use API Gateway; see [072-api-gateway](../072-api-gateway/README.md).

### Scenario 3: process an SQS queue

An **event source mapping** polls SQS and invokes your function with a **batch** of messages.

```bash
aws lambda create-event-source-mapping \
  --function-name hello-lambda \
  --event-source-arn arn:aws:sqs:us-east-1:123456789012:orders-queue \
  --batch-size 10
```

Tips: the queue's **visibility timeout** must be at least the function timeout (AWS recommends six times, plus batching window). Use **partial batch responses** (`ReportBatchItemFailures`) so one bad message does not retry the whole batch. Set a **dead-letter queue** on the SQS queue. See [075-sqs](../075-sqs/README.md).

### Scenario 4: run on a schedule

Use **EventBridge Scheduler** or an EventBridge rule with a cron or rate expression to invoke the function. For example `rate(5 minutes)` or `cron(0 12 * * ? *)` (noon UTC daily). See [074-eventbridge](../074-eventbridge/README.md).

### Permissions: two different directions

| Direction | Mechanism | Example |
|---|---|---|
| **Who may call my function?** | Resource-based policy on the function | Allow `s3.amazonaws.com` or an API Gateway to invoke |
| **What may my function call?** | Execution role (identity policy) | Allow `dynamodb:PutItem` on one table |

Mixing these up is the most common beginner error.

### Pricing model basics

You pay for:

1. **Requests**: per million invocations (Event Functions: about $0.20 per million in US East; check the page).
2. **Duration**: GB-seconds = memory in GB x seconds run, billed to the millisecond. Example rate for x86 in US East about $0.0000166667 per GB-second; Arm is lower. Always-free tier: 1 million requests and 400,000 GB-seconds a month.
3. **Extras**: provisioned concurrency, ephemeral storage above 512 MB, data transfer, and CloudWatch Logs.

Worked example: 3 million invocations per month at 200 ms and 512 MB.

- GB-seconds = 3,000,000 x 0.2 s x 0.5 GB = 300,000 GB-s. That is inside the 400,000 free GB-s.
- Requests: 3 million - 1 million free = 2 million x $0.20 per million = $0.40.
- Total roughly **$0.40** for the month (illustrative; verify on the pricing page for your account).

New accounts: AWS Free Tier rules changed for accounts created after mid-2025 (a credit-based free plan versus a paid plan). Lambda's monthly allowance is documented on the pricing page; confirm how your plan treats it. See [005-setup-free-account-and-free-tier](../../01-aws-fundamentals/005-setup-free-account-and-free-tier/README.md).

### Monitoring

- **Metrics** in CloudWatch (namespace `AWS/Lambda`): `Invocations`, `Errors`, `Duration`, `Throttles`, `ConcurrentExecutions`, `IteratorAge` (streams).
- **Alarms:** on `Errors`, `Throttles` and `Duration` near the timeout (see [090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md)).
- **Logs:** use structured JSON logs; Lambda supports JSON log format and log level controls in function settings.
- **Tracing:** enable AWS X-Ray active tracing (see [091-xray-and-tracing](../../10-observability/091-xray-and-tracing/README.md)).

### Troubleshooting

| Symptom / message | Cause | Fix |
|---|---|---|
| `Task timed out after 3.00 seconds` | Default 3 s timeout too low or code too slow | Raise timeout, add memory, fix slow calls |
| `Runtime.ImportModuleError: No module named 'x'` | Dependency not packaged | Include it in the zip, a layer or the image |
| `AccessDeniedException ... is not authorized to perform: dynamodb:PutItem` | Execution role lacks permission | Add least-privilege permission to the role |
| `Runtime.HandlerNotFound` | Handler setting wrong | Set `file.function` correctly |
| `Rate Exceeded` / `TooManyRequestsException` (429) | Concurrency limit reached | Raise quota, set reserved concurrency, add queue buffer |
| `Unable to import module` after runtime change | Native library built for wrong architecture | Build for `arm64` or `x86_64` to match |
| Works locally, fails in Lambda with `Read-only file system` | Writing outside `/tmp` | Write only to `/tmp` |
| Function in VPC cannot reach the internet or AWS APIs | No NAT or VPC endpoint | Add NAT gateway or VPC endpoints (see [030-privatelink-and-vpc-endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)) |
| Response too large | Over 6 MB synchronous payload | Return a link (S3 presigned URL) or use response streaming |

## 🔴 Level 3 - Architect: designing with it

### Design patterns

1. **Event glue:** S3, SQS, SNS and EventBridge trigger small single-purpose functions.
2. **Web API backend:** API Gateway or function URL + Lambda + DynamoDB. Fully serverless, scale-to-zero.
3. **Queue-buffered worker:** SQS between a bursty producer and Lambda. The queue absorbs spikes; reserved concurrency protects downstream databases.
4. **Fan-out:** SNS or EventBridge to many Lambdas, each doing one job.
5. **Orchestration:** use Step Functions (see [073-step-functions](../073-step-functions/README.md)) instead of chaining functions that call each other.
6. **Scheduled automation:** housekeeping, compliance checks, cost reports.

### Design rules

- **One function, one job.** Easier to secure, test and scale.
- **Idempotent handlers.** Retries and duplicates happen (at-least-once delivery). Running twice must be safe.
- **Keep functions short.** Long jobs belong in containers or batch (see [043-aws-batch](../../04-compute/043-aws-batch/README.md)) or in durable functions or Step Functions.
- **Stateless.** State lives in DynamoDB, S3, ElastiCache or a queue.
- **Do not call function to function synchronously** for long chains: you pay twice for waiting.
- **Set timeouts to match upstream timeouts** (API Gateway has its own integration timeout limit).

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Lambda (Event Function) | Zero idle cost, auto scale, no servers | Cold starts, time and payload limits, one request per environment, vendor-specific | Spiky or low-volume event workloads |
| Lambda Managed Instances | EC2 hardware, Savings Plans, multi-concurrency | Instance-based billing, minimum capacity, steady-state fit | High-volume predictable traffic |
| Containers on ECS/Fargate (see [069-ecs-vs-eks-vs-app-runner](../../06-containers-and-kubernetes/069-ecs-vs-eks-vs-app-runner/README.md)) | No time limit, any protocol, steady cost control | You manage scaling rules and images | Long-running, steady or non-HTTP |
| EC2 | Full control | Most operations work | Special needs, licensing |
| Step Functions workflows | Visual, retries, long waits | Different model, per-transition cost | Multi-step business processes |

### Scaling behaviour and concurrency

- **Concurrency** = number of in-flight invocations. Roughly: `requests per second x average duration in seconds`. Example: 500 req/s at 200 ms = 100 concurrent.
- Default account quota: **1,000** concurrent executions per Region (soft limit, can be raised; new accounts start lower and are raised automatically based on usage).
- Each function can add up to **1,000 new execution environments every 10 seconds**.
- Synchronous request rate per function is up to **10 times concurrency**.
- **Reserved concurrency** guarantees and caps a function's share. **Provisioned concurrency** keeps environments pre-initialised (no cold start) at a standing cost.

### Cold starts: what drives them

| Factor | Effect |
|---|---|
| Runtime | Python and Node.js start fastest; Java and .NET slower |
| Package size and dependencies | Bigger = slower |
| Init code | Heavy imports and connections add time |
| VPC attachment | Modern VPC networking (Hyperplane ENIs) adds little, but first-time setup still costs |
| Memory | More memory means more CPU so init is faster |

Mitigations: smaller packages, lazy-load rarely used libraries, `arm64`, higher memory, **SnapStart** (for supported runtimes such as Java, it restores from a snapshot), and **provisioned concurrency** for latency-critical paths. For the details see [071-lambda-advanced](../071-lambda-advanced/README.md).

### HA and SLA

- Lambda runs across multiple Availability Zones in a Region automatically. If you attach a VPC, give it subnets in **at least two AZs**.
- The Lambda service has a published SLA; check the Lambda SLA page for the current figure.
- For multi-Region DR: deploy the same function in two Regions through IaC, replicate data (DynamoDB global tables, S3 replication) and route with Route 53 (see [118-disaster-recovery](../../14-reliability-engineering/118-disaster-recovery/README.md)).

### Security and IAM

- **Least privilege execution role** per function. No `*` on resources.
- **Resource-based policies** with `SourceArn` and `SourceAccount` conditions.
- **Secrets:** Secrets Manager or SSM Parameter Store; cache them outside the handler (see [097-secrets-manager-and-parameter-store](../../11-security/097-secrets-manager-and-parameter-store/README.md)).
- **Encrypt environment variables** with a KMS key when they hold anything sensitive.
- **Code signing** can enforce that only trusted packages deploy.
- **Dependencies:** scan and pin; supply-chain attacks target packages.
- **Isolation model:** each environment runs in a Firecracker micro VM, never shared between functions or accounts at the same time.

### Networking

- Default: function runs in an AWS-managed network with outbound internet. It cannot reach private VPC resources.
- VPC-attached: use private subnets, security groups, and NAT or VPC endpoints for AWS APIs. Interface quotas apply (default 3,000 ENIs per VPC, shared with other services; check).
- Use **VPC endpoints** to reach S3 and DynamoDB privately and cheaply (gateway endpoints are free).

### Cost levers

| Lever | Why |
|---|---|
| Right-size memory (power tuning) | Often cuts cost and time together |
| arm64 | Lower price per GB-second |
| Avoid long idle waits inside the function | You pay for waiting |
| Batch SQS messages | Fewer invocations |
| Filter events at the source (event filtering) | Do not invoke for events you ignore |
| Compute Savings Plans | Cover Lambda duration for steady usage |
| Reduce log volume | CloudWatch Logs ingestion is often the biggest surprise cost |
| Move steady high-volume work to containers, Managed Instances or EC2 | Break-even typically at sustained high utilisation; compare with the pricing calculator |

### Quotas and limits to know

| Limit | Value (December 2026 docs) |
|---|---|
| Memory | 128 to 10,240 MB |
| Timeout (Event Functions) | 1,800 s (30 min); 5,400 s (90 min) for async and event-source invocations on Managed Instances |
| Payload (sync) | 6 MB request and 6 MB response; 200 MB for streamed responses |
| Payload (async) | 1 MB |
| Env variables | 4 KB total |
| /tmp | 512 to 10,240 MB |
| Zip package | 50 MB zipped, 250 MB unzipped |
| Container image | 10 GB |
| Layers | 5 per function |
| Account concurrency | 1,000 default per Region, raisable; new accounts may be lower |
| Control-plane API | About 15 requests per second across most management APIs |

### When NOT to use Lambda

- Processes longer than 30 minutes with no checkpointing: use ECS, Batch, or **durable functions** or **Step Functions**.
- Steady very high throughput where per-ms billing exceeds EC2 or container cost.
- Strict ultra-low latency without tolerance for cold starts (unless using provisioned concurrency).
- Workloads needing special hardware, large local disks or protocols other than HTTP/events.
- Stateful sessions held in memory.

### Alternatives and equivalents

| AWS | GCP | Azure |
|---|---|---|
| Lambda | Cloud Run functions (Cloud Functions) | Azure Functions |
| Function URL | Cloud Run URL / HTTP function | HTTP trigger |
| EventBridge Scheduler | Cloud Scheduler | Logic Apps / Timer trigger |
| Lambda Managed Instances | Cloud Run with min instances | Functions Premium |

### Anti-patterns

- A single "monolith" function with dozens of routes and `*` permissions.
- Function calls function calls function (synchronous chain).
- Writing output to the same S3 prefix that triggers the function.
- Opening a new database connection per invocation (use pooling such as RDS Proxy; see [071-lambda-advanced](../071-lambda-advanced/README.md)).
- Secrets in environment variables stored in plain text in IaC.
- Setting memory at 128 MB for everything without measuring.
- No dead-letter or failure destination on async paths.

## 🌍 Real-world example

**Story:** "PhotoShare" lets users upload photos. Traffic is 100 uploads a day on weekdays, 50,000 on a viral weekend.

**Design:**

```mermaid
flowchart LR
    U["User uploads photo"] --> S3["S3 bucket uploads/"]
    S3 -->|"ObjectCreated"| L["Lambda: make-thumb (512 MB, arm64, 10 s)"]
    L --> T["S3 thumbs/"]
    L --> D["DynamoDB: photo metadata"]
    L -. "failures" .-> Q["SQS DLQ + alarm"]
```

**Numbers (illustrative):** Each run takes 400 ms at 512 MB = 0.2 GB-seconds. 50,000 runs on the busy weekend = 10,000 GB-seconds and 50,000 requests: effectively inside the free allowance on a typical account. Even at 2 million uploads a month: 400,000 GB-seconds (right at the free line) and 2 million requests, which is about $0.20 for requests beyond the free million, plus logs. A small EC2 fleet sized for the weekend peak would run all month for far more.

**Reasoning:** the workload is spiky and event-driven. Lambda scales from zero to hundreds of concurrent environments during the spike and back to zero, with no idle cost. Reserved concurrency of 200 protects the metadata table from overload. Failed events land in a DLQ with an alarm. If volume later became steady at hundreds of millions of invocations a month, they would re-compare against containers.

## 🧹 Clean up

```bash
aws lambda delete-function --function-name hello-lambda --region us-east-1
aws iam detach-role-policy --role-name hello-lambda-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name hello-lambda-role
aws logs delete-log-group --log-group-name /aws/lambda/hello-lambda --region us-east-1
```

If you created a function URL, S3 notification, event source mapping or schedule, delete those too. Remove local files `function.zip`, `out.json` and `trust.json`.

## ⚠️ Common mistakes

1. **Writing output into the triggering S3 prefix**, causing an infinite loop.
2. **Confusing the execution role with the resource-based policy.**
3. **Leaving the default 3-second timeout.**
4. **Initialising clients inside the handler** on every call.
5. **Public function URL with `NONE` auth** by accident.
6. **No retry or DLQ plan** for async invocations.
7. **Secrets in plain environment variables.**
8. **VPC-attached function with no route to the internet** or endpoints.
9. **Ignoring concurrency** and flooding a database.
10. **Picking a runtime near end of support.**

## ✅ Check yourself

**Beginner**

1. What are the two parts of Lambda pricing?
2. What is a cold start?
3. Which IAM thing controls what your function may call: the execution role or the resource-based policy?

<details><summary>Answers</summary>

1. Requests and duration (GB-seconds, billed per millisecond), plus extras like provisioned concurrency.
2. The extra time to create a new execution environment, download code, start the runtime and run init code before the first request.
3. The execution role. The resource-based policy controls who may invoke the function.

</details>

**Architect**

4. A function receives 400 req/s with an average duration of 250 ms. How much concurrency do you need and how does it compare to the default quota?
5. An S3-triggered function must not loop forever. List two protections.

<details><summary>Answers</summary>

4. 400 x 0.25 = about 100 concurrent executions, well under the default 1,000 (note burst scaling limits apply; per function up to 1,000 new environments per 10 seconds).
5. Write results to a different bucket or prefix and filter the trigger by prefix; add an idempotency guard (for example skip objects with a "processed" tag), and set reserved concurrency as a circuit breaker.

</details>

## 🎤 Interview questions

<details><summary>1. How does Lambda scale?</summary>
It creates a new execution environment whenever there is no free one for an event, up to the concurrency limits. Each environment handles one invocation at a time in the classic model. Scale-out per function is limited to 1,000 new environments every 10 seconds, and the account has a regional concurrency quota.
</details>

<details><summary>2. What is the difference between synchronous and asynchronous invocation?</summary>
In sync the caller waits and receives the result or error. In async Lambda queues the event, returns immediately, retries failures (two retries by default) and can route failures to a DLQ or destination.
</details>

<details><summary>3. How do you reduce cold starts?</summary>
Smaller packages, lighter init, arm64 and more memory, SnapStart where supported, and provisioned concurrency for latency-critical functions.
</details>

<details><summary>4. Why create SDK clients outside the handler?</summary>
Init code runs once per environment, so warm invocations reuse the client and skip connection setup.
</details>

<details><summary>5. When is Lambda the wrong choice?</summary>
Very long runs, steady high-volume workloads where containers or instances are cheaper, strict latency without cold-start tolerance, or special hardware needs.
</details>

<details><summary>6. How do you give a function access to DynamoDB?</summary>
Attach a least-privilege policy to the function's execution role allowing only the needed actions on the specific table.
</details>

## 📚 Official docs

- [Lambda runtimes and deprecation dates](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html)
- [Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)
- [Lambda pricing](https://aws.amazon.com/lambda/pricing/)
- [Lambda durable functions](https://docs.aws.amazon.com/lambda/latest/dg/durable-functions.html)
- [Lambda Managed Instances](https://docs.aws.amazon.com/lambda/latest/dg/lambda-managed-instances.html)

## 🔗 Related topics

- Previous: [069-ecs-vs-eks-vs-app-runner](../../06-containers-and-kubernetes/069-ecs-vs-eks-vs-app-runner/README.md)
- Next: [071-lambda-advanced](../071-lambda-advanced/README.md)
- Related: [072-api-gateway](../072-api-gateway/README.md), [075-sqs](../075-sqs/README.md), [014-roles-and-sts](../../02-iam-and-identity/014-roles-and-sts/README.md), [044-s3](../../05-storage-and-databases/044-s3/README.md)
