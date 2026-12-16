# 069. ECS vs EKS vs App Runner (and ECS Express Mode)

> A decision guide for running containers on AWS: ECS for simple AWS-native orchestration, EKS for Kubernetes, App Runner (closed to new customers) and its successor ECS Express Mode for the easiest web service deployments.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** roughly $0.50 to $1 for a short ECS Express Mode try (Fargate task plus load balancer; delete at the end)

> Region used in examples: **us-east-1**. Account id `123456789012` is a placeholder.

## 🧠 In plain English (real-world analogy)

You need to **move goods around a city**. You have four options.

- **A taxi app (App Runner / ECS Express Mode):** you give an address and a package. Someone else handles the route, the driver and the car. Quick, simple, limited choices.
- **A delivery company you manage (ECS):** you hire drivers and schedule routes using the company's own system. Easy to learn, fits the company's tools, not portable to other companies.
- **A franchise with a global rulebook (EKS / Kubernetes):** the same rules work in any city and with any vendor. Huge toolbox and community, but you need trained people to run it.
- **Your own truck (EC2 nodes) vs a rented truck with a driver (Fargate):** you can own the machine or just pay per trip.

| Analogy | Container term |
|---|---|
| Package | Container image |
| Taxi app | App Runner / ECS Express Mode |
| Company delivery system | Amazon ECS |
| Global franchise rulebook | Kubernetes on Amazon EKS |
| Rented truck with driver | AWS Fargate (serverless compute) |
| Your own truck | EC2 instances you manage |

**Where the analogy breaks:** you can mix them. ECS and EKS can both run on Fargate and EC2. The real choice is the **control plane** (the brain that schedules containers) and how much of the work you own.

## 🤔 Why does this exist?

- A container image alone does not run itself. Something must **start it, restart it, scale it, route traffic to it and update it**.
- Teams differ: a 3-person startup wants "push image, get URL". A bank wants policy control, multi-cluster, and a huge ecosystem.
- AWS therefore offers several levels of **abstraction**: very managed to very flexible.
- Picking the wrong one is expensive later: rewriting deployment tooling, retraining people, or paying for complexity you never use.

## ⚡ In one minute

- **ECS** (Elastic Container Service): AWS's own orchestrator. No control-plane fee. Tight AWS integration. Simpler than Kubernetes.
- **EKS** (Elastic Kubernetes Service): managed Kubernetes. Portable, huge ecosystem, more concepts, control-plane hourly fee.
- **Fargate** is a compute option for **both**: no servers to manage, you pay per vCPU and memory per second.
- **AWS App Runner** was the "just give me a URL" service. **It no longer accepts new customers (from April 30, 2026).** Existing customers can keep using it. AWS recommends **Amazon ECS Express Mode** instead.
- **ECS Express Mode**: provide an image plus two IAM roles; ECS builds a Fargate service, an ALB (Application Load Balancer), HTTPS, auto scaling and monitoring. No extra charge beyond the resources.
- **Lambda** can also run container images for short functions (see [070-lambda-basics](../../07-serverless-event-driven/070-lambda-basics/README.md)).
- Rule of thumb: start with **ECS Express Mode or ECS on Fargate**. Choose **EKS** when you need Kubernetes specifically.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Orchestrator | Software that decides where containers run and keeps them alive. |
| Control plane | The "brain" part (API, scheduler). Managed by AWS in ECS and EKS. |
| Data plane | The machines where containers actually run. |
| Task (ECS) | A running copy of one or more containers defined by a task definition. |
| Service (ECS) | Keeps N tasks running and attaches them to a load balancer. |
| Pod (EKS) | Kubernetes unit, like an ECS task. |
| Fargate | Serverless compute for containers. No EC2 to manage. |
| ALB | Application Load Balancer. Spreads HTTP requests across containers. |
| Task execution role | IAM role ECS uses to pull the image and write logs. |
| Infrastructure role | IAM role Express Mode uses to create the supporting resources. |
| Express Mode | Simplified ECS service creation with production defaults. |
| Cluster | A logical group of compute. |
| Add-on / controller | Extra software on Kubernetes (ingress, autoscaling, etc.). |
| Vendor lock-in | Cost of moving away from one provider's special features. |

## 🟢 Level 1 - Beginner: the basics

### What problem are we solving?

You have a container image `my-app:1.0` in ECR (see [060-ecr](../060-ecr/README.md)) that listens on port 8080. You want:

1. Two copies running for safety.
2. A public HTTPS URL that spreads traffic across the copies.
3. Automatic restart if one crashes.
4. Easy updates to `my-app:1.1` without downtime.

All options below do this. They differ in **how much you configure** and **how much you control**.

### How each works (theory)

**ECS.** You write a **task definition** (JSON: image, CPU, memory, ports, environment, logs, IAM role). You create a **service** that says "keep 2 tasks of this definition running behind this load balancer target group". The ECS scheduler (control plane, run by AWS) places tasks on Fargate or on your EC2 container instances. An ECS **agent** on EC2 nodes talks to the control plane. See [061-ecs-overview](../061-ecs-overview/README.md) and [062-ecs-on-fargate](../062-ecs-on-fargate/README.md).

**EKS.** AWS runs the Kubernetes control plane (API server, etcd, scheduler) across multiple AZs. You supply workers (managed node groups, Karpenter, Fargate, or Auto Mode) and write Kubernetes YAML: Deployment, Service, Ingress. See [063-eks-overview-and-architecture](../063-eks-overview-and-architecture/README.md).

**ECS Express Mode.** One API call creates an ECS service on Fargate and everything around it:

```mermaid
flowchart LR
    U["Users (HTTPS)"] --> ALB["Application Load Balancer (shared, TLS)"]
    ALB --> T1["Fargate task 1"]
    ALB --> T2["Fargate task 2"]
    AS["Auto scaling policy"] --> T1
    AS --> T2
    T1 --> CW["CloudWatch logs and metrics"]
    T2 --> CW
```

You provide only: a container image, a **task execution role** and an **infrastructure role**. Express Mode builds the service, load balancer with TLS, auto scaling, monitoring and networking. Everything is created in **your** account, visible and editable.

**App Runner (legacy).** You gave an image or source repo; App Runner built the service and URL, scaled it (even to a paused state with low idle cost) and hid the infrastructure. It is now closed to new customers. AWS continues security and availability work for existing customers but plans no new features.

### Quick comparison

| | App Runner (existing customers only) | ECS Express Mode | ECS (Fargate or EC2) | EKS |
|---|---|---|---|---|
| Effort to start | Lowest | Very low | Low to medium | High |
| Who runs servers | AWS | AWS (Fargate) | AWS (Fargate) or you (EC2) | You, Auto Mode, or Fargate |
| Control-plane cost | None | None | None | Hourly per cluster (check pricing) |
| Portability | Low | Low | Low | High (Kubernetes standard) |
| Ecosystem | Small | Part of ECS | Rich AWS integrations | Largest (Helm, operators, CNCF) |
| Best for | Simple web apps (legacy) | Simple web APIs and prototypes | General container workloads on AWS | Kubernetes-skilled teams, platforms |
| Not for | New projects | Non-HTTP, special networking, batch | If you need Kubernetes APIs | Tiny teams wanting zero ops |

### First hands-on: deploy a service with ECS Express Mode

**Cost:** a Fargate task (small vCPU/memory, per-second billing), an Application Load Balancer (hourly + usage), CloudWatch logs. Roughly a few cents per hour. Delete when done. Check the Fargate and ELB pricing pages.

**Prereqs:** an image in a registry. For a quick test you can use a public image such as `public.ecr.aws/nginx/nginx:stable` (listens on port 80).

**Console steps:**

1. ECS console -> **Express Mode** (or **Create** -> Express Mode).
2. Enter the image URI and container port.
3. Choose or create the **task execution role** and **infrastructure role** (the console can create them).
4. Create. Provisioning typically takes a few minutes.
5. Open the default URL shown.

**CLI (documented in AWS docs):**

```bash
aws ecs create-express-gateway-service \
    --execution-role-arn arn:aws:iam::123456789012:role/ecsTaskExecutionRole \
    --infrastructure-role-arn arn:aws:iam::123456789012:role/ecsInfrastructureRoleForExpressServices \
    --primary-container '{
        "image": "public.ecr.aws/nginx/nginx:stable",
        "containerPort": 80
    }' \
    --service-name "my-first-express" \
    --health-check-path "/" \
    --scaling-target '{"minTaskCount":1,"maxTaskCount":2}' \
    --monitor-resources \
    --region us-east-1
```

The two roles are named `ecsTaskExecutionRole` and `ecsInfrastructureRoleForExpressServices` in AWS's guides. Create them first (the console wizard can do it), or follow the getting-started page.

**✅ You should see:**

- A service in the ECS console with status `ACTIVE`, a running task, and a default URL.
- Opening the URL shows the nginx welcome page over HTTPS.
- In the Resources tab you can see the ALB, target group, security groups and scaling policy it created.

**What just happened?**

- One call created the whole stack in your account: ECS service on Fargate, ALB with listener and target group, security groups, auto scaling and a URL.
- Because the resources are normal AWS resources you can open and modify each one later.

## 🟡 Level 2 - Practitioner: using it for real

### Theory: what you really own in each option

Think in layers. The higher the abstraction, the less you own, and the less you can change.

| Layer | EC2 + ECS | Fargate + ECS | EKS on EC2 | EKS Auto Mode | ECS Express Mode |
|---|---|---|---|---|---|
| Container image | You | You | You | You | You |
| Scheduler and API | AWS | AWS | AWS (control plane) | AWS | AWS |
| OS and patching of nodes | You | AWS | You (or AMI automation) | AWS | AWS |
| Capacity planning | You | AWS (per task size) | You / Karpenter | AWS | AWS |
| Load balancer and TLS | You | You | You (controller) | You (managed add-on) | AWS wires it up |
| Deploy pipelines | You | You | You | You | You (simple) |

### Pricing models side by side

| Option | You pay for |
|---|---|
| ECS | No control-plane fee. Pay for compute: EC2 instances, or Fargate vCPU and memory per second. Plus load balancer, data transfer, logs |
| Express Mode | Only the underlying resources: Fargate, ALB, CloudWatch, data transfer. No extra charge for Express Mode itself. Express Mode services using the same network configuration can share an ALB to lower cost |
| EKS | Control plane per cluster-hour (standard vs extended support differ; check pricing page), plus compute, plus add-ons. Auto Mode adds a per-instance management fee |
| App Runner (existing) | Provisioned and active compute per hour plus build and request charges. Check the App Runner pricing page |
| Lambda container | Per request and GB-second; no idle cost |

Fargate bills for the vCPU and memory you request, per second, with a one-minute minimum. Fargate Spot (for ECS) gives a discount for interruptible tasks.

### Scenario 1: a small team ships a REST API

- 4 developers, one Node.js API, one Postgres database on RDS.
- Need HTTPS, zero servers, deploys from GitHub on push.
- **Choice:** ECS Express Mode. A GitHub Actions workflow builds the image, pushes to ECR and updates the Express service.
- Later, if they need sidecars, private service discovery or batch jobs, they graduate to regular ECS on Fargate. The Express resources are normal ECS resources, so migration is incremental.

### Scenario 2: a platform team serving 60 microservices

- Needs Helm charts from vendors, service mesh, GitOps (Argo CD), custom operators, multi-tenant namespaces.
- Some engineers already know Kubernetes.
- **Choice:** EKS (Auto Mode for low ops, or managed node groups + Karpenter for control). See [068-eks-autoscaling-and-karpenter](../068-eks-autoscaling-and-karpenter/README.md).

### Scenario 3: migrating off App Runner

AWS publishes a migration approach for existing customers:

1. Note image, port, env vars, custom domain and certificate from the App Runner service.
2. Create an Express Mode service with the same image.
3. Add the custom domain as a host-header rule on the new ALB and attach the ACM certificate.
4. Use **Route 53 weighted records** to move traffic gradually (for example 10/90, 25/75, 50/50, 75/25, 100/0), validating each step.
5. Keep App Runner for 24 to 48 hours as a rollback, then delete it.

Source-based App Runner services must first be containerised: build an image, push to ECR, then deploy it.

### Decision flow

```mermaid
flowchart TD
    A["Need to run a container"] --> B{"Short-lived event code?"}
    B -->|"Yes, under 15 min"| L["Lambda (container image)"]
    B -->|"No"| C{"Must you use Kubernetes APIs or tools?"}
    C -->|"Yes"| E["EKS"]
    C -->|"No"| D{"Simple HTTP web service?"}
    D -->|"Yes"| X["ECS Express Mode"]
    D -->|"No"| F["ECS on Fargate (or EC2 for GPUs and special needs)"]
```

### Integrations

| Need | ECS | EKS |
|---|---|---|
| Image registry | ECR | ECR |
| IAM for the app | Task role | Pod Identity or IRSA (see [067-eks-security-irsa-and-pod-identity](../067-eks-security-irsa-and-pod-identity/README.md)) |
| Load balancing | ALB/NLB via service config | AWS Load Balancer Controller or Auto Mode |
| Service-to-service | Service Connect, Cloud Map | Kubernetes Services, service mesh |
| Secrets | Secrets Manager / SSM injected as env | Secrets Store CSI driver, External Secrets, or Secrets Manager SDK |
| Logs | awslogs driver to CloudWatch, FireLens | Fluent Bit, CloudWatch agent |
| CI/CD | CodeDeploy blue/green, GitHub Actions, CodePipeline | Helm, Argo CD, Flux |

### Monitoring

- ECS: CloudWatch Container Insights, service CPU/memory metrics, ALB `TargetResponseTime` and `HTTPCode_Target_5XX_Count`, ECS service events.
- EKS: control plane logs, Container Insights or Prometheus/Grafana, kube-state metrics.
- Express Mode: the `--monitor-resources` flag streams provisioning progress; use ECS service events and ALB metrics afterwards.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Task stops with `CannotPullContainerError` | Task execution role lacks ECR permissions, or no route to ECR (private subnet without NAT or endpoint) | Fix role; add NAT or VPC endpoints |
| Targets `unhealthy` in ALB | Wrong container port or health-check path | Set correct `containerPort` and `health-check-path` |
| Service stuck at fewer tasks than desired | Not enough Fargate quota, subnet IPs, or CPU/memory combo invalid | Check service events and quotas |
| `502` from ALB | App crashed or listens on wrong interface | Listen on `0.0.0.0`, verify port |
| Express create fails on roles | Missing or wrongly trusted infrastructure role | Create roles using the getting-started docs |
| EKS pods Pending | No capacity | See [068-eks-autoscaling-and-karpenter](../068-eks-autoscaling-and-karpenter/README.md) |

## 🔴 Level 3 - Architect: designing with it

### The real decision criteria

1. **Team skills.** Kubernetes experience is the biggest factor. Training cost is real.
2. **Portability needs.** A multi-cloud or on-prem strategy favours Kubernetes. Be honest: most workloads rarely move.
3. **Ecosystem.** Need operators, Helm, service meshes, GitOps, policy engines? EKS has them. ECS has fewer, but AWS-native substitutes (Service Connect, CodeDeploy blue/green).
4. **Operational burden.** ECS has far fewer moving parts. EKS requires cluster upgrades (Kubernetes releases frequently, and each version has a support window), add-on management, CNI and ingress design.
5. **Workload type.** Web APIs, workers, batch, GPUs, stateful, daemons, multi-container sidecars.
6. **Scale and cost.** Per-cluster EKS fee is small at scale, but the operational headcount is not.
7. **Compliance and isolation.** Both can meet standards; EKS gives more policy tooling; ECS gives simpler IAM per task.

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| ECS Express Mode | Fastest path, production defaults, no extra fee, resources visible | HTTP-oriented, opinionated, shared ALB defaults, newer feature | Web APIs and prototypes, small teams, App Runner replacement |
| ECS on Fargate | No servers, simple, task-level IAM, Spot option | Fargate unit price above EC2, limited GPUs and host access, no privileged containers | Most general container workloads on AWS |
| ECS on EC2 | Cheapest at high utilisation, GPUs, host access, large tasks | You patch and scale nodes | Steady heavy workloads, GPU, custom kernel needs |
| EKS (managed node groups / Karpenter) | Kubernetes ecosystem, portability, fine control | Complexity, upgrades, add-on sprawl | Platform teams, existing K8s skills |
| EKS Auto Mode | K8s API with AWS-run nodes | Less control, extra fee | K8s needed but ops capacity limited |
| EKS on Fargate | No nodes | No DaemonSets, no GPUs, no EBS, IRSA only | Small isolated pods |
| App Runner | Simplicity | Closed to new customers, no new features | Existing services only; plan migration |
| Lambda (functions) | No idle cost, event-driven | 15-minute-class limits for most modes, different model | Event handlers, not long-lived servers |

### Lock-in honestly

- ECS definitions (task definitions, services) do not run elsewhere. But the **container image** does. Your real lock-in is the surrounding tooling (IAM, ALB, CloudWatch), which you would replace anyway on another cloud.
- Kubernetes manifests are portable in shape, but any real cluster uses cloud-specific pieces (ingress, storage classes, IAM mapping). "Portable" means cheaper to move, not free.

### HA and DR

- Both ECS and EKS control planes are multi-AZ and managed. Run tasks or pods across at least 2 to 3 AZs.
- ECS service scheduler spreads tasks across AZs by default on Fargate.
- Regional failure: replicate images (ECR replication), keep IaC to rebuild in a second Region, use Route 53 failover or Global Accelerator. See [118-disaster-recovery](../../14-reliability-engineering/118-disaster-recovery/README.md).
- Deployment safety: ECS supports rolling and blue/green (with CodeDeploy); Kubernetes has rolling updates, with progressive delivery via Argo Rollouts or Flagger.
- Check the current SLA pages for each service when you quote uptime numbers to a business.

### Security and IAM

- **ECS:** two roles. **Task execution role** (pull image, send logs, read injected secrets) and **task role** (what your app code may call). Keep them separate and minimal.
- **EKS:** Pod Identity or IRSA per service account, plus Kubernetes RBAC, Pod Security Standards and network policies.
- Run containers as non-root, read-only root file system, scan images in ECR, sign images where required.
- Put tasks and pods in private subnets; expose only the load balancer. Use WAF on the ALB (see [099-waf-and-shield](../../11-security/099-waf-and-shield/README.md)).
- Express Mode's infrastructure role is powerful (it creates networking and load balancers). Scope it with permission boundaries and limit who may pass it.

### Networking

- Fargate tasks get their own ENI and private IP (awsvpc mode). Plan subnet size: each task uses an IP.
- Tasks in private subnets need NAT or VPC endpoints to reach ECR, S3, CloudWatch and Secrets Manager. See [030-privatelink-and-vpc-endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md) and [024-nat-gateway](../../03-networking-vpc/024-nat-gateway/README.md).
- ALB is the common front door (see [026-elastic-load-balancing](../../03-networking-vpc/026-elastic-load-balancing/README.md)).

### Cost levers

| Lever | Applies to |
|---|---|
| Right-size task CPU/memory (Fargate bills what you request) | ECS, Fargate |
| Fargate Spot for interruptible tasks | ECS |
| Compute Savings Plans cover Fargate, EC2 and Lambda | ECS, EKS on EC2/Fargate |
| Graviton (arm64) tasks and nodes | ECS, EKS |
| Share one ALB across services (Express Mode does this when network config matches) | Express Mode |
| Scale to minimum off-hours | All |
| One EKS cluster for many teams versus cluster sprawl (each cluster has a fee and overhead) | EKS |

### Quotas and limits to know

Quotas change; confirm in Service Quotas. Examples to check: Fargate vCPU and tasks per Region (On-Demand and Spot), tasks per service, services per cluster, ALB limits (rules, targets), EKS clusters per Region, nodes per managed node group, IP addresses in your subnets. Note that new accounts often start with lower quotas. See [010-service-quotas-and-limits](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md).

### When NOT to use each

- **Express Mode:** non-HTTP workloads (queue workers, daemons), custom load balancer layouts, heavy compliance networking you must design by hand.
- **Fargate:** privileged containers, GPUs, very large or very cheap steady workloads at high utilisation.
- **EKS:** a team of three with one stateless API and no Kubernetes experience.
- **ECS:** you need Kubernetes operators, CRDs, or a portable platform contract.
- **App Runner:** any new project (it is closed to new customers).

### Alternatives and equivalents

| AWS | GCP | Azure |
|---|---|---|
| ECS Express Mode / App Runner | Cloud Run | Azure Container Apps |
| ECS on Fargate | Cloud Run jobs/services, GKE Autopilot (nearest on K8s side) | Container Apps, ACI |
| EKS | GKE | AKS |
| ECR | Artifact Registry | Azure Container Registry |
| Lambda container image | Cloud Run functions / Cloud Run | Functions with custom handler |

### Anti-patterns

- Choosing EKS because "everyone does", with no Kubernetes skills and no platform team.
- Running one EKS cluster per tiny app.
- Starting a new project on App Runner.
- Running Express Mode in production without understanding the resources it created (ALB, roles, security groups).
- Hand-built servers with Docker Compose on a single EC2 instance for production.
- Ignoring task and pod resource requests.

## 🌍 Real-world example

**Story:** "PayWise" is a 12-person fintech startup.

1. **Year 1:** One public API and a React front end. They used App Runner (it was open then). Monthly compute was small and deploys were a single click.
2. **Year 2 (2026):** App Runner closed to new customers. Their existing service kept working but they wanted new features: private networking to a VPC database, background workers, and canary deploys. They moved to **ECS on Fargate**. For the one new public microservice they used **ECS Express Mode**.
3. **Year 3:** The company was acquired by a larger firm that runs everything on Kubernetes. The platform team moved the services to **EKS Auto Mode**. The container images moved unchanged, only the deployment manifests changed.

```mermaid
flowchart LR
    A["App Runner (legacy)"] -->|"weighted DNS migration"| B["ECS Fargate + Express Mode"]
    B -->|"same images, new manifests"| C["EKS Auto Mode"]
    I["ECR images"] --> A
    I --> B
    I --> C
```

**Numbers:** the API ran 2 tasks of 0.5 vCPU and 1 GiB. Migration from App Runner used Route 53 weights 10, 25, 50, 75, 100 over three days with a 48-hour rollback window. Downtime: none.

**Reasoning:** images are the stable asset. Choose the orchestrator that matches today's team, keep builds portable, and keep infrastructure as code so a move is days, not months.

## 🧹 Clean up

Delete the Express Mode service. It owns the load balancer and scaling resources.

```bash
aws ecs list-clusters --region us-east-1
aws ecs list-services --cluster default --region us-east-1
aws ecs delete-express-gateway-service --service-arn arn:aws:ecs:us-east-1:123456789012:service/default/my-first-express --region us-east-1
```

If the delete command name differs in your CLI version, run `aws ecs help` and look for the express service commands, or delete the service in the ECS console (Services -> select -> Delete). Then check:

- EC2 console -> Load Balancers: delete any ALB left from the lab (if shared with other services, keep it).
- CloudWatch -> Log groups: delete the lab's log group.
- IAM: delete lab-only roles if you created them.
- ECR: delete test images if you pushed any.

## ⚠️ Common mistakes

1. **Picking EKS by default** without the skills to run it.
2. **Starting new work on App Runner** (closed to new customers).
3. **Wrong container port** or health-check path, then "unhealthy targets".
4. **Missing NAT or endpoints** so private tasks cannot pull images.
5. **Confusing the task execution role with the task role.**
6. **Oversized Fargate tasks** you pay for around the clock.
7. **Forgetting to delete the ALB** after a lab. It bills hourly.
8. **Assuming Kubernetes means zero lock-in.**

## ✅ Check yourself

**Beginner**

1. Name two AWS services that orchestrate containers.
2. What is Fargate?
3. What does ECS Express Mode need from you?

<details><summary>Answers</summary>

1. ECS and EKS.
2. Serverless compute for containers. You pay per vCPU and memory per second and manage no servers. It works with ECS and EKS.
3. A container image, a task execution role and an infrastructure role (plus optional settings such as port and scaling).

</details>

**Architect**

4. A 5-person team with one stateless API asks whether to adopt EKS. What do you recommend and why?
5. Outline a safe migration from App Runner to ECS Express Mode.

<details><summary>Answers</summary>

4. ECS Express Mode or ECS on Fargate. It has lower operational burden, no cluster upgrades, no control-plane fee, and the team can move to EKS later because the images are portable.
5. Record image, port, env vars, domain and certificate; create the Express service with the same image; add the domain and certificate on the new ALB; shift traffic with Route 53 weighted records in steps with validation; keep App Runner for a rollback window; then delete it.

</details>

## 🎤 Interview questions

<details><summary>1. ECS vs EKS in one minute?</summary>
ECS is AWS's simpler, AWS-native orchestrator with no control-plane fee. EKS is managed Kubernetes: more portable and extensible but with more complexity and a cluster fee. Both can run on Fargate or EC2.
</details>

<details><summary>2. What is the status of App Runner?</summary>
It is closed to new customers from April 30, 2026. Existing customers can continue, with security and availability maintained but no new features. AWS recommends ECS Express Mode.
</details>

<details><summary>3. What does ECS Express Mode create?</summary>
A Fargate-based ECS service with a URL, an ALB with TLS, auto scaling policies, monitoring and networking components, all in your account. No additional charge beyond the resources.
</details>

<details><summary>4. When would you pick ECS on EC2 over Fargate?</summary>
For GPUs, privileged or host-level needs, or very steady high-utilisation workloads where EC2 with Savings Plans is cheaper.
</details>

<details><summary>5. Task role vs task execution role?</summary>
The execution role lets ECS pull the image and write logs. The task role is what your application code uses to call AWS services.
</details>

<details><summary>6. How do you reduce container costs on AWS?</summary>
Right-size resources, use Graviton, Fargate Spot or EC2 Spot for tolerant work, Compute Savings Plans for the baseline, share ALBs, and scale down off-hours.
</details>

## 📚 Official docs

- [Amazon ECS Express Mode](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/express-service-overview.html)
- [AWS App Runner availability change](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html)
- [Scale cluster compute with Karpenter and Cluster Autoscaler (EKS)](https://docs.aws.amazon.com/eks/latest/userguide/autoscaling.html)
- [Amazon EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

## 🔗 Related topics

- Previous: [068-eks-autoscaling-and-karpenter](../068-eks-autoscaling-and-karpenter/README.md)
- Next: [070-lambda-basics](../../07-serverless-event-driven/070-lambda-basics/README.md)
- Related: [061-ecs-overview](../061-ecs-overview/README.md), [062-ecs-on-fargate](../062-ecs-on-fargate/README.md), [063-eks-overview-and-architecture](../063-eks-overview-and-architecture/README.md), [087-deploy-to-ecs-and-eks](../../09-cicd/087-deploy-to-ecs-and-eks/README.md)
