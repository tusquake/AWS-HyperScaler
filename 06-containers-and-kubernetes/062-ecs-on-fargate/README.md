# 062. ECS on Fargate

> Fargate lets you run ECS containers with no servers to manage. You say how much CPU and memory a task needs, and AWS finds room for it, runs it in isolation, and bills you by the second.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** a few cents (a 0.25 vCPU task for 10-20 minutes; delete the service and any load balancer afterwards)

---

## 🧠 In plain English (real-world analogy)

Think of **taking a taxi versus owning a car**. With your own car (EC2), you pick the model, buy it, fuel it, service it, park it, and pay even when it sits in the garage. With a taxi (Fargate), you say "I need a seat for 2 people to go there", a car appears, and you pay only for the ride.

| Taxi analogy | Fargate term |
|---|---|
| "A car for 4 people" | Task size: **vCPU and memory** |
| The taxi that comes for you | A **microVM** that AWS starts for your task |
| Each taxi carries only your party | **One task per microVM** (isolation) |
| Meter running per second | **Per-second billing** (with a minimum) |
| Cheap off-peak taxis that can be called back | **Fargate Spot** |
| Prepaid taxi pass | **Compute Savings Plan** |
| You cannot modify the engine | No host access, no privileged containers |

> 💡 **Where the analogy breaks:** a taxi ride is billed from pickup. Fargate starts billing when image download begins, so a huge image costs you money before your app even starts.

---

## 🤔 Why does this exist?

- **Servers are chores.** Patching AMIs, rightsizing clusters, draining instances, and agent updates are work that does not make your product better.
- **Capacity planning is guesswork.** With EC2 you pay for idle space or run out of room. With Fargate, capacity follows tasks.
- **Isolation by default.** Each task gets its own kernel boundary, so you do not need to think about noisy or hostile neighbours on the same host.
- **Faster iteration.** A new service is a task definition away, not a cluster plan.
- **Pay for what the task asks for**, not for the whole instance it would have lived on.

---

## ⚡ In one minute

- **Fargate = serverless compute for containers.** It runs tasks for **ECS** (this topic) and pods for **EKS** (see [064 EKS node groups and Fargate](../064-eks-node-groups-and-fargate/README.md)).
- You choose **task-level CPU and memory** from a fixed table of valid combinations (from 0.25 vCPU / 0.5 GB up to 16 vCPU / 120 GB).
- Each task runs in its **own microVM** (Firecracker technology), with its own kernel, and its own **elastic network interface** (`awsvpc` mode is required).
- **Ephemeral storage**: 20 GiB by default, configurable up to 200 GiB per task. Persistent storage: EFS volumes, or EBS volumes attached to tasks.
- Billing: **per second** for vCPU, memory, and extra storage (plus optional OS and CPU-architecture differences). **Linux billing has a one-minute minimum**; billing starts when the image pull starts.
- **Fargate Spot** gives up to about 70 percent discount for interruptible Linux tasks (two-minute warning). **ARM (Graviton)** tasks cost less per vCPU and GB than x86.
- Limits you will feel: **no GPUs, no privileged mode, no host network or host access, no daemon-per-host model.**

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Fargate** | The serverless compute engine for ECS and EKS containers |
| **Task size** | The CPU and memory you reserve for the whole task |
| **microVM** | A very light virtual machine (Firecracker) that isolates one task |
| **Platform version** | The runtime version of Fargate (Linux versions like `1.4.0`); `LATEST` means the current recommended one |
| **Ephemeral storage** | Temporary disk shared by the containers in a task, gone when the task stops |
| **ENI** | Elastic network interface: the task's own network card and IP address |
| **Fargate Spot** | Discounted capacity that AWS can reclaim with a warning |
| **Capacity provider strategy** | Rules such as "1 base task on Fargate, then 4 of every 5 on Fargate Spot" |
| **Runtime platform** | The OS and CPU architecture of the task (`LINUX` / `X86_64` or `ARM64`) |
| **Compute Savings Plan** | A 1 or 3 year spend commitment that discounts Fargate, EC2 and Lambda |
| **SOCI** | Seekable OCI: a way to start containers before the whole image is downloaded (lazy loading) |
| **ECS Exec** | Secure shell into a running container using SSM, no SSH keys |
| **FireLens** | Fluent Bit or Fluentd sidecar for routing logs to many destinations |

---

## 🟢 Level 1 - Beginner: the basics

### What Fargate actually gives you

```mermaid
flowchart TB
  TD[Task definition cpu 512 memory 1024] --> SCH[ECS scheduler]
  SCH --> FG[Fargate control]
  FG --> MV1[microVM for task A own kernel own ENI]
  FG --> MV2[microVM for task B own kernel own ENI]
  MV1 --> SUBNET[Your VPC subnet]
  MV2 --> SUBNET
```

On EC2 launch type you think in **servers**: "I have 3 instances, each 4 vCPU. Which tasks fit?" On Fargate you think in **tasks**: "This task needs 1 vCPU and 2 GB." AWS owns the servers; you never see them.

### How it works under the hood

1. **You ask for a task.** The ECS scheduler passes the size (CPU, memory, storage, architecture) to Fargate.
2. **Fargate finds capacity** in the Availability Zone of the subnet you picked, on AWS-run hosts. It starts a **microVM** just for your task (Firecracker, the same technology as Lambda). The microVM has its own Linux kernel, so containers in different tasks do not share a kernel.
3. **Network:** an ENI from your subnet is attached, giving the task a private IP and your security group. Because the ENI comes from your subnet, your security groups, route tables and VPC Flow Logs all apply, as for any EC2 instance.
4. **Image pull:** the Fargate agent pulls the image from [ECR](../060-ecr/README.md) (or another registry) using the **task execution role**. Billing starts here.
5. **Containers start** in the microVM; logs go out via the log driver.
6. **When the task ends**, the microVM is destroyed. Nothing on it survives, which is the security feature: no leftover state, no long-lived host to attack.

**Why a microVM per task?** It gives strong isolation (the hardware-level boundary of a VM) at container-like speed. That is why you can safely run tasks from different teams or customers in the same account without thinking about co-tenancy on a host.

**What it costs you:** a task cannot be started instantly (typically tens of seconds: capacity, ENI, image pull). Large images extend it. And since each task is its own VM, there is a small per-task overhead, so very small tasks are less efficient than packing many containers on a big EC2 host.

### Valid CPU and memory combinations

Fargate accepts only certain pairs (task-level). From the ECS documentation (Linux):

| CPU (units) | vCPU | Memory options |
|---|---|---|
| 256 | 0.25 | 0.5 GB, 1 GB, 2 GB |
| 512 | 0.5 | 1 GB to 4 GB (1 GB steps) |
| 1024 | 1 | 2 GB to 8 GB (1 GB steps) |
| 2048 | 2 | 4 GB to 16 GB (1 GB steps) |
| 4096 | 4 | 8 GB to 30 GB (1 GB steps) |
| 8192 | 8 | 16 GB to 60 GB (4 GB steps) |
| 16384 | 16 | 32 GB to 120 GB (8 GB steps) |

An invalid pair (for example 256 CPU with 4 GB) fails at registration: `No Fargate configuration exists for given values`. When in doubt, check the current table in the docs, because AWS extends it over time.

Containers inside the task can each set their own `cpu` and `memory` (soft and hard) limits, but the **sum must fit inside the task size**, and **you pay for the task size, not for what the containers use**.

### What Fargate cannot do

| Not supported | Alternative |
|---|---|
| GPUs | ECS on EC2 or Managed Instances with GPU instance types |
| Privileged containers, host network, host PID | Use EC2 capacity |
| Running a daemon on every host (no hosts to see) | Put a sidecar in each task |
| Choosing the instance family | Pick size only; ARM versus x86 is your choice |
| Very large single tasks beyond the 16 vCPU / 120 GB table | EC2 |
| Docker-in-Docker builds that need privileged mode | CodeBuild or EC2 |

### First hands-on (small lab; us-east-1; a few cents)

Goal: run a Fargate service with 2 tasks and watch Fargate replace a stopped one. We use the public nginx image to avoid pushing anything. (If you ran [061 ECS overview](../061-ecs-overview/README.md), you already have a cluster.)

**Console steps**

1. **ECS** then **Clusters** then **Create cluster** `my-cluster` with **Fargate** infrastructure.
2. **Task definitions** then **Create new task definition**: family `my-nginx`, Fargate, **OS Linux/X86_64**, 0.25 vCPU, 0.5 GB, container `web` with image `public.ecr.aws/nginx/nginx:stable`, port 80, create an execution role when asked.
3. Open the cluster, **Services** then **Create**. Capacity provider strategy: **Fargate**. Task definition `my-nginx`. Service name `my-nginx-svc`, desired tasks 2. Under Networking choose the default VPC, two subnets in different AZs, a security group allowing TCP 80 from your IP, and **Public IP enabled** (lab only; production uses a load balancer and private subnets).
4. Create. Open the service **Tasks** tab until both are `Running`.
5. Open a task, copy the public IP, browse `http://<ip>`.
6. Select one task and **Stop** it. Within a minute the service starts a new one.

**CLI**

```bash
aws ecs create-service \
  --cluster my-cluster \
  --service-name my-nginx-svc \
  --task-definition my-nginx \
  --desired-count 2 \
  --capacity-provider-strategy capacityProvider=FARGATE,weight=1 \
  --network-configuration 'awsvpcConfiguration={subnets=[subnet-0abc1234,subnet-0def5678],securityGroups=[sg-0abc1234],assignPublicIp=ENABLED}'

aws ecs describe-services --cluster my-cluster --services my-nginx-svc \
  --query 'services[0].{desired:desiredCount,running:runningCount,pending:pendingCount}'
```

✅ **You should see:** `running: 2`. After you stop one task, `running` drops to 1 for a short time, then back to 2.

**What just happened?** The service asked Fargate for two microVMs in two AZs. When you stopped one, actual (1) no longer matched desired (2), so the scheduler asked Fargate for another. You never touched a server.

---

## 🟡 Level 2 - Practitioner: using it for real

### Task definition settings that are Fargate specific

```json
{
  "family": "my-api",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "1024",
  "memory": "2048",
  "runtimePlatform": { "cpuArchitecture": "ARM64", "operatingSystemFamily": "LINUX" },
  "ephemeralStorage": { "sizeInGiB": 50 },
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::123456789012:role/my-api-task-role",
  "containerDefinitions": [
    {
      "name": "api",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-api:1.4.2-arm64",
      "essential": true,
      "portMappings": [{ "containerPort": 8080 }],
      "readonlyRootFilesystem": true,
      "stopTimeout": 30,
      "healthCheck": {
        "command": ["CMD-SHELL", "curl -f http://localhost:8080/health || exit 1"],
        "interval": 15, "timeout": 5, "retries": 3, "startPeriod": 30
      },
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": { "awslogs-group": "/ecs/my-api", "awslogs-region": "us-east-1", "awslogs-stream-prefix": "api" }
      }
    }
  ]
}
```

Notes:

- `ephemeralStorage.sizeInGiB` ranges from 20 (default) to 200. You pay for the amount above 20 GiB. Ephemeral storage is encrypted by Fargate using AWS-managed keys by default.
- `ARM64` tasks need arm64 images (build multi-arch; see [059 Container fundamentals](../059-container-fundamentals/README.md)). They are billed at a lower rate than x86.
- `stopTimeout` (up to 120 seconds on Fargate) is how long ECS waits after SIGTERM before SIGKILL.
- `readonlyRootFilesystem: true` plus a writable volume for `/tmp` is a good security default.
- The health check runs **inside** the container, so the image must contain `curl` (or another tool you call).

### Fargate Spot

```bash
aws ecs create-service \
  --cluster my-cluster --service-name my-worker \
  --task-definition my-worker --desired-count 6 \
  --capacity-provider-strategy capacityProvider=FARGATE,base=2,weight=1 capacityProvider=FARGATE_SPOT,weight=4 \
  --network-configuration 'awsvpcConfiguration={subnets=[subnet-0abc1234,subnet-0def5678],securityGroups=[sg-0abc1234]}'
```

Meaning: always keep the first 2 tasks on regular Fargate (`base=2`), then split the rest 1:4 between Fargate and Fargate Spot. When AWS needs the capacity back, Spot tasks receive **SIGTERM with a two-minute warning** (the container gets a warning and, with `stopTimeout` set correctly, can finish work). ECS then replaces them. Your app must handle SIGTERM and be safe to retry. Fargate Spot is for Linux tasks only. Prices vary; look at the pricing page for current figures (the page advertises "up to a 70% discount").

Both `FARGATE` and `FARGATE_SPOT` capacity providers are available on every cluster; add them to the cluster's capacity provider list, or choose "Fargate" in the console, which sets this up.

### Storage choices

| Need | Option | Notes |
|---|---|---|
| Scratch space | Ephemeral storage (20 up to 200 GiB) | Gone when the task stops |
| Shared files across tasks and AZs | **EFS** volume mounted into the task | Network file system; see [049 EFS and FSx](../../05-storage-and-databases/049-efs-and-fsx/README.md); IAM and security groups control access |
| Block storage for one task | **EBS volume** attached when the task starts (managed by ECS) | Single task; useful for data-heavy or database-like tasks; check docs for current constraints (for example snapshots, size limits, and which launch types support it) |
| Objects | S3 via SDK | Not a mount |

Remember that Fargate tasks are disposable, so databases belong in managed services ([RDS and Aurora](../../05-storage-and-databases/053-rds/README.md)).

### Networking on Fargate

- Every task needs a subnet and security group. Plan subnet size: each running task uses one IP (and brief extra during deploys).
- **Public IP or not:** a public subnet task with a public IP can reach the internet directly. Private tasks need a **NAT gateway** or **VPC endpoints** to reach ECR, S3, CloudWatch Logs, Secrets Manager, and so on. Public IPv4 addresses are billed per hour; check the pricing page.
- **Place the ALB in public subnets** and tasks in private subnets; the ALB reaches tasks on the container port.
- **IPv6** is supported for tasks in dual-stack subnets (check the docs for the current status and limits).
- **ENI trunking and security groups per task** are automatic here: every task has its own ENI, so security groups can be as narrow as "only the ALB on port 8080".

### Platform versions

Fargate platform versions bundle the runtime, kernel and agent. Use `LATEST` (the default). New tasks pick up the current version; running tasks are replaced over time when AWS retires an old revision (you may see a retirement notice in the AWS Health Dashboard). The Linux platform version `1.4.0` introduced ephemeral storage up to 200 GiB, EFS support, and ENI/networking changes; modern defaults are newer than that.

### Faster starts

Task start time is made of: capacity and ENI provisioning, image pull, container start, health checks, load balancer registration.

| Lever | Effect |
|---|---|
| Smaller image | Fewer bytes to pull; often the biggest win |
| **SOCI (Seekable OCI) lazy loading** | Fargate can start the container before the full image is downloaded for large images (needs a SOCI index; Fargate supports it on Linux platform 1.4.0 and later; check docs) |
| Shorter load balancer health check interval and threshold | Task becomes "healthy" sooner |
| Application warm-up | Avoid very slow framework startup (heavy JVM warm-ups; consider CRaC/GraalVM/AppCDS) |
| Over-provision a small buffer using target tracking with a lower CPU target | Absorbs spikes while new tasks start |

### Monitoring and debugging

- **Container Insights** gives task-level CPU, memory, network, and storage metrics.
- **CloudWatch Logs** via `awslogs`; `ECS Exec` for a shell in a running task (needs `enableExecuteCommand` and SSM permissions on the **task role**).
- Stopped task reasons are visible in `describe-tasks` (`stoppedReason`, and container `exitCode`) for a short time after stop; send ECS task state change events to EventBridge to log them permanently.
- **Task metadata endpoint** inside the container (`ECS_CONTAINER_METADATA_URI_V4`) gives CPU/memory stats and task info.

### Pricing model basics (verified pattern; check the page for current rates)

- You pay for **vCPU-seconds**, **GB-seconds** of memory, and **extra ephemeral storage** beyond 20 GiB, from the start of the image pull to task termination, rounded up to the second with a **1-minute minimum for Linux**. (Windows has a 5-minute minimum.)
- Rates differ for **x86 and ARM**; ARM is cheaper. On the pricing page (us-east-1, Linux), the order of magnitude is roughly $0.04 per vCPU-hour and $0.0045 per GB-hour for x86, and about 20 percent less for ARM. Always confirm on the pricing page, because rates change and vary by Region.
- **Fargate Spot** (Linux): up to about 70 percent off the on-demand rate; the price changes over time.
- **Compute Savings Plans**: commit to a dollar-per-hour spend for 1 or 3 years for up to about 50 percent off on Fargate usage.
- Extra costs: load balancers, NAT gateways, public IPv4 addresses, CloudWatch Logs, data transfer.

Rule-of-thumb example: a 1 vCPU, 2 GB x86 task running 24 hours costs about (0.0405 + 2 x 0.00445) x 24, which is about $1.20 per day, or around $36 a month before discounts. A well-packed EC2 instance running many such tasks is often cheaper at steady high utilization; Fargate wins when utilization is low or spiky and when you value zero operations.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `No Fargate configuration exists for given values` | Invalid CPU / memory combination | Use the valid table |
| `ResourceInitializationError: unable to pull secrets or registry auth` | Task cannot reach Secrets Manager, ECR, or SSM (no NAT / endpoints, wrong security group) | Add NAT route or VPC endpoints; fix execution role |
| `CannotPullContainerError ... i/o timeout` | Private subnet without route to ECR / S3 | Endpoints (ecr.api, ecr.dkr, S3 gateway) or NAT |
| Task stops with `OutOfMemoryError: Container killed due to memory usage` | Hard memory limit exceeded | Increase memory or fix leaks |
| Slow starts (2+ minutes) | Big image, slow health check, long warm-up | See faster starts |
| `RunTask ... capacity is unavailable` | Temporary AZ capacity issue | Use multiple subnets/AZs; retry |
| Service cannot reach 60 tasks | Fargate vCPU quota (on-demand or Spot) | Service Quotas increase |
| Task in a public subnet cannot pull image | No public IP assigned | Enable `assignPublicIp` or use NAT/endpoints |
| Spot tasks vanish | Spot reclaim | Expected; mix on-demand base, handle SIGTERM |

---

## 🔴 Level 3 - Architect: designing with it

### Fargate versus EC2 versus Managed Instances

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Fargate** | Zero server management, strong per-task isolation, per-second billing, easy scaling | Higher unit price at steady high utilization, no GPUs or privileged mode, slower start than a warm EC2 host | Default for most services; spiky load; small teams; security-sensitive multi-tenant tasks |
| **EC2 (self-managed)** | Lowest cost at high steady utilization, full control, GPUs, host-level agents | Patching, scaling, bin-packing effort | Large steady fleets, special hardware, daemon workloads |
| **ECS Managed Instances** | EC2 instance variety (GPU, specific CPUs, high network) with AWS handling provisioning and patching | Management fee; newer feature set; check current constraints | Need EC2 features without running the fleet |
| **Lambda** | Scales to zero, event-driven, pay per ms | 15 minute max, different packaging | Short event handlers |
| **App Runner / ECS Express Mode** | Easiest deploy of a web app | Fewer knobs | Simple web apps and APIs |

A typical cost break-even: if your tasks would keep EC2 hosts above roughly 60 to 70 percent utilization around the clock, EC2 with Savings Plans or Reserved capacity tends to be cheaper; below that, or with high variance, Fargate (plus Savings Plans for the baseline and Spot for the burst) tends to win once you count the ops time. Do the calculation with real numbers (pricing calculator), not intuition.

### Capacity design

```mermaid
flowchart LR
  subgraph Strategy[Capacity provider strategy]
    B[base 3 tasks on FARGATE] --> W[Then weight 1 on FARGATE and 3 on FARGATE_SPOT]
  end
  Strategy --> TASKS[Service tasks spread across 3 AZs]
  TASKS --> ALB[ALB]
```

- **Always set a base of on-demand tasks** (enough to serve minimum traffic), then use Spot for the elastic part.
- **Spread across at least 3 AZs** (ECS spreads Fargate tasks across the AZs of your subnets by default). If one AZ has a capacity or network problem, the others continue.
- **Quotas are a design input.** Fargate vCPU quotas (on-demand and Spot, per Region) cap how many tasks you can run, and new accounts start low. Estimate: tasks x vCPU. Request increases early, and keep headroom for deployments (rolling deploys can briefly double task count).

### Security model

- **Isolation:** one task per microVM, so the kernel boundary is between tasks. Containers within the same task share the microVM kernel and the network namespace (and can see each other on `localhost`), so put only trusting containers (app plus its sidecars) in one task.
- **No host to harden.** AWS patches the runtime and agent; you still patch your images.
- **IAM:** task role per service, execution role per environment. Scope ECR, Secrets and log group resources. Use **IAM Roles for task credentials** (automatic; no keys).
- **Network:** private subnets, security group per service, VPC endpoints with policies, VPC Flow Logs; no inbound from the internet except via the load balancer.
- **Secrets:** Secrets Manager/SSM references; KMS-encrypted; the execution role needs decrypt.
- **Hardening:** `readonlyRootFilesystem`, non-root `user`, no extra Linux capabilities; use GuardDuty Runtime Monitoring for Fargate; Security Hub standards for ECS.
- **Operator access:** ECS Exec with logging to S3 or CloudWatch; deny `ecs:ExecuteCommand` outside break-glass roles.
- **Compliance:** Fargate is in scope for many AWS compliance programs; check the AWS Artifact reports for your regime.

### HA, DR and SLA

- Fargate and ECS are Regional services across AZs. Your design must use multiple subnets and a service with at least two or three tasks.
- Task replacement is automatic (self-healing); the circuit breaker protects deployments.
- **Region DR:** replicate images (ECR replication), keep infrastructure as code, replicate data (Aurora Global, DynamoDB global tables, S3 replication), and use Route 53 failover. A pilot-light with the service at a low count in the DR Region, scaled up on failover, is a common compromise (but check quotas in the DR Region, because vCPU quotas are per Region).
- Check the published AWS SLA for ECS and Fargate for the current commitment and credit terms.

### Cost levers (summary)

1. Right-size task CPU/memory using Container Insights; many services are 2x over-provisioned.
2. ARM64 (about 20 percent cheaper per unit on the published rates) where your dependencies allow.
3. Fargate Spot for stateless, retryable workloads (workers, batch, CI runners, dev/test).
4. Compute Savings Plans for the steady baseline.
5. Shrink images to shorten the billed pull time.
6. Scale to zero or near zero off-hours (scheduled scaling) for non-production.
7. Use VPC endpoints and keep chatty services in one AZ if latency/availability allow, to reduce NAT and cross-AZ charges.
8. Avoid public IPv4 where possible (hourly charge per address).
9. Reduce log volume and set retention.

### Quotas and limits (checked against docs and pricing pages; confirm in Service Quotas)

| Item | Value or note |
|---|---|
| Task size | Up to 16 vCPU and 120 GB memory (Linux) |
| Ephemeral storage | 20 GiB default, up to 200 GiB |
| Billing minimum | 1 minute (Linux), 5 minutes (Windows) |
| Fargate vCPU quotas | Per Region, separate for On-Demand and Spot; adjustable; check Service Quotas |
| Tasks launched per `run-task` call | Limited (check the API reference); ECS API calls are throttled |
| ENIs and IPs | One ENI per task; subnet IPs are the real limit |
| Containers per task definition | Limited (check current number in the docs) |

### When NOT to use Fargate

- GPU, privileged or kernel-module workloads.
- Very high, steady, well-packed workloads where EC2 with Savings Plans is clearly cheaper and you have ops capacity.
- Workloads that need instant start under 1 second (use pre-warmed capacity or Lambda).
- DaemonSet-style per-host agents (use EC2 or sidecars).
- Huge task sizes beyond the table.

### Alternatives and cross-cloud equivalents

| | AWS | Google Cloud | Azure |
|---|---|---|---|
| Serverless containers (long-running services) | Fargate (ECS/EKS), App Runner | Cloud Run, GKE Autopilot | Container Apps, ACI |
| Spot/preemptible | Fargate Spot | Spot VMs under Autopilot/Cloud Run (limited) | Spot in ACI/AKS |
| Isolation tech | Firecracker microVM | gVisor (Cloud Run) | Hyper-V isolation |

### Anti-patterns

1. **Over-sized tasks** "just in case" (you pay for the reservation, not the use).
2. **No Spot base split:** putting all production traffic on Spot, or none of the workers on Spot.
3. **Huge images** that make each start slow and each billed second wasteful.
4. **Public IPs on every task** instead of a load balancer.
5. **Stateful data on ephemeral storage.**
6. **Ignoring the vCPU quota** and failing in the middle of a traffic spike.
7. **Heavy NAT dependency** for image pulls.
8. **Using Fargate for 24x7 big steady fleets without checking** the EC2 alternative.
9. **No graceful shutdown** (ignoring SIGTERM), then losing work on Spot reclaim or deploys.

---

## 🌍 Real-world example

**Story:** A data company runs a nightly job that converts uploaded files. About 2,000 files arrive per night; each takes about 3 minutes of 2 vCPU and 4 GB. They previously kept 6 EC2 instances running all day to be ready.

```mermaid
flowchart LR
  S3[(S3 uploads)] --> EV[EventBridge]
  EV --> Q[SQS queue]
  Q --> SVC[ECS service workers on Fargate Spot base 2 on-demand]
  SVC --> OUT[(S3 results)]
  SVC --> CW[CloudWatch]
  AS[Auto scaling on queue depth per task] --> SVC
```

**Numbers and reasoning:**

- Work per night: 2,000 files x 3 minutes x 2 vCPU = 12,000 vCPU-minutes = 200 vCPU-hours, and memory 4 GB each = 400 GB-hours. On x86 Fargate rates from the pricing page (about $0.0405 per vCPU-hour, $0.00445 per GB-hour), on-demand cost is roughly 200 x 0.0405 + 400 x 0.00445 which is about $8.10 + $1.78, or about $9.90 per night. With most tasks on Spot at a steep discount the nightly cost is a few dollars, compared with 6 always-on instances (cost of 24 hours each, whether used or not).
- Scaling: a target-tracking policy on "messages per task" scales from 2 to 100 tasks within minutes; the 100-task burst needs a Fargate vCPU quota of at least 200, so they requested an increase in both on-demand and Spot quotas.
- Spot reclaims: jobs are idempotent; SQS visibility timeout returns an interrupted message to the queue; the worker handles SIGTERM by finishing the current file or releasing it.
- Image: shrinking from 1.4 GB to 250 MB saved about 30 seconds of billed pull time per task, which across 2,000 tasks is about 17 compute-hours of waste removed, plus faster scale-out.
- Operations: no patching, no AMIs, no cluster scaling. The team only watches queue depth, task failures, and the DLQ (dead-letter queue).

---

## 🧹 Clean up

```bash
aws ecs update-service --cluster my-cluster --service my-nginx-svc --desired-count 0
aws ecs delete-service --cluster my-cluster --service my-nginx-svc --force
aws ecs list-tasks --cluster my-cluster          # stop leftovers with: aws ecs stop-task --cluster my-cluster --task <arn>
aws ecs deregister-task-definition --task-definition my-nginx:1
aws ecs delete-cluster --cluster my-cluster
aws logs delete-log-group --log-group-name /ecs/my-nginx    # if it exists
```

Also delete any ALB, target group, NAT gateway, and VPC endpoints you created for the lab, and release unused Elastic IPs.

---

## ⚠️ Common mistakes

1. Choosing task size by gut feeling and never revisiting it.
2. Private subnets without NAT or endpoints, so tasks cannot pull images.
3. Forgetting that billing starts during the image pull.
4. Wrong CPU/memory pairs.
5. Not handling SIGTERM on Spot and during deployments.
6. Running only one task, or all tasks in one AZ.
7. Hitting the Fargate vCPU quota during a spike.
8. Using x86-only images on ARM tasks (and the reverse).
9. Assuming ephemeral storage persists.
10. Leaving public IPs and wide-open security groups from the lab.

---

## ✅ Check yourself

**Beginner**

1. What does "serverless" mean for Fargate?
2. How is Fargate billed?
3. Name two things you cannot do on Fargate.

<details><summary>Answers</summary>

1. You do not provision, patch or scale servers; you choose task CPU and memory and AWS runs the task on infrastructure it manages.
2. Per second for vCPU, memory and extra ephemeral storage (beyond 20 GiB), from the start of the image pull until the task ends, with a 1 minute minimum for Linux.
3. Any two: GPUs, privileged containers, host networking/host access, host-level daemons.
</details>

**Architect**

4. Why does Fargate use one microVM per task, and what does that mean for a task with several containers?
5. When would you move a service from Fargate to EC2, and what is the break-even logic?

<details><summary>Answers</summary>

4. It provides VM-level isolation with fast starts. Containers in the same task share the microVM kernel and network namespace, so group only containers that trust each other (app and its sidecars) and use separate tasks for separate trust domains.
5. When utilization is high and steady (roughly above 60 to 70 percent around the clock), you need GPUs, privileged mode or host agents, or Savings Plans on EC2 clearly beat Fargate pricing; compute the cost with the pricing calculator including ops effort. Below that, Fargate (with Savings Plans and Spot) usually wins.
</details>

---

## 🎤 Interview questions

1. **What is Fargate, and how is it different from EC2 launch type?**
   <details><summary>Answer</summary>Serverless compute for containers: you define task size, AWS runs it in an isolated microVM and bills per second. EC2 launch type has you manage instances, AMIs and scaling but allows lower cost at high utilization, GPUs and host access.</details>
2. **How do you cut Fargate cost?**
   <details><summary>Answer</summary>Right-size, ARM64, Spot for fault-tolerant work, Savings Plans for the baseline, smaller images, scheduled scaling, fewer NAT and public IPs, lower log volume.</details>
3. **What happens to a Fargate Spot task when capacity is reclaimed?**
   <details><summary>Answer</summary>It receives SIGTERM with a two-minute warning, then stops, and the service launches a replacement. Apps must handle SIGTERM and be retry-safe.</details>
4. **How do private Fargate tasks pull images?**
   <details><summary>Answer</summary>Through a NAT gateway, or through VPC endpoints for ECR API, ECR Docker and an S3 gateway endpoint, with the execution role allowed to pull.</details>
5. **How do you persist data from a Fargate task?**
   <details><summary>Answer</summary>Use EFS mounts for shared files, EBS volumes attached to a task for single-writer block storage, or managed services such as S3, RDS and DynamoDB. Ephemeral storage is temporary.</details>
6. **Why might a Fargate service fail to scale to 100 tasks?**
   <details><summary>Answer</summary>The Fargate vCPU quota for the Region (on-demand or Spot), subnet IP exhaustion, or temporary capacity limits in an AZ. Request quota increases and use multiple AZs.</details>

---

## 📚 Official docs

- [What is Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [Amazon ECS task definition parameters for Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html)
- [AWS Fargate pricing](https://aws.amazon.com/fargate/pricing/)
- [AWS CLI reference: ecs](https://docs.aws.amazon.com/cli/latest/reference/ecs/index.html)

---

## 🔗 Related topics

- Previous: [061 ECS overview](../061-ecs-overview/README.md)
- Next: [063 EKS overview and architecture](../063-eks-overview-and-architecture/README.md)
- Related: [060 ECR](../060-ecr/README.md), [064 EKS node groups and Fargate](../064-eks-node-groups-and-fargate/README.md), [069 ECS vs EKS vs App Runner](../069-ecs-vs-eks-vs-app-runner/README.md), [049 EFS and FSx](../../05-storage-and-databases/049-efs-and-fsx/README.md)
