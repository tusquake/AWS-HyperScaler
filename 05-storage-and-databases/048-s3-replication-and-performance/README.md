# 048. S3 Replication and Performance

> Replication automatically copies S3 objects to another bucket (same or different Region or account) for safety and speed. Performance tuning makes uploads and downloads fast at any scale.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~65 min | **Cost to practice:** a few cents for tiny objects in two buckets (delete both at the end; replication and cross-Region transfer are billed, check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Think of **a newspaper publisher with printing presses in several cities**.

**Replication:** every time the head office finishes a page, a courier delivers a copy to a second printing house in another city. If the main building burns down, the second house still has every page. Readers in the other city also get their paper faster because it is printed near them.

**Performance:** to move a thousand parcels fast you do not use one van on one road. You use many vans on many roads at once (parallel requests), you cut huge packages into pieces and ship the pieces in parallel (multipart), and you drop parcels at a nearby depot that uses a private motorway to the main warehouse (Transfer Acceleration).

| Newspaper analogy | S3 term |
|---|---|
| Main printing house | **Source bucket** |
| Second printing house | **Destination bucket** |
| The courier | **Replication** (done by S3 using an IAM role) |
| Same city vs another country | **SRR** (same-Region) vs **CRR** (cross-Region) |
| "Delivery within 15 minutes guaranteed" | **Replication Time Control (RTC)** |
| Many vans, many roads | **Parallel requests across prefixes** |
| Cutting a big package into pieces | **Multipart upload** and **byte-range GETs** |
| Local depot and private motorway | **S3 Transfer Acceleration** |
| One phone number that routes callers to the nearest house | **Multi-Region Access Point** |

> 💡 **Where the analogy breaks:** couriers deliver in order and you can see them. S3 replication is **asynchronous and not ordered**, objects can arrive in any order, and **it only copies what happens after you enable it** (old objects need an extra job).

---

## 🤔 Why does this exist?

- **Disaster recovery:** a Region-wide outage or a compromised account should not take your only copy.
- **Compliance:** some rules demand a copy in a second geographic location or in a separate account.
- **Latency:** users in Europe read faster from a bucket in Europe than from one in Virginia.
- **Data sharing and aggregation:** copy logs from many accounts into one central bucket.
- **Environments:** copy production data to test (live copy for analytics).
- **Scale:** one request stream is never enough for large data. You need to understand how S3 scales so you can use it well.
- **Speed over long distances:** a single TCP connection across the world is slow. Special paths and parallelism fix this.

---

## ⚡ In one minute

- **Replication** copies **new objects** automatically and asynchronously to a destination bucket. It needs **versioning on both buckets** and an **IAM role** that S3 assumes.
- **CRR** (cross-Region) for DR and latency; **SRR** (same-Region) for log aggregation, account separation, and compliance copies.
- Replication is **not retroactive.** Existing objects need **S3 Batch Replication**.
- Most objects replicate in seconds to minutes. **S3 Replication Time Control (RTC)** adds a service-level target: **99.99% of objects within 15 minutes**, with metrics and alarms, for an extra fee.
- **Delete markers** can replicate (optional). **Permanent version deletes do not**, which protects the destination.
- **Replicas are not re-replicated** automatically (no chaining by default, but you can set up two-way replication).
- **Performance:** S3 scales per prefix (**3,500 write and 5,500 read requests per second per prefix**), so use parallelism, multipart upload, byte-range reads, **Transfer Acceleration**, **CloudFront**, and for ultra-low latency **S3 Express One Zone**.
- **Multi-Region Access Points** give one global endpoint over replicated buckets.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Replication** | Automatic copying of new objects from a source bucket to a destination |
| **CRR / SRR** | Cross-Region Replication / Same-Region Replication |
| **Replication rule** | One entry that says what to replicate (filter) and where (destination) |
| **Replication role** | IAM role that S3 assumes to read from the source and write to the destination |
| **Replica** | The copy in the destination bucket. Its status shows `REPLICA` |
| **Replication status** | `PENDING`, `COMPLETED`, `FAILED` (on source) or `REPLICA` (on destination) |
| **RTC** | Replication Time Control, the 15-minute SLA option with metrics |
| **Batch Replication** | A job (S3 Batch Operations) that replicates objects that already existed or failed earlier |
| **Replica modification sync** | Copies metadata changes (tags, ACLs) made on the replica back to the source (two-way setups) |
| **Delete marker replication** | Optional copying of delete markers |
| **Prefix (performance)** | The part of the key before the last `/`. Each prefix has its own request rate budget |
| **Multipart upload** | Upload large objects in parts, in parallel |
| **Byte-range fetch** | Download only part of an object with the `Range` header; parallel ranges speed up large reads |
| **Transfer Acceleration** | Uploads go to the nearest AWS edge location and then over the AWS backbone to the bucket |
| **Edge location** | A small AWS site near users (the same ones CloudFront uses) |
| **MRAP** | Multi-Region Access Point: one global endpoint routing to buckets in several Regions |
| **Backoff and retry** | Wait longer between retries when S3 says "slow down" (HTTP 503) |
| **RTT** | Round-trip time: how long a message takes to go and come back |

---

## 🟢 Level 1 - Beginner: the basics

### How replication works under the hood (the mental model)

1. You write an object to the **source** bucket. S3 stores it durably and returns success to you immediately. **Your write is not slowed** by replication.
2. S3 sees that the new version matches a **replication rule** and queues it. The object's replication status on the source becomes `PENDING`.
3. A background process uses your **replication role** to read the object version (and its metadata and tags) and write it to the **destination** bucket, even in another Region or account.
4. When the copy lands, the source status becomes `COMPLETED` and the destination object shows `REPLICA`.
5. If something goes wrong (permissions, a missing KMS key, the destination deleted), the status becomes `FAILED`, and you see failures in metrics and events.

```mermaid
flowchart LR
    W["Writer"] -->|"1. PUT (success returned)"| S["Source bucket<br/>us-east-1<br/>versioning ON"]
    S -->|"2. queue + 3. copy via IAM role"| D["Destination bucket<br/>eu-west-1<br/>versioning ON"]
    S -.->|"status: PENDING then COMPLETED"| S
    D -.->|"status: REPLICA"| D
```

Why asynchronous? Because writing synchronously to a faraway Region would make every write slow and fail whenever the faraway Region is down. S3 chooses availability and speed first and catches up in the background. That is why replication is a **recovery** tool, not a live second database.

### Rules for replication to work

| Requirement | Why |
|---|---|
| **Versioning enabled on source and destination** | S3 replicates specific versions |
| **A replication IAM role** | S3 needs permission to read the source and write the destination |
| **Destination bucket must exist** (CRR: different Region; SRR: same Region) | S3 does not create it |
| **If objects use SSE-KMS**, enable that option and give KMS permissions on both keys | Otherwise encrypted objects are skipped or fail |
| **Bucket owner enforced** on destination is fine | Ownership override handled by the rule |

### What is and is not replicated

| Replicated | Not replicated by default |
|---|---|
| **New** objects created **after** the rule exists | Objects that existed before (use Batch Replication) |
| Object data, metadata, tags | Objects that are themselves replicas (no chaining) |
| Delete markers, if you turn that on | Permanent deletes of specific versions |
| SSE-S3 and (if configured) SSE-KMS objects | Lifecycle actions (expirations and transitions are not copied) |
| Object Lock retention info (with the right options) | Objects in Glacier Flexible Retrieval or Deep Archive classes may not replicate (check current docs) |

### Performance in one picture

```mermaid
flowchart LR
    C["Client"] --> P1["Prefix a/"]
    C --> P2["Prefix b/"]
    C --> P3["Prefix c/"]
    P1 --> B["Bucket"]
    P2 --> B
    P3 --> B
```

S3 scales **horizontally**. Each prefix can sustain about **3,500 write-type and 5,500 read-type requests per second**, and S3 automatically splits the index as the load grows. If you need more, spread across prefixes and send requests in parallel.

### First hands-on: replicate between two buckets

**Cost:** two buckets with a few bytes, plus a tiny cross-Region transfer. Use **SRR (same Region)** to keep it simplest, or two Regions for CRR. Region examples: source in **us-east-1**, destination in **us-east-1** (SRR) or `us-west-2` (CRR).

**Console steps**

1. Create two buckets: `my-bucket-123-src` and `my-bucket-123-dst`. **Enable Bucket Versioning on both.**
2. In the source bucket, go to **Management, Replication rules, Create replication rule**.
3. Rule name `copy-all`, status **Enabled**, scope **Apply to all objects**.
4. Destination: **Choose a bucket in this account**, pick `my-bucket-123-dst`.
5. IAM role: **Create new role**.
6. Leave other options off for now. Save. When asked "Replicate existing objects?" choose **No** for this lab.
7. Upload `hello.txt` to the source bucket.

✅ **You should see** (in about a minute) `hello.txt` appear in the destination bucket, with **Replication status: REPLICA** there, and **COMPLETED** on the source object's details.

**Same with the CLI**

```bash
# 1) Buckets and versioning (add --region and location constraint for non us-east-1)
aws s3 mb s3://my-bucket-123-src
aws s3 mb s3://my-bucket-123-dst
aws s3api put-bucket-versioning --bucket my-bucket-123-src --versioning-configuration Status=Enabled
aws s3api put-bucket-versioning --bucket my-bucket-123-dst --versioning-configuration Status=Enabled

# 2) Role trust policy: allow S3 to assume it  (save as trust.json)
#    {"Version":"2012-10-17","Statement":[{"Effect":"Allow",
#      "Principal":{"Service":"s3.amazonaws.com"},"Action":"sts:AssumeRole"}]}
aws iam create-role --role-name s3-repl-lab-role --assume-role-policy-document file://trust.json

# 3) Role permissions (save as perms.json)
#    {"Version":"2012-10-17","Statement":[
#      {"Effect":"Allow","Action":["s3:GetReplicationConfiguration","s3:ListBucket"],
#       "Resource":"arn:aws:s3:::my-bucket-123-src"},
#      {"Effect":"Allow","Action":["s3:GetObjectVersionForReplication","s3:GetObjectVersionAcl","s3:GetObjectVersionTagging"],
#       "Resource":"arn:aws:s3:::my-bucket-123-src/*"},
#      {"Effect":"Allow","Action":["s3:ReplicateObject","s3:ReplicateDelete","s3:ReplicateTags"],
#       "Resource":"arn:aws:s3:::my-bucket-123-dst/*"}]}
aws iam put-role-policy --role-name s3-repl-lab-role --policy-name repl --policy-document file://perms.json

# 4) Replication configuration (save as repl.json)
#    {"Role":"arn:aws:iam::123456789012:role/s3-repl-lab-role",
#     "Rules":[{"ID":"copy-all","Priority":1,"Status":"Enabled",
#       "Filter":{},"DeleteMarkerReplication":{"Status":"Disabled"},
#       "Destination":{"Bucket":"arn:aws:s3:::my-bucket-123-dst"}}]}
aws s3api put-bucket-replication --bucket my-bucket-123-src --replication-configuration file://repl.json

# 5) Test
echo "hello replication" > hello.txt
aws s3 cp hello.txt s3://my-bucket-123-src/hello.txt
sleep 30
aws s3api head-object --bucket my-bucket-123-dst --key hello.txt
aws s3api head-object --bucket my-bucket-123-src --key hello.txt    # shows ReplicationStatus
```

The comment lines show the content of each JSON file; save each as its own file first. Role permissions for KMS or tags can differ; the Console builds the exact policy for you.

✅ **You should see** `"ReplicationStatus": "REPLICA"` on the destination object and `"COMPLETED"` on the source object.

**What just happened?**

- You created a **rule** with an empty filter (all objects).
- S3 assumed your role, copied the new version, and marked statuses.
- Only objects uploaded **after** the rule were copied. Anything older would have been skipped.

---

## 🟡 Level 2 - Practitioner: using it for real

### Rule anatomy

```json
{
  "ID": "critical-data",
  "Priority": 1,
  "Status": "Enabled",
  "Filter": { "Prefix": "critical/" },
  "DeleteMarkerReplication": { "Status": "Enabled" },
  "Destination": {
    "Bucket": "arn:aws:s3:::my-bucket-123-dr",
    "StorageClass": "STANDARD_IA",
    "ReplicationTime": { "Status": "Enabled", "Time": { "Minutes": 15 } },
    "Metrics": { "Status": "Enabled", "EventThreshold": { "Minutes": 15 } }
  }
}
```

| Setting | Meaning |
|---|---|
| **Filter** | Prefix and/or tags to limit what replicates. Use `And` for combinations |
| **Priority** | If several rules match, the highest-priority number wins conflicts |
| **DeleteMarkerReplication** | Replicate delete markers or not. Permanent version deletes never replicate |
| **Destination.StorageClass** | Store replicas in a cheaper class (for example `STANDARD_IA`, `ONEZONE_IA`, `GLACIER_IR`) |
| **Destination.Account + AccessControlTranslation** | Make the destination account the owner (cross-account) |
| **EncryptionConfiguration + SourceSelectionCriteria** | Replicate SSE-KMS objects, naming the destination KMS key |
| **ReplicationTime (RTC) + Metrics** | 15-minute SLA and per-minute metrics |
| **ExistingObjectReplication** | Replicate existing objects (set up via the console option or Batch Replication) |

### Cross-account and KMS replication

When the destination is in **another account**:

1. The **destination bucket policy** must allow the source replication role to `ReplicateObject`, `ReplicateDelete`, `ReplicateTags`, and (if needed) `ObjectOwnerOverrideToBucketOwner`.
2. In the rule, set **ownership translation** so the destination account owns the replicas.
3. For SSE-KMS objects: enable `SourceSelectionCriteria.SseKmsEncryptedObjects`, give the destination KMS key in the rule, and allow the role `kms:Decrypt` on the source key and `kms:Encrypt` (and `GenerateDataKey`) on the destination key. The destination key must be in the **destination Region** (or be a multi-Region key).

### Replicating existing objects: S3 Batch Replication

A rule alone copies **only new objects**. To bring the older ones across:

1. In the console, when you create or edit the rule, choose **Replicate existing objects**, which launches a Batch Operations job, or
2. Create a **S3 Batch Operations** job of type "Replicate" using an Inventory report or a generated manifest as input.

Batch Replication also **retries objects that previously failed** to replicate. It is a one-off job billed per object processed plus the normal replication costs.

### S3 Replication Time Control (RTC)

| Aspect | Detail |
|---|---|
| Target | 99.99 percent of new objects within **15 minutes** |
| Extras | Replication metrics (bytes and operations pending, **latency**), and S3 events when an object misses 15 minutes |
| Price | An extra per-GB charge on top of replication, plus CloudWatch metrics. Check the pricing page |
| Use when | Compliance or business rules require predictable RPO (recovery point objective, how much data you can afford to lose) |

Without RTC, replication is "typically within minutes" but there is **no SLA**. Large objects and bursts can take longer.

### Monitoring replication

- Turn on **Replication metrics** (CloudWatch): `OperationsPendingReplication`, `BytesPendingReplication`, `ReplicationLatency`.
- Subscribe to **S3 event notifications** for `s3:Replication:OperationFailedReplication`, `OperationMissedThreshold`, `OperationReplicatedAfterThreshold`.
- Check an object's status with `head-object` (`ReplicationStatus`).
- Create CloudWatch alarms on pending bytes rising and on failures.

### Mini scenario 1: DR copy in another Region

- Source `app-data-prod` in us-east-1, destination `app-data-dr` in us-west-2 (different **KMS key** in us-west-2).
- Rule replicates everything with delete markers **off**, so accidental deletes do not propagate. Replicas go to `STANDARD_IA` to save cost.
- RTC is on, because the recovery point objective is 15 minutes.
- A quarterly **DR test** reads from the replica to prove it works.

### Mini scenario 2: central log archive (SRR, cross-account)

- Many workload accounts write logs to local buckets. Each has an SRR rule to a **central log-archive bucket in a security account**, with ownership translation to the archive account.
- The archive bucket has Object Lock (compliance), so even the workload accounts' admins cannot alter the archive.

### Mini scenario 3: two-way replication (active-active-ish)

Create rules in both directions between buckets in two Regions. Turn on **replica modification sync** so tag and metadata changes flow both ways. S3 does not re-replicate objects that are themselves replicas, so there is no infinite loop. But **conflicts** (the same key written in both places at once) are resolved by "last writer wins" on version timestamp. Design keys so each Region writes distinct prefixes when possible. Put a **Multi-Region Access Point** in front (see Level 3).

### Performance: the essentials

#### 1. Parallelism across prefixes

The per-prefix budgets (about 3,500 write-type and 5,500 read-type requests per second) mean:

- A single prefix like `logs/` can sustain about 5,500 reads per second.
- Spread data across `logs/2026/12/16/a/`, `.../b/` to multiply throughput. Ten parallel prefixes means about 55,000 reads per second.
- **You do not need random hash prefixes anymore** for performance, and the old advice is obsolete. You only need enough distinct prefixes for the request rate you need.

#### 2. Multipart upload and parallel byte-range GETs

| Action | How | Why |
|---|---|---|
| **Big uploads** | Multipart (above about 100 MB, required above 5 GB). Parts of 8 to 16 MiB or more, many in parallel | Higher total throughput; retry only failed parts |
| **Big downloads** | Several `Range` requests in parallel (aligned to part sizes, for example 8 to 16 MB each) | Uses more connections; parallel reads |
| **Many small files** | Many parallel workers | One request has fixed latency. Parallelism hides it |

AWS CLI tuning:

```bash
aws configure set default.s3.max_concurrent_requests 20
aws configure set default.s3.multipart_threshold 64MB
aws configure set default.s3.multipart_chunksize 16MB
```

(Defaults are 10 concurrent requests, 8 MB threshold and chunk. These configuration keys are documented in the CLI S3 configuration guide.)

#### 3. Transfer Acceleration

Uploads (or downloads) go to the **nearest edge location** over a short hop on the public internet, and then travel over the **AWS private backbone** to the bucket's Region. Long distances and flaky links benefit the most.

```bash
aws s3api put-bucket-accelerate-configuration --bucket my-bucket-123 \
  --accelerate-configuration Status=Enabled

# Use the accelerated endpoint
aws s3 cp bigfile.bin s3://my-bucket-123/bigfile.bin \
  --endpoint-url https://s3-accelerate.amazonaws.com
```

Rules: the bucket name must be DNS-compliant and **contain no dots**; it works on **general purpose** buckets; you pay an **extra per-GB charge** only when acceleration actually speeds up the transfer (AWS reports this in its docs). There is a speed comparison tool on the AWS site to test your location.

#### 4. CloudFront for downloads

For public or global reads of the same objects, **CloudFront** caches at the edge, so most requests never reach S3. It is the answer to "my website images are slow in Asia" and also reduces S3 request and egress cost.

#### 5. Retry with exponential backoff

S3 may return **HTTP 503 SlowDown** when a prefix scales up or is overloaded. The AWS SDKs retry automatically with backoff. Add jitter (random delay) in your own code.

#### 6. Same-Region compute and the Common Runtime

- Keep EC2, Lambda, and containers in the **same Region** as the bucket. Cross-Region reads cost money and add 50 to 150 ms of latency per request.
- Use the **AWS Common Runtime (CRT)**-based clients where available (newer CLI v2 and SDK builds use it for high-throughput transfers) and **Mountpoint for Amazon S3** for file-style read access in high-throughput workloads.

#### 7. S3 Express One Zone for latency

For workloads making huge numbers of small requests (ML training data loaders, interactive analytics), **directory buckets** with Express One Zone return data with single-digit millisecond latency and cheaper requests. Compute must sit in the same Availability Zone to get the benefit.

### Performance quick reference

| Need | Technique |
|---|---|
| Upload a 10 GB file fast | Multipart with parallel parts (CLI does it), Transfer Acceleration if far away |
| Download a 50 GB file fast | Parallel range GETs |
| Millions of small objects per second | Many prefixes, many workers, Express One Zone if latency matters |
| Serve a global audience | CloudFront |
| Reduce latency for users in two continents | Replicate and use a Multi-Region Access Point |
| Fewer 503 SlowDown | Spread across prefixes, backoff with jitter, ramp load gradually |
| Speed up analytics scans | Larger Parquet files (128 MB to 1 GB), partitioning, compression |

### Integrations

| Service | Note |
|---|---|
| **CloudWatch** | Replication and request metrics |
| **EventBridge** | Replication failure events |
| **S3 Batch Operations** | Batch Replication jobs |
| **KMS** | Cross-Region keys for replicated encrypted data |
| **CloudFront** | Caching, with S3 as private origin |
| **AWS Backup** | Complements replication with point-in-time recovery |
| **Route 53 / MRAP** | Routing to replicas |
| **IAM / Organizations** | Cross-account permissions and guardrails |

### Pricing model basics

- **Replication:** you pay for **storage** in the destination, **PUT requests** for the replicas, **inter-Region data transfer** (CRR) per GB, and optional **RTC** per GB and **replication metrics**. SRR has no inter-Region transfer fee.
- **Transfer Acceleration:** extra per-GB fee on accelerated transfers.
- **Multi-Region Access Point:** per-GB routing fee and normal data transfer.
- **CloudFront:** egress from CloudFront is cheaper per GB than from S3 at scale, and S3-to-CloudFront transfer is free.
- Replication roughly doubles storage cost for replicated data, so replicate only what you need (use prefix or tag filters) and use cheaper replica classes.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Objects stay `PENDING` | Backlog, large objects, or permission trouble | Check replication metrics; if RTC is off there is no SLA |
| `FAILED` status | Role lacks permissions; destination bucket policy blocks; KMS permission missing; destination versioning suspended | Fix permissions; run Batch Replication to retry |
| Old objects not copied | Replication is not retroactive | Run Batch Replication |
| A deleted source object still exists in the destination | Delete markers not replicated, or permanent deletes never replicate | Expected. Enable delete marker replication if you want deletes mirrored |
| Replicas missing for encrypted objects | KMS option not enabled or key access missing | Enable SSE-KMS replication and key permissions in both Regions |
| `503 SlowDown` | Too many requests on one prefix too fast | Spread prefixes, backoff, ramp up gradually |
| Uploads slow over long distances | One connection, high RTT | Multipart in parallel, Transfer Acceleration |
| Acceleration not helping | Client is close to the bucket's Region | No benefit; skip it |
| Transfer Acceleration error with dots in bucket name | Dots break TLS wildcard matching | Use a dot-free bucket name |
| CRR bill higher than expected | Inter-Region transfer and PUTs plus storage on both sides | Filter, use cheaper replica class, avoid replicating churny temp data |

---

## 🔴 Level 3 - Architect: designing with it

### Replication topology patterns

| Pattern | Shape | Use |
|---|---|---|
| **One-way DR** | A to B | Backup of record, compliance copy |
| **Fan-out** | A to B, A to C (several rules or destinations) | DR plus analytics copy |
| **Aggregation** | Many to one | Central logs or security lake |
| **Two-way** | A to B and B to A | Active-active reads/writes (careful with conflicts) |
| **Chain** | A to B, B to C | S3 does not chain automatically; create explicit rules on B (replicas are not re-replicated unless configured as supported by current docs) |

```mermaid
flowchart LR
    subgraph R1["us-east-1"]
    A["bucket-a"]
    end
    subgraph R2["eu-west-1"]
    B["bucket-b"]
    end
    A <-->|"two-way CRR + replica modification sync"| B
    MR["Multi-Region Access Point<br/>global endpoint"] --> A
    MR --> B
```

### Multi-Region Access Points (MRAP)

- One **global endpoint** (a name ending in `.mrap`) that fronts buckets in multiple Regions.
- Requests are routed over the AWS network to the **closest healthy bucket** (active-active) or to a designated active bucket (active-passive, with a **failover control** to shift traffic in minutes).
- Requires versioning and replication between the buckets. Gives lower latency and easy failover without changing application code.
- Costs: a routing fee per GB, plus data transfer. Features and request types supported are narrower than for plain buckets, so check the compatibility list.

### Choosing a DR approach

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **No replication, versioning only** | Cheap | Region loss means data loss | Re-creatable data |
| **SRR to another account** | Account compromise protection, cheap | No Region isolation | Log archives, ransomware defence |
| **CRR (no RTC)** | Region isolation, lower cost | No SLA on lag | Most DR needs |
| **CRR + RTC** | 15-minute target and visibility | Extra cost | Strict RPO, regulated data |
| **Two-way CRR + MRAP** | Low-latency global reads, fast failover | Conflicts, double cost, more complexity | Global apps with active-active need |
| **AWS Backup cross-Region copies** | Central policy and point-in-time restore | Not continuous | Backup governance |
| **Batch copy jobs on schedule** | Full control | Not near-real-time | Periodic snapshots |

### Replication semantics you must design around

- **Eventual, not transactional:** the replica can lag. Applications that read from the replica after a failover may miss the latest writes (that is the **RPO**).
- **Order is not guaranteed** across objects. Do not rely on "manifest arrives after all parts". Use a completion marker with a check or event-driven validation.
- **Deletes:** decide deliberately whether delete markers replicate. Replicating them mirrors accidents. Not replicating them leaves orphans.
- **Lifecycle is per bucket.** Set rules on the destination yourself.
- **Replica ownership and encryption:** plan KMS keys per Region and cross-account policies before rollout.
- **Object Lock** works with replication if you configure both sides; replicated retention settings can be preserved.
- **Replication of replicas and chaining** have rules that can change, so read the current documentation before depending on them.

### HA, DR and SLA

- RPO equals replication lag: seconds to minutes normally, 15 minutes with RTC target.
- RTO (recovery time objective) depends on how fast you can **point applications to the replica**: change config, flip an MRAP failover control, or Route 53 failover. Practise this.
- Failover is not automatic for plain CRR. Failback means replicating changes back (a reverse rule) or a Batch Replication job.
- Remember the **S3 SLA** covers availability of the service per Region, not your data lag.

### Security and IAM

| Item | Practice |
|---|---|
| **Replication role** | Least privilege, specific buckets only, trust policy for `s3.amazonaws.com`, with `aws:SourceAccount` and `aws:SourceArn` conditions to avoid confused-deputy use |
| **Destination bucket policy** | Allow only the source role, ownership translation to the DR account |
| **KMS** | Separate key per Region, key policies allow the replication role, alarms on key disabling |
| **Account separation** | Destination in another account for ransomware resilience |
| **Guardrails** | SCP that blocks deleting replication configuration on critical buckets |
| **MRAP** | IAM policies on the MRAP plus bucket policies; both need to allow |

### Networking

- CRR traffic uses the AWS backbone and is billed per GB as inter-Region transfer.
- Transfer Acceleration uses edge locations (public internet to the edge, then AWS network).
- VPC gateway endpoints keep your in-Region S3 traffic off the NAT gateway. For cross-Region reads from a VPC, a gateway endpoint only covers the **same Region**; for other Regions use the public endpoint, interface endpoints, or peering.
- Direct Connect or VPN to S3 for large on-premises ingest can be combined with parallel multipart uploads.

### Cost levers

1. **Replicate only what matters** (prefix and tag filters).
2. **Cheaper storage class for replicas** (Standard-IA, One Zone-IA, Glacier Instant Retrieval) when the replica is rarely read.
3. **SRR instead of CRR** when Region isolation is not required.
4. **Skip RTC** unless the SLA is needed.
5. **Do not replicate temporary or easily re-created data.**
6. **CloudFront** to cut egress and request cost for reads.
7. **Lifecycle on destination** to expire old noncurrent versions (replicas of versions accumulate).
8. **Ask whether Transfer Acceleration helps** before paying for it (test first).

### Quotas and limits

| Item | Note |
|---|---|
| Replication rules per bucket | Up to 1,000 (check) |
| Requests per prefix | At least 3,500 write and 5,500 read per second, automatically scaling |
| Multipart parts | 10,000, each 5 MiB to 5 GiB |
| Single PUT | 5 GB |
| Object size | Up to 50 TB |
| Replication of very large objects | Works but takes longer; RTC SLA applies to objects within documented size assumptions, so read the docs |
| MRAP | Limits on number of Regions and access points per account |

### When NOT to use replication

- You only need **backups with history**: use versioning and AWS Backup.
- You need **synchronous** guarantees across Regions: S3 replication is asynchronous.
- You would replicate **huge churning temporary data**, paying double with no value.

### Alternatives and equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| S3 CRR/SRR | Dual-region and multi-region buckets, Storage Transfer Service | Object replication, GRS/GZRS for Blob Storage |
| Multi-Region Access Point | Multi-region buckets (single namespace) | Front Door in front of replicas |
| Transfer Acceleration | Storage Transfer, edge via Cloud CDN for reads | Azure Front Door and Blob upload via AzCopy |
| Express One Zone | (no direct equivalent; Hyperdisk/Anywhere Cache for caching) | Premium block blobs |

### Anti-patterns

- **Assuming replication is instant or synchronous.**
- **Replicating delete markers blindly**, mirroring accidental deletes.
- **No monitoring** on replication failures. Silent `FAILED` statuses are discovered during the disaster.
- **Forgetting existing objects** at rollout, so the DR bucket is incomplete.
- **Single prefix hot spot** with a high request rate.
- **Using random prefixes "for performance"** out of old habit while making listing harder.
- **Paying for Transfer Acceleration** without measuring.
- **Same-account, same-Region replica** as "DR".
- **No DR drills.**

---

## 🌍 Real-world example

**Story:** an online learning company serves video lessons and student uploads to learners in North America and Europe. A 2-hour outage in one Region once left students unable to submit homework.

```mermaid
flowchart TB
    NA["North America users"] --> MR["Multi-Region Access Point"]
    EU["Europe users"] --> MR
    MR --> US["bucket us-east-1<br/>(KMS key A)"]
    MR --> IE["bucket eu-west-1<br/>(KMS key B)"]
    US <-->|"CRR + RTC (15 min)"| IE
    US -->|"SRR + ownership translation"| ARC["Archive account<br/>Object Lock compliance"]
    CF["CloudFront"] --> MR
```

**Numbers (illustrative):** 80 TB of lessons and 4 TB a month of uploads. Replication to the second Region adds about 80 TB of storage plus about 4 TB a month of inter-Region transfer. Reads for European students fall from about 110 ms to about 25 ms round trip to the nearest bucket, and CloudFront serves about 92 percent of video requests from cache so S3 sees the remainder. Replicas use Standard-IA for older lessons by lifecycle on the destination. During a game-day drill they failed the MRAP over to Europe in about 5 minutes; with RTC, the lag at that time was under 2 minutes, so the RPO met the 15-minute target.

**Reasoning:** replication gives geographic resilience and locality, the MRAP removes application changes at failover, RTC meets the stated RPO, and the archive account protects against account compromise. Cost is controlled by CloudFront caching, lifecycle on both sides, and replicating only buckets that need it.

---

## 🧹 Clean up

Replication creates two buckets and an IAM role. Remove everything.

```bash
# Remove the replication configuration first
aws s3api delete-bucket-replication --bucket my-bucket-123-src

# Empty both buckets (versioning is on: use the console Empty button, or remove versions via CLI)
aws s3 rm s3://my-bucket-123-src --recursive
aws s3 rm s3://my-bucket-123-dst --recursive
aws s3api list-object-versions --bucket my-bucket-123-src
aws s3api list-object-versions --bucket my-bucket-123-dst

# Delete the buckets
aws s3 rb s3://my-bucket-123-src
aws s3 rb s3://my-bucket-123-dst

# Remove the IAM role created for the lab
aws iam delete-role-policy --role-name s3-repl-lab-role --policy-name repl
aws iam delete-role --role-name s3-repl-lab-role

# Turn off Transfer Acceleration if you enabled it
aws s3api put-bucket-accelerate-configuration --bucket my-bucket-123 --accelerate-configuration Status=Suspended

rm -f hello.txt bigfile.bin
```

If you created a Multi-Region Access Point, delete it too (console **S3, Multi-Region Access Points**), since it incurs charges. Remember a versioned bucket needs all versions and delete markers removed before deletion; the console **Empty** button handles that.

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Expecting old objects to replicate | DR bucket is incomplete | Run Batch Replication once |
| Versioning not enabled on both buckets | Rule cannot be saved or fails | Enable on both |
| Ignoring KMS in cross-Region replication | Encrypted objects fail | Keys in both Regions plus permissions |
| Mirroring delete markers without thinking | Accidental deletes propagate | Decide deliberately |
| No alarm on replication failures | Silent gaps | Metrics and event notifications |
| Calling same-account same-Region replicas "DR" | Single Region or account failure still hurts | CRR and cross-account |
| Concentrating traffic on one prefix | `503 SlowDown` | Spread across prefixes, backoff |
| Using Transfer Acceleration without testing | Paying for no gain | Measure first |
| Dots in bucket names with acceleration | Does not work with TLS | Use dot-free names |
| Never testing failover | Surprises in a real outage | Run game days |

---

## ✅ Check yourself

**Beginner**

1. What two things must be true of both buckets before replication works?
2. Does replication copy objects that existed before the rule?
3. How many read requests per second per prefix can S3 handle at least?

**Architect**

4. Your RPO is 10 minutes. Is plain CRR enough? What do you add?
5. Design a ransomware-resistant copy of critical data using S3 features.

<details>
<summary>Answers</summary>

1. Versioning must be enabled on both buckets (and S3 needs an IAM role with access to both). The destination must already exist.
2. No. Only new objects. Use S3 Batch Replication for existing objects.
3. At least 5,500 `GET/HEAD` requests per second (and 3,500 write-type) per prefix, scaling with more prefixes.
4. Not guaranteed. Plain CRR has no time SLA. Use Replication Time Control (15-minute target) and note that 15 is greater than 10, so you must verify the observed lag from metrics or add additional design (or accept a looser RPO). Monitor `ReplicationLatency` and alert.
5. Replicate to a **separate account** (SRR or CRR), turn on ownership translation, destination bucket with versioning and **Object Lock compliance** mode, a destination KMS key in the archive account, no delete permissions granted to the source account, SCP guardrails, and CloudTrail data events in a security account.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. What are the requirements for S3 replication?</summary>

Versioning enabled on both buckets, an IAM role S3 can assume with read access to the source and write access to the destination, an existing destination bucket, a replication rule, and proper KMS and cross-account permissions where relevant.
</details>

<details>
<summary>2. What does S3 replication not do?</summary>

It does not copy objects that existed before the rule (use Batch Replication), does not replicate permanent version deletions, does not copy lifecycle actions, and by default does not replicate objects that are replicas themselves.
</details>

<details>
<summary>3. What is S3 RTC?</summary>

Replication Time Control, an option that targets 99.99 percent of objects replicated within 15 minutes, with metrics and events for objects that miss the target, for an extra fee.
</details>

<details>
<summary>4. How do you maximise S3 throughput for large uploads and reads?</summary>

Parallelise: multipart upload with many parts, byte-range GETs, many concurrent requests across multiple prefixes, same-Region compute, retries with exponential backoff, and optionally Transfer Acceleration, CloudFront, or S3 Express One Zone depending on the case.
</details>

<details>
<summary>5. What is a Multi-Region Access Point?</summary>

A single global endpoint that routes requests to the nearest or designated bucket among replicated buckets in several Regions, offering lower latency and controlled failover.
</details>

<details>
<summary>6. How do you reduce CRR cost?</summary>

Filter what replicates, use cheaper storage classes for replicas, choose SRR if Region isolation is not required, skip RTC unless needed, expire old versions on the destination, and avoid replicating temporary data.
</details>

---

## 📚 Official docs

- [Replicating objects within and across Regions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)
- [Best practices design patterns: optimizing Amazon S3 performance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)
- [Configuring fast, secure file transfers using S3 Transfer Acceleration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/transfer-acceleration.html)
- [Multi-Region Access Points](https://docs.aws.amazon.com/AmazonS3/latest/userguide/MultiRegionAccessPoints.html)
- [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)

---

## 🔗 Related topics

- Previous: [047. S3 Security and Encryption](../047-s3-security-and-encryption/README.md)
- Next: [049. EFS and FSx](../049-efs-and-fsx/README.md)
- Related: [044. Amazon S3](../044-s3/README.md)
- Related: [046. S3 Lifecycle and Versioning](../046-s3-lifecycle-and-versioning/README.md)
- Related: [051. AWS Backup](../051-aws-backup/README.md)
