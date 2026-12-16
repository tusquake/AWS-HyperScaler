# 060. Amazon ECR (Elastic Container Registry)

> ECR is AWS's private warehouse for container images. You push images in, and ECS, EKS, Lambda and App Runner pull them out securely.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** a few cents or less (a tiny image stored briefly; delete the repository at the end)

---

## 🧠 In plain English (real-world analogy)

Think of a **private library for sealed boxes** (images). You hand the librarian a finished box with a label. The library keeps it safe, lets only people with the right badge borrow it, and tells you if the box has a known defect.

| Library analogy | ECR term |
|---|---|
| The library building | Your **private registry** (one per account per Region) |
| A shelf for one kind of box | A **repository** (for example `my-app`) |
| One edition of the box | An **image** |
| The sticker on the box (`v1.2.0`) | A **tag** |
| The box's unchangeable serial number | A **digest** (`sha256:...`) |
| Library card with borrowing rules | **IAM** and **repository policy** |
| Rule: throw away editions older than 90 days | **Lifecycle policy** |
| Inspector checks each box for known flaws | **Image scanning** |
| A second library branch in another city that mirrors books | **Replication** |
| A local copy of popular public books | **Pull-through cache** |

> 💡 **Where the analogy breaks:** you do not "borrow" an image and return it. Pulling **copies** the layers to the machine that runs it, and the library still has the original.

---

## 🤔 Why does this exist?

- **Running containers needs a place to fetch them from.** Orchestrators pull images from a registry every time a new task or pod starts.
- **Public registries are risky for production:** rate limits, outages, and images you do not control.
- **Same-network speed and security:** pulling inside AWS is fast, can stay on private network paths, and uses IAM for access, with no separate passwords to manage.
- **Governance:** scanning, immutability, retention, encryption and audit in one place.
- **No servers to run.** You do not patch or scale a registry.

---

## ⚡ In one minute

- ECR is a **fully managed, OCI-compatible registry** (it stores Docker and OCI images and artifacts such as Helm charts).
- One **private registry per account per Region**. The address looks like `123456789012.dkr.ecr.us-east-1.amazonaws.com`.
- Images live in **repositories**. Each image has tags and a digest.
- You log in with a **temporary token** from `aws ecr get-login-password` (valid for 12 hours); no permanent registry password.
- Features: **scanning**, **lifecycle policies**, **tag immutability**, **replication** (cross-Region and cross-account), **pull-through cache**, **KMS encryption**.
- You pay for **storage (per GB-month)** and **data transfer out**. Pulls inside the same Region to AWS compute are free of transfer charges, but traffic through a NAT gateway is not.
- **ECR Public** (`public.ecr.aws`) is a separate public gallery for sharing images with anyone.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Registry** | The ECR store for your account and Region |
| **Repository** | A named collection of versions of one image |
| **Image URI** | Full address: `123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0` |
| **Tag** | A movable label on an image |
| **Digest** | Content hash that never changes |
| **Manifest** | A small JSON file listing an image's layers and settings |
| **Image index** | A manifest that points to several platform images (amd64, arm64) |
| **Authorization token** | Temporary credential (12 hours) used by Docker to log in |
| **Lifecycle policy** | Rules that expire images automatically |
| **Repository policy** | A resource-based policy saying who can use this repository |
| **Tag immutability** | Setting that prevents overwriting an existing tag |
| **Basic / enhanced scanning** | Free-ish built-in scanning vs continuous scanning powered by Amazon Inspector |
| **Replication** | Automatic copying of images to other Regions or accounts |
| **Pull-through cache** | ECR fetches from an upstream public registry the first time and keeps a copy |
| **VPC endpoint** | Private connection from your VPC to ECR without using the internet |

---

## 🟢 Level 1 - Beginner: the basics

### The big picture

```mermaid
flowchart LR
  DEV[Developer or CI] -->|docker push| ECR[(ECR repository my-app)]
  ECR -->|pull| ECS[ECS or Fargate task]
  ECR -->|pull| EKS[EKS node]
  ECR -->|pull| LAM[Lambda]
```

### How it works under the hood

An image is not one file. It is a **manifest** (a small JSON) plus **layers** (compressed file archives). ECR stores each layer once, identified by its hash. This is **content-addressed storage**.

**Push, step by step:**

1. Your Docker client asks ECR "do you already have layer X?" using its hash.
2. ECR answers yes or no for each layer (this is `BatchCheckLayerAvailability`).
3. The client uploads only the missing layers (in parts).
4. The client uploads the manifest and attaches the tag (`PutImage`).

**Pull, step by step:**

1. The client logs in using an authorization token.
2. It fetches the manifest for the tag or digest (`BatchGetImage`).
3. For each layer it does not already have, ECR gives a short-lived download link (`GetDownloadUrlForLayer`) to the layer data stored in S3 behind the scenes.

**Why this design?**

- Because layers are shared by hash, ten images that use the same base image store that base only once, and a push of a small code change uploads only a few megabytes.
- Because the data sits in S3 behind ECR, durability is very high (stored across multiple Availability Zones in the Region) without you managing anything.
- Because login uses short-lived tokens, a leaked token expires in hours. That is why a 12-hour token replaces a static password.

**What this means for you:** private pulls from a subnet with no internet route need **VPC endpoints** for both the ECR API and Docker endpoints **and** an S3 gateway endpoint, because the layer data comes from S3.

### Tags are labels, digests are identity

```text
123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0                  <- tag (can move)
123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app@sha256:3a7f...c91     <- digest (fixed forever)
```

Turn on **tag immutability** so `1.0` can never be silently replaced.

### First hands-on (cost: cents; region us-east-1, our default)

You need the AWS CLI configured (see the earlier IAM and CLI topics), Docker running, and a tiny image (the `my-app:1.0` image from [059 Container fundamentals](../059-container-fundamentals/README.md), or `docker pull busybox`).

**Console steps**

1. Open the **ECR console**, make sure Region is **N. Virginia (us-east-1)**, choose **Private repositories**, **Create repository**.
2. Name it `my-app`. Leave **Tag immutability** on **Immutable** (recommended) and encryption on default (AES-256).
3. Open the repository and choose **View push commands**. They show the exact commands for your account.

**CLI steps**

```bash
# 1. Create the repository
aws ecr create-repository \
  --repository-name my-app \
  --image-tag-mutability IMMUTABLE \
  --image-scanning-configuration scanOnPush=true \
  --region us-east-1

# 2. Log Docker in (token lasts 12 hours)
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com

# 3. Tag your local image with the repository address
docker tag my-app:1.0 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0

# 4. Push
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0

# 5. List images
aws ecr describe-images --repository-name my-app --region us-east-1

# 6. Pull it back (to prove it works)
docker pull 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0
```

Replace `123456789012` with your own account ID (`aws sts get-caller-identity --query Account --output text`).

✅ **You should see:** during the push, lines like `1.0: digest: sha256:... size: 1234` and `Pushed`. In `describe-images`, an `imageDigest`, `imageTags: ["1.0"]`, and `imageSizeInBytes`. In the console, the image appears with a **Scan status** after a minute.

**What just happened?** You created a repository (a named shelf), obtained a temporary token, and pushed. Docker uploaded only the layers ECR did not have, then the manifest with tag `1.0`. Because tag immutability is on, pushing a different image as `1.0` again would be refused.

---

## 🟡 Level 2 - Practitioner: using it for real

### Repository settings

| Setting | Options | Advice |
|---|---|---|
| Tag mutability | Mutable / Immutable (and newer options that let you exclude chosen tag patterns such as `latest` from immutability) | Immutable for release tags; allow a moving tag only for something like `dev` |
| Scanning | Basic (on push) / Enhanced (continuous, via Inspector) | Enhanced for production registries; set at the **registry** level |
| Encryption | AES-256 (default, AWS-managed) / KMS key | KMS if you need key control and audit |
| Repository policy | JSON resource policy | Cross-account pulls |
| Lifecycle policy | JSON rules | Always set one |

### Lifecycle policies

Without one, every build stays forever and you pay storage for it. A lifecycle policy expires images by **count** or **age**. Rules are evaluated by priority.

```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Delete untagged images after 7 days",
      "selection": {
        "tagStatus": "untagged",
        "countType": "sinceImagePushed",
        "countUnit": "days",
        "countNumber": 7
      },
      "action": { "type": "expire" }
    },
    {
      "rulePriority": 2,
      "description": "Keep only the last 30 release images",
      "selection": {
        "tagStatus": "tagged",
        "tagPrefixList": ["v"],
        "countType": "imageCountMoreThan",
        "countNumber": 30
      },
      "action": { "type": "expire" }
    }
  ]
}
```

```bash
aws ecr put-lifecycle-policy --repository-name my-app \
  --lifecycle-policy-text file://lifecycle.json
aws ecr start-lifecycle-policy-preview --repository-name my-app \
  --lifecycle-policy-text file://lifecycle.json   # dry run first
```

Be careful: an expired image that is still referenced by a running service cannot be pulled again when new tasks start. Keep what production uses.

### Image scanning

| Type | What it does | When it runs |
|---|---|---|
| **Basic scanning** | Checks OS packages against a known-vulnerability database | On push, or manually (limited to once per image per 24 hours) |
| **Enhanced scanning** | Uses Amazon Inspector for OS and programming-language packages (for example Python, Node, Java libraries); continuous re-scan when new vulnerabilities are published | Continuously; configured at the registry level; Inspector charges apply |

Findings show severity (critical, high, medium, low). Send findings to **EventBridge** to alert or block deploys.

### Access control

Two layers combine:

1. **Identity-based IAM policy** on the user or role that pushes or pulls.
2. **Repository policy** attached to the repository (needed for cross-account access).

Minimum permissions for a pipeline that pushes:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "ecr:GetAuthorizationToken", "Resource": "*" },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:PutImage"
      ],
      "Resource": "arn:aws:ecr:us-east-1:123456789012:repository/my-app"
    }
  ]
}
```

Pull-only roles need `ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer` and `ecr:BatchCheckLayerAvailability`. AWS provides managed policies such as `AmazonEC2ContainerRegistryReadOnly` and `AmazonECSTaskExecutionRolePolicy` (which already allows pulls from ECR for ECS tasks).

**Cross-account pull:** in the registry owner account, add a repository policy allowing the other account's principal to pull. In the other account, the task execution role (ECS) or node role (EKS) needs the matching IAM permission too. Both sides must allow.

### Replication

Registry-level **replication rules** copy images when pushed:

- **Cross-Region** (disaster recovery, lower pull latency in other Regions).
- **Cross-account** (a central build account to workload accounts).
- Rules can have **repository filters** (by name prefix).

```bash
aws ecr put-replication-configuration --replication-configuration '{
  "rules": [{
    "destinations": [{ "region": "us-west-2", "registryId": "123456789012" }],
    "repositoryFilters": [{ "filter": "my-", "filterType": "PREFIX_MATCH" }]
  }]
}'
```

Replication copies images pushed **after** the rule exists, and it is asynchronous (usually minutes). It does not copy older images retroactively.

### Pull-through cache

A **pull-through cache rule** maps an ECR prefix to an upstream registry. The first pull fetches from upstream and ECR stores a copy; later pulls come from ECR and ECR checks for updates. Supported upstreams include ECR Public, Kubernetes registry, Quay, Docker Hub, GitHub Container Registry, and others (some need credentials in Secrets Manager; check the docs for the current list). Why use it: no Docker Hub rate limits, supply-chain visibility, faster pulls, and the images get scanned in your registry. Default limit is 50 rules per registry.

### Integrations

| With | How |
|---|---|
| [ECS](../061-ecs-overview/README.md) / [Fargate](../062-ecs-on-fargate/README.md) | The **task execution role** pulls the image (needs the ECR permissions above) |
| [EKS](../063-eks-overview-and-architecture/README.md) | The **node IAM role** (or Auto Mode and Fargate profile roles) pulls the image; image pull secrets are not needed for same-account ECR |
| Lambda | Container-image functions must use an ECR image in the same Region |
| App Runner | Pulls from ECR with an access role |
| CodeBuild / CI | Build, scan, push; pipelines use IAM roles, not stored keys |
| EventBridge | Events on image push, scan complete, replication |
| CloudTrail | Audit of API calls |
| KMS | Optional encryption keys |
| Inspector | Enhanced scanning |

### Pricing model basics

- **Storage:** per GB-month for image data in private repositories (check the pricing page for the current rate; a small free allowance may be offered depending on your account's free-tier plan).
- **Data transfer:** to the internet or across Regions at normal AWS rates. Pulls from the same Region to EC2, ECS, EKS in that Region have no ECR data-transfer charge, but the path matters: traffic via a **NAT gateway** adds NAT processing charges per GB.
- **Enhanced scanning:** priced through Amazon Inspector per image scan.
- **ECR Public:** free storage allowance and free downloads from within AWS; see pricing page.

Levers: lifecycle policies, smaller images, VPC endpoints instead of NAT for pulls, and replicating only what you need.

### Monitoring

- **CloudWatch metrics** and **Service Quotas usage metrics** for API call rates (important at large scale-out).
- **EventBridge** for push and scan events.
- **CloudTrail** for who pulled or pushed.

### Troubleshooting

| Symptom / message | Cause | Fix |
|---|---|---|
| `no basic auth credentials` | Not logged in, or token expired (12 h) | Run `get-login-password` and `docker login` again |
| `denied: User ... is not authorized to perform: ecr:...` | Missing IAM permission | Add the action to the role; check the resource ARN |
| `repository does not exist or may require 'docker login'` | Wrong account, Region, or repository name | Check the URI Region and account ID |
| `tag invalid: The image tag '1.0' already exists ... cannot be overwritten` | Tag immutability | Use a new tag (for example `1.0.1`) |
| ECS: `CannotPullContainerError` | No path to ECR (no NAT or endpoints), or execution role lacks permission | Add VPC endpoints plus S3 gateway endpoint, or a NAT route; fix the role |
| EKS pod `ImagePullBackOff` | Node role lacks ECR read, wrong image URI, or network blocked | Check node role, `kubectl describe pod`, network path |
| `exec format error` after pull | Wrong CPU architecture | Push a multi-arch image or match the instance type |
| Throttling `ThrottlingException` during big scale-out | Hitting per-API rate quotas | Use pull-through cache, regional replication, or request higher quotas |
| Pull is slow in another Region | Cross-Region data pull | Enable replication to that Region |

---

## 🔴 Level 3 - Architect: designing with it

### Multi-account, multi-Region registry design

```mermaid
flowchart LR
  subgraph Build[Build account us-east-1]
    CI[CI pipeline] --> R1[(ECR primary)]
  end
  R1 -->|replication| R2[(ECR us-west-2 in build account)]
  R1 -->|replication| P1[(ECR prod account us-east-1)]
  P1 --> PE[Prod EKS or ECS us-east-1]
  R2 --> PW[Prod EKS or ECS us-west-2]
```

Patterns:

| Pattern | Pros | Cons | Choose when |
|---|---|---|---|
| One central registry, workloads pull cross-account | One place to scan and govern, simple | Cross-account policies; Regional latency and blast radius | Single Region, many accounts |
| Central build account plus replication to each workload account | Local pulls, account isolation, workload keeps running if the build account has an issue | Storage duplicated, replication lag | Regulated or multi-account organisations |
| Registry per environment, promote by copy | Strong separation of dev and prod | Need a promotion pipeline | Strict change control |
| Registry per Region with replication | Fast pulls, DR | Cost of duplication | Multi-Region active-active or DR |
| Pull-through cache for third-party images | Resilient to Docker Hub issues, scanned | Cache rules and upstream credentials to manage | Any production workload using public base images |

### Promotion by digest

Build once, scan, then **promote the same digest** from dev to staging to prod (by replication or by retagging). Never rebuild for prod: a rebuild can pull different dependencies. Record the digest in deployment manifests (ECS task definitions and Kubernetes manifests can reference `image@sha256:...`).

### Supply-chain security

1. **Immutable tags** for release images.
2. **Enhanced scanning** registry-wide; route Critical findings to a ticket or block promotion.
3. **Signing:** ECR supports container image signing through AWS Signer with Notation; admission controllers in EKS (or CI gates) verify signatures. Check the current docs for the supported workflow.
4. **Base image governance:** a small set of approved base images, rebuilt on a schedule (weekly) to pick up OS patches; a pipeline that triggers dependent rebuilds.
5. **SBOM** (software bill of materials) stored with the build so you can answer "are we affected by CVE-X?" quickly. Inspector can also help list affected images.
6. **Least privilege:** only CI roles may push; runtime roles may only pull specific repositories.
7. **Block public pulls:** keep repositories private; use IAM conditions such as `aws:PrincipalOrgID` in repository policies to scope access to your AWS Organization.
8. **Network:** pull via VPC endpoints with an endpoint policy restricting to your registry, plus the S3 gateway endpoint policy permitting the AWS-owned ECR layer buckets.

### HA, DR and SLA

- ECR is a **Regional** service, built across Availability Zones, with high durability for stored images. Check the AWS SLA page for current commitments.
- A Region failure makes the registry in that Region unavailable. Mitigate with **cross-Region replication** and by having the DR Region's workloads pull from the DR registry.
- Remember image pulls happen at **start time**. A running task is unaffected by a registry outage; **scale-out and restarts** are. In a DR scenario, always-warm capacity avoids the dependency, or keep pre-pulled images in the cluster (for example image caches on nodes).
- Replication is asynchronous, so recent pushes may not yet be in the target; test your failover with a recent image.

### Networking

For tasks and nodes in **private subnets without NAT**, create these endpoints:

| Endpoint | Purpose |
|---|---|
| `com.amazonaws.us-east-1.ecr.api` (interface) | ECR API calls (auth, manifests) |
| `com.amazonaws.us-east-1.ecr.dkr` (interface) | Docker registry protocol |
| `com.amazonaws.us-east-1.s3` (gateway) | Layer data stored in S3 |
| `com.amazonaws.us-east-1.logs` (interface) | CloudWatch Logs, if the task logs to it |

Interface endpoints cost per hour per AZ plus per GB; compare against NAT gateway cost. For heavy image pulls, endpoints are usually cheaper than pushing gigabytes through NAT.

### Cost levers

1. **Lifecycle policies** on every repository (expire untagged and old dev images).
2. **Smaller images** (multi-stage builds) lower storage, transfer, and startup time.
3. **Avoid unneeded replication** copies; replicate only production repositories.
4. **VPC endpoints instead of NAT** for pulls where traffic is large.
5. **Share base images** (layers deduplicate within a repository and the registry stores unique layers once per repository; see the pricing page for how storage is counted).
6. **Pull-through cache** reduces repeated upstream pulls.

### Quotas and limits (verified on the ECR service quotas page)

| Quota | Default |
|---|---|
| Registered repositories per Region | 100,000 (adjustable) |
| Images per repository | 100,000 (adjustable) |
| Maximum layer size | 52,000 MiB (about 50 GiB) |
| Tags per image | 1,000 |
| Rules per lifecycle policy | 50 |
| Lifecycle policy length | 30,720 characters |
| Replication rules per configuration | 25 |
| Unique replication destinations | 25 |
| Pull-through cache rules per registry | 50 |
| `PutImage` rate | 10 per second (adjustable) |
| `BatchGetImage` rate | 2,000 per second (adjustable) |
| `GetDownloadUrlForLayer` rate | 3,000 per second (adjustable) |
| `GetAuthorizationToken` rate | 500 per second (adjustable) |
| Image scans per image per 24 hours | 1 (basic scanning) |

Large fleets that scale out thousands of pods at once hit API rate quotas. Solutions: node-local image caches, pre-pulled AMIs, pull-through cache, replication to multiple Regions, or quota increases.

### When NOT to use ECR

- You need a **public-facing registry for anonymous users**: use **ECR Public** or Docker Hub rather than a private registry.
- You need **non-container artifacts** like npm or Maven packages: use **AWS CodeArtifact**.
- You want a single registry across several clouds with one set of policies: consider a third-party registry (Artifactory, Harbor) or accept per-cloud registries with replication.
- An on-premises air-gapped cluster that cannot reach AWS: a local registry is more practical.

### Alternatives and equivalents

| Platform | Service |
|---|---|
| AWS | ECR |
| Google Cloud | Artifact Registry |
| Azure | Azure Container Registry |
| Self-hosted | Harbor, JFrog Artifactory, Docker Distribution, GitLab and GitHub registries |

### Anti-patterns

1. **No lifecycle policy**, so storage grows forever.
2. **Mutable tags like `latest` in production.**
3. **Pulling through NAT at scale** and discovering a huge data processing bill.
4. **Granting `ecr:*` on `*`** to developers and CI.
5. **Using long-lived access keys** in CI instead of OIDC or IAM roles.
6. **Relying on Docker Hub at runtime** (rate limits and outages).
7. **Expiring images still in use** by production services.
8. **One giant repository for unrelated apps** (policies and lifecycle rules become hard to reason about).

---

## 🌍 Real-world example

**Story:** A company has 40 microservices built in a central `build` account and run in `prod` accounts in two Regions (us-east-1 and eu-west-1). Builds ran 300 times a day, each pushing 200-300 MB of new layers.

```mermaid
flowchart LR
  CI[CI in build account] -->|push by commit SHA| R1[(ECR us-east-1 build)]
  R1 -->|scan enhanced| INS[Inspector findings to EventBridge]
  R1 -->|replicate prefix prod-| R2[(ECR eu-west-1)]
  R1 -->|replicate| RP[(ECR prod account)]
  RP --> E1[EKS us-east-1]
  R2 --> E2[EKS eu-west-1]
```

**Numbers and reasoning:**

- Storage grew by roughly 75 GB a day with all builds kept. A lifecycle policy (keep last 30 tagged releases, expire untagged after 7 days, expire `dev-` tags after 14) flattened storage growth and cut the storage bill sharply (the exact saving depends on the price per GB-month on the pricing page).
- Private clusters pulled through NAT gateways. Switching to ECR and S3 VPC endpoints removed per-GB NAT processing for image pulls, which was the largest part of the container networking bill.
- A node scale-out of 200 pods at once caused `ThrottlingException`s on `GetDownloadUrlForLayer`. They reduced image size from 900 MB to 200 MB, pre-pulled base images into the node AMI, and requested a higher quota. Scale-out time dropped from about 6 minutes to about 90 seconds.
- Release gate: a build is promoted to the `prod-` prefix (and thus replicated) only if the enhanced scan shows no Critical findings.
- DR: when a test failover simulated loss of us-east-1, eu-west-1 clusters scaled using the already-replicated images with no build account involved.

---

## 🧹 Clean up

Deleting a repository removes all images in it (this stops storage charges). Use `--force` only after you are sure the images are not needed:

```bash
aws ecr delete-repository --repository-name my-app --force --region us-east-1
aws ecr describe-repositories --region us-east-1      # confirm it is gone
docker rmi 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:1.0
docker logout 123456789012.dkr.ecr.us-east-1.amazonaws.com
```

Also remove any VPC endpoints you created for experiments (they bill per hour) and replication rules or pull-through cache rules you no longer need (`aws ecr delete-pull-through-cache-rule --ecr-repository-prefix docker-hub`).

---

## ⚠️ Common mistakes

1. Forgetting the 12-hour token expiry in long-running scripts.
2. Using the wrong Region or account in the image URI.
3. Private subnets without ECR endpoints **and** the S3 gateway endpoint.
4. No lifecycle policy.
5. Mutable tags in production.
6. Cross-account pull that allows only one side (needs repository policy **and** IAM permission).
7. Pushing images built for the wrong CPU architecture.
8. Expiring images that a running service still references.
9. Hard-coding access keys in CI.

---

## ✅ Check yourself

**Beginner**

1. What is the difference between a registry and a repository in ECR?
2. How long does the token from `aws ecr get-login-password` last?
3. Why is `latest` a poor choice for production?

<details><summary>Answers</summary>

1. The registry is the account-and-Region level store; a repository is one named collection of versions of an image inside it.
2. 12 hours.
3. It is a movable tag with no guaranteed meaning, so you cannot tell which build is running or roll back reliably. Use immutable version tags or digests.
</details>

**Architect**

4. Tasks in private subnets with no NAT cannot pull images. What do you check?
5. Design image delivery for two Regions with DR and strict supply-chain controls.

<details><summary>Answers</summary>

4. Interface endpoints for `ecr.api` and `ecr.dkr`, an S3 gateway endpoint in the route tables, security groups on the endpoints allowing the tasks, endpoint and S3 policies not blocking, the task execution role permissions, and CloudWatch Logs endpoint if logging.
5. Central build account, immutable tags, enhanced scanning and a gate, signing and verification, replicate promoted repositories to the second Region and workload accounts, deploy by digest, lifecycle policies, VPC endpoints, and a tested failover that proves clusters in the DR Region pull from their local registry.
</details>

---

## 🎤 Interview questions

1. **How does a Docker client authenticate to ECR?**
   <details><summary>Answer</summary>It uses `aws ecr get-login-password` to get a temporary authorization token (12 hours) based on IAM credentials and passes it to `docker login` with the username `AWS`.</details>
2. **How do you share images with another AWS account?**
   <details><summary>Answer</summary>Add a repository policy that allows the other account to pull, and give the other account's role matching IAM permissions. Or replicate images to a registry in that account.</details>
3. **Explain lifecycle policies.**
   <details><summary>Answer</summary>Rules that expire images by age or count, with priorities, applied per repository. They control storage cost; test with a preview first and never expire images still in use.</details>
4. **Basic versus enhanced scanning?**
   <details><summary>Answer</summary>Basic checks OS packages on push or on demand. Enhanced uses Amazon Inspector, covers programming-language packages, and re-scans continuously as new vulnerabilities appear.</details>
5. **How does a pull-through cache help?**
   <details><summary>Answer</summary>It stores copies of upstream public images in your ECR on first pull, avoiding upstream rate limits and outages and letting you scan and govern them.</details>
6. **What do private clusters need to pull from ECR without internet?**
   <details><summary>Answer</summary>VPC interface endpoints for ECR API and Docker, an S3 gateway endpoint (layers come from S3), and correct IAM and security groups.</details>

---

## 📚 Official docs

- [Amazon ECR service quotas](https://docs.aws.amazon.com/AmazonECR/latest/userguide/service-quotas.html)
- [What is Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [ECR pricing](https://aws.amazon.com/ecr/pricing/)
- [AWS CLI reference: ecr](https://docs.aws.amazon.com/cli/latest/reference/ecr/index.html)

---

## 🔗 Related topics

- Previous: [059 Container fundamentals](../059-container-fundamentals/README.md)
- Next: [061 ECS overview](../061-ecs-overview/README.md)
- Related: [062 ECS on Fargate](../062-ecs-on-fargate/README.md), [063 EKS overview and architecture](../063-eks-overview-and-architecture/README.md), [069 ECS vs EKS vs App Runner](../069-ecs-vs-eks-vs-app-runner/README.md)
