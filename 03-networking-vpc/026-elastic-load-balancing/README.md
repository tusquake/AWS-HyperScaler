# 026. Elastic Load Balancing (ALB, NLB, GWLB)

> Elastic Load Balancing spreads incoming traffic across many servers or containers, checks which ones are healthy, and gives clients one stable address. Use it in front of any app that runs on more than one target.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~75 min | **Cost to practice:** roughly $0.50-$1.50 if you keep a load balancer and one small instance for about an hour (delete both at the end; check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Picture a **busy restaurant with a host at the door**. Guests (requests) arrive in a stream. The host does not cook. The host looks at which waiters (servers) are free and healthy, and sends each guest to a table. If a waiter faints, the host stops sending guests there. If a rush arrives, the manager adds more waiters and the host starts using them.

Guests only ever know "the restaurant door". They never need to know how many waiters there are.

| Restaurant analogy | Load balancer term |
|---|---|
| The host at the door | The **load balancer** |
| Guests arriving | **Requests / connections** |
| Waiters | **Targets** (EC2 instances, containers, IPs, Lambda) |
| "Table for 4 at the window" rule | **Listener rule** (path, host, header) |
| A team of waiters for the same section | **Target group** |
| Host peeks to see a waiter is awake | **Health check** |
| Host stops seating at a sick waiter | **Unhealthy target removed from rotation** |
| The sign "Open 11am-10pm, port 443" | **Listener** (protocol and port) |

> 💡 **Where the analogy breaks:** a real host is one person. A load balancer is a **fleet of nodes** that AWS runs in each Availability Zone (AZ) you enable. The single DNS name you get actually points to several IP addresses, and AWS adds or removes nodes as your traffic changes.

---

## 🤔 Why does this exist?

- **One server is a single point of failure.** Two servers behind one front door survive one failure.
- **One server has a ceiling.** Spreading load lets you add capacity by adding targets (scale out).
- **Clients need one stable name.** Servers come and go (Auto Scaling, deployments). The load balancer name stays.
- **TLS (Transport Layer Security, the "S" in HTTPS) is painful to do on every server.** The load balancer can hold the certificate and decrypt once.
- **Smart routing.** Send `/api/*` to one service and `/images/*` to another, using one domain.
- **Safe deployments.** Shift traffic slowly to a new version (weighted routing) or drain old servers gracefully.

---

## ⚡ In one minute

- **Elastic Load Balancing (ELB)** is a family of four load balancers: **ALB**, **NLB**, **GWLB** and the old **CLB**.
- **ALB (Application Load Balancer)** works at Layer 7 (HTTP/HTTPS/gRPC). It understands URLs, hosts and headers.
- **NLB (Network Load Balancer)** works at Layer 4 (TCP/UDP/TLS). Very fast, static IPs, keeps the client IP.
- **GWLB (Gateway Load Balancer)** is for plugging in security appliances (firewalls, inspection) transparently.
- **CLB (Classic Load Balancer)** is the legacy one. Do not use it for new work.
- Every load balancer has **listeners** (port and protocol), **rules**, and **target groups** with **health checks**.
- You pay per hour the load balancer exists plus a usage unit (LCU for ALB, NLCU for NLB, GLCU for GWLB). Check the pricing page for current rates.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Layer 4 / Layer 7** | Layers of the network model. L4 sees IP addresses and ports (TCP/UDP). L7 sees the actual HTTP request (URL, headers) |
| **Listener** | A process that listens on a protocol and port (for example HTTPS on 443) and decides what to do with each request |
| **Rule** | An "if this, then that" inside an ALB listener (if path is `/api/*`, forward to group A) |
| **Target** | The thing that receives traffic: an instance ID, an IP address, a Lambda function, or (for NLB) an ALB |
| **Target group** | A named set of targets plus the health check settings and protocol/port to reach them |
| **Health check** | A small periodic request to each target to decide if it is healthy |
| **Cross-zone load balancing** | Whether a node in one AZ may send traffic to targets in other AZs |
| **Deregistration delay** | How long the LB waits for in-flight requests to finish before fully removing a target (default 300 seconds) |
| **Idle timeout** | How long an ALB keeps a quiet connection open (default 60 seconds) |
| **Sticky sessions** | Sending the same client to the same target (using a cookie) |
| **SNI (Server Name Indication)** | A TLS feature letting one listener serve many certificates for many domain names |
| **LCU / NLCU / GLCU** | Load Balancer Capacity Unit: the usage measure you are billed on |
| **ACM (AWS Certificate Manager)** | Service that issues and renews TLS certificates for free for use with AWS services |
| **ENI** | Elastic Network Interface, a virtual network card. LB nodes use ENIs in your subnets |
| **Scheme** | `internet-facing` (public IPs) or `internal` (private IPs only) |

---

## 🟢 Level 1 - Beginner: the basics

### How a load balancer works under the hood

Understand five moving parts and everything else is detail.

1. **DNS name.** When you create a load balancer you get a name like `my-alb-1234567890.us-east-1.elb.amazonaws.com`. DNS (Domain Name System, the internet phone book) answers this name with the IP addresses of the load balancer nodes. You usually put your own friendly name (`www.example.com`) in front using an Alias record in Route 53 (see [025-route53](../025-route53/README.md)).
2. **Nodes in your subnets.** For each AZ you enable, AWS places a load balancer node inside a subnet you choose. Each node has an IP. Clients may connect to any of them. This is why you must give the load balancer **at least two subnets in two AZs** for resilience.
3. **Listener.** A node accepts a connection on a port. For HTTPS it finishes the TLS handshake with your certificate.
4. **Rule evaluation and target choice.** The listener applies rules (ALB) or just forwards (NLB). It picks a target from the target group. ALB uses **round robin** by default (take turns) or **least outstanding requests**. NLB uses a flow hash (same connection goes to the same target).
5. **Health checks.** In the background, each node calls each target every N seconds (default 30 for ALB). After a few failures in a row the target is marked unhealthy and is skipped. After a few successes it comes back.

```mermaid
flowchart LR
    U["Users"] --> D["DNS name of the LB"]
    D --> N1["LB node<br/>AZ a"]
    D --> N2["LB node<br/>AZ b"]
    N1 --> T1["Target 1<br/>AZ a"]
    N1 --> T2["Target 2<br/>AZ b"]
    N2 --> T1
    N2 --> T2
    N1 -.->|"health check"| T1
    N2 -.->|"health check"| T2
```

### The four types in one table

| Type | Layer | Protocols | Typical use |
|---|---|---|---|
| **ALB** | 7 | HTTP, HTTPS, gRPC, WebSocket | Websites, APIs, microservices, containers |
| **NLB** | 4 | TCP, UDP, TLS | Extreme performance, static IPs, non-HTTP protocols, PrivateLink services |
| **GWLB** | 3 (IP packets) | GENEVE tunnel on UDP 6081 | Third-party firewalls, intrusion detection, deep packet inspection |
| **CLB** | 4 and 7 (basic) | HTTP, HTTPS, TCP, SSL | Legacy only (EC2-Classic era). Migrate away |

> GENEVE (Generic Network Virtualization Encapsulation) is a tunnel format. GWLB wraps each packet in it so an appliance receives the original packet untouched.

### Internet-facing vs internal

- **Internet-facing:** nodes get public IPs. Must sit in **public subnets** (subnets with a route to an internet gateway, see [022-subnets-route-tables-and-gateways](../022-subnets-route-tables-and-gateways/README.md)).
- **Internal:** nodes get private IPs only. Used for service-to-service traffic inside your VPC (Virtual Private Cloud, your private network, see [021-vpc](../021-vpc/README.md)).

Targets normally live in **private subnets**. The load balancer is the only door.

### Target types (ALB and NLB)

| Target type | What you register | Notes |
|---|---|---|
| `instance` | EC2 instance IDs | Traffic goes to the instance primary network interface |
| `ip` | IP addresses | Works for containers (ECS awsvpc, EKS pods), on-prem servers over VPN or Direct Connect |
| `lambda` | One Lambda function | ALB only. The LB invokes the function with the request as JSON |
| `alb` | An ALB | NLB only. Gives an ALB a static IP in front |

### First hands-on: an ALB in front of one web server

**Cost:** an ALB bills per hour plus usage; one t3.micro or t4g.micro bills per hour (free-tier or free-plan credits may cover part of it for newer accounts). Total for an hour is small. Clean up at the end. **Region:** `us-east-1` for all examples.

**Prerequisites:** a VPC with two public subnets in two AZs and an EC2 instance running a web server on port 80 (use the default VPC and the instance from [034-ec2](../../04-compute/034-ec2/README.md) if you have not done this yet). Names below are placeholders.

**Console steps**

1. Open **EC2, Load Balancers, Create load balancer**.
2. Choose **Application Load Balancer, Create**.
3. Name `demo-alb`, scheme **Internet-facing**, IP type **IPv4**.
4. Network mapping: pick your VPC and **two AZs** with public subnets.
5. Security group: create `alb-sg` allowing inbound **TCP 80** from `0.0.0.0/0`.
6. Listeners: **HTTP : 80**. Under default action choose **Create target group**.
7. Target group: type **Instances**, name `demo-tg`, protocol HTTP port 80, health check path `/`. Click **Next**, select your instance, **Include as pending below**, **Create target group**.
8. Back on the ALB page, refresh and select `demo-tg`. Click **Create load balancer**.
9. Wait 2-3 minutes until state is **Active**. In the target group, wait for the target to show **healthy**.
10. Copy the **DNS name** and open `http://<dns-name>` in a browser.

✅ You should see your web page. Refreshing keeps working. If you stop the instance, you will see a **503 Service Temporarily Unavailable** because no healthy target is left.

**Same with commands**

```bash
# IDs below are placeholders. Replace them with yours.
aws elbv2 create-target-group \
    --name demo-tg --protocol HTTP --port 80 \
    --vpc-id vpc-0abc123def456789a \
    --target-type instance \
    --health-check-path / \
    --region us-east-1

aws elbv2 create-load-balancer \
    --name demo-alb --type application --scheme internet-facing \
    --subnets subnet-0aaa1111bbb22222c subnet-0ddd3333eee44444f \
    --security-groups sg-0123456789abcdef0 \
    --region us-east-1

aws elbv2 register-targets \
    --target-group-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/demo-tg/0123456789abcdef \
    --targets Id=i-0123456789abcdef0

aws elbv2 create-listener \
    --load-balancer-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/demo-alb/0123456789abcdef \
    --protocol HTTP --port 80 \
    --default-actions Type=forward,TargetGroupArn=arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/demo-tg/0123456789abcdef

aws elbv2 describe-target-health \
    --target-group-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/demo-tg/0123456789abcdef
```

**What just happened?**

- You created a **target group** (a list of servers plus how to check them).
- You created the **ALB** with nodes in two subnets.
- You added a **listener** that forwards everything on port 80 to the target group.
- The ALB started health-checking the instance. Once it passed twice (default), it began receiving traffic.
- The **instance security group** must allow traffic from `alb-sg` on port 80. A good habit is to reference the ALB security group instead of an IP range (see [023-security-groups-and-nacls](../023-security-groups-and-nacls/README.md)).

If the target stays **unhealthy**, the usual causes are: the instance security group blocks the ALB, the web server is not running, or the health check path returns something other than 200.

---

## 🟡 Level 2 - Practitioner: using it for real

### Inside an ALB request, step by step

1. Client resolves the DNS name, opens TCP to a node, and sends a TLS ClientHello.
2. The listener picks a certificate using SNI and completes TLS.
3. The ALB reads the HTTP request and evaluates **rules in priority order** (lowest number first). The first match wins. The default rule is last.
4. Action runs: forward, redirect, fixed response, or authenticate (OIDC or Cognito) then forward.
5. The ALB opens (or reuses) a separate connection to the chosen target and forwards the request, adding headers such as `X-Forwarded-For` (client IP), `X-Forwarded-Proto` and `X-Amzn-Trace-Id`.
6. The response comes back through the ALB to the client.

Key consequence: **the target sees the ALB IP, not the client IP**, unless it reads `X-Forwarded-For`. With NLB the client IP is preserved for instance targets by default.

### Listener rules: conditions and actions

| Condition | Example |
|---|---|
| Path | `/api/*` |
| Host header | `shop.example.com` |
| HTTP header | `User-Agent: *Mobile*` |
| Query string | `?version=2` |
| HTTP method | `POST` |
| Source IP | `10.0.0.0/8` |

| Action | Use |
|---|---|
| `forward` | Send to one or several target groups (optionally weighted) |
| `redirect` | HTTP to HTTPS, or old URL to new URL (301/302) |
| `fixed-response` | Return a custom 200/403/503 page |
| `authenticate-oidc` / `authenticate-cognito` | Make users log in before reaching the app |

Redirect HTTP to HTTPS (very common):

```bash
aws elbv2 modify-listener \
    --listener-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:listener/app/demo-alb/0123456789abcdef/0123456789abcdef \
    --default-actions 'Type=redirect,RedirectConfig={Protocol=HTTPS,Port=443,StatusCode=HTTP_301}'
```

Path-based routing rule:

```bash
aws elbv2 create-rule \
    --listener-arn <listener-arn> \
    --priority 10 \
    --conditions Field=path-pattern,Values='/api/*' \
    --actions Type=forward,TargetGroupArn=<api-target-group-arn>
```

ALB also supports header and URL rewrite features in recent releases. Check the ALB user guide for the current list before relying on them.

### HTTPS with ACM

1. Request a public certificate in ACM for `www.example.com` in the **same region** as the ALB (see [098-acm-certificates](../../11-security/098-acm-certificates/README.md)).
2. Validate by DNS (ACM gives you a CNAME record to add; Route 53 can add it in one click).
3. Add an **HTTPS : 443** listener, select the certificate, choose a **security policy**.

The security policy decides which TLS versions and ciphers are allowed. Choose one of the current recommended policies (the ELB docs list them, including TLS 1.3 policies). Avoid old policies that allow TLS 1.0/1.1. One listener can hold many certificates (SNI picks the right one).

### Target group settings that matter

| Setting | Default | What it does |
|---|---|---|
| Health check interval | 30 s (ALB) | How often each node checks |
| Healthy threshold | 5 (ALB) | Successes needed to become healthy |
| Unhealthy threshold | 2 (ALB) | Failures needed to become unhealthy |
| Health check timeout | 5 s | Time to wait for a reply |
| Success codes | 200 | HTTP codes that mean healthy (can be `200-399`) |
| Deregistration delay | 300 s | Drain time. Lower it (30-60 s) for fast-deploying stateless APIs |
| Slow start | off | Ramp up traffic to a new target over 30-900 s |
| Stickiness | off | Keep a client on one target (load-balancer cookie or app cookie) |
| Routing algorithm | round robin | Alternatives: least outstanding requests, weighted random |

Rule of thumb: make the health check test something **meaningful but cheap** (`/healthz` that checks the app is up). A check that also checks the database can cause an outage of everything when the database blips. Keep deep checks out of the LB health check.

### Cross-zone load balancing

| | ALB | NLB | GWLB |
|---|---|---|---|
| Default | **On** (always on at the LB level) | **Off** | **Off** |
| Cross-AZ data charge when on | No charge for ALB | You pay inter-AZ data transfer | You pay inter-AZ data transfer |

With cross-zone **off**, each node only sends to targets in its own AZ. If AZ a has 2 targets and AZ b has 8, AZ a targets get 50% of traffic. Keep target counts equal per AZ, or turn cross-zone on.

### Mini scenario 1: one domain, three services (ALB)

`shop.example.com` has a web frontend, an API and an admin site.

1. One ALB, one HTTPS listener.
2. Rule 10: path `/api/*` forwards to `api-tg`.
3. Rule 20: path `/admin/*` forwards to `admin-tg`, and also requires source IP in the office range.
4. Default: forward to `web-tg`.

Result: one certificate, one public IP set, three independently scaled services. ECS and EKS can register containers into these target groups automatically (see [061-ecs-overview](../../06-containers-and-kubernetes/061-ecs-overview/README.md) and [065-eks-networking-and-ingress](../../06-containers-and-kubernetes/065-eks-networking-and-ingress/README.md)).

### Mini scenario 2: blue/green with weighted target groups

```bash
aws elbv2 modify-listener \
    --listener-arn <listener-arn> \
    --default-actions '[{"Type":"forward","ForwardConfig":{"TargetGroups":[{"TargetGroupArn":"<blue-arn>","Weight":90},{"TargetGroupArn":"<green-arn>","Weight":10}]}}]'
```

Start at 90/10, watch errors, move to 50/50 then 0/100. Roll back by flipping weights. This is instant because only the LB rule changes.

### Mini scenario 3: NLB with a static IP

An external partner can only allow-list fixed IPs.

1. Create an **internet-facing NLB** and attach one **Elastic IP** per subnet (AZ).
2. Create a TCP listener on 443 and a target group of type `instance` or `ip`.
3. Give the partner the Elastic IPs. They never change, even if you replace targets.

```bash
aws elbv2 create-load-balancer \
    --name demo-nlb --type network \
    --subnet-mappings SubnetId=subnet-0aaa1111bbb22222c,AllocationId=eipalloc-0123456789abcdef0 \
                      SubnetId=subnet-0ddd3333eee44444f,AllocationId=eipalloc-0fedcba9876543210
```

NLBs now support security groups; attach one so you can control who reaches the NLB (check the NLB docs for the setting when you create it, because it must be chosen at creation time for older NLBs).

### Integrations

| Service | How it connects |
|---|---|
| **Auto Scaling groups** | Attach a target group to the ASG. New instances register themselves (see [041-auto-scaling-groups](../../04-compute/041-auto-scaling-groups/README.md)) |
| **ECS / EKS** | Services and the AWS Load Balancer Controller register tasks and pods as `ip` targets |
| **WAF** | Attach a web ACL to an ALB to block SQL injection, bots, bad IPs (see [099-waf-and-shield](../../11-security/099-waf-and-shield/README.md)) |
| **ACM** | Free managed certificates with auto-renewal |
| **Route 53** | Alias record to the LB DNS name (no charge for alias queries to AWS resources) |
| **CloudFront** | Put a CDN in front of an ALB for caching and global edge presence (see [027-cloudfront-and-global-accelerator](../027-cloudfront-and-global-accelerator/README.md)) |
| **PrivateLink** | An NLB (or GWLB) is the front of an endpoint service (see [030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md)) |
| **S3** | Access logs delivered to an S3 bucket |
| **CloudWatch** | Metrics and alarms |

### Pricing model (what you pay for)

- **Hourly charge** for each load balancer (or part of an hour).
- **Capacity unit charge** per hour, based on the **highest** of several dimensions (new connections, active connections, bytes processed, rule evaluations for ALB). This unit is the LCU (ALB), NLCU (NLB) or GLCU (GWLB).
- **Public IPv4 addresses** are billed per hour for every public IP including those on internet-facing LB nodes (since 2024). Check the pricing page.
- **Data transfer** out to the internet and across AZs/regions follows normal EC2 data transfer rates.
- **Free tier / free plan:** historically 750 hours per month of one LB for the first 12 months. For new accounts after mid-2025 the free plan works with credits. Confirm on the current Free Tier page.

Levers: delete idle LBs (a forgotten one costs a steady amount each month), share one ALB across many services using host/path rules, avoid cross-AZ traffic for NLB, use IP-based targets close to the LB.

### Monitoring and logs

| Signal | Where | What to watch |
|---|---|---|
| `HTTPCode_ELB_5XX_Count` | CloudWatch (AWS/ApplicationELB) | The LB itself failed (502/503/504) |
| `HTTPCode_Target_5XX_Count` | CloudWatch | Your app returned 5xx |
| `TargetResponseTime` | CloudWatch | Latency from LB to target |
| `HealthyHostCount`, `UnHealthyHostCount` | CloudWatch | Per target group |
| `RejectedConnectionCount` | CloudWatch | LB hit a limit |
| **Access logs** | S3 (turn on in attributes) | Each request, client IP, status, latency |
| **Connection logs** | S3 | TLS details of each connection |

Turn on access logs:

```bash
aws elbv2 modify-load-balancer-attributes \
    --load-balancer-arn <alb-arn> \
    --attributes Key=access_logs.s3.enabled,Value=true Key=access_logs.s3.bucket,Value=my-bucket-123 Key=access_logs.s3.prefix,Value=alb
```

The bucket needs a policy allowing the regional ELB log delivery principal. The console can create it for you. Query the logs with Athena (see [108-athena-and-glue](../../13-data-and-analytics/108-athena-and-glue/README.md)).

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| **502 Bad Gateway** | Target closed the connection or sent a malformed reply | Check app logs. Make target keep-alive timeout **longer** than the ALB idle timeout (60 s) |
| **503 Service Unavailable** | No healthy targets (or empty target group) | Fix health check or start targets |
| **504 Gateway Timeout** | Target did not answer in time | Check target load, security group, route; raise idle timeout if the request is legitimately slow |
| **Target "unhealthy: Health checks failed"** | Wrong port or path, or SG blocks the ALB | Allow ALB SG on the target SG; test the path with curl from inside the VPC |
| **Timeout from the internet** | LB SG blocks 80/443, or LB is internal, or subnets are private | Check scheme, SG, and that subnets have an internet gateway route |
| **Client IP shows as LB IP** | Normal for ALB | Read `X-Forwarded-For` |
| **Uneven load across AZs** | Cross-zone off (NLB) or unequal targets | Turn on cross-zone or balance targets |
| **Error "too many rules"** | Rule quota reached | Consolidate rules or ask for a quota increase |

---

## 🔴 Level 3 - Architect: designing with it

### Choosing the right load balancer

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **ALB** | Content routing, WAF, auth, gRPC, WebSocket, Lambda targets, weighted routing | No static IP, higher per-request latency than NLB, HTTP-family only | Almost every web app, API, microservice |
| **NLB** | Millions of requests per second class throughput, very low latency, static/Elastic IPs per AZ, preserves source IP, TCP/UDP/TLS, PrivateLink front | No content routing, no WAF directly, cross-AZ costs when cross-zone is on | Non-HTTP protocols (databases, game servers, MQTT), static IP needs, PrivateLink service, ultra-low latency |
| **GWLB** | Scales and health-checks third-party inspection appliances transparently | Needs appliances and routing design, extra hops, extra cost | Central inspection of traffic (firewalls, IDS) |
| **NLB in front of ALB** | Static IPs plus L7 features | Extra hop and cost | Partner requires fixed IPs but you need path routing |
| **Global Accelerator + ALB** | Two static anycast IPs, fast failover across regions | Extra per-hour and data fee | Global TCP/UDP apps and multi-region active/active |
| **CloudFront + ALB** | Caching, DDoS absorption at the edge, TLS close to users | Caches need design | Public content-heavy sites |
| **API Gateway instead** | Per-request pricing, throttling, API keys, usage plans | Request-based cost, timeouts | Serverless APIs and public API products |
| **Service mesh / VPC Lattice** | Service-to-service routing, auth, across VPCs and accounts | Newer, different model | Internal microservice networking |

### Design patterns

1. **Public edge pattern:** Route 53 to CloudFront to ALB (internet-facing, locked down) to targets in private subnets. Lock the ALB so only CloudFront can reach it (use the CloudFront managed prefix list in the ALB security group, or a CloudFront VPC origin so the ALB can stay internal).
2. **Two-tier internal:** public ALB for the frontend, **internal ALB** for backend services. The backend SG only allows the frontend SG.
3. **Hybrid targets:** register on-prem IPs as `ip` targets over VPN or Direct Connect to migrate gradually (weighted between cloud and on-prem target groups).
4. **Centralized inspection:** a dedicated inspection VPC with GWLB and firewall appliances, attached to Transit Gateway (see [029-transit-gateway](../029-transit-gateway/README.md)). Traffic is steered with routes through **GWLB endpoints**.
5. **Static front with L7 behind:** NLB with ALB target type.

### High availability, SLA and failure modes

- Use **at least two AZs**. The LB itself is regional and highly available; AWS publishes a service level agreement for ELB (a monthly uptime percentage; check the current SLA page for the number).
- **Health checks decide failover**, not DNS. When a target fails, nodes stop using it in seconds (interval times threshold).
- **AZ failure:** unhealthy targets in the dead AZ are removed. DNS stops returning node IPs for an AZ with no healthy targets (when cross-zone is off the ALB node can also be removed from DNS). Make sure the remaining AZs can absorb 100% of the load (over-provision N+1, a rule of "can I lose one AZ?").
- **Pre-warming:** ALB scales automatically but a huge sudden spike (a flash sale) can outrun scaling. You may see 503s. Ask AWS Support to prepare capacity, or use **LCU reservation** (a feature to pre-reserve capacity; check the docs for availability).
- **Multi-region:** ELB is regional. For cross-region failover use Route 53 health checks and failover or latency routing, or Global Accelerator.
- **Deployments:** use connection draining (deregistration delay) and slow start. Set the delay to your longest normal request.

### Security and IAM

- **Security groups:** LB SG allows 80/443 from the world (or from CloudFront). Target SG allows traffic **only from the LB SG**.
- **TLS:** end-to-end TLS (LB to target over HTTPS) if compliance demands it; ALB does not validate target certificates, so self-signed certs on targets work. Use mutual TLS (mTLS) on ALB when clients must present certificates (verify mode and trust store).
- **WAF and Shield:** WAF on the ALB; Shield Standard is automatic and free for DDoS (Distributed Denial of Service) protection at L3/L4. Shield Advanced is paid.
- **Authenticate at the edge:** ALB OIDC or Cognito actions offload login from apps.
- **Block bad requests:** enable `routing.http.drop_invalid_header_fields.enabled` and configure desync mitigation mode (`defensive` or `strictest`) to defend against HTTP request smuggling.
- **IAM for people and tools:** least privilege on `elasticloadbalancing:*` actions. Separate "who can change listeners and rules" from "who can register targets". The service-linked role `AWSServiceRoleForElasticLoadBalancing` is created for you.
- **Deletion protection** on production load balancers. Tag everything.
- **Access logs and CloudTrail** for audit (see [092-cloudtrail](../../10-observability/092-cloudtrail/README.md)).

### Networking details to remember

- The LB needs **free IP addresses** in each subnet (ALB wants at least 8 free IPs per subnet; use a `/27` or larger). Running out of IPs blocks scaling.
- NLB with `instance` targets preserves the client IP. With `ip` targets, preservation depends on settings; plan your security groups accordingly.
- ALB to target traffic uses the LB's private IPs. Allow the LB SG (not a CIDR) on the target.
- **Hairpinning:** an NLB target cannot always connect to itself via the same NLB when client IP preservation is on. Test this when targets call each other through the NLB.
- IPv6 and dualstack are supported on ALB and NLB. Plan address families early.

### Quotas and limits (defaults; many can be raised, always check Service Quotas)

| Item | Typical default |
|---|---|
| ALBs per region | 50 |
| NLBs per region | 50 |
| Listeners per ALB | 50 |
| Rules per ALB listener (not counting default) | 100 |
| Target groups per region | 3000 |
| Targets per ALB | 1000 |
| Certificates per ALB listener (beyond default) | 25 |
| Targets per NLB per AZ | 500 |

These numbers shift over time. Open **Service Quotas, Elastic Load Balancing** to see the live values for your account.

### Cost levers

- Consolidate many small ALBs into one with host/path rules (watch quotas and blast radius).
- Turn on cross-zone only where it matters (NLB), or keep target counts balanced.
- Remove unused LBs (no targets, no traffic). Tag and review monthly.
- Count public IPv4 charges. Use internal LBs where the client is inside AWS.
- A single oversized rule set raises LCU. Keep rules simple and ordered by frequency.

### When NOT to use ELB

- A single instance dev box (a load balancer costs more than the server).
- Pure serverless HTTP where API Gateway or Lambda function URLs already give a front door.
- Heavy static content globally (use CloudFront and S3 instead).
- Simple, mostly internal service discovery where **Cloud Map** or **VPC Lattice** may fit better.

### Equivalents in other clouds

| AWS | Google Cloud | Azure |
|---|---|---|
| ALB | External/Internal Application Load Balancer | Application Gateway (regional L7) |
| NLB | Network Load Balancer (passthrough) | Azure Load Balancer |
| GWLB | Service insertion with Network Connectivity/packet mirroring partners | Gateway Load Balancer |
| ALB with CloudFront | Global external Application LB (global anycast) | Front Door |

### Anti-patterns

- One AZ only. No resilience.
- Health check that hits the database (cascade failure when the database is slow).
- Targets reachable directly from the internet, bypassing WAF.
- Wide-open target security group (`0.0.0.0/0`) instead of the LB security group.
- Forgetting that the ALB idle timeout (60 s) is shorter than long uploads or reports.
- Using stickiness to hide a stateful app. Move state to a shared store (ElastiCache, DynamoDB).
- Putting the certificate on every instance instead of the LB.
- Many tiny ALBs per microservice without cost review.

---

## 🌍 Real-world example

**Story: a ticket-selling site.** Normal traffic is 300 requests per second. On sale day it spikes to 6,000 for ten minutes.

```mermaid
flowchart TB
    U["Fans worldwide"] --> CF["CloudFront"]
    CF --> ALB["ALB in 3 AZs<br/>WAF attached"]
    ALB -->|"/api/*"| API["API target group<br/>ECS tasks"]
    ALB -->|"default"| WEB["Web target group<br/>ECS tasks"]
    API --> DB["Aurora"]
```

Reasoning and numbers:

- Three AZs mean losing one AZ leaves 66% capacity. Tasks are sized so two AZs can handle the peak, so each AZ runs about 50% of what it could.
- Auto Scaling follows the **`RequestCountPerTarget`** metric so tasks are added in step with traffic.
- Because the spike is predictable, the team asks AWS to prepare ALB capacity a day before, and pre-scales ECS to the expected peak.
- Deregistration delay is set to 30 seconds (APIs are short), so deployments finish fast.
- WAF has a rate rule: more than 2,000 requests in 5 minutes from one IP is blocked. Bots are the real cost driver on sale day.
- Result: peak served with 0.02% 5xx errors, found through `HTTPCode_Target_5XX_Count`. One 502 burst earlier in testing was traced to a keep-alive timeout of 30 seconds on the app, below the ALB 60 seconds. Raising it to 75 seconds fixed it.

---

## 🧹 Clean up

Delete in this order so nothing keeps billing.

```bash
# 1. Delete the listener and load balancer
aws elbv2 delete-load-balancer \
    --load-balancer-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/demo-alb/0123456789abcdef

# 2. Wait about a minute, then delete the target group
aws elbv2 delete-target-group \
    --target-group-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/demo-tg/0123456789abcdef

# 3. Stop or terminate the demo instance
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0

# 4. Release any Elastic IPs you made for the NLB example
aws ec2 release-address --allocation-id eipalloc-0123456789abcdef0
```

Also delete the `alb-sg` security group (after the LB is gone) and the access-log bucket if you made one. If deletion protection is on, turn it off first.

---

## ⚠️ Common mistakes

- Choosing only one subnet or two subnets in the same AZ.
- Using private subnets for an internet-facing LB (it never becomes reachable).
- Forgetting the target security group rule from the LB security group.
- Health check path returning 301/302 (counts as unhealthy unless success codes allow it).
- Leaving the default 300-second deregistration delay on fast APIs, making deployments slow.
- Expecting the client IP in the app logs without reading `X-Forwarded-For`.
- Using a certificate from a different region than the load balancer.
- Leaving test LBs running (they bill every hour even with zero traffic).
- Using CLB for new systems.
- Ignoring subnet IP exhaustion (tiny `/28` subnets).

---

## ✅ Check yourself

**Beginner**

1. What is the difference between an ALB and an NLB in one sentence each?
2. What is a target group and what does a health check do?
3. Why should the load balancer use at least two subnets in two AZs?

<details><summary>Answers</summary>

1. ALB understands HTTP (URLs, hosts, headers) and routes by content. NLB moves TCP/UDP connections quickly at Layer 4 and keeps client IPs and static IPs.
2. A target group is a set of targets with a port, protocol and health check settings. The health check periodically tests each target and stops sending traffic to failed ones.
3. If one AZ fails the load balancer and targets in the other AZ keep serving. A single AZ is a single point of failure.

</details>

**Architect**

4. Your NLB targets are 2 in AZ a and 8 in AZ b with cross-zone off. What happens and how do you fix it?
5. A partner needs fixed IPs but you need path routing and WAF. Design it.

<details><summary>Answers</summary>

4. Each AZ node splits traffic only among its own targets, so AZ a targets get about half of all traffic and are overloaded while AZ b is idle. Fix by balancing targets per AZ or turning on cross-zone (accepting inter-AZ data charges).
5. Put an NLB with Elastic IPs in front, with the ALB as its target (target type `alb`). WAF is attached to the ALB. The partner allow-lists the Elastic IPs. Cost: an extra hop and the NLB charges. Alternative: Global Accelerator static anycast IPs in front of the ALB.

</details>

---

## 🎤 Interview questions

<details><summary>1. When would you choose NLB over ALB?</summary>

When you need non-HTTP protocols, static IPs, source IP preservation, extreme throughput with low latency, or a PrivateLink service front. If you need path/host routing, WAF or authentication, pick ALB.

</details>

<details><summary>2. A user gets intermittent 502 errors behind an ALB. How do you investigate?</summary>

Check `HTTPCode_ELB_5XX_Count` vs target 5XX, read ALB access logs for the `elb_status_code` and `target_status_code`, then check the app keep-alive timeout (must exceed the 60-second idle timeout), crashes or restarts, and resource exhaustion.

</details>

<details><summary>3. How does an ALB know a target is healthy and what does it do when it is not?</summary>

Each LB node sends periodic requests to the health check path. After the unhealthy threshold of failures the target is taken out of rotation; after the healthy threshold of successes it is added back. In-flight requests finish during the deregistration delay.

</details>

<details><summary>4. How do you do a canary release with an ALB?</summary>

Two target groups (stable and canary) on one listener rule with weighted forwarding, for example 95/5. Watch error and latency metrics, then shift weights gradually or roll back instantly.

</details>

<details><summary>5. What is Gateway Load Balancer for?</summary>

Transparent insertion of third-party virtual appliances (firewalls, inspection). Traffic is tunnelled in GENEVE to appliances, which are scaled and health-checked by GWLB, and returns to the original path.

</details>

<details><summary>6. How do you keep an ALB reachable only through CloudFront?</summary>

Restrict the ALB security group to the CloudFront managed prefix list and add a secret custom header the ALB rule requires, or use a CloudFront VPC origin to a private ALB. Then attach WAF at CloudFront.

</details>

---

## 📚 Official docs

- [What is Elastic Load Balancing?](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
- [Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Network Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
- [Gateway Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html)
- [Elastic Load Balancing pricing](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [aws elbv2 CLI reference](https://docs.aws.amazon.com/cli/latest/reference/elbv2/)

---

## 🔗 Related topics

- Previous: [025-route53](../025-route53/README.md)
- Next: [027-cloudfront-and-global-accelerator](../027-cloudfront-and-global-accelerator/README.md)
- Related: [023-security-groups-and-nacls](../023-security-groups-and-nacls/README.md)
- Related: [041-auto-scaling-groups](../../04-compute/041-auto-scaling-groups/README.md)
- Related: [098-acm-certificates](../../11-security/098-acm-certificates/README.md)
- Related: [099-waf-and-shield](../../11-security/099-waf-and-shield/README.md)
