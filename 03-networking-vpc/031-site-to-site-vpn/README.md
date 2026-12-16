# 031. Site-to-Site VPN

> AWS Site-to-Site VPN builds an encrypted IPsec tunnel over the internet between your office or data center and your AWS network. Use it for quick, cheap hybrid connectivity or as a backup for Direct Connect.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** a VPN connection bills about $0.05 per hour (roughly $1.20 per day); keep it for an hour or two and delete it (check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Your company has a **head office** (AWS) and a **branch office** (your data center). You need to send confidential documents between them, but the only road is the public highway.

So you use **armored trucks** with **sealed boxes**. The trucks are on the public road, but nobody can open the boxes. Each office has a **gatekeeper** who checks the truck's ID before opening the gate. And you run **two trucks on two different routes** so one breakdown does not stop deliveries.

| Armored-truck analogy | Site-to-Site VPN term |
|---|---|
| Public highway | The **internet** |
| Sealed box | **IPsec encryption** |
| Gatekeeper at head office | **Virtual Private Gateway** or **Transit Gateway** |
| Gatekeeper at branch | **Customer gateway device** (a router or firewall you own) |
| The record of the branch gatekeeper kept at head office | **Customer gateway** resource |
| Two trucks, two routes | **Two tunnels** per connection |
| Truck dispatcher that tells each office which addresses are on its side | **BGP** (or static routes) |

> 💡 **Where the analogy breaks:** real armored trucks deliver exactly what was loaded. Internet paths can add delay and packet loss that you cannot control, so a VPN's speed and latency vary, unlike a private dedicated link.

---

## 🤔 Why does this exist?

- **On-premises systems need to talk to AWS privately.** Databases, Active Directory, legacy apps, offices.
- **The internet is not trusted.** Encryption keeps data private over public networks.
- **It is fast to set up.** Minutes to hours, not the weeks a physical Direct Connect needs (see [032-direct-connect](../032-direct-connect/README.md)).
- **It is cheap.** A flat hourly price per connection plus normal data transfer out.
- **It is a good backup** for a dedicated link, and a good bridge during migrations.

---

## ⚡ In one minute

- **Site-to-Site VPN** = an **IPsec** (a standard for encrypting IP traffic) connection between an AWS gateway and **your** device.
- Each VPN **connection** gives **two tunnels** (two AWS endpoints in different AZs) for redundancy.
- The AWS end is a **Virtual Private Gateway (VGW)** (one VPC) or a **Transit Gateway** (many VPCs, see [029-transit-gateway](../029-transit-gateway/README.md)).
- Your end is a **customer gateway device** (a hardware router, firewall, or software appliance) with a **public IP**.
- Routing is **dynamic (BGP)** (recommended) or **static**.
- Throughput is up to about **1.25 Gbps per tunnel**; the Transit Gateway with ECMP can add up several tunnels.
- Price: about **$0.05 per connection-hour** plus data transfer out, and extra for **Accelerated VPN**.
- Latency and jitter depend on the internet. For predictable performance use Direct Connect.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **VPN** | Virtual Private Network: a private encrypted link built over a public network |
| **IPsec** | Internet Protocol Security, the standard that encrypts and authenticates IP packets |
| **IKE** | Internet Key Exchange: the handshake that sets up the keys (IKEv1 or IKEv2) |
| **Tunnel** | One encrypted path. AWS gives two per connection |
| **Virtual Private Gateway (VGW)** | AWS-side VPN endpoint attached to **one VPC** |
| **Transit Gateway (TGW)** | AWS-side router that can terminate VPNs for many VPCs |
| **Customer gateway (CGW)** | The AWS resource that describes **your** device (its public IP and BGP ASN) |
| **Customer gateway device** | The real physical or software device in your network |
| **BGP** | Border Gateway Protocol: routers exchange the networks they can reach, automatically |
| **ASN** | Autonomous System Number, the ID of a BGP network. Private ASNs are 64512-65534 (and 4-byte ranges) |
| **Static routing** | You type the remote CIDRs by hand. No automatic failover between tunnels' routes |
| **Route propagation** | A VPC route table automatically learning VPN routes from the VGW |
| **ECMP** | Equal-Cost Multi-Path: sharing traffic across several equal tunnels (TGW only) |
| **DPD** | Dead Peer Detection: a keepalive that notices a dead tunnel |
| **NAT-T** | NAT Traversal: IPsec over UDP port 4500, used when your device is behind NAT |
| **Accelerated VPN** | Option that routes your tunnel into the AWS backbone through Global Accelerator edges to lower jitter |
| **Pre-shared key (PSK)** | A shared secret that authenticates the two ends (or you can use certificates) |
| **Inside tunnel CIDR** | The small link-local range (`169.254.x.x/30`) used for the tunnel endpoints' BGP session |

---

## 🟢 Level 1 - Beginner: the basics

### What it looks like

```mermaid
flowchart LR
    subgraph OnPrem["Your data center 192.168.0.0/16"]
        R["Customer gateway device<br/>public IP 203.0.113.12"]
    end
    subgraph AWS["AWS us-east-1"]
        V["Virtual Private Gateway"]
        VPC["VPC 10.0.0.0/16"]
    end
    R ==>|"Tunnel 1 (IPsec)"| V
    R ==>|"Tunnel 2 (IPsec)"| V
    V --- VPC
```

### How it works under the hood

1. **You describe your device.** You create a **customer gateway** in AWS with your device's **public IP** and (if you use BGP) its **ASN**.
2. **AWS creates the endpoints.** You create a **VPN connection** that links the customer gateway to a **VGW or TGW**. AWS creates **two tunnel endpoints** with two public IPs, in different AZs.
3. **You configure your device.** AWS generates a configuration file (for many vendors) with the tunnel IPs, pre-shared keys, algorithms and BGP details. You apply it.
4. **IKE phase 1 and 2.** Your device and AWS negotiate. They authenticate each other (PSK or certificate), agree on encryption (AES) and key lifetimes, and build **IPsec security associations**.
5. **Traffic flows.** Packets for the other side's CIDR are encrypted, wrapped in new packets addressed to the tunnel endpoint, sent across the internet, then unwrapped and decrypted at the far end.
6. **Routes tell each side what is where.** With BGP, each side announces its CIDRs. With static, you configure them.
7. **Keys rotate** regularly (rekeying). AWS performs endpoint **maintenance** from time to time: one tunnel goes down while the other carries traffic. This is why **both tunnels must be configured**.

> Only **one tunnel** is active for a given flow at a time on a VGW (AWS uses tunnel 1 by default and fails over). With a **Transit Gateway** and ECMP you can use several tunnels in parallel.

### Virtual Private Gateway vs Transit Gateway

| | VGW | TGW |
|---|---|---|
| Connects to | One VPC | Many VPCs and other attachments |
| ECMP over many tunnels | No | **Yes** |
| Max bandwidth | ~1.25 Gbps per tunnel | Aggregate over tunnels with ECMP |
| Cost | No gateway fee (only connection hour) | Plus TGW attachment hour and per GB |
| Use | One VPC, simple | Hub for many networks |

### What you need before you start

- A device that supports IPsec and (ideally) BGP, with a **public, reachable IP** (static). Or a NAT with port forwarding for UDP 500 and 4500, if behind NAT.
- CIDRs that **do not overlap** with your VPC.
- AWS side: a VPC, and the **route tables** for the subnets that must reach on-prem.

### First hands-on: create a VPN connection (no device needed to learn it)

You can create all AWS resources and read the configuration without owning a device. The tunnels simply will not come up. **Cost:** about $0.05 per hour while the connection exists. Delete when done. **Region:** `us-east-1`.

**Console steps**

1. **VPC, Customer gateways, Create customer gateway.** Name `home-cgw`. BGP ASN `65000`. IP address: use a documentation placeholder like `203.0.113.12` (a real one if you have a device). **Create**.
2. **Virtual private gateways, Create.** Name `demo-vgw`, ASN Amazon default. Then **Actions, Attach to VPC**, choose your VPC.
3. **Site-to-Site VPN connections, Create VPN connection.** Name `demo-vpn`. Target gateway type **Virtual private gateway**, choose `demo-vgw`. Customer gateway **Existing**, `home-cgw`. Routing **Dynamic (requires BGP)**. Leave the tunnel options default. **Create.**
4. Wait about 5 minutes for state **Available**.
5. Select the connection, **Download configuration**, choose a vendor/platform (for example **Generic**), and open the file.

✅ You should see a text file with **two tunnels**, each with an outside IP address, a pre-shared key, IKE and IPsec settings and BGP neighbor addresses. In the **Tunnel details** tab both tunnels show status **Down** (no device), which is expected.

**Same with commands**

```bash
aws ec2 create-customer-gateway \
    --type ipsec.1 \
    --bgp-asn 65000 \
    --ip-address 203.0.113.12 \
    --region us-east-1

aws ec2 create-vpn-gateway --type ipsec.1 --region us-east-1
aws ec2 attach-vpn-gateway \
    --vpn-gateway-id vgw-0123456789abcdef0 \
    --vpc-id vpc-0aaa1111bbb22222c

aws ec2 create-vpn-connection \
    --type ipsec.1 \
    --customer-gateway-id cgw-0123456789abcdef0 \
    --vpn-gateway-id vgw-0123456789abcdef0 \
    --options StaticRoutesOnly=false

aws ec2 describe-vpn-connections \
    --vpn-connection-ids vpn-0123456789abcdef0 \
    --query "VpnConnections[].VgwTelemetry[].{Out:OutsideIpAddress,Status:Status,Msg:StatusMessage}"
```

The last command prints each tunnel's status (`DOWN` until your device connects, then `UP`).

**What just happened?**

- You told AWS about your device (customer gateway) and where tunnels end on the AWS side (VGW).
- AWS reserved two tunnel endpoints with their own public IPs and secret keys.
- Nothing flows until a device on your side completes the IKE handshake **and** routes exist.

### Make the VPC use the VPN (route propagation)

Enable **route propagation** on the subnet route table so BGP-learned on-prem routes appear automatically:

```bash
aws ec2 enable-vgw-route-propagation \
    --route-table-id rtb-0aaa1111bbb22222c \
    --gateway-id vgw-0123456789abcdef0
```

Or add a static route yourself (`192.168.0.0/16` to `vgw-...`). Don't forget security groups must allow the on-prem CIDR (see [023-security-groups-and-nacls](../023-security-groups-and-nacls/README.md)).

---

## 🟡 Level 2 - Practitioner: using it for real

### Dynamic (BGP) vs static routing

| | Dynamic (BGP) | Static |
|---|---|---|
| Setup | Needs BGP on your device | Any IPsec device |
| Failover between tunnels | Automatic via route withdrawal | Weaker: can blackhole if a tunnel is dead but routes remain |
| Adding networks | Announced automatically | You edit AWS and device |
| Recommended | **Yes** | Only for simple devices |

With BGP, AWS advertises your VPC CIDR to your device and learns your on-prem prefixes. BGP session runs over the tunnel's inside link-local `/30`. BGP **keepalive** (default 10 s, hold 30 s) detects failure faster than relying on IPsec alone.

### Tunnel options you can set

| Option | Typical choice |
|---|---|
| **IKE version** | IKEv2 (more modern, faster) |
| **Phase 1/2 encryption** | AES-256 (AES-GCM supported), SHA-2 integrity |
| **DH groups** | Modern groups (14+, 20, 21 etc.). Avoid weak groups |
| **Lifetimes** | Defaults are fine (phase 1 about 8 hours, phase 2 about 1 hour) |
| **DPD timeout / action** | Restart or clear so your side redials if AWS endpoint changes |
| **Startup action** | `start` makes AWS initiate the tunnel (useful if your device is passive) |
| **Inside CIDR** | Pick specific `169.254.x.x/30` values to avoid conflicts across many tunnels |
| **Pre-shared key** | AWS generates it; you can set your own. Store in a secret manager, not in the repo |
| **Certificate-based auth** | Possible with ACM Private CA for a stronger authentication |

Read the current list of supported algorithms in the docs, since AWS retires weak ones from time to time.

### Mini scenario 1: branch office to one VPC

Office `192.168.10.0/24` with a firewall; VPC `10.0.0.0/16`.

1. CGW with the firewall's static public IP and ASN `65010`.
2. VGW attached to the VPC. VPN connection with BGP.
3. Apply the downloaded config to the firewall. Confirm both tunnels **UP**.
4. Enable route propagation on the private route tables.
5. Allow `192.168.10.0/24` in app security groups.
6. Test: `ping 10.0.1.25` from the office, and an SSH to a private instance.

### Mini scenario 2: many VPCs and two sites (Transit Gateway)

1. Create a TGW. Create a **VPN attachment** to it for each site's customer gateway (`--transit-gateway-id` instead of `--vpn-gateway-id`).
2. Attach all VPCs to the TGW (see [029-transit-gateway](../029-transit-gateway/README.md)).
3. BGP-propagated routes appear in the TGW route tables. Site A can now reach every VPC, with route tables controlling who can reach whom.
4. Enable **ECMP** on the TGW (`VpnEcmpSupport=enable`) and bring up multiple tunnels to scale throughput beyond 1.25 Gbps. Flows are hashed per flow, so a single flow still tops out at the tunnel limit.

```bash
aws ec2 create-vpn-connection \
    --type ipsec.1 \
    --customer-gateway-id cgw-0123456789abcdef0 \
    --transit-gateway-id tgw-0123456789abcdef0 \
    --options StaticRoutesOnly=false
```

### Mini scenario 3: backup for Direct Connect

Run Direct Connect as the primary path and a VPN to the same TGW or VGW as backup. AWS prefers **Direct Connect** routes over VPN routes when prefix lengths are equal (BGP path preference rules), so traffic uses the private link and fails to the VPN only when it breaks. For a clean design, advertise the same prefixes over both and let AWS pick. Test failover regularly, because a backup that has never been tested often fails when needed. Detail in [032-direct-connect](../032-direct-connect/README.md).

### Accelerated Site-to-Site VPN

Standard tunnels go over the public internet all the way to the AWS tunnel endpoint. **Accelerated VPN** terminates your tunnel at the **nearest AWS edge location** (using Global Accelerator's anycast addresses) and then rides the AWS backbone. Benefits: lower jitter and more stable performance for far-away sites. It needs a **Transit Gateway** (not VGW), costs extra (per hour plus data), and must be chosen when the connection is created. See [027-cloudfront-and-global-accelerator](../027-cloudfront-and-global-accelerator/README.md) for the underlying idea.

### Private IP VPN (VPN over Direct Connect)

You can build the IPsec tunnels over a **Direct Connect transit VIF** using **private IP addresses** instead of public ones. This adds IPsec encryption on top of the private link when compliance requires encrypted traffic across Direct Connect. Requires a Transit Gateway and a TGW attachment over Direct Connect. Check the current Site-to-Site VPN docs for the setup.

### Pricing model

| Item | Charge |
|---|---|
| **VPN connection** | About $0.05 per hour per connection (both tunnels included) |
| **Data transfer out** from AWS | Standard rates per GB; inbound data is free |
| **Transit Gateway attachment** | Per hour plus per-GB processing when the VPN attaches to a TGW (see [029-transit-gateway](../029-transit-gateway/README.md)) |
| **Accelerated VPN** | Extra hourly fee plus data transfer premium |
| **Private IP VPN** | Connection hours plus TGW fees |
| **VGW** | No charge for the gateway itself |

Roughly $36 per month per connection hour-wise. Check the pricing page for current figures and regional differences.

### Monitoring

| Signal | Where |
|---|---|
| **TunnelState** (1 = up, 0 = down) | CloudWatch `AWS/VPN`, per tunnel |
| **TunnelDataIn / TunnelDataOut** | CloudWatch, bytes per tunnel |
| **TunnelState per VPN** with alarm if both down | CloudWatch alarm (see [090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md)) |
| **VPN logs** | Optional tunnel activity logs to CloudWatch Logs (IKE negotiation, DPD, BGP events) |
| **VgwTelemetry** | `describe-vpn-connections`: status and accepted route count per tunnel |
| **Health notifications** | AWS Health events for tunnel endpoint maintenance |

Always alarm on **TunnelState** for each tunnel. A single tunnel down is a warning (you have lost redundancy); both down is an outage.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Both tunnels **DOWN** | Wrong public IP in the CGW, firewall blocks UDP 500/4500 or ESP (protocol 50), PSK mismatch | Allow UDP 500, UDP 4500, ESP from AWS tunnel IPs; recheck keys |
| IKE up but no traffic | Missing routes, NACL/SG block, overlapping CIDRs, wrong encryption domain (policy-based devices) | Add routes; check SG/NACL; set proxy IDs for 0.0.0.0/0 on route-based tunnels |
| Tunnel flaps every few hours | Rekey mismatch (lifetimes or algorithms) | Match phase 1/2 parameters; use IKEv2 |
| One tunnel always DOWN | You only configured one tunnel | Configure both tunnels. AWS maintenance will take one down |
| BGP stays idle | Wrong ASN, inside IPs, or ACL blocks TCP 179 on the link-local | Check neighbors and ASNs |
| Slow transfers | 1.25 Gbps cap, single-flow limit, MTU/fragmentation, internet congestion | Use TCP MSS clamping (about 1379 for TCP), use ECMP with many flows, consider Accelerated VPN or Direct Connect |
| Only one direction works | Return route missing or asymmetric | Check both routing tables and the VPC route table propagation |
| Static route blackhole after a tunnel dies | Static routing lacks health-based withdrawal | Use BGP |
| Device behind NAT cannot establish | NAT-T not enabled | Enable NAT traversal; forward UDP 500 and 4500 |

Practical MTU rule: IPsec adds overhead. Set tunnel **MSS clamping** (about 1379 bytes) and MTU (1399 typical) on your device to avoid fragmentation stalls. Check the AWS docs for current recommendations.

---

## 🔴 Level 3 - Architect: designing with it

### Hybrid connectivity options

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Site-to-Site VPN** | Fast to deploy, cheap, encrypted, no hardware order | Internet variability, ~1.25 Gbps per tunnel, you manage the device | Branches, quick start, backup, low to medium bandwidth |
| **VPN on Transit Gateway with ECMP** | Scales bandwidth across tunnels, central hub | TGW fees, per-flow limit remains | Many VPCs plus a few Gbps |
| **Accelerated VPN** | Better jitter and path stability | Extra cost, TGW required | Far-away branches |
| **Direct Connect** | Dedicated private bandwidth, consistent latency, lower data-out price | Weeks to provision, per-port cost, not encrypted by default | Large steady data flows, strict latency |
| **Direct Connect + VPN backup** | Best resilience balance | Two systems to run | Most production hybrid designs |
| **Client VPN (AWS Client VPN)** | People connect from laptops | Different product (remote access) | Remote workforce rather than site links |
| **SD-WAN via TGW Connect** | Integrates vendor SD-WAN | Appliance licensing | Existing SD-WAN estates |
| **Software VPN on EC2 (strongSwan, vendor)** | Full control, special features | You run, patch and scale it | Rare needs: overlapping NAT, custom crypto |

### Resilient designs

Redundancy has several layers. List the failure each protects against:

| Level | What you do | Protects against |
|---|---|---|
| Two tunnels per connection | Default | AWS endpoint maintenance or one AZ endpoint failing |
| Two customer gateway devices | A second CGW and VPN connection to a second device | Your router failing |
| Two sites / ISPs | Different internet providers at the data center | ISP failure |
| Two connection types | Direct Connect primary, VPN backup | Dedicated circuit failure |
| Two regions | Separate VPN or TGW per region | Regional impairment |

```mermaid
flowchart LR
    subgraph DC["Data center"]
        R1["Router A<br/>ISP 1"]
        R2["Router B<br/>ISP 2"]
    end
    R1 ==>|"VPN 1 tunnels 1+2"| TGW["Transit Gateway"]
    R2 ==>|"VPN 2 tunnels 3+4"| TGW
    TGW --> VPC1["VPC prod"]
    TGW --> VPC2["VPC shared"]
```

Route preferences with BGP: advertise the same prefix from both routers; to prefer router A, add **AS-path prepending** on router B's announcements, or use **MED**/local preference on your side. AWS prefers shorter AS paths and, for VGW, the AWS side also prefers longer prefixes first. Test the failover.

### SLA and availability

- AWS publishes an SLA for Site-to-Site VPN (check the current SLA page for the percentage; it is measured on AWS endpoint availability, not your device or ISP).
- Expect **tunnel endpoint replacement** events several times per year. With both tunnels up and BGP failover tested, the effect is seconds of reconvergence or less.
- **Your device is the common single point of failure**. Use HA pairs.
- Treat the **internet path** as best-effort. For real-time apps, measure latency and loss from each site.

### Security and IAM

- **Encryption and integrity:** use IKEv2, AES-256, SHA-2, and strong DH groups. Remove deprecated options as AWS retires them.
- **Authentication:** PSK is common; **certificates with ACM Private CA** give stronger identity and easier rotation. Never reuse PSKs across connections. Rotate PSKs on a schedule and store them in AWS Secrets Manager (keep them out of tickets and chat).
- **Least-privilege routing:** advertise only the on-prem prefixes that must reach AWS, and filter what you accept from AWS. Over-advertising `0.0.0.0/0` by mistake can pull the VPC's internet-bound traffic toward your data center.
- **Segmentation:** with TGW, associate the VPN attachment with a route table that only reaches the allowed VPCs. See [029-transit-gateway](../029-transit-gateway/README.md).
- **Security groups and NACLs** still apply. Treat on-prem CIDRs as untrusted-by-default and open only needed ports.
- **IAM:** restrict `ec2:CreateVpnConnection`, `ec2:CreateCustomerGateway`, `ec2:DeleteVpnConnection` to the network team. Use SCPs to block unsanctioned VPNs (a VPN is a path into your VPC). Tag connections with owner and site.
- **Audit:** CloudTrail records VPN API calls. Enable VPN tunnel logs for IKE negotiation visibility.
- **Compliance:** IPsec VPN satisfies many "encrypted in transit" requirements. Direct Connect alone does not encrypt; add IPsec or MACsec.

### Networking details to remember

- **Bandwidth cap:** about 1.25 Gbps per tunnel, around 140,000 packets per second. ECMP on TGW multiplies by tunnels but **each flow** stays on one tunnel.
- **MTU:** about 1500 outer; effective inner MTU is lower due to IPsec overhead. Clamp MSS.
- **No overlapping CIDRs.** If overlapping is unavoidable, use NAT on your device or a NAT design on AWS; plan early.
- **IPv6 inside tunnels:** supported for dual stack on newer configurations (check docs); the tunnel outer IPs can be IPv4 or IPv6 depending on the option.
- **UDP 500 and 4500 plus ESP (IP protocol 50)** must be allowed on your edge firewall.
- **BGP prefix limits:** AWS accepts up to around 100 prefixes from your side per VPN (static route limit is also about 100 per VPN). Summarize.
- **Reach AWS services:** the VPN goes to the VPC. To reach S3 privately from on-prem you need an interface endpoint (see [030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md)).

### Quotas and limits (defaults; check Service Quotas)

| Item | Typical default |
|---|---|
| Customer gateways per region | 50 |
| VPN connections per region | 50 |
| VPN connections per VGW | 10 |
| Routes from on-prem (BGP or static) per VPN | 100 |
| Throughput per tunnel | ~1.25 Gbps |
| Packets per second per tunnel | ~140,000 |
| Tunnels | 2 per connection |

### Cost levers

- **Delete unused connections.** An idle VPN costs about 36 dollars a month.
- **Use one TGW with many VPCs** instead of a VPN per VPC (a connection per VPC multiplies hourly fees).
- **Data transfer out** is the bigger cost on heavy flows; Direct Connect has lower per-GB data-out rates, so heavy steady traffic moves there.
- **Avoid hairpinning** traffic through on-prem to reach AWS services when an endpoint or direct path exists.
- **Accelerated VPN only where needed.**

### When NOT to use

- Very high, steady throughput (tens of Gbps) or strict latency/jitter needs: Direct Connect.
- A single remote user: use **AWS Client VPN** or SSM Session Manager rather than a site tunnel.
- Pure service exposure to a partner: PrivateLink may be simpler.
- If you have overlapping address ranges and no NAT plan.
- If you cannot operate and monitor a device with BGP (use managed SD-WAN or a different design).

### Equivalents in other clouds

| AWS | Google Cloud | Azure |
|---|---|---|
| Site-to-Site VPN | Cloud VPN (HA VPN with two interfaces) | VPN Gateway |
| Virtual Private Gateway | Cloud VPN gateway | VPN Gateway |
| Customer gateway | Peer VPN gateway | Local network gateway |
| Direct Connect | Dedicated/Partner Interconnect | ExpressRoute |

### Anti-patterns

- Configuring only one tunnel and being surprised by maintenance.
- Static routing for complex or redundant setups.
- One customer gateway device, one ISP, in production.
- Sharing the same PSK and parameters everywhere, never rotated.
- Overlapping CIDRs between on-prem and VPCs without a plan.
- Accepting `0.0.0.0/0` from on-prem unintentionally.
- Using VPN for 10 Gbps bulk migrations.
- A "backup" VPN that has never been failover-tested.
- No alarms on `TunnelState`.

---

## 🌍 Real-world example

**Story: a manufacturer migrating its ERP (a big business system) to AWS over 18 months.** The plant network is `172.20.0.0/16`. The AWS VPCs use `10.0.0.0/8` slices. Data center has two routers and two ISPs.

```mermaid
flowchart TB
    DC["Plant data center<br/>172.20.0.0/16"]
    R1["Router A ISP 1"] --- DC
    R2["Router B ISP 2"] --- DC
    R1 ==> T1["VPN 1 to TGW<br/>2 tunnels"]
    R2 ==> T2["VPN 2 to TGW<br/>2 tunnels"]
    T1 --> TGW["Transit Gateway"]
    T2 --> TGW
    TGW --> P["Prod VPC"]
    TGW --> S["Shared VPC"]
```

Reasoning and numbers:

- Starting traffic: 300 Mbps average, 600 Mbps peak. One tunnel (1.25 Gbps) is enough; the second VPN is for resilience, not capacity.
- Cost: two VPN connections plus two TGW attachments. VPN hourly about 73 dollars a month, plus TGW attachment fees and about 6 TB a month of outbound data. Cheap compared to ordering a physical link during the first months.
- BGP with AS-path prepending makes Router A primary. A failover test (unplugging ISP 1 on a Saturday) shows reroute in about 30 seconds, which matches the BGP hold timer; they tune keepalive and hold to speed it up.
- Month 10: nightly database replication reaches 3 TB and TCP flows hit the single-flow cap; backups slow down. They order Direct Connect (a 2-3 month lead), keep the VPNs as backup, and AWS prefers the Direct Connect path automatically.
- Alarm on `TunnelState` caught a PSK mismatch after a router replacement within minutes.

---

## 🧹 Clean up

A VPN connection bills every hour it exists, even with tunnels down.

```bash
# 1. Delete the VPN connection (takes a few minutes)
aws ec2 delete-vpn-connection --vpn-connection-id vpn-0123456789abcdef0

# 2. Turn off route propagation and detach/delete the virtual private gateway
aws ec2 disable-vgw-route-propagation --route-table-id rtb-0aaa1111bbb22222c --gateway-id vgw-0123456789abcdef0
aws ec2 detach-vpn-gateway --vpn-gateway-id vgw-0123456789abcdef0 --vpc-id vpc-0aaa1111bbb22222c
aws ec2 delete-vpn-gateway --vpn-gateway-id vgw-0123456789abcdef0

# 3. Delete the customer gateway (free, but tidy)
aws ec2 delete-customer-gateway --customer-gateway-id cgw-0123456789abcdef0
```

Wait until the VPN connection reaches `deleted` before detaching the VGW. If you used a Transit Gateway, also delete the attachment (see [029-transit-gateway](../029-transit-gateway/README.md)).

---

## ⚠️ Common mistakes

- Configuring only one of the two tunnels.
- Blocking UDP 500, UDP 4500 or ESP on the on-prem firewall.
- Using static routing where BGP is possible.
- Forgetting to enable route propagation or add routes in the VPC route tables.
- Forgetting security groups for on-prem CIDRs.
- Overlapping on-prem and VPC CIDRs.
- Not clamping MSS (slow or stalled transfers with big packets).
- Expecting more than ~1.25 Gbps for a single flow.
- No monitoring or alarms for tunnel state.
- Leaving a test VPN running.

---

## ✅ Check yourself

**Beginner**

1. Why does each VPN connection have two tunnels?
2. What is a customer gateway: the device or the AWS resource?
3. What ports and protocols must your firewall allow for IPsec to AWS?

<details><summary>Answers</summary>

1. Redundancy. The two tunnels end on different AWS endpoints in different AZs, and AWS takes one down during maintenance, so you need both configured.
2. The customer gateway is the AWS resource describing your device (public IP and ASN). The real device is the customer gateway device.
3. UDP 500 (IKE), UDP 4500 (NAT traversal) and ESP (IP protocol 50) between your device and the AWS tunnel IPs.

</details>

**Architect**

4. You need 4 Gbps of throughput from on-prem to many VPCs over VPN. What do you design?
5. Design a hybrid link with VPN as backup to Direct Connect. How does traffic prefer the primary?

<details><summary>Answers</summary>

4. A Transit Gateway with several VPN connections (each with two tunnels) and ECMP enabled, terminating on a device capable of ECMP, with many parallel flows (each flow is limited to one tunnel's 1.25 Gbps). Or move to Direct Connect if steady. Consider Accelerated VPN for jitter.
5. Attach both a Direct Connect gateway (transit VIF) and a VPN to the same TGW and advertise the same prefixes. AWS prefers the Direct Connect path over VPN for equal prefixes. Make sure the on-prem side prefers Direct Connect (local preference or AS-path), and test failover regularly.

</details>

---

## 🎤 Interview questions

<details><summary>1. Walk through how a Site-to-Site VPN is built.</summary>

Create a customer gateway (device public IP and ASN), a VGW or TGW, then a VPN connection. AWS creates two tunnels with keys. Configure your device with IKE and IPsec parameters, bring both tunnels up, exchange routes with BGP (or static), enable route propagation, and allow traffic in security groups.

</details>

<details><summary>2. VGW or Transit Gateway for terminating a VPN?</summary>

VGW for a single VPC and simplicity. TGW for many VPCs, centralized routing, ECMP for more bandwidth, Accelerated VPN and Direct Connect integration. TGW adds attachment and data charges.

</details>

<details><summary>3. Why prefer BGP over static routing?</summary>

BGP automatically exchanges routes and withdraws them when a tunnel fails, giving automatic failover and easier growth. Static routes can blackhole traffic into a dead tunnel and need manual edits.

</details>

<details><summary>4. How can you exceed the 1.25 Gbps per tunnel limit?</summary>

Use a Transit Gateway with ECMP over multiple VPN connections to spread flows across tunnels. Single flows stay limited. For very heavy transfers use Direct Connect.

</details>

<details><summary>5. A tunnel keeps going down every few hours. What do you check?</summary>

Rekey parameter mismatches (lifetimes, DH groups), DPD settings, NAT or firewall timeouts, IKE version differences, and the VPN tunnel logs for the negotiation errors. Also check whether AWS endpoint maintenance coincides and whether the second tunnel carries traffic.

</details>

<details><summary>6. How do you keep hybrid traffic encrypted over Direct Connect?</summary>

Run IPsec VPN (Private IP VPN) over a transit VIF through a Transit Gateway, or use MACsec on supported dedicated connections.

</details>

---

## 📚 Official docs

- [What is AWS Site-to-Site VPN?](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)
- [How Site-to-Site VPN works](https://docs.aws.amazon.com/vpn/latest/s2svpn/how_it_works.html)
- [Site-to-Site VPN quotas](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html)
- [Site-to-Site VPN pricing](https://aws.amazon.com/vpn/pricing/)
- [aws ec2 create-vpn-connection](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpn-connection.html)

---

## 🔗 Related topics

- Previous: [030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md)
- Next: [032-direct-connect](../032-direct-connect/README.md)
- Related: [029-transit-gateway](../029-transit-gateway/README.md)
- Related: [022-subnets-route-tables-and-gateways](../022-subnets-route-tables-and-gateways/README.md)
- Related: [023-security-groups-and-nacls](../023-security-groups-and-nacls/README.md)
- Related: [090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md)
