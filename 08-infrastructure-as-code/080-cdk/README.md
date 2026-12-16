# 080. AWS CDK (Cloud Development Kit)

> The AWS CDK lets you define AWS infrastructure in a real programming language (TypeScript, Python, Java, C#, Go), then turns that code into CloudFormation templates and deploys them.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~70 min | **Cost to practice:** The CDK is free. The lab creates one S3 bucket plus the small one-time bootstrap stack (pennies per month). Destroy the app at the end.

## 🧠 In plain English (real-world analogy)

Think of **LEGO sets versus a drawing of a model**.

- CloudFormation is a **drawing**: you list every brick, its color and where it goes, in a fixed format. Accurate but long.
- The CDK is a **box of ready-made LEGO pieces and a robot that follows your recipe**. You write a short program: "make a house with a garage, three windows each", using loops and functions. The robot (the CDK) turns that into the full, brick-by-brick drawing (the CloudFormation template). Then CloudFormation builds it.
- Pre-made pieces (**constructs**) come with sensible defaults: a "kitchen" piece already includes pipes and a sink.
- If you break your own LEGO piece into a reusable design, your whole company can use it.

| Analogy | CDK term |
|---|---|
| Brick-by-brick drawing | CloudFormation template |
| Your short recipe program | CDK app (code) |
| A LEGO piece | Construct |
| Raw single brick | L1 construct (`CfnBucket`) |
| Ready-made kitchen unit | L2 construct (`s3.Bucket`) |
| Whole pre-assembled room | L3 construct / pattern |
| Robot that converts recipe to drawing | `cdk synth` |
| Contractor who builds from the drawing | CloudFormation |

**Where the analogy breaks:** the robot only runs your program **on your machine (or CI)** at synth time. At deploy time, CloudFormation is in charge, so your code does not "run" in AWS. Values known only at deploy time (like a bucket name) are **tokens**, not real strings, while your code runs.

## 🤔 Why does this exist?

- **YAML has no real logic.** Loops, functions, conditions and types are awkward in templates. In code they are natural.
- **Too much boilerplate.** A VPC with public/private subnets, route tables, NAT is 200+ lines of YAML; with the CDK it is about 3 lines.
- **Safe defaults.** High-level constructs create IAM roles and permissions with `grant` methods, which is shorter and less error-prone than hand-written policies.
- **Developer familiarity.** Developers can use IDE autocomplete, type checking, unit tests, and code review.
- **Reuse.** Package a company-standard "secure bucket" as a construct and share it as a normal library.
- **Still CloudFormation.** You keep rollback, change sets and drift detection.

## ⚡ In one minute

- You write code that builds a **tree of constructs**: **App** contains **Stacks** which contain **constructs** (resources).
- `cdk synth` runs your code and produces CloudFormation templates in `cdk.out/`.
- `cdk diff` compares them with what is deployed. `cdk deploy` deploys through CloudFormation. `cdk destroy` removes it.
- Three levels of constructs: **L1** (`Cfn*`, one to one with CloudFormation), **L2** (curated, with defaults and helper methods), **L3** (patterns that combine several resources).
- **Bootstrap** once per account/Region (`cdk bootstrap`): creates a `CDKToolkit` stack with an S3 bucket, an ECR repository and IAM roles that deployments use.
- Supported languages: TypeScript (the primary, most examples), JavaScript, Python, Java, C#/.NET, Go.
- The CDK is **v2** (single `aws-cdk-lib` package). v1 is end of life.
- Cost: free; you pay for the resources it creates.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Construct | The basic building block: a cloud component (one resource or a group). |
| App | The root of your construct tree. One program. |
| Stack | A unit of deployment. Becomes one CloudFormation stack. |
| Stage | A group of stacks deployed together (for example "Prod"). |
| L1 / L2 / L3 | Levels of abstraction: raw, curated, pattern. |
| Synthesis (synth) | Running your code to produce CloudFormation templates and assets. |
| Cloud assembly | The `cdk.out` folder: templates, assets, manifest. |
| Bootstrap | One-time setup of resources the CDK needs in each environment. |
| Environment | Account + Region target of a stack. |
| Token | A placeholder for a value only known at deploy time (like a generated ARN). |
| Asset | A local file or Docker image the CDK uploads (Lambda code, container images). |
| Grant | Helper method that adds the right IAM permissions (`bucket.grantRead(fn)`). |
| Aspect | Code that visits every construct to check or modify it (for policy). |
| Context | Cached lookup values (`cdk.context.json`, such as AZ lists or AMI IDs). |
| `cdk.json` | The CDK config file (how to run the app, feature flags). |
| Construct Hub | Public registry of CDK libraries. |
| Removal policy | What to do with a resource on delete (`DESTROY`, `RETAIN`, `SNAPSHOT`). |

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

1. You write an **app** (for example `bin/app.ts`) that creates stacks and constructs. It is plain code.
2. `cdk synth` runs it (via the command in `cdk.json`, like `npx ts-node bin/app.ts`). The CDK builds the construct tree in memory. Each L2 construct creates one or more L1 constructs, which map to CloudFormation resources. Logical IDs are derived from the **path** in the tree plus a hash, so they are stable as long as you keep the same construct IDs and tree path.
3. The output is the **cloud assembly** (`cdk.out/`) containing one template per stack plus assets (zipped Lambda code, Docker images to push).
4. `cdk deploy` **publishes assets** to the bootstrap S3 bucket and ECR repository, then asks CloudFormation to create or update the stacks using a deployment role from the bootstrap stack.
5. CloudFormation does the real work: dependency graph, create/update, rollback ([079-cloudformation](../079-cloudformation/README.md)).

Why designed this way: reuse CloudFormation's proven, managed engine, and add a programming layer on top for authoring.

```mermaid
flowchart LR
    C["Your code (TypeScript/Python/...)"] -->|cdk synth| T["cdk.out: templates + assets"]
    T -->|cdk deploy| A["Assets to bootstrap S3 / ECR"]
    T --> CFN["CloudFormation stacks"]
    CFN --> R["AWS resources"]
    B["Bootstrap stack CDKToolkit"] -.roles, bucket, repo.-> A
```

### The three construct levels

| Level | Example | What you get |
|---|---|---|
| **L1** | `s3.CfnBucket` | Exactly the CloudFormation properties. No defaults. Always up to date with CloudFormation. |
| **L2** | `s3.Bucket` | Sensible defaults, helper methods (`grantRead`, `addLifecycleRule`), type-safe props. **Use these most.** |
| **L3 (patterns)** | `ecs_patterns.ApplicationLoadBalancedFargateService` | A whole architecture: load balancer, service, task, roles. |

The docs example shows an ECS Fargate service pattern that produces a template of over 500 lines and more than 50 resources from about 20 lines of code.

When an L2 is missing a property, use an **escape hatch**: access the underlying L1 (`bucket.node.defaultChild as s3.CfnBucket`) and set raw properties.

### Project layout (TypeScript)

```text
my-cdk-app/
  bin/my-cdk-app.ts        # entry: creates the App and Stacks
  lib/my-cdk-app-stack.ts  # your Stack class: constructs live here
  test/                    # unit tests
  cdk.json                 # how to run the app, feature flags
  package.json
```

### Prerequisites and first hands-on lab (cost: about $0)

Needs Node.js (an active LTS version), the AWS CLI configured with a **sandbox** profile (use IAM Identity Center for people, see [017-identity-center-sso](../../02-iam-and-identity/017-identity-center-sso/README.md)), and Region **us-east-1**.

```bash
npm install -g aws-cdk
cdk --version

mkdir my-cdk-app && cd my-cdk-app
cdk init app --language typescript

# one-time per account+region
cdk bootstrap aws://123456789012/us-east-1
```

Edit `lib/my-cdk-app-stack.ts`:

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as s3 from 'aws-cdk-lib/aws-s3';

export class MyCdkAppStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    const bucket = new s3.Bucket(this, 'DataBucket', {
      versioned: true,
      encryption: s3.BucketEncryption.S3_MANAGED,
      blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
      removalPolicy: cdk.RemovalPolicy.DESTROY,   // lab only
      autoDeleteObjects: true,                    // lab only: empties bucket on delete
    });

    new cdk.CfnOutput(this, 'BucketName', { value: bucket.bucketName });
  }
}
```

Run:

```bash
cdk synth            # prints the generated CloudFormation
cdk diff             # what will change
cdk deploy           # asks you to approve IAM/security changes, then deploys
cdk destroy          # in the clean-up section
```

In `bin/my-cdk-app.ts`, make the target explicit so CDK does not guess:

```typescript
new MyCdkAppStack(app, 'MyCdkAppStack', {
  env: { account: '123456789012', region: 'us-east-1' },
});
```

✅ **You should see:** `cdk synth` prints a `AWS::S3::Bucket` resource with versioning, encryption and public-access-block settings you never wrote by hand. `cdk deploy` shows a table of IAM/security changes (if any), asks `Do you wish to deploy these changes (y/n)?`, and ends with `Outputs: MyCdkAppStack.BucketName = mycdkappstack-databucket...`.

**What just happened?** Your 8 lines became a CloudFormation template (several resources, including a helper Lambda for `autoDeleteObjects`). The CDK uploaded assets to the bootstrap bucket, then CloudFormation created the stack `MyCdkAppStack`. You can see it in the CloudFormation console like any stack.

## 🟡 Level 2 - Practitioner: using it for real

### The commands you need

| Command | Does |
|---|---|
| `cdk init app --language <lang>` | Start a new project |
| `cdk ls` | List stacks in the app |
| `cdk synth [stack]` | Produce the CloudFormation template |
| `cdk diff [stack]` | Compare local code with deployed stack (**use in every pull request**) |
| `cdk deploy [stack]` | Deploy. `--require-approval never` for CI (only with review gates elsewhere) |
| `cdk deploy --hotswap` | **Dev only**: fast in-place updates of Lambda code etc., bypassing CloudFormation. Not for production |
| `cdk watch` | Auto deploy on file changes (hotswap by default) |
| `cdk destroy [stack]` | Delete the stack |
| `cdk bootstrap` | Prepare an environment |
| `cdk import` | Import existing resources into a stack |
| `cdk doctor` | Check your setup |
| `cdk refactor` | Rename or move constructs without replacing resources (newer feature; check the CLI reference for the current status and syntax) |
| `cdk notices` | Show known issues and advisories |

Run `cdk --help` for the version you have, as flags change between releases.

### Bootstrap in more detail

`cdk bootstrap` deploys a CloudFormation stack named **`CDKToolkit`** containing:

| Piece | Purpose |
|---|---|
| S3 bucket (file assets) | Stores Lambda zips, templates |
| ECR repository | Stores Docker image assets |
| IAM roles | **Deploy role**, **file publishing role**, **image publishing role**, **lookup role**, **CloudFormation execution role** |
| SSM parameter | Records the bootstrap version |

Practicalities:

- Do it **per account per Region** you deploy to.
- The default **qualifier** (`hnb659fds`) is part of the resource names. Use a custom qualifier to have several bootstraps side by side.
- The CloudFormation **execution role** defaults to `AdministratorAccess`. In regulated environments, bootstrap with `--cloudformation-execution-policies` set to a narrower managed policy, and optionally a permissions boundary.
- Cross-account pipelines use `--trust` to allow the pipeline account to deploy.
- Re-bootstrap periodically when AWS releases new bootstrap template versions (apps check the SSM version and tell you).
- The modern bootstrap is required for CDK v2.

### Constructs in practice: grants and references

You rarely write IAM JSON. Pass objects, let the CDK wire permissions.

```typescript
import * as lambda from 'aws-cdk-lib/aws-lambda';
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb';

const table = new dynamodb.Table(this, 'Orders', {
  partitionKey: { name: 'orderId', type: dynamodb.AttributeType.STRING },
  billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,
  pointInTimeRecoverySpecification: { pointInTimeRecoveryEnabled: true },
  removalPolicy: cdk.RemovalPolicy.RETAIN,
});

const fn = new lambda.Function(this, 'Handler', {
  runtime: lambda.Runtime.NODEJS_22_X,          // pick a currently supported runtime
  handler: 'index.handler',
  code: lambda.Code.fromAsset('lambda'),         // zipped and uploaded as an asset
  environment: { TABLE: table.tableName },
});

table.grantReadWriteData(fn);                     // adds exact IAM permissions
```

- The CDK also wires **cross-stack references** automatically (it creates exports/imports) when one stack uses a resource from another. That can create the same "can't change an export while in use" problem as plain CloudFormation. Be aware.
- Check [070-lambda-basics](../../07-serverless-event-driven/070-lambda-basics/README.md) for current Lambda runtimes; runtime enums change as versions retire.

### Tokens: the surprise for beginners

```typescript
console.log(bucket.bucketName);   // prints ${Token[TOKEN.123]}, not a real name
```

Because the name is generated at deploy time, the CDK gives a placeholder. Rules:

- Pass tokens to other constructs and properties: fine.
- Do **not** use them in `if` conditions or string manipulation at synth time (use `cdk.Lazy`, `cdk.Fn.join`, or `cdk.Token.isUnresolved()` guards).
- To use a real value in code, give the resource an explicit name or look up an existing resource with `fromLookup`.

### Environments, context and lookups

- A stack with an explicit **`env`** (account and Region) is **environment-specific**; without it, it is environment-agnostic and cannot use lookups like `Vpc.fromLookup` or AZ discovery.
- Lookups hit the AWS API at synth time and cache results in **`cdk.context.json`**. **Commit this file** so builds are repeatable. Refresh with `cdk context --reset`.
- Use `Vpc.fromLookup(this, 'Vpc', { vpcId: 'vpc-0abc1234' })` to reference an existing VPC.

### Multiple environments and stages

```typescript
class AppStage extends cdk.Stage {
  constructor(scope: Construct, id: string, props?: cdk.StageProps) {
    super(scope, id, props);
    new NetworkStack(this, 'Network');
    new AppStack(this, 'App');
  }
}
new AppStage(app, 'Dev',  { env: { account: '111111111111', region: 'us-east-1' } });
new AppStage(app, 'Prod', { env: { account: '222222222222', region: 'us-east-1' } });
```

Same code, different accounts. Config differences come from props, not from `if (prod)` scattered everywhere.

### Testing

| Test type | Tool | What it checks |
|---|---|---|
| **Fine-grained assertions** | `aws-cdk-lib/assertions` (`Template.fromStack`, `hasResourceProperties`) | "Bucket has versioning, encryption enabled" |
| **Snapshot** | Jest snapshots | Detect unexpected template changes (noisy; use sparingly) |
| **Validation tests** | Fail on bad props | Early errors |
| **cdk-nag** (community) / Aspects | Rule packs (AWS Solutions, NIST etc.) | Security and compliance at synth |
| **Integration** | Deploy to a sandbox and test | Real behavior |

```typescript
import { Template } from 'aws-cdk-lib/assertions';
test('bucket is encrypted', () => {
  const app = new cdk.App();
  const stack = new MyCdkAppStack(app, 'Test');
  Template.fromStack(stack).hasResourceProperties('AWS::S3::Bucket', {
    BucketEncryption: { ServerSideEncryptionConfiguration: [ { ServerSideEncryptionByDefault: { SSEAlgorithm: 'AES256' } } ] },
  });
});
```

### Python flavor (same idea)

```python
from aws_cdk import Stack, RemovalPolicy, aws_s3 as s3
from constructs import Construct

class MyCdkAppStack(Stack):
    def __init__(self, scope: Construct, id: str, **kwargs) -> None:
        super().__init__(scope, id, **kwargs)
        s3.Bucket(self, "DataBucket", versioned=True,
                  block_public_access=s3.BlockPublicAccess.BLOCK_ALL,
                  removal_policy=RemovalPolicy.DESTROY, auto_delete_objects=True)
```

### Pipelines (CI/CD)

- **CDK Pipelines** (`aws-cdk-lib/pipelines`) builds a self-mutating CodePipeline ([085-codepipeline-and-codedeploy](../../09-cicd/085-codepipeline-and-codedeploy/README.md)): the pipeline updates itself when you change it, then deploys each **Stage** to each account with approvals.
- **GitHub Actions** is a common alternative: run `cdk diff` on pull requests and `cdk deploy` on merge, authenticating with OIDC roles instead of stored keys ([086-github-actions-with-oidc](../../09-cicd/086-github-actions-with-oidc/README.md)).
- The **CDK Toolkit Library** lets you run synth/deploy programmatically from your own code.

### Newer pieces to be aware of

The CDK docs now also describe a **CDK Blocks Library** (opinionated, higher-level building blocks that include application interfaces and best practices such as dead-letter routing and partial batch failure handling). It is newer and supports a different set of languages than the Construct Library, so check the CDK docs for its status before relying on it.

### Pricing model

- The CDK and CDK Toolkit are free and open source.
- CloudFormation is free for AWS resource types.
- Bootstrap resources: a small S3 bucket and an ECR repository (storage costs for assets and images; old assets accumulate, so set lifecycle rules or use `cdk gc` if available in your version).
- You pay for all resources your app creates. **L3 patterns can create expensive things silently** (NAT gateways at about $32 per month each plus data processing; load balancers; Multi-AZ databases). Always read `cdk diff` and the resource list.

### Monitoring and troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `This stack uses assets, so the toolkit stack must be deployed` / `SSM parameter /cdk-bootstrap/hnb659fds/version not found` | Environment not bootstrapped | `cdk bootstrap aws://ACCOUNT/REGION` |
| `Need to perform AWS calls for account X, but no credentials found` | No profile/credentials | Set `AWS_PROFILE` or use `--profile` |
| Resources replaced after you renamed a construct ID | Logical ID derives from the construct path | Keep IDs stable; use `cdk refactor` or `overrideLogicalId` carefully |
| `Cannot use unresolved token in ...` / weird `${Token[...]}` | Using a token in synth-time logic | Use `Lazy`, `Fn`, or an explicit name |
| `Cross stack references are not allowed between ...` | Stacks in different environments | Pass values via SSM/params, or deploy in same env |
| `Resource handler returned message: ... already exists` | Hard-coded physical name | Let CDK name it |
| `UPDATE_ROLLBACK_FAILED` etc. | CloudFormation problem | See [079-cloudformation](../079-cloudformation/README.md) |
| Deploy hangs for a long time | A custom resource or an Auto Scaling/ECS service waiting for stability | Check CloudFormation events |
| `cdk synth` slow | Large app, lookups, bundling | Narrow stacks (`cdk synth StackName`), cache context |
| `--hotswap` caused drift | Hotswap bypasses CloudFormation | Do a normal `cdk deploy` before production |
| Version mismatch of `aws-cdk` CLI vs `aws-cdk-lib` | CLI older than the library | Upgrade the CLI (it must be the same or newer than the library) |

## 🔴 Level 3 - Architect: designing with it

### Design guidance

| Principle | Why |
|---|---|
| **Model with constructs, deploy with stacks** | Constructs are for **reuse and logic**; stacks are for **deployment units and blast radius**. Do not make one stack per construct. |
| **Split stacks by lifecycle** | Stateful (databases, buckets) separate from stateless (compute). Same reasoning as CloudFormation. |
| **Config as props, not conditionals** | Pass an `EnvConfig` object into stacks. |
| **Stateful resources get `RemovalPolicy.RETAIN` / `SNAPSHOT` and explicit names only when needed** | Protect data. |
| **Prefer L2 over L1; write your own L2/L3 for company standards** | Encode best practices once. |
| **Pin versions** | Lock `aws-cdk-lib`, `constructs` and the CLI in `package.json` and lockfile. Upgrade deliberately; read release notes and feature flags. |
| **Commit `cdk.context.json` and lockfiles** | Repeatable builds. |
| **Keep synth pure and fast** | No network calls except context lookups. |
| **Review the diff of the synthesized template**, not only the code | Code review can hide a NAT gateway. |

### Choosing an IaC tool (CDK in context)

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| CDK | Real languages, L2/L3 constructs, tests, reuse, CloudFormation safety | Toolchain, bootstrap, abstraction hides cost, AWS only | App teams, complex AWS apps, developers own infra |
| [CloudFormation YAML](../079-cloudformation/README.md) | Native, simplest runtime, StackSets baselines, Hooks | Verbose | Baselines, small stacks, strict native policy |
| [Terraform / OpenTofu](../081-terraform-on-aws/README.md) | Multi-cloud, plan, huge ecosystem | State to manage, separate tooling | Multi-cloud, platform teams |
| CDK for Terraform (CDKTF) | CDK style for Terraform | Check the project's current maintenance status before adopting | Rare |
| [SAM](../082-sam-and-other-iac-options/README.md) | Concise serverless, local invoke | Serverless focus | Lambda-centric apps (CDK also supports SAM local testing) |
| Pulumi | General languages, multi-cloud | Another platform | Teams already on it |

### Reliability, HA and SLA

- Deployments are CloudFormation operations: rollback behavior, rollback triggers and `UpdatePolicy` apply.
- **Blue/green and canary** are handled by the service constructs (CodeDeploy deployment groups, Lambda aliases with `AutoPublishAlias`, ECS deployment circuit breaker).
- **Multi-Region:** instantiate the same Stage per Region; handle cross-Region references explicitly (`crossRegionReferences: true` on stacks, which uses custom resources and SSM) or via parameters.
- **Disaster recovery:** the code in Git is your DR runbook for infrastructure; data needs backups ([051-aws-backup](../../05-storage-and-databases/051-aws-backup/README.md)). Practice rebuilding in a fresh account.
- **Deterministic builds:** pinned dependencies and committed context so a rebuild during an incident gives the same template.

### Security and IAM

- **Bootstrap roles are the security boundary.** Developers need permission to **assume** the CDK deploy/lookup/publish roles (`sts:AssumeRole` on `cdk-hnb659fds-*` roles), not admin on everything. The deploy role then passes through the CloudFormation execution role.
- **Narrow the execution policy** in production bootstraps (`--cloudformation-execution-policies`) and add a **permissions boundary**.
- **Review IAM diffs:** `cdk deploy` shows a "IAM Statement Changes" table. Do not auto-approve in prod without a human or policy gate. `--require-approval` modes control this.
- **Aspects and cdk-nag** enforce rules (no public buckets, encryption, no `*` actions) at synth time.
- **Supply chain:** third-party constructs run code at synth time on your machine/CI. Vet and pin them; run in an isolated CI runner with least-privilege credentials.
- **Secrets:** use `SecretValue.secretsManager(...)` and dynamic references; do not put secrets in code or context.
- **Pipeline account trust** via bootstrap `--trust`: protect the pipeline account heavily.

### Cost levers

- Read `cdk diff` and the synthesized template for hidden costs: NAT gateways (`natGateways: 1` in dev), multi-AZ databases, load balancers, interface endpoints.
- Use **context/props** to shrink dev (smaller instances, one AZ).
- Set **removal policies** and **auto-delete** correctly for ephemeral environments so teardown is complete and cheap (per-pull-request stacks).
- Tag centrally: `cdk.Tags.of(app).add('team', 'payments')` for cost allocation ([104-cost-explorer-and-cur](../../12-cost-management/104-cost-explorer-and-cur/README.md)).
- Clean old bootstrap assets and unused ECR images.
- Do not deploy with hotswap to anything that matters.

### Quotas and limits (inherited and CDK-specific)

| Item | Note |
|---|---|
| CloudFormation limits | 500 resources per stack, 200 parameters/outputs, 51,200 byte direct template (CDK uploads templates as assets to S3, so effectively 1 MB) |
| Resources per stack in practice | High-level constructs create many resources each. A large app hits 500 quickly; split stacks. The CDK warns as you approach the limit |
| Stack count | Many small stacks slow deploys but reduce risk |
| Asset size | Lambda zip limits (50 MB zipped direct, 250 MB unzipped including layers) and Docker image sizes apply |
| Synth memory/time | Big apps need CI with enough memory |
| Bootstrap versions | Apps require a minimum bootstrap version; re-bootstrap when told |

### When NOT to use the CDK

- A tiny, one-resource setup: a CLI command or YAML is simpler.
- The team **has no programming skills** or wants a declarative-only, reviewable-in-a-minute template.
- You need **multi-cloud with one tool**: use Terraform/OpenTofu.
- You need an **org-wide baseline** pushed to every account automatically: StackSets with plain templates are the proven way (CDK can synthesize them).
- You can't accept a **synth-time execution of code** in a locked-down environment.
- You are managing legacy resources with no time to import them.

### Equivalents

| AWS | GCP | Azure |
|---|---|---|
| CDK | Terraform CDK / Pulumi (no first-party CDK) | Bicep (DSL), Pulumi |
| CDK constructs | Terraform modules / Config Connector | Bicep modules / Azure Verified Modules |
| CDK Pipelines | Cloud Build / Cloud Deploy | Azure DevOps / GitHub Actions |

### Anti-patterns

- **One stack per resource, or one giant stack for everything.**
- **`if (isProd)` scattered across constructs** instead of passing config.
- **Changing construct IDs casually** (replaces resources and can delete data).
- **Hard-coded physical names** (block replacement).
- **Not committing `cdk.context.json` / lockfiles.**
- **Auto-approving IAM changes in production.**
- **Using L1 everywhere** (you lose the benefit) or hiding **expensive defaults** inside shared constructs without documentation.
- **Business logic in infrastructure code** (CDK is for describing infra, not running your app).
- **Mixing hand-clicked resources into CDK-managed stacks** (drift).
- **Using `--hotswap` outside dev.**
- **Running untrusted third-party constructs with admin credentials.**

## 🌍 Real-world example

**Story:** "ShipIt", a logistics startup, has three squads that each build APIs on Lambda + DynamoDB + API Gateway. Each squad copy-pasted 600 lines of YAML and drifted: some tables had no backups, some Lambdas had `*` permissions.

Platform team solution: an internal **`ShipItApi` L3 construct** (published to a private package registry).

```mermaid
flowchart LR
    SQ["Squad code: 25 lines"] --> L3["ShipItApi construct"]
    L3 --> APIGW["API Gateway + auth + WAF"]
    L3 --> FN["Lambda + least-privilege role + alarms"]
    L3 --> DDB["DynamoDB: PITR on, RETAIN"]
    L3 --> DASH["CloudWatch dashboard"]
    PIPE["CDK Pipelines: Dev -> Test -> Prod accounts"] --> L3
```

Reasoning and numbers:
- A squad now writes about 25 lines: route paths and handler folders. The construct adds point-in-time recovery, alarms, tracing and `grant`-based IAM by default.
- Synth shows about 45 CloudFormation resources per service: nobody writes those by hand.
- A `cdk-nag` aspect fails the build if anything is public or unencrypted.
- CDK Pipelines deploys the same app to Dev, Test and Prod accounts; Prod has a manual approval. Rollback comes from CloudFormation.
- Result: time to launch a new service fell from about 2 weeks to about 2 days (their estimate). Audit findings on missing backups dropped to zero because the default makes them impossible to forget.
- Cost: CDK and CloudFormation are free; PITR and alarms add small per-service costs the team accepted knowingly, visible in the construct docs.

## 🧹 Clean up

```bash
cd my-cdk-app
cdk destroy                       # removes MyCdkAppStack (bucket emptied because autoDeleteObjects)
# optional: remove the bootstrap stack if this account was only for the lab
aws s3 rm s3://cdk-hnb659fds-assets-123456789012-us-east-1 --recursive --region us-east-1
aws cloudformation delete-stack --stack-name CDKToolkit --region us-east-1
```

The bootstrap bucket is versioned and may need object versions removed before the stack deletes. Only remove `CDKToolkit` if no other CDK apps in that account and Region use it. Delete the local folder when you are done.

## ⚠️ Common mistakes

- Skipping `cdk bootstrap` and hitting assets errors.
- Treating tokens as strings in code.
- Renaming a construct ID and unintentionally replacing a database.
- Not setting `RemovalPolicy.RETAIN` on stateful resources (default for many is `RETAIN` or `SNAPSHOT`, but check each; S3 and DynamoDB default to retain, which leaves orphans on destroy, so labs need `DESTROY`).
- Leaving `DESTROY` and `autoDeleteObjects` on in production.
- Using different CLI and library versions.
- Not committing `cdk.context.json`.
- Ignoring the IAM diff prompt.
- Deploying with an environment-agnostic stack and then trying lookups.
- Expecting `cdk deploy` to fix manual drift (it deploys the diff against the CloudFormation template, not the live resource).
- Putting everything in one stack until it hits 500 resources.

## ✅ Check yourself

1. What does `cdk synth` produce?
2. What are the three construct levels?
3. Why do you need `cdk bootstrap`?
4. (Architect) A developer renames a construct ID from `Orders` to `OrdersTable`. What happens at the next deploy and how do you avoid harm?
5. (Architect) How do you give developers deploy ability without giving them admin in production?

<details><summary>Answers</summary>

1. CloudFormation templates (and assets) in `cdk.out/`, one template per stack.
2. L1 (raw `Cfn` resources), L2 (curated resources with defaults and helpers), L3 (patterns that combine resources).
3. It creates the bootstrap stack (S3 bucket, ECR repo, IAM roles) that the CDK uses to upload assets and to deploy; required once per account and Region.
4. The logical ID changes, so CloudFormation sees a new resource and a removed one: it creates a new table and deletes the old (data loss unless retained). Use `cdk diff` to spot it, use `RETAIN`, keep IDs stable, or use `cdk refactor` / `overrideLogicalId`.
5. Let them assume the CDK bootstrap roles through a pipeline or restricted role; narrow the CloudFormation execution policy and add a permissions boundary; deploy to prod only via a pipeline with approvals and `cdk diff` review.
</details>

## 🎤 Interview questions

<details><summary>1. CDK vs CloudFormation vs Terraform?</summary>
CDK is an authoring layer in real languages that generates CloudFormation, so you keep AWS-managed state and rollback. CloudFormation is the native declarative engine. Terraform is a separate multi-cloud tool with its own state and plan.
</details>

<details><summary>2. Explain L1, L2, L3 constructs.</summary>
L1 mirrors CloudFormation exactly. L2 adds defaults and helper methods such as grants. L3 patterns assemble multiple resources into an architecture.
</details>

<details><summary>3. What is a CDK token?</summary>
A placeholder for a value that is known only at deployment time. It resolves to a CloudFormation intrinsic function in the template, so you cannot read it as a normal string in your code.
</details>

<details><summary>4. How do you do safe production deployments with CDK?</summary>
Pipeline with stages and approvals, `cdk diff` review, narrow bootstrap execution role and boundary, rollback triggers, tests and cdk-nag, pinned versions, and RETAIN on stateful resources.
</details>

<details><summary>5. What does bootstrapping create?</summary>
The `CDKToolkit` stack: an S3 bucket for file assets, an ECR repository for images, deploy/publishing/lookup/CloudFormation execution roles, and a version parameter.
</details>

<details><summary>6. How do you test CDK code?</summary>
Unit tests with the assertions module (fine-grained and snapshot), policy checks with Aspects or cdk-nag, and integration tests in a sandbox account.
</details>

## 📚 Official docs

- [What is the AWS CDK?](https://docs.aws.amazon.com/cdk/v2/guide/home.html)
- [CDK bootstrapping](https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html)
- [CDK v2 developer guide: core concepts](https://docs.aws.amazon.com/cdk/v2/guide/core-concepts.html)
- [CDK API reference](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-construct-library.html)

## 🔗 Related topics

- Previous: [079-cloudformation](../079-cloudformation/README.md)
- Next: [081-terraform-on-aws](../081-terraform-on-aws/README.md)
- Related: [082-sam-and-other-iac-options](../082-sam-and-other-iac-options/README.md), [085-codepipeline-and-codedeploy](../../09-cicd/085-codepipeline-and-codedeploy/README.md), [086-github-actions-with-oidc](../../09-cicd/086-github-actions-with-oidc/README.md), [017-identity-center-sso](../../02-iam-and-identity/017-identity-center-sso/README.md)
