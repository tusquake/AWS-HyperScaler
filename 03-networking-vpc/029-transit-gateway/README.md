# 029. Transit Gateway

> Transit Gateway is a regional cloud router that connects many VPCs, VPNs and Direct Connect links through one hub. Use it when peering every VPC to every other VPC becomes unmanageable.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~65 min | **Cost to practice:** roughly $0.50-$2 if you keep a gateway with two attachments for an hour or two (billed per attachment-hour; delete at the end)

---

## 🧠 In plain English (real-world analogy)

Think of an **airline hub airport**. If 10 cities each needed a direct flight to every other city, you would need 45 routes. Instead, each city has **one flight to the hub**, and passengers change planes there. Now 10 routes serve everyone.

The hub also has **rules**: some passengers may only connect between certain cities, and a security checkpoint can inspect certain flows.

| Hub-airport analogy | Transit Gateway term |
|---|---|
| The hub airport | **Transit Gateway (TGW)** |
| One route from a city to the hub | An **attachment** (VPC, VPN, Direct Connect gateway, peering) |
| Gate assignment lists | **TGW route tables** |
| "Flights from city X may connect to cities Y and Z" | **Association and propagation** |
| Checkpoint every passenger passes | **Inspection VPC** with **appliance mode** |
| Partner airline hub in another country | **TGW peering** across regions |

> 💡 **Where the analogy breaks:** passengers wait at a real hub. A TGW forwards packets in software, with no waiting rooms, but you pay for **every attachment hour** and **every GB** that passes through, which a real airline does not charge you at the hub.

---

## 🤔 Why does this exist?

- **Peering does not scale.** Full-mesh peering grows as n*(n-1)/2, and it is non-transitive (see [028-vpc-peering](../028-vpc-peering/README.md)).
- **Hybrid networks** (office or data center via VPN or Direct Connect) need to reach **every** VPC, not just one.
- **Shared services and inspection** (central firewalls, DNS, egress) need one place to route through.
- **Multi-account organizations** need a central network team to control who can talk to whom.
- **Segmentation:** prod must not reach dev, but both reach the shared services. Route tables make that easy to express.

---

## ⚡ In one minute

- **Transit Gateway** is a **regional virtual router** that you attach networks to.
- **Attachments:** VPC, Site-to-Site VPN, Direct Connect gateway, TGW peering (to another TGW), Connect (SD-WAN/GRE), and more.
- Each attachment is **associated** with exactly one **TGW route table** (decides where its traffic goes) and may **propagate** its routes into one or more route tables (tells others how to reach it).
- Traffic is **transitive**: A to B to C works through the TGW.
- You pay **per attachment per hour** plus **per GB** processed.
- Share one TGW across accounts with **AWS RAM** (Resource Access Manager).
- Scales to thousands of attachments with high bandwidth per VPC attachment.
- Cross-region: connect two TGWs with a **peering attachment** (static routes only).

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Transit Gateway (TGW)** | A regional router that links VPCs and on-premises networks |
| **Attachment** | A connection between the TGW and one network (VPC, VPN, DX gateway, peering, Connect) |
| **TGW route table** | A table of CIDR to attachment decisions. A TGW can have many |
| **Association** | Binds an attachment to **one** TGW route table. Incoming traffic from that attachment is routed using that table |
| **Propagation** | An attachment advertises its CIDRs into a chosen route table automatically |
| **Static route** | A route you type by hand (including blackhole routes that drop traffic) |
| **Blackhole route** | A route that discards matching traffic on purpose |
| **Default route table** | The table created with the TGW. New attachments associate and propagate to it unless you turn that off |
| **BGP** | Border Gateway Protocol: the routing protocol that VPN and Direct Connect use to exchange routes |
| **ASN** | Autonomous System Number: an ID for a BGP network. TGW default private ASN is 64512 |
| **ECMP** | Equal-Cost Multi-Path: spreading traffic over several equal routes (for example multiple VPN tunnels) |
| **Appliance mode** | Keeps both directions of a flow on the same AZ appliance, needed for stateful firewalls |
| **RAM** | AWS Resource Access Manager, shares resources with other accounts or the whole organization |
| **Inspection VPC** | A VPC holding firewalls that traffic is steered through |
| **Cloud WAN** | AWS global network service that builds on the same ideas across regions |

---

## 🟢 Level 1 - Beginner: the basics

### What it looks like

```mermaid
flowchart TB
    TGW["Transit Gateway<br/>us-east-1"]
    A["VPC A 10.1.0.0/16"] --- TGW
    B["VPC B 10.2.0.0/16"] --- TGW
    C["VPC C 10.3.0.0/16"] --- TGW
    VPN["Site-to-Site VPN<br/>to office 192.168.0.0/16"] --- TGW
```

Without TGW you would need A-B, A-C, B-C peerings plus a VPN per VPC. With TGW you have four attachments.

### How it works under the hood

1. **Create the TGW.** AWS provisions a regional, highly available routing fabric.
2. **Attach a VPC.** You choose **one subnet per Availability Zone** (AZ) for the VPC. AWS places a **TGW network interface (ENI)** in each chosen subnet. This is the VPC's door into the TGW. A TGW only delivers traffic to an AZ if it has an attachment subnet in that AZ.
3. **Route table in the VPC.** In the VPC you add a route: "destination `10.2.0.0/16` target `tgw-...`". The VPC does **not** learn TGW routes automatically (unless you use prefix lists); you add them.
4. **Route table in the TGW.** When a packet arrives from an attachment, the TGW looks in the route table **associated with that attachment**, finds the best match, and forwards to the target attachment.
5. **Return path.** The other side needs the matching route back (both a VPC route and a TGW route).

So there are **two layers of routing**: VPC route tables ("send this to the TGW") and TGW route tables ("which attachment gets it").

### Association and propagation (the confusing bit, made simple)

- **Association = "which table do I read when I send?"** Each attachment is associated with exactly one route table.
- **Propagation = "which tables do I write my addresses into so others can reach me?"** An attachment can propagate into one, many or no route tables.

Example: VPC A (associated with table `Prod`) sends a packet. The TGW reads table `Prod`. If table `Prod` contains VPC B's CIDR (because B propagates into `Prod`), the packet goes to B. If not, it is dropped.

### The default behavior

When you create a TGW with defaults, it makes one route table. Every attachment **associates with it and propagates into it**. Result: **everything can reach everything**. That is great for a lab and often too open for production, where you create separate route tables.

### First hands-on: connect two VPCs through a TGW

**Cost:** TGW attachments bill per hour each (so two attachments for a couple of hours is small), plus per-GB data. Delete afterwards. **Region:** `us-east-1`. Use two VPCs with non-overlapping CIDRs (for example `10.1.0.0/16` and `10.2.0.0/16`), each with a subnet and an instance.

**Console steps**

1. **VPC, Transit gateways, Create transit gateway.** Name `demo-tgw`. Leave defaults: default route table association **on**, propagation **on**, DNS support on. Create. Wait for **Available** (a few minutes).
2. **Transit gateway attachments, Create attachment.** Type **VPC**, choose `demo-tgw`, your VPC A, and select a subnet in each AZ you use. Name `att-a`. Repeat for VPC B as `att-b`.
3. Wait until both are **Available**.
4. In **VPC A's subnet route table** add `10.2.0.0/16` with target **Transit Gateway** `demo-tgw`. In VPC B's, add `10.1.0.0/16` to the same TGW.
5. Allow ICMP in the instance security groups, then ping the private IP of the other instance.

✅ You should see ping replies, and in **Transit gateway route tables, Routes** you should see both CIDRs listed with type **propagated**.

**Same with commands**

```bash
aws ec2 create-transit-gateway \
    --description "demo tgw" \
    --options AmazonSideAsn=64512,AutoAcceptSharedAttachments=disable,DefaultRouteTableAssociation=enable,DefaultRouteTablePropagation=enable,DnsSupport=enable \
    --region us-east-1

aws ec2 create-transit-gateway-vpc-attachment \
    --transit-gateway-id tgw-0123456789abcdef0 \
    --vpc-id vpc-0aaa1111bbb22222c \
    --subnet-ids subnet-0aaa1111bbb22222c

aws ec2 create-transit-gateway-vpc-attachment \
    --transit-gateway-id tgw-0123456789abcdef0 \
    --vpc-id vpc-0ddd3333eee44444f \
    --subnet-ids subnet-0ddd3333eee44444f

aws ec2 create-route --route-table-id rtb-0aaa1111bbb22222c \
    --destination-cidr-block 10.2.0.0/16 --transit-gateway-id tgw-0123456789abcdef0

aws ec2 create-route --route-table-id rtb-0ddd3333eee44444f \
    --destination-cidr-block 10.1.0.0/16 --transit-gateway-id tgw-0123456789abcdef0

aws ec2 search-transit-gateway-routes \
    --transit-gateway-route-table-id tgw-rtb-0123456789abcdef0 \
    --filters "Name=state,Values=active"
```

**What just happened?**

- You made a regional router (`create-transit-gateway`).
- Each VPC got a door into it (attachment with an ENI in the chosen subnet).
- Because propagation was on, each VPC's CIDR appeared in the TGW route table automatically.
- You still had to add the **VPC-side** routes. That step is the one people forget.

---

## 🟡 Level 2 - Practitioner: using it for real

### Attachment types

| Type | Connects | Notes |
|---|---|---|
| **VPC** | One VPC, subnets per AZ | Most common. Needs a subnet per AZ you want reachable. Uses the VPC route tables to send traffic in |
| **Site-to-Site VPN** | On-prem over IPsec | Dynamic (BGP) routes propagate. Supports ECMP over multiple tunnels (see [031-site-to-site-vpn](../031-site-to-site-vpn/README.md)) |
| **Direct Connect gateway** | On-prem over a private fibre link | Through a **transit virtual interface** (see [032-direct-connect](../032-direct-connect/README.md)) |
| **Peering** | Another TGW in the same or another region/account | Static routes only; traffic is encrypted over the AWS backbone |
| **Connect** | SD-WAN virtual appliances | GRE tunnels with BGP over a VPC attachment |
| **Network Function** | Gateway Load Balancer style inspection | Newer integrations; check docs |

### Route tables for segmentation (the most important Level 2 skill)

Goal: **Prod and Dev cannot talk. Both can reach Shared Services and the on-prem network.**

| TGW route table | Associated attachments | Propagated from |
|---|---|---|
| `rt-prod` | Prod VPCs | Shared VPC, VPN |
| `rt-dev` | Dev VPCs | Shared VPC, VPN |
| `rt-shared` | Shared Services VPC, VPN | Prod VPCs, Dev VPCs |

How a Prod packet to Dev behaves: Prod is associated with `rt-prod`. `rt-prod` has no route to Dev CIDRs, so the packet is dropped. Prod to Shared works because Shared propagates into `rt-prod`. Shared to Prod works because Prod propagates into `rt-shared`.

Commands for the setup:

```bash
# Create tables
aws ec2 create-transit-gateway-route-table --transit-gateway-id tgw-0123456789abcdef0

# Associate an attachment with a table (replaces the default association)
aws ec2 disassociate-transit-gateway-route-table \
    --transit-gateway-route-table-id tgw-rtb-0111111111111111a \
    --transit-gateway-attachment-id tgw-attach-0123456789abcdef0
aws ec2 associate-transit-gateway-route-table \
    --transit-gateway-route-table-id tgw-rtb-0222222222222222b \
    --transit-gateway-attachment-id tgw-attach-0123456789abcdef0

# Propagate an attachment into a table
aws ec2 enable-transit-gateway-route-table-propagation \
    --transit-gateway-route-table-id tgw-rtb-0222222222222222b \
    --transit-gateway-attachment-id tgw-attach-0fedcba9876543210

# Static or blackhole route
aws ec2 create-transit-gateway-route \
    --transit-gateway-route-table-id tgw-rtb-0222222222222222b \
    --destination-cidr-block 10.99.0.0/16 --blackhole
```

For production, set `DefaultRouteTableAssociation=disable` and `DefaultRouteTablePropagation=disable` at creation so no new attachment is connected to everything by accident.

### VPC route table tips

- You must add TGW routes in **every subnet route table** that needs them.
- To reduce route clutter, create a **managed prefix list** (for example `corp-private-ranges`) and use it as the destination, then edit the list in one place.
- Use a **summary route** like `10.0.0.0/8` to the TGW if your VPCs follow an IP plan, and let the TGW decide (the TGW drops what it does not know).
- More specific routes win. A `10.2.0.0/16` route beats a `10.0.0.0/8` route. A local VPC route always wins for the VPC's own range.

### Sharing across accounts

1. The network account creates the TGW.
2. In **Resource Access Manager**, share the TGW with the AWS Organization (or specific accounts or OUs).
3. In an application account, create a VPC attachment to the shared TGW.
4. If `AutoAcceptSharedAttachments` is `disable` (recommended), the network account must **accept** each attachment (`accept-transit-gateway-vpc-attachment`). Then the network team associates it with the right route table.

This puts **network control in the central account** while app teams self-serve their own VPCs.

### Mini scenario 1: central NAT or egress

All spoke VPCs send `0.0.0.0/0` to the TGW. In an **egress VPC** with NAT gateways, traffic goes out to the internet. The TGW routing:

- Spoke route table: `0.0.0.0/0` to the egress VPC attachment.
- Egress route table (associated with the egress attachment): propagated routes from all spokes, so return traffic knows where to go.
- In the egress VPC, a route table for the NAT subnet sends spoke CIDRs (`10.0.0.0/8`) back to the TGW.

Benefit: you pay for a few NAT gateways rather than one per VPC. Trade-off: data crosses the TGW (per-GB fee) and the egress VPC becomes a shared dependency (see [024-nat-gateway](../024-nat-gateway/README.md)).

### Mini scenario 2: on-prem to all VPCs over VPN

Attach a **Site-to-Site VPN** to the TGW. With BGP, on-prem advertises `192.168.0.0/16` and the TGW advertises VPC CIDRs (via propagation) to on-prem. All VPCs reach the office with one VPN, not one per VPC. With two or more VPN connections to the same customer gateway and ECMP enabled, you can exceed the roughly 1.25 Gbps per tunnel limit by spreading flows.

### Mini scenario 3: two regions

```bash
aws ec2 create-transit-gateway-peering-attachment \
    --transit-gateway-id tgw-0123456789abcdef0 \
    --peer-transit-gateway-id tgw-0fedcba9876543210 \
    --peer-account-id 123456789012 \
    --peer-region eu-west-1 \
    --region us-east-1

aws ec2 accept-transit-gateway-peering-attachment \
    --transit-gateway-attachment-id tgw-attach-0abc123def456789a \
    --region eu-west-1

# Peering routes are static in both TGW route tables
aws ec2 create-transit-gateway-route \
    --transit-gateway-route-table-id tgw-rtb-0123456789abcdef0 \
    --destination-cidr-block 10.50.0.0/16 \
    --transit-gateway-attachment-id tgw-attach-0abc123def456789a
```

Peering attachments **do not propagate**. Add static routes both ways. When route volume grows, consider Cloud WAN, which automates this.

### Appliance mode and inspection

If traffic goes through firewalls in an **inspection VPC**, a flow could go in through the appliance in AZ a and return through AZ b, which breaks stateful firewalls. Enable **appliance mode** on the inspection VPC attachment so the TGW keeps both directions of a flow on the same AZ:

```bash
aws ec2 modify-transit-gateway-vpc-attachment \
    --transit-gateway-attachment-id tgw-attach-0123456789abcdef0 \
    --options ApplianceModeSupport=enable
```

### Pricing model (what you pay for)

- **Attachment-hour** for every attachment (VPC, VPN, Connect, peering, DX gateway; billing details differ a little per type; check the page).
- **Data processing per GB** that is sent into the TGW from an attachment.
- **Peering:** you pay attachment fees at each side, and inter-region data transfer.
- **No charge** for the TGW itself existing.
- Free tier: not generally included.

Rough mental math: a TGW with 20 VPC attachments for a month costs several hundred dollars before data. Always check the pricing page for the current per-hour and per-GB amounts, which vary by region.

### Monitoring and troubleshooting

| Tool | Use |
|---|---|
| **CloudWatch metrics** (`AWS/TransitGateway`) | `BytesIn/Out`, `PacketsIn/Out`, `PacketDropCountBlackhole`, `PacketDropCountNoRoute` per attachment |
| **TGW Flow Logs** | Flows through the TGW to S3, CloudWatch Logs or Firehose |
| **Network Manager** | Visual topology, route analyzer, events |
| **Route Analyzer** (in Network Manager) | Tests whether a route path exists between two attachments in the TGW route tables |
| **Reachability Analyzer** | Path tests that include TGW hops (see [033-vpc-flow-logs-and-reachability-analyzer](../033-vpc-flow-logs-and-reachability-analyzer/README.md)) |
| **CloudTrail** | Who changed routes and attachments |

| Symptom | Likely cause | Fix |
|---|---|---|
| One-way connectivity | Missing return route (VPC or TGW side) | Add routes on both sides |
| `PacketDropCountNoRoute` rising | Attachment's table lacks the destination | Propagate or add a static route into the associated table |
| `PacketDropCountBlackhole` rising | Matching blackhole route | Check intended; remove if accidental |
| Attachment stuck `pending-acceptance` | Cross-account, auto-accept off | Network account accepts |
| Some AZs cannot reach | No attachment subnet in that AZ | Add a subnet from that AZ to the attachment |
| VPN routes do not appear | BGP not up or no propagation | Check tunnel status; enable propagation to the table |
| Overlapping CIDRs | Two attachments with same range | Re-IP, or use NAT-based design; TGW does not translate |
| Asymmetric firewall drops | Appliance mode off | Enable appliance mode |

---

## 🔴 Level 3 - Architect: designing with it

### Choosing the connectivity model

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **VPC peering** | Free link, lowest latency, no bandwidth bump | Non-transitive, mesh, no hybrid hub | Under ~5 VPCs, simple |
| **Transit Gateway** | Transitive, central route control, hybrid, inspection, RAM sharing | Hourly and per-GB fees, regional (needs peering for multi-region), 50 Gbps burst per VPC attachment cap | Many VPCs, hybrid hub, segmentation |
| **Cloud WAN** | Global policy-based network, automation across regions, segments | Cost and a different operating model | Global enterprises with many regions and sites |
| **PrivateLink** | One service exposed, overlap-tolerant | Not full network connectivity | Service sharing |
| **VPC sharing (RAM subnets)** | Fewer VPCs, no data processing fee between accounts in the same VPC | Shared fate, quotas per VPC | Same-org teams who can share networks |
| **Third-party SD-WAN with Connect** | Reuse vendor routing | Added appliances and licenses | Existing SD-WAN estates |

### Reference topologies

**1. Flat (open):** one route table, everything reaches everything. Good for small trusted setups.

**2. Segmented (prod / non-prod / shared):** as in the table above; the default for most organizations.

**3. Centralized inspection:**

```mermaid
flowchart LR
    S1["Spoke VPCs"] --> TGW["Transit Gateway<br/>appliance mode on"]
    TGW --> INS["Inspection VPC<br/>GWLB + firewalls"]
    INS --> TGW
    TGW --> ONP["On-prem via VPN or DX"]
```

Spoke attachments associate with a table that has `0.0.0.0/0` pointing to the inspection VPC. The inspection VPC attachment associates with a table that holds the spokes and on-prem routes. A Gateway Load Balancer (see [026-elastic-load-balancing](../026-elastic-load-balancing/README.md)) scales the firewalls.

**4. Multi-region:** one TGW per region, peered. Route tables with static routes. Plan CIDRs per region so summaries are easy (for example `10.0.0.0/12` for us-east-1, `10.16.0.0/12` for eu-west-1).

**5. Hybrid with Direct Connect:** a **Direct Connect gateway** associates with the TGW through a **transit VIF**. A DX gateway can connect multiple TGWs (to reach several regions) but limits how many prefixes are allowed to be advertised, so summarize.

### Capacity, HA and SLA

- A TGW is **regional and highly available** across AZs. AWS publishes an SLA for it (check the current Transit Gateway SLA for the monthly percentage).
- **Attach in all AZs** your workloads use. Traffic is routed to the TGW ENI **in the same AZ** where possible, to avoid cross-AZ hops; if an AZ has no attachment subnet, traffic from it goes via another AZ or is dropped depending on the case (do not rely on it).
- **Bandwidth:** each VPC attachment supports up to about **50 Gbps burst per AZ** (check the quota page); each VPN tunnel up to about 1.25 Gbps; ECMP can multiply VPN bandwidth.
- **Multiple TGWs** for blast-radius separation (prod vs non-prod) in very large estates.
- **Failure modes you cause:** wrong route table change that blackholes prod; attachment deleted by IaC drift; quotas (routes) exceeded; asymmetric routing through firewalls.
- **Test failover** of VPN tunnels and Direct Connect paths regularly; BGP preferences (local pref, AS path) decide the active path.

### Security and IAM

- **Segment with route tables**, not with trust. Each association is a security decision. Review them like firewall rules.
- **Disable default association and propagation** on the TGW so a new attachment is isolated until the network team approves.
- **Disable auto-accept** of shared attachments. Network team approves.
- **RAM sharing scope:** share to specific OUs. Restrict who can create attachments (`ec2:CreateTransitGatewayVpcAttachment`) with SCPs and IAM conditions (for example on resource tags).
- **Blackhole routes** for ranges that must never be routed (RFC1918 ranges you do not use, or "dev must never reach prod" backups).
- **TGW Flow Logs** to a central log archive. Alert on `REJECT`-like patterns and on unexpected attachments (CloudTrail + EventBridge).
- **Encryption:** VPC-to-VPC through the TGW is on the AWS network. Inter-region peering is encrypted. Use TLS or IPsec over Direct Connect (or MACsec) when compliance requires.
- **Security groups still apply** at the instances. A security group can not reference a group across a TGW (no cross-VPC SG reference like same-region peering), so use CIDRs or prefix lists.

### Quotas and limits (defaults; check Service Quotas)

| Item | Typical default |
|---|---|
| Transit gateways per account per region | 5 |
| Attachments per transit gateway | 5,000 |
| Route tables per transit gateway | 20 (raisable) |
| Routes per TGW route table | 10,000 |
| Peering attachments per TGW | 50 |
| Bandwidth per VPC attachment (per AZ) | Tens of Gbps burst; check the quotas page for the current figure |
| Bandwidth per VPN tunnel | 1.25 Gbps |
| MTU for VPC attachments / VPN | 8500 / 1500 |
| Prefix lists, routes in a VPC route table | VPC route table default 50 (raisable to 1,000) |

Treat all as indicative, since AWS raises limits. Check the quotas page before sizing.

### Cost levers

- **Right-size the number of attachments.** Each costs hourly; do not attach test VPCs forever.
- **Keep chatty traffic local** (same VPC or peering for a few heavy pairs) and put only shared or hybrid traffic through the TGW. A pair of VPCs moving 100 TB a month may be cheaper with a direct peering than TGW per-GB charges.
- **Central egress** saves NAT gateways but you pay TGW data processing on all egress; compute both before choosing.
- **VPC endpoints for AWS services** (S3 gateway endpoint is free) so S3/DynamoDB traffic does not travel through the TGW or NAT (see [030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md)).
- **Delete unused attachments and TGWs.**
- Compress and cache where possible; prefer same-AZ paths.

### When NOT to use Transit Gateway

- Two or three VPCs with light needs (peering is simpler and cheaper).
- Very high-volume point-to-point data flows (per-GB fee).
- You only need to expose one service (PrivateLink).
- You need global routing automation with many regions (look at Cloud WAN).

### Equivalents in other clouds

| AWS | Google Cloud | Azure |
|---|---|---|
| Transit Gateway | Network Connectivity Center (hub and spokes) | Virtual WAN hub / hub-and-spoke with VNet peering |
| Cloud WAN | NCC + Cross-Cloud Interconnect | Virtual WAN |
| TGW route tables | NCC route tables and VPC Network Peering policies | Virtual hub route tables |

### Anti-patterns

- Leaving default association and propagation on in production.
- One giant route table that lets dev reach prod.
- Overlapping CIDRs discovered after attachment.
- No attachment subnets in an AZ that runs workloads.
- Sending huge bulk-data copies through the TGW without checking per-GB cost.
- Putting the TGW in a workload account owned by one team (use a dedicated network account).
- Firewalls without appliance mode (random drops).
- Static route sprawl with no IaC and no ownership.

---

## 🌍 Real-world example

**Story: a retailer with 30 AWS accounts and 6 stores' worth of data centers.** They had 12 VPCs, 9 peerings, and 5 VPNs. Each new VPC needed days of work.

```mermaid
flowchart TB
    DC["Data center<br/>192.168.0.0/16"] -->|"2 VPN + ECMP"| TGW["TGW network account<br/>us-east-1"]
    TGW --> PROD["Prod VPCs x 8"]
    TGW --> DEV["Dev VPCs x 10"]
    TGW --> SH["Shared Services VPC"]
    TGW --> EG["Egress VPC<br/>NAT + firewalls"]
```

Design and numbers:

- Three TGW route tables: `prod`, `nonprod`, `shared`. Default association and propagation disabled.
- 21 VPC attachments + 2 VPN attachments. Hourly attachment cost is predictable; data processing about 40 TB/month costs a few thousand dollars, which they accept because it replaces 14 NAT gateways and 5 VPNs.
- Central egress through an inspection VPC with appliance mode on. NAT is in the egress VPC only.
- New app teams request a VPC attachment through a pipeline; the network team's Terraform associates it with the right route table in minutes.
- A blackhole route for `10.200.0.0/16` blocks an old partner range that was reused by mistake.
- Outcome: onboarding time dropped from days to under an hour, and an audit showed prod and non-prod had zero reachability.

---

## 🧹 Clean up

Order matters. Attachments must be deleted before the TGW.

```bash
# 1. Delete VPC-side routes pointing at the TGW
aws ec2 delete-route --route-table-id rtb-0aaa1111bbb22222c --destination-cidr-block 10.2.0.0/16
aws ec2 delete-route --route-table-id rtb-0ddd3333eee44444f --destination-cidr-block 10.1.0.0/16

# 2. Delete attachments, wait until state is deleted
aws ec2 delete-transit-gateway-vpc-attachment --transit-gateway-attachment-id tgw-attach-0123456789abcdef0
aws ec2 delete-transit-gateway-vpc-attachment --transit-gateway-attachment-id tgw-attach-0fedcba9876543210
aws ec2 describe-transit-gateway-vpc-attachments --query "TransitGatewayVpcAttachments[].State"

# 3. Delete extra route tables, then the TGW
aws ec2 delete-transit-gateway-route-table --transit-gateway-route-table-id tgw-rtb-0222222222222222b
aws ec2 delete-transit-gateway --transit-gateway-id tgw-0123456789abcdef0
```

Also delete VPN or peering attachments, RAM shares, test instances and test VPCs. A TGW with attachments keeps billing per hour until they are gone.

---

## ⚠️ Common mistakes

- Forgetting the VPC route table entry that points at the TGW.
- Forgetting the return route, so traffic goes one way only.
- Not creating attachment subnets in every AZ in use.
- Leaving default route table association and propagation on in production.
- Expecting peering attachments to propagate routes (they need static routes).
- Overlapping CIDRs between attachments.
- Putting the TGW in an app account instead of a shared network account.
- Turning on auto-accept for shared attachments.
- Missing appliance mode in an inspection VPC.
- Sending bulk data through the TGW without checking per-GB cost.

---

## ✅ Check yourself

**Beginner**

1. What problem does a Transit Gateway solve that VPC peering does not?
2. What is the difference between association and propagation?
3. Why do you still edit VPC route tables after attaching a VPC?

<details><summary>Answers</summary>

1. Transitive routing and scaling: many VPCs and on-prem networks connect to one hub instead of a mesh of peerings.
2. Association sets which TGW route table an attachment uses to route its outgoing traffic. Propagation adds the attachment's CIDRs into chosen route tables so others can reach it.
3. The VPC does not learn TGW routes automatically. You must add routes with the TGW as target in the subnet route tables that need them.

</details>

**Architect**

4. Design prod/dev isolation with shared services and a VPN, using TGW route tables.
5. Your inspection firewalls drop random flows after you add a second AZ. Why, and how do you fix it?

<details><summary>Answers</summary>

4. Disable default association and propagation. Make `rt-prod`, `rt-dev`, `rt-shared`. Associate prod attachments with `rt-prod`, dev with `rt-dev`, shared and VPN with `rt-shared`. Propagate shared and VPN into both prod and dev tables. Propagate prod and dev into `rt-shared`. Do not propagate prod into dev or vice versa. Add blackhole routes for safety.
5. Asymmetric routing: request goes via appliance A in one AZ and the reply via another AZ, and the stateful firewall sees half a flow. Enable appliance mode on the inspection VPC attachment so both directions stay on the same AZ.

</details>

---

## 🎤 Interview questions

<details><summary>1. How does traffic move from VPC A to VPC B through a TGW?</summary>

A VPC route sends B's CIDR to the TGW. The TGW looks in the route table associated with A's attachment, finds B's CIDR (propagated or static) pointing to B's attachment, and forwards it to the ENI in B's attachment subnet. B needs a return route to the TGW and the TGW table for B's side needs A's CIDR.

</details>

<details><summary>2. How do you isolate environments with a TGW?</summary>

Use multiple route tables and control associations and propagations. If prod's table has no route to dev, prod packets are dropped. Add blackhole routes and disable default association and propagation.

</details>

<details><summary>3. Transit Gateway or peering?</summary>

Peering for a few simple, high-volume pairs (free link, lower latency). Transit Gateway when you have many VPCs, need transitive routing, hybrid connectivity, central inspection or egress, and policy-based segmentation, accepting the hourly and per-GB fees.

</details>

<details><summary>4. How do you connect two regions?</summary>

Create a TGW in each region and a peering attachment. Add static routes in each TGW route table. Peering is encrypted over the AWS backbone. For many regions, consider Cloud WAN.

</details>

<details><summary>5. How do you share a TGW across accounts?</summary>

Share it with AWS RAM to the organization or OUs. App accounts create VPC attachments; the owner account accepts them (if auto-accept is off) and associates them with the right route table.

</details>

---

## 📚 Official docs

- [What is a transit gateway?](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
- [How transit gateways work](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html)
- [Transit gateway route tables](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-route-tables.html)
- [Quotas for your transit gateways](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html)
- [Transit Gateway pricing](https://aws.amazon.com/transit-gateway/pricing/)
- [aws ec2 create-transit-gateway](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-transit-gateway.html)

---

## 🔗 Related topics

- Previous: [028-vpc-peering](../028-vpc-peering/README.md)
- Next: [030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md)
- Related: [021-vpc](../021-vpc/README.md)
- Related: [024-nat-gateway](../024-nat-gateway/README.md)
- Related: [031-site-to-site-vpn](../031-site-to-site-vpn/README.md)
- Related: [032-direct-connect](../032-direct-connect/README.md)
