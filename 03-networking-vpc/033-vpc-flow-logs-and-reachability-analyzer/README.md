# 033. VPC Flow Logs and Reachability Analyzer

> Flow Logs record who talked to whom on your network (accepted or rejected). Reachability Analyzer tests whether a path between two points is open by reading your configuration. Together they answer "why can't A reach B?"

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** roughly $0.10-$1 (a few analyses at about $0.10 each plus a little log storage; delete flow logs and the bucket afterwards; check the pricing pages)

---

## 🧠 In plain English (real-world analogy)

Picture a **large office building with many doors and security guards**.

- **Flow Logs** are the **visitor log at each door**: "At 10:02, a person from Room 12 tried to enter Room 40 through door 5. Guard let them in." or "Guard turned them away." It records **what happened**, but not what was said inside.
- **Reachability Analyzer** is the **building blueprint checker**. Instead of waiting for someone to walk, you ask: "Could a person from Room 12 reach Room 40 on this floor plan, given today's door rules?" It reads the rules and tells you **yes**, or **no, and exactly which door blocks it**.

| Office analogy | AWS term |
|---|---|
| Visitor log at a door | A **flow log record** |
| Which doors keep logs | The **resource** the flow log is attached to (VPC, subnet, or network interface) |
| "Let in" / "Turned away" | **ACCEPT** / **REJECT** |
| Where the log books are archived | **S3, CloudWatch Logs, or Firehose** |
| Blueprint checker | **Reachability Analyzer** |
| "Door 5's rule blocks you" | **Explanation code** (for example a security group or NACL) |

> 💡 **Where the analogy breaks:** the visitor log records only the **summary** of each visit (who, where, how many bytes), not the content. Flow Logs never capture packet payloads. And the blueprint checker is a **simulation of configuration**: it sends no real packets, so it cannot see an app that is down or an OS firewall.

---

## 🤔 Why does this exist?

- **"It doesn't connect" is the most common cloud problem**, and there are many places a block can hide: security groups, NACLs, route tables, gateways, endpoints, peering, TGW.
- **Security teams need evidence:** who accessed a database, what was rejected, how much data left.
- **Cost investigations:** which instance sends so much traffic to the internet or across AZs?
- **Compliance** asks for network logging.
- **Guessing wastes hours.** An automated path analysis tells you the exact hop and rule at fault in seconds.

---

## ⚡ In one minute

- **VPC Flow Logs** capture **metadata about IP traffic** (source, destination, ports, protocol, bytes, packets, action) for a **VPC, subnet or network interface (ENI)**.
- They are **not real time** (aggregation every 1 or 10 minutes) and do **not** include payloads.
- Send them to **CloudWatch Logs**, **S3**, or **Kinesis Data Firehose**. Query S3 logs with **Athena**.
- A record shows **ACCEPT** or **REJECT**, which tells you whether security groups and NACLs allowed the traffic.
- **Reachability Analyzer** is a **static configuration analysis**: you give a source and destination (and protocol/port) and it says **Reachable** or **Not reachable** with the blocking component.
- Reachability Analyzer **sends no packets** and costs about $0.10 per analysis (check the pricing page).
- Related tools: **Network Access Analyzer** (find unintended access paths), **Traffic Mirroring** (copy actual packets), **Network Manager** and **Route Analyzer** for Transit Gateway.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Flow** | A stream of packets between the same source, destination, ports and protocol within a time window |
| **Flow log** | The configuration that tells AWS to record flows for a resource |
| **Flow log record** | One line describing one aggregated flow |
| **ENI** | Elastic Network Interface: a virtual network card on an instance, load balancer, endpoint, etc. |
| **Aggregation interval** | How long AWS collects packets before writing a record: 60 seconds or 600 seconds (10 minutes) |
| **ACCEPT / REJECT** | Whether security groups and NACLs allowed or blocked the traffic |
| **Default format** | The built-in set of fields (version 2) |
| **Custom format** | Your own choice of fields (versions 3 to 8+) such as `pkt-srcaddr`, `flow-direction`, `tcp-flags`, `traffic-path` |
| **Log destination** | Where records go: CloudWatch Logs group, S3 bucket, Firehose delivery stream |
| **Athena** | Serverless SQL query service for data in S3 (see [108-athena-and-glue](../../13-data-and-analytics/108-athena-and-glue/README.md)) |
| **Reachability Analyzer** | Tool that analyzes network configuration to test a path |
| **Path / Network Insights path** | The source and destination definition you save for analysis |
| **Analysis** | One run of a path analysis, with a result and explanations |
| **Network Access Analyzer** | Finds paths that violate your access scope (for example internet to database) |
| **Traffic Mirroring** | Copies packets from an ENI to a monitoring appliance for deep inspection |
| **Vended logs** | AWS-delivered logs that have their own pricing (Flow Logs to S3 and CloudWatch use it) |

---

## 🟢 Level 1 - Beginner: the basics

### What Flow Logs capture

A **flow log record** is one line summarizing traffic seen by a network interface during an aggregation window. The default fields (version 2) are:

```
version account-id interface-id srcaddr dstaddr srcport dstport protocol packets bytes start end action log-status
```

Example line:

```
2 123456789012 eni-0123456789abcdef0 203.0.113.50 10.0.1.25 44321 22 6 8 1040 1760000000 1760000060 REJECT OK
```

How to read it:

| Field | Value | Meaning |
|---|---|---|
| `interface-id` | eni-0123... | The network interface that saw it |
| `srcaddr` | 203.0.113.50 | Who sent |
| `dstaddr` | 10.0.1.25 | Who received |
| `srcport / dstport` | 44321 / 22 | Source port is random; **destination port 22 = SSH** |
| `protocol` | 6 | IANA protocol number: 6 = TCP, 17 = UDP, 1 = ICMP |
| `packets / bytes` | 8 / 1040 | Totals in the window |
| `start / end` | epoch seconds | The window (Unix time) |
| `action` | REJECT | A security group or NACL blocked it |
| `log-status` | OK | Data was logged (`NODATA` means no traffic; `SKIPDATA` means some records were skipped) |

This one line says: someone from the internet tried SSH to your instance and was blocked. Good, but check whether it is a scan.

### How it works under the hood

1. You create a **flow log** on a VPC, subnet or ENI.
2. AWS collects traffic metadata **at the network interface level**, outside your instance (no agent, no CPU on your machine, no effect on network performance).
3. Records are **aggregated** over the interval (10 minutes by default, or 1 minute if you choose) and **published** to your destination.
4. Attaching to a **VPC** covers all ENIs in all its subnets, including ones created later. A **subnet** covers its ENIs. A single **ENI** covers just that card.
5. The record reflects the **security group and NACL decision**: ACCEPT or REJECT. For a flow in both directions, return traffic appears as separate records.

What is **not** logged: traffic to the Amazon DNS server (but DNS to your own resolver is logged; use Route 53 Resolver query logs for Amazon DNS), Windows license activation, instance metadata requests to `169.254.169.254`, DHCP, the Amazon Time Sync Service, mirrored traffic, and traffic to the default VPC router's reserved IP.

### Where do the logs go?

| Destination | Best for | Notes |
|---|---|---|
| **CloudWatch Logs** | Quick look, metric filters, alarms, Logs Insights queries | Costs more at high volume |
| **Amazon S3** | Cheap, long retention, Athena analysis, parquet, Hive-compatible partitions | Best default for volume |
| **Kinesis Data Firehose** | Stream to Splunk, OpenSearch, third-party SIEM | Extra service to manage |

### Reachability Analyzer in one picture

```mermaid
flowchart LR
    S["Source<br/>instance i-0abc"] -->|"1. ENI + SG outbound"| R["Route table"]
    R -->|"2. NACL"| G["Gateway / peering / TGW"]
    G -->|"3. Destination NACL"| D["Destination SG inbound"]
    D --> T["Destination<br/>instance i-0def"]
```

It walks hop by hop through your **configuration** (security groups, NACLs, route tables, gateways, peering, Transit Gateway attachments, VPC endpoints, load balancers) and reports whether a packet **could** pass, and if not, **which component stops it**.

### First hands-on: turn on flow logs and read a REJECT

**Cost:** S3 storage pennies, flow log vended-log charges for a short lab are tiny. **Region:** `us-east-1`. Use a bucket name unique to you.

**Console steps**

1. Create an S3 bucket `my-flowlogs-bucket-123` (leave public access blocked).
2. Open **VPC, Your VPCs**, select your VPC, **Flow logs** tab, **Create flow log**.
3. Name `vpc-all-s3`. Filter: **All**. Maximum aggregation interval: **1 minute**. Destination: **Send to an Amazon S3 bucket**, S3 bucket ARN `arn:aws:s3:::my-flowlogs-bucket-123`. Log record format: **AWS default format**. Click **Create flow log**.
4. From your laptop, try to open a port you did not allow on an instance in that VPC (for example `nc -vz <public-ip> 22` while the security group does not allow SSH), or ping an instance blocked by its security group.
5. Wait about **5 to 15 minutes**. Open the bucket: `AWSLogs/123456789012/vpcflowlogs/us-east-1/YYYY/MM/DD/` and download a `.log.gz` file.

✅ You should see lines like `... 22 6 ... REJECT OK` for the blocked attempt and `... ACCEPT OK` for allowed traffic.

**Same with commands**

```bash
aws ec2 create-flow-logs \
    --resource-type VPC \
    --resource-ids vpc-0aaa1111bbb22222c \
    --traffic-type ALL \
    --log-destination-type s3 \
    --log-destination arn:aws:s3:::my-flowlogs-bucket-123/vpc-logs/ \
    --max-aggregation-interval 60 \
    --region us-east-1

aws ec2 describe-flow-logs \
    --query "FlowLogs[].{Id:FlowLogId,Status:FlowLogStatus,Dest:LogDestination}"
```

For S3, the delivery permissions are set up for you when you use the Console. With the CLI the bucket policy must allow the log delivery service (the docs show the policy). If your destination is CloudWatch Logs, you also supply an IAM role (`--deliver-logs-permission-arn`) that lets the service write to the log group.

**What just happened?**

- You asked AWS to record metadata for every interface in the VPC.
- Within minutes, files appeared in S3. You never touched an instance.
- The blocked SSH attempt shows as `REJECT`: either the security group lacked a rule or a NACL denied it.

### Reachability Analyzer first run

**Console steps**

1. Open **VPC, Reachability Analyzer, Create and analyze path**.
2. Name `web-to-db`. **Source type:** Instances, pick instance A. **Destination type:** Instances, pick instance B. **Protocol:** TCP. **Destination port:** 5432 (for example).
3. Click **Create and analyze path**. Wait about 10-60 seconds.

✅ You should see **Reachable** with a hop-by-hop diagram, or **Not reachable** with the failing component (for example "Security group sg-0abc does not allow inbound TCP 5432 from the source").

```bash
aws ec2 create-network-insights-path \
    --source i-0123456789abcdef0 \
    --destination i-0fedcba9876543210 \
    --protocol tcp \
    --destination-port 5432 \
    --region us-east-1

aws ec2 start-network-insights-analysis \
    --network-insights-path-id nip-0123456789abcdef0

aws ec2 describe-network-insights-analyses \
    --network-insights-analysis-ids nia-0123456789abcdef0 \
    --query "NetworkInsightsAnalyses[].{Status:Status,Reachable:NetworkPathFound,Explanations:Explanations[].ExplanationCode}"
```

`NetworkPathFound: false` plus an explanation code like `NO_ROUTE_TO_DESTINATION` or `ENI_SG_RULES_MISMATCH` tells you where to look.

**What just happened?**

- AWS read your VPC configuration (not live traffic) and simulated whether a TCP 5432 packet could pass each hop.
- It cost about $0.10 for the analysis.
- It did **not** test whether PostgreSQL is running. A "Reachable" answer only means the network allows it.

---

## 🟡 Level 2 - Practitioner: using it for real

### Choosing what to attach to and what to capture

| Attach to | Result | When |
|---|---|---|
| **VPC** | All ENIs in the VPC (including new ones) | Baseline security logging |
| **Subnet** | ENIs in that subnet | Sensitive tiers (database subnets) |
| **ENI** | One interface | Troubleshooting a single instance (cheapest, targeted) |
| **Transit Gateway or attachment** | Traffic passing the TGW (separate TGW Flow Logs feature) | Hybrid and inter-VPC visibility |

| Traffic filter | Captures |
|---|---|
| `ALL` | Accepted and rejected |
| `ACCEPT` | Only allowed traffic (cheaper; good for "who talked to the DB") |
| `REJECT` | Only blocked traffic (very cheap; good for scan and attack detection) |

Many teams use `ALL` to S3 at the VPC level and add `REJECT` alarms in CloudWatch for sensitive subnets.

### Custom format (more useful fields)

The default fields leave out important details. Build a custom format with a **format string**:

```bash
aws ec2 create-flow-logs \
    --resource-type VPC \
    --resource-ids vpc-0aaa1111bbb22222c \
    --traffic-type ALL \
    --log-destination-type s3 \
    --log-destination arn:aws:s3:::my-flowlogs-bucket-123/custom/ \
    --max-aggregation-interval 60 \
    --log-format '${version} ${account-id} ${vpc-id} ${subnet-id} ${instance-id} ${interface-id} ${srcaddr} ${dstaddr} ${srcport} ${dstport} ${protocol} ${packets} ${bytes} ${start} ${end} ${action} ${log-status} ${pkt-srcaddr} ${pkt-dstaddr} ${flow-direction} ${traffic-path} ${tcp-flags} ${az-id}'
```

Useful extra fields:

| Field | Why it helps |
|---|---|
| `pkt-srcaddr` / `pkt-dstaddr` | The real source and destination when NAT, load balancers or endpoints rewrite addresses (`srcaddr`/`dstaddr` show the interface's own IP) |
| `flow-direction` | `ingress` or `egress` relative to the interface |
| `traffic-path` | How traffic left the VPC (0 unknown, 1 same VPC, 2 internet gateway, 3 VGW, 4 peering, 5 gateway endpoint, 6 local gateway, 7 TGW...) |
| `tcp-flags` | Bitmask of TCP flags (SYN=2, ACK=16, FIN=1, RST=4); a lone SYN (value 2) suggests a port scan or connection refused |
| `vpc-id`, `subnet-id`, `instance-id` | Easy grouping |
| `az-id` | Find cross-AZ traffic costs |
| `sublocation-type/id` | Wavelength/Outposts info |
| `reject-reason` | Newer field naming whether a reject came from a security group or NACL (check the doc for the current list) |

The list of available fields grows. Always check the current "Flow log records" documentation.

### Querying S3 logs with Athena

Create a table (the docs give a full `CREATE EXTERNAL TABLE` for the default format and the Hive partition layout), then query. Example: top rejected sources to port 22 over a day.

```sql
SELECT srcaddr, COUNT(*) AS attempts, SUM(packets) AS pkts
FROM vpc_flow_logs
WHERE action = 'REJECT' AND dstport = 22
  AND day = '2026/12/15'
GROUP BY srcaddr
ORDER BY attempts DESC
LIMIT 20;
```

Example: who sends the most bytes to the internet (egress via IGW or NAT):

```sql
SELECT pkt_srcaddr, SUM(bytes) AS total_bytes
FROM vpc_flow_logs
WHERE flow_direction = 'egress' AND traffic_path = 2
GROUP BY pkt_srcaddr
ORDER BY total_bytes DESC
LIMIT 20;
```

Tips: write logs as **Parquet** (supported option on S3) and enable **Hive-compatible partitions** and **per-hour partitions** to cut Athena scan costs.

### CloudWatch Logs Insights and metric filters

When logs go to CloudWatch Logs you can run Insights queries:

```
fields @timestamp, srcAddr, dstAddr, dstPort, action
| filter action = "REJECT" and dstPort = 3389
| stats count(*) as attempts by srcAddr
| sort attempts desc
| limit 20
```

Or create a **metric filter** for rejected RDP and alarm if it spikes (see [089-cloudwatch-logs-and-insights](../../10-observability/089-cloudwatch-logs-and-insights/README.md) and [090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md)).

### Mini scenario 1: "my app can't reach the database"

Work from cheapest evidence to deeper tools.

1. **Reachability Analyzer** from the app instance (or its ENI) to the DB on TCP 5432.
   - Not reachable and mentions the DB security group: add an inbound rule from the app security group.
   - Not reachable with `NO_ROUTE_TO_DESTINATION`: fix routes (peering, TGW or local).
   - Reachable: the network is fine; go to step 2.
2. **Flow Logs** (ENI of the DB): look for the app's IP.
   - No records: traffic never arrives (DNS, wrong IP, app config).
   - `ACCEPT` records but app still fails: the database or OS firewall rejects, or the DB listens on another port.
   - `REJECT` for requests in one direction: NACL missing ephemeral return ports.
3. **On-host checks**: `ss -ltnp` on DB, `nc -vz db 5432` from the app, application logs.

### Mini scenario 2: investigate a surprise data transfer bill

1. Flow logs with `az-id`, `flow-direction` and `traffic-path` to S3.
2. Athena: sum bytes by `pkt_srcaddr`, `pkt_dstaddr`, `traffic_path`.
3. Large `traffic_path = 2` (internet gateway) from a single instance: a runaway or compromised process, or an unexpected backup to a public endpoint. Large flows between `az-id` values: cross-AZ chatter (shift traffic or co-locate).
4. Fix with VPC endpoints (see [030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md)) or architecture changes.

### Mini scenario 3: detect scanning and exfiltration

- Alarm: more than N `REJECT` records to many distinct ports from one source in 5 minutes (a port scan).
- Alarm: sudden large `egress` bytes from a database subnet.
- Feed S3 logs to GuardDuty-like tools: **Amazon GuardDuty** analyzes VPC flow logs **independently** (you do not need to enable Flow Logs for it to work) and flags suspicious patterns.

### Network Access Analyzer (find what shouldn't be reachable)

Reachability Analyzer asks "can A reach B?" **Network Access Analyzer** asks "show me every path that violates my rule", for example "anything from an internet gateway that can reach resources tagged `Env=prod-db`". You define a **scope** (match conditions) and it returns all matching paths, which is great for audits.

### Traffic Mirroring (when metadata is not enough)

Traffic Mirroring copies **actual packets** from an ENI (supported instance types) to a target (an NLB or another ENI) running a tool like Suricata or Zeek. It is for **deep inspection and forensics** and costs more. Flow Logs tell you that something happened; mirroring tells you what was in it.

### Pricing model

| Feature | Charge |
|---|---|
| **Flow Logs to CloudWatch Logs** | Vended log **ingestion** per GB (tiered) plus CloudWatch storage and query costs |
| **Flow Logs to S3** | Vended log delivery per GB (lower tiers than CloudWatch) plus S3 storage and requests |
| **Flow Logs to Firehose** | Vended log charge plus Firehose ingestion |
| **Reachability Analyzer** | About $0.10 per analysis (path analysis run) |
| **Network Access Analyzer** | Per ENI analyzed per scope |
| **Traffic Mirroring** | Per hour per mirrored ENI |
| **Free** | Creating flow log configurations; no extra network charge or performance hit |

Check the CloudWatch vended logs pricing and VPC pricing pages for numbers. Cost levers: choose S3 over CloudWatch for volume, use `REJECT` or `ACCEPT` filters, use a 10-minute aggregation interval, attach to subnets or ENIs instead of the whole VPC when that is enough, set S3 lifecycle rules (see [046-s3-lifecycle-and-versioning](../../05-storage-and-databases/046-s3-lifecycle-and-versioning/README.md)), and write Parquet.

### Troubleshooting the tools themselves

| Symptom | Likely cause | Fix |
|---|---|---|
| Flow log status `FAILED` | Bucket policy or IAM role missing permission | Fix delivery permissions; for CloudWatch the role trust and `logs:PutLogEvents` |
| No records after 15+ minutes | No traffic, wrong resource, or log destination blocked | Generate traffic; confirm resource and destination; check `describe-flow-logs` |
| `log-status NODATA` | No traffic in that window | Normal |
| Cannot see instance's DNS lookups | Amazon DNS traffic not logged | Enable **Route 53 Resolver query logging** |
| Source IP in records is the NAT or LB | NAT or LB rewrote it | Add `pkt-srcaddr`/`pkt-dstaddr` fields |
| ACCEPT but still failing | NACL return path, OS firewall, app down | Check ephemeral ports 1024-65535, host firewall, listening process |
| Reachability Analyzer says Reachable but connection fails | It checks config only | App not listening, OS firewall, DNS, IAM (for services) |
| Analyzer: "unsupported" component | Some resources or paths are not analyzable | Check the supported-resources list; use Flow Logs instead |
| Athena returns nothing | Partitions not loaded or wrong table location | Add partitions (`MSCK REPAIR TABLE` or partition projection) |
| Logs too expensive | ALL traffic to CloudWatch at VPC level | Move to S3, filter, or reduce scope |

---

## 🔴 Level 3 - Architect: designing with it

### Choosing the right tool

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **VPC Flow Logs to S3** | Cheapest at volume, Athena/Parquet, long retention | Delayed (minutes), needs table setup | Default baseline, audits, cost analysis |
| **Flow Logs to CloudWatch Logs** | Instant Insights queries, metric filters, alarms | Pricier at scale | Targeted, short-retention, alerting on key subnets |
| **Flow Logs to Firehose** | Real-time streaming to SIEM or OpenSearch | More moving parts | Central security data lake or third-party SIEM |
| **Reachability Analyzer** | Fast config-level answer, no traffic, shows blocking component | Not live; no payload or app health | First step for connectivity bugs, change validation |
| **Network Access Analyzer** | Finds unintended access across the estate | Needs scope design | Compliance and segmentation audits |
| **Traffic Mirroring** | Full packet capture | Cost, instance support, volume | Forensics and IDS |
| **Network Manager / Route Analyzer** | TGW route-level reachability and global view | TGW-focused | Hybrid and multi-VPC routing issues |
| **GuardDuty** | Managed threat detection from flow logs, DNS logs, CloudTrail | Detection only, per-usage cost | Baseline threat detection |
| **CloudWatch Network Monitor / Synthetic Monitor** | Active latency and loss probes | Needs probes configured | Hybrid link performance |
| **Packet capture on host (tcpdump)** | Ground truth | Manual, access needed | Deep debugging on one instance |

### Designing a logging architecture (multi-account)

```mermaid
flowchart LR
    A1["Account A VPCs"] -->|"flow logs"| B["Central log-archive account<br/>S3 bucket"]
    A2["Account B VPCs"] -->|"flow logs"| B
    A3["Account C VPCs"] -->|"flow logs"| B
    B --> ATH["Athena + Glue catalog"]
    B --> SIEM["SIEM / OpenSearch"]
```

- Create flow logs in **every VPC** via IaC or an organization-wide automation (AWS Config conformance pack or Control Tower/landing zone, see [128-landing-zone-and-multi-account-strategy](../../16-architecture-and-migration/128-landing-zone-and-multi-account-strategy/README.md)).
- Deliver to a **central S3 bucket** in a log-archive account, encrypted with a KMS key, versioned, with **Object Lock** if you need tamper-proof retention, and a bucket policy allowing the log delivery service from your organization's accounts.
- Use **lifecycle rules**: hot (30-90 days in Standard), then Glacier or expiry per policy.
- Use a **Glue catalog or partition projection** with Hive-compatible partitions by account, region, year, month, day, hour so Athena queries stay cheap.
- Add **detections:** Athena scheduled queries or SIEM rules for scanning, exfiltration, and use of unexpected ports.
- Use a **custom format** consistently across the org so every query works everywhere.

### Operational patterns

1. **Always-on baseline:** VPC-level, `ALL`, S3, 10-minute interval, Parquet. Cheap and complete.
2. **Hot spots:** ENI or subnet-level flow logs with a 1-minute interval to CloudWatch for sensitive tiers and alarms on `REJECT` bursts.
3. **Change validation:** run Reachability Analyzer paths as **tests in CI/CD** after network changes, with saved paths for critical flows (app to DB, app to S3 endpoint, on-prem to app). Fail the pipeline if `NetworkPathFound` is false.
4. **Incident response:** Flow Logs to establish "what talked to the compromised instance", GuardDuty findings, then Traffic Mirroring or host forensics.
5. **Cost allocation:** use `az-id`, `traffic-path`, `pkt-dstaddr` in Athena to spot cross-AZ and internet egress, then remove with endpoints, caching, or topology changes.
6. **Hybrid:** combine Flow Logs, TGW Flow Logs and Network Manager to see traffic across VPN and Direct Connect.

### What these tools do not tell you

| You want to know | Use instead |
|---|---|
| The content of a request | Traffic Mirroring, app logs, load balancer access logs |
| DNS queries from instances | Route 53 Resolver query logs |
| API calls to AWS | CloudTrail (see [092-cloudtrail](../../10-observability/092-cloudtrail/README.md)) |
| Whether the app is healthy | Health checks, synthetic monitoring |
| Latency and packet loss | CloudWatch Network Monitor, Synthetic Monitor |
| IAM or resource-policy denials | CloudTrail and policy simulators |
| Reachability through third-party appliances (some) | Flow Logs and appliance logs |

### Security and IAM

- **Flow logs are sensitive:** they reveal your network layout and who talks to what. Restrict read access (least privilege), use KMS encryption, and block public access on buckets.
- **Tamper resistance:** central account, S3 Object Lock or bucket policies denying delete, and separate roles for writing and reading. Prevent teams from deleting their own flow logs with an **SCP** denying `ec2:DeleteFlowLogs` (and `ec2:CreateFlowLogs` exceptions as needed) outside a security role.
- **Detect disabling:** AWS Config rule `vpc-flow-logs-enabled` and an alert on `DeleteFlowLogs` in CloudTrail.
- **IAM for Reachability Analyzer:** the user needs `ec2:CreateNetworkInsightsPath`, `ec2:StartNetworkInsightsAnalysis` and read permissions for the resources analyzed. Use tag conditions to limit scope. Its results reveal topology, so treat them as sensitive.
- **Delivery roles:** a CloudWatch delivery role should allow only `logs:CreateLogStream` and `logs:PutLogEvents` on the specific log group.
- **Privacy and retention:** IP addresses can be personal data under some regulations. Set retention policies consistent with your legal rules.
- **Cross-account delivery:** the bucket policy must allow `delivery.logs.amazonaws.com` with a condition on `aws:SourceAccount` (or org ID) to avoid the confused-deputy problem.

### Quotas and limits (defaults; check Service Quotas)

| Item | Typical default |
|---|---|
| Flow logs per resource (VPC, subnet, ENI) | 10 |
| Aggregation interval | 60 s or 600 s |
| Tags per flow log | 50 |
| Reachability Analyzer paths per region | 1,000 |
| Concurrent analyses per region | 50 (approx) |
| Flow log delivery latency | Typically within about 5-15 minutes (S3) |
| Flow logs for traffic from the instance metadata service, DNS, DHCP, Windows licensing, time sync | **Not captured** |

### Cost levers (summary)

- Prefer **S3 + Parquet + Athena** for the baseline.
- Use **CloudWatch** only for narrow, alert-driven scopes.
- Apply **traffic type filters** for special-purpose logs.
- Use a **10-minute interval** unless you truly need near-real-time.
- Choose only the **fields** you need (smaller records).
- Apply **S3 lifecycle** and Glacier for long retention.
- Don't run analyses in a loop; each costs about $0.10.
- Consider **sampling-based or targeted** capture for high-volume subnets.

### When NOT to use

- **Flow Logs** as a real-time detection engine (they lag); use GuardDuty, WAF logs, host agents.
- **Flow Logs** to inspect application behavior (no payloads).
- **Reachability Analyzer** to diagnose an application that is down, or as proof of security (it does not model every possible component, and does not test the OS firewall).
- **Traffic Mirroring** on everything (cost and volume).

### Equivalents in other clouds

| AWS | Google Cloud | Azure |
|---|---|---|
| VPC Flow Logs | VPC Flow Logs | NSG flow logs / VNet flow logs |
| Reachability Analyzer | Connectivity Tests (Network Intelligence Center) | Network Watcher Connection troubleshoot / Next hop / IP flow verify |
| Network Access Analyzer | Firewall Insights / Policy Analyzer | Network Watcher and Defender for Cloud |
| Traffic Mirroring | Packet Mirroring | Network Watcher packet capture / vTAP |

### Anti-patterns

- No flow logs until an incident happens (you cannot get the past back).
- Everything to CloudWatch at VPC level with indefinite retention (bill shock).
- Default format only, then wishing for `pkt-srcaddr` and `traffic-path`.
- Believing "Reachable" means the app works.
- Using Reachability Analyzer as the only security check.
- No central bucket, so each account hides its own logs.
- Letting developers delete flow logs.
- Reading raw files by hand instead of using Athena.

---

## 🌍 Real-world example

**Story: an online retailer** gets a cost alert: data transfer charges rose 40% in a month. In the same week, the security team notices strange traffic to port 6379.

```mermaid
flowchart LR
    V["Prod VPC flow logs<br/>custom format"] --> S3["S3 Parquet<br/>partitioned by day"]
    S3 --> ATH["Athena queries"]
    ATH --> F1["Finding 1:<br/>cross-AZ chatter"]
    ATH --> F2["Finding 2:<br/>REJECT bursts to 6379"]
    RA["Reachability Analyzer<br/>in CI"] --> CHG["Network changes validated"]
```

Reasoning and numbers:

- VPC-level flow logs to S3 in Parquet, 10-minute interval, about 150 GB per month raw, a few dollars to store and a few cents per Athena query after partitioning.
- Athena grouped bytes by `az-id`: a cache cluster in AZ a served app servers in AZ b and c, which produced about 60 TB a month of cross-AZ traffic. Moving to one replica per AZ and AZ-aware client routing cut inter-AZ charges by roughly 70%.
- The port 6379 (Redis) `REJECT` records came from one external IP scanning, proving the security group worked. An alarm now fires if one source hits more than 20 distinct ports in 5 minutes.
- A one-off Reachability Analyzer run found why a new microservice could not reach Redis: the route table in its subnet pointed the cache CIDR at a peering that had been deleted (`NO_ROUTE_TO_DESTINATION`). It took 30 seconds instead of an afternoon.
- The team added saved paths (app to Redis, app to RDS, app to S3 endpoint) as post-deploy tests in the pipeline, each costing $0.10 per run.

---

## 🧹 Clean up

Flow log configurations cost nothing themselves, but delivered logs and stored data do.

```bash
# 1. Delete flow logs
aws ec2 delete-flow-logs --flow-log-ids fl-0123456789abcdef0

# 2. Delete saved Reachability Analyzer paths and analyses
aws ec2 delete-network-insights-analysis --network-insights-analysis-id nia-0123456789abcdef0
aws ec2 delete-network-insights-path --network-insights-path-id nip-0123456789abcdef0

# 3. Empty and delete the log bucket
aws s3 rm s3://my-flowlogs-bucket-123 --recursive
aws s3 rb s3://my-flowlogs-bucket-123
```

If you used CloudWatch Logs, delete the log group (`aws logs delete-log-group --log-group-name <name>`) and the IAM delivery role. Drop Athena tables and the query result bucket if you made them.

---

## ⚠️ Common mistakes

- Expecting flow logs in real time (they arrive in minutes).
- Expecting payloads in flow logs.
- Using the default format and missing `pkt-srcaddr`, `traffic-path` and `flow-direction`.
- Sending high volume to CloudWatch Logs and getting a surprise bill.
- Forgetting the bucket policy or IAM role, leaving the flow log in `FAILED`.
- Treating "Reachable" in Reachability Analyzer as "the app works".
- Forgetting NACLs are stateless and need return ports.
- Not enabling flow logs before an incident.
- Letting any user delete flow logs.
- Not partitioning S3 data, making Athena scans slow and costly.

---

## ✅ Check yourself

**Beginner**

1. What does a flow log record contain, and what does it not contain?
2. What does `REJECT` mean?
3. What does Reachability Analyzer actually do, and does it send packets?

<details><summary>Answers</summary>

1. It contains metadata: source and destination IPs and ports, protocol, packets, bytes, time window and ACCEPT/REJECT. It does not contain packet contents (payloads).
2. A security group or network ACL blocked the traffic.
3. It analyzes your network configuration (security groups, NACLs, routes, gateways, and more) to decide whether a path exists and which component blocks it. It does not send any packets.

</details>

**Architect**

4. Design organization-wide flow logging that is cheap, queryable and tamper-resistant.
5. Reachability Analyzer says Reachable but the app times out. What do you check next?

<details><summary>Answers</summary>

4. VPC-level flow logs in every account (IaC or organization automation), `ALL` traffic, custom format with `pkt-srcaddr`, `flow-direction`, `traffic-path`, `az-id`, delivered as Parquet with Hive partitions to a central log-archive S3 bucket with KMS encryption and Object Lock, lifecycle rules, an Athena/Glue catalog, an SCP denying deletion of flow logs, and Config rule plus CloudTrail alerts if they are disabled. Add CloudWatch only for narrow alert scopes.
5. Things the analyzer does not model: the application listening on the right port, OS or host firewall, DNS resolution, health of the service, NACL behavior outside the simulated path, security appliances. Look at Flow Logs for ACCEPT/REJECT records at the destination ENI, `ss -ltnp` on the host, `nc` from the source, and app logs.

</details>

---

## 🎤 Interview questions

<details><summary>1. How do VPC Flow Logs work and what are their limits?</summary>

They sample metadata of IP traffic at the ENI level (no agent), aggregate it over 1 or 10 minutes, and publish it to CloudWatch Logs, S3 or Firehose. They show ACCEPT/REJECT and counts, but no payloads, are delayed by minutes, and exclude traffic such as Amazon DNS, instance metadata, DHCP and Time Sync.

</details>

<details><summary>2. How would you find who is generating the most internet egress?</summary>

Enable flow logs with `pkt-srcaddr`, `flow-direction` and `traffic-path` to S3, query in Athena for egress via the internet gateway or NAT grouped by source, and then fix using endpoints or architecture changes.

</details>

<details><summary>3. When do you use Reachability Analyzer rather than Flow Logs?</summary>

Reachability Analyzer for quick configuration-level answers before or without traffic (new rules, new routes, "why can't A reach B?"). Flow Logs for what actually happened over time, including attacks and unexpected traffic.

</details>

<details><summary>4. A security group allows the traffic and flow logs show ACCEPT, yet users report failures. What next?</summary>

The network is allowing packets; investigate the application (listening port, crashes), the OS firewall, DNS, health checks, return path or NACL ephemeral ports, and server-side logs. Use Traffic Mirroring or tcpdump if you need packet-level detail.

</details>

<details><summary>5. How do you keep flow logging cost under control?</summary>

Deliver to S3 as Parquet, partition data, filter by traffic type when full capture is not needed, use 10-minute intervals, limit fields, apply lifecycle rules, and reserve CloudWatch Logs for narrow alerting scopes.

</details>

<details><summary>6. How do you prove segmentation between environments?</summary>

Use Network Access Analyzer with scopes that describe forbidden paths (for example internet gateway to database tier or dev to prod), plus Reachability Analyzer tests for the allowed paths, and flow log queries showing no accepted flows across the boundary.

</details>

---

## 📚 Official docs

- [Logging IP traffic using VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
- [Flow log records (fields)](https://docs.aws.amazon.com/vpc/latest/userguide/flow-log-records.html)
- [What is Reachability Analyzer?](https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html)
- [What is Network Access Analyzer?](https://docs.aws.amazon.com/vpc/latest/network-access-analyzer/what-is-vaa.html)
- [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)
- [aws ec2 create-flow-logs](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-flow-logs.html)

---

## 🔗 Related topics

- Previous: [032-direct-connect](../032-direct-connect/README.md)
- Next: [034-ec2](../../04-compute/034-ec2/README.md)
- Related: [023-security-groups-and-nacls](../023-security-groups-and-nacls/README.md)
- Related: [089-cloudwatch-logs-and-insights](../../10-observability/089-cloudwatch-logs-and-insights/README.md)
- Related: [092-cloudtrail](../../10-observability/092-cloudtrail/README.md)
- Related: [108-athena-and-glue](../../13-data-and-analytics/108-athena-and-glue/README.md)
