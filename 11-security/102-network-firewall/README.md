# 102. AWS Network Firewall

> Network Firewall is a managed firewall that inspects traffic going in, out and between your VPCs, so you can filter by IP, port, domain name and attack signature. It sits in your network path.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** NOT free. Billed per firewall endpoint per hour plus per GB processed. Roughly $0.40 per hour per endpoint in many Regions (about $9-10 per day), so delete it the same day (check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Imagine **a toll gate with a security checkpoint** at the entrance of your company campus.

- Security groups (the badge readers on each building's door) only look at the badge: "Is this IP and port allowed?".
- **Network Firewall is the checkpoint at the campus gate.** It looks inside the van: "You say you are going to `payments.example.com`, but the paperwork shows a banned destination. Stop." It can also read the cargo for known attack signatures.

| Campus | AWS |
|---|---|
| Checkpoint building | **Firewall endpoint** (a managed appliance in your subnet) |
| Gate's instruction manual | **Firewall policy** |
| Individual checks | **Rule groups** |
| "Always let these trucks through" | **Pass** rules |
| "Turn this van away" | **Drop** rules |
| Camera footage of who passed | **Flow logs / alert logs** |
| Road layout forcing traffic through the gate | **Route tables** |

> 💡 **Where the analogy breaks:** the gate only checks vehicles that actually drive through it. Traffic must be **routed** to the firewall endpoint using route tables. If you forget to change the routes, the firewall sees nothing and protects nothing.

---

## 🤔 Why does this exist?

- **Security groups and NACLs are basic.** They match IPs and ports; they cannot say "allow `*.github.com` but nothing else" or detect a malware signature.
- **Outbound control (egress filtering).** If a server is compromised, you want to stop it calling home to a command-and-control server.
- **Compliance** often demands a central inspection point and logging of all traffic leaving the network.
- **Central, consistent policy** across many VPCs instead of per-instance host firewalls.
- **Managed scale:** before this, you ran firewall appliances on EC2 (patching, scaling, HA). Network Firewall scales automatically.

---

## ⚡ In one minute

- **AWS Network Firewall = managed, stateful network firewall and intrusion prevention (IPS)** for VPCs.
- You deploy **firewall endpoints** in dedicated **firewall subnets**, one per Availability Zone, and **route traffic through them**.
- Policy = **firewall policy** containing **stateless** and **stateful rule groups**.
- Stateful rules are **Suricata-compatible**, an open-source IDS/IPS format, so you can write signature rules.
- **Domain allow and deny lists** (HTTP Host header and TLS SNI) make egress filtering easy.
- **AWS managed rule groups** give threat-intelligence and malware domain lists out of the box.
- Optional **TLS inspection** decrypts, inspects and re-encrypts traffic (needs certificates in ACM).
- **Costs real money all day long** (hourly endpoint fee + per GB). Plan for it.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Firewall** | The Network Firewall resource: lives in one VPC, has a policy and one endpoint per AZ |
| **Firewall endpoint** | The managed network interface in a subnet where traffic is inspected (built on Gateway Load Balancer technology) |
| **Firewall subnet** | A small subnet used only for firewall endpoints |
| **Firewall policy** | The master configuration: which rule groups apply, default actions |
| **Rule group** | A named set of rules. Stateless or stateful |
| **Stateless rule** | Looks at each packet alone, with no memory (like NACLs) |
| **Stateful rule** | Tracks a connection, so return traffic is understood automatically (like security groups) |
| **5-tuple** | Source IP, source port, destination IP, destination port, protocol |
| **Suricata** | Open-source network threat detection engine whose rule language Network Firewall supports |
| **Rule capacity** | A fixed budget you declare when creating a rule group (cannot change later) |
| **Strict order vs action order** | How stateful rules are evaluated: in order you set, or by action type (pass, drop, alert) |
| **Default action** | What happens to traffic matching no rule |
| **SNI** (Server Name Indication) | The hostname a client sends in the TLS handshake, visible without decrypting |
| **Egress / ingress** | Traffic leaving / entering your network |
| **IPS** (Intrusion Prevention System) | A system that blocks traffic matching attack signatures |

---

## 🟢 Level 1 - Beginner: the basics

### How traffic reaches the firewall (the key concept)

The firewall only works when the **route tables send traffic through it**. A typical **inspection VPC pattern for a single VPC** (the "distributed" model):

```mermaid
flowchart TB
    I["Internet"] --> IGW["Internet Gateway"]
    IGW --> FW["Firewall subnet<br/>Network Firewall endpoint"]
    FW --> NAT["Public subnet<br/>NAT Gateway / ALB"]
    NAT --> APP["Private subnet<br/>your servers"]
```

Each AZ has its own firewall subnet and endpoint, and **route tables are arranged so**:

| Route table | Route | Why |
|---|---|---|
| **Internet gateway edge route table** | Destination = public subnet CIDR, target = firewall endpoint | Incoming traffic goes to the firewall first |
| **Public subnet route table** | `0.0.0.0/0` goes to the firewall endpoint (not the IGW) | Outgoing traffic is inspected |
| **Firewall subnet route table** | `0.0.0.0/0` goes to the IGW | After inspection, traffic leaves |
| **Private subnet route table** | `0.0.0.0/0` goes to the NAT gateway | Unchanged |

If you only remember one thing: **no route to the endpoint = no inspection**. Also **keep traffic symmetric**: the reply must return through the same AZ's endpoint, or stateful rules drop it.

See [Subnets, Route Tables and Gateways](../../03-networking-vpc/022-subnets-route-tables-and-gateways/README.md) and [NAT Gateway](../../03-networking-vpc/024-nat-gateway/README.md).

### Stateless vs stateful (theory)

| | Stateless | Stateful |
|---|---|---|
| Memory of connections | No: each packet judged alone; you must also write the return rule | Yes: allow once, reply allowed |
| Match on | 5-tuple, TCP flags | 5-tuple, domain names, Suricata signatures, protocol detection |
| Actions | Pass, Drop, **Forward to stateful** engine | Pass, Drop, Alert, Reject |
| Speed | Very fast | Slightly more work |
| Use for | Quick coarse filters (drop a known IP range early) | Most real rules |

**Packet path:** a packet first meets the **stateless engine** (rules in priority order). If a rule says "forward to stateful" (or default action says so), it goes to the **stateful engine**. Most people set the stateless default to `Forward to stateful rule groups` and do everything in stateful rules.

### First hands-on: a domain allow-list for outbound traffic

**Cost:** about $0.40 per hour per endpoint plus data processing; running 1-2 hours costs under a dollar or two. **Delete everything after.** **Region:** us-east-1. This lab creates the firewall objects only; wiring route tables in a real VPC is described above (do it in a throwaway VPC; see [VPC](../../03-networking-vpc/021-vpc/README.md)).

**Console steps**
1. Open **VPC**, then **Network Firewall**, then **Firewall policies**, **Create firewall policy**. Name `my-policy`. For stateless default actions choose **Forward to stateful rule groups** (both for full packets and fragmented).
2. **Rule groups**, **Create rule group**: type **Stateful**, name `allow-domains`, capacity **100**, rule evaluation order **Strict** (this must match the policy's order), choose **Domain list**, action **Allowlist**, protocols HTTP and HTTPS, domains `.amazonaws.com` and `.github.com` (a leading dot means include subdomains).
3. Attach `allow-domains` to `my-policy`. In the policy, set stateful default action to **Drop established** (so anything not allowed is dropped) with alert logging.
4. **Firewalls**, **Create firewall**: name `my-firewall`, choose the VPC, choose the **firewall subnet** in each AZ, pick `my-policy`.
5. When state is **Ready**, update route tables as in the diagram.

**CLI** (ids are placeholders):
```bash
aws network-firewall create-rule-group \
  --rule-group-name allow-domains --type STATEFUL --capacity 100 \
  --rule-group '{"RulesSource":{"RulesSourceList":{"Targets":[".amazonaws.com",".github.com"],"TargetTypes":["HTTP_HOST","TLS_SNI"],"GeneratedRulesType":"ALLOWLIST"}},"StatefulRuleOptions":{"RuleOrder":"STRICT_ORDER"}}' \
  --region us-east-1

aws network-firewall create-firewall-policy \
  --firewall-policy-name my-policy \
  --firewall-policy '{"StatelessDefaultActions":["aws:forward_to_sfe"],"StatelessFragmentDefaultActions":["aws:forward_to_sfe"],"StatefulRuleGroupReferences":[{"ResourceArn":"arn:aws:network-firewall:us-east-1:123456789012:stateful-rulegroup/allow-domains"}],"StatefulDefaultActions":["aws:drop_established","aws:alert_established"],"StatefulEngineOptions":{"RuleOrder":"STRICT_ORDER"}}' \
  --region us-east-1

aws network-firewall create-firewall \
  --firewall-name my-firewall \
  --firewall-policy-arn arn:aws:network-firewall:us-east-1:123456789012:firewall-policy/my-policy \
  --vpc-id vpc-0abc1234def567890 \
  --subnet-mappings SubnetId=subnet-0aaa1111bbb22222c \
  --region us-east-1
```
Note: the policy uses strict ordering, so the rule group is created with `StatefulRuleOptions` set to `STRICT_ORDER` too, otherwise the call fails with an order mismatch. If unsure, use the console, which keeps them consistent.

✅ **You should see:** firewall status `READY`, one endpoint per subnet (`aws network-firewall describe-firewall --firewall-name my-firewall` shows `SyncStates` with endpoint ids like `vpce-0123456789abcdef0`). A test server behind it can reach `https://github.com` but `curl https://example.org` hangs and times out.

**What just happened?** The allow-list rule read the TLS **SNI** hostname (or HTTP Host header) of each connection and only let the allowed domains through. The default "drop established" action dropped everything else, and the alert action wrote a log line for each drop.

---

## 🟡 Level 2 - Practitioner: using it for real

### Rule group types in detail

| Type | Description | Example |
|---|---|---|
| **Stateless** | Priority-ordered 5-tuple rules | Drop UDP port 53 to unknown resolvers |
| **Stateful 5-tuple** | Standard connection rules | Allow TCP 443 to a partner IP range |
| **Stateful domain list** | Allow or deny names by HTTP Host or TLS SNI | Allow `.github.com`, deny everything else |
| **Stateful Suricata compatible** | Full signature language | Block a specific exploit pattern |
| **AWS managed** | Threat signatures and domain lists maintained by AWS (for example malware domains, botnet command-and-control, known threat intel) | Turn on for instant protection |

**Suricata rule example** (drop outgoing traffic to a bad hostname and alert):
```text
drop tls $HOME_NET any -> $EXTERNAL_NET any (tls.sni; content:"badsite.example"; endswith; msg:"Block bad SNI"; sid:1000001; rev:1;)
```
`$HOME_NET` is your VPC CIDR (set through rule variables in the rule group). Each rule needs a unique `sid`.

**Rule capacity** is a fixed number you choose when you create the group: roughly "how many rules and how complex". You **cannot change it later**, so plan with room (a 10-line rule group with a capacity of 30,000 is wasteful; but 100 that later needs 200 forces a new group). Each policy has limits on total stateful capacity; check quotas.

**Evaluation order (stateful):**
- **Action order (default):** pass rules first, then drop, then reject, then alert, regardless of position.
- **Strict order:** rules checked in the priority order you set, first match wins, and the policy's **default action** handles the rest. Strict order is the one most architects choose for allow-list designs (it is also required for the "drop established" default actions).

### Logging and monitoring

Two log types, delivered to **S3, CloudWatch Logs, or Data Firehose**:

| Log | Contains | Use |
|---|---|---|
| **Alert logs** | Traffic that matched a rule with an alert action (or the default alert) | Find blocked or suspicious traffic |
| **Flow logs** | Netflow-style record per flow that went through the stateful engine | Traffic analysis, capacity |

```bash
aws network-firewall update-logging-configuration \
  --firewall-name my-firewall \
  --logging-configuration '{"LogDestinationConfigs":[{"LogType":"ALERT","LogDestinationType":"CloudWatchLogs","LogDestination":{"logGroup":"/nfw/my-firewall/alert"}}]}' \
  --region us-east-1
```
Query with CloudWatch Logs Insights, for example blocked domains:
```text
fields @timestamp, event.alert.signature, event.tls.sni
| filter event.alert.action = "blocked"
| stats count() by event.tls.sni | sort count desc
```
CloudWatch metrics (namespace `AWS/NetworkFirewall`) include `DroppedPackets`, `PassedPackets`, `ReceivedPackets`, `ReceivedBytes` (with engine dimension). Alarm on a sudden jump in drops or a drop to zero traffic (a routing change may have bypassed it).

### Realistic scenarios

**Scenario 1: lock down egress for a payments VPC.** Private subnets go out through NAT, and the firewall allow-lists only the payment provider's domains, the OS patch repositories and your AWS service endpoints. Everything else is dropped and alerted. Result: a compromised host cannot reach a random command-and-control domain.

**Scenario 2: central inspection across many VPCs with Transit Gateway.** Create an **inspection VPC** with the firewall; attach it and all workload VPCs to a [Transit Gateway](../../03-networking-vpc/029-transit-gateway/README.md). Use two route tables: spoke VPCs send `0.0.0.0/0` to the inspection VPC attachment, and the inspection attachment returns traffic to the right spoke. Turn on **appliance mode** on the inspection VPC attachment so both directions of a flow use the same AZ. AWS also offers a Transit Gateway-attached firewall option that removes the need to manage the inspection VPC yourself in some designs; check the current documentation for availability.

**Scenario 3: block known-bad threats cheaply.** Add the AWS managed threat-signature and domain-list rule groups in **alert** mode first, review for a week, then switch to drop.

### TLS inspection

Most traffic is encrypted, so rules on payloads see nothing. **TLS inspection** lets the firewall act as a man-in-the-middle **for your own traffic**: it decrypts with a certificate you supply (from [ACM](../098-acm-certificates/README.md), a private CA that your clients trust), inspects with Suricata rules, then re-encrypts. Costs more processing, adds latency, and raises privacy and legal questions. Do not decrypt banking or health sites without legal review. Domain filtering via SNI does **not** need decryption.

### Integrations

| With | How |
|---|---|
| **VPC route tables** | Traffic steering (the key to everything) |
| **Transit Gateway** | Central inspection |
| **Firewall Manager** | Deploy and enforce firewall policies across accounts |
| **CloudWatch / S3 / Firehose** | Logs and metrics |
| **GuardDuty** | Different job: detection. Use findings to tune firewall rules ([GuardDuty and Security Hub](../100-guardduty-and-security-hub/README.md)) |
| **Route 53 Resolver DNS Firewall** | Filters DNS lookups. A complementary control; see below |
| **AWS RAM** | Share rule groups across accounts |

### Pricing model

- **Per firewall endpoint per hour** (one per AZ, so a 3-AZ firewall pays 3 endpoints).
- **Per GB of traffic processed** by the firewall.
- **Extra per-GB charge** for traffic going through **TLS inspection** and for some advanced features (for example secondary endpoints or managed-rule usage; check the pricing page).
- Standard **data transfer** between AZs and **NAT** charges still apply to the path.
- Rough monthly floor for one endpoint: hundreds of hours at the hourly rate (around $290 per month per endpoint in many Regions, before traffic charges; verify in the pricing page).

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Everything times out after enabling | Drop default with no allow rule, or asymmetric routing | Check alert logs; confirm both directions use the same endpoint |
| Firewall sees no traffic (metrics at zero) | Route tables not pointing to the endpoint | Re-check each route table, including the IGW edge route |
| One AZ works, another fails | Missing firewall subnet or routes in that AZ | Deploy an endpoint and routes in every AZ |
| Rule never matches HTTPS domain | Traffic uses TLS 1.3 with encrypted SNI (ECH), or non-standard port | Include the port in the rule; consider TLS inspection |
| "Rule capacity exceeded" | Group capacity too small | Create a new group with larger capacity (cannot resize) |
| Rule group and policy order mismatch | Created with different evaluation orders | Use the same order for both |
| Weird drops for return traffic | Asymmetric flow through different AZ endpoints | Enable appliance mode on TGW attachment; align AZ routing |

---

## 🔴 Level 3 - Architect: designing with it

### Deployment models

```mermaid
flowchart LR
    subgraph Distributed
        V1["VPC A + its own firewall"]
        V2["VPC B + its own firewall"]
    end
    subgraph Centralised
        S1["Spoke VPC A"] --> TGW["Transit Gateway"]
        S2["Spoke VPC B"] --> TGW
        TGW --> INS["Inspection VPC<br/>Network Firewall"]
        INS --> EG["Egress: NAT + IGW"]
    end
```

| Model | Pros | Cons | Choose when |
|---|---|---|---|
| **Distributed** (firewall per VPC) | Simple, no cross-VPC hops, independent policies | More endpoints = more hourly cost; policy sprawl | Few VPCs, different policy per VPC |
| **Centralised inspection VPC with Transit Gateway** | One place for policy and logs, fewer endpoints, good for many VPCs | Transit Gateway data charges, careful routing, blast radius | Many VPCs and accounts, landing zone designs |
| **Centralised egress only** | Cheaper: inspect only internet-bound traffic | East-west traffic is not inspected | Primary goal is egress filtering |
| **Combined (ingress via ALB + WAF, egress via Network Firewall)** | Right tool for each direction | More components | Typical production |
| **Third-party firewall appliances via Gateway Load Balancer** | Vendor features (Palo Alto, Fortinet, Check Point) | Licences, you operate and patch them | Existing vendor skills or advanced features |
| **Security groups + DNS Firewall only** | Cheap, simple | No signatures, no IPS, limited egress filtering | Low-risk or small workloads |

### Where Network Firewall fits among controls

| Control | Layer | Good at |
|---|---|---|
| **Security groups** | Instance level, stateful | Who can talk to this instance |
| **NACLs** | Subnet level, stateless | Coarse subnet boundaries and blocking IP ranges |
| **Network Firewall** | VPC traffic path | Egress domain filtering, IPS signatures, central policy |
| **WAF** ([WAF and Shield](../099-waf-and-shield/README.md)) | HTTP application layer | SQLi, XSS, bots, rate limits for web apps |
| **Route 53 Resolver DNS Firewall** | DNS lookups | Block malicious domains at DNS (cheap) |
| **VPC endpoints policies** ([PrivateLink and endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)) | AWS API access | Restrict which buckets or accounts can be reached |

Defence in depth: use them together. DNS Firewall is cheap and catches many problems, Network Firewall catches those that skip DNS (hard-coded IPs, non-DNS tunnels).

### Security and IAM

- **Separate duties:** a security account owns firewall policy and rule groups, shared to workload accounts through **AWS RAM** and **Firewall Manager**. Workload teams cannot edit them.
- IAM actions are in the `network-firewall:*` namespace. Restrict `UpdateFirewallPolicy`, `DeleteFirewall`, `UpdateRuleGroup`, `AssociateSubnets`. Use **firewall policy change protection**, **subnet change protection** and **delete protection** flags on production firewalls.
- Treat logs as sensitive (they reveal internal IPs and hostnames); encrypt with KMS ([KMS](../096-kms/README.md)). Network Firewall supports customer-managed KMS keys for its own configuration data.
- **Change management:** changes to rules apply within seconds to minutes; stage rules in alert mode, review, then enforce. Keep rule groups in Git and deploy by infrastructure as code (CloudFormation `AWS::NetworkFirewall::*`, Terraform `aws_networkfirewall_*`).

### HA, DR and SLA

- One endpoint per AZ; each AZ's firewall capacity scales automatically. Deploy in **every AZ you use**, and route each AZ's traffic to its **own** endpoint to avoid cross-AZ data charges and failures spreading.
- Cross-AZ design: if an AZ's endpoint fails, traffic in that AZ's subnet is affected; many designs add a route-health check and accept AZ-isolated failure since the workloads in that AZ also depend on it.
- It is a Regional service; for DR build the same stack in the DR Region from infrastructure as code. Rule groups can be shared or recreated.
- Network Firewall has a published SLA in the AWS SLA page (check the current commitment). Failure mode of the data plane is **fail closed** for traffic routed through it: if the endpoint is down, traffic stops. This is why monitoring and multi-AZ matter.

### Limits and quotas (verify in Service Quotas)

| Item | Note |
|---|---|
| Firewalls per account per Region | Small default (adjustable) |
| Stateful rule capacity per policy | Large default (tens of thousands); set per group at creation, immutable |
| Rule groups per policy | Limited count (stateful and stateless separate) |
| Throughput per endpoint | Scales automatically up to tens of Gbps (check docs for the current ceiling) |
| Endpoints (subnets) per firewall | One per AZ |
| Stateless rule group capacity | Separate quota |

### Cost levers

- **Fewer endpoints:** centralise inspection; use 2 AZs instead of 3 only if your availability requirements allow.
- **Inspect only what matters:** send internet egress through the firewall; do not pass east-west bulk data (backups, big data) through it unless needed. Route S3 and DynamoDB via **gateway endpoints**, which skip NAT and firewall charges.
- **Avoid double processing:** the firewall plus NAT plus Transit Gateway each charge per GB, so a centralised path can cost 3 data charges.
- Prefer **DNS Firewall** and **security groups** for simple needs.
- Use **TLS inspection** only on traffic classes that need it.
- Watch the AWS Cost Explorer with a filter on the Network Firewall usage types ([Cost Explorer and CUR](../../12-cost-management/104-cost-explorer-and-cur/README.md)).

### When NOT to use it

- Small workloads with simple needs where security groups, NACLs and DNS Firewall are enough.
- Web app protection (use [WAF](../099-waf-and-shield/README.md)).
- Very high throughput bulk transfers where the per-GB fee dominates and the risk is low.
- If your team cannot maintain rules and read logs, an unused firewall is expensive decoration.

### Alternatives and equivalents

| Cloud | Equivalent |
|---|---|
| **Google Cloud** | Cloud NGFW (Cloud Next Generation Firewall) with Cloud IPS, firewall policies, Secure Web Proxy |
| **Azure** | Azure Firewall (Standard/Premium with IDPS and TLS inspection) |
| **Neutral** | Palo Alto, Fortinet, Check Point virtual appliances, Suricata on VMs, Squid proxy for egress |

### Anti-patterns

- Deploying the firewall but **not updating the route tables**.
- Asymmetric routing across AZs.
- **Default allow** with a few deny rules (a block-list is never complete); prefer allow-lists for egress.
- Choosing **too small a rule capacity** and being unable to grow.
- Turning on TLS inspection everywhere without a legal and performance review.
- Putting the firewall endpoint in the same subnet as workloads (use dedicated firewall subnets).
- No alert logging, so drops are a mystery.

---

## 🌍 Real-world example

**Story:** a fintech had 14 VPCs across 6 accounts, all with their own NAT gateways and open egress (`0.0.0.0/0` allowed). An audit demanded: "Show that production can only reach approved destinations, and log all denied attempts."

**Design:** a Transit Gateway hub, a central **inspection VPC** with Network Firewall in 3 AZs (appliance mode on), a central egress NAT, and strict-order stateful policy:
1. Allow-list domains: payment partners, OS and package mirrors, monitoring SaaS (about 70 domains).
2. AWS managed threat-signature groups in drop mode after a 2-week alert-only trial.
3. Default stateful action: drop established and alert.
4. Logs to S3 (KMS, retained 1 year) and CloudWatch for last-30-day queries.
5. S3 and DynamoDB traffic stays on gateway endpoints and bypasses the firewall.

```mermaid
flowchart LR
    P["14 spoke VPCs"] --> TGW["Transit Gateway"]
    TGW --> FW["Inspection VPC<br/>Network Firewall x3 AZ"]
    FW --> NAT["NAT Gateways"]
    NAT --> NET["Internet"]
    FW --> LOG["Alert + flow logs to S3 / CloudWatch"]
```

**Numbers:** 3 endpoints about $0.40/hour each is roughly $870 per month for endpoints, and 15 TB per month processed at a few cents per GB added around $700 or so (figures illustrative; check current pricing). They removed 11 of 14 NAT gateways, which saved a good part of the cost. In the first month alerts revealed 3 services calling an unapproved analytics domain, and one build server trying to reach a cryptomining pool. Reasoning: central policy and logs gave audit evidence, and egress allow-listing cut the blast radius of any compromise.

---

## 🧹 Clean up

Order matters: remove routes first so traffic does not black-hole, then delete the firewall.

```bash
# 1. Point route tables back to the IGW / NAT (Console or aws ec2 replace-route)
# 2. Remove delete-protection if you enabled it, then:
aws network-firewall delete-firewall --firewall-name my-firewall --region us-east-1
# 3. After the firewall is gone:
aws network-firewall delete-firewall-policy --firewall-policy-name my-policy --region us-east-1
aws network-firewall delete-rule-group --rule-group-name allow-domains --type STATEFUL --region us-east-1
# 4. Delete the log group or S3 logs and the throwaway VPC and subnets
```
Confirm with `aws network-firewall list-firewalls --region us-east-1` that nothing is left, because endpoints bill by the hour.

---

## ⚠️ Common mistakes

1. Creating the firewall and **forgetting routes** (no inspection at all).
2. **Asymmetric routing** across AZs.
3. Rule capacity set **too low** (immutable).
4. Mismatched **rule order** between group and policy.
5. **Default allow** instead of allow-list for egress.
6. Putting endpoints in **workload subnets**.
7. Forgetting that traffic charges stack: **firewall + NAT + Transit Gateway**.
8. Enabling **TLS inspection** without client trust of the CA.
9. Leaving a lab firewall running over a weekend.

---

## ✅ Check yourself

**Beginner**

1. What does Network Firewall inspect that a security group cannot?
2. Why do you need route table changes?
3. What is the difference between stateless and stateful rules?

<details><summary>Answers</summary>

1. Domain names (HTTP Host and TLS SNI), attack signatures (Suricata rules) and protocols, across the whole VPC path.
2. Because the firewall only sees traffic that is routed to its endpoint. No route means no inspection.
3. Stateless judges each packet alone (you must write return rules). Stateful tracks connections, so replies are allowed automatically and domain and signature rules are possible.
</details>

**Architect**

4. How do you inspect traffic from 20 VPCs without 20 firewalls?
5. Your stateful rules randomly drop valid return traffic. Likely cause and fix?

<details><summary>Answers</summary>

4. A central inspection VPC attached to a Transit Gateway, with spoke route tables sending traffic to it; enable appliance mode on the inspection attachment; keep S3 and DynamoDB on gateway endpoints to save cost.
5. Asymmetric routing: the reply goes through a different AZ's endpoint, which has no connection state. Enable TGW appliance mode and align routes so both directions use the same AZ endpoint.
</details>

---

## 🎤 Interview questions

<details><summary>1. How does Network Firewall differ from WAF?</summary>

WAF protects HTTP applications at layer 7 (attached to CloudFront, ALB, API Gateway). Network Firewall inspects network traffic in a VPC (L3-L7 signatures, domains, egress) in the routing path.
</details>

<details><summary>2. How do you implement egress filtering by domain?</summary>

A stateful domain-list rule group (allowlist) matching HTTP Host and TLS SNI, strict ordering with a default drop action, alert logging, and routes sending outbound traffic through the firewall endpoint.
</details>

<details><summary>3. Why is rule capacity important?</summary>

It is chosen when creating the rule group and cannot be changed, so under-sizing forces recreating the group; policy has total capacity limits as well.
</details>

<details><summary>4. What is the failure mode if an endpoint fails?</summary>

Traffic routed through that endpoint stops (fail closed). Use multi-AZ, per-AZ routing, monitoring and infrastructure as code.
</details>

<details><summary>5. When would you choose a third-party firewall over Network Firewall?</summary>

When you need vendor-specific features or consistency with an on-prem estate and accept the licence and operational burden, deployed behind Gateway Load Balancer.
</details>

---

## 📚 Official docs

- [What is AWS Network Firewall](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html)
- [Firewall policies and rule groups](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-policies.html)
- [Network Firewall quotas](https://docs.aws.amazon.com/network-firewall/latest/developerguide/quotas.html)
- [Network Firewall pricing](https://aws.amazon.com/network-firewall/pricing/)
- [AWS CLI `network-firewall`](https://docs.aws.amazon.com/cli/latest/reference/network-firewall/index.html)

---

## 🔗 Related topics

- Previous: [101. Inspector and Macie](../101-inspector-and-macie/README.md)
- Next: [103. Cognito](../103-cognito/README.md)
- Related: [VPC](../../03-networking-vpc/021-vpc/README.md), [Security Groups and NACLs](../../03-networking-vpc/023-security-groups-and-nacls/README.md), [Transit Gateway](../../03-networking-vpc/029-transit-gateway/README.md), [WAF and Shield](../099-waf-and-shield/README.md)
