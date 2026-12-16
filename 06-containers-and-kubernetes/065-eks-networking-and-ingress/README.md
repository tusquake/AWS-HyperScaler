# 065. EKS Networking and Ingress

> How pods get IP addresses, how they talk to each other and to AWS, and how outside traffic reaches them through load balancers (Ingress, Services, Gateway API) on EKS.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~90 min | **Cost to practice:** roughly $1-$4 for a few hours (EKS control plane $0.10 per hour, nodes, and an Application Load Balancer billed hourly); delete the Ingress and cluster the same day

---

## 🧠 In plain English (real-world analogy)

Think of a **big office building**.

- Every employee (pod) gets a **desk phone number** (IP address) that works across the whole building, so anyone can call anyone directly.
- Employees come and go, so people do not memorize numbers. They call a **department line** (a Service) such as "Billing", and the building forwards the call to whoever from Billing is in today.
- The **front desk with a directory** (DNS: CoreDNS) tells you the number for "Billing".
- Visitors from outside do not walk straight to desks. They arrive at the **reception and security gate** (a load balancer with an Ingress), where a receptionist reads their request ("I want Billing, invoices floor") and sends them to the right department.
- **Door rules** (NetworkPolicy and security groups) say which departments may call which.

| Building analogy | EKS networking term |
|---|---|
| Desk phone number valid across the whole building | **Pod IP from the VPC** (Amazon VPC CNI) |
| Department line that forwards to whoever is in | Kubernetes **Service** (ClusterIP) |
| Directory service | **CoreDNS** |
| Reception that routes visitors by what they ask for | **Ingress / Gateway** (ALB) |
| Security gate | Load balancer, **security groups**, WAF |
| Door rules between departments | **NetworkPolicy**, security groups for pods |
| Building running out of phone numbers | **IP exhaustion** |

> 💡 **Where the analogy breaks:** in a real building, phone numbers are free. In a VPC, pod IPs are real subnet addresses, so a large cluster can run out of IPs and block new pods.

---

## 🤔 Why does this exist?

- **Pods are short-lived.** They die and come back with new IPs, so you need stable names (Services, DNS).
- **Everything must be reachable and secure.** Pods need to reach databases, S3, and each other; the internet must reach only what you expose.
- **AWS networking is not a default Kubernetes overlay.** Many Kubernetes clusters hide pods in a private overlay network. EKS instead uses real VPC IPs, so security groups, flow logs, routing and peering "just work", at the cost of managing IP space.
- **Outside traffic needs a managed front door.** AWS load balancers provide TLS, health checks, autoscaling and WAF; a controller keeps them in sync with Kubernetes objects.

---

## ⚡ In one minute

- **Amazon VPC CNI** (CNI = Container Network Interface plugin) gives every pod a **real IP from your VPC subnets**. Pods are first-class VPC citizens: security groups, flow logs and routing apply.
- **Services** give stable virtual IPs and DNS names; **kube-proxy** (or eBPF-based dataplanes) forwards to healthy pods. **CoreDNS** resolves names like `orders.shop.svc.cluster.local`.
- **AWS Load Balancer Controller** (built into **Auto Mode**) turns a Kubernetes **Ingress** into an **ALB**, and a `Service` of type `LoadBalancer` into an **NLB**. Newer controller versions (2.14 and later) also create ALBs from **Gateway API** objects.
- Use **IP target mode** so the load balancer sends traffic straight to pod IPs (fewer hops, works with Fargate).
- **IP exhaustion** is the classic EKS networking problem. Solutions: bigger subnets, **IPv6 clusters**, **prefix delegation**, **custom networking** with secondary CIDRs (for example from 100.64.0.0/10).
- Control traffic with **NetworkPolicy** (supported by the VPC CNI and in Auto Mode) and **security groups for pods**.
- Egress to the internet goes through **NAT gateways** (costly) and to AWS services ideally through **VPC endpoints**.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **CNI** | Container Network Interface: the plugin that gives pods network connectivity |
| **Amazon VPC CNI** | AWS's CNI; assigns VPC IP addresses to pods via ENIs |
| **ENI** | Elastic network interface attached to an EC2 node; holds several IPs |
| **Secondary IP mode** | Default: each pod gets one secondary private IP on a node ENI |
| **Prefix delegation** | Node gets IP prefixes (/28 blocks for IPv4) instead of single IPs, raising pods per node |
| **Custom networking** | Pods use different subnets (often secondary CIDR) than the node's primary ENI |
| **Service** | Stable virtual IP and DNS name in front of pods |
| **ClusterIP / NodePort / LoadBalancer** | Service types: internal only / opens a port on every node / creates an external load balancer |
| **Ingress** | Kubernetes object describing HTTP(S) routing rules (host and path) |
| **Gateway API** | Newer, richer successor to Ingress (Gateway, HTTPRoute) |
| **ALB / NLB** | Application Load Balancer (HTTP, layer 7) / Network Load Balancer (TCP, UDP, TLS, layer 4) |
| **Target type: instance vs ip** | Load balancer sends to node ports vs directly to pod IPs |
| **Readiness gate** | Pod condition that waits until the load balancer sees it healthy, avoiding dropped traffic during rollouts |
| **NetworkPolicy** | Firewall rules between pods and namespaces |
| **Security groups for pods** | Attach AWS security groups to individual pods |
| **CoreDNS** | Cluster DNS server |
| **Service mesh** | Sidecar or ambient proxies adding mTLS, retries, traffic splits (for example Istio, Linkerd, App Mesh successors) |
| **VPC Lattice** | AWS managed application networking across VPCs and compute types |

---

## 🟢 Level 1 - Beginner: the basics

### The big picture

```mermaid
flowchart TB
  U[Users] --> R53[Route 53 DNS]
  R53 --> ALB[Application Load Balancer public subnets]
  subgraph VPC[VPC]
    ALB -->|IP targets| P1[Pod 10.0.1.17]
    ALB --> P2[Pod 10.0.2.33]
    P1 --> SVC[Service orders ClusterIP 172.20.5.10]
    SVC --> P3[Pod orders 10.0.2.41]
    P3 --> DB[(RDS in private subnet)]
  end
  LBC[AWS Load Balancer Controller] -. watches Ingress and creates .-> ALB
```

### How pods get IP addresses (under the hood)

EKS nodes are EC2 instances. An EC2 instance can have several ENIs (network cards), and each ENI can hold several private IPs. The VPC CNI uses that:

1. The **`aws-node` DaemonSet** (the VPC CNI) runs on each node and keeps a **warm pool** of spare IPs attached to the node's ENIs.
2. When the kubelet starts a pod, it asks the CNI plugin for an address.
3. The CNI picks a free IP from the warm pool, wires a virtual network interface (veth pair) into the pod, and adds a route on the node for that IP.
4. When the pod dies, the IP returns to the pool.

Because the IP is a genuine subnet address, any other thing in the VPC (an RDS database, a VM, a peered VPC, on-premises over VPN or Direct Connect) can reach the pod directly, subject to security groups and routes.

**How many pods fit on a node?** In the default mode: `max pods = (number of ENIs x (IPs per ENI - 1)) + 2`. For example, a `t3.medium` has 3 ENIs with 6 IPs each: 3 x (6-1) + 2 = 17 pods. A `m5.large` allows about 29. This is why small nodes run out of pod slots quickly. With **prefix delegation**, each IP slot holds a /28 prefix (16 addresses), so the same instances support far more pods (EKS recommends a maximum of 110 or 250 depending on size).

**Why this design?** It removes a layer: no overlay encapsulation, no extra routing tables, and AWS tools see the real pod traffic. The cost is that **IP addresses are a finite resource you must plan**.

### Services and DNS

A Service gives a stable address to a changing set of pods:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: orders
  namespace: shop
spec:
  selector:
    app: orders
  ports:
    - port: 80
      targetPort: 8080
```

- The Service gets a **ClusterIP** (a virtual IP from the service CIDR, for example 172.20.0.0/16 or 10.100.0.0/16; this is separate from the VPC pod IPs and is only valid inside the cluster).
- **kube-proxy** on each node writes rules (iptables or IPVS) so traffic to the ClusterIP is spread across healthy pod IPs matching the selector (the **endpoints**).
- **CoreDNS** answers `orders.shop.svc.cluster.local` (and the short name `orders` within the namespace) with the ClusterIP.

Service types:

| Type | Reachable from | Use |
|---|---|---|
| `ClusterIP` | Inside the cluster only | Service-to-service calls |
| `NodePort` | Node IP and a high port | Rarely directly; building block |
| `LoadBalancer` | Outside, via a cloud load balancer | TCP/UDP services; the controller builds an **NLB** |
| `ExternalName` | Returns a DNS alias | Point to an external DNS name |

### First hands-on (small lab; us-east-1; about $1-$4 for a few hours)

Goal: expose a sample app through an ALB using an Ingress. Use a cluster from [063 EKS overview](../063-eks-overview-and-architecture/README.md) (Auto Mode makes this easiest, because the load balancing capability is built in).

> If you use a standard (non-Auto) cluster, first install the **AWS Load Balancer Controller** (Helm install with an IAM role; follow the EKS docs page "Install AWS Load Balancer Controller with Helm"). Public subnets must be tagged `kubernetes.io/role/elb=1` and private subnets `kubernetes.io/role/internal-elb=1` so the controller can discover them.

1. Deploy an app and Service:

```bash
kubectl create namespace demo
kubectl -n demo create deployment web --image=public.ecr.aws/nginx/nginx:stable --replicas=2
kubectl -n demo expose deployment web --port=80 --target-port=80
```

2. Create `ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  namespace: demo
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  ingressClassName: alb          # for Auto Mode, use the IngressClass your cluster provides (check `kubectl get ingressclass`)
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

```bash
kubectl apply -f ingress.yaml
kubectl -n demo get ingress web -w        # wait for an ADDRESS (the ALB DNS name), 2-4 minutes
curl http://<alb-dns-name>
```

✅ **You should see:** `ADDRESS` fills with a name like `k8s-demo-web-0123456789-123456789.us-east-1.elb.amazonaws.com`. The `curl` returns the nginx welcome page. In the **EC2 console > Load Balancers**, an ALB exists with a target group whose targets are the **pod IPs** (not node IPs).

**What just happened?** The controller watched the Ingress, created an ALB, listener and target group, and registered the two pod IPs as targets (because `target-type: ip`). As pods change, the controller updates the target group.

Check pod IPs vs the ALB targets: `kubectl -n demo get pods -o wide`.

---

## 🟡 Level 2 - Practitioner: using it for real

### Load balancing options

| Need | Use | Creates | Notes |
|---|---|---|---|
| HTTP/HTTPS routing by host or path, TLS, WAF | **Ingress** (ALB) | Application Load Balancer | One ALB can serve many Ingresses with `alb.ingress.kubernetes.io/group.name` |
| TCP/UDP, static IPs, ultra-low latency, TLS passthrough | **Service type LoadBalancer** | Network Load Balancer | NLB supports static Elastic IPs per AZ |
| Richer routing and role separation | **Gateway API** (`Gateway`, `HTTPRoute`) | ALB (controller 2.14 and later) | Standard, less annotation sprawl; check supported route types in the controller docs |
| Internal only | `scheme: internal` annotation | Internal ALB/NLB | In private subnets |
| Service-to-service at scale across VPCs/accounts | **VPC Lattice** or service mesh | Lattice service network | Alternative to many internal LBs |

Important notes:

- **Target type:** `ip` mode sends directly to pods (recommended; required for Fargate). `instance` mode sends to NodePorts then kube-proxy hops to a pod (extra hop, source IP changes).
- In controller 2.5 and newer, the controller is the default for `type: LoadBalancer` Services, creating **NLBs** (not Classic Load Balancers).
- **Readiness gates:** label the namespace `elbv2.k8s.aws/pod-readiness-gate-inject=enabled` so pods are marked ready only after the load balancer reports them healthy, preventing dropped traffic during rolling updates.
- **Deregistration delay and graceful shutdown:** set the target group `deregistration_delay` and give pods a `preStop` sleep slightly longer than the load balancer's drain, so in-flight requests complete.

Useful Ingress annotations (verify names in the controller's docs for your version):

```yaml
annotations:
  alb.ingress.kubernetes.io/scheme: internet-facing
  alb.ingress.kubernetes.io/target-type: ip
  alb.ingress.kubernetes.io/listen-ports: '[{"HTTP":80},{"HTTPS":443}]'
  alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:123456789012:certificate/abcd-1234
  alb.ingress.kubernetes.io/ssl-redirect: '443'
  alb.ingress.kubernetes.io/healthcheck-path: /healthz
  alb.ingress.kubernetes.io/group.name: shared-public
  alb.ingress.kubernetes.io/wafv2-acl-arn: arn:aws:wafv2:us-east-1:123456789012:regional/webacl/my-acl/abcd
```

TLS certificates come from **AWS Certificate Manager (ACM)**: the ALB terminates TLS and the certificate renews automatically.

### DNS for the outside world: ExternalDNS

Install **ExternalDNS** (an open-source controller) with an IAM role (Pod Identity) allowed to change a Route 53 hosted zone. Annotate your Ingress or Service with `external-dns.alpha.kubernetes.io/hostname: app.example.com` and it creates the Route 53 record that points at the ALB or NLB.

### Pod IP planning: avoiding exhaustion

IP exhaustion means new pods or nodes cannot get addresses. Levers, in the order the EKS best-practices guide prefers:

| Technique | What it does | Notes |
|---|---|---|
| **Size VPC and subnets for growth** | eksctl defaults to /19 subnets (over 8,000 addresses each) | Remember load balancers, RDS, endpoints also consume IPs. Subnets for EKS control plane ENIs need at least /28 |
| **IPv6 cluster** | Pods and services get IPv6; practically unlimited | Chosen at cluster creation; pod-to-pod traffic is IPv6; IPv4 endpoints still reachable via NAT64/egress-only paths; check add-on and tool support |
| **Prefix delegation** | /28 prefixes per ENI slot, many more pods per node | Needs Nitro instances; subnets need contiguous /28 blocks; set `ENABLE_PREFIX_DELEGATION=true` on the CNI |
| **Custom networking (secondary CIDR)** | Pods use separate subnets, often from 100.64.0.0/10 (RFC 6598 space) | Needs `ENIConfig` per AZ and `AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG=true`; the first ENI is not used for pods, which reduces pod density slightly |
| **Enhanced subnet discovery** | Add new subnets tagged `kubernetes.io/role/cni=1` and the CNI uses them | Handy when you run out of space |
| **Tune the warm pool** | `WARM_IP_TARGET`, `MINIMUM_IP_TARGET`, `WARM_ENI_TARGET` | Temporary measure; too-low values cause EC2 API throttling |
| **Fewer, bigger VPC allocations** | Share VPCs across accounts, use PrivateLink/Lattice to avoid routable ranges | Architectural |

Commands:

```bash
kubectl set env daemonset aws-node -n kube-system ENABLE_PREFIX_DELEGATION=true WARM_PREFIX_TARGET=1
kubectl get pods -A -o wide | awk '{print $7}' | sort | uniq -c | sort -rn | head   # pods per node
aws ec2 describe-subnets --subnet-ids subnet-0aaa1111 --query 'Subnets[0].AvailableIpAddressCount'
```

(Using the EKS add-on? Configure the VPC CNI through the add-on's configuration values instead of editing the DaemonSet, so the change is not overwritten on update.)

### Network policies and security groups for pods

Two complementary controls:

| Control | Level | How |
|---|---|---|
| **Kubernetes NetworkPolicy** | Pod-to-pod inside the cluster (namespace, labels) | Enforced by the VPC CNI network policy agent (enable it on the add-on; it uses eBPF) or other CNIs/Cilium; built in to Auto Mode |
| **Security groups for pods** | Pod-to-anything in the VPC (for example "only this pod may reach the database") | Needs supported Nitro instances and the VPC resource controller; applies through a `SecurityGroupPolicy` object; uses branch ENIs, which count against limits |

NetworkPolicy default-deny example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: shop
spec:
  podSelector: {}
  policyTypes: [Ingress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web-to-orders
  namespace: shop
spec:
  podSelector:
    matchLabels: { app: orders }
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: web }
      ports:
        - port: 8080
```

Policies are **additive allow lists**: once a pod is selected by any policy for a direction, everything not allowed is denied for that direction.

### DNS troubleshooting and CoreDNS

CoreDNS runs as a Deployment (as an EKS add-on). In large clusters or chatty apps, DNS can become a bottleneck: symptoms are random `Temporary failure in name resolution` and slow calls. Remedies: scale CoreDNS replicas (or use the CoreDNS autoscaler), enable **NodeLocal DNSCache**, reduce `ndots` for pods that call external names (the default `ndots:5` causes multiple wasted lookups), and keep external names fully qualified with a trailing dot.

```bash
kubectl -n kube-system get deploy coredns
kubectl run -it --rm dns --image=busybox:1.36 --restart=Never -- nslookup orders.shop.svc.cluster.local
```

### Reaching AWS services privately

- Use **VPC endpoints** (gateway for S3 and DynamoDB; interface for ECR, STS, Secrets Manager, CloudWatch Logs, SQS and others) to avoid NAT charges and keep traffic private. Private clusters need endpoints for ECR (api and dkr), S3, STS (for IAM credentials), EC2, and CloudWatch Logs at minimum. See [060 ECR](../060-ecr/README.md).
- Pods using **Pod Identity or IRSA** call STS; make sure an STS endpoint or NAT exists.

### Monitoring

- **ELB metrics** (`RequestCount`, `TargetResponseTime`, `HTTPCode_Target_5XX_Count`, `UnHealthyHostCount`).
- **VPC Flow Logs** show pod IP traffic (an advantage of VPC-native pod IPs).
- CNI metrics (`awscni_*` Prometheus metrics) and the **CNI metrics helper** for IP inventory; CloudWatch alarm on subnet free IPs.
- CoreDNS metrics (`coredns_dns_request_duration_seconds`, error counts).

### Pricing basics

- **ALB/NLB:** per hour per load balancer plus **LCU (ALB) / NLCU (NLB)** usage charges; each Ingress group sharing one ALB saves the hourly cost.
- **NAT gateway:** hourly plus per GB processed; a top surprise in EKS bills.
- **Cross-AZ data transfer:** charged between AZs (pod-to-pod across zones, load balancer to targets in another AZ if cross-zone is on; NLB cross-zone is off by default and billed when enabled).
- **Public IPv4 addresses:** hourly charge (including those on load balancers and NAT gateways).
- **VPC endpoints:** per hour per AZ plus per GB.
- ENIs, prefixes and branch ENIs themselves have no separate charge, but count against quotas.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Ingress has no ADDRESS | Controller not installed or lacks IAM permissions; wrong IngressClass; subnets untagged | `kubectl -n kube-system logs deploy/aws-load-balancer-controller`; tag subnets; check IAM role |
| `Failed to build model... couldn't auto-discover subnets` | Missing `kubernetes.io/role/elb` or `internal-elb` subnet tags | Add the tags |
| ALB returns 502/503 | No healthy targets: wrong health check path/port, pods not ready, security group blocks ALB to pod | Check target group health reasons; allow the ALB security group on the pod port |
| 504 Gateway Timeout | App too slow or pod security group/NACL drops traffic | Check app latency and idle timeout; check security groups and policies |
| Pods `Pending`: `failed to assign an IP address to container` | Subnet out of IPs, ENI limit reached, CNI issue | Free IPs, prefix delegation, custom networking, bigger subnets |
| Pods cannot reach the internet | Private subnets without NAT, wrong route table | Add NAT gateway route or VPC endpoints |
| Pods cannot reach RDS | Database security group does not allow the node or pod security group | Allow the right source (node SG, or pod SG with security groups for pods) |
| `no route to host` between pods on different nodes | Node security group blocks inter-node traffic | Allow node-to-node traffic (cluster security group usually covers it) |
| Intermittent DNS failures | CoreDNS overloaded; conntrack races | Scale CoreDNS, NodeLocal DNSCache, lower `ndots` |
| Traffic dropped after enabling NetworkPolicy | Default-deny without needed allow rules (including DNS egress) | Add allow rules for DNS (UDP/TCP 53 to CoreDNS) and required paths |
| Dropped requests during rollouts | Pod removed from target group before in-flight requests finish | Readiness gates, `preStop` sleep, deregistration delay |
| Duplicated ALBs and cost | One ALB per Ingress | Use `group.name` to share an ALB |

---

## 🔴 Level 3 - Architect: designing with it

### Reference network design

```mermaid
flowchart TB
  subgraph VPC[VPC 10.0.0.0/16 plus 100.64.0.0/16 secondary]
    subgraph PUB[Public subnets 3 AZs]
      ALB[ALB or NLB]
      NAT[NAT gateways one per AZ]
    end
    subgraph NODE[Private node subnets 3 AZs /20]
      N[Nodes]
    end
    subgraph POD[Pod subnets 100.64 /18 custom networking or IPv6]
      P[Pods]
    end
    subgraph DATA[Isolated data subnets]
      DB[(Aurora)]
    end
    EP[VPC endpoints S3 ECR STS Logs]
  end
  Internet --> ALB --> P
  N --> NAT --> Internet
  P --> EP
  P --> DB
```

Design checklist:

1. **IP plan first.** Estimate pods (peak, with deployment surge), nodes, load balancers, endpoints. Choose IPv6 for new clusters if your dependencies support it; else secondary CIDR or large subnets. Do not use overlapping CIDRs with networks you will peer with.
2. **Subnets per AZ, three AZs.** Public (load balancers, NAT), private (nodes and pods), isolated (data).
3. **NAT:** one NAT gateway per AZ for resilience and to avoid cross-AZ charges, or VPC endpoints plus egress filtering. Consider **egress-only gateways** for IPv6.
4. **Ingress topology:** shared ALB per environment via groups for cost, separate ALBs when isolation or WAF rules differ. Internal ALB/NLB behind CloudFront or API Gateway/VPC Link for public APIs.
5. **East-west traffic:** Services and kube-proxy by default; add a mesh or VPC Lattice when you need mTLS, retries, traffic shifting, or cross-cluster/VPC communication.
6. **Policy:** default-deny NetworkPolicy per namespace; security groups for pods on sensitive paths (databases); WAF on public ALBs; Shield Advanced for DDoS-sensitive apps.

### Trade-offs: how to expose services

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **ALB via Ingress (controller)** | Native AWS, WAF, ACM TLS, host/path routing, OIDC/Cognito auth, IP targets | Per-ALB cost; feature set tied to annotations; some L7 features need ALB limits (rules per ALB) | Standard web and API workloads |
| **Gateway API (ALB)** | Portable standard, role separation, fewer annotations | Newer; feature parity with Ingress annotations still catching up (check docs) | New clusters wanting standard APIs |
| **NLB via Service** | Layer 4, static IPs, very high throughput, preserves client IP, PrivateLink-compatible | No L7 routing; one NLB per Service by default | gRPC/TCP/UDP, fixed IPs, PrivateLink providers |
| **In-cluster ingress (NGINX, Envoy/Gateway, Traefik) behind one NLB** | Rich L7 features, portable, many routes with one LB | You run and scale it; extra hop; less AWS integration | Portability, advanced routing needs |
| **API Gateway or CloudFront in front** | Auth, throttling, caching, edge | Another service and cost; VPC Link or private origin required | Public APIs, global audience |
| **VPC Lattice** | Cross-VPC/account service-to-service, IAM auth, no overlap problem | Additional service model and cost | Multi-cluster, multi-account east-west |
| **Service mesh (Istio, Linkerd, Cilium mesh)** | mTLS, retries, observability, traffic shaping | Operational complexity, sidecar overhead | Strict zero-trust or advanced traffic management |

### Pod IP modes compared

| Mode | Pods per node | IP usage | Complexity | Choose when |
|---|---|---|---|---|
| Default secondary IPs | Limited by ENI and IP count (for example 17 on t3.medium) | One VPC IP per pod plus warm pool | Lowest | Small clusters |
| Prefix delegation | Much higher (up to recommended 110 or 250) | Blocks of 16 reserved per slot; needs contiguous space | Low | Dense nodes, fewer ENIs |
| Custom networking | Slightly fewer (first ENI not used for pods) | Pods use secondary CIDR | Medium (ENIConfig per AZ) | Routable IPv4 space is scarce |
| IPv6 cluster | Very high | Effectively unlimited | Medium (dual-stack dependencies) | New builds with IPv6-capable dependencies |

### Security and compliance

- **Layered controls:** WAF and Shield at the edge, security groups on ALB and pods, NetworkPolicy inside, mTLS via mesh for high sensitivity.
- **Least-exposure:** internal load balancers by default; internet-facing only where necessary; restrict ALB source ranges with `inbound-cidrs` or security groups.
- **TLS everywhere:** ACM certificates on the ALB; re-encrypt to pods (HTTPS target group) for end-to-end encryption if required; use cert-manager with ACM Private CA for in-cluster certificates.
- **Egress control:** NAT with firewall (AWS Network Firewall) or egress proxies and DNS filtering for data exfiltration control; NetworkPolicy egress rules (and FQDN-capable policies if using Cilium or newer features).
- **Metadata protection:** limit IMDS from pods (hop limit 1); see [064](../064-eks-node-groups-and-fargate/README.md).
- **Auditing:** VPC Flow Logs (with pod IPs), ELB access logs to S3, CloudTrail for load balancer API calls.
- **Cluster endpoint:** private endpoint where possible; this is the control plane API path, separate from application ingress.

### HA and DR

- Spread across **3 AZs**; ALB and NLB are multi-AZ by design. Enable ALB **cross-zone load balancing** (on by default for ALB) and consider NLB cross-zone trade-offs (data transfer cost versus even distribution).
- Use `topologySpreadConstraints` to avoid all replicas in one AZ, and **topology-aware routing** (`service.kubernetes.io/topology-mode: Auto`) to prefer same-AZ endpoints when capacity allows, reducing cross-AZ cost and latency.
- **Multi-Region:** Route 53 health checks with failover or latency records, or **AWS Global Accelerator** in front of regional ALBs/NLBs. Each Region has its own cluster and IP plan.
- **Capacity of the data path:** ALBs scale automatically but not instantly for sudden 10x spikes; pre-warm by contacting AWS support for known events, or use CloudFront.
- **DNS** is a dependency inside the cluster: run at least 2 CoreDNS replicas across AZs, with PodDisruptionBudgets, and autoscale.

### Cost levers

1. **Share ALBs** across Ingresses (`group.name`) instead of one per Service.
2. **VPC endpoints** instead of NAT for S3 (gateway endpoint is free), ECR, STS and logs.
3. **Same-AZ traffic:** topology-aware routing, AZ-local NAT gateways, cache layers per AZ.
4. **Right-size NAT:** per-AZ NAT gateways cost hourly each; for dev, use one NAT; for prod weigh resilience.
5. **Avoid public IPv4** where possible (IPv6, private load balancers).
6. **IPv6 egress-only** paths reduce NAT processing for IPv6-capable traffic.
7. **Compression and caching** (CloudFront) reduce LCU and transfer.
8. **Delete unused load balancers** left behind by deleted Services/Ingresses.

### Quotas and limits to check (verify in Service Quotas / ELB quotas docs)

- ALB: rules per ALB, targets per target group, listeners per ALB, number of ALBs per Region, certificates per listener.
- NLB: targets per NLB, listeners.
- EC2: ENIs per instance by type, IPv4 addresses per ENI; branch ENIs for pod security groups.
- VPC: secondary CIDR blocks per VPC, routes per route table, security group rules per group and groups per ENI (default five).
- EKS: Kubernetes service limits (for example ClusterIPs bounded by service CIDR), Ingress rule counts.
- CoreDNS and kube-proxy performance thresholds (iptables mode degrades with thousands of Services; use IPVS or an eBPF dataplane in very large clusters).

### When NOT to use the default approach

- **Do not use the default secondary-IP mode on tiny nodes** in dense clusters.
- **Do not expose pods with NodePort/instance mode** just for simplicity in production; use IP mode.
- **Do not put one ALB per microservice** without grouping.
- **Do not rely only on NetworkPolicy** for compliance where VPC-level controls are mandated; combine with security groups and segmentation.
- **Skip a service mesh** if you only need TLS to the edge and basic routing.
- **Skip EKS networking complexity** entirely if [ECS](../061-ecs-overview/README.md) or App Runner satisfies the use case.

### Alternatives and cross-cloud equivalents

| | AWS EKS | Google GKE | Azure AKS |
|---|---|---|---|
| Pod networking | VPC CNI (VPC-native IPs), Cilium optional | VPC-native alias IPs, Dataplane V2 (Cilium) | Azure CNI, Azure CNI Overlay, Cilium |
| HTTP load balancer | ALB via controller | Google Cloud Load Balancer via GKE Ingress/Gateway | Application Gateway for Containers |
| L4 load balancer | NLB | Network LB | Azure Load Balancer |
| Managed service networking | VPC Lattice | Cloud Service Mesh | Istio add-on / Azure Service Mesh |

### Anti-patterns

1. **Tiny subnets** (/24 for hundreds of pods) and no IP monitoring.
2. **One ALB per Ingress/service** and surprise hourly bills.
3. **Instance target type** with `externalTrafficPolicy` confusion and extra hops.
4. **Open node security groups** (0.0.0.0/0 on NodePorts).
5. **No default-deny policy**, so any compromised pod can scan the cluster.
6. **Single NAT gateway for all AZs** in production (single point of failure and cross-AZ charges) or no VPC endpoints.
7. **Ignoring DNS scaling**.
8. **Changing VPC CNI settings by hand** on a managed add-on and losing them on upgrade.
9. **Using Classic Load Balancers** (legacy provider) for new Services.
10. **Hard-coded pod IPs** anywhere.

---

## 🌍 Real-world example

**Story:** A media company runs 120 microservices on EKS with a 10.0.0.0/16 VPC shared with other teams. After 9 months, new pods start failing with `failed to assign an IP address to container`, and a launch event is in 2 weeks.

```mermaid
flowchart LR
  A[Diagnose subnet free IPs per AZ] --> B[Add secondary CIDR 100.64.0.0/16 to VPC]
  B --> C[Create 3 pod subnets /18 and ENIConfig per AZ]
  C --> D[Enable custom networking and prefix delegation]
  D --> E[Roll nodes with blue green node groups]
  E --> F[Share ALBs via group.name and add VPC endpoints]
```

**Numbers and reasoning:**

- **Diagnosis:** `aws ec2 describe-subnets` showed two of three node subnets (/24, 251 usable IPs) with under 10 free addresses. At 29 pods per `m5.large`, nodes were reserving whole warm ENIs, so IPs were consumed faster than pods needed.
- **Fix:** added secondary CIDR `100.64.0.0/16` and three /18 pod subnets (about 16,000 IPs each). Enabled **custom networking** (pods use the new subnets, nodes stay in the old ones) and **prefix delegation**, so pod density rose from 29 to about 110 per node, and the node count for the same pods dropped by about 40 percent.
- **Rollout:** new node groups with the settings, old groups cordoned and drained (PodDisruptionBudgets honoured); done in two nights.
- **Cost:** moving from 60 ALBs (one per service, about $16 per month each at the base hourly rate before LCUs, check pricing) to 6 shared ALBs removed over $800 a month in base charges. Adding S3 gateway and ECR/STS interface endpoints cut NAT data processing by about half.
- **Resilience:** three per-AZ NAT gateways, topology-aware routing for chatty services reduced cross-AZ transfer, and a default-deny policy plus allow rules per namespace limited blast radius.

---

## 🧹 Clean up

Delete Kubernetes resources that created AWS load balancers **before** deleting the cluster, or the ALB, target groups and security groups can be orphaned and keep billing:

```bash
kubectl -n demo delete ingress web
kubectl -n demo delete service web
kubectl delete namespace demo
kubectl get svc,ingress -A                    # confirm no LoadBalancer or Ingress remains
aws elbv2 describe-load-balancers --region us-east-1 --query 'LoadBalancers[].LoadBalancerName'   # confirm the ALB is gone
eksctl delete cluster --name my-eks --region us-east-1
```

Also remove any VPC endpoints, NAT gateways, extra CIDR blocks and Elastic IPs you created for experiments, and Route 53 records created by ExternalDNS.

---

## ⚠️ Common mistakes

1. Not tagging subnets (`kubernetes.io/role/elb`, `internal-elb`), so the controller cannot place the load balancer.
2. Running out of pod IPs because subnets were too small.
3. Deleting the cluster without deleting load balancers first.
4. Using instance target mode where IP mode is needed (and on Fargate).
5. One ALB per service.
6. Applying a default-deny NetworkPolicy without allowing DNS.
7. Editing VPC CNI settings that the add-on overwrites.
8. Forgetting the node and pod security group rules for databases.
9. Assuming ClusterIPs are reachable from outside the cluster.
10. No `preStop` or readiness gates, causing dropped requests on rollouts.

---

## ✅ Check yourself

**Beginner**

1. How does a pod get an IP address on EKS by default?
2. What does a Kubernetes Service give you?
3. Which AWS load balancer does an Ingress create, and which does a Service of type LoadBalancer create?

<details><summary>Answers</summary>

1. The Amazon VPC CNI assigns a real private IP from a VPC subnet, taken from IPs attached to the node's ENIs.
2. A stable virtual IP and DNS name that load balances across the healthy pods selected by labels.
3. An Ingress creates an ALB; a Service of type LoadBalancer creates an NLB (with the AWS Load Balancer Controller).
</details>

**Architect**

4. Your cluster is running out of IPs but you cannot renumber the VPC. What are your options and trade-offs?
5. Design ingress for 30 services, some public APIs with WAF, some internal-only, with cost control.

<details><summary>Answers</summary>

4. Add non-routable secondary CIDR (for example 100.64.0.0/16) with custom networking and ENIConfig; enable prefix delegation to increase density and reduce ENI use; enhanced subnet discovery with new tagged subnets; tune warm pool as a stopgap; long-term, IPv6 for new clusters. Trade-offs: extra configuration, first ENI unused for pods, rolling nodes required, Nitro-only prefix delegation.
5. Two ALB groups (public with WAF, internal) using `group.name`; per-service routing via host/path; ACM certificates; internal APIs on an internal ALB; consider CloudFront in front of public ALB; target-type IP; readiness gates; ExternalDNS for records; monitor LCUs. Shared ALBs reduce hourly cost, while the two-group split keeps WAF and exposure boundaries clear.
</details>

---

## 🎤 Interview questions

1. **How does the VPC CNI differ from overlay networks?**
   <details><summary>Answer</summary>It assigns real VPC IPs to pods (no encapsulation), so security groups, flow logs and routing work natively, but IP address space must be planned and pod density depends on ENI/IP limits unless using prefix delegation, IPv6 or custom networking.</details>
2. **What does the AWS Load Balancer Controller do?**
   <details><summary>Answer</summary>It watches Ingress, Service (LoadBalancer) and Gateway API resources and provisions and configures ALBs and NLBs with listeners, target groups and registered pod IPs, keeping them in sync as pods change.</details>
3. **Instance versus IP target mode?**
   <details><summary>Answer</summary>Instance mode targets node ports and adds a kube-proxy hop; IP mode targets pod IPs directly, with fewer hops, better health checking, and it is required for Fargate.</details>
4. **How do you restrict pod-to-pod and pod-to-database traffic?**
   <details><summary>Answer</summary>NetworkPolicy (default-deny plus allow rules) inside the cluster, and security groups for pods (or node security groups) for VPC resources like RDS.</details>
5. **What causes intermittent DNS errors in a busy cluster and how do you fix them?**
   <details><summary>Answer</summary>CoreDNS overload, conntrack races, and high `ndots` lookups. Scale CoreDNS, use NodeLocal DNSCache, reduce ndots or use FQDNs, and spread replicas across AZs.</details>
6. **How can you reduce NAT gateway cost in EKS?**
   <details><summary>Answer</summary>Use VPC endpoints (S3 gateway endpoint is free), keep traffic same-AZ with per-AZ NATs, use IPv6 egress-only, cache images in ECR, and avoid unnecessary internet pulls.</details>

---

## 📚 Official docs

- [AWS Load Balancer Controller on EKS](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html)
- [EKS best practices: optimizing IP address utilization](https://docs.aws.amazon.com/eks/latest/best-practices/ip-opt.html)
- [Fargate considerations (EKS)](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html)
- [Amazon VPC CNI](https://docs.aws.amazon.com/eks/latest/userguide/managing-vpc-cni.html)

---

## 🔗 Related topics

- Previous: [064 EKS node groups and Fargate](../064-eks-node-groups-and-fargate/README.md)
- Next: [066 EKS storage](../066-eks-storage/README.md)
- Related: [063 EKS overview and architecture](../063-eks-overview-and-architecture/README.md), [067 EKS security: IRSA and Pod Identity](../067-eks-security-irsa-and-pod-identity/README.md), [060 ECR](../060-ecr/README.md), [061 ECS overview](../061-ecs-overview/README.md)
