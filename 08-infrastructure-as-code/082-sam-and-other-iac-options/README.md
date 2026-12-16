# 082. AWS SAM and Other IaC Options

> SAM is a shorthand layer on top of CloudFormation for serverless apps (Lambda, API Gateway, DynamoDB). This topic also maps the other IaC tools (Pulumi, OpenTofu, Serverless Framework, SST) so you can choose.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free to a few cents (Lambda and API Gateway free tiers cover the lab; delete the stack at the end)

---

## 🧠 In plain English (real-world analogy)

Imagine ordering furniture from a big warehouse (CloudFormation). The warehouse form is very long: you must list every screw, every plank, every hinge. That is powerful but tiring.

**SAM is a short order form for one kind of furniture: "serverless apps".** You write "one function, one API route, one table". A clerk (the **SAM transform**) expands your short note into the long warehouse form, and the warehouse (CloudFormation) builds it.

| Furniture analogy | SAM term |
|---|---|
| Long warehouse order form | A CloudFormation template |
| Short order form | A SAM template (`template.yaml`) |
| The clerk who expands your note | The `AWS::Serverless-2016-10-31` **transform** |
| A workshop where you test furniture before shipping | `sam local invoke` and `sam sync` |
| Packing the boxes | `sam build` |
| Shipping and assembly | `sam deploy` |
| Other furniture shops with different catalogs | Pulumi, Terraform/OpenTofu, CDK, Serverless Framework, SST |

> 💡 **Where the analogy breaks:** SAM does not replace CloudFormation. Every SAM deploy still creates a normal CloudFormation stack. If you know CloudFormation, you already know the engine under SAM.

---

## 🤔 Why does this exist?

- **Plain CloudFormation is verbose for serverless.** A Lambda function with an API route needs a function, an IAM role, a permission, an API, a stage and a deployment. SAM turns that into about ten lines.
- **Serverless needs build and package steps.** Code must be zipped or built into a container image, uploaded to S3 or ECR, and referenced. SAM CLI does that for you.
- **Testing in the cloud is slow.** SAM CLI can run a function locally in a container and sync code changes quickly.
- **Many teams ask "which IaC tool should I use?"** You need a map of the options and honest trade-offs, not a single tool for every job.

---

## ⚡ In one minute

- **SAM = Serverless Application Model**: an open-source framework with two parts: a **template syntax** (a CloudFormation extension) and a **CLI** (`sam`).
- A SAM template starts with `Transform: AWS::Serverless-2016-10-31`. CloudFormation expands it before deployment.
- Core resource types: `AWS::Serverless::Function`, `::Api`, `::HttpApi`, `::SimpleTable`, `::StateMachine`, `::LayerVersion`, `::Application`.
- Core CLI commands: `sam init`, `sam build`, `sam deploy`, `sam sync`, `sam local invoke`, `sam logs`, `sam delete`.
- You can mix plain CloudFormation resources (an S3 bucket, an SQS queue) in the same template.
- Alternatives: **CDK**, **Terraform / OpenTofu**, **Pulumi**, **Serverless Framework**, **SST**, plain **CloudFormation**.
- Pick the tool your team can read, review and operate. Do not pick on hype.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **IaC** | Infrastructure as Code: describing cloud resources in files instead of clicking in the Console |
| **SAM** | Serverless Application Model |
| **Transform** | A macro CloudFormation runs on your template before creating anything |
| **`template.yaml`** | The default SAM template file name |
| **`samconfig.toml`** | Saved deploy settings (stack name, region, bucket) so you do not retype flags |
| **Stack** | One deployed set of resources, managed together by CloudFormation |
| **Change set** | A preview of what a deploy will change |
| **Artifact bucket** | The S3 bucket where SAM uploads your zipped code |
| **Layer** | A shared zip of libraries a Lambda function can attach |
| **Drift** | When someone changes a resource by hand and it no longer matches the template |
| **HCL** | HashiCorp Configuration Language, the language Terraform and OpenTofu use |
| **Provider** | A Terraform plugin that talks to one cloud or service API |

---

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

SAM is a **macro system**. The steps are:

1. You write `template.yaml` with short `AWS::Serverless::*` resources.
2. `sam build` compiles your code and dependencies into a `.aws-sam/build` folder, and writes a processed template there.
3. `sam deploy` zips the build output, uploads it to S3 (or pushes images to ECR), and sends the template to CloudFormation.
4. CloudFormation sees the `Transform` line and calls the **AWS::Serverless transform service**. The service **expands** each short resource into the long CloudFormation resources.
5. CloudFormation creates a **change set**, then executes it. Resources appear: Lambda function, IAM role, API Gateway, permissions.

Why is it designed this way? AWS did not want a second deployment engine. Reusing CloudFormation gives you rollback, drift detection, stack outputs and IAM integration for free. SAM only adds convenience on top.

```mermaid
flowchart LR
  A[template.yaml<br/>short SAM syntax] --> B[sam build]
  B --> C[sam deploy]
  C --> D[Upload code to S3 or ECR]
  C --> E[CloudFormation + SAM transform]
  E --> F[Expanded template<br/>Lambda, Role, API, Permissions]
  F --> G[Running stack in your account]
```

### What a SAM template looks like

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: Tiny hello API

Globals:
  Function:
    Timeout: 10
    Runtime: python3.13
    MemorySize: 256

Resources:
  HelloFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: app.handler
      CodeUri: hello/
      Events:
        HelloApi:
          Type: HttpApi
          Properties:
            Path: /hello
            Method: get

Outputs:
  ApiUrl:
    Value: !Sub "https://${ServerlessHttpApi}.execute-api.${AWS::Region}.amazonaws.com/hello"
```

What SAM quietly creates from that: the Lambda function, an IAM execution role with basic logging permission, an HTTP API, a route, an integration, a stage and the permission that lets API Gateway call Lambda. In plain CloudFormation that is roughly six to eight resources you would write by hand.

> Check the Lambda docs for the newest supported runtime names (for example `python3.13`) before you copy this. Runtimes get added and retired regularly.

**`Globals`** sets defaults for all functions, so you do not repeat Timeout and Runtime.

### Hands-on lab (one small lab for this level)

**Region:** `us-east-1`. **Cost:** within Lambda and API Gateway free tiers, effectively free. **Needs:** AWS CLI configured, SAM CLI installed (`sam --version`), Docker only for local invoke.

**Console option:** SAM has no console editor for this. Use the CLI. You can see the result in the CloudFormation console under **Stacks**.

**CLI steps:**

```bash
# 1. Make a starter project (pick: AWS Quick Start Templates -> Hello World -> Python)
sam init

cd sam-app

# 2. Check the template is valid
sam validate

# 3. Build
sam build

# 4. Deploy; --guided asks questions and saves answers to samconfig.toml
sam deploy --guided --region us-east-1
```

When asked, accept the stack name (for example `sam-app`), allow SAM to create IAM roles (`CAPABILITY_IAM`), and say yes to saving arguments.

✅ **You should see:** a table of CloudFormation events ending in `CREATE_COMPLETE`, then an **Outputs** block with an API URL.

```bash
# 5. Call the API (use the URL from the Outputs)
curl https://abc123.execute-api.us-east-1.amazonaws.com/hello

# 6. Read the function logs
sam logs --stack-name sam-app --tail
```

✅ **You should see:** a JSON body such as `{"message": "hello world"}`.

**What just happened?** `sam deploy` uploaded your zip to a managed S3 bucket, handed the template to CloudFormation, the SAM transform expanded it, and CloudFormation built a Lambda function plus an API in front of it. Your code runs only when a request arrives.

---

## 🟡 Level 2 - Practitioner: using it for real

### The SAM CLI toolbox

| Command | What it does | When you use it |
|---|---|---|
| `sam init` | Creates a project from a template | Starting out |
| `sam validate --lint` | Checks the template (lint uses cfn-lint) | Before every commit |
| `sam build` | Builds code, installs dependencies | Before deploy |
| `sam build --use-container` | Builds inside a Lambda-like container | Native libraries that must match Lambda Linux |
| `sam deploy` | Deploys via CloudFormation | Releases |
| `sam sync --watch` | Pushes code changes fast, skipping a full CloudFormation update | Dev loop (dev accounts only) |
| `sam local invoke` | Runs one function in Docker with a test event | Quick unit-like checks |
| `sam local start-api` | Runs your API on localhost | Trying routes |
| `sam logs` | Reads CloudWatch Logs for the stack | Debugging |
| `sam traces` | Reads X-Ray traces | Slow request hunting |
| `sam delete` | Deletes the stack and artifacts | Clean up |
| `sam pipeline init` | Generates CI/CD pipeline files | Setting up automation |

> ⚠️ `sam sync` can change resources directly through service APIs, so the stack and reality can briefly differ. Use it only in personal or dev stacks. Production goes through `sam deploy` in a pipeline.

### Useful resource types

| SAM type | Expands into |
|---|---|
| `AWS::Serverless::Function` | Lambda function, IAM role, event source mappings, permissions, optional alias and deployment preferences |
| `AWS::Serverless::HttpApi` | API Gateway HTTP API (cheaper, simpler) |
| `AWS::Serverless::Api` | API Gateway REST API (more features: usage plans, request validation) |
| `AWS::Serverless::SimpleTable` | A basic DynamoDB table with one partition key |
| `AWS::Serverless::StateMachine` | Step Functions state machine with IAM role |
| `AWS::Serverless::LayerVersion` | Lambda layer |
| `AWS::Serverless::Connector` | Generates least-privilege permissions between two resources |

### Scenario A: function with a queue and a table, least privilege

SAM has **policy templates**, short names that expand to narrow IAM policies, so you avoid `*` wildcards.

```yaml
Resources:
  OrdersTable:
    Type: AWS::Serverless::SimpleTable
    Properties:
      PrimaryKey:
        Name: orderId
        Type: String

  OrdersQueue:
    Type: AWS::SQS::Queue

  ProcessOrder:
    Type: AWS::Serverless::Function
    Properties:
      Handler: app.handler
      Runtime: python3.13
      CodeUri: process/
      Environment:
        Variables:
          TABLE_NAME: !Ref OrdersTable
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref OrdersTable
      Events:
        FromQueue:
          Type: SQS
          Properties:
            Queue: !GetAtt OrdersQueue.Arn
            BatchSize: 10
```

Here the **event source mapping** is the important idea: Lambda polls the queue for you and calls your function with batches. You wrote five lines; SAM created the mapping and the queue-read permissions.

### Scenario B: safe gradual deploys

SAM can shift traffic gradually using CodeDeploy under the hood.

```yaml
  ProcessOrder:
    Type: AWS::Serverless::Function
    Properties:
      AutoPublishAlias: live
      DeploymentPreference:
        Type: Canary10Percent5Minutes
        Alarms:
          - !Ref ErrorsAlarm
```

SAM publishes a new Lambda version, shifts 10 percent of traffic to it, waits 5 minutes, and rolls back automatically if the alarm fires. This is the same pattern covered in [../../09-cicd/085-codepipeline-and-codedeploy/README.md](../../09-cicd/085-codepipeline-and-codedeploy/README.md).

### Scenario C: one template, many environments

```bash
sam deploy --config-env prod
```

`samconfig.toml` holds named sections:

```toml
version = 0.1

[default.deploy.parameters]
stack_name = "orders-dev"
resolve_s3 = true
capabilities = "CAPABILITY_IAM"
region = "us-east-1"

[prod.deploy.parameters]
stack_name = "orders-prod"
resolve_s3 = true
capabilities = "CAPABILITY_IAM"
region = "us-east-1"
parameter_overrides = "Stage=prod"
```

`resolve_s3 = true` lets SAM manage the artifact bucket for you.

### Integrations

- **CloudWatch Logs and X-Ray:** add `Tracing: Active` under `Globals.Function` to enable tracing.
- **EventBridge, SQS, SNS, S3, DynamoDB streams, Kinesis:** all are `Events` types on a function.
- **CI/CD:** `sam pipeline bootstrap` creates the roles and buckets a pipeline needs; works with GitHub Actions (see [../../09-cicd/086-github-actions-with-oidc/README.md](../../09-cicd/086-github-actions-with-oidc/README.md)).
- **CloudFormation features:** parameters, conditions, outputs, `!Sub`, `!Ref`, nested stacks and exports all work. See [../079-cloudformation/README.md](../079-cloudformation/README.md).

### Pricing model

- **SAM and SAM CLI are free.** You pay for what the template creates (Lambda, API Gateway, DynamoDB, S3 for artifacts) and CloudWatch Logs.
- CloudFormation itself is free for AWS resource types. Third-party types and handler operations beyond free limits can cost; check the CloudFormation pricing page.
- Cost lever: HTTP APIs usually cost less than REST APIs. Check the API Gateway pricing page for current figures.

### Monitoring and troubleshooting

| Symptom or error | Likely cause | Fix |
|---|---|---|
| `Error: Unable to upload artifact ... referenced by CodeUri parameter` | No artifact bucket configured | Add `resolve_s3 = true` or pass `--s3-bucket` |
| `Requires capabilities : [CAPABILITY_IAM]` | The template creates IAM roles | Add `--capabilities CAPABILITY_IAM` (or `CAPABILITY_NAMED_IAM` for named roles) |
| `ROLLBACK_COMPLETE`, stack cannot be updated | First create failed | Delete the stack (`sam delete`) and redeploy after fixing the cause in the events list |
| `Runtime ... is not supported` | Retired or misspelled runtime | Check the supported runtimes in the Lambda docs |
| `sam local invoke` hangs or fails | Docker is not running | Start Docker |
| Native library crashes in Lambda but not locally | Built on a different OS or CPU | `sam build --use-container` and set `Architectures` to match |
| `No changes to deploy. Stack X is up to date` | Nothing changed | Normal; add `--no-fail-on-empty-changeset` in CI |

Look first at the CloudFormation **Events** tab: the first `CREATE_FAILED` row has the real reason.

---

## 🔴 Level 3 - Architect: designing with it

### Choosing an IaC tool

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **SAM** | Shortest syntax for serverless, great local test loop, free, same engine as CloudFormation | Mostly serverless focused; YAML can grow long; AWS only | Your app is mostly Lambda, API Gateway, DynamoDB, Step Functions |
| **Plain CloudFormation** | Native, no extra tool, StackSets and drift detection | Verbose | Org-wide guardrails, baseline accounts (see [../079-cloudformation/README.md](../079-cloudformation/README.md)) |
| **CDK** | Real programming languages, loops, reusable constructs, synthesizes to CloudFormation | Needs a runtime and build step; abstractions hide detail | App teams comfortable in TypeScript, Python, Java (see [../080-cdk/README.md](../080-cdk/README.md)) |
| **Terraform / OpenTofu** | Multi-cloud and SaaS providers, big ecosystem, plan output is familiar | You manage state; new AWS features may lag the provider | Multi-cloud or platform teams (see [../081-terraform-on-aws/README.md](../081-terraform-on-aws/README.md)) |
| **Pulumi** | Real languages with a Terraform-like state model, multi-cloud | Smaller community; state backend (service or self-managed) | You want code and multi-cloud together |
| **Serverless Framework** | Popular, big plugin ecosystem, multi-cloud-ish | Compiles to CloudFormation; v4 has licensing rules for larger companies, so check the terms | Existing team habit or plugin dependency |
| **SST** | Great developer experience for full-stack serverless on AWS, live Lambda debugging | Opinionated; smaller project than AWS-owned tools | Startups on web apps with TypeScript |
| **Console clicking** | Fast to explore | Not repeatable, no review, drift | Learning only |

Related AWS options to know: **AWS Infrastructure Composer** (visual designer that creates CloudFormation and SAM templates), **Amplify** (full-stack web and mobile backends), and the **AWS Copilot CLI** (containers on ECS; check its current support status in the docs before adopting it).

### Design patterns

- **One template per deployable unit.** A service owns its function, API and table. Share only stable things (VPC, KMS keys) through imports or SSM parameters.
- **Stateful and stateless split.** Put tables and buckets in a separate stack from functions. You can then redeploy functions often and rarely touch data resources.
- **Globals for defaults, Policies for least privilege.** Use policy templates or `AWS::Serverless::Connector` instead of `AdministratorAccess`.
- **Immutable versions and aliases.** `AutoPublishAlias` plus `DeploymentPreference` gives safe rollouts and instant rollback.
- **Pin and review.** Run `sam validate --lint` and a change-set review in CI before production.

### HA, DR and SLA

SAM itself has no runtime, so there is no SLA for it. The SLA belongs to the services in the stack (Lambda, API Gateway, DynamoDB each publish their own). For DR, store the template in Git and keep a second-region deploy config; data replication (DynamoDB global tables, S3 replication) is a separate design.

### Security and IAM

- The **deploy role** needs permission to create everything in the template plus `iam:PassRole`. Scope it to the stack's resources, and use a **permissions boundary** if developers can create roles.
- Never put secrets in template parameters in plain text. Reference **Secrets Manager** or **Parameter Store** dynamic references; see [../../11-security/097-secrets-manager-and-parameter-store/README.md](../../11-security/097-secrets-manager-and-parameter-store/README.md).
- CI uses short-lived credentials from OIDC, not stored access keys.

### Quotas and limits to remember

| Limit | Value |
|---|---|
| Resources per CloudFormation stack | 500 |
| Template body size passed directly | 51,200 bytes; larger templates must come from S3 (up to 1 MB) |
| Lambda zip upload (unzipped) | 250 MB (container images up to 10 GB) |

SAM expands each function into several resources, so a template with many functions hits the 500-resource limit sooner than you expect. Split into nested stacks or multiple templates before it hurts. Confirm current numbers on the CloudFormation quotas page.

### When NOT to use SAM

- Your workload is mostly EC2, VPC, databases: use CloudFormation, CDK or Terraform.
- You need one tool across AWS, Azure, GCP and SaaS: use Terraform/OpenTofu or Pulumi.
- Your team wants loops and unit-tested infrastructure code: CDK fits better.

### Equivalents on other clouds

| AWS | GCP | Azure |
|---|---|---|
| SAM / CloudFormation | Deployment Manager (being retired; use Terraform or Infrastructure Manager) | Bicep / ARM templates |
| CDK | Pulumi or CDKTF style | Bicep, Pulumi |
| Serverless Framework / SST | Serverless Framework, Firebase CLI | Azure Functions Core Tools |

### Anti-patterns

- Using `sam sync` against production.
- One giant template holding everything (blast radius, 500-resource limit).
- Hard-coded names for resources that must be replaced (name clashes on update). Let CloudFormation generate names.
- Giving the function role `Action: "*"` because it was "faster".
- Mixing hand edits in the Console with template changes (drift).

---

## 🌍 Real-world example

**Story:** A three-person team builds an image-thumbnail service. Users upload a photo to S3; a Lambda function makes a thumbnail and writes a row to DynamoDB; an HTTP API lists thumbnails.

```mermaid
flowchart LR
  U[User] -->|upload| S3[(S3 bucket)]
  S3 -->|event| L1[Lambda: thumbnail]
  L1 --> DDB[(DynamoDB)]
  U -->|GET /thumbs| API[HTTP API]
  API --> L2[Lambda: list]
  L2 --> DDB
```

**Reasoning:**
- Traffic is spiky (about 20,000 uploads a month, quiet at night), so Lambda is cheap: roughly cents per month at this size, mostly inside free tiers (check pricing pages).
- Everything fits in one SAM template of about 80 lines. A plain CloudFormation version was about 300 lines.
- `sam sync --watch` lets developers see code changes in seconds in their own dev stack.
- Production deploys through a GitHub Actions pipeline using OIDC, with `Canary10Percent5Minutes` plus an error alarm. A bad release once triggered an automatic rollback within 5 minutes, with only 10 percent of requests affected.
- When the company later added an ECS service and a VPC, they kept SAM for the serverless part and added a CDK stack for the container part, linked by SSM parameters.

---

## 🧹 Clean up

```bash
# Deletes the stack, the function, API and (if managed by SAM) uploaded artifacts
sam delete --stack-name sam-app --region us-east-1
```

✅ Then confirm in the CloudFormation console that the stack is gone. If a stack contains a non-empty S3 bucket, empty the bucket first. Check CloudWatch Logs for leftover log groups (`/aws/lambda/...`) and remove them if the retention is "never expire".

---

## ⚠️ Common mistakes

1. **Thinking SAM is a separate service.** It is a transform plus a CLI over CloudFormation.
2. **Forgetting `CAPABILITY_IAM`** and wondering why deploy stops.
3. **Using `sam sync` in production.**
4. **Not pinning runtimes**, then discovering a runtime is retired.
5. **Wildcard IAM** instead of policy templates.
6. **Putting stateful resources and functions in one stack**, then fearing every deploy.
7. **Deploying from a laptop with long-lived keys** instead of a pipeline with OIDC.
8. **Ignoring the Events tab** when debugging a failed deploy.

---

## ✅ Check yourself

**Beginner**

1. What does the line `Transform: AWS::Serverless-2016-10-31` do?
2. Which command packages your code, and which one creates the stack?
3. Where do you find the real reason a deploy failed?

<details><summary>Answers</summary>

1. It tells CloudFormation to run the SAM macro, which expands short `AWS::Serverless::*` resources into full CloudFormation resources.
2. `sam build` builds; `sam deploy` uploads and creates or updates the stack.
3. The CloudFormation stack **Events** tab: look for the first `CREATE_FAILED` or `UPDATE_FAILED` row.

</details>

**Architect**

4. Your SAM template is near the 500-resource limit. What do you do?
5. When would you pick CDK or Terraform over SAM?

<details><summary>Answers</summary>

4. Split into several stacks by domain or lifecycle (stateful vs stateless), use nested stacks, and share values through exports or SSM parameters.
5. CDK when you want real programming constructs and the workload is broader than serverless. Terraform/OpenTofu when you need multi-cloud or SaaS providers or already run it as the standard.

</details>

---

## 🎤 Interview questions

<details><summary>1. How is SAM different from CloudFormation?</summary>

SAM is a CloudFormation extension. Its template is a CloudFormation template with a transform that expands serverless shorthand. The CLI adds build, local test and sync. Deployment, rollback and drift detection are CloudFormation's.

</details>

<details><summary>2. How do you roll out a Lambda change safely with SAM?</summary>

Use `AutoPublishAlias` and a `DeploymentPreference` such as a canary or linear type with CloudWatch alarms. CodeDeploy shifts traffic and rolls back on alarm.

</details>

<details><summary>3. What does <code>sam sync</code> do and why is it risky?</summary>

It updates code and some resources directly via service APIs for a fast loop, bypassing a full CloudFormation update. It can cause drift, so keep it to dev stacks.

</details>

<details><summary>4. How do you manage dev, test and prod?</summary>

Same template, different parameters and stack names, selected through `samconfig.toml` environments (`--config-env`), ideally across separate AWS accounts.

</details>

<details><summary>5. How would you choose between SAM, CDK and Terraform?</summary>

Look at workload shape (serverless vs mixed), team skills, multi-cloud needs, state and review requirements. Often a company uses more than one, with clear ownership boundaries.

</details>

---

## 📚 Official docs

- [What is AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)
- [SAM CLI command reference](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-command-reference.html)
- [SAM resource and property reference](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification.html)
- [CloudFormation quotas](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-limits.html)

---

## 🔗 Related topics

- Previous: [../081-terraform-on-aws/README.md](../081-terraform-on-aws/README.md)
- Next: [../../09-cicd/083-cicd-concepts/README.md](../../09-cicd/083-cicd-concepts/README.md)
- Related: [../079-cloudformation/README.md](../079-cloudformation/README.md), [../080-cdk/README.md](../080-cdk/README.md), [../../07-serverless-event-driven/070-lambda-basics/README.md](../../07-serverless-event-driven/070-lambda-basics/README.md), [../../07-serverless-event-driven/072-api-gateway/README.md](../../07-serverless-event-driven/072-api-gateway/README.md)
