# 004. Global Infrastructure: Regions and Availability Zones

> AWS is built from Regions (geographic areas), each made of several isolated Availability Zones. You choose where your resources live, and spreading across zones is how you survive failures.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** Free (only read-only `describe` commands)

## 🧠 In plain English (real-world analogy)

Imagine a **national chain of warehouses**.

- The chain has warehouses in many **cities** (Regions).
- Inside each city there are **several separate buildings** a few kilometres apart (Availability Zones), each with its own power and internet, joined by fast private roads.
- Along every highway there are also small **pickup lockers** (edge locations) close to customers, holding popular goods so people do not travel to the warehouse.
- If a fire shuts one building, the other buildings in the same city keep going. If the whole city loses power, you need stock in another city.

| Analogy | AWS term |
|---|---|
| City | Region (for example `us-east-1`, N. Virginia) |
| Building in that city | Availability Zone (AZ), for example `us-east-1a` |
| Private roads between buildings | Low-latency AZ-to-AZ network |
| Pickup locker | Edge location (CloudFront, Route 53) |
| Branch inside a big shop's parking lot | Local Zone |
| Locker in a phone company's tower | Wavelength Zone |
| A rack in your own building run by the chain | AWS Outposts |

**Where the analogy breaks:** the zone names you see (`us-east-1a`) are **not the same physical building for every customer**. AWS shuffles the mapping per account so that traffic spreads out. That is why AZ IDs exist (see below).

## 🤔 Why does this exist?

- **Survive failures.** One data center can lose power or flood. Separate AZs make that a partial problem, not a total outage.
- **Be close to users.** Distance means delay (latency). A Region in Tokyo is faster for users in Japan than one in Virginia.
- **Obey the law.** Some data must stay in a country or region (privacy and sovereignty rules).
- **Contain mistakes and outages.** Regions are independent. A problem in one rarely spreads to another.
- **Scale and choose.** Different Regions have different prices and different service lists.

## ⚡ In one minute

- A **Region** is a geographic area with multiple AZs. Regions are isolated from each other by design.
- An **Availability Zone** is one or more discrete data centers with independent power, cooling and networking, inside a Region. AZs in a Region are far enough apart to avoid shared disasters (up to about 100 km) but close enough for fast, low-latency links.
- Every Region has **at least three AZs** in modern designs (some older Regions and a few special ones differ; check the Regions page).
- **Edge locations** and **Regional edge caches** serve content close to users (CloudFront). **Local Zones**, **Wavelength** and **Outposts** extend AWS closer to specific places.
- Most services are **Regional**. A few are **global** (IAM, Route 53, CloudFront, Organizations).
- Some newer Regions are **opt-in**: disabled until you enable them.
- Best practice: run production across **at least two AZs**; use multiple Regions only when you really need it.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Region | A geographic area with several AZs. Has a name (`US East (N. Virginia)`) and a code (`us-east-1`). |
| Availability Zone (AZ) | An isolated location (one or more data centers) inside a Region. Name like `us-east-1a`. |
| AZ ID | A fixed ID like `use1-az1` that points to the same physical AZ for every account. |
| Edge location | A small AWS site near users that caches content or answers DNS. |
| Regional edge cache | A bigger cache layer between edge locations and your origin. |
| Local Zone | An AWS extension of a Region placed in a metro area for very low latency. Names like `us-west-2-lax-1a`. |
| Wavelength Zone | AWS compute inside telecom 5G networks. |
| Outposts | AWS-managed racks installed in your own data center. |
| Opt-in Region | A Region that is disabled until you turn it on in your account. |
| Partition | A fully separate AWS world: `aws` (commercial), `aws-cn` (China), `aws-us-gov` (GovCloud). |
| Endpoint | The web address of a service in a Region, like `ec2.us-east-1.amazonaws.com`. |
| Latency | The delay for a request to travel and return. |
| Data residency | A rule about where data may be stored. |
| Regional service | Exists separately in each Region. |
| Global service | One control plane that is not tied to a single Region you choose. |

## 🟢 Level 1 - Beginner: the basics

### Picture of the hierarchy

```mermaid
flowchart TB
    W["AWS Global Infrastructure"] --> R1["Region: us-east-1"]
    W --> R2["Region: eu-west-1"]
    R1 --> A1["AZ a"]
    R1 --> A2["AZ b"]
    R1 --> A3["AZ c"]
    A1 --> D1["Data center(s)"]
    A2 --> D2["Data center(s)"]
    A3 --> D3["Data center(s)"]
    W --> E["Edge locations (CDN and DNS)"]
```

### Region names and codes

| Display name | Code |
|---|---|
| US East (N. Virginia) | `us-east-1` |
| US East (Ohio) | `us-east-2` |
| US West (Oregon) | `us-west-2` |
| Europe (Ireland) | `eu-west-1` |
| Europe (Frankfurt) | `eu-central-1` |
| Asia Pacific (Mumbai) | `ap-south-1` |
| Asia Pacific (Tokyo) | `ap-northeast-1` |
| Asia Pacific (Sydney) | `ap-southeast-2` |
| South America (Sao Paulo) | `sa-east-1` |

The full, current list is on the AWS Regions page (see Official docs). AWS keeps adding Regions, so counts change; check the page rather than trusting a memorised number. This repo uses **`us-east-1`** in all examples.

### How to choose a Region (four questions)

| Question | Why it matters |
|---|---|
| 1. Where are my users? | Closer means lower latency. |
| 2. Do laws limit where data can live? | Data residency and compliance (for example EU personal data). |
| 3. Does the Region offer the services I need? | New services and features often arrive in big Regions first. |
| 4. What does it cost there? | Prices differ by Region. `us-east-1` and `us-east-2` are often among the cheaper ones. |

If you are unsure, `us-east-1` is the usual default for learning: it has the widest service list. For production, think about the four questions.

### What is an AZ really?

An AZ has its own power, cooling and network connections. AZs in a Region are joined by high-bandwidth, low-latency, redundant fibre. The point: if one AZ has trouble, others in the same Region probably do not.

Rule of thumb: **put important things in at least two AZs.** A web app in one AZ is a single point of failure.

### Regional vs global services

| Scope | Examples | What it means for you |
|---|---|---|
| Regional | EC2, VPC, RDS, Lambda, S3 (bucket lives in a Region), DynamoDB | You choose the Region; resources in one Region do not appear in another |
| Global (one control plane) | IAM, Route 53, CloudFront, AWS Organizations, WAF for CloudFront | Not tied to a Region you pick; set up once |
| Zonal (inside one AZ) | A subnet, an EC2 instance, an EBS volume | Lives in exactly one AZ |

A common beginner confusion: "I created a server and it vanished." You looked at the wrong Region. Check the Region selector at the top right of the Console.

### First hands-on: explore Regions and AZs (read-only)

**Cost:** free. Region used: `us-east-1`. Needs an account and the CLI or CloudShell (see [006-console-cli-and-cloudshell](../006-console-cli-and-cloudshell/README.md)).

**Console steps**

1. Sign in and click the Region name at the top right.
2. Pick **US East (N. Virginia) us-east-1**.
3. Open the **EC2** console. On the dashboard, find the **Availability Zones** or **Service health** pane.

**CLI steps**

```bash
# 1) List Regions enabled for your account
aws ec2 describe-regions --query "Regions[].RegionName" --output text

# 2) List AZs in us-east-1 with their stable IDs
aws ec2 describe-availability-zones --region us-east-1 \
  --query "AvailabilityZones[].[ZoneName,ZoneId,State]" --output table

# 3) Include Regions that are not enabled yet (opt-in) in the listing
aws ec2 describe-regions --all-regions \
  --query "Regions[].[RegionName,OptInStatus]" --output table
```

✅ You should see a table similar to this (the exact AZ count may differ):

```text
-----------------------------------------
|       DescribeAvailabilityZones       |
+--------------+-------------+----------+
|  us-east-1a  |  use1-az4   | available|
|  us-east-1b  |  use1-az6   | available|
|  us-east-1c  |  use1-az1   | available|
|  ...                                  |
+--------------+-------------+----------+
```

**What just happened?** The CLI called the EC2 API of `us-east-1` three times. The `ZoneName` (`us-east-1a`) is your account's label. The `ZoneId` (`use1-az4`) is the same physical zone for everybody. Your `us-east-1a` may map to a different `ZoneId` than your friend's.

In the third output, `OptInStatus` shows `opt-in-not-required` for default Regions, `opted-in` for opt-in Regions you enabled and `not-opted-in` for those you have not.

## 🟡 Level 2 - Practitioner: using it for real

### Setting your default Region (CLI)

```bash
# See what is configured now
aws configure list

# Set a default region for the default profile
aws configure set region us-east-1

# Override for a single command
aws ec2 describe-instances --region eu-west-1

# Or via environment variable for the shell session
export AWS_REGION=us-east-1
```

Order of precedence (highest first): the `--region` flag, environment variables (`AWS_REGION`, `AWS_DEFAULT_REGION`), then the profile's `region` setting.

### Default vs opt-in Regions

According to AWS Account Management docs, Regions launched **before March 20, 2019** are enabled by default and cannot be disabled (for example `us-east-1`, `us-west-2`, `eu-west-1`, `eu-central-1`, `ap-southeast-1`). Newer Regions are **opt-in** and disabled until you enable them (for example `af-south-1` Cape Town, `ap-east-1` Hong Kong, `me-south-1` Bahrain, `eu-south-1` Milan, `ap-southeast-3` Jakarta, `il-central-1` Tel Aviv, `mx-central-1` Mexico). Check the doc for the live list, because it grows.

Facts worth knowing:

- Enabling or disabling a Region is **free**. You pay only for resources you create there.
- Enabling can take **minutes to a few hours**.
- Disabling a Region does **not** delete the resources in it. They keep costing money. Delete them first.
- IAM data is copied into an opt-in Region when you enable it.

```bash
# Enable an opt-in Region (needs account:EnableRegion permission)
aws account enable-region --region-name af-south-1

# Check progress: ENABLING, ENABLED, DISABLING, DISABLED
aws account get-region-opt-status --region-name af-south-1
```

### Scenario 1: lowest latency for users in Europe and Asia

You run a news site. Readers are 60% in Europe, 30% in India, 10% in the US.

| Choice | Result |
|---|---|
| One Region in `us-east-1` | European and Indian readers see higher latency |
| Origin in `eu-west-1` plus CloudFront CDN | Static pages cached at edge locations worldwide, fast for everyone |
| Separate Regions in EU and India | Only needed if dynamic, per-user content must be fast everywhere |

Reasoning: start with **one Region close to most users plus a CDN**. Add Regions only when measurement shows a need. See [027-cloudfront-and-global-accelerator](../../03-networking-vpc/027-cloudfront-and-global-accelerator/README.md).

### Scenario 2: spread a web tier over three AZs

```mermaid
flowchart LR
    U["Users"] --> LB["Application Load Balancer<br/>(spans 3 AZs)"]
    LB --> A["Server in AZ a"]
    LB --> B["Server in AZ b"]
    LB --> C["Server in AZ c"]
    A --> DB["Database: primary in AZ a,<br/>standby in AZ b"]
    B --> DB
    C --> DB
```

Why three and not two? With two AZs you must run each at 100% of normal load (if one dies, the other must carry everything). With three AZs you can run each at about 67%, because losing one leaves two that share the load. More AZs gives more spare capacity for less extra cost.

Simple capacity check: with N AZs and one failing, each survivor needs to handle `1/(N-1)` of total load. N=2: 100%. N=3: 50%. So you can plan each AZ at up to 67% usage normally.

### Scenario 3: find out which AZ-ID your subnet really lives in

Two accounts that must share a resource in "the same AZ" (for example for low-latency or to avoid cross-AZ transfer cost) must compare **AZ IDs**, not names.

```bash
aws ec2 describe-subnets --subnet-ids subnet-0123456789abcdef0 \
  --query "Subnets[0].[AvailabilityZone,AvailabilityZoneId]" --output text
```

Expected: `us-east-1a    use1-az4`. Share the ID `use1-az4` with the other account and have them find which of their zone names maps to it.

### Cross-AZ and cross-Region data transfer

| Path | Cost behaviour (check the pricing page for current rates) |
|---|---|
| Within one AZ, private IP | Generally free |
| Between AZs in a Region | Charged per GB, in each direction |
| Between Regions | Charged per GB out of the source Region |
| To the internet | Charged per GB out, with a monthly free allowance |

Practical consequence: "highly available" designs have a transfer bill. A chatty service that sends terabytes between AZs may cost real money. Measure before assuming.

### Other building blocks: Local Zones, Wavelength, Outposts

| Option | What | Use when |
|---|---|---|
| Local Zone | Compute, storage and a few services in a metro area, attached to a parent Region | Single-digit-ms latency to a city: video effects, gaming, real-time work. Must be opted in. |
| Wavelength Zone | Compute at the edge of a telecom 5G network | Mobile apps needing ultra-low latency |
| Outposts | AWS-managed hardware in your site | Data must stay on site, or local processing next to machines |
| AWS Dedicated Local Zones / sovereign options | Region-like infrastructure for specific customer or sovereignty needs | Public sector and strict sovereignty (check current offerings) |

```bash
# Local Zones appear only when you ask for all availability zones
aws ec2 describe-availability-zones --all-availability-zones \
  --region us-west-2 \
  --query "AvailabilityZones[?ZoneType=='local-zone'].[ZoneName,OptInStatus]" \
  --output table
```

### Monitoring service health

| Source | Shows |
|---|---|
| AWS Health Dashboard (your account) | Events affecting your resources; open events and scheduled changes |
| AWS Health Dashboard (public/service health) | Broad outages by Region |
| CloudWatch alarms | Your own metrics |

Notice: the **AWS Health Dashboard** is where you learn about a Region-level event. See also [090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md).

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| "My resource disappeared" | Wrong Region selected | Change the Region selector or add `--region` |
| `Could not connect to the endpoint URL: "https://ec2.af-south-1.amazonaws.com/"` | Opt-in Region not enabled or the name is mistyped | Enable it with `aws account enable-region` and wait for `ENABLED`, or fix the code |
| `InvalidClientTokenId` in an opt-in Region | Using a token from the global STS endpoint | Use regional STS endpoints |
| `Unsupported: The requested configuration is currently not supported` for an instance type | Type not offered in that AZ | Try another AZ or type; check offerings with `aws ec2 describe-instance-type-offerings --location-type availability-zone` |
| Service missing from the Console menu | Service not available in the Region | Check the Regional Services list |
| A command with no `--region` fails with "You must specify a region" | No default Region configured | `aws configure set region us-east-1` |

## 🔴 Level 3 - Architect: designing with it

### Failure domains: what can break, and what protects you

| Failure | Blast radius | Protection |
|---|---|---|
| Server or disk | One instance | Auto Scaling, EBS snapshots, stateless design |
| One data center within an AZ | Part of an AZ | AZ-level design usually hides this |
| An AZ (power, network, cooling) | All zonal resources in that AZ | Multi-AZ deployment |
| A Region (rare, large event, bad regional deploy) | All Regional resources | Multi-Region design |
| A global service control plane issue | Related management actions | Pre-provisioned capacity, avoid needing control-plane calls during failure |
| Human error or bad deploy | Anything you can reach | Accounts, IaC review, staged rollouts |

### Multi-AZ vs multi-Region: trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Single AZ | Cheapest, simplest | Any AZ issue is an outage | Dev, test, batch jobs that can retry |
| Multi-AZ (2 to 3) | Survives AZ failure, synchronous data replication possible, modest cost | Cross-AZ transfer cost, a Region-wide event still takes you down | Almost all production workloads |
| Multi-Region active-passive | Survives Region loss, cheaper than active-active | Failover must be tested, data replication is asynchronous (some data loss possible), more to operate | Strict RTO and RPO needs, compliance |
| Multi-Region active-active | Lowest user latency worldwide and fastest failover | Hardest: data conflicts, global routing, double cost and complexity | Global products with strong uptime need |

Most workloads do **not** need multi-Region. Many outages are caused by deploys and configuration, not by Region loss. Test multi-AZ failure first. Details: [129-high-availability-and-multi-region](../../16-architecture-and-migration/129-high-availability-and-multi-region/README.md) and [118-disaster-recovery](../../14-reliability-engineering/118-disaster-recovery/README.md).

### Which services replicate across AZs for you?

| Service | AZ behaviour |
|---|---|
| S3 (Standard), DynamoDB, SQS, SNS, Lambda | Regional, data spread across AZs for you |
| EFS (Regional), Aurora storage | Data across multiple AZs automatically |
| RDS | Single-AZ by default; **Multi-AZ** is an option you turn on |
| EC2, EBS, subnets, NAT gateway | Zonal. You must deploy copies in several AZs yourself |
| ELB, Auto Scaling | You attach several AZ subnets so they span zones |

Remember: **a NAT gateway lives in one AZ.** If you want AZ independence, deploy one per AZ and route each AZ's private subnet to its own. See [024-nat-gateway](../../03-networking-vpc/024-nat-gateway/README.md).

### Security, compliance and IAM

- Control which Regions people can use with an **SCP** that denies actions outside approved Regions (see [007-accounts-and-organizations](../007-accounts-and-organizations/README.md) and [016-permissions-boundaries-and-scps](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)). Remember to allow global services (IAM, Route 53, CloudFront, Organizations, Support) when you do that, because their API calls may be handled in `us-east-1`.
- You can also use the `aws:RequestedRegion` condition key in IAM policies.
- Data **does not leave a Region unless you configure it** (replication, backup copy, cross-Region inference settings, logging to another Region). That is the basis for most data-residency stories. A caution: some generative AI features (for example Bedrock cross-Region inference) can route requests to other Regions inside a geography you choose. Read the service docs.
- Opt-in Regions and the **global STS endpoint**: tokens from the global endpoint are valid only in Regions enabled by default or enabled in your account. Prefer **regional STS endpoints**.
- Separate partitions (`aws-cn`, `aws-us-gov`) have independent IAM and accounts. You cannot reach them from a commercial account.

### Networking across Regions

- A VPC is **Regional**; its subnets are **zonal**.
- To connect VPCs across Regions use inter-Region VPC peering or Transit Gateway peering. See [028-vpc-peering](../../03-networking-vpc/028-vpc-peering/README.md) and [029-transit-gateway](../../03-networking-vpc/029-transit-gateway/README.md).
- For global user routing: Route 53 (latency, failover, geolocation records) and Global Accelerator. See [025-route53](../../03-networking-vpc/025-route53/README.md).
- Edge delivery with CloudFront often gives bigger wins than adding Regions.

### Quotas and limits to know

- Most quotas are **per Region, per account**. Raising one in `us-east-1` does not raise it in `eu-west-1`. See [010-service-quotas-and-limits](../010-service-quotas-and-limits/README.md).
- Enabling several opt-in Regions at once: an account can have **6** region-opt requests in progress at a time, and an organization up to **50** open (as documented; the Organizations CLI section mentions a lower value of 20 for some calls, so check the current doc before bulk operations).
- Not all instance types or services exist in all AZs of a Region. Capacity can also run out in one AZ ("InsufficientInstanceCapacity"). Be flexible: several instance types, several AZs.

### Cost levers

1. Region price differences: for similar workloads, pick a cheaper Region if latency and law allow.
2. Keep chatty components in the **same AZ** only if you accept the loss of AZ-level redundancy for that path. Often, use AZ-aware routing instead (for example Kubernetes topology-aware routing or load balancer settings).
3. Avoid unneeded cross-Region replication and backup copies.
4. Use CloudFront to cut origin egress.
5. Remember a small standby in a second Region still costs money. Pilot light or backup-and-restore patterns are cheaper than hot standby.

### When NOT to use more Regions

- You cannot test failover regularly.
- Your data layer cannot replicate safely (strong consistency across Regions is hard and slow).
- The extra complexity creates more risk than the Region risk it removes.
- Single-Region multi-AZ already meets the stated RTO and RPO.

### Alternatives and equivalents

| Concept | AWS | Google Cloud | Azure |
|---|---|---|---|
| Geographic area | Region | Region | Region |
| Isolated zone in a Region | Availability Zone | Zone | Availability Zone |
| CDN edge | Edge location (CloudFront) | Cloud CDN edge | Azure Front Door / CDN POPs |
| Hardware in your site | Outposts | Distributed Cloud (Google) | Azure Stack / Arc-enabled |
| Metro extension | Local Zone | (limited equivalent) | Edge Zone |
| Zone names | Account-mapped names plus fixed AZ IDs | Zone names are stable | Logical zones mapped per subscription |

### Anti-patterns

| Anti-pattern | Why it is bad | Better |
|---|---|---|
| Hard-coding `us-east-1a` in code or templates | Zone may lack a type or be mapped differently in another account | Look up AZs dynamically; use several |
| "Multi-AZ" with one NAT gateway or one subnet | Hidden single point of failure | One of each per AZ |
| Starting multi-Region on day one | Big complexity, little proven need | Multi-AZ first, then evaluate |
| Forgetting data transfer in HA designs | Surprise bill | Estimate cross-AZ traffic |
| Disabling a Region assuming it deletes things | Resources keep billing | Delete resources first |
| Assuming a Region has every service | Deployment fails mid-project | Check the Regional Services list first |
| Using AZ names to coordinate across accounts | They map differently per account | Use AZ IDs |

## 🌍 Real-world example

**Story:** "BookNest", an online bookstore in Germany, wants a European audience and GDPR-friendly storage.

**Decisions and reasoning**

1. **Region:** `eu-central-1` (Frankfurt). Users are near, and data stays in the EU unless they configure otherwise.
2. **AZs:** three. Web servers in an Auto Scaling group across all three subnets; each AZ normally runs at about 60% capacity so losing one is survivable.
3. **Database:** RDS Multi-AZ (primary and a standby in a second AZ), automatic failover typically in about one to two minutes.
4. **Static assets:** S3 plus CloudFront. Edge locations cache covers and CSS, cutting origin load by an estimated 70% for these requests.
5. **DR:** daily backups copied to `eu-west-1` (Ireland), with a documented plan to restore there. RTO target: 4 hours. RPO target: 24 hours. This is "backup and restore", not hot standby, because the business can tolerate it and it costs only the backup storage.

```mermaid
flowchart LR
    U["Users in Europe"] --> CF["CloudFront edge"]
    CF --> ALB["ALB eu-central-1"]
    ALB --> W1["Web AZ a"]
    ALB --> W2["Web AZ b"]
    ALB --> W3["Web AZ c"]
    W1 --> DB[("RDS primary AZ a<br/>standby AZ b")]
    W2 --> DB
    W3 --> DB
    DB -. "daily backup copy" .-> BK[("Backups in eu-west-1")]
```

**Outcome (illustrative):** an AZ failure test (stopping all instances in one AZ on a rehearsal day) shows the site stays up with brief errors while the load balancer drains the dead targets. The team also writes a policy (SCP) that denies use of Regions outside `eu-central-1` and `eu-west-1` (plus global services), reducing both risk and surprise bills.

## 🧹 Clean up

This topic's hands-on is read-only. Nothing to delete.

If you enabled an opt-in Region for practice and no longer want it:

```bash
# Make sure the Region has no resources first, then:
aws account disable-region --region-name af-south-1
aws account get-region-opt-status --region-name af-south-1
```

Disabling does not delete resources, so check that nothing is left running there (billing and per-service consoles) before you disable.

## ⚠️ Common mistakes

- Looking in the wrong Region and thinking the resource is lost.
- Believing `us-east-1a` is the same physical zone for every account.
- Calling a single-AZ design "highly available".
- Putting one NAT gateway in one AZ and routing every AZ through it.
- Forgetting that opt-in Regions need enabling and that global STS tokens may not work there.
- Disabling a Region without deleting resources inside it.
- Starting with multi-Region before getting multi-AZ right.
- Assuming a service or instance type exists in every Region or AZ.
- Forgetting data transfer charges across AZs and Regions.
- Blocking Regions with an SCP but forgetting global services.

## ✅ Check yourself

**Beginner**

1. What is the difference between a Region and an Availability Zone?
2. Name three things to weigh when choosing a Region.
3. Is IAM a Regional or a global service? Is an EC2 instance regional, zonal or global?

**Architect**

4. Your company says "we need to survive a Region outage". What questions do you ask before you design multi-Region?
5. Why can two accounts' `us-east-1a` be different physical zones, and how do you coordinate correctly?

<details><summary>Answers</summary>

1. A Region is a geographic area. An AZ is an isolated set of data centers inside a Region. A Region has multiple AZs.
2. User location (latency), legal and data-residency rules, available services, price. (Also quotas, capacity and carbon goals.)
3. IAM is global (one control plane). An EC2 instance is zonal: it runs in one AZ inside a Region.
4. What are the RTO and RPO? Which data stores are involved and can they replicate across Regions? How often will we rehearse failover? Which dependencies are Regional only? What does it cost and is the business willing to pay? Is multi-AZ plus good backups enough?
5. AWS randomises the mapping from zone name to physical zone per account to spread load. Use AZ IDs (`use1-az4`) to refer to the same physical zone across accounts.

</details>

## 🎤 Interview questions

<details><summary>1. Explain Regions, AZs and edge locations.</summary>

A Region is a geographic area with multiple AZs. An AZ is one or more isolated data centers with independent power and networking, connected to others in the Region by low-latency links. Edge locations are smaller sites that cache content (CloudFront) and answer DNS (Route 53) close to users.

</details>

<details><summary>2. How do you make a web application survive an AZ failure?</summary>

Run instances in at least two (ideally three) AZs behind a load balancer with health checks, use Auto Scaling across AZ subnets, use Multi-AZ for the database, keep state out of instances, and size so the remaining AZs can carry the load. Rehearse it.

</details>

<details><summary>3. Multi-AZ vs multi-Region: when do you choose which?</summary>

Multi-AZ for nearly all production workloads: it is cheap and mostly automatic. Multi-Region when requirements demand surviving a Region loss, serving worldwide users at low latency, or satisfying regulation. It adds asynchronous data replication, cost, and operational complexity.

</details>

<details><summary>4. What are opt-in Regions?</summary>

Regions launched after March 20, 2019 that are disabled by default. You enable them per account (free), which copies IAM data there. Disabling stops IAM access but does not delete resources, which continue to cost.

</details>

<details><summary>5. Why do AZ IDs exist?</summary>

Zone names are mapped to physical zones differently for each account to balance load. AZ IDs are consistent, so you use them when sharing resources or reasoning about cross-account co-location.

</details>

<details><summary>6. How do you keep a team from using unapproved Regions?</summary>

An Organizations SCP that denies actions where `aws:RequestedRegion` is not in the approved list, with exceptions for global services, applied to the right OUs. Plus budgets and alerts.

</details>

## 📚 Official docs

- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [Availability Zones (fault isolation boundaries whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/availability-zones.html)
- [Enable or disable AWS Regions in your account](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-regions.html)
- [AWS Regional Services List](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/)

## 🔗 Related topics

- Previous: [003-cloud-computing-fundamentals](../003-cloud-computing-fundamentals/README.md)
- Next: [005-setup-free-account-and-free-tier](../005-setup-free-account-and-free-tier/README.md)
- Related: [001-what-is-aws](../001-what-is-aws/README.md), [021-vpc](../../03-networking-vpc/021-vpc/README.md), [027-cloudfront-and-global-accelerator](../../03-networking-vpc/027-cloudfront-and-global-accelerator/README.md), [129-high-availability-and-multi-region](../../16-architecture-and-migration/129-high-availability-and-multi-region/README.md)
