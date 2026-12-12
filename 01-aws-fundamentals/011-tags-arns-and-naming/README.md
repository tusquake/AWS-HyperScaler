# 011. Tags, ARNs and Naming

> ARNs are the unique address of every AWS resource, tags are sticky labels you attach to them, and naming rules keep both tidy. You use all three daily for permissions, cost reports and automation.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** Free (one empty S3 bucket and tags cost nothing; delete at the end)

---

## 🧠 In plain English (real-world analogy)

Picture a **huge warehouse of boxes**. Every box has two things.

1. A **full postal address** that is unique in the world and tells you the country, city, building and shelf. That is the **ARN**.
2. **Colored sticky notes** you add yourself: "Owner: Maya", "Project: shop", "Fragile". That is a **tag**.

And you follow a **labeling convention** so everyone writes notes the same way. That is **naming**.

| Warehouse analogy | AWS term |
|---|---|
| Full postal address | **ARN** (Amazon Resource Name) |
| Country / region part of the address | **Partition** (`aws`) and **Region** (`us-east-1`) |
| Building number | **Account ID** (12 digits) |
| Shelf and box number | **Resource type and name** |
| Sticky note with a label and a value | **Tag** (key and value) |
| The house rule "always write notes in lowercase" | **Tag and naming convention** |
| Auditor who checks every box has an Owner note | **Tag policy / AWS Config rule** |

> 💡 **Where the analogy breaks:** stickers on a real box do not change who may open it. In AWS, tags can **grant or deny permissions** (ABAC) and can **split the bill**. That makes them powerful and also something an attacker or a careless colleague can abuse. Also, a few resources have **no account or Region in their ARN** (for example S3 buckets).

---

## 🤔 Why does this exist?

- **Names are not unique, addresses must be.** Two accounts can both have a role named `admin`. The ARN says which one you mean.
- **Policies need to point at exact things.** An IAM policy says `Resource: arn:aws:s3:::my-bucket-123/*`. Without ARNs you could not say "only this bucket".
- **The bill is one big lump.** Tags let you ask "how much did the shop project cost?"
- **Automation needs a filter.** "Stop every server tagged `schedule=office-hours` at 8 pm."
- **Thousands of resources get messy.** Naming and tagging rules make humans and scripts able to find, own and clean things.

---

## ⚡ In one minute

- **ARN** format: `arn:partition:service:region:account-id:resource`. Example: `arn:aws:iam::123456789012:role/app-role`.
- Some ARNs leave parts empty (IAM has no Region; S3 buckets have neither Region nor account).
- A **tag** is a case-sensitive **key/value** pair. Up to **50 user tags** per resource. Key up to 128 characters, value up to 256 (value may be empty).
- Tags starting with **`aws:`** are reserved for AWS and do not count against the limit.
- To use a tag in **cost reports** you must **activate it as a cost allocation tag** in Billing. It then takes time to appear.
- Tags can drive **access control** (ABAC) using condition keys like `aws:ResourceTag/...` and `aws:PrincipalTag/...`.
- Pick a **convention early** (lowercase, hyphens, a company prefix) and enforce it with **tag policies** or rules.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **ARN** | Unique ID of an AWS resource, a string with six colon-separated parts |
| **Partition** | The "AWS world": `aws` (standard), `aws-cn` (China), `aws-us-gov` (GovCloud) |
| **Service namespace** | The short service name in the ARN: `s3`, `ec2`, `iam`, `lambda` |
| **Account ID** | Your 12-digit account number |
| **Resource ID / name** | The thing's own name or ID, such as `i-0abc...` or `my-bucket-123` |
| **Tag** | A key/value label on a resource |
| **User-defined tag** | A tag you create |
| **AWS-generated tag** | Starts with `aws:` (for example `aws:cloudformation:stack-name`), read-only |
| **Cost allocation tag** | A tag activated in Billing so it shows up in Cost Explorer and the cost reports |
| **Tag policy** | An AWS Organizations policy that defines allowed tag keys and values |
| **ABAC** | Attribute-based access control: permissions that depend on tags |
| **Tag Editor / Resource Groups Tagging API** | Tools to search and edit tags across services and Regions |
| **Resource group** | A saved set of resources found by tag (or CloudFormation stack) |
| **Wildcard** | `*` matches any characters in an ARN pattern inside policies |

---

## 🟢 Level 1 - Beginner: the basics

### Reading an ARN

General pattern (from the AWS docs):

```text
arn:partition:service:region:account-id:resource-id
arn:partition:service:region:account-id:resource-type/resource-id
arn:partition:service:region:account-id:resource-type:resource-id
```

Real-looking examples (fake account):

| Resource | ARN | Notes |
|---|---|---|
| IAM role | `arn:aws:iam::123456789012:role/app-role` | IAM is global, so Region is empty |
| S3 bucket | `arn:aws:s3:::my-bucket-123` | No Region, no account |
| S3 object | `arn:aws:s3:::my-bucket-123/photos/cat.png` | Bucket ARN plus `/key` |
| EC2 instance | `arn:aws:ec2:us-east-1:123456789012:instance/i-0abcd1234ef567890` | |
| Lambda function | `arn:aws:lambda:us-east-1:123456789012:function:resize-image` | Note `:` before the name |
| SQS queue | `arn:aws:sqs:us-east-1:123456789012:orders-queue` | |
| AWS managed policy | `arn:aws:iam::aws:policy/ReadOnlyAccess` | The "account" part is the word `aws` |

```mermaid
flowchart LR
    A["arn"] --- B["aws<br/>partition"] --- C["ec2<br/>service"] --- D["us-east-1<br/>Region"] --- E["123456789012<br/>account"] --- F["instance/i-0abc...<br/>resource"]
```

### Which ARN do I need to find?

| Where | How to get it |
|---|---|
| Console | Open the resource, look for the **ARN** field (often with a copy button) |
| CLI | Most `describe-*` / `get-*` outputs include `Arn`, `RoleArn`, `FunctionArn` and so on |
| Build it yourself | Use the pattern above and the service's "Resources defined by..." docs |

### What is a tag?

A tag is a pair like `env = dev`. You can put many on one resource. Keys are **unique per resource**, each key holds **one** value, and everything is **case sensitive** (`Env` and `env` are two different keys).

Good first tags:

| Key | Example value | Why |
|---|---|---|
| `owner` | `maya@example.com` or a team name | Who to ask |
| `env` | `dev`, `staging`, `prod` | Separate environments |
| `project` | `shop` | Group cost and resources |
| `cost-center` | `cc-1042` | Finance reports |
| `expires` | `2027-01-31` | Cleanup automation |

> ⚠️ Do **not** put secrets or personal data in tags. Tags are visible to many services, including billing and anyone who can read the resource.

### First hands-on: build an ARN, create a bucket, add tags

**Cost:** free. Region: **us-east-1**. Replace `my-bucket-123` with a unique name (S3 bucket names are global; use your own suffix).

**Console steps**

1. Open **S3**, **Create bucket**. Name: `my-bucket-123-yourname`. Region: US East (N. Virginia). Leave **Block all public access** on.
2. In **Tags** (optional section on the create page), add `env = lab` and `owner = me`. Click **Create bucket**.
3. Open the bucket, then **Properties**. Scroll to **Tags**.

✅ You should see the two tags listed and the **Bucket ARN** `arn:aws:s3:::my-bucket-123-yourname` near the top of Properties.

**Same with the CLI**

```bash
export AWS_DEFAULT_REGION=us-east-1
BUCKET=my-bucket-123-yourname

# who am I? (shows the account and ARN of your identity)
aws sts get-caller-identity

# create the bucket (us-east-1 needs no location constraint)
aws s3api create-bucket --bucket "$BUCKET"

# add tags (this call REPLACES the full tag set)
aws s3api put-bucket-tagging --bucket "$BUCKET" \
    --tagging 'TagSet=[{Key=env,Value=lab},{Key=owner,Value=me}]'

# read them back
aws s3api get-bucket-tagging --bucket "$BUCKET"
```

✅ You should see:

```json
{
    "TagSet": [
        { "Key": "env", "Value": "lab" },
        { "Key": "owner", "Value": "me" }
    ]
}
```

`aws sts get-caller-identity` prints something like `"Arn": "arn:aws:iam::123456789012:user/lab-user"`. That is **your own ARN**.

**What just happened?**

- The bucket's **ARN** was built from the fixed pattern. You never "chose" it.
- Tags were stored **on the bucket** and can now be searched.
- The tagging call is **replace, not merge** for S3. If you call it again with one tag, the other disappears. Many services behave this way, others have add-only calls (like EC2 `create-tags`). Read the docs per service.

---

## 🟡 Level 2 - Practitioner: using it for real

### The tag rules

| Rule | Value |
|---|---|
| Max user tags per resource | 50 |
| Key length | 1 to 128 Unicode characters |
| Value length | 0 to 256 Unicode characters |
| Allowed characters | Generally letters, numbers, spaces, and `_ . : / = + - @` (**varies by service**) |
| Case | Case sensitive |
| Reserved prefix | `aws:` (you cannot create, edit or delete these) |
| Uniqueness | One value per key per resource |

Some resources do **not support tags** and some services restrict characters. Check each service's doc.

### Tagging on EC2 and others

```bash
# Add tags to existing resources (EC2). Adds or overwrites the keys you list
aws ec2 create-tags --resources i-0abcd1234ef567890 vol-0123456789abcdef0 \
    --tags Key=env,Value=dev Key=project,Value=shop

# Tag at launch (preferred: no untagged window)
aws ec2 run-instances --image-id ami-0abcdef1234567890 --instance-type t3.micro \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=env,Value=dev},{Key=owner,Value=maya}]'

# Remove a tag by key
aws ec2 delete-tags --resources i-0abcd1234ef567890 --tags Key=project

# Find instances by tag
aws ec2 describe-instances --filters "Name=tag:env,Values=dev" \
    --query 'Reservations[].Instances[].InstanceId'
```

(The AMI ID above is a placeholder. Do not run `run-instances` unless you intend to pay for an instance.)

### One tool for every service: the Resource Groups Tagging API

```bash
# All resources tagged env=lab in this Region, any service that supports it
aws resourcegroupstaggingapi get-resources \
    --tag-filters Key=env,Values=lab \
    --query 'ResourceTagMappingList[].ResourceARN'

# Which tag keys are in use? (great for finding "Env" vs "env")
aws resourcegroupstaggingapi get-tag-keys

# Add the same tags to several ARNs at once
aws resourcegroupstaggingapi tag-resources \
    --resource-arn-list arn:aws:s3:::my-bucket-123-yourname \
    --tags project=shop
```

It works per Region, so loop over Regions for a full inventory. In the console use **Resource Groups & Tag Editor**.

### Scenario 1: split the bill with cost allocation tags

Goal: see cost per `project`.

1. Tag resources with `project` (as above).
2. Open **Billing and Cost Management**, **Cost allocation tags**.
3. Find the key `project` (it appears after the tag is seen on a resource), select it, click **Activate**.
4. Wait. Activated tags apply to costs **from activation onward** (not retroactively, unless you use the backfill feature; check the docs) and may take up to about a day to show.
5. In **Cost Explorer**, choose **Group by: Tag, project**.

Tips:

- Untagged cost shows as a blank tag value. Aim to shrink this slice.
- Not all costs can be tagged (support fees, some data transfer, taxes). Use **accounts** and cost categories for those.
- In an organization, activate tags in the **management account**.
- AWS also offers **AWS-generated** cost allocation tags such as `aws:createdBy` for some services.

### Scenario 2: automation by tag

Stop office-hours instances at night (idea, using a scheduled Lambda or AWS-provided schedulers):

```bash
aws ec2 describe-instances \
    --filters "Name=tag:schedule,Values=office-hours" "Name=instance-state-name,Values=running" \
    --query 'Reservations[].Instances[].InstanceId' --output text
# feed the IDs to: aws ec2 stop-instances --instance-ids ...
```

Rule of thumb: **opt-in** tags (`schedule=office-hours`) are safer than opt-out tags. A resource missing the tag then stays untouched.

### Scenario 3: tag-based permissions (ABAC, simple version)

Give developers power only over resources owned by their team. The policy compares the **tag on the resource** to the **tag on the person's role**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageOwnTeamInstances",
      "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances", "ec2:RebootInstances"],
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringEquals": { "aws:ResourceTag/team": "${aws:PrincipalTag/team}" }
      }
    }
  ]
}
```

One policy now serves every team. Add a new team by tagging the new role `team=payments` and its servers `team=payments`.

Important companion rules:

- **Control who can change tags**, otherwise a user can re-tag a server and gain access to it (`ec2:CreateTags`, `ec2:DeleteTags`).
- **Require the tag on create** using `aws:RequestTag/team` and `aws:TagKeys` conditions.
- Support for tag-based permissions is **service specific**. Check "Actions, resources, and condition keys" for the service.

### Naming conventions that age well

A common, simple pattern: `<org>-<app>-<env>-<purpose>[-<suffix>]`

| Resource | Example |
|---|---|
| S3 bucket | `acme-shop-prod-assets-use1` (globally unique, 3-63 characters, lowercase letters, numbers, hyphens, no underscores) |
| IAM role | `shop-prod-api-task-role` (max 64 characters) |
| Lambda | `shop-prod-resize-image` |
| Security group | `shop-prod-alb-sg` |
| CloudFormation stack | `shop-prod-network` |
| EC2 `Name` tag | `shop-prod-api-01` (the **Name** tag is what the console shows as the name) |

Tips:

- Put **environment** and **Region short code** in names of global-namespace things (S3 buckets, IAM role names inside an account).
- Names are often **immutable**. Renaming means replace. Decide once.
- Do not embed sensitive info or personal names in resource names.
- Keep names short. Several services (IAM roles at 64, target groups at 32, load balancers at 32) have tight limits.
- For tags, a documented style is: all lowercase, hyphens, with a company prefix (for example `acme:cost-center`).

### Pricing model and monitoring

- **Tags and ARNs are free.** There is no charge for tagging, Tag Editor or the Tagging API.
- You may pay indirectly: AWS Config rules (per evaluation) and some Cost Explorer features beyond the console UI (API calls have a small per-request fee).
- **Monitor compliance:** Organizations **tag policies** reports, **AWS Config** managed rule `required-tags`, the Tag Editor, and Cost Explorer "No tag key" slices.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `InvalidTag` / "invalid characters" | Character not allowed by that service | Use letters, digits, `_ . : / = + - @` and spaces; check the service doc |
| Tag shows in console but not in Cost Explorer | Not activated as cost allocation tag, or too soon | Activate in Billing; wait up to ~24 hours |
| Cost report shows both `Env` and `env` | Case-sensitive keys | Standardize; use tag policies; re-tag |
| `TagLimitExceeded` / too many tags | 50 user tags max | Remove junk tags; combine data |
| Policy with `aws:ResourceTag` does not work | Service does not support it for that action | Read the service authorization reference |
| `AccessDenied` on `s3:PutBucketTagging` | Missing IAM permission | Add the tagging action to the policy |
| ARN in policy "does not match" | Wrong partition, Region or account; missing `/*` for objects | Compare to the real ARN; buckets and objects need two entries |

---

## 🔴 Level 3 - Architect: designing with it

### A tagging taxonomy that survives scale

Define tags in four groups, and keep the **mandatory set small** (4 to 6 keys). Add optional ones as needed.

| Group | Keys | Mandatory? | Used for |
|---|---|---|---|
| Ownership | `owner`, `team` | Yes | Who gets paged and billed |
| Financial | `cost-center`, `project` | Yes | Chargeback and showback |
| Technical | `env`, `app`, `version` | `env`, `app` yes | Filtering, automation |
| Governance | `data-classification`, `compliance`, `expires` | As needed | Security and cleanup |
| Automation | `schedule`, `backup-plan` | Opt-in | Start/stop, backup selection |

### Enforcement: from "please" to "impossible to skip"

```mermaid
flowchart TD
    A["Define taxonomy (keys and allowed values)"] --> B["Tag policy in Organizations (report mode first)"]
    B --> C["IaC applies tags by default (provider default_tags / stack tags)"]
    C --> D["SCP or IAM: deny create without required tag (aws:RequestTag, Null condition)"]
    D --> E["AWS Config required-tags rule + dashboard"]
    E --> F["Cost Explorer: shrink the No-tag slice"]
```

| Mechanism | What it does | Limit |
|---|---|---|
| **Tag policies** | Define valid keys, casing and allowed values; report non-compliance; can enforce on supported resource types | Enforces only when tagging via supported services and actions; does not require that a tag **exists** |
| **SCP / IAM deny with condition** | Deny create actions when `aws:RequestTag/owner` is missing (`"Null": {"aws:RequestTag/owner": "true"}`) | Only works for actions that support tag-on-create |
| **IaC defaults** | Terraform provider `default_tags`, CloudFormation stack tags and the `Tags` property, CDK `Tags.of(app)` | Not for resources created by hand |
| **AWS Config** | Detect missing tags, optionally auto-remediate | Detective, per-evaluation cost |
| **Service Catalog** | Tag every provisioned product through TagOptions | Only for products in the catalog |

Order of rollout: **report first, fix the backlog, then enforce.** Turning on a deny without a cleanup breaks pipelines.

### ABAC vs RBAC

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **RBAC** (one role per job, policy lists ARNs) | Easy to read and audit | Many roles and policy edits as teams grow; hits role and policy size limits | Few teams, stable resources |
| **ABAC** (tags decide) | A few policies scale to many teams; new projects need no policy changes | Tag hygiene becomes a security control; not all services support it; harder to debug | Many teams or projects, strong tag governance |
| **Hybrid** | Role per function, ABAC for scoping to project | Both skills needed | Most large organizations |

ABAC security notes:

- Treat tag keys used for access (`team`, `data-classification`) as **sensitive**. Restrict `TagResource` / `CreateTags` on them.
- Prefer **session tags and principal tags** from your identity provider so people's team comes from the directory, not self-edited.
- Beware **tag-based access on the principal too**: a user able to edit their own `team` tag can escalate.

### ARN design in policies

- **Be exact.** Use full ARNs where you can. Replace only the parts that must vary.
- **Wildcards** (`*`, `?`) work in the Resource element but not in the service or partition part in a way that you should rely on. Use `arn:aws:...` and consider `arn:${AWS::Partition}:...` in CloudFormation for China/GovCloud portability.
- **S3 needs two ARNs**: the bucket (`arn:aws:s3:::b`) for bucket actions and the objects (`arn:aws:s3:::b/*`) for object actions.
- **Cross-account**: ARNs with another account ID identify what you target. The resource owner's policy must also trust you.
- **Condition keys on ARNs**: `ArnLike`, `ArnEquals`, `aws:SourceArn` (confused deputy protection: ensure a service acts only for your resource).
- **IDs vs ARNs**: IAM principals have stable **unique IDs** (like `AROA...`). If you delete and recreate a role with the same name, its ARN is the same but the ID differs. Policies written with the old principal show the raw ID, an easy way to spot a stale reference.

### Naming and environment strategy

| Strategy | Pros | Cons | Choose when |
|---|---|---|---|
| Separate **accounts** per env (same names inside) | Clean; names identical across envs; strong isolation | More accounts | Default for production setups |
| Single account, env in name and tag | Simple | Name collisions risk, blast radius shared | Small projects |
| Include Region code in global names | Avoids S3 collisions; clear residency | Longer names | Multi-Region |
| Random suffix generated by IaC | No collisions | Harder for humans to read | Ephemeral or preview environments |

Remember **global namespaces**: S3 bucket names (all of AWS), and IAM account aliases. Other names are per account and Region.

### Cost levers and chargeback design

- **Showback** (report) first, **chargeback** (actually bill teams) later.
- Cost allocation needs **both** tagging and activating. Plan the activation list: you can activate many tags, but do not activate noisy ones.
- Prefer **account-per-team/environment** as the primary cost split; use tags for the finer cut. Accounts never go missing from the bill. Tags can be forgotten.
- Shared resources (EKS cluster, NAT, data transfer) need **allocation rules**: Cost Categories, split cost allocation data (for ECS/EKS) or tagging at namespace/pod level.
- Cost cleanup: tag `expires`, run a scheduled job that lists expired resources and notifies owners **before** deleting.

### Quotas and limits to remember

| Item | Limit |
|---|---|
| User tags per resource | 50 |
| Tag key / value | 128 / 256 characters |
| IAM role name / user name | 64 characters |
| S3 bucket name | 3-63 characters, globally unique |
| Tag policy size and number | Quotas apply (check the Organizations quotas page) |
| Tagging API throttling | Rate limits apply; page results with tokens |

### When NOT to rely on tags

- As the **only** security boundary for production data. Use accounts, SCPs and resource policies too.
- For **secrets** or personal data.
- For cost splitting of untaggable or shared spend. Use accounts and allocation rules.
- Where **eventual consistency** matters. Tag changes can take a short time to be visible in some APIs and policies.

### Equivalents

| Cloud | Labels | Unique ID |
|---|---|---|
| AWS | **Tags** (key/value, case sensitive) | **ARN** |
| Google Cloud | **Labels** (lowercase keys and values; separate **Tags** are for policy) | Resource name (`projects/.../instances/...`) |
| Azure | **Tags** (name/value) | **Resource ID** (`/subscriptions/.../resourceGroups/...`) |

Notice AWS treats tags as both labels and, via conditions, access control inputs.

### Anti-patterns

- Ten different spellings of the same key (`Owner`, `owner`, `OWNER`, `Owner `).
- Tag keys that embed values (`env-prod = true`).
- Mandatory tags with free-text values that nobody validates.
- Using the **Name** tag as an identifier in code.
- Hard-coding the account ID and Region inside ARNs in code. Build ARNs from `sts get-caller-identity`, SDK context or IaC pseudo parameters.
- Allowing everyone to edit tags that drive access or automation.

---

## 🌍 Real-world example

**Story:** A company with 14 teams has a $62,000 monthly AWS bill and nobody can say who owns $19,000 of it. They introduce tagging.

```mermaid
flowchart LR
    S["Week 1: taxonomy (owner, team, cost-center, env, app)"] --> R["Week 2: tag policy in report mode + Config required-tags"]
    R --> F["Weeks 3-5: backfill with Tag Editor and IaC default_tags"]
    F --> E["Week 6: SCP denies create without owner/cost-center on EC2, RDS, EBS"]
    E --> C["Week 7: activate cost allocation tags, Cost Explorer by team"]
```

**Reasoning and numbers**

| Step | Decision | Result |
|---|---|---|
| Keep 5 mandatory keys | More keys meant more skipped tags | Compliance reached 92% in 5 weeks |
| Report before enforce | Avoided breaking 40 pipelines | Only 6 pipelines needed fixes before the SCP |
| IaC `default_tags` | Fixed new resources without effort | 80% of coverage came from this alone |
| Chargeback at account level plus tags | Shared EKS costs allocated by namespace tag | Untagged cost fell from $19,000 to about $3,500 |
| Cleanup via `expires` tag | Weekly report to owners | Found about $2,100 per month of forgotten dev resources |

---

## 🧹 Clean up

```bash
BUCKET=my-bucket-123-yourname
aws s3api delete-bucket-tagging --bucket "$BUCKET"   # optional: remove tags
aws s3api delete-bucket --bucket "$BUCKET"           # the bucket must be empty
```

If you launched an EC2 instance in the optional step, terminate it from the console (**Instance state, Terminate**) or with `aws ec2 terminate-instances --instance-ids i-0abcd1234ef567890`. Verify nothing remains:

```bash
aws resourcegroupstaggingapi get-resources --tag-filters Key=env,Values=lab
```

---

## ⚠️ Common mistakes

| Mistake | Fix |
|---|---|
| Thinking tags are free-form without limits | Obey 50 tags, 128/256 characters, allowed characters |
| Not activating cost allocation tags | Activate in Billing and wait |
| Inconsistent case in keys | Pick lowercase; enforce with tag policies |
| Using `put-bucket-tagging` to "add one tag" | It replaces all tags: read, merge, write |
| Writing `arn:aws:s3:::bucket` only and wondering why object access fails | Add `arn:aws:s3:::bucket/*` |
| Putting sensitive data in tags or names | Never; tags are widely visible |
| Using tags for access without protecting tag edits | Restrict tagging permissions on those keys |
| Hard-coding partition as `aws` in reusable templates | Use `${AWS::Partition}` for portability |
| Expecting tags to appear instantly in billing | Plan for up to about a day |

---

## ✅ Check yourself

**Beginner**

1. Name the six parts of an ARN in order.
2. What is the difference between a tag key and a tag value?
3. Why does the S3 bucket ARN have no Region or account ID?

**Architect**

4. You want teams to manage only their own EC2 instances using one shared policy. What do you design, and what risk must you control?
5. Finance cannot see cost per project even though everything is tagged `project`. What are two likely causes?

<details>
<summary>Answers</summary>

1. `arn`, partition, service, Region, account ID, resource.
2. The key is the label name (`env`), the value is its setting (`dev`). Keys are unique per resource.
3. Bucket names are globally unique across AWS, so the name alone identifies the bucket. Those two fields are left empty.
4. ABAC: allow EC2 actions when `aws:ResourceTag/team` equals `${aws:PrincipalTag/team}`. Control who can create or change `team` tags (on resources and on principals), and require the tag on create.
5. The `project` tag was never activated as a cost allocation tag in Billing, or it was activated recently and data is not visible yet (also possible: inconsistent key spelling, or the cost cannot be tagged).
</details>

---

## 🎤 Interview questions

<details>
<summary>1. What is an ARN and why does AWS need it?</summary>

An Amazon Resource Name uniquely identifies a resource across all AWS. IAM policies, resource policies, event rules and APIs use ARNs to say exactly which resource they mean. Format: `arn:partition:service:region:account-id:resource`.
</details>

<details>
<summary>2. How do tags help with cost management?</summary>

You tag resources with keys like `project` and `cost-center`, activate those as cost allocation tags in Billing, then group Cost Explorer or reports by tag. Untagged spend appears as a separate slice to be reduced.
</details>

<details>
<summary>3. What is ABAC and what are its risks?</summary>

Attribute-based access control makes permissions depend on tags of the principal and the resource. It scales well with few policies. The risk is tag tampering: anyone who can edit the controlling tags can grant themselves access, so restrict tag permissions and source principal tags from the identity provider.
</details>

<details>
<summary>3b. How would you enforce mandatory tags?</summary>

Define a taxonomy, use tag policies (report first), apply defaults in IaC, add an SCP or IAM condition that denies create actions lacking required `aws:RequestTag` keys, and monitor with AWS Config and Cost Explorer.
</details>

<details>
<summary>4. Which tags can you not edit?</summary>

Tags with the reserved `aws:` prefix. They are created by AWS services such as CloudFormation and do not count toward the 50-tag limit.
</details>

<details>
<summary>5. How do you find all resources with a given tag across services?</summary>

Use Tag Editor in the console or `aws resourcegroupstaggingapi get-resources --tag-filters Key=...,Values=...`, repeated per Region. Not every resource type is supported.
</details>

---

## 📚 Official docs

- [Best practices for tagging AWS resources](https://docs.aws.amazon.com/tag-editor/latest/userguide/best-practices-and-strats.html)
- [Tag policies (Organizations)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_tag-policies.html) (linked from the tagging best practices page)
- [IAM and AWS STS quotas](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html)

---

## 🔗 Related topics

- Previous: [010 Service quotas and limits](../010-service-quotas-and-limits/README.md)
- Next: [012 IAM fundamentals](../../02-iam-and-identity/012-iam-fundamentals/README.md)
- [007 Accounts and organizations](../007-accounts-and-organizations/README.md)
- [008 Billing and cost basics](../008-billing-and-cost-basics/README.md)
- [015 Policies and JSON](../../02-iam-and-identity/015-policies-and-json/README.md)
- [020 Access Analyzer and least privilege](../../02-iam-and-identity/020-access-analyzer-and-least-privilege/README.md)
