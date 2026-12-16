# 049. Amazon EFS and Amazon FSx

> EFS and FSx are managed shared file systems you mount like a network drive. EFS is simple elastic NFS for Linux. FSx offers four specialised file systems (Windows, Lustre, NetApp ONTAP, OpenZFS).

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~65 min | **Cost to practice:** EFS: cents for a few hours with tiny data plus a small EC2 instance. FSx file systems have a minimum size and hourly cost, so only try them briefly (delete at the end; check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Think of **a shared office filing room with network access**.

Imagine 50 staff in different offices who all need the same set of folders. A **shared drive** is that room: everyone opens the same folder, sees the same files, and when one person saves, the others see the change.

- **EFS** is a **standard shared drive that grows by itself**. You never say how big it is. You pay for the pages stored. Perfect for Linux machines that need a common folder.
- **FSx** is a set of **specialist rooms**, each built for a special job:
  - a **Windows room** that speaks the Windows sharing language and knows your company directory (FSx for Windows File Server),
  - a **race-track room** for huge parallel number-crunching (FSx for Lustre),
  - a **multi-language room** that serves Windows, Linux and block clients and has advanced copying tools (FSx for NetApp ONTAP),
  - a **fast Linux room with instant snapshots and clones** (FSx for OpenZFS).

| Filing room analogy | AWS term |
|---|---|
| The shared drive everyone mounts | A **file system** (EFS or FSx) |
| Doors in each building to reach the room | **Mount targets** (EFS) or **network interfaces** (FSx) |
| The language the room speaks (NFS, SMB) | The **protocol** |
| Instant photo of the room | **Snapshot** or **backup** |
| Room that grows without asking | **EFS elastic storage** |
| Room that must be sized in advance | **FSx storage capacity** |
| Archive cupboard for old files inside the room | **EFS Infrequent Access/Archive** or **FSx capacity pool tiering** |

> 💡 **Where the analogy breaks:** a real shared drive is "just there". AWS file systems live inside a VPC, so you must give the clients a network route and allow the right ports in security groups, or they cannot connect.

---

## 🤔 Why does this exist?

- **Many servers need the same files at the same time:** web servers sharing uploads, analysts sharing datasets, CI workers sharing caches, containers sharing state.
- **EBS cannot do it** (an EBS volume attaches to one instance at a time in most cases) and **S3 is not a file system** (no POSIX file semantics, no locking, no in-place edits).
- **Lift-and-shift needs file protocols.** Existing apps expect NFS or SMB shares, not object APIs.
- **Running your own file servers is painful:** capacity planning, patching, failover, backups. Managed services remove that.
- **Specialised workloads** (HPC, Windows apps with Active Directory, enterprise NAS migrations) need specialised file systems.

---

## ⚡ In one minute

- **EFS = managed NFS (Network File System) for Linux.** Elastic: no capacity to set. Regional (multi-AZ) or One Zone.
- Throughput modes: **Elastic** (recommended default), **Provisioned**, **Bursting**. Performance mode: **General Purpose** (recommended). Max I/O is a previous-generation mode.
- Storage classes: **Standard**, **Infrequent Access**, **Archive**, plus One Zone variants. Lifecycle management moves cold files automatically.
- **FSx = four managed file systems:** **Windows File Server** (SMB), **Lustre** (HPC), **NetApp ONTAP** (multiprotocol), **OpenZFS** (NFS).
- All run in your **VPC**; you mount over the network and control access with **security groups** (and IAM, POSIX permissions, or Active Directory depending on type).
- EFS charges for **GB stored per month by class** plus **throughput**, with no minimum. FSx charges for **provisioned capacity, throughput, IOPS and backups**.
- EFS and FSx for Windows/ONTAP can be accessed from **on-premises** over Direct Connect or VPN.
- Rule of thumb: **EFS first** for Linux sharing; **FSx** when you need SMB/Active Directory, HPC speed, NetApp features, or ZFS features.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **File system** | A shared folder tree with paths, permissions and locking |
| **NFS** | Network File System, the standard sharing protocol for Linux and Unix |
| **SMB** | Server Message Block, the standard sharing protocol for Windows (also called CIFS) |
| **POSIX** | The set of file rules Linux expects (owners, permissions, locks) |
| **Mount / mount target** | Attach the file system to a folder on your server; EFS gives one network endpoint per AZ called a mount target |
| **Regional / One Zone (EFS)** | Data stored across multiple AZs, or in only one AZ |
| **Throughput mode** | How read/write speed is provided: Elastic, Provisioned, or Bursting |
| **Performance mode** | General Purpose (low latency) or Max I/O (older, highly parallel) |
| **Lifecycle management** | Moves files untouched for N days to cheaper storage classes |
| **Access point (EFS)** | An application-specific entry into the file system with a fixed user and root directory |
| **amazon-efs-utils / mount helper** | A package that mounts EFS with encryption in transit and good defaults |
| **Active Directory (AD)** | Microsoft's directory service used for Windows logins and permissions |
| **Lustre** | A parallel file system used for high performance computing |
| **ONTAP** | NetApp's storage operating system with snapshots, replication and tiering |
| **OpenZFS** | A file system known for snapshots, clones and data integrity |
| **Deployment type** | The shape of an FSx file system: Single-AZ, Multi-AZ, scratch, persistent |
| **IOPS** | Input/output operations per second: how many small reads/writes per second |
| **Throughput** | How many MB or GB per second move through the file system |
| **Capacity pool / tiering** | Cheaper storage tier inside FSx for infrequently used data |
| **Backup** | A copy of the file system stored by the service (or AWS Backup) |

---

## 🟢 Level 1 - Beginner: the basics

### Block, file, object: which one do I need?

| Question | Block (EBS) | File (EFS / FSx) | Object (S3) |
|---|---|---|---|
| How is it used? | Like a disk attached to one server | Like a shared folder mounted by many servers | Web requests by key |
| Multiple servers at once? | Mostly no (Multi-Attach is special) | **Yes** | Yes |
| Edit part of a file? | Yes | **Yes** | No, replace whole object |
| File locks, permissions? | Through the OS file system | **Yes** (POSIX or Windows) | No |
| Scale | Per volume (up to tens of TB) | Petabytes (EFS elastic) | Effectively unlimited |
| Price per GB | Mid | Highest | Lowest |

### How EFS works under the hood (the mental model)

1. You create a **file system**. AWS reserves a logical namespace; no capacity is carved out.
2. In each AZ where you want access, AWS creates a **mount target**: a network interface with a private IP in a subnet of your VPC. Clients connect to the mount target on **TCP port 2049** (NFS).
3. Your Linux server runs `mount` (or the **mount helper**) which opens an NFSv4.1 session to the mount target. From then on it sees a normal folder.
4. When you write a file, the data is stored **redundantly across multiple AZs** (for Regional file systems) before the write is acknowledged. That is why writes cost a bit more latency than a local disk, around a couple of milliseconds.
5. Many servers can mount the same file system. NFS provides **close-to-open consistency**: if one client closes a file and another opens it afterwards, the second sees the changes. Locks (advisory) are supported.
6. **Storage grows and shrinks automatically** as you add or delete files. You pay for what you use.

```mermaid
flowchart LR
    subgraph AZa["Availability Zone a"]
    EC2a["EC2 / container"] --> MTa["Mount target"]
    end
    subgraph AZb["Availability Zone b"]
    EC2b["EC2 / container"] --> MTb["Mount target"]
    end
    MTa --> EFS["EFS file system<br/>data stored across AZs"]
    MTb --> EFS
```

Why designed this way? NFS is the long-standing Linux sharing protocol, so existing apps just work. Spreading data across AZs makes it highly durable, and elasticity removes capacity planning.

### EFS essentials

| Item | Detail |
|---|---|
| **Protocol** | NFS v4.1 and v4.0, Linux (and Unix) clients. Windows instances do not mount EFS natively (use FSx for Windows) |
| **Types** | **Regional** (multi-AZ, recommended for production) and **One Zone** (single AZ, cheaper) |
| **Storage classes** | **Standard** (SSD, low latency), **Infrequent Access (IA)**, **Archive**, and One Zone equivalents. First-byte latency for IA and Archive is tens of milliseconds |
| **Throughput modes** | **Elastic** (recommended; scales automatically, pay per GB transferred), **Provisioned** (you set MiB/s), **Bursting** (scales with stored size) |
| **Performance mode** | **General Purpose** (default and recommended). Max I/O is older, higher latency, and not available with Elastic throughput or One Zone |
| **Encryption** | At rest (on by default in the console, KMS), in transit (TLS via the mount helper) |
| **Access control** | Security groups, NFS client permissions (POSIX), IAM authorization, EFS access points, and file system policy |
| **Reach** | Works from EC2, ECS, EKS, Fargate, Lambda, and on-premises (Direct Connect or VPN) |

The AWS documentation gives approximate performance for Regional file systems with General Purpose mode and Elastic throughput: about 1 ms read and 2.7 ms write latency, and very high aggregate throughput and IOPS limits per file system, with per-client limits around 1,500 MiB/s for current clients. These are maxima under good conditions; verify on the performance page.

### First hands-on: create an EFS file system and mount it on two servers

**Cost:** EFS storage for a few KB is nearly free. The EC2 instances (use `t3.micro` or free-plan eligible types) cost a few cents per hour. Region: **us-east-1**. We assume you have a default VPC and know how to launch an EC2 instance (topic 034).

**Console steps**

1. Open **EFS**, **Create file system**, choose **Customize**.
2. Name `my-efs-123`. Type **Regional**. Keep **Automatic backups** on (this uses AWS Backup).
3. Lifecycle: leave the defaults (move to IA after 30 days, back to Standard on first access) or change as you wish. Performance mode: **General Purpose**. Throughput: **Elastic**.
4. Encryption: **enabled** (default key `aws/elasticfilesystem`).
5. Network: your default VPC; for each AZ, a mount target with a **security group** that allows **inbound TCP 2049 from your EC2 instances' security group**. (Create a security group `efs-sg` for this.)
6. Skip the file system policy for now. Create.
7. Launch two small EC2 instances (Amazon Linux 2023) in two different AZs.

**Mount on each instance** (connect with Session Manager or EC2 Instance Connect):

```bash
sudo dnf install -y amazon-efs-utils
sudo mkdir -p /mnt/efs
sudo mount -t efs -o tls fs-0123456789abcdef0:/ /mnt/efs

# Test: write on instance A
echo "hello from A" | sudo tee /mnt/efs/hello.txt

# Read on instance B
cat /mnt/efs/hello.txt
```

✅ **You should see** `hello from A` appear on instance B. Both servers see the same folder.

**Same with the CLI (create side)**

```bash
# Create the file system (Regional, elastic throughput, encrypted)
aws efs create-file-system \
  --creation-token my-efs-123 \
  --performance-mode generalPurpose \
  --throughput-mode elastic \
  --encrypted \
  --tags Key=Name,Value=my-efs-123 \
  --region us-east-1

# Create a mount target in one subnet (repeat for each AZ)
aws efs create-mount-target \
  --file-system-id fs-0123456789abcdef0 \
  --subnet-id subnet-0abc1234def567890 \
  --security-groups sg-0abc1234def567890 \
  --region us-east-1

aws efs describe-file-systems --region us-east-1
aws efs describe-mount-targets --file-system-id fs-0123456789abcdef0 --region us-east-1
```

(If any flag is rejected, run `aws efs create-file-system help`.)

**To make the mount permanent**, add a line to `/etc/fstab`:

```text
fs-0123456789abcdef0:/ /mnt/efs efs _netdev,noresvport,tls 0 0
```

**What just happened?**

- You created a file system with no size. It starts at 0 bytes and grows.
- Mount targets placed network endpoints in your subnets. The security group allowed NFS (2049).
- The mount helper set up an encrypted TLS tunnel to the mount target and mounted it like a folder.
- Two servers in different AZs shared one folder.

### FSx in one table

| Flavour | Protocol | Best for | Special feature |
|---|---|---|---|
| **FSx for Windows File Server** | SMB | Windows apps, home folders, IIS content, SQL Server shares | Active Directory integration, DFS namespaces, Multi-AZ, shadow copies |
| **FSx for Lustre** | Lustre client (POSIX) | HPC, ML training, media rendering, big simulations | Very high throughput and sub-millisecond latency; links to S3 |
| **FSx for NetApp ONTAP** | NFS, SMB, iSCSI (and more) | Moving NetApp NAS workloads, mixed Windows and Linux, DR with SnapMirror | NetApp features: snapshots, clones, tiering to capacity pool, replication |
| **FSx for OpenZFS** | NFS | Linux workloads moving from ZFS or on-premises NAS, low latency | Instant snapshots and clones, compression |

Which to start with? If the answer to "Windows and SMB?" is yes, FSx for Windows. If it is "Linux and sharing", **EFS**. If it is "supercomputer speed on temporary data", **Lustre**.

---

## 🟡 Level 2 - Practitioner: using it for real

### EFS in depth

#### Throughput modes

| Mode | How it works | Choose when |
|---|---|---|
| **Elastic** (recommended) | Scales up and down automatically. You pay for the data you read or write, with no burst credits | Spiky or unpredictable workloads, average-to-peak ratio of 5 percent or less |
| **Provisioned** | You set a fixed throughput; you pay for it | Steady, known throughput; average-to-peak ratio of 5 percent or more |
| **Bursting** | Baseline grows with stored size (50 KiB/s per GiB), with burst credits | Throughput that tracks the amount you store; watch for credit exhaustion |

You can switch modes, but after increasing Provisioned throughput or switching to Provisioned there is a 24-hour restriction on decreasing or switching back (from the EFS docs).

#### Performance mode

Use **General Purpose**. Max I/O is a previous-generation mode (higher per-operation latency), cannot be used with Elastic throughput, and is not available for One Zone file systems.

#### Storage classes and lifecycle management

| Class | Use | Notes |
|---|---|---|
| **Standard** | Active data | Lowest latency, SSD |
| **Infrequent Access (IA)** | Files not touched for a while | Cheaper per GB, per-GB read fee, tens of ms first-byte latency |
| **Archive** | Rarely accessed | Cheapest, per-GB read fee |
| **One Zone / One Zone-IA** | Single-AZ data you can re-create | About 47 percent less than Regional Standard (check pricing), single AZ risk |

**Lifecycle management** policies: after N days of no access transition to IA (and to Archive); and an optional **transition back to Standard on first access**. Files under a small size (a few KB) stay in Standard.

```bash
aws efs put-lifecycle-configuration \
  --file-system-id fs-0123456789abcdef0 \
  --lifecycle-policies TransitionToIA=AFTER_30_DAYS TransitionToArchive=AFTER_90_DAYS TransitionToPrimaryStorageClass=AFTER_1_ACCESS \
  --region us-east-1
```

(Allowed values for each policy are listed in `aws efs put-lifecycle-configuration help`.)

#### Access points: per-application entry doors

An **access point** forces a user ID, group ID, and root folder, so an app that thinks it owns `/` actually only sees `/app1`.

```bash
aws efs create-access-point --file-system-id fs-0123456789abcdef0 \
  --posix-user Uid=1001,Gid=1001 \
  --root-directory 'Path=/app1,CreationInfo={OwnerUid=1001,OwnerGid=1001,Permissions=750}' \
  --region us-east-1
```

Mount using the access point:

```bash
sudo mount -t efs -o tls,accesspoint=fsap-0123456789abcdef0 fs-0123456789abcdef0 /mnt/app1
```

#### IAM authorization and file system policy

You can require IAM identity for mounts: set a **file system policy** that allows `elasticfilesystem:ClientMount` and `ClientWrite` only to given roles, and add `-o tls,iam` to the mount options. You can also **enforce TLS** with a policy condition on `aws:SecureTransport`.

#### Backup and replication

- **Automatic backups** through **AWS Backup** (daily by default when enabled, retention 35 days default, adjustable).
- **EFS Replication** copies the file system to another Region (or the same Region) asynchronously for DR; the replica is read-only until you fail over.

### Containers, Lambda and Kubernetes

| Platform | How EFS is used |
|---|---|
| **ECS (EC2 and Fargate)** | Define an EFS volume in the task definition and mount it in containers |
| **EKS** | The **EFS CSI driver** provides persistent volumes with `ReadWriteMany` access |
| **Lambda** | Attach an EFS access point so functions can share larger or persistent files |
| **EC2** | `amazon-efs-utils` mount helper |

EFS is the common answer when containers on different nodes need the same writable folder.

### FSx in more detail

#### FSx for Windows File Server

- Fully managed **Windows Server** file shares over **SMB**, joined to **AWS Managed Microsoft AD** or your self-managed AD, with NTFS permissions.
- **Deployment types:** **Single-AZ** and **Multi-AZ** (a standby in another AZ with automatic failover, recommended for production).
- Storage types: **SSD** or **HDD**; **throughput capacity** chosen independently; supports **shadow copies** (previous versions) and **data deduplication**, **user quotas**, DFS namespaces, and backups.
- Use for: Windows home directories, department shares, IIS and .NET app content, SQL Server file shares.

#### FSx for Lustre

- A parallel file system for **high performance computing, machine learning and media**: hundreds of GB/s of throughput, millions of IOPS, sub-millisecond latencies.
- **Scratch** file systems: cheapest and fastest for temporary data, no replication, data lost if a file server fails. **Persistent** file systems: replicated within an AZ, for longer-lived data. (Persistent 2 is the current generation; check the docs for current types.)
- **S3 integration:** link a bucket as a **data repository**. Files appear lazily in Lustre when first read; results can be exported back to S3. Great for "pull a dataset from S3, crunch, write results back".
- Single AZ. Linux clients only, with the Lustre client installed.

#### FSx for NetApp ONTAP

- The full NetApp ONTAP file system as a managed service. **Multiprotocol:** NFS, SMB, and iSCSI (and NVMe over TCP) from the same system.
- Concepts: **file system** containing **storage virtual machines (SVMs)**, each with **volumes**. Features: snapshots, **FlexClone** instant clones, **SnapMirror** replication (including to and from on-premises NetApp), compression, deduplication, and **automatic tiering** of cold data to a lower-cost **capacity pool**.
- Multi-AZ and Single-AZ deployments. Management through the NetApp CLI, REST API and NetApp tools, as well as the AWS console and API.
- Use for: moving an existing NetApp NAS to AWS with no re-architecture, mixed Windows and Linux shares, enterprise DR.

#### FSx for OpenZFS

- Managed **OpenZFS** exposed over **NFS** (v3, v4, v4.1, v4.2), with very low latency and high IOPS.
- **Snapshots and clones** are instant and space efficient; data compression; Single-AZ and Multi-AZ deployment options.
- Use for: Linux apps moving from on-premises ZFS or NAS, developer environments needing quick clones, databases that want fast snapshot-based copies.

> FSx is evolving: newer deployment options and **intelligent tiering** capabilities have been added for some flavours. Always read the current FSx documentation before choosing sizes and deployment types.

### Mini scenario 1: shared uploads for a web fleet (EFS)

Three web servers behind an Application Load Balancer need a common `uploads/` folder.

1. Create a Regional EFS with Elastic throughput.
2. Mount it at `/var/www/uploads` on all instances via `fstab` in the **launch template user data** (so new Auto Scaling instances mount automatically).
3. Add an access point with fixed UID and root `/uploads`.
4. Lifecycle to IA after 30 days.

Better long-term design: store uploads in **S3** (cheaper, scalable) and use EFS only when the app truly needs file semantics.

### Mini scenario 2: Windows department share (FSx for Windows)

- Create a Multi-AZ FSx for Windows File Server (for example 2 TiB SSD, 64 MB/s throughput), joined to AWS Managed Microsoft AD.
- Users map `\\fs-0123456789abcdef0.corp.example.com\share` as a drive.
- Enable shadow copies and daily backups.
- Reach from on-premises offices via Direct Connect or VPN.

### Mini scenario 3: ML training data (FSx for Lustre)

- Dataset (10 TB) lives in S3. Create a **scratch** FSx for Lustre linked to the bucket.
- 64 GPU instances mount it and read training data at high speed; first reads pull from S3.
- After the run, export checkpoints to S3, then **delete the file system**. You paid only for the hours you needed.

### Integrations

| Service | Use |
|---|---|
| **AWS Backup** | Central backups for EFS and FSx |
| **KMS** | Encryption keys |
| **CloudWatch** | Metrics such as `PercentIOLimit`, `BurstCreditBalance`, `MeteredIOBytes` (EFS) and capacity/throughput metrics (FSx) |
| **CloudTrail** | API audit |
| **DataSync** | Move data into and between file systems and S3 (topic 050) |
| **VPC security groups, Direct Connect, VPN, Transit Gateway** | Network access |
| **Directory Service / Active Directory** | Authentication for FSx for Windows and ONTAP SMB |
| **S3** | Lustre data repository; DataSync; backups |
| **EKS / ECS / Lambda** | Persistent shared volumes |

### Pricing model basics

**EFS:**

- **Storage:** per GB-month by class. Standard costs the most; IA and Archive cost much less; One Zone options are cheaper still.
- **Throughput:** Elastic charges per GB read and written; Provisioned charges for the throughput you set above baseline; Bursting has no extra charge.
- **Reads from IA/Archive:** per-GB access fees.
- **Replication and backups** are billed separately.
- No minimum fee and no upfront capacity.

**FSx:**

- You pay for **provisioned storage capacity** (GB-month), **throughput capacity**, **IOPS** (where configurable), **backups**, and for ONTAP the capacity pool and requests.
- Capacity is **provisioned** (you pick a size and pay for it even if empty), with minimum sizes that vary by flavour (Lustre and Windows start at around 1.2 TiB and 32 GiB respectively in the docs; check current minimums).
- Data transfer across AZs and Regions follows normal AWS rules.

**Cost levers:** use lifecycle to IA/Archive, One Zone for non-critical data, Elastic throughput for spiky loads, right-size FSx capacity and throughput (some types can be scaled up later), and delete scratch Lustre file systems when idle.

### Monitoring

| What | Metric or tool |
|---|---|
| EFS I/O limit | `PercentIOLimit` (General Purpose) |
| EFS throughput use | `MeteredIOBytes`, `TotalIOBytes`, throughput utilization graph |
| EFS burst credits | `BurstCreditBalance` (Bursting mode) |
| EFS client connections | `ClientConnections` |
| FSx | Storage utilization, throughput utilization, IOPS (per flavour) in CloudWatch |
| Backups | AWS Backup job status |
| Alarms | Set CloudWatch alarms on I/O limit, low free storage (FSx), and failed backups |

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `mount.nfs: Connection timed out` | Security group on mount target does not allow TCP 2049 from the client; wrong subnet or AZ | Open port 2049 from the client's security group |
| `mount: unknown filesystem type 'efs'` | `amazon-efs-utils` not installed | Install it (`dnf install -y amazon-efs-utils`) |
| `Failed to resolve "fs-....efs.us-east-1.amazonaws.com"` | VPC DNS settings off, or client in a different VPC | Enable DNS resolution and DNS hostnames in the VPC; use mount target IP as a fallback |
| `Permission denied` writing files | POSIX ownership or access point settings | Fix ownership (`chown` as root) or access point UID/GID |
| EFS slow with many small files | Per-operation latency, single thread | Parallelise, use Elastic throughput, avoid heavy metadata loops |
| IOPS limit reached (`PercentIOLimit` near 100) | General Purpose limits for the mode | Review mode and throughput; spread load; request limit increases where possible |
| Bursting credits exhausted | Workload exceeds baseline | Switch to Elastic or Provisioned |
| Cannot mount from Windows | EFS does not support Windows clients | Use FSx for Windows File Server |
| FSx for Windows cannot be reached | AD, DNS or SMB port 445 blocked | Check AD join, DNS, security groups (445) |
| Lustre mount fails | Client lacks Lustre driver, or port 988/1018-1023 blocked | Install the Lustre client and open the ports |
| Surprise FSx bill | Capacity provisioned but unused | Right-size or delete; use backups and recreate when needed |

---

## 🔴 Level 3 - Architect: designing with it

### Decision flow

```mermaid
flowchart TD
    Q1{"Windows clients<br/>and SMB / Active Directory?"}
    Q1 -->|yes| W["FSx for Windows File Server<br/>(or ONTAP if multiprotocol)"]
    Q1 -->|no| Q2{"HPC / ML at extreme speed<br/>on temporary or S3-linked data?"}
    Q2 -->|yes| L["FSx for Lustre"]
    Q2 -->|no| Q3{"Existing NetApp / need SnapMirror,<br/>multiprotocol, iSCSI?"}
    Q3 -->|yes| N["FSx for NetApp ONTAP"]
    Q3 -->|no| Q4{"ZFS features, clones,<br/>very low latency NFS?"}
    Q4 -->|yes| Z["FSx for OpenZFS"]
    Q4 -->|no| E["EFS (Regional, Elastic)"]
```

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **EFS Regional** | Simple, elastic, multi-AZ, pay for use, huge ecosystem support | Costlier per GB than block or object; Linux only; NFS latency | Shared Linux files, containers, web content |
| **EFS One Zone** | Cheaper | Single AZ risk | Dev/test, re-creatable data |
| **FSx for Windows** | Native SMB and AD, shadow copies | Provisioned capacity, Windows-focused | Windows workloads |
| **FSx for Lustre** | Top throughput and IOPS, S3 linking | Single AZ, Linux, specialised, temporary use common | HPC and ML |
| **FSx for ONTAP** | Multiprotocol, enterprise data management, tiering, SnapMirror | Complexity and cost, NetApp skills | NetApp migrations, mixed estates |
| **FSx for OpenZFS** | Very low latency NFS, instant clones | Smaller feature set than ONTAP | ZFS migrations, dev/test cloning |
| **S3 + Mountpoint** | Lowest cost, huge scale | Not a full POSIX file system (limited rewrites, no locks) | Read-heavy analytics, data loading |
| **EBS (single server)** | Lowest latency block | Single-instance sharing limits | Databases, boot volumes |
| **Self-managed NFS/Samba on EC2** | Total control | You run HA, patching and backups | Rarely; special software needs |

### HA, DR and SLA

| Service | In-Region HA | Cross-Region DR |
|---|---|---|
| **EFS Regional** | Data across multiple AZs; mount targets in each AZ; clients in a failed AZ fail over to another AZ's mount target if you design for it | EFS Replication to another Region; AWS Backup cross-Region copies |
| **EFS One Zone** | None beyond the AZ | Backups and replication |
| **FSx Windows Multi-AZ** | Automatic failover to standby | Backups copied cross-Region; DataSync or Robocopy |
| **FSx Lustre** | Persistent types replicate within AZ; scratch does not | Export to S3 and rebuild |
| **FSx ONTAP Multi-AZ** | Automatic failover | SnapMirror to another Region or on-premises |
| **FSx OpenZFS Multi-AZ** | Failover to standby (where supported) | Backups and copies |

Always check the current **SLA pages**. Design practice: mount through the file system's **DNS name** (not a fixed IP), have clients in every AZ, test failover, and test restores from backups. For EFS, a mount to the mount target in the **same AZ** as the client avoids cross-AZ data charges and latency.

### Security and IAM

| Control | EFS | FSx |
|---|---|---|
| **Network** | Security groups on mount targets, VPC only | Security groups on ENIs, VPC only |
| **Authentication** | NFS POSIX identity, optional IAM authorization | AD (SMB), POSIX (NFS), ONTAP auth |
| **Authorization** | POSIX permissions, access points, file system policy | NTFS ACLs (Windows/ONTAP), POSIX |
| **Encryption at rest** | KMS | KMS |
| **Encryption in transit** | TLS via mount helper, enforce by policy | SMB encryption, Kerberos, NFS Kerberos on some types, Lustre in-transit options on newer types (check docs) |
| **Audit** | CloudTrail for API calls; file-access auditing is at NFS/OS level | Windows file access auditing, ONTAP auditing |
| **Backups** | AWS Backup, encrypted | Native backups and AWS Backup |

Least-privilege tips: one **access point per application**, deny non-TLS mounts, restrict `ClientRootAccess`, and separate admin roles from mount roles.

### Networking

- Clients must reach the file system's private IPs: same VPC, **VPC peering**, **Transit Gateway**, or **Direct Connect/VPN** for on-premises.
- Ports: EFS **2049**; SMB **445**; NFS **2049** (plus 111 for some); Lustre **988** and **1018-1023**; ONTAP management 443/22.
- **Cross-AZ traffic** costs money and adds latency. Place clients and mount targets in the same AZ where possible.
- Do not mount across VPCs without DNS resolution set up (private hosted zone, Route 53 resolver rules for on-premises).

### Cost levers

1. **Lifecycle to IA/Archive** for cold files (large savings on mostly cold datasets).
2. **One Zone** for non-critical or re-creatable data.
3. **Elastic throughput** for spiky; **Provisioned** only when you know the steady need.
4. **Right-size FSx capacity and throughput.** Because they are provisioned, over-provisioning is the most common waste.
5. **Delete idle FSx for Lustre scratch** file systems; recreate from S3.
6. **Deduplication, compression** (Windows, ONTAP, OpenZFS) lower stored GB.
7. **Prefer S3** for data that does not need file semantics.
8. **Keep clients in the same AZ** to avoid cross-AZ transfer.
9. **Review backup retention** to avoid paying for old backups.

### Quotas and limits to know

| Item | Note |
|---|---|
| EFS file system count per Region per account | Default quota exists (check; adjustable) |
| EFS throughput and IOPS per file system | Depends on mode and Region; elastic read throughput can reach tens of GiB/s, with per-Region limits that can be raised |
| EFS max file size | About 47.9 TiB (check the docs) |
| EFS NFS connections per file system | Limits exist per file system and per client |
| EFS mount targets | One per AZ per file system |
| FSx capacity | Per-flavour min and max (Windows up to tens of TiB per file system; Lustre scales to PB through size; ONTAP and OpenZFS have their own limits) |
| FSx file systems per account | Quota applies |
| Backup limits | Per-file-system backup quotas |

### When NOT to use them

- **Object-style data** (images, logs, backups): use S3. It is far cheaper per GB.
- **Databases needing the lowest latency**: use EBS or instance store (and databases are better on managed services).
- **Single-server disk needs**: use EBS.
- **Windows clients for EFS**: unsupported; use FSx for Windows.
- **Long-term archives**: S3 Glacier classes.

### Alternatives and equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| EFS | Filestore | Azure Files (NFS) |
| FSx for Windows File Server | Filestore (SMB via partners) / NetApp Volumes | Azure Files (SMB) |
| FSx for Lustre | Managed Lustre (Google Cloud Managed Lustre) | Azure Managed Lustre |
| FSx for NetApp ONTAP | NetApp Volumes | Azure NetApp Files |
| FSx for OpenZFS | (no direct equivalent) | (no direct equivalent) |

### Anti-patterns

- **Using EFS as a general data lake** or for archives (S3 is cheaper and better integrated).
- **Mounting EFS from Windows**, or expecting NFS file locking behaviours identical to local disks.
- **Storing lots of tiny files and doing heavy metadata operations in one thread.**
- **Choosing Provisioned throughput "to be safe"** and never revisiting it.
- **Single-AZ FSx or EFS One Zone for production** of irreplaceable data without backups.
- **Hard-coded IP addresses** instead of DNS names.
- **Forgetting security groups** or opening NFS to the whole VPC CIDR without need.
- **Using Max I/O mode** because old documents recommended it.
- **Treating scratch Lustre as durable.**
- **Never testing restores or failover.**

---

## 🌍 Real-world example

**Story:** a media company edits video and renders animations. Artists on Windows workstations need shared project folders; render nodes (Linux, hundreds of cores) need extremely fast access to the same textures and scenes; finished frames must be archived cheaply.

```mermaid
flowchart LR
    Art["Artists (Windows)<br/>SMB over Direct Connect"] --> FW["FSx for Windows<br/>Multi-AZ, AD joined<br/>project shares"]
    Render["Render farm (Linux, Spot)"] --> FL["FSx for Lustre (scratch)<br/>linked to S3"]
    FL <--> S3["S3 bucket<br/>source assets and results"]
    FW -->|"DataSync nightly"| S3
    S3 -->|"lifecycle"| GL["Glacier classes"]
    Tools["Pipeline tools (containers)"] --> EFS["EFS Regional (Elastic)<br/>configs and scripts"]
```

**Numbers (illustrative):** 30 TiB of project data on FSx for Windows with a 5 percent daily change rate, replicated nightly to S3 with DataSync. Render nights run 500 Spot instances against a 12 TiB scratch FSx for Lustre created from S3 at 5 pm and deleted at 6 am, so it costs for 13 hours a night instead of 24 hours a day (about 45 percent of the always-on price). Pipeline tools share a 200 GB EFS volume with Elastic throughput since use is bursty. Final frames move to S3 Glacier classes after 60 days.

**Reasoning:** each tier matches how the data is used: Windows SMB and AD for artists, parallel burst speed for rendering, a tiny elastic share for tooling, and S3 for durable cheap long-term storage. No single file system is stretched beyond its strengths.

---

## 🧹 Clean up

File systems keep billing while they exist. Delete them in this order: servers, mount targets, file system.

```bash
# --- EFS ---
# 1. Unmount on every client
sudo umount /mnt/efs
# Remove the line from /etc/fstab if you added it

# 2. Delete mount targets (get IDs from describe-mount-targets), then the file system
aws efs describe-mount-targets --file-system-id fs-0123456789abcdef0 --region us-east-1
aws efs delete-mount-target --mount-target-id fsmt-0123456789abcdef0 --region us-east-1
# Wait until all mount targets are gone, then:
aws efs delete-file-system --file-system-id fs-0123456789abcdef0 --region us-east-1

# 3. Delete access points first if you created any
aws efs delete-access-point --access-point-id fsap-0123456789abcdef0 --region us-east-1

# --- FSx (if you tried one) ---
aws fsx describe-file-systems --region us-east-1
aws fsx delete-file-system --file-system-id fs-0abc1234def567890 --region us-east-1
# Delete any user-initiated backups you no longer need
aws fsx describe-backups --region us-east-1
aws fsx delete-backup --backup-id backup-0abc1234def567890 --region us-east-1
```

Also terminate the lab EC2 instances, delete the `efs-sg` security group, and delete any AWS Backup recovery points and backup vaults created automatically for EFS if you do not want to keep them (backups continue to cost storage after the file system is gone). FSx for Windows may ask whether to take a final backup on delete; decline for a lab.

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Forgetting TCP 2049 in the security group | Mount hangs, then times out | Allow NFS from the client security group |
| Using EFS for Windows clients | Not supported | FSx for Windows File Server |
| Keeping everything in Standard class | Overpay for cold data | Lifecycle to IA and Archive |
| Bursting mode and surprise slowness | Credits run out | Elastic throughput |
| Provisioning FSx much larger than needed | Pay for empty capacity | Size to need, grow later where allowed |
| Using Max I/O mode by habit | Higher latency, restrictions | General Purpose |
| Treating Lustre scratch as durable | Data lost on failure | Persistent type, or export to S3 |
| Mounting by IP address | Breaks on failover | Use DNS names |
| Using file storage for plain objects | Much higher cost | Put objects in S3 |
| Leaving backups of deleted file systems | Hidden cost | Clean recovery points |
| Cross-AZ mounts by default | Latency and transfer charges | Mount the same-AZ target |
| Skipping access points for multi-tenant apps | Weak isolation | One access point per app |

---

## ✅ Check yourself

**Beginner**

1. What does EFS stand for and what protocol does it use?
2. Why can't two EC2 servers share an ordinary EBS volume as a shared folder?
3. Which FSx flavour would you pick for Windows file shares?

**Architect**

4. You need persistent shared storage for pods across three AZs in EKS, with spiky usage. Pick the service and key settings, and justify.
5. Cost is high on an EFS holding 40 TB where 90 percent of files have not been read in 6 months. What do you change?

<details>
<summary>Answers</summary>

1. Elastic File System. It uses NFS (v4.1/4.0) for Linux clients.
2. EBS is a block device normally attached to one instance at a time. File systems on it are not designed for simultaneous multi-server access. EFS or FSx provide a network file system for that.
3. FSx for Windows File Server (SMB with Active Directory integration). FSx for NetApp ONTAP is the choice if you also need Linux and iSCSI from the same system.
4. EFS Regional with the EFS CSI driver (ReadWriteMany), General Purpose performance mode, **Elastic** throughput (spiky), encryption with KMS, mount targets in all three AZs, security groups allowing 2049 from the node security group, and access points per workload. Add AWS Backup and, if required, replication to another Region.
5. Enable lifecycle management to move files unaccessed for 30 or 90 days to IA and Archive classes (large per-GB savings), keep transition back to Standard on first access, review whether the data belongs in S3 instead, and consider One Zone classes if the data is re-creatable.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. EFS vs EBS vs S3: when do you choose each?</summary>

EBS for a single server's block storage (boot disks, databases). EFS for a shared POSIX file system mounted by many Linux servers or containers. S3 for object storage accessed by key over HTTP at the lowest cost and highest scale.
</details>

<details>
<summary>2. Explain EFS throughput modes.</summary>

Elastic scales automatically and bills per data transferred, ideal for spiky workloads. Provisioned lets you buy a fixed throughput independent of size. Bursting ties throughput to the stored size with burst credits. Elastic is the recommended default.
</details>

<details>
<summary>3. What is FSx and name its four flavours.</summary>

A family of managed file systems: FSx for Windows File Server (SMB, AD), FSx for Lustre (HPC and ML with S3 links), FSx for NetApp ONTAP (multiprotocol with NetApp features), and FSx for OpenZFS (NFS with snapshots and clones).
</details>

<details>
<summary>4. How would you make an EFS-based design highly available and recoverable?</summary>

Use a Regional file system, mount targets in every AZ with clients using their same-AZ target, AWS Backup for point-in-time recovery, EFS Replication or cross-Region backup copies for DR, and test restores and failover.
</details>

<details>
<summary>5. How do you secure EFS?</summary>

Security groups on mount targets, encryption at rest with KMS, TLS in transit (enforced by policy), IAM authorization and file system policies, POSIX permissions, and access points for per-application isolation.
</details>

<details>
<summary>6. When would you choose FSx for Lustre and what are its caveats?</summary>

For HPC, ML training, and rendering needing very high throughput and low latency, often linked to S3. Caveats: single AZ, scratch types are not durable, Linux clients with a Lustre driver, and provisioned capacity cost.
</details>

---

## 📚 Official docs

- [What is Amazon Elastic File System?](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)
- [Amazon EFS performance specifications](https://docs.aws.amazon.com/efs/latest/ug/performance.html)
- [What is Amazon FSx?](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/what-is.html)
- [Amazon EFS pricing](https://aws.amazon.com/efs/pricing/)
- [Amazon FSx pricing](https://aws.amazon.com/fsx/pricing/)

---

## 🔗 Related topics

- Previous: [048. S3 Replication and Performance](../048-s3-replication-and-performance/README.md)
- Next: [050. DataSync and Transfer Family](../050-datasync-and-transfer-family/README.md)
- Related: [044. Amazon S3](../044-s3/README.md)
- Related: [037. EBS Volumes](../../04-compute/037-ebs-volumes/README.md)
- Related: [051. AWS Backup](../051-aws-backup/README.md)
- Related: [066. EKS Storage](../../06-containers-and-kubernetes/066-eks-storage/README.md)
