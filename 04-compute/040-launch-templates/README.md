# 040. Launch Templates

> A launch template saves all the settings for starting an EC2 instance (AMI, type, network, disks, role, user data) as a versioned, reusable recipe used by you and by Auto Scaling.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~45 min | **Cost to practice:** Free to create templates; roughly $0.01 if you launch one tiny instance for a few minutes

## 🧠 In plain English (real-world analogy)

Think of a **standing order form at a bakery**.

- Instead of explaining your cake every time ("vanilla, two layers, blue icing, deliver at 9"), you fill in a form once. Next time you just say "the usual".
- When your needs change, you create **version 2** of the form. Old versions stay on file.
- One form can be **marked as the default**.
- Some boxes can be left blank, and you fill them in on the day ("write the name on the cake").
- If one branch of the bakery chain uses the form, they all get the same cake.

| Analogy | AWS term |
|---|---|
| The standing order form | Launch template |
| Version 1, version 2 | Template versions |
| The default form version | Default version |
| "Use the latest version" | `$Latest` |
| Blank boxes filled on the day | Overrides at launch time |
| The bakery chain branches | Auto Scaling group, EC2 Fleet, Spot Fleet, direct `run-instances` |

**Where the analogy breaks:** changing a template does **not** change instances already running. Only new instances use the new version. To update old ones you must replace them (for example with an instance refresh).

## 🤔 Why does this exist?

- Launching an instance has dozens of settings. Typing or clicking them each time is slow and error-prone.
- Auto Scaling needs a recipe to start identical servers with no human in the loop.
- Teams want one approved definition of "a web server": AMI, size, security group, IAM role, IMDSv2, tags.
- You need history: "what changed between yesterday's fleet and today's?"
- Older **launch configurations** could not be versioned, and could not use many newer features (like mixed instance types, Spot with multiple pools, newer instance families). AWS stopped letting new accounts create launch configurations in 2024 and recommends templates for everything.

## ⚡ In one minute

- A **launch template** stores launch parameters: AMI, instance type, key pair, security groups, subnet (optional), block devices, IAM instance profile, user data, tags, metadata options, and more.
- Templates are **versioned**. Versions are **immutable** (you cannot edit one; you create a new version).
- One version is the **default**. You can also reference `$Latest` or `$Default`, or a specific number.
- Every parameter is **optional**. You can leave some out and provide them when you launch.
- Used by **Auto Scaling groups**, EC2 Fleet, Spot Fleet, `run-instances` and the console.
- Launch templates **replace launch configurations** (older, deprecated, no new accounts).
- Creating templates is **free**.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Launch template | A saved, versioned set of instance launch settings. |
| Version | A numbered, unchangeable snapshot of the settings. |
| Default version | The version used when you do not name one. |
| `$Latest` / `$Default` | Special names: highest version number / the default version. |
| Launch configuration | The old Auto Scaling-only recipe. Deprecated. |
| Instance profile | The wrapper for an IAM role attached to the instance. |
| Block device mapping | Which volumes to attach, their size and type. |
| Network interface specification | Detailed networking (for example public IP, extra ENIs). |
| Instance requirements (ABIS) | "Attribute-based instance type selection": describe vCPU/RAM ranges instead of listing types. |
| Override | A value given at launch time that beats the template's value. |
| Mixed instances policy | An Auto Scaling setting mixing types and purchase options. |
| Tag specification | Tags applied to the instance, volumes, ENIs at launch. |
| Metadata options | IMDS settings such as `HttpTokens=required`. |
| Source template | Template you copy parameters from when creating a new one. |

## 🟢 Level 1 - Beginner: the basics

### What is stored in a template

```text
 Launch template: web-server-lt
 ┌───────────────────────────────────────────────┐
 │ Version 1 (default)                           │
 │   AMI                ami-0123456789abcdef0    │
 │   Instance type      t3.micro                 │
 │   Security groups    sg-0123456789abcdef0     │
 │   IAM profile        my-ssm-profile           │
 │   Metadata           IMDSv2 required          │
 │   Storage            8 GiB gp3, encrypted     │
 │   User data          install and start nginx  │
 │   Tags               Env=dev, App=web         │
 ├───────────────────────────────────────────────┤
 │ Version 2                                     │
 │   Same as v1, but instance type m7g.large     │
 └───────────────────────────────────────────────┘
```

Only the fields you set are saved. **Not stored**: things that belong to one instance only (the instance id, its IP). If you leave out the subnet, the one you pick at launch is used (Auto Scaling takes it from the group).

### How it is used

```mermaid
flowchart LR
    LT[Launch template web-server-lt version 2] --> RI[run-instances]
    LT --> ASG[Auto Scaling group]
    LT --> FL[EC2 Fleet or Spot Fleet]
    ASG --> I1[Instance]
    ASG --> I2[Instance]
```

Under the hood a template is just data stored in the EC2 service. When something launches "from" it, the EC2 API reads the chosen version, merges any overrides, checks IAM permissions and quotas (the caller needs rights for each resource in the template, such as `iam:PassRole` for the instance profile), then launches normally.

### Immutable versions

You cannot edit a version. To change anything you make a **new version** (the console: **Actions** then **Modify template (create new version)**). Why immutable? Because an Auto Scaling group may be launching from version 3 at this very second. Changing it in place would be an unreviewed deployment. New versions give you a safe history and an easy rollback (point back to the old version).

### Version references

| You write | Meaning | Use when |
|---|---|---|
| `Version: 3` | Exactly version 3 | Production: pin and promote deliberately |
| `$Default` | Whichever version is the default | You control rollout by changing the default |
| `$Latest` | The highest numbered version | Dev and test, fast iteration |

### Hands-on lab (about 10 minutes)

**Region: `us-east-1`.** **Cost:** creating a template is free. Launching one `t3.micro` for a few minutes costs a fraction of a cent. We use the role from [039](../039-ssm-session-manager/README.md) (any instance profile works; or skip the profile).

#### Console steps

1. **EC2** then **Launch Templates** then **Create launch template**.
2. Name `web-server-lt`. Description `Simple web server v1`.
3. **AMI:** **Amazon Linux 2023** from Quick Start. **Instance type:** `t3.micro`.
4. **Key pair:** Don't include. **Security groups:** pick an existing group with no inbound rules (or create one).
5. **Storage:** 8 GiB `gp3`, **Encrypted: Yes**.
6. **Resource tags:** `Name=web-lt-instance`, `Env=dev`.
7. **Advanced details:** **IAM instance profile** = `my-ssm-role`; **Metadata version** = **V2 only (token required)**; paste into **User data**:

```bash
#!/bin/bash
dnf install -y nginx
systemctl enable --now nginx
```

8. Click **Create launch template**.
9. Select it then **Actions** then **Launch instance from template**. Check it shows the settings pre-filled; pick a subnet; **Launch**.

#### CLI steps

Write the template data to a file called `lt-data.json` (user data must be base64 encoded; this sample leaves it out to stay simple):

```json
{
  "ImageId": "resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64",
  "InstanceType": "t3.micro",
  "SecurityGroupIds": ["sg-0123456789abcdef0"],
  "IamInstanceProfile": { "Name": "my-ssm-role" },
  "MetadataOptions": { "HttpTokens": "required", "HttpPutResponseHopLimit": 1 },
  "BlockDeviceMappings": [
    { "DeviceName": "/dev/xvda",
      "Ebs": { "VolumeSize": 8, "VolumeType": "gp3", "Encrypted": true, "DeleteOnTermination": true } }
  ],
  "TagSpecifications": [
    { "ResourceType": "instance", "Tags": [ { "Key": "Env", "Value": "dev" } ] }
  ]
}
```

```bash
aws ec2 create-launch-template \
  --launch-template-name web-server-lt \
  --version-description "v1 baseline" \
  --launch-template-data file://lt-data.json

aws ec2 run-instances \
  --launch-template LaunchTemplateName=web-server-lt,Version='$Latest' \
  --subnet-id subnet-0abc1234def567890
```

Create **version 2** with a different size, based on version 1:

```bash
aws ec2 create-launch-template-version \
  --launch-template-name web-server-lt \
  --source-version 1 \
  --version-description "bigger" \
  --launch-template-data '{"InstanceType":"t3.small"}'

aws ec2 describe-launch-template-versions \
  --launch-template-name web-server-lt \
  --query 'LaunchTemplateVersions[].[VersionNumber,DefaultVersion,LaunchTemplateData.InstanceType]' \
  --output table
```

✅ **You should see:**

- `create-launch-template` returns a `LaunchTemplateId` like `lt-0123456789abcdef0` and `LatestVersionNumber: 1`.
- The instance appears with tags `Env=dev` and an encrypted 8 GiB root volume.
- After step two, the table lists version 1 (default, `t3.micro`) and version 2 (not default, `t3.small`).

**What just happened?**

1. You stored settings in EC2. Nothing was launched when creating it.
2. `run-instances` read the template, applied the subnet you gave, and started a server.
3. Version 2 copied version 1 and changed one field. The default stayed at version 1, so `$Default` still launches the `t3.micro`; `$Latest` would launch the `t3.small`.

To change the default:

```bash
aws ec2 modify-launch-template --launch-template-name web-server-lt --default-version 2
```

## 🟡 Level 2 - Practitioner: using it for real

### Useful fields to put in a template

| Field | Why |
|---|---|
| `ImageId` (or `resolve:ssm:` path) | The base image; SSM parameter for easy promotion |
| `InstanceType` or `InstanceRequirements` | A fixed type or "any type with 4 vCPU and 8-16 GiB" |
| `IamInstanceProfile` | Role the server uses |
| `SecurityGroupIds` | Firewall; use group ids (not names) in a VPC |
| `MetadataOptions` | IMDSv2 required |
| `BlockDeviceMappings` | gp3, encrypted, size, DeleteOnTermination |
| `UserData` (base64) | First-boot script |
| `TagSpecifications` | Tag instances and volumes at creation (cost allocation) |
| `Monitoring` | Detailed (1 minute) monitoring |
| `NetworkInterfaces` | Public IP choice, IPv6, multiple ENIs (cannot combine with `SecurityGroupIds` at top level) |
| `InstanceMarketOptions` | Spot options for direct launches |
| `CreditSpecification` | T-family unlimited or standard |
| `Placement` / `CpuOptions` / `CapacityReservationSpecification` | Tenancy, core counts, target a reservation |
| `PrivateDnsNameOptions` | Hostname type and DNS record options |

Notes and gotchas:

- If you specify `NetworkInterfaces`, then security groups and subnet must be set **inside** that block, not at the top level, or the launch fails with a conflict message (for example "Network interfaces and an instance-level security groups may not be specified on the same request").
- Do not set a subnet in the template if an Auto Scaling group will supply subnets (it spreads across AZs for you).
- User data must be **base64** in the API (the console encodes for you).

### User data in templates

```bash
base64 -w0 userdata.sh      # Linux
# macOS: base64 -i userdata.sh
```

Then put the output in `"UserData": "<base64>"`. Keep the script small and fetch details at runtime. See [036](../036-amis-and-user-data/README.md).

### Version strategy for real teams

```mermaid
flowchart LR
    A[Change in Git: new AMI id or setting] --> B[Pipeline creates new template version]
    B --> C[Test fleet uses Latest]
    C --> D{Tests pass?}
    D -- yes --> E[Set default version or update ASG to version N]
    D -- no --> F[Fix and create version N plus 1]
    E --> G[Instance refresh replaces old instances]
```

Practices:

- **Tag the version description** with a build id or Git commit.
- Keep production on a **specific version number or `$Default`**, not `$Latest`, so an accidental new version cannot roll out.
- Keep a few old versions for rollback; delete very old ones (`delete-launch-template-versions`). There is a limit of 10,000 versions per template (see quotas).

### Instance requirements (attribute-based selection)

Instead of listing 15 instance types, describe what you need:

```json
{
  "InstanceRequirements": {
    "VCpuCount": { "Min": 2, "Max": 4 },
    "MemoryMiB": { "Min": 4096, "Max": 16384 },
    "CpuManufacturers": ["intel", "amd"],
    "BurstablePerformance": "excluded"
  }
}
```

EC2 picks matching types, and picks newer types automatically as they appear. This is very useful for Spot and mixed fleets ([035](../035-instance-types-and-purchasing-options/README.md)). You cannot set `InstanceType` and `InstanceRequirements` together.

### Launching with overrides

Override a template value at launch without a new version:

```bash
aws ec2 run-instances \
  --launch-template LaunchTemplateId=lt-0123456789abcdef0,Version=2 \
  --instance-type t3.medium \
  --subnet-id subnet-0abc1234def567890 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Owner,Value=alice}]'
```

Command-line values take precedence over the template. (Note: tag specifications for the same resource type from the command line replace, not merge with, the template's. Test to confirm the tags you expect.)

### Using templates with Auto Scaling

An Auto Scaling group points to a template **and version**:

```bash
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name web-asg \
  --launch-template LaunchTemplateId=lt-0123456789abcdef0,Version='$Default' \
  --min-size 2 --max-size 6 --desired-capacity 2 \
  --vpc-zone-identifier "subnet-0abc1234def567890,subnet-0def4567abc123890"
```

Details and rollouts are in [041-auto-scaling-groups](../041-auto-scaling-groups/README.md).

### Mini scenario 1: roll out a new AMI

1. Pipeline builds a patched AMI `ami-0aaaabbbbccccdddd`.
2. Create version 4: `aws ec2 create-launch-template-version --launch-template-id lt-0123456789abcdef0 --source-version 3 --launch-template-data '{"ImageId":"ami-0aaaabbbbccccdddd"}'`.
3. Point the Auto Scaling group to version 4 (or set default to 4).
4. Start an **instance refresh** so old instances are replaced gradually.
5. Rollback = set version 3 again, refresh again.

### Mini scenario 2: enforce IMDSv2 and encrypted disks

Put `MetadataOptions.HttpTokens=required` and `Encrypted: true` in the template. Then add an IAM or SCP condition that denies `ec2:RunInstances` unless `ec2:MetadataHttpTokens` equals `required`. Teams cannot bypass the standard by launching by hand.

```json
{
  "Effect": "Deny",
  "Action": "ec2:RunInstances",
  "Resource": "arn:aws:ec2:*:*:instance/*",
  "Condition": { "StringNotEquals": { "ec2:MetadataHttpTokens": "required" } }
}
```

### Mini scenario 3: let a team launch only from approved templates

Use a policy that allows `ec2:RunInstances` only when the request references a launch template with a given tag, using the condition key `ec2:IsLaunchTemplateResource` and `ec2:LaunchTemplate` on the template ARN. Developers can then launch servers but cannot change the security group or AMI by hand. Check the "Control the use of launch templates" docs for exact condition keys and the extra `iam:PassRole` permission.

### Integrations

| Service | How it uses templates |
|---|---|
| Auto Scaling | Required recipe for groups ([041](../041-auto-scaling-groups/README.md)) |
| EC2 Fleet / Spot Fleet | Fleet-wide settings plus per-type overrides |
| ECS capacity providers / EKS managed node groups | Custom node settings via templates |
| AWS Batch | Compute environments can use templates for AMI/user data |
| CloudFormation / Terraform | `AWS::EC2::LaunchTemplate` / `aws_launch_template` |
| EC2 Image Builder | Can create new template versions on new images |
| Systems Manager Parameter Store | Dynamic AMI ids with `resolve:ssm:` |
| Service Catalog | Approved templates for teams |
| IAM | `iam:PassRole` for the instance profile; condition keys limit use |

### Pricing model

- **Launch templates are free.** Pay only for the instances, volumes, IPs and other resources you launch.
- Wrong settings cost money indirectly: oversized types, unlimited T-credits, public IPv4 addresses, large volumes.

### Monitoring and auditing

- **CloudTrail** records `CreateLaunchTemplate`, `CreateLaunchTemplateVersion`, `ModifyLaunchTemplate`, `RunInstances`.
- **EventBridge** can react to template changes.
- **AWS Config** rule ideas: all templates require IMDSv2 and encryption (custom rules or Config conformance packs).
- Instances show the template they came from in the console and the `aws:ec2launchtemplate:id` and `aws:ec2launchtemplate:version` tags (added automatically).

```bash
aws ec2 describe-instances \
  --filters "Name=tag:aws:ec2launchtemplate:id,Values=lt-0123456789abcdef0" \
  --query 'Reservations[].Instances[].[InstanceId,Tags[?Key==`aws:ec2launchtemplate:version`]|[0].Value]' \
  --output text
```

### Troubleshooting

| Symptom / error | Cause | Fix |
|---|---|---|
| `You are not authorized to perform this operation ... iam:PassRole` | Caller lacks `iam:PassRole` for the instance profile's role | Add the permission for that role ARN |
| `InvalidLaunchTemplateId.NotFound` / `InvalidLaunchTemplateName.NotFoundException` | Wrong Region or name | Check Region and spelling |
| `Network interfaces and an instance-level security groups may not be specified` | Mixed `NetworkInterfaces` and top-level security groups | Put security groups inside the network interface spec |
| `InvalidParameterCombination` with `InstanceRequirements` | Also set `InstanceType` | Remove one |
| `InvalidAMIID.NotFound` | AMI in a different Region or deregistered | Use `resolve:ssm:` or copy the AMI |
| ASG launches fail with `Unsupported` | Type not in that AZ, or architecture mismatch | Add more types/AZs; match arm64 and x86 AMIs |
| New version not used | ASG pinned to an older version | Update ASG version or default; refresh instances |
| User data not running | Not base64, over 16 KB, or wrong shebang | Re-encode; shorten; check `/var/log/cloud-init-output.log` |
| `RequestLimitExceeded` | API throttling | Back off and retry |
| Cannot delete template | It is still referenced (for example by an ASG) | Detach or delete the referencing resource first |

## 🔴 Level 3 - Architect: designing with it

### Where templates fit in the compute design

```mermaid
flowchart TD
    GIT[Git repo with IaC] --> PIPE[CI/CD pipeline]
    IB[Image Builder] --> AMI[Golden AMI]
    AMI --> PARAM[SSM parameter /golden/web/prod]
    PIPE --> LT[Launch template version N]
    PARAM --> LT
    LT --> ASG[Auto Scaling group multi-AZ]
    ASG --> ELB[Load balancer]
    LT --> GUARD[IAM and SCP guardrails require IMDSv2 and encryption]
```

A **template is the contract** between the platform team (who define secure defaults) and application teams (who pick sizes and counts).

### Pattern: layered templates

You cannot nest templates, but you can get layering with **create-from-source-version** and by splitting concerns:

- **Platform base template:** AMI, IMDSv2, encryption, SSM profile, monitoring agent user data. Owned by the platform team.
- **App templates:** copy the base and add the application's security group, tags and instance type.
- Service Catalog or CloudFormation modules can generate app templates from a base so changes propagate by re-deploy.

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Launch template | Versioned, all features, free | Immutable versions, more parameters | Always for new work |
| Launch configuration | None remaining | Deprecated, no new accounts, limited | Never (migrate off) |
| Raw `run-instances` flags | Quick one-off | Not repeatable, no history | Throwaway tests |
| Pin version number | Safe, explicit | Needs a deploy action to change | Production |
| `$Default` | One switch to roll out | Changing default affects all consumers at their next launch | Controlled rollout by platform team |
| `$Latest` | Fast | Accidental rollouts | Dev/test only |
| Specific instance types | Predictable | Capacity risk, stale types | Licensed/known workloads |
| Instance requirements (ABIS) | Flexible, future proof | Less predictable cost/arch | Spot, large fleets |
| User data heavy | Flexible | Slow boot, brittle | Prototypes |
| AMI heavy (bake) | Fast, consistent | Pipeline needed | Production ([036](../036-amis-and-user-data/README.md)) |

### Immutable rollout and rollback design

- **Roll forward:** create version N+1, point the ASG to it, run an **instance refresh** with a minimum healthy percentage (for example 90%) and a warm-up time.
- **Roll back:** point the ASG to the previous version and refresh again, or use the **rollback** feature of instance refresh when a checkpoint or alarm fails.
- **Blue/green:** two ASGs (blue and green) with two template versions behind one load balancer or weighted target groups. Flip traffic when green is healthy.
- **Canary:** an instance refresh with checkpoints (for example pause after 20% to inspect).

### Security and IAM

- **Who can create or change templates** is a powerful permission: a new version can add an admin instance profile or a malicious user data script. Restrict `ec2:CreateLaunchTemplate*` and `ec2:ModifyLaunchTemplate` to a platform role. Use tags and conditions (`ec2:ResourceTag`).
- **`iam:PassRole` is the choke point.** A user who can create a template or launch from it can attach any role they are allowed to pass. Keep `PassRole` scoped (specific role ARNs, `iam:PassedToService = ec2.amazonaws.com`).
- **Enforce guardrails twice:** put secure values in the template **and** deny launches that do not meet them (SCP/IAM conditions on `ec2:MetadataHttpTokens`, `ec2:Encrypted`, `ec2:InstanceType`).
- **Secrets:** never put secrets in user data in a template. Everyone who can describe the template can read the data. Use Secrets Manager or Parameter Store with the instance role.
- **Allowed images:** combine templates with the Allowed AMIs account setting so no one can point a template at an unapproved image.
- **Audit:** CloudTrail data on template changes; alert on versions that add `AdministratorAccess` profiles or public IPs.

### Networking

- Prefer **not** assigning public IPs in templates for private tiers (set `AssociatePublicIpAddress: false` inside `NetworkInterfaces`).
- Specify **security group ids**, with tiered groups that reference each other (for example app accepts from ALB group).
- For multi-ENI designs (appliances, ENI per tenant), use `NetworkInterfaces` with `DeviceIndex` values, but remember: public IP auto-assign is not allowed with multiple ENIs.
- IPv6: set `Ipv6AddressCount` and use dual-stack subnets to cut public IPv4 costs.

### HA and DR

- A template is **Regional**. In a DR Region you need a copy of the template **and** the AMI (and security group, profile). Use IaC (CloudFormation StackSets, Terraform) to deploy the same template to both Regions, with a per-Region AMI via the SSM parameter in each Region.
- For zonal resilience, the **Auto Scaling group** spreads across subnets; the template should be AZ-agnostic (no subnet inside).
- Capacity: allow several types (ABIS or mixed policy) so the group can launch somewhere else when one type is out of capacity in one AZ.
- Test DR by launching from the DR-Region template regularly.

### Cost levers

| Lever | How templates help |
|---|---|
| Right-size | One place to change type for a fleet; use Compute Optimizer results |
| Spot and mixed fleets | `InstanceRequirements` plus Auto Scaling mixed policy ([035](../035-instance-types-and-purchasing-options/README.md)) |
| Graviton | Create an arm64 template version with an arm64 AMI and test |
| gp3 volumes | Set in block device mapping |
| Avoid public IPv4 | No public IP in private tiers |
| Tag at launch | Cost allocation tags in `TagSpecifications` (instances, volumes, ENIs) |
| T-family credits | Set `CreditSpecification` standard for predictable bills |
| `DeleteOnTermination` | Avoid orphan volumes |

### Quotas and limits

- **Launch templates per Region:** a default quota (a few thousand; check Service Quotas).
- **Versions per template:** up to 10,000.
- **User data:** 16 KB.
- **Parameters:** you can set most `RunInstances` parameters, but not all (for example some fields like `MinCount`/`MaxCount` are not stored).
- **Tags per resource:** 50 user tags.
- **API rates:** `RunInstances` and `CreateLaunchTemplateVersion` are throttled; add backoff in pipelines.
- Check the "Launch template parameters" page for the up-to-date list of what can and cannot be stored.

### When NOT to use launch templates

- You manage one pet server by hand once a year: the console wizard is fine (but even then, a template is cheap).
- You run containers on Fargate or functions on Lambda: no instances to template.
- You are on managed platforms (Elastic Beanstalk, [042](../042-elastic-beanstalk/README.md); EKS Auto Mode) that choose nodes for you, unless you need to customise them.

### Alternatives and other clouds

| AWS | GCP | Azure |
|---|---|---|
| Launch template | Instance template | VM scale set model / VM image + ARM template |
| Template version | Instance templates are immutable (new template per change) | Scale set model versions |
| Auto Scaling group | Managed Instance Group | Virtual Machine Scale Set |
| Instance requirements (ABIS) | Flexible instance configurations in MIGs (more limited) | VMSS Flex with attribute-based VM sizes |
| Launch configuration (old) | n/a | n/a |
| CloudFormation `LaunchTemplate` | Terraform / Deployment Manager | ARM / Bicep |

### Anti-patterns

- Using **launch configurations** for anything new.
- Pointing production at `$Latest`.
- Editing the default version casually: it changes every consumer.
- Hard-coded AMI ids that go stale or differ per Region.
- Secrets in user data.
- Over-pinning one instance type and one AZ (capacity failures).
- Letting developers write their own templates with no guardrails.
- Never deleting old versions or unused templates.
- Treating a template change as if it updates running instances.

## 🌍 Real-world example

**Company:** a media site running a web tier of 20 to 60 instances, rolled by 6 teams.

**Before:** each team had its own launch configuration with a hard-coded AMI id. Patching meant editing each by hand and recreating the group. Twice a quarter someone forgot the IMDSv2 setting. Spot was impossible because launch configurations could not take a list of types.

**After:**

```mermaid
flowchart LR
    PT[Platform team base template v14: AL2023, IMDSv2, encrypted gp3, SSM profile] --> T1[web-lt v7: ABIS 4 to 8 vCPU, tags]
    PT --> T2[api-lt v3]
    T1 --> ASG1[web ASG: 8 On-Demand + Spot above]
    ASG1 --> ALB[ALB]
    PIPE[Weekly Image Builder] --> SSM[SSM param /golden/web/prod]
    SSM --> T1
```

**Numbers and reasoning:**

- ABIS allows 24 matching instance types across 3 AZs, which drove Spot interruptions from frequent to roughly 2 to 3% of instances per week in their metrics.
- Spot above a base of 8 On-Demand instances cut the web tier compute bill by roughly 45% (illustrative).
- Weekly AMI plus template version, plus instance refresh (90% minimum healthy, 300-second warm-up), meant patching took 25 to 40 minutes with no downtime and no human SSH.
- SCP denies launches without IMDSv2 and encryption, so the template defaults and the policy match.
- A bad AMI once passed tests; the team rolled back by pointing the parameter to the previous AMI id and running another refresh. Total time to restore: 18 minutes.

## 🧹 Clean up

```bash
# Terminate any instances launched from the template
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0

# Delete extra versions (optional), then the template itself
aws ec2 delete-launch-template-versions --launch-template-name web-server-lt --versions 2
aws ec2 delete-launch-template --launch-template-name web-server-lt
```

Templates cost nothing to keep, but delete the lab one to stay tidy. If you made an Auto Scaling group, delete it first ([041](../041-auto-scaling-groups/README.md)), or the template cannot be removed.

## ⚠️ Common mistakes

- **Expecting a template change to update running instances.**
- **Using `$Latest` in production.**
- **Forgetting `iam:PassRole`** and hitting an authorisation error when launching.
- **Mixing `NetworkInterfaces` with top-level security groups.**
- **Putting a subnet in the template** used by an Auto Scaling group.
- **Not base64-encoding user data** in API calls.
- **Hard-coding AMI ids.**
- **Using launch configurations** (deprecated).
- **No tags on launch**, so cost reports are empty.
- **Assuming a template guarantees capacity.** It does not; capacity depends on the type and AZ.

## ✅ Check yourself

**Beginner**

1. Can you edit version 2 of a launch template?
2. What does `$Default` mean?
3. If you change a template, do running instances change?

**Architect**

4. How would you stop engineers launching instances that skip IMDSv2?
5. What is the safest way to roll back a bad AMI change across an Auto Scaling group?

<details>
<summary>Answers</summary>

1. No. Versions are immutable. Create a new version (based on version 2 if you like).
2. The version number currently marked as the template's default.
3. No. Only new instances use the new version. Replace old ones (for example with an instance refresh).
4. Put `HttpTokens: required` in the template and add an SCP or IAM policy that denies `ec2:RunInstances` unless `ec2:MetadataHttpTokens` equals `required`.
5. Point the group (or the SSM parameter / default version) back to the previous good version and run an instance refresh, ideally using automatic rollback with alarms.
</details>

## 🎤 Interview questions

<details>
<summary>1. Launch template vs launch configuration?</summary>

Templates are versioned, support all current EC2 features (mixed instance types, Spot options, ABIS, T-credit settings, multiple ENIs) and can be used outside Auto Scaling. Launch configurations are immutable, limited and deprecated (not available for new accounts).
</details>

<details>
<summary>2. How do you handle versions in production?</summary>

Pin a specific version or control `$Default` through a pipeline. Use `$Latest` only for dev/test. Record build info in version descriptions and keep several versions for rollback.
</details>

<details>
<summary>3. What IAM permission is easy to miss when using templates with instance profiles?</summary>

`iam:PassRole` on the role referenced by the instance profile, for whoever launches (including the Auto Scaling service-linked role flow for groups).
</details>

<details>
<summary>4. How do you diversify instance types without listing them?</summary>

Use attribute-based instance type selection (`InstanceRequirements`) with vCPU and memory ranges and other attributes, which also picks up new generations automatically.
</details>

<details>
<summary>5. How do you roll a new image to a fleet with zero downtime?</summary>

Create a template version with the new AMI, point the Auto Scaling group to it and start an instance refresh with a minimum healthy percentage and a warm-up period; use checkpoints or alarms for automatic rollback.
</details>

## 📚 Official docs

- [Launch an instance from a launch template](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-launch-templates.html)
- [Launch template parameters (what can be stored)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/launch-templates.html)
- [Control the use of launch templates](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/permissions-for-launch-templates.html)
- [Attribute-based instance type selection](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-fleet-attribute-based-instance-type-selection.html)
- [Migrate from launch configurations to launch templates](https://docs.aws.amazon.com/autoscaling/ec2/userguide/migrate-to-launch-templates.html)

## 🔗 Related topics

- Previous: [039-ssm-session-manager](../039-ssm-session-manager/README.md)
- Next: [041-auto-scaling-groups](../041-auto-scaling-groups/README.md)
- Related: [036-amis-and-user-data](../036-amis-and-user-data/README.md), [035-instance-types-and-purchasing-options](../035-instance-types-and-purchasing-options/README.md), [034-ec2](../034-ec2/README.md), [014-roles-and-sts](../../02-iam-and-identity/014-roles-and-sts/README.md)
