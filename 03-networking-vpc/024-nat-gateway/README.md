# 024. NAT Gateway

> A NAT gateway lets servers in a private subnet start connections to the internet (updates, APIs) while keeping the internet from starting connections back to them.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** Roughly a few cents per hour while it exists, plus a public IPv4 charge (a one-hour lab is well under 1 USD; delete it at the end)

## 🧠 In plain English (real-world analogy)

Imagine a **company with a switchboard operator**. Employees sit in private offices and have only internal extension numbers. They cannot be dialled from outside.

- When an employee wants to call a supplier, the operator places the call using **the company's one public phone number**.
- The supplier sees only the company's public number. They do not know which desk called.
- When the supplier replies, the operator remembers who asked and forwards the answer to the right desk.
- If a stranger calls the public number and asks for "the person at desk 7", the operator says: "I did not place any call for that. Goodbye."

That operator is a **NAT gateway** (NAT = Network Address Translation).

| Analogy | AWS term |
|---|---|
| Private office extension | Private IP address of an instance |
| Company public number | Elastic IP address on the NAT gateway |
| Operator | NAT gateway |
| Operator's call log | NAT connection table |
| Stranger calling in | Unsolicited inbound traffic (blocked) |
| The phone company | Internet gateway |

**Where the analogy breaks:** one operator works in one building (a classic NAT gateway lives in one Availability Zone). Also this operator is not free. You pay for every hour it is available and every gigabyte it handles. It is one of the most common causes of surprise AWS bills.

## 🤔 Why does this exist?

- **Private servers still need the outside world.** They must download OS patches, call payment APIs, pull container images, or reach third-party services.
- **Public IPs on every server are risky and cost money.** AWS charges for every public IPv4 address, and each one is an attack target.
- **You want one predictable outbound address.** Partners often allow-list your IP. One NAT gateway gives all your servers the same source IP.
- **Running your own NAT server is a chore.** The older approach (a "NAT instance") needs patching, scaling and failover. A NAT gateway is managed by AWS.

## ⚡ In one minute

- A NAT gateway gives **private subnets outbound internet access** for IPv4, with no inbound connections allowed from the internet.
- A classic (**zonal**) **public** NAT gateway sits in a **public subnet**, has an **Elastic IP**, and is reached through a route in the private subnet's route table: `0.0.0.0/0 -> nat-...`.
- A **private** NAT gateway (no Elastic IP) is for talking to other VPCs or on-premises networks, not the internet.
- A newer **regional NAT gateway** automatically spreads across AZs and does not need a public subnet.
- You pay **per hour** plus **per GB processed**, and standard data transfer rules still apply. Check the VPC pricing page.
- It supports TCP, UDP and ICMP, starts at 5 Gbps and scales automatically up to 100 Gbps.
- You cannot attach a security group to a NAT gateway.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| NAT | Rewriting a packet's address so many private hosts share one public address. |
| Zonal NAT gateway | The classic type: lives in one AZ, in one subnet. |
| Regional NAT gateway | Newer type: one resource that automatically expands across the AZs where you have workloads. |
| Public NAT gateway | Has an Elastic IP; used for internet access. |
| Private NAT gateway | Has no Elastic IP; used for private connections between networks. |
| Elastic IP (EIP) | A static public IPv4 address that you own until you release it. |
| Connection tracking | The table the NAT keeps so it can send replies to the right instance. |
| SNAT / port exhaustion | When there are not enough unique source ports left to open new connections to the same destination. |
| NAT instance | The old DIY way: an EC2 instance configured as a NAT. |
| DNS64 / NAT64 | A pair of features that let IPv6-only workloads reach IPv4 services via the NAT gateway. |
| Gateway endpoint | A free private route to S3 or DynamoDB that avoids the NAT. |
| Egress-only internet gateway | The IPv6 equivalent of outbound-only internet access. |

## 🟢 Level 1 - Beginner: the basics

### The picture

```mermaid
flowchart LR
    subgraph VPC["VPC"]
        subgraph PRIV["Private subnet"]
            APP["App server<br/>10.0.11.25"]
        end
        subgraph PUB["Public subnet"]
            NAT["NAT gateway<br/>private 10.0.1.10<br/>Elastic IP 203.0.113.9"]
        end
        IGW["Internet gateway"]
    end
    NET(("Internet<br/>api.example.com"))
    APP -->|"0.0.0.0/0 route"| NAT
    NAT --> IGW
    IGW --> NET
```

Step by step when the app calls `api.example.com`:

1. The app (10.0.11.25) sends a packet to the API.
2. The private subnet's route table says `0.0.0.0/0 -> nat-...`, so the packet goes to the NAT gateway.
3. The NAT gateway rewrites the source address to its own Elastic IP (203.0.113.9) and records the connection.
4. The packet leaves through the internet gateway.
5. The reply returns to the Elastic IP. The NAT gateway looks up its table and sends it back to 10.0.11.25.

If someone on the internet tries to connect to 203.0.113.9 first, there is no matching entry, so the packet is dropped.

### What you need before creating one

| Requirement | Why |
|---|---|
| A VPC with an internet gateway attached | The NAT hands packets to the IGW |
| A **public** subnet (route `0.0.0.0/0 -> igw`) | For a zonal public NAT gateway to live in |
| An **Elastic IP** | Its public address |
| A route in each private subnet's route table to the NAT | Otherwise nothing uses it |

(A regional NAT gateway does not need a public subnet. See Level 3.)

If any of these are new, read [021-vpc](../021-vpc/README.md) and [022-subnets-route-tables-and-gateways](../022-subnets-route-tables-and-gateways/README.md) first.

### First hands-on: create a zonal NAT gateway

**Region:** `us-east-1`. **Cost:** a NAT gateway bills for every hour it exists (a few cents per hour plus per-GB charges), and the Elastic IP is a public IPv4 address that is also billed. A short lab costs well under 1 USD, but **do the clean-up at the end**. This is where people forget and pay for weeks.

**Console steps**

1. Open **VPC -> NAT gateways -> Create NAT gateway**.
2. Name: `lab-nat-a`. Availability mode: **Zonal**. Subnet: choose a **public** subnet (for example `lab-public-a`).
3. Connectivity type: **Public**.
4. Elastic IP allocation ID: choose **Allocate Elastic IP**.
5. Choose **Create NAT gateway**. Wait until the state is **Available** (usually 1 to 2 minutes).
6. Open **Route tables**, select your **private** route table, **Routes -> Edit routes -> Add route**: destination `0.0.0.0/0`, target **NAT Gateway** `lab-nat-a`. Save.

**CLI**

```bash
export AWS_DEFAULT_REGION=us-east-1
PUB_SUBNET=subnet-0aaa111122223333a     # a PUBLIC subnet
PRIV_RT=rtb-0bbb444455556666b           # the PRIVATE route table

# 1. Allocate an Elastic IP
EIP_ALLOC=$(aws ec2 allocate-address --domain vpc \
  --query AllocationId --output text)

# 2. Create the NAT gateway in the public subnet
NAT_ID=$(aws ec2 create-nat-gateway \
  --subnet-id $PUB_SUBNET --allocation-id $EIP_ALLOC \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=lab-nat-a}]' \
  --query 'NatGateway.NatGatewayId' --output text)

# 3. Wait until it is available
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_ID

# 4. Send the private subnet's default route through it
aws ec2 create-route --route-table-id $PRIV_RT \
  --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_ID
```

Check it:

```bash
aws ec2 describe-nat-gateways --nat-gateway-ids $NAT_ID \
  --query 'NatGateways[0].[State,ConnectivityType,NatGatewayAddresses[0].PublicIp]' \
  --output text
```

✅ You should see something like:

```text
available    public    203.0.113.9
```

(An address like `203.0.113.9` is a documentation example. Yours will differ.)

To test it, launch a tiny instance in the private subnet (with an SSM role, see [Level 2](#-level-2---practitioner-using-it-for-real)) and run `curl -s https://checkip.amazonaws.com`. It should print the NAT gateway's Elastic IP.

**What just happened?** You created the operator (NAT gateway) in the public building, gave it a public phone number (Elastic IP), and told the private building's signpost to send all outside-bound traffic to the operator. Any server in that private subnet can now call out, and anything it fetches arrives as a reply, but no one outside can start a conversation.

## 🟡 Level 2 - Practitioner: using it for real

### The two classic types and the connectivity types

| Type | Placement | Needs EIP | Used for |
|---|---|---|---|
| Zonal, public | Public subnet in one AZ | Yes | Private subnets reaching the internet |
| Zonal, private | Any subnet | No | Reaching other VPCs or on-premises through a transit gateway or virtual private gateway, often to hide overlapping CIDRs |
| Regional (public) | Standalone resource, spans AZs automatically | Managed for you in automatic mode | Internet access with less plumbing |

The NAT gateway docs state that regional NAT gateways do **not** support private NAT. Use zonal NAT gateways for private NAT.

### Mini scenario 1: one NAT per AZ, per-AZ route tables

For resilience, each AZ gets its own NAT gateway and its own route table.

| AZ | Private subnet | Route table | Default route target |
|---|---|---|---|
| us-east-1a | 10.0.11.0/24 | rtb-private-a | nat-aaa (in public-a) |
| us-east-1b | 10.0.12.0/24 | rtb-private-b | nat-bbb (in public-b) |

```bash
# Second NAT in AZ b
EIP_B=$(aws ec2 allocate-address --domain vpc --query AllocationId --output text)
NAT_B=$(aws ec2 create-nat-gateway --subnet-id $PUB_SUBNET_B --allocation-id $EIP_B \
  --query 'NatGateway.NatGatewayId' --output text)
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_B
aws ec2 create-route --route-table-id $PRIV_RT_B \
  --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_B
```

If AZ `a` fails, AZ `b` keeps its internet access. It also avoids cross-AZ data charges, because traffic stays in its own AZ.

### Mini scenario 2: the regional NAT gateway (simpler setup)

The docs describe regional NAT gateways as expanding and contracting across AZs based on where your workloads run. You choose the VPC, not a subnet:

```bash
aws ec2 create-nat-gateway --vpc-id vpc-0abc1234def567890 --availability-mode regional
```

Notes from the AWS docs:

- You do **not** need a public subnet to host it.
- You can use the **same route entry** (one NAT id) for private subnets in all AZs.
- It can take **up to 60 minutes** to expand to a new AZ after the first resource appears there. Until then, traffic is processed by the gateway in an existing AZ (cross-AZ).
- Two modes: **automatic** (AWS manages IPs and AZ expansion, recommended) and **manual** (you manage IPs per AZ, using `associate-nat-gateway-address`).
- Up to 32 IP addresses per AZ (versus 8 for zonal), which raises concurrent-connection capacity to popular destinations.
- Not supported in constrained Availability Zones, and no private NAT.
- Converting from zonal resets existing connections, so use a maintenance window.

Check the current pricing and Region availability on the VPC pricing page before standardising on it.

### Mini scenario 3: stop paying NAT fees for S3 traffic

Your private servers upload 2 TB a month to S3 through the NAT. At the per-GB processing fee, that is a real bill, and it is avoidable. Add a free **S3 gateway endpoint** so S3 traffic skips the NAT:

```bash
aws ec2 create-vpc-endpoint --vpc-id $VPC_ID \
  --service-name com.amazonaws.us-east-1.s3 \
  --route-table-ids $PRIV_RT --vpc-endpoint-type Gateway
```

This adds a route to the prefix list for S3 in the route table. More specific than `0.0.0.0/0`, so it wins. S3 and DynamoDB gateway endpoints have no hourly charge. See [030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md). The AWS docs on NAT gateway pricing also suggest endpoints and same-AZ placement as ways to cut data charges.

### Mini scenario 4: find the heavy talker

NAT cost spikes. Who is sending all the data?

1. Enable **VPC Flow Logs** on the NAT gateway's network interface (find it by searching the NAT id in the interface description) or on the private subnets.
2. Query the logs with CloudWatch Logs Insights or Athena for the top source addresses by bytes.
3. Common culprits: container image pulls, backups to non-AWS destinations, log shipping to a third-party SaaS, and software downloads on every instance boot.

### Facts to know (from the NAT gateway docs)

| Topic | Fact |
|---|---|
| Protocols | TCP, UDP, ICMP |
| Bandwidth | Starts at 5 Gbps, scales automatically to 100 Gbps |
| Packets | 1 million packets per second, scales to 10 million, beyond that drops |
| Connections | Up to 55,000 simultaneous connections per IP to each unique destination (IP, port, protocol). Add IPs to raise it |
| Elastic IPs per zonal public NAT | 2 by default, can request up to 8 |
| Security groups | Cannot be attached to a NAT gateway. Use SGs on your instances |
| NACLs | Apply on the NAT's subnet. NAT uses ports 1024-65535 |
| MTU | Supports up to 8500, keep instances at 1500 for internet traffic |
| Through peering | You cannot route internet-bound traffic from a peered VPC through a NAT gateway |
| From VPN / Direct Connect | Not via a virtual private gateway. Possible via a transit gateway |

### Pricing model

| Item | How it is charged |
|---|---|
| NAT gateway availability | Per hour it exists (even with no traffic) |
| Data processed | Per GB through the gateway, in both directions |
| Elastic IP / public IPv4 | Per public IPv4 address per hour |
| Data transfer out to the internet | Normal internet egress rates, on top |
| Cross-AZ traffic | If instances send traffic to a NAT in another AZ, normal inter-AZ transfer applies |

In us-east-1 the hourly and per-GB rates have been roughly 4.5 US cents each. **Check the VPC pricing page for current numbers.** A single always-on zonal NAT gateway costs on the order of 30 to 35 USD per month before any data. Three AZs triple that. For a small dev environment that can exceed the cost of the servers.

### Integrations

| With | How |
|---|---|
| Route tables | The only way to use a NAT: add a route to its id |
| EC2 / ECS / EKS / Lambda in a VPC | Their outbound internet traffic uses the NAT if routes point to it |
| CloudWatch | Metrics for connections, bytes, port allocation errors |
| VPC Flow Logs | See who sends what through it |
| Transit Gateway | Centralised egress: spoke VPCs route `0.0.0.0/0` to a TGW and an egress VPC holds the NATs |
| Network Firewall | Placed before the NAT in an egress VPC to filter by domain |
| Route 53 Resolver DNS64 | With NAT64 for IPv6-only workloads |

### Monitoring and troubleshooting

CloudWatch metrics to watch (namespace `AWS/NATGateway`): `BytesOutToDestination`, `BytesInFromSource`, `ActiveConnectionCount`, `ConnectionAttemptCount`, `ConnectionEstablishedCount`, `ErrorPortAllocation`, `PacketsDropCount`, `IdleTimeoutCount`.

| Symptom | Likely cause | Fix |
|---|---|---|
| Private instance cannot reach internet | Route missing, NAT not `available`, NAT in a subnet without IGW route, NACL blocking | Check route target, NAT state, the NAT subnet's route table (`0.0.0.0/0 -> igw`), and NACLs |
| `Network is unreachable` or timeouts for only one AZ | Route table for that AZ points to a deleted NAT (`blackhole`) | Fix the route |
| `ErrorPortAllocation` > 0 | Too many connections to one destination from one IP | Add Elastic IPs (up to 8), spread over multiple NATs, reuse connections (keep-alive) |
| Connections drop after long idle | NAT idle timeout (about 350 seconds for TCP) | Enable TCP keep-alives on clients |
| Huge bill | Heavy traffic through NAT | Endpoints for AWS services, same-AZ placement, compress, cache |
| `InvalidAllocationID.NotFound` | EIP in another Region or released | Allocate in the same Region |
| `NatGatewayLimitExceeded` | At the per-AZ quota | Delete unused ones or ask for a quota raise |

Verify what the instance sees:

```bash
curl -s https://checkip.amazonaws.com
# 203.0.113.9   <- should match the NAT's Elastic IP
```

## 🔴 Level 3 - Architect: designing with it

### Design patterns

| Pattern | Idea | Notes |
|---|---|---|
| NAT per AZ (zonal) | One NAT and one route table per AZ | Classic HA design; stays zone-local |
| Regional NAT gateway | One NAT resource, auto-expands | Less plumbing, one route target; check current limits and pricing |
| Centralised egress VPC | Spoke VPCs send `0.0.0.0/0` to Transit Gateway; an egress VPC holds NATs and optionally a firewall | One place to inspect and allow-list; adds TGW data charges and a shared failure domain |
| Endpoints first | Gateway and interface endpoints for AWS services | Removes much of the NAT traffic |
| IPv6 with egress-only IGW | Dual-stack workloads use IPv6 for outbound | No NAT fees; destination must support IPv6 |
| NAT64 / DNS64 | IPv6-only subnets reach IPv4 services via NAT | For IPv6-only designs |
| Private NAT | Translate overlapping private ranges | Use zonal private NAT with a transit gateway |

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Zonal NAT per AZ | Predictable, AZ-isolated, well understood | Most plumbing; cost multiplies per AZ | Production, strict AZ isolation |
| Single zonal NAT | Cheapest | AZ failure cuts egress for others; cross-AZ charges | Dev/test only |
| Regional NAT gateway | Simpler routes, no public subnet, more IPs | Newer; automatic expansion can take up to 60 min; no private NAT | New builds that want less plumbing |
| NAT instance (self-managed EC2) | Cheap for tiny loads, flexible, can host extra tools | You patch, scale, fail over; limited throughput | Very small dev setups, special features |
| Centralised egress with firewall | Domain filtering, one audit point | Cost and complexity, shared blast radius | Regulated or multi-account organisations |
| VPC endpoints instead | No NAT cost for AWS APIs | Per-endpoint hourly (interface type); only for supported services | Heavy AWS-service traffic |
| IPv6 + egress-only IGW | Free outbound, no public IPv4 | Needs IPv6-capable destinations | Modern stacks |

### HA, DR and SLA

- A zonal NAT gateway is "implemented with redundancy in that zone". It does not protect against the loss of the **AZ**. For AZ-level HA use one per AZ (or the regional NAT gateway).
- Route-table design matters as much as the gateway: each AZ's private route table must target its own NAT, or you re-introduce a single point of failure.
- Automating failover between NATs is rarely needed. Keep it simple: independent per-AZ paths.
- DR across Regions: NAT gateways are regional. Recreate them from infrastructure as code in the DR Region. Remember that the **source IP changes**, so partners that allow-list your IP must be told about the DR addresses in advance.
- Keep Elastic IPs when you rebuild. Releasing and reallocating changes the allow-listed IP.

### Security and IAM

- A NAT gateway filters nothing by itself. If a compromised server can reach the internet, it can exfiltrate data. Add controls:
  - Restrict instance **security group egress** to what is needed.
  - Use **AWS Network Firewall** or a proxy for domain allow-lists.
  - Use **VPC endpoint policies** so S3 access via an endpoint is limited to your buckets.
- Log with **VPC Flow Logs** and review for unusual destinations. GuardDuty can alert on suspicious egress and DNS.
- IAM actions to guard: `ec2:CreateNatGateway`, `ec2:DeleteNatGateway`, `ec2:CreateRoute`, `ec2:ReplaceRoute`, `ec2:AllocateAddress`.
- Use SCPs to forbid creating NAT gateways in accounts that must be fully isolated.

### Cost levers

| Lever | Effect |
|---|---|
| Delete idle dev NATs (schedule off-hours, or use infrastructure as code to tear down) | Saves the hourly fee |
| S3 and DynamoDB gateway endpoints | Free; removes that traffic from the NAT |
| Interface endpoints for busy AWS APIs (ECR, CloudWatch Logs, STS, etc.) | Hourly cost, but often cheaper than NAT per-GB at volume. Do the arithmetic |
| Keep traffic in the same AZ as its NAT | Avoids cross-AZ transfer |
| Use IPv6 and an egress-only IGW where possible | No NAT charge |
| Cache and mirror (artifact repositories, container registry pull-through caches) | Fewer downloads |
| Compress logs and batch uploads | Less data processed |
| Fewer NATs in non-prod | Accept lower resilience in dev |
| Use Cost Explorer filtered by usage type `NatGateway-Bytes` and `NatGateway-Hours` | Find the biggest part |

Rule of thumb: if your NAT data processing line is bigger than your instance line, look for an endpoint or a chatty process.

### Quotas and limits

| Limit | Default |
|---|---|
| NAT gateways per Availability Zone | 5 (adjustable) |
| Elastic IPs per Region | 5 (adjustable) |
| Elastic IPs per zonal public NAT gateway | 2 (adjustable up to 8) |
| Bandwidth | 5 Gbps, scales to 100 Gbps |
| Packets per second | 1 million, scales to 10 million |
| Simultaneous connections per IP per unique destination | 55,000 |
| Regional NAT, IPs per AZ | Up to 32 (per docs) |

### When NOT to use a NAT gateway

- The workload only talks to AWS services: use VPC endpoints.
- The workload is IPv6-capable: use an egress-only internet gateway.
- You need inbound connections from the internet: use a load balancer or public IPs with proper security groups.
- Tiny hobby setups where a NAT costs more than everything else: consider public subnets with tight security groups, a NAT instance, or Session Manager plus endpoints.
- Traffic from a peered VPC that expects to use your NAT (not supported through peering).
- Very high, sustained throughput beyond what one NAT per AZ supports. Split subnets across several NATs.

### Alternatives and equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| NAT gateway (zonal, regional) | Cloud NAT (regional, managed by Cloud Router) | Azure NAT Gateway (zonal or zone-redundant standard) |
| NAT instance | Self-managed NAT VM | Self-managed NVA |
| Egress-only IGW | Not needed (IPv6 is not inbound by default with firewall) | NSG rules |
| Gateway endpoint for S3 | Private Google Access | Service endpoints / private link |

In GCP, Cloud NAT is a regional service by design, similar in spirit to AWS's new regional NAT gateway. See [the GCP sibling repo](../../../GCP-HyperScaler/README.md).

### Anti-patterns

- One NAT for three AZs in production.
- Forgetting to delete lab NATs.
- Sending S3, ECR and CloudWatch traffic through NAT with no endpoints.
- Putting the NAT in a private subnet (it must be in a public subnet for the zonal public type).
- No egress controls: "private" does not mean "can't exfiltrate".
- Relying on the NAT's IP for security without telling partners about DR Region changes.
- Releasing an Elastic IP that a partner has allow-listed.
- Ignoring `ErrorPortAllocation`.

## 🌍 Real-world example

**Story:** "Pixelforge", a game studio, runs build workers and an API on ECS in three AZs. The first monthly bill after launch shows 2,900 USD for "EC2-Other". The team investigates.

**Findings (illustrative):**

1. One NAT gateway in `us-east-1a` served all three AZs. Two-thirds of traffic crossed AZs.
2. Build workers pulled 6 TB a month of container images and dependencies through the NAT.
3. Log shipping to S3 added another 3 TB through the NAT.

**Changes:**

1. One zonal NAT gateway per AZ, per-AZ route tables (removes cross-AZ transfer, adds AZ resilience).
2. S3 gateway endpoint (free). ECR API, ECR Docker and CloudWatch Logs interface endpoints in the three AZs.
3. A pull-through cache for public images in ECR.
4. Build workers moved to run only during working hours.

```mermaid
flowchart LR
    W["ECS tasks and build workers (private subnets, 3 AZs)"] -->|"S3 gateway endpoint"| S3[("S3")]
    W -->|"interface endpoints"| AWS["ECR, CloudWatch Logs"]
    W -->|"only what is left: third-party APIs"| NAT["NAT per AZ"]
    NAT --> IGW["IGW"]
```

**Result (illustrative):** NAT data processed fell from about 9 TB to about 1.2 TB per month. Endpoint hourly fees added a few hundred dollars, but the combined network line dropped by more than half. Builds also became faster because images came over the AWS network.

**Reasoning:** the architecture followed the traffic. AWS-to-AWS traffic uses endpoints. Only genuinely external traffic uses the NAT, and each AZ is self-sufficient.

## 🧹 Clean up

NAT gateways and Elastic IPs bill until deleted. Do this in order.

```bash
# 1. Remove the route that uses the NAT
aws ec2 delete-route --route-table-id $PRIV_RT --destination-cidr-block 0.0.0.0/0

# 2. Delete the NAT gateway and wait until it is fully deleted
aws ec2 delete-nat-gateway --nat-gateway-id $NAT_ID
aws ec2 wait nat-gateway-deleted --nat-gateway-ids $NAT_ID

# 3. Release the Elastic IP (only after the NAT is gone)
aws ec2 release-address --allocation-id $EIP_ALLOC
```

Repeat for any second NAT (`$NAT_B`) and its Elastic IP. For a regional NAT gateway use the same `delete-nat-gateway` command, then release any Elastic IPs you supplied yourself.

Verify nothing is left:

```bash
aws ec2 describe-nat-gateways --filter Name=state,Values=pending,available \
  --query 'NatGateways[].NatGatewayId'
aws ec2 describe-addresses --query 'Addresses[].[PublicIp,AllocationId,AssociationId]'
```

Both should be empty, except for addresses you intentionally keep. An Elastic IP that is not associated with anything is **still billed**.

## ⚠️ Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Placing the NAT in a private subnet | No path to the IGW, so no internet | Put zonal public NATs in public subnets |
| Forgetting the route from private subnets | NAT exists but nothing uses it | Add `0.0.0.0/0 -> nat-...` |
| Single NAT for all AZs in production | AZ failure cuts egress, cross-AZ fees | One per AZ or regional NAT |
| Leaving lab NATs running | Hourly charges accumulate | Clean up, use budgets and alerts |
| Releasing the EIP before the NAT is deleted | Fails, or confusion | Delete NAT, wait, then release |
| Sending AWS-API traffic through NAT | Pays per GB for avoidable traffic | Endpoints |
| Expecting a security group on the NAT | Not supported | Use SGs on instances, NACLs on subnet, Network Firewall |
| Expecting inbound access through NAT | Blocked by design | Use a load balancer or public endpoint |
| Not watching `ErrorPortAllocation` | Random connection failures under load | Add IPs, reuse connections |

## ✅ Check yourself

**Beginner**

1. What does a NAT gateway allow, and what does it block?
2. In which kind of subnet do you place a zonal public NAT gateway?
3. What do you need to add to the private subnet's route table so it uses the NAT gateway?

**Architect**

4. Your NAT bill is high and most traffic is to S3 and ECR. What do you do, and why does it work?
5. Why is one NAT gateway for three AZs a weak production design, and what are two ways to fix it?

<details>
<summary>Answers</summary>

1. It allows instances in private subnets to start outbound IPv4 connections (and receive the replies). It blocks connections started from the internet.
2. A public subnet, one with a route `0.0.0.0/0` to an internet gateway, because the NAT gateway hands traffic to the IGW.
3. A route `0.0.0.0/0` with the NAT gateway id as the target.
4. Add an S3 gateway endpoint (free) and interface endpoints for ECR (API and Docker) and other busy AWS services. Traffic to those services follows more specific endpoint routes or private DNS to the endpoint, so it no longer passes through the NAT and no longer incurs NAT data processing charges. Also keep traffic in the same AZ as its NAT.
5. If that NAT's AZ fails, the other AZs lose internet access, and cross-AZ traffic costs extra. Fix: one zonal NAT per AZ with per-AZ route tables, or use a regional NAT gateway, which expands across AZs automatically.

</details>

## 🎤 Interview questions

<details>
<summary>1. How does a NAT gateway work?</summary>

It sits in a public subnet with an Elastic IP. Private instances route `0.0.0.0/0` to it. It rewrites the source address to its own and tracks the connection, sends traffic via the internet gateway, and maps replies back. Unsolicited inbound traffic has no entry and is dropped.
</details>

<details>
<summary>2. What is the difference between a public and a private NAT gateway?</summary>

A public NAT gateway has an Elastic IP and provides internet access. A private NAT gateway has no Elastic IP and is used to reach other VPCs or on-premises networks through a transit gateway or virtual private gateway. Traffic sent from a private NAT to an internet gateway is dropped.
</details>

<details>
<summary>3. How do you make NAT highly available?</summary>

A zonal NAT gateway is redundant within its AZ but not across AZs. Deploy one per AZ with an AZ-specific route table pointing to the local NAT. Alternatively, use the regional NAT gateway, which expands across AZs automatically.
</details>

<details>
<summary>4. How do you reduce NAT gateway costs?</summary>

Use S3 and DynamoDB gateway endpoints, interface endpoints for chatty AWS services, keep traffic same-AZ, use IPv6 with an egress-only internet gateway where possible, cache downloads, delete idle NATs in non-production, and use Cost Explorer to find the largest flows.
</details>

<details>
<summary>5. What is port exhaustion and how do you handle it?</summary>

Each IP supports up to 55,000 simultaneous connections to a single destination (IP, port, protocol). If more are needed, new connections fail and `ErrorPortAllocation` rises. Add more Elastic IPs (up to 8 on a zonal NAT), split workloads across NATs, and reuse connections with keep-alive.
</details>

<details>
<summary>6. NAT gateway or NAT instance?</summary>

NAT gateway is managed, scales to 100 Gbps and is the default. A NAT instance is cheaper only for tiny loads and requires you to patch, scale, and handle failover. Use it only when you need features a gateway lacks.
</details>

## 📚 Official docs

- [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [NAT gateway basics](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html)
- [Regional NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html)
- [NAT gateway pricing](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-pricing.html)
- [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)
- [Amazon VPC quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)

## 🔗 Related topics

- Previous: [023-security-groups-and-nacls](../023-security-groups-and-nacls/README.md)
- Next: [025-route53](../025-route53/README.md)
- [022-subnets-route-tables-and-gateways](../022-subnets-route-tables-and-gateways/README.md)
- [030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md)
- [029-transit-gateway](../029-transit-gateway/README.md)
- [033-vpc-flow-logs-and-reachability-analyzer](../033-vpc-flow-logs-and-reachability-analyzer/README.md)
