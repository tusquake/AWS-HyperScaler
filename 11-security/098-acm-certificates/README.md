# 098. ACM (AWS Certificate Manager)

> ACM issues, stores and automatically renews TLS certificates so your load balancers, CloudFront and API Gateway can serve HTTPS without you touching a certificate file.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** Free (public certificates cost nothing; you need a domain name you own, which costs money outside AWS or via Route 53)

---

## 🧠 In plain English (real-world analogy)

Think of **a passport office for websites**. When you visit `https://shop.example.com`, your browser asks: "Are you really shop.example.com?" The website shows a **certificate**, which is like a passport. The passport is only trusted because a trusted government (a **Certificate Authority**, or CA) stamped it after checking you really own that name.

ACM is the passport office that does the paperwork, prints the passport, **keeps the master stamp safe in a vault**, and **renews it before it expires**, so you never get a surprise "your passport has expired" panic at 3 am.

| Passport analogy | ACM term |
|---|---|
| Passport | TLS **certificate** |
| Government that stamps passports | **Certificate Authority (CA)**, here Amazon Trust Services |
| Proving you live at that address | **Domain validation** (DNS or email) |
| Secret signing key kept in a vault | **Private key** (ACM keeps it; you cannot download it for public certs) |
| Automatic renewal reminder and renewal | **Managed renewal** |
| Border gate that checks passports | **Load balancer / CloudFront** terminating TLS |

> 💡 **Where the analogy breaks:** a real passport you carry around. A public ACM certificate can only be used by **integrated AWS services**. You cannot export it and put it on your own server (unless you use a different, paid, exportable certificate option, see Level 3).

---

## 🤔 Why does this exist?

- **Certificates expire.** An expired certificate takes a website down with a scary browser warning. Manual renewal is a classic outage cause.
- **Private keys are dangerous.** If they leak, someone can impersonate you. ACM keeps them inside AWS and never shows them to you.
- **HTTPS is mandatory today.** Browsers mark plain HTTP as "Not secure" and APIs often require TLS.
- **Setup was painful.** Before ACM you generated a key, made a request file, paid a vendor, installed files on every server, and repeated yearly.
- **Public certificates are free** when used with AWS services, so there is no reason to skip HTTPS.

---

## ⚡ In one minute

- **ACM = managed TLS certificates** for AWS services (ELB, CloudFront, API Gateway, App Runner, and others).
- **Public certificates are free.** You pay for the AWS Private CA if you want private ones.
- You **prove you own the domain** with DNS validation (recommended) by adding one CNAME record.
- ACM **renews automatically** as long as the validation record stays in DNS and the cert is in use.
- **Region matters:** a certificate lives in one Region. **CloudFront needs it in us-east-1**.
- **Wildcards** (`*.example.com`) cover one subdomain level only.
- ACM is **not** the place for certificates you want to install on your own EC2 web server (look at Let's Encrypt, or exportable ACM certificates).

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **TLS** (Transport Layer Security) | The encryption protocol behind HTTPS. Successor of SSL; people still say "SSL certificate" |
| **Certificate** | A signed file binding a domain name to a public key |
| **Public key / private key** | A matched pair: the public key is shared in the certificate; the private key stays secret and proves identity |
| **CA** (Certificate Authority) | A trusted company that signs certificates. Amazon operates its own public CA |
| **Domain validation (DV)** | Proof that you control the domain, with no company identity checked |
| **CNAME record** | A DNS entry that says "this name is an alias for that name" |
| **SAN** (Subject Alternative Name) | Extra names listed inside one certificate (example.com and www.example.com) |
| **Wildcard certificate** | `*.example.com`, matches `a.example.com` but not `a.b.example.com` and not `example.com` itself |
| **TLS termination** | The point where encrypted traffic is decrypted (for example at the ALB) |
| **Private CA** | Your own internal CA, for internal names; AWS Private CA is a paid service |
| **Imported certificate** | A certificate you got elsewhere and uploaded to ACM; ACM does **not** auto-renew it |
| **Certificate Transparency (CT)** | Public logs where every public certificate is recorded |

---

## 🟢 Level 1 - Beginner: the basics

### How HTTPS works (the theory, simply)

When your browser opens `https://shop.example.com`:

1. **Hello.** Browser says "I want to talk securely, here are the encryption methods I know."
2. **Certificate shown.** Server sends its certificate (name + public key + CA signature).
3. **Browser checks.** Is the name right? Not expired? Signed by a CA my device trusts? If any answer is no, you see a warning.
4. **Shared secret.** Browser and server agree on a temporary secret using the public key math. Only the holder of the **private key** can complete this.
5. **Fast encrypted chat.** Everything after that is encrypted with the temporary secret.

The big idea: the **private key proves identity**, the **CA signature proves the name is real**. ACM takes care of both and plugs the result into AWS services.

### How ACM fits in

```mermaid
flowchart LR
    U["Browser"] -->|"HTTPS"| LB["ALB / CloudFront / API Gateway<br/>(holds ACM cert)"]
    LB -->|"HTTP or HTTPS"| APP["Your app"]
    ACM["ACM<br/>issues + renews cert"] -.->|"attaches"| LB
    DNS["Route 53 / your DNS<br/>validation CNAME"] -.->|"proves ownership"| ACM
```

Important point: the **service asks ACM** for the certificate. The private key never lands on your servers. That is both safer and easier.

### How validation works

ACM must be sure you control the domain. Two methods:

| Method | How | Renewal | Choose |
|---|---|---|---|
| **DNS validation** | You add a CNAME record ACM gives you | Automatic, forever, while the record exists | **Default choice** |
| **Email validation** | ACM emails admin@, hostmaster@ etc. for the domain | Needs a human to click each time | Avoid unless you cannot touch DNS |

If your domain is in Route 53, the console has a button "Create records in Route 53" that adds the CNAME for you.

### First hands-on: request a public certificate

**Cost:** free. **Region:** `us-east-1` (default for all examples). Replace `example.com` with a domain you own.

**Console steps**
1. Open **Certificate Manager** and make sure the top-right Region is **N. Virginia (us-east-1)**.
2. Choose **Request a certificate**, then **Request a public certificate**.
3. Domain names: `example.com` and add another name `*.example.com`.
4. Validation method: **DNS validation**. Key algorithm: leave the default (RSA 2048, or choose an ECDSA option).
5. **Request.** The certificate shows status **Pending validation**.
6. Open the certificate and choose **Create records in Route 53** (if your DNS is there). Otherwise copy the CNAME name and value into your DNS provider.

**CLI**
```bash
aws acm request-certificate \
  --domain-name example.com \
  --subject-alternative-names "*.example.com" \
  --validation-method DNS \
  --region us-east-1
```

Output:
```json
{ "CertificateArn": "arn:aws:acm:us-east-1:123456789012:certificate/11111111-2222-3333-4444-555555555555" }
```

Get the CNAME you must add:
```bash
aws acm describe-certificate \
  --certificate-arn arn:aws:acm:us-east-1:123456789012:certificate/11111111-2222-3333-4444-555555555555 \
  --query "Certificate.DomainValidationOptions[0].ResourceRecord" --region us-east-1
```

You get a `Name` such as `_a1b2c3.example.com.` and a `Value` such as `_d4e5f6.acm-validations.aws.`. Add it as a CNAME. Note: `example.com` and `*.example.com` use the **same** validation record, so one CNAME covers both.

Wait for issuance:
```bash
aws acm wait certificate-validated --certificate-arn <arn> --region us-east-1
aws acm list-certificates --region us-east-1
```

✅ **You should see:** status `ISSUED` in the console and in `describe-certificate` (`"Status": "ISSUED"`), usually within minutes after DNS propagates.

**What just happened?** ACM generated a key pair inside AWS, asked the Amazon CA for a certificate, the CA checked your DNS record to confirm ownership, signed the certificate, and ACM stored it. Now you can pick it from a dropdown when you create an HTTPS listener on an ALB, or attach it to CloudFront.

### Attaching it (where it is used)

| Service | Where you pick the cert | Note |
|---|---|---|
| **ALB / NLB** | HTTPS or TLS listener | Same Region as the load balancer |
| **CloudFront** | Distribution "Custom SSL certificate" | **Must be in us-east-1** |
| **API Gateway** | Custom domain name | Edge-optimized endpoints need us-east-1; Regional ones need the API's Region |
| **App Runner, Elastic Beanstalk, others** | Service settings | Check each service |

Links: see [Elastic Load Balancing](../../03-networking-vpc/026-elastic-load-balancing/README.md) and [CloudFront](../../03-networking-vpc/027-cloudfront-and-global-accelerator/README.md).

---

## 🟡 Level 2 - Practitioner: using it for real

### Under the hood: lifecycle of a certificate

| Status | Meaning | What to do |
|---|---|---|
| `PENDING_VALIDATION` | Waiting for your DNS record | Add the CNAME |
| `ISSUED` | Ready to use | Attach it |
| `INACTIVE` | Imported or not used in some cases | Check usage |
| `EXPIRED` | Past end date | Renew or fix validation |
| `VALIDATION_TIMED_OUT` | You did not validate within about 72 hours | Request again |
| `REVOKED` | Cancelled | Request a new one |
| `FAILED` | Request failed (for example CAA blocked it) | Read `FailureReason` |

**Managed renewal.** ACM starts renewing about **60 days before expiry**. For DNS-validated certificates it re-checks your CNAME. If the record is still there, renewal is silent. If you deleted the record, renewal fails and ACM sends health events and notifications. Public certificate lifetimes across the industry are shrinking (the CA/Browser Forum has agreed to much shorter maximum lifetimes over the next few years), which is a reason to rely on automatic renewal rather than manual calendars. Check the ACM docs for the current validity period.

### Realistic scenarios

**Scenario 1: HTTPS on an ALB with redirect from HTTP.**
```bash
aws elbv2 create-listener --load-balancer-arn <alb-arn> \
  --protocol HTTPS --port 443 \
  --certificates CertificateArn=<acm-arn> \
  --ssl-policy ELBSecurityPolicy-TLS13-1-2-2021-06 \
  --default-actions Type=forward,TargetGroupArn=<tg-arn>
```
Then add a port 80 listener whose default action is a redirect to HTTPS (`Type=redirect`, status 301). The policy name shown is an example; AWS adds newer policies over time, so check the current list of security policies.

**Scenario 2: Several sites, one load balancer.** An ALB HTTPS listener has a **default certificate** and can hold more certificates. It uses **SNI** (Server Name Indication: the browser says which hostname it wants during the handshake) to choose the right one.
```bash
aws elbv2 add-listener-certificates --listener-arn <listener-arn> \
  --certificates CertificateArn=<second-acm-arn>
```

**Scenario 3: Certificate in the wrong Region.** You create a CloudFront distribution and the dropdown is empty. Reason: the cert was requested in `eu-west-1`. Fix: request a new cert in `us-east-1`. (Certificates cannot be moved between Regions.)

### Other certificate types

| Type | What | Renewal | Cost |
|---|---|---|---|
| **Public (ACM issued)** | Trusted by browsers, used with AWS services | Automatic | Free |
| **Imported** | Certificate bought elsewhere, uploaded with its key | **Manual**; ACM only warns you | Free to store |
| **Private (AWS Private CA)** | Internal names, internal trust | Automatic for ACM-issued private certs used with integrated services | Monthly fee per CA plus per-certificate fee (see pricing page) |
| **Exportable public** | Newer option: public certs you can export and install anywhere | Check docs | Charged per certificate and per name (check the pricing page) |

Import example:
```bash
aws acm import-certificate \
  --certificate fileb://cert.pem \
  --private-key fileb://key.pem \
  --certificate-chain fileb://chain.pem --region us-east-1
```
Always check the end date of imported certs, because ACM will not renew them.

### Monitoring and alerts

- ACM sends **EventBridge events** about upcoming expiry (`ACM Certificate Approaching Expiration`, emitted daily starting 45 days before expiry by default) and renewal results. Route them to SNS or Slack. See [EventBridge](../../07-serverless-event-driven/074-eventbridge/README.md).
- CloudWatch metric `DaysToExpiry` (namespace `AWS/CertificateManager`) lets you alarm on imported certificates.
- **AWS Config** has a managed rule `acm-certificate-expiration-check`. See [AWS Config](../../10-observability/093-aws-config/README.md).
- **Health Dashboard** shows renewal problems for managed certificates.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Stuck at `Pending validation` | CNAME missing, typo, or added in the wrong DNS zone | Re-copy the record exactly; some DNS tools append the domain twice, check `dig CNAME _a1b2c3.example.com` |
| `Failed` with CAA message | A CAA DNS record restricts which CAs may issue | Add a CAA record allowing `amazon.com`, `amazontrust.com`, `awstrust.com`, `amazonaws.com` |
| Cert not in the CloudFront dropdown | Wrong Region | Request in us-east-1 |
| Renewal failed email | Validation CNAME deleted | Recreate the CNAME |
| Browser says name mismatch | Cert does not list the hostname (wildcard does not cover the apex or two levels) | Add the extra name (issue a new cert) |
| Cannot delete certificate | "In use" by a resource | Detach from the listener or distribution first |
| "You cannot download the private key" | By design for public certs | Use an exportable option or terminate TLS on an AWS service |

---

## 🔴 Level 3 - Architect: designing with it

### Where should TLS end?

```mermaid
flowchart LR
    C["Client"] -->|"TLS 1"| E["Edge: CloudFront<br/>ACM cert us-east-1"]
    E -->|"TLS 2"| L["ALB<br/>ACM cert in Region"]
    L -->|"TLS 3 optional"| P["Pods / instances<br/>own cert"]
```

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Terminate at ALB, plain HTTP to targets** | Simplest, free certs, auto renew | Traffic unencrypted inside the VPC | Low-sensitivity internal traffic, standard web apps |
| **Terminate at CloudFront, re-encrypt to ALB** | Fast edge TLS, WAF, caching | Two certs to manage (both free) | Global sites |
| **End-to-end TLS to pods or instances** | Encrypted all the way | You manage certs on the workload (ACM cannot hand out the key for public certs) | Compliance requires encryption in transit inside the VPC |
| **NLB TLS listener** | Handles TLS for non-HTTP protocols | No L7 features | TCP-based protocols |
| **Service mesh mTLS with a private CA** | Mutual authentication between services | More moving parts | Zero-trust microservices (AWS Private CA + cert-manager on EKS) |

### Security and IAM

- **Least privilege:** the person who requests certificates needs `acm:RequestCertificate`, `acm:DescribeCertificate`. Attaching to ALB needs `elasticloadbalancing:*` rights plus `acm:ListCertificates`. Keep `acm:DeleteCertificate` limited, since deleting a certificate that is not in use is a quick way to cause the next outage.
- **Condition keys** such as `acm:ValidationMethod` and `acm:DomainNames` let you force DNS validation and limit domains.
- **CAA records** lock which CAs may issue for your domain. Use them as a guard against rogue issuance.
- **CT logs are public.** A public certificate reveals your hostnames to the world, including internal-looking names like `admin-staging.example.com`. Do not use public certs for secret hostnames (use a private CA).
- **Cross-account:** certificates cannot be shared across accounts directly. Request them in each account, or use AWS Resource Access Manager for AWS Private CA sharing. Organizations can use Firewall-like central policies via Config rules.
- **Domain takeover:** deleting a validation CNAME of a shared zone is harmless, but dangling DNS pointing to deleted AWS resources can let others claim the name. Clean DNS.

### HA, DR and SLA

- ACM is a **Regional** service. For multi-Region apps, request a certificate in **each Region** (same domain names are fine).
- Certificates are not replicated. For DR, automate issuance with infrastructure as code (CloudFormation `AWS::CertificateManager::Certificate`, Terraform `aws_acm_certificate`) and DNS validation records so a new Region is ready by pipeline.
- The control plane for ACM sits in the Region; already issued certs attached to load balancers continue serving even if ACM has a problem, because the load balancer holds the material.

### Quotas and limits (check the Service Quotas console for current numbers)

| Limit | Typical value |
|---|---|
| Certificates per account per Region | Default in the low thousands (check Quotas) |
| Domain names per certificate | 10 by default, adjustable up to a much higher number |
| Certificates per year (rate limit) | Limited to about 5 times the certificate quota |
| Wildcard depth | One label only |
| Imported certificates | Own quota, key size limits apply |

### Cost levers

- Public certs: **free**. Reuse one wildcard per environment to reduce certificate count, but weigh blast radius (a leaked wildcard key affects every subdomain, although ACM never exposes the key).
- Private CA is the real cost: a monthly charge per CA that adds up if you create one per team. Use a **short-lived certificate mode** where it fits, and share one CA via RAM.
- Exportable public certificates are priced per certificate; check the pricing page before automating them.

### When NOT to use ACM

- You need the certificate and key on a self-managed server (Nginx on EC2): use Let's Encrypt with certbot, or the exportable ACM option, or a vendor cert.
- You need an **Extended Validation** or Organization Validation certificate showing a company name: ACM issues DV only.
- You terminate TLS on a Kubernetes ingress that does not integrate with ACM: use cert-manager (or the AWS Load Balancer Controller with ACM annotation, which does integrate).

### Alternatives and equivalents

| Cloud | Equivalent |
|---|---|
| Google Cloud | Certificate Manager and Google-managed SSL certificates, CA Service for private CA |
| Azure | App Service Managed Certificates, Key Vault certificates, Front Door managed certs |
| Neutral | Let's Encrypt, cert-manager, HashiCorp Vault PKI |

### Anti-patterns

- Using **email validation** and forgetting who owns the mailbox.
- Deleting DNS validation records "to clean up".
- Importing certs and not alarming on expiry.
- One huge wildcard shared by dev and prod.
- Requesting the CloudFront cert in the local Region.
- Pinning (hard-coding) a certificate in a mobile app when it renews every few months.

---

## 🌍 Real-world example

**Story:** a small online shop, `shop.example.com`, ran on two EC2 servers with a certificate bought for about $70 a year and installed by hand. Once, the renewal email went to a former employee; the site showed "Your connection is not private" on a Saturday sale and lost roughly 4 hours of orders.

**Fix:**
1. Put the servers behind an **ALB** and request an ACM certificate for `shop.example.com` and `*.shop.example.com` with DNS validation (record created in Route 53 by the console).
2. Add a **CloudFront** distribution in front for global speed, with a second ACM certificate **in us-east-1**.
3. Alarm on the EventBridge expiry event into an SNS email list, as a safety net.

```mermaid
flowchart LR
    B["Browser"] --> CF["CloudFront<br/>ACM cert (us-east-1)"]
    CF --> ALB["ALB<br/>ACM cert (eu-west-1)"]
    ALB --> EC["2 EC2 servers"]
    R53["Route 53 CNAME<br/>validation"] -.-> CF
```

**Result:** yearly certificate cost went from about $70 to $0, no manual renewals in 2 years, and server config shrank (no certificate files on instances). Reasoning: terminating TLS on managed edges removed the human step that failed.

---

## 🧹 Clean up

Certificates are free, but keep tidy. Delete only if **not in use**:
```bash
aws acm list-certificates --region us-east-1
aws acm delete-certificate --certificate-arn <arn> --region us-east-1
```
Also remove the validation CNAME from DNS once the certificate is deleted. If you created a load balancer or CloudFront distribution to test, delete those too (they cost money).

---

## ⚠️ Common mistakes

1. **Wrong Region** for CloudFront (needs us-east-1).
2. **Deleting the validation CNAME**, breaking renewal.
3. Expecting `*.example.com` to cover `example.com` and `a.b.example.com`.
4. **Importing** certificates and assuming they auto-renew.
5. Using public certs for **secret hostnames** (CT logs make them public).
6. Trying to **download** the private key of a public certificate.
7. Forgetting a **CAA record** blocks issuance.
8. Using an old ALB TLS security policy that still allows TLS 1.0/1.1.

---

## ✅ Check yourself

**Beginner**

1. What does a TLS certificate prove?
2. Which validation method renews automatically?
3. In which Region must a CloudFront certificate live?

<details><summary>Answers</summary>

1. That the server controls the private key for that domain name, as vouched for by a trusted CA.
2. DNS validation (as long as the CNAME stays in place).
3. us-east-1 (N. Virginia).
</details>

**Architect**

4. Compliance demands encryption between the ALB and the pods. How do you do it, given ACM public certs cannot be exported?
5. How do you prepare certificates for a multi-Region active-active design?

<details><summary>Answers</summary>

4. Use a private CA (AWS Private CA with cert-manager, or a mesh) for pod certificates and let the ALB re-encrypt to HTTPS targets (ALB does not validate target certs by default, so a self-signed or private cert is fine technically; use mTLS or mesh if you also need authentication). Alternatively use exportable public certificates.
5. Request one ACM certificate per Region via infrastructure as code, sharing DNS validation records, and use Route 53 latency or failover records. Certificates are not replicated.
</details>

---

## 🎤 Interview questions

<details><summary>1. Why do ACM certificates auto-renew, and when would renewal fail?</summary>

DNS-validated certs renew about 60 days before expiry using the same CNAME. It fails if the record was removed, the cert is not in use (for some types), or a CAA record blocks issuance. Imported certs never auto-renew.
</details>

<details><summary>2. Can you install an ACM public certificate on EC2?</summary>

Not a standard public cert, because the private key is not exportable. Terminate TLS on an ELB or CloudFront, use an exportable certificate option, or use another CA such as Let's Encrypt.
</details>

<details><summary>3. What is SNI and why does it matter for ALB?</summary>

The client tells the server the hostname during the handshake, so one listener on one IP can serve many certificates and pick the right one.
</details>

<details><summary>4. DNS vs email validation?</summary>

DNS is automatable and renews silently. Email needs a person to approve, which causes missed renewals.
</details>

<details><summary>5. How do you get alerted before an imported certificate expires?</summary>

CloudWatch `DaysToExpiry` alarm, ACM expiry EventBridge events, and the AWS Config rule `acm-certificate-expiration-check`.
</details>

---

## 📚 Official docs

- [What is AWS Certificate Manager](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html)
- [DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)
- [Managed renewal](https://docs.aws.amazon.com/acm/latest/userguide/managed-renewal.html)
- [ACM pricing](https://aws.amazon.com/certificate-manager/pricing/)
- [AWS CLI `acm`](https://docs.aws.amazon.com/cli/latest/reference/acm/index.html)

---

## 🔗 Related topics

- Previous: [097. Secrets Manager and Parameter Store](../097-secrets-manager-and-parameter-store/README.md)
- Next: [099. WAF and Shield](../099-waf-and-shield/README.md)
- Related: [Elastic Load Balancing](../../03-networking-vpc/026-elastic-load-balancing/README.md), [CloudFront and Global Accelerator](../../03-networking-vpc/027-cloudfront-and-global-accelerator/README.md), [Route 53](../../03-networking-vpc/025-route53/README.md), [KMS](../096-kms/README.md)
