# 037. EBS Volumes (Elastic Block Store)

> EBS gives your EC2 instances durable network disks that you can resize, encrypt, back up and move between instances in the same Availability Zone.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** Roughly $0.01 to $0.03 (a small gp3 volume for under an hour, plus a tiny instance); delete at the end

## 🧠 In plain English (real-world analogy)

Think of a **USB hard drive that plugs into a computer over a very fast cable**.

- The drive holds your files. If you unplug it and plug it into another computer, the files are still there.
- You can buy a bigger or faster drive and swap it in.
- You can take **photos** of the drive's contents (snapshots) and store them safely elsewhere.
- But the drive can be plugged into only one computer at a time (mostly), and the cable only reaches inside one building.

| Analogy | AWS term |
|---|---|
| The external hard drive | EBS volume |
| The computer | EC2 instance |
| The fast cable | The Nitro network path to EBS |
| The building | Availability Zone |
| A photo of the drive | EBS snapshot |
| Drive speed rating | IOPS and throughput |

**Where the analogy breaks:** a USB drive is one physical object. An EBS volume is stored by AWS as **replicated pieces** across several servers in the same AZ, so a single hardware failure does not lose your data. And you can resize or change the type of a volume while it stays attached.

## 🤔 Why does this exist?

- An instance's own storage (instance store) disappears when the instance stops or fails. Databases and operating systems need disks that **outlive** the server.
- You want to **detach** a disk from a broken server and attach it to a new one.
- Different workloads need different disk speeds and prices: a log folder and a busy database are not the same.
- You want backups without taking servers offline.
- You want encryption without managing disk encryption yourself.

## ⚡ In one minute

- An **EBS volume** is a network-attached block device, like a raw disk. You format it with a file system (ext4, xfs, NTFS) and mount it.
- It lives in **one AZ**, and attaches to instances in that AZ. (Multi-Attach for io1/io2 is a special case.)
- **Types:** gp3 (default, general purpose SSD), gp2 (older), io2 / io2 Block Express and io1 (high-performance SSD), st1 (throughput HDD), sc1 (cold HDD).
- **gp3 gives 3,000 IOPS and 125 MiB/s baseline** at any size; you can raise IOPS and throughput separately.
- You pay for **provisioned size** (GB-month) and any extra provisioned IOPS/throughput, even if the instance is stopped.
- Volumes can be **resized and retyped online** (Elastic Volumes), but you can only grow, never shrink.
- **Encrypt** with KMS. Turn on "EBS encryption by default" for the account and Region.
- Back up with **snapshots** ([038](../038-ebs-snapshots/README.md)).

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Block storage | Raw disk space with no file system; the OS decides how to organise it. |
| Volume | One EBS disk. |
| IOPS | Input/output operations per second: how many small reads/writes per second. |
| Throughput | MiB per second: how much data moves per second. |
| Latency | How long one read/write takes. |
| gp3 | General purpose SSD, the current default. |
| io2 Block Express | Highest performance EBS SSD for the biggest databases. |
| st1 / sc1 | Throughput-optimised / cold HDD volumes. Cannot be boot volumes. |
| Root volume | The volume holding the OS. |
| DeleteOnTermination | Flag: delete this volume when the instance is terminated. |
| Elastic Volumes | Feature to change size, type, IOPS, throughput while in use. |
| Multi-Attach | Letting one io1/io2 volume attach to several Nitro instances in the same AZ. |
| EBS-optimized | Dedicated bandwidth between instance and EBS (on by default for modern types). |
| KMS | Key Management Service: holds the encryption keys. |
| Initialization (pre-warming) | Reading all blocks of a volume restored from a snapshot to remove first-touch slowness. |
| Fast Snapshot Restore | A paid option that makes volumes from a snapshot fully ready on creation. |

## 🟢 Level 1 - Beginner: the basics

### How EBS works under the hood

When your instance writes a block to its EBS volume:

1. The OS sends the write to the virtual disk (it looks like `/dev/nvme1n1`).
2. The **Nitro card** on the host packages it and sends it over the AWS network (not the internet) to the EBS storage fleet in the same AZ.
3. EBS **replicates** the data across multiple servers within the AZ and then acknowledges the write.
4. Reads go the same way, and are served from the storage servers.

So EBS is "disk as a network service". That is why:

- It is **durable** (designed for 99.8% to 99.999% annual durability depending on the type; check the current doc), better than a single local disk.
- It is **bound to one AZ** (the replicas live there).
- Its speed is limited by **both** the volume (its IOPS/throughput) **and** the instance (its EBS bandwidth limit). The slower of the two wins.

```mermaid
flowchart LR
    I[EC2 instance in us-east-1a] -->|Nitro network| V[(EBS volume in us-east-1a)]
    V -.replicated within AZ.-> R[(replicas)]
    V -->|snapshot| S3[(Snapshots stored in S3, Regional)]
```

### Volume types at a glance

| Type | Kind | Best for | Notes |
|---|---|---|---|
| **gp3** | SSD | Most workloads: boot, dev/test, small and medium databases | 3,000 IOPS and 125 MiB/s baseline; up to 16,000 IOPS and 1,000 MiB/s (check current limits); 1 GiB to 16 TiB |
| gp2 | SSD (older) | Legacy | IOPS tied to size (3 per GiB, burst credits); gp3 is usually cheaper and better |
| **io2 / io2 Block Express** | SSD | Latency-sensitive, large databases (Oracle, SQL Server, SAP) | Provisioned IOPS, higher durability (99.999%), up to 256,000 IOPS and 64 TiB on Block Express; Multi-Attach |
| io1 | SSD (older) | Legacy provisioned IOPS | Prefer io2 |
| **st1** | HDD | Big sequential reads: logs, data warehouse, Kafka | Throughput optimised; no boot; 125 GiB minimum |
| **sc1** | HDD | Infrequently accessed data | Cheapest; no boot |

Limits (IOPS, throughput, sizes) change over time; check the "EBS volume types" page before designing.

### Instance store vs EBS

| | EBS | Instance store |
|---|---|---|
| Survives stop/terminate | Yes (unless DeleteOnTermination) | No |
| Location | Network | Physically in the host |
| Speed | Good, up to high | Very high IOPS, low latency |
| Snapshots | Yes | No |
| Use for | OS, databases, anything you keep | Caches, scratch, replicated data |

### Hands-on lab (about 15 minutes)

**Region: `us-east-1`.** **Cost:** a 4 GiB gp3 volume costs a fraction of a cent per hour. Use an existing small instance or the one from [034](../034-ec2/README.md).

Goal: create a volume, attach it, format it, write a file, detach and reattach it to prove the data stays.

#### Console steps

1. **EC2** then **Volumes** then **Create volume**. Type **gp3**, size **4 GiB**, **AZ must equal the instance's AZ** (for example `us-east-1a`). Keep encryption on. Create.
2. Select the volume then **Actions** then **Attach volume**. Pick the instance. Device name `/dev/sdf`.
3. Connect to the instance with Session Manager ([039](../039-ssm-session-manager/README.md)).
4. Run the commands below.

#### CLI steps

```bash
# Create (AZ must match the instance)
aws ec2 create-volume --availability-zone us-east-1a \
  --volume-type gp3 --size 4 --encrypted \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=lab-data}]'

# Attach
aws ec2 attach-volume --volume-id vol-0123456789abcdef0 \
  --instance-id i-0123456789abcdef0 --device /dev/sdf
```

On the instance (Linux):

```bash
lsblk                                   # find the new disk, e.g. nvme1n1
sudo file -s /dev/nvme1n1               # "data" means no file system yet
sudo mkfs -t xfs /dev/nvme1n1           # format (destroys any data on it!)
sudo mkdir /data
sudo mount /dev/nvme1n1 /data
echo "hello ebs" | sudo tee /data/hello.txt
df -h /data
```

✅ **You should see:**

- `lsblk` lists a 4G disk with no mount point (before mounting), then `/data` after mounting.
- `file -s` prints `data` for a brand-new empty volume.
- `df -h /data` shows about 3.9G size.
- `hello.txt` contains `hello ebs`.

Now prove persistence:

```bash
sudo umount /data
aws ec2 detach-volume --volume-id vol-0123456789abcdef0
aws ec2 attach-volume --volume-id vol-0123456789abcdef0 --instance-id i-0123456789abcdef0 --device /dev/sdf
sudo mount /dev/nvme1n1 /data && cat /data/hello.txt     # skip mkfs this time!
```

**What just happened?**

1. EBS created the volume as raw blocks in the AZ.
2. The instance saw it as an NVMe disk (on Nitro, `/dev/sdf` shows up as `/dev/nvme1n1`; the names do not match, so use `lsblk` or the volume id from `nvme list`).
3. You made a file system and mounted it. A raw volume has none.
4. After detach and reattach the file is still there, because the volume is independent of the instance.

**Danger:** running `mkfs` on a volume that already has data wipes it. Always check with `file -s` first.

### Make the mount survive reboots

Add a line to `/etc/fstab` using the file system **UUID** (device names can change):

```bash
sudo blkid /dev/nvme1n1
echo "UUID=11111111-2222-3333-4444-555555555555  /data  xfs  defaults,nofail  0  2" | sudo tee -a /etc/fstab
sudo mount -a
```

`nofail` lets the instance boot even if the volume is missing. Without it a missing disk can leave the server stuck in emergency mode.

## 🟡 Level 2 - Practitioner: using it for real

### Choosing between volume types

| Your need | Pick |
|---|---|
| Boot volume, web, small DB | gp3 |
| Database needing steady, high IOPS (above gp3 limits) or sub-millisecond consistency | io2 (Block Express) |
| Large sequential scans (logs, ETL) | st1 |
| Cold bulk storage you rarely read | sc1 (or consider S3) |
| Shared across many servers | Not EBS: use EFS or FSx ([049](../../05-storage-and-databases/049-efs-and-fsx/README.md)), or Multi-Attach carefully |

### gp3: IOPS and throughput are separate knobs

With gp2, IOPS depended on size and used burst credits. With gp3 you set them directly:

```bash
aws ec2 create-volume --availability-zone us-east-1a --volume-type gp3 \
  --size 200 --iops 6000 --throughput 500
```

Pricing model: a base price per GB-month, plus a small price for each IOPS above 3,000 and each MiB/s above 125. For many workloads gp3 is cheaper than gp2 at the same performance, so migrate gp2 volumes to gp3 online.

```bash
aws ec2 modify-volume --volume-id vol-0123456789abcdef0 --volume-type gp3
```

### Resize online (Elastic Volumes)

You can grow a volume, change type, and change IOPS/throughput without detaching. After a change wait for the volume's modification state to reach `optimizing` or `completed`. There is a cooldown (usually about 6 hours) before you can modify the same volume again.

Steps to grow a file system:

```bash
aws ec2 modify-volume --volume-id vol-0123456789abcdef0 --size 20
aws ec2 describe-volumes-modifications --volume-ids vol-0123456789abcdef0
```

Then on the instance, grow the partition (if any) and the file system:

```bash
lsblk
sudo growpart /dev/nvme0n1 1        # only if the volume has partitions (root volume does)
sudo xfs_growfs -d /                # for xfs file systems
# for ext4: sudo resize2fs /dev/nvme0n1p1
df -h
```

Shrinking is not supported. To shrink, create a smaller volume, copy the data across, and swap.

### Encryption

- EBS encryption uses **AWS KMS**. Data is encrypted on the host before leaving to the storage servers, and snapshots and volumes made from them are encrypted too. The performance impact is negligible.
- Turn on **EBS encryption by default** per Region:

```bash
aws ec2 enable-ebs-encryption-by-default --region us-east-1
aws ec2 get-ebs-encryption-by-default --region us-east-1
```

- You can choose the default key (`aws/ebs`) or a customer managed key (CMK) for control, rotation and cross-account sharing.
- You cannot directly encrypt an existing unencrypted volume in place. Snapshot it, **copy the snapshot with encryption on**, and create a volume from that.

### Delete on termination

Root volumes default to `DeleteOnTermination = true`. Extra volumes default to **false**, so they become orphaned and keep billing after the instance dies. Check:

```bash
aws ec2 describe-volumes --filters Name=status,Values=available \
  --query 'Volumes[].[VolumeId,Size,VolumeType,CreateTime]' --output table
```

`available` means attached to nothing. These are usually waste (or something you forgot to back up).

### Multi-Attach

io1/io2 volumes can attach to up to 16 Nitro instances in the **same AZ**. Each instance gets full read/write. The disk does not coordinate them: you must use a cluster-aware file system or application (for example, a clustered database) or you will corrupt data. Use it only for clustered software that supports it.

### Mini scenario 1: a database disk that is slow

Symptom: PostgreSQL on EC2 is slow; CloudWatch shows `VolumeQueueLength` high and `VolumeReadOps + VolumeWriteOps` flat at 3,000 per second.

Diagnosis: the gp3 volume is hitting its 3,000 IOPS baseline. Fix: raise IOPS online.

```bash
aws ec2 modify-volume --volume-id vol-0123456789abcdef0 --iops 8000 --throughput 400
```

Also confirm the **instance's** EBS bandwidth limit is not the bottleneck (smaller instance types have lower EBS limits and burst only for short periods). If it is, move to a bigger type.

### Mini scenario 2: rescue an unreachable server

Server fails its instance status check after a bad `/etc/fstab` edit.

1. Stop the broken instance.
2. Detach its root volume.
3. Attach it as a secondary volume to a helper instance in the same AZ.
4. Mount it, fix `/etc/fstab`, unmount.
5. Reattach it to the original instance as the root device (`/dev/xvda` or `/dev/sda1`, matching the AMI), then start.

This is the classic reason EBS volumes are detachable.

### Mini scenario 3: add a data disk with user data

```bash
#!/bin/bash
DEV=/dev/nvme1n1
if ! file -s $DEV | grep -q filesystem; then mkfs -t xfs $DEV; fi
mkdir -p /data
UUID=$(blkid -s UUID -o value $DEV)
echo "UUID=$UUID /data xfs defaults,nofail 0 2" >> /etc/fstab
mount -a
```

The guard (`grep -q filesystem`) avoids formatting an existing disk. In real use identify disks by `nvme-cli` or the volume id (device order is not guaranteed).

### Integrations

| Service | Use |
|---|---|
| EC2 | The main consumer. |
| EBS snapshots / Data Lifecycle Manager / AWS Backup | Backups ([038](../038-ebs-snapshots/README.md)). |
| KMS | Encryption keys. |
| CloudWatch | Volume metrics and alarms. |
| Auto Scaling / launch templates | Block device mappings define disks per instance ([040](../040-launch-templates/README.md)). |
| ECS / EKS | EBS volumes for tasks and pods (EBS CSI driver on EKS). |
| Compute Optimizer | Recommends volume types and sizes. |

### Monitoring

| Metric | What it tells you |
|---|---|
| `VolumeReadOps`, `VolumeWriteOps` | IOPS used. Compare to your provisioned IOPS. |
| `VolumeReadBytes`, `VolumeWriteBytes` | Throughput used. |
| `VolumeQueueLength` | Waiting requests. Sustained values above a few mean the volume or instance is saturated. |
| `VolumeThroughputPercentage` / `VolumeConsumedReadWriteOps` | For io1/io2: how much of provisioned IOPS you use. |
| `BurstBalance` | gp2/st1/sc1 burst credits left. |
| `VolumeIdleTime` | How long with no I/O. High means you may over-provision. |
| `VolumeStalledIOCheck` | Status check: an I/O problem with the volume. |

Set alarms on `VolumeQueueLength` and on the instance-level EBS metrics (`EBSIOBalance%`, `EBSByteBalance%`).

### Pricing model

- **Storage:** per GB-month provisioned, by type (gp3 is the baseline reference; io2 is higher; st1/sc1 are lower).
- **Performance:** gp3 extra IOPS/throughput; io1/io2 provisioned IOPS per month.
- **Snapshots:** per GB-month of stored changed data (separate bill, see [038](../038-ebs-snapshots/README.md)).
- **No charge for data transfer** between an instance and its volume in the same AZ.
- **Free Tier:** older accounts include 30 GB of EBS for 12 months; newer accounts are credit-based. Check the Free Tier page.

### Troubleshooting

| Symptom / error | Cause | Fix |
|---|---|---|
| `InvalidVolume.ZoneMismatch` | Volume and instance in different AZs | Create the volume in the instance's AZ (or snapshot then restore in the right AZ) |
| `VolumeInUse` on attach | Already attached | Detach first (unmount before!) |
| `mount: wrong fs type, bad option, bad superblock` | No file system or wrong type | `file -s`; `mkfs` only if empty |
| Disk name mismatch | NVMe renaming | Use `lsblk` / UUID in fstab |
| Disk full after resize | File system not grown | `growpart`, `xfs_growfs` / `resize2fs` |
| `VolumeModificationRateExceeded` / cooldown | Modified in the last 6 hours | Wait |
| Slow first reads on restored volume | Lazy loading from snapshot | Initialize with `fio` or `dd`, or enable Fast Snapshot Restore |
| `InvalidParameterCombination` on IOPS | IOPS-to-size ratio exceeded | Increase size or reduce IOPS (limits per type) |
| `ClientError: KMS access denied` | Role lacks KMS permissions | Add `kms:CreateGrant`, `kms:Decrypt`, `kms:GenerateDataKey*` |

## 🔴 Level 3 - Architect: designing with it

### Sizing a volume for performance

Think in three limits and take the lowest:

```mermaid
flowchart LR
    A[Application demand: IOPS and MiB per s] --> B{Volume limit}
    B --> C{Instance EBS limit}
    C --> D[Actual performance]
```

1. **Volume limit:** the IOPS and throughput you provisioned (and maximum for the type).
2. **Instance limit:** each instance type has a maximum EBS bandwidth and IOPS (for example, small types burst for 30 minutes a day then drop to a baseline). Large I/O needs large enough instances.
3. **I/O size:** IOPS counts operations up to 16 KiB (SSD gp3) or 256 KiB; big requests use more operations. Throughput = IOPS x I/O size.

To exceed single-volume limits, **stripe several volumes** with RAID 0 (performance, not safety) or LVM. EBS already replicates inside the AZ, so RAID 1 is rarely worth it.

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| gp3 | Cheap, predictable, tunable | Max IOPS below io2 | Default for 90% of workloads |
| io2 Block Express | Very high IOPS, low latency, higher durability, Multi-Attach | Costly | Tier-1 databases, strict latency SLOs |
| st1 | Cheap high sequential throughput | Poor random I/O, no boot | Logs, streaming, big data |
| sc1 | Cheapest EBS | Slow | Cold, rare reads |
| Instance store | Best raw speed, no extra cost | Ephemeral | Caches, replicated NoSQL, scratch |
| EFS / FSx | Shared across servers and AZs | Higher latency / price per GB | Shared file data, [049](../../05-storage-and-databases/049-efs-and-fsx/README.md) |
| S3 | Cheapest, huge, Regional | Not a block device | Objects, backups, data lakes |
| RDS / Aurora | Managed, autoscaling storage | Less control | Relational DBs unless you need OS access |

### HA and DR

- **Durability vs availability:** EBS volumes are replicated, but **one AZ only**. If the AZ fails, the volume is unavailable. For AZ-level resilience you need: application-level replication across AZs (database replicas), or regular snapshots restored in another AZ.
- **Cross-Region DR:** copy snapshots to a second Region (AWS Backup copy rules). Plan the RTO: restoring a large volume then initializing it takes time; use **Fast Snapshot Restore** on the critical snapshots if the RTO is minutes.
- **Detaching is not a failover plan** for AZ outages.
- The EBS **SLA** and durability figures are published per type; read the current SLA page before quoting numbers in a design doc.

### Security and IAM

- **Encrypt by default**, using a CMK where you need key control, audit (CloudTrail logs every KMS use) or cross-account sharing.
- **IAM:** `ec2:CreateVolume`, `ec2:AttachVolume`, `ec2:DeleteVolume`, `ec2:ModifyVolume`. Use conditions such as `ec2:Encrypted` to deny creating unencrypted volumes, and resource tags to scope who can attach what.
- **Block public sharing of snapshots** (account setting "block public access for EBS snapshots").
- **Wipe:** deleted EBS volumes are scrubbed before reuse by AWS; if you need crypto-erase assurance, delete the CMK.
- **Key policy trap:** if you disable or delete a KMS key, volumes encrypted with it become unreadable. Protect keys with deletion waiting periods and alarms.

Example SCP-style guard (deny unencrypted volumes):

```json
{
  "Effect": "Deny",
  "Action": "ec2:CreateVolume",
  "Resource": "*",
  "Condition": { "Bool": { "ec2:Encrypted": "false" } }
}
```

### Networking

- EBS traffic uses a dedicated path on Nitro instances. Older non-Nitro types share the instance network; check "EBS-optimized".
- EBS I/O does not cross AZs, so there are no data transfer charges and no cross-AZ latency.
- For big restores from snapshots in S3 the speed depends on the snapshot, not your VPC.

### Cost levers

| Lever | How |
|---|---|
| gp2 to gp3 | Usually saves about 20% per GB at equal or better performance |
| Right-size volumes | Provision what you need; grow online later |
| Delete `available` volumes | Orphans from terminated instances |
| Set DeleteOnTermination on non-critical volumes | Avoid orphans |
| st1 or S3 for cold data | Cheaper per GB |
| Snapshot lifecycle | Retention limits (see [038](../038-ebs-snapshots/README.md)) |
| Do not over-provision IOPS | Pay for what you use; review `VolumeConsumedReadWriteOps` |
| Compute Optimizer | Volume recommendations |

### Quotas and limits

- **Volumes per Region** and **total storage per Region per type** (for example, TiB limits for gp3, io2) are quotas; ask for increases.
- **Attachments per instance** depend on type (many Nitro types: up to 28 shared with network interfaces; some up to 128 volumes on newer ones; check the instance type page).
- **Size:** gp3 up to 16 TiB, io2 Block Express up to 64 TiB.
- **Modification:** one change per volume every ~6 hours.
- **Multi-Attach:** up to 16 instances, same AZ, io1/io2 only, Nitro only.
- **Snapshot limits:** see [038](../038-ebs-snapshots/README.md).

### When NOT to use EBS

- You need storage shared by many servers at once: EFS/FSx.
- You need Region-wide durability and cheap bulk storage: S3.
- You can use a managed database that handles its own storage: RDS/Aurora/DynamoDB.
- Your data is scratch and rebuildable and needs extreme speed: instance store.
- You need storage that survives an AZ failure without app-level replication: not EBS alone.

### Alternatives and other clouds

| AWS | GCP | Azure |
|---|---|---|
| EBS gp3 | Persistent Disk (balanced) / Hyperdisk | Managed Disks (Premium SSD v2 / Standard SSD) |
| EBS io2 Block Express | Hyperdisk Extreme | Ultra Disk |
| Instance store | Local SSD | Temporary disk / NVMe local |
| EBS Multi-Attach | Multi-writer disks | Shared disks |
| Regional replication | Regional Persistent Disk (two zones) | ZRS disks |

### Anti-patterns

- Running a single-AZ database on one EBS volume with no replica and no snapshot.
- Leaving gp2 volumes in place for years.
- Storing important data on the root volume of a "stateless" fleet.
- Stuffing everything into one huge volume to get IOPS (gp3 sets IOPS independent of size).
- Unencrypted volumes in a regulated account.
- Using Multi-Attach with a normal file system (data corruption).
- Believing "attached disk = backup".
- Resizing in a panic during an incident with no snapshot first.

## 🌍 Real-world example

**Company:** an e-commerce firm with a self-managed PostgreSQL on EC2 (needs an extension not yet supported by their managed option).

**Starting point:** one `r6i.2xlarge`, a 1 TiB gp2 volume (3,000 IOPS baseline with burst credits). Every day at 09:00, the report job drains the burst balance, queries slow, and checkout latency spikes from 80 ms to 900 ms.

**Redesign:**

```mermaid
flowchart LR
    APP[App servers] --> P[(Primary: r6i.2xlarge, gp3 data 1 TiB 9000 IOPS)]
    P -- streaming replication --> R[(Replica in another AZ, gp3)]
    P -. nightly snapshots .-> SNAP[(EBS snapshots, copied to second Region)]
```

**Reasoning with numbers:**

- gp2 at 1 TiB gives 3,000 baseline IOPS, and the daily burst was gone after about 40 minutes. gp3 with 9,000 provisioned IOPS and 500 MiB/s removes the cliff. Extra cost: about 6,000 IOPS above baseline at a few dollars per month, less than the old premium of gp2 for the same size.
- Checked the instance limit: `r6i.2xlarge` supports well above 9,000 IOPS on a sustained basis, so the instance is not the cap.
- Added a streaming replica in a second AZ (EBS is AZ-bound, so only the database can protect against AZ loss).
- Nightly snapshots plus a cross-Region copy for DR (RPO of 24 hours for the Region-loss case).
- Turned on encryption with a customer managed key and an alarm on `VolumeQueueLength` above 4.

**Result:** p95 checkout latency during reports stayed near 90 ms; storage cost per month went up slightly but the incident count dropped to zero. A later AZ outage failed over to the replica in under two minutes.

## 🧹 Clean up

```bash
# Unmount on the instance first: sudo umount /data  (and remove the fstab line if you added one)
aws ec2 detach-volume --volume-id vol-0123456789abcdef0
aws ec2 wait volume-available --volume-ids vol-0123456789abcdef0
aws ec2 delete-volume --volume-id vol-0123456789abcdef0
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0
```

Check **EC2** then **Volumes** for anything in `available` state, and **Snapshots** for any you made. Confirm in every Region you used.

## ⚠️ Common mistakes

- **Creating a volume in a different AZ** than the instance.
- **Running `mkfs` on a volume with data.**
- **Forgetting to grow the file system** after growing the volume.
- **Relying on device names** instead of UUIDs in fstab.
- **Orphaned `available` volumes** after instance termination.
- **Keeping gp2** when gp3 is cheaper.
- **Thinking EBS survives an AZ outage.**
- **Disabling or deleting the KMS key** used by a volume.
- **Over-provisioned IOPS** you never use.
- **Treating RAID 0 as safe** (one volume failure loses the set).

## ✅ Check yourself

**Beginner**

1. Can you attach an EBS volume in `us-east-1a` to an instance in `us-east-1b`?
2. What happens to a non-root volume when you terminate the instance, by default?
3. After growing a volume from 8 GiB to 20 GiB, `df -h` still shows 8 GiB. Why?

**Architect**

4. A database on gp3 is slow at 3,000 IOPS. What are two things to check and change?
5. How would you protect a single EBS-based database from an AZ outage?

<details>
<summary>Answers</summary>

1. No. Volumes attach only to instances in the same AZ. Snapshot it and restore in the other AZ.
2. It is kept (DeleteOnTermination defaults to false for extra volumes), so it becomes an orphan and keeps costing money.
3. The file system has not been grown. Run `growpart` (if partitioned) and `xfs_growfs` or `resize2fs`.
4. Raise the gp3 IOPS/throughput (volume limit) and verify the instance type's EBS bandwidth limit is high enough; consider io2 if needed.
5. Replicate at the database level to another AZ and keep cross-AZ or cross-Region snapshots. EBS itself is single-AZ.
</details>

## 🎤 Interview questions

<details>
<summary>1. gp2 vs gp3?</summary>

gp2 ties IOPS to size (3 per GiB) with burst credits. gp3 gives a fixed 3,000 IOPS and 125 MiB/s baseline at any size and lets you raise IOPS and throughput independently, usually at a lower price.
</details>

<details>
<summary>2. When would you choose io2 Block Express?</summary>

For latency-sensitive, large, mission-critical databases that need more than gp3's IOPS, very consistent sub-millisecond latency, higher durability or Multi-Attach.
</details>

<details>
<summary>3. How do you encrypt an existing unencrypted volume?</summary>

Take a snapshot, copy it with encryption enabled (choose a KMS key), create a new volume from the encrypted copy, and swap it onto the instance. Enable encryption by default to prevent new unencrypted ones.
</details>

<details>
<summary>4. EBS or instance store?</summary>

EBS for anything that must persist, be snapshotted or moved. Instance store for scratch, caches or data replicated elsewhere that benefits from very fast local disk.
</details>

<details>
<summary>5. A restored volume is slow at first. Why?</summary>

Blocks are loaded lazily from the snapshot in S3 on first access. Initialize the volume by reading all blocks, or enable Fast Snapshot Restore for the snapshot in the needed AZs.
</details>

<details>
<summary>6. Can EBS be shared by multiple instances?</summary>

Only with Multi-Attach on io1/io2 in one AZ with a cluster-aware file system. Otherwise use EFS or FSx.
</details>

## 📚 Official docs

- [Amazon EBS](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)
- [EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
- [Modify a volume (Elastic Volumes)](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-modify-volume.html)
- [EBS encryption](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-encryption.html)
- [Amazon EBS pricing](https://aws.amazon.com/ebs/pricing/)

## 🔗 Related topics

- Previous: [036-amis-and-user-data](../036-amis-and-user-data/README.md)
- Next: [038-ebs-snapshots](../038-ebs-snapshots/README.md)
- Related: [034-ec2](../034-ec2/README.md), [040-launch-templates](../040-launch-templates/README.md), [049-efs-and-fsx](../../05-storage-and-databases/049-efs-and-fsx/README.md), [044-s3](../../05-storage-and-databases/044-s3/README.md)
