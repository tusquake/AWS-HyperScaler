# 045. S3 Storage Classes

> S3 storage classes let you pay less for data you rarely touch and more for data you use all the time. You pick a class per object, or let Intelligent-Tiering pick for you.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** a few cents (use tiny files; delete at the end; check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Think of **where you keep your clothes**.

- Everyday clothes hang in the **wardrobe in your bedroom**: instant access, takes the most expensive space (S3 Standard).
- Winter coats go in a **cupboard in the hall**: a little effort to fetch, cheaper space (Standard-IA).
- Old school books go in the **loft**: you can get them in a few minutes (Glacier Instant Retrieval).
- Wedding photos go in a **storage unit across town**: you plan a trip, takes hours (Glacier Flexible Retrieval).
- Tax records go in a **bank vault far away**: you request them and wait a day (Glacier Deep Archive).
- A clever **butler** who watches what you wear and moves things between places for you is **Intelligent-Tiering**.

The more rarely you need something, the cheaper the place. But fetching from a cheap place costs effort (fees and time), and you commit to leaving things there for a minimum time.

| Clothes analogy | S3 term |
|---|---|
| Bedroom wardrobe | **S3 Standard** |
| Hall cupboard | **S3 Standard-IA** (Infrequent Access) |
| A cupboard in only one room of the house | **S3 One Zone-IA** |
| Loft | **S3 Glacier Instant Retrieval** |
| Storage unit | **S3 Glacier Flexible Retrieval** |
| Bank vault | **S3 Glacier Deep Archive** |
| The butler | **S3 Intelligent-Tiering** |
| A desk drawer next to your hand, very fast, one room only | **S3 Express One Zone** |

> 💡 **Where the analogy breaks:** in S3 the data is always in S3 and always very durable. Cheaper classes do not mean "less safe" (the same 11 nines of durability apply to nearly all of them). What changes is **price per GB, retrieval fees, retrieval speed, availability, and minimum storage time**.

---

## 🤔 Why does this exist?

- **Data ages.** Last week's logs are read often; last year's almost never. Paying the "hot" price forever wastes money.
- **Different needs:** some data needs millisecond access, some can wait hours, some can be re-created.
- **Compliance archives** must be kept for years at very low cost.
- **Unknown patterns:** many datasets have no predictable access. Intelligent-Tiering automates the decision.
- **AI and analytics** need ultra-fast single-zone storage near compute (Express One Zone).

---

## ⚡ In one minute

- Every object has a **storage class**. The default is **S3 Standard**.
- **Standard-IA / One Zone-IA**: cheaper storage, but a **retrieval fee**, **30-day minimum**, and **128 KB minimum billable size**.
- **Glacier Instant Retrieval**: archive pricing with millisecond access. **90-day** minimum.
- **Glacier Flexible Retrieval**: minutes to hours to restore. **90-day** minimum.
- **Glacier Deep Archive**: cheapest, restore in hours. **180-day** minimum.
- **Intelligent-Tiering**: automatic tiers by access, **no retrieval fees**, small per-object monitoring fee, objects under 128 KB are not auto-tiered.
- **Express One Zone**: single-AZ, single-digit millisecond, for latency-critical work, uses directory buckets.
- You set the class at upload time, or move objects later with **lifecycle rules** (topic 046) or a copy.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Storage class** | A price and performance tier for an object |
| **Durability** | The chance your data is not lost. S3 designs for 99.999999999% (11 nines) for most classes |
| **Availability** | How often you can reach the data when you ask. Differs by class |
| **Retrieval fee** | A per-GB charge when you read data from IA or archive classes |
| **Minimum storage duration** | If you delete or move early, you still pay for the minimum number of days |
| **Minimum billable object size** | Objects smaller than this are billed as if this big (128 KB for IA classes and Glacier Instant Retrieval) |
| **Restore** | Asking S3 to make an archived object temporarily readable (Flexible Retrieval and Deep Archive) |
| **Retrieval tier** | Speed choice when restoring: Expedited, Standard, Bulk |
| **Transition** | Moving an object to a different class (usually by lifecycle rule) |
| **Monitoring and automation fee** | Small per-object monthly fee in Intelligent-Tiering |
| **AZ (Availability Zone)** | One data centre group inside a Region. Most classes spread data over 3 or more |
| **Directory bucket** | The bucket type used by S3 Express One Zone |

---

## 🟢 Level 1 - Beginner: the basics

### The big picture

```mermaid
flowchart LR
    A["Hot data<br/>Standard"] -->|"not read for 30 days"| B["Infrequent<br/>Standard-IA"]
    B -->|"90+ days"| C["Archive<br/>Glacier IR / Flexible"]
    C -->|"180+ days"| D["Deep archive<br/>Glacier Deep Archive"]
    IT["Intelligent-Tiering<br/>moves objects automatically"]
```

### How classes work under the hood (the mental model)

All classes store your object in S3's durable storage system. What differs is **how AWS lays the data out and what it promises**:

1. **Standard** keeps data on hardware ready for instant, frequent access, across at least three AZs. You pay the most per GB, but nothing extra to read.
2. **IA classes** use the same durable system but AWS assumes you will rarely read, so the **storage price is lower and a read fee applies**. If you read often, the fees can cost more than you saved.
3. **One Zone** classes keep data in **one AZ**. Cheaper, but if that AZ is destroyed the data can be lost.
4. **Glacier Instant Retrieval** is archive-priced but keeps data online, still millisecond access, with a higher retrieval fee.
5. **Glacier Flexible Retrieval and Deep Archive** place data on a colder system. The object is **offline** until you issue a **restore** request; S3 then makes a temporary copy in Standard readable for a number of days you choose. That is why restore takes minutes to hours.
6. **Intelligent-Tiering** tracks the last access time per object, and moves it between internal tiers; reads of lower tiers are still instant (apart from optional archive tiers).
7. **Express One Zone** stores data on specialised hardware in one AZ you pick, with a lighter request path, giving much lower latency and cheaper requests.

### Comparison table (from the AWS docs)

| Class | Best for | Availability (designed) | AZs | Min duration | Min size billed | Restore needed? |
|---|---|---|---|---|---|---|
| **Standard** | Frequent access, millisecond | 99.99% | 3+ | None | None | No |
| **Intelligent-Tiering** | Unknown or changing access | 99.9% | 3+ | None | None (objects under 128 KB not auto-tiered) | Only for optional archive tiers |
| **Standard-IA** | Monthly access, millisecond | 99.9% | 3+ | 30 days | 128 KB | No |
| **One Zone-IA** | Re-creatable data, monthly access | 99.5% | 1 | 30 days | 128 KB | No |
| **Express One Zone** | Latency-critical, single AZ | 99.95% | 1 | None | None | No |
| **Glacier Instant Retrieval** | Quarterly access, millisecond | 99.9% | 3+ | 90 days | 128 KB | No |
| **Glacier Flexible Retrieval** | Yearly access, minutes to hours | 99.99% after restore | 3+ | 90 days | Adds about 40 KB metadata per object | Yes |
| **Glacier Deep Archive** | Less than yearly, hours | 99.99% after restore | 3+ | 180 days | Adds about 40 KB metadata per object | Yes |
| **Reduced Redundancy** (do not use) | Legacy | 99.99% | 3+ | None | None | No |

Durability is 99.999999999% for all of them except Reduced Redundancy (AWS recommends not using it). Source: the S3 storage classes documentation page. Always confirm the newest figures there.

### Rough prices (always check the pricing page)

Prices vary by Region and change over time. As a **very rough order of magnitude in us-east-1** (verify before planning anything):

| Class | Storage price per GB-month (order of magnitude) |
|---|---|
| Standard | about 2.3 cents |
| Standard-IA | about 1.25 cents |
| One Zone-IA | about 1 cent |
| Glacier Instant Retrieval | about 0.4 cents |
| Glacier Flexible Retrieval | about 0.36 cents |
| Glacier Deep Archive | about 0.1 cent |

Notice Deep Archive is roughly 20 times cheaper than Standard to store. The catch is everything else (fees, time, minimums).

### First hands-on: set a class and see it

**Cost:** a few bytes. Region: **us-east-1**. Use a bucket you created in topic 044 (`my-bucket-123` is the placeholder).

**Console steps**

1. Open the bucket, choose **Upload**, add a small file.
2. Expand **Properties**, find **Storage class**, choose **Standard-IA**. (Small objects under 128 KB are billed as 128 KB in this class; fine for learning.)
3. Choose **Upload**.
4. Click the object, and read the **Storage class** field.

✅ **You should see** the storage class shown as **Standard-IA**.

**Same with the CLI**

```bash
echo "cold data" > cold.txt

# Upload straight into a chosen class
aws s3 cp cold.txt s3://my-bucket-123/cold/cold.txt --storage-class STANDARD_IA

# Inspect the class (look for StorageClass)
aws s3api head-object --bucket my-bucket-123 --key cold/cold.txt

# Valid class names include:
# STANDARD, INTELLIGENT_TIERING, STANDARD_IA, ONEZONE_IA,
# GLACIER_IR, GLACIER, DEEP_ARCHIVE  (Express One Zone uses a directory bucket)
```

✅ **You should see** JSON including `"StorageClass": "STANDARD_IA"`. Note: for objects in the **Standard** class, `head-object` omits the `StorageClass` field entirely, which is normal.

**Change the class of an existing object** (copy over itself):

```bash
aws s3 cp s3://my-bucket-123/cold/cold.txt s3://my-bucket-123/cold/cold.txt --storage-class GLACIER_IR
```

**What just happened?**

- You told S3 which tier to use at write time. The bytes are stored with that class's rules.
- Copying an object to itself with a new class rewrites it as a new copy (and a new version if versioning is on). For many objects use lifecycle rules or S3 Batch Operations instead.
- You also started the clock on the **minimum storage duration** (30 days for IA, 90 for Glacier IR). Deleting early still bills the rest.

### Restore an archived object (concept)

For Glacier Flexible Retrieval and Deep Archive, a read fails with `InvalidObjectState` until you restore.

```bash
aws s3api restore-object --bucket my-bucket-123 --key archive/old.zip \
  --restore-request '{"Days":3,"GlacierJobParameters":{"Tier":"Standard"}}'

# Check progress (look for ongoing-request="false" in Restore)
aws s3api head-object --bucket my-bucket-123 --key archive/old.zip
```

The restore creates a **temporary Standard copy for 3 days**, and the archived original stays in place.

---

## 🟡 Level 2 - Practitioner: using it for real

### Pricing model: five levers to understand

| Lever | Standard | IA classes | Glacier IR | Flexible / Deep |
|---|---|---|---|---|
| **Storage per GB** | Highest | Lower | Lower still | Lowest |
| **Request price** | Base | Higher | Higher | Higher, plus restore requests |
| **Retrieval per GB** | None | Yes | Yes (higher) | Yes, depends on tier |
| **Minimum duration** | None | 30 days | 90 days | 90 / 180 days |
| **Minimum object size** | None | 128 KB | 128 KB | Metadata overhead of about 40 KB |

Also, **lifecycle transition requests** cost money per 1,000 objects moved. Moving billions of tiny objects can cost more than the savings. (The docs and the pricing page list the transition request prices.)

### A quick way to find the break-even

Compare Standard with Standard-IA for a 1 TB set (illustrative numbers; use the pricing page):

- Standard: 1,000 GB x 2.3 cents = 23 dollars per month.
- Standard-IA: 1,000 GB x 1.25 cents = 12.50 dollars per month, **plus retrieval** at about 1 cent per GB read.
- Savings if read less than once a month: about 10 dollars. If you read the whole terabyte twice a month, retrieval (about 20 dollars) wipes out the savings.

Rule of thumb: IA wins when an object is read **less than about once a month**, and is **larger than 128 KB**, and stays **longer than 30 days**.

### Intelligent-Tiering in depth

How it works: objects start in **Frequent Access**. S3 watches access:

| Tier | Moves there after | Access speed |
|---|---|---|
| **Frequent Access** | Upload | Milliseconds |
| **Infrequent Access** | 30 days without access | Milliseconds |
| **Archive Instant Access** | 90 days without access | Milliseconds |
| **Archive Access** (optional, you turn it on) | 90 days or more without access (configurable) | Minutes to hours, restore needed |
| **Deep Archive Access** (optional) | 180 days or more without access (configurable) | Hours, restore needed |

If an object is accessed, it goes back to Frequent Access automatically. There is **no retrieval fee** and **no minimum storage duration**. You pay a small monthly **monitoring and automation** fee per object. Objects under **128 KB are not monitored** and always stay in Frequent Access at Standard price with no monitoring fee.

When to use it: data lakes, shared datasets, user content, anything where you cannot predict who reads what. When not to: tiny objects (no benefit), or data you know is cold (go directly to Glacier classes), or data you know is hot (Standard).

Set the default class at upload so you do not forget:

```bash
aws s3 cp ./data/ s3://my-bucket-123/lake/ --recursive --storage-class INTELLIGENT_TIERING
```

Enable the optional archive tiers per bucket (or prefix) with a configuration:

```bash
aws s3api put-bucket-intelligent-tiering-configuration \
  --bucket my-bucket-123 --id archive-cfg \
  --intelligent-tiering-configuration '{
    "Id": "archive-cfg",
    "Status": "Enabled",
    "Tierings": [
      {"Days": 90,  "AccessTier": "ARCHIVE_ACCESS"},
      {"Days": 180, "AccessTier": "DEEP_ARCHIVE_ACCESS"}
    ]
  }'
```

Turn on archive tiers only if your applications can wait for a restore. A normal `GET` on an object in these tiers fails until restored.

### Glacier restore tiers

| Class | Expedited | Standard | Bulk |
|---|---|---|---|
| **Flexible Retrieval** | About 1-5 minutes | About 3-5 hours | About 5-12 hours (free retrieval per GB) |
| **Deep Archive** | Not offered | Within about 12 hours | Within about 48 hours |

These speeds come from the S3 Glacier documentation; verify them there, they are the part of AWS that changes in details. The bulk tier is the cheap one for huge restores. The restored copy lasts the number of days you ask for, then disappears (the archive original remains).

### Mini scenario 1: choose the class for a backup bucket

A nightly database dump of 200 GB, kept 35 days, restored maybe once a year in an emergency.

- Standard-IA would work, but the 30-day minimum and per-GB retrieval fees matter little at this size.
- **Glacier Instant Retrieval** gives lower storage price with millisecond restores and a 90-day minimum. If you delete at day 35 you still pay for 90 days. So here **Standard-IA** (30-day minimum) matches the 35-day retention better.
- If you keep dumps for 90 days or more, switch to Glacier Instant Retrieval.

Lesson: **match the minimum duration to the retention period**.

### Mini scenario 2: unpredictable user media

User-uploaded photos: new ones are viewed constantly, old ones sometimes get viral again. You cannot predict. Use **Intelligent-Tiering** as the default class, and you avoid retrieval-fee surprises when an old photo suddenly gets popular.

### Mini scenario 3: lowest-cost compliance archive

Seven years of financial records, read only by auditors, a few hours' notice acceptable.

- Upload or transition to **Glacier Deep Archive**.
- Put **Object Lock** retention on the objects (see 047) so they cannot be deleted.
- Before the audit, run a **Bulk** restore, which takes up to about 48 hours, so schedule it early.

### Analysing access before you decide

- **S3 Storage Class Analysis**: watches a bucket or prefix and suggests when Standard data could move to Standard-IA, using access patterns. It needs about 30 days of observation.
- **S3 Storage Lens**: dashboards across buckets showing how much sits in each class and how cold it is.
- **S3 Inventory**: a scheduled report listing every object with its class, size, and last-modified date (output to a bucket).

Tip: run these **before** creating blanket lifecycle rules.

### Express One Zone in a nutshell

- Used with **directory buckets**, which you create in a **single AZ** you choose. Place your compute (EC2, EKS nodes, SageMaker) in the **same AZ** to benefit.
- Single-digit millisecond data access, with request costs lower than Standard, and storage costing more per GB than Standard. It suits workloads that make a huge number of requests: ML training data loading, interactive analytics, and transcoding.
- Authentication uses short-lived **session tokens** (the SDKs handle this).
- Data is not protected against loss of that AZ. Keep your source of truth elsewhere, or copy results to Standard.
- It does not support all S3 features (check the docs; for example some lifecycle and replication behaviours differ).

### Integrations

| Service | Note |
|---|---|
| **Athena and Glue** | Query Standard and Intelligent-Tiering data directly; archived objects must be restored first |
| **Lifecycle rules** | The main tool to change classes over time (046) |
| **S3 Batch Operations** | Change the class of many existing objects at scale |
| **AWS Backup** | Can store backups in cold storage tiers for its own resource types |
| **CloudTrail and Storage Lens** | Visibility into transitions and usage |
| **Replication** | Replica objects can be assigned a cheaper class (for example One Zone-IA) in the destination (048) |

### Monitoring and troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `InvalidObjectState` on `GET` | Object is in Flexible Retrieval, Deep Archive, or an Intelligent-Tiering archive tier | Issue a `restore-object`, wait, then read |
| A surprisingly big bill after moving files to Glacier | Many tiny objects: transition fees plus 128 KB minimums or 40 KB metadata overhead | Pack small files first, or keep small objects in Standard / Intelligent-Tiering |
| Early-deletion charge appears | Deleted or overwritten before the minimum duration | Align retention to the minimum; avoid churn in cold classes |
| IA bill higher than Standard would be | Data read frequently, retrieval fees dominate | Move back to Standard or Intelligent-Tiering |
| Lifecycle rule did not transition small files | By default, objects under 128 KB are not transitioned to IA and Glacier IR (a rule-level filter can override) | Check the rule's object size filters |
| Cannot find the object after "Glacier" move | It is still in your bucket. The separate old Amazon Glacier service vaults are a different thing | Use S3 APIs on the same bucket and key |

---

## 🔴 Level 3 - Architect: designing with it

### Decision flow

```mermaid
flowchart TD
    Q1{"Need single-digit ms<br/>at huge request rates?"}
    Q1 -->|yes| EX["Express One Zone<br/>(same AZ as compute)"]
    Q1 -->|no| Q2{"Access pattern known?"}
    Q2 -->|"unknown or changing"| IT["Intelligent-Tiering"]
    Q2 -->|"hot"| ST["Standard"]
    Q2 -->|"cold"| Q3{"How often is it read?"}
    Q3 -->|"monthly"| IA["Standard-IA<br/>(One Zone-IA if re-creatable)"]
    Q3 -->|"quarterly, instant"| GIR["Glacier Instant Retrieval"]
    Q3 -->|"yearly, can wait"| GFR["Glacier Flexible Retrieval"]
    Q3 -->|"almost never"| GDA["Glacier Deep Archive"]
```

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Standard** | No fees to read, no minimums, best availability | Highest storage price | Hot data, short-lived data, many small objects |
| **Intelligent-Tiering** | Automatic savings, no retrieval fees, no early-delete charge | Per-object monitoring fee, no benefit under 128 KB, small gain if data is always hot | Unknown patterns, data lakes, user content |
| **Standard-IA** | Cheap, instant | Retrieval fees, 30-day minimum | Backups, older data read monthly |
| **One Zone-IA** | About 20 percent cheaper than Standard-IA | Single AZ, 99.5 percent availability, data lost with AZ | Secondary copies, re-creatable data, replication targets |
| **Glacier Instant Retrieval** | Archive price, instant | 90-day minimum, higher retrieval fee | Medical images, media archives read quarterly |
| **Glacier Flexible Retrieval** | Very cheap, flexible restore speeds, free bulk retrieval | Restore delay, 90-day minimum, per-object overhead | Backups and archives with planned restores |
| **Glacier Deep Archive** | Lowest price | 180-day minimum, 12-48 hour restores | Compliance archives, tape replacement |
| **Express One Zone** | Lowest latency, cheaper requests | Single AZ, higher storage price, feature differences | Latency-critical ML, analytics with same-AZ compute |

### Object size: the hidden variable

| Object size | Guidance |
|---|---|
| Under 128 KB | Standard (or Intelligent-Tiering, where it stays in Frequent Access). IA classes bill 128 KB anyway, and Glacier classes add overhead |
| 128 KB to a few MB | IA and Intelligent-Tiering work; watch per-object fees at billions of objects |
| Hundreds of MB and larger | Archive classes shine; per-object overhead is negligible |

For millions of small files destined for archive, **bundle them** (tar or zip, or Parquet files) so per-object fees and overhead are paid once per bundle.

### Lifecycle waterfall design

A typical layered policy (details in 046):

| Age | Class |
|---|---|
| Day 0 to 30 | Standard |
| Day 30 to 90 | Standard-IA (or Intelligent-Tiering from day 0) |
| Day 90 to 365 | Glacier Instant Retrieval or Flexible Retrieval |
| Year 1 to 7 | Glacier Deep Archive |
| After 7 years | Expire |

Transitions only go "down" the cost ladder. Rules of thumb from the docs: objects must stay in Standard for at least 30 days before moving to Standard-IA or One Zone-IA by lifecycle, and the minimum durations apply to each stage.

### HA, DR and SLA

- **Three-AZ classes** survive the loss of an AZ. **One Zone-IA and Express One Zone do not**: use them only for data you can recreate, or replicate it.
- Archive classes have the same durability as Standard but **availability only after restore** for Flexible Retrieval and Deep Archive.
- **Restore planning is part of DR.** If your recovery plan needs 50 TB from Deep Archive, it takes up to a couple of days (Bulk). Test it. Also budget the retrieval cost.
- The S3 SLA states service credits and availability commitments per class; read the SLA page for current numbers.

### Security

- Encryption is **independent of the class**. SSE-S3 default applies to all.
- Object Lock works with Glacier classes (that is the standard archive pattern for regulation).
- IAM permissions for `s3:RestoreObject` should be restricted; a mass restore can create a large bill.
- Restores create temporary Standard copies; they inherit encryption and you pay for them for the restore duration.

### Networking

Storage class does not change networking. Retrievals out to the internet or another Region are still billed as data transfer on top of retrieval fees.

### Cost levers (order of impact)

1. **Intelligent-Tiering by default** for unpredictable data. It removes the guesswork and retrieval-fee risk.
2. **Lifecycle transitions** for predictable ageing (logs, backups).
3. **Expire** what you do not need (the cheapest storage is none).
4. **Bundle small objects** before archiving.
5. **Compress** and choose columnar formats.
6. **Right class for replicas** (One Zone-IA for secondary copies).
7. **Use Bulk retrievals and plan restores** instead of Expedited.
8. **Analyse first** with Storage Class Analysis and Storage Lens.

### Quotas and limits

- No limit on how much you store in any class.
- Restore request rates, expedited capacity (provisioned capacity units can reserve it), and lifecycle rule counts (up to 1,000 rules per bucket) are bounded. Check the documentation.
- Minimum durations and minimum sizes are billing rules, not hard limits.

### When NOT to use cold classes

- Data that is read or rewritten often.
- Objects under 128 KB in large numbers.
- Workloads that cannot tolerate restore delays (do not enable Intelligent-Tiering archive tiers or Flexible/Deep Archive for them).
- Short-lived data (days). Early deletion charges and transition fees waste money; keep it in Standard and expire it.

### Equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| Standard | Standard | Hot |
| Standard-IA / Intelligent-Tiering | Nearline (monthly) / Autoclass | Cool |
| Glacier Instant / Flexible | Coldline | Cold |
| Deep Archive | Archive | Archive |

Similar ideas, different minimum durations and prices. GCP **Autoclass** is the closest to Intelligent-Tiering.

### Anti-patterns

- **Archive first, think later:** pushing millions of small files into Glacier then discovering overhead and fees.
- **Using IA for data that is actually accessed constantly.**
- **Setting lifecycle to expire and transition at the same age** without thinking about early-delete fees.
- **Forgetting restores are temporary:** an app that restores and then reads a week later finds the copy gone.
- **Using Reduced Redundancy.** It is deprecated in practice; Standard is cheaper and more durable.
- **One Zone-IA for the only copy of irreplaceable data.**

---

## 🌍 Real-world example

**Story:** a video-streaming company keeps raw camera footage for insurance customers. It receives 30 TB a day, nobody looks at a clip after the first week unless there is a claim. The legal rule says to keep footage 2 years.

**Plan:**

```mermaid
flowchart LR
    U["Upload"] --> S["Standard<br/>days 0-30"]
    S --> GIR["Glacier Instant Retrieval<br/>days 30-90"]
    GIR --> DA["Deep Archive<br/>day 90-730"]
    DA --> X["Expire day 730"]
```

The rules were: keep in Standard for 30 days (claims are mostly filed in that window), then transition directly to **Glacier Instant Retrieval** for days 30 to 90 (claims after a month still need fast access), then **Deep Archive** until day 730, then expire.

**Numbers (rough, check prices):** 30 TB a day for 730 days is about 21.9 PB if all were kept in Standard at about 2.3 cents per GB-month, which is roughly 500,000 dollars per month at the end. With the waterfall, most data sits in Deep Archive at about 0.1 cent per GB-month, bringing the steady-state storage bill to a small fraction (very roughly a tenth or less). The tradeoff they accepted: claims older than 90 days wait up to 12 hours (Standard restore) or 48 (Bulk).

**Reasoning:** match each age band to how people really access footage, respect minimum durations, bundle short clips into larger files before the Deep Archive step to cut per-object overhead and transition fees, and expire after the legal period so storage does not grow forever.

---

## 🧹 Clean up

```bash
# Remove objects created in this lesson (current versions)
aws s3 rm s3://my-bucket-123/cold/ --recursive
aws s3 rm s3://my-bucket-123/lake/ --recursive

# Remove the Intelligent-Tiering archive configuration if you created it
aws s3api delete-bucket-intelligent-tiering-configuration --bucket my-bucket-123 --id archive-cfg

rm -f cold.txt
```

Objects in IA or Glacier classes that are deleted before their minimum duration still incur an early-deletion charge (a tiny amount here). If versioning is on, remove old versions and delete markers too. If you finished with the bucket, delete it (see 044).

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Archiving millions of tiny files | Overhead and request fees exceed the savings | Bundle first |
| Ignoring minimum durations | Early-deletion charges | Match class to retention |
| Using Expedited restores for bulk | Expensive and capacity-limited | Standard or Bulk restores |
| Assuming Glacier objects can be read directly | `InvalidObjectState` | Restore first |
| Enabling Intelligent-Tiering archive tiers for apps that read live | Reads fail until restored | Only for asynchronous access patterns |
| IA for hot data | Retrieval fees | Standard or Intelligent-Tiering |
| One Zone-IA for the only copy | Data lost with the AZ | Use a three-AZ class |
| Not analysing access first | Wrong class choice | Storage Class Analysis and Storage Lens |
| Forgetting restored copies expire | App breaks later | Set restore days to cover your need |

---

## ✅ Check yourself

**Beginner**

1. Which class is the default if you do not choose one?
2. What does "minimum storage duration of 30 days" mean for Standard-IA?
3. Why can't you read a Deep Archive object straight away?

**Architect**

4. 50 million objects of 20 KB each need cheap long-term storage. Is Glacier Deep Archive a good idea as-is? What would you do?
5. When is Intelligent-Tiering a better choice than lifecycle rules, and when is it worse?

<details>
<summary>Answers</summary>

1. S3 Standard.
2. If you delete, overwrite, or move the object before 30 days, you are still billed for the remaining days of the 30.
3. Deep Archive objects are offline. You must issue a restore request, and S3 makes a temporary readable copy after about 12 hours (Standard) or 48 hours (Bulk).
4. No. Tiny objects mean heavy per-object overhead (about 40 KB metadata per object) and large request and transition counts. Bundle objects into larger archives (for example tar or Parquet files of hundreds of MB) before archiving, or keep them in Standard or Intelligent-Tiering (where they are not auto-tiered but also not penalised).
5. Better when access is unpredictable or when retrieval fees and early-delete charges would hurt, and when you want automation. Worse when you know exactly when data goes cold (lifecycle is cheaper, with no monitoring fee), for tiny objects, or for data that stays hot.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. Explain the difference between Standard-IA and Glacier Instant Retrieval.</summary>

Both give millisecond access and have a 128 KB minimum. Standard-IA is for data read about monthly and has a 30-day minimum. Glacier Instant Retrieval is cheaper to store but costs more to retrieve and has a 90-day minimum, so it suits data read about quarterly.
</details>

<details>
<summary>2. How does S3 Intelligent-Tiering work and what does it cost?</summary>

It monitors object access and moves objects between Frequent, Infrequent (30 days), and Archive Instant (90 days) tiers automatically, with optional Archive and Deep Archive tiers. No retrieval fees or minimum duration, but a per-object monitoring fee; objects under 128 KB are not auto-tiered.
</details>

<details>
<summary>3. A team says "Glacier is the cheapest, so put everything there". Respond.</summary>

Cheapest storage is not the cheapest total. Retrieval fees, restore delays, minimum durations, and per-object overhead can outweigh savings for small or frequently accessed objects. Match the class to the access pattern.
</details>

<details>
<summary>4. What is S3 Express One Zone and its trade-offs?</summary>

A single-AZ class in directory buckets with consistent single-digit millisecond access and cheaper requests than Standard, used with compute in the same AZ. Storage costs more, and the data is not resilient to AZ loss.
</details>

<details>
<summary>5. How do you plan DR for archived data?</summary>

Include restore time and cost in the recovery plan, test restores, keep critical data in classes with fast access, and consider replication to another Region (archive class available in the destination).
</details>

<details>
<summary>6. How can you find out which objects should move to a colder class?</summary>

Storage Class Analysis for Standard to Standard-IA decisions, Storage Lens for fleet-wide visibility, S3 Inventory for per-object details, and CloudTrail data events or access logs for who reads what.
</details>

---

## 📚 Official docs

- [Understanding and managing Amazon S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [Managing storage costs with S3 Intelligent-Tiering](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering.html)
- [S3 Glacier storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html)
- [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)

---

## 🔗 Related topics

- Previous: [044. Amazon S3](../044-s3/README.md)
- Next: [046. S3 Lifecycle and Versioning](../046-s3-lifecycle-and-versioning/README.md)
- Related: [047. S3 Security and Encryption](../047-s3-security-and-encryption/README.md)
- Related: [048. S3 Replication and Performance](../048-s3-replication-and-performance/README.md)
- Related: [051. AWS Backup](../051-aws-backup/README.md)
