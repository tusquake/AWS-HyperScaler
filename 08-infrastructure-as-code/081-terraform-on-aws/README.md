# 081. Terraform on AWS

> Terraform (and its open-source fork OpenTofu) is a cloud-neutral infrastructure-as-code tool: you write HCL files describing resources, run plan to preview and apply to build them, and it tracks them in a state file.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~75 min | **Cost to practice:** The tool is free. The lab creates one S3 bucket and (optionally) one small state bucket: pennies. Destroy at the end.

## 🧠 In plain English (real-world analogy)

Think of a **shopping list reconciled against your pantry**.

- You write a **wish list** of what the pantry should contain: "2 bags of rice, 1 jar of honey".
- Before shopping, an assistant **looks in the pantry** (the real world), **checks the notebook** where it records what it bought last time (the **state file**), and compares both with your list.
- It then shows you a **plan**: "I will buy 1 bag of rice; I will throw away the old jar."
- You say **yes** (apply), and it shops. Then it updates the notebook.
- Lose the notebook and the assistant forgets what it owns: it might buy duplicates or be unable to clean up. Two assistants using the notebook at the same time cause a mess, so one writes at a time (**state locking**).

| Analogy | Terraform term |
|---|---|
| Wish list | Configuration (`.tf` files in HCL) |
| Pantry | Real AWS resources |
| Notebook | State file |
| Assistant who knows each shop's rules | Provider (`hashicorp/aws`) |
| Showing the shopping plan | `terraform plan` |
| Shopping | `terraform apply` |
| Only one assistant writes at a time | State locking |
| Reusable recipes | Modules |

**Where the analogy breaks:** pantry items do not change by themselves; AWS resources can be changed by other people or services (drift). `plan` detects that by **refreshing** state against reality.

## 🤔 Why does this exist?

- **One tool for many clouds and services.** The same workflow can manage AWS, GitHub, Datadog, Kubernetes and Cloudflare.
- **Preview before change.** `plan` shows exactly what will be created, changed or destroyed.
- **Readable language.** HCL (HashiCorp Configuration Language) is designed for infrastructure, easier than JSON and less limited than YAML.
- **Huge ecosystem.** Thousands of providers and community modules.
- **State and drift awareness.** The state file maps your code to real resource IDs.
- **Repeatability and review.** Code in Git, plan in the pull request, apply from a pipeline.

## ⚡ In one minute

- Workflow: **write** `.tf` files, `terraform init` (download providers), `terraform plan`, `terraform apply`, later `terraform destroy`.
- **Providers** talk to APIs. The **AWS provider** (`hashicorp/aws`, currently major version 6) knows every AWS service.
- **State** records what Terraform manages. It can contain **secrets in plain text**, so store it remotely, encrypted, with locking.
- Remote state on AWS: an **S3 backend**. Recent Terraform supports **S3 native locking** (`use_lockfile = true`) so you no longer need a DynamoDB table (DynamoDB locking is deprecated).
- **Modules** are reusable bundles. **Variables** are inputs, **outputs** are results, **data sources** read existing things.
- **OpenTofu** is a Linux Foundation fork with a compatible workflow (`tofu` command), created after HashiCorp moved Terraform to the BSL license. Most of this module applies to both. Check licence and support needs for your company.
- **Terraform is not AWS-managed**: you run it (laptop, CI, HCP Terraform or similar) and you own state.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| HCL | The language of `.tf` files. |
| Provider | Plugin that manages one platform (AWS, GitHub...). |
| Resource | One thing to manage: `resource "aws_s3_bucket" "logs" { ... }`. |
| Data source | Read-only lookup of an existing thing. |
| Variable | Input to a configuration or module. |
| Output | A value exposed after apply. |
| Local | A named expression inside a configuration. |
| State | File mapping your resources to real IDs and attributes. |
| Backend | Where state is stored (`local`, `s3`...). |
| Lock | Mechanism preventing two runs writing state at once. |
| Plan | A preview of changes (can be saved to a file). |
| Apply | Executes the changes. |
| Module | A folder of `.tf` files used as a reusable unit. |
| Workspace | Multiple states for one configuration (use carefully). |
| Drift | Reality differs from state or code. |
| `terraform import` / `import` block | Bring an existing resource under management. |
| Registry | Public catalog of providers and modules. |
| `count` / `for_each` | Create many copies of a resource. |
| `lifecycle` | Rules such as `prevent_destroy`, `create_before_destroy`, `ignore_changes`. |
| Default tags | Tags the AWS provider adds to every resource it creates. |
| OIDC | Federated login so CI gets short-lived AWS credentials with no stored keys. |

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

1. **`terraform init`** reads your `required_providers` and downloads plugins (the AWS provider binary) into `.terraform/`, and sets up the backend. It writes `.terraform.lock.hcl` pinning exact provider versions and checksums.
2. **`terraform plan`**:
   - Reads your `.tf` files and builds a **dependency graph** (a reference like `aws_s3_bucket.logs.id` creates an edge).
   - **Refreshes**: asks AWS for the current attributes of each resource in state.
   - **Compares** desired (code) against current (state + refresh) and computes **create / update in place / replace / destroy** actions.
3. **`terraform apply`** shows the plan, asks for approval, then walks the graph (in parallel, default 10 at a time), calling the AWS APIs through the provider. After each resource it **writes state**.
4. **`terraform destroy`** reverses the graph and deletes everything in state.

Why designed this way: the state file makes diffing fast and lets Terraform know which real resource belongs to which block of code. The cost is that state is critical data you must protect and share safely.

```mermaid
flowchart LR
    TF["main.tf + variables"] --> CORE["Terraform core: graph + plan"]
    ST["State (S3 bucket)"] <--> CORE
    CORE --> PRV["AWS provider plugin"]
    PRV --> API["AWS APIs"]
    API --> RES["Real resources"]
    LOCK["Lock (S3 lockfile)"] -.protects.-> ST
```

### A first configuration

Files in a folder `tf-demo/`:

`main.tf`

```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"           # default example Region
  default_tags {
    tags = { Project = "tf-demo", ManagedBy = "terraform" }
  }
}

data "aws_caller_identity" "me" {}

resource "aws_s3_bucket" "demo" {
  bucket = "my-tf-demo-${data.aws_caller_identity.me.account_id}"
}

resource "aws_s3_bucket_versioning" "demo" {
  bucket = aws_s3_bucket.demo.id
  versioning_configuration { status = "Enabled" }
}

output "bucket_arn" {
  value = aws_s3_bucket.demo.arn
}
```

Notes:

- Newer AWS provider versions split S3 settings into separate resources (`aws_s3_bucket_versioning`, `aws_s3_bucket_server_side_encryption_configuration`, ...). Check the registry docs for the current resource names.
- S3 blocks public access and disables ACLs by default for new buckets, so you do not need to set ACLs.
- `~> 6.0` means "6.x but not 7.0".

### First hands-on lab (cost: about $0)

Install Terraform (or OpenTofu) and the AWS CLI. Use a **sandbox** profile ([017-identity-center-sso](../../02-iam-and-identity/017-identity-center-sso/README.md)), Region **us-east-1**.

```bash
terraform version
aws sts get-caller-identity                  # confirm you are in the sandbox account
cd tf-demo
terraform init
terraform fmt                                # format code
terraform validate                           # syntax check
terraform plan -out=tfplan
terraform apply tfplan
terraform output bucket_arn
```

✅ **You should see:** `init` ends with `Terraform has been successfully initialized!`. `plan` prints `Plan: 2 to add, 0 to change, 0 to destroy.` with `+ resource "aws_s3_bucket" "demo"` lines. After apply: `Apply complete! Resources: 2 added, 0 changed, 0 destroyed.` and the bucket ARN. A file `terraform.tfstate` appears locally (for this first lab only).

**What just happened?** Terraform asked AWS for your account ID (data source), then built the bucket and its versioning config, and recorded both in `terraform.tfstate`. Run `terraform plan` again: `No changes. Your infrastructure matches the configuration.` That is the idempotent plan loop. Now change `status = "Suspended"` and plan again to see an in-place update.

**Never commit** `terraform.tfstate` or `.terraform/` to Git. Add them to `.gitignore`.

## 🟡 Level 2 - Practitioner: using it for real

### Core language pieces

```hcl
variable "env" {
  type    = string
  default = "dev"
  validation {
    condition     = contains(["dev", "prod"], var.env)
    error_message = "env must be dev or prod."
  }
}

locals {
  name_prefix = "shop-${var.env}"
}

resource "aws_sqs_queue" "jobs" {
  for_each = toset(["email", "billing"])
  name     = "${local.name_prefix}-${each.key}"
}

output "queue_urls" {
  value = { for k, q in aws_sqs_queue.jobs : k => q.url }
}
```

| Feature | Use |
|---|---|
| `variable` | Inputs (type, default, validation, `sensitive = true`) |
| `locals` | Reusable expressions |
| `data` | Look up AMIs, VPCs, caller identity, policy documents |
| `count` | N copies by number (index-based, can shift on removal) |
| `for_each` | Copies by key (**preferred**, stable addresses) |
| `dynamic` blocks | Generate repeated nested blocks |
| `depends_on` | Explicit ordering when no reference exists |
| `lifecycle` | `prevent_destroy`, `create_before_destroy`, `ignore_changes`, `replace_triggered_by` |
| `moved` block | Rename or move a resource in code without destroying it |
| `import` block | Declarative import of an existing resource |
| `check` blocks / `precondition` / `postcondition` | Assertions |

### Remote state on S3 (the standard AWS setup)

Create the bucket first (by hand, with a tiny separate config, or CLI), then point your configuration at it.

```bash
aws s3api create-bucket --bucket my-tf-state-123456789012 --region us-east-1
aws s3api put-bucket-versioning --bucket my-tf-state-123456789012 \
  --versioning-configuration Status=Enabled
aws s3api put-bucket-encryption --bucket my-tf-state-123456789012 \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"aws:kms"}}]}'
```

```hcl
terraform {
  backend "s3" {
    bucket       = "my-tf-state-123456789012"
    key          = "shop/dev/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true        # S3 native locking (Terraform 1.10+); no DynamoDB table needed
  }
}
```

Then `terraform init -migrate-state` moves your local state to S3.

| Setting | Why |
|---|---|
| **Versioning on the bucket** | Roll back a corrupted state |
| **Encryption (`encrypt`, KMS key)** | State contains secrets |
| **Locking (`use_lockfile`)** | Stops two runs writing together. Writes `<key>.tflock` |
| **Block public access** | Always (default for new buckets) |
| **Separate state per environment and component** | Small blast radius (`shop/dev/network`, `shop/dev/app`) |
| **Tight IAM** | Only the pipeline and a few humans can read state |

The Terraform docs state that **DynamoDB-based locking is deprecated** and will be removed in a future minor version. Older guides still show `dynamodb_table`, so expect to see it in existing code. For migration you can set both for a time.

IAM needs for the backend (per the docs): `s3:ListBucket` on the bucket; `s3:GetObject` and `s3:PutObject` on the state key; with `use_lockfile`, also `GetObject`, `PutObject`, `DeleteObject` on the `.tflock` object; if you use a KMS key, `kms:Encrypt`, `kms:Decrypt`, `kms:GenerateDataKey`.

### Reading other state and passing data between configurations

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"
  config = { bucket = "my-tf-state-123456789012", key = "shop/dev/network/terraform.tfstate", region = "us-east-1" }
}
# use: data.terraform_remote_state.network.outputs.private_subnet_ids
```

This couples configurations to each other's output names and gives read access to the whole state. Many teams prefer publishing values in **SSM Parameter Store** and reading them with `data "aws_ssm_parameter"`.

### Modules

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"      # popular community module
  version = "~> 6.0"                              # always pin; check the registry for the current major
  name    = "shop-dev"
  cidr    = "10.10.0.0/16"
  azs     = ["us-east-1a", "us-east-1b"]
  private_subnets = ["10.10.1.0/24", "10.10.2.0/24"]
  public_subnets  = ["10.10.101.0/24", "10.10.102.0/24"]
  enable_nat_gateway = true
  single_nat_gateway = true          # cheaper in dev
}
```

Module guidance: pin versions, read the module's resources before trusting it (supply chain), keep your own thin wrapper modules for company standards, and avoid deep nesting.

### Authenticating to AWS

| Method | Use |
|---|---|
| **IAM Identity Center profile** (`aws sso login`, `AWS_PROFILE=...`) | **People** on laptops. No long-term keys. |
| **Environment variables / profile** | Local with temporary credentials |
| **OIDC federation from CI** (GitHub Actions, GitLab) | **Pipelines**: assume a role with a short-lived token ([086-github-actions-with-oidc](../../09-cicd/086-github-actions-with-oidc/README.md)) |
| **Instance/ECS role** | Runners inside AWS |
| **Static access keys** | Avoid (see [018-access-keys-and-best-practices](../../02-iam-and-identity/018-access-keys-and-best-practices/README.md)) |

Provider block with an assumed role:

```hcl
provider "aws" {
  region = "us-east-1"
  assume_role { role_arn = "arn:aws:iam::123456789012:role/terraform-deployer" }
}
```

### Multiple Regions and accounts

- Classic way: **provider aliases**.

```hcl
provider "aws" {
  alias  = "eu"
  region = "eu-west-1"
}
resource "aws_s3_bucket" "eu" {
  provider = aws.eu
  bucket   = "my-tf-demo-eu-123456789012"
}
```

- **AWS provider v6** adds multi-region support from one provider configuration: many resources accept a per-resource `region` argument, so you do not need an alias for each Region (global services like IAM, CloudFront and Route 53 are unaffected). Upgrading from v5 involves breaking changes: pin versions, read the upgrade guide, run `terraform plan -refresh-only` then apply it first, and test in a sandbox.
- For multi-account, use one provider alias per account with `assume_role`, or (better) separate configurations per account run by a pipeline.

### Import and drift

```hcl
import {
  to = aws_s3_bucket.legacy
  id = "my-existing-bucket-123"
}
resource "aws_s3_bucket" "legacy" {
  bucket = "my-existing-bucket-123"
}
```

`terraform plan -generate-config-out=generated.tf` can draft the resource block for an import (experimental feature; review the output). To detect drift, run `terraform plan` on a schedule (or `-refresh-only`) from CI and alert on non-empty plans.

### Safe changes and CI

A healthy pipeline:

1. Pull request: `terraform fmt -check`, `validate`, a linter (**tflint**), a security scanner (**checkov** or **trivy**), then `terraform plan` saved and posted as a comment.
2. Review the plan, especially `-/+` (replace) and `destroy` lines.
3. Merge: pipeline runs `terraform apply` of the **exact saved plan** with a gated approval for production.
4. Use a **separate role** for plan (read-only) and for apply.

Tools: HCP Terraform / Terraform Enterprise (run and state as a service with policies), Atlantis (self-hosted pull-request automation), GitHub Actions, GitLab CI, Spacelift, env0, Scalr.

### Scenario 1: refactor without downtime

You renamed `aws_instance.web` to `aws_instance.app` in code. The plan shows destroy and create. Fix with a `moved` block:

```hcl
moved {
  from = aws_instance.web
  to   = aws_instance.app
}
```

Plan now shows no change except the address move.

### Scenario 2: someone changed a security group by hand

`terraform plan` shows `~ ingress` changes you did not make: drift. Decide: apply to restore the code's version, or update the code to accept it. Remove the permission to edit by hand.

### Scenario 3: state locked

Error: `Error acquiring the state lock ... Lock Info: ID ..., Who ..., Created ...`. A run is in progress or crashed. Confirm nobody is running it, then `terraform force-unlock <LOCK_ID>`. For S3 native locking the lock is the `.tflock` object. Never force-unlock a running apply.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Error: No valid credential sources found` | No AWS credentials | Log in (`aws sso login`), set `AWS_PROFILE` |
| `BucketAlreadyExists` | Names are global | Add account ID or random suffix |
| `AccessDenied` on `PutObject` to state | Backend IAM missing | Grant the S3/KMS actions listed above |
| `Error: Failed to load state` / `Unsupported state file format` | Version mismatch | Use same Terraform version; pin `required_version` |
| `Provider produced inconsistent result after apply` | Provider bug or eventual consistency | Re-run; upgrade provider; file an issue |
| Plan wants to replace a database | A force-new argument changed | Read the `# forces replacement` marker; use `lifecycle.prevent_destroy` |
| `Cycle:` error | Circular references | Break the loop (separate rule resources) |
| Slow plans | Many resources, large state | Split states; `-refresh=false` for quick checks (not for apply) |
| `count` index shift destroys items | List order changed | Use `for_each` with stable keys |
| Secrets in state | Resources store secrets in state | Encrypt state, restrict access, use `manage_master_user_password` or Secrets Manager integrations |

### Pricing model

- **Terraform CLI / OpenTofu CLI:** free to use (HashiCorp's license is the BSL; OpenTofu is MPL-2.0 open source). Check licence terms if you build commercial products on top.
- **AWS charges** only for the resources created and the state bucket (tiny).
- **HCP Terraform** and similar platforms charge by managed resources or seats; there is a free tier. Check their pricing pages.
- Hidden cost: engineering time for state, pipelines, module upkeep.

## 🔴 Level 3 - Architect: designing with it

### Repository and state design

| Approach | Pros | Cons | Choose when |
|---|---|---|---|
| **Directory per environment + shared modules** (`envs/dev`, `envs/prod`, `modules/*`) | Clear, explicit, independent states and roles | Some duplication | **Default recommendation** |
| **Workspaces** | Less code duplication | Easy to apply to the wrong env; shared backend/credentials | Short-lived copies (feature environments) |
| **One state per whole company** | Simple | Slow, huge blast radius, lock contention | Never |
| **Layered states** (foundation, network, data, app) | Small blast radius, different change speeds and owners | Cross-state data passing | Production platforms |
| **Terragrunt or wrappers** | DRY config, dependency orchestration | Another tool | Many similar stacks/accounts |

Principles: split by **lifecycle, owner and blast radius**. Keep state files small (hundreds, not tens of thousands, of resources). Pin everything (Terraform, providers, modules). Treat the **state bucket and the deploy role as crown jewels**.

### Terraform vs the other IaC options

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Terraform / OpenTofu | Multi-cloud and SaaS, `plan`, large ecosystem, many engineers know it | You own state and pipelines, new AWS features can lag a bit in the provider (Cloud Control based `awscc` provider helps), HCL logic limits | Multi-cloud or platform teams, mixed estates |
| [CloudFormation](../079-cloudformation/README.md) | AWS-managed state, rollback, StackSets, same-day service support | AWS only, verbose | AWS-only baselines and org-wide guardrails |
| [CDK](../080-cdk/README.md) | Real languages, AWS-native engine | Toolchain, AWS only | Developer-owned AWS apps |
| [SAM](../082-sam-and-other-iac-options/README.md) | Short serverless syntax | Serverless only | Lambda apps |
| Pulumi | Real languages, multi-cloud | Another platform | Teams that prefer code and multi-cloud |
| Console / CLI scripts | Fast | Not repeatable | Exploration |

A common mix: **CloudFormation StackSets for the account baseline**, **Terraform for platform and workloads**, **SAM/CDK for serverless apps**. Avoid managing the same resource with two tools.

### Reliability, HA and SLA

- Terraform is not in the runtime path: your workloads stay up if Terraform or the pipeline is down. It matters for **change and recovery**.
- **State is the single point of failure for change**: enable bucket **versioning**, consider **cross-Region replication** of the state bucket ([048-s3-replication-and-performance](../../05-storage-and-databases/048-s3-replication-and-performance/README.md)), and test restoring a previous state version (`aws s3api list-object-versions`, copy back the good version).
- **DR:** keep code in Git and state backups; you must still restore data from backups ([051-aws-backup](../../05-storage-and-databases/051-aws-backup/README.md)). Run periodic "rebuild in an empty account" drills.
- **Break-glass:** have a documented way to apply with elevated credentials if the pipeline is down.
- **Safe rollout:** apply lower environments first, use `prevent_destroy` on critical resources, `create_before_destroy` for replace-sensitive ones, and small, frequent changes.

### Security and IAM

- **Least privilege deploy roles:** separate roles per environment and per layer. A single admin role for all states is a big risk. Use permission boundaries and SCPs ([016-permissions-boundaries-and-scps](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)).
- **State contains secrets** (database passwords, keys, generated tokens). Encrypt with KMS, restrict read access, log access with CloudTrail data events if needed, block public access.
- **Keep secrets out of code:** use Secrets Manager or SSM; prefer services that manage their own secrets (RDS `manage_master_user_password`). Mark variables and outputs `sensitive = true` (this hides CLI output but does **not** hide values in state).
- **CI auth:** OIDC role assumption, short sessions, trust policy restricted to repo and branch.
- **Policy as code:** OPA/Conftest, Sentinel (HCP Terraform), checkov, tflint rulesets; run on the **plan JSON** (`terraform show -json tfplan`).
- **Supply chain:** pin provider and module versions, commit `.terraform.lock.hcl`, review third-party modules, use a private registry/mirror if needed.
- **Protect the plan file:** it can contain secrets.

### Cost levers

- Terraform makes **cost review possible in the PR**: tools like Infracost estimate the plan's monthly cost (third-party).
- Use variables to shrink dev (one NAT gateway, smaller instances, fewer AZs).
- **Auto-destroy** ephemeral environments (`terraform destroy` on a schedule or PR close).
- Use `default_tags` for cost allocation ([104-cost-explorer-and-cur](../../12-cost-management/104-cost-explorer-and-cur/README.md)).
- Prune unused state, modules and runners; self-host runners cheaply (spot) where appropriate.

### Quotas and limits

| Item | Note |
|---|---|
| AWS API rate limits | Large applies may hit throttling; lower `-parallelism`, use provider retries |
| Parallelism | Default 10 concurrent operations |
| State size | No hard limit, but slow above tens of thousands of resources; split states |
| Provider-specific limits | Inherited from AWS service quotas (VPCs per Region, etc.) |
| S3 state object | S3 max object size is huge; practical limit is plan time |
| IAM role session duration | OIDC/assumed roles default to 1 hour; long applies may need longer sessions |
| Resource names | Global uniqueness for S3 buckets |

### When NOT to use Terraform

- **AWS-only, serverless-heavy teams** that already use SAM or CDK happily and have no multi-cloud need.
- You need **AWS-managed state and automatic rollback** and do not want to run a pipeline: CloudFormation.
- **Org-wide baseline for every new account** automatically: use StackSets / Control Tower customizations rather than building the same with Terraform plus a bootstrap dance.
- **Highly dynamic, imperative logic** (compute things from APIs at length): general-purpose language IaC (CDK/Pulumi).
- Tiny, short-lived experiments.
- You cannot accept the **licence terms** of Terraform and will not run OpenTofu.

### Equivalents

| AWS-native | GCP | Azure |
|---|---|---|
| CloudFormation / CDK | Infrastructure Manager (Terraform-based) / Deployment Manager (being retired) | Bicep / ARM |
| Terraform runs everywhere | Terraform is the main IaC on GCP | Terraform widely used |

### Anti-patterns

- **Local state** or state in Git.
- **No locking**, so two applies corrupt state.
- **One giant state** for everything.
- **Hand-editing the state file** (use `terraform state mv/rm` and `moved`/`import` blocks).
- **Unpinned provider and module versions** (surprise upgrades).
- **`count` for lists that change** (index shifts delete resources).
- **Using `-target` as a habit** (leaves state inconsistent).
- **`terraform apply -auto-approve` locally** on production.
- **Secrets in `.tfvars` committed to Git.**
- **Workspaces as the only prod/dev separation** with the same credentials.
- **Two tools managing the same resource.**
- **Over-clever modules** with dozens of toggles nobody understands.
- **Ignoring plan output** that says "forces replacement".

## 🌍 Real-world example

**Story:** "GreenGrid", a company with 6 AWS accounts and also Datadog and GitHub, wanted one workflow for all. They started with one `main.tf` and local state. A teammate's laptop crash lost the state and nobody could safely change the VPC for a week.

Redesign:

```mermaid
flowchart TD
    GH["GitHub PR"] --> CI["CI: fmt, validate, tflint, checkov, plan (read-only OIDC role)"]
    CI -->|"plan comment"| REV["Human review"]
    REV -->|merge| APPLY["CI: apply saved plan (deploy OIDC role)"]
    APPLY --> S1["State: net/dev"]
    APPLY --> S2["State: net/prod"]
    APPLY --> S3["State: app/prod"]
    S1 & S2 & S3 --> B["S3 state bucket: versioned, KMS, lockfile, CRR"]
```

Reasoning and numbers:
- 3 layers x 2 environments = 6 small states (each under 150 resources), so plans take about 20 to 40 seconds instead of 10 minutes.
- S3 bucket with versioning, KMS and `use_lockfile`: no DynamoDB table to maintain. A bad apply was undone by restoring the previous state version in 5 minutes.
- Separate plan (read-only) and apply roles, assumed with GitHub OIDC; no long-term keys.
- `terraform plan` runs nightly; two drift incidents in the first month (manual security group edits) were caught and removed. Console write access was then limited.
- Cost: Terraform CLI free; state bucket about a dollar a month; CI minutes a few dollars. Most "cost" is people time, repaid by never again losing state.

## 🧹 Clean up

```bash
cd tf-demo
terraform destroy              # review the plan, type yes
# if you created the state bucket for the lab, empty all versions and delete it:
aws s3api list-object-versions --bucket my-tf-state-123456789012 --region us-east-1 --query 'Versions[].[Key,VersionId]' --output text
# delete each version, then:
aws s3api delete-bucket --bucket my-tf-state-123456789012 --region us-east-1
```

Delete the local `.terraform/` folder and any `tfplan` files. If you used a `.tflock` file or a DynamoDB table in an older setup, delete those too.

## ⚠️ Common mistakes

- Keeping state locally or committing it to Git.
- Not enabling locking and versioning on the state bucket.
- Not pinning provider and Terraform versions; surprise upgrades (provider v6 had breaking changes from v5).
- Using `count` where `for_each` is safer.
- Ignoring `forces replacement` in plans.
- Putting secrets in code or `.tfvars` in Git; forgetting that state stores secrets in plain text.
- One state for everything.
- Using workspaces for prod separation with the same credentials.
- Using `terraform apply` without a saved plan in CI (the plan can differ from what was reviewed).
- Hard-coding AWS access keys in the provider block.
- Editing resources in the Console after Terraform manages them.
- `terraform force-unlock` on a running apply.

## ✅ Check yourself

1. What is the state file and why does it matter?
2. What are the steps `init`, `plan`, `apply` each doing?
3. How do you stop two people from applying at once with the S3 backend?
4. (Architect) Design state and account layout for dev, test and prod in three accounts with a network team and an app team.
5. (Architect) The state bucket was corrupted by a bad apply. What is your recovery plan, and what should have been in place?

<details><summary>Answers</summary>

1. It maps your code's resources to real resource IDs and attributes. Terraform uses it to compute changes. Losing it means Terraform cannot manage or safely delete the resources.
2. `init` downloads providers and configures the backend. `plan` refreshes state and computes the differences. `apply` executes the changes and updates state.
3. State locking: `use_lockfile = true` makes the S3 backend create a `.tflock` object so only one run can hold the lock (needs Terraform 1.10+). The old DynamoDB lock table is deprecated.
4. One account per environment with its own state bucket (or a central state account with strict per-environment prefixes and roles). Layered states: `network/<env>` owned by the network team, `app/<env>` by the app team. Separate deploy roles per layer and env via OIDC, shared modules versioned in a registry, SSM parameters for passing values between layers, PR plans and gated prod applies.
5. Restore the previous good object version from the versioned bucket, run `plan` to see drift, fix and re-apply. Should have been in place: versioning, KMS encryption, locking, cross-Region replication, restricted access, small states and a tested restore runbook.
</details>

## 🎤 Interview questions

<details><summary>1. Why Terraform over CloudFormation?</summary>
Multi-cloud and SaaS providers with one workflow, an explicit `plan`, a big module ecosystem. Trade-offs: you own state, pipelines and upgrades, while CloudFormation is AWS-managed with native rollback and StackSets.
</details>

<details><summary>2. How do you manage Terraform state on AWS?</summary>
S3 backend with versioning, encryption (KMS), block public access, native lockfile locking (`use_lockfile`), separate states per environment and layer, tight IAM, and replication for DR.
</details>

<details><summary>3. How do you authenticate Terraform in CI to AWS?</summary>
OIDC federation: the CI job exchanges its signed token for a short-lived role session, with a trust policy limited to the repo and branch. No stored access keys.
</details>

<details><summary>4. What is drift and how do you handle it?</summary>
Real infrastructure differing from code or state. Detect with scheduled `plan` or `-refresh-only`, then choose to restore via apply or adopt via code change. Prevent with restricted console permissions.
</details>

<details><summary>5. Terraform vs OpenTofu?</summary>
OpenTofu is an open-source fork (Linux Foundation) created after Terraform's license changed to BSL. Workflows are largely compatible; features diverge over time, so check the version and licence you need.
</details>

<details><summary>6. How do you rename a resource without destroying it?</summary>
Use a `moved` block (or `terraform state mv`) so the state address changes without replacing the real resource.
</details>

## 📚 Official docs

- [Terraform S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [Terraform AWS provider 6.0 announcement](https://www.hashicorp.com/blog/terraform-aws-provider-6-0-now-generally-available)
- [Terraform AWS provider documentation (Registry)](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [OpenTofu S3 backend](https://opentofu.org/docs/language/settings/backends/s3/)

## 🔗 Related topics

- Previous: [080-cdk](../080-cdk/README.md)
- Next: [082-sam-and-other-iac-options](../082-sam-and-other-iac-options/README.md)
- Related: [079-cloudformation](../079-cloudformation/README.md), [086-github-actions-with-oidc](../../09-cicd/086-github-actions-with-oidc/README.md), [018-access-keys-and-best-practices](../../02-iam-and-identity/018-access-keys-and-best-practices/README.md), [044-s3](../../05-storage-and-databases/044-s3/README.md)
