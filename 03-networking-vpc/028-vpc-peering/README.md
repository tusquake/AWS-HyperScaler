# 028. VPC Peering

> VPC peering connects two VPCs with a private link so resources can talk using private IP addresses. Use it for a few simple, direct VPC-to-VPC connections, in one or many accounts or regions.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** about $0 (the peering connection is free; small EC2 test instances optional)

---

## 🧠 In plain English (real-world analogy)

Two **office buildings** each have their own private network and badge system. You build a **sky bridge** between them. People can walk across, but only through that one bridge, and only to the floors you open.

Key rules of the bridge:

- It joins **exactly two** buildings.
- If building A is bridged to B, and B is bridged to C, people in A **cannot walk through B to reach C**. Each pair needs its own bridge.
- Both buildings must agree to build it (one asks, one accepts).
- The two buildings cannot have the same street-numbering scheme (overlapping address ranges), or nobody knows where to go.

| Sky-bridge analogy | AWS term |
|---|---|
| Building | A **VPC** (Virtual Private Cloud) |
| Sky bridge | **Peering connection** |
| Asking to build it | **Requester VPC** |
| Agreeing to build it | **Accepter VPC** |
| Street-number scheme | **CIDR block** (IP range) |
| Signs pointing toward the bridge | **Route table entries** |
| Floor access badge | **Security group rules** |

> 💡 **Where the analogy breaks:** a sky bridge is a physical structure that you could crowd. A peering connection has **no bandwidth bottleneck and no single point of failure**: it uses the same AWS network fabric, not a gateway you must size.

---

## 🤔 Why does this exist?

- Resources in different VPCs cannot talk privately by default. VPCs are isolated.
- Going through the public internet (with public IPs, NAT and internet gateways) is slower, costlier and less safe.
- Teams and environments often live in **separate VPCs** (dev, prod, shared services) or **separate accounts**. They still need a few private paths.
- It is the **simplest** way to link two VPCs. No extra hourly charge, no extra hardware.

---

## ⚡ In one minute

- A **VPC peering connection** is a one-to-one private network link between two VPCs.
- Works **same account or cross-account**, **same region or cross-region** (inter-region peering).
- Traffic uses **private IPs** and stays on the AWS backbone (cross-region traffic is encrypted).
- **No overlapping CIDRs.** Not allowed.
- **Not transitive.** A-B and B-C does not give A-C.
- You must **accept** the request, then add **routes on both sides** and allow traffic in **security groups**.
- The connection has **no hourly fee**. You pay for data transfer between AZs or regions.
- Doesn't scale to many VPCs (full mesh = n*(n-1)/2 connections). For many VPCs use Transit Gateway (see [029-transit-gateway](../029-transit-gateway/README.md)).

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **VPC** | Your private network in AWS, with its own IP range (see [021-vpc](../021-vpc/README.md)) |
| **CIDR** | Classless Inter-Domain Routing notation for an IP range, like `10.0.0.0/16` |
| **Peering connection** | The link object, with an ID like `pcx-0abc123def456789a` |
| **Requester / Accepter** | The VPC that asks for the link / the VPC that approves it |
| **Route table** | A list of rules saying where to send traffic for each destination range |
| **Transitive routing** | Passing traffic through a middle network to a third one (peering does not allow it) |
| **Overlapping CIDR** | Two VPCs whose IP ranges share addresses (blocks peering) |
| **Edge to edge routing** | Using a peer's VPN, internet gateway or NAT through the peering (not allowed) |
| **Security group reference** | A rule that allows traffic from another security group instead of an IP range |
| **Inter-region peering** | Peering between VPCs in different regions |
| **DNS resolution support** | Option to resolve the peer's private DNS names to private IPs |
| **Prefix list** | A named list of CIDRs you can reuse in routes and security groups |

---

## 🟢 Level 1 - Beginner: the basics

### What it looks like

```mermaid
flowchart LR
    subgraph A["VPC A  10.0.0.0/16"]
        EA["EC2 10.0.1.10"]
    end
    subgraph B["VPC B  172.16.0.0/16"]
        EB["EC2 172.16.1.20"]
    end
    EA <-->|"pcx-0abc123def456789a"| EB
```

For `10.0.1.10` to reach `172.16.1.20`:

1. VPC A's route table must say: "`172.16.0.0/16` goes to the peering connection".
2. VPC B's route table must say: "`10.0.0.0/16` goes to the peering connection".
3. The security group on the target must allow the traffic.
4. The network ACL (subnet firewall) must allow it too (the default one allows all).

Miss any one of the four and it fails. This is why people say "peering is easy to make and easy to misconfigure".

### How it works under the hood

A VPC is a **software-defined network**. AWS runs a mapping layer that knows which virtual interface owns which IP. When you peer two VPCs, AWS tells that layer "traffic for the other VPC's range may be delivered directly between the two networks". There is **no gateway box**, no tunnel to size and no bandwidth cap added by peering. The limit is the instance network bandwidth itself.

Because the mapping layer sees both CIDRs, **overlapping ranges are ambiguous**, so AWS refuses to create the link.

Peering is **non-transitive** by design: the peering route only covers the peer VPC's own CIDRs. AWS does not forward packets that came in from a peering out to a third place. This is a security feature (small blast radius) and a design limit.

### What can talk across a peering?

| Allowed | Not allowed |
|---|---|
| Private IP traffic between instances, containers, databases in both VPCs | Using the peer's **internet gateway** or **NAT gateway** |
| Security group references (same region) | Using the peer's **VPN or Direct Connect** to reach on-premises |
| Private DNS name resolution if enabled | Using the peer's **VPC endpoints** to reach S3/DynamoDB (gateway endpoints) |
| IPv6 CIDRs (if both enabled) | Going from peer A through B to peer C |

### First hands-on: peer two VPCs in the same account

**Cost:** the peering is free. Two tiny instances are optional; skip them if you only want to see routes. **Region:** `us-east-1`.

**Console steps**

1. Create two VPCs (see [021-vpc](../021-vpc/README.md) if needed): `vpc-a` with `10.0.0.0/16` and `vpc-b` with `172.16.0.0/16`.
2. Open **VPC, Peering connections, Create peering connection**.
3. Name `a-to-b`. Requester: `vpc-a`. Accepter: **My account, This Region**, `vpc-b`.
4. Click **Create**. Status is **Pending acceptance**.
5. Select the connection, **Actions, Accept request**, confirm.
6. Open **Route tables** for VPC A. **Edit routes, Add route:** destination `172.16.0.0/16`, target **Peering Connection** `pcx-...`. Save.
7. Repeat for VPC B: destination `10.0.0.0/16`, target the same peering connection.
8. Edit the security group on the instance in B to allow ICMP (ping) or the app port from `10.0.0.0/16`.

✅ You should see the peering state **Active**, and a ping from an instance in A to the private IP of an instance in B replies.

**Same with commands**

```bash
aws ec2 create-vpc-peering-connection \
    --vpc-id vpc-0aaa1111bbb22222c \
    --peer-vpc-id vpc-0ddd3333eee44444f \
    --region us-east-1

aws ec2 accept-vpc-peering-connection \
    --vpc-peering-connection-id pcx-0abc123def456789a \
    --region us-east-1

aws ec2 create-route \
    --route-table-id rtb-0aaa1111bbb22222c \
    --destination-cidr-block 172.16.0.0/16 \
    --vpc-peering-connection-id pcx-0abc123def456789a

aws ec2 create-route \
    --route-table-id rtb-0ddd3333eee44444f \
    --destination-cidr-block 10.0.0.0/16 \
    --vpc-peering-connection-id pcx-0abc123def456789a

aws ec2 describe-vpc-peering-connections \
    --vpc-peering-connection-ids pcx-0abc123def456789a \
    --query "VpcPeeringConnections[].Status.Code"
```

Expected last output: `[ "active" ]`.

**What just happened?**

- You asked for a link (`create`), the other side approved it (`accept`), and AWS made both networks reachable.
- You did **not** get connectivity until you added routes on **both** sides. Peering by itself only creates the possibility.
- The traffic never touched the internet.

If you create the request and nobody accepts it within **7 days**, it expires (state `expired`).

---

## 🟡 Level 2 - Practitioner: using it for real

### Lifecycle states

| State | Meaning |
|---|---|
| `initiating-request` | Being created |
| `pending-acceptance` | Waiting for the accepter (7 days) |
| `provisioning` | Being set up |
| `active` | Working |
| `rejected` | Accepter said no |
| `failed` | Request failed (for example overlapping CIDR) |
| `expired` | Not accepted in time |
| `deleting` / `deleted` | Torn down. Deleted ones stay visible for about 2 hours |

### Cross-account peering

Often the "shared services" VPC (logging, AD, tools) lives in one account and apps in others.

1. Account `111111111111` (requester) runs:

```bash
aws ec2 create-vpc-peering-connection \
    --vpc-id vpc-0aaa1111bbb22222c \
    --peer-vpc-id vpc-0ddd3333eee44444f \
    --peer-owner-id 222222222222 \
    --region us-east-1
```

2. Account `222222222222` (accepter) sees the request in **Peering connections** and runs `accept-vpc-peering-connection` with the same pcx ID.
3. Each account edits its own route tables and security groups.

IAM needs `ec2:CreateVpcPeeringConnection` on one side and `ec2:AcceptVpcPeeringConnection` on the other. Use IAM conditions on the accepter VPC to restrict who can peer with you.

### Cross-region peering

```bash
aws ec2 create-vpc-peering-connection \
    --vpc-id vpc-0aaa1111bbb22222c \
    --peer-vpc-id vpc-0ddd3333eee44444f \
    --peer-region eu-west-1 \
    --region us-east-1

# Accept in the peer region:
aws ec2 accept-vpc-peering-connection \
    --vpc-peering-connection-id pcx-0abc123def456789a \
    --region eu-west-1
```

Differences from same-region peering:

- Traffic is **encrypted** and rides the AWS global backbone (not the internet).
- **You cannot reference a peer security group** across regions. Use CIDR ranges in rules.
- **Latency** reflects geography. Plan data transfer cost: inter-region transfer is billed.
- There is a **MTU** (Maximum Transmission Unit, largest packet size) limit of 1500 bytes for inter-region peering (jumbo frames do not pass). Same-region peering supports up to 9001.

### Security group references and DNS

Same-region peering lets a security group rule use the peer group as a source:

```bash
aws ec2 authorize-security-group-ingress \
    --group-id sg-0123456789abcdef0 \
    --ip-permissions 'IpProtocol=tcp,FromPort=5432,ToPort=5432,UserIdGroupPairs=[{GroupId=sg-0fedcba9876543210,UserId=222222222222,VpcPeeringConnectionId=pcx-0abc123def456789a}]'
```

This allows only instances in the peer security group, even as their IPs change. Far better than allowing a whole CIDR.

**DNS resolution:** by default, resolving an EC2 **public DNS name** of an instance in the peer VPC returns its **public IP**. To get its **private IP**, enable "DNS resolution" on the peering options of both sides:

```bash
aws ec2 modify-vpc-peering-connection-options \
    --vpc-peering-connection-id pcx-0abc123def456789a \
    --requester-peering-connection-options AllowDnsResolutionFromRemoteVpc=true
# the accepter runs the matching call with --accepter-peering-connection-options
```

Both VPCs also need `enableDnsSupport` and `enableDnsHostnames` on. For **Route 53 private hosted zones** shared across VPCs you associate the zone with the other VPC (peering alone does not do that).

### Mini scenario 1: dev tools VPC reaching app VPCs

A "tools" VPC (`10.10.0.0/16`) runs a monitoring server and a bastion. Three app VPCs (`10.20.0.0/16`, `10.30.0.0/16`, `10.40.0.0/16`) each peer with it (a hub-and-spoke made of peerings). Each app VPC gets one route to `10.10.0.0/16`. Tools reach apps; apps **cannot** reach each other (non-transitive), which is exactly the isolation you want.

### Mini scenario 2: a shared database across accounts

A reporting account needs read-only access to a database in the prod account.

1. Peer the VPCs (cross-account).
2. Route tables: reporting `10.50.0.0/16` to prod CIDR, prod to reporting CIDR.
3. DB security group allows TCP 5432 **only from the reporting app security group** (reference including account ID).
4. Create read-only DB users. The network path is not the only control.

### Mini scenario 3: troubleshooting "it times out"

Work through this list in order:

| Check | Command or place |
|---|---|
| Peering state is `active` | `describe-vpc-peering-connections` |
| Route in **both** route tables (for the subnets involved) | `describe-route-tables` and look for `pcx-` targets |
| Route is on the **subnet's** route table (not only the main one) | Subnet associations |
| No overlapping CIDR | Compare VPC ranges |
| Security group on target allows source | SG rules |
| Network ACLs allow both directions (including ephemeral ports 1024-65535 for replies) | NACL rules |
| OS firewall on the instance | `iptables`, Windows Firewall |
| Using a private IP (not a public DNS that resolved to public IP) | DNS option above |
| Use **Reachability Analyzer** | [033-vpc-flow-logs-and-reachability-analyzer](../033-vpc-flow-logs-and-reachability-analyzer/README.md) |

### Routing tips

- Use **specific routes** to the peer CIDR, not `0.0.0.0/0`.
- A VPC may have multiple CIDR blocks. Add a route for **each** peer CIDR you need.
- You can use a **managed prefix list** as the destination when many ranges point to one peering.
- Route priority: the **most specific** route (longest prefix) wins. A peering route `/16` beats a default route `/0` to a NAT gateway.

### Pricing model

- **The connection itself: no charge.**
- **Data transfer:**
  - Same AZ, same region, private IPs: **no charge**.
  - Across AZs in the same region: billed per GB in each direction (the usual inter-AZ rate; check the pricing page).
  - Cross-region: billed per GB at inter-region rates.
- Cross-account peering charges data to the account that sends the traffic out.

Cost lever: put chatty clients and servers in the **same AZ** (balanced against resilience), or use endpoints and caches to reduce chatty cross-VPC calls.

### Monitoring

- **VPC Flow Logs** on both VPCs show accepted and rejected traffic (see [033-vpc-flow-logs-and-reachability-analyzer](../033-vpc-flow-logs-and-reachability-analyzer/README.md)).
- **CloudTrail** logs `CreateVpcPeeringConnection`, `AcceptVpcPeeringConnection`, `DeleteVpcPeeringConnection` and route changes. Alert on unexpected peering events using EventBridge.
- **CloudWatch** has no peering-specific bandwidth metric; monitor instance NIC metrics and flow logs.

---

## 🔴 Level 3 - Architect: designing with it

### Peering vs the alternatives

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **VPC peering** | Free connection, lowest latency, no bandwidth cap, simple, SG references in region | Non-transitive, no overlapping CIDRs, mesh grows as n(n-1)/2, route tables per pair | 2 to ~10 VPCs with simple needs |
| **Transit Gateway** | Hub with transitive routing, central route tables, VPN and Direct Connect integration, scales to thousands of attachments | Hourly attachment fee plus per-GB processing, slightly higher latency | Many VPCs, shared services, inspection, hybrid |
| **PrivateLink** | Exposes one service, not the whole network, tolerates overlapping CIDRs, consumer cannot scan your VPC | One-directional client-to-service, NLB/GWLB needed, per-hour and per-GB cost | SaaS-style service sharing, few endpoints |
| **VPC sharing (RAM)** | Several accounts use subnets of one VPC. No peering, no overlap issues | Shared network ownership model, quotas apply per VPC | Same org, many teams, central network team |
| **Cloud WAN** | Global, policy-based network | More expensive and newer for most teams | Global enterprise networks |
| **VPN between VPCs** | Works with overlapping setups via NAT designs | Slower, throughput capped, billed per hour | Rare |

Heuristic: if you count more than about 5 to 10 peerings, or need on-premises routing through a hub, move to Transit Gateway.

### Scaling the mesh problem

| VPCs | Peerings for full mesh |
|---|---|
| 3 | 3 |
| 5 | 10 |
| 10 | 45 |
| 20 | 190 |

Each peering also needs route table entries on both sides. Defaults allow 50 active peerings per VPC (raisable to 125), and the route tables have limits (default 50 routes per route table, raisable to 1,000) that peering can consume quickly.

### Patterns

1. **Hub and spoke with peerings:** a shared services VPC peered with each app VPC. Works only for hub-to-spoke traffic.
2. **Environment isolation:** dev and prod VPCs are deliberately **not** peered. A peered shared-services VPC gives each the same logging and tools.
3. **Migration bridge:** peer the old VPC and the new VPC while moving workloads, then remove the peering. Requires non-overlapping CIDRs, so plan IP space before you build.
4. **Central egress or inspection:** does not work with peering (no edge-to-edge routing). Use Transit Gateway or a NAT per VPC.
5. **Data-sharing across partners:** use PrivateLink instead, so the partner sees one service, not your whole VPC.

### IP address planning (the real prerequisite)

Peering fails mostly because of **CIDR overlaps** created years earlier. As an architect:

- Keep a **central IP address plan** (IPAM). **Amazon VPC IP Address Manager (IPAM)** can allocate non-overlapping CIDRs to VPCs and track them (it has its own pricing; check the page).
- Avoid the common `10.0.0.0/16` default for every VPC. Allocate unique ranges per account and environment.
- Leave room: `/16` per VPC for production, smaller for tools.
- You can add a **secondary CIDR** to a VPC. If both VPCs have any overlap among all their CIDRs, peering is blocked.
- If overlap already exists: use **PrivateLink**, re-IP one side, or use NAT-based designs with Transit Gateway.

### High availability, SLA and failure modes

- A peering connection is **not a single device**. AWS describes it as having no single point of failure and no bandwidth bottleneck. Treat it as part of the VPC fabric.
- It is regional per VPC pair. Cross-region peering depends on the AWS backbone.
- **Failure modes you control:** a deleted route, a security group change, a NACL change, an accidental peering deletion. Protect with IaC (Infrastructure as Code) and CloudTrail alerts.
- Peering has **no failover path**. If you must survive losing a VPC pair connection, add a second path (for example Transit Gateway or a VPN) and use more specific routes with fallback via route priority carefully.
- The peering itself has no SLA published separately for traffic; think of it as part of the underlying network and check the EC2/VPC SLA page.

### Security and IAM

- Peering extends your **trust boundary**. Anything in the peer VPC with network access can try to reach your instances. Treat the peer as semi-trusted.
- **Least-privilege network:** route only the needed CIDR (smaller subnets, not the whole VPC) and open security groups only to specific groups and ports.
- **Control who can peer:** IAM policy conditions such as `ec2:AccepterVpc` and `ec2:RequesterVpc` and tag-based conditions let you restrict which VPCs may be peered. Use an **SCP** to deny `ec2:CreateVpcPeeringConnection` in accounts that must not peer.
- **Separation of duty:** the account that accepts decides acceptance. Require tickets.
- **Audit:** CloudTrail plus AWS Config rule for peering changes; alert on new `pcx-` creation.
- **Cross-region** traffic is encrypted by AWS. Same-region traffic is on the private fabric; use TLS in the app layer for sensitive data and to meet compliance wording.
- **Network ACLs:** stateless, so allow replies. Common outage: NACL allows port 443 in but not the ephemeral reply ports.

### Quotas and limits (defaults; check Service Quotas)

| Item | Typical default |
|---|---|
| Active VPC peering connections per VPC | 50 (can request up to 125) |
| Outstanding peering requests per VPC | 25 |
| Expiry for unaccepted request | 7 days |
| Routes per route table | 50 (up to 1,000 with a request) |
| One peering between the same two VPCs | Only one at a time |
| MTU same region / inter-region | 9001 / 1500 |

### Cost design

- Peering itself is free. Cost comes from **data transfer**. Estimate GB between AZs and regions. A chatty service across regions can cost real money.
- Compare to Transit Gateway: TGW charges per attachment-hour and per GB. Peering is cheaper for **few, heavy** links. TGW can be cheaper operationally for **many, light** links.
- Reduce cross-AZ calls: AZ-aware routing, caches, read replicas in the consumer VPC.

### When NOT to use peering

- More than a handful of VPCs, or you need transitive routing.
- You need to share **only one service**, not the entire network (use PrivateLink).
- You need to reach on-premises through another VPC's VPN (not allowed).
- Overlapping IP ranges.
- You need central inspection or central NAT egress.

### Equivalents in other clouds

| AWS | Google Cloud | Azure |
|---|---|---|
| VPC peering | VPC Network Peering (also non-transitive) | Virtual network peering (supports gateway transit options) |
| Transit Gateway | Network Connectivity Center | Virtual WAN / hub VNet |
| PrivateLink | Private Service Connect | Private Link |

### Anti-patterns

- Building a full mesh of 15 VPCs by hand.
- Assigning `10.0.0.0/16` to every VPC and discovering the overlap during a merger.
- Opening the whole peer CIDR in security groups ("allow 10.20.0.0/16 all ports").
- Expecting peered VPC traffic to use the other VPC's NAT gateway or VPN.
- Forgetting routes on one side and blaming the firewall.
- No IaC: peering and route changes made by hand across accounts, with no review.

---

## 🌍 Real-world example

**Story: a payments company with a shared "observability" VPC.** There are three production VPCs (checkout, ledger, risk) in separate accounts, plus a central observability VPC running Prometheus, Grafana and a log pipeline. Strict isolation between the production VPCs is a compliance requirement.

```mermaid
flowchart TB
    O["Observability VPC<br/>10.10.0.0/16"]
    C["Checkout VPC<br/>10.20.0.0/16"]
    L["Ledger VPC<br/>10.30.0.0/16"]
    R["Risk VPC<br/>10.40.0.0/16"]
    O --- C
    O --- L
    O --- R
```

Reasoning and numbers:

- 3 peerings (hub-to-spoke). The spokes are intentionally **not** reachable from each other. Because peering is non-transitive, the auditor accepts this as proof of isolation without extra firewalls.
- Prometheus scrapes about 1,200 targets every 15 seconds. About 400 GB per month crosses AZs, costing a modest amount. The team places a Prometheus replica in each AZ to cut cross-AZ traffic roughly in half.
- Security groups on exporters only allow the Prometheus security group (cross-account reference), not CIDR ranges.
- An SCP denies `ec2:AcceptVpcPeeringConnection` except from the network-admin role. An EventBridge rule alerts the security channel for any new `pcx-`.
- When the company grows to 12 VPCs and adds a data center link, it moves to Transit Gateway and decommissions the peerings one at a time, using the same CIDR plan (no overlaps), so migration is route changes only.

---

## 🧹 Clean up

```bash
# Remove the routes first (stops traffic cleanly)
aws ec2 delete-route --route-table-id rtb-0aaa1111bbb22222c --destination-cidr-block 172.16.0.0/16
aws ec2 delete-route --route-table-id rtb-0ddd3333eee44444f --destination-cidr-block 10.0.0.0/16

# Delete the peering connection
aws ec2 delete-vpc-peering-connection --vpc-peering-connection-id pcx-0abc123def456789a

# Terminate test instances and delete test VPCs
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0
aws ec2 delete-vpc --vpc-id vpc-0aaa1111bbb22222c
aws ec2 delete-vpc --vpc-id vpc-0ddd3333eee44444f
```

Delete subnets, route tables and security groups you created before deleting a VPC (the console's "Delete VPC" can remove them together). The peering connection costs nothing, but test instances and any NAT gateways do.

---

## ⚠️ Common mistakes

- Adding a route on one side only.
- Forgetting to **accept** the request (state stays `pending-acceptance`).
- Overlapping CIDRs (request goes to `failed`).
- Expecting transitive routing (A to C through B).
- Trying to use the peer VPC's internet gateway, NAT gateway or VPN.
- Adding routes only to the main route table when subnets use custom ones.
- Allowing all ports from the peer's whole CIDR.
- Not enabling DNS resolution and ending up with public IPs for private names.
- Trying to reference a security group of a peer in another **region** (not supported).
- Ignoring cross-AZ and cross-region data transfer charges.

---

## ✅ Check yourself

**Beginner**

1. Name the four things needed so an instance in VPC A can reach one in VPC B.
2. If A is peered with B and B is peered with C, can A reach C?
3. What happens if two VPCs have overlapping CIDRs?

<details><summary>Answers</summary>

1. An active peering connection, a route in A to B's CIDR via the peering, a route in B to A's CIDR via the peering, and security group (and NACL) rules allowing the traffic.
2. No. Peering is not transitive. You would need a separate A-C peering or a Transit Gateway.
3. AWS cannot create the peering (it fails), because routing would be ambiguous.

</details>

**Architect**

4. You have 18 VPCs that need to talk to a shared services VPC and some to each other. What do you recommend?
5. A partner company must reach one internal API in your VPC. They use `10.0.0.0/16`, same as you. What do you do?

<details><summary>Answers</summary>

4. Move to Transit Gateway (or Cloud WAN for global scale). A full mesh of peerings is unmanageable, and you need transitive routing, central route tables and possibly inspection. Keep peering only for a few heavy point-to-point links where cost matters.
5. Peering is impossible with overlap and would expose the whole VPC. Use PrivateLink: put the API behind an NLB, create an endpoint service, and let the partner create an interface endpoint in their VPC. Overlapping CIDRs do not matter, and they only see the one service.

</details>

---

## 🎤 Interview questions

<details><summary>1. Why is VPC peering non-transitive?</summary>

Each peering only adds routes for the two VPCs' own CIDRs, and AWS does not forward traffic that arrived over one peering out through another. It limits blast radius and keeps the model simple. Transitive routing needs Transit Gateway or an appliance.

</details>

<details><summary>2. How do you peer VPCs across accounts and regions?</summary>

The requester calls create-vpc-peering-connection with the peer VPC ID, peer owner account ID and peer region. The accepter accepts in the peer region. Then both sides add routes. Security group references work only within a region, so cross-region rules use CIDRs.

</details>

<details><summary>3. Peering vs Transit Gateway: how do you decide?</summary>

Few VPCs, simple point-to-point, high bandwidth, lowest cost: peering. Many VPCs, transitive routing, centralized routing and inspection, hybrid with VPN or Direct Connect: Transit Gateway. TGW costs per attachment-hour and per GB.

</details>

<details><summary>4. Peering is Active but traffic times out. Debug.</summary>

Check routes on both sides for the right subnet route tables, security groups, NACLs (including ephemeral ports), OS firewall, DNS returning public vs private IPs, and run Reachability Analyzer and flow logs to see REJECT records.

</details>

<details><summary>5. How do you prevent unwanted peering in a large organization?</summary>

Use SCPs to deny `ec2:CreateVpcPeeringConnection` and `ec2:AcceptVpcPeeringConnection` except for a network role, IAM conditions on VPC tags, Config rules, and EventBridge alerts on CloudTrail events.

</details>

---

## 📚 Official docs

- [What is VPC peering?](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)
- [VPC peering basics and limitations](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html)
- [Update route tables for a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-routing.html)
- [VPC peering quotas](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-quotas.html)
- [Amazon VPC pricing (data transfer)](https://aws.amazon.com/vpc/pricing/)
- [aws ec2 create-vpc-peering-connection](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpc-peering-connection.html)

---

## 🔗 Related topics

- Previous: [027-cloudfront-and-global-accelerator](../027-cloudfront-and-global-accelerator/README.md)
- Next: [029-transit-gateway](../029-transit-gateway/README.md)
- Related: [021-vpc](../021-vpc/README.md)
- Related: [022-subnets-route-tables-and-gateways](../022-subnets-route-tables-and-gateways/README.md)
- Related: [023-security-groups-and-nacls](../023-security-groups-and-nacls/README.md)
- Related: [030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md)
