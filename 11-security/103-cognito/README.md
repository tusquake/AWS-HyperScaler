# 103. Amazon Cognito

> Cognito adds sign-up, sign-in, tokens and social login to your web or mobile app, and can give signed-in users temporary AWS credentials. It is for the customers of your app, not your staff.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (the Lite and Essentials feature plans include a free allowance of monthly active users; check the pricing page). Delete the pool afterwards

---

## 🧠 In plain English (real-world analogy)

Think of **the front desk of a members-only club**.

- On your first visit you **sign up** and the desk checks your ID (email or phone verification).
- Each later visit you show your credentials, and the desk gives you a **wristband** (a token) with your name and membership level printed on it.
- Inside the club, every room's door guard just **looks at the wristband**. They never ask for your password again.
- Some visitors arrive with a **different club's card** ("Sign in with Google"). The desk accepts it and issues you its own wristband.
- For special rooms that are part of the building itself (the AWS storage room), the desk can swap your wristband for a **temporary AWS key card**.

| Club | Cognito |
|---|---|
| Front desk and member list | **User pool** |
| Wristband | **JWT tokens** (ID token, access token, refresh token) |
| Desk that swaps wristbands for building key cards | **Identity pool** (federated identities) |
| Other club's membership card | **Federation** with Google, Apple, SAML or OIDC |
| Membership levels (gold, staff) | **Groups** |
| The club's own app sign-in page | **Hosted UI / managed login** |

> 💡 **Where the analogy breaks:** a wristband can be photocopied. Tokens are **bearer tokens**: anyone who holds one can use it until it expires. That is why short lifetimes, HTTPS and safe storage matter.

---

## 🤔 Why does this exist?

- **Authentication is hard and risky.** Password hashing, reset flows, MFA, brute-force protection, account recovery: mistakes cause breaches.
- **Everyone expects social login** and MFA.
- **Scale:** millions of users without running your own identity servers.
- **Standards:** OAuth 2.0 and OpenID Connect so any backend can verify a user without calling your database.
- **AWS integration:** API Gateway, ALB and AppSync can verify Cognito tokens directly; identity pools can give mobile apps safe, scoped AWS access without embedding keys.

---

## ⚡ In one minute

- **Two main parts:**
  - **User pools** = the user directory and authentication service. They issue **JWT tokens**.
  - **Identity pools** = swap a token (from a user pool or another provider) for **temporary AWS credentials** via STS.
- Cognito is for **app customers**, not employees. For staff, use [IAM Identity Center](../../02-iam-and-identity/017-identity-center-sso/README.md).
- User pools offer **feature plans: Lite, Essentials and Plus** (newer pricing model), differing in features like passkeys, advanced security and token customisation.
- Sign in with **password, passkey, social, SAML, OIDC**; add **MFA** (SMS, email, TOTP authenticator app).
- **Lambda triggers** let you customise flows (pre sign-up, post confirmation, pre token generation).
- Hosted pages ("managed login") give a ready sign-in UI.
- **Pricing:** by **monthly active users (MAU)**, with a free allowance.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **User pool** | A user directory plus sign-in service |
| **Identity pool** | A service that exchanges identity tokens for temporary AWS credentials |
| **App client** | A registered application that is allowed to talk to the pool (has a client ID, maybe a secret) |
| **JWT** (JSON Web Token) | A signed token with claims (who the user is). Three parts separated by dots |
| **ID token** | Says who the user is (name, email, groups). Meant for your app |
| **Access token** | Says what the user may do (scopes). Meant for APIs |
| **Refresh token** | Long-lived token to get new ID and access tokens without signing in again |
| **Claim** | One fact inside a token (for example `email`, `cognito:groups`) |
| **OAuth 2.0 / OIDC** | The standard for delegated authorisation / the identity layer on top of it |
| **Authorization code + PKCE** | The recommended safe flow for web, mobile and single-page apps |
| **Scope** | A permission string in an access token, such as `orders/read` |
| **Resource server** | An API definition with custom scopes in the user pool |
| **IdP** (identity provider) | The system that vouches for a user (Google, Okta, Entra ID) |
| **MAU** (monthly active user) | A user who did at least one sign-in or token operation in the month; the billing unit |
| **Managed login / Hosted UI** | AWS-hosted sign-in pages for your app |
| **Lambda trigger** | A function Cognito calls at certain steps to customise behaviour |
| **MFA** (multi-factor authentication) | A second proof, like a one-time code |
| **JWKS** | The public keys URL used to verify token signatures |

---

## 🟢 Level 1 - Beginner: the basics

### The two services

```mermaid
flowchart LR
    U["User"] -->|"1. sign up / sign in"| UP["Cognito user pool"]
    UP -->|"2. JWT tokens"| APP["Your app"]
    APP -->|"3. Bearer access token"| API["Your API<br/>(API Gateway / ALB / backend)"]
    APP -->|"4. optional: token"| IP["Identity pool"]
    IP -->|"5. temporary AWS credentials"| S3["S3 / DynamoDB / etc."]
```

- **User pool** answers: "Who is this person and did they prove it?"
- **Identity pool** answers: "Given a valid identity, which AWS role may they use?"

Many apps use **only a user pool**, because their backend does AWS calls on the user's behalf. Use an identity pool only when the **client app** itself must call AWS services directly (for example upload to S3 from a mobile app).

### What are JWT tokens, really?

A JWT looks like `xxxxx.yyyyy.zzzzz`:
1. **Header:** the algorithm and key id.
2. **Payload:** the claims (user id `sub`, `email`, expiry `exp`, issuer `iss`...), only **encoded**, not encrypted. Anyone can read it. Do not put secrets in it.
3. **Signature:** made with Cognito's private key. Your backend checks it with Cognito's **public keys** (JWKS) at `https://cognito-idp.us-east-1.amazonaws.com/<userPoolId>/.well-known/jwks.json`.

Because verification uses only public keys, your API can validate a token **without calling Cognito** on every request. That is why this scales.

| Token | Default lifetime | Can configure |
|---|---|---|
| **ID token** | 1 hour | 5 minutes to 1 day |
| **Access token** | 1 hour | 5 minutes to 1 day |
| **Refresh token** | 30 days | 60 minutes to 10 years |

### The sign-in flow (authorization code with PKCE)

1. App sends the user to the Cognito sign-in page with a random `code_challenge` (PKCE: Proof Key for Code Exchange, which protects the flow on devices that cannot keep a secret).
2. User signs in.
3. Cognito redirects back with a short-lived **authorization code**.
4. App sends the code plus the original `code_verifier` to the token endpoint and receives the tokens.

Avoid the old **implicit flow** (tokens in the URL).

### First hands-on: create a user pool and sign in a test user

**Cost:** free within the monthly free allowance (check the pricing page). **Region:** us-east-1. Delete afterwards.

**Console steps**
1. Open **Amazon Cognito**, **Create user pool** (or **Get started**).
2. Application type: **Single-page application** (a public client without secret). Name the app `my-spa`.
3. Sign-in identifiers: **Email**. Self-registration: on. Required attributes: email.
4. Add a **return URL** such as `http://localhost:3000/callback`.
5. Create. Open the pool and note the **User pool ID** (like `us-east-1_AbCdEfGhI`) and the **App client ID**.
6. **Users**, **Create user**: email `test@example.com`, a temporary password.

**CLI**
```bash
aws cognito-idp create-user-pool \
  --pool-name my-pool \
  --username-attributes email \
  --auto-verified-attributes email \
  --policies 'PasswordPolicy={MinimumLength=12,RequireUppercase=true,RequireLowercase=true,RequireNumbers=true,RequireSymbols=false}' \
  --region us-east-1
# note the UserPool Id in the output, e.g. us-east-1_AbCdEfGhI

aws cognito-idp create-user-pool-client \
  --user-pool-id us-east-1_AbCdEfGhI \
  --client-name my-spa \
  --no-generate-secret \
  --explicit-auth-flows ALLOW_USER_PASSWORD_AUTH ALLOW_REFRESH_TOKEN_AUTH \
  --region us-east-1

aws cognito-idp admin-create-user \
  --user-pool-id us-east-1_AbCdEfGhI \
  --username test@example.com \
  --temporary-password 'Temp#Passw0rd123' \
  --message-action SUPPRESS --region us-east-1

aws cognito-idp admin-set-user-password \
  --user-pool-id us-east-1_AbCdEfGhI \
  --username test@example.com \
  --password 'My#Passw0rd12345' --permanent --region us-east-1
```

Sign in (test only: `USER_PASSWORD_AUTH` sends the password to the service; prefer SRP or the hosted flow in real apps):
```bash
aws cognito-idp initiate-auth \
  --auth-flow USER_PASSWORD_AUTH \
  --client-id 1h57kf5cpq17m0eml12EXAMPLE \
  --auth-parameters USERNAME=test@example.com,PASSWORD='My#Passw0rd12345' \
  --region us-east-1
```

✅ **You should see:** an `AuthenticationResult` with `AccessToken`, `IdToken`, `RefreshToken` and `ExpiresIn: 3600`. Paste the ID token into a JWT decoder offline to read the claims (never paste real production tokens into websites).

**What just happened?** Cognito checked the stored password hash, and issued signed JWTs. Your API can now verify those tokens using the pool's public keys.

---

## 🟡 Level 2 - Practitioner: using it for real

### Feature plans for user pools

Newer user pools have **feature plans** (you can switch plans later):

| Plan | Idea | Notable features |
|---|---|---|
| **Lite** | Basic, lowest price | Core sign-up, sign-in, password and social/SAML/OIDC federation, basic MFA |
| **Essentials** (default for new pools) | Full modern auth | Managed login with branding, passkeys, email and SMS MFA, access token customisation, choice-based sign-in |
| **Plus** | Adds threat protection | Compromised-credentials detection, adaptive authentication, risk-based MFA, activity logging; priced higher per MAU and not included in the free allowance |

Plan names and feature lists have been changing; check the "User pool feature plans" page for the current table.

### How user pools work under the hood

1. **Directory:** stores users with attributes (email, phone, custom). Passwords are stored salted-hashed (you cannot read them).
2. **Auth flows:**
   - **SRP** (Secure Remote Password): the password never travels in plain form.
   - **Password** auth (`USER_PASSWORD_AUTH`): password sent over TLS to the API; simpler, used from trusted backends.
   - **Passwordless** options: email or SMS one-time passwords, passkeys (WebAuthn), depending on plan.
   - **Custom auth** with Lambda challenge triggers.
3. **Tokens:** signed with a key that rotates; verify by `kid` in the JWKS.
4. **Revocation:** refresh tokens can be revoked (`RevokeToken` or global sign-out). Access and ID tokens stay valid until they expire (so keep them short).

### Federation (social and enterprise sign-in)

Add Google, Apple, Facebook, Amazon, **SAML 2.0** or **OIDC** providers in the pool. When a user signs in with Google:
1. Cognito redirects to Google.
2. Google returns an identity assertion to Cognito.
3. Cognito creates or links a **federated user** in the pool and issues **its own tokens**. Your app only ever deals with Cognito's tokens regardless of provider. This is a major benefit.

Use **attribute mapping** to copy claims (email, name) from the provider into pool attributes.

### Lambda triggers (customisation hooks)

| Trigger | When | Example |
|---|---|---|
| **Pre sign-up** | Before a user is created | Only allow `@company.com` emails, auto-confirm |
| **Post confirmation** | After confirmation | Create a profile row in DynamoDB |
| **Pre authentication** | Before sign-in | Block banned users |
| **Post authentication** | After sign-in | Log sign-in |
| **Pre token generation** | Before tokens are issued | Add custom claims such as `tenant_id` |
| **Custom message** | Before sending email or SMS | Brand the text |
| **User migration** | When a user is not found | Lazily import users from an old system at first login |
| **Define / create / verify auth challenge** | Custom auth flows | Passwordless with your own rules |

Triggers have a short time limit (about 5 seconds), so keep them fast. A failing trigger blocks the sign-in. See [Lambda Basics](../../07-serverless-event-driven/070-lambda-basics/README.md).

### Groups, scopes and authorisation

- **Groups** (`cognito:groups` claim in the ID and access token) give role-based decisions in your app: `admins`, `editors`.
- **Custom scopes** via a **resource server** let you issue access tokens with scopes like `orders/read` for machine-to-machine clients (client credentials flow).
- Cognito is **authentication first**; fine-grained authorisation (can this user edit that order?) belongs in your app or in a policy service such as Amazon Verified Permissions.

### Realistic scenarios

**Scenario 1: protect an API Gateway REST API.** Create a **Cognito authorizer** pointing to the pool. The client sends `Authorization: Bearer <access or ID token>`. API Gateway validates signature, expiry and audience, then forwards. For HTTP APIs use a **JWT authorizer** with the issuer URL `https://cognito-idp.us-east-1.amazonaws.com/us-east-1_AbCdEfGhI` and the app client ID as audience. See [API Gateway](../../07-serverless-event-driven/072-api-gateway/README.md).

**Scenario 2: ALB authenticates users.** An ALB listener rule with action `authenticate-cognito` redirects unauthenticated users to the Cognito hosted sign-in and passes verified claims to your target in headers (`x-amzn-oidc-data`). No auth code in your app at all. See [Elastic Load Balancing](../../03-networking-vpc/026-elastic-load-balancing/README.md).

**Scenario 3: mobile app uploads photos straight to S3.** User signs in with a user pool, the app calls the **identity pool** with the ID token and receives temporary credentials for an IAM role limited to `s3:PutObject` on `arn:aws:s3:::my-bucket-123/uploads/${cognito-identity.amazonaws.com:sub}/*`. Each user can only write under their own prefix. The `${cognito-identity.amazonaws.com:sub}` policy variable does the per-user scoping. (For web apps, a presigned URL generated by your backend is often simpler and safer.)

### Identity pools in detail

- Two role types: **authenticated** (signed-in) and **unauthenticated / guest** (optional, avoid unless needed).
- **Role selection:** default role, role by rule on token claims, or role by the token's `cognito:preferred_role`.
- **Basic (classic) vs enhanced flow:** enhanced flow is the default and recommended; it gets credentials via `GetCredentialsForIdentity` and applies a session policy to narrow permissions.
- Credentials are short-lived (about 1 hour) STS credentials. See [Roles and STS](../../02-iam-and-identity/014-roles-and-sts/README.md).
- Trust policy conditions must check `cognito-identity.amazonaws.com:aud` (the identity pool id) and `amr` (`authenticated`).

### Security features

| Feature | Notes |
|---|---|
| **MFA** | TOTP app (best), SMS (costly and phishable), email OTP; optional or required |
| **Passkeys / WebAuthn** | Phishing-resistant, on supported plans |
| **Advanced security / threat protection** (Plus) | Detects compromised credentials and risky sign-ins, can block or require MFA |
| **WAF** | Attach a web ACL to the user pool to rate-limit endpoints ([WAF and Shield](../099-waf-and-shield/README.md)) |
| **Deletion protection** | Prevents accidental delete of the pool |
| **Account recovery settings** | Choose email or SMS (or admin only) |
| **Prevent user existence errors** | Same error for wrong user or wrong password, to avoid account enumeration |

### Pricing model

- **User pools:** per **MAU** above a free allowance (the Lite and Essentials plans offer a free tier of monthly active users; Plus has none). Federated users via SAML or OIDC have a small separate free allowance and a higher per-MAU rate. **Machine-to-machine** token requests (client credentials) are priced per app client and per request.
- **SMS MFA and SMS messages** are charged by Amazon SNS (and pool needs an SMS spending limit and an origination identity); this can be the biggest surprise.
- **Email** via Cognito default sender is limited to a small daily quota; use **Amazon SES** for production.
- **Identity pools:** no charge for the service itself (you pay for the AWS resources used).
- Levers: choose Lite when Essentials features are not needed; prefer TOTP or email OTP over SMS; clean up inactive users is not needed for cost since pricing is by active use, but tracking MAU spikes from bots (via WAF) is.

### Monitoring and troubleshooting

CloudTrail logs Cognito API calls; Plus adds sign-in event logging; CloudWatch metrics show sign-in successes and throttles. Enable **user pool log delivery** (feature on supported plans) to CloudWatch Logs, S3 or Firehose.

| Symptom | Cause | Fix |
|---|---|---|
| `NotAuthorizedException: Incorrect username or password` | Wrong credentials, or user not confirmed, or secret hash mismatch | Check status in console; compute `SECRET_HASH` if client has a secret |
| `InvalidParameterException: USER_PASSWORD_AUTH flow not enabled` | App client missing the flow | Add the explicit auth flow |
| `redirect_mismatch` on hosted UI | Callback URL does not exactly match | Add the exact URL (scheme, host, path) to the app client |
| Token rejected by API: "invalid audience" | ID token vs access token confusion (`aud` vs `client_id`) | Use the right token type and configure the authorizer accordingly |
| `LimitExceededException` or throttling | Too many auth calls | Request quota increase, cache tokens, use refresh tokens |
| Email not arriving | Default Cognito sender quota | Configure SES |
| Lambda trigger timeouts | Slow function or cold start | Keep under the limit; optimise |
| User cannot sign in after provider change | Attribute mapping or linking | Check federated user and linked accounts |

---

## 🔴 Level 3 - Architect: designing with it

### Reference architecture

```mermaid
flowchart LR
    B["Browser / mobile"] -->|"OIDC code + PKCE"| ML["Cognito managed login<br/>(custom domain)"]
    ML --> UP["User pool<br/>(+ Google / SAML IdPs)"]
    UP --> B
    B -->|"Bearer access token"| CF["CloudFront + WAF"]
    CF --> AG["API Gateway<br/>JWT authorizer"]
    AG --> L["Lambda / services<br/>(check scopes + groups)"]
    UP -.->|"triggers"| TL["Lambda: pre-token, post-confirm"]
    L --> DB["DynamoDB<br/>(user profile by sub)"]
```

### Design options

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Cognito user pool (native)** | Cheap, AWS-integrated, scales, standards-based | Limited UI and flow customisation, some quirks, migration is awkward (no password hash export) | AWS-centric app, B2C or B2B, cost-sensitive |
| **Cognito + external IdP federation** | Enterprise SSO (Okta, Entra ID, SAML) | Per-MAU federated pricing, mapping effort | B2B SaaS with customer IdPs |
| **IAM Identity Center** | Best for **workforce** access to AWS accounts | Not for customer-facing apps | Employees ([Identity Center](../../02-iam-and-identity/017-identity-center-sso/README.md)) |
| **Third-party CIAM** (Auth0, Okta CIC, Clerk, Keycloak, Entra External ID) | Richer UI, organisations, rules, easier migration | Higher cost or operational burden | Complex B2B multi-tenancy or advanced flows |
| **Build your own auth** | Total control | You own every security bug | Almost never |
| **Identity pool direct-to-AWS** | No backend needed for uploads | Policies must be tight; hard to audit | Simple mobile direct-access cases |

### Multi-tenancy patterns (B2B SaaS)

| Pattern | How | Trade-off |
|---|---|---|
| **One pool, tenant in a claim or group** | Custom attribute `tenant_id`, added to tokens via pre-token trigger | Cheapest and simplest; shared quotas and config; limited per-tenant IdP and branding (a pool has a cap on identity providers and groups) |
| **App client per tenant** in one pool | Each tenant gets a client and its IdP | Moderate isolation; limits on clients per pool |
| **Pool per tenant** | Full isolation, own policies and IdPs | Pool limits per account (quota, adjustable), management overhead, cross-pool token handling |
| **Pool per tier or region** | Group tenants by data residency | Good for compliance |

Custom attributes cannot be deleted or changed in type once created, and there are limits on count, so plan the schema carefully.

### Security and IAM

- **Never trust the client.** Validate tokens server-side: signature (`kid` via JWKS), `iss`, `exp`, `token_use` (`id` or `access`), and `aud` or `client_id`.
- Use **authorization code + PKCE**; no client secret in browsers or mobile apps; keep secrets for confidential backends only and store them in [Secrets Manager](../097-secrets-manager-and-parameter-store/README.md).
- **Token storage:** in browsers prefer an HttpOnly, Secure, SameSite cookie set by a backend-for-frontend rather than `localStorage` (XSS risk).
- **Short access tokens** (5-15 minutes for sensitive apps), refresh token rotation and revocation, and global sign-out for compromised accounts.
- **Identity pool roles:** least privilege, per-user prefixes using the identity id variable, never a broad role for guests, trust policy conditions on `aud` and `amr`.
- **Admin APIs** (`AdminCreateUser`, `AdminSetUserPassword`) are powerful; restrict through IAM and run only from trusted backends.
- **Rate limiting and WAF** against credential stuffing; consider Plus threat protection for consumer apps.
- **Custom domain** for managed login (needs an [ACM certificate](../098-acm-certificates/README.md) in us-east-1) so your branding and cookies belong to your domain.
- **Encryption:** data at rest is managed by AWS. SES/SNS configuration for messages needs attention (SMS pumping fraud is real; use spending limits and WAF/CAPTCHA on sign-up).

### HA, DR and SLA

- Cognito is a **Regional** service with a high-availability design across AZs, and it has a published SLA (check the AWS SLA page).
- **There is no built-in cross-Region replication** of user pools. For DR you typically need a strategy:
  1. **Export/backup users** with scripts (you can export attributes but **not password hashes**), or use a **user migration Lambda** pointing at the primary or an external store so users get migrated on first login in a DR pool.
  2. Keep configuration in infrastructure as code so a pool can be recreated quickly.
  3. Consider active-passive with different issuers (tokens from the DR pool have a different issuer and key set; your APIs must trust both).
- Plan for the issuer being part of the token: switching pools means re-authentication.
- Cache JWKS in your API with sensible refresh; do not call Cognito per request.

### Limits and quotas (check Service Quotas; many are adjustable)

| Item | Typical default |
|---|---|
| User pools per account per Region | 1,000 |
| App clients per user pool | 1,000 |
| Groups per user pool | 10,000 |
| Users per user pool | No fixed cap on user count (practical scale to tens of millions) |
| Custom attributes per pool | 50 |
| Resource servers per pool | 25 |
| Identity providers per pool | Limited (low hundreds) |
| API request rates | Per-API token-bucket quotas (for example authentication and token endpoints have separate RPS limits) |

Always request quota increases before a launch or marketing event; sign-up storms hit throttles first.

### Cost levers

- Pick the **cheapest plan that has the features you need**; do not enable Plus for every pool.
- Use **TOTP/passkey/email OTP** instead of SMS. Put spending limits on SMS.
- Use **SES** for email at very low cost.
- Keep **M2M** token usage efficient: cache client-credential tokens until near expiry (each token request is billed).
- Identity pool and JWT authorizer validation have **no per-request Cognito charge**, which is a reason to validate locally rather than call `GetUser` on every request.
- MAU is counted per month; dormant users are free, so you do not need to purge inactive users for cost.

### When NOT to use Cognito

- Employee access to AWS accounts or internal apps: use IAM Identity Center or your corporate IdP.
- Highly customised login journeys, many organisations per tenant with delegated admin, or heavy branding rules: consider a dedicated CIAM product.
- You must migrate users **with their existing password hashes** and cannot do lazy migration.
- You need multi-Region active-active identity with seamless failover.

### Alternatives and equivalents

| Cloud | Equivalent |
|---|---|
| **Google Cloud / Firebase** | Identity Platform and Firebase Authentication |
| **Azure** | Microsoft Entra External ID (formerly Azure AD B2C) |
| **Neutral** | Auth0, Okta Customer Identity Cloud, Keycloak, Clerk, FusionAuth |

### Anti-patterns

- Putting secrets or private data in token claims (payloads are readable).
- Using the ID token as an API credential (use access tokens for APIs).
- Using **long-lived access tokens** and no revocation plan.
- Storing tokens in `localStorage` in apps vulnerable to XSS.
- An **unauthenticated identity pool role** with broad S3 access.
- One pool per environment mixed (dev users in the prod pool).
- Relying on Cognito groups for complex permissions that need a real policy engine.
- Calling Cognito APIs on every request instead of verifying JWTs locally.

---

## 🌍 Real-world example

**Story:** a fitness startup with an iOS/Android app and a web dashboard had 120,000 users and a homemade login system that was stolen in a breach of weakly hashed passwords. They moved to Cognito.

**Design:**
1. One **user pool** (Essentials plan) with email sign-in, TOTP MFA optional, Google and Apple federation, a **custom domain** `login.fitapp.example`.
2. **User migration Lambda** moves old accounts at first login: it validates the old hash against the legacy database, then Cognito stores a new strong hash. After 90 days, remaining inactive users were asked to reset passwords.
3. **API Gateway HTTP API** with a JWT authorizer; Lambda checks `cognito:groups` for the `coach` role.
4. A **pre-token-generation** Lambda adds a `plan=premium` claim from DynamoDB.
5. Photo uploads use **presigned S3 URLs** from the backend (no identity pool needed).
6. WAF rate limits `/oauth2/token` and the sign-up endpoint by IP.

```mermaid
flowchart LR
    APP["Mobile + web app"] --> ML["Managed login<br/>login.fitapp.example"]
    ML --> UP["User pool + Google/Apple"]
    UP --> APP
    APP --> API["HTTP API + JWT authorizer"]
    API --> L["Lambda"]
    L --> DB["DynamoDB / S3 presigned URLs"]
    UP -.-> M["Migration Lambda<br/>(legacy DB)"]
```

**Numbers:** with 120,000 MAU on Essentials, the first 10,000 are in the free allowance and the other roughly 110,000 are billed at the per-MAU rate (about $0.015 each at the time of writing, around $1,650 per month; check the pricing page). The old system's engineering and breach-risk cost was far higher, and SMS MFA was dropped in favour of TOTP to avoid message fees. Reasoning: pay per active user instead of running and defending an auth stack.

---

## 🧹 Clean up

```bash
aws cognito-idp delete-user-pool-client --user-pool-id us-east-1_AbCdEfGhI --client-id 1h57kf5cpq17m0eml12EXAMPLE --region us-east-1
aws cognito-idp delete-user-pool --user-pool-id us-east-1_AbCdEfGhI --region us-east-1
```
If deletion protection is on, turn it off first (`aws cognito-idp update-user-pool --user-pool-id ... --deletion-protection INACTIVE`). Also delete any identity pool, test Lambda functions and the test user.

---

## ⚠️ Common mistakes

1. Confusing **user pools** and **identity pools**.
2. Using the **ID token** to call APIs, or accepting tokens without checking `iss`, `aud` and `exp`.
3. Putting a **client secret** in a mobile or browser app.
4. Storing tokens in `localStorage`.
5. Using **SMS** MFA at scale and getting a surprise bill and fraud.
6. Default **email sender** quota in production (use SES).
7. Designing custom attributes carelessly (cannot delete or retype).
8. No plan for **DR** or user export.
9. Trusting `cognito:groups` for everything and skipping server-side authorisation.
10. Forgetting callback URL **exact match**.

---

## ✅ Check yourself

**Beginner**

1. What is the difference between a user pool and an identity pool?
2. Which token do you send to your API?
3. Why can your API verify a token without calling Cognito?

<details><summary>Answers</summary>

1. A user pool is the user directory and sign-in service that issues tokens. An identity pool exchanges identity tokens for temporary AWS credentials.
2. The access token (ID tokens are for the app to learn who the user is), unless your authorizer is designed to accept the ID token.
3. Tokens are signed. The API checks the signature with Cognito's public keys (JWKS) and validates claims like expiry.
</details>

**Architect**

4. How would you do DR for a user pool?
5. How do you design multi-tenant B2B sign-in with each customer's own SAML IdP?

<details><summary>Answers</summary>

4. No built-in replication. Keep config as code, use a user migration trigger or periodic attribute export (password hashes cannot be exported), accept re-authentication, and have APIs trust both issuers; test the failover.
5. Usually one pool with tenant-specific identity providers (up to the provider limit) and a `tenant_id` claim added by a pre-token trigger, or an app client per tenant; for very large tenant counts or strict isolation consider a pool per tenant or a CIAM product. Mind the quotas.
</details>

---

## 🎤 Interview questions

<details><summary>1. Explain the OAuth authorization code flow with PKCE.</summary>

The app creates a random verifier and sends its hash (challenge) with the authorize request. After login it receives a one-time code and exchanges it, plus the original verifier, for tokens. An attacker who steals the code cannot use it without the verifier.
</details>

<details><summary>2. How do you revoke access for a compromised user?</summary>

Disable the user or call global sign-out and revoke refresh tokens. Access and ID tokens remain valid until expiry, so keep them short or check a deny list for sensitive operations.
</details>

<details><summary>3. When would you use an identity pool?</summary>

When a client app must call AWS services directly with scoped, temporary credentials (for example per-user S3 prefixes, IoT). Often presigned URLs from a backend are simpler.
</details>

<details><summary>4. How can you add a custom claim like tenant_id to tokens?</summary>

Store it as a custom attribute or look it up, then add it in a pre token generation Lambda trigger.
</details>

<details><summary>5. Cognito vs IAM Identity Center?</summary>

Cognito is customer identity (CIAM) for your applications' end users. Identity Center is workforce identity for staff access to AWS accounts and business apps.
</details>

---

## 📚 Official docs

- [What is Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)
- [User pool feature plans](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-sign-in-feature-plans.html)
- [Amazon Cognito pricing](https://aws.amazon.com/cognito/pricing/)
- [Understanding user pool JWTs](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html)
- [Quotas in Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/quotas.html)
- [AWS CLI `cognito-idp`](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/index.html)

---

## 🔗 Related topics

- Previous: [102. Network Firewall](../102-network-firewall/README.md)
- Next: [104. Cost Explorer and CUR](../../12-cost-management/104-cost-explorer-and-cur/README.md)
- Related: [IAM Identity Center](../../02-iam-and-identity/017-identity-center-sso/README.md), [Roles and STS](../../02-iam-and-identity/014-roles-and-sts/README.md), [API Gateway](../../07-serverless-event-driven/072-api-gateway/README.md), [WAF and Shield](../099-waf-and-shield/README.md)
