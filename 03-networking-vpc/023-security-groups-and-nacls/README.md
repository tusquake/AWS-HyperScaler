# 023. Security Groups and Network ACLs

> Security groups and network ACLs are AWS's two built-in firewalls: security groups guard each server, network ACLs guard each subnet.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (security groups and NACLs have no charge; the lab creates no servers)

## 🧠 In plain English (real-world analogy)

Think of an **apartment building**.

- The **building's front gate** has a guard with a numbered rule list. He checks everyone walking in **and** everyone walking out, one rule at a time, from rule 1 downward. The first rule that matches decides. That is the **network ACL** (NACL). It guards a whole subnet (the building).
- Each **apartment door** has its own smart lock with a guest list. If a guest is on the list, they can come in, and they are automatically allowed to leave again. Nobody is ever "denied by name"; if you are not on the list, you simply cannot enter. That is the **security group** (SG). It guards a single network interface (the apartment).

| Analogy | AWS term |
|---|---|
| Gate guard with numbered rules | Network ACL |
| Smart lock with a guest list | Security group |
| Guest list entry | An allow rule |
| Guest can leave after entering without a new check | Stateful (security group) |
| Guard checks both directions separately | Stateless (NACL) |
| Rule number order | NACL rule numbers (lowest first) |
| "Anyone from the Web-Team list" | Security group referencing another security group |

**Where the analogy breaks:** a real guest list names people. A security group can name **another security group** ("anyone wearing a Web-Team badge"), which is the most powerful AWS trick here. Also, you cannot write "deny" rules in a security group at all.

## 🤔 Why does this exist?

- **Open by default is dangerous.** Without a firewall, any server on the network could talk to any other.
- **Servers come and go.** IP addresses change when autoscaling replaces servers. Firewall rules based on "who is in this group" survive that churn.
- **One layer is not enough.** A mistake in one firewall should not expose everything. Two different layers give defence in depth.
- **Some rules need to deny.** Blocking one abusive IP address needs an explicit deny. Security groups cannot do that, but NACLs can.
- **Compliance.** Auditors ask "who can reach the database?" You need a clear, readable answer.

## ⚡ In one minute

- A **security group** is a **stateful** firewall attached to **network interfaces** (so, to EC2 instances, RDS databases, load balancers, Lambda in a VPC, etc.).
- Security groups have **allow rules only**. Anything not allowed is denied. By default **all inbound is blocked** and **all outbound is allowed**.
- A **network ACL** is a **stateless** firewall attached to a **subnet**. It has numbered **allow and deny** rules, evaluated lowest number first.
- Because NACLs are stateless, you must allow **return traffic** (ephemeral ports) yourself.
- Use security groups as your main tool. Use NACLs sparingly: coarse subnet guard rails and explicit blocks.
- Security groups can reference other security groups instead of IP ranges. Prefer that.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Security group (SG) | A virtual firewall on a network interface. Allow rules only. |
| Network ACL (NACL) | A firewall on a subnet. Allow and deny rules in numbered order. |
| Inbound / ingress | Traffic coming **to** your resource. |
| Outbound / egress | Traffic going **from** your resource. |
| Stateful | The firewall remembers connections. Replies are allowed automatically. |
| Stateless | The firewall remembers nothing. Replies need their own rule. |
| Source / destination | Who is allowed in (inbound) or out (outbound): an IP range, a prefix list, or another SG. |
| Ephemeral ports | High, temporary ports (for example 1024-65535) clients use to receive replies. |
| Prefix list | A named set of CIDR ranges you can reuse in rules. |
| Default security group | The SG every VPC starts with. Members can talk to each other. |
| Rule number | The order position of a NACL rule. Lowest number is checked first. |
| ENI | Elastic network interface. The virtual network card that SGs attach to. |

## 🟢 Level 1 - Beginner: the basics

### Security group behavior

| Property | Value |
|---|---|
| Attached to | Network interfaces (so, to resources) |
| Rule types | Allow only |
| State | **Stateful** |
| Default inbound | Nothing allowed |
| Default outbound | Everything allowed |
| Evaluated | All rules together; any match allows |
| Multiple per resource | Yes (default quota is 5 per network interface; can be raised up to 16) |

A rule has: **type/protocol** (TCP, UDP, ICMP), **port range**, and a **source** (inbound) or **destination** (outbound).

Examples of inbound rules for a web server:

| Type | Protocol | Port | Source | Why |
|---|---|---|---|---|
| HTTPS | TCP | 443 | 0.0.0.0/0 | Anyone on the internet may browse |
| SSH | TCP | 22 | 203.0.113.25/32 | Only your office IP may log in |

`/32` means exactly one IP address. `0.0.0.0/0` means every IPv4 address.

### Network ACL behavior

| Property | Value |
|---|---|
| Attached to | Subnets (one NACL per subnet, one NACL can serve many subnets) |
| Rule types | Allow and deny |
| State | **Stateless** |
| Default NACL | Allows all inbound and all outbound |
| Custom NACL (new) | Denies everything until you add allow rules |
| Evaluated | In rule-number order; first match wins; a final `*` rule denies everything else |

### The two layers together

```mermaid
flowchart LR
    Net(("Internet")) --> NACL{"Subnet NACL<br/>numbered allow/deny, stateless"}
    NACL --> SG{"Instance security group<br/>allow list, stateful"}
    SG --> EC2["EC2 instance"]
```

A packet must pass **both**. If either says no, it is dropped. Traffic between two instances in the same subnet does not cross the NACL, but does cross the security groups.

### Stateful vs stateless, with a picture

Your browser (203.0.113.50) calls your web server on port 443.

```text
Browser:51234  ----(request to 443)---->  Server:443
Browser:51234  <---(reply from 443)-----  Server:443
```

- **Security group:** you add one inbound rule for 443. The reply is allowed automatically.
- **NACL:** you need an inbound rule for TCP 443 **and** an outbound rule for TCP 1024-65535 (the browser's random port), or the reply is dropped.

That second rule is the one people forget.

### First hands-on: a web security group and a NACL

**Region:** `us-east-1`. **Cost:** free. No servers are created.

**Console steps (security group)**

1. Open **VPC -> Security groups -> Create security group**.
2. Name `lab-web-sg`, description `Web tier`, pick your VPC (any VPC, such as the default one or `lab-vpc` from [022-subnets-route-tables-and-gateways](../022-subnets-route-tables-and-gateways/README.md)).
3. **Inbound rules -> Add rule:** type **HTTPS**, source **Anywhere-IPv4**.
4. Leave outbound as default. Choose **Create security group**.

**CLI**

```bash
export AWS_DEFAULT_REGION=us-east-1
VPC_ID=vpc-0abc1234def567890   # use your own VPC id

SG_ID=$(aws ec2 create-security-group \
  --group-name lab-web-sg --description "Web tier" \
  --vpc-id $VPC_ID --query GroupId --output text)

aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID --protocol tcp --port 443 --cidr 0.0.0.0/0
```

Look at it:

```bash
aws ec2 describe-security-groups --group-ids $SG_ID \
  --query 'SecurityGroups[0].IpPermissions' --output json
```

✅ You should see something like:

```json
[
    {
        "IpProtocol": "tcp",
        "FromPort": 443,
        "ToPort": 443,
        "IpRanges": [ { "CidrIp": "0.0.0.0/0" } ],
        "Ipv6Ranges": [],
        "PrefixListIds": [],
        "UserIdGroupPairs": []
    }
]
```

**Now a NACL**

```bash
NACL_ID=$(aws ec2 create-network-acl --vpc-id $VPC_ID \
  --query 'NetworkAcl.NetworkAclId' --output text)

# Inbound: allow HTTPS
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID \
  --ingress --rule-number 100 --protocol tcp --port-range From=443,To=443 \
  --cidr-block 0.0.0.0/0 --rule-action allow

# Outbound: allow the replies to ephemeral ports
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID \
  --egress --rule-number 100 --protocol tcp --port-range From=1024,To=65535 \
  --cidr-block 0.0.0.0/0 --rule-action allow
```

(In the Console: **VPC -> Network ACLs -> Create network ACL**, then **Inbound rules -> Edit** and **Outbound rules -> Edit**.)

**What just happened?** You made an allow list for HTTPS in the security group, and a two-way pair of rules in the NACL. We did not attach the NACL to a subnet, so it affects nothing yet. A new custom NACL with no associations is harmless, which makes it safe to practise on. Never associate a half-built NACL to a live subnet.

## 🟡 Level 2 - Practitioner: using it for real

### Security groups that reference security groups

Instead of IP ranges, point rules at another SG. This is how real three-tier apps are locked down.

| SG | Inbound rule | Meaning |
|---|---|---|
| `alb-sg` | 443 from 0.0.0.0/0 | Internet reaches the load balancer |
| `app-sg` | 8080 from `alb-sg` | Only the load balancer may talk to app servers |
| `db-sg` | 5432 from `app-sg` | Only app servers may talk to the database |

```bash
ALB_SG=sg-0aaaa1111bbbb2222
APP_SG=sg-0cccc3333dddd4444
DB_SG=sg-0eeee5555ffff6666

aws ec2 authorize-security-group-ingress --group-id $APP_SG \
  --protocol tcp --port 8080 --source-group $ALB_SG

aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 5432 --source-group $APP_SG
```

New app servers get `app-sg` and instantly have database access. Terminated servers lose it. No IP editing, ever.

```mermaid
flowchart LR
    I(("Internet")) -->|"443"| ALB["alb-sg"]
    ALB -->|"8080 from alb-sg"| APP["app-sg"]
    APP -->|"5432 from app-sg"| DB["db-sg"]
```

### Mini scenario 1: SSH only from my IP (and why SSM is better)

```bash
MY_IP=$(curl -s https://checkip.amazonaws.com)
aws ec2 authorize-security-group-ingress --group-id $SG_ID \
  --protocol tcp --port 22 --cidr ${MY_IP}/32
```

Better: do not open port 22 at all. Use **AWS Systems Manager Session Manager**, which needs only outbound access from the instance and an IAM role. No inbound rule, no keys to leak.

### Mini scenario 2: block one bad IP with a NACL

Your web logs show abuse from `198.51.100.77`. A security group cannot deny. Add a NACL **deny** with a number lower than your allow rule:

```bash
aws ec2 create-network-acl-entry --network-acl-id $NACL_ID \
  --ingress --rule-number 50 --protocol -1 \
  --cidr-block 198.51.100.77/32 --rule-action deny
```

Rule 50 is checked before rule 100, so the abuser is dropped first. Leave gaps (50, 100, 200...) between rule numbers so you can slot new rules in later. (`--protocol -1` means all protocols.)

### Mini scenario 3: the classic "why can't I connect?" checklist

A teammate says the app on port 8080 is unreachable. Check in this order:

| Step | Question | How to check |
|---|---|---|
| 1 | Is something listening? | `ss -tlnp` on the server |
| 2 | Security group inbound allows 8080 from the caller? | `describe-security-groups` |
| 3 | Caller's outbound allows it? (default yes) | Check the caller's SG |
| 4 | Subnet NACL inbound allows 8080 **and** outbound allows ephemeral ports? | `describe-network-acls` |
| 5 | Route table sends traffic the right way? | See topic 022 |
| 6 | Is the OS firewall blocking? | `iptables -L` or `firewalld` |

Use **Reachability Analyzer** to automate 2 to 5 ([033-vpc-flow-logs-and-reachability-analyzer](../033-vpc-flow-logs-and-reachability-analyzer/README.md)).

### Common ports you will write rules for

| Service | Port |
|---|---|
| SSH | 22 |
| RDP | 3389 |
| HTTP / HTTPS | 80 / 443 |
| PostgreSQL | 5432 |
| MySQL / MariaDB | 3306 |
| SQL Server | 1433 |
| Redis | 6379 |
| NFS (EFS) | 2049 |

### Prefix lists, descriptions and tags

- **Managed prefix lists** hold many CIDRs. One rule can reference the list. Updating the list updates every rule. Remember: a prefix list with a maximum of 20 entries counts as 20 rules against the rule quota.
- AWS also provides managed prefix lists, for example for CloudFront origin-facing IPs (`com.amazonaws.global.cloudfront.origin-facing`) and for S3 and DynamoDB endpoints.
- Always add a **description** to each rule. Your future self will thank you.
- You can **tag** individual security group rules in current APIs, which helps audits.

### Rules that changed or matter in 2025-2026

- A security group can be associated with **multiple VPCs in the same Region** (the Security Group VPC Association feature), and can be **shared with accounts in AWS Organizations**. Check the docs before relying on it.
- Security groups do not filter some AWS infrastructure traffic: Amazon DNS, DHCP, EC2 instance metadata, ECS task metadata, Windows license activation, Time Sync and reserved addresses of the VPC router.
- For ingress rules, the instance's **private** IP matters, not the public one.

### Integrations

| Service | How SGs show up |
|---|---|
| EC2 | SGs attach to each instance's ENI at launch |
| RDS, ElastiCache, OpenSearch | You pick VPC SGs for the endpoint |
| ALB, NLB | ALB always uses SGs. NLB supports SGs on newer load balancers (check that yours has them enabled) |
| Lambda in a VPC | Lambda ENIs use the SGs you configure |
| ECS (awsvpc mode), EKS | SGs on tasks or nodes. EKS also supports SGs for pods |
| VPC endpoints (interface type) | An SG controls who may use the endpoint |
| AWS Network Firewall, WAF | Complement SGs: deeper inspection (covered in the security section) |

### Pricing and quotas

Security groups and NACLs are **free**. Quota defaults (VPC quotas page):

| Limit | Default |
|---|---|
| Security groups per Region (VPC) | 2,500 (adjustable) |
| Rules per security group (inbound and outbound counted separately, IPv4 and IPv6 separately) | 60 (adjustable) |
| Security groups per network interface | 5 (adjustable up to 16) |
| Rules per SG multiplied by SGs per interface | Cannot exceed 1,000 |
| Network ACLs per VPC | 200 (adjustable) |
| Rules per NACL (inbound and outbound each) | 20 (adjustable to at most 40 each, performance may suffer) |

### Monitoring and troubleshooting

- **VPC Flow Logs** record `ACCEPT` or `REJECT` per flow. A `REJECT` on inbound can be either the SG or the NACL.
- **AWS Config** has managed rules such as `restricted-ssh` and `vpc-default-security-group-closed`.
- **Security Hub** and **Trusted Advisor** flag security groups open to `0.0.0.0/0` on risky ports.
- **CloudTrail** records `AuthorizeSecurityGroupIngress` so you can see who opened what.

Common errors:

| Message | Meaning | Fix |
|---|---|---|
| `InvalidPermission.Duplicate` | The same rule already exists | Skip it |
| `RulesPerSecurityGroupLimitExceeded` | Too many rules | Use prefix lists, or SG references, or request a quota raise |
| `DependencyViolation ... has a dependent object` (deleting an SG) | Still attached to an ENI or referenced by another SG | Detach it and remove references first |
| `Connection timed out` | Packets dropped silently by an SG or NACL | Check rules and use Flow Logs |
| `Connection refused` | Packet arrived but nothing is listening | The firewall is fine; fix the app |

A useful rule of thumb: **timeout means firewall, refused means app.**

## 🔴 Level 3 - Architect: designing with it

### Security group vs NACL

| Feature | Security group | Network ACL |
|---|---|---|
| Level | Network interface (resource) | Subnet |
| State | Stateful | Stateless |
| Rules | Allow only | Allow and deny |
| Evaluation | All rules together | Lowest number first, first match wins |
| Applies to | Only resources you attach it to | Everything in the subnet |
| Can reference another SG | Yes | No (CIDR only) |
| Default (custom) | Deny inbound, allow outbound | Deny all both ways |
| Best for | Day-to-day access control | Coarse guard rails, explicit denies |

### Design patterns

| Pattern | Idea | Notes |
|---|---|---|
| SG chaining | Each tier allows only the tier in front of it | The standard. Scales with autoscaling |
| One SG per role | `web-sg`, `app-sg`, `db-sg`, `bastion-sg` | Names describe purpose, not IPs |
| Default-deny egress | Remove allow-all outbound; allow only needed destinations | Stops data exfiltration. Needs prefix lists or endpoints |
| NACL as a guard rail | Block known bad ranges and a few ports across a subnet | Keep NACLs short and simple |
| Central network firewall | Network Firewall or third-party appliance behind Gateway Load Balancer | Deep inspection and domain filtering |
| Managed policy enforcement | AWS Firewall Manager applies baseline SG rules across accounts | For organizations with many accounts |

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| SGs only | Simple, stateful, self-maintaining | No deny rules, no subnet-wide blocks | Most workloads |
| SGs + permissive NACL (default) | Minimal effort | No second layer | Small or lab setups |
| SGs + strict NACLs | Defence in depth, explicit deny | Stateless complexity, easy to break replies | Regulated environments, subnet-level segregation |
| SGs + AWS Network Firewall | Stateful inspection, domain and IPS rules | Per-hour and per-GB cost | Egress filtering, compliance |
| SGs + WAF (on ALB/CloudFront) | Layer 7 filtering | Per-rule and per-request cost | Public web apps |

### HA, DR and failure modes

- Security groups and NACLs are **regional control-plane objects**. They add no single point of failure and no throughput limit you manage.
- Big failure mode: a **rule change**. Removing a rule drops connections that depended on it (existing tracked connections may continue until idle, but new ones fail). Roll out changes through code review and staged environments.
- **Connection tracking** can bite: with allow-all-traffic rules (`0.0.0.0/0` on all ports, any protocol), AWS does not track connections, so replies are allowed by the rule rather than by state. If you later tighten the rule, long-lived connections may be cut. Know which mode you are in.
- For disaster recovery, recreate SGs from infrastructure as code in the recovery Region. SG ids are Region- and VPC-specific.

### Security and IAM

- Limit who can call `ec2:AuthorizeSecurityGroupIngress`, `ec2:RevokeSecurityGroupIngress`, `ec2:CreateNetworkAclEntry` and `ec2:ReplaceNetworkAclEntry`. A single `0.0.0.0/0` can undo months of design. Use SCPs or IAM conditions (for example, tag-based) to restrict.
- Use **AWS Config rules** and **auto-remediation** to close risky rules (for example SSH from the world) within minutes.
- **Never** leave the **default security group** with rules. Remove all rules from it so nothing accidentally uses it. Use it as a deny-all placeholder.
- Prefer **Session Manager** over SSH/RDP. Prefer **VPC endpoints** for AWS API access, protected with endpoint SGs and endpoint policies.
- Document the reason in each rule description.

### Cost levers

Security groups and NACLs are free. Their design influences cost indirectly:

- Tight egress rules plus endpoints can reduce NAT data charges.
- Firewall appliances and Network Firewall have real hourly and data charges. Do not add them without a requirement.
- Mistakes that cause outages are the expensive part.

### Limits to plan around

- Rule counts per SG and SGs per interface multiply to at most 1,000 (see table above). If you need 10 SGs per interface, the per-SG rule limit drops to 100.
- NACLs have small rule limits (20 by default) because they are evaluated linearly. Do not model fine-grained policy in NACLs.
- Prefix lists count by maximum size, not current size.

### When NOT to rely on these

- Layer 7 protection (SQL injection, bots): use **AWS WAF** and **Shield**.
- Domain-based egress filtering (`*.example.com`): use **Network Firewall** or a proxy. SGs know only IP ranges.
- Intrusion detection and deep packet inspection: Network Firewall, GuardDuty, or appliances behind Gateway Load Balancer.
- Identity-based access to AWS APIs: IAM, not network rules.

### Alternatives and equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| Security group (stateful, allow only) | VPC firewall rules (allow and deny, stateful, applied by network tag or service account) | Network security group (NSG, allow and deny, stateful) |
| Network ACL (stateless, subnet) | Hierarchical firewall policies (not exactly equal) | NSG on subnet |
| SG referencing SG | Rules by target service account or tag | Application security groups (ASG) |
| Network Firewall | Cloud NGFW / Cloud Firewall Plus | Azure Firewall |

Note the biggest difference: Google and Azure firewall objects can express deny. AWS splits the job: SGs allow, NACLs deny. See [the GCP sibling repo](../../../GCP-HyperScaler/README.md).

### Anti-patterns

- `0.0.0.0/0` on SSH, RDP, or database ports.
- One giant "allow everything" security group shared by all servers.
- Listing individual server IPs in rules instead of referencing SGs.
- Building complex policy in NACLs and forgetting the ephemeral-port return rules.
- Editing production rules by hand without code, review, or tags.
- Leaving the default SG in use with the default "members talk to each other" rule.
- Not documenting the purpose of each rule.

## 🌍 Real-world example

**Story:** "BlueHarbor Clinic" hosts a patient portal. A penetration test found three problems: SSH open to the world on a bastion, the database SG allowing the entire `10.0.0.0/8`, and no way to block an abusive scanner.

**Fix, step by step:**

1. Removed SSH rules completely. Admins use **Session Manager** with IAM Identity Center sign-in.
2. Rebuilt the SG chain: `alb-sg` (443 from anywhere) -> `app-sg` (8443 from `alb-sg`) -> `db-sg` (5432 from `app-sg`).
3. Left outbound open on the ALB, but limited `app-sg` egress to HTTPS (443) to the VPC endpoints' prefix lists plus the NAT path for a payment API.
4. Added a NACL on the public subnets with a short deny list of scanner ranges, using rule numbers 10-90, and the allow rules at 100+.
5. Added an **AWS Config** rule to flag any SG with `0.0.0.0/0` on a non-web port, with auto-remediation to revoke it.

```mermaid
flowchart LR
    Users(("Users")) --> NACL["Public NACL<br/>deny list + allow 443"]
    NACL --> ALB["ALB (alb-sg)"]
    ALB --> APP["App (app-sg)"]
    APP --> DB[("RDS (db-sg)")]
    Admin["Admins"] -->|"Session Manager (no inbound rule)"| APP
    Cfg["AWS Config rule"] -.-> ALB
```

**Numbers (illustrative):** reachable ports from the internet dropped from 3 to 1 (443). Rule count fell from about 140 IP-based rules to 9 SG-reference rules. The next pen test found no findings in the network layer. Cost of the change: zero for the firewalls, plus a small Config charge.

**Reasoning:** referencing groups removed IP bookkeeping, and removing SSH removed an entire attack class. The NACL stays tiny, only handling what an SG cannot (explicit denies).

## 🧹 Clean up

Delete in this order (a NACL or SG that is in use cannot be deleted):

```bash
aws ec2 delete-network-acl --network-acl-id $NACL_ID
aws ec2 delete-security-group --group-id $SG_ID
```

If you created the three-tier example, delete rules that reference other groups first, or delete `db-sg`, then `app-sg`, then `alb-sg`.

Verify:

```bash
aws ec2 describe-security-groups --filters Name=group-name,Values=lab-web-sg \
  --query 'SecurityGroups[].GroupId'
```

It should print `[]`.

## ⚠️ Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Opening SSH/RDP to `0.0.0.0/0` | Constant brute-force attempts, real breaches | Use Session Manager, or restrict to a known IP |
| Forgetting ephemeral ports in a NACL | Requests arrive, replies vanish, connections time out | Allow 1024-65535 outbound (and inbound for outbound-initiated flows) |
| Expecting a deny in a security group | There is none | Use a NACL deny, WAF or Network Firewall |
| Wrong NACL rule order | A broad allow with a low number beats your deny | Put denies at lower numbers than allows |
| Using IPs instead of SG references | Rules rot when servers change | Reference SGs |
| Leaving the default SG in use | Members can reach each other freely | Strip its rules, use dedicated SGs |
| Associating a half-built NACL with a live subnet | Immediate outage | Build and test on an unassociated NACL, change in a window |
| Hitting the rules-per-SG quota with many CIDRs | Rule creation fails | Prefix lists, SG references, or consolidated CIDRs |

## ✅ Check yourself

**Beginner**

1. What does "stateful" mean for a security group?
2. By default, what traffic does a new security group allow in and out?
3. Which one can you use to block a single bad IP address: a security group or a network ACL?

**Architect**

4. You tightened a NACL and now clients connect but get no response. What was probably missed?
5. How would you design the rules so only the application tier can reach the database, even as autoscaling replaces servers?

<details>
<summary>Answers</summary>

1. The firewall remembers connections. If a request is allowed in, the reply is automatically allowed out (and the other way around), without a separate rule.
2. Inbound: nothing. Outbound: everything.
3. A network ACL, using a deny rule with a low rule number. Security groups have no deny rules.
4. The outbound rule (and any inbound rule for return traffic) for ephemeral ports. NACLs are stateless, so replies need explicit allows.
5. Put the application servers in `app-sg` and add an inbound rule on `db-sg` allowing the database port with source `app-sg`. New servers join `app-sg` and are covered automatically.

</details>

## 🎤 Interview questions

<details>
<summary>1. Compare security groups and network ACLs.</summary>

Security groups are stateful, attach to network interfaces, allow only, and evaluate all rules together. NACLs are stateless, attach to subnets, support allow and deny, and are evaluated in number order with first match winning. Use SGs for normal access control and NACLs for coarse blocks.
</details>

<details>
<summary>2. Why is a security group referencing another security group useful?</summary>

It expresses intent ("the app tier may reach the database") independent of IP addresses. Autoscaling and replacement do not require rule edits. It also keeps rule counts low.
</details>

<details>
<summary>3. A connection times out. How do you tell whether it is the firewall or the application?</summary>

A timeout usually means packets are being silently dropped by a security group, NACL, or route problem. "Connection refused" means the packet reached the host but nothing was listening. Confirm using VPC Flow Logs (`REJECT` entries) and Reachability Analyzer.
</details>

<details>
<summary>4. Why must you allow ephemeral ports in NACLs?</summary>

Clients receive replies on random high ports. Because NACLs are stateless, the return traffic is evaluated as a separate flow, and without a rule for those ports it is denied.
</details>

<details>
<summary>5. How do you prevent engineers from opening SSH to the world?</summary>

Combine controls: use Session Manager so no SSH is needed, restrict `ec2:AuthorizeSecurityGroupIngress` with IAM and SCP conditions, use AWS Config rules with auto-remediation, and monitor with Security Hub.
</details>

<details>
<summary>6. What happens to existing connections when you remove a security group rule?</summary>

It depends on connection tracking. Tracked connections may continue until they end or idle out, while new connections are blocked. Untracked flows (for example those matching an allow-all rule) stop being allowed immediately once the rule is gone. Test changes before production.
</details>

## 📚 Official docs

- [Control traffic using security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Amazon VPC quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)
- [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)

## 🔗 Related topics

- Previous: [022-subnets-route-tables-and-gateways](../022-subnets-route-tables-and-gateways/README.md)
- Next: [024-nat-gateway](../024-nat-gateway/README.md)
- [021-vpc](../021-vpc/README.md)
- [033-vpc-flow-logs-and-reachability-analyzer](../033-vpc-flow-logs-and-reachability-analyzer/README.md)
- [030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md)
- [012-iam-fundamentals](../../02-iam-and-identity/012-iam-fundamentals/README.md)
