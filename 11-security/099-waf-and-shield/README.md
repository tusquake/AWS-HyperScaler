# 099. WAF and Shield

> AWS WAF filters web requests (SQL injection, bots, bad IPs, floods) in front of your site, and AWS Shield protects against DDoS floods. Use them on public web apps and APIs.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** roughly $1-$3 if you delete the web ACL the same day (WAF bills per web ACL, per rule and per request; check the pricing page). Shield Standard is free.

---

## 🧠 In plain English (real-world analogy)

Picture **a nightclub with a bouncer** and **a crowd-control barrier outside**.

- The **bouncer at the door (AWS WAF)** reads every person's details: "Under 18? On the banned list? Carrying something suspicious? Trying to get in 100 times a minute?" He allows or blocks each visitor, using a rulebook you control.
- The **barrier on the street (AWS Shield)** is for when a mob of 50,000 people shows up to jam the street so no real customers can reach the door. It deals with sheer volume, not with what each person says.

| Nightclub | AWS |
|---|---|
| Bouncer | **AWS WAF** (inspects HTTP requests) |
| Rulebook | **Web ACL** with rules |
| Pre-written rulebooks from experts | **Managed rule groups** |
| "No more than 100 entries per minute per person" | **Rate-based rule** |
| Street barrier | **AWS Shield** (DDoS protection) |
| Banned guest list | **IP set** |

> 💡 **Where the analogy breaks:** a bouncer sees the person only at the door. WAF sees every single HTTP request, including each API call from a signed-in user, so rules are checked millions of times, not once per visit.

---

## 🤔 Why does this exist?

- **Web apps get attacked constantly:** SQL injection, cross-site scripting (XSS), scanners, credential stuffing, scraping bots.
- **Your code will have bugs.** A WAF is a safety net that blocks known attack patterns while you fix them ("virtual patching").
- **DDoS** (Distributed Denial of Service) floods can knock a site offline even if the code is perfect.
- **Doing it yourself is hard.** Writing and maintaining attack signatures needs a full-time team; managed rule groups update for you.
- **Compliance** frameworks (PCI DSS and others) often expect a web application firewall.

---

## ⚡ In one minute

- **WAF** works at Layer 7 (HTTP/HTTPS). **Shield** works mostly at Layers 3 and 4 (network and transport), and Shield Advanced adds Layer 7 help.
- You create a **web ACL** (a list of rules) and **attach** it to a resource: CloudFront, ALB, API Gateway REST API, AppSync, Cognito user pool, App Runner, Verified Access and a few others.
- Rules can **Allow, Block, Count, CAPTCHA, or Challenge**.
- **Count** mode lets you test a rule without breaking traffic. Always start there.
- **Managed rule groups** (AWS Managed Rules, plus Marketplace vendors) give instant protection.
- **Shield Standard** is automatic and **free** for every AWS customer. **Shield Advanced** is paid, with a monthly commitment, and adds response team access and cost protection.
- A web ACL has a **capacity** (WCU) budget, fixed at 5,000 WCU per web ACL.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **WAF** (Web Application Firewall) | A filter that reads HTTP requests and allows or blocks them |
| **Web ACL** (Access Control List) | The set of rules attached to a resource. Called "protection pack" in newer console wording; the API still says web ACL |
| **Rule** | One condition + an action ("if the URI contains `/admin` and the IP is not mine, block") |
| **Rule group** | A reusable bundle of rules (yours or managed) |
| **Managed rule group** | Rules written and updated by AWS or a vendor |
| **WCU** (Web ACL Capacity Unit) | A "cost" number for how heavy a rule is. Limit per web ACL is 5,000 |
| **Scope** | **CLOUDFRONT** (global, must be created in us-east-1) or **REGIONAL** |
| **Rate-based rule** | Blocks an IP or key that sends too many requests in a time window |
| **IP set** | A list of IP address ranges (CIDR) |
| **Default action** | What happens when no rule matches (Allow or Block) |
| **DDoS** | An attack that floods you with traffic from many sources |
| **SYN flood / UDP reflection** | Common volumetric network attacks Shield absorbs |
| **Bot Control / ATP / ACFP** | Paid managed features for bots, account takeover prevention, and fake account creation prevention |

---

## 🟢 Level 1 - Beginner: the basics

### What WAF actually inspects

On each request, the service in front of your app (say an ALB) hands the request to WAF **before** your app sees it. WAF looks at:

- The **URI** and **query string** (`/products?id=5`)
- **Headers** (like `User-Agent`, `Cookie`)
- The **body** (first part; there are size limits, see Level 3)
- The **source IP** and country (geo match)
- The **HTTP method**

Then it walks through the rules **in priority order** (lowest number first). The **first rule whose action is terminating** (Allow or Block) decides. A **Count** rule records a match and keeps going.

```mermaid
flowchart LR
    U["Client"] --> E["CloudFront / ALB / API Gateway"]
    E --> W{"Web ACL<br/>rules by priority"}
    W -->|"allowed"| A["Your app"]
    W -->|"blocked"| X["403 Forbidden"]
```

Blocked requests get HTTP **403** by default (you can customise the response).

### Why Shield is separate

DDoS needs **massive network capacity**, not clever filtering. Shield sits in AWS's network edge (the same infrastructure as CloudFront and Route 53) and drops flood traffic before it reaches your resources. This is why **using CloudFront or Route 53 in front gives you the best DDoS protection** for free: their edge network is huge.

| | Shield Standard | Shield Advanced |
|---|---|---|
| Cost | Free, always on | Paid: monthly subscription plus data transfer fees (check pricing page; it has a 1-year commitment) |
| Protects against | Common Layer 3/4 attacks | Larger and more sophisticated attacks, plus Layer 7 help |
| Extras | None | Shield Response Team (SRT) access, attack visibility, **cost protection** (credits for scaling charges during an attack), automatic L7 mitigation, health-based detection |
| Covers | All AWS resources automatically | Resources you opt in: CloudFront, Route 53, Global Accelerator, ALB, NLB, Elastic IPs, and others |

### First hands-on: protect an ALB with a basic web ACL

**Cost:** WAF charges per web ACL per month (prorated hourly), per rule, and per million requests. A few hours of testing is typically pennies to a couple of dollars. Delete after. **Region:** us-east-1. You need an existing ALB (see [Elastic Load Balancing](../../03-networking-vpc/026-elastic-load-balancing/README.md)). If you have none, read the steps and skip running them.

**Console steps**
1. Open **WAF & Shield**, then **Web ACLs**. Choose Region us-east-1 and **Create web ACL**.
2. Name: `my-first-acl`. Resource type: **Regional resources**. Choose your ALB under **Associated AWS resources**.
3. **Add rules**, then **Add managed rule groups**, then **AWS managed rule groups**. Turn on **Core rule set** (`AWSManagedRulesCommonRuleSet`) and **Known bad inputs** (`AWSManagedRulesKnownBadInputsRuleSet`).
4. Default action: **Allow**.
5. Under the managed groups, set each to **Count** first (override action) if you want a safe test. Create the ACL.

**CLI** (the web ACL JSON is easier to keep in a file):
```bash
aws wafv2 create-web-acl \
  --name my-first-acl \
  --scope REGIONAL \
  --default-action Allow={} \
  --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=my-first-acl \
  --rules file://rules.json \
  --region us-east-1
```

`rules.json`:
```json
[
  {
    "Name": "AWSCommon",
    "Priority": 1,
    "Statement": {
      "ManagedRuleGroupStatement": {
        "VendorName": "AWS",
        "Name": "AWSManagedRulesCommonRuleSet"
      }
    },
    "OverrideAction": { "None": {} },
    "VisibilityConfig": {
      "SampledRequestsEnabled": true,
      "CloudWatchMetricsEnabled": true,
      "MetricName": "AWSCommon"
    }
  }
]
```

Attach it:
```bash
aws wafv2 associate-web-acl \
  --web-acl-arn arn:aws:wafv2:us-east-1:123456789012:regional/webacl/my-first-acl/11111111-2222-3333-4444-555555555555 \
  --resource-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/my-alb/50dc6c495c0c9188
```

Test it with a fake attack string against **your own** test site:
```bash
curl -i "http://my-alb-1234567890.us-east-1.elb.amazonaws.com/?q=<script>alert(1)</script>"
```

✅ **You should see:** `HTTP/1.1 403 Forbidden` once the rule action is Block. In Count mode you will see 200, and the metric `CountedRequests` goes up in CloudWatch.

**What just happened?** The ALB passed the request to WAF. The Common rule set matched the XSS pattern, so WAF returned 403 without your app ever seeing the request.

---

## 🟡 Level 2 - Practitioner: using it for real

### How rule evaluation really works

1. Rules are sorted by **priority** number.
2. Each rule has a **statement** (the match condition). Statements can be combined with AND, OR, NOT.
3. When a rule matches: **Allow** or **Block** ends evaluation. **Count** logs and continues. **CAPTCHA** and **Challenge** make the client prove it is human (they continue if the token is valid).
4. If nothing matches, the **default action** runs.

For managed rule groups you set an **override action**: `None` (use the group's own actions) or `Count` (turn everything in the group into counting). You can also override individual rules inside a group.

**Labels** are tags a rule adds to a request for later rules to read. Example: the Bot Control rule labels a request `awswaf:managed:aws:bot-control:bot:category:scraper` and a later rule says "block if labelled scraper and the path is `/prices`". Labels are how you build precise logic without giant rules.

### Common rule types

| Rule type | Good for |
|---|---|
| **Managed rule groups** (Core, SQLi, Known bad inputs, Admin protection, Linux/PHP/WordPress OS-specific, IP reputation, Anonymous IP list) | Fast baseline |
| **Rate-based** | Brute-force login, scraping, simple L7 floods |
| **IP set match** | Allow-list your office or partner, block known bad ranges |
| **Geo match** | Block or allow countries (a blunt tool) |
| **Regex / string match** | Custom patterns (a path, a header) |
| **Size constraint** | Reject giant bodies or headers |
| **Bot Control** | Distinguish good bots (search engines) from bad |
| **ATP** (Account Takeover Prevention) | Stops stolen-credential logins on your login page |
| **ACFP** (Account Creation Fraud Prevention) | Stops fake sign-ups |

### Three realistic scenarios

**Scenario 1: stop brute force on `/login`.** A rate-based rule with a scope-down statement:
```json
{
  "Name": "LoginRateLimit",
  "Priority": 5,
  "Statement": {
    "RateBasedStatement": {
      "Limit": 100,
      "EvaluationWindowSec": 300,
      "AggregateKeyType": "IP",
      "ScopeDownStatement": {
        "ByteMatchStatement": {
          "SearchString": "/login",
          "FieldToMatch": { "UriPath": {} },
          "TextTransformations": [{ "Priority": 0, "Type": "NONE" }],
          "PositionalConstraint": "STARTS_WITH"
        }
      }
    }
  },
  "Action": { "Block": {} },
  "VisibilityConfig": { "SampledRequestsEnabled": true, "CloudWatchMetricsEnabled": true, "MetricName": "LoginRateLimit" }
}
```
This blocks an IP that makes more than 100 requests to `/login` in 5 minutes. Evaluation window options include 60, 120, 300 and 600 seconds. The block lifts automatically when the rate drops.

**Scenario 2: allow only the office to reach `/admin`.** Create an IP set, then a rule: `URI starts with /admin AND NOT source IP in office-ips` then Block. Put it at a low priority number so it runs before the broad Allow rules.

**Scenario 3: rolling out a new rule safely.**
1. Deploy in **Count** mode for a week.
2. Open **Sampled requests** or logs to see what matched. Find false positives (for example a large legitimate upload flagged by a body rule).
3. Add exclusions (scope-down or rule-level `Count` override for the noisy sub-rule).
4. Flip to **Block**.

### Logging (you really want this)

WAF can log every request (or filtered ones) to:
- **Amazon CloudWatch Logs** (log group name must start with `aws-waf-logs-`)
- **Amazon S3** (bucket name must start with `aws-waf-logs-`)
- **Amazon Data Firehose** (delivery stream name must start with `aws-waf-logs-`)

```bash
aws wafv2 put-logging-configuration --logging-configuration \
  ResourceArn=<web-acl-arn>,LogDestinationConfigs=arn:aws:logs:us-east-1:123456789012:log-group:aws-waf-logs-my-acl
```
Use redaction to hide sensitive fields (like the Authorization header). Query logs with CloudWatch Logs Insights or Athena.

### Integrations

| With | How |
|---|---|
| **CloudFront** | Attach a CLOUDFRONT-scope web ACL, created in us-east-1. Best place for global sites |
| **ALB** | Regional web ACL. Also protects EKS via the AWS Load Balancer Controller annotation `alb.ingress.kubernetes.io/wafv2-acl-arn` |
| **API Gateway** | Regional ACL on a REST API stage (not on HTTP APIs) |
| **Cognito** | Protect hosted UI and user pool endpoints |
| **Firewall Manager** | Apply web ACLs and Shield Advanced across all accounts of an AWS Organization |
| **Security Hub / GuardDuty** | Findings and posture; see [GuardDuty and Security Hub](../100-guardduty-and-security-hub/README.md) |
| **CloudWatch** | Metrics `AllowedRequests`, `BlockedRequests`, `CountedRequests` per rule |

### Pricing model

- Per **web ACL** per month, per **rule** per month (a managed rule group counts as one rule), and per **million requests** inspected.
- **Bot Control, ATP, ACFP** have their own higher fees (some per-request, some with subscription fees). Check the pricing page before enabling them, since a busy site can see a large bill.
- Body inspection over the default size and extra WCU above 1,500 per ACL can cost more.
- **Shield Advanced:** monthly fee (with a 1-year commitment, per organization with consolidated billing) plus data-transfer-out fees. Verify the figure on the Shield pricing page.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Real users get 403 | A managed rule false positive (commonly `SizeRestrictions_BODY` on uploads, `CrossSiteScripting_BODY` on rich-text forms) | Find the rule in sampled requests or logs, set it to Count, then add a scope-down exception |
| Rule not matching | Priority order: an earlier Allow rule ended evaluation | Reorder priorities |
| "WAFUnavailableEntityException" when associating | Resource and web ACL in different Regions, or scope wrong | Use REGIONAL ACL in the resource's Region; CLOUDFRONT ACLs only in us-east-1 |
| Cannot add rule: capacity exceeded | WCU total over 5,000 | Remove or merge rules; use rule groups |
| Attack bypasses WAF | Origin reachable directly | Lock the ALB security group to CloudFront's managed prefix list or require a secret header |
| No logs | Log destination name missing the `aws-waf-logs-` prefix | Rename it |

---

## 🔴 Level 3 - Architect: designing with it

### Defence in depth layout

```mermaid
flowchart LR
    C["Internet"] --> R["Route 53<br/>(Shield)"]
    R --> CF["CloudFront + WAF web ACL<br/>(Shield Standard/Advanced)"]
    CF -->|"secret header or prefix list"| ALB["ALB (SG allows only CloudFront)"]
    ALB --> APP["App in private subnets"]
    APP --> DB["Database in isolated subnets"]
```

The idea: filter at the **edge** so bad traffic never consumes your regional capacity, and make the origin **unreachable except through the edge**.

### Design options

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **WAF on CloudFront** | Blocks at the edge, global, caches reduce load | Only for CloudFront-fronted apps; ACL must be in us-east-1 | Public global websites and APIs |
| **WAF on ALB only** | Simple, regional | Attack traffic reaches your Region; ALB scales (and bills LCUs) | Regional or internal-but-exposed apps |
| **WAF on API Gateway** | Per-stage protection | REST APIs only | Serverless APIs |
| **Shield Advanced + WAF** | SRT help, cost protection, L7 auto-mitigation | Fixed commitment fee | Revenue-critical sites, regulated targets of attacks |
| **Third-party WAF (Marketplace, Cloudflare, Akamai)** | Features, multi-cloud consistency | Extra cost and integration | Multi-cloud estates |
| **AWS Network Firewall** (see [Network Firewall](../102-network-firewall/README.md)) | L3-L7 inspection of VPC traffic, egress filtering | Not an HTTP app firewall for internet users | Inspect VPC traffic, not replace WAF |

### Limits and quotas to know (verify in the AWS WAF quotas page)

| Item | Value |
|---|---|
| WCU per web ACL | 5,000 (fixed; pricing rises above 1,500 WCU) |
| WCU per rule group | 5,000 (fixed at creation) |
| Web ACLs per account per Region | Default 100 (adjustable) |
| Inspected body size | Limited (CloudFront and regional defaults differ; for ALB and AppSync it is 8 KB by default, CloudFront, API Gateway, Cognito and others 16 KB by default, adjustable up to a higher maximum) |
| Rate-based rule evaluation windows | 60, 120, 300, 600 seconds |

Rules beyond a size limit can be set to **Continue**, **Match**, or **No match** for oversized content, which matters: attackers deliberately send large bodies hoping the WAF stops inspecting.

### Security and IAM

- Separate duties: a security team owns the ACL (`wafv2:*` on ACL resources), developers get read-only plus access to logs.
- Use **AWS Firewall Manager** to enforce baseline ACLs organisation-wide, so a new account cannot forget WAF.
- Protect the logs: they contain client IPs and request details; encrypt the S3 bucket with KMS and restrict access.
- Keep a **deny by default** posture for admin paths with IP allow lists, but remember IP lists are weak for roaming users; prefer SSO and VPN (see [Identity Center](../../02-iam-and-identity/017-identity-center-sso/README.md)).

### HA, DR and SLA

- WAF runs inside the CloudFront or regional service, so its availability follows that service's SLA. Rules are **Regional** objects (CloudFront ones are global but managed from us-east-1).
- Use infrastructure as code so the same ACL deploys to every Region.
- **Fail open vs fail closed:** the managed service is designed to keep serving traffic if WAF has a problem (fail-open behaviour for the data plane); design your own controls assuming WAF is one layer, not the only one.
- DDoS resilience: spread across CloudFront, Route 53, Global Accelerator; use autoscaling; keep **static content cached**; use Shield Advanced health-based detection tied to Route 53 health checks so detection is faster for your real health signals.

### Cost levers

- Prefer **one shared web ACL** across many resources where policy is common (one ACL fee), but avoid mixing very different apps.
- Use **rule groups** wisely: each rule has a fee; one managed group counts as one rule.
- Scope paid features (Bot Control, ATP) to **specific paths** with scope-down statements (like `/login`) so you pay only for requests that matter.
- Blocking early at CloudFront saves ALB/EC2 cost during attacks.
- Shield Advanced is billed per organization; consolidate protected resources under one payer.

### When NOT to use

- A purely internal app with no public path (use security groups and PrivateLink instead).
- You need **deep packet or protocol inspection** for non-HTTP traffic (use Network Firewall).
- You expect WAF to fix broken authentication or authorisation. It cannot. Fix the code.

### Alternatives and equivalents

| Cloud | WAF | DDoS |
|---|---|---|
| **Google Cloud** | Cloud Armor | Cloud Armor (standard and Enterprise tiers) |
| **Azure** | Azure WAF on Application Gateway / Front Door | Azure DDoS Protection |
| **Neutral** | Cloudflare, Akamai, ModSecurity with OWASP CRS | Same vendors |

### Anti-patterns

- Turning on Block immediately for every managed rule (outage by false positive).
- No logging, so you cannot tune.
- Forgetting the **origin exposure**: attackers go straight to the ALB DNS name.
- Relying on **geo blocking** alone.
- One giant custom rule that eats the WCU budget.
- Enabling per-request paid features on all traffic.

---

## 🌍 Real-world example

**Story:** a ticketing site had 4 ALB-fronted EC2 instances. During a sale, a botnet hit `/login` with 800 requests per second, and scalpers scraped inventory. The ALB scaled up and bills climbed; real users saw timeouts.

**Steps taken:**
1. Put **CloudFront** in front, set the ALB security group to allow only the CloudFront managed prefix list.
2. Attached one web ACL: Core rule set and Known bad inputs (Count for 3 days, then Block), IP reputation list, a **rate-based rule** of 100 requests per 5 minutes per IP on `/login`, and **Bot Control** scoped to `/tickets/*`.
3. Enabled WAF logs to S3 and queried them with Athena to tune.
4. Considered Shield Advanced because each outage minute cost about $2,000 in sales; chose it for the cost-protection and SRT access.

```mermaid
flowchart LR
    A["Botnet + real buyers"] --> CF["CloudFront"]
    CF --> W["Web ACL: rate limit,<br/>managed rules, Bot Control"]
    W --> ALB["ALB (CloudFront only)"]
    ALB --> EC["EC2 fleet"]
```

**Result:** blocked requests were about 70% of the traffic, origin load fell by roughly 60%, login abuse dropped to near zero, and compute spend during the next sale was much lower. The reasoning: stop the cheap-to-send bad requests at the edge, before they cost compute.

---

## 🧹 Clean up

```bash
aws wafv2 disassociate-web-acl --resource-arn <alb-arn>
aws wafv2 list-web-acls --scope REGIONAL --region us-east-1
aws wafv2 get-web-acl --name my-first-acl --scope REGIONAL --id <id> --region us-east-1   # note the LockToken
aws wafv2 delete-web-acl --name my-first-acl --scope REGIONAL --id <id> --lock-token <token> --region us-east-1
```
Also delete the test ALB, any logging buckets or log groups, and never subscribe to Shield Advanced just to practice (it carries a commitment).

---

## ⚠️ Common mistakes

1. Going straight to **Block** without a Count phase.
2. No **logging**.
3. Leaving the **origin directly reachable**.
4. CloudFront web ACL created outside **us-east-1**.
5. Wrong rule **priority** order (an early Allow shortcuts later blocks).
6. Enabling **Bot Control** or **ATP** across all traffic and getting a surprise bill.
7. Thinking Shield Standard protects against **Layer 7** application attacks (it does not).
8. Forgetting **oversize body** handling.
9. Treating WAF as a replacement for **fixing vulnerabilities**.

---

## ✅ Check yourself

**Beginner**

1. What is the difference between WAF and Shield?
2. Why start new rules in Count mode?
3. Where can you attach a web ACL?

<details><summary>Answers</summary>

1. WAF inspects HTTP requests with rules (L7). Shield defends against DDoS floods (mostly L3/L4 for Standard).
2. To see what would match without blocking real users, then tune out false positives.
3. CloudFront, ALB, API Gateway REST API, AppSync, Cognito user pool, App Runner and a few others.
</details>

**Architect**

4. How do you make sure attackers cannot bypass WAF by calling the ALB directly?
5. When is Shield Advanced worth the fee?

<details><summary>Answers</summary>

4. Restrict the ALB security group to the CloudFront managed prefix list and/or require a secret custom header added by CloudFront and checked by an ALB rule.
5. When outages are very costly or you are a likely DDoS target: you need SRT support, cost protection for scaling charges, advanced L7 mitigation, and for compliance or executive risk reasons.
</details>

---

## 🎤 Interview questions

<details><summary>1. How does a rate-based rule differ from a normal rule?</summary>

It counts requests per key (IP or other aggregation) in a window and blocks the key once it exceeds the limit. It stops abuse patterns instead of a single bad request.
</details>

<details><summary>2. What is a WCU?</summary>

Web ACL Capacity Unit: a measure of rule complexity. Each web ACL can use up to 5,000, and each rule group declares its capacity up front.
</details>

<details><summary>3. How would you tune a managed rule that blocks legitimate users?</summary>

Switch it to Count, inspect logs or sampled requests, add a scope-down exception or exclude the sub-rule, test, then return to Block.
</details>

<details><summary>4. Where do you put the WAF for a global site, and in which Region do you create it?</summary>

On CloudFront, with CLOUDFRONT scope, created in us-east-1.
</details>

<details><summary>5. Does WAF stop SQL injection by itself?</summary>

It reduces risk through patterns but is not complete. The real fix is parameterised queries in code.
</details>

---

## 📚 Official docs

- [What is AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html)
- [Web ACL capacity units](https://docs.aws.amazon.com/waf/latest/developerguide/aws-waf-capacity-units.html)
- [AWS WAF quotas](https://docs.aws.amazon.com/waf/latest/developerguide/limits.html)
- [AWS Shield overview](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-overview.html)
- [AWS WAF pricing](https://aws.amazon.com/waf/pricing/)
- [AWS CLI `wafv2`](https://docs.aws.amazon.com/cli/latest/reference/wafv2/index.html)

---

## 🔗 Related topics

- Previous: [098. ACM Certificates](../098-acm-certificates/README.md)
- Next: [100. GuardDuty and Security Hub](../100-guardduty-and-security-hub/README.md)
- Related: [CloudFront and Global Accelerator](../../03-networking-vpc/027-cloudfront-and-global-accelerator/README.md), [Elastic Load Balancing](../../03-networking-vpc/026-elastic-load-balancing/README.md), [Network Firewall](../102-network-firewall/README.md), [API Gateway](../../07-serverless-event-driven/072-api-gateway/README.md)
