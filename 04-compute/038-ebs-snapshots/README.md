# 038. EBS Snapshots

> An EBS snapshot is a point-in-time backup of a volume, stored safely in S3 and used to restore, copy or move disks across AZs, Regions and accounts.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** Roughly $0.01 (a tiny volume and one or two small snapshots kept for under an hour); delete at the end

## 🧠 In plain English (real-world analogy)

Think of **taking photos of a whiteboard** at the end of each meeting.

- The first photo captures the whole board.
- The next day you only need to note **what changed** on the board, not re-photograph everything. (It still looks like a full photo when you view it.)
- You can wipe the board, then rebuild it from any photo.
- You can email a photo to a colleague in another office, who can recreate the board there.
- If you throw away an old photo, the newer ones still make sense, because the system keeps whatever pieces they still rely on.

| Analogy | AWS term |
|---|---|
| The whiteboard | EBS volume |
| A photo | Snapshot |
| Only noting what changed | Incremental snapshots |
| Rebuilding the board from a photo | Creating a volume from a snapshot |
| Emailing a photo | Copying or sharing a snapshot |
| An archive box for old photos | Snapshot Archive tier |
| A bin where deleted photos wait | Recycle Bin for snapshots |

**Where the analogy breaks:** a photo shows only what the board looks like. A snapshot of a **running database** may capture it mid-write, so the copy can be "crash-consistent" but not "application-consistent" unless you take extra steps.

## 🤔 Why does this exist?

- Disks fail, people delete files, bad deployments corrupt data, and ransomware encrypts volumes. You need a way back.
- EBS volumes live in one AZ. A snapshot is stored Regionally, so you can rebuild a volume in **any AZ** of the Region.
- You want backups **without stopping the server** and **without paying for a full copy every time**.
- You want to move data between accounts and Regions (DR, migration, sharing test data).
- Compliance needs retention rules ("keep daily for 35 days, monthly for a year").

## ⚡ In one minute

- A **snapshot** is a copy of an EBS volume at one moment. It is stored in S3 (managed by AWS; you do not see the bucket).
- The **first snapshot is full**; later ones are **incremental**: only changed blocks are stored. Deleting a snapshot never breaks the others.
- Snapshots are **Regional**. Copy them to use another Region or account.
- You can take a snapshot while the volume is in use. It captures what was **written to disk** at that moment (not data still in RAM).
- Automate with **Amazon Data Lifecycle Manager (DLM)** or **AWS Backup**.
- **Restore** by creating a new volume from a snapshot (any AZ in that Region). It loads lazily; **Fast Snapshot Restore (FSR)** removes the warm-up delay.
- Cost levers: retention, the **Archive tier** (cheaper storage, slower and costlier restore), and cleaning up old AMIs/snapshots.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Snapshot | A point-in-time backup of an EBS volume. |
| Incremental | Stores only blocks changed since the last snapshot. |
| Crash-consistent | Like pulling the power plug: data on disk is valid but in-memory data is lost. |
| Application-consistent | The app flushed everything to disk first, so the backup is clean. |
| Restore | Make a new volume from a snapshot. |
| Lazy loading | A restored volume fetches blocks from S3 the first time they are read. |
| FSR | Fast Snapshot Restore: pre-warms a snapshot in chosen AZs so new volumes are fast immediately. |
| DLM | Data Lifecycle Manager: schedules and expires snapshots (and AMIs) by tag. |
| AWS Backup | Central backup service for many resource types, with vaults and policies. |
| Archive tier | A cheaper storage tier for rarely needed snapshots (minimum retention applies). |
| Recycle Bin | A safety net: deleted snapshots/AMIs wait for a retention period and can be recovered. |
| Snapshot lock | Makes a snapshot undeletable for a period (WORM-style protection). |
| Cross-Region copy | Copy of a snapshot into another Region. |
| RPO / RTO | Recovery Point Objective (how much data you can lose) / Recovery Time Objective (how long recovery may take). |
| EBS direct APIs | APIs to read snapshot blocks and write snapshots without a volume. |

## 🟢 Level 1 - Beginner: the basics

### How snapshots work under the hood

A volume is split into blocks (internally, chunks of data). When you take a snapshot:

1. EBS marks the **point in time**. A snapshot request returns right away with state `pending`.
2. In the background it copies **only the blocks that are new or changed since the previous snapshot of that volume** into S3-backed storage. (For the very first snapshot, that is every block that has ever been written.)
3. Each snapshot is a **list of pointers** to blocks. Unchanged blocks are shared with earlier snapshots.
4. When the copy finishes the state becomes `completed`.
5. You can keep using the volume during `pending`. Performance may dip a little for the first snapshot of a very busy volume.

Because each snapshot is a full set of pointers, **you can delete any snapshot** in the chain. EBS keeps the blocks that later snapshots still need. Deleting a middle snapshot is safe; you only free blocks nobody else references.

```mermaid
flowchart LR
    V0[Volume Monday: blocks A B C] --> S1[Snapshot 1: A B C stored]
    V1[Volume Tuesday: A B' C] --> S2[Snapshot 2: stores only B' and points to A and C]
    V2[Volume Wednesday: A B' C'] --> S3[Snapshot 3: stores only C' and points to A and B']
```

### What a snapshot is NOT

- It is **not** a live replica. You cannot attach a snapshot to an instance. You create a volume from it.
- It is **not** instant to restore at full speed (lazy loading, unless you use FSR).
- It does **not** include data in memory or the instance's instance store.
- It is **not** automatically application-consistent.

### Snapshots and AMIs

When you create an AMI from an instance ([036](../036-amis-and-user-data/README.md)), EBS creates a snapshot of each attached volume, and the AMI points to them. You cannot delete a snapshot that an AMI still uses. **Deregister the AMI first**, then delete the snapshot.

### Hands-on lab (about 15 minutes)

**Region: `us-east-1`.** **Cost:** pennies. You need a small volume; use the lab volume from [037](../037-ebs-volumes/README.md) or create a new 2 GiB one.

Goal: snapshot a volume, restore it into a **different AZ**, and prove the data survived.

#### Console steps

1. **EC2** then **Volumes**. Select your volume (for example `lab-data`, in `us-east-1a`).
2. **Actions** then **Create snapshot**. Description `lab-snap-1`. Add tag `Name=lab-snap-1`. Create.
3. Open **Snapshots**. Wait until **Snapshot status** is `completed` (the progress bar reaches 100%).
4. Select the snapshot then **Actions** then **Create volume from snapshot**. Choose **Availability Zone `us-east-1b`**. Create.
5. Attach the new volume to an instance in `us-east-1b`, mount it, and read your file.

#### CLI steps

```bash
# Create a snapshot
aws ec2 create-snapshot --volume-id vol-0123456789abcdef0 \
  --description "lab-snap-1" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=lab-snap-1}]'

# Wait until done
aws ec2 wait snapshot-completed --snapshot-ids snap-0123456789abcdef0

# Check state, size and progress
aws ec2 describe-snapshots --snapshot-ids snap-0123456789abcdef0 \
  --query 'Snapshots[0].[SnapshotId,State,Progress,VolumeSize,StartTime]' --output text

# Restore into another AZ
aws ec2 create-volume --snapshot-id snap-0123456789abcdef0 \
  --availability-zone us-east-1b --volume-type gp3
```

On an instance in `us-east-1b` after attaching:

```bash
sudo mkdir -p /restore
sudo mount /dev/nvme1n1 /restore      # no mkfs! the file system came from the snapshot
cat /restore/hello.txt
```

✅ **You should see:**

- State goes `pending` then `completed`.
- `describe-snapshots` shows `completed  100%  4`.
- The new volume appears in `us-east-1b` with the same size.
- The file contents print exactly as before (for example `hello ebs`).

**What just happened?**

1. EBS recorded the volume's blocks at that moment and stored them in Regional storage.
2. A **new** volume was built in the other AZ from those blocks. The original volume was never touched.
3. That is how you "move" a disk across AZs: snapshot, then create a volume in the target AZ.

Clean up is at the end.

## 🟡 Level 2 - Practitioner: using it for real

### Making snapshots consistent

| Method | Consistency | How |
|---|---|---|
| Plain snapshot of a running volume | Crash-consistent | Easy; fine for many file servers and journaled databases |
| Freeze the file system, snapshot, thaw | Better for file systems | `fsfreeze -f /data`, snapshot, `fsfreeze -u /data` |
| Quiesce the app (flush tables) | Application-consistent | For example `FLUSH TABLES WITH READ LOCK` in MySQL, `pg_backup_start` in PostgreSQL, or use VSS on Windows |
| **Multi-volume snapshot** | Crash-consistent across volumes | `create-snapshots` with `--instance-specification` snapshots all volumes of an instance at the same moment |
| AWS Backup with VSS or pre/post scripts | Application-consistent for Windows | Use the supported VSS integration |
| Stop the instance first | Fully clean | Costs downtime |

Multiple-volume example:

```bash
aws ec2 create-snapshots \
  --instance-specification InstanceId=i-0123456789abcdef0,ExcludeBootVolume=false \
  --description "nightly set" \
  --copy-tags-from-source volume
```

Use this whenever a file system or database spans several volumes (LVM, RAID 0, separate data and log disks).

### Automate with Data Lifecycle Manager (DLM)

DLM creates and deletes snapshots by **schedule** for volumes (or instances) matching **tags**. It is free; you pay for the snapshots.

Console: **EC2** then **Lifecycle Manager** then **Create lifecycle policy**. Choose "EBS snapshot policy", target resources by tag `Backup=daily`, set a schedule (for example every 24 hours at 03:00 UTC), retention (keep the last 14), optional cross-Region copy and **fast snapshot restore**.

Then you only tag volumes:

```bash
aws ec2 create-tags --resources vol-0123456789abcdef0 --tags Key=Backup,Value=daily
```

Why tags? New volumes get protected automatically if they carry the tag: a good use of tag-on-launch rules.

### AWS Backup vs DLM

| | DLM | AWS Backup |
|---|---|---|
| Scope | EBS snapshots and EBS-backed AMIs | EBS, RDS, EFS, DynamoDB, S3, EC2, and more |
| Central management and reports | Basic | Yes, across accounts and Regions with Organizations |
| Vault Lock (immutable) | Use snapshot lock | Backup Vault Lock |
| Cost | Snapshot storage | Backup storage; may differ from raw snapshot pricing |
| Choose when | Simple EBS-only needs | Many services, compliance, multi-account |

### Fast Snapshot Restore (FSR)

Normally a volume made from a snapshot loads blocks the first time you touch them (slow first read, a "cold" restore). With FSR enabled for a snapshot in specific AZs, new volumes made from it are **fully initialised at creation** and deliver their full performance at once. You pay an hourly charge per snapshot per AZ while FSR is enabled, so enable it only on the snapshots and AZs where you need it (for example, golden AMIs for Auto Scaling, or critical DB restore points).

```bash
aws ec2 enable-fast-snapshot-restores \
  --availability-zones us-east-1a us-east-1b \
  --source-snapshot-ids snap-0123456789abcdef0
```

There is also a limit on how many FSR-enabled snapshots you can have per Region (check Service Quotas), and **volume creation credits** govern how many fast-restored volumes you can create in a short burst.

### Copy, share, and encrypt

```bash
# Copy to another Region (run in the DESTINATION Region)
aws ec2 copy-snapshot --source-region us-east-1 \
  --source-snapshot-id snap-0123456789abcdef0 \
  --region us-west-2 --description "DR copy" --encrypted

# Share with another account
aws ec2 modify-snapshot-attribute --snapshot-id snap-0123456789abcdef0 \
  --attribute createVolumePermission --operation-type add \
  --user-ids 123456789012
```

Rules:

- A snapshot copy **can change encryption** (unencrypted to encrypted, or to a different key). That is how you encrypt an existing volume.
- To share an **encrypted** snapshot you must use a **customer managed KMS key** and share the key with the other account.
- Cross-Region copy is incremental if an earlier copy of the same volume's snapshot already exists in that Region.
- Never make snapshots **public** unless you are intentionally publishing data. "Block public access for EBS snapshots" is an account setting and should be on.

### Archive tier

Snapshots in the **Standard tier** are incremental. The **Archive tier** stores a **full copy** of the snapshot at a much lower price per GB, with a 90-day minimum, and restoring takes up to 24-72 hours (check the current docs) and costs a retrieval fee. It is meant for long-term compliance copies you almost never read.

```bash
aws ec2 modify-snapshot-tier --snapshot-id snap-0123456789abcdef0 --storage-tier archive
```

Because archived snapshots are full copies, archiving a snapshot that is mostly shared with other snapshots may cost **more** than keeping it in Standard. Archive only snapshots that are at least a month or two old and rarely needed, and read the pricing page first.

### Recycle Bin and snapshot lock

- **Recycle Bin:** a retention rule (for example 7 days, for all snapshots or those with a tag) keeps deleted snapshots recoverable. It guards against "oops, deleted the wrong one". Recovered items return to normal. You pay for storage while they wait.
- **Snapshot lock:** prevents anyone from deleting a snapshot until the lock expires (governance or compliance mode). Used for ransomware protection and regulation. Compliance mode cannot be undone even by root, so test with governance mode first.

### Mini scenario 1: nightly backups with 14-day retention

1. Tag your volumes `Backup=daily`.
2. Create a DLM policy: daily 03:00 UTC, keep 14, copy tags, cross-Region copy to `us-west-2` keep 7.
3. Create a CloudWatch alarm or use the DLM events in EventBridge to alert if a policy run fails.
4. Test a restore quarterly (a backup you never restored is a hope, not a backup).

### Mini scenario 2: recover a deleted file or corrupted data

1. Find the last good snapshot by date.
2. Create a volume from it in the instance's AZ.
3. Attach as a **secondary** disk and mount it read-only (`mount -o ro,nouuid` on xfs, because its UUID would clash with the original).
4. Copy the files you need back. Detach and delete the temp volume.

### Mini scenario 3: encrypt an unencrypted volume

```bash
aws ec2 create-snapshot --volume-id vol-0123456789abcdef0
aws ec2 copy-snapshot --source-region us-east-1 --source-snapshot-id snap-0123456789abcdef0 \
  --encrypted --kms-key-id alias/my-ebs-key --region us-east-1
aws ec2 create-volume --snapshot-id snap-0fedcba9876543210 --availability-zone us-east-1a
```

Then stop the instance, swap the volumes, start it, and delete the old unencrypted ones when happy.

### Integrations

| Service | How |
|---|---|
| EC2 / AMIs | AMIs are built on snapshots ([036](../036-amis-and-user-data/README.md)). |
| EBS volumes | Source and restore target ([037](../037-ebs-volumes/README.md)). |
| DLM, AWS Backup | Scheduling, retention, copy. |
| KMS | Encryption of snapshots. |
| EventBridge | Events such as `createSnapshot` completion for automation. |
| CloudTrail | Audit who created, shared or deleted snapshots. |
| Organizations / RAM | Multi-account backup governance. |
| Compute Optimizer / Cost Explorer | Find costly or orphaned snapshots. |

### Pricing model

- **Standard tier:** per GB-month of **unique stored data** (incremental). The first snapshot costs roughly the used size; later ones cost the changed data.
- **Archive tier:** a lower per GB-month price on the full snapshot size, a retrieval charge, and a minimum retention (90 days). Early deletion is billed for the remainder.
- **Fast Snapshot Restore:** an hourly charge per snapshot per AZ.
- **Cross-Region copy:** data transfer out plus storage in the destination.
- **Recycle Bin:** storage while items wait.
- **Restores from the Standard tier:** no per-restore fee.
- **EBS direct APIs:** charged per API request.

Always read the current EBS pricing page; the "snapshot size" in the console is the volume size, not the stored size, which is why the console can seem alarming while the bill is small. Check the **Cost Explorer** usage type `EBS:SnapshotUsage`.

### Monitoring

- EventBridge event `EBS Snapshot Notification` (`createSnapshot`, `copySnapshot`, `shareSnapshot`) for success/failure.
- DLM policy status and CloudWatch metrics for DLM.
- AWS Backup job status and Backup Audit Manager.
- Cost and Usage Report to catch growth in `EBS:SnapshotUsage`.
- AWS Config rules to check that volumes have recent snapshots or are tagged.

### Troubleshooting

| Symptom / error | Cause | Fix |
|---|---|---|
| `SnapshotCreationPerVolumeRateExceeded` | More than the allowed concurrent snapshots on a volume | Wait; stagger schedules |
| `InvalidSnapshot.InUse` on delete | An AMI still uses the snapshot | Deregister the AMI, then delete |
| `ConcurrentSnapshotLimitExceeded` | Too many snapshots in `pending` for the account/Region | Wait for them to finish |
| Restored volume is slow | Lazy loading | Initialise (read all blocks) or use FSR |
| `Client.InvalidKMSKey.InvalidState` on copy | Key disabled or pending deletion | Enable the key / use another |
| Cannot share encrypted snapshot | Using AWS managed key `aws/ebs` | Copy to a CMK, share key and snapshot |
| `mount: wrong fs type ... duplicate UUID` | XFS UUID clash with attached original | `mount -o nouuid` or `xfs_admin -U generate` |
| Snapshot bill growing | No retention, old AMIs, orphans | Add DLM retention; delete unused AMIs and their snapshots |
| Snapshot stuck at 99% | Normal for busy volumes; last blocks take time | Wait; check state before assuming failure |

## 🔴 Level 3 - Architect: designing with it

### Design: backup strategy by RPO and RTO

| Requirement | Snapshot design |
|---|---|
| RPO 24 hours, RTO hours | Daily DLM, 14 days retention, restore on demand |
| RPO 1 hour, RTO under 1 hour | Hourly snapshots, FSR on the latest snapshots, scripted restore (Automation runbook) |
| RPO near zero | Not a snapshot job: use database replication (Multi-AZ, streaming replicas) plus snapshots as a second layer |
| Regional disaster survival | Cross-Region copy rule; tested restore in DR Region; capacity planned ([035](../035-instance-types-and-purchasing-options/README.md)) |
| Ransomware / insider | Cross-account copy to a locked-down backup account, snapshot lock, Backup Vault Lock |
| Long-term compliance (years) | Archive tier or AWS Backup cold storage lifecycle |

```mermaid
flowchart LR
    subgraph Prod["Production account us-east-1"]
      VOL[(EBS volumes tagged Backup=daily)] --> DLM[DLM or AWS Backup plan]
      DLM --> SNAP[(Snapshots)]
    end
    SNAP -->|cross-Region copy| DR[(DR Region us-west-2)]
    SNAP -->|cross-account copy| VAULT[(Backup account: locked snapshots)]
```

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| EBS snapshots via DLM | Simple, cheap, native | EBS only, basic reporting | Single account EBS backups |
| AWS Backup | Central, cross-account, vault lock, audit | More setup, priced differently | Enterprise, many services |
| Snapshot archive | Cheapest long-term | Slow, costly restore, 90-day minimum | Compliance copies |
| Application-level backup (pg_dump, RMAN) | Consistent, portable, point-in-time | Slower, needs scripts | DBs needing PITR (point-in-time recovery) |
| Managed DB backups (RDS) | Automated PITR | Only for that service | Use RDS/Aurora where possible |
| AMI-based backup | Whole server image | Heavy, includes all volumes | Instance-level recovery |
| Replication (DB, DRS) | Low RPO | Cost, complexity | Tier-1 systems |

### Consistency and databases

- A crash-consistent snapshot of a **journaled database on one volume** is usually recoverable because the database replays its log, as after a crash. This is acceptable for many uses but not guaranteed.
- With **data and log on separate volumes**, use a multi-volume snapshot so both are from the same instant.
- For strict consistency, quiesce or use the database's own backup mode and take the snapshot inside that window.
- For point-in-time recovery (PITR), snapshots alone are not enough; you also need transaction log archiving.

### High availability and durability

- Snapshots are stored by AWS across multiple AZs in the Region, designed for very high durability. A snapshot survives the loss of a single AZ; the **volume** does not.
- A snapshot is not a high-availability tool: restoring takes minutes to hours.
- Cross-Region copies protect against Region failure. Remember **KMS keys are Regional**: the copy is re-encrypted with a key in the destination Region.
- Test restores on a schedule and measure the actual RTO.

### Security and IAM

- Separate duties: the production account creates snapshots; a **backup account** holds copies; only a small group can delete them.
- IAM actions to guard: `ec2:DeleteSnapshot`, `ec2:ModifySnapshotAttribute`, `ec2:CopySnapshot`, `ec2:LockSnapshot`, `ec2:DisableFastSnapshotRestores`.
- SCP to deny sharing snapshots outside the Organization or deleting locked ones.
- Enable **block public access for EBS snapshots** account-wide.
- Encrypt with a CMK; restrict key use to the backup role; alarm on `ScheduleKeyDeletion`.
- Use CloudTrail and Config to detect public or cross-account shares.
- Snapshots contain **everything on the disk**: secrets, PII, keys. Treat them with the same classification as the volume.

Example condition to stop unencrypted copies:

```json
{
  "Effect": "Deny",
  "Action": "ec2:CopySnapshot",
  "Resource": "*",
  "Condition": { "Bool": { "ec2:Encrypted": "false" } }
}
```

### Networking

Snapshot traffic uses AWS internal networks and does not use your VPC bandwidth or NAT. Cross-Region copy incurs inter-Region data transfer charges. EBS direct APIs can use VPC endpoints (interface endpoint for `ebs`) for private access.

### Cost levers

| Lever | Detail |
|---|---|
| Retention discipline | The biggest lever. Keep as few as the policy needs |
| Delete orphaned snapshots | Snapshots of volumes that no longer exist and AMIs that are gone |
| Archive tier | For old compliance copies (check break-even) |
| Disable FSR when not needed | It bills hourly per AZ per snapshot |
| Avoid needless cross-Region copies | Copy only critical data and fewer restore points |
| Exclude temp volumes | Use tags so scratch volumes are not backed up (DLM tag targeting) |
| Reduce churn | A volume that rewrites all its blocks daily produces big incremental snapshots (for example swap or temp files on the data volume) |
| Review with Cost Explorer | Group by usage type and tag |

### Quotas and limits

- **Snapshots per Region**: a high default (check Service Quotas).
- **Concurrent snapshots in `pending`** per Region and per volume; the rate for creating snapshots of the same volume is limited (for example, one snapshot at a time per volume, with frequency limits).
- **Cross-Region copies** in progress per destination are limited (often 20 concurrent per destination).
- **FSR:** limited number of FSR-enabled snapshots per Region and volume creation credits.
- **Archive:** minimum 90 days; restore time hours to days.
- **Sharing:** limited number of accounts per snapshot (check current doc).
- **Lock:** compliance mode locks cannot be shortened.

### When NOT to use snapshots

- You need **continuous** or sub-minute RPO: use replication.
- You need table-level or point-in-time restore for a relational DB: use native DB backups, RDS/Aurora PITR.
- You back up **S3** or **EFS** data: use their own versioning/replication or AWS Backup.
- You want long-term cheap archive of huge cold data on non-EBS stores.

### Alternatives and other clouds

| AWS | GCP | Azure |
|---|---|---|
| EBS snapshot | Persistent Disk snapshot (incremental) | Managed disk snapshot (incremental) |
| Data Lifecycle Manager | Snapshot schedules | Azure Backup policies |
| AWS Backup | Backup and DR Service | Azure Backup / Recovery Services vault |
| Snapshot archive | Archive snapshots | Cool/archive tier for backups |
| Cross-Region copy | Multi-regional snapshot location | GRS backup / copy |
| Fast Snapshot Restore | Not equivalent (instant snapshots in some cases) | Instant restore |

### Anti-patterns

- No restore test, ever.
- Keeping production backups only in the same account and Region as production.
- Relying on snapshots as the only plan for a database that needs PITR.
- Snapshotting a database with data and logs on separate volumes using separate calls.
- Letting snapshots accumulate forever.
- Sharing encrypted snapshots by switching to the default key and then discovering it cannot be shared.
- Enabling FSR on everything.
- Leaving "public" snapshots from an old experiment.

## 🌍 Real-world example

**Company:** a healthcare analytics firm with 120 EBS volumes (about 40 TiB total) across prod accounts. Ransomware readiness is now a board topic.

**Before:** ad-hoc scripts took snapshots; no retention; nobody had ever restored one. Snapshot bill about $2,400 per month (mostly orphans), and an audit flagged public shares from an old test.

**After:**

```mermaid
flowchart TD
    A[Tag Backup=tier1 or tier2] --> B[AWS Backup plans via Organizations]
    B --> C[Tier1: hourly 48 hours, daily 35 days]
    B --> D[Tier2: daily 14 days]
    C --> E[Cross-Region copy to us-west-2]
    C --> F[Copy to backup account vault with Vault Lock]
    G[Quarterly restore test automation] --> H[Report: measured RTO]
```

**Numbers and reasoning:**

- 120 volumes of which 30 are tier 1 (databases). Tier 1: hourly for 48 hours plus daily for 35 days, copied cross-Region and to a locked vault in a separate account. Tier 2: daily for 14 days.
- Orphan clean-up (snapshots of deleted volumes and AMIs older than a year) removed about 60% of the old bill.
- Restore test: a 1 TiB database volume restored from a snapshot, with FSR enabled on the latest tier 1 snapshots in two AZs, met the RTO goal of 30 minutes (restore plus database recovery). Without FSR the first full scan took more than 3 hours at degraded speed.
- Ransomware drill: an attacker with prod admin could delete prod snapshots but not those in the backup account vault (delete permission absent, Vault Lock in compliance mode after a trial period).
- New monthly snapshot cost: about $1,900, with much better coverage. The key outcome was that restores were proven and protected.

## 🧹 Clean up

```bash
aws ec2 delete-snapshot --snapshot-id snap-0123456789abcdef0
aws ec2 delete-snapshot --snapshot-id snap-0fedcba9876543210   # any DR or encrypted copy you made
aws ec2 detach-volume --volume-id vol-0aaaaaaaaaaaaaaaa
aws ec2 delete-volume --volume-id vol-0aaaaaaaaaaaaaaaa        # the restored lab volume
aws ec2 disable-fast-snapshot-restores --availability-zones us-east-1a us-east-1b \
  --source-snapshot-ids snap-0123456789abcdef0                 # only if you enabled FSR
```

Also delete any DLM lifecycle policy you created (**EC2** then **Lifecycle Manager**), Recycle Bin rules, and check **Snapshots** and **Volumes** in every Region you used. A snapshot used by an AMI must wait until the AMI is deregistered.

## ⚠️ Common mistakes

- **Never testing a restore.**
- **Thinking a snapshot is application-consistent.**
- **Deleting an AMI but leaving its snapshots** (or vice versa: you cannot delete a snapshot still used by an AMI).
- **No retention rule**, so cost grows forever.
- **Keeping backups only in the same Region and account.**
- **Making encrypted snapshots with the default `aws/ebs` key** and then needing to share them.
- **Leaving FSR on** and paying every hour.
- **Believing the console "Size" is the billed size.** You pay for unique stored data.
- **Restoring into the wrong AZ** and being unable to attach.
- **Public snapshots** that leak data.

## ✅ Check yourself

**Beginner**

1. Are snapshots stored on the volume itself?
2. If you delete the first snapshot in a chain, do later ones break?
3. How do you move a disk from `us-east-1a` to `us-east-1b`?

**Architect**

4. Your RTO is 20 minutes for a 2 TiB database volume. What snapshot feature matters and why?
5. How do you protect backups from an attacker who has full admin on the production account?

<details>
<summary>Answers</summary>

1. No. They are stored in AWS-managed S3-backed storage, Regionally, separate from the volume.
2. No. EBS keeps the blocks still needed by later snapshots, so each snapshot stays fully restorable.
3. Take a snapshot and create a new volume from it in the target AZ, then attach it to an instance there.
4. Fast Snapshot Restore, because without it the restored volume loads blocks lazily from S3 and is slow at first. Pair it with a rehearsed restore process.
5. Copy snapshots to a separate backup account with restricted delete rights, use snapshot lock or Backup Vault Lock, and restrict key access (separate KMS key owned by the backup account).
</details>

## 🎤 Interview questions

<details>
<summary>1. How do incremental snapshots work?</summary>

After the first full snapshot, each snapshot stores only the blocks changed since the previous one and references unchanged blocks from earlier snapshots. Every snapshot is independently restorable, and deleting one frees only blocks no other snapshot uses.
</details>

<details>
<summary>2. What is the difference between crash-consistent and application-consistent?</summary>

Crash-consistent matches the disk as if power was cut: on-disk data is valid but in-memory writes are lost. Application-consistent means the app flushed and paused writes (or used VSS) before the snapshot so no recovery is needed.
</details>

<details>
<summary>3. DLM or AWS Backup?</summary>

DLM for simple EBS-only schedules in an account. AWS Backup for multi-service, multi-account, compliance, vault lock and centralised reporting.
</details>

<details>
<summary>4. How would you do cross-Region DR for EBS-based servers?</summary>

Scheduled snapshots with a cross-Region copy rule (re-encrypted with a key in the target Region), AMIs copied too, infrastructure as code in the DR Region, regular restore drills, and reserved capacity if the RTO is tight.
</details>

<details>
<summary>5. When is the snapshot Archive tier a bad idea?</summary>

For snapshots that share most blocks with others (archive stores a full copy so it may cost more), for anything you may need within 90 days, or if you need fast restores.
</details>

<details>
<summary>6. How do you recover from an accidental snapshot deletion?</summary>

If a Recycle Bin retention rule was in place, restore it from the Recycle Bin within the retention period. Otherwise it is gone, which is why Recycle Bin and snapshot lock exist.
</details>

## 📚 Official docs

- [Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
- [Amazon Data Lifecycle Manager](https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-lifecycle.html)
- [Fast snapshot restore](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-fast-snapshot-restore.html)
- [Archive Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-archive.html)
- [Amazon EBS pricing](https://aws.amazon.com/ebs/pricing/)
- [AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)

## 🔗 Related topics

- Previous: [037-ebs-volumes](../037-ebs-volumes/README.md)
- Next: [039-ssm-session-manager](../039-ssm-session-manager/README.md)
- Related: [036-amis-and-user-data](../036-amis-and-user-data/README.md), [034-ec2](../034-ec2/README.md), [044-s3](../../05-storage-and-databases/044-s3/README.md), [049-efs-and-fsx](../../05-storage-and-databases/049-efs-and-fsx/README.md)
