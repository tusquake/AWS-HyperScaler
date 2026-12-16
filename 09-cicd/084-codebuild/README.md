# 084. AWS CodeBuild

> CodeBuild is a managed build service. It starts a clean container, runs the commands in your buildspec (compile, test, build images), saves the output, and shuts down. You pay only for build time.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (inside the monthly free tier of 100 build minutes on the small compute type; a few cents beyond that)

---

## 🧠 In plain English (real-world analogy)

Think of a **rented workshop by the hour**. You arrive with a list of instructions and a box of materials (your source code). The workshop gives you a clean bench with the tools you asked for. You follow your list, put the finished product in a delivery box (the artifact), and leave. The workshop is wiped clean for the next person.

You never own the workshop, never fix its tools, and never pay when it is empty.

| Workshop | CodeBuild |
|---|---|
| The rented workshop | A **build environment** (container on AWS compute) |
| Your instruction list | The **buildspec** file |
| Materials | **Source** (Git repo, S3 zip) |
| Delivery box | **Artifacts** |
| Workshop rules and access badge | The **service role** (IAM) |
| Hourly bill | Billed per build minute |
| Sticky notes you keep between visits | **Cache** |

> 💡 **Where the analogy breaks:** the workshop is wiped after every visit, so anything not saved as an artifact, cache or log is gone. Also, you cannot normally walk in; you debug through logs, or use session debugging for a live look.

---

## 🤔 Why does this exist?

- **Build servers are a chore.** Jenkins-style servers need patching, scaling and security care, and sit idle at night.
- **Builds are spiky.** Ten commits at 10:00, none at 03:00. Pay-per-use fits.
- **Clean builds are reliable.** Every build starts from a fresh environment.
- **Tight AWS integration:** IAM roles instead of stored keys, logs in CloudWatch, artifacts in S3, images to ECR, runs in your VPC.
- **Parallel by default:** many builds run at the same time without a queue (within quotas).

---

## ⚡ In one minute

- **CodeBuild runs your build commands** in a fresh container (or Lambda, or reserved fleet) and then discards it.
- A **build project** holds the settings: source, environment (image, size), service role, artifacts, logs.
- **`buildspec.yml`** (version `0.2`) describes the commands in **phases**: `install`, `pre_build`, `build`, `post_build`.
- Logs go to **CloudWatch Logs** (and optionally S3). Artifacts go to **S3**.
- Billing: per build minute for on-demand EC2 compute (rounded up), per second for Lambda compute. Free tier: 100 minutes per month on the small x86 or Arm type, plus 6,000 seconds on small Lambda compute types (verified on the pricing page; the free tier does not expire after 12 months).
- Use it for: tests, Docker image builds (privileged mode), packaging, running IaC checks, even scheduled jobs.
- Triggered by webhooks, CodePipeline, EventBridge, CLI or API.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Build project** | The saved configuration for one kind of build |
| **Build** | One run of a project |
| **buildspec** | YAML file telling CodeBuild what commands to run |
| **Phase** | A step group inside the buildspec (install, pre_build, build, post_build) |
| **Compute type** | Size of the machine (for example small, medium, large) |
| **Environment image** | The container image that runs the build; AWS provides managed images, or you bring your own from ECR |
| **Service role** | The IAM role CodeBuild assumes to do things on your behalf |
| **Artifact** | Files saved after the build |
| **Cache** | Saved files (dependencies) reused by the next build; stored in S3 or locally |
| **Privileged mode** | A setting that lets the build run the Docker daemon (needed to build images) |
| **Reserved capacity** | A fleet of machines kept ready for your builds (billed while reserved) |
| **Batch build** | Run several builds in parallel or in a graph from one request |
| **Webhook** | A Git host notifies CodeBuild of pushes and pull requests |

---

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

When you start a build, this happens:

1. **Request.** You (or a webhook, or CodePipeline) call `StartBuild` for a project.
2. **Provisioning.** CodeBuild allocates compute and pulls the **environment image**. In the logs this is the `PROVISIONING` phase.
3. **Role assumption.** CodeBuild assumes the project's **service role**. All AWS calls your commands make (push to ECR, read a secret) use this role's temporary credentials from the container.
4. **Download source.** It clones the repo or downloads the zip (`DOWNLOAD_SOURCE`).
5. **Run the buildspec.** Phases run in order: `INSTALL`, `PRE_BUILD`, `BUILD`, `POST_BUILD`. If any command fails (non-zero exit), the build stops. `post_build` still runs after a failed `build`, with the variable `CODEBUILD_BUILD_SUCCEEDING` set to 0, so you can clean up or report.
6. **Upload artifacts** (`UPLOAD_ARTIFACTS`) and **finalize** (`FINALIZING`).
7. **Teardown.** The container is destroyed. Logs stay in CloudWatch.

**Why a container and not a long-lived server?** Isolation and repeatability. Each build is separate, so one build cannot leave files or processes that break the next.

```mermaid
flowchart LR
  T[Trigger: push, pipeline, CLI] --> P[CodeBuild project]
  P --> C[Fresh container<br/>image + service role]
  S[(Source: Git or S3)] --> C
  C --> L[CloudWatch Logs]
  C --> A[(S3 artifacts)]
  C --> E[(ECR image push)]
```

### The buildspec

```yaml
version: 0.2

env:
  variables:
    APP_ENV: "test"

phases:
  install:
    runtime-versions:
      python: 3.13
    commands:
      - pip install -r requirements.txt
  pre_build:
    commands:
      - echo "Running lint"
      - python -m pyflakes app.py
  build:
    commands:
      - echo "Running tests"
      - python -m pytest -q
  post_build:
    commands:
      - echo "Build finished"

artifacts:
  files:
    - '**/*'
  name: build-output
```

Notes:
- `version: 0.2` runs every command in **one shell**, so a `cd` in one command carries to the next. The older `0.1` used a new shell per command.
- `runtime-versions` is supported by the AWS managed standard images. Pick versions that your chosen image supports (see the docs for available runtimes).
- `artifacts.files` picks what to save.

### Hands-on lab (one small lab)

**Region:** `us-east-1` (default example region). **Cost:** inside free tier (small compute, a build of about 1 minute). **Needs:** an AWS account, AWS CLI configured.

For simplicity the source is a zip file in S3.

**Console steps:**
1. Open **CodeBuild**, choose **Create project**.
2. Name: `my-first-build`.
3. **Source provider:** Amazon S3. Bucket: your bucket, Object key: `src.zip`.
4. **Environment:** Managed image, Amazon Linux, Standard runtime, latest image. Compute: EC2, the smallest size. Service role: **New service role**.
5. **Buildspec:** Insert build commands (or use the `buildspec.yml` inside your zip).
6. **Logs:** CloudWatch Logs enabled. Choose **Create build project**, then **Start build**.

**CLI steps:**

```bash
# Make a tiny source bundle with a buildspec
mkdir cb-demo && cd cb-demo
cat > buildspec.yml <<'EOF'
version: 0.2
phases:
  build:
    commands:
      - echo "Hello from CodeBuild"
      - echo "Today is $(date)"
artifacts:
  files:
    - buildspec.yml
EOF
zip src.zip buildspec.yml
aws s3 mb s3://my-bucket-123-codebuild --region us-east-1
aws s3 cp src.zip s3://my-bucket-123-codebuild/src.zip
```

Create the service role (trust policy lets `codebuild.amazonaws.com` assume it) and give it permission to write logs and read the bucket. Using the Console to create the role is easier on first try. Then:

```bash
aws codebuild create-project \
  --name my-first-build \
  --source type=S3,location=my-bucket-123-codebuild/src.zip \
  --artifacts type=NO_ARTIFACTS \
  --environment type=LINUX_CONTAINER,image=aws/codebuild/amazonlinux-x86_64-standard:5.0,computeType=BUILD_GENERAL1_SMALL \
  --service-role arn:aws:iam::123456789012:role/my-codebuild-role \
  --region us-east-1

aws codebuild start-build --project-name my-first-build --region us-east-1
```

> The image tag changes over time. Check **Docker images provided by CodeBuild** in the docs and use a current one; the Console shows the latest in a drop-down.

Find the build ID in the output, then:

```bash
aws codebuild batch-get-builds --ids my-first-build:EXAMPLE-BUILD-ID \
  --query 'builds[0].[buildStatus,currentPhase]'
```

✅ **You should see:** `SUCCEEDED` and `COMPLETED`. In the Console, the **Phase details** tab lists each phase with duration, and the **Build logs** tab shows `Hello from CodeBuild`.

**What just happened?** CodeBuild created a container, downloaded your zip from S3 using the service role, ran the echo commands, sent the output to CloudWatch Logs, and discarded the container. Clean up with the section below.

---

## 🟡 Level 2 - Practitioner: using it for real

### Project settings that matter

| Setting | Options | Guidance |
|---|---|---|
| **Source** | CodeCommit, GitHub, GitHub Enterprise, GitLab, Bitbucket, S3, CodePipeline | With CodePipeline, the pipeline supplies the source |
| **Environment type** | Linux container, Arm container, Windows, GPU, Mac (reserved only) | Arm (Graviton) is often cheaper; make sure your tools support it |
| **Compute mode** | On-demand EC2, Lambda compute, Reserved capacity fleet | Lambda compute starts fast for short, light builds; reserved fleets suit constant heavy use |
| **Image** | AWS managed or custom (ECR) | Use managed unless you need preinstalled tools; a custom image saves install time |
| **Timeout** | Default 60 minutes; configurable from 5 minutes up to 36 hours | Set a short timeout to stop runaway builds |
| **Queued timeout** | How long to wait for capacity | Usually default |
| **Privileged mode** | Off by default | Turn on only for projects that build Docker images |
| **VPC** | Optional | Needed to reach private databases or repos |
| **Logs** | CloudWatch Logs, S3 | Always enable; set retention |
| **Cache** | None, S3, local (source, Docker layer, custom) | Cache dependency folders to cut time and cost |

### Environment variables and secrets

```yaml
env:
  variables:
    STAGE: "staging"
  parameter-store:
    DB_HOST: "/myapp/staging/db_host"
  secrets-manager:
    API_KEY: "myapp/staging/api:key"
```

- `variables` are plain text. **Never** put secrets there; they show in the console.
- `parameter-store` pulls from Systems Manager Parameter Store; the service role needs `ssm:GetParameters`.
- `secrets-manager` pulls a secret (and optionally a JSON key); the role needs `secretsmanager:GetSecretValue`.
- Also see [../../11-security/097-secrets-manager-and-parameter-store/README.md](../../11-security/097-secrets-manager-and-parameter-store/README.md).

### Scenario A: build and push a Docker image to ECR

Enable **privileged mode**. Give the role ECR push permissions. Buildspec:

```yaml
version: 0.2
env:
  variables:
    AWS_REGION: "us-east-1"
    REPO: "123456789012.dkr.ecr.us-east-1.amazonaws.com/web"
phases:
  pre_build:
    commands:
      - aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
      - TAG=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c1-8)
  build:
    commands:
      - docker build -t $REPO:$TAG .
  post_build:
    commands:
      - docker push $REPO:$TAG
      - printf '[{"name":"web","imageUri":"%s"}]' $REPO:$TAG > imagedefinitions.json
artifacts:
  files:
    - imagedefinitions.json
```

`CODEBUILD_RESOLVED_SOURCE_VERSION` is the commit ID, so each image is tagged by commit. `imagedefinitions.json` is the format the CodePipeline ECS deploy action reads (see [../085-codepipeline-and-codedeploy/README.md](../085-codepipeline-and-codedeploy/README.md)). Pushing images is covered in [../../06-containers-and-kubernetes/060-ecr/README.md](../../06-containers-and-kubernetes/060-ecr/README.md).

### Scenario B: faster builds with caching

```yaml
cache:
  paths:
    - '/root/.m2/**/*'
    - 'node_modules/**/*'
```

Set **Cache type = Amazon S3** (or local) in the project. First build fills the cache; the next builds download it instead of fetching dependencies again. Typical saving: 30-60 percent of install time, but measure it. Caches can go stale; bump a cache key or clear the cache if odd errors appear.

### Scenario C: pull request checks

Create a **webhook** on the project so that pull requests trigger a build and the result shows as a status check on the PR. In the Console: project, **Primary source webhook events**, enable and choose events such as `PULL_REQUEST_CREATED` and `PULL_REQUEST_UPDATED`. Combine with branch protection in your Git host so a failed build blocks merging. For GitHub you connect through a **CodeConnections** connection or GitHub App; the Console guides it.

### Useful commands

```bash
aws codebuild list-projects
aws codebuild list-builds-for-project --project-name my-first-build
aws codebuild stop-build --id my-first-build:EXAMPLE-BUILD-ID
aws codebuild start-build --project-name my-first-build \
  --environment-variables-override name=STAGE,value=prod,type=PLAINTEXT
aws logs tail /aws/codebuild/my-first-build --follow   # default log group name pattern
```

### Integrations

- **CodePipeline:** build action that takes source artifacts and outputs build artifacts.
- **EventBridge:** `CodeBuild Build State Change` events let you notify via SNS or trigger Lambda. AWS documents an example using EventBridge (CloudWatch Events) and SNS email notifications.
- **ECR, S3, CloudFormation, Secrets Manager, Parameter Store:** reach them through the service role.
- **CodeBuild reports:** publish JUnit or similar test reports so test results show in the console.
- **Batch builds:** `aws codebuild start-build-batch` for matrices (for example Python 3.11 and 3.13).

### Pricing model

- **On-demand EC2:** pay per build minute (rounded up) by compute type. Pricing example from the official page: about $0.005 per minute for the small general type after free minutes (check the page for your region).
- **Lambda compute:** pay per second by memory size.
- **Reserved capacity:** pay per instance minute while the fleet is reserved, with a 60-minute minimum per instance; no free tier.
- Extra costs: CloudWatch Logs ingestion and storage, S3 artifacts and cache, NAT gateway data if builds run in a private VPC, data transfer.
- Levers: caching, smaller compute, Arm, short timeouts, concurrency limits, log retention.

### Monitoring and troubleshooting

CloudWatch publishes CodeBuild metrics (`Builds`, `SucceededBuilds`, `FailedBuilds`, `Duration`) per project. Create an alarm on failed builds (see [../../10-observability/090-cloudwatch-alarms/README.md](../../10-observability/090-cloudwatch-alarms/README.md)).

| Error or symptom | Cause | Fix |
|---|---|---|
| `YAML_FILE_ERROR: ... buildspec` | Bad indentation or missing `version` | Validate the YAML; use spaces not tabs |
| `AccessDeniedException` / `not authorized to perform: ecr:...` | Service role lacks permission | Add the specific action to the role |
| `Cannot connect to the Docker daemon` | Privileged mode is off | Enable privileged mode in the environment |
| `Error while downloading source: ... Access Denied` | Role cannot read the S3 object, or connection not authorized | Grant `s3:GetObject`, or fix the Git connection |
| `COMMAND_EXECUTION_ERROR ... exit status 1` | Your command failed | Read the log lines above the error |
| `BUILD_CONTAINER_UNABLE_TO_PULL_IMAGE` | Custom image path or permission wrong, or Docker Hub rate limit | Use ECR, or authenticate; mirror base images into ECR |
| Build hangs then `TIMED_OUT` | Waiting on network (no NAT or endpoint in VPC) | Add NAT or VPC endpoints |
| `Build ... exceeded the concurrent builds limit` | Account quota | Request a quota increase or queue builds |

For a live look at a failing build, CodeBuild offers **session debugging** (connect to the running build) and a local build tool, the **CodeBuild agent**, to reproduce locally; check the docs for current steps.

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

- **Separate projects by purpose:** one for PR validation (cheap and fast), one for release builds (signing, push), one for IaC plan. Each has its own role with different permissions.
- **Least-privilege roles per project.** A PR build from an untrusted fork must not be able to push to production ECR or read production secrets.
- **Immutable, pinned build images.** Prefer a custom image in ECR with fixed tool versions, scanned regularly. Mirror public base images into ECR to avoid rate limits and supply-chain surprises.
- **Hermetic builds.** Pull dependencies from **CodeArtifact** or a private mirror to survive public registry outages.
- **Build once, promote.** Output a versioned artifact (see [../083-cicd-concepts/README.md](../083-cicd-concepts/README.md)).
- **Cross-account:** put CodeBuild in a tooling account and let the role assume a deploy role in target accounts.

### Trade-off table: compute choices

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **On-demand EC2 container** | Simplest, broad tool support, pay per minute | Startup time of tens of seconds, rounded-up minutes | General use |
| **Lambda compute** | Fast start, per-second billing, free tier in seconds | Limits on size, duration and features (no Docker builds; check the docs for restrictions) | Short, light jobs: lint, unit tests, small packaging |
| **Reserved capacity fleet** | Warm machines, fast starts, can keep caches, supports Mac | Pay while reserved, no free tier | Heavy constant load, iOS builds |
| **GitHub Actions runners** | Great PR experience | Separate billing, credential approach differs | Code on GitHub and team prefers it (see [../086-github-actions-with-oidc/README.md](../086-github-actions-with-oidc/README.md)) |
| **Self-hosted Jenkins** | Full control | Operational burden | Legacy only |

### HA, DR and SLA

CodeBuild is a regional service; builds run in one region. For DR, keep the project definition in IaC so you can recreate it in another region, and replicate source and artifacts (for example S3 replication, ECR replication). Check the CodeBuild SLA page for current commitments.

### Security and IAM

- **Trust policy** lets only `codebuild.amazonaws.com` assume the role.
- Scope `logs:*` to the project's log group, `s3:*` to the artifact bucket and `ecr:*` to a specific repository.
- Turn on **webhook filters** (specific branches, actors) so strangers cannot trigger privileged builds. For public repos, treat pull requests from forks as untrusted.
- Encrypt artifacts and cache with **KMS** (CodeBuild supports a customer managed key). See [../../11-security/096-kms/README.md](../../11-security/096-kms/README.md).
- Do not echo secrets; CodeBuild masks values loaded from Secrets Manager and Parameter Store, but derived values may leak.
- Privileged mode gives the build root-like power inside the container. Only enable it on trusted projects.
- Scan images (ECR scanning) and sign artifacts for supply-chain integrity.

### Networking

By default builds run outside your VPC, with internet access. To reach private resources, attach a **VPC config** (subnets and security groups). Builds then get ENIs in your subnets; use **private subnets with NAT** for internet or **VPC endpoints** (S3 gateway endpoint, ECR, CloudWatch Logs, STS) for AWS APIs. A public subnet does not give a build a public IP; use a private subnet with NAT. See [../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md) and [../../03-networking-vpc/024-nat-gateway/README.md](../../03-networking-vpc/024-nat-gateway/README.md).

### Cost levers

- Cache, Arm compute, right-sized compute type (measure; a larger type that finishes in a third of the time may cost the same or less).
- Lambda compute for short jobs.
- Short timeouts; stop duplicate builds on the same branch.
- Set CloudWatch log retention (the default is never expire).
- Avoid NAT data charges with endpoints.

### Quotas and limits

Quotas include concurrent running builds per region, projects per account, build timeout (5 minutes to 36 hours) and buildspec size. Values vary by account and change over time: check **Quotas for CodeBuild** in the docs and the Service Quotas console, and request increases early for big fan-out.

### When NOT to use CodeBuild

- Build needs special hardware or a licensed tool tied to one machine: consider your own runners.
- Your team already standardized on GitHub Actions with good cost control: no need to add a second system.
- Long-running batch compute that is not a build: use AWS Batch or ECS tasks.

### Equivalents on other clouds

| AWS | GCP | Azure |
|---|---|---|
| CodeBuild | Cloud Build | Azure Pipelines (Microsoft-hosted agents) |
| Buildspec | `cloudbuild.yaml` | `azure-pipelines.yml` |

### Anti-patterns

- Putting secrets in plain `variables`.
- Giving the build role `AdministratorAccess`.
- Enabling privileged mode everywhere.
- Using `latest` image tags for base images.
- Never setting log retention.
- Running untrusted fork PRs with production credentials.

---

## 🌍 Real-world example

**Story:** A small team runs a Python API. Their old Jenkins server cost about $90 per month (one always-on instance) plus patching time, and queued builds during busy mornings.

**Move to CodeBuild:**

```mermaid
flowchart LR
  G[GitHub PR] -->|webhook| CB1[CodeBuild: pr-check<br/>Lambda compute, 1 min]
  M[Merge to main] --> CP[CodePipeline]
  CP --> CB2[CodeBuild: release<br/>privileged, ECR push]
  CB2 --> ECR[(ECR)]
```

**Numbers (illustrative):**
- About 40 PR builds a day at 2 minutes, plus 10 release builds at 5 minutes: about 130 build minutes per working day, roughly 2,800 per month.
- On-demand small compute at about half a cent per minute is roughly $14 per month after the free tier. Lambda compute for PR checks reduces it further. Result: low tens of dollars, with no servers and no queue because builds run in parallel.
- Dependency caching cut PR builds from 2 minutes to about 70 seconds.
- Security: PR project role has read-only access; only the release project can push to ECR and read the signing secret.

**Reasoning:** pay-per-minute beats an idle server for spiky workloads, and splitting projects by trust level limits damage if a PR runs hostile code.

---

## 🧹 Clean up

```bash
aws codebuild delete-project --name my-first-build --region us-east-1
aws s3 rm s3://my-bucket-123-codebuild --recursive
aws s3 rb s3://my-bucket-123-codebuild
aws logs delete-log-group --log-group-name /aws/codebuild/my-first-build --region us-east-1
# Remove the service role in IAM if you created it only for this lab
```

✅ Check the CodeBuild console shows no projects and no leftover log groups.

---

## ⚠️ Common mistakes

1. **Forgetting privileged mode** for Docker builds.
2. **Secrets in plain environment variables.**
3. **Too-wide service role.**
4. **No cache**, so every build downloads the world.
5. **Builds in a private VPC with no NAT or endpoints**, so they hang.
6. **Never setting log retention.**
7. **Using `latest` for the build image** and getting surprise tool upgrades.
8. **Relying on files left from a previous build** (the environment is fresh each time).
9. **Triggering privileged builds from untrusted pull requests.**

---

## ✅ Check yourself

**Beginner**

1. What is a buildspec?
2. Why do you not need to patch CodeBuild servers?
3. Where do build logs go?

<details><summary>Answers</summary>

1. A YAML file (`buildspec.yml`) listing the commands for each phase, plus environment variables, artifacts and cache settings.
2. CodeBuild is managed: each build runs in a fresh container on AWS compute that AWS maintains.
3. CloudWatch Logs by default (optionally S3).

</details>

**Architect**

4. How do you give a build access to a private RDS database for integration tests?
5. How would you keep a PR build from stealing production secrets?

<details><summary>Answers</summary>

4. Configure the project with a VPC, subnets and a security group that the database security group allows; add NAT or VPC endpoints so the build can still reach AWS APIs.
5. Use a separate project and role for PR builds with no production permissions, restrict webhook filters, do not load production secrets there, and block fork PRs from running privileged builds.

</details>

---

## 🎤 Interview questions

<details><summary>1. What are the phases of a buildspec?</summary>

`install`, `pre_build`, `build`, `post_build`, plus `artifacts` and `cache` sections. `post_build` runs even if `build` failed, so you can handle failures.

</details>

<details><summary>2. How does CodeBuild authenticate to AWS?</summary>

By assuming the project's service role; the container receives temporary credentials. No access keys are stored.

</details>

<details><summary>3. How do you build and push a Docker image?</summary>

Enable privileged mode, log in to ECR with `aws ecr get-login-password`, run `docker build` and `docker push`, and give the role ECR permissions.

</details>

<details><summary>4. How would you reduce build cost and time?</summary>

Cache dependencies, use Arm or Lambda compute where fit, right-size compute, set timeouts, avoid duplicate builds, and reduce log volume.

</details>

<details><summary>5. CodeBuild vs GitHub Actions?</summary>

CodeBuild gives native IAM roles, VPC access and AWS billing; Actions gives a larger ecosystem and PR experience. Many teams use Actions as the trigger with OIDC into AWS, or call CodeBuild from either.

</details>

---

## 📚 Official docs

- [What is AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html)
- [Build specification reference](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html)
- [CodeBuild pricing](https://aws.amazon.com/codebuild/pricing/)
- [Build notifications sample (EventBridge and SNS)](https://docs.aws.amazon.com/codebuild/latest/userguide/sample-build-notifications.html)

---

## 🔗 Related topics

- Previous: [../083-cicd-concepts/README.md](../083-cicd-concepts/README.md)
- Next: [../085-codepipeline-and-codedeploy/README.md](../085-codepipeline-and-codedeploy/README.md)
- Related: [../../06-containers-and-kubernetes/060-ecr/README.md](../../06-containers-and-kubernetes/060-ecr/README.md), [../../11-security/097-secrets-manager-and-parameter-store/README.md](../../11-security/097-secrets-manager-and-parameter-store/README.md), [../../10-observability/089-cloudwatch-logs-and-insights/README.md](../../10-observability/089-cloudwatch-logs-and-insights/README.md), [../../02-iam-and-identity/014-roles-and-sts/README.md](../../02-iam-and-identity/014-roles-and-sts/README.md)
