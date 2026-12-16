# 085. CodePipeline and CodeDeploy

> CodePipeline is the conveyor belt that connects source, build, test and deploy steps. CodeDeploy is the worker at the end that rolls new versions onto EC2, Lambda or ECS safely.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~70 min | **Cost to practice:** Free to about $1 (free pipeline allowance; small test resources; delete at the end)

---

## 🧠 In plain English (real-world analogy)

Picture **a package-delivery company**.

- **CodePipeline is the dispatch office.** It knows the route: pick up (source), pack (build), inspect (test), approval from the manager, deliver. It does not pack or deliver itself; it tells each worker when to go and passes the package along.
- **CodeDeploy is the delivery driver.** It takes the package to the final address, delivers in a careful way (one house at a time, or a trial delivery to a few houses first), and brings it back if the customer complains.

| Delivery company | AWS term |
|---|---|
| Dispatch office | **CodePipeline** pipeline |
| Each station on the route | **Stage** |
| A task at a station | **Action** |
| The package passed between stations | **Artifact** (stored in S3) |
| Manager sign-off | **Manual approval** action |
| Delivery driver | **CodeDeploy** |
| Delivery instructions | **AppSpec** file |
| Trial delivery to a few houses | **Canary** deployment |
| Bringing the package back | **Rollback** |

> 💡 **Where the analogy breaks:** the dispatch office can also use other drivers (CloudFormation, ECS, Lambda, third-party tools). CodeDeploy is just one deploy option, not a required part.

---

## 🤔 Why does this exist?

- **Glue.** Build, test and deploy tools each do one job. Something must run them in order, pass files between them and stop on failure.
- **Visibility.** One screen shows where each commit is and why it failed.
- **Safe rollouts.** Replacing servers or traffic gradually, with health checks and automatic rollback, is hard to script yourself.
- **Governance.** Approvals, IAM-controlled access and an audit trail without running a CI server.
- **Cross-account promotion** from a tooling account to dev, test and prod accounts.

---

## ⚡ In one minute

- **CodePipeline** = managed workflow: **Source -> Build -> Test -> Deploy**. Pipelines contain **stages**; stages contain **actions**.
- Actions pass **artifacts** through an S3 **artifact store**.
- Two pipeline types: **V1** (about $1 per active pipeline per month, one free) and **V2** (about $0.002 per action execution minute, 100 free minutes per month; manual approvals are free). Check the pricing page.
- **CodeDeploy** deploys to **EC2 or on-premises servers**, **Lambda**, and **ECS**.
- CodeDeploy is driven by an **AppSpec** file (`appspec.yml` for servers; YAML or JSON for Lambda and ECS).
- Strategies: **in-place** (EC2), **blue/green** (EC2, ECS), **canary and linear** traffic shifts (Lambda, ECS).
- Since July 2025, **Amazon ECS has built-in blue/green** deployments and AWS recommends it for new ECS services; CodeDeploy still works (see Level 3).
- CodePipeline triggers on GitHub or GitLab through **CodeConnections**, on CodeCommit, S3 or ECR changes.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Pipeline** | The full workflow definition |
| **Stage** | A group of actions (Source, Build, Deploy-Staging, and so on) |
| **Action** | One task: fetch source, run a CodeBuild project, deploy |
| **Action provider** | The service doing the action (CodeBuild, CodeDeploy, CloudFormation, ECS, Lambda, S3) |
| **Artifact** | Files passed between actions; stored in S3 |
| **Transition** | The link between stages; can be disabled to pause |
| **Execution** | One run of the pipeline for one change |
| **Trigger** | What starts an execution (push, tag, pull request, schedule) |
| **CodeConnections** | Connection to GitHub, GitLab, Bitbucket (previously called CodeStar Connections) |
| **Application** (CodeDeploy) | A named thing you deploy |
| **Deployment group** | The set of targets for an application (instances by tag, ECS service, Lambda function) |
| **Deployment configuration** | The pace and success rules (all at once, half at a time, canary 10 percent for 5 minutes) |
| **AppSpec** | File that tells CodeDeploy what to copy, which hooks to run, which version to shift to |
| **Lifecycle hook** | A script or Lambda run at a point in the deployment (BeforeInstall, AfterAllowTraffic, ...) |
| **CodeDeploy agent** | Small program on EC2 or on-premises servers that performs the deployment |
| **Target group** | Load balancer group of targets (see [../../03-networking-vpc/026-elastic-load-balancing/README.md](../../03-networking-vpc/026-elastic-load-balancing/README.md)) |

---

## 🟢 Level 1 - Beginner: the basics

### How CodePipeline works under the hood

1. **A change is detected.** For GitHub or GitLab, a webhook-style event arrives through the CodeConnections connection. For S3 or ECR, an EventBridge rule notices a new object or image. For CodeCommit, an event arrives on a branch push.
2. **An execution starts.** CodePipeline creates an **execution** and moves it through stages in order.
3. **Source action** fetches the code and saves it as a zip in the **artifact store** (an S3 bucket in the pipeline's region).
4. **Next action** (for example CodeBuild) receives that artifact as its input. When it finishes, it writes an **output artifact** to the same store.
5. **Stages run in sequence; actions inside a stage can run in parallel** (by run order). If one fails, the stage fails and the execution stops (unless you configure retry or failure handling).
6. **Deploy action** takes the final artifact and hands it to a deploy provider.
7. **Pipeline service role** is assumed by CodePipeline to call all these services; each action may also use its own role.

**Why artifacts in S3?** Each action may run on different machines or different services. S3 is a durable shared place, and it gives an exact record of what each stage received. Artifacts can be encrypted with KMS.

**Why V2?** V2 pipelines add richer triggers (branch, tag, file-path filters), pipeline-level variables, stage conditions and per-minute billing. New pipelines are normally created as V2 in the Console; confirm the default in the docs.

```mermaid
flowchart LR
  S[Source<br/>GitHub or CodeCommit] --> B[Build<br/>CodeBuild]
  B --> T[Deploy to staging<br/>CodeDeploy]
  T --> A[Manual approval]
  A --> P[Deploy to production<br/>CodeDeploy]
  B -. artifacts .-> S3[(S3 artifact store)]
```

### How CodeDeploy works under the hood

**For EC2 (in-place):**
1. You create an application and a deployment group (instances selected by tag or Auto Scaling group).
2. You start a deployment with a revision (a zip in S3 containing `appspec.yml` and your files).
3. The **CodeDeploy agent** on each instance polls CodeDeploy over HTTPS (it needs outbound access to CodeDeploy endpoints, and an instance role allowing it to read the revision from S3).
4. The agent runs the **lifecycle**: `ApplicationStop`, `DownloadBundle`, `BeforeInstall`, `Install`, `AfterInstall`, `ApplicationStart`, `ValidateService`. Your scripts run in the hook phases.
5. The deployment configuration controls pace (`CodeDeployDefault.AllAtOnce`, `HalfAtATime`, `OneAtATime`) and minimum healthy hosts.
6. If too many instances fail, the deployment stops and can roll back automatically.

**For Lambda:** CodeDeploy shifts the **alias** from the old function version to the new version using a pace such as `Canary10Percent5Minutes`, `Linear10PercentEvery1Minute` or `AllAtOnce`. Hooks (`BeforeAllowTraffic`, `AfterAllowTraffic`) are Lambda functions you provide to test.

**For ECS (blue/green):** CodeDeploy creates the **replacement task set** (green) behind a second target group, tests traffic on a test listener, then shifts the production listener from blue to green all at once or gradually, and later terminates blue after a wait time.

```mermaid
flowchart LR
  LB[Load balancer listener] -->|100 percent then 0| Blue[Blue tasks v1]
  LB -->|0 then 100 percent| Green[Green tasks v2]
```

### Hands-on lab (one small lab)

We will create a tiny **two-stage pipeline** with S3 as source and a manual approval, no servers. This teaches pipeline structure and costs almost nothing.

**Region:** `us-east-1`. **Cost:** inside the free allowance for one pipeline; artifact storage a few KB. Delete at the end.

**Console steps:**
1. Create a versioned S3 bucket `my-bucket-123-pipe-src` (versioning is required for the S3 source) and upload `app.zip` (any small zip).
2. Open **CodePipeline**, choose **Create pipeline**. Name `my-first-pipeline`. Choose **Build custom pipeline** and let it create a new service role.
3. **Source:** Amazon S3, bucket and object key `app.zip`.
4. Skip the build stage. For **Deploy**, skip it too (the console allows skipping for a demo; or add a manual approval in the editor).
5. After creation, **Edit**, add a stage `Approval` with an action **Manual approval**. Save.
6. **Release change** to start an execution.

**CLI view of the same:**

```bash
aws codepipeline list-pipelines --region us-east-1
aws codepipeline start-pipeline-execution --name my-first-pipeline --region us-east-1
aws codepipeline get-pipeline-state --name my-first-pipeline --region us-east-1 \
  --query 'stageStates[].[stageName,latestExecution.status]' --output table
```

✅ **You should see:** `Source` = `Succeeded`, `Approval` = `InProgress` (waiting for you). Approve it in the console (**Review**, **Approve**) and the pipeline shows `Succeeded`.

**What just happened?** CodePipeline fetched your zip into its artifact bucket, moved to the next stage, and paused at an approval action. No code ran anywhere; you saw only orchestration. In real pipelines the middle stages call CodeBuild (see [../084-codebuild/README.md](../084-codebuild/README.md)) and CodeDeploy.

---

## 🟡 Level 2 - Practitioner: using it for real

### Common action providers

| Category | Providers |
|---|---|
| Source | CodeConnections (GitHub, GitLab, Bitbucket), CodeCommit, S3, ECR |
| Build and test | CodeBuild, Jenkins, third-party |
| Deploy | CodeDeploy, CloudFormation, ECS, ECS (blue/green), Elastic Beanstalk, S3, Service Catalog, AppConfig, Lambda invoke, EKS (through CodeBuild or other actions) |
| Approval | Manual approval (SNS notification) |
| Invoke | Lambda, Step Functions |

### Pipeline settings that matter

| Setting | Notes |
|---|---|
| **Execution mode** (V2) | Superseded (newest wins), Queued, Parallel |
| **Triggers** (V2) | Filter by branch, tag, file paths; pull-request triggers |
| **Variables** | Pipeline-level variables and action output variables (for example the commit ID) |
| **Stage conditions** | Add conditions (for example before entry or on failure) to gate or roll back; check docs for the current list |
| **Artifact store** | S3 bucket per region; encrypt with KMS; set a lifecycle rule to expire old artifacts |
| **Cross-account** | Needs a customer managed KMS key, a bucket policy and role assumption into the target account |

### Scenario A: build and deploy a containerized service to ECS

Pipeline stages:
1. **Source:** GitHub through a CodeConnections connection.
2. **Build:** CodeBuild builds the image, pushes to ECR, and emits `imagedefinitions.json` (the file format the standard ECS deploy action reads, see [../084-codebuild/README.md](../084-codebuild/README.md)).
3. **Deploy:** the **Amazon ECS** action updates the service with the new image and waits until it is stable.

For blue/green on ECS you have two choices described in Level 3. More ECS detail is in [../087-deploy-to-ecs-and-eks/README.md](../087-deploy-to-ecs-and-eks/README.md).

### Scenario B: EC2 in-place deployment with CodeDeploy

`appspec.yml` in the bundle:

```yaml
version: 0.0
os: linux
files:
  - source: /
    destination: /var/www/myapp
hooks:
  ApplicationStop:
    - location: scripts/stop.sh
      timeout: 60
  BeforeInstall:
    - location: scripts/before_install.sh
      timeout: 120
  ApplicationStart:
    - location: scripts/start.sh
      timeout: 60
  ValidateService:
    - location: scripts/health_check.sh
      timeout: 60
```

Commands:

```bash
aws deploy create-application --application-name my-app --compute-platform Server

aws deploy create-deployment-group \
  --application-name my-app \
  --deployment-group-name my-app-prod \
  --service-role-arn arn:aws:iam::123456789012:role/my-codedeploy-role \
  --ec2-tag-filters Key=Name,Value=web,Type=KEY_AND_VALUE \
  --deployment-config-name CodeDeployDefault.OneAtATime \
  --auto-rollback-configuration enabled=true,events=DEPLOYMENT_FAILURE

aws deploy create-deployment \
  --application-name my-app \
  --deployment-group-name my-app-prod \
  --s3-location bucket=my-bucket-123-releases,key=app-1.0.zip,bundleType=zip
```

Requirements: instances need the CodeDeploy agent installed and an **instance profile** allowing S3 reads for the revision. The CodeDeploy service role needs the AWS managed policy for CodeDeploy (check the docs for the current policy name for EC2 or Lambda or ECS).

### Scenario C: Lambda canary with alarm rollback

```yaml
# SAM snippet (see ../../08-infrastructure-as-code/082-sam-and-other-iac-options/README.md)
Properties:
  AutoPublishAlias: live
  DeploymentPreference:
    Type: Canary10Percent5Minutes
    Alarms:
      - !Ref ErrorAlarm
    Hooks:
      PreTraffic: !Ref PreTrafficTestFunction
```

CodeDeploy publishes the new version, points 10 percent of the `live` alias to it for 5 minutes, watches the alarm, then moves the remaining 90 percent. An alarm in `ALARM` state triggers rollback.

### Useful CLI

```bash
aws codepipeline get-pipeline --name my-first-pipeline
aws codepipeline list-pipeline-executions --pipeline-name my-first-pipeline
aws codepipeline retry-stage-execution --pipeline-name my-first-pipeline \
  --stage-name Build --pipeline-execution-id EXAMPLE-ID --retry-mode FAILED_ACTIONS
aws codepipeline put-approval-result ...   # approve from automation (needs token from get-pipeline-state)
aws deploy get-deployment --deployment-id d-EXAMPLE123
aws deploy list-deployments --application-name my-app
aws deploy stop-deployment --deployment-id d-EXAMPLE123 --auto-rollback-enabled
```

### Pricing model

- **CodePipeline:** V1 about $1 per active pipeline per month (one free; first 30 days free for new pipelines). V2 about $0.002 per action execution minute (100 free minutes per month; manual approval and custom actions are not billed). Both verified on the pricing page; confirm for your region.
- **CodeDeploy:** no additional charge for deployments to EC2, Lambda or ECS (you pay for the resources); on-premises servers carry a small per-instance-update fee. Check the CodeDeploy pricing page.
- Also pay for: S3 artifact storage, CodeBuild minutes, CloudWatch Logs, KMS requests.

### Monitoring

- **EventBridge events** for pipeline, stage and action state changes (`CodePipeline Pipeline Execution State Change`). Wire them to SNS or Slack via Lambda.
- **CloudWatch alarms** for CodeDeploy rollback alarms.
- **CloudTrail** records every API call (see [../../10-observability/092-cloudtrail/README.md](../../10-observability/092-cloudtrail/README.md)).
- CodeDeploy agent logs on the instance: `/var/log/aws/codedeploy-agent/` and deployment logs under the agent's deployment-logs path.

### Troubleshooting

| Error or symptom | Cause | Fix |
|---|---|---|
| `The provided role does not have sufficient permissions` (pipeline) | Pipeline service role missing an action | Add the specific permission (for example `codebuild:StartBuild`) |
| `Unable to access the artifact with Amazon S3 object key ... in the S3 bucket` | Cross-account or KMS key permissions wrong | Allow the other account's role on the bucket and the KMS key |
| Connection shows `Pending` | CodeConnections not authorized | Complete the handshake in the Console (**Update pending connection**) |
| S3 source never triggers | Bucket versioning off, or CloudTrail event capture missing | Turn on versioning; use the recommended event setup |
| `The overall deployment failed because too many individual instances failed deployment` | A hook script failed on instances | Read the deployment's event details and the agent log on the instance |
| `HEALTH_CONSTRAINTS` | Too few healthy hosts for the configuration | Use a gentler config or add capacity |
| `InvalidSignatureException` / agent cannot reach CodeDeploy | No outbound route or wrong clock | Add NAT or VPC endpoint for `codedeploy`; fix time sync |
| `AppSpec file is missing` | File not at the bundle root | Put `appspec.yml` at the top level |
| Lambda deploy stuck | Alias not used for traffic, alarm in alarm state | Use the alias; fix or temporarily check alarms |

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

- **Tooling account pattern.** One central account runs pipelines and artifacts; target accounts (dev, staging, prod) contain roles the pipeline assumes. Use a customer managed KMS key shared across accounts for artifacts. See [../../02-iam-and-identity/019-cross-account-access/README.md](../../02-iam-and-identity/019-cross-account-access/README.md).
- **Pipeline as code.** Define pipelines in CloudFormation or CDK (CDK Pipelines can self-mutate) rather than the console.
- **Pipeline per service, shared templates.** Teams own their pipelines; a platform team provides vetted blueprints.
- **Gates:** automated tests plus a manual approval before production; use stage conditions and alarms for automatic rollback.
- **Fan-out regions.** Deploy to a region at a time (a "wave"), verifying health before the next. Artifact buckets are needed per region.
- **Immutable infrastructure.** Prefer new Auto Scaling group or new task set (blue/green) to in-place patching.

### Trade-off table: deployment options

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **CodeDeploy in-place (EC2)** | Simple, no extra instances | Capacity dips; mixed versions; harder rollback | Small fleets, legacy apps |
| **CodeDeploy blue/green (EC2)** | New fleet, switch via load balancer; easy rollback | Double capacity temporarily | Production EC2 apps |
| **ECS native blue/green, canary, linear** | Configured on the ECS service itself, no separate CodeDeploy app or AppSpec; AWS recommends it | Newer; some feature differences from CodeDeploy; check migration notes | New ECS services |
| **CodeDeploy for ECS blue/green** | Mature; hooks with Lambda; existing setups | Extra moving parts (app, group, AppSpec) | Existing pipelines already using it |
| **ECS rolling update** | Easiest, default | No instant rollback (the circuit breaker helps) | Non-critical services |
| **Lambda alias traffic shifting** | Built for functions, alarm-driven | Only for Lambda | Any production Lambda |
| **CloudFormation deploy action** | Whole stack as code, change sets | Slower; stack updates can fail halfway (rollback) | Infrastructure and serverless stacks |
| **GitHub Actions / Argo CD** | Rich ecosystem, GitOps | Different trust model | Kubernetes, GitHub-centric teams (see [../086-github-actions-with-oidc/README.md](../086-github-actions-with-oidc/README.md)) |

### Orchestrator decision: CodePipeline vs alternatives

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **CodePipeline** | Serverless, IAM-native, cross-account and cross-region actions, audit via CloudTrail | Less expressive than a full CI language; fewer community plugins | AWS-centric, governance-driven teams |
| **GitHub Actions** | Marketplace, PR-centric | Runner trust, separate billing | Code on GitHub |
| **Jenkins** | Flexibility | Servers to run | Legacy |

### HA, DR and SLA

Both services are regional. A region outage pauses deployments, not your running application. Keep definitions in code and artifacts replicated (S3 and ECR replication) so another region can deploy. Check each service's SLA page for numbers. Have a documented break-glass manual deployment path.

### Security and IAM

- **Separate roles:** pipeline role (orchestrates), each action's role, CodeDeploy service role, and EC2 instance profile. Do not share one admin role.
- **Cross-account:** prefer the pipeline role assuming a narrowly scoped deploy role in the target account with `iam:PassRole` limited to specific roles.
- **Approvals:** restrict who can approve (IAM permission `codepipeline:PutApprovalResult` on the specific action).
- **Protect branches** and use required reviews; for external Git, a connection should be limited to needed repositories.
- **Encrypt artifacts** with KMS and set bucket policies that deny insecure transport. See [../../11-security/096-kms/README.md](../../11-security/096-kms/README.md).
- **Do not store secrets in the AppSpec or scripts;** fetch at runtime from Secrets Manager or Parameter Store.
- **Audit:** CloudTrail and EventBridge events on pipeline changes.

### Networking

- CodeDeploy agent needs outbound HTTPS to CodeDeploy and S3. In private subnets use NAT or **VPC endpoints** (interface endpoints for CodeDeploy, gateway endpoint for S3). See [../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md).
- Blue/green needs a load balancer with two target groups (ALB or NLB) and a test listener; ensure security groups permit health checks.

### Cost levers

- Pick V2 for infrequent or short pipelines, V1 for few long-running ones; compare both on your usage (the Pricing Calculator covers V1 only).
- Expire old artifacts with S3 lifecycle rules.
- Avoid polling-style triggers; use event-driven ones.
- Do not pay for idle green fleets: set short termination waits.

### Quotas and limits

Quotas exist for pipelines per region, stages per pipeline, actions per stage, artifact size per provider, and parallel executions; CodeDeploy has limits on applications, deployment groups, concurrent deployments and instances per deployment. Numbers change; check the **Quotas** pages for CodePipeline and CodeDeploy and the Service Quotas console.

### When NOT to use them

- You want complex conditional logic and matrix builds: a CI system with a richer language fits better.
- You run Kubernetes with GitOps: Argo CD or Flux usually replaces CodeDeploy; CodePipeline then only builds and updates Git.
- Single small Lambda: SAM or CDK deploy from GitHub Actions may be simpler.

### Equivalents on other clouds

| AWS | GCP | Azure |
|---|---|---|
| CodePipeline | Cloud Build triggers + Cloud Deploy | Azure Pipelines / Release |
| CodeDeploy | Cloud Deploy | Azure Pipelines deployment strategies, App Service slots |
| Approval action | Cloud Deploy approvals | Environment approvals |

### Anti-patterns

- Creating production pipelines by hand in the console.
- Admin role as the pipeline role.
- Deploying to production from a feature branch trigger.
- All-at-once deployments with no health checks or alarms.
- Skipping the artifact lifecycle rule and paying for years of zip files.
- Blue/green with a schema change that breaks the old version.

---

## 🌍 Real-world example

**Story:** A fintech team runs a payments API on ECS behind an ALB, in three accounts (dev, staging, prod). Before: two engineers shipped by hand every Thursday evening.

**Design:**

```mermaid
flowchart LR
  GH[GitHub main] --> CP[CodePipeline in tooling account]
  CP --> CB[CodeBuild: test + image to ECR]
  CB --> D1[Deploy dev]
  D1 --> D2[Deploy staging + smoke tests]
  D2 --> AP[Manual approval: 2 approvers]
  AP --> D3[Prod: blue/green, 10 percent canary for 10 min]
  D3 --> AL{Alarms: 5xx, latency}
  AL -->|ok| DONE[100 percent, retire blue after 30 min]
  AL -->|breach| RB[Roll back to blue]
```

**Numbers (illustrative):**
- Pipeline runs about 6 times per day across the team. Under V2 billing at $0.002 per minute with about 12 action minutes per run, that is about $0.024 a run, a few dollars a month, much of it inside the free 100 minutes.
- The extra green tasks run about 40 minutes per release: a few cents.
- Lead time dropped from days to about 45 minutes including approval; two bad releases in the first quarter rolled back automatically within 11 minutes each, affecting about 10 percent of traffic.

**Reasoning:** the cost of the pipeline is tiny compared to the cost of a bad full release; staged accounts and approvals satisfy audit; alarms make rollback fast.

---

## 🧹 Clean up

```bash
aws codepipeline delete-pipeline --name my-first-pipeline --region us-east-1
aws s3 rm s3://my-bucket-123-pipe-src --recursive      # also delete old versions in the console if versioning is on
aws s3 rb s3://my-bucket-123-pipe-src --force
# CodeDeploy lab resources (if you made them):
aws deploy delete-deployment-group --application-name my-app --deployment-group-name my-app-prod
aws deploy delete-application --application-name my-app
```

Also delete the pipeline's auto-created artifact bucket (named like `codepipeline-us-east-1-...`) after emptying it, and any IAM roles created only for the lab.

---

## ⚠️ Common mistakes

1. **Forgetting S3 bucket versioning** for an S3 source.
2. **Not installing or starting the CodeDeploy agent** on EC2.
3. **Missing instance profile** so the agent cannot read the revision.
4. **AppSpec not at the root** of the bundle.
5. **Cross-account artifacts without a customer managed KMS key.**
6. **No alarms** attached to canary deployments.
7. **Leaving the pending GitHub connection unauthorized.**
8. **Rolling out a breaking database change together with blue/green.**
9. **Never expiring artifacts or old green resources.**

---

## ✅ Check yourself

**Beginner**

1. What is the difference between CodePipeline and CodeDeploy?
2. Where do pipeline artifacts live between stages?
3. What file tells CodeDeploy how to deploy to EC2?

<details><summary>Answers</summary>

1. CodePipeline orchestrates the workflow; CodeDeploy performs the deployment to compute targets.
2. In an S3 artifact bucket in the pipeline's region.
3. `appspec.yml` at the root of the revision bundle.

</details>

**Architect**

4. Design cross-account deployment from a tooling account to prod.
5. You have a new ECS service needing canary deployments. CodeDeploy or native ECS?

<details><summary>Answers</summary>

4. The pipeline lives in the tooling account with an artifact bucket and a customer managed KMS key shared with target accounts. The pipeline role assumes a deploy role in the prod account that can only deploy that service and pass its task roles. Add approval before the prod stage and CloudTrail monitoring.
5. Prefer native ECS blue/green with canary or linear (AWS recommends it) because configuration lives on the service. Use CodeDeploy only if you need a feature it offers that native lacks, or for an existing setup; check the migration guide first.

</details>

---

## 🎤 Interview questions

<details><summary>1. What are stages, actions and artifacts?</summary>

Stages are ordered groups; actions are tasks within a stage (source, build, deploy, approval); artifacts are files passed between actions through S3.

</details>

<details><summary>2. Describe CodeDeploy's EC2 lifecycle.</summary>

ApplicationStop, DownloadBundle, BeforeInstall, Install, AfterInstall, ApplicationStart, ValidateService. Scripts run at the hooks; the agent reports back.

</details>

<details><summary>3. How do you do a safe Lambda release?</summary>

Use an alias with CodeDeploy canary or linear traffic shifting, pre-traffic hook tests, and CloudWatch alarms that trigger rollback.

</details>

<details><summary>4. How do you handle approvals and audit?</summary>

Manual approval actions with limited IAM permission to approve, SNS notifications, and CloudTrail records of who approved what.

</details>

<details><summary>5. How does CodePipeline V2 differ from V1?</summary>

V2 has richer triggers, variables and stage conditions, and bills per action execution minute rather than per active pipeline per month.

</details>

<details><summary>6. How would you migrate an ECS service from CodeDeploy blue/green to native?</summary>

Follow the ECS migration guide: it describes approaches with different downtime and rollback trade-offs; canary and linear CodeDeploy configurations are first changed to all-at-once before migrating.

</details>

---

## 📚 Official docs

- [What is AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)
- [CodePipeline pricing](https://aws.amazon.com/codepipeline/pricing/)
- [What is AWS CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html)
- [ECS blue/green deployments](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/migrate-codedeploy-to-ecs-bluegreen.html)
- [Choosing between ECS blue/green native or CodeDeploy (AWS blog)](https://aws.amazon.com/blogs/devops/choosing-between-amazon-ecs-blue-green-native-or-aws-codedeploy-in-aws-cdk)

---

## 🔗 Related topics

- Previous: [../084-codebuild/README.md](../084-codebuild/README.md)
- Next: [../086-github-actions-with-oidc/README.md](../086-github-actions-with-oidc/README.md)
- Related: [../083-cicd-concepts/README.md](../083-cicd-concepts/README.md), [../087-deploy-to-ecs-and-eks/README.md](../087-deploy-to-ecs-and-eks/README.md), [../../06-containers-and-kubernetes/061-ecs-overview/README.md](../../06-containers-and-kubernetes/061-ecs-overview/README.md), [../../07-serverless-event-driven/071-lambda-advanced/README.md](../../07-serverless-event-driven/071-lambda-advanced/README.md)
