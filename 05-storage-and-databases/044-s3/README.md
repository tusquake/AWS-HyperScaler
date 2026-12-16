# 044. Amazon S3 (Simple Storage Service)

> Amazon S3 is AWS's object storage: a nearly unlimited place to keep files (called objects) in buckets, reachable over the internet or privately, with very high durability. Use it for almost any file, backup, website asset, or data lake.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~70 min | **Cost to practice:** a few cents or less for small files kept an hour (delete everything at the end; check the pricing page and your account's free tier or credit plan)

---

## 🧠 In plain English (real-world analogy)

Think of **a giant warehouse with numbered lockers, run by a very careful clerk**.

You hand the clerk a box (your file) and a label (its name, such as `photos/2026/cat.jpg`). The clerk stores it, makes copies in other buildings in the same city, and gives you a receipt. Later you show the label, and the clerk returns the exact box. You cannot open the box and change one page inside. If you want to change it, you hand over a whole new box with the same label.

There are no real "folders" in the warehouse. The label simply *looks* like a folder path because it contains slashes.

| Warehouse analogy | S3 term |
|---|---|
| The warehouse | The **S3 service** in a Region |
| A rented section with your name on the door | A **bucket** (globally unique name) |
| A box | An **object** (data plus metadata) |
| The label on the box | The object **key** (for example `photos/2026/cat.jpg`) |
| "Photos" shelf (just part of the label) | A **prefix** (the front of the key, not a real folder) |
| The clerk's copies in other buildings | Data stored across **multiple Availability Zones** |
| A visitor badge for 10 minutes | A **presigned URL** |
| The warehouse rulebook on who may enter | **Bucket policy and IAM** |

> 💡 **Where the analogy breaks:** unlike a locker you can open and edit, an S3 object is **immutable**. Updating means a whole-object replace. Also, unlike a normal file system, S3 has no real directories, no file locking, and you reach it through web requests (HTTPS), not by mounting a disk.

---

## 🤔 Why does this exist?

- **Disks and file servers run out and fail.** Local disks have fixed size and can break. S3 grows without you planning capacity.
- **Data must survive disasters.** S3 stores data redundantly across at least three Availability Zones for most classes, designed for 11 nines of durability.
- **Everything needs a shared place for files:** website images, log archives, backups, machine learning datasets, software installers, data lakes.
- **Web-scale access.** Millions of requests a second, from anywhere, with fine-grained access control.
- **It became the glue of AWS.** Dozens of services (CloudTrail, Athena, Lambda, CloudFront, Glue, SageMaker) read and write S3 by default.

---

## ⚡ In one minute

- **S3 = object storage.** You store objects (up to **50 TB** each, since late 2025; earlier the limit was 5 TB) inside **buckets**.
- Bucket names are **globally unique** across all AWS accounts; a bucket lives in **one Region**.
- An object = **key + data + metadata** (and optional version ID, tags).
- Designed for **99.999999999% (11 nines) durability** and strong read-after-write **consistency**.
- **Secure by default now:** Block Public Access is on, ACLs are disabled (bucket owner enforced), and new objects are encrypted at rest with SSE-S3 automatically.
- You choose a **storage class** per object to trade cost for access speed (covered in 045).
- Pay for **storage, requests, data transfer out, and optional features**.
- Reach it with the console, **AWS CLI** (`aws s3` and `aws s3api`), SDKs, or REST.
- Besides general purpose buckets there are newer types: **directory buckets** (S3 Express One Zone), **table buckets** (Apache Iceberg tables), and **vector buckets** (for AI embeddings). General purpose buckets are what this topic focuses on.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Bucket** | A container for objects. Name is globally unique, 3-63 characters, lowercase letters, numbers, hyphens |
| **Object** | One stored item: the bytes plus metadata |
| **Key** | The full name of an object inside a bucket (the "path") |
| **Prefix** | The leading part of a key, used to group and filter (`logs/2026/`) |
| **Metadata** | Name-value pairs describing the object (content type, cache settings, your custom tags) |
| **Region** | A geographic area (like `us-east-1`, North Virginia) where the bucket lives |
| **Storage class** | How an object is stored and priced (Standard, Standard-IA, Glacier, ...) |
| **Versioning** | Keeps every version of an object so you can recover from overwrites and deletes |
| **Multipart upload** | Uploading a big file in parts that can be sent in parallel |
| **Presigned URL** | A temporary link that lets someone upload or download one object without AWS credentials |
| **Bucket policy** | A JSON permission document attached to the bucket |
| **ARN** | Amazon Resource Name, the unique ID of any AWS resource (`arn:aws:s3:::my-bucket-123`) |
| **Block Public Access (BPA)** | A safety switch that stops buckets and objects from being made public |
| **SSE-S3 / SSE-KMS** | Server-side encryption with S3-managed keys, or with keys in AWS Key Management Service |
| **ETag** | A fingerprint-like value returned for an object (often an MD5 hash for simple uploads) |
| **Endpoint** | The web address you send requests to, like `my-bucket-123.s3.us-east-1.amazonaws.com` |

---

## 🟢 Level 1 - Beginner: the basics

### What is object storage, really?

There are three common kinds of storage. Knowing the difference is the key to knowing when to use S3.

| Type | How you use it | AWS service | Good for |
|---|---|---|---|
| **Block** | Like a hard disk attached to a server. Read or write any small piece | EBS (see 037) | Operating systems, databases |
| **File** | Shared folders you mount with a path and permissions | EFS, FSx (see 049) | Shared home folders, apps needing file semantics |
| **Object** | Store and fetch whole items by key using web requests | **S3** | Images, backups, logs, datasets, static sites |

Object storage is flat: one big pool of keys per bucket. There is no tree of directories. The console draws folders by splitting keys on `/`, which is a visual trick.

### How S3 works under the hood (the mental model)

You do not need the secrets of AWS's internals, but this model explains every behaviour you will meet:

1. **You send an HTTPS request** (`PUT`, `GET`, `DELETE`, `LIST`, `HEAD`) to a bucket endpoint. Every request is signed with your credentials (Signature Version 4) unless the object is public or you use a presigned URL.
2. **S3 checks permissions:** IAM policies, the bucket policy, Block Public Access, and any access point or VPC endpoint policy. An explicit deny anywhere wins.
3. **A `PUT` is stored durably** before S3 answers success. The data is written to several devices in multiple Availability Zones. Only then you get `200 OK`. This is why durability is so high.
4. **A separate index** maps your key to where the data lives. Because keys are looked up in an index rather than walked in a directory tree, access to one key does not slow down when the bucket holds billions of keys.
5. **Strong consistency:** since December 2020, after a successful write or delete, any following read or list immediately reflects it. Old advice about "eventual consistency" for overwrites is out of date.
6. **A `GET` reads the bytes** back from one of the copies, and verifies checksums. If a copy is damaged, S3 repairs it from others in the background.

```mermaid
flowchart LR
    C["Your app / CLI / browser"] -->|"HTTPS request, signed"| E["S3 endpoint<br/>(Region)"]
    E --> A["Permission check<br/>IAM + bucket policy + BPA"]
    A --> I["Key index"]
    I --> D1["Copy in AZ a"]
    I --> D2["Copy in AZ b"]
    I --> D3["Copy in AZ c"]
```

Why designed this way? Whole-object, immutable, flat storage is what allows S3 to scale to trillions of objects, keep copies in several data centres, and stay simple. The trade-off: no in-place edit, no file locking, and request-based access.

### Anatomy of an object

| Part | Detail |
|---|---|
| **Key** | Up to 1,024 bytes (UTF-8) |
| **Value** | The data. 0 bytes up to 50 TB. A single `PUT` can send up to 5 GB; bigger needs **multipart upload** |
| **System metadata** | Size, last modified time, ETag, storage class, content type |
| **User metadata** | Keys starting `x-amz-meta-` that you define |
| **Tags** | Up to 10 key-value tags per object, used for access control, lifecycle rules, cost tracking |
| **Version ID** | Present when versioning is on |

### Buckets: rules of the road

- Name: globally unique, 3 to 63 characters, lowercase letters, numbers, dots, hyphens, starts and ends with a letter or number. Prefer no dots when you will use HTTPS virtual-hosted style names with TLS.
- The bucket's **Region** is fixed at creation. You choose it for latency, cost, and legal location of data.
- Default quota: 10,000 general purpose buckets per account in current documentation (older limit was 100). It can be raised. Check the quotas page.
- You cannot rename a bucket. Create a new one and copy.
- Deleting a bucket requires it to be empty. In a versioned bucket you must remove all versions and delete markers.

### The secure defaults you get today

| Default | What it means |
|---|---|
| **Block Public Access ON** | Four settings that prevent public ACLs and public policies |
| **ACLs disabled** (Object Ownership: **Bucket owner enforced**) | Access is controlled by policies, not by old per-object ACLs. The bucket owner owns every object, even uploaded by other accounts |
| **Default encryption** | All new objects are encrypted at rest with **SSE-S3** (AES-256) at no extra charge |
| **TLS** | Use HTTPS. You can enforce it with a bucket policy condition |

If you read old tutorials that say "make the bucket public" or "turn on ACLs", treat them with caution. Public buckets are a leading cause of data leaks.

### First hands-on: create a bucket, upload, download, share safely

**Cost:** essentially nothing for a few small files. Region: **us-east-1** (the example Region used throughout this repo).

**Console steps**

1. Open **S3** in the console, choose **Create bucket**.
2. Bucket type: **General purpose**. Name: something unique like `my-bucket-123-yourinitials` (replace with your own; `my-bucket-123` is just the placeholder in this lesson).
3. Region: **US East (N. Virginia) us-east-1**.
4. Leave **Block all public access** ticked and **ACLs disabled**. Leave default encryption as **SSE-S3**.
5. Choose **Create bucket**.
6. Open the bucket, choose **Upload**, add a small text file `hello.txt`, choose **Upload**.
7. Click the object, then **Open** (this uses a temporary signed link for you), or **Object actions, Share with a presigned URL**.

✅ **You should see** the object listed with size, storage class **Standard**, and encryption **SSE-S3**. Trying its plain public URL in a private window gives **Access Denied**, which is correct.

**Same with the AWS CLI**

```bash
# Make sure the CLI points at us-east-1 and your identity works
aws sts get-caller-identity
aws configure set region us-east-1

# Create the bucket (in us-east-1 no LocationConstraint is needed)
aws s3 mb s3://my-bucket-123

# Upload, list, download
echo "hello s3" > hello.txt
aws s3 cp hello.txt s3://my-bucket-123/notes/hello.txt
aws s3 ls s3://my-bucket-123/notes/
aws s3 cp s3://my-bucket-123/notes/hello.txt ./hello-copy.txt

# Create a temporary download link valid for 5 minutes
aws s3 presign s3://my-bucket-123/notes/hello.txt --expires-in 300
```

For any Region other than us-east-1 you must name the Region when creating a bucket, for example `aws s3 mb s3://my-bucket-123 --region eu-west-1`.

✅ **You should see** `upload: ./hello.txt to s3://my-bucket-123/notes/hello.txt`, then a line like `2026-12-16 10:15:02          10 hello.txt`, and a long `https://...X-Amz-Signature=...` URL from `presign`.

**What just happened?**

- `aws s3 mb` created a new bucket entry in the global namespace and pinned it to your Region.
- `cp` signed a `PUT` request and sent it. S3 wrote the bytes durably, then returned success.
- The `notes/` "folder" was never created. It exists only as part of the key `notes/hello.txt`.
- The presigned URL embedded a time-limited signature made with your credentials. Anyone with the link can read that single object until it expires, without logging in. It stops working when expires, or if the credentials that signed it stop being valid.

### `aws s3` vs `aws s3api`

| Command family | What it is | Use for |
|---|---|---|
| `aws s3` | High-level, friendly commands: `cp`, `mv`, `rm`, `ls`, `sync`, `mb`, `rb`, `presign` | Everyday file moves; handles multipart automatically |
| `aws s3api` | One-to-one with the S3 API, such as `put-bucket-versioning`, `get-bucket-policy` | Configuration and exact control |

A very useful one: `aws s3 sync ./site s3://my-bucket-123/site/ --delete` mirrors a local folder to S3 (only changed files are uploaded; `--delete` removes remote files that are gone locally, so use it carefully).

---

## 🟡 Level 2 - Practitioner: using it for real

### The request model: what you pay for and why

S3 charges for different parts of the work. Knowing the model stops bill shocks.

| Cost dimension | What it is | Notes |
|---|---|---|
| **Storage** | Per GB-month, by storage class | Standard costs a few cents per GB-month in main Regions; check the pricing page |
| **Requests** | Per 1,000 `PUT/COPY/POST/LIST` and per 1,000 `GET/SELECT` | `PUT` and `LIST` cost more than `GET`. A million tiny files uploaded costs real money |
| **Data transfer out** | To the internet or another Region | Data **in** from the internet is free. Transfer to EC2 in the same Region is free. Cross-Region and internet egress are billed |
| **Management features** | Inventory, Storage Lens (advanced), Object Lambda, replication, Intelligent-Tiering monitoring | Optional |
| **Retrieval and early deletion** | For infrequent-access and archive classes | See 045 |

Free tier: AWS changed how free usage works for accounts created from mid-2025 (a credit-based free plan versus a paid plan). Older accounts had a 12-month allowance of 5 GB of S3 Standard. Check your own account's Billing page for what applies to you.

### Uploads in depth: multipart

A single `PUT` is limited to 5 GB. For anything over about 100 MB, use **multipart upload**:

1. **Initiate** the upload (S3 returns an upload ID).
2. **Upload parts** (each 5 MiB to 5 GiB, up to 10,000 parts) in parallel and retry only failed parts.
3. **Complete** the upload; S3 stitches the parts into one object.

The high-level `aws s3 cp` does this for you above a size threshold. **Danger:** unfinished multipart uploads stay and **are billed for the parts stored**. Add a lifecycle rule to abort incomplete multipart uploads after 7 days (see 046).

### Presigned URLs: giving temporary access

```bash
# Download link valid for 1 hour
aws s3 presign s3://my-bucket-123/reports/q3.pdf --expires-in 3600
```

For uploads (a browser sends a file straight to S3 without going through your server) your backend code generates a presigned `PUT` or `POST` using an SDK. Example in Python:

```python
import boto3
s3 = boto3.client("s3", region_name="us-east-1")
url = s3.generate_presigned_url(
    "put_object",
    Params={"Bucket": "my-bucket-123", "Key": "uploads/avatar.png", "ContentType": "image/png"},
    ExpiresIn=600,
)
print(url)
```

A presigned URL is only as powerful as the identity that signed it, and cannot outlive temporary credentials (a role session's credentials expiring kills the link early).

### Listing and prefixes

`ListObjectsV2` returns up to 1,000 keys per call, in lexicographic (alphabetical) order, with a continuation token. Use a **delimiter** `/` to simulate folders:

```bash
aws s3api list-objects-v2 --bucket my-bucket-123 --prefix notes/ --delimiter / --max-items 20
```

Listing a bucket with millions of keys is slow and costs `LIST` request charges. Do not build an app that lists to find things. Keep an index in a database, or use **S3 Inventory** (a daily or weekly file listing all objects).

### Request rate and performance basics

- S3 scales to at least **3,500 write (`PUT/COPY/POST/DELETE`) and 5,500 read (`GET/HEAD`) requests per second per prefix** in a bucket. Use more prefixes in parallel to scale further. (Deeper performance tuning is in 048.)
- Use **multipart uploads and byte-range GETs** for large objects.
- Keep compute in the same Region as the bucket for latency and to avoid transfer fees.

### Static website hosting (and the modern way)

S3 can host a static site (HTML, JS, images) with **static website hosting**, but that endpoint is HTTP only and requires a public bucket. For anything real, keep the bucket **private** and put **CloudFront** (the AWS content delivery network) in front, using **Origin Access Control (OAC)** so only CloudFront can read the bucket, and get HTTPS plus caching.

```mermaid
flowchart LR
    U["Visitor"] --> CF["CloudFront (HTTPS, cache)"]
    CF -->|"OAC: signed request"| B["Private S3 bucket"]
```

### Versioning at a glance

Turn on versioning to keep old versions of overwritten or deleted objects (a delete adds a *delete marker*). Costs more storage but protects from mistakes. Details are in 046.

```bash
aws s3api put-bucket-versioning --bucket my-bucket-123 --versioning-configuration Status=Enabled
aws s3api list-object-versions --bucket my-bucket-123 --prefix notes/
```

### Mini scenario 1: a bucket for application logs

Goal: apps write logs; nobody should read them publicly; auto-delete after 90 days.

```bash
aws s3 mb s3://my-bucket-123-logs
aws s3api put-bucket-lifecycle-configuration --bucket my-bucket-123-logs --lifecycle-configuration '{
  "Rules": [{
    "ID": "expire-logs-90d",
    "Status": "Enabled",
    "Filter": {"Prefix": "app/"},
    "Expiration": {"Days": 90},
    "AbortIncompleteMultipartUpload": {"DaysAfterInitiation": 7}
  }]
}'
```

### Mini scenario 2: a bucket policy that forces HTTPS

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyInsecureTransport",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": [
      "arn:aws:s3:::my-bucket-123",
      "arn:aws:s3:::my-bucket-123/*"
    ],
    "Condition": {"Bool": {"aws:SecureTransport": "false"}}
  }]
}
```

```bash
aws s3api put-bucket-policy --bucket my-bucket-123 --policy file://policy.json
```

### Mini scenario 3: let an EC2 server or Lambda read one prefix only

Attach an **IAM role** (never access keys on servers) with:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::my-bucket-123",
     "Condition": {"StringLike": {"s3:prefix": ["reports/*"]}}},
    {"Effect": "Allow", "Action": ["s3:GetObject"], "Resource": "arn:aws:s3:::my-bucket-123/reports/*"}
  ]
}
```

Notice that bucket-level actions (`ListBucket`) use the bucket ARN, and object-level actions (`GetObject`) use `bucket/key` ARNs. Mixing these up is the classic cause of "Access Denied".

### Events and integrations

S3 can send **event notifications** when objects are created or deleted: to **Lambda**, **SQS**, **SNS**, or **EventBridge**. EventBridge is the most flexible (filtering, many targets).

| Service | Integration |
|---|---|
| **Lambda** | Run code when a file arrives (resize image, parse CSV) |
| **CloudFront** | Fast, secure content delivery from a private bucket |
| **Athena / Glue** | Query data in S3 with SQL (the data lake pattern) |
| **CloudTrail** | Logs management events; optionally data events (per-object) |
| **KMS** | Customer-managed encryption keys |
| **Macie** | Finds sensitive data (like personal information) in buckets |
| **AWS Backup** | Backs up S3 with continuous or periodic backups |
| **DataSync / Transfer Family** | Move data in and out (see 050) |
| **VPC endpoints** | Private access from your VPC (see 030) |

### Monitoring

- **CloudWatch metrics** (free daily): `BucketSizeBytes`, `NumberOfObjects`. Optional request metrics (per-minute, extra cost).
- **Server access logs** (cheap, best effort) or **CloudTrail data events** (precise, costs more) for who touched what.
- **S3 Storage Lens**: dashboard of usage and cost trends across all buckets. The free tier has basic metrics.
- **S3 Inventory** and **Storage Class Analysis** to study what is stored and how it is accessed.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `AccessDenied` on `GetObject` | No allow in IAM or bucket policy; explicit deny; wrong ARN form; object owned by another account; KMS key permission missing | Check IAM and bucket policy, remember `bucket/*` for object actions, check the KMS key policy if SSE-KMS |
| `NoSuchBucket` | Typo or wrong Region/endpoint | Verify name; S3 names are global but you must reach the right Region |
| `BucketAlreadyExists` | Someone else owns that name | Pick a more unique name |
| `BucketAlreadyOwnedByYou` | You already created it | Use it |
| `SlowDown` (HTTP 503) | Too many requests on one prefix | Retry with exponential backoff; spread keys across prefixes |
| `EntityTooLarge` | Single `PUT` larger than 5 GB | Use multipart upload (`aws s3 cp` does it automatically) |
| `PermanentRedirect` / 301 | Wrong Region endpoint | Set `--region` correctly |
| Presigned URL says `SignatureDoesNotMatch` or `Request has expired` | Clock skew, wrong headers, expired link, or expired temporary credentials | Regenerate with correct Content-Type and longer expiry |
| Cannot delete bucket | Not empty, versions or delete markers remain | Empty all versions and delete markers first |
| Public access still blocked after a policy | Block Public Access overrides | Intentional. Use CloudFront with OAC instead of going public |

---

## 🔴 Level 3 - Architect: designing with it

### Bucket types: pick the right kind

| Type | What it is | Choose when |
|---|---|---|
| **General purpose bucket** | The classic bucket. All storage classes except Express One Zone | Almost everything |
| **Directory bucket (S3 Express One Zone)** | Single-AZ, single-digit millisecond latency, session-based auth, hierarchical namespace | Latency-sensitive analytics, ML training reads, with compute in the same AZ |
| **Table bucket** | Built-in Apache Iceberg tables with automatic maintenance | Analytics tables queried by Athena, Spark, and others |
| **Vector bucket** | Stores and queries vector embeddings natively | AI search and retrieval workloads (check current Region availability) |

### Design patterns

1. **Data lake:** raw, curated and consumption zones as separate prefixes or buckets; Glue Data Catalog; Athena and Lake Formation for access.
2. **Static site or asset delivery:** private bucket plus CloudFront OAC plus Route 53.
3. **Backup and archive target:** lifecycle to cheaper classes, versioning plus Object Lock for ransomware resilience.
4. **Event-driven ingest:** S3 event to EventBridge to Lambda or Step Functions.
5. **Multi-account landing zone:** a central log-archive account with write-only access for other accounts, deny delete, Object Lock.
6. **Direct-to-S3 uploads:** browser or mobile uploads with presigned URLs so your servers never carry the bytes.

### Trade-offs: how to split data across buckets

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **One big bucket, many prefixes** | Simple, one policy, performance scales per prefix | Policy gets large; blast radius of one mistake is big | A single team and a single data classification |
| **Bucket per environment / per team** | Clean ownership, separate policies and lifecycle | More buckets to manage | Most organisations |
| **Bucket per tenant** | Strong isolation, per-tenant cost tracking | Bucket quota, management overhead | Few large tenants |
| **Prefix per tenant + S3 Access Points** | Scoped permissions with simple naming | Access point policies add complexity | Many tenants sharing data |
| **Separate accounts per data tier** | Strongest blast-radius control | Cross-account policy work | Regulated data |

### HA, DR and SLA

- **Durability:** designed for 11 nines for all classes (Reduced Redundancy aside). That protects against hardware loss, **not** against you deleting things or ransomware. For that use versioning, Object Lock, and replication.
- **Availability:** S3 Standard is designed for 99.99% availability, and AWS publishes service credits in the S3 SLA. One Zone classes are less available and tied to a single AZ.
- **Cross-Region replication (CRR)** gives disaster recovery and lower latency across geographies (see 048). **Multi-Region Access Points** give one global endpoint that routes to the closest replica.
- **Recovery objectives:** replication is asynchronous. By default most objects replicate within minutes; with **S3 Replication Time Control** AWS aims for 99.99% of objects within 15 minutes.
- Test restores. A backup you never restored is a hope, not a plan.

### Security and IAM (summary; detail in 047)

| Control | Purpose |
|---|---|
| **Block Public Access at account and bucket level** | Stop accidental public exposure |
| **Bucket policy with conditions** | Enforce TLS, restrict to VPC endpoint or organisation (`aws:PrincipalOrgID`) |
| **IAM roles, least privilege** | No long-lived keys |
| **Access Points / Access Grants** | Per-application or per-user scoped entry points |
| **Encryption** | SSE-S3 default, SSE-KMS for audit and key control, client-side if the provider must never see plaintext |
| **Object Lock** | Write once, read many (WORM) retention for compliance |
| **Versioning plus MFA delete** | Protect from deletion |
| **Macie, GuardDuty S3 protection, Access Analyzer** | Detect sensitive data, threats, and unintended public or cross-account access |

### Networking

- Access via the public endpoint with TLS, or privately via a **gateway VPC endpoint** (free; routes S3 traffic through the AWS network and lets you restrict a bucket to that endpoint) or **interface endpoints** (PrivateLink, needed for on-premises access over Direct Connect or VPN).
- Data transfer out to the internet is billed. Putting CloudFront in front lowers per-GB cost at scale and cuts request load.
- Keep compute and bucket in the same Region; same-Region transfer to EC2 is free, cross-Region is billed.

### Cost levers

1. **Right storage class** and lifecycle rules (045, 046).
2. **Delete incomplete multipart uploads** and old versions automatically.
3. **Avoid billions of tiny objects.** Per-request cost and per-object overhead in IA and Glacier classes add up. Pack small files into larger archives when the access pattern allows.
4. **Compression and efficient formats** (Parquet for analytics) reduce bytes stored and scanned.
5. **CloudFront and same-Region compute** reduce data transfer.
6. **S3 Storage Lens and Cost Explorer with cost allocation tags** to find the top spenders.
7. **Bucket keys for SSE-KMS** reduce KMS request charges.

### Quotas and limits to know

| Item | Limit (check docs for current) |
|---|---|
| Object size | Up to 50 TB (single PUT max 5 GB; multipart required above that) |
| Multipart parts | 10,000 parts, each 5 MiB to 5 GiB (last part may be smaller) |
| Key length | 1,024 bytes |
| Request rate | At least 3,500 writes and 5,500 reads per second per prefix |
| Buckets per account | 10,000 (default, adjustable) for general purpose buckets |
| Tags per object | 10 |
| Bucket policy size | 20 KB |
| `ListObjectsV2` page | 1,000 keys |

### Alternatives and equivalents

| Need | Use instead | Why |
|---|---|---|
| Mountable shared folders | EFS or FSx (049) | S3 has no file locking or POSIX semantics |
| Database-like queries and transactions | DynamoDB, RDS | S3 is not a database |
| Block device for a server | EBS (037) | Low-latency random I/O |
| Mounting S3 like a disk | Mountpoint for Amazon S3 (a client that presents a bucket as a file system for read-heavy workloads) | Good for reads and sequential writes; not a full file system |

| AWS | Google Cloud | Azure |
|---|---|---|
| S3 | Cloud Storage | Blob Storage |

### Anti-patterns

- **Making a bucket public** for convenience. Use presigned URLs or CloudFront OAC.
- **Using S3 like a database** (frequent small updates, listing to find records).
- **One key per second appended to the same object** to emulate a log (objects are immutable; write new objects).
- **Embedding long-lived access keys** in apps instead of roles.
- **No lifecycle rules** on logs and temporary data.
- **Sequential naming hotspots** assumed to matter: modern S3 does not need random prefixes for performance, but concentrating all load on one prefix does cap throughput at the per-prefix rate.
- **Skipping versioning and Object Lock** on critical backups.
- **Relying on S3 Select**: it is closed to new customers. Use Athena or fetch and filter in code.

### When NOT to use S3

- Sub-millisecond random read/write block workloads (EBS or local NVMe).
- Shared POSIX file systems with locking (EFS, FSx).
- Transactional, relational or key-value record updates (databases).
- Tiny frequently modified records.

---

## 🌍 Real-world example

**Story:** a photo-sharing startup stores user uploads. Early on, uploads went through their web servers, which then wrote to local disks. Two problems appeared: disks filled and a server failure lost images.

**New design:**

```mermaid
flowchart LR
    M["Mobile app"] -->|"1. ask for upload link"| API["API (Lambda)"]
    API -->|"2. presigned PUT URL"| M
    M -->|"3. upload directly"| S3["S3 bucket<br/>originals/"]
    S3 -->|"4. ObjectCreated via EventBridge"| L["Lambda: make thumbnails"]
    L --> T["S3 prefix thumbs/"]
    V["Viewers"] --> CF["CloudFront (OAC)"] --> T
```

**Numbers (illustrative):** 200,000 uploads a day of about 3 MB equals about 600 GB a day or 18 TB a month of new originals. Because the app uploads directly, the web tier needs no storage and almost no bandwidth, and handles about 70 percent fewer requests. Lifecycle rules move originals untouched for 60 days to Standard-IA and thumbnails stay in Standard behind CloudFront (which absorbs about 90 percent of reads). Versioning is on for originals with a 30-day expiry for old versions.

**Reasoning:** S3 gives unlimited capacity and durability with no disks to manage, presigned URLs keep servers out of the data path, events drive processing without polling, and CloudFront plus OAC keeps the bucket private while serving fast, cheaply, over HTTPS.

---

## 🧹 Clean up

S3 charges for stored data, so empty and delete what you made.

```bash
# Remove all objects (current versions)
aws s3 rm s3://my-bucket-123 --recursive

# If you enabled versioning, remove all versions and delete markers too.
# Easiest is the console: select the bucket, choose Empty. Or list and delete versions:
aws s3api list-object-versions --bucket my-bucket-123 --query 'Versions[].{Key:Key,VersionId:VersionId}' --output text

# Delete the bucket itself
aws s3 rb s3://my-bucket-123

# Remove local test files
rm -f hello.txt hello-copy.txt
```

In the console you can do the same with **Empty** then **Delete** on the bucket page, which also handles versions. Also delete any log bucket (`my-bucket-123-logs`) and abort leftover multipart uploads (`aws s3api list-multipart-uploads --bucket my-bucket-123`).

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Making buckets public | Data leaks | Keep BPA on; presigned URLs or CloudFront OAC |
| Assuming folders are real | Surprises with listing and renaming | Remember keys are flat; rename means copy plus delete |
| Storing millions of tiny files then moving them to archive classes | Per-object overhead and request fees | Pack small files, or keep in Standard / Intelligent-Tiering |
| Forgetting `bucket/*` vs `bucket` in policies | `AccessDenied` | Bucket actions on the bucket ARN, object actions on `bucket/*` |
| No lifecycle for multipart uploads and old versions | Hidden storage cost | Add rules |
| Using access keys in apps | Leaked keys | Roles and temporary credentials |
| Listing the bucket to find things | Slow and costly | Keep an index, use Inventory |
| Cross-Region reads from compute | Egress fees and latency | Same-Region compute and bucket |
| Not enabling versioning where recovery matters | Accidental delete is permanent | Versioning plus Object Lock for critical data |
| Trusting old tutorials on ACLs | ACLs are disabled by default | Use policies |

---

## ✅ Check yourself

**Beginner**

1. What is an S3 key, and are there real folders in a bucket?
2. Can you edit part of an existing object in place?
3. Why does `AccessDenied` often appear even when your IAM policy allows `s3:GetObject`?

**Architect**

4. You must let customers upload 5 GB videos from a browser without running upload servers. Outline the design.
5. A compliance team needs data that nobody, including admins, can delete for 7 years. What S3 features do you combine?

<details>
<summary>Answers</summary>

1. The key is the full name of the object in the bucket (like `photos/2026/cat.jpg`). There are no real folders; slashes are just part of the key and the console draws them as folders.
2. No. Objects are immutable. You upload a replacement object (a new version if versioning is on).
3. Possible causes: wrong resource ARN (`bucket/*`), an explicit deny in a bucket policy or SCP, Block Public Access or a VPC endpoint policy, the object owned by another account, or a missing KMS key permission.
4. Backend issues presigned multipart upload URLs (or a presigned PUT for smaller files, using multipart for 5 GB), browser uploads directly to S3, S3 event triggers processing. Add a lifecycle rule to abort incomplete multipart uploads, and consider Transfer Acceleration for distant users.
5. Versioning plus **Object Lock** in compliance mode with a 7-year retention period, bucket policy denying lock removal, SSE-KMS, replication to a second account or Region, and logging.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. Is S3 a file system? Explain the model.</summary>

No. It is flat object storage: buckets hold objects identified by keys. There are no directories, no in-place edits, and no file locking. You access objects with HTTP requests, and the console only draws folders from key prefixes.
</details>

<details>
<summary>2. What is the S3 consistency model?</summary>

Strong read-after-write consistency for all requests, including overwrites, deletes and lists, since December 2020.
</details>

<details>
<summary>3. How do you share a private object temporarily?</summary>

A presigned URL generated with credentials that can access the object, with a short expiry. Anyone holding it can use it until it expires.
</details>

<details>
<summary>4. What are the secure defaults on a new bucket?</summary>

Block Public Access on, ACLs disabled (bucket owner enforced), and default server-side encryption with S3-managed keys on all new objects.
</details>

<details>
<summary>5. How do you handle very large uploads and what is the catch?</summary>

Multipart upload in parallel parts; retry only failed parts. The catch is that incomplete uploads keep billing for stored parts, so add a lifecycle rule to abort them.
</details>

<details>
<summary>6. How would you serve a static site securely from S3?</summary>

Keep the bucket private, serve through CloudFront with Origin Access Control, use ACM for HTTPS and Route 53 for DNS, and invalidate or version assets for cache control.
</details>

---

## 📚 Official docs

- [Amazon S3 objects overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingObjects.html)
- [Understanding and managing Amazon S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [What is Amazon S3?](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)
- [AWS CLI reference: s3](https://docs.aws.amazon.com/cli/latest/reference/s3/index.html)

---

## 🔗 Related topics

- Previous: [043. AWS Batch](../../04-compute/043-aws-batch/README.md)
- Next: [045. S3 Storage Classes](../045-s3-storage-classes/README.md)
- Related: [046. S3 Lifecycle and Versioning](../046-s3-lifecycle-and-versioning/README.md)
- Related: [047. S3 Security and Encryption](../047-s3-security-and-encryption/README.md)
- Related: [048. S3 Replication and Performance](../048-s3-replication-and-performance/README.md)
- Related: [037. EBS Volumes](../../04-compute/037-ebs-volumes/README.md)
- Related: [030. PrivateLink and VPC Endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)
