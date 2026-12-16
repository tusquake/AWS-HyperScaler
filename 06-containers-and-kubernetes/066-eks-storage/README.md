# 066. EKS Storage (EBS, EFS, FSx and S3 for Pods)

> Pods die and move, so their disk must live outside them. EKS storage means using CSI drivers to attach EBS, EFS, FSx or S3 to pods through PersistentVolumes.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** roughly $0.15 for a small EKS cluster plus one 1 GiB EBS volume for an hour or two (delete at the end)

> Region used in all examples: **us-east-1**. Account id `123456789012` is a placeholder.

## 🧠 In plain English (real-world analogy)

Think of a **hotel**.

- Guests (pods) check in and out all the time. A guest can be moved to a different room (node) at any moment.
- The **room's minibar** is the container's own disk. When the guest leaves, the minibar is emptied. Nothing stays.
- A **storage locker in the basement** keeps your suitcase safe. Any guest with the right ticket can collect it, even after moving rooms.
- Some lockers are **private** (one guest at a time). Some are **a shared warehouse** (many guests at once).
- The **ticket** you hand over says "I want a locker of this size and type". The hotel staff then find or build one for you.

| Analogy | Kubernetes / AWS term |
|---|---|
| Guest | Pod |
| Room | Node (an EC2 instance) |
| Minibar | Container writable layer or `emptyDir` |
| Private locker | EBS volume (one node at a time) |
| Shared warehouse | EFS or FSx (many nodes at once) |
| The ticket you hand in | PersistentVolumeClaim (PVC) |
| The locker itself | PersistentVolume (PV) |
| Hotel staff who build lockers | CSI driver and StorageClass |

**Where the analogy breaks:** a hotel locker is always in the same building. An EBS volume lives in **one Availability Zone** (a separate data centre group). If your pod moves to a node in another zone, it cannot reach its volume. That surprise bites many teams.

## 🤔 Why does this exist?

- Containers are **disposable**. A restart wipes everything written inside the container.
- Databases, queues, upload folders and model files must **survive** pod restarts and node replacement.
- Kubernetes itself does not know how to talk to AWS disks. It needs a **plug-in** that speaks the AWS API.
- Different workloads need different storage: fast single-owner block disk, shared file system, or cheap object storage.
- Developers should say "give me 20 GiB of fast disk" and not worry about calling AWS APIs by hand.

## ⚡ In one minute

- Pod data is lost on restart unless you use a **PersistentVolume (PV)**.
- You ask for storage with a **PersistentVolumeClaim (PVC)**. A **StorageClass** says what kind.
- A **CSI driver** (Container Storage Interface) is the plug-in that creates and attaches the real AWS storage.
- **EBS CSI driver**: block disk, one node at a time (ReadWriteOnce), locked to one AZ. Good for databases.
- **EFS CSI driver**: shared NFS file system, many pods and many AZs at once (ReadWriteMany). Good for shared content.
- **FSx CSI drivers** (Lustre, NetApp ONTAP, OpenZFS, Windows) for special needs. **Mountpoint for S3 CSI driver** mounts an S3 bucket as a folder.
- EKS clusters do **not** ship with the EBS CSI driver on standard mode. You install it as an **EKS add-on**. **EKS Auto Mode** includes it for you.
- Fargate pods support only **EFS** (and ephemeral storage), not EBS.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Volume | A folder mounted into a container. Can be temporary or persistent. |
| emptyDir | A temporary folder that lives as long as the pod lives on that node. |
| PV (PersistentVolume) | A piece of real storage registered in the cluster. |
| PVC (PersistentVolumeClaim) | A request from a pod for storage of a size and type. |
| StorageClass | A recipe: which driver, which disk type, which options. |
| CSI | Container Storage Interface. A standard plug-in API between Kubernetes and any storage system. |
| Provisioner | The driver name in a StorageClass, such as `ebs.csi.aws.com`. |
| Dynamic provisioning | The PV is created automatically when a PVC appears. |
| Access mode | Who may mount it: ReadWriteOnce (RWO), ReadWriteMany (RWX), ReadOnlyMany (ROX), ReadWriteOncePod (RWOP). |
| Reclaim policy | What happens to the disk when the PVC is deleted: `Delete` or `Retain`. |
| StatefulSet | A workload type that gives each pod its own stable name and its own PVC. |
| Volume binding mode | `Immediate` or `WaitForFirstConsumer` (create the volume only when a pod is scheduled). |
| AZ | Availability Zone, an isolated data centre group inside a Region. |
| IRSA / Pod Identity | Ways to give an AWS role to a Kubernetes service account. The CSI controller uses one. |

## 🟢 Level 1 - Beginner: the basics

### Theory: why a pod's disk disappears

A container image is read-only layers. When a container starts, Kubernetes adds a thin **writable layer** on top. Everything you write there goes away when the container is removed. A pod restart creates a **new** container with a fresh layer.

Kubernetes solves this with **volumes**. A volume is a directory the kubelet (the node agent) mounts into the container. There are two families:

1. **Ephemeral** volumes (`emptyDir`, ConfigMap, Secret). They live and die with the pod.
2. **Persistent** volumes. They are backed by real storage outside the pod and survive.

### Theory: the three objects

Kubernetes separates **who needs storage** from **who provides it**.

```mermaid
flowchart LR
    Dev["Developer writes a PVC: 20Gi, class gp3"] --> SC["StorageClass gp3"]
    SC --> CSI["EBS CSI driver (controller)"]
    CSI -->|"CreateVolume API call"| EBS["EBS volume vol-0abc in us-east-1a"]
    CSI --> PV["PersistentVolume created and bound to the PVC"]
    PV --> Pod["Pod mounts it at /data"]
```

What happens, step by step, with **dynamic provisioning**:

1. You create a PVC asking for 20 GiB with `storageClassName: gp3`.
2. The StorageClass names a provisioner (`ebs.csi.aws.com`). The **CSI controller** pod sees the PVC.
3. The controller calls the AWS EC2 API `CreateVolume`. EBS makes the disk.
4. The controller creates a **PV** object that points at the volume and binds it to your PVC.
5. When a pod using the PVC is scheduled to a node, the controller calls `AttachVolume`. The **CSI node** pod on that node formats the disk (ext4 by default) and mounts it into the container.

Two parts of the driver:

| Part | Runs as | Job |
|---|---|---|
| Controller | Deployment | Talks to AWS APIs: create, delete, attach, detach, snapshot. Needs IAM permissions. |
| Node plugin | DaemonSet (one per node) | Formats and mounts the volume on that node. |

### The four storage choices at a glance

| Option | Type | Shared across pods? | Across AZs? | Typical use |
|---|---|---|---|---|
| `emptyDir` | Node local | Only containers in the same pod | No | Scratch space, caches |
| EBS (gp3) | Block | One node at a time (RWO) | No, one AZ | Databases, queues, single-writer apps |
| EFS | NFS file system | Yes (RWX) | Yes | Shared files, CMS uploads, shared models |
| FSx for Lustre | Parallel file system | Yes | One AZ (typical) | ML training, HPC, fast scratch with S3 link |
| S3 via Mountpoint | Object as folder | Yes, mostly read | Yes | Large read-heavy datasets |

### Install the EBS CSI driver (standard mode)

On an EKS cluster **without Auto Mode** you install the driver as an add-on. The driver's controller needs an IAM role. Since EKS Pod Identity is the simpler approach, the console flow can create that role for you.

> If your cluster uses **EKS Auto Mode**, skip this section. Auto Mode runs the EBS CSI capability for you, and its StorageClass provisioner is `ebs.csi.eks.amazonaws.com` (different from the add-on's `ebs.csi.aws.com`). Do not mix the two names in one StorageClass.

### First hands-on: a pod that keeps its data

**Cost:** an EKS control plane has a small hourly fee, plus node EC2 time, plus about $0.08 per GiB-month for gp3 (so pennies for 1 GiB). Check the EKS and EBS pricing pages. Delete everything the same day.

**Prereq:** an existing EKS cluster named `my-cluster` and `kubectl` working (see [063-eks-overview-and-architecture](../063-eks-overview-and-architecture/README.md)).

**Console steps:**

1. EKS -> Clusters -> `my-cluster` -> **Add-ons** -> **Get more add-ons**.
2. Select **Amazon EBS CSI Driver** -> Next.
3. For IAM access choose **Pod Identity** and let the console create the role (policy `AmazonEBSCSIDriverPolicy`). Create.
4. Wait until status is **Active**.

**CLI steps:**

```bash
aws eks describe-addon-versions --addon-name aws-ebs-csi-driver \
  --query 'addons[0].addonVersions[0].addonVersion' --output text

aws eks create-addon --cluster-name my-cluster --addon-name aws-ebs-csi-driver \
  --region us-east-1

aws eks describe-addon --cluster-name my-cluster --addon-name aws-ebs-csi-driver \
  --query 'addon.status' --output text
```

> Note: with the CLI you must also create the IAM role and Pod Identity association yourself (see [067-eks-security-irsa-and-pod-identity](../067-eks-security-irsa-and-pod-identity/README.md)). The console path above does it in one click, which is easier for a first try.

**Create a StorageClass, PVC and pod** (save as `ebs-demo.yaml`):

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
provisioner: ebs.csi.aws.com
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
parameters:
  type: gp3
  encrypted: "true"
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: demo-pvc
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: gp3
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: demo
spec:
  containers:
    - name: app
      image: public.ecr.aws/docker/library/busybox:stable
      command: ["sh", "-c", "date >> /data/log.txt; sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: demo-pvc
```

```bash
kubectl apply -f ebs-demo.yaml
kubectl get pvc demo-pvc
kubectl get pv
kubectl exec demo -- cat /data/log.txt
```

**✅ You should see:**

- `kubectl get pvc` shows `STATUS Bound` (it may show `Pending` until the pod is scheduled, because of `WaitForFirstConsumer`).
- `kubectl get pv` lists a volume with `RECLAIM POLICY Delete` and `STORAGECLASS gp3`.
- The `cat` prints one date line.

**Prove it survives:**

```bash
kubectl delete pod demo
# re-apply only the pod part (or run kubectl apply -f ebs-demo.yaml again)
kubectl apply -f ebs-demo.yaml
kubectl exec demo -- cat /data/log.txt
```

You should now see **two** date lines. The first one survived.

**What just happened?**

- The StorageClass told the driver to make a `gp3` EBS volume, encrypted.
- `WaitForFirstConsumer` made the driver wait until the pod was placed, so the disk was created in the **same AZ** as the node.
- Deleting the pod did not delete the PVC or the volume. The new pod re-attached the same disk.

## 🟡 Level 2 - Practitioner: using it for real

### Theory: AZ pinning and topology

An EBS volume exists in exactly one AZ and can attach only to an EC2 instance in that same AZ. If the scheduler picked a node in `us-east-1b` but the volume was created in `us-east-1a`, the pod would be stuck forever.

Two defences:

1. `volumeBindingMode: WaitForFirstConsumer`. The volume is created **after** the scheduler picks a node. The driver stores the zone as **node affinity** on the PV.
2. After creation, the PV carries `nodeAffinity` for that zone. The scheduler will only place the pod in that zone from then on.

Consequence for HA: if that AZ goes down, the pod **cannot** start in another AZ using that same volume. You need replication at the app layer (a database replica in another AZ) or snapshots/restore, or EFS.

### Access modes explained

| Mode | Meaning | EBS | EFS | Notes |
|---|---|---|---|---|
| ReadWriteOnce (RWO) | One **node** may mount it read-write | Yes | Yes | Several pods on the same node can still share it |
| ReadWriteOncePod (RWOP) | Exactly one **pod** | Yes | No | Stricter. Good to avoid double writers |
| ReadWriteMany (RWX) | Many nodes read-write | Block mode only with special setups | Yes | EFS is the usual answer |
| ReadOnlyMany (ROX) | Many nodes read-only | Rare | Yes | |

### EBS: choosing disk type and performance

Set via StorageClass `parameters`:

| Parameter | Example | Meaning |
|---|---|---|
| `type` | `gp3`, `io2`, `st1`, `sc1` | Volume type |
| `iops` | `"6000"` | Provisioned IOPS (gp3 baseline is 3,000) |
| `throughput` | `"250"` | MiB/s for gp3 (baseline 125) |
| `encrypted` | `"true"` | Encrypt with KMS |
| `kmsKeyId` | key ARN | Use your own KMS key |
| `csi.storage.k8s.io/fstype` | `ext4` or `xfs` | File system type |

gp3 lets you buy IOPS and throughput **separately** from size. That is why gp3 is the sensible default and gp2 is legacy. See [037-ebs-volumes](../../04-compute/037-ebs-volumes/README.md).

### Scenario 1: StatefulSet with one disk per replica

A StatefulSet uses `volumeClaimTemplates` so each replica gets its own PVC (`data-db-0`, `data-db-1`, ...).

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db
  replicas: 3
  selector:
    matchLabels: { app: db }
  template:
    metadata:
      labels: { app: db }
    spec:
      containers:
        - name: db
          image: public.ecr.aws/docker/library/postgres:16
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef: { name: db-secret, key: password }
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: gp3
        resources:
          requests:
            storage: 20Gi
```

Key facts:

- Each pod keeps its identity. `db-1` always re-attaches to `data-db-1`.
- With `topologySpreadConstraints` the three replicas land in three AZs, and each disk is created in its pod's AZ.
- Deleting the StatefulSet does **not** delete the PVCs. You must delete them yourself (this protects data, but it also leaves cost behind).

### Scenario 2: shared files with EFS

EFS is an NFS (Network File System) service. Many pods in many AZs mount the same file system. Install the **Amazon EFS CSI Driver** add-on (`aws-efs-csi-driver`) and make sure the EFS has **mount targets** in each AZ with a security group that allows **TCP 2049** from the nodes.

Dynamic provisioning with **EFS access points** (each PVC gets its own sub-folder with its own owner):

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs-sc
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: fs-0123456789abcdef0
  directoryPerms: "700"
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-uploads
spec:
  accessModes: ["ReadWriteMany"]
  storageClassName: efs-sc
  resources:
    requests:
      storage: 5Gi
```

The `5Gi` is required by Kubernetes but **not enforced**. EFS grows as you write and you pay for what you store. See [049-efs-and-fsx](../../05-storage-and-databases/049-efs-and-fsx/README.md).

Fargate pods can mount EFS (static provisioning with a PV that references the file system). They cannot use EBS.

### Scenario 3: read big datasets from S3

The **Mountpoint for Amazon S3 CSI driver** mounts a bucket as a directory. It is built for **large, sequential reads** (training data, media). It is **not** a full POSIX file system: no renaming files, limited appends, no hard links. Use it when your code reads objects and you do not want to copy them to disk first. Static provisioning only: you create a PV that names the bucket.

Permissions go through a Pod Identity or IRSA role that allows `s3:GetObject` and `s3:ListBucket` on that bucket.

### Expanding, snapshotting and cloning

| Task | How |
|---|---|
| Grow a volume | Set `allowVolumeExpansion: true`, then edit the PVC size to a bigger number. Can only grow, never shrink. EBS has a cool-down (about 6 hours) between modifications. |
| Snapshot | Install the external snapshotter CRDs and controller, create a `VolumeSnapshotClass` with driver `ebs.csi.aws.com`, then a `VolumeSnapshot`. Creates an EBS snapshot. |
| Restore / clone | New PVC with `dataSource` pointing at the VolumeSnapshot. |
| Backup at scale | Use [051-aws-backup](../../05-storage-and-databases/051-aws-backup/README.md); it supports EBS and EFS. |

Growing example:

```bash
kubectl patch pvc demo-pvc -p '{"spec":{"resources":{"requests":{"storage":"2Gi"}}}}'
kubectl get pvc demo-pvc -w
```

### Reclaim policy: Delete vs Retain

| Policy | When the PVC is deleted | Use |
|---|---|---|
| `Delete` (default for dynamic) | The EBS volume is deleted too | Dev, caches, anything reproducible |
| `Retain` | PV and volume stay; you clean up by hand | Production data you cannot lose |

Set `reclaimPolicy: Retain` in the StorageClass for important data.

### Pricing model basics

| Storage | You pay for |
|---|---|
| EBS | Provisioned GiB-month, plus provisioned IOPS/throughput above baseline, plus snapshot storage |
| EFS | GiB-month stored (by storage class: Standard, Infrequent Access, Archive), plus throughput if provisioned, plus data access for IA tiers |
| FSx | Provisioned capacity, throughput, backups (varies by type) |
| S3 | GiB-month, requests, data transfer |

You pay for EBS even when no pod uses it. Check the pricing pages for numbers in your Region.

### Monitoring

- `kubectl describe pvc <name>` shows events such as `ProvisioningFailed`.
- `kubectl get events --sort-by=.lastTimestamp` is the fastest first look.
- CloudWatch EBS metrics: `VolumeQueueLength`, `VolumeReadOps`, `BurstBalance` (older types).
- Kubelet exports volume usage metrics (`kubelet_volume_stats_used_bytes`) that Prometheus scrapes. Alert at 80% full because a full disk crashes databases.
- CloudWatch Container Insights can show storage usage per pod.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| PVC stays `Pending` | No CSI driver installed, or wrong `provisioner` name | `kubectl get csidriver`; install the add-on; match the name to the driver (add-on: `ebs.csi.aws.com`, Auto Mode: `ebs.csi.eks.amazonaws.com`) |
| `UnauthorizedOperation` or `AccessDenied` in controller logs | Controller IAM role missing or wrong | Attach `AmazonEBSCSIDriverPolicy` via Pod Identity or IRSA; restart the `ebs-csi-controller` pods |
| Pod `ContainerCreating` forever with `Multi-Attach error` | An RWO disk still attached to the old node | Wait for detach (up to several minutes) or fix the stuck old pod |
| `node(s) had volume node affinity conflict` | Volume is in AZ-a but no free node in AZ-a | Add capacity in that AZ; use `WaitForFirstConsumer`; spread nodes across AZs |
| EFS mount `timed out` | Security group blocks 2049, or no mount target in that AZ | Open TCP 2049 from node SG; add mount targets |
| `exceeded maximum volume count` | Instance type has an attachment limit | Use bigger instances or fewer volumes per node |
| Resize stuck at `FileSystemResizePending` | File system resize runs only when pod is running | Make sure a pod mounts the PVC |

## 🔴 Level 3 - Architect: designing with it

### Design patterns

1. **Stateless first.** Keep state in managed services (RDS, DynamoDB, S3, ElastiCache). Pods stay disposable. Use PVs only when you truly need local disk.
2. **One disk per replica with app-level replication.** Databases such as PostgreSQL with a replica in each AZ. The disk is AZ-local, the data is replicated by the app.
3. **Shared nothing + object store.** Workers read inputs from S3 and write outputs to S3. Use `emptyDir` for scratch.
4. **Shared file tier.** EFS for CMS media, shared model weights, home directories, or build caches that many pods read.
5. **High-performance scratch.** FSx for Lustre linked to an S3 bucket for ML training. Data is lazily loaded from S3 and results are exported back.

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| EBS gp3 | Cheap, fast, low latency, tunable IOPS | One AZ, one node at a time, attach limits per instance | Single-writer database or queue with replicas across AZs |
| EBS io2 | Very high IOPS and durability | Expensive | Latency-critical databases |
| EFS | Multi-AZ, shared, elastic | Higher latency than EBS, cost per GiB higher, NFS semantics | Shared content, many writers |
| FSx for Lustre | Huge throughput, S3 integration | Mostly single-AZ, provisioned capacity | ML/HPC |
| FSx for NetApp ONTAP / OpenZFS | Snapshots, clones, multi-protocol | More complex, costs more | Lift-and-shift of enterprise apps |
| Mountpoint for S3 | Cheap, unlimited, no copy | Not POSIX, read-heavy only | Read-only datasets |
| Managed database (RDS/Aurora) instead of PV | Backups, patching, HA by AWS | Less control, per-hour cost | Almost always for relational data |
| Local NVMe instance store | Fastest, free with instance | Lost on node stop/replace | Caches, temp shuffle data |

### HA and DR

- **EBS** gives 99.8% to 99.9% annual durability for most types (io2 Block Express is higher). Data is replicated inside one AZ only. An AZ outage makes the volume unreachable.
- **Pattern for AZ failure:** replicate at the application layer, or take frequent snapshots (via AWS Backup) and restore into another AZ. Restoring from a snapshot is slow for big volumes unless you use fast snapshot restore (extra cost).
- **EFS** stores across multiple AZs by default (Regional file systems). One Zone classes exist for cheaper, single-AZ storage.
- **Cross-region DR:** AWS Backup copy rules for EBS and EFS, or EFS Replication.
- Test the restore. A backup never restored is a hope, not a plan. See [118-disaster-recovery](../../14-reliability-engineering/118-disaster-recovery/README.md).

### Security and IAM

- **Controller identity:** give the CSI controller only the managed policy it needs (`AmazonEBSCSIDriverPolicy`) through **Pod Identity** or IRSA, never through the node role.
- **Encryption at rest:** set `encrypted: "true"` in every StorageClass, or turn on EBS encryption by default for the account in the Region. Use a customer-managed KMS key when you need key-level audit and revocation. The controller's role needs KMS grant permissions on that key.
- **EFS:** enable encryption at rest at creation (cannot be added later), use TLS in transit (`mountOptions: ["tls"]` for static, EFS CSI supports encryption in transit), and use **access points** to force a user ID and root directory per application.
- **Least privilege for S3 mounts:** scope the role to one bucket and prefix.
- **Pod security:** `fsGroup` in the pod `securityContext` lets non-root containers write to the volume.
- **Data residue:** deleting a PVC with `Delete` policy removes the data. With `Retain` data may linger. Decide who cleans up.

### Networking

- EBS traffic goes over the instance's dedicated EBS network path (EBS-optimised), not your VPC data path.
- EFS and FSx traffic uses **mount targets / ENIs inside your VPC**. Put them in private subnets and allow only the node security group.
- Cross-AZ traffic to EFS mount targets is still charged unless you mount via the same-AZ target (the driver prefers the local one).

### Cost levers

- Use **gp3** over gp2 and size IOPS separately. Right-size volumes; you cannot shrink them.
- Turn on **EFS Lifecycle** to move cold files to Infrequent Access or Archive.
- Delete orphaned PVs and snapshots. `kubectl get pv` plus the EC2 console "Volumes - available" filter finds leaks.
- Use `Delete` reclaim for dev namespaces.
- Prefer S3 over a disk for large rarely touched data.

### Quotas and limits to know

| Limit | Detail |
|---|---|
| EBS volumes per instance | Depends on instance type (shared with ENIs on many Nitro types; check the instance's documented attachment limit) |
| EBS volume size | gp3 up to 16 TiB (check current docs) |
| EBS modification cool-down | About 6 hours between modifications of the same volume |
| EFS | Mount targets one per AZ per file system; throughput quotas per file system. Check EFS quotas page |
| Pod Identity associations | Up to 5,000 per cluster |

Verify current numbers on the EBS and EFS quota pages before you design near a limit.

### When NOT to use PVs

- You can use a managed database instead.
- The data is easy to rebuild or cache. Use `emptyDir`.
- You need cross-region active-active storage. Use DynamoDB global tables, S3 replication or app-level design.
- You want to run on **Fargate** and need block storage. Fargate has no EBS PVs. Use EFS or ephemeral storage (default 20 GiB, configurable).

### Alternatives and cloud equivalents

| AWS | GCP (GKE) | Azure (AKS) |
|---|---|---|
| EBS CSI | Compute Engine Persistent Disk CSI | Azure Disk CSI |
| EFS CSI | Filestore CSI | Azure Files CSI |
| FSx for Lustre CSI | Managed Lustre | Azure Managed Lustre |
| Mountpoint for S3 CSI | Cloud Storage FUSE CSI | Blob CSI (BlobFuse) |

### Anti-patterns

- Running a production database on a single pod and a single EBS volume with no replica and no tested backup.
- Using `Immediate` binding with single-AZ node groups and later scaling to other AZs.
- Forgetting `allowVolumeExpansion: true`, then having to migrate data to grow a disk.
- Using EFS for a database data directory (latency and locking problems).
- Relying on the node IAM role for the CSI driver.
- Treating `emptyDir` as durable.

## 🌍 Real-world example

**Story:** "ShopCo" runs a product catalogue on EKS. They have three kinds of data.

1. **PostgreSQL** (3 replicas, 100 GiB each). Written to gp3 EBS, one PVC per pod via StatefulSet. Cost for storage: 3 x 100 GiB x gp3 rate, a few tens of dollars a month (check the pricing page). Replicas are spread across 3 AZs so an AZ failure leaves 2 healthy copies.
2. **Product images** (2 TiB, mostly cold). These went in S3, served by CloudFront. First design used EFS and was about an order of magnitude more per GiB, so they moved it.
3. **Shared theme files** (5 GiB, read by 40 web pods). EFS with RWX, mounted read-only.

```mermaid
flowchart TD
    W["40 web pods"] --> EFS["EFS (themes, 5 GiB)"]
    W --> S3["S3 + CloudFront (images, 2 TiB)"]
    DB0["db-0 (AZ a)"] --> V0["EBS gp3 100 GiB"]
    DB1["db-1 (AZ b)"] --> V1["EBS gp3 100 GiB"]
    DB2["db-2 (AZ c)"] --> V2["EBS gp3 100 GiB"]
    DB0 <-->|"streaming replication"| DB1
    DB1 <-->|"streaming replication"| DB2
    BK["AWS Backup nightly"] --> V0
```

**Reasoning:** each tier uses the cheapest storage that meets its access pattern. Block for the single-writer database, NFS only where many writers or readers need a shared POSIX path, and S3 for bulk. A nightly AWS Backup plan copies snapshots to a second Region for disaster recovery.

**Incident:** an AZ outage took `db-1` down. Kubernetes could not re-attach its volume in another AZ, so the pod stayed Pending. That was expected. Traffic was served by the other two replicas. After the AZ recovered the pod came back with its data intact.

## 🧹 Clean up

Delete workloads first so the controller removes the volumes. Do **not** delete the cluster before the PVCs.

```bash
kubectl delete pod demo
kubectl delete pvc demo-pvc
kubectl get pv                      # should be empty (Delete policy removed the EBS volume)
kubectl delete storageclass gp3
```

Check for leftovers in the EC2 console -> Volumes (filter state `available`), or:

```bash
aws ec2 describe-volumes --region us-east-1 \
  --filters Name=status,Values=available \
  --query 'Volumes[].{id:VolumeId,size:Size}'
```

If you installed the add-on only for this lab and you are done with the cluster:

```bash
aws eks delete-addon --cluster-name my-cluster --addon-name aws-ebs-csi-driver
```

Delete any snapshots and EFS file systems you created, and the cluster itself if it was created for this lab.

## ⚠️ Common mistakes

1. **No CSI driver installed.** The PVC stays Pending and the error is easy to miss.
2. **Using `Immediate` binding** and ending up with a volume in the wrong AZ.
3. **Wrong provisioner name** after enabling Auto Mode (`ebs.csi.eks.amazonaws.com`) or switching to the add-on (`ebs.csi.aws.com`).
4. **Assuming PVCs are deleted with a StatefulSet.** They are not. You keep paying.
5. **Using `Delete` reclaim for production data.**
6. **Trying EBS on Fargate.** Not supported.
7. **Forgetting TCP 2049** in the EFS security group.
8. **Expecting the PVC size on EFS to limit usage.** It does not.
9. **Skipping encryption** and later discovering you cannot encrypt in place.

## ✅ Check yourself

**Beginner**

1. Why is data written inside a container lost on restart?
2. What is the difference between a PV and a PVC?
3. Which storage can many pods in different AZs mount at the same time, EBS or EFS?

<details><summary>Answers</summary>

1. The container's writable layer is deleted with the container. A restart makes a new one.
2. A PV is the real storage object. A PVC is a pod's request for storage that binds to a PV.
3. EFS. EBS is limited to one AZ and (normally) one node at a time.

</details>

**Architect**

4. Your three-replica database loses one AZ. Explain why a pod is stuck Pending and how your design should handle it.
5. Compare EFS, EBS and S3 (Mountpoint) for a 20 TiB training dataset read by 50 pods. Which do you pick and why?

<details><summary>Answers</summary>

4. Its EBS volume lives in the failed AZ and cannot attach elsewhere. Design with app-level replicas in other AZs so traffic continues, and keep backups to restore the replica in another AZ if needed.
5. S3 with Mountpoint (or FSx for Lustre linked to S3 if you need high throughput): it is far cheaper per GiB than EFS, reads scale across pods, and EBS cannot be shared among 50 pods. Choose Lustre when the training loop needs POSIX semantics and very high throughput.

</details>

## 🎤 Interview questions

<details><summary>1. What does a CSI driver do?</summary>
It is the plug-in that lets Kubernetes create, attach, mount, resize and snapshot external storage. The controller part calls cloud APIs, the node part mounts volumes on each node.
</details>

<details><summary>2. Why use WaitForFirstConsumer?</summary>
It delays volume creation until a pod is scheduled, so the zone-bound EBS volume is created in the same AZ as the chosen node.
</details>

<details><summary>3. How do you give each StatefulSet replica its own disk?</summary>
Use `volumeClaimTemplates`. Kubernetes creates one PVC per replica and keeps the pairing stable across restarts.
</details>

<details><summary>4. EBS vs EFS: when each?</summary>
EBS for low-latency single-writer block storage like databases. EFS for shared, multi-AZ, many-writer POSIX file access.
</details>

<details><summary>5. How does the EBS CSI controller get AWS permissions?</summary>
Through an IAM role mapped to its service account with EKS Pod Identity or IRSA, using `AmazonEBSCSIDriverPolicy`. Auto Mode handles this for you.
</details>

<details><summary>6. How do you grow a PVC?</summary>
Allow expansion in the StorageClass and edit the PVC to a larger size. Shrinking is not supported.
</details>

## 📚 Official docs

- [Amazon EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)
- [Scale cluster compute with Karpenter and Cluster Autoscaler](https://docs.aws.amazon.com/eks/latest/userguide/autoscaling.html)

## 🔗 Related topics

- Previous: [065-eks-networking-and-ingress](../065-eks-networking-and-ingress/README.md)
- Next: [067-eks-security-irsa-and-pod-identity](../067-eks-security-irsa-and-pod-identity/README.md)
- Related: [037-ebs-volumes](../../04-compute/037-ebs-volumes/README.md), [049-efs-and-fsx](../../05-storage-and-databases/049-efs-and-fsx/README.md), [051-aws-backup](../../05-storage-and-databases/051-aws-backup/README.md), [064-eks-node-groups-and-fargate](../064-eks-node-groups-and-fargate/README.md)
