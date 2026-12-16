# 072. API Gateway

> Amazon API Gateway is the managed front door for your APIs. It receives HTTP or WebSocket requests, checks who is calling, applies limits, and forwards them to Lambda, containers or any HTTP backend.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** a few cents (HTTP API at about $1 per million requests, plus Lambda; delete at the end)

> Region used in examples: **us-east-1**. Account id `123456789012` is a placeholder.

## 🧠 In plain English (real-world analogy)

Think of a **hotel reception desk**.

- Guests (clients) never walk straight into the kitchen or the offices. They go to **reception**.
- Reception **checks the guest's ID** (authentication), **checks the booking** (authorization), and **limits how many people enter at once** (throttling).
- Reception then **calls the right department** (Lambda, a container service, another website).
- Reception can also **remember popular answers** (caching) and **keep a visitor log** (access logs).

| Analogy | API Gateway term |
|---|---|
| Reception desk | API Gateway |
| The list of services the hotel offers | The API (routes or resources and methods) |
| ID check | Authorizer (IAM, Cognito, Lambda, JWT) |
| Entry limit per minute | Throttling and usage plans |
| Department phone numbers | Integrations (backends) |
| Visitor log | Access logs, CloudWatch |
| Several desk versions (Live, Test) | Stages |
| Remembering common answers | Cache (REST APIs) |

**Where the analogy breaks:** a hotel desk is one place. API Gateway is a **fully managed, multi-AZ service** that scales automatically, and you can put it in front of thousands of "departments".

## 🤔 Why does this exist?

- Lambda functions and containers do not by themselves provide a polished public API with **auth, limits, versions and logs**.
- Putting authentication, throttling and request validation in every backend repeats work and invites bugs.
- You want **one stable URL** while backends change behind it.
- You want to **protect** backends from floods and abusive clients.
- Mobile and web apps need CORS, custom domains, TLS, API keys and monitoring without running servers.

## ⚡ In one minute

- Three API types: **HTTP API** (cheapest, simplest, low latency), **REST API** (most features), **WebSocket API** (two-way, real-time).
- **Integrations**: Lambda, any HTTP endpoint, AWS service APIs (REST only has the deepest service integrations), private resources through a VPC link.
- **Auth options:** IAM (SigV4 signed), Amazon Cognito, Lambda authorizers, and JWT authorizers (HTTP APIs).
- **Throttling:** default account limit of **10,000 requests per second** across APIs in a Region with a burst bucket of **5,000** (smaller defaults in some newer Regions; raisable).
- **Pricing:** pay per request. Example US East rates from the pricing page: HTTP API about **$1.00 per million**, REST API about **$3.50 per million**, WebSocket messages about $1.00 per million plus connection minutes. Data transfer extra.
- **Stages** (`dev`, `prod`) give separate URLs and settings per API deployment.
- **Timeouts:** integration timeouts are tight by default (about 29 seconds for REST). Long jobs belong behind async patterns.
- A **Lambda function URL** is an alternative when you need a simple endpoint with no gateway features.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| API | A set of URLs and methods other programs can call. |
| Route (HTTP API) | A method plus a path, for example `GET /orders`. |
| Resource and method (REST API) | A path (`/orders`) and a verb (`GET`) configured separately. |
| Integration | What the API calls to do the work. |
| Proxy integration | API Gateway passes the whole request to the backend and returns whatever it sends back. |
| Stage | A named deployment of an API (`prod`). |
| Deployment | A snapshot of the API configuration published to a stage (REST). |
| Authorizer | A component that decides whether the caller is allowed. |
| JWT | JSON Web Token. A signed token proving who the user is. |
| Usage plan / API key | REST API feature to limit and meter clients. |
| Throttling | Rejecting requests above a rate (HTTP 429). |
| CORS | Browser rule for calling an API from a different website origin. |
| Custom domain | Your own name such as `api.example.com` mapped to the API. |
| VPC link | A private connection from API Gateway to resources in your VPC. |
| Edge-optimized / Regional / Private | Where the endpoint is exposed: through CloudFront, in one Region, or only inside a VPC. |
| Mapping template | Transforms a request or response (REST, VTL language). |

## 🟢 Level 1 - Beginner: the basics

### Theory: what happens on a request

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant A as Authorizer
    participant B as Backend (Lambda)
    C->>G: GET https://abc123.execute-api.us-east-1.amazonaws.com/orders
    G->>G: Match route, check throttle limits
    G->>A: Validate token or signature
    A-->>G: Allow
    G->>B: Invoke with request as event
    B-->>G: Response (status, headers, body)
    G-->>C: HTTP response
```

Step by step:

1. The client calls the API's URL (a default `execute-api` hostname or your custom domain).
2. API Gateway finds the **route** that matches the method and path.
3. It checks **throttling** and (if enabled) **cache**, then runs the **authorizer**.
4. It calls the **integration** (backend). For Lambda it invokes the function synchronously with the request as an event.
5. It returns the backend's response to the client, applying any transformations and writing logs and metrics.

API Gateway itself is stateless and runs across multiple Availability Zones. You never see servers.

### The three API types

| | HTTP API | REST API | WebSocket API |
|---|---|---|---|
| Purpose | Simple, fast, cheap HTTP APIs | Full-featured APIs | Real-time two-way (chat, live updates) |
| Price (US East example) | about $1.00 per million | about $3.50 per million | $1.00 per million messages + $0.25 per million connection minutes |
| Auth | IAM, JWT authorizer, Lambda authorizer, Cognito via JWT | IAM, Cognito user pools, Lambda authorizer, resource policies | IAM, Lambda authorizer |
| Extra features | Auto-deploy stages, CORS helper | API keys, usage plans, request validation, caching, WAF, mapping templates, canary stages, private APIs | Routes by message content, `$connect` / `$disconnect` |
| Backend options | Lambda, HTTP, private via VPC link, some AWS services | Lambda, HTTP, AWS services, mock, VPC link | Lambda, HTTP, AWS services |
| Best for | Most new Lambda or HTTP backends | When you need REST-only features | Chat, dashboards, notifications |

Rule of thumb: **start with HTTP API**. Move to REST API only if you need a feature HTTP APIs lack (usage plans and API keys, caching, request validation, WAF on the API itself, mapping templates, private endpoints).

### Endpoint types (REST API)

| Type | How traffic arrives | Use |
|---|---|---|
| Edge-optimized | Through CloudFront edge locations | Global clients |
| Regional | Directly to the Region | Clients in one area, or when you add your own CloudFront |
| Private | Only through a VPC interface endpoint | Internal APIs |

### First hands-on: an HTTP API in front of Lambda

**Cost:** HTTP API requests are about $1 per million; the lab uses a handful. Lambda free tier covers the rest.

**Prereq:** the `hello-lambda` function from [070-lambda-basics](../070-lambda-basics/README.md), which returns `statusCode` and `body`. (For an HTTP API with payload format 2.0 the response shape `{"statusCode": 200, "body": "..."}` works.)

**Console steps:**

1. Open **API Gateway** -> **Create API** -> **HTTP API** -> **Build**.
2. **Add integration:** Lambda -> choose `hello-lambda`.
3. Name the API `hello-api`. Next.
4. Route: method `GET`, path `/hello`, integration `hello-lambda`. Next.
5. Stage: leave `$default` with **auto-deploy** on. Next -> Create.
6. Copy the **Invoke URL**.

**CLI steps (quick create):**

```bash
aws apigatewayv2 create-api --name hello-api --protocol-type HTTP \
  --target arn:aws:lambda:us-east-1:123456789012:function:hello-lambda \
  --region us-east-1
```

The quick-create form makes a catch-all route and default stage that send everything to the Lambda function. Then allow API Gateway to invoke the function:

```bash
aws lambda add-permission --function-name hello-lambda \
  --statement-id apigw-invoke --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:us-east-1:123456789012:a1b2c3d4e5/*" \
  --region us-east-1
```

(Replace `a1b2c3d4e5` with your API id. The console adds this permission for you.)

Call it:

```bash
curl "https://a1b2c3d4e5.execute-api.us-east-1.amazonaws.com/hello?name=Ana"
```

**✅ You should see:** a JSON body such as `{"message": "Hello, world!"}` (the sample function reads `name` from the event body, so the query string may not change the answer; that is fine for the lab). An HTTP 200 means the whole chain works.

If you see `{"message":"Internal Server Error"}` with status 500, the Lambda returned a wrong shape or crashed. If you see `{"message":"Forbidden"}` or status 403 on a missing route, the path or method did not match.

**What just happened?**

- API Gateway created a public HTTPS endpoint, matched `GET /hello`, invoked your function with an event describing the request and returned the function's output.
- The resource-based permission on the function allowed `apigateway.amazonaws.com` to invoke it.

## 🟡 Level 2 - Practitioner: using it for real

### Theory: Lambda proxy integration and payload formats

With **proxy integration**, API Gateway does not reshape anything. It sends a standard JSON event (method, path, headers, query string, body, path parameters, request context) and expects a standard response:

```json
{
  "statusCode": 200,
  "headers": { "Content-Type": "application/json" },
  "body": "{\"ok\": true}",
  "isBase64Encoded": false
}
```

HTTP APIs offer **payload format 2.0** (a simpler event and response). REST APIs use the 1.0 format. If you return a plain object from a function using format 2.0, API Gateway can infer a 200 JSON response, but returning the explicit shape is safer and portable.

Example event fields (HTTP API v2): `requestContext.http.method`, `rawPath`, `queryStringParameters`, `headers`, `body`, `pathParameters`.

### Routes with parameters

HTTP API routes:

- `GET /orders`
- `GET /orders/{id}` (path parameter)
- `ANY /files/{proxy+}` (greedy path)
- `$default` (catch-all)

```bash
aws apigatewayv2 create-route --api-id a1b2c3d4e5 \
  --route-key 'GET /orders/{id}' --target integrations/abcdef1 \
  --region us-east-1
```

(`abcdef1` is the integration id created with `aws apigatewayv2 create-integration`.)

### Authentication and authorization options

| Option | Types | How it works | Choose when |
|---|---|---|---|
| **IAM (SigV4)** | HTTP, REST, WebSocket | Caller signs the request with AWS credentials; IAM policy allows `execute-api:Invoke` | Service-to-service, internal clients, AWS SDK users |
| **JWT authorizer** | HTTP | Validates a JWT from an OIDC provider (Cognito, Auth0, Okta); checks issuer, audience, scopes | User-facing APIs with an identity provider |
| **Cognito user pool authorizer** | REST | Validates tokens from a user pool | Apps using Cognito (see [103-cognito](../../11-security/103-cognito/README.md)) |
| **Lambda authorizer** | HTTP, REST, WebSocket | Your function decides allow/deny and returns a policy; results can be cached | Custom auth: API keys in your DB, legacy tokens, multi-tenant rules |
| **Resource policy** | REST | JSON policy on the API: allow by IP, VPC endpoint, account | Lock to corporate IPs or a VPC |
| **mTLS** | REST/HTTP custom domains | Client certificates | B2B, regulated clients |
| **API keys + usage plans** | REST | Identify and throttle clients; **not** a security feature on their own | Metering and quotas for partners |

Important: **API keys are not authentication.** They identify a client for usage plans. Always add a real authorizer.

### Scenario 1: a public CRUD API with JWT auth

1. Cognito user pool issues tokens (see [103-cognito](../../11-security/103-cognito/README.md)).
2. HTTP API with a **JWT authorizer** pointing at the user pool issuer and app client id as audience.
3. Routes `GET /notes`, `POST /notes`, `DELETE /notes/{id}` all attached to the authorizer.
4. Each route goes to one Lambda function (or one router function) that reads/writes DynamoDB.
5. The JWT `sub` claim is available in `requestContext.authorizer.jwt.claims`, so the function scopes data per user.

```bash
aws apigatewayv2 create-authorizer --api-id a1b2c3d4e5 \
  --name cognito-jwt --authorizer-type JWT \
  --identity-source '$request.header.Authorization' \
  --jwt-configuration Audience=1h57kf5cpq17m0eml12EXAMPLE,Issuer=https://cognito-idp.us-east-1.amazonaws.com/us-east-1_EXAMPLE \
  --region us-east-1
```

### Scenario 2: throttling a partner with a usage plan (REST API)

A partner may call `GET /prices` at most 50 requests per second, 100,000 per day.

1. Create a REST API method requiring an **API key**.
2. Create a **usage plan** with rate 50, burst 100 and quota 100,000 per day; associate the stage.
3. Create an **API key** and attach it to the plan. The partner sends header `x-api-key`.

When they exceed the plan they receive `429 Too Many Requests` and, for the quota, `429` with a quota message. Pair it with an authorizer so the key is not your only protection.

### Scenario 3: private backend through a VPC link

Your service runs on ECS behind an internal load balancer in private subnets.

1. Create a **VPC link** (HTTP API VPC links target subnets and security groups, and can reach internal ALB, NLB or Cloud Map services; REST API VPC links target an NLB).
2. Create an integration of type `HTTP_PROXY` using the link and the load balancer listener.
3. Clients call the public API URL; traffic never touches the public internet between the gateway and your service.

See [026-elastic-load-balancing](../../03-networking-vpc/026-elastic-load-balancing/README.md) and [030-privatelink-and-vpc-endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md).

### Scenario 4: calling AWS services directly (REST)

A REST API can integrate **directly** with services such as SQS, DynamoDB or Step Functions using a **service integration** and **mapping templates**, with no Lambda in the middle. Example: `POST /orders` writes straight into an SQS queue. That removes a function (and its cost and latency) but moves logic into VTL templates that are harder to test. See [075-sqs](../075-sqs/README.md) and [073-step-functions](../073-step-functions/README.md). HTTP APIs also support selected first-class integrations (for example SQS, EventBridge, Step Functions, AppConfig, Kinesis) without templates; check the current list.

### CORS

Browsers block a web page from calling another origin unless the API replies with CORS headers. HTTP APIs have a **CORS configuration** you set once (allowed origins, methods, headers). For REST APIs you must enable CORS on each resource (an `OPTIONS` method) and return CORS headers from the backend for proxy integrations. Do **not** use `*` with credentials.

### Stages, deployments and custom domains

- **HTTP API:** stages can auto-deploy on every change.
- **REST API:** changes are **not live until you create a deployment** to a stage. Forgetting this is a classic mistake.
- **Stage variables** change backends per stage (for example the Lambda alias `prod` or `dev`).
- **Custom domain:** create an ACM certificate in the same Region (for edge-optimized REST APIs the certificate must be in us-east-1), create a custom domain name, map it to an API stage with an **API mapping**, and add a Route 53 alias. See [098-acm-certificates](../../11-security/098-acm-certificates/README.md) and [025-route53](../../03-networking-vpc/025-route53/README.md).
- **Canary release (REST):** send a percentage of traffic to a new deployment on the same stage.

### Caching, validation and transformations (REST)

| Feature | What it does | Note |
|---|---|---|
| Cache | Stores responses for a TTL (default 300 s) in a cache sized 0.5 GB to 237 GB | Billed per hour by size, even when idle |
| Request validation | Checks required params and JSON schema before the backend | Saves Lambda invocations on bad input |
| Mapping templates | Reshape request/response with VTL | Powerful but hard to maintain |
| Response streaming | REST APIs can stream responses from supported integrations (check current docs) | |

### Pricing model basics

| Component | You pay |
|---|---|
| HTTP API | Per million requests (example $1.00; tiers drop at high volume) |
| REST API | Per million requests (example $3.50 first 333M; tiers below that) |
| WebSocket | Per million messages (32 KB units) and per million connection minutes |
| Cache (REST) | Hourly by cache size (example 1.6 GB about $0.038/hour in US East) |
| Data transfer | Standard data transfer out rates (example $0.09 per GB for REST from the page) |
| Private APIs | Request charges plus PrivateLink endpoint charges |
| Free tier | For eligible accounts: 1 million REST, 1 million HTTP and WebSocket allowances for 12 months (legacy free tier). Accounts created from July 15, 2025 may instead receive credits. Check your plan |

Always confirm current numbers on the API Gateway pricing page for your Region.

### Monitoring

- **CloudWatch metrics** per API and stage: `Count`, `4XXError` (or `4xx`), `5XXError`, `Latency` (total time), `IntegrationLatency` (backend time), `CacheHitCount`.
- **Access logs** to CloudWatch Logs or Firehose, with a custom format (request id, IP, route, status, latency, authorizer principal). Enable them. Without them you cannot debug who called what.
- **Execution logs** (REST) show the integration request/response; use only while debugging, because logging full bodies can leak sensitive data.
- **X-Ray tracing** for REST and some other types. See [091-xray-and-tracing](../../10-observability/091-xray-and-tracing/README.md).
- **Alarms:** 5xx rate, p99 `Latency`, `4XXError` spikes (attack or client bug), `Count` drop to zero.

Latency minus IntegrationLatency tells you how much time the gateway and authorizer added.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `{"message":"Forbidden"}` 403 | Route not found, wrong stage in the URL, missing/invalid auth, WAF or resource policy block | Check path and stage; call with the correct token |
| `{"message":"Missing Authentication Token"}` | Calling a path/method that does not exist (REST) | Fix URL, method, or deploy the API |
| `{"message":"Internal server error"}` 500 | Lambda crashed or returned malformed response | Check function logs; return `statusCode` and string `body` |
| `{"message":"Endpoint request timed out"}` 504 | Integration took longer than the integration timeout (about 29 s default for REST) | Speed up the backend, use async pattern, or request a higher timeout where supported |
| `{"message":"Too Many Requests"}` 429 | Account, stage, method or usage plan throttle | Raise limits; add client backoff; add a queue |
| `Execution failed due to configuration error: Invalid permissions on Lambda function` | Missing resource-based permission for API Gateway | Add `lambda:InvokeFunction` permission for `apigateway.amazonaws.com` |
| CORS error in browser console | Missing CORS headers or preflight | Configure CORS; for REST proxy return headers from the function |
| Changes not taking effect (REST) | Not redeployed | Create a new deployment to the stage |
| 413 / payload too large | Request body over the limit (10 MB typical) | Use S3 presigned URL for large uploads |

## 🔴 Level 3 - Architect: designing with it

### Choosing the API front door

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| HTTP API | Cheapest, low latency, simple, JWT built in, auto-deploy | Fewer features (no usage plans, caching, request validation, WAF attachment on the API itself, private endpoint type) | Default for new Lambda and HTTP backends |
| REST API | Rich feature set, usage plans, caching, WAF, private APIs, request validation, canary | About 3.5x price per request, more setup | Partner programs, private APIs, WAF on the API, complex transformations |
| WebSocket API | Managed two-way connections | Per-message pricing, connection state is yours | Real-time features |
| Lambda function URL | Free feature, simplest, supports response streaming | No throttling, WAF, usage plans or custom auth beyond IAM/none | Internal webhooks, simple endpoints |
| ALB + Lambda or containers | Cheap at high volume, long timeouts, WebSockets, gRPC for containers | No built-in JWT/usage plans/caching (OIDC auth on ALB available) | Steady high traffic, container backends |
| CloudFront in front | Global cache, WAF, edge security | Another layer | Public global APIs with cacheable GETs |
| AppSync | GraphQL, real-time subscriptions | Different model | GraphQL needs |

### Design patterns

1. **Thin API, async backend.** `POST /jobs` validates the request, drops a message into SQS or starts a Step Functions workflow and returns `202 Accepted` with a job id. The client polls `GET /jobs/{id}`. This beats long synchronous calls and the timeout.
2. **Backend for frontend.** One API per client type (web, mobile), each shaped to that client.
3. **Strangler facade.** Put API Gateway in front of a legacy system, route some paths to new Lambda services and others to the old backend, migrate gradually.
4. **Multi-tenant throttling.** Usage plans per tenant (REST), or per-tenant limits in a Lambda authorizer plus a token-bucket store.
5. **Private internal API.** Private REST API reachable only through VPC endpoints with a resource policy for service-to-service calls.
6. **Edge protection.** CloudFront + WAF + API Gateway with a custom header secret, or WAF directly on the REST API (see [099-waf-and-shield](../../11-security/099-waf-and-shield/README.md)).

### Limits and quotas

| Item | Value (check quotas page) |
|---|---|
| Account throttle per Region | 10,000 requests per second steady with a token-bucket burst of 5,000 (2,500 RPS and 1,250 burst default in some newer Regions); raisable via Service Quotas |
| Integration timeout (REST/HTTP/WebSocket) | Roughly 29 to 30 seconds by default; REST Regional and private APIs can request an increase with possible throttle-quota trade-offs. Verify current rules |
| Payload size | About 10 MB for REST and HTTP; WebSocket message 128 KB (32 KB frames) |
| Control-plane operations | Several operations are tightly rate-limited, for example one `CreateDeployment` per 5 seconds, `CreateRestApi` for edge-optimized one per 30 seconds, total control-plane 10 requests per second with burst 40. Matters for IaC at scale |
| Lambda concurrency vs API throttle | API Gateway can accept 10,000 RPS by default but Lambda's default concurrency is 1,000, so a mismatch can cause Lambda 429s. Raise Lambda concurrency or buffer |

Throttle order: per-client usage plan -> per-method -> per-stage -> account. The tightest applicable limit wins. Throttling is best-effort and uses a token bucket, so limits are not a hard security guarantee.

### HA, DR and SLA

- API Gateway is a Regional, multi-AZ service with its own SLA (check the API Gateway SLA page for the figure).
- **Multi-Region:** deploy the same API in two Regions (IaC), use a **custom domain in each Region** with Route 53 failover or latency records and health checks. Keep authorizers and data replicated. See [118-disaster-recovery](../../14-reliability-engineering/118-disaster-recovery/README.md).
- **Deployment safety:** REST canary stages, or Lambda alias weighting behind the API.
- **Dependency failure:** timeouts and retries belong in the client with jitter; return 503 with `Retry-After` from the backend when overloaded.

### Security and IAM

- **Defence in depth:** WAF (REST or via CloudFront), authorizer, least-privilege Lambda roles, TLS 1.2 or higher (set a minimum TLS policy on custom domains).
- **Never rely on a hidden URL** or API key alone.
- **Resource policies** (REST) restrict by source IP, VPC, VPC endpoint or account; **IAM auth** can use cross-account roles (see [019-cross-account-access](../../02-iam-and-identity/019-cross-account-access/README.md)).
- **Lambda authorizer caching:** set a TTL (default 300 s). Policies cached too broadly can allow access after a token is revoked; keep TTL short for sensitive APIs, and avoid caching on only the token when the policy depends on method/path.
- **Log hygiene:** never log tokens, full bodies or PII.
- **Disable the default `execute-api` endpoint** on custom-domain APIs when you want clients to use only the custom domain (so WAF and domain rules cannot be bypassed).
- **Throttling is also abuse defence**, but add WAF rate-based rules for real DDoS protection.

### Networking

- Public edge-optimized/Regional endpoints terminate TLS at AWS. Private APIs use an interface VPC endpoint (cost: per-hour per AZ plus data processed).
- **VPC links** reach private ALB/NLB/Cloud Map targets. Mind subnet IPs and security groups.
- Data transfer out is charged; large responses are better cached or served from CloudFront/S3.

### Cost levers

| Lever | Effect |
|---|---|
| Use HTTP API where features allow | About 70% lower request price than REST |
| Cache GET responses (REST cache or CloudFront) | Fewer backend calls; cache costs per hour |
| Request validation at the gateway | Avoid paying for Lambda on bad input |
| Avoid chatty clients; batch | Fewer requests |
| Compress responses | Less data transfer |
| Remove idle REST caches in dev | Cache bills hourly |
| Consider ALB for very high steady traffic | Per-request cost at hundreds of millions per month can favour ALB; compare with the calculator |
| Use a function URL for internal low-risk endpoints | No gateway fee |

### When NOT to use API Gateway

- Extremely high, steady request volume where ALB or CloudFront is cheaper and you do not need gateway features.
- Long-running synchronous calls (over the timeout): use async patterns or streaming.
- Large file uploads: use S3 presigned URLs.
- gRPC or raw TCP/UDP: use ALB (gRPC) or NLB.
- Simple internal webhook: a Lambda function URL may be enough.

### Alternatives and equivalents

| AWS | GCP | Azure |
|---|---|---|
| API Gateway (HTTP/REST) | API Gateway, Apigee, Cloud Endpoints | API Management |
| WebSocket API | Cloud Run WebSockets, Firebase | Web PubSub |
| AppSync | Apigee GraphQL / Firebase | Azure API Management GraphQL |
| ALB + Lambda | Cloud Load Balancing + Cloud Run | Application Gateway |

### Anti-patterns

- Choosing REST API "by default" when HTTP API fits.
- Relying on API keys as authentication.
- Forgetting the REST deployment step.
- Putting 30-second jobs behind a synchronous route.
- `Access-Control-Allow-Origin: *` with credentials.
- One giant Lambda behind `ANY /{proxy+}` with admin permissions.
- No access logs, no alarms.
- Leaving the default `execute-api` endpoint open when WAF is only on the custom domain.

## 🌍 Real-world example

**Story:** "BookNest" is a mobile app for sharing book reviews. 50,000 daily users, peaks of 300 requests per second in the evening, 12 million requests per month.

**Design:**

```mermaid
flowchart LR
    M["Mobile app"] -->|"JWT"| CF["CloudFront + WAF"]
    CF --> AG["HTTP API (custom domain, JWT authorizer)"]
    AG --> L1["Lambda: reviews (reserved concurrency 200)"]
    AG --> L2["Lambda: upload-url"]
    L1 --> DDB["DynamoDB"]
    L2 --> S3["S3 presigned PUT"]
    AG -. "access logs" .-> CW["CloudWatch Logs"]
```

**Numbers (illustrative, verify pricing):**

- 12 million requests x about $1.00 per million = about **$12 per month** for the HTTP API. The same traffic on a REST API at about $3.50 per million would be about $42.
- At 300 requests per second with a 120 ms average Lambda duration, concurrency is about 36, far below the account's 1,000.
- Photos upload straight to S3 with presigned URLs, so large bodies never pass through the API (avoiding the payload limit and extra cost).

**Reasoning:** JWT auth is built into HTTP APIs and costs nothing extra. WAF sits on CloudFront (not on the HTTP API) with rate rules. The API has alarms on 5xx rate and p99 latency. They chose HTTP API because they needed neither usage plans nor caching. When a partner program arrived later, they added a separate REST API with usage plans just for partners rather than migrating everything.

## 🧹 Clean up

```bash
aws apigatewayv2 get-apis --region us-east-1 --query 'Items[].{id:ApiId,name:Name}'
aws apigatewayv2 delete-api --api-id a1b2c3d4e5 --region us-east-1

aws lambda remove-permission --function-name hello-lambda \
  --statement-id apigw-invoke --region us-east-1
```

Delete custom domain names, API mappings, VPC links and REST API caches (they bill hourly) if you created them. Delete the Lambda function and its log group per the previous topic. For REST APIs use `aws apigateway delete-rest-api --rest-api-id <id>`.

## ⚠️ Common mistakes

1. **Forgetting to deploy** REST API changes to a stage.
2. **Treating API keys as security.**
3. **Missing Lambda invoke permission** for API Gateway.
4. **Wrong response shape** from Lambda, causing 502/500.
5. **Long synchronous work** hitting the integration timeout.
6. **CORS misconfiguration**, then "fixing" it with `*` and credentials.
7. **No access logs.**
8. **Leaving a REST cache running** in dev.
9. **Throttle mismatch** between API Gateway and Lambda concurrency.
10. **Logging request bodies with secrets.**

## ✅ Check yourself

**Beginner**

1. Name the three API Gateway API types.
2. What is a stage?
3. What status code means the caller was throttled?

<details><summary>Answers</summary>

1. HTTP API, REST API, WebSocket API.
2. A named deployment of the API (like `dev` or `prod`) with its own URL and settings.
3. 429 Too Many Requests.

</details>

**Architect**

4. When would you choose a REST API over an HTTP API?
5. A client calls an endpoint that runs 2 minutes. How do you design it?

<details><summary>Answers</summary>

4. When you need usage plans and API keys, response caching, request validation, WAF directly on the API, private endpoints, mapping templates or canary stages.
5. Make it asynchronous: the API accepts the request, queues work in SQS or starts Step Functions, returns 202 with a job id, and the client polls or receives a callback or WebSocket notification.

</details>

## 🎤 Interview questions

<details><summary>1. HTTP API vs REST API?</summary>
HTTP APIs are cheaper (about 70% less per request in the pricing example), faster and simpler with JWT support, but have fewer features. REST APIs add usage plans, caching, request validation, WAF, private endpoints and mapping templates.
</details>

<details><summary>2. How does API Gateway authenticate users?</summary>
IAM SigV4, Cognito user pool or JWT authorizers, Lambda authorizers for custom logic, and mTLS or resource policies for network or certificate-based control.
</details>

<details><summary>3. How is throttling applied?</summary>
A token-bucket per account and Region (default 10,000 RPS with 5,000 burst), refined by per-stage, per-method and per-usage-plan limits. Callers get 429 when exceeded.
</details>

<details><summary>4. What is a proxy integration?</summary>
API Gateway forwards the entire request to the backend as a standard event and returns the backend's response unchanged, so the backend handles routing and response shape.
</details>

<details><summary>5. How do you expose a private service in a VPC?</summary>
Create a VPC link and an HTTP proxy integration to an internal load balancer or Cloud Map service, or use a private REST API with a VPC endpoint for internal-only access.
</details>

<details><summary>6. How do you handle long-running operations?</summary>
Return 202 immediately, process asynchronously with SQS or Step Functions, and let clients poll a status endpoint or receive a notification.
</details>

## 📚 Official docs

- [API Gateway quotas](https://docs.aws.amazon.com/apigateway/latest/developerguide/limits.html)
- [API Gateway pricing](https://aws.amazon.com/api-gateway/pricing/)
- [Lambda quotas (concurrency interplay)](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)

## 🔗 Related topics

- Previous: [071-lambda-advanced](../071-lambda-advanced/README.md)
- Next: [073-step-functions](../073-step-functions/README.md)
- Related: [070-lambda-basics](../070-lambda-basics/README.md), [103-cognito](../../11-security/103-cognito/README.md), [099-waf-and-shield](../../11-security/099-waf-and-shield/README.md), [027-cloudfront-and-global-accelerator](../../03-networking-vpc/027-cloudfront-and-global-accelerator/README.md)
