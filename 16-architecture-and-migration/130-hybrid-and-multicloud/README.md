# 130. Hybrid and Multicloud

> Hybrid means running some workloads in your own data center and some on AWS, connected together. Multicloud means using more than one cloud provider. Learn the AWS tools and when each approach is wise.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (reading and offline CLI help only; the optional lab uses free-tier-friendly pieces) (delete at the end)

## 🧠 In plain English (real-world analogy)

Think of a restaurant chain. The head chef has a **home kitchen** (your data center) that has been running for 20 years. It works, the equipment is paid for, and the regulars love it. Now the chain wants to open a **rented food court stall** (AWS) because it can open a new counter in a day, scale up for the holiday rush, and pay only for what it uses.

- **Hybrid** = the chef keeps the home kitchen AND uses the food court stall, with a delivery van running between them every minute. Some dishes are cooked at home, some at the stall, and the menu looks like one menu to the customer.
- **Multicloud** = the chef rents stalls in TWO different food courts (AWS and, say, another provider) and splits work between them.

| Analogy piece | Real thing |
|---|---|
| Home kitchen | Your on-premises data center |
| Food court stall | An AWS Region |
| Delivery van | VPN or Direct Connect network link |
| A mini stall installed INSIDE your kitchen | AWS Outposts (AWS hardware in your building) |
| One menu for customers | A consistent API, identity and monitoring |
| Second food court | A second cloud provider |

**Where the analogy breaks:** a van has no outage or latency limits, but a network link does. Light in fibre travels about 200 km per millisecond, so a 1,500 km link costs you at least roughly 15 ms round trip, before any equipment delay. Distance is the physics you cannot buy your way out of.

## 🤔 Why does this exist?

- **Not everything can move on day one.** Big migrations take years. During that time you MUST run both worlds.
- **Latency.** A factory robot needs an answer in 5 ms. A Region 800 km away cannot give that. You need compute close to the machine.
- **Data residency and regulation.** Some laws say patient or bank data must stay in a country or even a building.
- **Sunk cost.** A mainframe or a big Oracle estate may be cheaper to keep running than to rewrite.
- **Avoiding a single vendor.** Some firms want a second cloud for negotiating power or risk reasons (we will see this is often overrated).

## ⚡ In one minute

- **Hybrid** = on-premises plus AWS, joined by private networking, ideally managed in a similar way.
- **Multicloud** = two or more public clouds. It is much harder than hybrid and doubles your skills needs.
- AWS offers a **spectrum**: network links (VPN, Direct Connect), **extend AWS to you** (Outposts, Local Zones, Wavelength), **bring AWS tools to existing servers** (Systems Manager, ECS Anywhere, EKS Hybrid Nodes, IAM Roles Anywhere), and **storage bridges** (Storage Gateway, DataSync).
- Always decide using: latency, data rules, cost of change, and team skill. Not fashion.
- Most "multicloud strategies" in real firms are really "multi-vendor SaaS plus one main cloud". That is fine.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| On-premises (on-prem) | Servers in your own building or rented rack |
| Hybrid cloud | On-prem plus public cloud working as one system |
| Multicloud | Using more than one public cloud provider |
| Site-to-Site VPN | Encrypted tunnel over the public internet |
| Direct Connect (DX) | A private physical line from your site to AWS |
| Outposts | AWS-owned racks/servers installed in your site, run by AWS |
| Local Zone | A small AWS extension placed in a big city, near users |
| Wavelength | AWS compute inside 5G telecom networks |
| Edge | Compute placed near users or machines, away from a Region |
| Data gravity | Big data is hard to move, so compute is pulled to it |
| Egress | Data leaving a cloud. Usually the paid direction |
| Lock-in | The cost and pain of leaving a provider |
| Control plane | The brain that creates and manages resources (APIs) |
| Data plane | The part that does the real work (runs your code, moves bytes) |

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

Hybrid needs three things to work. If any is missing, it feels broken.

1. **A network path.** Your data center and your VPC (Virtual Private Cloud, your private network in AWS) must be able to talk. Two choices:
   - **Site-to-Site VPN**: an encrypted tunnel across the internet. Quick to set up (minutes to hours). Each VPN connection has two tunnels for redundancy, and AWS documents a per-tunnel throughput of up to about 1.25 Gbps. Latency varies because the internet varies.
   - **AWS Direct Connect**: a dedicated fibre line to an AWS colocation site. Predictable latency and bandwidth (1, 10, 100 Gbps ports, and others via partners). Takes weeks to order. It is NOT encrypted by default, so you add MACsec or run a VPN on top if you need encryption.
2. **One identity and one set of rules.** Users and machines should not need new passwords everywhere. AWS IAM Identity Center can connect to your corporate directory (for example Microsoft Active Directory), and **IAM Roles Anywhere** lets a server outside AWS get temporary AWS credentials using a certificate instead of a long-lived key.
3. **Names (DNS) that work both ways.** Route 53 Resolver endpoints let on-prem servers look up AWS private names and the other way round.

### Diagram

```mermaid
flowchart LR
  subgraph OnPrem[Your data center]
    A[Legacy app and database]
    B[Corporate directory]
  end
  subgraph AWS[AWS Region us-east-1]
    C[VPC]
    D[New web tier]
    E[S3 backups]
  end
  A -- Direct Connect or VPN --> C
  B -- SSO and Roles Anywhere --> C
  D --> E
  C --> D
```

### The AWS hybrid toolbox in one table

| Need | AWS tool | In one line |
|---|---|---|
| Connect networks | Site-to-Site VPN, Direct Connect, Transit Gateway | The roads |
| Run AWS services inside your building | AWS Outposts | AWS hardware, AWS-managed, in your site |
| Run AWS near a big city | Local Zones | Small AWS site for low latency |
| Run AWS inside 5G networks | Wavelength Zones | For mobile edge apps |
| Manage your own servers like EC2 | Systems Manager hybrid activations | Patch and run commands on on-prem servers |
| Run containers on your own servers | ECS Anywhere | ECS control plane, your hardware |
| Kubernetes on your own hardware | EKS Hybrid Nodes (and EKS Anywhere) | EKS control plane in AWS, nodes at your site |
| Credentials for outside workloads | IAM Roles Anywhere | Certificate becomes temporary credentials |
| File and block storage bridge | Storage Gateway | On-prem apps talk NFS/SMB/iSCSI, data lands in S3 |
| Bulk data movement | DataSync, Transfer Family | Move data on a schedule |
| Backups to cloud | AWS Backup, S3 | Off-site copy |

Check each service's page before relying on it: AWS closes some older services to new customers (for example some Snow family devices), and product names change.

### First hands-on (free): look around, no resources created

Cost: **$0**. Region: **us-east-1** in examples. We only READ help and list what exists.

**Console steps**
1. Sign in to the console, open **VPC**, then **Site-to-Site VPN connections**. Note the page asks for a Customer Gateway (a record of your side's device and public IP).
2. Open **Direct Connect** and look at the "Locations" list to see where ports exist.
3. Open **Systems Manager > Hybrid activations** and read the form. Do not create one.

**CLI (offline help only, no account calls)**

```bash
aws ec2 create-customer-gateway help | head -40
aws ec2 create-vpn-connection help | head -40
aws ssm create-activation help | head -40
aws rolesanywhere help | head -20
```

✅ You should see usage text with options such as `--type ipsec.1` for the VPN, and `--iam-role` for the SSM activation.

**What just happened?** You learned the three building blocks without paying: a record of your side of the link (customer gateway), the tunnel itself (VPN connection), and a way to enroll outside machines into AWS management (activation).

## 🟡 Level 2 - Practitioner: using it for real

### How the pieces actually work

**Site-to-Site VPN.** AWS gives you a **virtual private gateway (VGW)** or attaches to a **Transit Gateway**. You tell AWS about your device (customer gateway). AWS creates two IPsec tunnels in different AZs. Routing is either static (you list prefixes) or dynamic with **BGP** (Border Gateway Protocol, how routers advertise "I can reach these addresses"). Dynamic is the sane choice: failover is automatic.

**Direct Connect.** You get a port in a DX location, then create **virtual interfaces (VIFs)**:
- **Private VIF** to reach a VPC (through a VGW or Direct Connect Gateway).
- **Transit VIF** to reach a Transit Gateway (many VPCs, many Regions).
- **Public VIF** to reach public AWS endpoints such as S3 over the private line.
A single DX line is a single point of failure. AWS publishes resiliency models: "maximum resiliency" uses two separate locations with two connections each. A cheap, common pattern is DX as primary and VPN as backup.

**Outposts.** AWS installs racks (or smaller 1U/2U servers) in your site. You pick the capacity, AWS delivers, installs and monitors it. It is an extension of a parent Region, so the **control plane stays in the Region**. If the link to the Region dies, running instances keep going but you cannot launch new things through the API reliably. Services offered on Outposts include EC2, EBS, S3 on Outposts, ECS, EKS, RDS and others, but the list differs from the full Region, so check the docs.

**Systems Manager hybrid.** You create an **activation** that returns a code and ID. You install the SSM Agent on the server and register it with that code. It appears as a "managed node" with an `mi-` prefix ID instead of `i-`. Now you can patch it, run commands, and open sessions without opening inbound ports.

**IAM Roles Anywhere.** Your private CA (certificate authority) signs certificates for your workloads. You create a **trust anchor** (your CA), a **profile** (which roles may be assumed) and a role trusting `rolesanywhere.amazonaws.com`. The workload signs requests with its certificate and receives short-lived credentials. This replaces long-lived access keys on servers.

### Mini scenario 1: enroll an on-prem server into Systems Manager

```bash
# Create the IAM role the on-prem server will assume (trust: ssm.amazonaws.com)
aws iam create-role --role-name OnPremSSMRole \
  --assume-role-policy-document file://ssm-trust.json
aws iam attach-role-policy --role-name OnPremSSMRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

# Create the activation (valid for a limited time, limited registrations)
aws ssm create-activation \
  --default-instance-name onprem-web-01 \
  --iam-role OnPremSSMRole \
  --registration-limit 5 \
  --region us-east-1
```

✅ You should see JSON with `ActivationId` and `ActivationCode`. On the server you install the SSM Agent and register it with those two values. Afterwards:

```bash
aws ssm describe-instance-information --region us-east-1
```

shows an entry whose InstanceId starts with `mi-`.

Common error: `An error occurred (ValidationException) ... iam-role not valid`. Fix: the role must trust `ssm.amazonaws.com` and exist before the call. Another: the agent registers but shows "ConnectionLost". Fix: the server cannot reach the SSM endpoints (outbound HTTPS 443). Check proxy and DNS.

### Mini scenario 2: low-latency factory floor

A factory needs sub-10 ms decisions from a vision model. A Region is 25 ms away. Options:
1. Outposts rack in the factory: full EC2/EKS, AWS operates it. Costly but simple operations.
2. Small edge servers with ECS Anywhere or EKS Hybrid Nodes: cheaper, you maintain hardware.
3. Local Zone, if one is within a few ms of the factory.

Pick by distance first, then budget. The factory still sends training data and logs up to the Region.

### Mini scenario 3: DNS across both worlds

On-prem servers must resolve `db.internal.example.aws`. Create a Route 53 Resolver **inbound endpoint** (on-prem asks AWS) and an **outbound endpoint** with forwarding rules (AWS asks on-prem for `corp.example.com`). Forgetting this is the number one "hybrid works but names do not" bug.

### Pricing model basics

| You pay for | Notes |
|---|---|
| VPN | Per connection-hour plus data transfer out |
| Direct Connect | Port-hours plus data transfer out (lower per-GB than internet), plus colocation and carrier fees outside AWS |
| Outposts | Committed term (typically years) for the hardware capacity, AWS includes install and service |
| Transit Gateway | Per attachment-hour plus per GB processed |
| Systems Manager | Core features are free for EC2; on-prem managed nodes use the "advanced-instances tier" (billed per node-hour) for some features. Check the pricing page |
| Data moving into AWS | Usually free; moving OUT is the charge |

Levers: right-size the link, use Direct Connect for heavy steady traffic, keep chatty traffic inside one side, and compress or batch.

### Monitoring and troubleshooting

- CloudWatch metrics for VPN: `TunnelState`, `TunnelDataIn`, `TunnelDataOut`. Alarm when `TunnelState` drops to 0.
- Direct Connect: `ConnectionState`, `ConnectionBpsEgress`, and BGP state on your router.
- Symptoms and fixes:

| Symptom | Likely cause | Fix |
|---|---|---|
| One VPN tunnel always down | Normal if only one tunnel is configured on your device | Configure both tunnels |
| Ping works, app times out | MTU mismatch (VPN effective MTU is lower than 1500) | Lower MTU/enable MSS clamping |
| Route not learned | BGP not established or prefix not allowed | Check ASN, VGW route propagation in route tables |
| On-prem cannot reach S3 privately | Using internet path | Use public VIF, or an interface VPC endpoint over DX |
| Overlapping IPs | Both sides use 10.0.0.0/16 | Plan CIDRs early. Fixing later is painful |

## 🔴 Level 3 - Architect: designing with it

### Design patterns

1. **Hub-and-spoke with Transit Gateway.** One Transit Gateway attaches DX (Transit VIF), VPNs, and many VPCs. On-prem sees all of AWS through one door. See the Transit Gateway topic.
2. **DX primary, VPN backup.** Same BGP prefixes, AWS prefers the DX path. Cheap resilience.
3. **Extend, then shrink.** Keep the data center for the legacy core, build new services in AWS, strangle the old over time.
4. **Cloud as backup site.** Pilot light DR: copies of data in AWS, small compute ready to scale (see the high availability topic).
5. **Data residency island.** Regulated data stays on Outposts or in a country Region, non-sensitive services run elsewhere.
6. **Edge and Region split.** Decide locally, learn centrally.

### Trade-off table: hybrid options

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Site-to-Site VPN only | Fast, cheap, encrypted | Variable latency, internet dependence | Starting out, backups, low traffic |
| Direct Connect | Stable latency, lower egress per GB | Weeks to provision, extra cost, not encrypted by default | Steady heavy traffic, strict latency |
| Outposts | Real AWS APIs on-site, low latency | Expensive, term commitment, needs good link to Region | Data cannot leave site AND you want AWS services |
| Local Zones | No hardware to manage | Only in certain cities, subset of services | Latency to a metro area |
| ECS/EKS Anywhere or Hybrid Nodes | Reuse your hardware | You run hardware and some ops | Existing servers, containers |
| Storage Gateway | Easy on-prem to S3 bridge | Needs local cache sizing | File shares, tape replacement, backup |
| Stay fully on-prem | No change risk | No elasticity | Stable, small, regulated, cheap enough |

### Multicloud: honest architecture

Reasons that hold up:
- **Acquired company** already runs on another cloud (accidental multicloud).
- **A specific service** is truly best elsewhere (for example a data platform or a SaaS tied to one cloud).
- **Regulator demands** an exit plan or concentration-risk control. Note regulators often want a tested EXIT PLAN, not active-active on two clouds.
- **Customer demands** that your product runs in their cloud.

Reasons that are weak:
- "Avoid lock-in." Running on the lowest common denominator costs more than the lock-in you avoid. Lock-in also exists through your skills, data and code.
- "Higher availability." A well-built multi-AZ or multi-Region AWS design is usually more reliable than two clouds stitched together, because the glue becomes your new single point of failure.

If you do it, minimise the surface:
- Containers and Kubernetes, open source databases and message systems for portable pieces.
- Terraform or OpenTofu for provisioning across clouds (see the Terraform topic).
- One identity provider (OIDC/SAML federation) and one observability stack (OpenTelemetry).
- Treat the network between clouds as expensive: egress fees apply, so keep chatty services in the same cloud.

### HA/DR and SLA thinking

- Your hybrid system is only as available as its **weakest link** multiplied together. A 99.99% app that depends on a single 99.9% network link is a 99.9% app. Build redundant links in separate paths.
- Outposts and Local Zones have their own SLAs and rules; read them. Outposts needs a resilient link to its parent Region.
- Test failover: unplug the link on purpose in a game day.

### Security and IAM

- Prefer **Roles Anywhere** or SSM-issued credentials over long-lived keys on servers.
- Encrypt the line: IPsec VPN over DX, or MACsec on supported ports.
- Use security groups and NACLs on the AWS side, firewall rules on the on-prem side; log both (VPC Flow Logs).
- Least privilege: a role for "on-prem backup agent" should only write one bucket.
- Federate people through IAM Identity Center to your directory; do not create duplicate users.

### Networking details to plan first

- **CIDR plan** across all sites and clouds with no overlap. Keep a spreadsheet or IPAM (VPC IP Address Manager can help).
- **Route limits**: VGW and Transit Gateway have documented limits on advertised prefixes over BGP; summarise routes.
- **MTU** and **jumbo frames** differ across links.
- **DNS** both ways (Resolver endpoints).

### Cost levers

- Move compute NEXT TO the data rather than data to compute.
- Use DX for steady big flows; compare per-GB cost against internet egress using the pricing calculator.
- Avoid chatty cross-link calls (a loop of 1,000 small calls at 25 ms each is 25 seconds).
- Right-size Outposts: commit only to the capacity you will actually fill.

### Quotas and limits (check Service Quotas for current numbers)

VPN connections per Region, VIFs per DX connection, routes per route table, Transit Gateway attachments and routes. All are adjustable or fixed per the docs. Check before designing.

### When NOT to use hybrid or multicloud

- A small team with a small workload. Complexity will eat you.
- When you only want "a copy somewhere": use backups to S3 instead.
- When latency does not matter and rules allow a Region. Just move.

### Alternatives and equivalents

| AWS | GCP | Azure |
|---|---|---|
| Site-to-Site VPN | Cloud VPN | VPN Gateway |
| Direct Connect | Cloud Interconnect | ExpressRoute |
| Outposts | Google Distributed Cloud | Azure Stack Hub / Azure Local |
| EKS Hybrid Nodes / EKS Anywhere | GKE Enterprise (formerly Anthos) | Azure Arc-enabled Kubernetes |
| Systems Manager hybrid | (OS Config, Ops agent) | Azure Arc servers |
| Storage Gateway | (Storage Transfer, third party) | Azure File Sync / StorSimple successors |
| Local Zones | Distributed edge / metro Regions | Edge Zones |

### Anti-patterns

- Two clouds for "availability" but one shared database in one of them.
- Long-lived access keys copied onto on-prem servers.
- Single Direct Connect line, no backup, called "highly available".
- Overlapping IP ranges discovered at go-live.
- Buying Outposts when a Region 20 ms away would have been fine.
- Letting "temporary" hybrid last ten years with no exit date.

## 🌍 Real-world example

**Story:** A regional bank has 400 servers in two data centers and a rule that customer account records stay in the country. AWS has a Region in that country.

- Year 1: Two 10 Gbps Direct Connect links in two different locations (one per data center) plus a VPN backup, all ending on one Transit Gateway. Cost target: network about 3% of the project.
- Move first: backups (Storage Gateway to S3 with Object Lock), dev/test environments (rehosted), and a new mobile API (built on EKS in the Region).
- Keep: the core banking mainframe (retain) and a fraud scoring box that needs 5 ms to a branch network (Outposts rack in the data center for later).
- Identity: IAM Identity Center connected to the bank's Active Directory. Batch servers on-prem get credentials with Roles Anywhere.
- Result after 18 months: 40% of workloads in AWS, DR drill time down from 3 days to 4 hours, and a written exit plan satisfies the regulator without running two clouds.

```mermaid
flowchart TB
  DC1[Data center 1] -- DX 10G --> TGW[Transit Gateway]
  DC2[Data center 2] -- DX 10G --> TGW
  DC1 -. VPN backup .-> TGW
  TGW --> V1[Prod VPC]
  TGW --> V2[Dev and test VPC]
  TGW --> V3[Shared services VPC]
  V1 --> S3[S3 with Object Lock]
```

Reasoning: DX in two sites removes a single point of failure, VPN covers a double failure cheaply, and Transit Gateway keeps routing simple as VPC count grows.

## 🧹 Clean up

If you created a lab activation or role:

```bash
aws ssm list-activations --region us-east-1
aws ssm delete-activation --activation-id <ACTIVATION_ID> --region us-east-1
aws iam detach-role-policy --role-name OnPremSSMRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name OnPremSSMRole
```

If you ever created a VPN connection or Direct Connect resources, delete them in the console (VPN connections bill per hour). The help-only steps in Level 1 cost nothing.

## ⚠️ Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Overlapping CIDRs | Cannot route | Plan an address scheme first |
| One link only | Outage = total loss | Two links, two paths |
| Assuming DX is encrypted | Data exposed on the line | MACsec or IPsec over DX |
| Forgetting DNS | Names do not resolve | Resolver endpoints |
| Ignoring egress charges | Surprise bill | Model data flows before building |
| Multicloud without a reason | Double the skills and tools | Write the business case first |
| Outposts with weak Region link | New launches fail | Resilient, monitored link |

## ✅ Check yourself

**Beginner**
1. What is the difference between hybrid and multicloud?
2. Name two ways to connect a data center to a VPC.
3. What does IAM Roles Anywhere replace?

**Architect**
4. A 99.99% app uses one Direct Connect line that is 99.9%. What is the real availability and how do you fix it?
5. A CEO says "go multicloud to avoid lock-in". What questions do you ask?

<details>
<summary>Answers</summary>

1. Hybrid = on-prem plus a cloud. Multicloud = two or more public clouds.
2. Site-to-Site VPN and Direct Connect.
3. Long-lived access keys stored on servers outside AWS.
4. About 99.9% (weakest link). Add a second DX in a different location and a VPN backup; test failover.
5. What specific risk? What is the exit cost vs the cost of lowest-common-denominator design? Do we have skills? Is an exit plan enough? Where is the data and what would egress cost?
</details>

## 🎤 Interview questions

<details>
<summary>1. When would you choose Outposts over a Region?</summary>
When data must stay on site or latency to local machines is under what a Region can deliver, and you want the same AWS APIs. Accept cost and the dependency on the Region link.
</details>

<details>
<summary>2. Direct Connect vs VPN?</summary>
VPN is fast to set up and encrypted over the internet but variable. Direct Connect is private with predictable performance, takes longer, costs more up front, and needs extra steps to encrypt. Often use both.
</details>

<details>
<summary>3. How do you give an on-prem server AWS access safely?</summary>
Roles Anywhere with a certificate from your private CA, or an SSM hybrid activation for management. Short-lived credentials, least-privilege role.
</details>

<details>
<summary>4. Why is multicloud often a bad idea?</summary>
Duplicate skills and tooling, lowest-common-denominator services, egress costs, and a new glue layer that can fail. Justify it only with real needs.
</details>

<details>
<summary>5. What is data gravity?</summary>
Large datasets attract applications to them because moving data is slow and costly. Put compute where the data is.
</details>

## 📚 Official docs

- AWS hybrid cloud overview: https://aws.amazon.com/hybrid-cloud/
- AWS Direct Connect: https://docs.aws.amazon.com/directconnect/
- Site-to-Site VPN: https://docs.aws.amazon.com/vpn/latest/s2svpn/
- AWS Outposts: https://docs.aws.amazon.com/outposts/
- IAM Roles Anywhere: https://docs.aws.amazon.com/rolesanywhere/
- Systems Manager hybrid activations: https://docs.aws.amazon.com/systems-manager/

## 🔗 Related topics

- Previous: [129. High availability and multi-region](../129-high-availability-and-multi-region/README.md)
- Next: [131. Migration strategies](../131-migration-strategies/README.md)
- Related: [Site-to-Site VPN](../../03-networking-vpc/031-site-to-site-vpn/README.md), [Direct Connect](../../03-networking-vpc/032-direct-connect/README.md), [Transit Gateway](../../03-networking-vpc/029-transit-gateway/README.md), [Identity Center](../../02-iam-and-identity/017-identity-center-sso/README.md)
