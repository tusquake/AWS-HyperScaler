# 068. EKS Autoscaling and Karpenter

> Autoscaling on EKS happens at two levels: pods (HPA, KEDA, VPA) and nodes (Cluster Autoscaler, Karpenter, EKS Auto Mode). Karpenter launches right-sized EC2 nodes in seconds when pods cannot fit.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** roughly $0.50 to $1 for an hour or two on a small cluster with a few Spot nodes (delete at the end)

> Region used in examples: **us-east-1**. Account id `123456789012` is a placeholder.

## 🧠 In plain English (real-world analogy)

Think of a **restaurant**.

- When more customers (traffic) arrive, the manager asks existing waiters to take **more tables** (more pods).
- When the waiters are already full, the manager has to **hire more staff** (more nodes).
- The **old way** to hire: a fixed agency that only sends staff of one standard size, on a schedule, and it takes a while.
- The **smart way** (Karpenter): the manager looks at the actual orders waiting and **calls exactly the right people** (one chef, two waiters, a cheap part-timer) right now, and sends them home when the rush ends.

| Analogy | Kubernetes / AWS term |
|---|---|
| Customers arriving | Requests (CPU, requests per second) |
| Waiter taking more tables | Pod replicas (HPA) |
| Changing a waiter's table limit | Pod resource requests (VPA) |
| Hiring more staff | Adding nodes (EC2 instances) |
| Standard-size staff from an agency | Cluster Autoscaler + Auto Scaling groups |
| Calling the right person on the spot | Karpenter |
| Part-timer at a discount | Spot Instance |
| Managed staffing service | EKS Auto Mode |

**Where the analogy breaks:** a restaurant keeps waiters for a day. Pods and nodes can be started in under a minute and are **cheap to throw away**, so you can scale in and out much more aggressively. But a node cannot be hired in zero seconds, so you still plan for startup delay.

## 🤔 Why does this exist?

- Traffic changes through the day. Fixed capacity is either **too small** (outages) or **too big** (waste).
- Kubernetes scales **pods** well, but pods need **nodes** to run on. Someone must add and remove nodes.
- Node groups tied to one instance type waste money: a pod that needs 1 vCPU might sit on a 16 vCPU machine.
- You want cheap capacity (Spot) and the right CPU type (Graviton, GPU) picked **automatically**.
- You want idle nodes removed so you do not pay for them overnight.

## ⚡ In one minute

- Two layers: **pod autoscaling** (how many pods, how big) and **node autoscaling** (how many machines).
- **HPA** (Horizontal Pod Autoscaler) changes replica count from metrics such as CPU. Built into Kubernetes.
- **VPA** changes CPU/memory requests per pod. **KEDA** scales from events (queue depth, Kafka lag) and can scale to zero.
- **Cluster Autoscaler (CA)** adds or removes nodes by changing EC2 **Auto Scaling group** sizes.
- **Karpenter** watches for unschedulable pods and launches the best-fit EC2 instance directly (no node group per size). It also consolidates and replaces nodes.
- **EKS Auto Mode** is managed compute built on Karpenter. AWS runs it for you.
- Karpenter v1 is the stable API: `NodePool` (`karpenter.sh/v1`) and `EC2NodeClass` (`karpenter.k8s.aws/v1`). It is open-source software you install and upgrade yourself on standard EKS. There is no AWS SLA for Karpenter itself.
- Pods must have **resource requests** or none of this works well.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Pod | The smallest runnable unit in Kubernetes (one or more containers). |
| Node | A machine (EC2 instance) that runs pods. |
| Unschedulable / Pending pod | A pod the scheduler cannot place because no node has room. |
| Resource request | How much CPU/memory a pod asks for. The scheduler uses it to place the pod. |
| Limit | The maximum a container may use. |
| HPA | Horizontal Pod Autoscaler. More or fewer replicas. |
| VPA | Vertical Pod Autoscaler. Bigger or smaller requests. |
| KEDA | Kubernetes Event-Driven Autoscaling. Scales on external event sources. |
| ASG | EC2 Auto Scaling group. A set of identical instances that grows and shrinks. |
| Cluster Autoscaler | Kubernetes tool that resizes node groups (ASGs). |
| Karpenter | Node provisioner that launches EC2 directly based on pending pods. |
| NodePool | Karpenter rules: what kinds of nodes are allowed, limits, disruption. |
| EC2NodeClass | AWS-specific settings: AMI, subnets, security groups, IAM role. |
| Consolidation | Karpenter moves pods to fewer or cheaper nodes and deletes extras. |
| Disruption budget | A cap on how many nodes may be disrupted at once. |
| PDB | PodDisruptionBudget. A rule that protects a minimum number of pods during voluntary disruption. |
| Spot | Spare EC2 capacity at a discount that AWS can reclaim with short notice. |
| Metrics Server | A cluster add-on that supplies CPU/memory usage to HPA. |

## 🟢 Level 1 - Basics

### Theory: the scheduler is the starting point

Kubernetes runs a **scheduler**. For every new pod it finds a node with enough **unreserved** CPU and memory (based on **requests**, not real use). If no node fits, the pod stays `Pending` with the reason `Insufficient cpu`. That "Pending" signal is what node autoscalers listen to.

So scaling is a chain:

1. Traffic grows. CPU of existing pods rises.
2. **HPA** sees high CPU and raises replicas from 3 to 8.
3. The 5 new pods do not fit. They go `Pending`.
4. A **node autoscaler** (Karpenter or CA) sees the pending pods and adds capacity.
5. The scheduler places the pods on the new nodes.
6. When traffic falls, HPA lowers replicas. Nodes become empty or underused. The node autoscaler removes them.

```mermaid
flowchart LR
    T["More traffic"] --> H["HPA: more pods"]
    H --> P["Pending pods"]
    P --> K["Karpenter / Cluster Autoscaler / Auto Mode"]
    K --> E["New EC2 node"]
    E --> S["Scheduler places pods"]
    S --> D["Traffic served"]
```

### Pod autoscaling: HPA in detail

HPA runs a control loop every 15 seconds (default). Formula:

`desiredReplicas = ceil( currentReplicas x currentMetric / targetMetric )`

Example: 3 pods at 90% CPU with target 60% -> `ceil(3 x 90 / 60) = 5` replicas.

Requirements:

- **Metrics Server** installed (it is an EKS add-on).
- The pods declare **CPU requests** (HPA measures usage as a percentage of the request).

### Node autoscaling: two ways to think

| | Cluster Autoscaler | Karpenter |
|---|---|---|
| Unit it manages | Node groups (ASGs) | Individual nodes (EC2 instances) |
| Instance choice | Fixed per node group (or mixed instances policy) | Chooses from many types for each pending batch |
| Speed | Slower (ASG, then node join) | Often under a minute to a ready node |
| Spot | Via ASG mixed instance policy | Native, with many instance types and fallbacks |
| Scale-down | Removes nodes under a utilisation threshold | Consolidation: replaces or deletes nodes to reduce cost |
| Config | Flags + ASG tags | `NodePool` and `EC2NodeClass` YAML |
| Who runs it | You (a Deployment) | You (a Deployment), or AWS (Auto Mode) |

### EKS Auto Mode in one paragraph

With **EKS Auto Mode**, AWS provisions, patches and scales nodes for you using managed Karpenter-style logic. You still describe constraints with node pools. It also manages the load balancing, block storage and networking add-ons. AWS's autoscaling page notes that Auto Mode builds upon Karpenter and consolidates and deletes nodes for you. You trade some control (no custom AMIs, nodes have a maximum lifetime) for much less operations work.

### First hands-on: HPA on a small deployment

**Cost:** uses your existing cluster; a few extra pods only.

```bash
# Metrics Server (as an EKS add-on)
aws eks create-addon --cluster-name my-cluster --addon-name metrics-server \
  --region us-east-1

kubectl create deployment web --image=public.ecr.aws/nginx/nginx:stable
kubectl set resources deployment web --requests=cpu=100m,memory=64Mi --limits=cpu=200m
kubectl autoscale deployment web --cpu-percent=50 --min=2 --max=6
kubectl get hpa web
```

Generate load:

```bash
kubectl expose deployment web --port=80
kubectl run load --image=public.ecr.aws/docker/library/busybox:stable --restart=Never -- \
  sh -c 'while true; do wget -q -O- http://web >/dev/null; done'
kubectl get hpa web -w
```

**✅ You should see:** `TARGETS` rise above `50%`, then `REPLICAS` move from 2 up toward 6. After you delete the `load` pod, replicas drop back (HPA waits about 5 minutes before scaling in, to avoid flapping).

**What just happened?**

- Metrics Server measured pod CPU. HPA compared it to the target and changed the replica count.
- If the new pods did not fit, they would sit Pending until nodes appeared. That is where Karpenter comes in (next level).

## 🟡 Level 2 - Practitioner: using it for real

### Theory: how Karpenter decides

Karpenter runs as a controller (a Deployment, usually in `kube-system` or its own namespace). The loop:

1. **Watch** for pods marked unschedulable by the Kubernetes scheduler.
2. **Batch** them for a short window (about 10 seconds idle, up to 1 minute max by default) so one decision serves many pods.
3. **Filter** instance types that match all pod needs (CPU, memory, GPU, architecture, zone, node selectors, affinities, taints and tolerations, topology spread) and the `NodePool` requirements.
4. **Pick** the cheapest option that fits using EC2 pricing (Spot if allowed, else On-Demand). It bin-packs pods onto the new node(s).
5. **Call the EC2 Fleet API** (`CreateFleet`) with many candidate types so capacity is found quickly (capacity-optimised for Spot).
6. The node boots, **joins the cluster**, and the scheduler binds the pods.
7. Continuously **disrupt**: remove empty nodes, consolidate underused nodes, replace expired or drifted nodes.

Two custom resources:

| Resource | Group/Version | Holds |
|---|---|---|
| `NodePool` | `karpenter.sh/v1` | What nodes may be created: requirements, taints, limits, disruption, expiry |
| `EC2NodeClass` | `karpenter.k8s.aws/v1` | How to build them on AWS: AMI family/alias, subnets, security groups, IAM role, block devices, user data |

### Installing Karpenter (outline)

Steps differ by version; always follow the current Karpenter getting-started guide. Outline:

1. Create the **node IAM role** (worker policies) and the **controller IAM role** (with Pod Identity or IRSA, see [067-eks-security-irsa-and-pod-identity](../067-eks-security-irsa-and-pod-identity/README.md)).
2. Create an **SQS interruption queue** and EventBridge rules so Karpenter hears about Spot interruption warnings and instance health events.
3. Add an **access entry** (or aws-auth mapping) so nodes with the node role can join.
4. Tag the **subnets and security groups** with `karpenter.sh/discovery: my-cluster`.
5. Install the Helm chart with the cluster name and the interruption queue name.
6. Run the controller on a small **managed node group or Fargate** (not on nodes Karpenter itself creates). Otherwise it cannot bootstrap.

### A realistic NodePool and EC2NodeClass

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64", "arm64"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["4"]
      expireAfter: 720h
  limits:
    cpu: "200"
    memory: 800Gi
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
    budgets:
      - nodes: "10%"
---
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: default
spec:
  role: KarpenterNodeRole-my-cluster
  amiSelectorTerms:
    - alias: al2023@latest
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: my-cluster
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: my-cluster
```

Line by line:

| Field | Meaning |
|---|---|
| `requirements` | The allowed menu: both CPU types, Spot or On-Demand, families c/m/r, generation above 4. More options = cheaper and more available capacity. |
| `expireAfter: 720h` | Nodes are replaced after 30 days so they pick up new AMIs and patches. |
| `limits` | Safety cap. Karpenter will not launch past 200 vCPUs total for this pool. |
| `consolidationPolicy: WhenEmptyOrUnderutilized` | Remove empty nodes and merge underused ones. The other value is `WhenEmpty`. |
| `consolidateAfter` | How long a node must be stable before consolidation considers it. |
| `budgets` | Disrupt at most 10% of nodes at one time. You can add schedules (for example block during business hours). |
| `alias: al2023@latest` | Use the latest Amazon Linux 2023 EKS-optimised AMI. Pin a version in production for predictable rollouts. Amazon Linux 2 reached end of life on 2026-06-30, so use AL2023 or Bottlerocket. |

> Pinning tip: in production use `al2023@v20260101`-style pinned aliases (check the exact alias format in the Karpenter docs) and promote through environments.

### Scenario 1: a bursty web API

- HPA on CPU 60%, min 3, max 50.
- Pods request `cpu: 500m, memory: 512Mi`.
- Pods have a **topology spread constraint** across zones and a **PDB** `minAvailable: 2`.
- Karpenter picks mixed Spot instances. When load rises, 40 extra pods need about 20 vCPU. Karpenter creates one or two large nodes instead of many small ones and the pods are Running in roughly one to two minutes.

PDB and spread example:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: api
```

### Scenario 2: queue workers that scale to zero (KEDA)

Workers read an SQS queue. KEDA's SQS scaler sets replicas from queue length (for example 1 worker per 20 messages) and can go to **0** when empty. With zero pods Karpenter removes the nodes, so the cost at night is zero. The cost is a **cold start** of one to two minutes when the first messages arrive. See [075-sqs](../../07-serverless-event-driven/075-sqs/README.md).

### Scenario 3: a GPU pool kept separate

A second NodePool for GPU instances with a **taint** so only pods that tolerate it land there, and a **limit** to cap spend.

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: gpu
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      taints:
        - key: nvidia.com/gpu
          value: "true"
          effect: NoSchedule
      requirements:
        - key: karpenter.k8s.aws/instance-family
          operator: In
          values: ["g5", "g6"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]
  limits:
    cpu: "64"
  disruption:
    consolidationPolicy: WhenEmpty
    consolidateAfter: 5m
```

The pod must request `nvidia.com/gpu` and tolerate the taint, and the cluster needs the GPU device plugin (Auto Mode and the GPU-optimised AMIs handle this).

### Cluster Autoscaler basics (for existing estates)

- Install with the Helm chart, give it an IAM role to call Auto Scaling APIs, and tag ASGs `k8s.io/cluster-autoscaler/enabled` and `k8s.io/cluster-autoscaler/my-cluster`.
- Use `--balance-similar-node-groups` and **one node group per AZ** if you use EBS-backed stateful pods (see [066-eks-storage](../066-eks-storage/README.md)).
- Scale-down removes nodes under about 50% utilisation after a delay (10 minutes by default).
- Managed node groups are described in [064-eks-node-groups-and-fargate](../064-eks-node-groups-and-fargate/README.md).

### Pricing model basics

| Item | You pay |
|---|---|
| Karpenter / Cluster Autoscaler | Software is free. You pay for EC2, EBS, data transfer, and the controller's small node. |
| Spot | Discounted rate, varies by type and zone. Check the EC2 Spot pricing page. Can be reclaimed with a 2-minute warning. |
| On-Demand | Per-second billing (Linux), per instance type. |
| EKS Auto Mode | EC2 cost plus a management fee per instance. Check the EKS pricing page for the current rate. |
| Savings Plans / RIs | Commitment discount for steady baseline. See [106-savings-plans-and-reserved-instances](../../12-cost-management/106-savings-plans-and-reserved-instances/README.md). |

### Monitoring

- Karpenter exposes Prometheus metrics (nodes created, terminated, pending pod latency, consolidation actions). Scrape them into Managed Prometheus or CloudWatch (see [095-managed-prometheus-grafana-and-opentelemetry](../../10-observability/095-managed-prometheus-grafana-and-opentelemetry/README.md)).
- `kubectl get nodeclaims` shows nodes Karpenter is launching, with their instance type and capacity type.
- `kubectl logs -n kube-system -l app.kubernetes.io/name=karpenter` shows each decision and its reason.
- Alarm on pods Pending for more than 5 minutes.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Pod `Pending`, no new node | NodePool requirements do not match the pod, or `limits` reached | `kubectl describe pod`; read Karpenter logs; widen requirements or raise limits |
| `InsufficientInstanceCapacity` in logs | Spot or type capacity gone in the zone | Allow more instance types/families and zones; add On-Demand fallback |
| Node launched but never `Ready` | Node role not in access entries, wrong subnet/SG, bad AMI alias | Check `NodeClaim` status and node role mapping |
| `UnauthorizedOperation` on `RunInstances` or `CreateFleet` | Controller role missing permissions | Use the current Karpenter controller policy |
| Nodes churn too often | Consolidation is aggressive or pods lack PDBs | Raise `consolidateAfter`, set budgets, add `karpenter.sh/do-not-disrupt: "true"` annotation to sensitive pods |
| HPA shows `<unknown>` | No Metrics Server or no CPU requests on pods | Install the add-on; add requests |
| Pods evicted and not restarted fast | No PDB or single replica | Run 2 or more replicas with PDB and spread |
| Cost higher than expected | Large requests on pods (over-provisioning) | Right-size requests with VPA recommendations |

## 🔴 Level 3 - Architect: designing with it

### Design patterns

1. **Baseline + burst.** A small On-Demand pool (or Savings Plan covered) for steady load, plus Spot-heavy Karpenter pools for burst.
2. **Many instance types.** Give Karpenter wide requirements (families, sizes, architectures). Narrow lists cause capacity errors and higher prices.
3. **Isolation by pool.** Separate NodePools for system add-ons, stateful, GPU, batch and noisy workloads using taints, with per-pool `limits` as a budget guard.
4. **Right-size first.** Autoscaling amplifies bad requests. Measure real usage and set requests close to P90 use.
5. **Graceful interruption.** Handle SIGTERM, set `terminationGracePeriodSeconds`, use PDBs and topology spread so Spot reclamation never removes all replicas.
6. **Scheduled scaling for predictable peaks.** Use scheduled KEDA cron scalers or a placeholder (low-priority "overprovisioning") deployment to keep a warm buffer of capacity.

### Overprovisioning buffer

Node startup is not instant. To keep headroom, run a Deployment of "pause" pods with a very low **PriorityClass** that reserves capacity. When real pods arrive they **preempt** the pause pods immediately, and the pause pods go Pending and trigger new nodes in the background. You pay for the buffer but get near-instant scale-out.

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Cluster Autoscaler + managed node groups | Mature, AWS-supported path, simple mental model | Slower, less cost-efficient, instance type per group | Small clusters, existing standard |
| Karpenter (self-managed) | Fast, bin-packing, Spot-friendly, flexible, consolidation | You operate and upgrade it, no AWS SLA for Karpenter, needs careful disruption design | Large or cost-sensitive clusters with platform team |
| EKS Auto Mode | AWS operates nodes, OS patching, built on Karpenter | Less control (no custom AMIs, node lifetime limit), extra per-instance fee | Teams that want minimal ops |
| Fargate | No nodes to manage, per-pod billing | No DaemonSets, no GPUs, no EBS, higher unit price | Small isolated workloads |
| HPA only (fixed nodes) | Simplest | Pods Pending when nodes full, waste when quiet | Tiny or steady workloads |
| KEDA event scaling | Scale to zero, scale on queue depth | Extra component, cold start | Event-driven workers |

### HA and SLA thinking

- EKS control plane has its own SLA. **Karpenter has no SLA**: if it fails, existing nodes keep running but no new capacity appears. Run 2 controller replicas, on a node group or Fargate, and monitor it.
- **Spread** across at least 3 AZs. Karpenter respects topology spread constraints when launching.
- Spot interruptions: with a 2-minute warning, Karpenter (through the SQS queue) cordons, drains and starts a replacement ahead of time.
- Capacity risk: On-Demand capacity can also be short in a zone. Use On-Demand Capacity Reservations or flexible requirements for critical pools.
- **Upgrades:** pin AMIs, set a disruption budget, upgrade the control plane, then let `expireAfter` and drift roll nodes. Test in non-prod first. Karpenter has LTS-style releases; read the compatibility matrix with your Kubernetes version.

### Security and IAM

- **Node role:** minimum worker policies; Pod Identity or IRSA for everything else.
- **Controller role:** can launch instances and pass the node role. Scope `iam:PassRole` to the node role ARN only and restrict by tags where possible.
- **AMI hygiene:** AL2023 or Bottlerocket. IMDSv2 required with hop limit 1 in `metadataOptions` of the EC2NodeClass.
- **Encryption:** set `blockDeviceMappings` with encrypted volumes.
- **Tagging:** tag launched instances with team and cost-centre so cost reports work.

### Networking

- Pod IPs come from VPC subnets with the VPC CNI. Large scale-outs can **exhaust subnet IPs**. Use big subnets (/19 or larger for pods), prefix delegation, or secondary CIDR ranges. See [065-eks-networking-and-ingress](../065-eks-networking-and-ingress/README.md).
- Each instance type has a **maximum pod count** based on ENIs and IPs. Prefix delegation raises it.
- Cross-AZ traffic costs money. Topology-aware routing helps.

### Cost levers

| Lever | Typical effect |
|---|---|
| Spot for stateless | Large discount versus On-Demand (varies; check current pricing) |
| Graviton (arm64) | Better price/performance, requires multi-arch images |
| Consolidation | Fewer idle nodes |
| Right-sized requests | Often the biggest single saving |
| `limits` per pool | Hard cap on surprise bills |
| Commit baseline with Savings Plans | Covers steady On-Demand base |
| Scale dev clusters to zero at night | Large saving on non-prod |

### Quotas and limits to know

| Limit | Note |
|---|---|
| EC2 vCPU quotas per Region (per instance family type: On-Demand and Spot) | Default quotas can be low on new accounts. A hit shows as `VcpuLimitExceeded` |
| Pods per node | Depends on instance type ENIs/IPs and CNI mode |
| Spot capacity | Not guaranteed; reclaim possible any time |
| Karpenter batching | Default idle 1s and max 10s windows for batching are tunable; check current settings |
| Pod Identity associations | Up to 5,000 per cluster |

Check the EC2 Service Quotas page well before a big launch. See [010-service-quotas-and-limits](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md).

### When NOT to use Karpenter

- Tiny, fixed clusters where autoscaling adds complexity.
- You need AWS to support every layer with an SLA and cannot run extra controllers: use Auto Mode or managed node groups with Cluster Autoscaler.
- Workloads that cannot tolerate node replacement at all, and you cannot set `do-not-disrupt` safely.
- Fargate-only clusters (nodes are not yours).

### Alternatives and cloud equivalents

| AWS | GCP | Azure |
|---|---|---|
| Karpenter / Cluster Autoscaler | GKE Cluster Autoscaler, node auto-provisioning, Autopilot | AKS Cluster Autoscaler, Node Auto Provisioning (Karpenter-based) |
| EKS Auto Mode | GKE Autopilot | AKS Automatic |
| HPA / VPA / KEDA | HPA / VPA / KEDA | HPA / VPA / KEDA |
| Spot Instances | Spot VMs | Spot VMs |

### Anti-patterns

- No resource requests (everything is "best effort", bin-packing breaks).
- Requests far higher than real use "to be safe".
- One huge NodePool allowing only a single instance type.
- No PDBs while consolidation is on.
- Running Karpenter on nodes it provisions.
- Spot for single-replica stateful pods.
- HPA and VPA both acting on CPU for the same deployment.
- Ignoring subnet IP capacity.

## 🌍 Real-world example

**Story:** "StreamCo" has an API serving 200 requests per second at night and 4,000 at peak (evening). Before Karpenter they used three managed node groups of `m5.2xlarge` with Cluster Autoscaler. Cost: 30 nodes always on. Scale-out took about 4 to 5 minutes, so they kept spare nodes.

**After:**

1. Pod requests right-sized from 2 vCPU to 600 millicores using a month of metrics.
2. HPA target 60% CPU, min 6 and max 120 pods.
3. One Karpenter NodePool allowing c/m/r on amd64 and arm64, Spot first, On-Demand fallback. A small On-Demand baseline of 4 nodes covered by a Savings Plan.
4. Overprovisioning buffer of about 10% capacity during the evening ramp.

**Numbers (illustrative):**

| Metric | Before | After |
|---|---|---|
| Nodes at night | 30 | 6 |
| Nodes at peak | 30 | about 24 (bigger, better packed) |
| Scale-out time | 4 to 5 min | 1 to 2 min |
| Monthly compute cost | baseline | about 50 to 60 percent lower (varies by Spot discount) |

```mermaid
flowchart TD
    U["Users 200 to 4,000 req/s"] --> ALB["Load balancer"]
    ALB --> API["API pods (HPA 6 to 120)"]
    API -->|"Pending pods"| KP["Karpenter"]
    KP --> OD["On-Demand baseline (Savings Plan)"]
    KP --> SP["Spot burst (many types)"]
    SQ["SQS interruption queue"] --> KP
```

**Reasoning:** HPA handles the "how many pods", Karpenter handles "which machines", and Spot interruption plus PDBs keep the service up. Savings Plans cover only the steady base so no commitment is wasted at night.

## 🧹 Clean up

```bash
kubectl delete hpa web
kubectl delete deployment web
kubectl delete service web
kubectl delete pod load --ignore-not-found

# Karpenter resources: delete workloads first, then pools
kubectl delete nodepool general gpu --ignore-not-found
kubectl delete ec2nodeclass default --ignore-not-found
kubectl get nodeclaims      # wait until empty, nodes are terminated
```

Then uninstall the Karpenter Helm release, delete its SQS queue, EventBridge rules and IAM roles, and check the EC2 console for leftover instances tagged with your cluster name. Delete the cluster if it was only for practice.

```bash
aws ec2 describe-instances --region us-east-1 \
  --filters "Name=tag-key,Values=karpenter.sh/nodepool" "Name=instance-state-name,Values=running" \
  --query 'Reservations[].Instances[].InstanceId'
```

## ⚠️ Common mistakes

1. **No CPU/memory requests** on pods.
2. **Karpenter running on its own nodes.**
3. **Too-narrow NodePool requirements**, causing capacity errors.
4. **No PDBs and aggressive consolidation**, leading to dropped traffic.
5. **Forgetting the interruption queue**, so Spot reclaims arrive without warning handling.
6. **Subnet IP exhaustion** at scale.
7. **`@latest` AMIs in production** causing surprise node rollouts.
8. **Forgetting to cap with `limits`**, so a runaway deployment creates a huge bill.
9. **Mixing HPA and VPA on the same metric.**

## ✅ Check yourself

**Beginner**

1. What does HPA change, replicas or nodes?
2. Why must pods have resource requests?
3. What event makes a node autoscaler add a node?

<details><summary>Answers</summary>

1. Replicas (pod count).
2. The scheduler and HPA use requests to place pods and to calculate utilisation. Without them, scaling and bin-packing are wrong.
3. Pods that cannot be scheduled (Pending, for example `Insufficient cpu`).

</details>

**Architect**

4. Compare Cluster Autoscaler, Karpenter and EKS Auto Mode for a 500-node cost-sensitive cluster.
5. How do you stop Spot reclamation from causing an outage?

<details><summary>Answers</summary>

4. Karpenter gives the best bin-packing and Spot flexibility but you operate it (no SLA for Karpenter). Auto Mode lowers ops at the cost of control and an extra fee. Cluster Autoscaler is mature but slower and less efficient. For 500 cost-sensitive nodes with a platform team, Karpenter (or Auto Mode if you value low ops) is typical.
5. Many instance types and zones, the interruption queue, PDBs, topology spread, 2 or more replicas, graceful shutdown, and an On-Demand baseline.

</details>

## 🎤 Interview questions

<details><summary>1. Why is Karpenter faster than Cluster Autoscaler?</summary>
It reacts directly to pending pods and calls EC2 Fleet with the best-fit instance types, skipping the node-group/ASG layer.
</details>

<details><summary>2. What does consolidation do?</summary>
It removes empty nodes and replaces or merges underutilised ones with cheaper or fewer nodes, within disruption budgets.
</details>

<details><summary>3. How does HPA calculate replicas?</summary>
`ceil(current replicas x current metric / target metric)`, evaluated on a control loop.
</details>

<details><summary>4. What is EKS Auto Mode?</summary>
Managed compute where AWS provisions, scales, patches and replaces nodes using Karpenter-based logic, and also manages key add-ons.
</details>

<details><summary>5. How do you keep headroom for sudden spikes?</summary>
An overprovisioning deployment of low-priority pause pods, or higher minimum replicas, so real pods preempt placeholders instantly.
</details>

<details><summary>6. What can stop Karpenter from scaling out?</summary>
NodePool limits reached, requirements that do not match, EC2 quota or capacity errors, IP exhaustion, or missing IAM permissions.
</details>

## 📚 Official docs

- [Scale cluster compute with Karpenter and Cluster Autoscaler (EKS)](https://docs.aws.amazon.com/eks/latest/userguide/autoscaling.html)
- [Karpenter documentation](https://karpenter.sh/docs/)
- [Amazon EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)

## 🔗 Related topics

- Previous: [067-eks-security-irsa-and-pod-identity](../067-eks-security-irsa-and-pod-identity/README.md)
- Next: [069-ecs-vs-eks-vs-app-runner](../069-ecs-vs-eks-vs-app-runner/README.md)
- Related: [041-auto-scaling-groups](../../04-compute/041-auto-scaling-groups/README.md), [035-instance-types-and-purchasing-options](../../04-compute/035-instance-types-and-purchasing-options/README.md), [064-eks-node-groups-and-fargate](../064-eks-node-groups-and-fargate/README.md), [107-cost-optimization-and-compute-optimizer](../../12-cost-management/107-cost-optimization-and-compute-optimizer/README.md)
