# 073. Step Functions

> AWS Step Functions lets you draw a multi-step process as a state machine. It runs each step in order, retries failures, waits as long as needed, and shows you exactly where every run is.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** about $0 (Standard workflows are billed per state transition and a small lab uses a few dozen; check the pricing page for your account's free allowance)

> Region used in examples: **us-east-1**. Account id `123456789012` is a placeholder.

## 🧠 In plain English (real-world analogy)

Think of a **pizza restaurant's order ticket**.

- The ticket says: 1) take order, 2) make dough, 3) add toppings, 4) bake, 5) box and deliver.
- If the oven fails at step 4, the manager does not start from zero. They **retry the baking**, or switch to the second oven, or call the customer.
- Some steps run **side by side** (one cook does the pizza, another makes the garlic bread).
- Some steps **wait** for a person: "wait until the driver picks it up".
- Every ticket has a **history**: what happened, when, and who did it.

| Analogy | Step Functions term |
|---|---|
| The order ticket template | State machine (the workflow definition) |
| One ticket being worked | Execution |
| One line on the ticket | State |
| Cook doing a task | Task state (calls Lambda or an AWS service) |
| "If vegetarian, do X, else Y" | Choice state |
| Two cooks at once | Parallel state |
| Do this for every item on the order | Map state |
| Retry the oven | Retry |
| Call the customer if the oven is broken | Catch |
| Wait for the driver | Wait state, or a callback task |

**Where the analogy breaks:** a paper ticket does not remember data. A Step Functions execution carries **JSON data** from step to step, and each state can read, change and pass it on.

## 🤔 Why does this exist?

- Real business processes have **many steps**: validate, charge, reserve stock, ship, notify. Writing this as one big function is fragile.
- Calling function A from function B from function C is hard to follow, hard to retry, and you **pay for waiting**.
- Failures need policy: how many retries, how long between, what to do after giving up, how to undo earlier steps.
- Some processes take **hours or days** (waiting for approval). A normal function cannot sit there.
- You want a **visual record** of every run for debugging and audits.

## ⚡ In one minute

- A **state machine** is a JSON document in **Amazon States Language (ASL)** that describes states and transitions. You can design it visually in **Workflow Studio**.
- **Standard workflows:** up to **1 year** per execution, exactly-once state transitions, full history for 90 days. Priced per **state transition**.
- **Express workflows:** up to **5 minutes**, very high volume (at-least-once), history in CloudWatch Logs. Priced per request and duration.
- **Service integrations:** Step Functions can call **220+ AWS services** directly (Lambda, DynamoDB, SQS, SNS, ECS, Batch, Glue, Bedrock and more) with no glue code.
- **Error handling is built in:** `Retry` with backoff, `Catch` to fallbacks.
- Input/output size per state is limited to **256 KiB**. Pass pointers (S3 keys), not big payloads.
- Standard history is capped at **25,000 events** per execution; design long loops to avoid it.
- Lambda **durable functions** are a code-first alternative for some use cases.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| State machine | The workflow definition. |
| Execution | One run of a state machine with an input. |
| State | One step. |
| ASL | Amazon States Language, the JSON format for definitions. |
| Task | A state that does work (calls a Lambda, an AWS API, an activity or an HTTP endpoint). |
| Choice | A state that branches on data. |
| Parallel | Runs several branches at once. |
| Map | Runs the same steps for each item in a list. |
| Distributed Map | Map at massive scale (up to 10,000 parallel child executions), reading items from S3. |
| Wait | Pauses for a time or until a timestamp. |
| Pass / Succeed / Fail | Utility states for shaping data or ending. |
| Retry / Catch | Error handling fields on a state. |
| Optimized integration | Purpose-built API calls (for example `arn:aws:states:::lambda:invoke`). |
| AWS SDK integration | Call almost any AWS API action from a Task state. |
| Task token (callback) | A token a task waits for another system to return, to resume the workflow. |
| JSONPath / JSONata | Languages to select and transform data between states. JSONata is the newer, simpler option. |
| Redrive | Restart a failed Standard execution from the point of failure. |
| Workflow Studio | Visual editor in the console. |

## 🟢 Level 1 - Beginner: the basics

### Theory: how a state machine runs

1. You start an **execution** with a JSON **input**.
2. Step Functions enters the **start state**, passes the input in.
3. The state does its job (call Lambda, wait, choose...). It produces an **output**.
4. The output becomes the input of the **next state**, as named by `Next`.
5. If a state fails, `Retry` and `Catch` rules decide what happens.
6. The execution ends at a state with `End: true`, a `Succeed` or a `Fail`.

The service **durably stores** the state after each transition. If anything inside AWS fails, the workflow continues from the last saved step. That is why it can wait for days.

```mermaid
stateDiagram-v2
    [*] --> ValidateOrder
    ValidateOrder --> ChargeCard
    ChargeCard --> ReserveStock
    ReserveStock --> Notify
    Notify --> [*]
    ChargeCard --> PaymentFailed: error
    PaymentFailed --> [*]
```

### The main state types

| State | Purpose | Key fields |
|---|---|---|
| `Task` | Do work | `Resource`, `Parameters`, `Retry`, `Catch`, `TimeoutSeconds` |
| `Choice` | Branch | `Choices[]` with conditions, `Default` |
| `Parallel` | Run branches together | `Branches[]` |
| `Map` | Loop over an array | `ItemsPath` / `Items`, `ItemProcessor`, `MaxConcurrency` |
| `Wait` | Delay | `Seconds` or `Timestamp` |
| `Pass` | Pass or reshape data (test or glue) | `Result`, `Parameters` |
| `Succeed` / `Fail` | End states | `Error`, `Cause` |

### Standard vs Express

| | Standard | Express |
|---|---|---|
| Maximum duration | 1 year | 5 minutes |
| Start rate | Hundreds to thousands per second (see quotas) | Very high (around 100,000 per second order of magnitude; check quotas) |
| Delivery | Exactly-once workflow execution | At-least-once (async) or at-most-once (sync) |
| Execution history | In Step Functions for 90 days after close | CloudWatch Logs only |
| Pricing | Per state transition | Per request and per duration (GB-seconds) |
| Redrive, callbacks (`.waitForTaskToken`), `.sync` integrations | Yes | `.sync` and `.waitForTaskToken` not supported |
| Best for | Long, business-critical, auditable processes | Short, high-volume event processing, IoT, streaming transforms |

### First hands-on: a three-step workflow with a retry

**Cost:** nearly free. Standard workflows bill per state transition; a lab runs fewer than 100.

**Plan:** `Hello` (Pass) -> `Wait` 5 seconds -> `Decide` (Choice) -> `Approved` or `Rejected`.

**Console steps:**

1. Open **Step Functions** -> **State machines** -> **Create state machine**.
2. Choose **Blank** (or use Workflow Studio). Type **Standard**.
3. In the **Code** view paste the definition below.
4. Name it `hello-machine`, let the console create a new execution role, and **Create**.
5. **Start execution** with the input `{"amount": 50}`.

Definition (ASL):

```json
{
  "Comment": "Tiny approval flow",
  "StartAt": "Hello",
  "States": {
    "Hello": {
      "Type": "Pass",
      "Result": "starting",
      "ResultPath": "$.status",
      "Next": "Pause"
    },
    "Pause": {
      "Type": "Wait",
      "Seconds": 5,
      "Next": "Decide"
    },
    "Decide": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.amount",
          "NumericLessThan": 100,
          "Next": "Approved"
        }
      ],
      "Default": "Rejected"
    },
    "Approved": { "Type": "Succeed" },
    "Rejected": {
      "Type": "Fail",
      "Error": "TooExpensive",
      "Cause": "Amount is 100 or more"
    }
  }
}
```

**CLI steps:**

```bash
# role: trust states.amazonaws.com (no extra permissions needed for this demo)
cat > sfn-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "states.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF
aws iam create-role --role-name hello-sfn-role \
  --assume-role-policy-document file://sfn-trust.json

aws stepfunctions create-state-machine \
  --name hello-machine \
  --definition file://hello.asl.json \
  --role-arn arn:aws:iam::123456789012:role/hello-sfn-role \
  --type STANDARD --region us-east-1

aws stepfunctions start-execution \
  --state-machine-arn arn:aws:states:us-east-1:123456789012:stateMachine:hello-machine \
  --input '{"amount": 50}' --region us-east-1
```

(Save the definition above as `hello.asl.json`.)

**✅ You should see:**

- In the console, a **graph view** with each state turning green as it completes. After about 5 seconds the execution status is **Succeeded** and the path went through `Approved`.
- With input `{"amount": 500}` the status is **Failed** with error `TooExpensive`, and the `Rejected` state is red.
- The **Execution event history** table lists every event (for example `ExecutionStarted`, `PassStateEntered`, `WaitStateEntered`).

**What just happened?**

- You defined a workflow as data. Step Functions executed it, stored progress after each step, and gave you a full timeline.
- The `Wait` state did not use compute; it just waited inside the service.

## 🟡 Level 2 - Practitioner: using it for real

### Theory: how data flows between states

Each state has **input** and **output**. You control what goes in and out with fields:

| Field (JSONPath style) | Meaning |
|---|---|
| `InputPath` | Which part of the input the state sees |
| `Parameters` | Build a new input for the task (can use `.$` to copy values) |
| `ResultSelector` | Pick parts of the task result |
| `ResultPath` | Where to put the result inside the original input (keeps earlier data) |
| `OutputPath` | Which part to pass on |

Beginners usually need only `ResultPath`: "add the task result under this key and keep the rest". For example `"ResultPath": "$.payment"` keeps the original order data and adds a `payment` object.

Newer **JSONata** mode (set `"QueryLanguage": "JSONata"`) replaces these with `Arguments`, `Output` and an `Assign` field to keep variables, using simple expressions like `{% $states.input.amount * 2 %}`. It is usually easier to read for new workflows. Check the current ASL docs for exact syntax.

### Calling AWS services directly (no Lambda)

Use a Task with the optimized integration resource:

```json
"SaveOrder": {
  "Type": "Task",
  "Resource": "arn:aws:states:::dynamodb:putItem",
  "Parameters": {
    "TableName": "orders",
    "Item": {
      "orderId": { "S.$": "$.orderId" },
      "amount": { "N.$": "States.Format('{}', $.amount)" }
    }
  },
  "ResultPath": null,
  "Next": "Notify"
}
```

Benefits: no function to write, secure by IAM, fewer moving parts, and cheaper. The state machine's **execution role** needs permission for the API it calls (here `dynamodb:PutItem` on the table).

### Integration patterns (the suffix matters)

| Suffix on Resource | Pattern | Behaviour |
|---|---|---|
| none | **Request Response** | Call the service, continue when the call returns (not when the job finishes) |
| `.sync` | **Run a Job** | Start a job (ECS task, Batch, Glue, another state machine) and **wait until it finishes**. Standard only |
| `.waitForTaskToken` | **Wait for Callback** | Pass a task token to another system; continue when it calls `SendTaskSuccess` or `SendTaskFailure`. Standard only |

Example human approval: Step Functions sends an SNS email containing the token with a link; the approver clicks, a small Lambda calls `SendTaskSuccess`, and the workflow resumes. It can wait up to a year at no compute cost.

### Error handling: Retry and Catch

```json
"ChargeCard": {
  "Type": "Task",
  "Resource": "arn:aws:states:::lambda:invoke",
  "Parameters": {
    "FunctionName": "arn:aws:lambda:us-east-1:123456789012:function:charge-card:prod",
    "Payload.$": "$"
  },
  "Retry": [
    {
      "ErrorEquals": ["Lambda.ServiceException", "Lambda.TooManyRequestsException", "States.Timeout"],
      "IntervalSeconds": 2,
      "MaxAttempts": 4,
      "BackoffRate": 2.0,
      "JitterStrategy": "FULL"
    }
  ],
  "Catch": [
    {
      "ErrorEquals": ["CardDeclined"],
      "ResultPath": "$.error",
      "Next": "NotifyDeclined"
    },
    {
      "ErrorEquals": ["States.ALL"],
      "ResultPath": "$.error",
      "Next": "RefundAndFail"
    }
  ],
  "TimeoutSeconds": 30,
  "Next": "ReserveStock"
}
```

How it works:

1. If `ChargeCard` fails with a retryable error, wait 2 s, then 4 s, 8 s, 16 s (backoff rate 2), with random jitter, up to 4 attempts.
2. If it still fails or the error is `CardDeclined`, `Catch` routes to another state and stores the error in `$.error`.
3. Always set **`TimeoutSeconds`** on tasks. Without it a stuck task can wait up to the full execution limit.

Common built-in error names: `States.ALL`, `States.Timeout`, `States.TaskFailed`, `States.Permissions`, `States.HeartbeatTimeout`, `States.DataLimitExceeded`.

### Scenario 1: order processing (Standard)

1. `Validate` (Lambda).
2. `ChargeCard` with retries.
3. `Parallel`: `ReserveStock` and `SendReceipt` run together.
4. `Ship` (callback task: wait for the warehouse system).
5. On any failure after payment, `Catch` runs a **compensation** branch (the **saga pattern**): refund, release stock, notify the customer.

### Scenario 2: process every file in an S3 folder (Map)

An **inline Map** iterates an array in the input (up to 40 concurrent iterations; good for small lists). A **Distributed Map** reads items directly from S3 (a list of objects, or a CSV/JSON file), runs up to **10,000** parallel child executions, and writes results back to S3. Use it for thousands to millions of files (image processing, log parsing, data cleanup).

```json
"ProcessFiles": {
  "Type": "Map",
  "ItemReader": {
    "Resource": "arn:aws:states:::s3:listObjectsV2",
    "Parameters": { "Bucket": "my-bucket-123", "Prefix": "incoming/" }
  },
  "MaxConcurrency": 100,
  "ItemProcessor": {
    "ProcessorConfig": { "Mode": "DISTRIBUTED", "ExecutionType": "EXPRESS" },
    "StartAt": "Resize",
    "States": {
      "Resize": {
        "Type": "Task",
        "Resource": "arn:aws:states:::lambda:invoke",
        "Parameters": {
          "FunctionName": "arn:aws:lambda:us-east-1:123456789012:function:resize",
          "Payload.$": "$"
        },
        "End": true
      }
    }
  },
  "End": true
}
```

Set `MaxConcurrency` to protect downstream limits. Add `ToleratedFailurePercentage` to continue despite a few bad items. Verify current field names in the ASL reference before you deploy.

### Scenario 3: an API that starts a workflow

An HTTP/REST API (see [072-api-gateway](../072-api-gateway/README.md)) calls `StartExecution` (REST can integrate directly; for an HTTP API, use the Step Functions integration). Returns the execution ARN immediately. For fast synchronous answers (under 5 minutes, and for API timeouts under ~30 s in practice) use **Express** with `StartSyncExecution`.

### Triggering workflows

| Trigger | How |
|---|---|
| EventBridge rule or schedule | Target = state machine (see [074-eventbridge](../074-eventbridge/README.md)) |
| API Gateway | Direct service integration |
| S3 upload | S3 -> EventBridge -> state machine (or Lambda that calls `StartExecution`) |
| SQS | EventBridge Pipes (SQS source, Step Functions target) |
| Another workflow | Nested execution (`arn:aws:states:::states:startExecution.sync:2`) |

### Pricing model basics

| Type | You pay |
|---|---|
| Standard | Per **state transition**. Example US East rate from AWS: about $0.025 per 1,000 transitions (free allowance of 4,000 per month on the legacy free tier). Retries count as extra transitions. Check the pricing page |
| Express | Per million requests plus duration in GB-seconds (memory-based billing, rounded up in 100 ms steps), and CloudWatch Logs |
| Service integrations | The called service bills separately (Lambda, DynamoDB, etc.) |
| Data transfer | Standard rates |

Because Standard bills per transition, a loop of 10,000 iterations costs about 10,000+ transitions. Express is far cheaper for very high-volume short work. A distributed map with Express child executions is a common cost-saver.

### Monitoring

- **Execution view:** coloured graph and event history; the first place to debug.
- **CloudWatch metrics** (`AWS/States`): `ExecutionsStarted`, `ExecutionsFailed`, `ExecutionsTimedOut`, `ExecutionsThrottled`, `ExecutionTime`, `ProvisionedBucketSize` and more.
- **Logging:** enable CloudWatch Logs (levels `ERROR`, `ALL`) especially for **Express**, where this is the only history.
- **X-Ray tracing** can be turned on for the state machine. See [091-xray-and-tracing](../../10-observability/091-xray-and-tracing/README.md).
- **Alarms:** `ExecutionsFailed`, `ExecutionsTimedOut`, `ExecutionThrottled` per state machine (see [090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md)).
- **EventBridge events** for execution status changes can notify Slack or open tickets.

### Troubleshooting

| Error / symptom | Cause | Fix |
|---|---|---|
| `States.Runtime` "The JSONPath ... could not be found in the input" | Path does not match the data | Check the state input in the execution view; fix `$.path` or add `Parameters` |
| `States.Permissions` / `AccessDeniedException` | Execution role lacks the action | Add the needed IAM action and resource to the state machine role |
| `States.DataLimitExceeded` | A state's data exceeded 256 KiB | Store large data in S3 and pass the key; use `ResultSelector` to trim |
| Execution fails with "history reached 25,000 events" | Long loop in a single Standard execution | Split into child executions or use Map/Distributed Map; restart as a new execution after N loops |
| `Lambda.TooManyRequestsException` | Lambda throttling | Add `Retry` with backoff; limit Map concurrency; raise Lambda concurrency |
| `States.Timeout` | Task exceeded `TimeoutSeconds` | Raise timeout or fix the backend; add heartbeat for long jobs |
| `ExecutionLimitExceeded` | Over 1,000,000 open executions in the Region | Reduce open executions or request an increase |
| Workflow stuck on callback | Task token never returned | Add `TimeoutSeconds` and a `Catch` for `States.Timeout`; verify the callback sender |
| Express run missing from history | No logging configured | Enable CloudWatch Logs on the state machine |

## 🔴 Level 3 - Architect: designing with it

### Design patterns

1. **Orchestration over choreography** for business processes with clear steps, compensation and audit needs. (Use events and choreography when services should stay loosely coupled; see [078-event-driven-architectures](../078-event-driven-architectures/README.md).)
2. **Saga with compensation:** each step has an undo; `Catch` routes to the undo chain in reverse order.
3. **Human-in-the-loop:** `.waitForTaskToken` with an approval link; set a timeout and escalation path.
4. **Fan-out / fan-in:** `Parallel` or `Map` followed by an aggregate step.
5. **Express inside Standard:** a Standard parent for audit and long waits, Express children (Distributed Map) for high-volume inner work.
6. **Polling replaced by waiting:** `Wait` + `Choice` loop or `.sync` instead of Lambdas that sleep.
7. **Idempotent tasks:** retries and redrive can run a task more than once. Use idempotency keys at each side-effecting step.
8. **Thin states, fat services:** keep ASL for flow, business logic in Lambda or services, so each can change independently.

### Standard vs Express vs durable functions vs plain code

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Standard workflow | Auditable, year-long waits, exactly-once transitions, redrive, callbacks, `.sync` | Per-transition pricing, 25,000 event history, lower start rate | Business processes, approvals, ETL pipelines |
| Express workflow | Huge throughput, cheap per run, sync invocation | 5 minutes, no callbacks/`.sync`, at-least-once, logs only | High-volume short event processing |
| Lambda durable functions | Workflow in code, language tooling, pay nothing while waiting, up to a year | Deterministic replay rules, SDK dependency, fewer service integrations, less visual | Logic tightly coupled to application code |
| Lambda calling Lambda | No new service | Pay while waiting, no built-in retries or history | Avoid for anything beyond two steps |
| SQS + workers (choreography) | Decoupled, simple, cheap | No central view, harder to reason about failure paths | Independent consumers, simple pipelines |
| Airflow/MWAA | Data engineering ecosystem, scheduling | Always-on cost, heavier | Complex data pipelines with Python DAG culture |

### Limits and quotas to design around

| Limit | Value (from the Step Functions quotas page) |
|---|---|
| Max execution time | Standard 1 year; Express 5 minutes |
| History size | Standard 25,000 events per execution; Express unlimited (logs) |
| Input/output per state, task and execution | 256 KiB |
| State machine definition size | 1 MB |
| Open executions per account per Region | 1,000,000 (Standard); raisable |
| Registered state machines | 100,000 (raisable to 150,000) |
| Standard `StateTransition` throttle | Bucket 5,000 and refill 5,000 per second in us-east-1, us-west-2, eu-west-1; 800 in other Regions. New accounts start lower |
| `StartExecution` (Standard) | Bucket 1,300 and refill 300 per second in the big three Regions; 800 and 150 elsewhere |
| `StartExecution` (Express) | Bucket 6,000 and refill 6,000 per second |
| Distributed Map | Up to 10,000 parallel child executions; child dispatch up to 1,000 per second (Express) and 100 per second (Standard) |
| Open Map Runs | 1,000 |
| Execution history retention | 90 days after close (can be requested down to 30 days) |
| Redrive window | 14 days |
| HTTP task | 60 seconds duration |
| Versions per state machine | 1,000; aliases 100 |

Handling the 25,000-event cap: break huge loops into **child executions**, use Distributed Map, or have the workflow start a new execution of itself (continue-as-new style) after N iterations.

### HA, DR and deployment safety

- Step Functions is Regional and multi-AZ managed.
- **Versions and aliases** let you publish immutable state machine versions and route traffic gradually between two versions on an alias (canary), with rollback by moving the alias.
- **Redrive** restarts a failed Standard execution from the failed step within 14 days, without rerunning earlier steps. This is a strong operations tool; make sure steps are idempotent.
- **Multi-Region DR:** deploy state machines by IaC in two Regions and route starts through EventBridge global endpoints or application logic. In-flight Standard executions do not move between Regions. Design for restart from durable business data.
- Throttling: request quota increases before launches; Standard state transition throttle surfaces as `ExecutionThrottled`.

### Security and IAM

- **Execution role per state machine**, least privilege: only the actions and resources each state needs. Avoid `*`.
- **Who can start executions** is controlled by `states:StartExecution` on the state machine ARN.
- **Cross-account:** a state machine can call a role in another account; use role assumption and conditions. Tasks that call a cross-account Lambda need resource policies.
- **Sensitive data:** execution history stores inputs and outputs for 90 days. Do not pass secrets or PII in state payloads. Pass references (Secrets Manager ARN, S3 key). Consider **customer managed KMS keys** for encrypting state machine data, and redact logs.
- **CloudTrail** logs API calls; **CloudWatch Logs** can include execution data at `ALL` level (careful).
- Principle: tasks do work, Step Functions never needs to see the secret.

### Networking

- Step Functions is a regional public service endpoint. Private access from a VPC: **interface VPC endpoint** for Step Functions (PrivateLink).
- Calls to HTTPS endpoints use the **HTTP Task** with EventBridge connections (credentials stored in Secrets Manager); 60 second limit and a token-bucket throttle (bucket 300, refill 300 per second).
- Lambda tasks in a VPC follow normal VPC rules.

### Cost levers

| Lever | Effect |
|---|---|
| Express instead of Standard for short, high-volume flows | Large saving vs per-transition billing |
| Fewer states: combine `Pass` states, use JSONata `Assign`, avoid trivial Lambda wrappers | Fewer transitions |
| Direct SDK integrations rather than Lambda "glue" | Saves Lambda cost and a transition |
| Avoid tight polling loops (`Wait` + `Choice`) | Each loop turn is several transitions; use `.sync` or callbacks |
| Distributed Map with Express children | Cheaper than Standard children for big batches |
| Trim payloads | Less data, fewer logs |
| Log only errors in Express at high volume | CloudWatch Logs can exceed workflow cost |

### When NOT to use Step Functions

- A single short function or two-step flow where code is simpler.
- Extremely latency-sensitive paths (each transition adds some overhead, so it is better for flows measured in seconds or longer).
- Heavy data processing inside the state machine itself (use Glue, EMR, Batch; Step Functions orchestrates them).
- Many millions of tiny Standard executions with trivial work (Express or SQS is cheaper).
- Logic that is mostly algorithmic code rather than orchestration (consider durable functions).

### Alternatives and equivalents

| AWS | GCP | Azure |
|---|---|---|
| Step Functions | Workflows | Durable Functions / Logic Apps |
| Lambda durable functions | Workflows with code steps | Durable Functions |
| MWAA (Airflow) | Cloud Composer | Data Factory / Managed Airflow |
| EventBridge Pipes + Step Functions | Eventarc + Workflows | Event Grid + Logic Apps |

### Anti-patterns

- Passing large payloads between states.
- No `TimeoutSeconds`, so stuck tasks hold executions open for months.
- Unbounded loops inside one Standard execution.
- Using Standard for millions of short jobs per hour.
- Business logic duplicated inside Choice states (complex rules belong in code).
- Retrying non-idempotent calls blindly.
- `Catch` that swallows errors and ends as `Succeed`.
- Secrets in state input.
- One giant state machine for the whole company instead of composed, versioned workflows.

## 🌍 Real-world example

**Story:** "ShipIt" is an online store that handles about 20,000 orders a day.

**Before:** a chain of Lambda functions calling each other. A failure after the payment step left customers charged with no order and no one noticed until support emails arrived. Engineers had no single place to see what happened to an order.

**After:** one Standard workflow per order.

```mermaid
flowchart TD
    S["Start: order event"] --> V["Validate (Lambda)"]
    V --> P["Charge card (retry x4, backoff)"]
    P -->|"CardDeclined"| N1["Notify customer"]
    P --> PAR{"Parallel"}
    PAR --> R["Reserve stock (DynamoDB direct)"]
    PAR --> RC["Send receipt (SNS direct)"]
    R --> SH["Ship: wait for warehouse callback (up to 3 days)"]
    RC --> SH
    SH --> D["Done"]
    P -->|"other error"| C["Compensate: refund + release stock"]
    SH -->|"timeout"| C
```

**Numbers (illustrative):** about 9 state transitions per successful order. 20,000 orders x 9 = 180,000 transitions per day, about 5.4 million per month. At roughly $0.025 per 1,000 transitions that is around **$135 per month** (verify the current rate; retries and failures add more). Replacing three Lambda "glue" steps with direct DynamoDB and SNS integrations cut transitions and Lambda cost. Their Distributed Map with Express children handles the nightly reconciliation of 2 million records far more cheaply than Standard children would.

**Reasoning:**

- Standard is right: the workflow waits days for warehouse callbacks and needs a full audit trail.
- Retry/Catch gives defined behaviour and the compensation path closes the "charged but no order" hole.
- The execution list gives support staff an order-by-order timeline and **redrive** restarts failures after a fix.
- Alarms on `ExecutionsFailed` and `ExecutionsTimedOut` replace customer emails as the failure signal.

## 🧹 Clean up

```bash
aws stepfunctions list-state-machines --region us-east-1
aws stepfunctions delete-state-machine \
  --state-machine-arn arn:aws:states:us-east-1:123456789012:stateMachine:hello-machine \
  --region us-east-1

aws iam delete-role --role-name hello-sfn-role
aws logs describe-log-groups --log-group-name-prefix /aws/vendedlogs/states --region us-east-1
```

Delete any log group you enabled for the state machine, plus lab Lambda functions, SNS topics, queues and DynamoDB tables. A deleted state machine stops accepting new executions and is removed after in-flight executions finish. Remove local files `hello.asl.json` and `sfn-trust.json`.

## ⚠️ Common mistakes

1. **No `TimeoutSeconds`** on tasks.
2. **Large payloads** (over 256 KiB) in state data.
3. **Missing IAM permissions** on the execution role.
4. **Looping inside one Standard execution** until it hits 25,000 events.
5. **Overwriting input** by using `ResultPath` wrongly (use `"ResultPath": "$.key"` to keep earlier data, or `null` to discard the result).
6. **Using Express** for a workflow that needs callbacks or runs longer than 5 minutes.
7. **Non-idempotent steps** with retries or redrive.
8. **Not enabling logging** for Express.
9. **Putting secrets** in inputs that are stored in history.
10. **Confusing Standard transition costs** with Lambda costs when estimating.

## ✅ Check yourself

**Beginner**

1. What is a state machine?
2. Which workflow type can run for up to a year?
3. Which fields handle retrying a failing task?

<details><summary>Answers</summary>

1. A workflow definition (JSON in Amazon States Language) describing states and how to move between them.
2. Standard workflows (Express is limited to 5 minutes).
3. `Retry` (and `Catch` for fallback after retries).

</details>

**Architect**

4. A Standard execution loops 12,000 times and fails around iteration 4,000. Explain why and how to redesign it.
5. When should you pick Express over Standard?

<details><summary>Answers</summary>

4. Each loop turn adds several history events and the Standard cap is 25,000 events per execution. Redesign with a Map or Distributed Map, child executions, or restart as a new execution after N iterations, and pass state via S3 or a database.
5. For short (under 5 minutes), very high-volume, idempotent processing where per-request pricing is cheaper and you do not need callbacks, `.sync` jobs or exactly-once semantics.

</details>

## 🎤 Interview questions

<details><summary>1. Orchestration vs choreography?</summary>
Orchestration uses a central coordinator (Step Functions) that defines the flow and handles errors; choreography has services react to events with no central controller. Orchestration gives visibility and compensation logic; choreography gives looser coupling.
</details>

<details><summary>2. How does Step Functions handle failure?</summary>
Per-state `Retry` with interval, backoff and jitter, `Catch` to route to fallback states, timeouts and heartbeats, and redrive to resume failed Standard executions from the failure point.
</details>

<details><summary>3. How do you pause for human approval?</summary>
Use a callback task (`.waitForTaskToken`): send the token to the approver's system; when they respond, call `SendTaskSuccess` or `SendTaskFailure`. It can wait up to a year without compute cost.
</details>

<details><summary>4. What is the saga pattern?</summary>
A series of local transactions each with a compensating action. If a later step fails, earlier steps are undone by running the compensations, which you model with Catch and a compensation branch.
</details>

<details><summary>5. Distributed Map vs inline Map?</summary>
Inline Map iterates over an array in the input with limited concurrency. Distributed Map reads items from S3, runs up to 10,000 parallel child executions and writes results to S3, for large-scale batch work.
</details>

<details><summary>6. Step Functions or Lambda durable functions?</summary>
Step Functions for visual, cross-service orchestration with many direct integrations and zero code between steps. Durable functions when the workflow is part of application code and you prefer writing it in a programming language.
</details>

## 📚 Official docs

- [Step Functions service quotas](https://docs.aws.amazon.com/step-functions/latest/dg/service-quotas.html)
- [Lambda durable functions](https://docs.aws.amazon.com/lambda/latest/dg/durable-functions.html)
- [Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)

## 🔗 Related topics

- Previous: [072-api-gateway](../072-api-gateway/README.md)
- Next: [074-eventbridge](../074-eventbridge/README.md)
- Related: [070-lambda-basics](../070-lambda-basics/README.md), [071-lambda-advanced](../071-lambda-advanced/README.md), [075-sqs](../075-sqs/README.md), [078-event-driven-architectures](../078-event-driven-architectures/README.md)
