# 025. Route 53

> Route 53 is AWS's DNS service: it turns names like www.example.com into IP addresses, routes users to the best endpoint, checks health, and can register domains.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** About 0.50 USD per month for one hosted zone (zones deleted within 12 hours of creation are not charged, per the pricing page); a few cents otherwise. Delete the zone at the end.

## 🧠 In plain English (real-world analogy)

Think of the **phone book plus a smart receptionist**.

- You know a company by name ("Acme Pizza"). Your phone needs a number. The **phone book** (DNS) looks the name up.
- Route 53 is a phone book that you **write yourself**. You say: "Acme Pizza = 192.0.2.10".
- It is also a **smart receptionist**. Before giving out a number, it can check: "Is the downtown shop open? No? Give the uptown number instead." It can also say, "For callers from Europe, give the Dublin number."
- And it can be the **registrar**, the office where you buy the name in the first place.

| Analogy | Route 53 term |
|---|---|
| Phone book | DNS |
| Your own section of the book | Hosted zone |
| One line "name = number" | Record |
| Receptionist rules ("closest shop", "if closed, use backup") | Routing policy and health checks |
| Buying the business name | Domain registration |
| Internal staff directory (not public) | Private hosted zone |
| "Port 53" | DNS uses port 53, hence the name |

**Where the analogy breaks:** DNS answers are **cached** by many computers along the way for a time called the TTL. A change you make is not seen instantly everywhere, unlike changing one phone book in one room.

## 🤔 Why does this exist?

- **People remember names, computers use numbers.** Without DNS you would type `203.0.113.9`.
- **Servers move.** When you replace a server or move to a new load balancer, the name stays the same and only the record changes.
- **Global traffic needs steering.** Send users to the closest Region, split traffic 90/10 for a canary release, or fail over to a backup site when the main one is down.
- **DNS is critical.** If DNS is down, everything looks down. Route 53 is built for very high availability (AWS advertises a 100 percent availability SLA for the Route 53 DNS data plane; read the SLA page for the exact terms).
- **Private names inside your network.** Servers need names like `db.internal` that outsiders cannot resolve.

## ⚡ In one minute

- Route 53 does **four jobs**: domain registration, DNS hosting (hosted zones and records), health checking, and VPC DNS resolution (Resolver).
- A **hosted zone** holds the records for one domain. **Public** zones answer the internet. **Private** zones answer only inside chosen VPCs.
- An **alias record** is a Route 53 extension that points a name (even the bare domain `example.com`) at an AWS resource such as a load balancer, CloudFront or S3 website. Alias queries to supported AWS targets are free.
- **Routing policies**: simple, weighted, latency, failover, geolocation, geoproximity, IP-based, multivalue answer, and AZ-affinity.
- **Health checks** let Route 53 stop returning unhealthy endpoints.
- Changing records is fast inside Route 53, but **TTL and caching** decide how fast the world sees it.
- Pricing is per hosted zone per month plus per million queries. See the pricing page.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| DNS | The internet's naming system: name to IP address. |
| Domain | A name you own, like `example.com`. |
| Registrar | The company that sells you the domain. Route 53 can be one. |
| Hosted zone | A container for the DNS records of one domain. |
| Name servers (NS) | The four servers Route 53 assigns to answer for your zone. |
| Record (resource record set) | One DNS entry. |
| A / AAAA | Name to IPv4 / IPv6 address. |
| CNAME | Name to another name. Not allowed at the zone apex (`example.com`). |
| Alias | Route 53-specific record type that points at an AWS resource. Allowed at the apex. |
| MX / TXT | Mail servers / free text (used for email security and domain verification). |
| NS / SOA | Which servers are in charge / zone administration data. |
| TTL | Time to live: how many seconds resolvers may cache an answer. |
| Apex (root) | The bare domain, `example.com`, with no `www.` in front. |
| Routing policy | The rule that decides which answer to give. |
| Health check | A probe Route 53 runs against an endpoint to see if it is healthy. |
| Resolver | The VPC's built-in DNS (the `.2` address) and its endpoints for hybrid DNS. |
| DNSSEC | Digital signatures that let resolvers verify DNS answers are authentic. |

## 🟢 Level 1 - Beginner: the basics

### What happens when someone visits www.example.com

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Recursive resolver (ISP or 8.8.8.8)
    participant Root as Root and .com servers
    participant R53 as Route 53 name servers
    B->>R: Where is www.example.com?
    R->>Root: Who is in charge of example.com?
    Root-->>R: These four Route 53 name servers
    R->>R53: What is www.example.com?
    R53-->>R: 203.0.113.9 (TTL 300)
    R-->>B: 203.0.113.9
    B->>B: Connects to 203.0.113.9
```

Steps in words:

1. Your browser asks a **resolver** (usually your ISP's).
2. The resolver walks down: root servers, then `.com`, which says "example.com is handled by these four Route 53 name servers".
3. Route 53 answers from your hosted zone.
4. The resolver caches the answer for the TTL and tells the browser.

### The records you will use most

| Type | Example | Meaning |
|---|---|---|
| A | `www.example.com -> 203.0.113.9` | Name to IPv4 |
| AAAA | `www.example.com -> 2001:db8::1` | Name to IPv6 |
| CNAME | `blog.example.com -> example.wordpress.com` | Name to another name |
| Alias (A or AAAA) | `example.com -> my-alb-123.us-east-1.elb.amazonaws.com` | Name to an AWS resource, works at the apex |
| MX | `example.com -> 10 mail.example.com` | Where email goes |
| TXT | `example.com -> "v=spf1 include:amazonses.com ~all"` | Email policy, domain proof |

### Alias vs CNAME

| | CNAME | Alias |
|---|---|---|
| Works at zone apex (`example.com`) | No | Yes |
| Costs for queries | Normal query price | Free when pointing to supported AWS targets (ELB, CloudFront, API Gateway, S3 website endpoint, etc.) |
| Works for non-AWS targets | Yes | No (targets are AWS resources or other records in the same zone) |
| Tracks changes to the target's IPs | Yes | Yes (AWS keeps it updated) |

Rule: for AWS targets, **use an alias**.

### First hands-on: make a hosted zone and a record

**Region note:** Route 53 is a global service. There is no Region to pick, although the Console shows "Global". CLI examples use `us-east-1` by default for the endpoint. **Cost:** a hosted zone costs about 0.50 USD per month (prorated is not applied; but zones deleted within 12 hours are free). Our lab keeps it for minutes.

We use the reserved example name `example.com`. You do **not** own it, so no one on the internet will ever ask your zone about it. But Route 53 will happily answer test queries directly, which is perfect for learning. (If you own a real domain, use that instead.)

**Console steps**

1. Open **Route 53 -> Hosted zones -> Create hosted zone**.
2. Domain name: `example.com`. Type: **Public hosted zone**. Choose **Create hosted zone**.
3. Note the **NS** record. It lists four name servers.
4. Choose **Create record**. Record name: `www`. Type **A**. Value `203.0.113.9`. TTL `300`. Choose **Create records**.

**CLI**

```bash
# Create the zone (caller-reference must be unique per request)
aws route53 create-hosted-zone --name example.com \
  --caller-reference "lab-$(date +%s)" \
  --query 'HostedZone.Id' --output text
# /hostedzone/Z0123456789ABCDEFGHIJ

ZONE_ID=Z0123456789ABCDEFGHIJ   # use your own id (without /hostedzone/)

cat > /tmp/create-www.json <<'EOF'
{
  "Comment": "Add www A record",
  "Changes": [
    {
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [ { "Value": "203.0.113.9" } ]
      }
    }
  ]
}
EOF

aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID --change-batch file:///tmp/create-www.json
```

Ask Route 53 directly what it would answer:

```bash
aws route53 test-dns-answer --hosted-zone-id $ZONE_ID \
  --record-name www.example.com --record-type A
```

✅ You should see something like:

```json
{
    "Nameserver": "ns-123.awsdns-15.com",
    "RecordName": "www.example.com",
    "RecordType": "A",
    "RecordData": [ "203.0.113.9" ],
    "ResponseCode": "NOERROR",
    "Protocol": "UDP"
}
```

You can also query a name server directly: `dig @ns-123.awsdns-15.com www.example.com +short` (use one of your zone's own NS values).

**What just happened?** You created a private section of the "phone book" and wrote one line in it. Route 53 assigned four name servers to your zone and will answer for any name in it. Nobody on the internet is asking because `example.com` is not delegated to your servers. To make a real domain use your zone, you copy the four NS values into the registrar's settings for that domain. If you register the domain **with** Route 53, it does this for you.

## 🟡 Level 2 - Practitioner: using it for real

### Mini scenario 1: point the apex and www at a load balancer

You own `shop-example-123.com` (a real one you registered). You have an ALB.

```bash
ALB_DNS=my-alb-1234567890.us-east-1.elb.amazonaws.com
ALB_ZONE=Z35SXDOTRQ7X7K        # the ALB's own hosted zone id (get it from describe-load-balancers)

aws elbv2 describe-load-balancers --names my-alb \
  --query 'LoadBalancers[0].[DNSName,CanonicalHostedZoneId]' --output text
```

Create an **alias** for the apex:

```json
{
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "shop-example-123.com",
        "Type": "A",
        "AliasTarget": {
          "HostedZoneId": "Z35SXDOTRQ7X7K",
          "DNSName": "my-alb-1234567890.us-east-1.elb.amazonaws.com",
          "EvaluateTargetHealth": true
        }
      }
    }
  ]
}
```

`UPSERT` means "create or replace". `EvaluateTargetHealth: true` lets Route 53 treat the alias as unhealthy if the target's health is bad (useful with failover). The `HostedZoneId` inside `AliasTarget` is the **target's** zone id (for ELBs, the `CanonicalHostedZoneId` value), not your zone.

Add the same for `www`. Aliases to ELBs cost nothing per query.

### Routing policies at a glance

| Policy | Idea | Use it for |
|---|---|---|
| Simple | One answer (or a list, all returned) | Single resource |
| Weighted | Split by weight (for example 90/10) | Canary releases, gradual migrations |
| Latency | Send to the Region with lowest latency for the user | Multi-Region apps |
| Failover | Primary answers while healthy, else secondary | Active-passive DR |
| Geolocation | By user's country or continent | Legal or language rules, content licensing |
| Geoproximity | By distance, with a bias you can tune | Shift load between sites |
| IP-based | By the client's IP range (CIDR) | Route known ISPs or networks |
| Multivalue answer | Up to 8 healthy records returned at random | Cheap client-side balancing with health checks |
| AZ-affinity | Prefer endpoints in the same AZ/zone group/Region as the query | Reduce cross-AZ traffic for VPC clients (see docs) |

(The list matches the AWS "Choosing a routing policy" page. Check that page for newer additions.)

### Mini scenario 2: weighted canary (90/10)

Both records have the same name and type, with different `SetIdentifier` values and weights:

```json
{
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.shop-example-123.com", "Type": "A",
        "SetIdentifier": "v1-stable", "Weight": 90, "TTL": 60,
        "ResourceRecords": [ { "Value": "203.0.113.10" } ]
      }
    },
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.shop-example-123.com", "Type": "A",
        "SetIdentifier": "v2-canary", "Weight": 10, "TTL": 60,
        "ResourceRecords": [ { "Value": "203.0.113.20" } ]
      }
    }
  ]
}
```

Roughly 1 in 10 lookups returns the canary. Weight 0 stops sending traffic. Use a short TTL (60 seconds) so changes take effect quickly. Remember that large resolvers cache, so the split is across lookups, not requests.

### Mini scenario 3: active-passive failover with a health check

```bash
# A health check that probes the primary every 30 seconds
aws route53 create-health-check --caller-reference "hc-$(date +%s)" \
  --health-check-config '{
    "IPAddress": "203.0.113.10",
    "Port": 443,
    "Type": "HTTPS",
    "ResourcePath": "/health",
    "RequestInterval": 30,
    "FailureThreshold": 3
  }'
```

Then two records for `app.shop-example-123.com`:

| Record | Failover | Health check | Value |
|---|---|---|---|
| primary | PRIMARY | the one above | 203.0.113.10 |
| secondary | SECONDARY | none needed | 198.51.100.50 (a static "sorry, we are down" site on S3/CloudFront, or the DR site) |

If three probes in a row fail, Route 53 stops returning the primary and returns the secondary. Time to recover from the user's view is roughly the health-check detection time plus the TTL. With a 30 second interval, 3 failures, and 60 second TTL that is on the order of two to three minutes. Fast-interval checks (10 seconds) cost extra.

### Mini scenario 4: private hosted zone for internal names

Servers should call `db.corp.internal`, not an IP address.

```bash
aws route53 create-hosted-zone --name corp.internal \
  --vpc VPCRegion=us-east-1,VPCId=vpc-0abc1234def567890 \
  --caller-reference "priv-$(date +%s)" \
  --hosted-zone-config Comment="internal names",PrivateZone=true
```

Requirements: the VPC must have **DNS hostnames** and **DNS resolution** enabled (`enableDnsHostnames`, `enableDnsSupport`). Associate more VPCs with `aws route53 associate-vpc-with-hosted-zone`. Names resolve only from associated VPCs.

If you have a public and a private zone with the same name, queries from inside the VPC use the private zone (split-horizon DNS). Names that exist only in the public zone will **not** be found from inside unless you also add them to the private zone. This surprises many people.

### Mini scenario 5: hybrid DNS with Resolver endpoints

On-premises servers must resolve `db.corp.internal`, and VPC servers must resolve `files.office.local`.

| Direction | You create | Rule |
|---|---|---|
| On-premises asks AWS | **Inbound Resolver endpoint** (ENIs in your VPC) | On-premises DNS forwards `corp.internal` to those IPs |
| AWS asks on-premises | **Outbound Resolver endpoint** plus a **forwarding rule** | `office.local` forwards to the on-premises DNS IPs |

Each endpoint uses ENIs in at least two AZs and has an hourly charge per ENI plus per-query charges (see pricing page). Share rules across accounts with AWS Resource Access Manager (RAM).

### Domain registration

In the Console: **Route 53 -> Registered domains -> Register domains**. You pick a name, pay the annual fee (varies by TLD), and Route 53 creates a matching hosted zone. Turn on **auto-renew** and **transfer lock**. Contact-email verification is required by ICANN rules. Do not let a domain expire: an expired name can be taken by someone else.

### Other features you should know

| Feature | What it does |
|---|---|
| DNSSEC signing | Signs your public zone so resolvers can verify answers (needs a KMS key in `us-east-1`) |
| Resolver query logging | Logs every DNS query from your VPCs to CloudWatch Logs, S3 or Firehose |
| Route 53 Resolver DNS Firewall | Block or allow lookups by domain list (stop malware phoning home) |
| Traffic flow | Visual editor for complex routing trees |
| Application Recovery Controller | Routing controls and readiness checks for disciplined failover |
| CNAME flattening via Alias | Not a separate feature: just use alias at the apex |

### Pricing model (figures from the Route 53 pricing page when written; verify before budgeting)

| Item | How it is charged |
|---|---|
| Hosted zone | 0.50 USD per month for the first 25 zones, less beyond. Not prorated. Deleted within 12 hours of creation: not charged |
| Standard queries (public zones) | About 0.40 USD per million for the first billion per month |
| Latency, geo, IP-based queries | Somewhat higher per million |
| Alias queries to supported AWS targets | Free |
| Health checks | Per check per month, with extra for options (HTTPS, string match, fast interval). AWS endpoint checks are cheaper than non-AWS |
| Resolver endpoints | Per ENI per hour, plus per million queries through them |
| Domain registration | Annual, depends on the TLD |

### Monitoring and troubleshooting

- **CloudWatch metrics:** `HealthCheckStatus` and `HealthCheckPercentageHealthy` for health checks (in `us-east-1`). Query-count metrics exist for zones. Set alarms on health checks.
- **Resolver query logs:** see exactly what your VPC asked.
- Always test with `dig` or `nslookup`, and directly against your zone's name servers to bypass caches.

| Symptom | Likely cause | Fix |
|---|---|---|
| Domain does not resolve at all | The registrar's NS records do not match the hosted zone's four NS values | Copy the zone's NS values to the registrar |
| Works for you, not for others (or vice versa) | Cached old answer, TTL not expired | Wait for TTL, lower TTL before planned changes |
| `NXDOMAIN` inside the VPC for a public name | A private zone with the same name hides the public one | Add the record to the private zone too |
| `InvalidChangeBatch: ... already exists` | Used CREATE for an existing record | Use UPSERT |
| `InvalidChangeBatch: RRSet of type CNAME with DNS name example.com is not permitted at apex` | CNAME at the apex | Use an alias A record |
| Failover never triggers | Health check cannot reach the endpoint (firewall), or the endpoint's SG blocks Route 53 checker IPs | Allow Route 53 health checker IP ranges (published by AWS) |
| Private zone name not resolving | VPC not associated, or DNS support/hostnames disabled | Associate the VPC and enable DNS settings |

## 🔴 Level 3 - Architect: designing with it

### Design patterns

| Pattern | Idea | Notes |
|---|---|---|
| Alias to regional ALB/NLB | Name to load balancer | Default for web apps |
| Alias to CloudFront | Name to CDN distribution | For global static or dynamic acceleration |
| Latency routing across Regions | One record per Region, each with health check | Active-active multi-Region |
| Failover primary/secondary | Primary Region plus warm/cold DR | Cheap DR; test it |
| Weighted for migrations | Shift 1, 10, 50, 100 percent | Combine with low TTL |
| Geolocation for compliance | Serve EU users from EU stack | Add a default record for unmatched locations |
| Split-horizon DNS | Public zone for the world, private zone for inside | Plan which records live where |
| Multi-account DNS | Central DNS account owns the zones; app accounts get delegated subzones or private-zone associations | Reduces sprawl; use RAM for Resolver rules |
| Delegated subdomain | `prod.example.com` zone in the prod account; parent has NS records for it | Clear ownership and blast radius |

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Route 53 failover | Simple, cheap, native health checks | Bound by TTL and resolver caching; clients may ignore TTL | DR where minutes are acceptable |
| Route 53 latency routing | Easy multi-Region steering | Latency is a measured estimate, not per-request; DNS-level only | Active-active apps |
| Global Accelerator (see [027-cloudfront-and-global-accelerator](../027-cloudfront-and-global-accelerator/README.md)) | Static anycast IPs, fast failover not bound by DNS caching | Extra hourly and data fees | Need fast failover, fixed IPs, or non-HTTP protocols |
| CloudFront in front | Caching and failover at the edge (origin groups) | Only for HTTP(S) content | Web content with global users |
| Weighted routing for canary | Trivial to set up | Coarse, cached, not per user | Quick gradual shifts |
| Third-party DNS (e.g. another provider) | Multi-provider redundancy | Loses alias and AWS integrations | Multi-cloud or vendor-diversity mandate |

### HA, DR and SLA

- Route 53's public DNS is a global anycast system with name servers spread across four TLDs ("awsdns-xx.com/.net/.org/.co.uk"), designed for very high availability. The Route 53 SLA is published separately: read it for the exact terms and credits.
- **The data plane vs control plane.** In a Regional failure, do not depend on **changing** records (control plane, which lives in `us-east-1`). Depend on **pre-configured** health checks and failover records (data plane) that act automatically. For disciplined, rehearsed failovers at scale, look at Application Recovery Controller routing controls.
- TTL is a trade-off: low TTL (30-60 s) means fast change but more queries (higher cost, more load); high TTL (hours) means fewer queries but slow changes. Lower the TTL **before** a planned migration, not during.
- Health check design: check something meaningful (`/health` that tests dependencies) but avoid making it so strict that a minor dependency blip marks you down. Use **calculated health checks** to combine several checks, and **CloudWatch alarm based** checks to watch private resources.
- Some clients and resolvers ignore low TTLs. Plan for stragglers.

### Security and IAM

- Registrar lock and **domain transfer lock** on. Use MFA on the account that owns domains. Domain hijacking is a real risk.
- Restrict `route53:ChangeResourceRecordSets` with IAM. You can limit by hosted zone and even by record name and type using the `route53:ChangeResourceRecordSetsNormalizedRecordNames` condition keys (see docs).
- Watch for **dangling DNS** (subdomain takeover): a CNAME or alias pointing to a deleted S3 website, CloudFront distribution or Elastic Beanstalk environment can be claimed by an attacker. Remove records when you delete resources.
- Enable **DNSSEC signing** for sensitive public zones (manage keys in KMS, mind rollover and the DS record at the registrar).
- Use **Resolver DNS Firewall** to block known-bad domains and restrict outbound DNS from VPCs. Turn on **Resolver query logging** for investigations.
- Do not expose internal names publicly. Keep them in private zones.
- Log changes with CloudTrail (Route 53 events are in `us-east-1`).

### Cost levers

| Lever | Effect |
|---|---|
| Use alias records to AWS targets | Query cost zero |
| Delete unused hosted zones | 0.50 USD each per month adds up across many accounts |
| Raise TTLs where safe | Fewer billable queries |
| Prefer standard over latency/geo policies if you do not need them | Lower per-query price |
| Right-size health checks (AWS-endpoint checks, avoid optional features unless needed) | Fewer per-check fees |
| Consolidate Resolver endpoints (share rules with RAM) | Per-ENI hourly fees |
| Avoid advanced hosted zone tier unless needed | Extra per-zone fee |

### Quotas and limits (defaults; check Service Quotas and the docs)

- Hosted zones per account: 500 by default (adjustable). Records per zone: 10,000 by default for standard zones (adjustable; the pricing page mentions more for the advanced tier).
- Health checks per account: 200 by default (adjustable).
- DNS queries per second to the Route 53 Resolver per network interface: 1,024 packets per second per ENI from an EC2 instance (not adjustable, from the VPC quotas page). Heavy DNS workloads on one instance can hit this, so use local caching.
- Domain registrations: the pricing page notes a default limit of 20 domains per account.

### When NOT to use Route 53 alone

- You need **instant** failover regardless of caching: add Global Accelerator, CloudFront with origin failover, or a load balancer layer.
- You need request-level routing (headers, paths, cookies): use an ALB or API Gateway, not DNS.
- Strict multi-provider DNS redundancy rules: pair Route 53 with a second provider.
- Pure internal service discovery with fast scaling: consider Cloud Map or ECS Service Connect in addition.

### Alternatives and equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| Route 53 public zones | Cloud DNS (public) | Azure DNS |
| Route 53 private zones | Cloud DNS private zones | Azure Private DNS |
| Resolver endpoints | Cloud DNS inbound/outbound forwarding | Azure DNS Private Resolver |
| Health-check failover | Cloud DNS routing policies with health checks | Traffic Manager |
| Latency/geo routing | Cloud DNS routing policies | Traffic Manager / Front Door |
| Domain registration | Cloud Domains | App Service Domains |

See [the GCP sibling repo](../../../GCP-HyperScaler/README.md).

### Anti-patterns

- CNAME to an ALB when an alias is available (extra cost, no apex support).
- Huge TTLs right before a planned migration.
- A failover design that has never been tested.
- Health checks that only test TCP while the app is broken.
- Leaving old records pointing at deleted resources (subdomain takeover).
- One hosted zone per tiny experiment, never deleted.
- Putting internal hostnames in public zones.
- Relying on control-plane changes during a Regional outage.
- Letting a domain expire or sit without a transfer lock.

## 🌍 Real-world example

**Story:** "Lumen Learning" runs a video-lesson site for students in the US and Europe. Their original setup: one server in Virginia, one `A` record with a 24 hour TTL. A hardware failure meant 6 hours of downtime because users' resolvers kept the dead IP and the team could not change it quickly.

**New design:**

1. Domain `lumen-example.com` registered in Route 53, hosted zone in a central DNS account.
2. Two stacks: ALB in `us-east-1` and ALB in `eu-west-1`.
3. Latency alias records for `app.lumen-example.com`, one per Region, each with `EvaluateTargetHealth` and a Route 53 health check on `/health`.
4. TTL on non-alias records lowered to 60 seconds. Alias records use the alias target's TTL behavior.
5. The apex (`lumen-example.com`) is an alias to a CloudFront distribution serving the marketing site (alias queries to CloudFront are free).
6. A private zone `lumen.internal` for databases and queues, associated with VPCs in both Regions.
7. DNSSEC enabled for the public zone, transfer lock on, and CloudTrail alarms on `ChangeResourceRecordSets` outside deployments.

```mermaid
flowchart TD
    U1["Student in New York"] --> R53["Route 53 latency policy"]
    U2["Student in Berlin"] --> R53
    R53 -->|"closest healthy"| A1["ALB us-east-1"]
    R53 -->|"closest healthy"| A2["ALB eu-west-1"]
    HC["Health checks"] -.-> A1
    HC -.-> A2
    A1 --> DB1[("DB us-east-1")]
    A2 --> DB2[("DB eu-west-1")]
```

**Numbers (illustrative):** round-trip time for European students fell from about 130 ms to about 25 ms. When the Virginia ALB was deliberately failed in a game day, US traffic moved to Ireland in about 2.5 minutes (3 failed probes at 30 seconds plus resolver caching), with a modest latency increase. Route 53 cost for the whole thing: a few dozen dollars per month (a couple of zones, a handful of health checks, and queries).

**Reasoning:** DNS-level steering is cheap and simple. The team accepted a few minutes of failover time. They did not need Global Accelerator because the app is plain HTTPS, though they noted it as the next step if they needed faster failover.

## 🧹 Clean up

Delete all records except NS and SOA before deleting a zone.

```bash
# Delete the www record (use the same values as when you created it)
cat > /tmp/delete-www.json <<'EOF'
{
  "Changes": [
    {
      "Action": "DELETE",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [ { "Value": "203.0.113.9" } ]
      }
    }
  ]
}
EOF
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch file:///tmp/delete-www.json

# Delete the hosted zone
aws route53 delete-hosted-zone --id $ZONE_ID

# If you made health checks
aws route53 list-health-checks --query 'HealthChecks[].Id'
aws route53 delete-health-check --health-check-id <id>
```

Also delete any Resolver endpoints (they bill hourly) in the **Route 53 -> Resolver** console. Domain registrations cannot be refunded after the grace window, and they renew yearly: turn off auto-renew if you registered a throwaway name.

Verify: `aws route53 list-hosted-zones --query 'HostedZones[].Name'` should not show your lab zone.

## ⚠️ Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Not updating the registrar's NS records | Zone never receives queries | Copy the four NS values to the registrar |
| CNAME at the apex | Not allowed, or breaks mail | Alias record |
| Long TTL before a migration | Users stuck on old IP | Lower TTL days ahead |
| Public and private zone of the same name, missing records | `NXDOMAIN` inside the VPC | Mirror needed records |
| Failover without testing | Surprises in a real outage | Game days |
| Health check blocked by a firewall | Healthy endpoint marked down | Allow Route 53 checker ranges |
| Dangling records after deleting resources | Subdomain takeover | Clean up DNS with the resource |
| Forgetting auto-renew on a key domain | Domain lost | Auto-renew plus billing alerts |
| Using many hosted zones then forgetting | Monthly fees | Inventory and delete |
| Heavy DNS queries from one instance | 1,024 packets/second per ENI limit | Cache locally, spread load |

## ✅ Check yourself

**Beginner**

1. What is a hosted zone?
2. Why use an alias record instead of a CNAME for your root domain pointing at a load balancer?
3. What does TTL control?

**Architect**

4. A Region fails. Why is relying on editing DNS records during the incident risky, and what should you do instead?
5. You must send 5 percent of traffic to a new version and the rest to the old one. Which routing policy and what TTL would you use, and what is the limitation?

<details>
<summary>Answers</summary>

1. A container for all the DNS records of one domain (or subdomain). Public zones answer the internet, private zones answer inside associated VPCs.
2. A CNAME is not allowed at the zone apex, while an alias is. Alias queries to AWS targets are also free and the alias follows the target's IP changes.
3. How long (in seconds) resolvers may cache an answer before asking again. Short TTL means faster changes but more queries.
4. Record changes go through the control plane, which may be impaired during large incidents, and caches slow the effect. Pre-build failover or latency records with health checks (data plane) so failover is automatic, and rehearse it. Application Recovery Controller adds routing controls for disciplined cutover.
5. Weighted routing with weights 95 and 5, TTL around 60 seconds. Limitation: DNS caching means the split happens per lookup, not per request or user, so it is approximate and a given resolver may stick to one answer until its cache expires.

</details>

## 🎤 Interview questions

<details>
<summary>1. Explain how DNS resolution works for www.example.com using Route 53.</summary>

The client asks a recursive resolver, which asks the root, then the `.com` servers, which return the Route 53 name servers for the zone. Route 53 answers the record from the hosted zone, the resolver caches it for the TTL and returns it to the client.
</details>

<details>
<summary>2. What is the difference between an alias and a CNAME record?</summary>

A CNAME maps a name to another name, cannot exist at the apex, and queries are billed. An alias is a Route 53 extension mapping a name to certain AWS resources (or another record in the zone), works at the apex, and queries to supported AWS targets are free.
</details>

<details>
<summary>3. Name Route 53 routing policies and when to use them.</summary>

Simple (one resource), weighted (canary/migration), latency (best Region), failover (active-passive), geolocation (by country), geoproximity (by distance with bias), IP-based (by client CIDR), multivalue answer (several healthy records), and AZ-affinity (prefer same AZ). Combine with health checks.
</details>

<details>
<summary>4. How would you design DNS failover between two Regions?</summary>

Run stacks in both Regions, create records with a failover or latency policy, attach health checks (or evaluate target health for aliases), use short TTLs, and test regularly. For faster, cache-independent failover, front the stacks with Global Accelerator or CloudFront.
</details>

<details>
<summary>5. What is split-horizon DNS and what is the common pitfall?</summary>

Using a public and a private hosted zone with the same name so internal clients get internal answers. The pitfall: inside the VPC only the private zone is consulted, so any name present only in the public zone returns NXDOMAIN unless you add it to the private zone too.
</details>

<details>
<summary>6. How do you resolve names between on-premises and AWS?</summary>

Use Route 53 Resolver endpoints. An inbound endpoint lets on-premises DNS forward queries to private zones in AWS. An outbound endpoint with forwarding rules lets VPC workloads query on-premises DNS. Share rules across accounts with RAM.
</details>

## 📚 Official docs

- [Choosing a routing policy](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)
- [Amazon Route 53 pricing](https://aws.amazon.com/route53/pricing/)
- [Amazon VPC quotas (DNS limits)](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)
- [Elastic Load Balancing: what is it](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)

## 🔗 Related topics

- Previous: [024-nat-gateway](../024-nat-gateway/README.md)
- Next: [026-elastic-load-balancing](../026-elastic-load-balancing/README.md)
- [027-cloudfront-and-global-accelerator](../027-cloudfront-and-global-accelerator/README.md)
- [021-vpc](../021-vpc/README.md)
- [030-privatelink-and-vpc-endpoints](../030-privatelink-and-vpc-endpoints/README.md)
- [004-global-infrastructure-regions-and-azs](../../01-aws-fundamentals/004-global-infrastructure-regions-and-azs/README.md)
