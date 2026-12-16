# 087. Deploying to ECS and EKS

> How a pipeline gets a new container image running on Amazon ECS or EKS: register the new version, roll it out safely, wait for health, and roll back if it fails.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~75 min | **Cost to practice:** Roughly $0.50-$3 for a small Fargate service kept an hour or two; an EKS cluster costs more (control plane fee plus nodes), so the hands-on uses ECS. Delete everything at the end.

---

## 🧠 In plain English (real-world analogy)

Think of a **restaurant changing its menu while open**.

The old menu (version 1) is on every table. The manager has a new menu (version 2). A good manager does not rip all menus away at once. They hand new menus to a few tables, check that customers can read them and order, then replace the rest. If customers are confused, the manager puts the old menus back.

| Restaurant | Container deploy |
|---|---|
| Menu version | **Image tag** (for example `web:abc1234`) |
| Printing the new menu | **Build and push** the image |
| Menu instruction card for waiters | ECS **task definition** / Kubernetes **Deployment** manifest |
| Replacing menus table by table | **Rolling update** |
| Checking customers can order | **Health checks** |
| Putting old menus back | **Rollback** |
| The manager | The **pipeline** with permission to change things |

> 💡 **Where the analogy breaks:** a real restaurant has one menu per table. In containers, many identical copies (tasks or pods) run the same version, and a load balancer sends customers to whichever copy is healthy.

---

## 🤔 Why does this exist?

- **Containers are immutable.** You do not edit a running container; you start new ones from a new image and stop the old ones. That needs an orchestrated process.
- **Zero-downtime updates** need health checks, load balancer draining and gradual replacement.
- **Repeatability.** The same steps, every time, from a pipeline instead of someone typing commands.
- **Two orchestrators, two models.** ECS is AWS's own container orchestrator; EKS is managed Kubernetes. Their deploy mechanics differ, and architects need both.
- **Safety.** Automatic rollback limits the damage of a bad release.

---

## ⚡ In one minute

- Pipeline flow for both: **build image -> push to ECR -> tell the orchestrator to use the new image -> wait until healthy -> verify**.
- **ECS:** register a **new task definition revision** with the new image, then **update the service**. ECS replaces tasks using a **rolling update** by default; a **deployment circuit breaker** can roll back automatically. ECS also has **built-in blue/green, canary and linear** strategies (launched in 2025), and **CodeDeploy** blue/green remains available.
- **EKS:** apply a changed **Deployment** (with `kubectl`, **Helm**, **Kustomize**, or a **GitOps** tool such as Argo CD). Kubernetes does a **rolling update**; `kubectl rollout status` waits and `kubectl rollout undo` rolls back.
- **Always use unique image tags** (commit SHA or digest), never only `latest`.
- Give the pipeline **least privilege**: ECS needs `ecs:RegisterTaskDefinition`, `ecs:UpdateService`, `iam:PassRole`; EKS needs an **access entry** mapping the CI role to Kubernetes permissions.
- Use **OIDC** so CI has no stored keys ([../086-github-actions-with-oidc/README.md](../086-github-actions-with-oidc/README.md)).

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Image** | Packaged app plus its dependencies, stored in ECR |
| **Tag / digest** | A label (`:v1`) or immutable content hash (`@sha256:...`) naming an image version |
| **ECS cluster / service / task** | A group of capacity; a long-running desired count of tasks; one running copy of your containers |
| **Task definition** | A versioned blueprint: image, CPU, memory, ports, env, roles, logging |
| **Revision** | Each registration of a task definition family gets a number (`web:7`) |
| **Fargate** | Serverless compute for ECS and EKS; AWS runs the machines |
| **Rolling update** | Replace copies gradually with `min healthy` and `max percent` limits |
| **Deployment circuit breaker** | ECS feature that stops a failing rollout and can roll back |
| **Blue/green** | Run the new version beside the old; switch traffic after testing |
| **Pod / Deployment / ReplicaSet** | Kubernetes: running unit; desired state with update strategy; the set of pods for one version |
| **Readiness probe** | Kubernetes check deciding whether a pod receives traffic |
| **Helm / Kustomize** | Tools to template or overlay Kubernetes manifests |
| **Access entry** | EKS API-based way to grant an IAM role access to a cluster |
| **GitOps** | A controller in the cluster pulls desired state from Git |
| **PassRole** | IAM permission needed to hand a role to a service (the task role) |

---

## 🟢 Level 1 - Beginner: the basics

### The shared pattern

```mermaid
flowchart LR
  A[Commit] --> B[Build image]
  B --> C[Push to ECR<br/>tag = commit SHA]
  C --> D{Target}
  D -->|ECS| E[New task definition revision<br/>update service]
  D -->|EKS| F[Apply Deployment with new image<br/>kubectl or Helm or GitOps]
  E --> G[Wait for steady state]
  F --> G
  G --> H[Smoke test and alarms]
```

### How an ECS rolling deploy works under the hood

1. You **register a new task definition revision**. Task definitions are immutable and versioned: `web:7` stays exactly as it is forever; the new one is `web:8`.
2. You call **UpdateService** to point the service at `web:8`. ECS creates a new **deployment** (the **PRIMARY**) while the old one becomes **ACTIVE**.
3. The **scheduler** starts new tasks until the service limits are met. Two settings control the pace: **minimumHealthyPercent** (how much of desired count must stay healthy) and **maximumPercent** (how far above desired count it may go). Example with desired count 4, min 100, max 200: ECS may run up to 8 tasks, starting new ones before stopping old ones, so capacity never dips.
4. New tasks register with the **load balancer target group**. The load balancer health check must pass before the task counts as healthy. Old tasks are **deregistered** and given a **draining** period so in-flight requests finish.
5. When all old tasks are replaced and the service is stable, the deployment is **COMPLETED**.
6. If new tasks keep failing (crash or fail health checks), the **circuit breaker** (if enabled with rollback) stops the deployment and returns to the last working task definition.

**Why immutable revisions?** Rollback becomes "point the service at the previous revision", which is fast and exact.

### How an EKS rolling deploy works under the hood

1. You apply a **Deployment** manifest with a new `image:`. The Kubernetes API stores the desired state.
2. The **Deployment controller** creates a **new ReplicaSet** for the new pod template and scales it up while scaling the old one down, within `maxSurge` and `maxUnavailable` (defaults 25 percent each).
3. New pods start; the **readiness probe** decides when each can receive traffic through the Service (and the load balancer or ingress). Only ready pods get traffic.
4. When the new ReplicaSet reaches the desired count and the old one is at zero, the rollout is complete. The old ReplicaSet is kept (history) so `kubectl rollout undo` can return to it.

### Hands-on lab (one small lab: ECS on Fargate by CLI)

We register a task definition, run a service, then deploy a new revision. **Region:** `us-east-1`. **Cost:** a single small Fargate task for about an hour is typically pennies; delete after. Needs: a default VPC with public subnets, the AWS CLI. The public image `public.ecr.aws/nginx/nginx` is used so no build is required (check it still exists, or use another public image).

```bash
# 1. Cluster and execution role (the console wizard can create ecsTaskExecutionRole for you)
aws ecs create-cluster --cluster-name demo-cluster --region us-east-1

# 2. Task definition revision 1
cat > td1.json <<'EOF'
{
  "family": "demo-web",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "web",
      "image": "public.ecr.aws/nginx/nginx:1.27",
      "portMappings": [{"containerPort": 80}],
      "essential": true
    }
  ]
}
EOF
aws ecs register-task-definition --cli-input-json file://td1.json --region us-east-1

# 3. Service with the circuit breaker and rollback on
aws ecs create-service --cluster demo-cluster --service-name demo-svc \
  --task-definition demo-web --desired-count 2 --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-0abc1234],securityGroups=[sg-0abc1234],assignPublicIp=ENABLED}" \
  --deployment-configuration "deploymentCircuitBreaker={enable=true,rollback=true},minimumHealthyPercent=100,maximumPercent=200" \
  --region us-east-1
aws ecs wait services-stable --cluster demo-cluster --services demo-svc --region us-east-1

# 4. Deploy revision 2 (change the image tag in td1.json to nginx:1.27-alpine, then:)
aws ecs register-task-definition --cli-input-json file://td1.json --region us-east-1
aws ecs update-service --cluster demo-cluster --service demo-svc \
  --task-definition demo-web:2 --region us-east-1
aws ecs wait services-stable --cluster demo-cluster --services demo-svc --region us-east-1
```

Replace the subnet and security group IDs with your own. For a real, reachable service you would add an ALB; here we only watch the rollout.

✅ **You should see:**

```bash
aws ecs describe-services --cluster demo-cluster --services demo-svc \
  --query 'services[0].deployments[].[status,taskDefinition,runningCount]' --output table
```

One `PRIMARY` deployment on `demo-web:2` with `runningCount` 2 (during the rollout you briefly see an `ACTIVE` one for revision 1). The **Events** tab in the console says `(service demo-svc) has reached a steady state.`

**What just happened?** You created an immutable revision, told the service to use it, and ECS replaced tasks gradually while keeping at least 100 percent of desired capacity healthy. The circuit breaker was ready to roll back had the new tasks failed.

---

## 🟡 Level 2 - Practitioner: using it for real

### ECS deploy from a pipeline

Typical steps in the pipeline (GitHub Actions, CodeBuild or CodePipeline):

1. Build and push image tagged with the commit SHA.
2. Fetch the current task definition, replace the image, register a new revision.
3. Update the service and wait for stability.

```bash
# Get current definition, swap image, register new revision
aws ecs describe-task-definition --task-definition demo-web \
  --query taskDefinition > current.json
# (remove read-only fields such as taskDefinitionArn, revision, status, requiresAttributes,
#  compatibilities, registeredAt, registeredBy; then set the new image with jq)
jq --arg IMG "123456789012.dkr.ecr.us-east-1.amazonaws.com/web:abc1234" \
  '.containerDefinitions[0].image = $IMG
   | del(.taskDefinitionArn,.revision,.status,.requiresAttributes,.compatibilities,.registeredAt,.registeredBy)' \
  current.json > new.json
aws ecs register-task-definition --cli-input-json file://new.json
```

In GitHub Actions the official actions `aws-actions/amazon-ecs-render-task-definition` and `aws-actions/amazon-ecs-deploy-task-definition` do these steps (with `wait-for-service-stability: true`). In CodePipeline, the **Amazon ECS** deploy action reads `imagedefinitions.json` (see [../084-codebuild/README.md](../084-codebuild/README.md)). A GitHub workflow outline:

```yaml
permissions:
  id-token: write
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-ecs-deploy
          aws-region: us-east-1
      - id: ecr
        uses: aws-actions/amazon-ecr-login@v2
      - run: |
          IMAGE=${{ steps.ecr.outputs.registry }}/web:${{ github.sha }}
          docker build -t $IMAGE . && docker push $IMAGE
          echo "IMAGE=$IMAGE" >> $GITHUB_ENV
      - id: render
        uses: aws-actions/amazon-ecs-render-task-definition@v1
        with:
          task-definition: ecs/task-def.json
          container-name: web
          image: ${{ env.IMAGE }}
      - uses: aws-actions/amazon-ecs-deploy-task-definition@v2
        with:
          task-definition: ${{ steps.render.outputs.task-definition }}
          service: demo-svc
          cluster: demo-cluster
          wait-for-service-stability: true
```

Pin actions to SHAs in production and check each action's README for the current major version.

### ECS strategies compared

| Strategy | How | Rollback | Notes |
|---|---|---|---|
| **Rolling** (default) | Replace tasks gradually | Circuit breaker auto-rollback, or deploy old revision | Simple, no extra infra |
| **Blue/green (ECS native)** | New task set (green) beside blue, test, then shift | Shift back during bake time | Configured on the service through load balancer settings; supports canary and linear |
| **Blue/green (CodeDeploy)** | CodeDeploy application, group and AppSpec | Automatic on alarms | Mature, hooks via Lambda; AWS now recommends the native option for new work |
| **External** | Third-party controller | Varies | Special cases |

### Required IAM for the ECS deploy role

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow",
     "Action": ["ecs:RegisterTaskDefinition", "ecs:DescribeTaskDefinition",
                "ecs:DescribeServices", "ecs:UpdateService"],
     "Resource": "*"},
    {"Effect": "Allow",
     "Action": "iam:PassRole",
     "Resource": [
       "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
       "arn:aws:iam::123456789012:role/web-task-role"
     ],
     "Condition": {"StringEquals": {"iam:PassedToService": "ecs-tasks.amazonaws.com"}}}
  ]
}
```

(`RegisterTaskDefinition` and `DescribeTaskDefinition` do not support resource-level restriction in the same way as service actions; check the Service Authorization Reference before tightening `Resource`.) `PassRole` is the one people forget: without it you get `AccessDeniedException: ... is not authorized to perform: iam:PassRole`.

### EKS deploy from a pipeline

**Step 1: let CI reach the cluster.** Use an **EKS access entry** (the modern way) rather than editing the `aws-auth` ConfigMap:

```bash
aws eks create-access-entry --cluster-name my-cluster \
  --principal-arn arn:aws:iam::123456789012:role/gha-eks-deploy --region us-east-1

aws eks associate-access-policy --cluster-name my-cluster \
  --principal-arn arn:aws:iam::123456789012:role/gha-eks-deploy \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSEditPolicy \
  --access-scope type=namespace,namespaces=web
```

The role's IAM permissions need `eks:DescribeCluster` (to build the kubeconfig) and access is then governed by the Kubernetes permissions from the access policy. Scope it to a **namespace**.

**Step 2: deploy.**

```bash
aws eks update-kubeconfig --name my-cluster --region us-east-1
kubectl -n web set image deployment/web web=123456789012.dkr.ecr.us-east-1.amazonaws.com/web:abc1234
kubectl -n web rollout status deployment/web --timeout=300s
```

Or with Helm (better for real apps):

```bash
helm upgrade --install web ./chart -n web \
  --set image.tag=abc1234 --atomic --timeout 5m
```

`--atomic` rolls back automatically if the release fails. Or with manifests: `kubectl apply -f k8s/` or `kubectl apply -k overlays/prod`.

**Step 3: roll back if needed.**

```bash
kubectl -n web rollout history deployment/web
kubectl -n web rollout undo deployment/web
```

### A Deployment manifest with the safety settings

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: web
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
        - name: web
          image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/web:abc1234
          ports: [{containerPort: 8080}]
          readinessProbe:
            httpGet: {path: /healthz, port: 8080}
            periodSeconds: 5
          resources:
            requests: {cpu: 250m, memory: 256Mi}
            limits: {memory: 512Mi}
```

`maxUnavailable: 0` with `maxSurge: 1` keeps full capacity during the rollout. A missing readiness probe is the classic cause of brief errors during deploys.

### GitOps option for EKS

Instead of CI running `kubectl`, the pipeline commits the new image tag to a Git repo, and **Argo CD** or **Flux** inside the cluster syncs it. AWS also offers managed capabilities for EKS that include Argo CD; check the EKS docs for current availability. Benefit: CI never needs cluster credentials, and Git history is the audit log.

### Pricing model

- **ECS:** no charge for the orchestrator; you pay for Fargate (vCPU and memory per second) or EC2 instances, load balancers, logs, data transfer.
- **EKS:** a per-cluster hourly control plane fee (higher for versions in extended support) plus nodes (EC2, Fargate or Auto Mode). See the EKS pricing page.
- Deployment itself is free; blue/green temporarily doubles task cost during the bake time.
- Levers: Fargate Spot for non-critical tasks, Graviton, right-sized tasks, short bake times.

### Monitoring and troubleshooting

Watch ECS service events, CloudWatch Container Insights, ALB `HTTPCode_Target_5XX_Count` and `TargetResponseTime`. For EKS use `kubectl get events`, `kubectl describe pod`, and Container Insights or Prometheus. Add CloudWatch alarms (see [../../10-observability/090-cloudwatch-alarms/README.md](../../10-observability/090-cloudwatch-alarms/README.md)).

| Symptom or error | Cause | Fix |
|---|---|---|
| ECS: `CannotPullContainerError: ... pull access denied` or `... i/o timeout` | Execution role missing ECR permission, or no route to ECR (private subnet without NAT or endpoints) | Attach `AmazonECSTaskExecutionRolePolicy`; add NAT or ECR, S3 and logs endpoints |
| ECS: `(service demo-svc) failed to launch a task ... ResourceInitializationError` | Cannot fetch secrets or ENI problem | Check subnets, security groups, secrets permissions |
| ECS: tasks start, then `Task failed ELB health checks` | Wrong health check path or port; app slow to start | Fix path, increase `healthCheckGracePeriodSeconds` |
| ECS: `AccessDeniedException ... iam:PassRole` | CI role cannot pass task roles | Add scoped `iam:PassRole` |
| ECS: deployment keeps looping | Circuit breaker disabled and the new image crashes | Enable circuit breaker with rollback; read `stoppedReason` in `describe-tasks` |
| EKS: `error: You must be logged in to the server (Unauthorized)` | Role has no access entry | Create the access entry and policy association |
| EKS: `ImagePullBackOff` / `ErrImagePull` | Wrong tag, or node role lacks ECR read | Verify the tag exists; attach ECR read permissions to the node role |
| EKS: `CrashLoopBackOff` | App crashes at startup | `kubectl logs --previous`, check env vars and secrets |
| EKS: `Readiness probe failed` and rollout stalls | Wrong path or port | Fix probe; `kubectl rollout status` times out and `undo` |
| EKS: pods `Pending`: `0/3 nodes are available: Insufficient cpu` | No capacity | Scale nodes (Karpenter, managed node groups) |

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

- **Build once, promote.** Same image digest through dev, staging, prod; only config differs.
- **Immutable tags or digests.** Use ECR **tag immutability** so `abc1234` cannot be overwritten. Deploy by digest for strict reproducibility.
- **Progressive delivery.** ECS native canary or linear (or CodeDeploy) for ECS; Argo Rollouts or a service mesh for EKS; tie promotion to CloudWatch alarms on error rate and latency.
- **Separate deploy account.** CI assumes a deploy role in each workload account (see [../../02-iam-and-identity/019-cross-account-access/README.md](../../02-iam-and-identity/019-cross-account-access/README.md)).
- **Config out of the image.** Environment variables, Parameter Store, Secrets Manager (injected by ECS `secrets` in the task definition, or by the External Secrets or Secrets Store CSI driver on EKS).
- **Database changes decoupled** with expand-and-contract (see [../083-cicd-concepts/README.md](../083-cicd-concepts/README.md)); run migrations as a separate pipeline step or a Kubernetes Job.
- **Pre-deploy and post-deploy checks:** image scan results must pass; a smoke test hits a test listener or a canary endpoint.

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **ECS rolling + circuit breaker** | Simplest, good default | Mixed versions during rollout | Most internal services |
| **ECS native blue/green or canary** | Fast rollback, traffic testing, no CodeDeploy objects | Needs ALB or Service Connect config; temporary double capacity | Customer-facing ECS services |
| **CodeDeploy for ECS** | Mature hooks and alarms | Extra resources, now the older path | Existing estates |
| **EKS rolling + Helm `--atomic`** | Standard Kubernetes, easy | Basic rollback logic | Typical microservices |
| **EKS + Argo CD (GitOps)** | Drift correction, audit via Git, no CI cluster creds | More platform to run, secrets design | Many clusters, platform teams |
| **EKS + Argo Rollouts / mesh** | Canary with metric analysis | Complexity | High-risk, high-traffic services |

For the ECS vs EKS decision itself see [../../06-containers-and-kubernetes/069-ecs-vs-eks-vs-app-runner/README.md](../../06-containers-and-kubernetes/069-ecs-vs-eks-vs-app-runner/README.md).

### HA, DR and SLA

- Run tasks and pods across **at least two Availability Zones**; set `minimumHealthyPercent` and PodDisruptionBudgets so deploys never drop below safe capacity.
- Deployments are control-plane operations: if the ECS or EKS API is degraded, running workloads continue but you cannot deploy. Keep a rollback-ready previous revision.
- For multi-region, deploy to one region at a time, checking alarms between waves; replicate ECR images across regions.
- Check ECS, EKS and Fargate SLA pages for committed availability.

### Security and IAM

- **ECS roles:** the **task execution role** (pull images, write logs, read secrets at start) and the **task role** (what the app itself can do) are different. The deploy role only needs `PassRole` for those two.
- **EKS:** use **access entries** with namespace-scoped policies for CI; **IAM Roles for Service Accounts (IRSA) or EKS Pod Identity** for pods (see [../../06-containers-and-kubernetes/067-eks-security-irsa-and-pod-identity/README.md](../../06-containers-and-kubernetes/067-eks-security-irsa-and-pod-identity/README.md)).
- **Supply chain:** ECR image scanning, signed images with admission policy (for example Kyverno or Gatekeeper), pinned base images, SBOMs.
- **Secrets** never in images or in the Git repo; use Secrets Manager or Parameter Store.
- **Private clusters and endpoints:** if the EKS API endpoint is private, CI must run inside the VPC (self-hosted runner or CodeBuild in the VPC).
- **Least privilege per environment:** the prod role trusts only the production environment or main branch.

### Networking

- Tasks and pods in private subnets need a path to ECR, S3, CloudWatch Logs and STS: NAT gateway or **VPC endpoints** (see [../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)).
- Load balancer **deregistration delay** (default 300 seconds) and ECS `stopTimeout` should match your app's graceful shutdown to avoid dropped requests. Handle SIGTERM in the app; in Kubernetes add `terminationGracePeriodSeconds` and a short `preStop` sleep.
- Health check grace periods must cover slow startups.

### Cost levers

Fargate Spot and Graviton for stateless services, shorter blue/green bake windows, ECR lifecycle policies to delete old images, fewer environments running at night, Karpenter or Auto Mode for efficient EKS nodes.

### Quotas and limits

Examples that matter: task definition size and revisions per family (revisions can be deregistered; old ones can be removed), tasks per service, services per cluster, Fargate vCPU quotas per region, ALB target groups and rules, Kubernetes pod IP availability from subnet size (VPC CNI). Check Service Quotas and the ECS and EKS docs for current values.

### When NOT to use this approach

- A single static or serverless app: deploy with S3 and CloudFront or Lambda.
- A tiny team with one service: App Runner may be simpler than managing ECS pipelines.
- Stateful workloads that cannot be rolled safely: use the database or operator's own upgrade process, not a plain rolling update.

### Equivalents on other clouds

| AWS | GCP | Azure |
|---|---|---|
| ECS service + deploy action | Cloud Run revisions and traffic splitting | Azure Container Apps revisions |
| EKS + Helm or Argo CD | GKE + Cloud Deploy or Argo CD | AKS + Flux or Azure DevOps |
| ECR | Artifact Registry | Azure Container Registry |

### Anti-patterns

- Deploying `latest` and relying on "force new deployment" to pick up changes.
- No health checks, or health checks that always return 200.
- Admin-level CI credentials on the cluster.
- Mutating production by hand with `kubectl edit`, causing drift from Git.
- Rolling out database and code changes that cannot coexist.
- Never practicing rollback.

---

## 🌍 Real-world example

**Story:** An e-commerce company runs a checkout API on ECS Fargate (6 tasks, 2 AZs) and a recommendations service on EKS. Black Friday is coming; releases must be safe.

```mermaid
flowchart TB
  CI[GitHub Actions via OIDC] --> ECR[(ECR immutable tags)]
  ECR --> ECSD[ECS: native canary 10 percent for 10 min]
  ECR --> GIT[Update image tag in Git]
  GIT --> ARGO[Argo CD syncs EKS]
  ECSD --> ALARM{5xx or latency alarm}
  ALARM -->|breach| BACK[Shift back to blue]
  ALARM -->|ok| FULL[Complete rollout]
```

**Numbers (illustrative):**
- Checkout: canary shifts 10 percent of traffic for 10 minutes, then the rest. Extra green tasks (6 more for about 25 minutes) cost a few cents per release.
- One release with a memory leak raised latency on the canary within 4 minutes; the alarm triggered rollback, affecting about 10 percent of requests for 4 minutes instead of 100 percent.
- EKS recommendations service: `maxSurge 1`, `maxUnavailable 0`, readiness probes, PodDisruptionBudget; Argo CD self-heals drift. CI holds no cluster credentials.
- Deploy frequency: about 20 per week; rollback time under 5 minutes.

**Reasoning:** each platform uses its native safe rollout, tied to the same alarms; immutable tags make rollback exact; least-privilege roles limit blast radius.

---

## 🧹 Clean up

```bash
aws ecs update-service --cluster demo-cluster --service demo-svc --desired-count 0 --region us-east-1
aws ecs delete-service --cluster demo-cluster --service demo-svc --force --region us-east-1
aws ecs delete-cluster --cluster demo-cluster --region us-east-1
aws ecs deregister-task-definition --task-definition demo-web:1 --region us-east-1
aws ecs deregister-task-definition --task-definition demo-web:2 --region us-east-1
aws logs delete-log-group --log-group-name /ecs/demo-web --region us-east-1   # only if you created one
```

If you tried EKS, delete the cluster and nodes (`aws eks delete-cluster --name my-cluster`) after deleting node groups, and any load balancers created by Kubernetes Services or ingresses, or they keep billing.

✅ Check the ECS console shows no running tasks and the EC2 console shows no stray load balancers.

---

## ⚠️ Common mistakes

1. **Using `latest`** instead of unique tags.
2. **Missing `iam:PassRole`** for the deploy role.
3. **Confusing task role and execution role.**
4. **No health check or readiness probe**, so bad versions receive traffic.
5. **Circuit breaker off**, so failed rollouts loop quietly.
6. **Private subnets without NAT or endpoints**, so images cannot pull.
7. **CI role as cluster-admin** instead of a namespace-scoped access entry.
8. **Skipping the wait step**, so the pipeline reports success before the rollout finishes.
9. **Forgetting graceful shutdown**, causing dropped requests.
10. **Leaving test clusters and load balancers running.**

---

## ✅ Check yourself

**Beginner**

1. What is a task definition revision?
2. In Kubernetes, which probe decides whether a pod receives traffic?
3. Why not deploy using the tag `latest`?

<details><summary>Answers</summary>

1. A numbered, immutable version of a task definition; each change registers a new revision.
2. The readiness probe.
3. It is ambiguous: you cannot tell what is running, rollback is unclear, and nodes may cache an older image. Use the commit SHA or digest.

</details>

**Architect**

4. How do you deploy to EKS without giving CI cluster credentials?
5. How do you ensure a bad ECS release is undone automatically?

<details><summary>Answers</summary>

4. Use GitOps: CI pushes the image and commits the new tag to Git; Argo CD or Flux in the cluster pulls and applies it.
5. Enable the deployment circuit breaker with rollback for rolling updates, or use blue/green (native or CodeDeploy) with alarms tied to rollback.

</details>

---

## 🎤 Interview questions

<details><summary>1. Walk through a zero-downtime ECS deployment.</summary>

New task definition revision, UpdateService, scheduler starts new tasks within min healthy and max percent, tasks pass load balancer health checks, old tasks drain and stop. Circuit breaker rolls back on failure.

</details>

<details><summary>2. How does Kubernetes perform a rolling update?</summary>

The Deployment controller creates a new ReplicaSet, scales it up while scaling the old one down within maxSurge and maxUnavailable, using readiness probes to gate traffic. Rollback uses the previous ReplicaSet.

</details>

<details><summary>3. How does CI authenticate to ECS and EKS?</summary>

OIDC to an IAM role. ECS needs service actions and scoped PassRole. EKS needs an access entry (and access policy or RBAC) plus `eks:DescribeCluster`.

</details>

<details><summary>4. Blue/green vs rolling: when each?</summary>

Rolling for simple, cost-conscious services; blue/green or canary when instant rollback, pre-production traffic tests, or limited blast radius matter and double capacity is acceptable.

</details>

<details><summary>5. What causes dropped requests during deploys?</summary>

Missing readiness or health checks, short or absent deregistration and graceful shutdown handling, or insufficient capacity during the rollout.

</details>

---

## 📚 Official docs

- [Amazon ECS deployment types and blue/green](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/migrate-codedeploy-to-ecs-bluegreen.html)
- [Choosing between ECS blue/green native or CodeDeploy (AWS blog)](https://aws.amazon.com/blogs/devops/choosing-between-amazon-ecs-blue-green-native-or-aws-codedeploy-in-aws-cdk)
- [Amazon ECS Developer Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
- [GitHub Docs: OIDC in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)

---

## 🔗 Related topics

- Previous: [../086-github-actions-with-oidc/README.md](../086-github-actions-with-oidc/README.md)
- Next: [../../10-observability/088-cloudwatch-metrics-and-dashboards/README.md](../../10-observability/088-cloudwatch-metrics-and-dashboards/README.md)
- Related: [../085-codepipeline-and-codedeploy/README.md](../085-codepipeline-and-codedeploy/README.md), [../../06-containers-and-kubernetes/060-ecr/README.md](../../06-containers-and-kubernetes/060-ecr/README.md), [../../06-containers-and-kubernetes/062-ecs-on-fargate/README.md](../../06-containers-and-kubernetes/062-ecs-on-fargate/README.md), [../../06-containers-and-kubernetes/063-eks-overview-and-architecture/README.md](../../06-containers-and-kubernetes/063-eks-overview-and-architecture/README.md)
