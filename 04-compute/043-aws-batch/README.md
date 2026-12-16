# 043. AWS Batch

> AWS Batch runs large piles of queued jobs (like video conversion or simulations) as containers. It starts the right amount of compute, runs the jobs, then scales back to zero.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** AWS Batch itself is free. A tiny Fargate job that runs a minute costs fractions of a cent (delete the queue and environments at the end; check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Think of a **print shop with a "to-print" tray**.

Customers drop work into the tray all day: 5 posters, then 2,000 flyers, then a few books. The shop manager looks at the tray and decides how many printing machines to switch on. When the tray is empty the machines are switched off and you stop paying for electricity. If you hire cheap machines that sometimes get taken away (Spot), the manager simply puts the interrupted job back in the tray.

You never decide which machine prints which page. You only drop work in the tray and describe the work.

| Print shop analogy | AWS Batch term |
|---|---|
| A piece of work in the tray | A **job** |
| The work order form ("print on A3, 300 copies, 4 GB of memory") | A **job definition** |
| The to-print tray | A **job queue** |
| The pool of machines the manager can switch on | A **compute environment** |
| The manager who decides who prints what | The **scheduler** |
| "Print this book only after the cover is printed" | **Job dependencies** |
| 1,000 identical flyers as one order | An **array job** |
| Fair turns between busy customers | A **scheduling policy** (fair-share) |

> 💡 **Where the analogy breaks:** a print shop machine prints anything. In Batch, every job is a **container**. If your work is not packaged as a container image (or a command run inside one), Batch cannot run it.

---

## 🤔 Why does this exist?

- **Some work comes in waves.** Nightly reports, genome analysis, rendering, risk simulations. Keeping servers on all day for a 2-hour task wastes money.
- **Scheduling is hard to build.** Deciding when to start servers, which job fits where, retrying failures, and respecting dependencies is a big engineering project.
- **Cheap capacity needs handling.** Spot instances save a lot but can be taken back. Batch retries interrupted jobs for you.
- **Scientists and engineers want to submit work, not manage clusters.**
- **It builds on proven pieces.** Batch uses Amazon ECS (or Amazon EKS) under the hood, so you get container isolation without learning cluster operations.

---

## ⚡ In one minute

- **AWS Batch = a managed job queue and scheduler** for containerized batch (run-to-completion) work.
- Four main objects: **compute environment** (where jobs run), **job queue** (where jobs wait), **job definition** (what to run), **job** (one run).
- Compute can be **Fargate / Fargate Spot** (no servers), **EC2 On-Demand or Spot**, or run on **EKS**. The documentation also lists ECS Managed Instances as a supported capacity option.
- **Batch has no extra charge.** You pay for the compute it uses.
- It **scales to zero** when idle if you set minimum vCPUs to 0.
- Features: **array jobs**, **dependencies**, **retries**, **timeouts**, **multi-node parallel jobs** and **fair-share scheduling**.
- Batch also queues **SageMaker AI training jobs** with priorities.
- Not for: always-on web servers, or real-time sub-second tasks.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Batch computing** | Work that runs to completion without a person waiting, usually in large volume |
| **Job** | A unit of work, one container run |
| **Job definition** | A template: image, command, vCPU, memory, role, retries, timeout |
| **Job queue** | A list where jobs wait, with a priority; mapped to one or more compute environments |
| **Compute environment (CE)** | A pool of capacity; **managed** (Batch creates it) or **unmanaged** (you bring your own ECS instances) |
| **vCPU** | A virtual CPU, the unit used to size jobs |
| **Fargate** | AWS serverless container compute: you give CPU and memory, no servers to manage |
| **Spot** | Spare EC2 capacity at a big discount that AWS can reclaim with a short warning |
| **Array job** | One submission that starts many child jobs that share a definition (child index tells each which slice to process) |
| **Scheduling policy** | Rules that decide who goes first when many users share a queue (fair-share) |
| **Job states** | SUBMITTED, PENDING, RUNNABLE, STARTING, RUNNING, SUCCEEDED, FAILED |
| **RUNNABLE** | The job is ready and waiting for capacity (a common place to get stuck) |
| **Container image / ECR** | The packaged program; ECR is AWS's image registry |
| **Execution role** | IAM role that lets Fargate pull your image and write logs |
| **Job role** | IAM role your code uses to call AWS (for example read S3) |

---

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood (the mental model)

Batch is a **brain on top of container platforms**. The brain has two jobs: **decide when to add or remove capacity**, and **decide which waiting job goes next**.

What happens when you submit a job:

1. You call `SubmitJob` naming a **job queue** and a **job definition**.
2. The job enters the state **SUBMITTED**, then **PENDING** while Batch checks dependencies.
3. When dependencies are done, it becomes **RUNNABLE**: "ready, waiting for a seat".
4. The **scheduler** looks at the queue (highest priority queue first) and at the compute environments attached to it (in order). If there is no room, the CE **scales up**: it asks EC2 Auto Scaling for instances, or asks Fargate for tasks.
5. The job moves to **STARTING** (the container image is pulled), then **RUNNING**.
6. It ends as **SUCCEEDED** (exit code 0) or **FAILED** (non-zero exit or timeout), unless a retry strategy sends it back to RUNNABLE.
7. When the queue empties and capacity sits idle, the CE **scales back down**.

```mermaid
flowchart LR
    You["You or your app<br/>SubmitJob"] --> Q["Job queue<br/>(priority 10)"]
    Q --> S["Batch scheduler"]
    S --> CE1["Compute environment 1<br/>Spot EC2"]
    S -.-> CE2["Compute environment 2<br/>On-Demand EC2 (fallback)"]
    CE1 --> C["Containers run your jobs"]
    C --> OUT["S3 / DynamoDB / logs in CloudWatch"]
```

Why this design? Separating **what to run** (job definition), **where jobs wait** (queue) and **where they run** (compute environment) lets you swap one without touching the others. You can point the same queue first at cheap Spot, and fall back to On-Demand if Spot is scarce.

### The four objects in depth

**1. Compute environment.** Three decisions:

| Choice | Options |
|---|---|
| **Provisioning model** | Fargate, Fargate Spot, EC2 On-Demand, EC2 Spot (also EKS-based CEs) |
| **Size limits** | Minimum vCPUs (0 to scale to zero), maximum vCPUs (the cost safety cap) |
| **Placement** | VPC subnets and security groups |

For EC2 CEs you also choose **allowed instance types** (or `optimal` to let Batch pick from the C, M and R families) and an **allocation strategy**. For Spot the recommended strategy is `SPOT_PRICE_CAPACITY_OPTIMIZED`, which picks pools with low interruption risk and a good price.

**2. Job queue.** Has a **priority** number (higher runs first when queues share a CE) and an **ordered list of compute environments**. If the first CE cannot place a job, Batch tries the next.

**3. Job definition.** Container image, command, resource needs, IAM roles, environment variables, retry strategy, timeout, log driver. Definitions are **versioned**: each change creates a new revision (`my-job:3`).

**4. Job.** One execution. It can carry parameters that override the definition, plus dependencies.

### Fargate vs EC2 in one table

| | Fargate / Fargate Spot | EC2 / EC2 Spot |
|---|---|---|
| Servers to think about | None | Instance types, AMIs, disks |
| Start time | Typically about a minute | Slower for the first job if scaling from zero |
| Size limits | Limited vCPU/memory combinations per task | Any size up to the biggest instance; GPUs and local NVMe |
| Price | Higher per vCPU-hour, no idle waste | Cheaper per vCPU-hour, plus sharing instances across jobs |
| Good for | Small and medium jobs, getting started | Large, long, GPU or memory-heavy jobs; bulk cost savings |

### First hands-on: run a job on Fargate

**Cost:** Batch is free. The job runs in a tiny Fargate task for about a minute. Costs well under a cent; check the Fargate pricing page. Region: **us-east-1**.

You will use a public image so no registry setup is needed. The wizard in the console does most roles for you.

**Console steps**

1. Open **AWS Batch** in the console and choose **Get started** (or **Wizard**).
2. Choose **Fargate** as the orchestration type.
3. Job definition: name `hello-job`, image `public.ecr.aws/amazonlinux/amazonlinux:latest`, command `echo "hello from Batch"`, vCPUs `0.25`, memory `512 MiB`.
4. Compute environment: name `hello-ce`, **maximum vCPUs** `4`. Choose the default VPC subnets and a security group allowing outbound traffic.
5. Job queue: name `hello-queue`.
6. Submit the job.

✅ **You should see** the job go **RUNNABLE, STARTING, RUNNING, SUCCEEDED**. Open the job, click the **log stream** link, and read `hello from Batch` in CloudWatch Logs.

**What the wizard created for you:** the compute environment, queue, job definition and IAM roles (a Fargate task execution role). The same with the CLI is shown in Level 2 so you can see each piece.

**What just happened?**

- Batch saw one RUNNABLE job and asked Fargate for one 0.25 vCPU task.
- Fargate pulled the image, ran the command, and exited with code 0.
- Batch marked the job SUCCEEDED and released the capacity. Nothing keeps costing money when the queue is empty.

### Reading job states quickly

| State | Meaning | If stuck here... |
|---|---|---|
| SUBMITTED | Accepted by Batch | Rare |
| PENDING | Waiting for dependencies | A parent job has not finished |
| RUNNABLE | Ready, waiting for capacity | **The most common stuck state.** See troubleshooting below |
| STARTING | Container is being prepared | Image pull problem or missing permissions |
| RUNNING | Executing | Check logs |
| SUCCEEDED / FAILED | Finished | Read `statusReason` and logs |

---

## 🟡 Level 2 - Practitioner: using it for real

### The same setup, with the CLI

Replace the placeholders. `123456789012` is a fake account ID. Subnet and security group IDs come from your VPC.

```bash
# 1. Compute environment (managed, Fargate)
aws batch create-compute-environment \
  --compute-environment-name hello-ce \
  --type MANAGED \
  --compute-resources '{
    "type": "FARGATE",
    "maxvCpus": 4,
    "subnets": ["subnet-0abc1234def567890"],
    "securityGroupIds": ["sg-0abc1234def567890"]
  }' \
  --region us-east-1

# 2. Job queue pointing to it
aws batch create-job-queue \
  --job-queue-name hello-queue \
  --priority 1 \
  --compute-environment-order order=1,computeEnvironment=hello-ce \
  --region us-east-1

# 3. Job definition (Fargate container)
aws batch register-job-definition \
  --job-definition-name hello-job \
  --type container \
  --platform-capabilities FARGATE \
  --container-properties '{
    "image": "public.ecr.aws/amazonlinux/amazonlinux:latest",
    "command": ["echo", "hello from Batch"],
    "resourceRequirements": [
      {"type": "VCPU", "value": "0.25"},
      {"type": "MEMORY", "value": "512"}
    ],
    "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
    "networkConfiguration": {"assignPublicIp": "ENABLED"}
  }' \
  --region us-east-1

# 4. Submit and inspect
aws batch submit-job --job-name hello-1 --job-queue hello-queue --job-definition hello-job --region us-east-1
aws batch describe-jobs --jobs <jobId-from-previous-output> --region us-east-1
```

Notes:

- The compute environment may need a moment to become `VALID` before you can create the queue. Check with `aws batch describe-compute-environments`.
- `assignPublicIp: ENABLED` lets a task in a public subnet pull its image from the internet. In private subnets use a NAT gateway or VPC endpoints for ECR and S3 instead.
- Fargate memory and vCPU values must match allowed pairs; if the register call fails, check the Fargate task size table.
- If a flag is rejected, run `aws batch create-compute-environment help` to see the current shape.

### Config options you will use

| Setting | Where | What it does |
|---|---|---|
| **minvCpus / desiredvCpus / maxvCpus** | Compute environment (EC2) | min 0 allows scale to zero. max is the spend cap |
| **allocationStrategy** | EC2 CE | `BEST_FIT_PROGRESSIVE`, `SPOT_CAPACITY_OPTIMIZED`, `SPOT_PRICE_CAPACITY_OPTIMIZED` |
| **instanceTypes** | EC2 CE | `optimal` or a list; widen the list for better Spot availability |
| **launchTemplate** | EC2 CE | Custom AMI, bigger disks, user data, IMDSv2 requirement |
| **retryStrategy** | Job definition or job | Number of attempts (1-10) and `evaluateOnExit` rules to retry only on Spot reclaim or similar |
| **timeout** | Job definition or job | Kills a runaway job after N seconds (minimum 60) |
| **parameters** | Job definition | Placeholders like `Ref::input_file` substituted at submit time |
| **ephemeralStorage** (Fargate) | Job definition | Scratch disk beyond the default |

### Mini scenario 1: processing 10,000 images with an array job

Instead of submitting 10,000 jobs, submit one **array job** of size 10,000. Each child gets an environment variable `AWS_BATCH_JOB_ARRAY_INDEX` (0 to 9999). Your code uses it to pick its slice.

```bash
aws batch submit-job \
  --job-name thumbnails \
  --job-queue hello-queue \
  --job-definition thumb-job \
  --array-properties size=10000 \
  --region us-east-1
```

```python
# inside the container
import os
i = int(os.environ["AWS_BATCH_JOB_ARRAY_INDEX"])
keys = load_manifest()[i*10:(i+1)*10]   # each child handles 10 images
process(keys)
```

Why it matters: a single array parent keeps the queue tidy, and you can retry or cancel it as one unit. Array size is limited (up to 10,000 children; check the quotas page).

### Mini scenario 2: a dependent workflow (prepare, process, merge)

```bash
# step 1
PREP=$(aws batch submit-job --job-name prep --job-queue q --job-definition prep-job --query jobId --output text)

# step 2: waits for step 1
PROC=$(aws batch submit-job --job-name proc --job-queue q --job-definition proc-job \
  --depends-on jobId=$PREP --query jobId --output text)

# step 3: waits for step 2
aws batch submit-job --job-name merge --job-queue q --job-definition merge-job --depends-on jobId=$PROC
```

For complex flows (branching, error handling, long waits) use **AWS Step Functions**, which has a native Batch integration (`.sync` waits for the job to finish).

### Mini scenario 3: cheap and resilient with Spot, plus a fallback

Goal: run a nightly 500-vCPU workload at low cost without losing results.

1. Create `spot-ce` (EC2 Spot, `SPOT_PRICE_CAPACITY_OPTIMIZED`, many instance families, max vCPU 500).
2. Create `ondemand-ce` (EC2 On-Demand, smaller max, as backup).
3. Create one queue with order 1 = `spot-ce`, order 2 = `ondemand-ce`.
4. Job definition with `retryStrategy`: 3 attempts, retrying when the failure reason matches a Spot reclaim (`Host EC2*terminated`). Use a rule to **exit** (not retry) on real application errors so bugs do not burn money.
5. Write checkpoints to S3 so a retried job can resume.

```json
"retryStrategy": {
  "attempts": 3,
  "evaluateOnExit": [
    {"onStatusReason": "Host EC2*", "action": "RETRY"},
    {"onReason": "*", "action": "EXIT"}
  ]
}
```

### Fair-share scheduling

When several teams share a queue, a **fair-share scheduling policy** gives each **share identifier** (team or project label) a weight, so one team cannot starve the others. You attach the policy to the queue and set a share identifier when submitting jobs. Without it, a queue behaves first-in, first-out within priority.

### Integrations with other AWS services

| Service | How |
|---|---|
| **S3** | Input data and results; the job role grants access |
| **ECR** | Private image registry; the execution role pulls from it |
| **EventBridge** | Schedule jobs (`cron`) or trigger on events; also receives Batch job state-change events |
| **Step Functions** | Orchestrates multi-step flows with the `.sync` Batch integration |
| **Lambda** | Submit jobs from an S3 upload event |
| **CloudWatch Logs** | Job logs (default `awslogs` driver, group `/aws/batch/job`) |
| **EFS / FSx for Lustre** | Shared file systems for jobs that need shared data (EC2 and some Fargate setups) |
| **EKS** | Run Batch jobs as pods on your own cluster |
| **SageMaker AI** | Queue training jobs with priorities |

### Pricing model basics

- **AWS Batch: no additional charge.**
- You pay for the underlying **EC2** (per second with a minimum, for Linux), **Fargate** (per second for vCPU and memory with a one-minute minimum), plus EBS, data transfer and logs.
- Levers: **Spot** (large discounts compared with On-Demand), **Savings Plans** for steady base load, right-sized job vCPU and memory (do not over-ask), **maxvCpus** as a cap, and **scale to zero**.
- Packing: on EC2, many small jobs share one big instance, so a CE with larger instances can cost less than many separate Fargate tasks.

### Monitoring

- Job state counts per queue are visible in the console dashboard.
- **EventBridge** rule on `Batch Job State Change` with `status = FAILED` to alert via SNS.
- CloudWatch Logs for each job; set a log retention period so logs do not grow forever.
- **Container Insights** (for EKS and ECS CEs) for CPU and memory trends.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Job stays **RUNNABLE** forever | Not enough capacity, `maxvCpus` too low, instance types too small for the job, subnet has no route, service quota hit, or the CE is `INVALID` | Check CE status and `statusReason`; raise `maxvCpus`; make sure the job's vCPU/memory fits an allowed instance; check the subnets and the account's vCPU quota |
| `CannotPullContainerError` | No internet or endpoint route to the registry; wrong image name; missing execution role permissions | Public subnet with public IP, NAT gateway, or VPC endpoints for ECR and S3; fix role |
| Job fails immediately, exit code 1 | App error | Read the CloudWatch log stream |
| `OutOfMemoryError: Container killed due to memory usage` (exit 137) | Container hit its memory limit | Raise `MEMORY` in the job definition |
| Spot jobs "Host EC2 terminated" | Spot reclaim | Add retries and checkpointing; widen instance types |
| CE stuck **INVALID** | Service role, subnets, or launch template issue | `describe-compute-environments` shows the reason |
| Cannot delete a CE | Still linked to a queue or ENABLED | Disable and delete the queue first, then disable the CE, then delete |
| Job lacks AWS permissions | Using the execution role instead of a job role | Add `jobRoleArn` with the data permissions |

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

**Pattern 1: Event-driven pipeline.** S3 upload triggers EventBridge, which starts a Step Functions state machine that submits Batch jobs, then writes results to S3 and notifies via SNS.

**Pattern 2: Shared research queue.** One queue family per priority (urgent, normal, bulk), fair-share across teams, Spot-first CEs, On-Demand fallback.

**Pattern 3: HPC and tightly coupled work.** **Multi-node parallel (MNP) jobs** run one job across several EC2 instances (for MPI-style workloads) with an enhanced networking placement group. Not available on Fargate.

**Pattern 4: GPU and ML.** EC2 CEs with GPU instance families and an AMI that has drivers; or queue SageMaker AI training with priorities using Batch's service jobs.

**Pattern 5: Batch on EKS.** If your organisation already runs Kubernetes, Batch can place jobs as pods on the cluster's dedicated namespace, giving queueing and priorities on top.

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Batch on Fargate** | No servers, simple, per-job isolation | Higher unit price, size limits, no GPUs | Small and medium jobs, spiky, low ops |
| **Batch on EC2 Spot** | Cheapest at scale, GPUs and big instances, packing | Interruptions, AMI and instance management | Large fault-tolerant jobs |
| **Batch on EC2 On-Demand / Savings Plans** | Predictable | Higher cost than Spot | Deadlines that cannot slip |
| **Batch on EKS** | One cluster for everything | More moving parts | You are already on Kubernetes |
| **ECS tasks + SQS workers** | Simple, custom control | You write the scheduler, retries, priorities | A single worker type, steady stream |
| **Lambda** | Zero ops, scale to zero | 15-minute limit, memory and package limits | Short event-driven work |
| **Step Functions Map state** | Visual workflow, no cluster | Orchestration only; compute still needed | Workflows with many small steps |
| **EMR / Glue** | Distributed data processing engines | Different programming model | Spark and big data (see data topics) |

### HA, DR and SLA

- Batch is a Regional service. Jobs run in the subnets (and therefore AZs) you give the CE. **Give it subnets in several AZs** so one AZ failure or Spot shortage does not stall the queue.
- Jobs must be **idempotent** (safe to run twice). Retries, Spot reclaim and node failures can all repeat work.
- DR: keep job definitions and CE/queue settings in IaC (CloudFormation, CDK, Terraform) so you can recreate them in another Region. Keep input in S3 with cross-Region replication if needed. For the exact service SLA, check the AWS Batch SLA page.

### Security and IAM

| Role | Purpose | Least-privilege tip |
|---|---|---|
| **Batch service role** | Lets Batch manage EC2, ECS and Auto Scaling for you | Use the AWS-managed service-linked role |
| **Instance role** (EC2 CEs) | For the ECS agent on the instances | Managed ECS instance policy only |
| **Execution role** (Fargate) | Pull images, write logs | Managed task-execution policy |
| **Job role** | What your code may do | Narrow: one bucket prefix, not `s3:*` on `*` |
| **Spot fleet role** (older setups) | Spot fleet management | Prefer the service-linked role |

Other points: encrypt data in S3 and EBS with KMS; require **IMDSv2** in launch templates; keep containers non-root; scan images in ECR; use private subnets and VPC endpoints so jobs never touch the public internet.

### Networking

- Jobs need a route to **ECR and S3** to pull images and read data: NAT gateway (simple, costs per GB), or **VPC endpoints** (gateway endpoint for S3 is free; interface endpoints for ECR and CloudWatch Logs cost hourly).
- Large data movement across AZs and Regions costs money. Keep data and compute in the same Region, and ideally the same AZ for chatty tightly coupled workloads.
- For MNP jobs use a cluster placement group for low-latency networking.

### Cost levers (ranked)

1. **Spot with wide instance diversity** (the single biggest lever).
2. **Right-size** job vCPU and memory from observed usage.
3. **Fewer, longer jobs** beat thousands of 5-second jobs, because container start overhead dominates tiny jobs.
4. **maxvCpus** cap so a bug cannot launch a thousand instances.
5. **Scale to zero** (minvCpus 0).
6. **Graviton (ARM)** CEs where your code builds for ARM.
7. **Savings Plans** for the always-on baseline.

### Quotas and limits to know

Check the Batch quotas page for current values. Typical ones that matter: compute environments per account, job queues per account, job definitions and revisions, array size (up to 10,000), job timeout minimum (60 seconds), job attempts (up to 10), jobs submitted per second (throttling), and the **EC2 and Fargate vCPU quotas** that actually cap your CE no matter what `maxvCpus` says.

### When NOT to use it

- Always-on APIs or websites (use ECS, EKS or Beanstalk).
- Real-time work needing results in under a second.
- Sub-minute tiny jobs at huge volume, where scheduling overhead dominates (consider Lambda or batching more work per job).
- Spark-style distributed data processing (use EMR or Glue).

### Equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| AWS Batch | Cloud Batch | Azure Batch |

### Anti-patterns

- Setting **maxvCpus** very high "just in case", with no budget alert.
- Using **one huge CE** for everything. Separate by workload type (GPU, memory heavy, Spot, On-Demand).
- Retrying everything, including genuine bugs, three times.
- Non-idempotent jobs that double-write results on retry.
- Putting secrets in the job definition's environment instead of using Secrets Manager references.
- Leaving a CE with a large `minvCpus` so you pay when idle.

---

## 🌍 Real-world example

**Story:** a biotech startup processes DNA sequencing files. Each sample needs about 4 vCPU, 16 GB of memory and 90 minutes. They get roughly 200 samples every night after 8 pm and need results by 6 am.

```mermaid
flowchart LR
    U["Lab uploads files to S3"] --> EV["EventBridge rule"]
    EV --> SF["Step Functions"]
    SF --> Q["Batch queue"]
    Q --> CE1["Spot CE (many instance types)"]
    Q -.-> CE2["On-Demand CE (fallback)"]
    CE1 --> R["Results to S3"]
    CE2 --> R
    R --> N["SNS email: run complete"]
```

**Numbers:**

- 200 samples x 4 vCPU = 800 vCPU needed at once if all start together. They cap the Spot CE at 640 vCPU, so they finish in two waves (about 3 hours total), well before 6 am.
- Always-on cluster alternative: 640 vCPU running 24 hours. Batch alternative: about 800 vCPU for roughly 3 hours at Spot prices, scaled to zero the rest of the day. They estimated a very large saving (often 90 percent or more compared with keeping the same capacity on all day), though they validated it with the pricing calculator.
- About 6 percent of jobs were interrupted by Spot reclaims. The retry rule and S3 checkpoints made those invisible to the scientists.

**Reasoning:** the workload is bursty, fault tolerant and deadline-based, which is exactly what Batch plus Spot is built for. They chose EC2 rather than Fargate because 4 vCPU/16 GB jobs pack efficiently on larger instances and Spot is cheaper than Fargate Spot at that scale.

---

## 🧹 Clean up

Order matters: you cannot delete a compute environment that a queue still uses.

```bash
# 1. Disable then delete the queue
aws batch update-job-queue --job-queue hello-queue --state DISABLED --region us-east-1
aws batch delete-job-queue --job-queue hello-queue --region us-east-1

# 2. Disable then delete the compute environment
aws batch update-compute-environment --compute-environment hello-ce --state DISABLED --region us-east-1
aws batch delete-compute-environment --compute-environment hello-ce --region us-east-1

# 3. Optionally deregister the job definition (revision form name:number)
aws batch deregister-job-definition --job-definition hello-job:1 --region us-east-1
```

Deleting the queue and CE can take a minute; run `aws batch describe-job-queues` and `describe-compute-environments` to confirm they are gone. Also delete the CloudWatch log group `/aws/batch/job` if you do not want to keep the logs, and any IAM roles the wizard created for this lab.

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Job stuck in RUNNABLE and nobody looks at the CE | Wasted time | Check CE status, quotas, subnets and job size vs instance types |
| Asking for more memory than any allowed instance has | The job can never be placed | Match job size to instance types |
| Private subnet with no NAT or endpoints | Image pull fails | Add NAT or VPC endpoints |
| No timeout on jobs | A stuck job runs and bills forever | Set a timeout |
| Not setting `maxvCpus` thoughtfully | Cost surprises | Set a cap and an AWS Budgets alert |
| Using the execution role for application access | Permission denied in your code | Use a job role |
| Only one instance type for Spot | Frequent capacity shortages | Offer many types and families |
| Thousands of tiny jobs | Overhead dominates | Process several items per job (or use array jobs with slices) |

---

## ✅ Check yourself

**Beginner**

1. What are the four main Batch objects and what does each do?
2. A job stays in RUNNABLE. Name two things you would check.
3. Does AWS Batch cost money by itself?

**Architect**

4. You must run 100,000 short (10-second) tasks cheaply. Is plain Batch the best fit? What would you change?
5. Design a queue setup that uses Spot first but guarantees completion by a deadline.

<details>
<summary>Answers</summary>

1. **Compute environment** (capacity), **job queue** (waiting line and priority), **job definition** (template), **job** (one run).
2. Compute environment status and `maxvCpus`; whether the job's vCPU/memory fits the instance types; subnet routes; account vCPU quotas.
3. No. You pay only for the compute, storage, and data transfer it uses.
4. Probably not directly: container start overhead would dominate. Batch many tasks into each job (for example 500 tasks per array child), or use Lambda if tasks are tiny and short. Keep the CE on Spot with scale to zero.
5. One queue with order 1 = Spot CE and order 2 = On-Demand CE; retries on Spot reclaim with checkpoints; a higher-priority queue for deadline-critical work; alarms on queue depth and age of oldest job so you can switch to On-Demand if the deadline is at risk.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. What problem does AWS Batch solve?</summary>

It queues, schedules and runs containerized batch jobs, and provisions and scales the compute for them (Fargate, EC2, Spot, or EKS) so you do not build your own scheduler or keep idle servers.
</details>

<details>
<summary>2. Walk me through the lifecycle of a Batch job.</summary>

SUBMITTED, PENDING (waiting on dependencies), RUNNABLE (ready for capacity), STARTING (image pull), RUNNING, then SUCCEEDED or FAILED. Retries send it back through RUNNABLE.
</details>

<details>
<summary>3. When do you choose Fargate vs EC2 compute environments?</summary>

Fargate when you want no server management and jobs are small to medium. EC2 (especially Spot) when you need GPUs, large sizes, special AMIs, instance packing, or the lowest cost at scale.
</details>

<details>
<summary>4. How do you make Spot-based Batch jobs reliable?</summary>

Use many instance types with a capacity-optimized allocation strategy, add a retry strategy targeted at interruptions, write checkpoints, make jobs idempotent, and add an On-Demand fallback compute environment on the queue.
</details>

<details>
<summary>5. Batch vs Step Functions vs Lambda vs ECS tasks?</summary>

Batch is queue, scheduler and scaling for long container jobs. Step Functions orchestrates workflows and can call Batch. Lambda is for short event-driven code. Plain ECS tasks work but you build the queueing and retry logic.
</details>

<details>
<summary>6. How would you share Batch fairly across teams?</summary>

Use fair-share scheduling policies with share identifiers and weights on the queue, plus separate queues for different priority levels.
</details>

---

## 📚 Official docs

- [What is AWS Batch?](https://docs.aws.amazon.com/batch/latest/userguide/what-is-batch.html)
- [Components of AWS Batch](https://docs.aws.amazon.com/batch/latest/userguide/batch_components.html)
- [Getting started with AWS Batch tutorials](https://docs.aws.amazon.com/batch/latest/userguide/Batch_GetStarted.html)
- [AWS Batch pricing](https://aws.amazon.com/batch/pricing/)
- [AWS CLI reference for batch](https://docs.aws.amazon.com/cli/latest/reference/batch/index.html)

---

## 🔗 Related topics

- Previous: [042. AWS Elastic Beanstalk](../042-elastic-beanstalk/README.md)
- Next: [044. Amazon S3](../../05-storage-and-databases/044-s3/README.md)
- Related: [035. Instance Types and Purchasing Options](../035-instance-types-and-purchasing-options/README.md)
- Related: [041. Auto Scaling Groups](../041-auto-scaling-groups/README.md)
- Related: [062. ECS on Fargate](../../06-containers-and-kubernetes/062-ecs-on-fargate/README.md)
