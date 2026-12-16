# 079. AWS CloudFormation

> CloudFormation is AWS's native infrastructure-as-code service: you describe resources in a YAML or JSON template, and it creates, updates and deletes them together as one unit called a stack.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~70 min | **Cost to practice:** CloudFormation itself is free for AWS resource types; you pay for what the template creates. The lab below uses one S3 bucket (free or pennies). Delete the stack at the end.

## 🧠 In plain English (real-world analogy)

Think of a **house blueprint plus a building contractor**.

- The **blueprint** (template) says: "one kitchen, two bedrooms, one door facing north". It does not say how to lay each brick.
- You hand it to the **contractor** (CloudFormation). The contractor works out the order (foundation before walls), builds everything, and remembers what was built (the **stack**).
- Want a third bedroom? You change the blueprint and hand it back. The contractor compares old and new, and builds **only the difference**.
- Want to demolish? The contractor removes everything from that blueprint, in reverse order.
- If something fails halfway, the contractor **undoes** the half-built work so you are not left with a broken house (rollback).

| Analogy | CloudFormation term |
|---|---|
| Blueprint | Template (YAML/JSON) |
| The built house | Stack |
| Contractor | CloudFormation service |
| Comparing old and new blueprint | Change set |
| Undoing a failed build | Rollback |
| Checking if someone changed the house by hand | Drift detection |
| Reusable room designs | Modules / nested stacks |

**Where the analogy breaks:** a contractor can see everything in the house. CloudFormation only knows about resources **it** created. If someone edits a resource by hand, CloudFormation does not notice until you run drift detection.

## 🤔 Why does this exist?

- **Clicking is not repeatable.** Console clicks cannot be reviewed, versioned or copied to a second environment.
- **Order matters.** A database needs its subnet group first. Doing it manually is error-prone.
- **Cleanup is hard.** Forgotten resources cost money. A stack deletes everything it made in one go.
- **Environments drift apart.** Dev, test and prod should come from the same description.
- **Auditing and review.** A template in Git can be reviewed in a pull request like code.
- **Safe changes.** You want a preview ("this will replace the database!") before applying.

## ⚡ In one minute

- A **template** (YAML recommended) declares **what** you want, not the steps.
- A **stack** is the living instance of a template. One template can make many stacks (dev, prod).
- CloudFormation builds a **dependency graph** and creates resources in parallel where it can.
- A **change set** previews an update. Always review before executing on important stacks.
- On failure during create, the stack **rolls back** (all new resources are removed). On update failure it reverts to the previous state.
- **Drift detection** tells you which resources were changed outside CloudFormation.
- **StackSets** deploy one template to many accounts and Regions.
- CloudFormation is **free**; you pay for the resources. Handler operations on third-party types may charge.
- Limits to know: **500 resources** per template, **51,200 bytes** body in a request (1 MB if uploaded to S3), **200 parameters, 200 outputs, 200 mappings**.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Template | The YAML/JSON file describing resources. |
| Stack | A collection of resources created and managed together from one template. |
| Resource | One AWS thing in the template (`AWS::S3::Bucket`). |
| Logical ID | The name of a resource inside the template (`MyBucket`). |
| Physical ID | The real name/ID AWS gives it (`my-bucket-abc123`). |
| Parameter | A value you supply at deploy time. |
| Mapping | A lookup table inside the template. |
| Condition | An if-statement that decides whether to create a resource. |
| Output | A value a stack exposes (a URL, an ARN). |
| Intrinsic function | Built-in helper like `!Ref`, `!GetAtt`, `!Sub`, `!Join`. |
| Pseudo parameter | Built-in value such as `AWS::Region`, `AWS::AccountId`, `AWS::StackName`. |
| Change set | A preview of what an update would change. |
| Drift | Difference between the template and the real resource. |
| Nested stack | A stack created as a resource of another stack. |
| StackSet | Deploys a stack to many accounts/Regions. |
| Custom resource | A Lambda-backed hook for things CloudFormation does not support. |
| Macro / Transform | Template preprocessor (`AWS::Serverless` is a transform). |
| Hooks | Checks that run before resources are created/updated (for policy). |
| Registry | Catalog of resource types, including third-party ones. |
| DeletionPolicy | What to do with a resource when removed (`Delete`, `Retain`, `Snapshot`). |

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

1. You submit a template and parameters (`CreateStack`). CloudFormation validates the syntax.
2. It builds a **dependency graph**: if resource B uses `!Ref A` or `!GetAtt A.Arn`, then A comes first. You can also add `DependsOn`.
3. For each resource, CloudFormation calls the **service's own API** (S3 `CreateBucket`, EC2 `RunInstances`...) using a **service role** or your permissions. Independent resources run in parallel.
4. Each resource goes through states such as `CREATE_IN_PROGRESS` then `CREATE_COMPLETE`. These are recorded as **stack events**.
5. If one resource fails, CloudFormation (by default) **rolls back**: deletes the ones it created and ends in `ROLLBACK_COMPLETE`. (You can disable rollback for debugging.)
6. On **update**, CloudFormation compares the new template to the stored one and decides, per property, whether to **update in place**, **update with some interruption**, or **replace** the resource (create new, then delete old). The docs list this for each property under "Update requires".
7. On **delete**, resources are removed in reverse dependency order, subject to `DeletionPolicy`.

Why designed this way: a declarative description plus a dependency graph lets AWS handle ordering, parallelism and cleanup, and the stored state lets it compute diffs.

```mermaid
flowchart LR
    T["Template (YAML in Git)"] --> CFN["CloudFormation service"]
    P["Parameters"] --> CFN
    CFN --> G["Dependency graph"]
    G --> R1["VPC"]
    G --> R2["Subnets"]
    G --> R3["Instance"]
    R1 --> R2 --> R3
    CFN --> S["Stack: state + events + outputs"]
```

### Template anatomy

Only `Resources` is required.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Simple demo stack

Parameters:
  EnvName:
    Type: String
    Default: dev
    AllowedValues: [dev, prod]

Conditions:
  IsProd: !Equals [!Ref EnvName, prod]

Resources:
  DataBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Delete
    Properties:
      BucketName: !Sub "my-demo-${EnvName}-${AWS::AccountId}-${AWS::Region}"
      VersioningConfiguration:
        Status: !If [IsProd, Enabled, Suspended]

Outputs:
  BucketArn:
    Description: ARN of the bucket
    Value: !GetAtt DataBucket.Arn
```

| Section | Purpose |
|---|---|
| `Parameters` | Inputs at deploy time (type, default, allowed values, `NoEcho` for secrets) |
| `Mappings` | Static lookup tables (for example AMI per Region) |
| `Conditions` | Booleans to create things conditionally |
| `Resources` | **Required.** The things to build |
| `Outputs` | Values to show or to export for other stacks |
| `Metadata`, `Rules`, `Transform`, `Hooks` | Extras |

### The four intrinsic functions you will use daily

| Function | Does | Example |
|---|---|---|
| `!Ref` | Returns a parameter value, or a resource's main ID | `!Ref DataBucket` gives the bucket name |
| `!GetAtt` | Returns another attribute | `!GetAtt DataBucket.Arn` |
| `!Sub` | Substitutes variables in a string | `!Sub "arn:aws:s3:::${DataBucket}/*"` |
| `!Join` | Joins values | `!Join ["-", [a, b]]` |

Others: `!If`, `!Equals`, `!FindInMap`, `!ImportValue`, `!Select`, `!Split`, `Fn::ForEach` (with the `AWS::LanguageExtensions` transform), `!GetAZs`.

### First hands-on lab (cost: about $0)

Region: **us-east-1**. Save the template above as `template.yaml` (bucket names must be globally unique, so the account ID in the name helps).

**Console steps**
1. **CloudFormation** > **Create stack** > **With new resources**.
2. **Upload a template file** > choose `template.yaml` > Next.
3. Stack name `my-demo-stack`, `EnvName` = `dev` > Next > Next > Submit.
4. Watch the **Events** tab until `CREATE_COMPLETE`. Open **Outputs** and **Resources**.

**CLI**

```bash
aws cloudformation validate-template --template-body file://template.yaml --region us-east-1

aws cloudformation deploy --template-file template.yaml --stack-name my-demo-stack \
  --parameter-overrides EnvName=dev --region us-east-1

aws cloudformation describe-stacks --stack-name my-demo-stack --region us-east-1 \
  --query 'Stacks[0].[StackStatus,Outputs]'
aws cloudformation describe-stack-events --stack-name my-demo-stack --region us-east-1 \
  --query 'StackEvents[].[Timestamp,LogicalResourceId,ResourceStatus,ResourceStatusReason]' --output table
```

`aws cloudformation deploy` is a convenience: it creates a **change set**, executes it, and waits. It does not fail if there are no changes (it prints "No changes to deploy").

✅ **You should see:** `Successfully created/updated stack - my-demo-stack`, status `CREATE_COMPLETE`, and an output `BucketArn` like `arn:aws:s3:::my-demo-dev-123456789012-us-east-1`.

**What just happened?** CloudFormation read your template, called S3 `CreateBucket` with the computed name, saved the stack's state and outputs. If you change `EnvName` to `prod` and deploy again, it will update versioning **in place** (no replacement).

## 🟡 Level 2 - Practitioner: using it for real

### Stack lifecycle and statuses

| Status | Meaning |
|---|---|
| `CREATE_IN_PROGRESS` / `CREATE_COMPLETE` | Building / done |
| `CREATE_FAILED` then `ROLLBACK_COMPLETE` | Create failed; everything removed. The stack must be **deleted** (cannot be updated) |
| `UPDATE_COMPLETE` | Update succeeded |
| `UPDATE_ROLLBACK_COMPLETE` | Update failed and reverted. Stack is usable |
| `UPDATE_ROLLBACK_FAILED` | Rollback itself failed (often a resource changed by hand). Use **Continue update rollback** and skip stuck resources |
| `DELETE_FAILED` | Something could not be deleted (for example a non-empty S3 bucket) |
| `REVIEW_IN_PROGRESS` | A change set was created for a new stack but not executed |

### Change sets (preview before you apply)

```bash
aws cloudformation create-change-set --stack-name my-demo-stack \
  --change-set-name add-prod --template-body file://template.yaml \
  --parameters ParameterKey=EnvName,ParameterValue=prod --region us-east-1
aws cloudformation describe-change-set --stack-name my-demo-stack \
  --change-set-name add-prod --region us-east-1 \
  --query 'Changes[].ResourceChange.[Action,LogicalResourceId,Replacement]'
aws cloudformation execute-change-set --stack-name my-demo-stack \
  --change-set-name add-prod --region us-east-1
```

`Action` is `Add`, `Modify` or `Remove`. **`Replacement: True`** is the warning sign: the physical resource will be destroyed and recreated (data loss for databases unless protected). Always read it.

### Parameters well done

```yaml
Parameters:
  VpcId:
    Type: AWS::EC2::VPC::Id           # drop-down in the Console, validated
  InstanceType:
    Type: String
    Default: t3.micro
    AllowedValues: [t3.micro, t3.small]
  LatestAmi:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
  DbPassword:
    Type: String
    NoEcho: true
```

- Use **SSM parameter types** to always get the current AMI ID (Amazon Linux 2023 is the current standard; Amazon Linux 2 reached end of support on 30 June 2026, so do not start new work on it).
- Never store secrets in templates or parameters in plain text. `NoEcho` only hides display. Prefer **dynamic references** to Secrets Manager or SSM Parameter Store:

```yaml
MasterUserPassword: '{{resolve:secretsmanager:my-db-secret:SecretString:password}}'
```

Or let the service manage it (for example RDS `ManageMasterUserPassword: true`).

### Outputs, exports and cross-stack references

```yaml
Outputs:
  VpcId:
    Value: !Ref Vpc
    Export:
      Name: !Sub "${AWS::StackName}-VpcId"
```

Another stack uses `!ImportValue network-VpcId`. Caveats:

- You **cannot delete or change** an exported value while another stack imports it.
- Exports are unique per Region per account.
- Many teams prefer **SSM Parameter Store** values (write in one stack, read with `AWS::SSM::Parameter::Value<String>`) for looser coupling.

### Update behaviors and protecting data

| Behavior | Meaning |
|---|---|
| No interruption | Changed in place |
| Some interruption | Brief outage (for example instance type change causes stop/start) |
| Replacement | New resource is created, the old one deleted |

Protect stateful resources:

```yaml
Database:
  Type: AWS::RDS::DBInstance
  DeletionPolicy: Snapshot
  UpdateReplacePolicy: Snapshot
```

| Policy | Use |
|---|---|
| `DeletionPolicy: Retain` | Keep resource when stack deleted or resource removed |
| `DeletionPolicy: Snapshot` | Take a snapshot first (RDS, EBS, etc.) |
| `UpdateReplacePolicy` | Same idea when an **update replaces** the resource |
| **Stack policy** | JSON that denies updates to certain resources |
| **Termination protection** | Stack cannot be deleted until you turn it off |

Set both `DeletionPolicy` and `UpdateReplacePolicy` on databases, buckets with data, and KMS keys.

### Capabilities (IAM safety)

If a template creates IAM resources, you must acknowledge:

```bash
aws cloudformation deploy --template-file t.yaml --stack-name my-iam-stack \
  --capabilities CAPABILITY_IAM            # or CAPABILITY_NAMED_IAM for custom names
# CAPABILITY_AUTO_EXPAND is needed for macros and transforms such as AWS::Serverless
```

Error if missing: `InsufficientCapabilitiesException: Requires capabilities : [CAPABILITY_IAM]`.

### Drift detection

```bash
aws cloudformation detect-stack-drift --stack-name my-demo-stack --region us-east-1
aws cloudformation describe-stack-resource-drifts --stack-name my-demo-stack \
  --stack-resource-drift-status-filters MODIFIED DELETED --region us-east-1
```

Drift shows `IN_SYNC`, `MODIFIED`, `DELETED`, or `NOT_CHECKED` (some types unsupported). Fix by updating the template to match reality, or re-deploying to reset. Prevent drift with least-privilege (nobody edits prod by hand).

### Importing existing resources and generating templates

- **Resource import**: bring a manually created resource under stack management (`create-change-set --change-set-type IMPORT --resources-to-import ...`). It needs `DeletionPolicy` set, and the resource type must support import.
- **IaC generator** (Console: CloudFormation > IaC generator) scans your account's resources and generates a template you can adopt. Good for migrating click-built setups.
- **Stack refactoring** lets you move resources between stacks or rename logical IDs without replacing them (check current docs for supported operations and CLI).

### Reuse: nested stacks, modules, StackSets, and exports

| Tool | What | Use when |
|---|---|---|
| **Nested stack** (`AWS::CloudFormation::Stack`) | A child template as a resource | Split a template that is near the 500-resource limit; reuse a pattern. Parent updates children. |
| **Modules** (registry) | Reusable, versioned template pieces you register | Company-approved building blocks |
| **StackSets** | One template to many accounts and Regions | Baselines (CloudTrail, Config, IAM roles) across an Organization |
| **Macros / Transforms** | Template preprocessing (Lambda or built-in) | `AWS::Serverless-2016-10-31` for SAM; `AWS::LanguageExtensions` for loops |
| **Custom resources** | Lambda-backed `Custom::Thing` | Anything CloudFormation does not support yet |

StackSets: choose **service-managed permissions** with AWS Organizations (auto-deploys to new accounts) or **self-managed** with IAM roles. Use a controlled **maximum concurrent accounts** and **failure tolerance**.

### Custom resource sketch

```yaml
MyCustom:
  Type: Custom::SeedData
  Properties:
    ServiceToken: !GetAtt SeedFunction.Arn
    TableName: !Ref Table
```

The Lambda receives `RequestType` (`Create`, `Update`, `Delete`) and **must** send a response to the presigned S3 URL. If it does not, the stack hangs about an hour until timeout. Use the `cfn-response` helper or the `crhelper` library, and always respond even on errors.

### Hooks and guardrails

- **CloudFormation Hooks** run before provisioning to enforce rules (for example "buckets must be encrypted") and can fail the deployment. Can be written as Lambda or use **CloudFormation Guard** policy-as-code rules.
- **cfn-lint** (open source) lints templates in CI. **cfn-guard** validates rules.
- Combine with Service Control Policies ([016-permissions-boundaries-and-scps](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)).

### Scenario 1: a repeatable VPC for dev, test, prod

One `vpc.yaml` template with parameters `EnvName` and `VpcCidr`. Deploy three stacks: `net-dev`, `net-test`, `net-prod`. Prod uses `Conditions` to add a second NAT gateway. A pull request changes the template; CI runs `cfn-lint`, creates a change set, a human approves, and then it executes.

### Scenario 2: failed update, rollback stuck

Symptom: `UPDATE_ROLLBACK_FAILED`, reason `Resource of type 'AWS::EC2::Subnet' ... has dependent object`. Someone attached a resource by hand. Fix: remove the dependent object, then **Continue update rollback** (`aws cloudformation continue-update-rollback --stack-name ...`), optionally with `--resources-to-skip`.

### Scenario 3: deploy through a pipeline

CodeBuild or GitHub Actions ([086-github-actions-with-oidc](../../09-cicd/086-github-actions-with-oidc/README.md)) runs `aws cloudformation deploy --role-arn <deploy role>` so the stack uses a **service role** with only the permissions needed. Developers can deploy without having broad rights themselves.

### Monitoring and troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `AlreadyExistsException: my-bucket already exists` | Hard-coded physical name | Let CloudFormation name it, or include `${AWS::AccountId}` / stack name |
| `ROLLBACK_COMPLETE` on create | A resource failed | Read **Events** (first `CREATE_FAILED` row), fix, delete the stack, redeploy |
| `Template format error: Unresolved resource dependencies` | `!Ref` to nonexistent name | Check logical IDs |
| `Circular dependency` | A refs B and B refs A | Break the loop (separate resource such as a Security Group Rule) |
| `Resource limit exceeded (500)` | Template too big | Nested stacks or split by lifecycle |
| `Template may not exceed 51200 bytes` | Passing body directly | Upload to S3 (up to 1 MB) via `--s3-bucket` or `package` |
| `DELETE_FAILED` for S3 | Bucket not empty | Empty it first (or use a custom resource to empty on delete) |
| `Export ... cannot be deleted as it is in use` | Another stack imports it | Remove the import first |
| Stack stuck in `IN_PROGRESS` for long | Custom resource never responded, or wait condition | Wait for timeout or fix the Lambda |
| `Access denied` | Your or the service role lacks permission | Add the missing action named in the event reason |

Also: **EventBridge** emits stack status change events and you can set **notification ARNs** to an SNS topic ([076-sns](../../07-serverless-event-driven/076-sns/README.md)). CloudTrail records API calls. Use **rollback triggers** (CloudWatch alarms) so an update auto-reverts if an alarm fires during deploy.

### Pricing model

- **No charge** for using CloudFormation with AWS resource types. You pay for the resources.
- **Handler operations** on third-party/registry resource types are billed per handler operation beyond a free allowance (check the CloudFormation pricing page).
- Some features (e.g. extensions, Hooks) may also be billed; verify.

## 🔴 Level 3 - Architect: designing with it

### Stack design: split by lifecycle and blast radius

| Principle | Guidance |
|---|---|
| **Split by lifecycle** | Things that change together live together. Network (rarely changes), data stores (stateful, protect), app (changes daily) are separate stacks. |
| **Split by ownership** | Platform team owns network/security stacks; app teams own theirs. |
| **Keep stateful apart** | Do not put databases in the same stack as code that you redeploy hourly. |
| **Mind limits** | 500 resources, 200 parameters/outputs; nested stacks can include more but one operation is capped at 2,500 resources. |
| **Small blast radius** | A failed update affects one stack only. |
| **Cross-stack coupling** | Prefer SSM parameters or explicit parameters over exports for flexibility. |

### Tooling choices

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Plain CloudFormation YAML | Native, no extra tooling, same-day service support, free, StackSets and Hooks | Verbose, limited logic, no real loops (use `Fn::ForEach`) | Small/medium stacks, strict AWS-native policy, baselines |
| [CDK](../080-cdk/README.md) | Real languages, high-level constructs, synthesizes to CloudFormation | Extra toolchain; generated templates; bootstrap needed | App teams, complex logic |
| [Terraform](../081-terraform-on-aws/README.md) | Multi-cloud, large ecosystem, plan output | State management, separate tool, not AWS-managed | Multi-cloud/platform teams |
| SAM ([082](../082-sam-and-other-iac-options/README.md)) | Short syntax for serverless, local testing | Serverless focus | Lambda/API apps |
| Pulumi / Crossplane | General languages / Kubernetes-native | Another platform to learn | Specific org needs |
| Console clicking | Fast to learn | Not repeatable, not reviewable | Exploration only |

### Reliability, HA and SLA

- CloudFormation is a regional control-plane service. It manages deployments; **your running workloads do not depend on it** being up.
- **Safe deployments:** use change sets, `UpdatePolicy` for Auto Scaling rolling updates, rollback triggers on alarms, and test stacks in a non-prod account first.
- **Multi-Region:** deploy the same template per Region via StackSets or a pipeline. Parameterize Region-specific values with `Mappings` or SSM.
- **DR:** keep templates in Git (source of truth) so an environment can be rebuilt; data must be restored from backups ([051-aws-backup](../../05-storage-and-databases/051-aws-backup/README.md)). Rebuild is only as good as the last tested drill.
- **Deletion protection:** termination protection + `DeletionPolicy`/`UpdateReplacePolicy` on stateful resources.

### Security and IAM

- Use a **CloudFormation service role** (`--role-arn`) so users with deploy rights do not need direct permission for every resource. Scope it by stack and use permission boundaries.
- **Separate roles**: one to create change sets (readers/reviewers), one to execute (pipeline).
- **IAM capability acknowledgments** (`CAPABILITY_IAM`) are a review gate: treat them as a prompt to inspect the policies.
- **Secrets:** dynamic references, never plain parameters.
- **Guardrails:** Hooks/Guard, SCPs, and AWS Config rules ([093-aws-config](../../10-observability/093-aws-config/README.md)) to catch drift and non-compliance.
- **StackSets with Organizations:** the management/delegated administrator account gets powerful reach; protect it heavily.
- Audit with CloudTrail ([092-cloudtrail](../../10-observability/092-cloudtrail/README.md)).
- Templates themselves can leak data (account IDs, internal names). Review before publishing.

### Cost levers

- CloudFormation is free; **stacks make cleanup reliable**, so ephemeral environments (per pull request) are cheap if you delete them.
- Tag everything with `Tags` at the stack level (propagates to supported resources) for cost allocation ([104-cost-explorer-and-cur](../../12-cost-management/104-cost-explorer-and-cur/README.md)).
- Use `Conditions` to deploy a smaller dev footprint (one NAT instead of three).
- Schedule teardown of dev stacks.
- Watch third-party handler charges for large numbers of registry resources.

### Quotas and limits (verified on the docs; adjustable where noted)

| Item | Limit |
|---|---|
| Resources per template | 500 |
| Parameters / Outputs / Mappings per template | 200 each |
| Template body in request | 51,200 bytes |
| Template body from S3 | 1 MB |
| Parameter value | 4,096 bytes |
| Stack name | 128 characters |
| Stacks per account (per Region) | 300,000 (adjustable) |
| Dynamic references per template | 60 |
| Nested stack operation | 2,500 resources per create/update/delete operation |
| StackSets per administrator account | 1,000 |
| Stack instances per stack set | 100,000 |
| Custom resource response size | 4,096 bytes |
| Hooks per account per Region | 100 |

### When NOT to use CloudFormation

- You need **multi-cloud** with one tool and one workflow: Terraform/OpenTofu.
- You need **complex logic** (loops, conditionals over data): CDK or Terraform are friendlier.
- Resource type **not supported yet**: use a custom resource or a different tool for that piece (check the coverage roadmap, since support is usually same-day for new services but not always).
- You want a **fast inner loop** for Lambda: SAM or CDK hotswap.
- Ad-hoc experiments: the Console or CLI is quicker (then use the IaC generator later).

### Equivalents

| AWS | GCP | Azure |
|---|---|---|
| CloudFormation | Deployment Manager (being retired; Infrastructure Manager and Terraform are the path) | ARM templates / Bicep |
| CDK | (no direct; Terraform CDK, Pulumi) | Bicep / Pulumi |
| StackSets | Terraform + org policy; Infrastructure Manager | Azure Blueprints (retired) / Deployment Stacks |
| Drift detection | Terraform plan | what-if / Deployment Stacks |

### Anti-patterns

- **One giant stack** for everything (slow, risky, near limits).
- **Hard-coded physical names** (block replacements and re-deploys).
- **Databases in the same stack as app code** with no `DeletionPolicy`/`UpdateReplacePolicy`.
- **Executing updates without reading the change set** (surprise replacement).
- **Manual edits in the Console** to stack-managed resources (drift).
- **Secrets in parameters or templates.**
- **Heavy use of exports** across many stacks (deadly embrace: you cannot change anything).
- **Custom resources that never respond** on failure.
- **Admin-level deploy roles for everyone.**
- **No linting or tests in CI.**

## 🌍 Real-world example

**Story:** "FinLedger" has 40 AWS accounts. Auditors want every account to have CloudTrail, AWS Config and a standard "break-glass" IAM role, always, even for new accounts.

Before: an engineer clicked through each new account. Three accounts were missed; one had no logging for 5 months.

After:

```mermaid
flowchart TD
    G["Git: baseline.yaml"] --> PIPE["Pipeline: cfn-lint, change set review"]
    PIPE --> SS["StackSet (service-managed, Organizations)"]
    SS --> A1["Account 1: CloudTrail, Config, role"]
    SS --> A2["Account 2"]
    SS --> AN["Account N (new accounts auto-deployed)"]
    A1 -.drift check weekly.-> RPT["Report to security team"]
```

Reasoning and numbers:
- One 180-line template, about 14 resources, well below the 500 limit.
- Service-managed StackSet with automatic deployment: new accounts get the baseline within minutes of creation.
- Max concurrent accounts 10, failure tolerance 2, so a bad change stops early, not in all 40 accounts.
- Weekly drift detection finds an engineer who disabled a Config recorder; it is flagged within 7 days.
- CloudFormation cost: $0. The resources cost money (CloudTrail data events, Config rules) that the team budgeted separately.
- Onboarding a new account went from about 2 hours of clicking to about 10 minutes unattended.

## 🧹 Clean up

```bash
# if the bucket has objects, empty it first:
aws s3 rm s3://my-demo-dev-123456789012-us-east-1 --recursive --region us-east-1

aws cloudformation delete-stack --stack-name my-demo-stack --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name my-demo-stack --region us-east-1
aws cloudformation list-stacks --stack-status-filter DELETE_FAILED --region us-east-1
```

Deleting the stack removes every resource it created (subject to `DeletionPolicy`). If a stack has termination protection on, turn it off first (`aws cloudformation update-termination-protection --no-enable-termination-protection --stack-name ...`).

## ⚠️ Common mistakes

- Hard-coding resource names so the second deploy fails.
- Not reading change sets for `Replacement: True`.
- Forgetting `CAPABILITY_IAM` / `CAPABILITY_NAMED_IAM` / `CAPABILITY_AUTO_EXPAND`.
- Putting secrets in `Parameters` without dynamic references.
- No `DeletionPolicy`/`UpdateReplacePolicy` on databases and buckets.
- Editing resources by hand, then being surprised by drift or failed rollback.
- Forgetting that a `ROLLBACK_COMPLETE` stack must be deleted before reuse.
- Circular dependencies from mutual security group references.
- Not responding from a custom resource Lambda.
- Putting everything in one stack and hitting limits.
- Assuming CloudFormation will notice manual changes on its own.

## ✅ Check yourself

1. What is the difference between a template and a stack?
2. What is a change set and why use it?
3. A stack create failed and shows `ROLLBACK_COMPLETE`. What do you do?
4. (Architect) How would you structure stacks for a three-tier app with a database that must never be accidentally deleted?
5. (Architect) How do you enforce a baseline in 100 accounts, including accounts created next year?

<details><summary>Answers</summary>

1. A template is the description (file). A stack is the live set of resources created from it. One template can create many stacks.
2. A preview of what an update will add, modify, replace or remove. Use it to catch replacements and destructive changes before executing.
3. Read the Events tab for the first `CREATE_FAILED` reason, fix the template or permissions, delete the failed stack (it cannot be updated), and deploy again.
4. Separate stacks by lifecycle: network, data, app. Put the database in its own stack with `DeletionPolicy: Snapshot` and `UpdateReplacePolicy: Snapshot`, termination protection, a stack policy, and a restricted deploy role. App stack references the database through SSM parameters or exports.
5. A service-managed StackSet targeted at the Organization or OUs with automatic deployment enabled. Add Hooks/SCPs for guardrails and drift detection for monitoring.
</details>

## 🎤 Interview questions

<details><summary>1. What is infrastructure as code and why use CloudFormation?</summary>
Describing infrastructure in versioned files so environments are repeatable, reviewable and deletable. CloudFormation is AWS-native, free, supports rollback, change sets, drift detection and StackSets.
</details>

<details><summary>2. Explain how CloudFormation handles updates.</summary>
It diffs the new template against the stored one, and per property performs an in-place update, an update with interruption, or a replacement. A change set shows this. Failures roll back to the previous state.
</details>

<details><summary>3. What is drift and how do you handle it?</summary>
Real resources differing from the template because of out-of-band changes. Detect with drift detection, then either update the template or redeploy to correct. Prevent with restricted permissions.
</details>

<details><summary>4. How do you share values between stacks?</summary>
Exports and `Fn::ImportValue` (tight coupling, cannot change while imported), SSM Parameter Store (looser), nested stacks (parent-child), or parameters passed by a pipeline.
</details>

<details><summary>5. CloudFormation vs Terraform?</summary>
CloudFormation is AWS-native with managed state and same-day support for new AWS features; Terraform is multi-cloud with a plan step and a huge provider ecosystem but you manage state and the tool.
</details>

<details><summary>6. What are StackSets?</summary>
A way to deploy one template to many accounts and Regions, with service-managed permissions through AWS Organizations, concurrency and failure tolerance controls.
</details>

## 📚 Official docs

- [What is AWS CloudFormation?](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [CloudFormation quotas](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-limits.html)
- [Template reference (resource types)](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/template-reference.html)
- [CloudFormation pricing](https://aws.amazon.com/cloudformation/pricing/)

## 🔗 Related topics

- Previous: [078-event-driven-architectures](../../07-serverless-event-driven/078-event-driven-architectures/README.md)
- Next: [080-cdk](../080-cdk/README.md)
- Related: [081-terraform-on-aws](../081-terraform-on-aws/README.md), [082-sam-and-other-iac-options](../082-sam-and-other-iac-options/README.md), [093-aws-config](../../10-observability/093-aws-config/README.md), [086-github-actions-with-oidc](../../09-cicd/086-github-actions-with-oidc/README.md)
