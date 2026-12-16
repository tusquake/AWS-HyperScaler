# 061. Amazon ECS Overview

> ECS (Elastic Container Service) is AWS's own container orchestrator. You describe your containers, and ECS starts them, keeps them running, replaces failed ones, and connects them to load balancers.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~75 min | **Cost to practice:** Free to a few cents (the ECS control plane has no charge; the lab uses a tiny Fargate task for a few minutes, delete it at the end)

---

## 🧠 In plain English (real-world analogy)

Think of a **restaurant kitchen manager**. You give the manager a recipe card ("make 3 portions of dish X, each needs this much counter space"). The manager finds free cooking stations, starts the cooks, watches them, replaces anyone who faints, and when the dining room gets busy, adds more cooks.

| Kitchen analogy | ECS term |
|---|---|
| Recipe card | **Task definition** |
| One cook making one portion set | **Task** (a running copy of the task definition) |
| "Always keep 3 cooks working on this dish" | **Service** (desired count 3) |
| The whole kitchen | **Cluster** |
| Cooking stations and the building | **Capacity** (Fargate, EC2, Managed Instances, or on-premises) |
| The manager | **ECS scheduler** (the control plane) |
| A helper that reports to the manager from each station | **ECS agent** (on EC2 container instances) |
| Dispatcher sending customers to free cooks | **Load balancer** |

> 💡 **Where the analogy breaks:** the ECS manager is not a server you run or pay for. It is part of the AWS service. You pay only for the stations (capacity) your cooks use.

---

## 🤔 Why does this exist?

- **One container is easy; fifty are not.** Someone must decide which server runs which container, restart crashes, and update without downtime.
- **Docker alone is single-host.** `docker run` does not survive the host dying.
- **AWS-native integration.** ECS uses IAM roles, ALB, CloudWatch, VPC security groups, and Secrets Manager directly, with less to learn than Kubernetes.
- **No control plane to run or pay for.** Compared with managing your own orchestrator, ECS is simple.
- **Right-sized complexity.** Many teams just need "run these containers, keep them alive, scale them." ECS does that with few concepts.

---

## ⚡ In one minute

- ECS has **three layers**: **capacity** (where containers run), **controller** (the ECS scheduler), and **provisioning** (Console, CLI, SDKs, CDK, CloudFormation, Terraform).
- Core objects: **cluster**, **task definition**, **task**, **service**.
- **Task definition** = blueprint (images, CPU, memory, ports, environment, roles). It is versioned: `my-web:1`, `my-web:2`...
- **Service** = keeps N tasks running, replaces failed ones, does rolling or blue/green deployments, and registers tasks with a load balancer.
- **Standalone task** (`run-task`) = run once and finish; good for batch and migrations.
- Capacity options: **Fargate** (serverless), **EC2** (you manage instances), **ECS Managed Instances** (AWS manages EC2 for you, supports special instance types such as GPUs), **ECS Anywhere** (your own servers).
- Two IAM roles matter: the **task execution role** (ECS itself pulls images and writes logs) and the **task role** (your app calls AWS APIs).
- ECS has **no extra charge for the control plane**; you pay for the capacity.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Cluster** | A logical group of capacity and the place tasks and services live |
| **Task definition** | JSON blueprint: which containers, how much CPU and memory, ports, roles, logging |
| **Container definition** | One container's settings inside a task definition |
| **Task** | One running instance of a task definition (one or more containers started together) |
| **Service** | Keeps a desired number of tasks running and manages deployments |
| **Capacity provider** | A link between a cluster and a source of capacity (Fargate, Fargate Spot, an EC2 Auto Scaling group, or Managed Instances) |
| **Container instance** | An EC2 server registered to a cluster (EC2 launch type) |
| **ECS agent** | Program on each container instance that talks to ECS |
| **awsvpc** | Network mode where each task gets its own network interface and IP in your VPC |
| **Task role** | IAM role that your containers use to call AWS services |
| **Task execution role** | IAM role ECS uses to pull the image, fetch secrets and send logs |
| **Essential container** | If it stops, the whole task stops |
| **Sidecar** | A helper container in the same task |
| **Service Connect** | Built-in service discovery and load balancing between ECS services |
| **Deployment circuit breaker** | Automatically rolls back a failing deployment |
| **Desired / running / pending count** | How many tasks you want, have, and are starting |

---

## 🟢 Level 1 - Beginner: the basics

### The big picture

```mermaid
flowchart TB
  U[Users] --> ALB[Application Load Balancer]
  subgraph CL[ECS cluster]
    SVC[Service my-web desired count 3]
    SVC --> T1[Task 1]
    SVC --> T2[Task 2]
    SVC --> T3[Task 3]
  end
  ALB --> T1
  ALB --> T2
  ALB --> T3
  TD[Task definition my-web:3] -. blueprint .-> SVC
  ECR[(ECR image)] --> T1
```

### How ECS thinks: declare, then reconcile

ECS is a **desired-state system**. You declare "I want 3 tasks of `my-web:3`". The scheduler loops forever:

1. Look at the **desired** state (3 tasks).
2. Look at the **actual** state (2 running).
3. Act to close the gap (start 1 more).

This is called a **reconciliation loop**. It is why ECS "self-heals": a task crash makes actual (2) differ from desired (3), and the scheduler starts a replacement. You never write "if crash, restart"; you only write the goal.

### What happens when a task starts

1. You (or a service) ask ECS to run a task from task definition `my-web:3`.
2. The **scheduler** picks capacity:
   - On **Fargate**, AWS finds room and starts a microVM for the task.
   - On **EC2**, the scheduler selects a container instance with enough free CPU and memory (placement strategy).
3. If you use `awsvpc` network mode, ECS attaches a network interface (ENI) from your subnet to the task, so the task gets a real VPC IP and its own security group.
4. The **execution role** pulls the image from [ECR](../060-ecr/README.md), fetches any secrets, and sets up logging.
5. Containers start. ECS runs health checks. If the task is in a service with a load balancer, it registers the task's IP as a target after it becomes healthy.
6. When the essential container exits, the task stops. If it is a service task, the service starts a replacement.

### The task definition: the heart of ECS

A minimal Fargate task definition (JSON):

```json
{
  "family": "my-web",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "web",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0",
      "essential": true,
      "portMappings": [{ "containerPort": 8080, "protocol": "tcp" }],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/my-web",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "web"
        }
      }
    }
  ]
}
```

Key fields:

| Field | Meaning |
|---|---|
| `family` | Name of the task definition; each registration creates a new numbered **revision** |
| `cpu` / `memory` | Task-level size (required on Fargate; must be a valid combination) |
| `networkMode` | `awsvpc` (needed for Fargate), `bridge`, or `host` (EC2) |
| `executionRoleArn` | Lets ECS pull the image and write logs |
| `taskRoleArn` | (not shown) Gives your code AWS permissions |
| `containerDefinitions` | One or more containers; at least one `essential` |

Task definitions are **immutable**: changing anything means registering a new revision. Services then point to a revision, which gives you clean rollbacks.

### Three ways to run: task, service, scheduled

| Run type | What it is | Use for |
|---|---|---|
| **Service** | Keeps N tasks always running | Web apps, APIs, workers |
| **Standalone task** (`run-task`) | Runs once, then stops | Batch jobs, migrations, one-off scripts |
| **Scheduled task** | Standalone task started by an EventBridge schedule | Cron-like jobs |

### Capacity choices at a glance

| Capacity | Who manages servers | Notes |
|---|---|---|
| **Fargate** | AWS | You pay per vCPU and GB per second the task runs. See [062 ECS on Fargate](../062-ecs-on-fargate/README.md) |
| **EC2** | You | You choose instance types, patch AMIs, scale the Auto Scaling group |
| **ECS Managed Instances** | AWS manages the EC2 instances for you | EC2 flexibility (GPUs, specific CPU, high-network instances) without patching and scaling work |
| **ECS Anywhere** | You (your hardware) | Register on-premises servers or VMs to a cluster |

### First hands-on (small lab; us-east-1; a few cents)

Goal: run one container on Fargate from the console and see it serve a page. We use a public image (`nginx`) so you need no registry.

**Console steps**

1. Open the **ECS console** (Region **N. Virginia**). If asked, create the **service-linked role** (it is automatic).
2. **Clusters** then **Create cluster**. Name `my-cluster`, infrastructure **AWS Fargate (serverless)**. Create.
3. **Task definitions** then **Create new task definition**. Family `my-nginx`, launch type **AWS Fargate**, 0.25 vCPU, 0.5 GB memory, task execution role **Create new role** (or choose `ecsTaskExecutionRole`). Container: name `web`, image `public.ecr.aws/nginx/nginx:stable` (an official image published on ECR Public; any small public image works), port 80. Create.
4. Open the task definition then **Deploy** then **Run task**. Cluster `my-cluster`, launch type Fargate, choose the default VPC, a public subnet, and a security group that allows inbound TCP 80 from your IP. Turn **Public IP** on. Run.
5. Open the task, copy the **Public IP**, browse `http://<public-ip>`.

**CLI steps**

```bash
# 1. Cluster
aws ecs create-cluster --cluster-name my-cluster --region us-east-1

# 2. Register the task definition from a file (taskdef.json like the one above, with nginx image and port 80)
aws ecs register-task-definition --cli-input-json file://taskdef.json

# 3. Run one task on Fargate (use your own subnet and security group IDs)
aws ecs run-task \
  --cluster my-cluster \
  --launch-type FARGATE \
  --task-definition my-nginx \
  --network-configuration 'awsvpcConfiguration={subnets=[subnet-0abc1234],securityGroups=[sg-0abc1234],assignPublicIp=ENABLED}'

# 4. See what is running
aws ecs list-tasks --cluster my-cluster
aws ecs describe-tasks --cluster my-cluster --tasks <task-arn> \
  --query 'tasks[0].{status:lastStatus,desired:desiredStatus,stop:stoppedReason}'
```

✅ **You should see:** the task status move `PROVISIONING` then `PENDING` then `RUNNING` (about 30-60 seconds). The public IP shows the nginx welcome page.

**What just happened?** ECS read your task definition, asked Fargate for a 0.25 vCPU / 0.5 GB microVM, attached a network interface in your subnet, pulled the image using the execution role, and started the container. Because you used `run-task` (not a service), nothing will restart it if it stops.

---

## 🟡 Level 2 - Practitioner: using it for real

### Services in detail

A **service** adds the always-on behaviour:

```bash
aws ecs create-service \
  --cluster my-cluster \
  --service-name my-web \
  --task-definition my-nginx \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration 'awsvpcConfiguration={subnets=[subnet-0abc1234,subnet-0def5678],securityGroups=[sg-0abc1234],assignPublicIp=DISABLED}' \
  --load-balancers 'targetGroupArn=arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/my-tg/0123456789abcdef,containerName=web,containerPort=80' \
  --deployment-configuration 'deploymentCircuitBreaker={enable=true,rollback=true}'
```

What the service does for you:

- Keeps `desiredCount` tasks running across the subnets (spreading over Availability Zones).
- Replaces unhealthy tasks (based on container health checks and load balancer health checks).
- Registers each task with the target group, and drains connections when stopping tasks.
- Performs deployments when you update the task definition.
- Integrates with **Application Auto Scaling** to change `desiredCount`.

### Deployments

| Type | How | Rollback | Use when |
|---|---|---|---|
| **Rolling update** (ECS default) | Starts new tasks and stops old ones gradually, controlled by `minimumHealthyPercent` (default 100) and `maximumPercent` (default 200) | Circuit breaker rolls back automatically | Most services |
| **Blue/green** | A new set (green) is built beside the old (blue); traffic shifts, either all at once, linear, or canary-style, with a bake time. Supported natively by ECS services with Application/Network Load Balancer and Service Connect (check docs for current options) and also via CodeDeploy | Shift traffic back to blue | You need a safe, instant rollback |
| **External** | A third-party controller manages deployments | Depends | Custom systems |

Rolling update numbers example: desired 4, min healthy 100, max 200. ECS starts up to 4 new tasks (200 percent = 8 total), waits until they are healthy, then stops the old 4. You never drop below 4 healthy tasks, at the price of briefly paying for 8.

Health check grace period: a service attached to a load balancer has `healthCheckGracePeriodSeconds`; set it longer than your app's start time, or ECS may kill slow-starting tasks.

### Networking modes

| Mode | Each task gets | Notes |
|---|---|---|
| **awsvpc** | Its own ENI, IP, and security group | Required on Fargate; the best isolation; ENIs count against subnet IPs and instance limits on EC2 |
| **bridge** | Docker bridge networking via the host | EC2 only; port mapping via host ports (dynamic ports) |
| **host** | Uses the host's network directly | EC2 only; fastest, but port conflicts |

Use `awsvpc` unless you have a reason not to. Plan subnet sizes: every running task consumes an IP address.

### Roles: the two you will confuse

| Role | Who uses it | Typical permissions |
|---|---|---|
| **Task execution role** | The ECS agent / Fargate, before and around your code | Pull from ECR, write CloudWatch Logs, read Secrets Manager or SSM parameters referenced in the task definition |
| **Task role** | **Your application code** inside the container | Read an S3 bucket, write to DynamoDB, send to SQS |

Rule: if the AWS SDK in your code needs a permission, it goes on the **task role**. If ECS needs it to start the task, it goes on the **execution role**. Credentials are delivered to your container automatically through a local metadata endpoint; no access keys needed.

### Secrets and configuration

```json
"secrets": [
  { "name": "DB_PASSWORD",
    "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:prod/db-AbCdEf" }
],
"environment": [ { "name": "APP_ENV", "value": "prod" } ]
```

ECS injects the secret as an environment variable at start. The execution role needs `secretsmanager:GetSecretValue` (and KMS decrypt if a customer key encrypts it). Changing the secret does not change running tasks; restart or redeploy.

### Service discovery and talking between services

| Option | What it is | Choose when |
|---|---|---|
| **Application Load Balancer** | Path or host based routing, public or internal | North-south traffic and shared front doors |
| **Service Connect** | Built-in proxy sidecar managed by ECS gives short names (`http://orders:8080`), retries, and metrics between services in a namespace | Service-to-service calls inside ECS (recommended over legacy discovery) |
| **Cloud Map service discovery (DNS)** | Registers task IPs in a private DNS name | Simple DNS-based discovery |
| **VPC Lattice** | Managed application networking across VPCs and compute types | Cross-VPC and mixed-compute connectivity |

### Autoscaling

Service auto scaling changes `desiredCount` using Application Auto Scaling:

- **Target tracking** (simplest): keep average CPU near 60 percent, or `ALBRequestCountPerTarget` near a value.
- **Step scaling**: bigger steps for bigger alarms.
- **Scheduled scaling**: scale up before known peaks.

```bash
aws application-autoscaling register-scalable-target \
  --service-namespace ecs --scalable-dimension ecs:service:DesiredCount \
  --resource-id service/my-cluster/my-web --min-capacity 2 --max-capacity 10

aws application-autoscaling put-scaling-policy \
  --service-namespace ecs --scalable-dimension ecs:service:DesiredCount \
  --resource-id service/my-cluster/my-web --policy-name cpu60 \
  --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration '{"TargetValue":60.0,"PredefinedMetricSpecification":{"PredefinedMetricType":"ECSServiceAverageCPUUtilization"}}'
```

On EC2 capacity, tasks also need servers: use a **capacity provider** with managed scaling so the Auto Scaling group grows when tasks cannot be placed.

### EC2 launch type: what changes

- You run an **ECS-optimized AMI** (Amazon Linux 2023 based; Amazon Linux 2 is reaching end of life, so choose the AL2023 variant or Bottlerocket) with the ECS agent preinstalled.
- Instances join the cluster via user data (`ECS_CLUSTER=my-cluster` in `/etc/ecs/ecs.config`).
- **Placement strategies**: `spread` (by AZ or instance, for availability) and `binpack` (pack tightly to save money); **constraints** such as instance type.
- You manage patching, draining, and scale. **ECS Managed Instances** removes that work while keeping EC2 instance choice.

### Monitoring and logs

- **CloudWatch Container Insights** for cluster, service and task CPU, memory, network metrics.
- Default service metrics: `CPUUtilization`, `MemoryUtilization`, plus load balancer metrics (`TargetResponseTime`, `HTTPCode_Target_5XX_Count`).
- **Logs:** the `awslogs` driver sends stdout to CloudWatch Logs; **FireLens** (Fluent Bit sidecar) routes logs to other destinations.
- **ECS Exec** (`aws ecs execute-command`) gives a shell inside a running container using SSM, with IAM controlling access and CloudTrail auditing it. It needs the task role to include SSM messages permissions and `enableExecuteCommand` on the service or task.
- **Events:** ECS emits task and service state changes to EventBridge.

### Pricing model basics

- **ECS control plane: no charge.**
- **Fargate:** per vCPU-second and GB-second (minimum billing duration per task and rounding rules are on the pricing page), plus optional extra ephemeral storage. Fargate Spot and Savings Plans reduce it.
- **EC2:** normal EC2 instance prices (On-Demand, Reserved, Savings Plans, Spot).
- **Managed Instances:** EC2 instance price plus a management fee; see the pricing page.
- Extras: load balancers, NAT gateways, data transfer, CloudWatch Logs ingestion, and ECR storage.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Task stops with `CannotPullContainerError` | No route to ECR, wrong image URI, or execution role lacks ECR permissions | NAT or VPC endpoints plus S3 gateway; fix role; see [060 ECR](../060-ecr/README.md) |
| `ResourceInitializationError` (secrets, logs) | Cannot reach Secrets Manager, SSM or CloudWatch from the subnet | Endpoints or NAT; execution role permissions |
| Task `STOPPED` with exit code 137 | Out of memory (hard memory limit) or killed during stop timeout | Raise memory; handle SIGTERM |
| Task `STOPPED` with exit code 1 or 0 quickly | App crashed or exited | Read the CloudWatch log stream of the task |
| Service stuck: `unable to place a task because no container instance met all of its requirements` | (EC2) No instance with enough CPU, memory or ENIs | Add capacity; lower task size; check capacity provider |
| Tasks keep restarting, load balancer shows `unhealthy` | Wrong health check path or port, security group blocks ALB, startup slower than the grace period | Fix target group settings and the security group; increase grace period |
| Deployment never completes | New tasks fail health checks | Look at stopped task reasons; the circuit breaker rolls back if enabled |
| `service ... was unable to place a task` on Fargate, "capacity unavailable" | Temporary capacity shortage in an AZ | Use several subnets and AZs; retry |
| Cannot `execute-command` | Missing `enableExecuteCommand` or SSM permissions on task role | Enable on the service, redeploy, fix the role |

---

## 🔴 Level 3 - Architect: designing with it

### Reference architecture: web tier plus workers

```mermaid
flowchart TB
  R53[Route 53] --> CF[CloudFront optional]
  CF --> ALB[ALB in public subnets]
  subgraph PRIV[Private subnets 3 AZs]
    W[ECS service web on Fargate]
    API[ECS service orders on Fargate]
    WK[ECS service worker on Fargate Spot]
  end
  ALB --> W
  W -->|Service Connect| API
  API --> RDS[(Aurora in database subnets)]
  Q[SQS queue] --> WK
  WK --> RDS
  W -. logs and metrics .-> CW[CloudWatch]
```

Principles:

1. **Spread across at least two (preferably three) Availability Zones**; one subnet per AZ in the service configuration.
2. **Separate services per deployable unit** with independent scaling.
3. **Private subnets for tasks**, only the load balancer is public.
4. **Per-service task role** with least privilege; no shared "god role".
5. **One cluster per environment or per team** is typical; the cluster is mostly a logical boundary and costs nothing, so use accounts for hard isolation.

### Trade-offs: capacity

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Fargate | No servers, per-task isolation (own microVM), fast to adopt | Higher unit price than well-utilized EC2, no GPUs, no privileged containers, limits on task size | Most services, spiky or small teams |
| Fargate Spot | Large discount for interruptible tasks | Can be reclaimed with a 2-minute warning | Batch, stateless workers, dev |
| EC2 (self-managed) | Cheapest at high, steady utilization; full control; GPUs, large instances, daemon tasks | You patch, scale, drain, and pack | Big steady fleets, special hardware |
| Managed Instances | EC2 choice with less ops work | Management fee; check availability and features | Need EC2 types without managing them |
| ECS Anywhere | Same control plane on-premises | You run hardware and network | Hybrid and edge |

### Trade-offs: deployment strategies

| Strategy | Pros | Cons | Choose when |
|---|---|---|---|
| Rolling | Simple, no extra tooling | Mixed versions during deploy; slower rollback | Backward-compatible changes |
| Blue/green | Instant rollback, test the green stack before cutting over | Double capacity during the switch; more config | Risky changes, strict SLOs |
| Canary / linear traffic shifting | Limit blast radius by percent of traffic | Requires good metrics and automatic rollback alarms | High-traffic customer-facing apps |

### High availability and DR

- The ECS control plane is Regional and managed; your design controls availability: multi-AZ subnets, desired count of at least 2 (or 3 for three AZs), health checks, and circuit breakers.
- **Cell and Region patterns:** for Region-level DR, deploy the same stack in a second Region (infrastructure as code), replicate ECR images and data (see [060 ECR](../060-ecr/README.md)), and fail over with Route 53 health checks. Plan DR capacity: pre-provisioned (warm standby) is faster than cold.
- Fargate capacity can briefly be unavailable in one AZ; multi-AZ placement and retry tolerate it.
- ECS publishes an SLA for the service; check the SLA page for the exact commitments.
- Stateless tasks only. Anything stateful (databases, sessions) goes in managed services. EFS can mount into tasks for shared files; EBS volumes can attach to tasks in services for single-writer needs.

### Security

| Area | Practice |
|---|---|
| Identity | Separate task role per service; execution role limited to its repositories, secrets and log group; use IAM conditions with the cluster ARN where possible |
| Network | `awsvpc` with a security group per service; allow only the ALB security group to reach tasks; no public IPs on tasks; VPC endpoints for ECR, S3, logs, Secrets Manager |
| Image | Pull by digest or immutable tag, scanned, from a private registry |
| Runtime | Non-root user, read-only root filesystem (`readonlyRootFilesystem`), drop Linux capabilities, no privileged mode |
| Secrets | Secrets Manager or SSM Parameter Store referenced in the task definition, KMS encrypted; never plain environment variables for secrets |
| Operator access | ECS Exec with IAM and logging instead of SSH; audit with CloudTrail |
| Detection | GuardDuty runtime monitoring for ECS and Fargate; Security Hub controls |

### Cost levers

1. **Right-size** task CPU and memory from Container Insights data (over-sized tasks are the biggest waste).
2. **Fargate Spot** for fault-tolerant tasks; **Compute Savings Plans** (apply to Fargate, EC2 and Lambda) for steady baseline.
3. **Graviton (ARM64)** task platform for typically better price-performance (needs arm64 images).
4. **Binpack on EC2** with managed scaling; Spot for workers.
5. **Scale to the right minimum** and use scheduled scaling for off-hours.
6. **Cut network cost:** VPC endpoints versus NAT, keep chatty services in the same AZ when latency allows (cross-AZ traffic is charged).
7. **Log volume:** CloudWatch Logs ingestion is often a surprise; set retention and filter noisy logs.

### Quotas and limits

ECS quotas are in the Service Quotas console and the AWS General Reference "Amazon ECS endpoints and quotas" page. Typical categories (check current numbers there, and do not rely on memory):

- Clusters per Region, services per cluster, tasks per service.
- Container instances per cluster (EC2).
- Containers per task definition and task definition size.
- Tasks launched per `run-task` call and API request rates (throttling).
- Fargate: on-demand and Spot vCPU limits per Region, which new accounts often start low; **request increases before launch day**.
- ENI and IP limits: subnet IP space for `awsvpc`, and ENI-per-instance limits on EC2 (trunking raises task density).

### When NOT to use ECS

- You need the **Kubernetes API**, CRDs, Helm ecosystem, or portability across clouds: use [EKS](../063-eks-overview-and-architecture/README.md).
- A single simple web app from a Git repo or an image with no infrastructure at all: consider App Runner or ECS Express Mode.
- Short event-driven functions: Lambda.
- Very large batch scheduling with complex queues and priorities: AWS Batch.

See [069 ECS vs EKS vs App Runner](../069-ecs-vs-eks-vs-app-runner/README.md).

### Alternatives and equivalents

| | AWS | Google Cloud | Azure |
|---|---|---|---|
| Simple container service | ECS on Fargate, App Runner | Cloud Run | Container Apps |
| Kubernetes | EKS | GKE | AKS |
| AWS-native orchestrator | ECS | (none) | (none) |
| Job and batch | AWS Batch on ECS | Cloud Batch | Azure Batch |

### Anti-patterns

1. **One task definition running many unrelated containers** (scale and fail together).
2. **Single AZ** or `desiredCount` of 1 for production.
3. **Putting application permissions on the execution role.**
4. **Secrets in plain environment variables.**
5. **Mutable `latest` image tags** in task definitions.
6. **Treating tasks like pets** (SSH, manual fixes).
7. **No deployment circuit breaker or alarms.**
8. **Oversized tasks "just in case"** and no autoscaling.
9. **Tasks in public subnets with public IPs** when a load balancer would do.
10. **Ignoring the stop timeout.** Apps that ignore SIGTERM drop requests on every deploy.

---

## 🌍 Real-world example

**Story:** An online ticketing company runs a `web` service and an `orders` service on ECS Fargate. On normal days it needs 6 web tasks; when concert tickets go on sale, traffic is 10 times higher for 30 minutes.

```mermaid
flowchart LR
  USERS[Fans] --> ALB[ALB]
  ALB --> WEB[web service 6 to 60 tasks]
  WEB --> ORD[orders service 4 to 24 tasks]
  ORD --> DB[(Aurora)]
  ORD --> SQS[SQS emails and tickets]
  SQS --> WRK[worker service on Fargate Spot]
  CW[CloudWatch alarms] --> AS[Auto scaling policies]
  AS --> WEB
```

**Numbers and reasoning:**

- Web tasks: 0.5 vCPU and 1 GB each. Target tracking on `ALBRequestCountPerTarget` (about 1000 requests per target per minute) plus **scheduled scaling** raising the minimum to 30 tasks 10 minutes before an on-sale. Reason: reactive scaling takes a minute or two (alarm period plus task start of about 45 seconds), which is too slow for a flash crowd.
- Capacity: they requested a Fargate vCPU quota increase well before the event (the default for a new account would have capped them at far fewer than 60 tasks).
- Deployments: blue/green with a 10 percent canary for 5 minutes, then full shift, with CloudWatch alarms on 5xx and latency; automatic rollback if alarms fire. This replaced evening-only deployments with deploy-any-time.
- Workers on Fargate Spot (stateless, retried via SQS visibility timeout) cost less than half of on-demand for the same work (verify the current discount on the pricing page).
- Security: tasks in private subnets, one task role per service, secrets from Secrets Manager, ECS Exec for debugging with audit logs.
- Result: baseline monthly compute cost fell after right-sizing from 1 vCPU / 2 GB to 0.5 vCPU / 1 GB tasks once metrics showed average CPU under 25 percent.

---

## 🧹 Clean up

Delete services before the cluster. Scale to 0 first, so tasks stop cleanly:

```bash
aws ecs update-service --cluster my-cluster --service my-web --desired-count 0
aws ecs delete-service --cluster my-cluster --service my-web --force
aws ecs list-tasks --cluster my-cluster                       # stop any standalone tasks
aws ecs stop-task --cluster my-cluster --task <task-arn>
aws ecs deregister-task-definition --task-definition my-nginx:1
aws ecs delete-cluster --cluster my-cluster
aws logs delete-log-group --log-group-name /ecs/my-web        # if you created it
```

Also delete test load balancers and target groups (they bill hourly), unused security groups, NAT gateways and VPC endpoints created for the lab.

---

## ⚠️ Common mistakes

1. Confusing the **task role** with the **task execution role**.
2. Using `run-task` for something that should be a service (nothing restarts it).
3. Public subnets with no public IP and no NAT, so the task cannot pull its image.
4. Health check grace period shorter than app start time, causing restart loops.
5. Not enabling the deployment circuit breaker.
6. Choosing invalid Fargate CPU and memory combinations.
7. Forgetting that each task takes a subnet IP in `awsvpc` mode; small subnets run out.
8. Putting secrets in environment variables in plain text.
9. Single task and single AZ in production.
10. Forgetting quotas for Fargate vCPUs before a launch.

---

## ✅ Check yourself

**Beginner**

1. What is the difference between a task definition, a task and a service?
2. Which role does your application code use to call S3?
3. Why does ECS restart a failed task in a service but not one started with `run-task`?

<details><summary>Answers</summary>

1. Definition = blueprint. Task = one running copy. Service = a controller that keeps N tasks running and manages deployments.
2. The task role. (The execution role is for ECS to pull images, read secrets and send logs.)
3. A service has a desired count and a reconciliation loop; a standalone task has no controller watching it.
</details>

**Architect**

4. Design an ECS deployment for an API with a 99.95 percent target and spiky traffic. What are the key choices?
5. Your Fargate bill doubled, but traffic did not. How do you investigate?

<details><summary>Answers</summary>

4. Multi-AZ private subnets, minimum 3 tasks across 3 AZs, ALB, target tracking plus scheduled scaling, blue/green or canary with alarms and auto rollback, circuit breaker, right-sized tasks, quotas raised in advance, Aurora Multi-AZ for state, a tested DR plan for Region failure.
5. Compare task counts, sizes and run time (Container Insights, Cost Explorer by tags), check autoscaling max and scale-in failing, runaway restart loops, new always-on services, NAT and log ingestion costs, and Spot versus on-demand mix. Right-size and fix scale-in.
</details>

---

## 🎤 Interview questions

1. **ECS vs EKS: when do you pick ECS?**
   <details><summary>Answer</summary>When the team wants the simplest AWS-native container platform, tight IAM/ALB integration, and no Kubernetes expertise requirement. EKS is for Kubernetes API, ecosystem, and portability needs.</details>
2. **Explain the task role versus the execution role.**
   <details><summary>Answer</summary>The execution role is used by ECS/Fargate to pull images, fetch secrets and write logs. The task role is assumed by your app code to call AWS APIs.</details>
3. **How do rolling deployments work and how do you control risk?**
   <details><summary>Answer</summary>ECS starts new tasks and stops old ones within min healthy and max percent bounds. Add health checks, the circuit breaker with rollback, and alarms; use blue/green or canary for riskier changes.</details>
4. **What is a capacity provider?**
   <details><summary>Answer</summary>A cluster's link to a capacity source (Fargate, Fargate Spot, an EC2 Auto Scaling group, or Managed Instances) with strategy weights and, for EC2, managed scaling so the group grows when tasks cannot be placed.</details>
5. **How do services talk to each other?**
   <details><summary>Answer</summary>Via an internal load balancer, Service Connect (managed discovery and proxy with metrics and retries), Cloud Map DNS, or VPC Lattice for cross-VPC.</details>
6. **What happens if the ECS control plane is unavailable?**
   <details><summary>Answer</summary>Running tasks keep running; you cannot launch or change tasks and replacements may not start until it recovers. Design critical services with enough warm capacity.</details>

---

## 📚 Official docs

- [What is Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [Amazon ECS service quotas](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-quotas.html)
- [Amazon ECS pricing](https://aws.amazon.com/ecs/pricing)
- [AWS CLI reference: ecs](https://docs.aws.amazon.com/cli/latest/reference/ecs/index.html)

---

## 🔗 Related topics

- Previous: [060 ECR](../060-ecr/README.md)
- Next: [062 ECS on Fargate](../062-ecs-on-fargate/README.md)
- Related: [059 Container fundamentals](../059-container-fundamentals/README.md), [063 EKS overview and architecture](../063-eks-overview-and-architecture/README.md), [069 ECS vs EKS vs App Runner](../069-ecs-vs-eks-vs-app-runner/README.md)
