# 030. PrivateLink and VPC Endpoints

> VPC endpoints let your VPC reach AWS services (and other people's services) over private IPs without using the internet. PrivateLink is the technology behind interface endpoints and for sharing your own service privately.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~65 min | **Cost to practice:** gateway endpoints are free; an interface endpoint costs about a cent or two per hour per AZ plus data (delete after the lab)

---

## 🧠 In plain English (real-world analogy)

Imagine your company is in a **gated campus**. To get a package from the **post office across town** (an AWS service like S3), your driver normally has to leave the campus, drive on public roads and come back. Roads are crowded and risky.

Better: the post office opens a **private delivery window inside your campus**. Your staff walk to the window and get the package. The package never goes on a public road.

There are two kinds of windows:

- A **signpost window** (gateway endpoint): you add a sign (a route) in your map that says "post-office packages go through this door". Free, but only for two services.
- A **real counter with its own phone number** (interface endpoint): a staffed counter with an address inside your campus. Works for hundreds of services and your own.

| Campus analogy | AWS term |
|---|---|
| Gated campus | Your **VPC** |
| Public roads | The **internet** (through an internet gateway or NAT gateway) |
| Private delivery window | A **VPC endpoint** |
| Sign in the map ("go through this door") | **Gateway endpoint** route (S3 and DynamoDB only) |
| Counter with a campus phone number | **Interface endpoint** (an ENI with a private IP) |
| The rulebook at the window ("only parcels for team X") | **Endpoint policy** |
| Offering your own counter to other campuses | **Endpoint service** (PrivateLink) |

> 💡 **Where the analogy breaks:** a real window is one door. An interface endpoint creates **one network interface per Availability Zone** you choose, so it is spread across zones, and you pay per interface per hour.

---

## 🤔 Why does this exist?

- **No public path needed.** Servers in private subnets can call S3, SQS, KMS, ECR and more without a NAT gateway or an internet gateway.
- **NAT gateways are expensive for heavy traffic.** Sending large S3 traffic through NAT costs per GB. A gateway endpoint to S3 is free.
- **Compliance:** many rules say "data must not traverse the public internet".
- **Safer sharing:** you can expose one service to many customers or accounts without connecting entire networks, and without worrying about overlapping IP ranges.
- **Access control:** endpoint policies and security groups limit who and what can use the path.

---

## ⚡ In one minute

- A **VPC endpoint** is a private doorway from your VPC to a service.
- **Gateway endpoint:** only **S3** and **DynamoDB**. Free. Works by adding a **route** to the route table using a **prefix list**.
- **Interface endpoint (PrivateLink):** an **ENI** (network card) with a **private IP** in your subnet, for most AWS services, partner SaaS and your own services. Billed per hour per AZ plus per GB.
- **Gateway Load Balancer endpoint:** for inserting security appliances.
- **Resource and service-network endpoints** connect to a specific resource or a VPC Lattice service network.
- **Endpoint services** let **you** publish your service (behind an NLB or GWLB) so others reach it privately.
- Interface endpoints can use **private DNS** so the normal service name (like `sqs.us-east-1.amazonaws.com`) resolves to the private IP.
- Use **endpoint policies** and **security groups** to restrict use.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **VPC endpoint** | A private connection from a VPC to a supported service |
| **Gateway endpoint** | Route-based endpoint for S3 and DynamoDB (no ENI, no hourly fee) |
| **Interface endpoint** | ENI-based endpoint powered by PrivateLink |
| **PrivateLink** | AWS technology that exposes services privately over the AWS network, one direction (consumer to provider) |
| **ENI** | Elastic Network Interface: a virtual network card with a private IP |
| **Prefix list** | A managed list of IP ranges for a service (for example S3). Used in route tables and security groups |
| **Endpoint policy** | A resource policy (JSON) on the endpoint that limits which actions and resources can be used through it |
| **Private DNS** | Option that makes the public service name resolve to the endpoint's private IPs inside your VPC |
| **Endpoint service** | The provider side: a service you publish through PrivateLink (backed by NLB or GWLB) |
| **Consumer / Provider** | The one who connects to the service / the one who offers it |
| **Service name** | An identifier like `com.amazonaws.us-east-1.s3` |
| **NLB** | Network Load Balancer (see [026-elastic-load-balancing](../026-elastic-load-balancing/README.md)) |
| **NAT gateway** | A managed device letting private subnets reach the internet outbound (see [024-nat-gateway](../024-nat-gateway/README.md)) |
| **VPC Lattice** | AWS application networking service for service-to-service connectivity |
| **IMDS** | Instance Metadata Service (not an endpoint; separate link-local path) |

---

## 🟢 Level 1 - Beginner: the basics

### The problem in a picture

An EC2 instance in a **private subnet** wants to read from S3. Without endpoints, S3 is a public service with public addresses, so traffic must go out through a NAT gateway and an internet gateway.

```mermaid
flowchart LR
    subgraph Before["Without endpoint"]
        I1["EC2 in private subnet"] --> N["NAT gateway"] --> IGW["Internet gateway"] --> S3a["S3 public endpoint"]
    end
    subgraph After["With gateway endpoint"]
        I2["EC2 in private subnet"] -->|"route via prefix list"| GE["Gateway endpoint"] --> S3b["S3"]
    end
```

With the endpoint, traffic stays inside the AWS network, with no NAT per-GB fee and no internet exposure.

### Gateway endpoints: how they work

1. You create a gateway endpoint for `com.amazonaws.us-east-1.s3` and choose the **route tables** to update.
2. AWS adds a route to each chosen table: destination is the **S3 prefix list** (`pl-xxxxxxxx`, the regional S3 IP ranges), target is `vpce-...`.
3. When an instance sends traffic to an S3 IP, the **more specific** prefix-list route beats the default route (`0.0.0.0/0` via NAT) and traffic goes through the endpoint.
4. DNS does not change. The instance still resolves the normal S3 name (to public S3 IPs), but the route sends those packets privately.

Limits of gateway endpoints: only S3 and DynamoDB, only for clients **inside the VPC** (not from on-premises over VPN or Direct Connect, and not from another region or a peered VPC). Free of charge.

### Interface endpoints: how they work

1. You create an interface endpoint for a service, such as `com.amazonaws.us-east-1.sqs`.
2. You pick **subnets** (one per AZ for resilience) and **security groups**.
3. AWS creates an **ENI with a private IP** in each subnet. That IP is the private front door to the service.
4. With **private DNS enabled**, Route 53 answers queries for `sqs.us-east-1.amazonaws.com` inside your VPC with those private IPs. Your code needs no change.
5. Traffic from your app goes to the private IP, through PrivateLink, to the service. Traffic can also be reached from on-premises (VPN or Direct Connect), peered VPCs and Transit Gateway because it is just a private IP.

Each endpoint also gets its own DNS names (regional and per-AZ), like `vpce-0123456789abcdef0-abcd1234.sqs.us-east-1.vpce.amazonaws.com`, which work even without private DNS.

### Choosing quickly

| You need | Use |
|---|---|
| Private path to S3 or DynamoDB from inside a VPC, lowest cost | **Gateway endpoint** |
| Private path to S3 from on-premises or another region | **Interface endpoint** for S3 |
| Private path to SQS, SNS, KMS, Secrets Manager, ECR, CloudWatch, STS and more | **Interface endpoint** |
| Expose your service to other VPCs or accounts | **Endpoint service** + NLB |
| Send traffic through security appliances | **GWLB endpoint** |

### First hands-on: gateway endpoint for S3 (free)

**Cost:** free. **Region:** `us-east-1`. You need a VPC with a private subnet route table. (If you have a NAT gateway you will see the benefit; the lab works without one.)

**Console steps**

1. **VPC, Endpoints, Create endpoint.**
2. Name `s3-gw`. Type **AWS services**. In the service search, type `s3` and select `com.amazonaws.us-east-1.s3` with type **Gateway**.
3. Pick your VPC.
4. Select the **route tables** of your private subnets.
5. Policy: **Full access** for now.
6. **Create endpoint.**

✅ You should see the endpoint state **Available**. Open the selected route table: a new route appears with destination `pl-63a5400a` (S3 prefix list ID, yours will differ) and target `vpce-...`.

**Same with commands**

```bash
aws ec2 create-vpc-endpoint \
    --vpc-id vpc-0aaa1111bbb22222c \
    --vpc-endpoint-type Gateway \
    --service-name com.amazonaws.us-east-1.s3 \
    --route-table-ids rtb-0aaa1111bbb22222c \
    --region us-east-1

aws ec2 describe-vpc-endpoints \
    --query "VpcEndpoints[].{Id:VpcEndpointId,Type:VpcEndpointType,Service:ServiceName,State:State}"
```

**What just happened?**

- AWS inserted a managed route in your route table. You did not change any instance, SDK or DNS setting.
- From an instance in that subnet, `aws s3 ls` now travels through the endpoint instead of the NAT gateway.
- You can prove it: remove the NAT route temporarily; S3 still works through the endpoint, but other internet sites fail.

To see S3 prefix-list routing in your own account:

```bash
aws ec2 describe-prefix-lists --query "PrefixLists[?PrefixListName=='com.amazonaws.us-east-1.s3']"
```

### Interface endpoint hands-on (about a cent per hour)

**Console:** VPC, Endpoints, Create endpoint, search `sqs`, choose `com.amazonaws.us-east-1.sqs` (type **Interface**), VPC, **one or two subnets**, security group allowing **TCP 443** from your VPC CIDR, keep **Enable DNS name** checked. Create.

```bash
aws ec2 create-vpc-endpoint \
    --vpc-id vpc-0aaa1111bbb22222c \
    --vpc-endpoint-type Interface \
    --service-name com.amazonaws.us-east-1.sqs \
    --subnet-ids subnet-0aaa1111bbb22222c subnet-0ddd3333eee44444f \
    --security-group-ids sg-0123456789abcdef0 \
    --private-dns-enabled
```

Test from an instance inside the VPC:

```bash
nslookup sqs.us-east-1.amazonaws.com
```

✅ You should see **private IPs** (for example `10.0.1.45`) instead of public ones. Private DNS requires the VPC to have **DNS support** and **DNS hostnames** enabled.

---

## 🟡 Level 2 - Practitioner: using it for real

### Endpoint policies (what is allowed through the door)

An endpoint policy is a JSON resource policy on the endpoint. It does **not** replace IAM; it adds another gate. A request must pass **both** the caller's IAM permissions **and** the endpoint policy (and any bucket or resource policy).

Allow only your company's bucket through an S3 gateway endpoint:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::my-company-data-123",
        "arn:aws:s3:::my-company-data-123/*"
      ]
    }
  ]
}
```

Attach it:

```bash
aws ec2 modify-vpc-endpoint \
    --vpc-endpoint-id vpce-0123456789abcdef0 \
    --policy-document file://endpoint-policy.json
```

Beware: instances also need access to AWS-managed buckets (for example Amazon Linux package repositories on S3). A too-strict policy can break `yum`/`dnf` updates. Test before enforcing.

**The reverse control:** on the **bucket**, deny requests that do not come from your endpoint:

```json
{
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": ["arn:aws:s3:::my-company-data-123", "arn:aws:s3:::my-company-data-123/*"],
  "Condition": { "StringNotEquals": { "aws:SourceVpce": "vpce-0123456789abcdef0" } }
}
```

Be careful: this also blocks you from the console and from other networks. Add an exception for admin roles.

### Security groups on interface endpoints

Interface endpoints have security groups (gateway endpoints do not). The endpoint security group must allow inbound **TCP 443** (or the service port) from your clients. Reference the **client security group** as the source, not a wide CIDR.

### Which services have endpoints?

Most AWS services do, for example: S3 (gateway and interface), DynamoDB (gateway), SQS, SNS, KMS, Secrets Manager, SSM, EC2 messages, ECR (api and dkr), CloudWatch Logs, STS, EventBridge, Kinesis, Lambda, API Gateway (execute-api), and more. List the ones available in your region:

```bash
aws ec2 describe-vpc-endpoint-services --query "ServiceNames" --output text
```

### Mini scenario 1: private ECS or EKS with no NAT

Containers in private subnets pull images from ECR and write logs, with no internet. You need:

| Endpoint | Type | Why |
|---|---|---|
| `com.amazonaws.us-east-1.ecr.api` | Interface | ECR API calls |
| `com.amazonaws.us-east-1.ecr.dkr` | Interface | Docker image pulls |
| `com.amazonaws.us-east-1.s3` | **Gateway** | ECR stores image layers in S3 |
| `com.amazonaws.us-east-1.logs` | Interface | CloudWatch Logs |
| `com.amazonaws.us-east-1.sts` | Interface | Role credentials (EKS IAM roles) |
| `com.amazonaws.us-east-1.secretsmanager` | Interface (optional) | Secrets |

Result: no NAT gateway for AWS traffic. This pattern is common in regulated environments (see [061-ecs-overview](../../06-containers-and-kubernetes/061-ecs-overview/README.md)).

### Mini scenario 2: private access to S3 from on-premises

A gateway endpoint does not work from on-premises. Create an **S3 interface endpoint**, resolve its private IP with the endpoint-specific DNS name from on-prem (using Route 53 Resolver inbound endpoints or conditional forwarding), and connect over VPN or Direct Connect. Traffic reaches S3 with no public internet. Check S3 docs for the exact DNS names. You pay interface-endpoint hours and per-GB.

### Mini scenario 3: publish your service with PrivateLink

You run an API in VPC `provider` and a customer in another VPC or account needs private access.

1. Put your API behind a **Network Load Balancer** (or GWLB).
2. Create an **endpoint service** (VPC Endpoint Services, Create) pointing at the NLB.
3. Set **acceptance required** so you approve each consumer.
4. Add **allowed principals** (consumer account ARNs).
5. The consumer creates an **interface endpoint** using your service name `com.amazonaws.vpce.us-east-1.vpce-svc-0123456789abcdef0`.
6. You accept the connection request.

```bash
aws ec2 create-vpc-endpoint-service-configuration \
    --network-load-balancer-arns arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/net/provider-nlb/0123456789abcdef \
    --acceptance-required

aws ec2 modify-vpc-endpoint-service-permissions \
    --service-id vpce-svc-0123456789abcdef0 \
    --add-allowed-principals arn:aws:iam::222222222222:root

# Consumer account:
aws ec2 create-vpc-endpoint \
    --vpc-id vpc-0ddd3333eee44444f \
    --vpc-endpoint-type Interface \
    --service-name com.amazonaws.vpce.us-east-1.vpce-svc-0123456789abcdef0 \
    --subnet-ids subnet-0ddd3333eee44444f \
    --security-group-ids sg-0fedcba9876543210

# Provider:
aws ec2 accept-vpc-endpoint-connections \
    --service-id vpce-svc-0123456789abcdef0 \
    --vpc-endpoint-ids vpce-0fedcba9876543210
```

Consumers can only reach **that service**, they cannot scan your network, and **overlapping CIDRs are fine** because the consumer talks to an ENI in its own VPC.

You can also give the service a **private DNS name** you own (verify the domain with a TXT record) so the consumer uses `api.partner.example.com`.

### Cross-region interface endpoints

Recent updates let an interface endpoint connect to a PrivateLink service in another region (for supported services), reducing the need for cross-region peering. Check the current PrivateLink documentation for support and charges.

### Other endpoint types (know they exist)

| Type | Purpose |
|---|---|
| **Gateway Load Balancer endpoint** | Route traffic to a GWLB and its appliances (inspection) |
| **Resource endpoint** | Private access to a specific resource (for example a database in another VPC) shared through VPC Lattice resource configurations |
| **Service network endpoint** | Access to a VPC Lattice service network from your VPC |

### Pricing model

| Component | Charge |
|---|---|
| **Gateway endpoint** | **Free.** No hourly or data charge for the endpoint |
| **Interface endpoint** | Per hour **per AZ** the endpoint exists (about $0.01/hour per AZ in common regions; check the pricing page) |
| **Interface data processing** | Per GB processed, tiered (about $0.01/GB for the first tier; check the page) |
| **Endpoint service provider** | Provider pays for NLB; the consumer pays endpoint hours and GB. (Data transfer rules for inter-AZ and cross-region still apply) |

Monthly math: 1 interface endpoint in 2 AZs is roughly 2 x 730 hours x one cent, about 15 dollars per month before data. Ten such endpoints are about 150 dollars. Use the free gateway endpoint where possible and consolidate interface endpoints in a shared VPC when you have many VPCs (see Level 3).

### Monitoring and troubleshooting

| Tool | Use |
|---|---|
| **CloudWatch** metrics (`AWS/PrivateLinkEndpoints`, `AWS/PrivateLinkServices`) | Bytes, packets, new connections, resets, active connections per endpoint |
| **VPC Flow Logs** | See traffic to the endpoint ENI |
| **CloudTrail** | API calls; the `vpcEndpointId` shows up in event details for calls through an endpoint |
| **Reachability Analyzer** | Test path from instance to endpoint ENI (see [033-vpc-flow-logs-and-reachability-analyzer](../033-vpc-flow-logs-and-reachability-analyzer/README.md)) |

| Symptom | Likely cause | Fix |
|---|---|---|
| Request to the service **times out** | Endpoint security group does not allow 443 from client | Allow the client SG or CIDR on the endpoint SG |
| Name still resolves to public IP | Private DNS off, or VPC DNS settings off | Enable private DNS; `enableDnsSupport` and `enableDnsHostnames` true |
| **AccessDenied** through endpoint | Endpoint policy too strict | Test with the default full-access policy, then tighten |
| S3 works from instance but not from on-prem | Gateway endpoint does not serve on-prem | Use an S3 interface endpoint |
| Gateway endpoint appears unused | Route table not selected, or a more specific route exists | Associate the right route tables; check routes |
| ECR pulls fail in private subnet | Missing S3 gateway endpoint (layers come from S3) | Add the S3 gateway endpoint |
| Cannot create endpoint: private DNS conflict | Another endpoint with private DNS for the same service in the VPC | Only one private-DNS endpoint per service per VPC |
| Provider NLB targets unhealthy | Target SG blocks the NLB or endpoint source | Fix SG; allow NLB health checks |
| Overlapping IPs with consumer | Not a problem for PrivateLink | Provider sees NLB source IPs, not consumer IPs (use proxy protocol v2 to pass info) |

---

## 🔴 Level 3 - Architect: designing with it

### Choosing the private-connectivity method

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Gateway endpoint (S3, DynamoDB)** | Free, no ENI, simple | Only two services, VPC-only (no on-prem, no peered/TGW/inter-region) | Default for S3/DynamoDB from inside a VPC |
| **Interface endpoint** | Any supported service, reachable from on-prem/peering/TGW, security groups, private DNS | Per-AZ hourly plus per-GB cost, one per service per VPC | Services without gateway type, or on-prem access |
| **NAT gateway to public endpoint** | No setup | Per-GB NAT cost, internet path, public IPs | Quick or when no endpoint exists |
| **PrivateLink endpoint service** | One-way exposure, overlap-safe, scales to many consumers, no network trust | NLB needed, client IP hidden, per-hour costs | SaaS and shared platform services |
| **VPC peering / TGW** | Full network connectivity | Wide trust, overlapping CIDRs block | Broad, mutual connectivity |
| **VPC Lattice** | Layer 7 service networking with auth policies across VPCs/accounts | Different model, pricing per request and hour | Microservice-to-microservice across many VPCs |
| **Public internet + TLS + IP allow-list** | Simplest for partners | Public exposure | Low-sensitivity public APIs |

### Design patterns

1. **Gateway endpoints everywhere:** create S3 and DynamoDB gateway endpoints in every VPC by default through your landing zone templates (see [128-landing-zone-and-multi-account-strategy](../../16-architecture-and-migration/128-landing-zone-and-multi-account-strategy/README.md)). It costs nothing and saves NAT fees.
2. **Centralized interface endpoints (shared services VPC):** put the interface endpoints in one hub VPC and let spokes resolve them using **Route 53 private hosted zones** shared to spokes, with traffic routed over Transit Gateway. Saves hourly fees (one set of endpoints instead of one per VPC) but adds TGW data processing and a shared dependency. Worth it when you have many VPCs with few endpoints each. Test DNS carefully: private DNS on the endpoint only works in the VPC where it lives, so create a private hosted zone with the service name pointing to the endpoint's DNS alias and associate it with the spokes.
3. **Distributed endpoints:** each VPC owns its endpoints. Simpler, isolated, more expensive when VPC count and services grow.
4. **SaaS on PrivateLink:** every customer creates one interface endpoint to your NLB-backed service. Require acceptance, allow-list principals, and use proxy protocol v2 or an application-level token to identify tenants.
5. **Private hybrid access:** on-prem to AWS services through interface endpoints over Direct Connect, with Route 53 Resolver inbound endpoints for DNS.
6. **Data perimeter:** combine endpoint policies, bucket policies using `aws:SourceVpce`, and organization-wide `aws:PrincipalOrgID` conditions to ensure only your identities reach your data and only through your networks.

### High availability, SLA and failure modes

- **Interface endpoints: deploy one ENI per AZ you use.** If you place the endpoint in only one AZ and that AZ fails, clients in other AZs using the zonal DNS name break. The regional DNS name spreads across AZs where endpoints exist.
- **Zonal affinity:** clients in an AZ prefer the endpoint ENI in the **same AZ** (saves cross-AZ cost and latency). Make sure each AZ you run workloads in has an endpoint ENI.
- **Gateway endpoints are highly available by design** (a route, a regional construct) and need no capacity planning.
- **PrivateLink service provider:** NLB across at least two AZs, with targets across AZs. A consumer endpoint can only reach the AZs where the provider service is available, so providers should offer service in all AZs the customers need (AZ names differ per account; use AZ IDs like `use1-az1` to align).
- **Quotas as failure modes:** private DNS limits, bandwidth per endpoint ENI. Each endpoint ENI scales automatically up to a high bandwidth (about 10 Gbps sustained per AZ, bursting higher; check docs). Large flows need multiple endpoints or a different design.
- AWS publishes service level agreements for PrivateLink-related services; check the current SLA pages.

### Security and IAM

- **Least privilege at three layers:** IAM identity policy, endpoint policy, resource policy (bucket, key, queue). A request needs all.
- **Use `aws:SourceVpce` or `aws:SourceVpc`** conditions to pin data to your network. Remember these conditions do not work for requests coming through a public path.
- **Endpoint security groups** restrict who can talk to the ENI. Keep them minimal and referenced by group.
- **Block exfiltration:** an endpoint policy that allows only your accounts' buckets prevents instances from copying data to an attacker's bucket through the same endpoint. Use `aws:ResourceOrgID` (and `aws:PrincipalOrgID`) conditions.
- **Control who can create endpoints:** an SCP can deny `ec2:CreateVpcEndpoint` for services outside an allow-list, or deny `ec2:CreateVpcEndpointServiceConfiguration` outside a platform role.
- **Provider side:** require acceptance, restrict principals, use TLS end to end (PrivateLink does not encrypt for you at the application layer), and add authentication in your app.
- **Audit:** CloudTrail for endpoint changes, Flow Logs for the endpoint ENIs.
- **No transitive spill:** consumers cannot reach anything but the one service, which is why PrivateLink is preferred over peering for third-party access.

### Networking details to remember

- Interface endpoints use IPs from your subnet: reserve space (one IP per AZ per endpoint).
- You can have **multiple endpoints for the same service** in a VPC only if just one has private DNS enabled.
- Gateway endpoint routes are **prefix-list routes** and count toward route table quotas (one entry per prefix list, not per IP range, so cheap).
- Endpoints are **regional**: same-region by default; cross-region support is service-specific.
- S3 has both gateway and interface endpoints; DynamoDB the same. You may need both: gateway in-VPC for free, interface for on-prem.
- Over **Transit Gateway or peering**, traffic to an interface endpoint's private IP works; traffic to a **gateway** endpoint does not (it is route-based and VPC-local).

### Quotas and limits (defaults; check Service Quotas)

| Item | Typical default |
|---|---|
| Gateway endpoints per region | 20 |
| Interface endpoints per VPC | 50 (raisable up to a few hundred) |
| Endpoint services per region | 20 |
| Bandwidth per endpoint ENI per AZ | ~10 Gbps sustained, bursts higher |
| Idle timeout for TCP flows through endpoints | About 350 seconds |
| Endpoint policy size | 20,480 characters |

### Cost levers

- Use **gateway endpoints** for S3 and DynamoDB in every VPC.
- Create **only the interface endpoints you need.** Inventory and delete unused ones.
- Use **one AZ** for non-production endpoints to halve hourly cost (accepting no AZ redundancy).
- **Centralize** interface endpoints for many small VPCs and compare TGW per-GB costs against the saved endpoint hours.
- Compare with NAT: if your instances move lots of data to AWS services, endpoints can cut NAT data processing sharply.
- Keep clients and endpoint ENIs in the **same AZ** to avoid cross-AZ data charges.

### When NOT to use

- When you need full network connectivity both ways (use TGW or peering).
- When the service is already private (a database inside the same VPC).
- When you have one tiny instance and the hourly fee outweighs a NAT you already pay for (check the maths).
- For public SaaS with no PrivateLink offering (use NAT, allow-listed IPs, or a proxy).
- If you need to see the real client IP at the provider with no protocol support (PrivateLink hides it; use proxy protocol).

### Equivalents in other clouds

| AWS | Google Cloud | Azure |
|---|---|---|
| Interface endpoint / PrivateLink | Private Service Connect | Private Endpoint / Private Link |
| Gateway endpoint (S3, DynamoDB) | Private Google Access / Private Service Connect for Google APIs | Service endpoints |
| Endpoint service | Private Service Connect published service | Private Link service |

### Anti-patterns

- Routing large S3 traffic through NAT because nobody created the free gateway endpoint.
- An endpoint security group open to `0.0.0.0/0`.
- Endpoint policy `Principal: *` and `Resource: *` and assuming it protects data (it allows everything).
- A bucket policy with `aws:SourceVpce` that locks out admins and pipelines.
- One-AZ endpoint in production.
- Dozens of duplicated interface endpoints across hundreds of VPCs with no review.
- Using peering to give a customer access to one API.
- Assuming a gateway endpoint works from on-prem or across peering.

---

## 🌍 Real-world example

**Story: a healthcare analytics company** processes lab files from hospitals. Policy: patient data must not traverse the public internet, and hospitals connect from their own networks (many using `10.0.0.0/8`, overlapping with each other and with the company).

```mermaid
flowchart LR
    H1["Hospital A VPC"] -->|"interface endpoint"| SVC["Endpoint service<br/>(NLB)"]
    H2["Hospital B VPC"] -->|"interface endpoint"| SVC
    SVC --> API["Ingest API<br/>private subnets"]
    API -->|"S3 gateway endpoint"| S3["S3 data lake"]
    API -->|"interface endpoint"| KMS["KMS"]
```

Reasoning and numbers:

- The ingest API sits behind an NLB exposed as an endpoint service. Each of 40 hospitals creates one interface endpoint. Acceptance is manual; allowed principals are the hospital accounts. Overlapping CIDRs do not matter.
- Inside the company VPC, the API writes to S3 through the **free gateway endpoint**. About 25 TB per month moves to S3. Through NAT at roughly four and a half cents per GB that would be over a thousand dollars; the endpoint makes it zero. (Check NAT pricing for your region.)
- KMS and Secrets Manager use interface endpoints in 3 AZs: about 6 endpoint-AZ pairs, around 45 dollars per month, accepted for the private path.
- The S3 endpoint policy allows only the company's buckets (using `aws:ResourceOrgID`). A bucket policy denies requests not from the VPC endpoint (with an admin exception). Auditors accept this as a data perimeter.
- A test found that unhealthy NLB targets caused hospital timeouts; they added alarms on `UnHealthyHostCount` and use AZ IDs to make sure the service covers the AZs hospitals use.

---

## 🧹 Clean up

Gateway endpoints are free but remove them anyway to keep the route tables tidy. Interface endpoints and endpoint services cost money while they exist.

```bash
# List your endpoints
aws ec2 describe-vpc-endpoints --query "VpcEndpoints[].[VpcEndpointId,VpcEndpointType,ServiceName]" --output table

# Delete endpoints (gateway and interface)
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids vpce-0123456789abcdef0 vpce-0fedcba9876543210

# Provider side: delete the endpoint service after consumers are gone
aws ec2 delete-vpc-endpoint-service-configurations --service-ids vpce-svc-0123456789abcdef0
```

Then delete the test NLB, instances, queues and security groups you created, and any private hosted zones. Deleting a gateway endpoint also removes its route from the route tables.

---

## ⚠️ Common mistakes

- Not creating the S3 gateway endpoint and paying NAT fees for S3 traffic.
- Choosing the wrong route tables for a gateway endpoint (instances in other subnets do not benefit).
- Forgetting that ECR needs an S3 gateway endpoint for layers.
- Endpoint security group blocking 443.
- Private DNS off, so traffic still goes to public IPs.
- Expecting gateway endpoints to work from on-premises, peering or another region.
- Over-restrictive endpoint policy breaking package updates.
- Endpoints in only one AZ in production.
- Thinking an endpoint policy replaces IAM (it is an extra layer).
- Leaving interface endpoints running in forgotten test VPCs.

---

## ✅ Check yourself

**Beginner**

1. Which AWS services support gateway endpoints and what do they cost?
2. How does an interface endpoint appear in your VPC?
3. Why add an S3 gateway endpoint when you already have a NAT gateway?

<details><summary>Answers</summary>

1. Only S3 and DynamoDB, and gateway endpoints are free.
2. As one or more ENIs (network interfaces) with private IPs in the subnets you choose, one per AZ, protected by security groups.
3. Traffic to S3 then avoids the NAT gateway (no per-GB NAT charge) and stays on the AWS network instead of the internet path.

</details>

**Architect**

4. A partner needs private access to one internal API and uses overlapping IP space. Design it.
5. You have 120 VPCs, each needing 8 interface endpoints. How do you control cost?

<details><summary>Answers</summary>

4. Put the API behind an NLB, publish it as a PrivateLink endpoint service with acceptance required and allowed principals, and have the partner create an interface endpoint in its VPC. Overlap is irrelevant and the partner reaches only that API. Use TLS and app auth; use proxy protocol v2 if you need client info.
5. Centralize endpoints in shared VPC(s) with shared Route 53 private hosted zones and Transit Gateway routing, so you pay for one set of endpoints instead of 960. Compare saved hourly fees with TGW per-GB processing. Use gateway endpoints for S3/DynamoDB everywhere (free), and only create per-VPC interface endpoints where isolation or latency demand them.

</details>

---

## 🎤 Interview questions

<details><summary>1. Gateway endpoint vs interface endpoint?</summary>

Gateway endpoints are route-table targets for S3 and DynamoDB, free, VPC-local only. Interface endpoints are ENIs with private IPs powered by PrivateLink for many services, reachable from on-prem and peered networks, with hourly and per-GB charges and security groups.

</details>

<details><summary>2. How does private DNS work on an interface endpoint?</summary>

AWS creates a private hosted zone for the service name in your VPC. Queries for the public name (for example `sqs.us-east-1.amazonaws.com`) return the endpoint private IPs, so applications work unchanged. It needs VPC DNS support and hostnames enabled.

</details>

<details><summary>3. How would you let on-premises systems reach S3 privately?</summary>

Create an S3 interface endpoint, resolve it from on-prem (Route 53 Resolver inbound endpoint or DNS forwarding), and route over VPN or Direct Connect. Gateway endpoints cannot do this.

</details>

<details><summary>4. How does PrivateLink differ from VPC peering for exposing a service?</summary>

PrivateLink exposes one service one-way (consumer to provider), tolerates overlapping CIDRs and gives no access to the rest of the network. Peering connects whole networks, requires non-overlapping CIDRs and widens the trust boundary.

</details>

<details><summary>5. How do you enforce that data only leaves S3 to approved networks?</summary>

Bucket policy deny conditions on `aws:SourceVpce`/`aws:SourceVpc` (with admin exceptions), endpoint policies restricting buckets and organization IDs, and SCPs controlling who can create endpoints.

</details>

<details><summary>6. Private containers cannot pull images from ECR. What do you check?</summary>

Interface endpoints for `ecr.api` and `ecr.dkr`, the S3 gateway endpoint (image layers), CloudWatch Logs endpoint if logging, endpoint security groups allowing 443, private DNS enabled, and route tables selected for the gateway endpoint.

</details>

---

## 📚 Official docs

- [AWS PrivateLink concepts](https://docs.aws.amazon.com/vpc/latest/privatelink/concepts.html)
- [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [Interface VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html)
- [Endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html)
- [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/)
- [aws ec2 create-vpc-endpoint](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpc-endpoint.html)

---

## 🔗 Related topics

- Previous: [029-transit-gateway](../029-transit-gateway/README.md)
- Next: [031-site-to-site-vpn](../031-site-to-site-vpn/README.md)
- Related: [024-nat-gateway](../024-nat-gateway/README.md)
- Related: [026-elastic-load-balancing](../026-elastic-load-balancing/README.md)
- Related: [044-s3](../../05-storage-and-databases/044-s3/README.md)
- Related: [028-vpc-peering](../028-vpc-peering/README.md)
