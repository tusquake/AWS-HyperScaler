# 027. CloudFront and Global Accelerator

> CloudFront is AWS's content delivery network that caches your content close to users. Global Accelerator gives your app two fixed IPs and routes users over the AWS backbone. Use them to make global apps faster and safer.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~70 min | **Cost to practice:** roughly $0-$1 (CloudFront has an always-free monthly allowance; Global Accelerator bills hourly, so skip or delete quickly)

---

## 🧠 In plain English (real-world analogy)

Imagine a **famous bakery in one city** that ships bread worldwide. If every customer must travel to that city, bread is slow and the bakery is crowded.

So the bakery opens **small shops (edge locations) in many cities**. Each shop keeps popular loaves on the shelf. A customer walks into the nearest shop. If the shop has the loaf, the customer leaves at once (a **cache hit**). If not, the shop phones the main bakery (the **origin**), gets the loaf, shelves a copy and hands one over (a **cache miss**).

**Global Accelerator** is different. It is like a **private express highway** with two fixed street addresses. Customers still drive to the main bakery, but they join the private highway at the nearest on-ramp and avoid the congested public roads.

| Bakery analogy | AWS term |
|---|---|
| Main bakery | **Origin** (S3 bucket, ALB, EC2, any HTTP server) |
| Small shops around the world | **Edge locations** (points of presence) |
| Bigger regional warehouses between shops and bakery | **Regional edge caches** |
| Shelf life of a loaf | **TTL** (Time To Live) |
| Telling shops "throw away the old loaf" | **Invalidation** |
| A VIP pass for a specific customer | **Signed URL / signed cookie** |
| Private express highway | **AWS global network** (Global Accelerator) |
| The two street addresses | **Static anycast IPs** |

> 💡 **Where the analogy breaks:** bread does not change after baking, but web content can. Caching wrong or personal data (like a logged-in page) is a real risk. You must tell CloudFront what is safe to share.

---

## 🤔 Why does this exist?

- **Distance means delay.** A user in Sydney reading from a server in Virginia waits for light to cross the ocean, many times (DNS, TCP, TLS, HTTP).
- **Origins are expensive and fragile.** If 90% of requests are answered at the edge, your servers do 10% of the work.
- **DDoS (Distributed Denial of Service) attacks** are absorbed across hundreds of edge sites instead of hitting your servers.
- **TLS close to the user** makes handshakes fast.
- **Non-HTTP and fast-failover needs.** Games, IoT and VoIP need fixed IPs and quick regional failover that DNS caching cannot give. That is Global Accelerator.

---

## ⚡ In one minute

- **CloudFront = CDN (Content Delivery Network).** It caches copies of your content in 600+ edge locations (the number grows; see the docs).
- You make a **distribution**, add an **origin**, and use the `dxxxx.cloudfront.net` name or your own domain.
- **Behaviors** match URL paths (`/images/*`) to origins and cache rules.
- **Cache policy** says what makes a cache entry unique and how long it lives.
- Lock S3 origins with **Origin Access Control (OAC)** so only CloudFront can read them.
- **Functions** (CloudFront Functions, Lambda@Edge) run small code at the edge.
- **Global Accelerator** gives **2 static anycast IPs** and routes TCP/UDP to your endpoints (ALB, NLB, EC2, Elastic IP) over the AWS backbone. It does **not** cache.
- Rule of thumb: **cacheable web content = CloudFront. Dynamic non-HTTP or static-IP needs = Global Accelerator.**

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **CDN** | A network of servers around the world that serve cached content |
| **Edge location** | A CloudFront site near users that caches and serves content |
| **Regional edge cache** | A larger middle cache layer between edges and the origin |
| **Origin** | Where the real content lives (S3, ALB, EC2, any public URL, VPC origin) |
| **Distribution** | One CloudFront configuration (domains, origins, behaviors, TLS) |
| **Behavior** | A rule that matches a path pattern and says which origin and policies to use |
| **Cache key** | The parts of a request that make an entry unique (path, chosen headers, query strings, cookies) |
| **TTL** | How long an object stays cached |
| **Cache hit / miss** | Served from cache / had to ask the origin |
| **Invalidation** | Asking CloudFront to drop cached objects before TTL ends |
| **OAC** | Origin Access Control: lets CloudFront sign requests to S3 (replaces the older OAI, Origin Access Identity) |
| **Price class** | Which set of edge regions you use, to control cost |
| **Anycast** | One IP address announced from many places; the network routes you to the nearest |
| **Accelerator** | The Global Accelerator resource that owns the two static IPs |
| **Listener / endpoint group / endpoint** | GA building blocks: ports to listen on, a region's set of endpoints, and the target itself |
| **Traffic dial** | Percentage of traffic sent to a region (for drains and testing) |
| **ACM** | AWS Certificate Manager (free TLS certificates) |

---

## 🟢 Level 1 - Beginner: the basics

### CloudFront: how a request flows

1. A user types `www.example.com`. DNS (Domain Name System) returns CloudFront IP addresses chosen to be near the user.
2. The user connects to the nearest **edge location** and does the TLS handshake there (short distance, fast).
3. The edge looks in its cache using the **cache key**.
4. **Hit:** return it immediately.
5. **Miss:** ask the **regional edge cache**. If that misses, fetch from the **origin** over the AWS backbone (a persistent, optimized connection), store the copy and return it.
6. Next user nearby gets a hit.

```mermaid
flowchart LR
    U["User in Paris"] --> E["Edge location<br/>Paris"]
    E -->|"hit"| U
    E -->|"miss"| R["Regional edge cache<br/>Frankfurt"]
    R -->|"miss"| O["Origin<br/>S3 or ALB in us-east-1"]
    O --> R
    R --> E
```

Even for **uncached** (dynamic) content CloudFront often helps: the user-to-edge hop is short, and the edge reuses warm connections to the origin.

### What can be an origin?

| Origin | Notes |
|---|---|
| **S3 bucket** | Most common for static sites and assets. Use OAC and keep the bucket private (see [044-s3](../../05-storage-and-databases/044-s3/README.md)) |
| **ALB / NLB / EC2** | Dynamic apps (see [026-elastic-load-balancing](../026-elastic-load-balancing/README.md)). A **VPC origin** lets CloudFront reach a private ALB, NLB or EC2 inside your VPC |
| **API Gateway, Lambda function URL** | Serverless backends |
| **Any HTTP server** | On-prem or another cloud (a "custom origin") |
| **MediaPackage / MediaStore** | Video origins |

### Domain names and TLS

- Every distribution gets `d111111abcdef8.cloudfront.net`.
- To use `www.example.com`, add it as an **alternate domain name (CNAME)**, attach a certificate from **ACM**, and point DNS to the distribution with a Route 53 **Alias** record (see [025-route53](../025-route53/README.md)).
- **Important trap:** the ACM certificate used by CloudFront **must be in us-east-1** (N. Virginia), even if your origin is elsewhere.

### First hands-on: a private S3 site behind CloudFront

**Cost:** S3 pennies. CloudFront has an always-free allowance (a monthly amount of data transfer out and requests; check the pricing page for the current figures). New accounts may see this inside the free plan.

**Console steps**

1. Create a bucket `my-site-bucket-123` (unique name!) in `us-east-1`. Leave **Block all public access ON** (the default).
2. Upload a file `index.html` with some text such as `Hello from the edge`.
3. Open **CloudFront, Create distribution**.
4. Origin domain: choose your S3 bucket. Origin access: **Origin access control settings (recommended)**, create a new OAC with defaults.
5. Viewer protocol policy: **Redirect HTTP to HTTPS**.
6. Default root object: `index.html`.
7. WAF: choose not to enable for the lab (or accept the recommended basic protection if offered; it may add cost).
8. Click **Create distribution**. CloudFront shows a banner with a **bucket policy** to copy. Click **Copy policy**, then open the bucket, **Permissions, Bucket policy**, paste and save.
9. Wait until Last modified changes from **Deploying** to a date (a few minutes).
10. Open `https://<your-domain>.cloudfront.net/`.

✅ You should see "Hello from the edge". Opening the S3 URL directly gives **403 Access Denied**, which is correct.

**Same with commands (shortened; the Console is easier for first time)**

```bash
# Create the bucket (private by default)
aws s3 mb s3://my-site-bucket-123 --region us-east-1
echo "Hello from the edge" > index.html
aws s3 cp index.html s3://my-site-bucket-123/index.html

# OAC and distribution need JSON config files. List what exists:
aws cloudfront list-distributions --query "DistributionList.Items[].{Id:Id,Domain:DomainName,Status:Status}"
```

`aws cloudfront create-distribution` takes a long JSON document (`--distribution-config file://dist.json`). For learning, build the first one in the Console, then read it back with `aws cloudfront get-distribution-config --id E1ABCDEF234567` and reuse the JSON.

**What just happened?**

- CloudFront got a **copy of the file from S3** the first time and stored it at the edge.
- The **OAC** made CloudFront sign its S3 requests; the **bucket policy** allows only that distribution. The bucket stays private.
- The `x-cache` response header tells you what happened. Try:

```bash
curl -sI https://d111111abcdef8.cloudfront.net/ | grep -i -E "x-cache|age|via"
```

First request: `x-cache: Miss from cloudfront`. Second: `x-cache: Hit from cloudfront` and an `age:` number of seconds.

### Global Accelerator in 60 seconds

A normal app has DNS names that map to IPs in one region. Users cross the public internet for most of the trip. With Global Accelerator:

1. You create an **accelerator**. AWS gives you **two static IPv4 addresses** (anycast).
2. Those IPs are announced from **edge locations worldwide**. A user's traffic enters AWS at the nearest edge.
3. From there the traffic rides the **AWS private backbone** to the best healthy **endpoint**.
4. If a region fails, traffic moves to the next region in seconds, because the IPs never change and no DNS cache needs to expire.

```mermaid
flowchart LR
    U1["User in Tokyo"] --> A["Anycast IP A + IP B<br/>Global Accelerator"]
    U2["User in Dallas"] --> A
    A --> R1["us-east-1 ALB"]
    A --> R2["ap-southeast-1 ALB"]
```

Global Accelerator needs no cache, no certificates (it works at Layer 4 and is protocol-agnostic).

---

## 🟡 Level 2 - Practitioner: using it for real

### Behaviors and cache policies (the heart of CloudFront)

A distribution has one **default behavior** (path `*`) and extra behaviors for patterns. The most specific pattern wins.

| Path pattern | Origin | Cache policy idea |
|---|---|---|
| `/static/*` | S3 | Long TTL (1 year), use file hashes in names (`app.3fa9.js`) |
| `/api/*` | ALB | Caching disabled, forward needed headers/cookies |
| `*` (default) | S3 or ALB | Short TTL (minutes) for HTML |

Three policy types attach to a behavior:

| Policy | Question it answers |
|---|---|
| **Cache policy** | What is in the cache key, and what are min/default/max TTL? |
| **Origin request policy** | What extra headers/cookies/query strings should be sent to the origin *without* becoming part of the cache key? |
| **Response headers policy** | Add CORS (Cross-Origin Resource Sharing) or security headers (HSTS, `X-Content-Type-Options`) to responses |

AWS provides **managed policies** such as `CachingOptimized`, `CachingDisabled`, `AllViewer`. Start with them.

**The cache-key golden rule:** include only what changes the response. Every extra header or cookie in the key splits the cache into more copies and lowers your hit ratio. Never put `Cookie` or `Authorization` in the key for content that is the same for everybody.

### How TTL is decided

1. The origin sends `Cache-Control: max-age=...` or `Expires`.
2. CloudFront clamps it between the cache policy **min TTL** and **max TTL**.
3. If the origin sends nothing, **default TTL** (24 hours for managed policies like CachingOptimized) is used.
4. When the TTL ends, CloudFront revalidates with `If-Modified-Since` or `ETag`; a `304 Not Modified` is cheap.

### Invalidation and versioning

- **Invalidate:** `aws cloudfront create-invalidation --distribution-id E1ABCDEF234567 --paths "/index.html" "/images/*"`. The first 1,000 invalidation paths each month are free; after that each path is charged.
- **Better: version your files.** `app.v42.js` or `app.3fa9.js` gets a new URL, so no invalidation is needed. Keep HTML short-lived and assets long-lived.
- Invalidation propagates in seconds to minutes. Do not use it as a deploy habit for hundreds of paths.

### Restricting access to content

| Tool | Use for |
|---|---|
| **Signed URLs** | One file for one person for a limited time (a paid download) |
| **Signed cookies** | Many files (a whole video library or `/premium/*`) |
| **Geo restriction** | Allow or block countries |
| **WAF web ACL** | Block bad IPs, SQL injection, bots, rate limits |
| **Field-level encryption** | Encrypt specific form fields at the edge |
| **Custom header + ALB rule** | Prove traffic came through CloudFront |

For signed URLs use **key groups** with a public key you upload; the private key stays with your app. (Older "trusted signers" with root keys are discouraged.)

### Edge code

| Option | Language | Runs | Good for | Limits |
|---|---|---|---|---|
| **CloudFront Functions** | JavaScript (small subset) | At the edge, viewer request/response | URL rewrites, redirects, header edits, simple auth token checks | Sub-millisecond, tiny size, no network calls |
| **Lambda@Edge** | Node.js, Python | Regional edge cache, four event types | Heavier logic, network calls, A/B tests, image tweaks | Higher latency and cost; function is deployed from us-east-1 |
| **Edge KeyValueStore** | Data for Functions | At edge | Redirect maps and feature flags | Small data sets |

Tiny example of a CloudFront Function that adds `index.html` to folder URLs:

```javascript
function handler(event) {
    var request = event.request;
    var uri = request.uri;
    if (uri.endsWith('/')) {
        request.uri += 'index.html';
    }
    return request;
}
```

### Mini scenario 1: static site with a single-page app (SPA)

React apps handle routes in the browser. A request for `/orders/42` would 404 from S3.

1. In the distribution, **Error pages**: map 403 and 404 to `/index.html` with response code **200**.
2. Assets under `/assets/*` get a one-year cache. `index.html` gets a short TTL (60 s) or is invalidated on deploy.

### Mini scenario 2: dynamic app on an ALB

1. Origin = ALB (HTTPS to origin, origin protocol policy **HTTPS only**).
2. Behavior `/api/*` uses `CachingDisabled` and `AllViewerExceptHostHeader` origin request policy.
3. Behavior `/static/*` uses `CachingOptimized`.
4. Lock the ALB: security group allows only the CloudFront managed prefix list (`com.amazonaws.global.cloudfront.origin-facing`), plus a secret header check, or use a VPC origin so the ALB is private.
5. Attach WAF to the distribution, not the ALB, to stop attacks at the edge.

### Mini scenario 3: global TCP game server with Global Accelerator

```bash
# The Global Accelerator API is in us-west-2 for all configuration calls
aws globalaccelerator create-accelerator \
    --name demo-accel --ip-address-type IPV4 --enabled \
    --region us-west-2

aws globalaccelerator create-listener \
    --accelerator-arn arn:aws:globalaccelerator::123456789012:accelerator/11111111-2222-3333-4444-555555555555 \
    --protocol TCP --port-ranges FromPort=443,ToPort=443 \
    --region us-west-2

aws globalaccelerator create-endpoint-group \
    --listener-arn arn:aws:globalaccelerator::123456789012:accelerator/11111111-2222-3333-4444-555555555555/listener/abcd1234 \
    --endpoint-group-region us-east-1 \
    --endpoint-configurations EndpointId=arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/demo-alb/0123456789abcdef,Weight=128 \
    --region us-west-2
```

Add a second endpoint group in another region and GA sends each user to the closest healthy one. Use **traffic dials** to shift 10% of traffic for tests or to drain a region before maintenance. Turn on **client IP preservation** for ALB endpoints (on by default for ALB) so your app sees the real client address.

### CloudFront vs Global Accelerator quick compare

| Need | CloudFront | Global Accelerator |
|---|---|---|
| Caching static content | Yes | No |
| Static IPs | No (IPs change; allow-list via ranges) | Yes, 2 anycast IPs |
| Protocols | HTTP, HTTPS, WebSocket, (some) gRPC | Any TCP or UDP |
| Edge code | Yes | No |
| Failover | Origin groups (primary/secondary) | Health-checked multi-region in seconds |
| Pricing | Per GB and per request (plus extras) | Hourly per accelerator + data transfer premium (DT-Premium) per GB |
| Best for | Websites, media, APIs with cacheable parts | Games, VoIP, IoT, multi-region TCP/UDP, fixed-IP needs |

### Pricing model (what you pay for)

**CloudFront**

- **Data transfer out** to viewers (per GB, tiered by volume and region of the edge).
- **HTTP/HTTPS requests** (per 10,000 or per million).
- **Invalidations** beyond the free monthly allowance, Lambda@Edge/Functions invocations, real-time logs, Origin Shield, field-level encryption, dedicated IP custom SSL (legacy).
- **Free:** the always-free tier includes a monthly amount of transfer and requests (historically 1 TB and 10 million requests). Data transfer **from AWS origins to CloudFront is free**.
- **Flat-rate plans:** AWS introduced flat-rate pricing plans (a monthly price that bundles CDN, WAF and more with no overage). Check the pricing page for the current plan names, tiers and who can use them.
- **Price classes:** All, 200, 100. Lower classes use fewer (cheaper) edge regions and cost less but may add latency in excluded regions.

**Global Accelerator**

- A fixed **hourly fee per accelerator**.
- **Data Transfer Premium** per GB, on top of normal EC2 data transfer, by source and destination region.
- Check the pricing page for rates.

### Monitoring and troubleshooting

| Signal | Where |
|---|---|
| Requests, bytes, 4xx/5xx error rate | CloudFront console reports and CloudWatch (metrics are in `us-east-1`) |
| **Cache hit ratio** | CloudFront console, Cache statistics. Aim as high as sensible (above 90% for static sites) |
| Standard logs | S3 bucket (delayed, per request) |
| Real-time logs | Kinesis Data Streams (seconds) |
| Edge function errors | CloudWatch Logs (in the region nearest the user for Lambda@Edge) |
| GA flows | Flow logs to S3, CloudWatch metrics for health and traffic |

| Symptom | Likely cause | Fix |
|---|---|---|
| **403 Access Denied from S3** | Bucket policy missing/incorrect for OAC, or file missing | Re-copy the bucket policy; check object key; with a missing object and no `s3:ListBucket` permission S3 returns 403, not 404 |
| **502 Bad Gateway** | CloudFront cannot connect or TLS fails to origin | Check origin protocol, valid certificate with matching hostname on origin, security group |
| **504 Gateway Timeout** | Origin too slow (default response timeout 30 s) | Speed up origin; raise the response timeout (up to the quota) |
| **Old content still shows** | Cached | Invalidate or use versioned file names; check TTLs |
| **Everybody gets the same personalized page** | Cookie/header not in cache key (or content cached by mistake) | Use `CachingDisabled` for personal paths or add the cookie to the key |
| **Low hit ratio** | Too many query strings/headers in key | Trim cache key; normalize query strings |
| **Custom domain gives certificate error** | Certificate not in us-east-1 or missing alternate domain | Issue a cert in ACM us-east-1 and add the CNAME to the distribution |
| **Changes take minutes** | Distribution deploys globally | Wait for status Deployed |

---

## 🔴 Level 3 - Architect: designing with it

### Pattern options

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **S3 + CloudFront (OAC)** | Cheapest, highly scalable, private bucket | Static only | Websites, downloads, SPAs |
| **CloudFront + ALB** | Edge TLS, caching of cacheable routes, WAF at the edge, DDoS absorption | Cache-key design needed | Public web apps and APIs |
| **CloudFront + multiple origins** | One domain: `/` to S3, `/api` to ALB, `/video` to MediaPackage | Behavior complexity | Mixed apps (monolith migration, micro-frontends) |
| **CloudFront origin groups** | Automatic failover to a secondary origin on 5xx/timeouts | Only for GET/HEAD/OPTIONS; failover is per request | Static content with a replica bucket in another region |
| **Global Accelerator + ALB/NLB** | Static IPs, quick multi-region failover, good for non-HTTP | No caching; hourly + premium transfer fees | Games, VoIP, fixed-IP partners, active/active regions |
| **Route 53 latency or failover routing** | Cheap, simple | DNS caching delays failover | Standard multi-region web without strict RTO |
| **CloudFront + Global Accelerator** | Not usually combined; GA can front an ALB used as a CloudFront origin only in special cases | Complexity | Rarely; pick one per traffic type |
| **Third-party CDN** | Vendor features, multi-CDN | Extra contracts, split tooling | Multi-CDN strategy or specific vendor needs |

### Performance design

- **Cache hit ratio is the metric.** Measure it, tune the key, then raise TTLs. Use **Origin Shield** (an extra centralized cache layer in one region you choose) to collapse many regional misses into one origin request. It pays off when the origin is weak or far, or when content is popular worldwide.
- **Compression:** enable Gzip and Brotli on the cache policy so CloudFront compresses text responses.
- **HTTP/2 and HTTP/3** are supported to viewers; enable HTTP/3 for mobile users on lossy networks.
- **Keep-alive to the origin:** raise origin keep-alive timeout for fewer new connections.
- **Stale content:** `stale-while-revalidate` and `stale-if-error` directives let edges serve stale copies while refreshing or if the origin is down.
- **Request collapsing:** identical simultaneous misses are collapsed into one origin fetch (helps flash crowds for cacheable objects).
- **Large files:** range requests are supported; for huge video use segmenting (HLS/DASH) and MediaPackage.

### Resilience and failure modes

- CloudFront edge locations are highly distributed, and AWS publishes an SLA (check the current service level agreement page for the percentage). The **origin** is still your weak point: plan its HA (multi-AZ ALB, S3).
- **Origin groups** give automatic failover to a standby origin per request.
- **Custom error pages and error caching minimum TTL:** by default CloudFront caches 5xx errors briefly (10 seconds). Tune this so an origin hiccup does not stick for long, or does not hammer a failing origin.
- **Global Accelerator health checks** run against endpoints; unhealthy endpoints are removed within seconds. Each endpoint group lives in one region. For DR, keep a warm standby region at 0% traffic dial and raise it on failure.
- Failover at the **edge** is faster than DNS because anycast IPs never change; Route 53 TTLs and client DNS caches (which often ignore TTL) can delay recovery by minutes.

### Security

- **Always use OAC for S3**, never public buckets. Legacy OAI is not recommended for new work and OAC supports SSE-KMS-encrypted buckets and all regions.
- **Force HTTPS** (redirect or HTTPS only) and set a **minimum TLS version** security policy (pick the newest recommended).
- **Encrypt to the origin:** origin protocol HTTPS only, and a valid origin certificate.
- **WAF + Shield:** Shield Standard is automatic. Add WAF rate-based rules, bot control and managed rule groups (see [099-waf-and-shield](../../11-security/099-waf-and-shield/README.md)). Shield Advanced adds cost protection and response support.
- **Secrets in headers:** a custom header from CloudFront to the origin (rotated regularly) is a quick way to ensure origin traffic came via the CDN. VPC origins are cleaner because the origin has no public path.
- **Response security headers policy:** HSTS, CSP, X-Frame-Options.
- **IAM:** separate people who may deploy distributions from people who may invalidate; restrict `cloudfront:CreateDistribution` (a rogue distribution can proxy content under your account). Use a **service control policy** (SCP) at the organization level for guardrails.
- **Logging:** standard logs to a central S3 log archive account; CloudTrail records all configuration changes (see [092-cloudtrail](../../10-observability/092-cloudtrail/README.md)).
- **GA security:** security groups on the endpoint still apply. With client IP preservation the app sees real client addresses, so source-IP rules work.

### Networking considerations

- CloudFront uses public IP ranges. Publish them to partners from the AWS **ip-ranges.json** file (service `CLOUDFRONT`) or use the managed prefix list in security groups.
- For a **private ALB or EC2 origin** use **VPC origins**, so no public IP and no internet path are needed.
- GA endpoints must be in AWS regions. On-prem endpoints are not supported directly; put a load balancer in a region.
- GA custom routing accelerators map users to specific EC2 instance ports (for game sessions).
- GA accelerators can be IPv4 or dual-stack. You may bring your own IP addresses (BYOIP) to GA.

### Quotas and limits (defaults; check Service Quotas)

| Item | Typical default |
|---|---|
| CloudFront distributions per account | 200 |
| Alternate domain names per distribution | 100 |
| Origins per distribution | 25 |
| Behaviors per distribution | 25 (can be raised) |
| Max object size served from cache | 30 GB |
| Origin response timeout | 30 s (raisable) |
| Invalidation paths in progress | Up to several thousand wildcard/non-wildcard paths |
| CloudFront Functions size | 10 KB code, 1 ms-ish execution budget |
| Lambda@Edge viewer events | Max 5 s, 40 KB response; origin events up to 30 s |
| GA accelerators per account | 20 |
| GA listeners per accelerator | 10 |
| GA endpoint groups per listener | one per region |

Numbers are indicative. Always verify against the current CloudFront and Global Accelerator quotas pages.

### Cost levers

- **Raise the cache hit ratio.** Every hit avoids origin compute and origin egress.
- **Price class 100/200** if your users are in a few regions.
- **Compress** text assets (smaller bytes, lower transfer cost).
- **Committed spend:** a CloudFront **Security Savings Bundle** or committed-use pricing can cut cost for steady traffic (check current offers).
- **Data transfer from S3/ALB to CloudFront is free**, so putting CloudFront in front of S3 often reduces the bill versus serving S3 directly to the internet.
- **Avoid** Lambda@Edge where a CloudFront Function suffices (an order of magnitude cheaper).
- **GA:** consolidate listeners under one accelerator; delete idle ones (hourly fee).
- **Real-time logs** are costly at scale; sample them.

### When NOT to use

- **CloudFront** for ultra-personal, uncacheable, tiny regional apps used from one city (limited benefit, but still gives WAF/TLS). Also not for non-HTTP traffic.
- **Global Accelerator** for plain web content you could cache; for single-region internal apps; when DNS-based failover is enough and cost matters.
- Do not use either as the only security control.

### Equivalents in other clouds

| AWS | Google Cloud | Azure |
|---|---|---|
| CloudFront | Cloud CDN (with Global External Application LB) / Media CDN | Azure Front Door / Azure CDN |
| Global Accelerator | Global external load balancer (Premium tier, anycast) | Front Door (anycast), Traffic Manager (DNS) |
| Lambda@Edge / Functions | Service Extensions / Cloud Run behind LB | Front Door Rules Engine, Azure Functions |

### Anti-patterns

- Caching personalized pages by forgetting cookies or `Authorization` in the key.
- Cache key containing all query strings and all headers (hit ratio near zero).
- Invalidating `/*` on every deploy instead of versioning assets.
- Public S3 bucket website endpoint as the origin (loses OAC and private access).
- Certificate created in the wrong region.
- No WAF, and an ALB open to the whole internet so attackers bypass CloudFront.
- Using Global Accelerator to "speed up" static sites that CloudFront would cache for less money.

---

## 🌍 Real-world example

**Story: a news site with readers in 40 countries.** The origin is an ALB with web servers in `us-east-1`. Baseline is 4,000 requests/second, mostly articles and images. A breaking story spikes this to 60,000 requests/second.

```mermaid
flowchart TB
    U["Readers worldwide"] --> CF["CloudFront + WAF"]
    CF -->|"/img/* and /static/*"| S3["S3 bucket<br/>OAC"]
    CF -->|"articles (60 s TTL)"| ALB["ALB us-east-1"]
    ALB --> APP["App servers"]
```

Numbers and reasoning:

- Article HTML has a 60-second TTL with `stale-while-revalidate`. At peak, 60,000 requests/sec per second collapse into a few hundred origin fetches because of request collapsing and Origin Shield.
- Images and JS are versioned and cached for a year (hit ratio about 98%).
- Hit ratio overall climbs from 82% to 95%. The origin fleet stays at 12 instances instead of the 200 that would be needed without a CDN.
- WAF rate rule blocks a scraper hitting 5,000 requests/min from a few IPs.
- A separate **live blog websocket** is served by CloudFront (WebSocket is supported) with caching disabled on `/live/*`.
- A game-style companion app for an interactive quiz uses **Global Accelerator** with two ALB regions, because it needs UDP and fast regional failover. That costs about a fixed hourly amount plus a premium per GB, which the team accepts for the failover guarantee.

---

## 🧹 Clean up

CloudFront distributions must be **disabled** before deletion, and disabling takes a few minutes.

```bash
# 1. Disable the distribution (Console: select, Disable), then wait for Status = Deployed
aws cloudfront get-distribution-config --id E1ABCDEF234567 > dist.json
# edit "Enabled": false in the config, then update with the returned ETag:
# aws cloudfront update-distribution --id E1ABCDEF234567 --if-match <ETag> --distribution-config file://config-only.json

# 2. Delete it once disabled and deployed
aws cloudfront delete-distribution --id E1ABCDEF234567 --if-match <ETag>

# 3. Empty and delete the bucket
aws s3 rm s3://my-site-bucket-123 --recursive
aws s3 rb s3://my-site-bucket-123

# 4. Global Accelerator: disable, then delete (stops hourly fee)
aws globalaccelerator update-accelerator --accelerator-arn <arn> --no-enabled --region us-west-2
aws globalaccelerator delete-listener --listener-arn <listener-arn> --region us-west-2
aws globalaccelerator delete-accelerator --accelerator-arn <arn> --region us-west-2
```

The Console path (Disable, wait, Delete) is simpler. Delete endpoint groups before listeners, and listeners before the accelerator. Also remove OAC entries, any Route 53 records and ACM test certificates you no longer need.

---

## ⚠️ Common mistakes

- Putting the ACM certificate in the wrong region (CloudFront needs us-east-1).
- Making the S3 bucket public instead of using OAC.
- Forgetting the bucket policy step after creating OAC (403 errors).
- Putting cookies or all headers in the cache key.
- Not setting a **default root object**, so `https://domain/` returns an error.
- Relying on invalidation for every release.
- Caching HTML for a day and then being unable to roll back.
- Leaving the origin ALB open to the internet so users bypass the CDN and WAF.
- Expecting Global Accelerator to cache or compress content.
- Forgetting to disable then delete (CloudFront will not delete an enabled distribution; GA bills hourly until deleted).

---

## ✅ Check yourself

**Beginner**

1. What is the difference between a cache hit and a cache miss?
2. Why does a private S3 bucket still work behind CloudFront?
3. What two things does Global Accelerator give you that CloudFront does not?

<details><summary>Answers</summary>

1. A hit means the edge already has the object and returns it immediately. A miss means it must fetch it from the origin first (and then caches it).
2. Origin Access Control lets CloudFront sign its requests, and the bucket policy allows only that distribution. Users never touch S3 directly.
3. Two static anycast IP addresses, and support for any TCP/UDP traffic with fast health-based multi-region failover (it does not cache).

</details>

**Architect**

4. Your hit ratio is 40% on a site that should be mostly static. What do you check?
5. A partner demands a fixed IP allow-list for your global app but you need low-latency multi-region failover. What do you propose?

<details><summary>Answers</summary>

4. The cache key (too many query strings, headers or cookies), TTLs (origin sends `no-store` or very short max-age), unversioned assets being invalidated, unique URLs (session IDs in the URL), and whether Origin Shield or compression could help. Use standard logs or the cache statistics report to find top missing paths.
5. Global Accelerator with two static IPs in front of regional ALBs/NLBs, using health checks and traffic dials for failover. CloudFront cannot give fixed IPs. If caching also matters, serve static assets through CloudFront on a separate hostname.

</details>

---

## 🎤 Interview questions

<details><summary>1. How would you design CloudFront for a site with both static assets and a login-protected API?</summary>

One distribution, two or more behaviors. `/static/*` goes to S3 via OAC with a long cache. `/api/*` goes to the ALB with caching disabled and a policy that forwards `Authorization`, cookies and needed headers. WAF at the edge, HTTPS only, ALB locked to CloudFront.

</details>

<details><summary>2. What is the difference between OAC and OAI?</summary>

OAI is the older mechanism. OAC is newer, signs requests with SigV4, supports all S3 regions, SSE-KMS and dynamic requests (PUT/DELETE). New distributions should use OAC.

</details>

<details><summary>3. CloudFront Functions or Lambda@Edge?</summary>

Functions for tiny, very fast viewer-side tasks (rewrite, redirect, header, token checks), at far lower cost. Lambda@Edge when you need more runtime, network calls, bigger payloads or origin-side events.

</details>

<details><summary>4. How does Global Accelerator speed up traffic and fail over faster than DNS?</summary>

Anycast IPs bring users onto the AWS backbone at the nearest edge, avoiding much of the public internet. Because the IPs never change, failover is a routing decision based on endpoint health, not a DNS record that clients may cache.

</details>

<details><summary>5. How do you roll out a change safely and avoid stale content?</summary>

Version asset file names, keep HTML TTL short, invalidate only HTML paths, and use CloudFront continuous deployment (staging distribution with a traffic share) for risky behavior changes.

</details>

<details><summary>6. How do you reduce origin load during a traffic spike?</summary>

Raise cache hit ratio (cache key tuning, TTLs), enable Origin Shield, use stale-while-revalidate, collapse requests, and rate-limit abusive clients with WAF.

</details>

---

## 📚 Official docs

- [What is Amazon CloudFront?](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [Restrict access to an S3 origin (OAC)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Control the cache key with a cache policy](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html)
- [CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/)
- [What is AWS Global Accelerator?](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html)
- [Global Accelerator pricing](https://aws.amazon.com/global-accelerator/pricing/)

---

## 🔗 Related topics

- Previous: [026-elastic-load-balancing](../026-elastic-load-balancing/README.md)
- Next: [028-vpc-peering](../028-vpc-peering/README.md)
- Related: [025-route53](../025-route53/README.md)
- Related: [044-s3](../../05-storage-and-databases/044-s3/README.md)
- Related: [098-acm-certificates](../../11-security/098-acm-certificates/README.md)
- Related: [099-waf-and-shield](../../11-security/099-waf-and-shield/README.md)
