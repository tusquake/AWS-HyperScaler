# 032. Direct Connect

> AWS Direct Connect is a dedicated private network link between your data center and AWS, bypassing the public internet. Use it for steady high bandwidth, low and predictable latency, and lower data-out cost.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** $0 if you only read the Console and docs (a real connection has port-hour fees and a partner or colocation cost; do not order one just to practice)

---

## 🧠 In plain English (real-world analogy)

A Site-to-Site VPN (see [031-site-to-site-vpn](../031-site-to-site-vpn/README.md)) is like sending armored trucks along **public highways**. It is secure but travel time varies with traffic.

Direct Connect is like **building your own private road** from your factory straight to AWS's warehouse. No other traffic, a fixed width (lanes), predictable drive time. But it takes time and money to build the road, and if one road is closed you have no detour unless you built a second one.

| Private-road analogy | Direct Connect term |
|---|---|
| Your private road | A **Direct Connect connection** |
| The warehouse gate where roads meet | **Direct Connect location** (a colocation data center) |
| Lanes (road width) | **Port speed** (1, 10, 100 Gbps, and more) |
| A road company renting you a lane | **Hosted connection** from an AWS Partner |
| Permit paper telling the facility to connect your road | **LOA-CFA** (Letter of Authorization) |
| Separate lanes for different destinations on one road | **Virtual interfaces (VIFs)** |
| Traffic controller who agrees which addresses are on which road | **BGP** |
| A second road via another route | **Redundant connections / second location** |

> 💡 **Where the analogy breaks:** a road is open to anything on it. A Direct Connect link is **private but not encrypted by default**. Data is isolated from the internet, yet not wrapped in encryption unless you add MACsec or IPsec.

---

## 🤔 Why does this exist?

- **Bandwidth.** Moving terabytes daily over a VPN is slow and uncertain.
- **Consistent latency and jitter.** Real-time apps and databases replicating across sites need predictable paths.
- **Cost.** Data transfer out over Direct Connect has a lower per-GB rate than over the internet, so heavy flows pay less.
- **Compliance and security posture.** Traffic stays off the public internet.
- **Hybrid cloud.** Gradual migrations, burst-to-cloud, and long-term integration with on-prem systems.

---

## ⚡ In one minute

- **Direct Connect (DX)** = a physical fibre link from your network to AWS at a **DX location**.
- **Dedicated connection:** you get a port (1, 10, 100 Gbps, and newer higher speeds) from AWS. **Hosted connection:** a partner gives you a slice (from 50 Mbps up to tens of Gbps).
- You then create **virtual interfaces (VIFs)** on it: **private** (to a VPC), **transit** (to a Transit Gateway), **public** (to AWS public services).
- Routes are exchanged with **BGP**.
- A **Direct Connect gateway** lets one connection reach VPCs in many regions and accounts.
- **Not encrypted by default.** Add **MACsec** (on supported dedicated ports) or **IPsec VPN over DX** if needed.
- Lead time is **weeks to months**. Build **redundancy** (two connections, two locations) for production.
- Pay per **port-hour** plus **data transfer out** (lower rate than the internet); data **in** is free.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Direct Connect location** | A colocation data center where AWS has equipment and where you (or a provider) bring a cable |
| **Dedicated connection** | A physical port reserved for you (1, 10, 100 Gbps, or higher where offered) |
| **Hosted connection** | A smaller, partner-provided connection delivered over the partner's own capacity |
| **AWS Partner (APN)** | A network provider that sells hosted connections and connectivity into DX locations |
| **Cross connect** | A short cable inside the colocation facility linking your equipment to AWS's port |
| **LOA-CFA** | Letter of Authorization and Connecting Facility Assignment: the document you give the facility so it patches your cable to AWS's port |
| **Virtual interface (VIF)** | A logical network on the physical connection, with its own VLAN and BGP session |
| **VLAN** | Virtual LAN tag (an ID) that separates VIFs on one link |
| **Private VIF** | Reaches a VPC through a Virtual Private Gateway or Direct Connect gateway |
| **Transit VIF** | Reaches Transit Gateway(s) through a Direct Connect gateway |
| **Public VIF** | Reaches AWS public service addresses (S3, DynamoDB public endpoints etc.) over the private link |
| **Direct Connect gateway (DXGW)** | A global routing object connecting VIFs to VGWs or TGWs in any region (except China) |
| **BGP** | Border Gateway Protocol: exchange of reachable networks (see [031-site-to-site-vpn](../031-site-to-site-vpn/README.md)) |
| **BFD** | Bidirectional Forwarding Detection: very fast failure detection for BGP |
| **LAG** | Link Aggregation Group: bundling several same-speed ports as one logical link |
| **MACsec** | Layer 2 (Ethernet) encryption between your router and AWS at the port |
| **SiteLink** | Option that sends data directly between your DX locations over the AWS backbone, without going into a region |
| **MTU** | Maximum Transmission Unit (largest packet size); DX supports jumbo frames up to 9001 on private/transit VIFs |

---

## 🟢 Level 1 - Beginner: the basics

### What it looks like

```mermaid
flowchart LR
    subgraph DC["Your data center 192.168.0.0/16"]
        R["Your router"]
    end
    subgraph LOC["Direct Connect location (colocation)"]
        CC["Cross connect"]
        AWSR["AWS device"]
    end
    subgraph AWS["AWS"]
        DXGW["Direct Connect gateway"]
        VPC["VPC 10.0.0.0/16"]
    end
    R ---|"your fibre to the colo"| CC --- AWSR
    AWSR ==>|"private VIF (BGP)"| DXGW --> VPC
```

### How it works under the hood

1. **Pick a Direct Connect location.** These are third-party colocation data centers (for example in major cities) where AWS has network gear. You or your provider need presence there. If your data center is elsewhere, a **carrier** (network provider) hauls the link from your site to the location.
2. **Request a connection** in the Console: choose location, port speed, and name. AWS reserves a port and issues the **LOA-CFA**, a document with the port's exact cage and panel position.
3. **Cross connect.** You (or your carrier) send the LOA-CFA to the colocation provider, who runs a short fibre cable (the **cross connect**) from your equipment to AWS's port. This step often takes days to weeks.
4. **Light comes up.** The connection state changes from `ordering` to `available` when the link is physically working.
5. **Create virtual interfaces.** A VIF = a VLAN on the physical link plus a **BGP session** with AWS. You choose the type (private, transit or public).
6. **Exchange routes with BGP.** AWS advertises your VPC CIDRs (or AWS public ranges for a public VIF); your router advertises your on-prem CIDRs.
7. **Traffic flows** over the private link. The VPC route tables (propagation or static routes) decide what goes to on-prem.

The key idea: **one physical link, many logical VIFs**. A single connection can carry traffic to several VPCs, a Transit Gateway and AWS public services at once, each isolated by VLAN.

### Dedicated vs hosted

| | Dedicated connection | Hosted connection |
|---|---|---|
| Who provides it | AWS provides the port; you do the cross connect | An AWS Partner provides a slice over their connection |
| Speeds | 1, 10, 100 Gbps and higher where available | From 50 Mbps up to tens of Gbps (check current offers) |
| VIFs per connection | Many | One VIF per hosted connection (the usual rule; check docs) |
| Setup time | Weeks (cross connects, optical gear) | Often faster; partner pre-provisioned |
| Needs presence in the colo | Yes (or a carrier does it) | No, the partner extends to you |
| Good for | Large, steady needs | Smaller sites, faster start |

### The three virtual interface types

| VIF | Connects to | Typical use |
|---|---|---|
| **Private VIF** | One VPC (via VGW) or many VPCs (via Direct Connect gateway) | Private IP access to VPC workloads |
| **Transit VIF** | One or more Transit Gateways (via DX gateway) | Hub for many VPCs and accounts (see [029-transit-gateway](../029-transit-gateway/README.md)) |
| **Public VIF** | AWS public endpoints (S3, DynamoDB, etc.) using public IPs over DX | Bulk data to S3 without the internet |

### First look (read-only, free)

You should not buy a port to learn. Explore safely:

**Console steps**

1. Open **Direct Connect** in the Console, region `us-east-1`.
2. Click **Connections, Create connection** and look at the form: location list, port speed choices, and the **resiliency type** options. Then **cancel** without creating.
3. Open **Direct Connect gateways, Create Direct Connect gateway** and read the form (Amazon ASN). Cancel.
4. Check the page **Virtual interfaces, Create virtual interface** to see Private, Public and Transit options.

Offline CLI help works without credentials:

```bash
aws directconnect help
aws directconnect create-connection help
aws directconnect describe-locations help
```

Read-only commands (on a real account these cost nothing):

```bash
aws directconnect describe-locations --region us-east-1
aws directconnect describe-connections --region us-east-1
```

✅ You should see a list of locations (a code like `EqDC2`, a name and the region), and an empty connection list if you have none.

**What just happened?**

- You looked at the building blocks: locations, connections and gateways.
- You did **not** order anything. A dedicated port begins charging **port-hours** once it is available or after a grace period after ordering (check the pricing page), even before you use it.

### Ordering for real (what the steps look like)

```bash
# Example only. Do not run unless you really need a link and know the cost.
aws directconnect create-connection \
    --location EqDC2 \
    --bandwidth 1Gbps \
    --connection-name my-dx-1 \
    --region us-east-1

# After the link is up: create a private virtual interface
aws directconnect create-private-virtual-interface \
    --connection-id dxcon-fg5678gh \
    --new-private-virtual-interface "virtualInterfaceName=prod-private,vlan=101,asn=65000,authKey=EXAMPLEKEY,amazonAddress=169.254.100.1/30,customerAddress=169.254.100.2/30,directConnectGatewayId=11111111-2222-3333-4444-555555555555"
```

Check `aws directconnect create-private-virtual-interface help` for the exact parameter shape in your CLI version. The BGP authentication key shown is a placeholder; generate and store your own securely.

---

## 🟡 Level 2 - Practitioner: using it for real

### Direct Connect gateway (DXGW)

A DXGW is a **global** object. It lets one private or transit VIF reach **many VPCs in many regions, across accounts**. Without it, a private VIF connects only to a VGW in the **same region and same account**.

```mermaid
flowchart LR
    DC["On-prem"] ==> VIF["Private or transit VIF"]
    VIF --> DXGW["Direct Connect gateway"]
    DXGW --> V1["VGW VPC us-east-1"]
    DXGW --> V2["VGW VPC eu-west-1"]
    DXGW --> TGW["TGW us-west-2"]
```

Key points:

- Associate **VGWs** (private VIF) or **TGWs** (transit VIF) with the DXGW; you choose the **allowed prefixes** to advertise to on-prem.
- DXGW does **not** route between the associated VPCs (no VPC-to-VPC through it). Use TGW or peering for that.
- A transit VIF is needed for TGW association; a private VIF is needed for VGW association.
- On-prem receives the allowed prefixes; you must summarize because of prefix limits (see Level 3).

### Resiliency models

AWS recommends designing at one of these levels (the Console's "Resiliency Toolkit" guides you):

| Model | Setup | Protects against |
|---|---|---|
| **Maximum resiliency** | Two separate locations, **two connections at each**, four total, on separate devices | Device, connection, and entire location failures; even during maintenance |
| **High resiliency** | **Two connections in two locations**, one per location | Connection and location failures |
| **Development and test** | One connection per location, or two connections at one location on separate devices | Device failure only; not a location outage |
| **Single connection** | One link | Nothing. Never for production |

For SLA-backed production, use at least the high-resiliency model. AWS only commits to its Direct Connect SLA for properly redundant designs (check the SLA page for conditions).

### Failover with VPN as backup

A common cheap pattern: one Direct Connect plus a Site-to-Site VPN to the same VGW or TGW. Advertise the same prefixes on both. AWS prefers **Direct Connect** over VPN, so traffic switches to the VPN only on a DX failure.

- **BFD** (Bidirectional Forwarding Detection) on the VIF detects failure in about a second or less instead of waiting for BGP hold timers (default 90 s), making failover fast.
- The VPN will be slower and less consistent; test that your apps survive on it.
- Use the same address plan on both paths.

### Mini scenario 1: private VIF to a single VPC

1. Order a 1 Gbps hosted connection from a partner. Accept it in the Console.
2. Create a private VIF to a VGW attached to your VPC (VLAN and ASN provided).
3. Configure BGP on your router with AWS's addresses and the MD5 key.
4. Enable route propagation on VPC route tables.
5. Confirm BGP `Established` and routes learned both ways.

### Mini scenario 2: multi-region, multi-account with DXGW and TGW

1. Create a dedicated 10 Gbps connection.
2. Create a **transit VIF** to a **DX gateway**.
3. Associate the DX gateway with Transit Gateways in `us-east-1` and `eu-west-1`, allowing prefix summaries for each region's VPCs.
4. TGW attachments and route tables decide which VPCs on-prem can reach.

This gives one physical link and central routing to the whole organization (see [029-transit-gateway](../029-transit-gateway/README.md)). Remember the DXGW association to a TGW supports a **limited number of advertised prefixes**; summarize.

### Mini scenario 3: bulk data to S3

1. Create a **public VIF** (you must advertise your own public IP prefixes that AWS verifies, or use the AWS-provided approach).
2. Send data to S3 public endpoints over DX at lower data-out/in costs and without internet congestion.
3. For private access to S3 inside your VPC from on-prem, a **private VIF + S3 interface endpoint** is often better (see [030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md)).

### Encryption options

DX is private, **not encrypted by default**.

| Option | How it works | Notes |
|---|---|---|
| **MACsec** | Layer 2 encryption between your router and AWS at the port | Only on supported dedicated connections (10, 100 Gbps and some others); needs MACsec-capable gear |
| **IPsec VPN over DX (Private IP VPN)** | IPsec tunnels over a transit VIF via TGW | Adds encryption at L3 with limits of VPN throughput per tunnel |
| **Application-level TLS** | HTTPS, database TLS | Simplest and recommended anyway |
| **Public VIF + VPN** | Older approach: VPN endpoints reached over a public VIF | Replaced by Private IP VPN |

### Link aggregation (LAG)

A **LAG** bundles up to 4 same-speed dedicated connections (at the same location, same device) into one logical link using **LACP** (Link Aggregation Control Protocol). You get combined bandwidth and some tolerance to a single member failing. It is **not** a replacement for location-level redundancy.

### Pricing model (what you pay for)

| Item | Charge |
|---|---|
| **Port-hours** | Hourly fee by port speed (dedicated) or by capacity (hosted). 1 Gbps is a low hundreds-of-dollars a month class; 10 Gbps is higher. Check the pricing page |
| **Data transfer out (DTO)** | Per GB, lower than internet rates, billed by location region |
| **Data transfer in** | Free |
| **Cross connect / colocation** | Paid to the colocation provider (not AWS) |
| **Carrier circuit** | Paid to your network provider if you are not in the colo |
| **Partner fees** | For hosted connections, the partner's monthly price plus AWS hosted port fees |
| **DX gateway** | No charge for the gateway itself. TGW attachments and data processing still apply |
| **Port idle after approval** | Ports bill after a grace period even if you do not connect; cancel unused orders promptly |

Typical financial rule: DX pays off when you move enough data steadily that the DTO savings and consistent performance beat the fixed port and circuit costs. Do the math with your own volumes.

### Monitoring

| Signal | Where |
|---|---|
| `ConnectionState` (1 up, 0 down) | CloudWatch `AWS/DX` per connection |
| `ConnectionBpsEgress / Ingress`, `ConnectionPpsEgress` | CloudWatch, bandwidth and packets |
| `ConnectionLightLevelTx/Rx` | Optical health. Low levels mean dirty or failing fibre |
| `ConnectionErrorCount` | CRC and Ethernet errors |
| `VirtualInterface*` metrics | Traffic per VIF |
| **Alarms** | Alarm on `ConnectionState = 0` and on high utilization (above 70-80%) |
| **BGP and BFD state** | Your router and `describe-virtual-interfaces` |
| **Direct Connect Health Notifications** | AWS Health events for maintenance |
| **Network Synthetic Monitor / CloudWatch Network Monitor** | Active latency and loss probes from your site to AWS |

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Connection stays `ordering` or `pending` | Cross connect not finished, LOA-CFA not delivered, wrong optics | Contact colo or carrier; confirm optics type (for example 10GBASE-LR) and light levels |
| Link up, VIF `down` | VLAN mismatch, wrong IPs | Match VLAN ID and /30 addresses on both sides |
| BGP not `Established` | Wrong ASN, wrong MD5 key, ACL blocks TCP 179 | Compare config; check peer IPs |
| BGP up but no VPC reachability | No VPC routes (propagation off), SG/NACL block, DXGW prefix not allowed | Enable propagation; allow the prefix on the DXGW association |
| Some prefixes missing | Exceeded prefix limit, route filtering | Summarize routes |
| Asymmetric routing | Multiple paths (DX and VPN) with inconsistent preference | Set local preference and AS-path prepend consistently |
| Slow transfers | MTU mismatch, TCP window, saturation | Test with jumbo frames only if end to end; check utilization |
| Failover takes a minute or more | BFD not enabled | Enable BFD on router and the VIF |
| Public VIF not accepted | Public prefixes not verified | Provide the prefixes you own and wait for AWS verification |

---

## 🔴 Level 3 - Architect: designing with it

### Choosing the hybrid link

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Site-to-Site VPN** | Minutes to set up, cheap, encrypted | Internet variability, ~1.25 Gbps per tunnel | Quick start, small sites, backup |
| **Direct Connect dedicated** | Large, consistent bandwidth, lower DTO | Weeks to months, fixed cost, colo and carrier work, no encryption by default | Large steady flows, strict latency |
| **Direct Connect hosted** | Faster to start, smaller sizes, no colo needed | Partner dependency, fewer VIFs, capacity can be shared with the partner | Mid-size needs, no colo presence |
| **DX + VPN backup** | Strong resilience at a modest price | Backup has lower quality | Common production baseline |
| **Two DX in two locations (high/maximum)** | Best resilience and SLA alignment | Highest cost | Critical production workloads |
| **Partner or colo router with multi-cloud (cloud exchange)** | One connection to several clouds | Third-party dependency | Multi-cloud estates |
| **SD-WAN with TGW Connect** | Use vendor SD-WAN across internet and DX | Licensing and complexity | Existing SD-WAN deployments |

### Reference designs

**Maximum resiliency:**

```mermaid
flowchart TB
    subgraph SITE["Your network"]
        RA["Router A"]
        RB["Router B"]
        RC["Router C"]
        RD["Router D"]
    end
    RA --- L1["DX location 1<br/>connection 1"]
    RB --- L1b["DX location 1<br/>connection 2"]
    RC --- L2["DX location 2<br/>connection 3"]
    RD --- L2b["DX location 2<br/>connection 4"]
    L1 --> DXGW["Direct Connect gateway"]
    L1b --> DXGW
    L2 --> DXGW
    L2b --> DXGW
    DXGW --> TGW["Transit Gateway / VGWs"]
```

**Cost-aware production:** two connections in two locations (high resiliency) plus a VPN as the third path.

**Branch offices:** hosted connections from a carrier, with VPNs as fallback; aggregate in a hub region through DXGW and TGW.

**Multi-region with SiteLink:** connect two of your data centers through AWS DX locations (SiteLink) to use the AWS backbone as a WAN (pricing per hour and GB; check).

### Routing design

- **BGP preferences:** on your side use local preference to choose the primary DX; on the AWS side, AWS prefers shorter AS-path and honors **BGP communities** (for local preference on private/transit VIFs: `7224:7100` low, `7224:7200` medium, `7224:7300` high). Use them to steer traffic between multiple VIFs. Verify the current community values in the docs.
- **Prefix limits:** a **private VIF** can advertise up to 100 prefixes from you to AWS (more than that and the BGP session drops). The DXGW-to-on-prem direction has limits per association (commonly 200 prefixes per VGW association and 20 per TGW association on transit VIFs). Summarize aggressively. Check the current quota table.
- **Overlapping prefixes** between sites need careful design.
- **IPv6** supported on VIFs (dual stack).
- **ASN planning:** use unique private ASNs per site; set the DXGW ASN once and avoid changes later.
- **Active/active vs active/passive:** AWS supports ECMP across multiple VIFs of equal preference in the same DXGW association for load sharing, but test the flow-hash behavior. Active/passive is simpler.

### HA, SLA and failure modes

- A **single connection has no AWS SLA** coverage that matters. Redundancy is your responsibility.
- Failure domains: **device** (your router), **connection** (optics/fibre), **location** (the colo), **carrier**, **AWS DX device** (AWS performs maintenance on devices; use redundant devices to avoid downtime).
- **AWS DX maintenance:** with only one connection, planned maintenance causes outages. With two devices (different connections at the same location), you survive maintenance.
- **Test failover** annually at minimum. Use planned game days: shut a VIF, watch BGP and application behavior.
- **BFD** for subsecond-to-few-second failure detection, and set BGP hold timers appropriately.
- **Different carriers** for the two circuits, **diverse physical paths** into the colo, and **different DX locations** (check the AWS "location diversity" note, because some locations share buildings).
- Monitor for **congestion**: a 1 Gbps link at 90% utilization hurts latency. Add capacity before 70%.

### Security and IAM

- **Isolation is not encryption.** Use TLS for apps. Add **MACsec** or **IPsec** where policy demands.
- **BGP MD5 keys** protect sessions from spoofing; rotate and store in a secret manager.
- **Advertise least prefixes** both ways. Use DXGW **allowed prefixes** to limit which VPC CIDRs on-prem learns. Filter inbound on your router.
- **Segment with TGW route tables** (see [029-transit-gateway](../029-transit-gateway/README.md)): a transit VIF should not make every VPC reachable from every on-prem network by default.
- **Security groups and NACLs** apply as normal. Treat on-prem as untrusted unless proven.
- **IAM:** Direct Connect actions (`directconnect:Create*`, `AcceptDirectConnectGatewayAssociationProposal`) restricted to the network team. Use **SCPs** to prevent accounts from creating their own connections or hosted-VIF acceptance. Hosted VIFs can be handed to **other accounts**, so require approval workflows.
- **Audit:** CloudTrail events on Direct Connect APIs; alarm on VIF creation or changes.
- **Physical security:** you rely on the colo and carrier; document who can access cages and patch panels.

### Quotas and limits (defaults; check Service Quotas)

| Item | Typical default |
|---|---|
| Dedicated connections per region | 10 |
| Virtual interfaces per dedicated connection | 50 (private/public combined; transit VIFs 1 per connection for some cases; check) |
| Direct Connect gateways per account | 200 |
| VGWs per DX gateway | 20 |
| TGWs per DX gateway | 3 |
| Prefixes advertised by you per private VIF | 100 |
| MTU | 1500 or jumbo up to 9001 on private/transit VIFs |
| LAG members | up to 4 (10G) |

Treat these as indicative and verify them in Service Quotas and the Direct Connect quotas page before sizing.

### Cost levers

- **Match port size to need.** A 10 Gbps port is far more expensive than 1 Gbps. Hosted connections allow right-sizing from 50 Mbps.
- **Data transfer out** savings are the main reason for DX. Compute break-even: monthly GB out times (internet rate minus DX rate) versus fixed costs.
- **Share one DX across accounts** using DXGW and transit VIFs (and hosted VIF sharing), instead of one per account.
- **Consolidate** colo and carrier contracts; negotiate multi-year terms.
- **Use VPN for low-volume sites.**
- **Avoid hairpin traffic:** send AWS-bound traffic directly from the site, not via the data center.
- **Remove unused ports**: after approval they bill even without use.

### When NOT to use

- Small, low-throughput or temporary needs (use VPN).
- You need connectivity this week (lead time is long).
- No colocation presence and no budget for carrier circuits (consider hosted or VPN).
- When encryption is mandatory and you cannot support MACsec/IPsec on your gear.
- Single-site hobby labs.

### Equivalents in other clouds

| AWS | Google Cloud | Azure |
|---|---|---|
| Direct Connect | Cloud Interconnect (Dedicated and Partner) | ExpressRoute |
| Direct Connect gateway | Cloud Router with VLAN attachments | ExpressRoute Global Reach / gateway |
| Hosted connection | Partner Interconnect | ExpressRoute via provider |
| SiteLink | Cross-Site Interconnect (limited) | ExpressRoute Global Reach |

### Anti-patterns

- A single Direct Connect connection for a critical workload.
- Two connections on the same device or same location, thinking it is full resiliency.
- No tested failover; a VPN "backup" that was never exercised.
- Assuming private means encrypted.
- Advertising too many prefixes (BGP session drops at the limit).
- No BFD, so failover takes minutes.
- Sizing the port to peak "just in case" (cost) or to average (congestion); skipping monitoring.
- Ordering and forgetting a port that bills hourly.
- Letting every team order its own link.

---

## 🌍 Real-world example

**Story: a trading analytics firm** replicates 8 TB of market data each night from its colo cage in Ashburn to AWS in `us-east-1`, and needs steady sub-10 ms latency for interactive queries during the day.

```mermaid
flowchart LR
    subgraph COLO["Colo, Ashburn"]
        R1["Router 1"]
        R2["Router 2"]
    end
    R1 ==>|"10G DX A"| DX1["DX location 1"]
    R2 ==>|"10G DX B"| DX2["DX location 2"]
    DX1 --> DXGW["DX gateway"]
    DX2 --> DXGW
    DXGW --> TGW["Transit Gateway"]
    TGW --> VPCS["Prod and analytics VPCs"]
    R1 -.->|"VPN backup"| TGW
```

Reasoning and numbers:

- 8 TB nightly over a VPN at an effective 800 Mbps would take about 22 hours, too slow. A 10 Gbps link finishes in about 2 hours at line rate (practically 3-4).
- Two 10 Gbps ports in two locations (high resiliency) plus a VPN backup. Port-hours are a fixed monthly amount; data out is rare (mostly inbound to AWS, which is free), so the savings come from speed and consistency rather than DTO.
- BFD enabled; failover test shows about 2 seconds to reroute. During a planned AWS device maintenance window the second connection carried everything, with no outage.
- The team alarms on `ConnectionState`, `ConnectionLightLevelRx` and 70% utilization. A rising CRC error count caught a dirty fibre connector before it caused a failure.
- MACsec is enabled on the 10 Gbps ports to satisfy a security audit requiring encryption in transit between sites.

---

## 🧹 Clean up

If you only browsed the Console, there is nothing to clean up. If you created resources:

```bash
# Delete virtual interfaces first
aws directconnect delete-virtual-interface --virtual-interface-id dxvif-ffhhk74f

# Remove gateway associations, then the gateway
aws directconnect delete-direct-connect-gateway-association \
    --association-id 11111111-2222-3333-4444-555555555555
aws directconnect delete-direct-connect-gateway \
    --direct-connect-gateway-id 11111111-2222-3333-4444-555555555555

# Delete the connection (stops port-hour billing; ask your colo to remove the cross connect)
aws directconnect delete-connection --connection-id dxcon-fg5678gh
```

Deleting the connection with AWS does **not** cancel the cross connect or carrier circuit you pay your colo and carrier for. Cancel those contracts separately. Also delete any VGW, TGW attachments and VPN backups created for the test.

---

## ⚠️ Common mistakes

- One connection only for production.
- Believing Direct Connect is encrypted.
- Ordering late: forgetting the weeks-to-months lead time.
- Two connections at the same location and thinking it is full redundancy.
- Forgetting to cancel the cross connect and carrier circuit after deleting the AWS connection.
- Advertising more prefixes than the limit.
- No BFD, slow failover.
- Not testing the VPN backup path.
- VPC route propagation or security groups forgotten.
- Mismatched VLAN, /30 addresses, ASN or MD5 key.
- Confusing dedicated and hosted connection VIF limits.

---

## ✅ Check yourself

**Beginner**

1. What is a virtual interface and why do you need one?
2. Is Direct Connect traffic encrypted by default?
3. What is the difference between a dedicated and a hosted connection?

<details><summary>Answers</summary>

1. A VIF is a logical network (a VLAN with a BGP session) on the physical connection. It is what actually connects to a VPC (private), Transit Gateway (transit) or AWS public services (public).
2. No. It is private (not on the public internet) but unencrypted unless you add MACsec, IPsec VPN over DX, or TLS in the application.
3. Dedicated is a physical port from AWS (1/10/100 Gbps+) where you do the cross connect. Hosted is a slice provided by an AWS Partner, in smaller sizes, usually faster to start.

</details>

**Architect**

4. Design hybrid connectivity for a critical production system with an SLA target.
5. Your BGP session to AWS keeps dropping after a network team adds new subnets. Why?

<details><summary>Answers</summary>

4. High or maximum resiliency: two Direct Connect connections in two different locations (maximum: two per location on separate devices), diverse carriers and paths, a DX gateway to a Transit Gateway, BFD enabled, and a tested VPN backup. Encrypt with MACsec or application TLS. Monitor state, light levels and utilization, and test failover.
5. The number of advertised prefixes exceeded the limit (for example 100 on a private VIF), so AWS closes the BGP session. Summarize prefixes.

</details>

---

## 🎤 Interview questions

<details><summary>1. When would you choose Direct Connect over a VPN?</summary>

Large and steady data volumes, strict latency and jitter needs, lower data-out cost, or compliance that discourages the public internet. VPN is better for quick, low-volume, temporary or backup connectivity.

</details>

<details><summary>2. Explain private, transit and public VIFs.</summary>

Private reaches VPCs via a VGW or DX gateway; transit reaches Transit Gateways through a DX gateway; public reaches AWS public service endpoints over the private link.

</details>

<details><summary>3. What is a Direct Connect gateway and what does it not do?</summary>

A global construct that lets a VIF reach VGWs or TGWs in many regions and accounts. It does not route traffic between the VPCs attached to it.

</details>

<details><summary>4. How do you make Direct Connect highly available?</summary>

Two or more connections across at least two locations, separate devices and carriers (maximum resiliency uses four), BFD for fast detection, redundant routing with preferences, a VPN backup, and regular failover tests.

</details>

<details><summary>5. How do you encrypt traffic over Direct Connect?</summary>

MACsec on supported dedicated ports (Layer 2), IPsec over a transit VIF using Private IP VPN on a Transit Gateway, and TLS at the application layer.

</details>

<details><summary>6. What costs are not on the AWS bill?</summary>

Colocation cross connect fees, carrier circuits from your site to the location, router and optics hardware, and partner fees for hosted connections.

</details>

---

## 📚 Official docs

- [What is AWS Direct Connect?](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html)
- [Direct Connect resiliency recommendations](https://docs.aws.amazon.com/directconnect/latest/UserGuide/resiliency_toolkit.html)
- [Direct Connect virtual interfaces](https://docs.aws.amazon.com/directconnect/latest/UserGuide/WorkingWithVirtualInterfaces.html)
- [Direct Connect quotas](https://docs.aws.amazon.com/directconnect/latest/UserGuide/limits.html)
- [Direct Connect pricing](https://aws.amazon.com/directconnect/pricing/)
- [aws directconnect CLI reference](https://docs.aws.amazon.com/cli/latest/reference/directconnect/)

---

## 🔗 Related topics

- Previous: [031-site-to-site-vpn](../031-site-to-site-vpn/README.md)
- Next: [033-vpc-flow-logs-and-reachability-analyzer](../033-vpc-flow-logs-and-reachability-analyzer/README.md)
- Related: [029-transit-gateway](../029-transit-gateway/README.md)
- Related: [030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md)
- Related: [130-hybrid-and-multicloud](../../16-architecture-and-migration/130-hybrid-and-multicloud/README.md)
- Related: [090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md)
