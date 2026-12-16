# 083. CI/CD Concepts

> CI/CD is the automatic path from "developer saves code" to "users run it": build, test, package, deploy. This topic explains the ideas and the AWS services that fill each step.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** Free (this topic is concepts; the small lab uses a local text file only)

---

## 🧠 In plain English (real-world analogy)

Think of a **bakery with a conveyor belt**.

Without a belt, one baker mixes, bakes, boxes and delivers each cake by hand. It works for 5 cakes. For 500, mistakes creep in: a missing ingredient, a cake delivered to the wrong address.

With a belt, every cake passes the same stations: mix, bake, taste test, box, label, ship. If the taste test fails, the cake never reaches the customer.

| Bakery | CI/CD |
|---|---|
| Recipe book | Source code in Git |
| Mixing and baking | **Build** |
| Taste test | **Automated tests** |
| Boxing and labelling | **Package an artifact** (zip, container image) |
| Delivery truck | **Deploy** |
| Quality inspector with a veto | **Approval gate** |
| Recalling a bad batch | **Rollback** |
| The conveyor belt itself | The **pipeline** |

> 💡 **Where the analogy breaks:** a cake is made once. Software changes many times a day, and you can often ship a recall (rollback) in seconds. The goal is many small safe releases, not rare big ones.

---

## 🤔 Why does this exist?

- **Manual releases are slow and risky.** People forget steps, run different commands, and "it worked on my laptop".
- **Big releases hide bugs.** Shipping one small change a day is easier to debug than 200 changes in a month.
- **Fast feedback saves money.** A failing test found 2 minutes after a commit costs far less than a bug found in production.
- **Audit and compliance.** A pipeline records who changed what, which tests passed and who approved.
- **Repeatability.** The same pipeline deploys to dev, test and prod, so you test the deployment itself.

---

## ⚡ In one minute

- **CI = Continuous Integration:** every code change is merged often and automatically built and tested.
- **CD has two meanings:** **Continuous Delivery** (always ready to deploy, a human clicks the button) and **Continuous Deployment** (every passing change goes to production automatically).
- A **pipeline** is a series of **stages**; each stage has **jobs** or **actions**.
- Output of the build is an **artifact**: build once, deploy the same artifact everywhere.
- Deployment strategies: **rolling, blue/green, canary**. Each trades speed, cost and risk.
- AWS services: **CodeBuild** (build), **CodePipeline** (orchestrate), **CodeDeploy** (deploy), **CodeCommit** (Git hosting), **ECR** and **S3** (artifact storage). Many teams use **GitHub Actions or GitLab CI** instead, and connect to AWS with **OIDC**.
- Pipelines need **secure credentials**: short-lived roles, not stored keys.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **CI** | Continuous Integration: merge often, build and test automatically |
| **CD** | Continuous Delivery or Continuous Deployment (see above) |
| **Pipeline** | The automated sequence of steps from commit to release |
| **Stage** | A group of steps (Source, Build, Test, Deploy) |
| **Artifact** | The packaged output of a build (zip, image, binary) |
| **Trigger** | What starts the pipeline: a push, pull request, schedule or tag |
| **Runner / agent** | The machine that executes the steps |
| **Environment** | A place the app runs: dev, staging, production |
| **Rollback** | Going back to the previous working version |
| **Blue/green** | Two full copies of the app; switch traffic from old (blue) to new (green) |
| **Canary** | Send a small share of traffic to the new version first |
| **Feature flag** | A switch that turns a feature on or off without deploying |
| **IaC** | Infrastructure as Code (see [../08-infrastructure-as-code/079-cloudformation/README.md](../../08-infrastructure-as-code/079-cloudformation/README.md)) |
| **GitOps** | Git is the source of truth; a controller makes the cluster match it |
| **Supply chain** | Everything that goes into your artifact: dependencies, base images, build tools |

---

## 🟢 Level 1 - Beginner: the basics

### The big picture

```mermaid
flowchart LR
  A[Developer pushes code] --> B[Source: Git repo]
  B --> C[Build: compile, install deps]
  C --> D[Test: unit, lint, scan]
  D --> E[Package: image or zip]
  E --> F[Store artifact: ECR or S3]
  F --> G[Deploy to staging]
  G --> H{Approval or checks}
  H --> I[Deploy to production]
```

### How it works under the hood

1. **A trigger fires.** A webhook from your Git host (or an event on AWS) says "main branch changed".
2. **The orchestrator starts a run.** It reads the pipeline definition (a file stored with the code or a configured pipeline).
3. **A runner is created.** For CodeBuild this is a fresh container on AWS-managed compute; for GitHub Actions it is a GitHub-hosted or self-hosted runner. It is **ephemeral**: it starts clean and is thrown away, so builds do not depend on leftovers.
4. **Steps run in order.** The runner fetches code, installs dependencies, runs tests and builds the artifact.
5. **Artifacts are saved.** The pipeline uploads the result to a store so later stages can use the exact same bytes.
6. **Deploy steps call a target.** For example update a Lambda function, an ECS service or a Kubernetes deployment.
7. **Results are reported.** Pass or fail, logs, notifications.

**Why ephemeral runners?** If each build starts from a clean machine, "it works on my machine" bugs show up fast, and one build cannot poison another.

**Why build once?** If you rebuild for production, you might get a different result (a newer dependency, a different day). Deploy the **same artifact** you tested.

### The two kinds of "CD"

| | Continuous Delivery | Continuous Deployment |
|---|---|---|
| Last step to production | A human approves | Automatic |
| Good for | Regulated or high-impact systems | Mature teams with strong tests and fast rollback |
| Needs | Good tests | Very good tests, monitoring and automatic rollback |

### Where each AWS service fits

| Step | AWS option | Non-AWS option |
|---|---|---|
| Git hosting | CodeCommit (reopened to new customers in late 2025; check its current status and roadmap) | GitHub, GitLab, Bitbucket |
| Build and test | CodeBuild ([../084-codebuild/README.md](../084-codebuild/README.md)) | GitHub Actions, GitLab CI, Jenkins |
| Orchestrate | CodePipeline ([../085-codepipeline-and-codedeploy/README.md](../085-codepipeline-and-codedeploy/README.md)) | GitHub Actions workflows |
| Deploy | CodeDeploy, CloudFormation, ECS, EKS, Lambda | Argo CD, Flux, Spinnaker |
| Artifact store | ECR (images), S3 (zips), CodeArtifact (packages) | Artifactory, GitHub Packages |
| Secrets | Secrets Manager, Parameter Store | Vault, CI secrets |

### Hands-on lab (tiny, local)

You do not need an AWS account to feel the idea. Make a "pipeline" as a shell script.

```bash
mkdir pipeline-demo && cd pipeline-demo
cat > pipeline.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail          # stop at the first failure
echo "1. build";  mkdir -p out && echo "app v1" > out/app.txt
echo "2. test";   grep -q "app" out/app.txt
echo "3. package"; tar -czf app-1.0.tgz out
echo "4. deploy (pretend)"; ls -l app-1.0.tgz
EOF
chmod +x pipeline.sh && ./pipeline.sh
```

✅ **You should see:** four numbered lines and a file listing for `app-1.0.tgz`.

Now break it: change `grep -q "app"` to `grep -q "banana"` and run again.

✅ **You should see:** the script stops at step 2 and never reaches package or deploy. That is the core value of a pipeline: **a failed check blocks the release**.

**What just happened?** `set -e` made the script stop on the first error. Real pipelines do the same: a non-zero exit code from any step fails the stage and stops later stages.

**Cost:** none. Delete the folder when done.

---

## 🟡 Level 2 - Practitioner: using it for real

### Deployment strategies in detail

| Strategy | How it works | Pros | Cons |
|---|---|---|---|
| **All at once** | Replace everything now | Simple, fast | Downtime risk, hard rollback |
| **Rolling** | Replace a few instances at a time | No extra capacity needed | Mixed versions run together; slow rollback |
| **Blue/green** | Build a full new copy, then switch traffic (load balancer or DNS) | Instant rollback by switching back, easy testing | Double capacity during deploy; database changes need care |
| **Canary** | Send 5-10 percent of traffic to new version, watch, then continue | Limits damage, uses real traffic | Needs good metrics and traffic routing |
| **Linear** | Shift traffic in equal steps (for example 10 percent every few minutes) | Gradual | Slower |
| **Feature flags** | Ship code dark, enable per user | Decouples deploy from release | Flag clutter; needs flag hygiene |

On AWS, **Lambda** supports weighted aliases (canary and linear via CodeDeploy), **ECS** supports rolling and blue/green, **EKS** uses Kubernetes rolling updates plus tools like Argo Rollouts, and **EC2** uses CodeDeploy in-place or blue/green with Auto Scaling groups.

### A good pipeline: what to include

1. **Fast checks first:** lint, format, unit tests. Fail early.
2. **Security checks:** dependency scan, secret scan, container image scan (ECR scanning), IaC scan.
3. **Build the artifact once**, tag it with the Git commit SHA (not only `latest`).
4. **Deploy to a test environment**, run integration or smoke tests.
5. **Approval** where needed (manual approval action).
6. **Deploy to production** with a gradual strategy.
7. **Post-deploy verification** and **automatic rollback** on alarms.

### Scenario A: where the pipeline definition lives

| Option | Example | Note |
|---|---|---|
| **In the repo** (recommended) | `buildspec.yml`, `.github/workflows/ci.yml` | Reviewed like code, versioned with the app |
| **In the console** | CodePipeline created by hand | Drifts; avoid for anything real |
| **In IaC** | Pipeline defined in CloudFormation or CDK (CDK Pipelines) | Reproducible pipeline of pipelines |

### Scenario B: promote the same artifact across environments

```text
commit abc1234
  -> build -> image 123456789012.dkr.ecr.us-east-1.amazonaws.com/web:abc1234
  -> deploy dev   (image :abc1234)
  -> deploy stage (image :abc1234)  <- tests pass
  -> approve
  -> deploy prod  (image :abc1234)
```

Only configuration changes per environment (environment variables, secrets, replica counts). The image does not.

### Scenario C: database changes

A new app version and a new database schema do not deploy at the same instant. Use the **expand and contract** pattern:

1. **Expand:** add the new column (old code ignores it).
2. Deploy new code that writes both.
3. Backfill.
4. **Contract:** remove the old column in a later release.

This allows rollback of the code without breaking the schema.

### Credentials: how pipelines get access to AWS

| Method | Verdict |
|---|---|
| Long-lived access keys in CI secrets | Avoid. Leaks, rotation pain |
| CodeBuild / CodePipeline **service role** | Good for AWS-hosted CI |
| **OIDC federation** from GitHub, GitLab, Bitbucket | Best for external CI (see [../086-github-actions-with-oidc/README.md](../086-github-actions-with-oidc/README.md)) |
| Self-hosted runner with an instance role | OK, but guard the runner |

### Pricing model basics

- You pay for **build minutes**, **pipeline usage**, **artifact storage**, **logs**, and the **compute** your tests start. CodeBuild and CodePipeline have free tiers; check their pricing pages.
- GitHub Actions and GitLab have their own minute pricing and free quotas.
- Cost levers: cache dependencies, run tests in parallel, use smaller compute for light jobs, set log retention, delete old artifacts and images with lifecycle rules.

### Monitoring a pipeline

Measure the **four DORA metrics**: deployment frequency, lead time for changes, change failure rate, time to restore service. Also track build duration and flaky-test rate.

| Symptom | Likely cause | Fix |
|---|---|---|
| Builds slowly getting slower | No dependency cache, test growth | Cache, parallelize, split suites |
| "Works in CI, fails in prod" | Different config or artifact rebuilt | Build once, parameterize config |
| Random red builds | Flaky tests | Quarantine and fix; do not auto-retry forever |
| `AccessDenied` in deploy step | Role missing permission | Read the denied action in the error and add the least permission |
| Deploys stuck waiting | Manual approval unanswered | Notify an approvers group, set a timeout |

---

## 🔴 Level 3 - Architect: designing with it

### Pipeline design patterns

- **Trunk-based development:** short-lived branches, merge to main daily, feature flags for incomplete work. Best fit for continuous deployment.
- **Environment per account:** dev, staging and prod in **separate AWS accounts**. A central **tooling account** holds the pipeline and assumes roles into each target. See [../../02-iam-and-identity/019-cross-account-access/README.md](../../02-iam-and-identity/019-cross-account-access/README.md).
- **Pull-based GitOps:** a controller inside the cluster (Argo CD, Flux) pulls desired state from Git. The pipeline only updates Git. The CI system never holds cluster-admin credentials.
- **Push-based:** the pipeline calls `kubectl`, `aws ecs update-service` and so on. Simpler, but the pipeline needs strong credentials.
- **Progressive delivery:** automated canary analysis tied to metrics and alarms.

### Trade-off table: orchestrator choice

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **CodePipeline + CodeBuild + CodeDeploy** | Native IAM, no servers, tight AWS integration, cross-account support | Less flexible YAML; fewer community actions | AWS-only shops, compliance wanting everything in AWS |
| **GitHub Actions + OIDC** | Huge marketplace, PR-centric, great developer experience | Runner minutes, trust in third-party actions | Code already on GitHub |
| **GitLab CI** | All-in-one with security scanning | Self-managed runners need care | Code on GitLab |
| **Jenkins** | Total control, plugins | You run and patch it | Legacy, special needs |
| **Argo CD / Flux (GitOps)** | Drift correction, clear audit via Git | Kubernetes only; secrets need design | EKS platforms |

### HA, DR and SLA

- A pipeline outage blocks releases but does not take the app down. Still, keep an **emergency path**: a documented, audited way to deploy a hotfix (for example a break-glass role).
- Keep pipeline definitions in Git so you can recreate them in another region.
- Store artifacts in a bucket or registry with **cross-region replication** if recovery needs it.
- Managed AWS pipeline services publish their own SLAs; check each service's SLA page.

### Security (supply chain)

- **Least privilege per stage.** The build role can write to ECR but not deploy; the deploy role can deploy but not read source secrets.
- **Short-lived credentials** only (OIDC or service roles).
- **Pin third-party actions and base images** by digest or commit SHA.
- **Sign and verify artifacts** (for example container image signing) and scan for vulnerabilities and secrets.
- **Protect the main branch:** required reviews, required status checks.
- **Separate duties:** the person who writes code is not the only approver for production.
- Treat build logs as sensitive: mask secrets, set retention.

### Networking

Builds that need a private resource (a database for integration tests, a private package repo) run **inside a VPC** (CodeBuild supports VPC config). Then they need a NAT gateway or **VPC endpoints** to reach AWS APIs. See [../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md).

### Cost levers

- Cache `node_modules`, Maven or pip downloads.
- Use ARM (Graviton) build compute where tools support it.
- Cancel superseded runs on the same branch.
- Lifecycle rules on ECR and S3 to expire old artifacts.
- Do not run full end-to-end suites on every commit; stage them.

### Limits to keep in mind

Quotas change; check each service's quota page. Typical ones that bite: concurrent builds, number of pipelines, artifact size, action timeouts, API throttling when many pipelines poll.

### When NOT to over-engineer

- A solo prototype does not need blue/green and four environments. A simple build-test-deploy pipeline is enough.
- Do not automate a process nobody understands manually yet; first write down the manual steps.

### Equivalents on other clouds

| AWS | GCP | Azure |
|---|---|---|
| CodeBuild | Cloud Build | Azure Pipelines agents |
| CodePipeline | Cloud Deploy / Cloud Build triggers | Azure Pipelines |
| CodeDeploy | Cloud Deploy | Azure Pipelines release, App Service slots |
| CodeCommit | Source Repositories (limited) / external Git | Azure Repos |
| ECR | Artifact Registry | Azure Container Registry |

### Anti-patterns

- Rebuilding the artifact per environment.
- Admin-level long-lived keys in CI.
- Manual hotfixes on servers that bypass the pipeline.
- Pipelines with no rollback plan.
- Ignoring flaky tests until nobody trusts red builds.
- One shared "prod deploy" role usable from any branch.

---

## 🌍 Real-world example

**Story:** An online shop with a web service on ECS and a team of 12. Before: a release every two weeks, run by one person over a 2-hour checklist; about 1 in 5 releases needed a hotfix.

**After:** a pipeline in GitHub Actions authenticates to AWS via OIDC.

```mermaid
flowchart LR
  PR[Pull request] --> CI[Lint + unit tests + scan]
  CI --> M[Merge to main]
  M --> B[Build image, tag with commit SHA]
  B --> E[(ECR)]
  E --> S[Deploy staging + smoke tests]
  S --> P[Canary 10 percent in prod]
  P --> A{Alarms OK for 10 min?}
  A -->|yes| F[100 percent]
  A -->|no| R[Auto rollback]
```

**Numbers (illustrative):**
- Deploy frequency went from 2 per month to about 15 per week.
- Lead time from merge to production: about 25 minutes.
- Change failure rate dropped from about 20 percent to about 6 percent, mostly caught by the canary and rolled back in under 10 minutes.
- Pipeline cost: a few tens of dollars a month in runner minutes and ECR storage, which is small compared with the engineer time saved.

**Reasoning:** small changes, one artifact, a gradual rollout and automatic alarms turned releases from an event into routine.

---

## 🧹 Clean up

The lab used only local files:

```bash
cd .. && rm -rf pipeline-demo
```

For real pipelines later: delete unused pipelines, CodeBuild projects, old ECR images, artifact buckets and log groups.

---

## ⚠️ Common mistakes

1. **Rebuilding for each environment** instead of promoting one artifact.
2. **Using the `latest` tag** as the deployment reference (not reproducible).
3. **Long-lived access keys** in CI secrets.
4. **No automatic rollback** or alarms.
5. **Skipping tests to go faster**, then spending the saved time on outages.
6. **Mixing deploy and release:** tying every deploy to a user-visible launch instead of using feature flags.
7. **Database migrations that break the old version**, blocking rollback.
8. **Over-broad deploy role** that can touch every account.

---

## ✅ Check yourself

**Beginner**

1. What is the difference between continuous delivery and continuous deployment?
2. Why should you build an artifact once?
3. What stops a bad build from reaching users?

<details><summary>Answers</summary>

1. Delivery keeps the code always releasable but a human approves production; deployment releases every passing change automatically.
2. So the exact bytes you tested are the bytes you ship. Rebuilding can change dependencies or output.
3. Automated checks (tests, scans) that fail the pipeline, plus approval gates and gradual rollouts with alarms.

</details>

**Architect**

4. Design promotion of a container image across dev, staging and prod accounts.
5. Compare push-based and GitOps deployment to EKS.

<details><summary>Answers</summary>

4. Build in a tooling account, push to ECR with replication or cross-account pull permissions, tag by commit SHA, and have the pipeline assume a deploy role in each target account. Config differs per environment; the image does not. Add approval before prod.
5. Push: pipeline holds cluster credentials, simple, but a bigger attack surface. GitOps: a controller in the cluster pulls from Git, giving drift correction and an audit trail, with no cluster credentials in CI, but needs setup and a secrets strategy.

</details>

---

## 🎤 Interview questions

<details><summary>1. What is CI/CD and why use it?</summary>

Automating build, test and deploy so changes reach users quickly and safely. Benefits: faster feedback, smaller releases, consistency, audit trail.

</details>

<details><summary>2. Explain blue/green vs canary.</summary>

Blue/green keeps two full environments and switches all traffic at once, enabling instant rollback. Canary sends a small share first and expands if metrics stay healthy, limiting the blast radius.

</details>

<details><summary>3. How do you give a pipeline access to AWS safely?</summary>

Use IAM roles with short-lived credentials: service roles for AWS-hosted CI, OIDC federation for GitHub or GitLab. Scope the role to the exact actions and resources needed.

</details>

<details><summary>4. How do you handle database migrations in continuous deployment?</summary>

Use backward-compatible, expand-and-contract migrations so old and new code both work during rollout and rollback stays possible.

</details>

<details><summary>5. What metrics show CI/CD health?</summary>

DORA: deployment frequency, lead time for changes, change failure rate, time to restore. Plus build time and flaky-test rate.

</details>

---

## 📚 Official docs

- [Introduction to DevOps on AWS (whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/introduction-devops-aws/welcome.html)
- [AWS CodePipeline User Guide](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)
- [AWS CodeBuild User Guide](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html)
- [AWS CodeCommit returns to general availability (AWS blog)](https://aws.amazon.com/blogs/devops/aws-codecommit-returns-to-general-availability)

---

## 🔗 Related topics

- Previous: [../08-infrastructure-as-code/082-sam-and-other-iac-options/README.md](../../08-infrastructure-as-code/082-sam-and-other-iac-options/README.md)
- Next: [../084-codebuild/README.md](../084-codebuild/README.md)
- Related: [../085-codepipeline-and-codedeploy/README.md](../085-codepipeline-and-codedeploy/README.md), [../086-github-actions-with-oidc/README.md](../086-github-actions-with-oidc/README.md), [../../06-containers-and-kubernetes/060-ecr/README.md](../../06-containers-and-kubernetes/060-ecr/README.md), [../../02-iam-and-identity/014-roles-and-sts/README.md](../../02-iam-and-identity/014-roles-and-sts/README.md)
