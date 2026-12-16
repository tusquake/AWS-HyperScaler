# 064. EKS Node Groups and Fargate

> Pods need machines to run on. This topic covers your choices for those machines in EKS: managed node groups, self-managed nodes, Fargate profiles, and a short look at Auto Mode.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~75 min | **Cost to practice:** roughly $1-$3 for a short lab (EKS control plane $0.10 per hour plus two small nodes); delete the cluster and node group the same day

---

## 🧠 In plain English (real-world analogy)

Think of a **taxi company** that must have cars for passengers (pods).

- **Self-managed nodes** = you buy cars, hire mechanics, and decide when to service them.
- **Managed node groups** = you lease a fleet from a company that handles registration, servicing and replacement, but you choose the car models and how many.
- **Fargate** = you call a taxi for each passenger; each gets their own car, and you never see a garage.
- **Auto Mode** = a full chauffeur service: you state the destinations (pods); the company chooses and manages the cars.

| Taxi analogy | EKS term |
|---|---|
| A car | **Node** (EC2 instance) |
| Fleet of similar cars | **Managed node group** (an Auto Scaling group of nodes) |
| "At least 2 cars, at most 6" | `minSize`, `maxSize`, `desiredSize` |
| Car models you allow | **Instance types** |
| Servicing cars one by one without stopping all rides | **Rolling node update** with drain |
| Passenger rides in a private cab | **Fargate pod** (own microVM) |
| Rules about who gets a private cab | **Fargate profile** (selectors) |
| Cheap rides that can be recalled | **Spot capacity** |

> 💡 **Where the analogy breaks:** passengers (pods) can be moved to other cars automatically by Kubernetes when a car is taken out of service, if they are built for it (several replicas, no local data). Pods that cannot be moved without harm need special care.

---

## 🤔 Why does this exist?

- **Kubernetes has no machines of its own.** Pods must be placed on some compute, and you must decide which kind.
- **Self-managing nodes is repetitive.** Join to the cluster, patch the OS, upgrade the kubelet, drain safely, replace unhealthy nodes: all easy to get wrong.
- **Different workloads need different compute.** Spot for batch jobs, GPU for ML, Graviton for savings, Fargate for isolated pods.
- **Operational risk.** Upgrading a node fleet is a classic source of outages. Managed node groups and Auto Mode make it a supported, tested workflow.

---

## ⚡ In one minute

- A **node** is an EC2 instance (or Fargate microVM) running kubelet and a container runtime; pods run on nodes.
- **Managed node group (MNG):** EKS creates and manages an EC2 Auto Scaling group for you **in your account**, with automated join, drain-on-update, optional **auto repair**, labels, and Spot support. **No extra charge**; you pay for EC2, EBS and the cluster.
- **Self-managed nodes:** you create the ASG and AMI yourself; maximum freedom, maximum work.
- **Fargate:** one pod per microVM, chosen by **Fargate profile** selectors (namespace and labels). No nodes to manage, but with limits: no DaemonSets, no privileged pods, no GPUs, no EBS volumes, no Arm, no Spot, private subnets only.
- **Auto Mode:** AWS manages nodes (Bottlerocket-based managed instances, Karpenter scaling, 21-day node lifetime) and core add-ons for a per-instance management fee.
- Node AMIs: **Amazon Linux 2023** and **Bottlerocket** are the current families (Amazon Linux 2 is retired for EKS use on newer versions; check the docs for your version); also Windows and GPU/Neuron variants.
- You still own **upgrading** node groups when you upgrade the cluster (except Auto Mode and Fargate, where pods are replaced).

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Node** | A worker machine in the cluster |
| **Managed node group (MNG)** | EKS-managed Auto Scaling group of EC2 nodes |
| **Auto Scaling group (ASG)** | EC2 feature that keeps N instances running and can add/remove them |
| **Launch template** | A saved set of EC2 settings (AMI, disk, user data) the ASG uses |
| **EKS optimized AMI** | AWS-built machine image with kubelet, containerd and bootstrap tooling |
| **Bottlerocket** | AWS's minimal, container-focused, immutable Linux OS |
| **Node IAM role** | Role attached to nodes so kubelet can join and pull images |
| **Cordon / drain** | Mark node unschedulable / evict its pods gracefully |
| **PodDisruptionBudget (PDB)** | Rule limiting how many pods of an app may be down at once during voluntary disruptions |
| **Taint / toleration** | Mark a node "only for certain pods" / pod says "I can go there" |
| **Label / nodeSelector / affinity** | Tags on nodes and pod rules for choosing nodes |
| **Fargate profile** | Selector rules deciding which pods run on Fargate |
| **Capacity type** | `ON_DEMAND` or `SPOT` |
| **Node auto repair** | Optional MNG feature that replaces unhealthy nodes automatically |
| **Surge** | Extra nodes launched temporarily during an update |
| **Karpenter** | Node provisioner that launches the right instance for pending pods |

---

## 🟢 Level 1 - Beginner: the basics

### The three kinds of worker, side by side

```mermaid
flowchart TB
  CP[EKS control plane]
  CP --> MNG
  CP --> FG
  CP --> AM
  subgraph MNG[Managed node group in your account]
    N1[EC2 node] --- N2[EC2 node]
  end
  subgraph FG[Fargate]
    F1[Pod in own microVM] --- F2[Pod in own microVM]
  end
  subgraph AM[Auto Mode]
    A1[AWS-managed instance]
  end
```

### How a managed node group works under the hood

1. You tell EKS: instance types, min/max/desired size, subnets (in several AZs), AMI type, capacity type, and a node IAM role.
2. EKS creates a **launch template** and an **Auto Scaling group** in your account, tagged so tools like Cluster Autoscaler can find them.
3. Each new EC2 instance boots the EKS-optimized AMI, runs a **bootstrap** step (it finds the cluster endpoint and certificates, and configures kubelet), and registers with the API server using its node IAM role. EKS creates an **access entry** for that role automatically so the nodes are allowed in.
4. The node becomes `Ready`; the scheduler may now place pods on it.
5. **When you update** (new AMI or Kubernetes version) EKS runs a rolling process: launch a new node, **cordon** an old node (no new pods), **drain** it (evict pods, respecting PodDisruptionBudgets), terminate it, repeat. By default it replaces nodes up to a set number at a time (`maxUnavailable`).

**Why this design?** An ASG is the proven AWS way to keep "N instances" healthy. EKS adds the Kubernetes-specific steps (join, drain) so that updates do not drop your traffic.

**Where the instances sit:** they are normal EC2 instances in your VPC. You can see them in the EC2 console, apply security groups, and (unlike Auto Mode) SSH or use Session Manager to debug if you allowed it.

### Node sizing basics

Each node has CPU and memory; pods **request** some. The scheduler only places a pod if requested resources fit. Some capacity is reserved for system daemons (kubelet, OS), so allocatable memory is lower than the instance's total.

Another limit is **pods per node**: with the default VPC CNI, each pod gets a VPC IP, and the number of IPs per instance depends on the instance type (number of ENIs times IPs per ENI). Small instances (for example a `t3.small`) can support only about a dozen pods; enabling **prefix delegation** raises this a lot. See [065 EKS networking](../065-eks-networking-and-ingress/README.md).

### First hands-on (small lab; us-east-1; about $1-$3)

Start from the cluster of [063 EKS overview](../063-eks-overview-and-architecture/README.md), or create a cluster without nodes. Here we use `eksctl` to create a cluster **with one managed node group**.

```bash
# Region us-east-1. Two small nodes, Amazon Linux 2023 (the default AMI family for recent versions).
eksctl create cluster \
  --name my-eks \
  --region us-east-1 \
  --nodegroup-name ng-general \
  --node-type t3.medium \
  --nodes 2 --nodes-min 2 --nodes-max 3 \
  --managed
```

`--managed` means a managed node group. (If you already have a cluster, use `eksctl create nodegroup --cluster my-eks --name ng-general --node-type t3.medium --nodes 2 --managed`.)

Look at it:

```bash
kubectl get nodes -o wide
kubectl get nodes --show-labels | tr ',' '\n' | grep -E "capacityType|nodegroup|topology.kubernetes.io/zone"
aws eks describe-nodegroup --cluster-name my-eks --nodegroup-name ng-general \
  --query 'nodegroup.{status:status,scaling:scalingConfig,types:instanceTypes,ami:amiType,capacity:capacityType}'
```

Console path: **EKS > Clusters > my-eks > Compute > Add node group**, choose a node IAM role (create one with the managed policies `AmazonEKSWorkerNodePolicy`, `AmazonEC2ContainerRegistryPullOnly` or ReadOnly, and the CNI policy if not using IRSA/Pod Identity for it), set instance type and sizes, pick subnets, create.

✅ **You should see:** 2 nodes in status `Ready`, with labels like `eks.amazonaws.com/capacityType=ON_DEMAND`, `eks.amazonaws.com/nodegroup=ng-general` and a zone label. The node group status is `ACTIVE`.

**What just happened?** EKS created a launch template and an ASG with 2 instances, they booted the EKS AMI, joined the cluster through their IAM role, and became schedulable nodes.

Try scaling:

```bash
aws eks update-nodegroup-config --cluster-name my-eks --nodegroup-name ng-general \
  --scaling-config minSize=1,maxSize=3,desiredSize=3
kubectl get nodes -w
```

---

## 🟡 Level 2 - Practitioner: using it for real

### Managed node group settings

| Setting | Meaning | Advice |
|---|---|---|
| Instance types | One or more types | Several for Spot; same vCPU and memory per group if using Cluster Autoscaler |
| AMI type | `AL2023_x86_64_STANDARD`, `AL2023_ARM_64_STANDARD`, `BOTTLEROCKET_x86_64`, `BOTTLEROCKET_ARM_64`, GPU/Neuron variants, Windows, or `CUSTOM` | Bottlerocket or AL2023; avoid custom unless needed |
| Capacity type | `ON_DEMAND` or `SPOT` | Spot only for interruption-tolerant pods |
| Scaling config | min, max, desired | Let an autoscaler change desired |
| Update config | `maxUnavailable` or `maxUnavailablePercentage` (default 1 node) | Raise to speed up updates on large groups |
| Subnets | Subnets in several AZs | Private subnets, 3 AZs |
| Labels and taints | Applied to every node | Use taints for dedicated pools |
| Launch template | Custom disk, user data, security groups, IMDS options, encryption | Use for EBS encryption, metadata hop limit, extra disk |
| Node repair | `nodeRepairConfig` enabled | Turn on for production |
| Remote access | SSH key / SSM | Prefer SSM Session Manager over SSH keys |

Create via CLI:

```bash
aws eks create-nodegroup \
  --cluster-name my-eks \
  --nodegroup-name ng-spot-batch \
  --node-role arn:aws:iam::123456789012:role/eksNodeRole \
  --subnets subnet-0aaa1111 subnet-0bbb2222 subnet-0ccc3333 \
  --instance-types m5.large m5a.large m6i.large \
  --capacity-type SPOT \
  --scaling-config minSize=0,maxSize=20,desiredSize=0 \
  --labels workload=batch \
  --taints key=dedicated,value=batch,effect=NO_SCHEDULE \
  --ami-type AL2023_x86_64_STANDARD
```

Pods use a toleration and nodeSelector to land there:

```yaml
spec:
  nodeSelector:
    workload: batch
  tolerations:
    - key: dedicated
      operator: Equal
      value: batch
      effect: NoSchedule
```

### Updating nodes (the part you must not forget)

After the control plane upgrade, nodes keep the old version until you update them.

```bash
aws eks update-nodegroup-version --cluster-name my-eks --nodegroup-name ng-general
# optional: --kubernetes-version 1.37  (or --release-version for a specific AMI release)
aws eks describe-update --name my-eks --nodegroup-name ng-general --update-id <id>
```

Phases: scale up with new nodes, cordon and drain old nodes respecting **PodDisruptionBudgets**, terminate old nodes, scale down. If a PDB blocks eviction for too long, the update fails (unless forced). Typical fixes: relax an over-strict PDB (`maxUnavailable: 0` blocks all progress), ensure enough replicas, and fix pods that take too long to stop.

Note from the docs: node terminations caused by AZ rebalancing or reducing the desired size attempt eviction but do **not** respect PDBs, and the node is terminated after about 15 minutes regardless. Use an ASG lifecycle hook if you need longer.

### Spot in managed node groups

- Use **several instance types** (same vCPU and memory) to widen the Spot pool; EKS uses the `price-capacity-optimized` allocation strategy on newer versions and enables **Capacity Rebalancing**.
- EC2 gives a **two-minute interruption notice**. EKS drains on a best-effort basis; do not rely on the full two minutes. Use short termination grace periods (30 seconds or less) for Spot pods.
- Keep On-Demand node groups for system components, databases and StatefulSets; Spot for stateless, retryable work.
- Use the `eks.amazonaws.com/capacityType` label to steer pods.

### Self-managed nodes (when and how)

You create your own ASG with an EKS-optimized AMI (or your own), pass bootstrap settings in user data (`nodeadm` configuration for Amazon Linux 2023), and create an access entry of type `EC2_LINUX` for the node role. Choose this only for needs MNG cannot meet (very custom AMIs and bootstrap, special placement, unusual ASG features). You own AMI updates, draining and replacement. Nothing is "managed" about the upgrade, so write a runbook or automation.

### Fargate profiles

A **Fargate profile** says "pods in this namespace (optionally with these labels) run on Fargate":

```bash
# First create a pod execution role that trusts eks-fargate-pods.amazonaws.com and has the
# managed policy AmazonEKSFargatePodExecutionRolePolicy (Console: IAM > Roles; see the EKS docs).

aws eks create-fargate-profile \
  --cluster-name my-eks \
  --fargate-profile-name fp-apps \
  --pod-execution-role-arn arn:aws:iam::123456789012:role/eksFargatePodExecutionRole \
  --subnets subnet-0aaa1111 subnet-0bbb2222 \
  --selectors namespace=apps,labels={runOn=fargate}
```

(With `eksctl`: `eksctl create fargateprofile --cluster my-eks --name fp-apps --namespace apps`.)

How it works:

1. A mutating admission controller (running in the EKS control plane) sees a new pod that matches a profile.
2. It marks the pod to use the **Fargate scheduler**.
3. Fargate starts a microVM sized for the pod's resource **requests** (rounded **up** to the next valid Fargate size; limits are not used for sizing, so set requests carefully), pulls the image, and shows up as a node named like `fargate-ip-10-0-1-23.ec2.internal` (one node per pod).
4. The kubelet on that microVM runs the pod. Pod IP comes from a **private** subnet.

What you need to know (from the EKS docs, verified):

| Fact | Detail |
|---|---|
| One pod per microVM | Own kernel, CPU, memory, ENI; strong isolation |
| Private subnets only | Pods cannot run in public subnets; need NAT or endpoints for registry and AWS APIs |
| No DaemonSets | Use sidecar containers instead |
| No privileged containers; no `hostPort` or `hostNetwork` | Security design |
| No GPUs, no Arm, no Bottlerocket, no Windows | Linux x86 only |
| No Fargate Spot on EKS | (ECS has Fargate Spot; EKS does not) |
| No EBS volumes | EFS yes (static provisioning; dynamic provisioning not supported) |
| No IMDS for pods | Use IRSA or Pod Identity for credentials; hard-code Region and AZ info if needed |
| Load balancers | ALB/NLB with **IP target mode** only |
| Security groups per pod | Supported |
| Version updates | Fargate pods do not auto-upgrade with the control plane; restart them (rolling restart of the Deployment) to pick up the new kubelet version |
| Patching | EKS patches Fargate periodically and may evict pods; use PDBs |
| Jobs | Completed Job pods linger and keep billing unless you set `ttlSecondsAfterFinished` |
| CoreDNS | On a Fargate-only cluster you must patch CoreDNS to run on Fargate (eksctl does this for you) |

Fargate pod sizing: Fargate adds a small overhead and picks the smallest valid combination (from 0.25 vCPU / 0.5 GB up to 16 vCPU / 120 GB for pods; check the EKS Fargate pod configuration page for current figures) that fits your requests, so a pod that requests 1.1 vCPU runs in a 2 vCPU microVM and is billed for that.

### Choosing by workload

| Workload | Good fit |
|---|---|
| Steady web services, mixed workloads | MNG or Auto Mode, On-Demand + Savings Plans |
| Batch, CI runners, stream processors | Spot MNG (several instance types) or Auto Mode with Spot NodePool |
| System add-ons (CoreDNS, controllers) | On-Demand MNG or Auto Mode |
| Isolated small apps, untrusted jobs | Fargate profile |
| GPU/ML | MNG with GPU AMI, or Auto Mode GPU support |
| Needs DaemonSet agents (security, logging) | MNG, self-managed, or Auto Mode (DaemonSets supported) |

### Monitoring and operations

- Node health: `kubectl get nodes`, `kubectl describe node` (conditions: `MemoryPressure`, `DiskPressure`, `PIDPressure`, `Ready`).
- Node group health issues appear in `aws eks describe-nodegroup --query nodegroup.health` (for example `AccessDenied`, `InstanceLimitExceeded`, `NodeCreationFailure`).
- Metrics: Container Insights, Prometheus node exporter, `kubectl top nodes` (metrics-server).
- Turn on **node auto repair** to replace nodes that stay unhealthy.
- Alarm on pending pods and on nodes `NotReady`.

### Pricing basics

- **Managed node groups:** no extra fee; you pay EC2, EBS, data transfer and the control plane ($0.10 per hour per cluster in standard support).
- **Self-managed:** same.
- **Fargate:** per pod, per second, for vCPU and memory (plus storage above the included amount) from image pull start; one-minute minimum. See [062 ECS on Fargate](../062-ecs-on-fargate/README.md) for the rate structure; the EKS Fargate page links to the same pricing.
- **Auto Mode:** EC2 cost plus an Auto Mode management fee per instance-second that depends on instance type.
- **Savings Plans and Spot** apply as with EC2.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Node group `CREATE_FAILED`: `NodeCreationFailure: Instances failed to join the kubernetes cluster` | Node role missing policies, no network route to API server or registry, wrong subnet type, endpoint settings | Verify node role policies, route to NAT or VPC endpoints, security group allows node-to-control-plane |
| `InstanceLimitExceeded` | EC2 vCPU quota in the Region | Request quota or pick a different instance family |
| Nodes `NotReady` | CNI or kubelet issue, resource exhaustion, deleted access entry for node role | `kubectl describe node`, check VPC CNI pod logs, restore access entry |
| Pods stuck `Pending`: `Too many pods` | Max pods per node reached (IP limits) | Larger instance types, prefix delegation, more nodes |
| Pods stuck `Pending`: no Fargate | Pod does not match a profile (namespace or labels) | Fix profile selectors, then delete and recreate the pod |
| Update fails: `PodEvictionFailure` | A PDB or stuck pod blocks drain | Adjust PDB, fix the pod, or use force update with care |
| Spot pods killed abruptly | Interruption | Expected; design for it; shorter grace periods |
| Fargate pod `Pending` with image pull errors | Private subnet without NAT or endpoints | Add NAT or endpoints (ECR API, ECR DKR, S3) |
| EBS PVC cannot bind on Fargate | EBS is unsupported on Fargate | Use EFS or run the pod on EC2 nodes |

---

## 🔴 Level 3 - Architect: designing with it

### Compute strategy decision

```mermaid
flowchart TD
  Q1{Want AWS to manage nodes and core add-ons?} -->|Yes| AM[EKS Auto Mode]
  Q1 -->|No| Q2{Need custom AMI or heavy node tuning?}
  Q2 -->|Yes| SM[Self-managed or MNG with custom AMI]
  Q2 -->|No| MNG[Managed node groups plus Karpenter or Cluster Autoscaler]
  AM --> FGQ{Some pods need hard isolation and no node?}
  MNG --> FGQ
  FGQ -->|Yes| FG[Add a Fargate profile for those namespaces]
```

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Managed node groups** | No fee, predictable, familiar, full EC2 control (instance types, launch template), auto drain on update | You own node version upgrades, AMI rollouts, add-ons, capacity planning (autoscaler needed) | Platform team wants control, special instance needs |
| **Self-managed nodes** | Total control | Most operational work, easy to drift | Rare special bootstrap or OS needs |
| **Fargate profiles** | No nodes, per-pod isolation, per-second billing | Many feature limits (no DaemonSets, EBS, GPU, Arm, Spot), higher per-unit cost, slower pod start, one pod per VM overhead | Small isolated workloads, strong isolation, low ops |
| **Auto Mode** | Least ops, patching, automatic right-sizing and consolidation, secure immutable nodes | Management fee, no SSH/SSM on nodes, limited OS-level customization, 21-day node churn requires well-behaved PDBs | Default for new clusters |
| **Karpenter on MNG/self-managed** (see [068](../068-eks-autoscaling-and-karpenter/README.md)) | Flexible, fast, cost-efficient scheduling | You operate Karpenter | Need Karpenter flexibility with custom AMIs |
| **Hybrid Nodes** | Use on-premises hardware with EKS | Network and node lifecycle are yours | Data gravity, edge, regulatory |

### Node pool design patterns

1. **System pool:** small On-Demand MNG (or Auto Mode system NodePool) with tainted nodes for CoreDNS, ingress controllers, and observability. Never put these on Spot.
2. **General pool:** mixed instance types (and architectures: x86 and Graviton) for typical stateless services.
3. **Spot pool:** wide instance diversification, tolerations required; separate from the general pool via taint.
4. **Specialized pools:** GPU, high memory, local NVMe; tainted so only matching pods land there.
5. **Per-AZ pools for stateful apps** using EBS (EBS volumes are AZ-bound; Cluster Autoscaler needs per-AZ node groups with `--balance-similar-node-groups`). Karpenter and Auto Mode handle AZ-aware volume topology natively.
6. **Dedicated nodes for sensitive tenants** (taints, node affinity) or separate clusters for hard boundaries.

### Instance choice

- **Right-size nodes:** very small nodes waste capacity to system reservations and hit pod-per-node limits; very large nodes increase blast radius when one fails and make updates slower. Mid-size (for example 4 to 16 vCPU) nodes are a common compromise.
- **Graviton (Arm):** often 20 percent or more cheaper for similar performance; needs multi-arch images (see [059](../059-container-fundamentals/README.md)). Fargate on EKS does not support Arm.
- **Burstable (`t3`/`t4g`) types:** fine for labs and light workloads; credit exhaustion causes throttling under sustained load.
- **Local storage and networking:** instance families with NVMe or higher bandwidth for data-heavy workloads.
- **EBS-optimized and ENI limits** define pods per node and network throughput.

### Upgrade and patch strategy

| Method | Description | Risk | Notes |
|---|---|---|---|
| In-place rolling (MNG update) | Replace nodes gradually | Medium: depends on PDBs, readiness | Default; tune `maxUnavailable` |
| **Blue/green node groups** | Create a new group on the new AMI/version, cordon and drain old, delete old | Lower: instant rollback by uncordoning | Needs double capacity briefly |
| Auto Mode | AWS rolls nodes within 21 days respecting PDBs and NodePool disruption budgets | Low if PDBs are well designed | Set budgets so voluntary disruption cannot take down a service |
| Fargate | Restart pods to pick up new kubelet | Low | Use rolling restart of deployments |

Practices: keep nodes within one minor version of the control plane, upgrade add-ons between control plane and nodes, test with a canary node group, use PDBs `minAvailable`/`maxUnavailable` sensibly (not zero), spread replicas across AZs and nodes, and maintain headroom.

### Security

- **Node IAM role** is for the node's own jobs (join, pull images, CNI where applicable). **Do not** give it application permissions; use [Pod Identity or IRSA](../067-eks-security-irsa-and-pod-identity/README.md). Block pod access to node credentials by setting the IMDSv2 **hop limit to 1** in the launch template (so pods in their own network namespace cannot reach IMDS), unless a pod truly needs it.
- **Hardening:** Bottlerocket (immutable root filesystem, SELinux, no shell by default) or Auto Mode's locked-down nodes; SSM Session Manager instead of SSH; patch cadence through AMI releases.
- **Encryption:** EBS encryption on node volumes via launch template or account-level default encryption.
- **Network:** private subnets; node security group minimal; cluster security group managed by EKS.
- **Isolation:** Fargate gives per-pod VM isolation. On shared nodes use Pod Security Admission, seccomp, non-root, and NetworkPolicies; for strongest tenant isolation use separate nodes, clusters or accounts.
- **Fargate pod execution role:** only what is needed to pull images and write logs.

### HA and DR

- Spread node groups across **3 AZs** (the ASG spans subnets you pass; each MNG spans every subnet given).
- Use `topologySpreadConstraints` so pods spread by zone, and PDBs to protect availability during drains.
- Plan **capacity headroom** for an AZ loss: with 3 AZs and N pods, survivors must absorb N/3 more each (so run about 50 percent headroom per AZ if you want to tolerate a full AZ loss without waiting for scale-up, or rely on fast autoscaling and accept brief degradation).
- Instance quotas and Spot availability can fail during regional events; diversify instance types and keep a small On-Demand base.
- Fargate removes node failure handling from your plate, but AZ-level capacity problems still require multiple subnets in several AZs.

### Quotas and limits to check

- **EC2 vCPU quotas** per Region and family (On-Demand and Spot): the most common cause of failed node creation.
- **EKS quotas:** managed node groups per cluster, nodes per managed node group, Fargate profiles per cluster, selectors per profile. Check Service Quotas and the EKS docs because defaults are periodically raised.
- **Pods per node:** instance type dependent (ENI and IP limits) unless you use prefix delegation.
- **Subnet IP space** for pods and nodes.
- **ASG and launch template** limits.
- **Fargate:** pod sizes up to the documented maximum; Fargate profile subnets must be private.

### Cost levers

1. **Right-size requests.** The biggest lever: nodes are bought to satisfy requests, not usage.
2. **Spot** for stateless work (typically a large discount versus On-Demand; varies).
3. **Graviton** nodes.
4. **Savings Plans** (Compute) for baseline; Reserved Instances for stable families.
5. **Consolidation** (Karpenter or Auto Mode) to remove underused nodes.
6. **Scale to zero** non-prod node groups at night (scheduled scaling) or delete dev clusters.
7. **Avoid cross-AZ chatter** with topology-aware routing.
8. **Fargate only where its benefits outweigh a higher per-unit price** (isolation, no ops).
9. **Cleanup of completed Fargate Jobs** with TTL.

### When NOT to use each

- **Fargate on EKS:** you need DaemonSets, EBS, GPUs, Arm or Spot, large steady fleets where EC2 is cheaper, or fast pod start.
- **Managed node groups:** you want zero node management (use Auto Mode) or need Karpenter-style just-in-time provisioning (use Karpenter or Auto Mode).
- **Self-managed:** almost always avoid.
- **Auto Mode:** you need SSH access to nodes, custom kernel modules, or a bespoke AMI.

### Alternatives and equivalents

| | AWS | Google Cloud | Azure |
|---|---|---|---|
| Managed node pools | EKS managed node groups | GKE node pools | AKS node pools |
| Fully managed nodes | EKS Auto Mode | GKE Autopilot | AKS Automatic |
| Serverless pods | EKS on Fargate | GKE Autopilot | AKS virtual nodes (ACI) |
| Spot | Spot node groups | Spot VMs node pools | Spot node pools |

### Anti-patterns

1. **Forgetting to upgrade nodes** after the control plane.
2. **PDB with `maxUnavailable: 0` or `minAvailable` equal to replicas**, blocking every drain.
3. **Spot-only cluster** including CoreDNS and controllers.
4. **One huge node group in one AZ.**
5. **No requests on pods**, leading to overcommitted or underused nodes.
6. **Using the node role for app permissions.**
7. **Fargate for everything** and then discovering DaemonSet or EBS needs.
8. **Tiny instances** (hitting pods-per-node limits) or **monster instances** (huge blast radius).
9. **SSH keys on nodes** instead of SSM, and manual node changes (they vanish on replacement).
10. **Custom AMI sprawl** without a pipeline.

---

## 🌍 Real-world example

**Story:** An e-commerce company runs a cluster with three node pools and a Fargate namespace for a third-party report generator they do not fully trust.

```mermaid
flowchart TB
  subgraph Cluster[EKS cluster us-east-1]
    SYS[System MNG On-Demand 3 x m6i.large tainted]
    GEN[General MNG On-Demand and Spot-mix via Karpenter or MNG]
    BAT[Batch MNG Spot 6 instance types scale 0 to 50]
    FGN[Fargate profile namespace reports]
  end
  ALB[ALB] --> GEN
  Q[SQS jobs] --> BAT
  Reports[Third-party report pods] --> FGN
```

**Numbers and reasoning:**

- **System pool:** 3 nodes across 3 AZs (about $0.096 per hour each for an `m6i.large`-class On-Demand node, check pricing page), tainted so only add-ons, ingress, and monitoring run there; never evicted by Spot.
- **General pool:** 6 to 20 nodes of `m6i.xlarge` and `m7g.xlarge` (Graviton), scaling on pending pods. About 55 percent of baseline covered by a 1-year Compute Savings Plan.
- **Batch pool:** Spot only, 6 instance types of about 4 vCPU / 16 GB, scales from 0 to 50 nodes for nightly jobs of about 3 hours. Spot discount made this pool roughly 60 to 70 percent cheaper than On-Demand (verify the current Spot price in the console); jobs checkpoint every 5 minutes so an interruption loses little.
- **Fargate namespace `reports`:** only about 4 pods at a time, each 1 vCPU / 4 GB, running about 2 hours a day. At Fargate rates (roughly $0.04 per vCPU-hour and $0.0045 per GB-hour), a pod-hour costs about $0.06, so the daily cost is about $0.50, which is less than keeping a spare EC2 node warm and gives each untrusted job its own kernel boundary.
- **Upgrades:** quarterly. Control plane first, add-ons, then **blue/green node groups**: create the new MNG on the new version, cordon old nodes, drain gradually, delete old. A drain that took 45 minutes the first time was cut to 12 minutes after fixing two PDBs set to `maxUnavailable: 0` and adding `preStop` hooks that finish in-flight requests.
- **Result:** the platform team spends about half a day per quarter on node operations; the remaining incident source was one Spot interruption wave which only affected the batch pool, as designed.

---

## 🧹 Clean up

Node groups and clusters bill by the hour. Delete workloads that create load balancers first, then node groups, then the cluster:

```bash
kubectl get svc,ingress -A                                      # delete any LoadBalancer services or ingresses
aws eks delete-nodegroup --cluster-name my-eks --nodegroup-name ng-general
aws eks wait nodegroup-deleted --cluster-name my-eks --nodegroup-name ng-general
aws eks delete-fargate-profile --cluster-name my-eks --fargate-profile-name fp-apps   # if created
eksctl delete cluster --name my-eks --region us-east-1          # removes the cluster and eksctl-created VPC/node groups
```

If you created the cluster with the console: delete the cluster after the node groups and Fargate profiles, then the node and Fargate pod execution IAM roles you made for the lab, and any NAT gateway or VPC endpoints. Check EC2 for leftover instances, volumes and load balancers.

---

## ⚠️ Common mistakes

1. Upgrading the control plane and forgetting node groups and Fargate pods.
2. Too-strict PodDisruptionBudgets that make updates hang.
3. Putting system add-ons on Spot nodes.
4. Choosing tiny instances and hitting the pods-per-node limit.
5. Giving pods permissions through the node role.
6. Expecting DaemonSets, EBS, GPUs or Arm on Fargate.
7. Pods not matching a Fargate profile (they stay `Pending` on EC2 or nowhere).
8. Not setting resource requests (Fargate sizes by requests; scheduler by requests).
9. Single-AZ node groups for stateful apps with no plan for AZ loss.
10. Leaving completed Job pods on Fargate running up charges.

---

## ✅ Check yourself

**Beginner**

1. What does a managed node group create in your account?
2. Name two things Fargate on EKS does not support.
3. Why must you update nodes after upgrading the control plane?

<details><summary>Answers</summary>

1. An EC2 Auto Scaling group (via a launch template) whose instances join the cluster, with EKS automating join, drain-on-update and optional auto repair.
2. Any two of: DaemonSets, privileged containers, hostNetwork/hostPort, GPUs, EBS volumes, Arm, Spot, public subnets.
3. Nodes are your EC2 instances and keep the old kubelet version until replaced; EKS does not upgrade them automatically.
</details>

**Architect**

4. How would you design node pools for a cluster with web services, nightly batch, and a stateful workload that uses EBS?
5. A node group update has been stuck for an hour. Diagnose.

<details><summary>Answers</summary>

4. System On-Demand pool; general On-Demand/Graviton pool with Savings Plans; tainted Spot pool for batch with diversified instance types; per-AZ node groups (or Karpenter/Auto Mode with topology awareness) for EBS-backed stateful pods; topology spread and PDBs; enough headroom for AZ loss.
5. Check `describe-update` errors and events; look for PodDisruptionBudget eviction failures, pods with long termination grace periods, pods without controllers, quota or capacity errors launching new nodes, and node role/access entry problems. Fix the PDB or pod, then retry or roll with a blue/green group.
</details>

---

## 🎤 Interview questions

1. **Managed node group versus self-managed?**
   <details><summary>Answer</summary>MNG automates ASG creation, join, drain-on-update and repair, with no extra fee. Self-managed gives full control of AMI and bootstrap but you own lifecycle and upgrades.</details>
2. **How does Fargate decide which pods it runs?**
   <details><summary>Answer</summary>Fargate profile selectors (namespace and optional labels). A mutating admission controller routes matching pods to the Fargate scheduler; each pod gets its own microVM sized from its requests.</details>
3. **How do you use Spot safely with EKS?**
   <details><summary>Answer</summary>Spot-only node groups with many instance types, labels and taints to isolate tolerant workloads, short termination grace periods, retryable or checkpointing workloads, On-Demand for system pods and stateful sets.</details>
4. **What blocks a node drain?**
   <details><summary>Answer</summary>Overly strict PodDisruptionBudgets, pods with no controller, long termination grace periods, or pods that cannot be rescheduled elsewhere because of capacity, affinity or volume zone constraints.</details>
5. **When would you pick Auto Mode over managed node groups?**
   <details><summary>Answer</summary>When you want AWS to manage nodes and core add-ons, with automatic patching and consolidation; accept a management fee and no node SSH. Pick MNG for custom AMIs, deep node tuning or when you want to avoid the fee.</details>
6. **How do pods on a node get AWS credentials safely?**
   <details><summary>Answer</summary>With Pod Identity or IRSA per service account, not the node role; restrict IMDS access from pods (hop limit 1). Fargate pods have no IMDS at all.</details>

---

## 📚 Official docs

- [Managed node groups](https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html)
- [AWS Fargate for EKS](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html)
- [EKS Auto Mode](https://docs.aws.amazon.com/eks/latest/userguide/automode.html)
- [Amazon EKS pricing](https://aws.amazon.com/eks/pricing/)

---

## 🔗 Related topics

- Previous: [063 EKS overview and architecture](../063-eks-overview-and-architecture/README.md)
- Next: [065 EKS networking and ingress](../065-eks-networking-and-ingress/README.md)
- Related: [062 ECS on Fargate](../062-ecs-on-fargate/README.md), [068 EKS autoscaling and Karpenter](../068-eks-autoscaling-and-karpenter/README.md), [067 EKS security: IRSA and Pod Identity](../067-eks-security-irsa-and-pod-identity/README.md), [066 EKS storage](../066-eks-storage/README.md)
