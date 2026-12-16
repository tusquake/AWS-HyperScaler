# 094. CloudWatch Synthetics and Canaries

> CloudWatch Synthetics runs small scripts called canaries on a schedule that behave like a user, so you find out your site or API is broken before your customers do.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** Around $0.10 to $1 if you run one canary every 5 minutes for a few hours (billed per run, plus S3 and CloudWatch; delete at the end; check the pricing page)

All examples use **us-east-1** and the fake account id `123456789012`.

---

## 🧠 In plain English (real-world analogy)

Imagine a **mystery shopper** you hire to visit your shop every five minutes, around the clock. The shopper walks in, picks a product, goes to the till, pays and walks out. After each visit the shopper writes a short report: "it worked, took 42 seconds", or "the till was broken" and attaches a photo.

If real customers only come at lunchtime, you will not know the shop is broken at 3 am until the morning rush. The mystery shopper tells you immediately.

| Mystery shopper analogy | Synthetics term |
|---|---|
| The shopper | A **canary** |
| The shopper's route and steps | The **canary script** |
| Visits every 5 minutes | The **schedule** (`rate()` or `cron()`) |
| The report (pass or fail, how long) | **Metrics** (`SuccessPercent`, `Duration`) |
| Photos, receipts | **Artifacts** (screenshots, HAR files, logs) in S3 |
| "Call the manager if two visits fail in a row" | A **CloudWatch alarm** on the metrics |
| Shoppers sent from different towns | **Multi-location canaries** (check current support) |

The name comes from the **canary in the coal mine**: a small early warning.

> 💡 **Where the analogy breaks:** a real shopper is a human with judgment. A canary only follows the script you wrote. It can miss problems the script does not check, and if the site changes its layout the script may fail even though the site works.

---

## 🤔 Why does this exist?

- **Real traffic is not constant.** At night or on a low-traffic API, no customers means no errors in logs, so you cannot tell if you are up or down.
- **Metrics inside your system can look fine while the user path is broken.** CPU is fine, but DNS is wrong, a certificate expired, or the login page throws a JavaScript error.
- **Outside-in checking.** A canary sees what a user sees: DNS, TLS, redirects, front-end code, third-party scripts.
- **Test business flows, not just ports.** "Can someone log in and add an item to the cart?" is a better health check than "port 443 answers".
- **Measure availability and latency over time** to feed SLOs (service level objectives).

---

## ⚡ In one minute

- A **canary** is a script run on a schedule by CloudWatch Synthetics. Under the hood each canary is a **Lambda function** in your account using a Synthetics runtime and layer.
- Languages: **Node.js** and **Python** (with headless browser support via Playwright, Puppeteer or Selenium) and **Java** (no browser, for any service).
- It can check **URLs, REST APIs, full browser workflows, broken links, and visual changes** (screenshot comparison).
- Results go to **CloudWatch metrics** (namespace `CloudWatchSynthetics`), with artifacts (screenshots, logs, HAR files) saved in **S3**.
- You **alarm on the metrics**, usually `SuccessPercent` below 100 for a couple of runs.
- Canaries can run **as often as once per minute**, using `rate()` or `cron()` expressions.
- You pay **per canary run**, plus the small costs of S3, Lambda-related usage within the service, and logs. Check the pricing page.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Canary** | A script that runs on a schedule and reports pass or fail |
| **Blueprint** | A ready-made template: heartbeat monitor, API canary, broken link checker, visual monitoring, canary recorder, GUI workflow builder |
| **Runtime version** | The version of the Synthetics runtime (for example a Node.js Playwright runtime). Versions are deprecated over time, so check the supported list |
| **Handler** | The function in your script that Synthetics calls |
| **Artifact** | Output files stored in S3: screenshots, logs, HAR (HTTP Archive) files, reports |
| **HAR file** | A recording of all network requests a page made, with timings |
| **Headless browser** | A browser that runs without a visible window, controlled by code |
| **Schedule** | `rate(5 minutes)` or a `cron(...)` expression |
| **Success percent** | Percentage of recent runs that passed |
| **Execution role** | IAM role the canary uses to write to S3, CloudWatch and so on |
| **Canary run** | One execution of the script |
| **VPC canary** | A canary attached to a VPC so it can test private endpoints |
| **Group** | A way to organise canaries |
| **Application Signals** | CloudWatch feature that shows canaries on a service map and SLOs |

---

## 🟢 Level 1 - Beginner: the basics

### How a canary works under the hood

1. You create a canary: choose a blueprint or write code, choose a schedule, pick an S3 bucket for artifacts, and an IAM role.
2. CloudWatch Synthetics creates a **Lambda function** and a **Lambda layer** containing the Synthetics library. You normally never touch these directly.
3. On the schedule, the canary Lambda runs. It launches a headless browser (if needed), runs your steps, and uses the library to record **pass or fail per step**.
4. The library **publishes metrics** (`SuccessPercent`, `Duration`, `Failed`) and **uploads artifacts** (screenshots, logs, HAR) to your S3 bucket.
5. The canary page in the console shows recent runs, a screenshot timeline, and metric graphs. Your **alarms** watch the metrics.

```mermaid
flowchart LR
    SCH["Schedule<br/>every 5 min"] --> CAN["Canary<br/>(Lambda + Synthetics runtime)"]
    CAN -->|"HTTP/browser steps"| T["Your site or API"]
    CAN --> S3[("S3 artifacts<br/>screenshots, logs, HAR")]
    CAN --> M["CloudWatch metrics<br/>SuccessPercent, Duration"]
    M --> AL["Alarm"] --> SNS["SNS to team"]
```

### What you can test

| Canary type | Checks | Good for |
|---|---|---|
| **Heartbeat monitor** | Loads a URL, takes a screenshot | Is the page up? |
| **API canary** | Calls REST endpoints, checks status and body | Backend API health |
| **Broken link checker** | Crawls a page and tests every link | Marketing sites, docs |
| **Visual monitoring** | Compares screenshots to a baseline | Detect unintended UI changes |
| **GUI workflow builder** | Guided steps through a UI flow | Login, checkout, forms |
| **Canary recorder** | Records your clicks in a browser extension and builds a script | Quick start on complex flows |
| **Custom script** | Anything you can code | Full control |

### First hands-on: monitor a web page with a heartbeat canary

**Cost:** a canary running every 5 minutes is about 8,600 runs a month; run for just an hour or two, then delete it. Check the pricing page for the per-run price.

**Console steps**

1. Open **CloudWatch**, then **Application Signals**, then **Synthetics Canaries** (older consoles: **Synthetics Canaries**). Choose **Create canary**.
2. Choose **Use a blueprint**, then **Heartbeat monitoring**.
3. Name: `my-home-check`. Runtime version: choose the **latest** one offered (the console lists current versions).
4. **Application or endpoint URL:** `https://example.com` (use a site you own or a public test site that allows monitoring).
5. **Schedule:** **Run continuously** every **5 minutes**.
6. **Data retention:** keep the defaults (successful runs 31 days, failed runs 31 days; you can lower to save cost).
7. **Data storage:** choose **Create new bucket** for artifacts (a bucket named like `cw-syn-results-123456789012-us-east-1`).
8. **Access permissions:** **Create a new role**.
9. **CloudWatch alarms:** tick **Create alarm**. Choose **Create canary**.

**CLI (the equivalent in outline)**

```bash
# Bucket for artifacts and an execution role first (the console does this for you).
aws s3api create-bucket --bucket my-canary-artifacts-123456789012 --region us-east-1

# Script package: a zip with nodejs/node_modules/<file>.js (structure depends on runtime).
# Check the runtime's documentation for the exact folder layout and a current runtime version name.
aws synthetics create-canary \
  --name my-home-check \
  --artifact-s3-location s3://my-canary-artifacts-123456789012/my-home-check \
  --execution-role-arn arn:aws:iam::123456789012:role/my-canary-role \
  --schedule Expression="rate(5 minutes)" \
  --runtime-version <current-runtime-version-name> \
  --code S3Bucket=my-canary-artifacts-123456789012,S3Key=code/my-home-check.zip,Handler=heartbeat.handler \
  --region us-east-1

aws synthetics start-canary --name my-home-check --region us-east-1
aws synthetics get-canary-runs --name my-home-check --region us-east-1
```

Why `<current-runtime-version-name>`: runtime names include version numbers that change as AWS releases new ones and deprecates old ones. Run `aws synthetics describe-runtime-versions` to see the current names rather than copying an old one from a blog.

✅ **You should see:**

- Status moves from **Creating** to **Ready** to **Running**.
- After a few minutes the **Canaries** page shows `Passed` runs, with a screenshot of the page.
- Metrics `SuccessPercent` (100) and `Duration` in the `CloudWatchSynthetics` namespace.
- A folder in your S3 bucket with logs and screenshots for each run.

**What just happened?**

- Synthetics deployed a Lambda function on your behalf and scheduled it.
- Every 5 minutes it loaded the URL like a browser, recorded the result, and pushed metrics and screenshots.
- You can now alarm on `SuccessPercent` so a failing site pages your team without any real user complaint.

---

## 🟡 Level 2 - Practitioner: using it for real

### Runtimes and what to choose

| Language / framework | Browser? | Choose when |
|---|---|---|
| **Node.js + Playwright** | Yes (Chromium, Firefox, WebKit options as supported) | New browser-based canaries, modern tooling |
| **Node.js + Puppeteer** | Yes (headless Chrome) | Existing Puppeteer scripts |
| **Python + Selenium** | Yes (Chrome only) | Teams who know Python and Selenium |
| **Java** | No browser | Monitoring any service or API from Java code |

Runtimes are versioned and **old versions get deprecated**. Subscribe to the canary event (EventBridge) or check the runtime support page regularly, and use the **runtime update** feature, or the "safe canary update" dry-run, to move canaries to new versions without surprises.

### The script structure (concept)

A Node.js canary looks like this (illustrative; use the blueprint code from the console as a starting point since library function names depend on runtime):

```javascript
const synthetics = require('Synthetics');
const log = require('SyntheticsLogger');

const checkout = async function () {
  const page = await synthetics.getPage();

  await synthetics.executeStep('open-home', async function () {
    await page.goto('https://shop.example.com', { waitUntil: 'networkidle0', timeout: 30000 });
  });

  await synthetics.executeStep('search-product', async function () {
    await page.type('#search', 'coffee');
    await page.click('#search-button');
    await page.waitForSelector('.product-card', { timeout: 10000 });
  });

  log.info('Checkout flow finished');
};

exports.handler = async () => {
  return await checkout();
};
```

Key ideas:

- **`executeStep`** wraps each logical step. A step that throws marks the canary run **failed** and records a screenshot and step timing.
- Steps become a **StepName** metric dimension, so you can alarm on a specific step.
- Set explicit **timeouts**, otherwise a hung page makes the run time out at the canary limit.
- Never hard-code secrets in the script (see security below).

### API canary (no browser)

For REST APIs you test status codes and content using the HTTP step helpers, and assert on response body or latency:

```javascript
const synthetics = require('Synthetics');
const https = require('https');

const apiCheck = async function () {
  const requestOptions = {
    hostname: 'api.example.com', method: 'GET', path: '/v1/health', port: 443, protocol: 'https:'
  };
  const stepConfig = { includeRequestHeaders: false, includeResponseBody: true };
  await synthetics.executeHttpStep('health-endpoint', requestOptions, async (res) => {
    if (res.statusCode !== 200) throw new Error(`Unexpected status ${res.statusCode}`);
  }, stepConfig);
};
exports.handler = async () => { return await apiCheck(); };
```

### Mini scenario 1: alarm on failures

Create the alarm from the console, or with the CLI:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name my-home-check-failing \
  --namespace CloudWatchSynthetics \
  --metric-name SuccessPercent \
  --dimensions Name=CanaryName,Value=my-home-check \
  --statistic Average --period 300 \
  --evaluation-periods 2 --datapoints-to-alarm 2 \
  --threshold 100 --comparison-operator LessThanThreshold \
  --treat-missing-data breaching \
  --alarm-actions arn:aws:sns:us-east-1:123456789012:my-alerts \
  --region us-east-1
```

Why `breaching` on missing data: if the canary itself stops running (deleted schedule, broken role), silence should look like failure. Two consecutive datapoints reduce false pages from a single network blip.

### Mini scenario 2: test a private internal API from inside the VPC

Attach the canary to your **VPC** (subnets and a security group) so it can call an internal load balancer. Requirements:

- Private subnets with a route to the internet (NAT gateway) **or** VPC endpoints for S3 and CloudWatch, because the canary still needs to upload artifacts and publish metrics.
- Security group allowing outbound traffic to the target.
- Execution role with permissions to create network interfaces in the VPC.

This checks reachability and latency from **inside** the network, which public-internet canaries cannot do.

### Mini scenario 3: certificate expiry and broken links

- The **heartbeat** canary fails if TLS fails (expired or mismatched certificate), giving you an early signal. Also consider the **ACM** certificate topic for managed renewals, and a separate check for expiry dates on third-party certificates.
- The **broken link checker** blueprint runs nightly and fails if more than a set number of links return errors; useful for content-heavy sites.

### Mini scenario 4: visual monitoring

The visual monitoring blueprint takes a baseline screenshot on the first run, then compares later screenshots and fails if the difference is above a threshold. Mask areas that legitimately change (ads, clocks) to avoid false failures.

### Scheduling

| Expression | Meaning |
|---|---|
| `rate(1 minute)` | Every minute (the fastest) |
| `rate(5 minutes)` | Every 5 minutes |
| `rate(1 hour)` | Hourly |
| `cron(0 8 ? * MON-FRI *)` | 08:00 UTC Monday to Friday |
| Run once | Create then start with a single run for testing |

Choose the interval from your detection need: run every minute for critical user paths, every 5 to 15 for the rest. More frequent runs mean faster detection and higher cost.

### Integrations

| With | How |
|---|---|
| **CloudWatch alarms / SNS** | Alarm on `SuccessPercent` or `Duration` |
| **EventBridge** | Canary run status change events, to automate tickets or chat |
| **X-Ray / Application Signals** | Turn on active tracing; canaries appear on the service map with correlated traces |
| **Secrets Manager** | Fetch test credentials at run time (grant the role read access to that one secret) |
| **KMS** | Encrypt artifacts in S3 with a customer managed key |
| **CloudFormation / CDK / Terraform** | `AWS::Synthetics::Canary` resource, so canaries live with the application stack |
| **CodePipeline** | Run canaries after deploy as a smoke test (check status through the API) |
| **Dashboards** | Add canary widgets and alarm widgets |

### Cost model

- **Per canary run**, regardless of pass or fail. Cost scales with frequency times number of canaries.
- **S3** for artifacts (screenshots, logs, HAR). Set retention to control this.
- **CloudWatch metrics and logs** produced by the canary.
- **Data transfer / NAT gateway** for VPC canaries.
- **X-Ray tracing** adds trace charges.

Quick maths idea (use the real rate from the pricing page): runs per month equals `60 / interval_minutes x 24 x 30`. For a 5-minute interval that is 8,640 runs; for a 1-minute interval 43,200.

### Monitoring and troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Canary fails with a timeout | Page too slow, or step has no timeout, or the canary timeout is shorter than the flow | Add step timeouts, raise the canary timeout, split the flow |
| Fails only from the canary but works in your browser | Bot protection or WAF blocking the canary | Allow-list the canary (custom header or IP strategy) |
| `Access Denied` on S3 | Execution role missing S3 permissions or bucket policy | Fix the role |
| VPC canary fails to upload artifacts | No NAT or VPC endpoints | Add NAT gateway or endpoints for S3 and CloudWatch |
| Selector not found | The site changed its HTML | Update script, prefer stable selectors (`data-testid`) |
| Canary stuck in `Error` state | Runtime deprecated or code bug | Check runtime versions, update runtime safely |
| Metrics missing | Canary stopped | Start it; treat missing data as breaching in alarms |
| High cost | Too frequent, too many screenshots/HAR | Lower frequency; reduce artifact retention and screenshot count |

---

## 🔴 Level 3 - Architect: designing with it

### Where synthetic monitoring fits

| Signal | Tells you | Source |
|---|---|---|
| **Synthetic (canary)** | Does the key user journey work right now, from outside? | CloudWatch Synthetics |
| **RUM (real user monitoring)** | What real users experience in their browsers | CloudWatch RUM |
| **Metrics** | Health of internals | CloudWatch metrics |
| **Logs and traces** | Why it broke | Logs, X-Ray/OTel |

Synthetics give **availability and latency baselines at zero traffic**. RUM gives the real-world variety. Use both for customer-facing sites.

### Design patterns

1. **Critical-path canaries.** One canary per business-critical journey (login, search, checkout, payment callback). Not one per page.
2. **Layered checks.** Cheap API canaries every minute; heavier browser canaries every 5 to 15 minutes.
3. **Canary after deploy.** Pipeline triggers a one-off canary run (or checks the next run) as a smoke test, and rolls back on failure.
4. **Dedicated test accounts and data.** Canaries should use test users and sandbox payment methods, and be clearly identifiable in logs (a header like `x-synthetic: true`).
5. **Multi-region vantage points.** Run canaries from more than one region (deploy the same canary stack to several regions) so a region-specific issue is distinguished from a global one. Check whether multi-location canaries are available for your needs.
6. **Alert tiers.** One failed run is a warning; two or three consecutive failures page.
7. **Canary for dependencies.** Check third-party APIs you rely on (payment gateway, identity provider) so you know whom to blame quickly.

```mermaid
flowchart TD
    D["Deploy new version"] --> SM["Smoke canary<br/>run after deploy"]
    SM -->|"pass"| LIVE["Live traffic"]
    SM -->|"fail"| RB["Rollback"]
    LIVE --> C1["API canary<br/>every 1 min"]
    LIVE --> C2["Browser canary<br/>checkout flow, every 5 min"]
    LIVE --> C3["Canary in 2nd region"]
    C1 --> AL["Composite alarm"]
    C2 --> AL
    C3 --> AL
    AL --> P["Pager"]
```

### Trade-offs table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| CloudWatch Synthetics | Native, integrates with alarms, X-Ray, IaC; runs in your account (VPC possible) | Priced per run; limited locations compared to global SaaS | AWS-centric teams, private endpoints |
| Route 53 health checks | Very cheap, simple HTTP/TCP, drives DNS failover | No browser, no multi-step flow | Simple up/down and DNS failover |
| Third-party synthetic SaaS | Many global locations, rich UI | Extra vendor, cost, data leaves AWS | Global user base needing worldwide probes |
| Self-built scripts on Lambda/EventBridge | Full control | You build alarms, artifacts, retries | Very custom logic |
| CloudWatch RUM instead | Real user data | Needs real traffic | Busy public sites (use together with canaries) |
| Browser canary (Playwright/Puppeteer/Selenium) | Tests the real UI | Heavier, flaky if selectors change, more expensive | Critical UI flows |
| API-only canary | Cheap, stable, fast | Misses front-end bugs | Back-end services |

### Reliability of the monitor itself

- Canaries run on Lambda in **one region**. If that region is the problem, the canary may not report; **missing data as breaching** and a second-region canary cover this.
- Avoid **flaky canaries**; a canary that fails randomly trains people to ignore alerts. Use stable selectors, explicit waits, retries inside the script for known transient errors, and require 2 of 3 failures.
- Canary **runtime deprecation** is an operational risk. Track runtime versions with IaC and a regular upgrade cycle, and use the safe update feature.
- The canary concurrently uses Lambda capacity and respects account concurrency limits; very large numbers of canaries could affect other Lambda workloads in the account. Check quotas.
- Keep canaries **idempotent**: tests that create data (orders) must clean up or use a sandbox, or you will pollute production.

### Security and IAM

- The **execution role** should allow only: write to the artifact bucket/prefix, publish CloudWatch metrics in the `CloudWatchSynthetics` namespace, write logs, and (for VPC canaries) manage ENIs. Add `secretsmanager:GetSecretValue` only on the specific test-credential secret.
- **Never embed passwords or tokens in scripts**; scripts are readable by anyone who can read the canary. Use Secrets Manager or Parameter Store.
- Artifacts include **screenshots and HAR files** that can contain cookies, tokens or personal data. Encrypt the bucket with KMS, block public access, set retention, and keep access narrow.
- Use **test accounts with minimum privileges** and 2FA bypass methods designed for testing (for example a dedicated test tenant), not real user accounts.
- If your WAF rate-limits or challenges bots, create a controlled exception for canary traffic (custom header with a secret value, checked by the WAF) rather than disabling protection.
- Check the AWS docs "Security considerations for Synthetics canaries" before running canaries against sensitive systems.

### Cost levers

| Lever | Effect |
|---|---|
| Lower frequency for non-critical canaries | Linear reduction |
| API canary instead of browser canary where possible | Less compute time per run |
| Fewer steps and screenshots | Smaller artifacts, shorter runs |
| Retention: shorten success-artifact retention | Less S3 |
| One canary covering a flow, not many near-duplicates | Fewer runs |
| Avoid VPC canaries when public is enough | No NAT data processing |
| Delete canaries for retired environments | Stops silent spend |

### Limits and facts to know

- Fastest schedule: once per minute.
- Runtimes: Node.js (Puppeteer and Playwright), Python (Selenium), Java. Versions are deprecated on a schedule; check the runtime support list.
- A canary has a maximum run time (bounded by Lambda; check the current quota in docs), so long flows must be split.
- Quota on the number of canaries per region (default in the low hundreds; check Service Quotas).
- Canaries can run in **all commercial regions and GovCloud**.

### When NOT to use it

- For **load or performance testing**: canaries are single-user probes; use a load testing tool.
- For **unit, integration or contract testing** of code: use your CI test suites.
- When a **Route 53 health check** is enough (simple up/down plus DNS failover) and much cheaper.
- Pages that need CAPTCHA or interactive 2FA that you cannot bypass in a test tenant.
- For measuring real user device and network variety: use RUM.

### Equivalents in other clouds

| AWS | GCP | Azure |
|---|---|---|
| CloudWatch Synthetics canaries | Cloud Monitoring uptime checks / Synthetic Monitor (Cloud Functions based) | Application Insights availability tests (standard and multi-step via Playwright/Azure Functions) |
| Route 53 health checks | Uptime checks | Traffic Manager endpoint monitoring |
| CloudWatch RUM | (Firebase / third-party) | Application Insights browser telemetry |

### Anti-patterns

- A single heartbeat on the home page called "monitoring", while checkout has been broken for hours.
- Flaky canaries that page for every blip.
- Passwords hard-coded in scripts and S3 buckets with screenshots left public.
- Canaries creating real orders on production payment methods.
- Alarm on one failed run, causing alert fatigue.
- No alarm on missing data, so a stopped canary gives false confidence.
- Ignoring runtime deprecation notices until canaries stop working.
- Using canaries as a load test.

---

## 🌍 Real-world example

**Coffee Cart** (fictional) sells subscriptions through a web shop, with most traffic during the morning rush in two time zones. Outages overnight went unnoticed for hours; once a **TLS certificate on the payment callback host** expired at 02:00, and sales stopped until 08:30.

Design:

- **API canary** every 1 minute on `/v1/health` and `/v1/catalog` (about 43,200 runs/month each, cheap, no browser).
- **Browser canary** every 5 minutes running the flow: home, search, add to cart, reach the payment page (stops before paying, uses a sandbox coupon). About 8,640 runs/month.
- **Same canaries in a second region** (us-west-2) via the same IaC template.
- **Alarm:** `SuccessPercent < 100` for 2 of 3 runs, missing data as breaching. Pager topic for API canaries, chat topic for the browser canary.
- **Composite alarm:** page only if both the US-East and US-West canaries fail (real outage), ticket if only one fails (regional issue).

```mermaid
flowchart LR
    E["us-east-1 canaries<br/>API 1 min + browser 5 min"] --> A1["Alarms"]
    W["us-west-2 canaries<br/>same stack"] --> A2["Alarms"]
    A1 --> CP["Composite: both regions failing"]
    A2 --> CP
    CP --> PG["Pager"]
    A1 --> TK["Ticket if only one region"]
```

Numbers and result: the monthly bill was in the low tens of dollars (check the pricing page for the exact per-run rate). Mean time to detect an outage dropped from about 3 hours (customer emails) to under 4 minutes. The next certificate problem was caught within 3 minutes because the heartbeat failed on TLS, and the team added a separate expiry-date check at 30 days.

---

## 🧹 Clean up

```bash
# Stop then delete the canary (this also deletes the Lambda function if you pass the flag;
# check `aws synthetics delete-canary help` for the exact option name in your CLI version)
aws synthetics stop-canary --name my-home-check --region us-east-1
aws synthetics delete-canary --name my-home-check --region us-east-1

# Delete the alarm
aws cloudwatch delete-alarms --alarm-names my-home-check-failing --region us-east-1

# Empty and delete the artifact bucket
aws s3 rm s3://my-canary-artifacts-123456789012 --recursive
aws s3api delete-bucket --bucket my-canary-artifacts-123456789012 --region us-east-1

# Remove the execution role if created only for this lab
aws iam delete-role --role-name my-canary-role   # detach/delete attached policies first
```

A canary keeps running and billing every interval until stopped or deleted. Also check Lambda for leftover `cwsyn-my-home-check-*` functions and layers, and CloudWatch log groups named `/aws/lambda/cwsyn-*`.

---

## ⚠️ Common mistakes

1. **Leaving the canary running** after the lab.
2. **Alarm on a single failed run**, causing noise.
3. **Missing data not treated as breaching**, hiding a stopped canary.
4. **Hard-coding credentials** in the script.
5. **Using brittle CSS selectors** that break on every redesign.
6. **No timeouts** on steps.
7. **VPC canary without NAT or endpoints**, so artifacts and metrics fail to upload.
8. **Ignoring runtime deprecation notices.**
9. **WAF blocking canaries** with no allow strategy.
10. **Canaries that write real data** into production.

---

## ✅ Check yourself

**Beginner**

1. What is a canary in CloudWatch Synthetics?
2. Where do canary results go?
3. What is the fastest schedule?

<details><summary>Answers</summary>

1. A script that runs on a schedule (on Lambda, using a Synthetics runtime) and simulates a user or API client to check an endpoint or workflow.
2. Metrics in the `CloudWatchSynthetics` namespace, and artifacts (screenshots, logs, HAR files) in an S3 bucket.
3. Once per minute.
</details>

**Architect**

4. Design synthetic monitoring for a global e-commerce site that must detect regional outages without false pages.
5. Your canary fails whenever your WAF challenges it. What do you do?

<details><summary>Answers</summary>

4. Critical-path API and browser canaries per journey, deployed to at least two regions from the same IaC, alarms using 2 of 3 failures with missing data as breaching, a composite alarm paging only when multiple regions fail, plus CloudWatch RUM for real-user data, canary smoke test after each deploy, and sandbox data.
5. Do not disable the WAF. Add a controlled exception: a secret custom header value that only the canary sends, matched by a WAF rule that allows it (and rotate it via Secrets Manager), or allow-list canary egress IPs when using VPC with NAT.
</details>

---

## 🎤 Interview questions

<details><summary>1. How does CloudWatch Synthetics work?</summary>

It creates a Lambda function from your script plus a Synthetics layer, runs it on a schedule, records step results, publishes metrics, and stores artifacts in S3. You alarm on the metrics.
</details>

<details><summary>2. Canary or Route 53 health check?</summary>

Route 53 health checks are cheap, simple up/down checks and can drive DNS failover. Canaries test multi-step flows, browsers, content, and give screenshots and detailed metrics. Use health checks for failover, canaries for user journeys.
</details>

<details><summary>3. How would you test a private endpoint?</summary>

Run a VPC canary in private subnets with a route for artifact upload (NAT or VPC endpoints for S3 and CloudWatch), and a security group allowing outbound access to the target.
</details>

<details><summary>4. How do you avoid flaky canaries?</summary>

Stable selectors, explicit waits and timeouts, retries for transient steps, require multiple consecutive failures in the alarm, and keep flows short and focused.
</details>

<details><summary>5. How do you handle credentials in a canary?</summary>

Store test credentials in Secrets Manager, give the execution role read access to only that secret, fetch at run time, use dedicated least-privilege test accounts, and never log secret values.
</details>

<details><summary>6. What is the operational risk with canary runtimes?</summary>

Runtimes are versioned and deprecated over time. You must track versions and upgrade (using the safe update process), otherwise canaries can stop running.
</details>

---

## 📚 Official docs

- [Synthetic monitoring (canaries)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html)
- [Creating a canary](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries_Create.html)
- [create-canary (AWS CLI reference)](https://docs.aws.amazon.com/cli/latest/reference/synthetics/create-canary.html)
- [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)

---

## 🔗 Related topics

- Previous: [093 AWS Config](../093-aws-config/README.md)
- Next: [095 Managed Prometheus, Grafana and OpenTelemetry](../095-managed-prometheus-grafana-and-opentelemetry/README.md)
- Related: [090 CloudWatch alarms](../090-cloudwatch-alarms/README.md)
- Related: [091 X-Ray and tracing](../091-xray-and-tracing/README.md)
- Related: [Lambda basics](../../07-serverless-event-driven/070-lambda-basics/README.md)
- Related: [Secrets Manager and Parameter Store](../../11-security/097-secrets-manager-and-parameter-store/README.md)
