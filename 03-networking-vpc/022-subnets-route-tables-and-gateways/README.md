# 022. Subnets, Route Tables and Gateways

> Subnets slice your VPC into rooms, route tables are the road signs that say where traffic goes, and gateways are the doors to the internet or other networks.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (a VPC, subnets, route tables and an internet gateway cost nothing; we launch no servers and attach no public IPv4 addresses)

## 🧠 In plain English (real-world analogy)

Picture a **gated office campus** (your VPC).

- The campus is divided into **buildings** (subnets). Each building sits in one city block (one Availability Zone).
- Every building has a **signpost at its front door** (a route table). The sign says: "to reach Building 2, walk straight. To reach anywhere else, go to Gate A."
- **Gate A** is the main gate to the public road (an internet gateway). A building whose sign points to Gate A is a "public building". A building with no such sign is "private". It can only talk to the other buildings on the campus.
- A **side exit that only lets people out, never in** is like an egress-only internet gateway (for IPv6) or a NAT gateway (for IPv4).

| Analogy | AWS term |
|---|---|
| Campus | VPC |
| Building | Subnet |
| City block the building stands on | Availability Zone |
| Signpost at the door | Route table |
| One line on the signpost | Route (destination + target) |
| Main gate to the public road | Internet gateway (IGW) |
| Exit-only door | Egress-only internet gateway or NAT gateway |
| The sign that says "stay on campus" | The built-in `local` route |

**Where the analogy breaks:** a building can be "public" only if three things are true at once (a route to the IGW, a public IP on the machine, and firewalls that allow it). A signpost alone is not enough. Also, subnets are not security walls. Security groups and network ACLs do the guarding (see [023-security-groups-and-nacls](../023-security-groups-and-nacls/README.md)).

## 🤔 Why does this exist?

- **You need structure inside a network.** A flat network of 65,000 addresses is hard to reason about. Subnets let you group things: web servers here, databases there.
- **You need to survive a data center failure.** A subnet lives in exactly one AZ. By making one subnet per AZ you can spread servers across AZs.
- **You need to control who can reach what.** Putting databases in subnets that have no route to the internet is a simple, strong first layer of defence.
- **You need explicit paths.** Traffic must know where to go. Route tables make the paths visible, reviewable and changeable without touching servers.
- **You need controlled doors.** Gateways are the only ways in and out. Each one has a clear purpose, so you can add or remove connectivity on purpose.

## ⚡ In one minute

- A **subnet** is a slice of your VPC's IP range (CIDR block) that lives in **one** Availability Zone.
- A **route table** is a list of rules: "destination range -> target". Each subnet uses exactly one route table.
- Every route table has a `local` route so everything inside the VPC can reach everything else in the VPC. You cannot delete it.
- A subnet is called **public** when its route table sends `0.0.0.0/0` to an **internet gateway**. Otherwise it is **private**.
- Private subnets reach the internet outbound-only through a **NAT gateway** (see [024-nat-gateway](../024-nat-gateway/README.md)), or over IPv6 through an **egress-only internet gateway**.
- AWS picks the **most specific** matching route (longest prefix wins).
- AWS reserves **5 IP addresses** in every subnet, so a /24 gives you 251 usable addresses.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| CIDR block | A range of IP addresses written like `10.0.1.0/24`. The number after `/` says how big the range is. |
| Subnet | A smaller CIDR block inside the VPC, tied to one AZ. |
| Route table | A set of routes that decides where network traffic from a subnet is sent. |
| Route | One rule: a destination CIDR plus a target (gateway, NAT, peering, etc.). |
| Main route table | The route table used by any subnet you did not explicitly associate with another one. |
| Local route | Automatic route for the VPC's own CIDR. Keeps traffic inside the VPC. |
| Internet gateway (IGW) | The VPC's door to the public internet. Horizontally scaled, no bandwidth limit you manage, no hourly fee. |
| Egress-only internet gateway | An IPv6 exit-only door. Allows outbound, blocks unsolicited inbound. |
| Public subnet | A subnet whose route table has a route to an IGW. |
| Private subnet | A subnet with no route to an IGW. |
| Elastic IP (EIP) | A fixed public IPv4 address you own until you release it. |
| Target | The "next stop" in a route (for example `igw-...`, `nat-...`, `pcx-...`, `tgw-...`). |
| Blackhole | A route whose target no longer exists. Traffic matching it is dropped. |
| Longest prefix match | When many routes match, the one with the longest (most specific) mask wins. |

## 🟢 Level 1 - Beginner: the basics

### Carving up the VPC

Say your VPC is `10.0.0.0/16` (65,536 addresses). You split it into subnets:

| Subnet | CIDR | AZ | Total IPs | Usable IPs |
|---|---|---|---|---|
| public-a | 10.0.1.0/24 | us-east-1a | 256 | 251 |
| public-b | 10.0.2.0/24 | us-east-1b | 256 | 251 |
| private-a | 10.0.11.0/24 | us-east-1a | 256 | 251 |
| private-b | 10.0.12.0/24 | us-east-1b | 256 | 251 |

Why only 251? AWS keeps five addresses in every subnet. For `10.0.1.0/24`:

| Address | Used for |
|---|---|
| 10.0.1.0 | Network address |
| 10.0.1.1 | VPC router |
| 10.0.1.2 | Amazon DNS (the VPC base address plus two) |
| 10.0.1.3 | Reserved for future use |
| 10.0.1.255 | Network broadcast (reserved; broadcast is not supported) |

Subnet size rules: the **largest** subnet is `/16`, the **smallest** is `/28` (16 addresses, 11 usable). A subnet cannot span AZs, and its CIDR must not overlap another subnet in the same VPC.

### The big picture

```mermaid
flowchart TD
    Internet(("Internet"))
    IGW["Internet gateway"]
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph AZA["us-east-1a"]
            PubA["public-a 10.0.1.0/24"]
            PrivA["private-a 10.0.11.0/24"]
        end
        subgraph AZB["us-east-1b"]
            PubB["public-b 10.0.2.0/24"]
            PrivB["private-b 10.0.12.0/24"]
        end
    end
    Internet --- IGW
    IGW --- PubA
    IGW --- PubB
    PrivA -. "no route to IGW" .- IGW
    PrivB -. "no route to IGW" .- IGW
```

### Route tables, line by line

A **public** route table:

| Destination | Target | Meaning |
|---|---|---|
| 10.0.0.0/16 | local | Anything inside the VPC stays inside the VPC |
| 0.0.0.0/0 | igw-0abc1234 | Everything else (the whole IPv4 internet) goes out the internet gateway |

A **private** route table:

| Destination | Target | Meaning |
|---|---|---|
| 10.0.0.0/16 | local | VPC-internal traffic only |

That is the whole difference between "public" and "private". One line.

Three rules to memorise:

1. A subnet is associated with **exactly one** route table.
2. A route table can be shared by **many** subnets.
3. If you do not associate a subnet with a custom table, it uses the **main** route table. Keep the main table private and safe. Create custom tables on purpose for public subnets.

### What makes an instance reachable from the internet?

All of these must be true. Miss one and it fails:

| Check | Where you fix it |
|---|---|
| The subnet's route table has `0.0.0.0/0 -> igw-...` | Route table |
| The instance has a public IPv4 (auto-assigned or Elastic IP) or an IPv6 address | Subnet setting or EIP |
| The security group allows the port from the source | [023-security-groups-and-nacls](../023-security-groups-and-nacls/README.md) |
| The subnet's network ACL allows the traffic both ways | Same topic |
| Something is actually listening on that port | Your OS and app |

### First hands-on: build a public and a private subnet

**Region:** `us-east-1` (used in all examples). **Cost:** free. We create no servers and no public IPv4 addresses. (Note: AWS charges for every public IPv4 address, roughly half a US cent per hour each, including ones attached to instances. Always check the VPC pricing page. We avoid them here.)

**Console steps**

1. Open **VPC** in the Console and make sure the Region is **N. Virginia**.
2. Choose **Create VPC**. Select **VPC only**. Name: `lab-vpc`. IPv4 CIDR: `10.0.0.0/16`. Choose **Create VPC**.
3. Go to **Subnets -> Create subnet**. Pick `lab-vpc`. Add two subnets:
   - `lab-public-a`, AZ `us-east-1a`, CIDR `10.0.1.0/24`
   - `lab-private-a`, AZ `us-east-1a`, CIDR `10.0.11.0/24`
4. Go to **Internet gateways -> Create internet gateway**. Name `lab-igw`. Then **Actions -> Attach to VPC** and pick `lab-vpc`.
5. Go to **Route tables -> Create route table**. Name `lab-public-rt`, VPC `lab-vpc`.
6. Open `lab-public-rt` -> **Routes -> Edit routes -> Add route**: destination `0.0.0.0/0`, target **Internet Gateway** `lab-igw`. Save.
7. **Subnet associations -> Edit subnet associations**. Tick `lab-public-a`. Save.

**Same thing with the CLI**

```bash
export AWS_DEFAULT_REGION=us-east-1

# 1. The VPC
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=lab-vpc}]' \
  --query 'Vpc.VpcId' --output text)

# 2. Two subnets in the same AZ
PUB_SUBNET=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block 10.0.1.0/24 --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab-public-a}]' \
  --query 'Subnet.SubnetId' --output text)

PRIV_SUBNET=$(aws ec2 create-subnet --vpc-id $VPC_ID \
  --cidr-block 10.0.11.0/24 --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=lab-private-a}]' \
  --query 'Subnet.SubnetId' --output text)

# 3. Internet gateway, attached to the VPC
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=lab-igw}]' \
  --query 'InternetGateway.InternetGatewayId' --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID

# 4. A custom route table with a default route to the IGW
RT_ID=$(aws ec2 create-route-table --vpc-id $VPC_ID \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=lab-public-rt}]' \
  --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id $RT_ID \
  --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID

# 5. Associate only the public subnet with it
aws ec2 associate-route-table --route-table-id $RT_ID --subnet-id $PUB_SUBNET
```

Check your work:

```bash
aws ec2 describe-route-tables --route-table-ids $RT_ID \
  --query 'RouteTables[0].Routes[].[DestinationCidrBlock,GatewayId,State]' --output table
```

✅ You should see something like:

```text
-----------------------------------------------
|             DescribeRouteTables             |
+---------------+-------------------+---------+
|  10.0.0.0/16  |  local            |  active |
|  0.0.0.0/0    |  igw-0a1b2c3d4e5f |  active |
+---------------+-------------------+---------+
```

**What just happened?** You built a campus with two buildings. You added a main gate (IGW) and a signpost (`lab-public-rt`) that points outside traffic to the gate. You attached that signpost only to the public building. The private building still uses the VPC's main route table, which has only the `local` route, so it cannot reach the internet. Nothing here costs money.

## 🟡 Level 2 - Practitioner: using it for real

### Subnet settings you will actually touch

| Setting | What it does | Typical value |
|---|---|---|
| Auto-assign public IPv4 | New instances in this subnet get a public IPv4 address | On for public subnets only, and often off even there (use load balancers) |
| Auto-assign IPv6 | New instances get an IPv6 address | On if you run dual-stack |
| Resource name DNS A/AAAA record | Lets instance hostnames resolve | Leave default |
| Subnet type (public/private) | Just a naming idea. The real thing is the route table | n/a |

Turn off auto-assign public IP on a subnet:

```bash
aws ec2 modify-subnet-attribute --subnet-id $PUB_SUBNET --no-map-public-ip-on-launch
```

### Route targets you will meet

| Target | Looks like | Used for |
|---|---|---|
| local | `local` | Traffic inside the VPC (automatic) |
| Internet gateway | `igw-...` | Public internet, both ways (IPv4 and IPv6) |
| Egress-only IGW | `eigw-...` | IPv6 outbound only |
| NAT gateway | `nat-...` | IPv4 outbound only from private subnets |
| VPC peering | `pcx-...` | One-to-one VPC link ([028-vpc-peering](../028-vpc-peering/README.md)) |
| Transit gateway | `tgw-...` | Hub for many VPCs and on-premises ([029-transit-gateway](../029-transit-gateway/README.md)) |
| Virtual private gateway | `vgw-...` | VPN or Direct Connect to on-premises |
| Gateway endpoint | `vpce-...` (via prefix list) | Private access to S3 and DynamoDB ([030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md)) |
| Network interface | `eni-...` | Send traffic to an appliance such as a firewall |

### Mini scenario 1: private subnet with outbound internet (IPv6)

An app server in a private subnet needs to download updates over IPv6 but must not accept inbound connections.

```bash
# Give the VPC an Amazon-provided IPv6 block
aws ec2 associate-vpc-cidr-block --vpc-id $VPC_ID --amazon-provided-ipv6-cidr-block

# Create an egress-only internet gateway
EIGW_ID=$(aws ec2 create-egress-only-internet-gateway --vpc-id $VPC_ID \
  --query 'EgressOnlyInternetGateway.EgressOnlyInternetGatewayId' --output text)

# Route all IPv6 traffic from the private route table to it
aws ec2 create-route --route-table-id rtb-0private1234 \
  --destination-ipv6-cidr-block ::/0 --egress-only-internet-gateway-id $EIGW_ID
```

IPv6 addresses are globally unique and public, so there is no "private IPv6" and no NAT. The egress-only gateway is what keeps the subnet closed to the outside.

### Mini scenario 2: the most-specific route wins

You have this route table:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | igw-0abc |
| 172.16.0.0/12 | vgw-0def (VPN) |
| 172.16.5.0/24 | pcx-0123 (peering) |

Where does each packet go?

| Packet destination | Matches | Winner |
|---|---|---|
| 10.0.3.9 | 10.0.0.0/16 and 0.0.0.0/0 | `/16` is longer, so **local** |
| 172.16.5.20 | 172.16.0.0/12, 172.16.5.0/24 and 0.0.0.0/0 | `/24` is longest, so **peering** |
| 172.20.1.1 | 172.16.0.0/12 and 0.0.0.0/0 | `/12` is longer, so **VPN** |
| 8.8.8.8 | only 0.0.0.0/0 | **Internet gateway** |

The same rule applies to the `local` route: you may add a route **more specific** than the VPC CIDR (for example to send a slice of VPC traffic to a firewall appliance for inspection), and it will win over `local`. This is powerful and easy to get wrong, so check the docs page on route priority before doing it.

### Mini scenario 3: three-tier layout

A classic web app uses three subnet tiers in each AZ:

| Tier | Subnet CIDR (AZ a / AZ b) | Route table | Holds |
|---|---|---|---|
| Public | 10.0.1.0/24 / 10.0.2.0/24 | `0.0.0.0/0 -> IGW` | Load balancer, NAT gateway |
| Private app | 10.0.11.0/24 / 10.0.12.0/24 | `0.0.0.0/0 -> NAT` (one per AZ) | App servers |
| Private data | 10.0.21.0/24 / 10.0.22.0/24 | local only | Databases |

```mermaid
flowchart LR
    U["Users"] --> ALB["Load balancer (public subnets)"]
    ALB --> APP["App servers (private app subnets)"]
    APP --> DB[("Database (private data subnets)")]
    APP -. "outbound only" .-> NAT["NAT gateway (public subnet)"]
    NAT --> IGW["Internet gateway"]
```

Notice the database route table has **no** default route. Even if a security group is misconfigured, there is no path to the internet.

### Associating and replacing route tables

```bash
# See which subnets use which table
aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC_ID \
  --query 'RouteTables[].[RouteTableId,Associations[].SubnetId|join(`,`,@),Tags[?Key==`Name`]|[0].Value]' \
  --output table

# Move a subnet to another table (use the association id from describe-route-tables)
aws ec2 replace-route-table-association \
  --association-id rtbassoc-0abc123 --route-table-id rtb-0newtable
```

Changing a route takes effect within seconds, with no restart of instances.

### Integrations

| With | How it connects |
|---|---|
| EC2, ECS, EKS, RDS | You choose subnets when launching. DB subnet groups are lists of subnets in at least two AZs. |
| Load balancers | An internet-facing ALB or NLB needs public subnets in at least two AZs. |
| VPC endpoints | Gateway endpoints add a route-table entry. Interface endpoints add network interfaces in your subnets. |
| Transit Gateway | Attaches to one subnet per AZ ("attachment subnets") and needs routes in your tables. |
| VPC Flow Logs | Can be enabled per subnet to record accepted and rejected traffic. |
| VPC Reachability Analyzer | Tests the path through your route tables ([033-vpc-flow-logs-and-reachability-analyzer](../033-vpc-flow-logs-and-reachability-analyzer/README.md)). |

### Pricing basics

| Item | Cost model |
|---|---|
| VPC, subnets, route tables | Free |
| Internet gateway, egress-only internet gateway | No hourly fee |
| Public IPv4 addresses (any, including Elastic IPs and those on instances) | Charged per address per hour. Check the VPC pricing page for the current rate |
| NAT gateway | Hourly fee plus per-GB processed (see [024-nat-gateway](../024-nat-gateway/README.md)) |
| Data transfer | Internet egress and cross-AZ traffic are charged. See [008-billing-and-cost-basics](../../01-aws-fundamentals/008-billing-and-cost-basics/README.md) |

### Monitoring and troubleshooting

- Use the **Route table -> Routes** tab. Look at the `State` column. `blackhole` means the target was deleted.
- Use **Reachability Analyzer** to test "can A reach B?" and get the exact blocking hop.
- Use **VPC Flow Logs** to see whether packets arrive and whether they are `ACCEPT` or `REJECT`.

Common problems:

| Symptom | Likely cause | Fix |
|---|---|---|
| Instance in "public" subnet cannot reach internet | No public IP, or the subnet uses the main table with no IGW route | Add an EIP or auto-assign; associate the public route table |
| `Network vpc-... has no internet gateway attached` | IGW not attached to the VPC | `attach-internet-gateway` |
| Route shows `blackhole` | Target (NAT, peering, TGW attachment) was deleted | Delete or replace the route |
| `InvalidSubnet.Conflict: The CIDR '10.0.1.0/24' conflicts with another subnet` | Overlapping CIDR | Pick a non-overlapping range |
| `RouteAlreadyExists` | Same destination already in the table | Use `replace-route` |
| `DependencyViolation` when deleting an IGW | IGW still attached, or public IPs still in use | Detach, release EIPs, then delete |

## 🔴 Level 3 - Architect: designing with it

### Design patterns

| Pattern | Idea | Notes |
|---|---|---|
| Three-tier by AZ | Public, app, data subnets, repeated per AZ | The default for most workloads |
| One route table per tier per AZ | Lets each AZ have its own NAT gateway target | Keeps AZ failures isolated |
| Shared route table per tier | Fewer tables, simpler | Fine when the target is regional (IGW, TGW, regional NAT gateway) |
| Egress VPC | One VPC holds NAT and firewalls; others reach it via Transit Gateway | Central inspection, shared cost |
| Isolated subnets | No default route at all, access to AWS only via VPC endpoints | Highly regulated data |
| Dedicated attachment subnets | Small `/28` subnets used only for TGW attachments | Keeps big subnets free of plumbing |

### Trade-offs: public vs private placement

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Servers in public subnets with public IPs | Simple, no NAT cost | Large attack surface, public IPv4 fees | Throwaway labs, bastion-like roles |
| Servers in private subnets + NAT gateway | Not directly reachable, standard pattern | NAT hourly and per-GB cost | Most production workloads |
| Private subnets + VPC endpoints only | No internet path at all, lower NAT cost for AWS APIs | Endpoint cost and setup, only supported services | Regulated or AWS-API-heavy workloads |
| Private subnets + IPv6 and egress-only IGW | No NAT cost, no public IPv4 cost | Destination must support IPv6 | Modern dual-stack apps |

### IP planning (do this before you build)

- A VPC CIDR **cannot be shrunk**, and the primary CIDR cannot be changed. You can add up to 5 IPv4 CIDRs by default (adjustable up to 50 per the VPC quota page).
- Subnets cannot be resized. If you run out, you add new subnets.
- Plan for many addresses per node: EKS pods, Lambda in a VPC, and endpoints all consume IPs from subnets.
- Never overlap CIDRs across VPCs you may peer, connect through Transit Gateway, or link to on-premises. Overlaps are painful to fix later. AWS **VPC IPAM** helps you allocate non-overlapping ranges across accounts.
- Leave room. A common rule: use `/20` or `/19` for workload subnets, `/24` or `/28` for small infrastructure tiers.

### High availability and failure modes

- A subnet is in **one AZ**. If that AZ fails, everything in the subnet fails. HA means **at least two subnets in two AZs** per tier.
- An **internet gateway** is a regional, highly available, managed component. You do not run two.
- A **zonal NAT gateway** lives in one AZ. If you route all AZs to one NAT, an AZ failure in the NAT's AZ cuts off egress everywhere. Use one NAT per AZ with per-AZ route tables, or the newer regional NAT gateway.
- **Route changes are the biggest outage source.** A wrong `0.0.0.0/0` edit can black-hole production. Manage routes as code and review changes.

### Security and IAM

- Who can change routes can reroute traffic. Treat `ec2:CreateRoute`, `ec2:ReplaceRoute`, `ec2:AttachInternetGateway` and `ec2:AssociateRouteTable` as sensitive. Restrict them with IAM policies and Service Control Policies.
- **VPC Block Public Access (BPA)** is an account-level switch that can block internet gateway traffic for VPCs and subnets in a Region, with exclusions you choose. It is a strong guard rail against accidental exposure.
- Subnets are not firewalls. Use security groups and NACLs for access control.
- Turn on VPC Flow Logs for sensitive subnets and send them to S3 or CloudWatch Logs.
- Use CloudTrail to see who changed a route table.

### Quotas and limits (check Service Quotas; these are defaults from the VPC quotas page)

| Limit | Default |
|---|---|
| VPCs per Region | 5 (adjustable) |
| Subnets per VPC | 200 (adjustable) |
| Route tables per VPC | 200 (adjustable) |
| Routes per route table | 500 non-propagated (up to 1,000 with a quota increase, performance may suffer) |
| Propagated routes per route table | 100 (not adjustable. Advertise a summary route if you have more) |
| Internet gateways per Region | 5 (follows VPCs per Region) |
| IPv4 CIDR blocks per VPC | 5 (adjustable up to 50) |
| Elastic IPs per Region | 5 (adjustable) |

### When NOT to use plain public subnets

- For databases, caches, or internal APIs. Keep them private.
- For servers that only need to call AWS APIs. Use VPC endpoints.
- When you cannot afford a public IPv4 charge per address at scale. Use a load balancer, IPv6, or NAT.

### Alternatives and equivalents

| AWS concept | Google Cloud | Azure |
|---|---|---|
| Subnet (one AZ) | Subnet (regional, spans zones) | Subnet (regional, spans zones) |
| Route table per subnet | Routes are VPC-wide, selected by network tags | Route table (UDR) attached to subnets |
| Internet gateway | Implicit default route to internet gateway | Implicit; public IP per resource |
| NAT gateway | Cloud NAT | NAT Gateway |
| Egress-only IGW | Not needed (no public IPv6 by default) | Network security rules |

The key difference for GCP folks: in GCP a subnet is regional and spans all zones. In AWS you create a subnet per AZ. See [the GCP sibling repo](../../../GCP-HyperScaler/README.md).

### Anti-patterns

- Putting everything in the default VPC's public subnets.
- A single "main" route table shared by public and private subnets. Someone adds an IGW route and every private subnet becomes public.
- One subnet per VPC, in one AZ.
- Tiny subnets (`/28`) for workloads that scale, such as EKS nodes with many pods.
- Overlapping CIDRs between VPCs and on-premises.
- Editing production routes by hand in the Console.
- Using subnet names as the security model ("it is called private so it must be safe").

## 🌍 Real-world example

**Story:** "Northwind Logistics" runs an order API. Their first VPC used one `/24` subnet in one AZ with public IPs on every server. Two incidents followed: a port scan found an open database port, and an AZ event took everything down for 50 minutes.

**Redesign:**

1. New VPC `10.20.0.0/16`, planned with IPAM so it does not overlap their office (`192.168.0.0/16`) or their partner VPN (`10.30.0.0/16`).
2. Three tiers across three AZs, 9 subnets in total:

| Tier | Size | AZs | Why this size |
|---|---|---|---|
| Public (ALB, NAT) | /26 each | a, b, c | Few addresses needed |
| App (ECS tasks) | /22 each | a, b, c | About 1,000 addresses each for scale-out |
| Data (RDS, cache) | /26 each | a, b, c | Small, stable |

3. Route tables: one public (`0.0.0.0/0 -> IGW`), three app tables (one per AZ, each `0.0.0.0/0 -> NAT in the same AZ`), one data table (local only plus an S3 gateway endpoint route).
4. A gateway endpoint for S3 so image uploads never use the NAT.

```mermaid
flowchart TD
    Users --> IGW["IGW"]
    IGW --> ALB["ALB in 3 public subnets"]
    ALB --> App["ECS tasks in 3 private app subnets"]
    App --> RDS[("RDS Multi-AZ in 3 data subnets")]
    App --> NATa["NAT per AZ"]
    NATa --> IGW
    App -.-> S3E["S3 gateway endpoint"]
```

**Results (illustrative):** database no longer reachable from the internet; an AZ drill showed traffic shifting to two AZs in under a minute; NAT data processing charges fell by roughly 35 percent after the S3 endpoint absorbed upload traffic.

**Reasoning:** the cost of 3 NAT gateways is small next to downtime, and per-AZ route tables keep an AZ failure from spreading.

## 🧹 Clean up

Delete in reverse order of creation. Everything here is free, but tidy up anyway.

```bash
# Replace IDs with yours
aws ec2 disassociate-route-table --association-id rtbassoc-0abc123   # from describe-route-tables
aws ec2 delete-route --route-table-id $RT_ID --destination-cidr-block 0.0.0.0/0
aws ec2 delete-route-table --route-table-id $RT_ID
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID
aws ec2 delete-subnet --subnet-id $PUB_SUBNET
aws ec2 delete-subnet --subnet-id $PRIV_SUBNET
aws ec2 delete-vpc --vpc-id $VPC_ID
```

If you created an egress-only gateway: `aws ec2 delete-egress-only-internet-gateway --egress-only-internet-gateway-id $EIGW_ID` (before deleting the VPC).

Verify:

```bash
aws ec2 describe-vpcs --filters Name=tag:Name,Values=lab-vpc --query 'Vpcs[].VpcId'
```

It should print `[]`.

## ⚠️ Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Adding `0.0.0.0/0 -> igw` to the main route table | Every subnet using it becomes public | Keep main private; use custom tables for public subnets |
| Forgetting a public IP on an instance in a public subnet | No internet access even with an IGW route | Use an Elastic IP, auto-assign, or a load balancer |
| Making subnets too small | Cannot add nodes or pods later | Plan growth; use larger CIDRs for app tiers |
| Overlapping CIDRs | Peering and TGW refuse or break | Plan with IPAM before building |
| One NAT gateway for all AZs | AZ failure cuts egress, plus cross-AZ charges | NAT per AZ or a regional NAT gateway |
| Leaving blackhole routes | Silent drops | Review route tables after deleting targets |
| Assuming "private subnet" means secure | Security groups still matter | Layer controls |
| Forgetting resources are per Region | VPC "missing" | Check the Region selector |

## ✅ Check yourself

**Beginner**

1. What single thing makes a subnet "public"?
2. How many IP addresses does AWS reserve in each subnet, and how many are usable in a `/24`?
3. Can one subnet span two Availability Zones?

**Architect**

4. Why is it risky to use the main route table for public subnets?
5. A VPC has routes `0.0.0.0/0 -> igw`, `10.0.0.0/16 -> local`, `10.0.5.0/24 -> pcx`. Which target gets traffic for `10.0.5.9`, and why?

<details>
<summary>Answers</summary>

1. A route in its route table that sends `0.0.0.0/0` to an internet gateway. (Instances also need a public IP and open firewalls to be reachable.)
2. Five reserved addresses, so 251 usable in a `/24`.
3. No. A subnet lives in exactly one AZ. Use one subnet per AZ for resilience.
4. New subnets automatically use the main table. If it has an IGW route, any new subnet becomes public by accident. Keep main private and associate public subnets explicitly.
5. The peering connection (`pcx`). Longest prefix match: `10.0.5.0/24` is more specific than `10.0.0.0/16` (local) and `0.0.0.0/0`. This is a legal setup, but it overlaps the VPC's own range, which usually signals a CIDR planning mistake. Overlapping address plans between connected networks should be avoided.

</details>

## 🎤 Interview questions

<details>
<summary>1. Explain public vs private subnets in AWS.</summary>

A subnet is public if its route table has a route to an internet gateway for `0.0.0.0/0`. A private subnet has no such route. Private subnets reach the internet outbound-only via a NAT gateway (IPv4) or an egress-only internet gateway (IPv6). Instances also need a public IP to be reachable from the internet.
</details>

<details>
<summary>2. How does AWS choose between multiple matching routes?</summary>

Longest prefix match: the most specific route (largest prefix length) wins. If equal, static routes are preferred over propagated ones, with further tie-break rules in the docs. The `local` route is always present.
</details>

<details>
<summary>3. Why does AWS use one subnet per AZ?</summary>

A subnet is bound to one AZ, so spreading tiers across AZs requires one subnet per AZ. This gives fault isolation and lets you place per-AZ resources such as NAT gateways and load balancer nodes.
</details>

<details>
<summary>4. What is the difference between an internet gateway and a NAT gateway?</summary>

An IGW allows two-way internet traffic for resources with public IPs. A NAT gateway lets private instances start outbound IPv4 connections while blocking unsolicited inbound connections. A NAT gateway itself sits behind the IGW.
</details>

<details>
<summary>5. You run out of IPs in a subnet. What can you do?</summary>

You cannot resize a subnet. Add a new, larger subnet (and secondary CIDR to the VPC if needed), move or add workloads there, and plan IP use better, for example with IPAM, larger CIDRs, or IPv6.
</details>

<details>
<summary>6. How would you make a subnet reach S3 without internet access?</summary>

Create an S3 gateway endpoint and associate it with the subnet's route table. It adds a prefix-list route to S3, so traffic stays on the AWS network, with no NAT or IGW needed.
</details>

## 📚 Official docs

- [Amazon VPC quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)
- [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)
- [Regional NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html)

## 🔗 Related topics

- Previous: [021-vpc](../021-vpc/README.md)
- Next: [023-security-groups-and-nacls](../023-security-groups-and-nacls/README.md)
- [024-nat-gateway](../024-nat-gateway/README.md)
- [028-vpc-peering](../028-vpc-peering/README.md)
- [030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md)
- [004-global-infrastructure-regions-and-azs](../../01-aws-fundamentals/004-global-infrastructure-regions-and-azs/README.md)
