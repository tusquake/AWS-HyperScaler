# 063. EKS Overview and Architecture

> EKS (Elastic Kubernetes Service) is AWS's managed Kubernetes. AWS runs the Kubernetes brain (control plane) for you, and you bring the worker machines and your apps.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~90 min | **Cost to practice:** roughly $1-$3 for a 2-3 hour lab (control plane $0.10 per hour plus small worker nodes); delete the cluster the same day

---

## 🧠 In plain English (real-world analogy)

Think of an **airport**. The **control tower** decides which plane lands where, watches every runway, and keeps a log of everything. The **runways and planes** do the actual flying.

In Kubernetes, the control tower is the **control plane** and the planes are **worker nodes** carrying your **pods** (containers). With EKS, AWS runs the control tower in its own account, across three Availability Zones, and promises it stays up. You run (or let AWS run) the runways and planes.

| Airport analogy | Kubernetes / EKS term |
|---|---|
| Control tower | **Control plane** (API server, etcd, scheduler, controllers) |
| Flight log database | **etcd** (cluster state store) |
| Air traffic controller reading requests | **API server** |
| Assigning a plane to a runway | **Scheduler** |
| A plane | **Node** (an EC2 instance, or a Fargate microVM) |
| One flight with passengers | **Pod** (one or more containers) |
| Airline ground crew on each plane | **kubelet** (agent on each node) |
| Flight plan ("3 planes always on this route") | **Deployment** and **ReplicaSet** |
| Security badge checks at the gate | **IAM + Kubernetes RBAC** |

> 💡 **Where the analogy breaks:** an airport tower never changes between airlines, but Kubernetes is **extensible** (CRDs, operators, add-ons), so two clusters can feel very different. And, unlike a tower, your own controllers and tools often run **inside** the cluster you are controlling.

---

## 🤔 Why does this exist?

- **Kubernetes is the industry standard** for running containers at scale, with a huge ecosystem (Helm, Argo CD, operators, service meshes). Many companies want it for skills and portability.
- **Running the control plane yourself is hard.** etcd backups, API server HA, certificate rotation, upgrades: one mistake can take the whole cluster down. EKS does it for you.
- **Deep AWS integration** with IAM, VPC networking, ELB, EBS and EFS, CloudWatch, KMS.
- **Conformance.** EKS is certified Kubernetes conformant, so standard tools and manifests work.
- **Hybrid options.** The same API can manage cloud nodes, on-premises nodes (Hybrid Nodes), and Outposts.

---

## ⚡ In one minute

- An EKS cluster = **managed control plane** (AWS account, runs across 3 AZs, you cannot see the servers) + **data plane** (your nodes and pods).
- Control plane cost: **$0.10 per cluster-hour** in standard support (about $73 a month); **$0.60 per hour** for versions in extended support. Larger **provisioned control plane** tiers cost more per hour (check the pricing page).
- Compute options (the data plane): **EKS Auto Mode** (AWS manages nodes and core add-ons), **managed node groups** (EC2 you size, AWS automates lifecycle), **self-managed nodes**, **Fargate** (serverless pods), **Hybrid Nodes** (your own hardware).
- Every Kubernetes minor version gets **14 months of standard support** plus **12 months of extended support**; as of this writing versions 1.35 to 1.37 are in standard support. You must upgrade regularly.
- Identity: **IAM** decides who can reach the cluster (via **access entries**); **Kubernetes RBAC** decides what they can do inside. Pods get AWS permissions through **EKS Pod Identity** or **IRSA** (see [067 EKS security](../067-eks-security-irsa-and-pod-identity/README.md)).
- Pods get **real VPC IP addresses** (VPC CNI), so they are first-class citizens in your network.
- Tools you use: `kubectl` (talk to Kubernetes), `eksctl` or Terraform or CloudFormation (create clusters), `aws eks` (AWS API).

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Cluster** | A Kubernetes control plane plus its nodes |
| **Control plane** | The managed brain: API server, etcd, scheduler, controller manager |
| **API server** | The front door; every `kubectl` command and every controller talks to it |
| **etcd** | The database holding all cluster state |
| **Node** | A machine (EC2 instance or Fargate microVM) that runs pods |
| **Pod** | The smallest deployable unit: one or more containers sharing network and storage |
| **Deployment** | Declares "run N copies of this pod and roll updates safely" |
| **Service** | A stable address (and load balancing) in front of a set of pods |
| **Namespace** | A virtual partition inside a cluster |
| **kubelet** | Agent on each node that runs the pods assigned to it |
| **kube-proxy** | Node component that implements Service networking rules |
| **CoreDNS** | In-cluster DNS (lets pods find services by name) |
| **VPC CNI** | AWS plugin that gives each pod a VPC IP address |
| **Add-on** | AWS-managed install of core components (VPC CNI, CoreDNS, kube-proxy, EBS CSI driver, Pod Identity Agent) |
| **Access entry** | EKS API object that maps an IAM principal to Kubernetes permissions |
| **RBAC** | Role-based access control inside Kubernetes |
| **Manifest** | A YAML file declaring Kubernetes objects |
| **kubeconfig** | File with cluster addresses and credentials used by `kubectl` |
| **Auto Mode** | EKS feature where AWS also manages nodes, networking, load balancing and storage plumbing |
| **Karpenter** | Node autoscaler (Auto Mode uses it under the hood) |

---

## 🟢 Level 1 - Beginner: the basics

### The big picture

```mermaid
flowchart TB
  subgraph AWSACCT[AWS-managed account]
    CP[Control plane API server etcd scheduler across 3 AZs]
  end
  subgraph YOURVPC[Your VPC]
    subgraph N1[Node in AZ a]
      P1[Pod]
      P2[Pod]
    end
    subgraph N2[Node in AZ b]
      P3[Pod]
    end
    ENI[Cross-account ENIs in your subnets]
  end
  USER[kubectl and CI] -->|HTTPS| CP
  CP --- ENI
  ENI --- N1
  ENI --- N2
```

### How it works under the hood

**The control plane (AWS side).** AWS runs at least two API server instances and three etcd instances across three Availability Zones in an AWS-owned account. A load balancer fronts the API server. AWS monitors, scales, patches, and backs up etcd. You cannot SSH there, and you do not pay per component, only per cluster-hour.

**Connection to your VPC.** EKS creates **cross-account elastic network interfaces (ENIs)** in subnets you specify. Through these, the control plane talks to your nodes (for example for `kubectl logs` and `exec`), and nodes talk to the API server. This is why you pass **at least two subnets in different AZs** when creating a cluster.

**The data plane (your side).** Each node runs:

- **kubelet:** watches the API server for pods assigned to this node and makes them run via the container runtime (containerd).
- **kube-proxy:** programs networking rules so Services reach pods.
- **VPC CNI plugin:** gives each pod an IP from your VPC subnet by attaching extra IPs (secondary IPs or prefixes) to the node's ENIs.

**A request, step by step** (you run `kubectl apply -f deployment.yaml` with 3 replicas):

1. `kubectl` sends the YAML to the **API server** (HTTPS). Authentication: your IAM identity (via a token from `aws eks get-token`). Authorization: Kubernetes RBAC via your access entry.
2. The API server validates and stores the Deployment in **etcd**.
3. The **Deployment controller** sees a new Deployment and creates a ReplicaSet; the ReplicaSet controller creates 3 pod objects (still unassigned).
4. The **scheduler** picks a node for each pod (enough CPU and memory, spreading rules).
5. The **kubelet** on each chosen node sees its new pod, pulls the image (from [ECR](../060-ecr/README.md)), asks the CNI for an IP, and starts the containers.
6. Controllers keep comparing desired state (3) to actual state and fix differences forever. This is the same reconciliation idea as in [ECS](../061-ecs-overview/README.md), but every piece is a separate, replaceable controller.

**Why this design?** Kubernetes is built as many small controllers, each watching the API and reacting. That is why you can add your own (operators). AWS only needs to run the API and etcd reliably, and everything else is built on top.

### Compute options at a glance

| Option | Who manages nodes | Best for |
|---|---|---|
| **EKS Auto Mode** | AWS (EC2 managed instances running Bottlerocket variants; Karpenter-style scaling; load balancing, EBS storage and pod networking built in) | Teams that want Kubernetes without node operations |
| **Managed node groups** | You choose instance types, AWS automates provisioning and graceful updates via Auto Scaling groups | Familiar default, control over instance choices |
| **Self-managed nodes** | You (own AMI, own ASG) | Custom OS, special needs |
| **Fargate** | AWS (one pod per microVM) | Simple, isolated pods; no node management |
| **Hybrid Nodes** | You (on-premises hardware) with the cloud control plane | Hybrid and edge |

Details are in [064 EKS node groups and Fargate](../064-eks-node-groups-and-fargate/README.md).

### First hands-on (small lab; us-east-1; roughly $1-$3 for a few hours)

You need: AWS CLI configured, `kubectl`, and `eksctl` (the official CLI for EKS maintained with AWS). The simplest safe path is an **Auto Mode** cluster, because it needs no node group planning.

> Check the current `eksctl` docs for Auto Mode flags before running; if your version does not support them, use the Console path.

**Console steps**

1. Open the **EKS console**, Region **N. Virginia**, then **Create cluster**.
2. Choose **Quick configuration (with EKS Auto Mode)**. Name it `my-eks`. Choose the latest Kubernetes version offered. Create the **cluster IAM role** and **node IAM role** if prompted (the console links to the IAM page; use the suggested managed policies).
3. Wait about 10-15 minutes until status is **Active**.

**CLI steps**

```bash
# 1. Create the cluster (Auto Mode, default VPC created for you)
eksctl create cluster --name my-eks --region us-east-1 --enable-auto-mode

# 2. Point kubectl at it (eksctl normally does this; this is the AWS CLI way)
aws eks update-kubeconfig --name my-eks --region us-east-1

# 3. Look around
kubectl get nodes
kubectl get pods -A
kubectl cluster-info
```

Then deploy something:

```bash
kubectl create deployment hello --image=public.ecr.aws/nginx/nginx:stable --replicas=2
kubectl get pods -o wide
kubectl expose deployment hello --port=80 --type=ClusterIP
kubectl port-forward deployment/hello 8080:80      # then browse http://localhost:8080
```

✅ **You should see:** after the first deployment, Auto Mode creates a node for you (this can take a minute or two because there were no nodes yet), then `kubectl get pods` shows 2 `Running` pods. `kubectl get nodes` lists the node. The port-forward shows the nginx page on your laptop.

**What just happened?** `eksctl` called the EKS API (through CloudFormation) to create a VPC, subnets and the control plane. Your `kubectl` token came from your IAM identity. When pods had nowhere to run, Auto Mode launched an EC2 managed instance sized for them, joined it to the cluster, and the scheduler placed the pods there.

---

## 🟡 Level 2 - Practitioner: using it for real

### Standard EKS versus EKS Auto Mode

| Area | Standard EKS (managed node groups) | EKS Auto Mode |
|---|---|---|
| Node provisioning | You define node groups (instance types, min/max) | Automatic, workload-driven |
| Node OS and patching | You pick AMI types and roll updates | Managed, immutable, 21-day maximum node lifetime |
| Core add-ons | You install and upgrade VPC CNI, CoreDNS, kube-proxy, EBS CSI, load balancer controller, autoscaler | Built-in as core components |
| SSH / SSM to nodes | Possible | Not possible |
| Custom tuning | Full | Through NodePools and NodeClasses |
| Cost | EC2 cost only | EC2 cost plus a per-instance management fee (billed per second) |

Auto Mode is the recommended starting point for new teams; standard mode remains right when you need custom AMIs, node-level agents, or full tuning control. Both are conformant Kubernetes.

### Authentication and access: access entries

How a person or CI gets into a cluster:

1. They authenticate to AWS (IAM Identity Center for people, OIDC role for CI).
2. `aws eks get-token` produces a short-lived token; `kubectl` sends it.
3. EKS maps the IAM principal to a Kubernetes identity using an **access entry**, which can attach AWS-managed **access policies** (such as `AmazonEKSClusterAdminPolicy`, `AmazonEKSAdminPolicy`, `AmazonEKSEditPolicy`, `AmazonEKSViewPolicy`) scoped to the cluster or to namespaces, or map to Kubernetes groups used in your own RBAC.

```bash
aws eks create-access-entry --cluster-name my-eks \
  --principal-arn arn:aws:iam::123456789012:role/platform-admins \
  --type STANDARD

aws eks associate-access-policy --cluster-name my-eks \
  --principal-arn arn:aws:iam::123456789012:role/platform-admins \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy \
  --access-scope type=cluster
```

The cluster **authentication mode** should be `API` or `API_AND_CONFIG_MAP`. The older **`aws-auth` ConfigMap** approach is the legacy way; prefer access entries because they are auditable through the AWS API, not an error-prone YAML edit inside the cluster. The IAM principal that **creates** the cluster is added as admin by default (unless you turn that off), so record who that is.

### Add-ons

EKS add-ons are AWS-managed versions of cluster software, installed and upgraded through the EKS API:

| Add-on | What it does |
|---|---|
| `vpc-cni` | Pod networking with VPC IPs |
| `coredns` | In-cluster DNS |
| `kube-proxy` | Service networking rules on nodes |
| `aws-ebs-csi-driver` | EBS volumes for persistent volumes (see [066 EKS storage](../066-eks-storage/README.md)) |
| `eks-pod-identity-agent` | Delivers AWS credentials to pods (see [067](../067-eks-security-irsa-and-pod-identity/README.md)) |
| `amazon-cloudwatch-observability` | Container Insights and logging agents |
| Others (metrics-server, GuardDuty agent, ADOT) | Observability and security |

```bash
aws eks list-addons --cluster-name my-eks
aws eks describe-addon-versions --addon-name coredns --kubernetes-version 1.37 \
  --query 'addons[0].addonVersions[0].addonVersion'
aws eks create-addon --cluster-name my-eks --addon-name metrics-server
```

(On Auto Mode clusters, many of these are built in, so you do not install them separately.)

### Kubernetes version lifecycle (verified from the EKS docs)

- A new Kubernetes minor version is released upstream about every four months.
- On EKS, each minor version has **14 months of standard support** after its EKS release, then **12 months of extended support** (26 months in total), at an extra per-hour cost.
- **Extended support is on by default** for clusters; you can switch the cluster upgrade policy to `STANDARD` to avoid the surcharge (the cluster is then auto-upgraded at the end of standard support).
- At the end of extended support, the control plane is **automatically upgraded** (nodes are not, except Auto Mode nodes).
- At the time of writing (December 2026) the docs list 1.35, 1.36 and 1.37 as standard support, and 1.32 to 1.34 as extended support. Run `aws eks describe-cluster-versions` to see live dates.
- In-place control plane upgrades can be **rolled back within 7 days** under the documented conditions.

**Upgrade order:** control plane first (one minor version at a time), then add-ons, then nodes (managed node group update, new Auto Mode node generation, Fargate pod restart). Nodes may be up to three minor versions behind the control plane per Kubernetes' skew policy, but do not stay there. Use `kubectl get --raw /metrics`, the EKS **upgrade insights**, and the **Kubernetes deprecation checks** before upgrading to catch APIs that were removed.

### Control plane endpoint access

| Setting | Meaning | Use |
|---|---|---|
| Public (default) | API reachable from the internet, still authenticated; can limit to CIDR ranges | Simple, small teams (restrict CIDRs) |
| Public and private | Nodes reach the API privately; humans from allowed CIDRs | Common balance |
| Private only | Only inside the VPC (VPN, Direct Connect, bastion, CI inside VPC) | Regulated environments |

### Logging and monitoring

- **Control plane logs** (API, audit, authenticator, controller manager, scheduler) can be sent to CloudWatch Logs per cluster. Turn on at least **audit** and **authenticator** in production.
- **Container Insights** and the CloudWatch observability add-on for metrics and pod logs; or Amazon Managed Service for Prometheus and Grafana for Kubernetes-native monitoring.
- **Kubernetes events:** `kubectl get events -A --sort-by=.lastTimestamp`.
- **GuardDuty EKS protection** for audit-log and runtime threat detection.

```bash
aws eks update-cluster-config --name my-eks \
  --logging '{"clusterLogging":[{"types":["api","audit","authenticator"],"enabled":true}]}'
```

### Pricing model basics

- **Control plane:** $0.10 per cluster per hour in standard support; $0.60 per hour in extended support (the page lists $0.10 plus a $0.50 surcharge). Optional **provisioned control plane** tiers (XL to 8XL) add an hourly price per cluster for higher API throughput and capacity.
- **Nodes:** EC2 prices for managed or self-managed nodes; **Auto Mode** adds a management fee on top of EC2 instance cost (billed per second with a one-minute minimum; depends on instance type); **Fargate** is billed for vCPU and memory per second; **Hybrid Nodes** are billed per vCPU-hour in tiers.
- **Other:** load balancers, NAT gateways, EBS volumes, data transfer (cross-AZ pod traffic costs money), CloudWatch logs and metrics, public IPv4 addresses.
- There is **no free tier** for the EKS control plane, so delete lab clusters promptly.

### Everyday `kubectl` you should know

```bash
kubectl get pods -n kube-system            # system pods
kubectl describe pod <name>                # events and reasons for failures
kubectl logs <pod> [-c container] [-f]     # container logs
kubectl exec -it <pod> -- sh               # shell in a pod
kubectl get events --sort-by=.lastTimestamp
kubectl rollout status deployment/hello
kubectl rollout undo deployment/hello
kubectl top nodes                          # needs metrics-server
```

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `error: You must be logged in to the server (Unauthorized)` | No IAM credentials, wrong profile, or no access entry for your principal | Check `aws sts get-caller-identity`, `update-kubeconfig`, and create the access entry |
| `Unable to connect to the server: dial tcp ... i/o timeout` | Private-only endpoint, or your IP not in the allowed CIDRs | Use VPN or bastion; adjust endpoint access |
| Pods `Pending` with `0/N nodes are available: Insufficient cpu` | No capacity | Add nodes or let autoscaling run; reduce requests |
| Pods `Pending` with `0 nodes available` on a new cluster | No nodes exist yet | Create a node group, enable Auto Mode, or wait for scaling |
| Pod `ImagePullBackOff` | Wrong image or no permission/network to registry | `kubectl describe pod`; see [060 ECR](../060-ecr/README.md) |
| Pod `CrashLoopBackOff` | App exits repeatedly | `kubectl logs --previous` |
| Nodes `NotReady` | kubelet cannot reach API server, CNI problem, disk or memory pressure | Check node events and security groups; VPC CNI logs |
| Node group creation fails with `Instances failed to join the kubernetes cluster` | Node role/AMI/network issue (no route to API server or registry) | Check node IAM role, subnets, and endpoint access |
| Add-on shows `Degraded` | Missing IAM permissions or version mismatch | `aws eks describe-addon` issues list; fix role or version |
| Pod IP exhaustion (`failed to assign an IP address to container`) | Subnet or ENI limits | Larger subnets, prefix delegation, custom networking (see [065](../065-eks-networking-and-ingress/README.md)) |

---

## 🔴 Level 3 - Architect: designing with it

### Reference architecture

```mermaid
flowchart TB
  subgraph Org[AWS Organization]
    subgraph Platform[Platform account]
      ECR[(ECR)]
      CI[CI pipeline]
    end
    subgraph Prod[Prod account]
      subgraph VPC[VPC three AZs]
        subgraph PUB[Public subnets]
          ALB[ALB or NLB]
        end
        subgraph PRIV[Private subnets]
          NODES[Auto Mode nodes or managed node groups]
          PODS[App pods]
        end
        subgraph DB[Isolated subnets]
          AUR[(Aurora)]
        end
      end
      EKSCP[EKS control plane AWS-managed]
    end
  end
  CI --> ECR
  ECR --> PODS
  ALB --> PODS
  PODS --> AUR
  EKSCP --- NODES
```

### Cluster topology decisions

| Decision | Options | Guidance |
|---|---|---|
| Clusters per environment | One big shared cluster vs many | Separate clusters for prod and non-prod at least; per-team clusters when isolation, upgrade cadence, or blast radius justify the control-plane cost |
| Tenancy | Namespaces + RBAC + NetworkPolicy + quotas (soft) vs cluster per tenant (hard) | Soft multi-tenancy for trusted teams; clusters or accounts for hostile or regulated tenants |
| Compute | Auto Mode, managed nodes, Karpenter on managed nodes, Fargate | Auto Mode first; managed nodes plus Karpenter when you need custom AMIs and fine control |
| Region and AZ | 3 AZs | Spread pods with topology spread constraints and PodDisruptionBudgets |
| Networking | VPC CNI with IPv4 or IPv6 clusters | IPv6 avoids IP exhaustion; see [065](../065-eks-networking-and-ingress/README.md) |
| Access | Access entries + IAM Identity Center | No shared admin users, break-glass role audited |
| IaC | Terraform / CloudFormation / CDK / eksctl | Everything in code; avoid console drift |
| GitOps | Argo CD or Flux (EKS Capabilities offers managed Argo CD) | Declarative app delivery with audit |

### Trade-offs: how much to let AWS manage

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **EKS Auto Mode** | Least operations, automatic patching and scaling, secure defaults | Management fee, less node-level customization, no SSH/SSM | New clusters, small platform teams |
| **Managed node groups (+ Karpenter)** | Full control of AMIs, instance mix, daemonsets; cost tuning | You own add-on upgrades and node lifecycle | Mature platform teams with special needs |
| **Fargate profiles** | No nodes at all, per-pod isolation | No DaemonSets, no GPUs, higher unit cost, fewer features | Small or isolated workloads |
| **Self-managed nodes** | Total freedom | Most work | Custom OS, rare cases |
| **ECS instead of EKS** | Simpler, no Kubernetes skills needed | Not portable, smaller ecosystem | See [069](../069-ecs-vs-eks-vs-app-runner/README.md) |

### Security architecture

1. **Identity into the cluster:** access entries with least-privilege access policies; namespace-scoped for developers; separate break-glass role.
2. **Identity out of pods:** EKS Pod Identity (preferred) or IRSA, one IAM role per service account; never use the node role for app permissions. Block pod access to the instance metadata service from pods that do not need it (hop limit of 1, or enforce IMDSv2).
3. **Network:** private nodes, security groups for pods where needed, Kubernetes NetworkPolicies (the VPC CNI supports network policy; Auto Mode includes it), private API endpoint where possible.
4. **Secrets:** Kubernetes Secrets are only base64 by default; enable **envelope encryption of secrets with a KMS key** (EKS encrypts etcd storage and supports a customer-managed KMS key), and prefer Secrets Manager with the CSI driver or External Secrets.
5. **Images:** private ECR, scanning, signature verification with an admission controller; non-root, read-only root filesystems; Pod Security Admission (`restricted` profile) per namespace.
6. **Runtime detection:** GuardDuty EKS Runtime Monitoring and audit log analysis; Security Hub.
7. **Supply chain for add-ons:** use EKS add-ons or pinned Helm chart versions.
8. **Audit:** control plane audit logs to CloudWatch (and onward to S3/SIEM), CloudTrail for AWS API calls.

### Reliability, HA and DR

- The **control plane is multi-AZ and AWS-managed** with an availability SLA published on the AWS SLA page (check it for the current number and terms). Data plane availability is **your** design: multiple AZs, enough replicas, PodDisruptionBudgets, readiness probes, topology spread, and capacity headroom.
- **Zonal shift / ARC:** Auto Mode integrates with Application Recovery Controller zonal shift to steer away from an impaired AZ.
- **Upgrades are the main operational risk.** Practice them in non-prod on the same add-on set, read deprecations, upgrade add-ons, test rollback, and keep to one minor version at a time. With 26 months total support, plan at least two upgrades per year.
- **DR strategies:**
  - *Backup and restore:* store manifests in Git (GitOps), data in managed services; rebuild the cluster from IaC in another Region. Slowest, cheapest.
  - *Pilot light:* second cluster exists with minimal nodes; data replicated; scale on failover.
  - *Active-active:* two clusters in two Regions behind Route 53 or Global Accelerator; you must handle data consistency (Aurora Global, DynamoDB global tables).
- **Stateful data:** keep it in managed databases; if you must use persistent volumes (EBS is single-AZ), plan for AZ failure (see [066 EKS storage](../066-eks-storage/README.md)).

### Networking summary (details in 065)

- Pods use VPC IPs; plan CIDRs generously (a /16 VPC with /19 subnets, or use IPv6 or secondary CIDRs).
- Node and pod traffic across AZs is billed; use topology-aware routing where possible.
- Ingress via the AWS Load Balancer Controller (built into Auto Mode) creating ALBs and NLBs; Gateway API support is growing.
- Egress through NAT gateways or per-AZ NAT with VPC endpoints for AWS services.

### Cost levers

1. **Fewer clusters** (each costs about $73 a month just for the control plane at standard support); balance against isolation needs.
2. **Stay on a supported version**: extended support costs six times the standard control-plane rate per hour.
3. **Right-size requests** (the scheduler reserves based on requests; over-requesting wastes nodes). Use Vertical Pod Autoscaler recommendations or Goldilocks-style tools.
4. **Karpenter/Auto Mode consolidation** to remove underused nodes; Spot for stateless workloads; Graviton nodes.
5. **Savings Plans** for baseline compute.
6. **Reduce cross-AZ and NAT traffic** (VPC endpoints, topology-aware routing).
7. **Log and metric volume control.**
8. **Cost allocation:** tag nodes, use Kubernetes labels with split cost allocation data in Cost Explorer.

### Quotas and limits

Check **Service Quotas** (Amazon Elastic Kubernetes Service) and the EKS docs "Service quotas" page for current values. Typical areas: clusters per Region, managed node groups per cluster, nodes per managed node group, Fargate profiles per cluster, access entries per cluster, and API request limits. Also remember EC2 limits (vCPU quotas per Region and instance family), ENI/IP limits per instance type, VPC and subnet size limits, and Kubernetes' own scalability thresholds (etcd database size, objects per namespace).

### When NOT to use EKS

- You do not need Kubernetes features: ECS on Fargate or App Runner is simpler and cheaper to operate.
- A tiny team with no Kubernetes experience and a single small service.
- Event-driven short functions: Lambda.
- You cannot staff upgrades and on-call for a platform: consider Auto Mode, ECS, or App Runner.

### Alternatives and cross-cloud equivalents

| | AWS | Google Cloud | Azure |
|---|---|---|---|
| Managed Kubernetes | EKS (standard, Auto Mode) | GKE (Standard, Autopilot) | AKS |
| Simple container platform | ECS, App Runner | Cloud Run | Container Apps |
| Serverless pods | EKS Fargate | GKE Autopilot | AKS virtual nodes (ACI) |
| On-premises extension | EKS Hybrid Nodes, EKS Anywhere, Outposts | GKE on-prem / Distributed Cloud | AKS on Azure Local / Arc |

### Anti-patterns

1. **One giant shared cluster** for everything with no isolation and a shared admin.
2. **Never upgrading** until forced extended-support charges or auto-upgrade.
3. **Using node IAM roles for app permissions.**
4. **Public API endpoint open to 0.0.0.0/0 with broad admin access.**
5. **No resource requests and limits.**
6. **Stateful databases in pods** by default instead of managed services.
7. **Single AZ nodes** or no PodDisruptionBudgets.
8. **Manual `kubectl apply` from laptops** to production, with no Git trail.
9. **Treating Kubernetes Secrets as encrypted** without KMS envelope encryption and RBAC.
10. **Creating clusters by hand** in the console and losing track of drift.

---

## 🌍 Real-world example

**Story:** A fintech with 30 engineers moves 25 services from EC2 + scripts to EKS. They need isolation between payment services and the rest, weekly deploys, and a 99.9 percent availability target.

```mermaid
flowchart LR
  GIT[Git repo manifests] --> ARGO[Argo CD in cluster]
  ARGO --> C1[EKS prod cluster us-east-1]
  ARGO --> C2[EKS staging cluster]
  C1 --> NP1[Auto Mode NodePool general]
  C1 --> NP2[Auto Mode NodePool payments dedicated]
  C1 --> AUR[(Aurora)]
  R53[Route 53 plus ALB] --> C1
```

**Numbers and reasoning:**

- **Clusters:** two (prod and staging), not one per team, because each costs about $73 a month in control-plane fees at standard support and, more importantly, each needs upgrades and add-on care. Prod uses namespaces per team with quotas and NetworkPolicies, plus a dedicated **NodePool with taints** for the payments namespace so its pods never share nodes with others.
- **Compute:** Auto Mode, so the 4-person platform team does not own AMIs and node patching. Management fee accepted because it replaces about half an engineer's operational time.
- **Spread:** topology spread across 3 AZs, minimum 3 replicas on customer-facing services, PodDisruptionBudgets `minAvailable: 2`.
- **Upgrade cadence:** one minor version every 4 to 6 months, staging first, one-week soak; avoids extended support surcharge of $0.50 extra per hour (about $365 a month extra per cluster).
- **Access:** developers use IAM Identity Center roles mapped by access entries with namespace-scoped view/edit; only the platform role is cluster admin; break-glass role has alarm on use.
- **Secrets and identity:** pods use Pod Identity roles per service account; secrets from Secrets Manager; etcd envelope encryption with a customer-managed KMS key.
- **Result:** deploys moved from 1 hour of scripted steps to a Git merge, rollbacks via `kubectl rollout undo` or Git revert, and the measured availability for the year was above 99.95 percent, with the only outage traced to a bad config change that readiness probes later caught.

---

## 🧹 Clean up

EKS clusters bill by the hour. Delete in this order: workloads that create load balancers first (so ELBs are removed), then the cluster.

```bash
kubectl delete deployment hello
kubectl delete service hello
kubectl get svc,ingress -A                  # make sure no LoadBalancer services or ingresses remain
eksctl delete cluster --name my-eks --region us-east-1
aws eks list-clusters --region us-east-1    # confirm it is gone
```

If you created the cluster in the console instead: delete node groups first, then the cluster, then the IAM roles, and the VPC/NAT gateways created for the lab (NAT gateways bill hourly). Check **EC2 > Load Balancers**, **EC2 > Volumes** and **VPC > NAT gateways** for leftovers.

---

## ⚠️ Common mistakes

1. Forgetting to delete the cluster (about $73 a month before nodes).
2. Single-AZ subnets or too-small subnets (IP exhaustion).
3. Letting versions age into extended support (6x control-plane price) or forced upgrade.
4. Giving pods the node role's permissions.
5. Using `aws-auth` ConfigMap edits and locking yourself out (use access entries).
6. No requests or limits on pods.
7. Assuming Kubernetes Secrets are encrypted by default.
8. Upgrading the control plane but not add-ons or nodes.
9. One giant namespace, no NetworkPolicies.
10. Leaving LoadBalancer services behind when deleting a cluster.

---

## ✅ Check yourself

**Beginner**

1. What does AWS manage in EKS, and what do you manage?
2. What is a pod?
3. Why do you give EKS at least two subnets in different AZs?

<details><summary>Answers</summary>

1. AWS manages the control plane (API server, etcd, scheduler, controllers) across 3 AZs. You manage the data plane (unless using Auto Mode/Fargate, which shifts that to AWS), your workloads, access, and add-ons you install.
2. The smallest deployable unit in Kubernetes: one or more containers that share network and storage, scheduled together on a node.
3. EKS places cross-account ENIs in those subnets for control plane-to-node communication and spreads for availability.
</details>

**Architect**

4. Your team keeps falling behind on Kubernetes upgrades. What process and tooling would you introduce?
5. How would you design access for 200 developers across 15 namespaces while keeping prod safe?

<details><summary>Answers</summary>

4. A fixed upgrade cadence (every 4-6 months), staging-first with soak, EKS upgrade insights and deprecation checks in CI, IaC for the cluster and add-ons, Auto Mode or managed node groups to lighten node updates, PDBs tuned so draining works, and monitoring of version end dates (AWS Health notices, `describe-cluster-versions`).
5. IAM Identity Center permission sets per team, access entries mapping them to namespace-scoped AWS access policies or Kubernetes groups with RBAC RoleBindings, a separate prod cluster or account with read-only by default, JIT break-glass admin with alarms, audit logs, and GitOps so humans rarely touch prod directly.
</details>

---

## 🎤 Interview questions

1. **Where does the EKS control plane run and who operates it?**
   <details><summary>Answer</summary>In an AWS-managed account across three AZs; AWS operates, patches, scales and backs up the API servers and etcd. You reach it over the API endpoint and cross-account ENIs connect it to your VPC.</details>
2. **What is EKS Auto Mode?**
   <details><summary>Answer</summary>An option where AWS also manages worker nodes and core capabilities: node provisioning and scaling (Karpenter-based), OS patching with immutable Bottlerocket-based images and 21-day node lifetime, pod networking, load balancing and EBS storage integration. You pay a management fee on top of EC2.</details>
3. **How does a user authenticate and get authorized on EKS?**
   <details><summary>Answer</summary>IAM authenticates (token via `aws eks get-token`), and an EKS access entry maps the IAM principal to Kubernetes permissions through access policies or RBAC groups.</details>
4. **How do Kubernetes versions work on EKS?**
   <details><summary>Answer</summary>14 months of standard support, then 12 months of extended support at a higher control-plane price, then auto-upgrade of the control plane. Nodes and add-ons need upgrading by you (except Auto Mode, which manages nodes).</details>
5. **How do pods get IP addresses on EKS?**
   <details><summary>Answer</summary>The Amazon VPC CNI assigns VPC IPs (secondary IPs or prefixes on node ENIs) directly to pods, so pods are routable in the VPC and security-group aware.</details>
6. **When choose ECS instead?**
   <details><summary>Answer</summary>When you do not need Kubernetes, want simpler operations and tight AWS-native integration, and portability is not a goal.</details>

---

## 📚 Official docs

- [Kubernetes version lifecycle on EKS](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html)
- [EKS Auto Mode](https://docs.aws.amazon.com/eks/latest/userguide/automode.html)
- [Amazon EKS pricing](https://aws.amazon.com/eks/pricing/)
- [EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)

---

## 🔗 Related topics

- Previous: [062 ECS on Fargate](../062-ecs-on-fargate/README.md)
- Next: [064 EKS node groups and Fargate](../064-eks-node-groups-and-fargate/README.md)
- Related: [065 EKS networking and ingress](../065-eks-networking-and-ingress/README.md), [067 EKS security: IRSA and Pod Identity](../067-eks-security-irsa-and-pod-identity/README.md), [068 EKS autoscaling and Karpenter](../068-eks-autoscaling-and-karpenter/README.md), [069 ECS vs EKS vs App Runner](../069-ecs-vs-eks-vs-app-runner/README.md)
