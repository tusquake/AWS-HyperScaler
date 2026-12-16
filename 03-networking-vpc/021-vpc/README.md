# 021. VPC (Virtual Private Cloud)

> A VPC is your own private, isolated network inside one AWS Region, where your servers, containers and databases get private IP addresses and you decide what can talk to what.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** Free for the VPC itself; the lab creates only a VPC, a subnet and an internet gateway (all free). Do not add NAT Gateways or public IPv4 addresses unless you want charges

## 🧠 In plain English (real-world analogy)

Imagine you rent a **private floor in a huge shared office tower**.

- The tower is AWS. Thousands of companies rent floors. You cannot see their floors and they cannot see yours.
- You decide the **floor plan**: how many rooms (subnets), the **room numbers** (IP addresses), and which doors lead to the street (internet gateway).
- A **security desk** checks who enters each room (security groups). A **floor-level checkpoint** can add extra rules (network ACLs).
- You can add a **private tunnel** to your own head office (VPN or Direct Connect).
- You choose the numbering scheme. But if two floors of **your own company** use the same room numbers, mail between them gets confused. So you plan numbers up front.

| Analogy | AWS term |
|---|---|
| Your private floor | VPC |
| Rooms on the floor | Subnets (each lives in one Availability Zone) |
| Room numbers | Private IP addresses (CIDR block) |
| Door to the street | Internet gateway |
| Signs that say which door to use | Route tables |
| Guard at each room | Security groups |
| Floor-level checkpoint | Network ACL |
| Tunnel to head office | Site-to-Site VPN / Direct Connect |

**Where the analogy breaks:** a floor is a physical place. A VPC is software. There is no router box and no cable. Your VPC is built on AWS's network virtualization (the Nitro system and a mapping service), and traffic between your instances is encapsulated and delivered by software on each host. This also means you cannot sniff the traffic of other instances and there are no broadcast or multicast packets in a normal VPC.

## 🤔 Why does this exist?

- Early AWS (EC2-Classic) put every server on one flat shared network with public addresses. That was hard to secure.
- Companies need **private networking**: databases with no public address, clear separation of prod and test.
- You need to choose **your own IP ranges** so the cloud can connect to your office and other clouds without clashes.
- You need **controlled exits and entrances**: one door to the internet, one tunnel to the office, nothing else.
- Auditors and regulators ask: "Show me the network boundary." A VPC is that boundary.

(EC2-Classic was retired in 2022. All accounts today use VPC.)

## ⚡ In one minute

- A VPC is **regional**. It spans all Availability Zones (AZs) in one Region. (Google Cloud VPCs are global; AWS and Azure are regional.)
- You give it an **IPv4 CIDR block** between **/16 (65,536 addresses) and /28 (16 addresses)**. Use private RFC 1918 ranges such as `10.0.0.0/16`.
- A VPC is a **container**. Subnets, route tables, gateways, security groups and endpoints live inside or attach to it.
- A **subnet lives in exactly one AZ**. A subnet is "public" only if its route table sends internet traffic to an **internet gateway**.
- Every Region has a **default VPC** (`172.31.0.0/16`) with public subnets. Good for quick tests, not for production.
- Creating a VPC costs **nothing**. You pay for things inside it: NAT Gateways, VPN connections, Transit Gateway attachments, public IPv4 addresses, and data transfer.
- Default quota: **5 VPCs per Region** (can be raised).
- Choose CIDRs **carefully and without overlap** with other VPCs and your office. You cannot resize or change an existing CIDR block (you can add more).

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| VPC | Virtual Private Cloud. Your private network in one Region |
| CIDR block | A way to write an IP range, like `10.0.0.0/16` |
| IP address | The number that identifies a device on a network |
| IPv4 / IPv6 | The older 32-bit address style / the newer 128-bit style |
| RFC 1918 | The private IPv4 ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` |
| Subnet | A slice of the VPC's range, inside one AZ |
| Availability Zone (AZ) | One or more data centers in a Region, isolated from other AZs |
| Route table | A list of rules: "traffic for this range goes to that target" |
| Internet gateway (IGW) | The door between a VPC and the public internet |
| NAT gateway | Lets private resources reach out to the internet without being reachable from it |
| Security group | A stateful firewall attached to a network interface |
| Network ACL | A stateless firewall at the subnet edge |
| ENI | Elastic Network Interface. The virtual network card of an instance |
| Default VPC | A ready-made VPC in each Region |
| Tenancy | `default` (shared hardware) or `dedicated` (your own hardware) |
| DNS resolution / hostnames | VPC settings that let names like `ip-10-0-1-5.ec2.internal` resolve |
| VPC endpoint | A private path from your VPC to an AWS service |
| IPAM | VPC IP Address Manager. Plans and tracks CIDRs at scale |
| Block Public Access (VPC BPA) | A setting that blocks internet access paths for a VPC or account in a Region |

## 🟢 Level 1 - Beginner: the basics

### How a VPC works under the hood

When you create a VPC, AWS **reserves a private address space for you** and creates:

- A **main route table** with one rule: traffic for the VPC's own range stays inside (`local`).
- A default **network ACL** that allows all traffic.
- A default **security group** that allows traffic between members and all outbound.
- A **DHCP option set** (settings given to instances at boot, like the DNS server).
- A built-in **DNS resolver** (Route 53 Resolver) at the VPC's base address plus 2 (for `10.0.0.0/16` that is `10.0.0.2`). A link-local address `169.254.169.253` also works.

Then **you add** subnets, gateways and rules. Nothing leaves the VPC until you attach a gateway and add a route.

What happens when instance A sends a packet to instance B in the same VPC:

1. The instance's network card hands the packet to the host's virtualization layer (the Nitro card).
2. The layer looks up the **route table** for the destination. `10.0.0.0/16 -> local` matches.
3. **Security group** rules on both ends are checked. Outbound for A, inbound for B. They are **stateful**: reply traffic is allowed automatically.
4. If the subnets differ, the **network ACLs** (stateless) are checked at each subnet boundary too.
5. The mapping service finds the host that runs B and the packet is delivered there, wrapped inside AWS's own overlay network.

There is **no central router** every packet passes through. The "router" is a function spread across all hosts. This is why a VPC has no bandwidth limit of its own. Limits come from instance types.

```mermaid
flowchart TD
    subgraph R["Region us-east-1"]
        subgraph V["VPC my-vpc 10.0.0.0/16"]
            subgraph AZA["AZ us-east-1a"]
                S1["Public subnet 10.0.1.0/24"]
                S2["Private subnet 10.0.11.0/24"]
            end
            subgraph AZB["AZ us-east-1b"]
                S3["Public subnet 10.0.2.0/24"]
                S4["Private subnet 10.0.12.0/24"]
            end
            IGW["Internet gateway"]
        end
    end
    I["Internet"] <--> IGW
    IGW --- S1
    IGW --- S3
```

### The default VPC

Each Region in your account has a **default VPC** unless someone deleted it:

| Item | Default VPC |
|---|---|
| CIDR | `172.31.0.0/16` |
| Subnets | One per AZ, each a `/20` (4,096 addresses), all public |
| Internet gateway | Attached, with a route `0.0.0.0/0` to it |
| Auto-assign public IPv4 | On for its subnets |
| Security group | A default group allowing members to talk to each other |

Good for: trying EC2 in a minute. Not good for: production. Everything is public by design, there is no private tier, and `172.31.0.0/16` often clashes with other networks. If you delete it you can recreate it with `aws ec2 create-default-vpc`.

### How many addresses does a subnet really have?

AWS **reserves 5 addresses in every subnet**. In `10.0.1.0/24` (256 addresses):

| Address | Use |
|---|---|
| `10.0.1.0` | Network address |
| `10.0.1.1` | VPC router |
| `10.0.1.2` | DNS server |
| `10.0.1.3` | Reserved for future use |
| `10.0.1.255` | Broadcast (not supported, but reserved) |

So a `/24` gives **251 usable** addresses. A `/28` (16 addresses) gives only 11. Many services (EKS, Lambda in VPC, RDS) use many addresses, so do not make subnets too small.

### Sizing cheat sheet

| Prefix | Addresses | Usable in a subnet | Typical use |
|---|---|---|---|
| /16 | 65,536 | 65,531 | Whole VPC (largest allowed) |
| /20 | 4,096 | 4,091 | Large subnet (default VPC subnets) |
| /24 | 256 | 251 | Normal subnet |
| /26 | 64 | 59 | Small tier |
| /28 | 16 | 11 | Smallest allowed |

### First hands-on: create a VPC the safe way

**Cost:** Free. We create a VPC, one subnet and an internet gateway. None of these cost anything. **Do not** launch instances or NAT in this lab. Region: `us-east-1`.

**Console steps (the "VPC and more" wizard):**

1. Open **VPC** > **Your VPCs** > **Create VPC**.
2. Choose **VPC only** (simple), name `my-vpc`, IPv4 CIDR **manual input** `10.0.0.0/16`, tenancy **Default**. Create.
3. (Optional) The **VPC and more** option builds subnets, route tables and gateways in one go. It can add a **NAT Gateway, which costs money**. Set "NAT gateways" to **None** for this lab.

**Command steps:**

```bash
# 1. Create the VPC
aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=my-vpc}]' \
  --region us-east-1

# Save the VpcId from the output, e.g. vpc-0a1b2c3d4e5f67890
VPC_ID=vpc-0a1b2c3d4e5f67890

# 2. Turn on DNS hostnames (DNS resolution is on by default)
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames

# 3. Create a subnet in one AZ
aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block 10.0.1.0/24 --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=my-public-1a}]'

# 4. Create and attach an internet gateway
aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=my-igw}]'
aws ec2 attach-internet-gateway --internet-gateway-id igw-0123456789abcdef0 --vpc-id $VPC_ID
```

✅ **You should see** the `create-vpc` output with `"State": "pending"` then `"available"`, `"CidrBlock": "10.0.0.0/16"`, and `"IsDefault": false`. Check with:

```bash
aws ec2 describe-vpcs --vpc-ids $VPC_ID \
  --query "Vpcs[].[VpcId,CidrBlock,State]" --output table
```

**What just happened?**

- You reserved the range `10.0.0.0/16`, private to you. No one else's VPC can see it.
- The subnet carved `10.0.1.0/24` out of it, inside `us-east-1a`.
- The internet gateway is **attached but not used yet**. The subnet is still **private** because no route table points to the gateway. Routes are covered in [022-subnets-route-tables-and-gateways](../022-subnets-route-tables-and-gateways/README.md).

## 🟡 Level 2 - Practitioner: using it for real

### What lives inside or around a VPC

| Piece | Scope | Topic |
|---|---|---|
| Subnets | One AZ | [022](../022-subnets-route-tables-and-gateways/README.md) |
| Route tables, IGW, egress-only IGW | VPC | [022](../022-subnets-route-tables-and-gateways/README.md) |
| Security groups, NACLs | Interface / subnet | [023](../023-security-groups-and-nacls/README.md) |
| NAT Gateway | One AZ | [024](../024-nat-gateway/README.md) |
| DNS (Route 53 Resolver, hosted zones) | VPC | [025](../025-route53/README.md) |
| Load balancers | Subnets in several AZs | [026](../026-elastic-load-balancing/README.md) |
| Peering, Transit Gateway | Cross-VPC | [028](../028-vpc-peering/README.md), [029](../029-transit-gateway/README.md) |
| Endpoints, PrivateLink | VPC | [030](../030-privatelink-and-vpc-endpoints/README.md) |
| VPN, Direct Connect | Hybrid | [031](../031-site-to-site-vpn/README.md), [032](../032-direct-connect/README.md) |
| Flow logs | VPC / subnet / ENI | [033](../033-vpc-flow-logs-and-reachability-analyzer/README.md) |

### IP addressing in detail

**Private IPv4:** every network interface gets one primary private IP from its subnet, and can have more (secondary IPs). EKS pods, for example, each take an IP from the subnet by default.

**Public IPv4:** optional. It is mapped (1-to-1 NAT) to the private IP by the internet gateway. Inside the instance you only see the private address. Since February 2024, AWS **charges per hour for every public IPv4 address**, whether in use or idle (check the pricing page for the rate). This is a strong reason to keep most workloads private and use load balancers and NAT for the few public needs.

**Elastic IP:** a public IPv4 address that you own and can move between instances. Also charged hourly.

**IPv6:** an optional Amazon-provided `/56` block (or your own). Every IPv6 address is public-capable, and there is no NAT for IPv6. You control reachability with route tables and security groups. For outbound-only IPv6 use an **egress-only internet gateway**. IPv6 avoids the public IPv4 charge and the address shortage.

**Secondary CIDR blocks:** you can add more IPv4 ranges to an existing VPC (default quota is 5 per VPC, adjustable). Useful when you run out of space, for example EKS with many pods. Rules: they must not overlap, must be in an allowed range, and have some restrictions if the primary is in a certain RFC 1918 block (see the docs table). You **cannot resize or change the primary CIDR**.

```bash
aws ec2 associate-vpc-cidr-block --vpc-id $VPC_ID --cidr-block 10.1.0.0/16
```

### Planning CIDRs (the part everyone regrets)

Overlapping ranges are the #1 painful VPC mistake. They break peering, Transit Gateway, VPN and Direct Connect (routes cannot tell which network is which).

Practical plan:

1. Keep a **central address plan** (a spreadsheet or **IPAM**). One owner.
2. Give each **environment and Region** a block. Example: `10.0.0.0/12` = prod, `10.16.0.0/12` = non-prod.
3. Give each **VPC** a `/16` (or `/20` if you have many small VPCs).
4. Inside a VPC, split by AZ and tier: public `/24`, private app `/22`, database `/24`, and spare space.
5. **Do not use** `172.17.0.0/16` (Docker default bridge), and avoid your office and home ranges (`192.168.0.0/24`, `10.0.0.0/24` are common clashes with VPN users).
6. Leave **at least 25 to 50 percent** free space. Growth happens.

Example plan:

| Block | Purpose |
|---|---|
| `10.0.0.0/16` | prod, us-east-1 |
| `10.1.0.0/16` | prod, eu-west-1 |
| `10.16.0.0/16` | staging, us-east-1 |
| `10.32.0.0/16` | dev, us-east-1 |
| `10.250.0.0/16` | shared services |
| `192.168.0.0/16` | reserved for the office and VPN clients |

### Mini scenario 1: a three-tier VPC layout

A web app with load balancer, app servers, database across two AZs.

| Tier | AZ a | AZ b | Reachable from |
|---|---|---|---|
| Public (ALB, NAT) | `10.0.0.0/24` | `10.0.1.0/24` | Internet |
| Private app | `10.0.10.0/23` | `10.0.12.0/23` | ALB only |
| Database | `10.0.20.0/24` | `10.0.21.0/24` | App tier only |

Why: the internet only reaches the ALB. The app tier has no public IPs. The database has no route to the internet at all. Each tier spans two AZs for resilience.

```bash
# Example: create the second AZ app subnet
aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.12.0/23 \
  --availability-zone us-east-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=app-1b}]'
```

### Mini scenario 2: connect two VPCs (preview)

Two VPCs with **non-overlapping** CIDRs (`10.0.0.0/16` and `10.1.0.0/16`) can be **peered** (see [028](../028-vpc-peering/README.md)) or joined through a Transit Gateway ([029](../029-transit-gateway/README.md)). If they overlapped, it would be impossible. This is why Level 2 planning matters.

### Mini scenario 3: private access to S3 without the internet

Instances in a private subnet need to read S3. Do not send traffic through a NAT Gateway (you pay per GB). Add a **gateway VPC endpoint** for S3:

```bash
aws ec2 create-vpc-endpoint --vpc-id $VPC_ID \
  --service-name com.amazonaws.us-east-1.s3 \
  --route-table-ids rtb-0123456789abcdef0
```

Gateway endpoints for S3 and DynamoDB have **no hourly or data charge**. They add a route to the route table. More in [030](../030-privatelink-and-vpc-endpoints/README.md).

### DNS settings you must know

| Attribute | Default (custom VPC) | Meaning |
|---|---|---|
| `enableDnsSupport` | true | The Amazon resolver answers queries inside the VPC |
| `enableDnsHostnames` | false (true for default VPC) | Instances with public IPs get public DNS names |

Private hosted zones in Route 53, and many VPC endpoints (interface endpoints with private DNS), need **both** set to true.

### Other VPC features worth knowing

- **VPC Block Public Access (BPA):** an account-level and VPC-level switch (per Region) that blocks traffic through internet gateways and egress-only gateways, with exclusions. A strong safety net for sensitive accounts.
- **VPC Flow Logs:** record accepted and rejected traffic. See [033](../033-vpc-flow-logs-and-reachability-analyzer/README.md).
- **Traffic Mirroring:** copy packets to a monitoring appliance.
- **DHCP option sets:** custom DNS servers or domain names (for example for Active Directory).
- **Network Access Analyzer / Reachability Analyzer:** prove who can reach what.
- **IPAM:** allocate CIDRs from pools and track overlaps across accounts and Regions.
- **Tenancy `dedicated`:** instances on single-tenant hardware. Costly and rarely needed.

### Monitoring and troubleshooting

Check these in order when "A cannot reach B":

1. **Route:** does the subnet's route table have a route to B's range (local or via a gateway)?
2. **Security group** on B: inbound rule for A's port and source?
3. **Security group** on A: outbound rule (default allows all)?
4. **Network ACL:** both inbound and outbound rules (stateless; ephemeral ports 1024-65535 for replies)?
5. **OS firewall** on the instance?
6. **Service listening** on the port and the right interface?
7. **DNS:** does the name resolve to the right IP?

Use **Reachability Analyzer** (Console: VPC > Reachability Analyzer) to test a path between two ENIs and see which component blocks it. It has a small per-analysis charge.

| Symptom / message | Cause | Fix |
|---|---|---|
| `InvalidVpc.Range: The CIDR '10.0.0.0/8' is invalid` | Block larger than /16 or smaller than /28 | Use /16 to /28 |
| `VpcLimitExceeded: The maximum number of VPCs has been reached` | Default 5 per Region | Delete unused VPCs or raise the quota |
| `InvalidSubnet.Conflict: The CIDR '10.0.1.0/24' conflicts with another subnet` | Overlap inside the VPC | Pick a free range |
| `InvalidParameterValue: Value (10.0.5.0/24) for parameter cidrBlock is invalid. This is not a valid CIDR block` / out of VPC range | Subnet not inside the VPC's CIDR | Use a range within the VPC CIDR |
| `DependencyViolation: The vpc 'vpc-...' has dependencies and cannot be deleted` | Subnets, IGW, endpoints, ENIs remain | Delete dependencies first (see clean-up) |
| `Connection timed out` between instances | Security group, NACL or route missing | Walk the checklist above |
| `InsufficientFreeAddressesInSubnet` | Subnet out of IPs | Add a subnet or a secondary CIDR |
| Peering fails: `Peering connection overlapping CIDR` | Overlapping ranges | Re-IP one side or use a NAT-based design |

## 🔴 Level 3 - Architect: designing with it

### Account and VPC topology patterns

| Pattern | Description | Pros | Cons | Choose when |
|---|---|---|---|---|
| One VPC per account per environment | Each workload account has its own VPC | Strong isolation, simple billing | Many VPCs to connect | Default for most orgs |
| Shared VPC (RAM-shared subnets) | A network account owns the VPC and shares subnets with app accounts | Central network control, fewer VPCs, no peering | Shared limits and blast radius; app teams cannot change routes | Mid-size orgs wanting central network ownership |
| Hub-and-spoke with Transit Gateway | Spoke VPCs connect to a central hub | Scales to hundreds of VPCs; central inspection | Per-attachment and per-GB cost | Many VPCs and hybrid |
| Full-mesh peering | Every VPC peers with every other | No extra hop, no hourly charge | Does not scale (n times n minus 1 over 2), no transitive routing | 2 to 5 VPCs |
| Single big VPC | Everything in one VPC | Simplest | Weak isolation, quota pressure, hard to separate | Small apps, learning |
| Isolated VPCs, PrivateLink between | Expose services only through endpoints | Works with overlapping CIDRs; one-way | Per-endpoint cost and service design | SaaS providers, sensitive services |

```mermaid
flowchart TD
    ON["On-premises"] --- VPN["VPN or Direct Connect"]
    VPN --- TGW["Transit Gateway"]
    TGW --- P["Prod VPC 10.0.0.0/16"]
    TGW --- ST["Staging VPC 10.16.0.0/16"]
    TGW --- SH["Shared services VPC 10.250.0.0/16"]
    TGW --- EG["Egress VPC with NAT and inspection"]
```

### Subnet and AZ design

- Use **at least two AZs** (three for stateful quorum systems). One subnet per tier per AZ.
- Keep **tiers in separate subnets** so route tables and NACLs can differ. Do not mix public and private resources in one subnet.
- Reserve address space for growth, **EKS pods** (each pod can take a VPC IP) and **Lambda/ENI** consumers. Consider secondary CIDR blocks or custom networking for pods.
- AZ names (`us-east-1a`) map **differently per account**. For cross-account alignment use **AZ IDs** (`use1-az1`). RAM-shared subnets reveal the AZ ID.
- Keep **cross-AZ traffic** in mind. It costs money per GB in each direction. Prefer same-AZ routing for chatty tiers where resilience allows (for example zone-aware load balancing settings and topology-aware routing in Kubernetes).

### Security design

- **Default deny posture:** no public IPs on app and data tiers, only load balancers in public subnets (or none, with CloudFront VPC origins and internal ALBs).
- **Layered controls:** security groups (stateful, per resource) as the main control; NACLs (stateless) as coarse subnet guardrails. See [023](../023-security-groups-and-nacls/README.md).
- **Prefer endpoints:** gateway endpoints for S3 and DynamoDB; interface endpoints for other services. Add **endpoint policies** to restrict which buckets or actions are reachable, and use `aws:SourceVpce` in bucket policies to enforce "only from my VPC".
- **Egress control:** a central egress VPC with **AWS Network Firewall** or a proxy, or DNS Firewall (Route 53 Resolver DNS Firewall) to block bad domains.
- **Disable what you do not need:** delete default VPCs in unused Regions, deny VPC creation in unapproved Regions with SCPs, and use **VPC BPA** in accounts that should never have internet.
- **Visibility:** turn on **Flow Logs** (at least for rejects and for NAT/egress paths), **Route 53 Resolver query logs**, and CloudTrail for `ec2:*` changes.
- **IMDSv2 and instance metadata** are part of network safety: require tokens, limit hop count for containers.
- **Guard against drift:** manage the network with IaC, and use IAM boundaries so app teams cannot edit route tables or open internet gateways in shared VPCs.

### HA and DR

- A VPC spans all AZs in a Region. It stays up if an AZ fails. **Your design** must have subnets and resources in more than one AZ.
- **NAT Gateways are per AZ.** If you put one NAT in one AZ, instances in other AZs lose outbound if that AZ fails. Use one NAT per AZ for HA (costs more), or accept the trade-off for non-critical workloads.
- VPC is **regional**, so a Regional failure takes the whole VPC with it. For DR, run a second VPC in another Region with a **different, non-overlapping CIDR**, replicate data, and fail over with Route 53 or Global Accelerator. IaC makes the second Region repeatable.
- The AWS **network control plane** (creating routes, endpoints) can be impaired while the data plane keeps working. Design runbooks so you do not have to change the network during an outage (static stability: pre-provision routes and capacity).
- **SLA:** there is no separate SLA for the VPC itself; services such as NAT Gateway, Transit Gateway, VPN and PrivateLink each publish their own. Read each one.

### Quotas and limits (verify in Service Quotas; these are common defaults)

| Item | Default |
|---|---|
| VPCs per Region | 5 |
| Subnets per VPC | 200 |
| IPv4 CIDR blocks per VPC | 5 |
| IPv6 CIDR blocks per VPC | 5 |
| Route tables per VPC | 200 |
| Routes per route table | 50 (adjustable up to 1,000) |
| Security groups per VPC | 2,500 |
| Rules per security group | 60 inbound and 60 outbound (adjustable; total per interface bounded) |
| Security groups per network interface | 5 (adjustable up to 16) |
| Internet gateways per Region | 5 (matches VPC count) |
| NAT gateways per AZ | 5 |
| Gateway endpoints per Region | 20 |
| Interface endpoints per VPC | 50 |
| Elastic IPs per Region | 5 |

Numbers change. Always read the **Amazon VPC quotas** page and Service Quotas for your account.

### Cost levers

| Item | How it bills | Lever |
|---|---|---|
| VPC, subnets, route tables, IGW, security groups | Free | Create freely |
| Public IPv4 address | Per hour each, in use or idle | Use ALB + private targets; delete idle EIPs; use IPv6 where possible |
| NAT Gateway | Per hour + per GB processed | Gateway endpoints for S3 and DynamoDB; one per AZ only where needed; consider IPv6 egress-only IGW |
| Interface endpoint (PrivateLink) | Per hour per AZ + per GB | Share endpoints centrally; only create those you use |
| Transit Gateway | Per attachment hour + per GB | Fewer attachments; peering for two VPCs |
| VPN | Per connection hour + data out | Direct Connect for heavy flows |
| Data transfer | Cross-AZ, cross-Region, out to internet | Same-AZ affinity, caching, CloudFront |
| Flow Logs | Ingestion and storage | Filter to rejects or key interfaces; S3 destination |

### When NOT to use (or to be careful)

- Do not build a **huge flat VPC** shared by everyone with no tier separation.
- Do not use the **default VPC** for production.
- Do not pick a **/28** VPC to "save addresses" and then run EKS. Services eat addresses.
- Do not rely on **overlapping CIDRs** with a plan to "fix it with NAT later". It is painful.
- Fully serverless apps (Lambda, DynamoDB, S3, API Gateway) can run with **no VPC at all**. Only attach Lambda to a VPC when it must reach private resources.

### Alternatives and equivalents

| Idea | AWS | Google Cloud | Azure |
|---|---|---|---|
| Private network | VPC (regional) | VPC network (global) | Virtual Network / VNet (regional) |
| Slice of addresses | Subnet (one AZ) | Subnet (regional, spans zones) | Subnet (regional, spans zones) |
| Internet door | Internet gateway + routes | Default internet gateway route | Default outbound access / public IP |
| Instance firewall | Security group | VPC firewall rules / tags | Network security group (NSG) |
| Subnet firewall | Network ACL | Hierarchical firewall policies | NSG on subnet |
| Share network | RAM shared subnets | Shared VPC | Virtual network peering, shared via hub |

Key difference: in AWS a subnet is tied to **one AZ**, so you build per-AZ subnets. In Google Cloud and Azure a subnet spans zones.

### Anti-patterns

- Using the default VPC and default security group in production.
- Allocating tiny subnets and running out of IPs.
- Overlapping CIDRs between environments that must connect.
- Public IPs on databases and app servers.
- A single NAT Gateway for a multi-AZ production system with no thought for failure.
- Creating VPCs by hand in the Console in each account (no IaC, no standard).
- Ignoring Flow Logs, then being unable to explain an incident.
- Opening `0.0.0.0/0` on SSH or RDP. Use Session Manager (see [039-ssm-session-manager](../../04-compute/039-ssm-session-manager/README.md)).

## 🌍 Real-world example

**Company:** an online ticket seller expects spikes during sales. 3 AZs, 2 Regions (primary and DR).

**Address plan:** `10.0.0.0/16` (prod us-east-1), `10.1.0.0/16` (prod us-west-2 DR), `10.16.0.0/16` (staging), `10.250.0.0/16` (shared tools). A `192.168.0.0/16` block is reserved for the office.

**Prod VPC `10.0.0.0/16`:**

| Subnet group | CIDRs (3 AZs) | Size each | Contents |
|---|---|---|---|
| Public | `10.0.0.0/24`, `10.0.1.0/24`, `10.0.2.0/24` | 251 usable | ALB, NAT Gateways |
| App (private) | `10.0.16.0/20`, `10.0.32.0/20`, `10.0.48.0/20` | 4,091 usable | ECS/EKS nodes and pods |
| Data (private, isolated) | `10.0.100.0/24`, `10.0.101.0/24`, `10.0.102.0/24` | 251 usable | Aurora, ElastiCache |
| Spare | `10.0.128.0/17` | 32,768 | Future growth |

**Traffic path:**

```mermaid
flowchart LR
    U["Users"] --> CF["CloudFront + WAF"]
    CF --> ALB["ALB (public subnets)"]
    ALB --> APP["App tasks (private subnets)"]
    APP --> DB["Aurora (data subnets)"]
    APP --> VPCE["S3 gateway endpoint"]
    APP --> NAT["NAT Gateway (per AZ)"]
    NAT --> EXT["Payment provider on the internet"]
```

**Design reasoning and numbers:**

- 3 NAT Gateways (one per AZ) keep outbound working if an AZ fails. The team accepts the extra monthly hourly charge for that availability.
- The **S3 gateway endpoint** removed an estimated 40 TB a month of S3 traffic from NAT, saving about 1,800 USD a month at typical NAT per-GB processing rates (verify current rates).
- The data subnets have **no route to the internet**, only local. Even a compromised app server cannot be used to send database files directly out through the DB layer.
- App subnets are large (/20) because each ECS/EKS task or pod takes a VPC IP. At peak 3,500 tasks run, so a /20 per AZ leaves headroom.
- DR VPC has a different CIDR so the two can later be connected with **inter-Region Transit Gateway peering** for replication.
- Flow Logs go to S3 with a 30-day lifecycle; rejects are queried in Athena.

## 🧹 Clean up

Delete in this order (dependencies first). Replace IDs with your own.

```bash
# 1. Detach and delete the internet gateway
aws ec2 detach-internet-gateway --internet-gateway-id igw-0123456789abcdef0 --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id igw-0123456789abcdef0

# 2. Delete the subnet(s)
aws ec2 delete-subnet --subnet-id subnet-0123456789abcdef0

# 3. Delete the VPC (also removes its main route table, default NACL and default SG)
aws ec2 delete-vpc --vpc-id $VPC_ID
```

If you used the "VPC and more" wizard, deleting the VPC in the Console offers to remove related resources too. Always check for leftover **NAT Gateways, Elastic IPs, endpoints and load balancers**, which cost money. Look for `DependencyViolation` errors; they name what is still attached.

## ⚠️ Common mistakes

- Overlapping CIDR blocks between VPCs or with on-premises, found only when you try to connect them.
- Making subnets too small, then running out of IPs (remember the 5 reserved addresses).
- Believing a VPC spans multiple Regions. It does not.
- Believing a subnet spans multiple AZs. It does not.
- Using the default VPC for real workloads.
- Calling a subnet "public" just because of its name. Only the route to an internet gateway makes it public.
- Forgetting that NAT Gateways and public IPv4 addresses cost money.
- Not turning on DNS hostnames when using private DNS endpoints or hosted zones.
- Deleting the VPC but leaving billable NAT Gateways, Elastic IPs or endpoints.
- Using `0.0.0.0/0` rules for convenience.

## ✅ Check yourself

**Beginner**

1. What is the largest and smallest IPv4 CIDR block you can give a VPC?
2. Is a VPC regional or zonal? What about a subnet?
3. How many addresses in a `/24` subnet can you actually use?

**Architect**

4. You must connect 40 VPCs and an on-premises network. What do you plan first and which service do you consider?
5. Why might one NAT Gateway per VPC be a poor choice for a production multi-AZ app?

<details>
<summary>Answers</summary>

1. Largest /16 (65,536 addresses), smallest /28 (16 addresses).
2. A VPC is regional (spans all AZs of one Region). A subnet lives in exactly one AZ.
3. 251: AWS reserves 5 (network, router, DNS, future use, broadcast).
4. Plan non-overlapping CIDRs centrally (IPAM or a registry), then use Transit Gateway in a hub-and-spoke design, with VPN or Direct Connect for on-premises.
5. NAT Gateway lives in one AZ. If that AZ fails, other AZs lose outbound internet. Cross-AZ traffic to a single NAT also costs money. Use one per AZ for HA.
</details>

## 🎤 Interview questions

1. **What is a VPC and what does it contain?**
   <details><summary>Answer</summary>A logically isolated virtual network in one Region with your IP range. It contains subnets, route tables, gateways (internet, NAT), security groups, NACLs, endpoints, and connects to other networks via peering, Transit Gateway, VPN or Direct Connect.</details>

2. **What makes a subnet public?**
   <details><summary>Answer</summary>Its route table has a route for `0.0.0.0/0` to an internet gateway (and its resources have public IPs or Elastic IPs). The name has no effect.</details>

3. **Security group vs network ACL?**
   <details><summary>Answer</summary>Security groups are stateful, attach to network interfaces and only have allow rules. NACLs are stateless, apply at the subnet boundary, have numbered allow and deny rules, and need rules for return traffic.</details>

4. **How do you avoid paying NAT charges for S3 traffic?**
   <details><summary>Answer</summary>Use a gateway VPC endpoint for S3. It adds a route in the route table and has no hourly or data processing charge.</details>

5. **You cannot add a peering connection because of overlapping CIDRs. What are your options?**
   <details><summary>Answer</summary>Re-IP one VPC (best long-term), or use PrivateLink to expose specific services across overlapping networks, or a NAT-based design with a translation layer. Prevent it with central IP planning.</details>

6. **How would you design a VPC for high availability?**
   <details><summary>Answer</summary>At least two (often three) AZs, subnets per tier per AZ, a NAT Gateway per AZ, load balancers across AZs, multi-AZ databases, endpoints for AWS services, and a second Region with a non-overlapping CIDR for DR.</details>

## 📚 Official docs

- [What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [VPC CIDR blocks](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html)
- [Subnets for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [Amazon VPC quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)
- [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)
- [AWS CLI reference: ec2 create-vpc](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpc.html)

## 🔗 Related topics

- Previous: [020. Access Analyzer and least privilege](../../02-iam-and-identity/020-access-analyzer-and-least-privilege/README.md)
- Next: [022. Subnets, route tables and gateways](../022-subnets-route-tables-and-gateways/README.md)
- Related: [023. Security groups and NACLs](../023-security-groups-and-nacls/README.md)
- Related: [029. Transit Gateway](../029-transit-gateway/README.md)
- Related: [030. PrivateLink and VPC endpoints](../030-privatelink-and-vpc-endpoints/README.md)
- Related: [004. Global infrastructure: Regions and AZs](../../01-aws-fundamentals/004-global-infrastructure-regions-and-azs/README.md)
