# 036. AMIs and User Data

> An AMI is the saved disk image an EC2 instance boots from, and user data is a script that runs on first boot to finish setting the server up.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** Roughly $0.01 to $0.05 (one tiny instance for under an hour, plus a small snapshot); delete at the end

## 🧠 In plain English (real-world analogy)

Think of **opening a new coffee shop branch**.

- The **AMI** is the full shop blueprint: the layout, the machines already installed, the menu printed. You can open a new branch from it in minutes.
- **User data** is the opening-day checklist pinned to the door: "turn on the machines, write today's date on the board, unlock the till." It is done once, the first morning.
- A **golden AMI** is a blueprint you have perfected after many branches: everything is already installed, so the checklist is tiny.

| Analogy | AWS term |
|---|---|
| Shop blueprint | AMI |
| Photograph taken of a finished shop | Creating an AMI from an instance |
| Opening-day checklist | User data (run by cloud-init) |
| Shop manager who reads the checklist | cloud-init |
| A perfected master blueprint | Golden AMI |
| Copying blueprints to another city | Copying an AMI to another Region |

**Where the analogy breaks:** a blueprint cannot get a security update by itself. An AMI is frozen on the day you made it. Every new instance starts with whatever patches were in the image that day, so you must rebuild AMIs regularly.

## 🤔 Why does this exist?

- Installing an OS and software by hand on every server is slow and different each time.
- If a server dies, you need a fast way to get an identical one back.
- Auto Scaling needs to start new servers in a minute without a human.
- Different teams need approved, hardened, patched images.
- Small per-server differences (hostname, environment, config URL) should be set at launch time, not baked into the image.

AMIs give you **repeatable base images**. User data gives you **per-launch customisation**.

## ⚡ In one minute

- An **AMI** (Amazon Machine Image) holds a root disk snapshot, launch permissions and a block device mapping (which disks to attach).
- AMIs are **Regional**. To use one elsewhere, copy it.
- Sources: AWS-provided (Amazon Linux 2023, Windows Server), the AWS Marketplace, community AMIs (risky), and your own.
- **User data** is a script (up to 16 KB before base64 encoding) that runs once, at first boot, as root.
- **Bake vs bootstrap:** bake slow, stable things into the AMI; use user data for fast, variable things.
- Amazon Linux 2 has reached end of support. Use **Amazon Linux 2023** (AL2023) for new work.
- Find the latest AWS AMI id through a **public SSM parameter**, not a hard-coded id.
- Rebuild and roll out AMIs on a schedule using **EC2 Image Builder** or a CI pipeline.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| AMI | Amazon Machine Image. Template for a server's disk plus settings. |
| Root device | The disk the OS boots from (usually an EBS volume). |
| Block device mapping | The list of disks (and sizes) to attach at launch. |
| EBS-backed AMI | AMI whose root disk is an EBS snapshot. The normal kind. |
| Snapshot | A saved copy of an EBS volume; AMIs point to them ([038](../038-ebs-snapshots/README.md)). |
| Virtualization type | Modern AMIs use HVM (hardware virtual machine). |
| Boot mode | `legacy-bios`, `uefi`, or `uefi-preferred`. |
| cloud-init | The standard Linux boot agent that reads user data and runs it. |
| User data | Text you give at launch: a shell script or cloud-config. |
| EC2Launch v2 | The Windows equivalent of cloud-init. |
| Golden AMI | A hardened, tested, approved company image. |
| EC2 Image Builder | AWS service that automates building, testing and distributing AMIs. |
| Launch permission | Who (accounts, Organization) may use your AMI. |
| Deprecation | A date after which an AMI is hidden from new searches. |
| Public SSM parameter | A read-only path AWS keeps updated with the latest AMI id. |
| IMDS | The metadata service, where instances can also read their user data. |

## 🟢 Level 1 - Beginner: the basics

### What is inside an AMI

```text
          AMI  ami-0123456789abcdef0
  +-------------------------------------------+
  | Name, description, architecture (x86/arm) |
  | Boot mode (BIOS / UEFI), virtualization   |
  | Block device mapping                      |
  |    /dev/xvda -> snapshot snap-0aaa...     |
  |    /dev/sdb  -> snapshot snap-0bbb...     |
  | Launch permissions (who can use it)       |
  | Product codes (Marketplace billing)       |
  +-------------------------------------------+
```

The big part is the **snapshots**. The AMI is a small record that points to them. When you launch, EC2 creates a fresh EBS volume from each snapshot (the volume loads data lazily from S3 in the background, so the first read of each block can be slower; "Fast Snapshot Restore" avoids that).

### How an instance boots from an AMI

1. You call `RunInstances` with an AMI id.
2. EC2 checks the AMI is allowed for your account and Region.
3. It creates the root EBS volume from the AMI's snapshot.
4. The instance starts. The firmware (BIOS/UEFI) loads the boot loader from the disk.
5. The OS starts. At boot, **cloud-init** asks the metadata service (`169.254.169.254`) for the instance's settings and user data.
6. cloud-init runs user data. By default it runs **only on the first boot** of that instance.
7. Services start. The instance passes its status checks.

### Where AMIs come from

| Source | Notes |
|---|---|
| AWS-provided | Amazon Linux 2023, Ubuntu (Canonical), Windows Server, others. Patched and maintained. |
| AWS Marketplace | Vendor images, sometimes with software licence fees billed hourly. |
| Community AMIs | Shared by anyone. Treat as untrusted. Prefer verified publishers. |
| Your own | Made from your instances or by Image Builder. |

### Amazon Linux 2023 vs Amazon Linux 2

| Item | AL2023 | AL2 |
|---|---|---|
| Status | Current | Reached end of support (announced for 2026); do not start new projects on it |
| Package tool | `dnf` | `yum` |
| Default security | SELinux available, IMDSv2 by default, stricter crypto | Older |
| Updates | Deterministic versioned repositories ("releases") | Rolling |

Always check the Amazon Linux FAQ for the exact current support dates.

### What is user data

User data is just text you hand to EC2 when you launch. It is stored with the instance. A Linux instance runs it as **root** if it starts with `#!` (a shebang). Example:

```bash
#!/bin/bash
dnf install -y nginx
systemctl enable --now nginx
echo "<h1>Hello from $(hostname)</h1>" > /usr/share/nginx/html/index.html
```

Key facts:

- **Max size 16 KB** (before base64 encoding; the console and CLI handle encoding).
- **Runs once** by default (on first boot). Stop/start does not rerun it unless you change this.
- **Not a secret store.** Anyone who can reach the metadata service (or has `ec2:DescribeInstanceAttribute`) can read it. Do not put passwords or keys in it.
- **Output goes to** `/var/log/cloud-init-output.log`.
- On Windows, use `<powershell>` ... `</powershell>` tags.

### Hands-on lab (about 15 minutes)

**Region: `us-east-1`.** **Cost:** about a cent or two. We launch one `t3.micro`, make an AMI from it, then delete everything.

#### Console steps

1. **EC2** then **Launch instances**. Name `ami-lab-source`. Pick **Amazon Linux 2023**, type `t3.micro`, no key pair (we only need the web page), a security group with inbound **HTTP 80 from your IP**.
2. Expand **Advanced details** and paste this into **User data**:

```bash
#!/bin/bash
dnf install -y httpd
systemctl enable --now httpd
echo "<h1>Baked from my AMI</h1>" > /var/www/html/index.html
```

3. Launch. After about 2 minutes, open `http://<public-ip>/`.
4. Select the instance then **Actions** then **Image and templates** then **Create image**. Name `my-web-ami-v1`. Leave the defaults. Create.
5. Go to **AMIs** (left menu). Wait for the status to change from `pending` to `available`.
6. Launch a **second** instance from `my-web-ami-v1` with **no user data**. Open its public IP.

#### CLI steps

```bash
# Launch the source instance with user data from a file
aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro \
  --user-data file://userdata.sh \
  --subnet-id subnet-0abc1234def567890 \
  --security-group-ids sg-0123456789abcdef0 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=ami-lab-source}]'

# Create an AMI from it
aws ec2 create-image --instance-id i-0123456789abcdef0 \
  --name my-web-ami-v1 --description "Apache baked image"

# Check state
aws ec2 describe-images --image-ids ami-0123456789abcdef0 \
  --query 'Images[0].State' --output text

# Launch from your AMI
aws ec2 run-instances --image-id ami-0123456789abcdef0 --instance-type t3.micro \
  --subnet-id subnet-0abc1234def567890 --security-group-ids sg-0123456789abcdef0
```

Note: the `resolve:ssm:` prefix lets `run-instances` read the AMI id from a public parameter at launch time. It is a documented feature.

✅ **You should see:**

- The first page shows `Baked from my AMI`.
- The AMI goes `pending` then `available` in a few minutes.
- The second instance shows the same page even though it had **no** user data. That is the difference: the software was already inside the image.

**What just happened?**

1. `create-image` (by default) briefly **reboots** the source instance so the file system is consistent, then snapshots every attached EBS volume, and registers an AMI pointing to the snapshots. (There is a `--no-reboot` option, but then the file system may be inconsistent.)
2. The second instance's root volume was made from that snapshot. Apache was already installed and enabled, so the web page worked straight away.
3. The first instance needed several minutes to install Apache at boot. The second one started serving in seconds. This is the **bake vs bootstrap** trade-off.

Clean up is at the end.

## 🟡 Level 2 - Practitioner: using it for real

### Bake vs bootstrap

| Do in the AMI ("bake") | Do in user data ("bootstrap") |
|---|---|
| OS patches, hardening | Environment name (dev/prod) |
| Runtime and packages (Java, Node, Nginx) | Which config server or secret path to read |
| Monitoring and SSM agents | Register with a service or cluster |
| Your application build (if releases are rare) | Pull the latest app artefact (if releases are frequent) |

Rule: the more you bake, the **faster and more reliable** launches are (no internet downloads at 3 a.m. during scale-out). The more you bootstrap, the **fewer AMIs** you rebuild. A balance is normal: bake the stable layers, bootstrap the changing ones.

### cloud-init formats

Besides a shell script, Linux user data can be **cloud-config** (YAML), which is neater for common tasks:

```yaml
#cloud-config
package_update: true
packages:
  - nginx
write_files:
  - path: /etc/myapp/env
    content: |
      APP_ENV=prod
runcmd:
  - systemctl enable --now nginx
```

You can also provide a **multi-part MIME** document that mixes both. Keep it simple unless you must.

### Run user data on every boot

By default user data runs once. If you need it each boot, use the cloud-init "per-boot" mechanism. A documented way is to make the user data a MIME part with `text/x-shellscript; per-boot` handling, or to put your script in `/var/lib/cloud/scripts/per-boot/` inside the AMI. Prefer a systemd service in the AMI instead of repeating user data.

### Read user data and metadata from inside

```bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/user-data
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/ami-id
```

Check progress or failures of your script:

```bash
sudo cat /var/log/cloud-init-output.log
sudo cloud-init status --long
```

### Finding the right AMI id (never hard-code)

AMI ids differ by Region and change as AWS publishes new versions. Use public SSM parameters:

```bash
aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64 \
  --query Parameter.Value --output text --region us-east-1
```

In launch templates ([040](../040-launch-templates/README.md)) you can set the AMI as `resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64` so each new launch picks the latest one. For production, **pin a tested AMI** and promote new ones deliberately.

### Sharing, copying and encrypting

| Task | How |
|---|---|
| Copy to another Region | `aws ec2 copy-image --source-image-id ami-0123456789abcdef0 --source-region us-east-1 --region eu-west-1 --name my-web-ami-v1` |
| Share with an account | Modify image attribute, add launch permission for account id `123456789012` |
| Share with your Organization | Add launch permission for the organization or OU (ARN) |
| Make public | Possible, but dangerous; AWS offers "block public access for AMIs" at the account level and it is on by default for new accounts. |
| Encrypt | Copy the AMI with encryption enabled and a KMS key; or enable account-level EBS encryption by default |

Sharing an **encrypted** AMI requires also sharing the KMS key with the other account (the key must be a customer managed key, not the AWS managed `aws/ebs` key).

```bash
aws ec2 modify-image-attribute --image-id ami-0123456789abcdef0 \
  --launch-permission "Add=[{UserId=123456789012}]"
```

### EC2 Image Builder (automate golden AMIs)

Image Builder is a free service (you pay for the resources it uses). You define:

1. **Recipe:** base image (for example AL2023) plus **components** (scripts: install agent, harden, test).
2. **Infrastructure configuration:** instance type, subnet and security group used for the build.
3. **Distribution settings:** which Regions and accounts get the AMI.
4. **Pipeline schedule:** for instance, weekly, or when a new base image appears.

Under the hood: it launches a temporary build instance, runs your components, runs tests, makes an AMI, terminates the build instance, then distributes the image. You can trigger a downstream update, for example a launch template update and an instance refresh ([041](../041-auto-scaling-groups/README.md)).

### Mini scenario 1: a failing user data script

Symptom: instance is up, but nginx is not running.

1. Connect with Session Manager ([039](../039-ssm-session-manager/README.md)).
2. `sudo cat /var/log/cloud-init-output.log` shows `dnf: command not found` because the script was written for another OS, or `bash: line 1: #!/bin/bash: No such file` because the shebang was not the first line (a leading blank line or spaces).
3. Fix the script; for already running instances run the commands by hand, then update the launch template for future instances.

Other common causes: script over 16 KB; Windows tags missing; no outbound internet to reach the package repository (private subnet without NAT or VPC endpoint); script uses an interactive prompt.

### Mini scenario 2: deprecate old AMIs

```bash
aws ec2 enable-image-deprecation --image-id ami-0123456789abcdef0 \
  --deprecate-at 2027-03-01T00:00:00Z
```

Deprecated AMIs stop appearing in default searches but still launch if you know the id. To delete: **deregister** the AMI, then **delete its snapshots** (deregistering does not delete snapshots, a common cost leak).

```bash
aws ec2 deregister-image --image-id ami-0123456789abcdef0
aws ec2 delete-snapshot --snapshot-id snap-0123456789abcdef0
```

The newer Recycle Bin and "last launched" data help to find stale AMIs safely.

### Integrations

| Service | Role |
|---|---|
| Launch templates ([040](../040-launch-templates/README.md)) | Hold the AMI id and user data for repeatable launches. |
| Auto Scaling ([041](../041-auto-scaling-groups/README.md)) | Launches instances from the template at scale. |
| Systems Manager | Public AMI parameters, Parameter Store for your own AMI ids, Automation for AMI building, Patch Manager. |
| EC2 Image Builder | Pipelines for golden AMIs. |
| AWS Backup / DLM | Can create AMIs as backups. |
| Organizations / RAM | Share AMIs organisation-wide. |
| CloudFormation / Terraform | Reference an AMI id by parameter (`AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>`). |

### Pricing model

- **Creating an AMI is free.** You pay for the **snapshots** that back it (per GB-month, incremental). See [038](../038-ebs-snapshots/README.md).
- Marketplace AMIs may add hourly software charges.
- Copying an AMI across Regions costs snapshot storage in the new Region plus data transfer.
- Image Builder is free; the build instances and storage are paid.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `InvalidAMIID.NotFound` | AMI is in another Region or was deregistered | Check Region; copy the AMI |
| `Unsupported ... architecture` | x86 AMI on a Graviton type (or the reverse) | Match AMI architecture to the instance type |
| Instance stuck at 1/2 checks after custom AMI | Bad fstab entry, missing drivers (ENA/NVMe), wrong boot mode | Console screenshot; mount the volume on a helper instance and fix |
| `AuthFailure` launching shared AMI | KMS key not shared | Share the key and grant `kms:CreateGrant` |
| New instances ignore user data | Cloud-init already ran in the AMI | Clean it (`cloud-init clean`) before creating the AMI |
| Duplicate hostnames or SSH host keys | Image made without cleanup | Run cleanup steps; cloud-init regenerates host keys on a clean image |
| Instances reveal secrets | Secrets in user data | Move to Secrets Manager/Parameter Store; rotate |

## 🔴 Level 3 - Architect: designing with it

### Golden AMI pipeline

```mermaid
flowchart LR
    A[Base AL2023 AMI from AWS] --> B[Image Builder pipeline]
    B --> C[Harden and install agents]
    C --> D[Automated tests and vulnerability scan]
    D --> E[Register AMI and tag with version]
    E --> F[Copy to DR Region and share to accounts]
    F --> G[Update SSM parameter /golden/web/latest]
    G --> H[Launch template and ASG instance refresh]
```

Design points:

- **Version and tag** every AMI (`Version=2026.12.1`, `SourceCommit`, `ScanResult=pass`).
- **Promote through stages:** dev, test, prod, via an SSM parameter per stage that holds the AMI id. Launch templates resolve the parameter (`resolve:ssm:/golden/web/prod`). Rolling back is changing the parameter back.
- **Scan** with Amazon Inspector (it supports EC2 and ECR scanning) and fail the pipeline on critical findings.
- **Allowed AMIs:** the **Allowed AMIs** account setting restricts which AMI sources can be used to launch (for example only your account and AWS). It helps stop random community images. Check the current documentation for how it is configured.
- **Block public sharing:** keep "block public access for AMIs" enabled.

### Trade-offs

| Approach | Pros | Cons | Choose when |
|---|---|---|---|
| Pure user data (bootstrap) | No image management, always latest packages | Slow starts, depends on internet/repo uptime, drift | Prototypes, few servers |
| Pure golden AMI (bake) | Fast, deterministic, auditable | Pipeline needed, rebuild for every change | Auto Scaling, regulated, big fleets |
| Hybrid (bake base, bootstrap config) | Balanced | Two places to look | Most production systems |
| Containers (ECS/EKS) | Smaller artefacts, faster deploy | Different ops model | Microservices |
| Configuration management (Ansible, Chef) | Converges existing servers | Drift between runs, slower | Legacy estates |
| SSM Automation / Patch Manager | Patch in place | Mutable servers | Where replacement is hard |

### Immutable infrastructure

Instead of patching servers, **bake a new AMI, update the launch template, and replace the instances** (rolling instance refresh or blue/green). Benefits: every server is identical, rollbacks are easy (point at the previous AMI), and no SSH changes. Cost: you need the pipeline and good health checks.

### Security and IAM

- **Who may create/share AMIs:** control `ec2:CreateImage`, `ec2:ModifyImageAttribute`, `ec2:CopyImage` in IAM.
- **Restrict launches:** use an IAM condition on `ec2:Owner` / `ec2:ImageId` or the Allowed AMIs setting so only approved images can launch.
- **Encryption:** EBS encryption by default; customer managed KMS keys for AMIs you share. Remember key policies for cross-account use.
- **No secrets in AMIs or user data.** Bake nothing like SSH private keys or API tokens. Fetch from Secrets Manager at runtime with the instance role.
- **Remove history:** clear shell history, SSH keys, logs and `authorized_keys` before imaging a hand-built server.
- **IMDSv2 required** in the launch template and in the AMI's default (an AMI can set `imds-support v2.0`).
- **Marketplace/community images:** verify publisher, scan, and prefer building your own.

### Networking

- Bootstraps that download packages need a path: NAT gateway, proxy, or **VPC endpoints** (S3 gateway endpoint for AL2023 repositories hosted in S3, see [030](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)). Baking the packages into the AMI removes that dependency.
- Image Builder build instances need outbound access too.

### HA and DR

- AMIs are Regional objects stored as snapshots in S3 (managed by AWS). If a Region is down, you need a copy in another Region **before** the event.
- Use Image Builder distribution or EventBridge plus a small function to **auto-copy** new AMIs to the DR Region and keep an SSM parameter there that points to the local AMI id.
- Test: regularly launch an instance from the DR copy.
- AMIs are a poor backup for data. For data use EBS snapshots with AWS Backup ([038](../038-ebs-snapshots/README.md)).

### Cost levers

- Delete old AMIs **and** their snapshots (use retention rules, Recycle Bin, or Data Lifecycle Manager policies for AMIs).
- Keep the root volume small (8 to 30 GiB); put data on separate volumes. Snapshots are incremental, but copies across Regions are full for the first copy.
- Use gp3 volumes in the AMI's block device mapping.
- Avoid baking large datasets; use S3 or EFS.

### Quotas and limits

- Number of AMIs per Region per account: defaults are in the thousands (check Service Quotas).
- User data limit: 16 KB.
- Snapshot copy limits: concurrent copy operations per destination Region are limited.
- Launch permissions per AMI: can be numerous but there is a cap (check the doc).

### When NOT to use custom AMIs

- Your fleet is tiny and short-lived.
- You deploy containers: bake the **node** AMI rarely (or use EKS/ECS optimized AMIs, or Bottlerocket) and ship app changes in images.
- You need very fast app deploys many times a day; deploy artefacts onto a stable AMI.

### Alternatives and other clouds

| AWS | GCP | Azure |
|---|---|---|
| AMI | Custom image / machine image | Managed image / Compute Gallery image |
| User data (cloud-init) | Startup script / metadata | Custom data / cloud-init |
| EC2 Image Builder | Packer on Cloud Build | Azure Image Builder |
| Public SSM AMI parameters | Image families | Image versions "latest" |
| HashiCorp Packer | Works on all three | Works on all three |

### Anti-patterns

- Hard-coding an AMI id in code (it is wrong in another Region, and stale in a month).
- Making AMIs by hand from a long-running server nobody remembers how to rebuild.
- Putting secrets in user data.
- Relying on user data downloads from the public internet for scale-out at peak time.
- Never rebuilding the AMI, so new instances launch with old, vulnerable packages.
- Leaving AMIs public or sharing them to "all accounts" for convenience.
- Deleting an AMI but not its snapshots.

## 🌍 Real-world example

**Company:** a payments API with 40 instances across 3 AZs, scaling to 120 at month end.

**Problem:** each new instance ran a 6-minute user data script (install Java, download the app, fetch certificates). At month-end scale-out, the package mirror throttled and 30% of new instances failed their health check. Instances also differed in patch level.

**Fix:**

```mermaid
flowchart LR
    G[Git commit: app v2.4] --> P[Pipeline builds app artefact]
    P --> IB[Image Builder weekly: OS patches + Java + agents]
    IB --> AMI[Golden AMI web-2026-12-14]
    AMI --> SSM[SSM parameter /golden/api/prod]
    SSM --> LT[Launch template]
    LT --> ASG[Auto Scaling group]
    ASG --> BOOT[User data: 20 seconds, read env and pull signed app artefact from S3]
```

**Numbers:**

- Boot-to-healthy time dropped from about 6.5 minutes to about 70 seconds.
- Month-end scale-out from 40 to 120 instances completed in under 5 minutes, with no failures from package downloads.
- Patching moved from "SSH to 40 servers" to a weekly AMI plus instance refresh (about 25 minutes, zero downtime, rolling 20% at a time).
- Snapshot cost: 8 retained AMIs x 12 GiB root volume, a few dollars per month, after a retention rule deleted anything older than 8 weeks.

**Reasoning:** the slow, failure-prone parts (internet downloads) were moved to build time where failures are cheap. The fast, variable part (which artefact version to run) stayed in user data.

## 🧹 Clean up

```bash
# Terminate both instances
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0 i-0fedcba9876543210

# Deregister the AMI, then delete its snapshot
aws ec2 deregister-image --image-id ami-0123456789abcdef0
aws ec2 describe-snapshots --owner-ids self \
  --query 'Snapshots[?contains(Description,`ami-0123456789abcdef0`)].SnapshotId' --output text
aws ec2 delete-snapshot --snapshot-id snap-0123456789abcdef0

# Remove the lab security group
aws ec2 delete-security-group --group-id sg-0123456789abcdef0
```

In the console: **EC2** then **AMIs** (deregister), **Snapshots** (delete), **Instances** (terminate). Confirm nothing is left in **Volumes**.

## ⚠️ Common mistakes

- **Deregistering an AMI and forgetting its snapshots** (they keep costing money).
- **Secrets in user data.**
- **Hard-coded AMI ids** across Regions.
- **Expecting user data to run on every boot.**
- **A blank line before `#!/bin/bash`**, so the script is not recognised as a script.
- **Using a Windows script on Linux or the reverse.**
- **Building AMIs from a running, dirty server** (logs, keys, history left inside).
- **Sharing an encrypted AMI without sharing the key.**
- **Never refreshing the AMI**, so new servers start unpatched.
- **Choosing the wrong CPU architecture** (x86 AMI for a Graviton type).

## ✅ Check yourself

**Beginner**

1. What does an AMI contain?
2. When does user data run, and as which user?
3. Why can the second instance in the lab serve the page without user data?

**Architect**

4. You scale out at peak and instances fail because the package repository is slow. What do you change?
5. How do you roll back a bad golden AMI across 100 instances?

<details>
<summary>Answers</summary>

1. A pointer to one or more EBS snapshots (the root disk and optional extra disks), plus the block device mapping, architecture, boot mode and launch permissions.
2. On the first boot of the instance, as root (a Linux script starting with `#!`).
3. Apache was already installed and enabled in the snapshot used to create the root volume.
4. Bake the packages into the AMI (golden AMI) so scale-out does not depend on downloads; keep user data short. Alternatively add VPC endpoints or a local mirror.
5. Point the SSM parameter or launch template back to the previous AMI, then run an instance refresh so the Auto Scaling group replaces instances with the old known-good image.
</details>

## 🎤 Interview questions

<details>
<summary>1. What is an AMI and is it Regional or global?</summary>

A template for the root volume and launch settings, backed by EBS snapshots. It is Regional. Copy it to use it in another Region.
</details>

<details>
<summary>2. Bake vs bootstrap: how do you decide?</summary>

Bake slow, stable, security-critical parts for fast and consistent launches. Bootstrap fast-changing or environment-specific settings. Most real systems are hybrid.
</details>

<details>
<summary>3. How do you stop people launching untrusted community AMIs?</summary>

Use the account-level Allowed AMIs setting, SCP or IAM conditions on the AMI owner/id, block public AMI access, and publish approved AMIs through Image Builder and an SSM parameter.
</details>

<details>
<summary>4. How do you share an encrypted AMI with another account?</summary>

Share the AMI launch permission and the underlying snapshots, and share the customer managed KMS key (key policy and grants). AWS managed keys cannot be shared.
</details>

<details>
<summary>5. What is the risk of putting a password in user data?</summary>

Anyone who can read instance attributes or reach the metadata service can read it, and it is in plain text in logs. Use Secrets Manager or Parameter Store with the instance role.
</details>

## 📚 Official docs

- [Amazon Machine Images (AMIs)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)
- [Run commands on your Linux instance at launch (user data)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
- [Amazon Linux 2023 User Guide](https://docs.aws.amazon.com/linux/al2023/ug/what-is-amazon-linux.html)
- [EC2 Image Builder](https://docs.aws.amazon.com/imagebuilder/latest/userguide/what-is-image-builder.html)
- [Find AMIs with public SSM parameters](https://docs.aws.amazon.com/systems-manager/latest/userguide/parameter-store-public-parameters-ami.html)

## 🔗 Related topics

- Previous: [035-instance-types-and-purchasing-options](../035-instance-types-and-purchasing-options/README.md)
- Next: [037-ebs-volumes](../037-ebs-volumes/README.md)
- Related: [034-ec2](../034-ec2/README.md), [038-ebs-snapshots](../038-ebs-snapshots/README.md), [040-launch-templates](../040-launch-templates/README.md), [041-auto-scaling-groups](../041-auto-scaling-groups/README.md)
