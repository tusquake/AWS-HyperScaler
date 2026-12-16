# 034. EC2 (Elastic Compute Cloud)

> EC2 rents you virtual servers by the second in AWS, so you can run any software on a machine you control without buying hardware.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free or a few cents (one small instance for under an hour; check the current Free Tier rules, see below); delete at the end

## 🧠 In plain English (real-world analogy)

Think of **renting a furnished flat** in a huge apartment building.

- You do not build the building. The landlord owns it, maintains the lift, and pays for the electricity grid.
- You choose a flat size (studio, 2-bed, penthouse). You pay only while you live there.
- You get the keys. Inside the flat you can arrange furniture any way you like.
- If you need more space, you rent a bigger flat or rent ten flats at once.
- When you leave, you hand back the keys and the bills stop.

| Analogy | AWS term |
|---|---|
| The apartment building | An AWS Availability Zone (a data centre group) |
| The flat size (studio, 2-bed) | Instance type (for example `t3.micro`, `m7i.large`) |
| The furniture and fittings the flat comes with | AMI (Amazon Machine Image, the starting disk image) |
| A storage cupboard attached to the flat | EBS volume (network disk) |
| The keys | Key pair (SSH key) or Session Manager access |
| The door policy (who may enter) | Security group |
| The street address | Private IP, public IP, Elastic IP |

**Where the analogy breaks:** a real flat does not copy itself. In EC2 you can stamp out 100 identical flats in a minute from a template. Also, you do not pay rent while a flat is "stopped" (you only keep paying for its attached disk).

## 🤔 Why does this exist?

Before cloud computing, getting a server meant:

- Ordering hardware, waiting weeks, and paying thousands of dollars up front.
- Guessing how much capacity you would need next year. Guess too low and your site fell over. Guess too high and money sat idle.
- Hiring people to rack, cable, patch and replace broken machines.
- Waiting again when you needed a test machine.

EC2 fixes this:

- **Minutes, not weeks:** a server is ready in under a minute.
- **Pay as you go:** billed per second (with a 60-second minimum for Linux) while it runs.
- **Elastic:** add or remove machines as traffic changes.
- **Global:** pick a Region close to your users.
- **Flexible:** hundreds of machine shapes, from tiny to machines with 24 TiB of memory and GPUs.

## ⚡ In one minute

- An **instance** is one virtual machine. You launch it from an **AMI** (the starting disk image) and pick an **instance type** (CPU, memory, network size).
- It lives in one **Availability Zone (AZ)** inside one **Region**. If that AZ fails, the instance is affected.
- Its disk is usually an **EBS volume** (network-attached, survives stop/start). Some types have **instance store** (fast local disk, lost on stop).
- Network access is controlled by a **security group** (a virtual firewall). By default nothing comes in.
- **Stop** = shut down, keep the disk, stop paying for compute. **Terminate** = delete the instance (and by default its root disk).
- You are responsible for the guest operating system: patching, users, software. AWS is responsible for the hardware and the hypervisor (the "Shared Responsibility Model").
- Prefer **IAM roles** (instance profiles) over storing keys on the box, and prefer **Session Manager** over open SSH ports.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Instance | One running virtual server. |
| AMI | Amazon Machine Image: the saved disk image a server boots from. |
| Instance type | The size and shape (CPU, RAM, network), such as `t3.micro`. |
| Region | A geographic area with several data-centre groups, like `us-east-1` (N. Virginia). |
| AZ | Availability Zone: one or more data centres inside a Region, such as `us-east-1a`. |
| EBS | Elastic Block Store: network disks for EC2. |
| Instance store | Disk physically inside the host. Very fast, but data is lost when the instance stops or fails. |
| Security group | A stateful firewall attached to an instance's network interface. |
| Key pair | A public/private SSH key pair used to log in to Linux. |
| ENI | Elastic Network Interface: the virtual network card. |
| Elastic IP | A fixed public IPv4 address you own until you release it. |
| IMDS | Instance Metadata Service: a local web address (`169.254.169.254`) the instance uses to learn about itself. |
| Instance profile | The wrapper that lets an IAM role be attached to an instance. |
| Nitro | AWS's modern hypervisor and hardware platform under current instance types. |
| Hypervisor | Software that splits one physical machine into many virtual ones. |
| vCPU | A virtual CPU, normally one hardware thread. |
| User data | A script passed at launch that runs on first boot (see [036-amis-and-user-data](../036-amis-and-user-data/README.md)). |

## 🟢 Level 1 - Beginner: the basics

### How EC2 works under the hood

A real server sits in an AWS data centre. AWS runs a very thin hypervisor on it called **Nitro**. The hypervisor carves the physical machine into several isolated virtual machines. Each of those is an instance.

What makes EC2 different from a normal virtual machine host:

1. **Nitro cards:** special hardware cards handle networking, EBS storage traffic and security. That leaves almost all the CPU and memory for your workload. It is also why EBS looks like a local disk but is really a network service.
2. **Multi-tenant isolation:** several customers share a physical host, but each instance is walled off by the hypervisor. If you want a whole host to yourself, there are Dedicated Hosts and bare-metal types (`.metal`).
3. **A control plane:** when you ask for an instance, a scheduler (the "placement" system) finds a host in your chosen AZ that has space of that type, attaches your disk and network card, and boots it.

What happens when you click "Launch instance":

1. You pick an AMI, instance type, network (subnet), security group, key pair, and storage.
2. EC2 checks your permissions (IAM) and your quotas (see [012-iam-fundamentals](../../02-iam-and-identity/012-iam-fundamentals/README.md) for IAM ideas).
3. The placement system picks a physical host in the AZ of your subnet.
4. A root EBS volume is created from the AMI's snapshot and attached.
5. A network interface is created in your subnet with a private IP (and a public IP if you asked for one).
6. The instance boots. The state goes `pending` then `running`.
7. The guest OS starts. If you supplied user data, a boot agent (cloud-init) runs it once.
8. Two **status checks** begin: a system check (AWS hardware side) and an instance check (your OS side).

### The instance lifecycle

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> running
    running --> stopping
    stopping --> stopped
    stopped --> pending: start
    running --> shuttingdown: terminate
    stopped --> shuttingdown: terminate
    shuttingdown --> terminated
    running --> stopping: hibernate or stop
```

| State | Compute billed? | Disk billed? | Notes |
|---|---|---|---|
| pending | No | Starts | Getting ready. |
| running | Yes (per second) | Yes | Normal. |
| stopping / stopped | No | Yes (EBS) | RAM is lost. Private IP stays; public IP changes unless Elastic IP. |
| shutting-down / terminated | No | Root disk deleted by default | Gone for good. Stays visible about an hour. |

**Stop vs reboot vs terminate vs hibernate**

| Action | What it does | Keeps data on EBS | Keeps RAM | Public IP |
|---|---|---|---|---|
| Reboot | Soft restart, same host | Yes | No | Same |
| Stop / Start | Shut down; start usually moves to a new host | Yes | No | Changes (unless Elastic IP) |
| Hibernate | Saves RAM to the encrypted root disk, then stops | Yes | Yes | Changes |
| Terminate | Deletes the instance | Root: deleted by default | No | Released |

Instance store data is lost on stop, hibernate or terminate.

### The pieces of a launch

```text
        +----------------------------+
        |        Your instance       |
        |  AMI (OS image)            |
        |  Instance type (size)      |
        |  Root EBS volume (+ extra) |
        |  ENI -> private IP         |
        |  Security group            |
        |  IAM role (instance profile)|
        |  Key pair / SSM            |
        |  User data (first boot)    |
        +----------------------------+
```

Each piece is its own topic in this section:

- AMIs and user data: [036-amis-and-user-data](../036-amis-and-user-data/README.md)
- Sizes and prices: [035-instance-types-and-purchasing-options](../035-instance-types-and-purchasing-options/README.md)
- Disks: [037-ebs-volumes](../037-ebs-volumes/README.md)
- Safe login: [039-ssm-session-manager](../039-ssm-session-manager/README.md)

### Regions, AZs and where your instance lives

An instance lives in **one subnet**, which lives in **one AZ**. It cannot move between AZs. To "move" it you make an AMI or snapshot and launch a new copy in another AZ. That fact drives almost every high-availability design: run **several instances in several AZs** behind a load balancer.

### Networking basics for an instance

- It gets a **private IPv4** address from its subnet. This is stable until the instance is terminated.
- It gets a **public IPv4** only if the subnet auto-assigns one or you ask for it. Public IPv4 addresses are charged hourly since February 2024, even when attached to a running instance. Check the VPC pricing page for the current rate.
- An **Elastic IP** is a public IPv4 you keep. You pay for it whether attached or not.
- It can also have an **IPv6** address (no per-address charge).
- Inbound traffic must pass the **security group**. The default is deny all in, allow all out.

For VPC details see [021-vpc](../../03-networking-vpc/021-vpc/README.md) and the sibling topics around it.

### Hands-on lab (one small lab, about 10 minutes)

**Region used throughout: `us-east-1` (N. Virginia).** Change it if you prefer.

**Cost:** a `t3.micro` or `t4g.micro` costs a fraction of a cent per hour. Accounts created after mid-2025 use the newer Free Tier (a credit-based "free plan" for the first six months, or a paid plan with credits). Older accounts may have the 750 hours per month, 12-month offer. Check the Billing console to see which applies to you. Either way, terminate at the end.

**Goal:** launch one Linux server, connect without opening SSH, run a command, then delete it.

#### Console steps

1. Sign in and set the Region (top-right) to **US East (N. Virginia) us-east-1**.
2. Open **EC2** then **Instances** then **Launch instances**.
3. **Name:** `my-first-ec2`.
4. **AMI:** choose **Amazon Linux 2023** (the default Quick Start). Amazon Linux 2 has reached end of support, so do not choose it for new work.
5. **Instance type:** a free-tier-eligible type, usually `t3.micro` (or `t4g.micro`, Arm, if you pick an Arm AMI).
6. **Key pair:** choose **Proceed without a key pair** (we will use Session Manager). If you want SSH, create a key pair and keep the file safe.
7. **Network settings:** keep the default VPC and subnet. For the security group choose **Create** and **remove all inbound rules** (nothing open to the world).
8. **Advanced details** then **IAM instance profile:** pick a role that has the `AmazonSSMManagedInstanceCore` policy (create one in IAM if needed: trusted entity EC2, attach that policy). This lets Session Manager work.
9. Leave storage at the default (8 GiB gp3).
10. Click **Launch instance**.

#### CLI steps

Find the latest Amazon Linux 2023 AMI by asking the public SSM parameter (this avoids hard-coding an AMI id):

```bash
aws ec2 describe-instances --help | head -5   # offline sanity check that the CLI is installed

AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --region us-east-1 \
  --query 'Parameter.Value' --output text)
echo $AMI_ID
```

Create a security group with no inbound rules and launch the instance (replace the subnet and profile with yours):

```bash
SG_ID=$(aws ec2 create-security-group \
  --group-name my-first-sg \
  --description "no inbound" \
  --vpc-id vpc-0abc1234def567890 \
  --query GroupId --output text)

aws ec2 run-instances \
  --image-id "$AMI_ID" \
  --instance-type t3.micro \
  --security-group-ids "$SG_ID" \
  --subnet-id subnet-0abc1234def567890 \
  --iam-instance-profile Name=my-ssm-profile \
  --metadata-options HttpTokens=required \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=my-first-ec2}]' \
  --count 1
```

Wait until it is running, then check status:

```bash
aws ec2 wait instance-running --instance-ids i-0123456789abcdef0
aws ec2 describe-instance-status --instance-ids i-0123456789abcdef0
```

#### Connect

Console: select the instance, click **Connect**, tab **Session Manager**, **Connect**. (Or use **EC2 Instance Connect** if you opened port 22.)

CLI (needs the Session Manager plugin installed locally):

```bash
aws ssm start-session --target i-0123456789abcdef0
```

Inside the session:

```bash
whoami
cat /etc/os-release | head -3
curl -s -H "X-aws-ec2-metadata-token: $(curl -s -X PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 60')" http://169.254.169.254/latest/meta-data/instance-id
```

✅ **You should see:**

- State `running` and status checks `2/2 passed` (it takes about 1 to 2 minutes).
- `whoami` prints `ssm-user`.
- `os-release` shows `Amazon Linux 2023`.
- The metadata call prints your instance id, like `i-0123456789abcdef0`.

**What just happened?**

1. EC2 picked a host in one AZ and booted the AMI.
2. The SSM Agent (pre-installed on Amazon Linux) called out to the Systems Manager service over HTTPS and registered the instance. No inbound port was needed.
3. Your session was a secure tunnel through that same outbound connection.
4. The metadata call used **IMDSv2**: first you get a short-lived token with a PUT request, then use it. This blocks many server-side request forgery attacks.

Clean up is at the end of this page.

## 🟡 Level 2 - Practitioner: using it for real

### Launch settings that matter

| Setting | Options | Advice |
|---|---|---|
| AMI | AWS, Marketplace, your own | Use current AL2023 / Ubuntu LTS / Windows Server, or a hardened golden AMI. |
| Instance type | See [035](../035-instance-types-and-purchasing-options/README.md) | Start with a general-purpose type; measure; resize. |
| Subnet | Public or private | Put servers in **private** subnets unless they must be reachable directly. |
| Public IP | Auto / none / Elastic | Avoid when you can (cost and exposure). Use a load balancer or NAT. |
| Security group | One or more | Allow only the ports needed, from specific sources (another security group is best). |
| IAM role | Instance profile | Always use a role, never long-lived access keys on the box. |
| Storage | EBS gp3 default | See [037](../037-ebs-volumes/README.md). Encrypt volumes. |
| Metadata options | IMDSv2 required | Set `HttpTokens=required` and hop limit 1 (2 for containers). |
| Termination protection | On/off | Turn on for important single servers. |
| Shutdown behaviour | stop or terminate | Default is stop. |
| Placement group | Cluster / spread / partition | Cluster = low latency, spread = isolate failures, partition = big distributed systems. |
| Tenancy | Shared / dedicated | Dedicated only for compliance or licensing. |

### CPU credits and burstable types (T family)

`t3`, `t4g` and similar run on a **baseline** share of the CPU and earn **credits** while idle. They spend credits when they burst. If credits run out:

- In **standard** mode the instance is throttled to baseline.
- In **unlimited** mode (the default for T3 and T4g) it keeps bursting and you pay a small surcharge per vCPU-hour above baseline.

Watch the `CPUCreditBalance` metric in CloudWatch. If it is always near zero, move to an `m` type.

### Metadata service (IMDS) and IAM roles

The instance gets temporary credentials from the metadata service for its attached role. The AWS SDK and CLI use them automatically. They rotate every few hours.

Rule of thumb:

- Require **IMDSv2**. IMDSv1 (a plain GET) is considered unsafe. New AMIs and the console default push toward IMDSv2 only. Set an account-level default if your organisation wants it everywhere (documented in the EC2 console under Settings, "Data protection and security").
- Give the role **least privilege**: only the S3 bucket or queue that this server needs.

### Mini scenario 1: a web server with a bootstrap script

Goal: an Apache server that shows a hostname page. Pass this as **user data** (it runs once at first boot as root):

```bash
#!/bin/bash
dnf install -y httpd
systemctl enable --now httpd
echo "Hello from $(hostname -f)" > /var/www/html/index.html
```

Launch with an extra inbound rule on port 80 from your IP only:

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-0123456789abcdef0 \
  --protocol tcp --port 80 --cidr 203.0.113.25/32
```

Open `http://<public-ip>` in a browser. If it hangs, follow the troubleshooting table below.

### Mini scenario 2: resize a server

The app is slow. CloudWatch shows CPU at 95%. You can change the size:

1. **Stop** the instance (EBS-backed only).
2. **Actions** then **Instance settings** then **Change instance type**.
3. **Start** it again.

```bash
aws ec2 stop-instances --instance-ids i-0123456789abcdef0
aws ec2 wait instance-stopped --instance-ids i-0123456789abcdef0
aws ec2 modify-instance-attribute --instance-id i-0123456789abcdef0 \
  --instance-type "{\"Value\": \"m7i.large\"}"
aws ec2 start-instances --instance-ids i-0123456789abcdef0
```

Notes: you can only move to a type that the AMI supports (for example x86 to x86, Arm to Arm; a drivers check for ENA and NVMe applies on older AMIs). Expect a public IP change unless you use an Elastic IP.

### Mini scenario 3: query your fleet from the CLI

```bash
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" "Name=tag:Env,Values=dev" \
  --query 'Reservations[].Instances[].[InstanceId,InstanceType,PrivateIpAddress,Placement.AvailabilityZone]' \
  --output table
```

Tag everything (`Env`, `Owner`, `CostCenter`). Tags drive cost reports and automation.

### Integrations

| Service | How it connects to EC2 |
|---|---|
| IAM | Instance profiles give servers temporary credentials. |
| VPC / security groups | Network placement and firewalling. |
| EBS and snapshots | Disks and backups: [037](../037-ebs-volumes/README.md), [038](../038-ebs-snapshots/README.md). |
| Elastic Load Balancing | Spread traffic over many instances. |
| Auto Scaling | Grow and shrink a fleet: [041](../041-auto-scaling-groups/README.md). |
| Systems Manager | Patching, sessions, inventory: [039](../039-ssm-session-manager/README.md). |
| CloudWatch | CPU, network, disk metrics; alarms; logs through the agent. |
| EventBridge | React to state changes ("instance terminated"). |
| Secrets Manager / Parameter Store | Fetch config and secrets at runtime using the role. |

### Monitoring

- **Default metrics (every 5 minutes):** CPUUtilization, NetworkIn/Out, DiskReadOps, StatusCheckFailed. Turn on **detailed monitoring** for 1-minute data (extra cost).
- **Memory and disk space are not sent by default.** Install the **CloudWatch agent** to publish them.
- **Status checks:** System check failure = AWS hardware problem (stop/start moves you to a new host; or set a CloudWatch alarm with an auto-recover action). Instance check failure = your OS (look at the console output and screenshot).

```bash
aws ec2 get-console-output --instance-id i-0123456789abcdef0 --latest --output text
```

### Pricing model basics

You pay for:

- **Compute:** per second (60 s minimum on Linux; per second for most Windows too) while `running`. Rates depend on type, Region and purchase option (see [035](../035-instance-types-and-purchasing-options/README.md)).
- **EBS:** per GB-month provisioned (plus IOPS/throughput above baseline for some types), even when the instance is stopped.
- **Public IPv4 addresses:** hourly charge per address.
- **Data transfer:** inbound free; outbound to the internet and across AZs/Regions is charged. Same-AZ private traffic is free.
- **Extras:** snapshots, load balancers, NAT gateways, detailed monitoring, licences (Windows, SQL Server, RHEL).

Levers: right-size, stop non-production at night, use Savings Plans or Spot, move to Graviton (Arm) types, delete unattached volumes and Elastic IPs.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Connection timed out` on SSH/HTTP | Security group closed, no public IP, route table has no internet gateway, or a network ACL block | Check the security group source, subnet route to an internet gateway, and public IP. Use Reachability Analyzer ([033](../../03-networking-vpc/033-vpc-flow-logs-and-reachability-analyzer/README.md)). |
| `Permission denied (publickey)` | Wrong key or user name | Amazon Linux user is `ec2-user`, Ubuntu is `ubuntu`. Check file permission `chmod 400 key.pem`. |
| `UNPROTECTED PRIVATE KEY FILE` | Key file too open | `chmod 400 my-key.pem`. |
| Not in Session Manager list | No instance profile, no outbound path, agent not running | Attach `AmazonSSMManagedInstanceCore`; make sure the instance reaches the SSM endpoints (internet/NAT or VPC endpoints). |
| `InsufficientInstanceCapacity` | AWS has no capacity for that type in that AZ right now | Try another AZ, another size/family, or wait; use On-Demand Capacity Reservations for must-have capacity. |
| `VcpuLimitExceeded` | Service quota for vCPUs reached | Request a quota increase in Service Quotas. |
| `Client.UnauthorizedOperation` | IAM user lacks permission | Read the decoded message; fix the policy. |
| Status check 1/2 failed | OS crash, full disk, bad fstab | Console output, attach the volume to a helper instance and fix. |
| Instance terminated by itself | Spot interruption, ASG replacement, or shutdown behaviour = terminate | Check CloudTrail and the state-reason message. |

## 🔴 Level 3 - Architect: designing with it

### Core design patterns

1. **Stateless fleet behind a load balancer:** instances hold no unique data. Any can be killed and replaced. Config comes from an AMI plus user data; state lives in S3, RDS, DynamoDB, ElastiCache.
2. **Golden AMI pipeline:** bake OS patches and agents into an AMI (EC2 Image Builder), then roll it out with an Auto Scaling group.
3. **Immutable deployment:** never patch in place; replace instances using instance refresh or blue/green.
4. **Pets vs cattle:** a "pet" (single hand-built server) needs backups and recovery steps. "Cattle" (fleet) needs automation. Aim for cattle.
5. **Private by default:** instances in private subnets; outbound through NAT or VPC endpoints; inbound only via load balancers; admin only via Session Manager.

### Placement and failure domains

| Placement | What it does | Choose when |
|---|---|---|
| Spread across AZs | One group of instances in 2-3 AZs | Almost always, for HA. |
| Cluster placement group | Packs instances close in one AZ | HPC, tightly coupled, need 10-100 Gbps low latency. |
| Spread placement group | Each instance on distinct hardware (max 7 per AZ per group) | A few critical instances. |
| Partition placement group | Groups of racks; failures stay in one partition | Hadoop, Cassandra, Kafka. |

### Trade-offs: how to run compute on AWS

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| EC2 (self-managed) | Full control, any OS, any software, GPUs, special networking, many purchase options | You patch and scale it | Legacy apps, licensed software, custom kernels, large steady workloads |
| EC2 + Auto Scaling | Elastic, self-healing | More to design | Web tiers with variable load |
| ECS/EKS on EC2 | Container density, control over nodes | Cluster ops | Container platforms at scale |
| Fargate | No servers to manage | Higher per-unit price, fewer knobs | Small teams, spiky containers |
| Lambda | No servers, scale to zero | 15-minute limit, different model | Event-driven, short tasks |
| Elastic Beanstalk | Simple deploy of web apps | Less flexible ([042](../042-elastic-beanstalk/README.md)) | Quick PaaS style |
| Lightsail | Very simple, fixed monthly price | Limited features | Tiny sites |

### High availability, DR and SLA

- A **single instance** is a single point of failure. AWS publishes an SLA for EC2 at the Region level (Region-level uptime commitment, 99.99%) and an instance-level SLA of 99.5% for a single instance in some cases. Read the current SLA page for exact terms and credits.
- To be highly available: **at least two instances in two AZs** behind a load balancer, with health checks and an Auto Scaling group that replaces failures.
- **Auto Recovery:** a CloudWatch alarm on `StatusCheckFailed_System` with the `recover` action, or the simplified automatic recovery that many current types enable by default, restarts the instance on new hardware keeping its ID, IPs and EBS.
- **DR patterns (cheap to costly):** backup and restore (snapshots/AMIs copied cross-Region), pilot light (minimal copy running), warm standby (scaled-down copy), multi-site active/active. Tools: AWS Backup, EBS snapshots ([038](../038-ebs-snapshots/README.md)), AWS Elastic Disaster Recovery.
- **Capacity for DR:** during a Regional event everyone launches at once. Reserve capacity (On-Demand Capacity Reservations) in the DR Region if the RTO is tight.

### Security and IAM

- **Instance role, least privilege.** Scope resources, add conditions. Avoid `*` actions.
- **IMDSv2 only.** Hop limit 1 unless containers need 2.
- **No inbound SSH/RDP from `0.0.0.0/0`.** Use Session Manager or EC2 Instance Connect Endpoint (private SSH without public IPs).
- **Encrypt EBS** by default (account-level setting) with a KMS key.
- **Patch** with Systems Manager Patch Manager or by rebuilding images.
- **Security groups reference other security groups** (for example "app tier accepts port 8080 from the ALB's security group") rather than IP ranges.
- **Detection:** GuardDuty (threat detection), Inspector (vulnerabilities), CloudTrail (API audit), Config (drift).
- **Nitro Enclaves / confidential computing** for highly sensitive processing.

### Networking

- Each instance type has a **network bandwidth** limit and a maximum number of ENIs and IPs.
- **Enhanced networking** (ENA) is standard on Nitro. **EFA** (Elastic Fabric Adapter) is for HPC and ML.
- Cross-AZ traffic costs money in both directions; design chatty tiers to stay in one AZ where HA allows.
- Public IPv4 costs add up; use IPv6, load balancers, and private subnets with VPC endpoints ([030](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)).

### Cost levers

| Lever | Typical effect |
|---|---|
| Right-size (Compute Optimizer) | Often 20-40% on over-provisioned fleets |
| Graviton (Arm) types | Often cheaper per unit of work; test your software first |
| Savings Plans / Reserved | Big discount for steady use ([035](../035-instance-types-and-purchasing-options/README.md)) |
| Spot | Large discount for interruptible work |
| Schedule non-prod off | Stop at night and weekends |
| gp3 instead of gp2 | Cheaper and tunable |
| Delete unused volumes, snapshots, EIPs | Silent waste |

(Percentages are rules of thumb. Use Cost Explorer and the pricing pages for real figures.)

### Quotas and limits to know

- **Running On-Demand vCPUs per Region** are limited by instance-family groups (Standard A/C/D/H/I/M/R/T/Z, F, G/VT, P, Inf, X, and so on). New accounts start low. Request increases in Service Quotas early.
- **Elastic IPs per Region** default is small (5 by default).
- **Security groups per ENI** (default 5), **rules per group** (default 60 in, 60 out).
- **API throttling:** EC2 API calls are rate limited. Use exponential backoff.
- **EBS volumes per instance** depend on type (often 28 attachments on Nitro, shared with ENIs).

### When NOT to use EC2

- Short event-driven code: Lambda.
- Containers where you do not want node ops: Fargate or EKS Auto Mode.
- A simple static site: S3 plus CloudFront.
- A relational database: RDS or Aurora (unless you need an unsupported engine or OS access).
- A tiny hobby site on a flat fee: Lightsail.

### Alternatives and other clouds

| AWS | GCP | Azure |
|---|---|---|
| EC2 | Compute Engine | Virtual Machines |
| AMI | Machine image / custom image | Managed image / Compute Gallery |
| Auto Scaling group | Managed Instance Group | Virtual Machine Scale Set |
| Spot Instances | Spot VMs | Spot VMs |
| Instance profile | Service account on VM | Managed identity |
| Security group | Firewall rules / tags | NSG (Network Security Group) |

### Anti-patterns

- Putting long-lived access keys in the instance or in code.
- Running a single production server with no backups and no alarm.
- Opening SSH/RDP to the world.
- Hand-patching servers one at a time (drift, impossible to reproduce).
- Treating instance store as durable.
- Ignoring quotas until launch day.
- Oversizing "just in case" and never reviewing.
- Using the default VPC for production.

## 🌍 Real-world example

**Company:** a small ticketing site expecting a big sale on Friday.

**Starting point:** one `m5.large` in `us-east-1a` running the web app and a local MySQL. It handles 200 requests per second. Friday expects 2,000.

**Problems:** one AZ, one server, database on the same disk, public SSH open.

**Redesign:**

```mermaid
flowchart LR
    U[Users] --> ALB[Application Load Balancer]
    ALB --> A1[EC2 web 1a]
    ALB --> A2[EC2 web 1b]
    ALB --> A3[EC2 web 1c]
    A1 --> DB[(RDS Multi-AZ)]
    A2 --> DB
    A3 --> DB
    ASG[Auto Scaling group] -.manages.-> A1
    ASG -.manages.-> A2
    ASG -.manages.-> A3
```

**Reasoning with numbers:**

- Each web instance (`c7g.large`, Arm) handles about 400 requests per second. Target 2,000 means 5 instances plus 50% headroom, so 8 at peak.
- Auto Scaling runs 3 normally (one per AZ), scaling to 8-10 on a CPU target of 50%.
- Database moved to RDS Multi-AZ, so web servers are stateless.
- Cost view: 3 baseline instances on a Compute Savings Plan, with burst on On-Demand. Baseline is cheaper than the old oversized server on a per-request basis.
- Security: servers in private subnets, ALB in public subnets, Session Manager for admin, IMDSv2, encrypted volumes.

**Result:** the sale peaks at 2,300 requests per second; scaling adds 4 instances in about 5 minutes; no downtime. Cost for the sale day is small because extra instances live only for hours.

## 🧹 Clean up

Do this after the lab, or you keep paying.

```bash
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0
aws ec2 wait instance-terminated --instance-ids i-0123456789abcdef0
aws ec2 delete-security-group --group-id sg-0123456789abcdef0
```

Then check:

1. **EC2** then **Volumes**: no leftover `available` volumes.
2. **Elastic IPs:** release any you allocated (`aws ec2 release-address --allocation-id eipalloc-0123456789abcdef0`).
3. IAM role and instance profile you created for the lab (optional, free).
4. Billing console: confirm no running instances remain in any Region.

## ⚠️ Common mistakes

- **Forgetting to terminate** and seeing a surprise bill.
- **Confusing stop with terminate.** Terminate is permanent.
- **Expecting the public IP to stay** after a stop/start.
- **Using the wrong login user** (`ec2-user` vs `ubuntu` vs `Administrator`).
- **Storing data on instance store** and losing it.
- **Opening port 22 to `0.0.0.0/0`.**
- **Launching in the wrong Region** and then not finding the instance.
- **Choosing a type too small for the workload** and blaming the app.
- **Ignoring CPU credits** on T-family instances.
- **No tags,** so nobody knows who owns the server.

## ✅ Check yourself

**Beginner**

1. What is the difference between stopping and terminating an instance?
2. What is an AMI?
3. Which part of the setup controls who can connect on port 80?

**Architect**

4. Your app on one EC2 instance must survive an AZ outage. What changes?
5. A server needs to read one S3 bucket. How do you give it access without storing keys?

<details>
<summary>Answers</summary>

1. Stop shuts the machine down but keeps the instance and its EBS disks (you pay only for storage). Terminate deletes the instance and, by default, its root volume.
2. A saved image of a disk (OS plus software) that an instance boots from.
3. The security group (and, at subnet level, the network ACL).
4. Run at least two instances in different AZs behind a load balancer, managed by an Auto Scaling group, with state moved to a Multi-AZ managed service.
5. Attach an IAM role through an instance profile with a least-privilege policy for that bucket. The SDK fetches temporary credentials from the metadata service.
</details>

## 🎤 Interview questions

<details>
<summary>1. Explain EC2 purchase options at a high level.</summary>

On-Demand (pay by the second, no commitment), Savings Plans and Reserved Instances (commit for 1 or 3 years for a discount), Spot (spare capacity, large discount, can be interrupted with a 2-minute warning), Dedicated Hosts/Instances (single-tenant), and Capacity Reservations (guarantee capacity). See topic 035.
</details>

<details>
<summary>2. What is the difference between EBS-backed and instance store-backed storage?</summary>

EBS is network storage that persists independently of the instance. Instance store is local, fast and ephemeral: lost on stop, hibernate, terminate or host failure.
</details>

<details>
<summary>3. Why use IMDSv2?</summary>

It needs a session token obtained with a PUT request, which protects against SSRF (server-side request forgery) and misconfigured proxies leaking role credentials.
</details>

<details>
<summary>4. How do you make a single EC2 workload highly available?</summary>

Multiple instances across at least two AZs, behind a load balancer, in an Auto Scaling group with health checks, with state in managed Multi-AZ services.
</details>

<details>
<summary>5. An instance in a public subnet is unreachable from the internet. What do you check?</summary>

Public IP assigned, route table has a route to an internet gateway, security group inbound rule, network ACL both directions, OS firewall, and that the service is listening.
</details>

<details>
<summary>6. What is the Nitro System?</summary>

AWS's platform of dedicated hardware cards plus a light hypervisor that offloads networking, storage and security, giving near bare-metal performance and stronger isolation.
</details>

## 📚 Official docs

- [What is Amazon EC2?](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [EC2 instance lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)
- [Instance metadata and IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [Amazon EC2 pricing](https://aws.amazon.com/ec2/pricing/)
- [AWS Free Tier](https://aws.amazon.com/free/)
- [EC2 SLA](https://aws.amazon.com/compute/sla/)

## 🔗 Related topics

- Previous: [033-vpc-flow-logs-and-reachability-analyzer](../../03-networking-vpc/033-vpc-flow-logs-and-reachability-analyzer/README.md)
- Next: [035-instance-types-and-purchasing-options](../035-instance-types-and-purchasing-options/README.md)
- Related: [036-amis-and-user-data](../036-amis-and-user-data/README.md), [037-ebs-volumes](../037-ebs-volumes/README.md), [039-ssm-session-manager](../039-ssm-session-manager/README.md), [041-auto-scaling-groups](../041-auto-scaling-groups/README.md)
