# 050. DataSync and Transfer Family

> DataSync is a managed service that copies large amounts of data between your storage and AWS fast. Transfer Family gives partners a managed SFTP/FTPS/FTP/AS2 front door that lands files in S3 or EFS.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Under $1 if you copy a few MB with DataSync and delete the Transfer Family server within an hour (Transfer Family bills per hour while a server exists, check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Imagine you are moving house.

- **DataSync** is a **professional moving company**. You tell them: "take everything from the old house (your file server) and put it in the new house (S3 or EFS)". They bring trucks, pack carefully, count every box, check nothing broke, and can come back every week to move only the new things.
- **Transfer Family** is a **front desk with a mail slot** at the new house. Your partners already know how to drop packages at a mail slot (they use SFTP, a file-sending habit they have had for decades). You do not make them change. The front desk takes the package and puts it in the warehouse (S3 or EFS).

| Analogy | AWS term |
|---|---|
| Moving company | **DataSync** |
| Moving truck driver stationed at the old house | **DataSync agent** |
| Old house / new house | **Source location / destination location** |
| The moving job with a checklist | **Task** |
| One run of the job | **Task execution** |
| Front desk with a mail slot | **Transfer Family server** |
| Visitor badge for a partner | **Transfer Family user** |
| Warehouse behind the desk | **S3 bucket or EFS file system** |

> 💡 **Where the analogy breaks:** movers do not keep the old house in sync afterwards, but DataSync can run on a schedule and copy only changes. And a front desk does not scale itself, but Transfer Family is fully managed and does.

---

## 🤔 Why does this exist?

- **Copying huge data by hand is slow and fragile.** `scp` or `rsync` on one machine uses one network stream, stops on errors, and does not verify everything arrived.
- **Plain `aws s3 cp` is not enough for file servers.** It does not understand NFS or SMB permissions, timestamps and owners, and it does not scale across many files well.
- **Many partners, banks and old systems only speak SFTP or FTP.** You cannot ask a bank to switch to the S3 API.
- **Running your own SFTP server is a chore.** You patch it, secure it, make it highly available and back it up.
- **Migrations need proof.** You must show that all files arrived correctly. DataSync verifies data by checksum.

---

## ⚡ In one minute

- **DataSync** = managed, high-speed copy service. Online data transfer, up to 10 times faster than many open-source tools (AWS claim; your results depend on network and files).
- It moves data between NFS, SMB, HDFS, object storage, other clouds, and AWS storage (S3, EFS, FSx).
- Uses a small **agent** (a VM or EC2 instance) when the source is on-premises. For AWS-to-AWS copies you often need no agent.
- You define **locations** (source and destination), a **task** (options, filters, schedule), then **run** it.
- **Transfer Family** = managed **SFTP, FTPS, FTP and AS2** servers (plus a browser web app option) whose files live in **S3 or EFS**.
- DataSync is pay-per-GB copied. Transfer Family is pay-per-hour-per-protocol plus per-GB transferred.
- For truly huge or offline-only data, AWS also has physical **Snow Family** devices. Availability of some Snow devices changes, so check the current page.
- Neither service is a database migration tool. For databases see [058 Database Migration Service](../058-database-migration-service/README.md).

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **NFS** (Network File System) | A common way Linux and Unix machines share folders over a network |
| **SMB** (Server Message Block) | The way Windows machines share folders over a network |
| **HDFS** (Hadoop Distributed File System) | Storage used by big-data Hadoop clusters |
| **SFTP** (SSH File Transfer Protocol) | Secure file sending over SSH, port 22. The most popular choice |
| **FTPS** (FTP over TLS) | Old FTP with encryption added |
| **FTP** | Original file transfer protocol, not encrypted. Only for private networks |
| **AS2** (Applicability Statement 2) | B2B messaging standard for exchanging signed, encrypted business documents (retail, healthcare) |
| **Agent** | A small VM you deploy near your source. It reads your files and sends them to AWS |
| **Location** | A place data lives: an NFS share, an S3 bucket path, an EFS file system, and so on |
| **Task** | The saved job: source, destination, options, filters and schedule |
| **Task execution** | One run of a task |
| **Verification** | DataSync compares what it wrote with the source (checksums) |
| **Endpoint (Transfer Family)** | The network address partners connect to: public, VPC internet-facing, or VPC internal |
| **Service-managed user** | A user stored inside Transfer Family, signed in with an SSH key |
| **Custom identity provider** | Your own Lambda or API Gateway that checks passwords or keys |
| **Logical directory** | A virtual folder layout shown to the user, hiding real bucket names |
| **VPC endpoint (interface)** | A private network entry point into an AWS service from your VPC, see [030 PrivateLink and VPC endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md) |

---

## 🟢 Level 1 - Beginner: the basics

### Part A. How DataSync works under the hood

When you copy 5 million small files with a single `cp` command, the machine reads one file, sends it, waits, reads the next. Latency (waiting time) kills speed. DataSync is built differently:

1. **Many parallel streams.** A task execution uses many threads at once, so thousands of files are in flight together.
2. **A purpose-built network protocol.** Between agent and AWS, DataSync uses its own optimized protocol and sends data over TLS (encrypted). It uses the available bandwidth, and you can limit it.
3. **Metadata aware.** It copies not just bytes but also timestamps, owners and permissions where the source and destination support them.
4. **Incremental by design.** On every run, DataSync first **scans** source and destination, compares, and transfers only what changed. This is why scheduled runs are cheap and fast.
5. **Verification.** After copying, DataSync can check the data matches (checksum). You choose to verify only the copied files, all files, or skip it.

The phases of one task execution are: **launching**, **preparing** (scanning and comparing), **transferring**, **verifying**, **success or error**.

```mermaid
flowchart LR
    NAS["On-prem NAS<br/>(NFS or SMB)"] --> AG["DataSync agent<br/>(VM on your network)"]
    AG -->|"TLS, parallel streams"| SVC["DataSync service<br/>in AWS"]
    SVC --> S3["S3 bucket"]
    SVC --> EFS["EFS"]
    SVC --> FSX["FSx"]
```

When both source and destination are in AWS (for example S3 to EFS, or one bucket to another), you **do not need an agent**. DataSync reaches both sides itself using an IAM role you give it.

### Where is the agent, exactly?

| Source | Need agent? |
|---|---|
| On-premises NFS/SMB/HDFS | Yes (VMware, Hyper-V, KVM, or Amazon EC2 image) |
| Another cloud's object storage or a self-managed object store | Depends on the setup, often yes. Check the supported locations list |
| S3, EFS, FSx inside AWS | No |
| File server running on EC2 | Yes, an agent on EC2 near it |

DataSync has an "Enhanced" task mode (higher performance, fewer limits) and a "Basic" mode. Which one you can use depends on source and destination types. Check the current docs when you create the task.

### Part B. How Transfer Family works under the hood

A traditional SFTP server is a Linux box running `sshd`, with users and a disk. Transfer Family replaces that box:

1. A partner runs `sftp user@s-1234567890abcdef0.server.transfer.us-east-1.amazonaws.com`.
2. The connection reaches your **Transfer Family server** (the endpoint).
3. The server **authenticates** the user: SSH key, or password via a custom identity provider.
4. The server finds the user's **IAM role** and **home directory** (an S3 path or an EFS path).
5. Each file command (`put`, `get`, `ls`) is translated into **S3 or EFS API calls**, using that IAM role. So IAM decides what the user can touch.
6. Logs go to CloudWatch. You can trigger processing (Lambda, workflows) when files land.

```mermaid
flowchart LR
    P["Partner<br/>SFTP client"] -->|"SFTP port 22"| T["Transfer Family<br/>server"]
    T -->|"checks key"| ID["Identity provider<br/>(built-in or custom)"]
    T -->|"assumes user's IAM role"| S3["S3 bucket<br/>home directory"]
    S3 -->|"event"| L["Lambda<br/>process file"]
```

The server speaks protocols, but your data lives in S3 or EFS. You never manage disks or OS. Because S3 is object storage, a few file-system tricks behave differently (for example renaming a folder is a copy and delete under the hood, and you cannot append to a file).

### Part C. Choosing between them

| You want to... | Use |
|---|---|
| Move 40 TB from your office NAS into S3, then keep it synced | DataSync |
| Copy between S3 buckets or EFS and S3 on a schedule | DataSync |
| Let a customer upload daily CSV files over SFTP into S3 | Transfer Family |
| Exchange EDI documents with a retail partner | Transfer Family (AS2) |
| Put a few files into S3 from your laptop | Console or `aws s3 cp`, see [044 S3](../044-s3/README.md) |
| Copy a database | [058 DMS](../058-database-migration-service/README.md) |

### First hands-on: a tiny DataSync copy between two S3 buckets

**Cost:** pennies. DataSync charges per GB copied (check the pricing page; at the time of writing a small fee per GB). We copy under 1 MB. Region: **us-east-1** (assumed for every example here).

An S3-to-S3 copy needs no agent, which keeps the lab small.

**Step 1: create two buckets and a test file**

```bash
aws s3 mb s3://my-sync-src-123456789012 --region us-east-1
aws s3 mb s3://my-sync-dst-123456789012 --region us-east-1
echo "hello datasync" > hello.txt
aws s3 cp hello.txt s3://my-sync-src-123456789012/in/hello.txt
```

(Bucket names are global. Replace the numbers with something unique.)

**Step 2 (Console is easiest): create the task**

1. Open **Console, DataSync, Tasks, Create task**.
2. Source: **Create a new location**, type **Amazon S3**, bucket `my-sync-src-123456789012`, folder `in`. For the IAM role click **Autogenerate** (DataSync makes a role that can read and write the bucket).
3. Destination: new location, **Amazon S3**, bucket `my-sync-dst-123456789012`, folder `out`, autogenerate the role again.
4. Task name `demo-copy`. Leave the options as default. Verify: **Verify only the data transferred**.
5. Create the task, then click **Start**, then **Start with defaults**.

✅ You should see the task execution go from **Launching** to **Success** in a minute or two, with `Files transferred: 1`.

**Same idea with commands** (you first need the location ARNs; the role must already exist and trust `datasync.amazonaws.com`):

```bash
aws datasync create-location-s3 \
    --s3-bucket-arn arn:aws:s3:::my-sync-src-123456789012 \
    --subdirectory /in \
    --s3-config BucketAccessRoleArn=arn:aws:iam::123456789012:role/DataSyncS3Role

aws datasync create-location-s3 \
    --s3-bucket-arn arn:aws:s3:::my-sync-dst-123456789012 \
    --subdirectory /out \
    --s3-config BucketAccessRoleArn=arn:aws:iam::123456789012:role/DataSyncS3Role

aws datasync create-task \
    --source-location-arn <source-location-arn> \
    --destination-location-arn <destination-location-arn> \
    --name demo-copy

aws datasync start-task-execution --task-arn <task-arn>
aws datasync describe-task-execution --task-execution-arn <task-execution-arn>
```

Each create command prints an ARN (a unique resource name, see [011 Tags, ARNs and naming](../../01-aws-fundamentals/011-tags-arns-and-naming/README.md)). Use it in the next command.

**Check the result**

```bash
aws s3 ls s3://my-sync-dst-123456789012/out/
```

✅ You should see `hello.txt` listed.

**What just happened?**

1. DataSync assumed your IAM role to read the source and write the destination.
2. It scanned both sides, saw `hello.txt` was missing in the destination, and copied it.
3. It verified the data, then reported success. Run it again and it will copy zero files, because nothing changed.

> 🔎 **Common first errors**
> - `Unable to access location ... AccessDenied`: the IAM role is missing permissions on the bucket or does not trust DataSync. Fix the role policy and trust policy.
> - `Task status: UNAVAILABLE` (agent tasks): the agent is offline. Check the VM is running and can reach AWS on port 443.
> - Task execution shows `Files transferred: 0` on the first run: the source folder prefix is wrong (note the leading slash and exact name).

---

## 🟡 Level 2 - Practitioner: using it for real

### DataSync configuration you will meet

| Setting | What it does | Guidance |
|---|---|---|
| **Transfer mode** | Transfer only changed data, or all data | "Changed" is the default and the cheapest |
| **Verify mode** | Verify only transferred, verify all, or none | Verify transferred for normal runs; verify all for the final cutover |
| **Overwrite files** | Replace destination files that differ | Keep on for sync, turn off if destination is "write once" |
| **Delete extra files** | Remove destination files not in source | Powerful and risky. Leave off unless you want a mirror |
| **Include / exclude filters** | Patterns of paths to copy or skip | Skip temp and cache folders |
| **Bandwidth limit** | Caps throughput (MiB/s) | Set it so you do not saturate the office link in business hours |
| **Schedule** | Hourly, daily, weekly, or cron | Run nightly for a rolling sync |
| **Preserve metadata** | Owner, permissions, timestamps | Needs matching source/destination types |
| **Task report** | Report of every file transferred or failed, sent to S3 | Turn on for audit and compliance |
| **CloudWatch Logs** | Per-file logging | Use `BASIC` normally, `TRANSFER` while debugging |

### Using DataSync with an on-premises NAS (agent flow)

1. **Deploy the agent** VM in your data center (VMware ESXi image is common) or an EC2 instance. Give it 32 GB RAM or more for large jobs, as the docs recommend minimum sizes (check the current requirements).
2. **Activate** it: it shows a one-time key in the console or you retrieve it with the agent's local activation URL. Activation links this agent to your AWS account and Region.
3. **Network:** the agent needs outbound TCP 443 to DataSync endpoints (public or a VPC interface endpoint), and access to your NFS/SMB share. For private-only paths use a VPC endpoint over [Direct Connect](../../03-networking-vpc/032-direct-connect/README.md) or VPN.
4. **Create the source location** (NFS server and export path, or SMB with credentials), the **destination location** (S3 bucket, storage class, role), and the **task**.

Choosing the S3 storage class on the destination location saves money. For example, land archives straight in Glacier Instant Retrieval or Standard-IA. See [045 S3 storage classes](../045-s3-storage-classes/README.md).

### Scenario 1: nightly sync of an office share to S3

Goal: copy `/exports/projects` from an NFS NAS into `s3://corp-archive-123456789012/projects/` each night at 01:00, only changes.

```bash
aws datasync create-location-nfs \
    --server-hostname nas01.corp.example.com \
    --subdirectory /exports/projects \
    --on-prem-config AgentArns=arn:aws:datasync:us-east-1:123456789012:agent/agent-0abc1234567890def

aws datasync create-task \
    --source-location-arn <nfs-location-arn> \
    --destination-location-arn <s3-location-arn> \
    --name nightly-projects \
    --schedule ScheduleExpression="cron(0 1 * * ? *)" \
    --options VerifyMode=ONLY_FILES_TRANSFERRED,TransferMode=CHANGED,BytesPerSecond=104857600
```

`BytesPerSecond=104857600` limits to 100 MiB/s. The first run might take days for tens of TB. Later runs finish quickly because only new or changed files move.

### Scenario 2: copy S3 to EFS for an application

An app on EC2 needs a POSIX file system (see [049 EFS and FSx](../049-efs-and-fsx/README.md)) but the dataset arrives in S3. A DataSync task S3 to EFS runs hourly, no agent. The destination location needs the EFS access point or mount target subnet and a security group that allows NFS (port 2049) from DataSync's network interfaces. See [023 Security groups and NACLs](../../03-networking-vpc/023-security-groups-and-nacls/README.md).

### Scenario 3: Transfer Family for a partner SFTP drop

Goal: a partner uploads invoices by SFTP to `s3://corp-inbound-123456789012/partnerA/`.

**Step 1: the IAM role the user will use** (trust `transfer.amazonaws.com`). The policy limits the user to their prefix:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:GetBucketLocation"],
      "Resource": "arn:aws:s3:::corp-inbound-123456789012",
      "Condition": { "StringLike": { "s3:prefix": ["partnerA/*", "partnerA"] } }
    },
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::corp-inbound-123456789012/partnerA/*"
    }
  ]
}
```

**Step 2: create the server**

```bash
aws transfer create-server \
    --protocols SFTP \
    --domain S3 \
    --endpoint-type PUBLIC \
    --identity-provider-type SERVICE_MANAGED
```

This prints a `ServerId` like `s-1234567890abcdef0`. Costs begin now.

**Step 3: add the user and their public key**

```bash
aws transfer create-user \
    --server-id s-1234567890abcdef0 \
    --user-name partnerA \
    --role arn:aws:iam::123456789012:role/TransferPartnerARole \
    --home-directory /corp-inbound-123456789012/partnerA \
    --ssh-public-key-body "ssh-ed25519 AAAA...partnerA-public-key"
```

**Step 4: test**

```bash
sftp -i ~/.ssh/partnerA_key partnerA@s-1234567890abcdef0.server.transfer.us-east-1.amazonaws.com
sftp> put invoice-001.csv
```

✅ You should see the file appear in the bucket under `partnerA/`.

**Common error:** `Permission denied (publickey)`: the public key stored on the user does not match the private key used, or the key type is not accepted. Re-add the key.

### Endpoint types (a key design choice)

| Endpoint type | Reachable from | Fixed IP? | Notes |
|---|---|---|---|
| **Public** | Internet | No (AWS-owned, can change) | Easiest. Lower cost. Cannot restrict by IP at the server level except via custom setups |
| **VPC, internet-facing** | Internet, via Elastic IPs in your VPC | Yes | Partners can allow-list your IPs. Attach security groups to limit source IPs |
| **VPC, internal** | Only inside your VPC, VPN or Direct Connect | Private IP | Best for internal sources |

For allow-listing partners on both sides, use VPC internet-facing with Elastic IPs and a security group that permits only the partner's IP ranges. Check the Transfer Family docs for the current endpoint options, because AWS has been moving toward VPC-hosted endpoints and away from the older public type for some features.

### Identity options

| Option | How it works | Choose when |
|---|---|---|
| **Service managed** | Users and SSH keys stored in Transfer Family | Few partners, simple |
| **Microsoft AD / AWS Directory Service** | Sign in with Active Directory accounts | Internal employees |
| **Custom (Lambda or API Gateway)** | Your code returns the role and home folder after checking an external system | Hundreds of users, existing identity store, password logins |

### Processing files after upload

- S3 event notifications send an event to Lambda, SQS or EventBridge when `partnerA/invoice-001.csv` appears. See [053 and later modules](../053-rds/README.md) for where the parsed data may go.
- **Managed workflows** in Transfer Family can copy, tag, delete, decrypt, and run custom Lambda steps right after a file arrives.

### Integrations

| With | Why |
|---|---|
| **IAM** | Controls exactly what each role may do. [014 Roles and STS](../../02-iam-and-identity/014-roles-and-sts/README.md) |
| **KMS** | Encrypt destination S3 objects, EFS and DataSync task reports |
| **CloudWatch** | Metrics for task execution (bytes, files) and Transfer Family (bytes in/out, files in/out), logs |
| **EventBridge** | Reacts to DataSync task state changes and Transfer events |
| **AWS Backup** | Not a mover, but protects what you landed: [051 AWS Backup](../051-aws-backup/README.md) |

### Pricing model basics

| Service | What you pay for | Levers |
|---|---|---|
| **DataSync** | A fee per GB copied (no charge for the idle task). Plus data egress if copying out of AWS, plus destination service charges (S3 requests, EFS) | Use filters, copy changed only, avoid cross-Region copies |
| **Transfer Family** | An **hourly fee for every enabled protocol** on every server (a server with SFTP and FTPS is billed for two), plus a per-GB fee for uploads and downloads | Delete idle servers, enable only needed protocols, use one server for many users |

For a service with a flat hourly fee, a quiet server still costs money all month. Check [aws.amazon.com/datasync/pricing](https://aws.amazon.com/datasync/pricing/) and [aws.amazon.com/aws-transfer-family/pricing](https://aws.amazon.com/aws-transfer-family/pricing/) for the current numbers. New accounts get free credits under the current Free Tier plan, which can offset small labs. See [005 Setup free account and free tier](../../01-aws-fundamentals/005-setup-free-account-and-free-tier/README.md).

### Monitoring and troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Task fails at `PREPARING` | Cannot list source (permissions or network) | Check agent connectivity, NFS export permissions, SMB credentials |
| Task very slow | Many tiny files, throttled bandwidth, small agent | Add more agents to one task, raise bandwidth limit, use the enhanced mode if available |
| `Verification failed` | Files changed during transfer | Re-run, or schedule at a quiet time |
| SFTP user can log in but `ls` shows nothing | Home directory path wrong or role lacks `ListBucket` | Fix home directory (it starts with `/bucket-name/...`) and policy |
| `Connection timed out` | Security group or endpoint type | Check SG ports, public vs VPC endpoint |
| S3 `AccessDenied` on upload | Role missing `PutObject`, or bucket policy denies | Check both the role policy and the bucket policy |

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

1. **One-time bulk migration plus final delta.** Run a full task weeks in advance, then rerun nightly. On cutover day, stop the source, run the last task with "verify all", then switch applications to AWS. Downtime equals the last delta duration only.
2. **Hybrid lake ingest.** Agent at each factory, scheduled DataSync tasks into a regional S3 landing bucket, S3 events start downstream processing.
3. **Partner B2B gateway.** Transfer Family on a VPC internet-facing endpoint with Elastic IPs, custom identity provider, per-partner prefix and role, managed workflow to decrypt and tag, S3 event to Lambda.
4. **AS2 for regulated EDI.** Transfer Family AS2 handles signing, encryption and receipts (MDN) so you avoid running a commercial EDI gateway for simple exchanges.
5. **Cross-Region or cross-account copies** between S3 buckets using DataSync as a scheduled, auditable mover (for continuous replication use S3 Replication instead, see [048 S3 replication and performance](../048-s3-replication-and-performance/README.md)).

### Trade-off table: moving data into AWS

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **DataSync** | Fast, verified, scheduled, incremental, metadata-aware | Needs agent for on-prem, per-GB cost | File-server or NAS migration and sync |
| **`aws s3 sync` / CLI** | Free tool, simple | Single machine, no verification report, weak with millions of files | Small data, ad hoc |
| **S3 Transfer Acceleration** | Faster uploads from far-away clients over edge locations | Extra per-GB fee, only helps long distances | Global users uploading to one bucket |
| **Snow Family devices** | No dependence on network, tens or hundreds of TB | Shipping time, hands-on handling, availability changes | Little bandwidth, very large data, check device availability |
| **Direct Connect + DataSync** | Predictable, private, high bandwidth | Weeks to provision | Ongoing large transfers |
| **DMS** | Database aware, continuous replication | Databases only | See [058](../058-database-migration-service/README.md) |

**Rule of thumb for the network math:** time (seconds) = data size in bits divided by usable bandwidth. 100 TB over a 1 Gbps link at 80 percent use takes about 100 x 8 x 10^12 bits / (0.8 x 10^9 bits/s), roughly 11.5 days. If that is too long, consider Direct Connect upgrade or a physical device.

### Trade-off table: SFTP options

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Transfer Family** | Managed, HA across AZs, S3/EFS backed, IAM scoped | Hourly cost per protocol, some SFTP behaviors differ from a real server | Most partner transfers |
| **Self-managed SFTP on EC2** | Full control, cheap at small scale | You patch, scale, back up, and secure | Unusual protocol features, tiny volume |
| **Presigned URLs / S3 API** | No servers at all | Partner must call HTTP APIs | Partner can handle HTTPS |
| **Web app (Transfer Family)** | Browser access for people | Not for automation | Business users upload and download manually |

### HA, DR and SLA

- **DataSync:** the service is regional. Tasks are managed by AWS; for agents, run more than one and put the VM on resilient hosts. A failed execution can simply be re-run; it resumes by comparing state. Keep the task definitions in Infrastructure as Code so you can recreate them in another Region.
- **Transfer Family:** servers can spread across multiple AZs when you choose subnets in each (VPC endpoints). It has its own SLA. Always check the SLA page for the current percentage. For Region failure, deploy a second server in another Region, point a Route 53 failover or latency record at both, and replicate S3 data with S3 Replication. See [025 Route 53](../../03-networking-vpc/025-route53/README.md).
- **Durability of data** is that of S3 (designed for 11 nines) or EFS.

### Security and IAM

- **Least privilege per user.** One role and one home prefix per partner. Never share a role across partners.
- **Scope-down policies.** Transfer Family lets a single role be narrowed per user at login with session policies and variables like `${transfer:UserName}`.
- **Encrypt in transit:** SFTP and FTPS are encrypted. **Never expose plain FTP to the internet**; use it only inside a VPC and only when you must.
- **Security policies.** Transfer Family lets you choose a TLS/SSH cipher policy. Pick a recent policy and review it when AWS publishes updates.
- **Encrypt at rest:** S3 default encryption (SSE-S3 or SSE-KMS). See [047 S3 security and encryption](../047-s3-security-and-encryption/README.md).
- **DataSync data protection:** TLS in transit and server-side encryption at the destination. Agents should live in a locked-down subnet.
- **Audit:** CloudTrail records management calls; Transfer Family logs per-file activity to CloudWatch Logs. DataSync task reports record per-file results in S3.
- **Secrets:** store SMB passwords in AWS Secrets Manager rather than pasting into tasks when the option exists. Never put keys in repos.

### Networking

- DataSync agent to AWS can use the **public endpoint**, a **FIPS endpoint** (where required), or a **VPC interface endpoint** to keep traffic private. See [030 PrivateLink and VPC endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md).
- For EFS/FSx destinations DataSync creates **elastic network interfaces** in your subnet. Ensure the security group allows NFS/SMB toward the file system.
- Transfer Family VPC endpoints need security group rules for port 22 (SFTP), 21 and the passive port range (FTP/FTPS), and 443 (web app / AS2 HTTPS depending on setup). Attach a **Network ACL** only if you understand stateless rules. See [023](../../03-networking-vpc/023-security-groups-and-nacls/README.md).

### Cost levers

| Lever | Effect |
|---|---|
| Filters and changed-only mode | Fewer GB copied, lower DataSync fee |
| Same-Region copy | No cross-Region data transfer fee |
| Delete idle Transfer Family servers | Stops the hourly fee |
| One server, many users | Avoid paying hourly per partner |
| Choose the right S3 class at the destination | Lower storage bill. Avoid tiny objects in classes with minimum size and duration charges |
| Compress small files before moving | Millions of tiny files are slower and cost more requests |
| Throttle bandwidth, do not buy more link | Cheaper than upgrading |

### Quotas and limits (check the current pages)

- DataSync has limits on tasks per account per Region, agents, and files per task execution. Enhanced mode removes the file-count ceiling of Basic mode.
- Transfer Family limits servers per Region and users per server (large, but finite). Request increases in **Service Quotas**. See [010 Service quotas and limits](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md).
- S3 object size max is 5 TB; SFTP uploads larger than that fail.
- Always read the docs for current numbers; do not rely on a memorized table.

### When NOT to use them

- Small, one-off copies: use the CLI.
- Continuous change replication between S3 buckets: use S3 Replication.
- Transactional database copies: use DMS or native tools.
- If a partner can use HTTPS with presigned URLs or the S3 API, skip SFTP and its hourly fee.
- Do not use DataSync as a backup system. Use [AWS Backup](../051-aws-backup/README.md) for policy-based, restorable backups.

### Alternatives and other clouds

| Need | AWS | Google Cloud | Azure |
|---|---|---|---|
| Online bulk file transfer | DataSync | Storage Transfer Service | AzCopy / Azure Storage Mover |
| Managed SFTP into object storage | Transfer Family | No direct managed equivalent (run SFTP on a VM or use a partner) | Azure Blob Storage SFTP support |
| Offline appliance | Snow Family | Transfer Appliance | Azure Data Box |

### Anti-patterns

- Running the first full copy over the office internet during working hours with no bandwidth limit.
- Turning on "delete extra files" on a task whose source path was mistyped. It can empty the destination to match an empty source.
- Enabling FTP, FTPS and SFTP "just in case". You pay per protocol.
- One shared SFTP user and one shared key for all partners.
- Leaving a lab Transfer Family server running over a weekend.
- Forgetting that S3 has no real folders; partners that rename directories may trigger copy-and-delete behavior and surprising request costs.

---

## 🌍 Real-world example

**A regional hospital group** has 60 TB of old medical images on an on-premises NAS and gets daily lab reports from 12 partner clinics over SFTP.

**Step 1.** They size the link: 500 Mbps usable. 60 TB x 8 / (0.5 Gbps x 0.8) is about 14 days. Acceptable.

**Step 2.** They install two DataSync agents on VMware, create a task to `s3://hospital-archive-123456789012/images/` using the Glacier Instant Retrieval class, throttled to 300 Mbps by day and unlimited at night via two schedules. Verification is on.

**Step 3.** Two weeks later they run the final delta with "verify all", then switch the PACS (image archive) application to read from S3.

**Step 4.** For partners they build one Transfer Family server on a VPC internet-facing endpoint with 2 Elastic IPs. The clinics allow-list the IPs. Each clinic has a user, a role and a prefix. An S3 event on `reports/` triggers a Lambda that checks the file and writes a row in the database.

```mermaid
flowchart LR
    NAS["Hospital NAS 60 TB"] --> AG["DataSync agents x2"] --> S3A["S3 archive<br/>Glacier Instant Retrieval"]
    CL["12 partner clinics"] -->|"SFTP"| TF["Transfer Family<br/>VPC endpoint, 2 EIPs"] --> S3B["S3 reports bucket"]
    S3B -->|"event"| LM["Lambda"] --> DB["Database"]
```

**Reasoning:** DataSync gave verifiable, resumable bulk copy. Transfer Family let 12 clinics keep their existing SFTP tools. Per-clinic IAM roles meant one clinic could never read another's files. The hourly cost of the single server (about one protocol) was far lower than the staff time to patch a fleet of SFTP VMs.

---

## 🧹 Clean up

Delete in this order so nothing keeps billing. Replace IDs with yours.

```bash
# DataSync
aws datasync delete-task --task-arn <task-arn>
aws datasync delete-location --location-arn <source-location-arn>
aws datasync delete-location --location-arn <destination-location-arn>
# If you created an agent
aws datasync delete-agent --agent-arn <agent-arn>

# Transfer Family (this stops the hourly charge)
aws transfer delete-user --server-id s-1234567890abcdef0 --user-name partnerA
aws transfer delete-server --server-id s-1234567890abcdef0

# Buckets (empty first)
aws s3 rm s3://my-sync-src-123456789012 --recursive
aws s3 rm s3://my-sync-dst-123456789012 --recursive
aws s3 rb s3://my-sync-src-123456789012
aws s3 rb s3://my-sync-dst-123456789012
```

Also delete the IAM roles you created for the lab, and stop or delete any agent VM or EC2 instance.

---

## ⚠️ Common mistakes

1. **Leaving a Transfer Family server running.** It bills every hour per protocol, even if idle.
2. **Using the wrong home directory format.** It must start with `/bucket-name/prefix`.
3. **Trusting the wrong service in the IAM role.** DataSync roles trust `datasync.amazonaws.com`; Transfer roles trust `transfer.amazonaws.com`.
4. **Skipping verification** on the final cutover run.
5. **Enabling delete-extra-files** without testing on a copy.
6. **Forgetting the cost of the rest of the system:** S3 requests, KMS calls and data transfer out.
7. **Using public FTP.** It is unencrypted.
8. **Putting millions of tiny files in one task without testing.** Pack or batch them first.

---

## ✅ Check yourself

**Beginner**

1. What is the main job of DataSync?
2. When do you need a DataSync agent?
3. Why would a partner use Transfer Family instead of the S3 API?

<details><summary>Answers</summary>

1. Copy large amounts of data between storage systems quickly, with parallelism, incremental runs, and verification.
2. When one side is outside AWS (on-premises NFS, SMB or HDFS) or on EC2. AWS-to-AWS copies (such as S3 to EFS) do not need one.
3. The partner's software already speaks SFTP, FTPS, FTP or AS2. Transfer Family accepts that and stores files in S3 or EFS.
</details>

**Architect**

4. You must migrate 200 TB over a 1 Gbps link with a 2-day cutover window. Outline a plan.
5. Design a secure partner SFTP system for 300 partners that must allow-list your IPs and isolate each partner's data.

<details><summary>Answers</summary>

4. 200 TB at about 0.8 Gbps usable is about 23 days of raw transfer, so start early. Run a full DataSync copy weeks ahead (throttled in business hours), run nightly deltas, then on cutover freeze writes, run the last delta (hours, not days), verify all, switch. If the link cannot do it, consider Direct Connect or a physical device, checking availability.
5. VPC internet-facing endpoint with Elastic IPs, security group limited to partner ranges, custom identity provider (Lambda reading your user store), per-partner home directory and scope-down policy with `${transfer:UserName}`, S3 SSE-KMS, CloudWatch logs, an S3 event pipeline, and a second Region server with Route 53 failover.
</details>

---

## 🎤 Interview questions

1. **How does DataSync differ from `aws s3 sync`?**
<details><summary>Answer</summary>DataSync is a managed, parallel, metadata-aware service with built-in verification, scheduling, bandwidth control and reporting. `s3 sync` is a single-client tool with no verification report and weaker performance on huge file counts.</details>

2. **A DataSync task is slow. What do you check?**
<details><summary>Answer</summary>Bandwidth limit, agent size and count, small-file overhead, source latency, network path (VPN vs Direct Connect), task mode (enhanced vs basic), and CloudWatch metrics for the phase that is slow (preparing vs transferring).</details>

3. **How do you isolate partner A from partner B in Transfer Family?**
<details><summary>Answer</summary>Separate IAM role or scope-down policy per user, a distinct home directory prefix, and optionally logical directories so users never see bucket names.</details>

4. **Why is Transfer Family billed per protocol per hour, and how do you control cost?**
<details><summary>Answer</summary>You pay for always-on managed endpoints. Reduce cost by enabling only needed protocols, consolidating users on fewer servers, and deleting idle servers.</details>

5. **How do you give partners a fixed IP to allow-list?**
<details><summary>Answer</summary>Use a VPC internet-facing endpoint with Elastic IPs attached, and use security groups to restrict who may connect.</details>

6. **When would you pick Snow devices over DataSync?**
<details><summary>Answer</summary>When bandwidth is too low or data too large for the time available, or the site is offline. Always check current device availability.</details>

---

## 📚 Official docs

- [What is AWS DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html)
- [What is AWS Transfer Family](https://docs.aws.amazon.com/transfer/latest/userguide/what-is-aws-transfer-family.html)
- [DataSync pricing](https://aws.amazon.com/datasync/pricing/)
- [Transfer Family pricing](https://aws.amazon.com/aws-transfer-family/pricing/)
- [AWS CLI: datasync](https://docs.aws.amazon.com/cli/latest/reference/datasync/index.html) and [transfer](https://docs.aws.amazon.com/cli/latest/reference/transfer/index.html)

(Check each page for the latest numbers and options; AWS updates them often.)

---

## 🔗 Related topics

- Previous: [049 EFS and FSx](../049-efs-and-fsx/README.md)
- Next: [051 AWS Backup](../051-aws-backup/README.md)
- Related: [044 S3](../044-s3/README.md), [045 S3 storage classes](../045-s3-storage-classes/README.md), [048 S3 replication and performance](../048-s3-replication-and-performance/README.md), [058 Database Migration Service](../058-database-migration-service/README.md), [032 Direct Connect](../../03-networking-vpc/032-direct-connect/README.md)
