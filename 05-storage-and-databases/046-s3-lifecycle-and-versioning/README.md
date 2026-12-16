# 046. S3 Lifecycle and Versioning

> Versioning keeps every old copy of an object so mistakes can be undone. Lifecycle rules automatically move objects to cheaper storage and delete what you no longer need.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** a few cents for tiny files (delete all versions at the end; check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Think of **a document drawer with a smart filing assistant**.

**Versioning** is like using a photocopier every time someone edits a page. Instead of throwing away the old page, the drawer keeps every earlier copy, newest on top. If a colleague spills coffee on today's page or shreds it by mistake, you dig out yesterday's copy. Even "deleting" a page only puts a sticky note on top saying "deleted", and the old pages stay underneath.

**Lifecycle** is the assistant who works nightly by a rulebook you wrote: "Pages older than a month go to the basement. Pages older than a year go to the offsite warehouse. Pages older than 7 years go in the shredder. Old photocopies of edits older than 30 days are shredded too."

| Drawer analogy | S3 term |
|---|---|
| Keeping every edited copy | **Versioning** |
| The newest page on top | The **current version** |
| Old copies underneath | **Noncurrent versions** |
| The "deleted" sticky note | A **delete marker** |
| Taking out a specific old copy | Fetching with a **version ID** |
| The assistant's rulebook | A **lifecycle configuration** |
| Move to basement / warehouse | **Transition** actions |
| Shred | **Expiration** actions |

> 💡 **Where the analogy breaks:** the photocopier is free; versions are not. Every kept version is billed as a full object. The assistant also never reads the pages for "importance": rules use only age, name prefix, tags and size, so a wrongly written rule can shred things you needed.

---

## 🤔 Why does this exist?

- **People and programs make mistakes.** Overwrites, buggy scripts, and bad deploys destroy data. Versioning makes those mistakes reversible.
- **Ransomware and malicious deletes** need a recovery path. Versioning (plus Object Lock) is the foundation.
- **Cost grows silently.** Without rules, logs, temp files, old versions, and failed uploads pile up forever.
- **Compliance** often demands "keep 7 years, then delete" which should be automatic and provable.
- **Manual clean-up scripts are fragile.** A managed rule engine runs reliably and costs nothing to evaluate.

---

## ⚡ In one minute

- **Versioning** is a bucket setting: **Unversioned** (default), **Enabled**, or **Suspended**. Once enabled it can only be suspended, never fully turned off.
- With versioning, every overwrite creates a **new version ID**. A normal delete adds a **delete marker** and keeps all versions.
- To remove data permanently, delete a **specific version ID**.
- **Lifecycle rules** apply to a bucket (or a prefix, tag set, or size range) and run in the background daily.
- Actions: **Transition** (to another class), **Expiration** (delete), **noncurrent version** transition and expiration, **clean up expired delete markers**, **abort incomplete multipart uploads**.
- **You pay for every version** stored. Lifecycle is how you keep that cost under control.
- Lifecycle itself is free; you pay small per-request charges for transitions.
- Versioning is required for **replication**, **Object Lock**, and is a key defence against accidental deletion.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Version ID** | A unique string S3 assigns to each version of an object |
| **Current version** | The newest version, the one a normal `GET` returns |
| **Noncurrent version** | An older version that has been replaced or "deleted" |
| **Delete marker** | A zero-byte placeholder that hides an object after a simple delete |
| **Null version** | The version ID (`null`) of objects that existed before versioning was enabled |
| **Suspended** | Versioning paused: new writes get version ID `null`, existing versions stay |
| **MFA Delete** | An extra requirement of a multi-factor code to permanently delete versions or change versioning state |
| **Lifecycle configuration** | The XML/JSON list of rules for a bucket |
| **Rule filter** | Which objects a rule applies to (prefix, tag, size) |
| **Transition** | Move to a different storage class on a schedule |
| **Expiration** | Delete after N days (or on a date) |
| **`NewerNoncurrentVersions`** | Keep only the N newest noncurrent versions |
| **Expired object delete marker** | A delete marker left alone with no versions behind it |
| **Incomplete multipart upload** | An upload started but never completed; its parts still cost money |
| **Object Lock** | WORM (write once, read many) retention that stops deletion; needs versioning |

---

## 🟢 Level 1 - Beginner: the basics

### How versioning works under the hood (the mental model)

Without versioning, a key (like `report.csv`) points to exactly one object. Overwrite it and the old bytes are gone.

With versioning, **a key points to a stack of versions**:

1. The first `PUT` of `report.csv` stores version `v1`.
2. A second `PUT` stores `v2` next to it. Nothing is overwritten. A normal `GET report.csv` returns the newest version (`v2`).
3. A normal `DELETE report.csv` does **not** remove data. S3 adds a **delete marker** as the newest "version". A normal `GET` now returns `404 Not Found` because the top item is a marker.
4. Removing that delete marker (by deleting its version ID) makes `v2` visible again. This is the classic "undelete".
5. `DELETE report.csv?versionId=v1` really deletes just that one version, permanently.

```mermaid
flowchart TD
    subgraph "Key: report.csv"
    DM["delete marker (newest)"]
    V2["v2 (older)"]
    V1["v1 (oldest)"]
    end
    G["GET report.csv"] -->|"top is delete marker"| NF["404 Not Found"]
    G2["GET report.csv?versionId=v2"] --> V2
```

Why designed this way? Keeping a stack instead of overwriting costs storage but turns every destructive operation into an append. Append-only history is easy to make durable and easy to restore.

### The three states of a bucket

| State | Behaviour |
|---|---|
| **Unversioned** (default) | One object per key. Overwrite replaces. Delete removes |
| **Enabled** | Every write makes a new version. Delete adds a delete marker |
| **Suspended** | New writes get version ID `null` (overwriting any earlier `null` version). Older versions stay and keep costing money |

Once you enable versioning you cannot return to unversioned. You can only suspend.

### Lifecycle, mentally

Lifecycle is a **background job** that checks your rules about once a day. For every object matching a rule, it compares the object's age (measured from creation or, for noncurrent versions, from when it became noncurrent) with the rule's number of days, and takes the action.

Key facts:

- Rules are **asynchronous**. Expiration and transitions are applied in the background, typically shortly after the day arrives (S3 rounds times to midnight UTC). Do not expect to-the-minute precision.
- **Expiration billing stops** when the object becomes eligible to expire, even if the physical delete is a little later.
- Lifecycle does **not** read object content. It only uses **age, prefix, tags and size**.
- There is **no charge for expiring** objects. Transitions have a small per-request charge.
- A bucket can have up to **1,000 lifecycle rules**.

### First hands-on: version, delete, and undelete

**Cost:** a few bytes. Region: **us-east-1**. Use `my-bucket-123` as your bucket placeholder.

**Console steps**

1. Open the bucket, **Properties** tab, **Bucket Versioning**, **Edit**, choose **Enable**, **Save changes**.
2. Upload `notes.txt` with the text "version one". Upload `notes.txt` again after changing the text to "version two".
3. On the **Objects** tab switch **List versions** on. You will see two versions of `notes.txt`.
4. Select the object and choose **Delete** (the simple delete). With **List versions** on you see a **Delete marker** at the top and both versions below it.
5. Select the delete marker and delete it (permanently deleting that marker).

✅ **You should see** `notes.txt` reappear in the normal view (as version two).

**Same with the CLI**

```bash
aws s3api put-bucket-versioning --bucket my-bucket-123 \
  --versioning-configuration Status=Enabled

echo "version one" > notes.txt
aws s3 cp notes.txt s3://my-bucket-123/notes.txt
echo "version two" > notes.txt
aws s3 cp notes.txt s3://my-bucket-123/notes.txt

# See all versions (note the VersionId values)
aws s3api list-object-versions --bucket my-bucket-123 --prefix notes.txt

# Simple delete: adds a delete marker
aws s3 rm s3://my-bucket-123/notes.txt
aws s3 ls s3://my-bucket-123/            # notes.txt is not shown

# Undelete: remove the delete marker by its version ID (take it from list-object-versions, DeleteMarkers section)
aws s3api delete-object --bucket my-bucket-123 --key notes.txt --version-id <DELETE_MARKER_VERSION_ID>

aws s3 cp s3://my-bucket-123/notes.txt -   # prints "version two"
```

✅ **You should see** `list-object-versions` output with two `Versions` entries (one marked `"IsLatest": true`) and, after the delete, a `DeleteMarkers` entry with `"IsLatest": true`.

**What just happened?**

- Enabling versioning turned each key into a stack.
- The second upload did not overwrite; it added `v2` on top.
- `aws s3 rm` without a version ID created a delete marker, so the object looked deleted but both versions were safe.
- Deleting the marker removed the "hiding sticky note" and restored visibility.

### Retrieving an old version

```bash
aws s3api get-object --bucket my-bucket-123 --key notes.txt \
  --version-id <OLD_VERSION_ID> old-notes.txt
```

To "restore" an old version as the current one, copy it onto itself with the version ID as the source (this creates a new current version, leaving history intact):

```bash
aws s3api copy-object --bucket my-bucket-123 --key notes.txt \
  --copy-source "my-bucket-123/notes.txt?versionId=<OLD_VERSION_ID>"
```

---

## 🟡 Level 2 - Practitioner: using it for real

### Anatomy of a lifecycle rule

A rule has four parts: an **ID**, a **Status** (Enabled or Disabled), a **Filter** (which objects), and **Actions**.

```json
{
  "Rules": [
    {
      "ID": "logs-tiering",
      "Status": "Enabled",
      "Filter": { "Prefix": "logs/" },
      "Transitions": [
        { "Days": 30,  "StorageClass": "STANDARD_IA" },
        { "Days": 90,  "StorageClass": "GLACIER" },
        { "Days": 365, "StorageClass": "DEEP_ARCHIVE" }
      ],
      "Expiration": { "Days": 2555 },
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
    }
  ]
}
```

Apply it:

```bash
aws s3api put-bucket-lifecycle-configuration --bucket my-bucket-123 \
  --lifecycle-configuration file://lifecycle.json

aws s3api get-bucket-lifecycle-configuration --bucket my-bucket-123
```

Important: `put-bucket-lifecycle-configuration` **replaces the entire configuration**. If you want to add a rule, fetch the current rules, add yours, and put the combined set back. Forgetting this deletes your old rules.

### Actions reference

| Action | What it does | Applies to |
|---|---|---|
| `Transitions` | Move current versions to a class after N days (or on a date) | Current versions |
| `Expiration` (Days / Date) | Delete current objects. In a **versioned** bucket this adds a delete marker rather than erasing data | Current versions |
| `NoncurrentVersionTransitions` | Move old versions to cheaper classes after N days of being noncurrent | Noncurrent versions |
| `NoncurrentVersionExpiration` | Permanently delete old versions after N noncurrent days, optionally keeping the newest N via `NewerNoncurrentVersions` | Noncurrent versions |
| `Expiration.ExpiredObjectDeleteMarker` | Remove a delete marker once no versions remain beneath it | Delete markers |
| `AbortIncompleteMultipartUpload` | Remove parts of stalled multipart uploads | Multipart uploads |

### Filters

| Filter | Example | Note |
|---|---|---|
| **Prefix** | `"Prefix": "logs/"` | Empty prefix means the whole bucket |
| **Tag** | `"Tag": {"Key":"retention","Value":"short"}` | Powerful: let apps choose retention by tagging |
| **Size** | `ObjectSizeGreaterThan` / `ObjectSizeLessThan` in bytes | Use to skip tiny objects |
| **And** | combine prefix, tags, and sizes in one `And` block | Required when using more than one filter type |

By default, S3 does not transition objects smaller than 128 KB to Standard-IA, One Zone-IA, or Glacier Instant Retrieval via lifecycle (to avoid paying minimum-size charges). You can override that by setting a size filter explicitly.

### Transition rules you must follow

- **Waterfall only goes colder.** You can move Standard to IA to Glacier to Deep Archive. You cannot lifecycle-transition "up" (for example Glacier to Standard); use a restore or a copy for that.
- Moving to **Standard-IA or One Zone-IA** requires the object to have been **at least 30 days old** (30 days after creation).
- **Minimum durations** (30, 90, 180) apply to the class being left; leaving early incurs a pro-rated charge.
- Moving **between** two cold classes has the same minimum duration charge for the first class.
- If a rule combines transition and expiration days, expiration must be later than the last transition day (plus the minimum durations if you want to avoid early-delete charges).

### Versioning plus lifecycle: the cost trap and the fix

A versioned bucket that is overwritten daily keeps every old version forever. If a 1 GB file is replaced daily, after a year you store 365 GB for a 1 GB file. The fix is a noncurrent-version rule:

```json
{
  "Rules": [{
    "ID": "trim-old-versions",
    "Status": "Enabled",
    "Filter": { "Prefix": "" },
    "NoncurrentVersionTransitions": [
      { "NoncurrentDays": 30, "StorageClass": "GLACIER_IR" }
    ],
    "NoncurrentVersionExpiration": {
      "NoncurrentDays": 90,
      "NewerNoncurrentVersions": 5
    },
    "Expiration": { "ExpiredObjectDeleteMarker": true },
    "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
  }]
}
```

Plain meaning: old versions go to cheaper storage after 30 days; after 90 days of being noncurrent they are deleted, **but only versions beyond the newest five noncurrent copies** (so a very busy key keeps a safety history); lonely delete markers are cleaned; stalled uploads are removed.

Note: Because the rule uses `Expiration` with `ExpiredObjectDeleteMarker`, you cannot also put `Days` in the same `Expiration` block. S3 rejects combining them.

### Mini scenario 1: application logs, auto-managed

- Logs land in `logs/` and are read heavily for 2 weeks, rarely after.
- Rule: 30 days to Standard-IA (this respects the 30-day minimum age), 90 days to Glacier Flexible Retrieval, expire at 400 days. Abort incomplete uploads at 7 days.

### Mini scenario 2: protect a config bucket from bad deploys

- Enable versioning.
- Rule: keep noncurrent versions 180 days, with `NewerNoncurrentVersions` 20.
- When a bad config file goes live, roll back by copying the previous version onto the current key.

### Mini scenario 3: tag-driven retention

A user-uploads app tags temporary files `retention=temp`. One rule with a tag filter expires them after 3 days.

```json
{
  "Rules": [{
    "ID": "temp-3d",
    "Status": "Enabled",
    "Filter": { "Tag": { "Key": "retention", "Value": "temp" } },
    "Expiration": { "Days": 3 }
  }]
}
```

Upload with a tag:

```bash
aws s3api put-object --bucket my-bucket-123 --key tmp/a.bin --body a.bin --tagging "retention=temp"
```

### MFA Delete

A bucket setting that requires a **MFA (multi-factor authentication) code** plus the MFA device serial to permanently delete a version or change the versioning state. It can only be turned on by the **root user** and only through the CLI or API. It is a strong guard against a stolen key but hard to operate; many teams prefer Object Lock and strict IAM and SCP controls instead.

### Object Lock (a quick preview)

Object Lock (needs versioning, and ideally is enabled when you create the bucket) offers **retention modes**: **Governance** (privileged users can override) and **Compliance** (nobody can delete or shorten retention, not even the root user). **Legal hold** is an indefinite lock. Details and policy design are in 047.

### Integrations

| Service | Relationship |
|---|---|
| **Replication** | Requires versioning on both source and destination (048) |
| **AWS Backup** | Can back up versioned buckets; restores pick a point in time |
| **CloudTrail** | Logs lifecycle and versioning API calls; data events show deletes |
| **EventBridge / S3 events** | Notifications for `LifecycleExpiration` and `LifecycleTransition` events |
| **S3 Inventory** | Lists all versions including noncurrent ones, essential for auditing |
| **S3 Batch Operations** | Bulk change class, restore many versions, or delete specific versions |
| **Athena** | Query Inventory reports to find what occupies space |

### Monitoring

- **S3 Storage Lens** shows noncurrent version bytes and counts (a great way to find silent version growth).
- **CloudWatch `BucketSizeBytes` by storage type** shows bytes per class.
- **S3 Inventory** with the `IsLatest` and `IsDeleteMarker` fields reveals the true object count including versions.
- Check the object count including noncurrent versions before you assume the bucket is small.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Bucket bill keeps rising though the app "deletes" files | Versioning keeps noncurrent versions and delete markers | Add noncurrent expiration and delete marker cleanup |
| `aws s3 ls` shows nothing but storage is large | Objects hidden behind delete markers | `list-object-versions` |
| Cannot empty or delete the bucket | Versions and markers remain | Console **Empty**, or delete all versions via CLI or Batch Operations |
| Lifecycle rule did nothing | Rule disabled, wrong prefix or tag, object too young, filter excludes small objects | `get-bucket-lifecycle-configuration`; check the rule filter and object age |
| `InvalidRequest` when saving rules | Invalid combination (Days with `ExpiredObjectDeleteMarker`, or overlapping transition ages that break minimum ordering) | Fix the combination; see the docs |
| A rule replaced all my others | `put-bucket-lifecycle-configuration` overwrites the full set | Always get, merge, put |
| Early deletion fee | Transitioned or expired inside a minimum-duration window | Adjust days |
| Overwrite of an object created before versioning leaves a `null` version | Expected | Use version IDs or clean up the `null` version intentionally |
| Suspended versioning but cost keeps growing | Existing versions remain | Expire noncurrent versions |

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

1. **Safety net for human error:** versioning on, noncurrent expiration after N days, `NewerNoncurrentVersions` to cap history depth. Restoration is an operations runbook.
2. **Log and event data lifecycle:** prefix per data type with separate rules and retention.
3. **Tag-based policy:** apps or classification tools set tags; one small set of rules enforces the retention.
4. **Ransomware-resilient backup bucket:** versioning, Object Lock (compliance mode), separate account, cross-Region replication, and a deny policy on delete APIs except for a break-glass role.
5. **Staged data lake aging:** raw zone to Intelligent-Tiering, curated zone to Standard, staging expires after 7 days.
6. **Bulk repair with Batch Operations:** to delete or restore many versions at once using an Inventory manifest.

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **No versioning** | Cheapest, simplest | Mistakes and deletes are permanent | Re-creatable, temporary data |
| **Versioning only** | Undo mistakes | Cost grows without rules | Config, documents, user content |
| **Versioning + lifecycle noncurrent rules** | Controlled history | Rules need care | Most production buckets |
| **Versioning + Object Lock** | Tamper-proof retention, compliance | Cannot delete before retention ends, cost | Regulated and backup data |
| **Versioning + MFA Delete** | Protects against stolen credentials | Root-only, CLI-only, operational burden | Rare, high-value cases |
| **Lifecycle transitions** | Large cost savings | Per-request fees, minimum durations, retrieval delays | Predictable ageing |
| **Intelligent-Tiering instead of transitions** | Handles unknown patterns | Monitoring fee | Uncertain access |
| **Backups in AWS Backup instead of versioning** | Central policy and reporting | Another service, restore flow | Org-wide backup governance |

### HA, DR and SLA

- Versioning is a **logical** protection (against deletes and overwrites). Physical durability still comes from S3's multi-AZ storage. For regional disaster protection add **cross-Region replication** (048) with versioning on both sides.
- Replication of delete markers is optional and off by default for deletes of specific versions (permanent deletes do **not** replicate by design, which protects the destination).
- Plan recovery: after a bad overwrite, restore means copying a previous version; after a mass delete, remove delete markers in bulk via a script or Batch Operations. **Rehearse this**.
- Lifecycle expiration is permanent. For "oops" safety on rule mistakes, replicate before applying aggressive rules to new buckets.

### Security and IAM

| Action | Permission to restrict |
|---|---|
| Permanently delete a version | `s3:DeleteObjectVersion` (keep this off for normal app roles) |
| Change lifecycle rules | `s3:PutLifecycleConfiguration` (a powerful action; limit to admins or CI) |
| Change versioning state | `s3:PutBucketVersioning` |
| Read old versions | `s3:GetObjectVersion` (separate from `GetObject`) |
| Restore from Glacier | `s3:RestoreObject` |
| Bypass governance retention | `s3:BypassGovernanceRetention` |

An app that only needs to overwrite and "delete" should lack `DeleteObjectVersion`. Then even a compromised app cannot erase history. An SCP (organization service control policy) can deny `s3:PutLifecycleConfiguration` and `s3:DeleteObjectVersion` outside of break-glass roles on critical buckets.

### Networking

Lifecycle and versioning are control-plane features and have no network cost. Restored or retrieved data incurs the usual transfer rules.

### Cost levers

1. **Noncurrent version rules** (the biggest silent saving).
2. **Abort incomplete multipart uploads** (7 days).
3. **Delete marker cleanup**.
4. **Expire** data you do not need.
5. **Transition thoughtfully:** per-1,000-object transition requests mean moving billions of tiny objects can cost more than they save; bundle or filter by size.
6. **Avoid versioning on high-churn, low-value data** (temporary data, caches, frequently rewritten log files).
7. **Use Inventory and Storage Lens** to track noncurrent bytes.

### Quotas and limits

| Limit | Value (check docs) |
|---|---|
| Lifecycle rules per bucket | 1,000 |
| Versions per key | Unlimited, but very large version counts (millions per key) slow listing and can affect request performance for that key |
| Lifecycle configuration size | Defined by rule count; keep rules simple |
| Object Lock | Needs versioning; can be enabled on existing buckets (check current guidance) |

### When NOT to use

- **Versioning** on buckets with extremely high overwrite rates of large objects unless you have strong noncurrent rules.
- **Lifecycle transitions** for data accessed unpredictably (use Intelligent-Tiering).
- **Lifecycle expiration alone** as your only compliance control. Use Object Lock for enforced retention.

### Alternatives and equivalents

| Need | Alternative |
|---|---|
| Point-in-time backup of whole bucket | AWS Backup for S3 |
| Immutable retention | Object Lock |
| Auto class by access | Intelligent-Tiering |

| AWS | Google Cloud | Azure |
|---|---|---|
| S3 Versioning | Object Versioning | Blob versioning and soft delete |
| S3 Lifecycle | Object Lifecycle Management | Lifecycle management policies |
| Object Lock | Bucket Lock / retention policies | Immutable blob storage |

### Anti-patterns

- Enabling versioning **with no noncurrent rules** and being shocked by the bill.
- Using lifecycle expiration to "delete everything older than X" on a **prefix that includes data you forgot about**.
- Replacing the whole lifecycle config with a one-rule file and wiping others.
- Treating versioning as a backup. It does not protect against someone with `DeleteObjectVersion`, nor against account compromise.
- Millions of versions of one key (for example appending to a counter file).
- Relying on exact-minute expiry times.

---

## 🌍 Real-world example

**Story:** a design agency keeps client files in a bucket. A script bug once overwrote 4,000 files with empty content. With no versioning, two weeks of work was lost.

**New setup:**

```mermaid
flowchart LR
    A["Designers and apps"] -->|"upload / overwrite"| B["Bucket<br/>versioning ON"]
    B -->|"current objects, 60 days"| IA["Standard-IA"]
    B -->|"old versions after 30 days"| GIR["Glacier Instant Retrieval"]
    GIR -->|"after 180 days, keep newest 10"| X["Expire old versions"]
    B -->|"7 days"| M["Abort stalled uploads"]
```

**Numbers:** 2 TB of current files, with about 12 percent monthly churn. Without a noncurrent rule, old versions grow about 240 GB a month (so about 2.9 TB extra after a year, more than the real data). With the rule above (old versions to Glacier Instant Retrieval after 30 days and deleted after 180, keeping the newest 10), extra storage stabilises around 1.4 TB and is stored in a cheaper class, roughly one-sixth of the Standard price per GB. Recovery time for an overwritten file fell from "restore from last month's laptop backup" to about a minute with `copy-object`.

**Reasoning:** versioning solves the human-error problem, lifecycle controls its cost, and the permissions design removes `DeleteObjectVersion` from the scripts, so future bugs cannot destroy history.

---

## 🧹 Clean up

A versioned bucket is not empty until **all versions and delete markers** are gone. The simplest and safest way is the console: select the bucket, choose **Empty**, confirm, then **Delete**. With the CLI:

```bash
# 1. Remove the lifecycle rules you added (optional)
aws s3api delete-bucket-lifecycle --bucket my-bucket-123

# 2. Suspend versioning if you will keep the bucket (does not delete existing versions)
aws s3api put-bucket-versioning --bucket my-bucket-123 --versioning-configuration Status=Suspended

# 3. List remaining versions and markers
aws s3api list-object-versions --bucket my-bucket-123

# 4. Delete a specific version or marker (repeat per entry), or use the console Empty button
aws s3api delete-object --bucket my-bucket-123 --key notes.txt --version-id <VERSION_ID>

# 5. When the bucket is empty, remove it
aws s3 rb s3://my-bucket-123

rm -f notes.txt old-notes.txt
```

If the bucket has many versions, use the console **Empty** action or a temporary lifecycle rule that expires all current objects after 1 day and all noncurrent versions after 1 day, then wait for it to run.

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Versioning with no noncurrent expiration | Hidden storage growth | Add noncurrent rules |
| Thinking a simple delete removes data | It adds a delete marker; storage stays | Delete by version ID when truly needed |
| Replacing the full lifecycle configuration by accident | Old rules vanish | Get, merge, then put |
| Transitioning billions of tiny objects | Request fees exceed savings | Filter by size or bundle |
| Expecting lifecycle at an exact time | It is a daily background job | Do not depend on minute precision |
| Giving app roles `DeleteObjectVersion` | A compromise can destroy history | Deny it for apps |
| Forgetting `AbortIncompleteMultipartUpload` | Orphan parts bill forever | Add 7-day rule |
| Using versioning as the only backup | Weak against account compromise | Add replication, Object Lock, AWS Backup |
| Suspending versioning to "save money" | Existing versions remain | Expire noncurrent versions |
| Moving to IA before day 30 | Rule rejected or early-delete fees | Respect the minimums |

---

## ✅ Check yourself

**Beginner**

1. In a versioned bucket, what does a normal `DELETE` do?
2. Can you turn versioning fully off once it is enabled?
3. What is a lifecycle rule?

**Architect**

4. A versioned bucket's cost doubled in 3 months though the "live" data is flat. Diagnose and fix.
5. Design permissions so an app can upload and read but cannot destroy history.

<details>
<summary>Answers</summary>

1. It adds a delete marker as the newest version. All older versions remain and still cost money; a normal `GET` returns 404 until the marker is removed.
2. No. You can only suspend it. Existing versions remain.
3. A configuration entry that tells S3 to transition objects to other storage classes or expire them (or old versions, delete markers, stalled uploads) based on age, prefix, tags and size.
4. Noncurrent versions are accumulating from overwrites. Check Storage Lens or Inventory for noncurrent bytes. Add `NoncurrentVersionExpiration` (with `NewerNoncurrentVersions` for a safety history), possibly `NoncurrentVersionTransitions` to a cheaper class, and clean up delete markers.
5. Allow `s3:PutObject`, `s3:GetObject`, `s3:ListBucket`; do not allow `s3:DeleteObjectVersion` or `s3:PutLifecycleConfiguration`. Consider an SCP denying those for non-admin roles, plus Object Lock and replication.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. How does S3 versioning work?</summary>

Each write creates a new version with a unique ID, keeping older versions. A normal delete adds a delete marker; permanently deleting requires specifying a version ID. The bucket can be Unversioned, Enabled or Suspended.
</details>

<details>
<summary>2. Why do versioned buckets get expensive and how do you fix it?</summary>

Every noncurrent version is billed as a full object. Use noncurrent version transition and expiration (with `NewerNoncurrentVersions`), delete marker cleanup, and monitoring through Storage Lens.
</details>

<details>
<summary>3. List the lifecycle actions.</summary>

Transition, Expiration, noncurrent version transition, noncurrent version expiration, expired object delete marker cleanup, and abort incomplete multipart upload.
</details>

<details>
<summary>4. What are the constraints on lifecycle transitions?</summary>

They only move to colder classes, objects must be at least 30 days old for Standard-IA and One Zone-IA, minimum storage durations apply, and small objects are not transitioned to certain classes by default.
</details>

<details>
<summary>5. How would you protect critical data from ransomware using S3 features?</summary>

Versioning, Object Lock in compliance mode, cross-account and cross-Region replication, least-privilege IAM that denies `DeleteObjectVersion`, SCPs, MFA Delete where practical, and monitoring with CloudTrail and GuardDuty.
</details>

<details>
<summary>6. Does lifecycle expiration delete at the exact time?</summary>

No. It runs as a background process, roughly daily, and S3 rounds to midnight UTC. Billing stops when the object becomes eligible, even if the physical delete follows later.
</details>

---

## 📚 Official docs

- [Retaining multiple versions of objects with S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [Managing the lifecycle of objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [Examples of S3 Lifecycle configurations](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-configuration-examples.html)
- [Locking objects with Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/)

---

## 🔗 Related topics

- Previous: [045. S3 Storage Classes](../045-s3-storage-classes/README.md)
- Next: [047. S3 Security and Encryption](../047-s3-security-and-encryption/README.md)
- Related: [044. Amazon S3](../044-s3/README.md)
- Related: [048. S3 Replication and Performance](../048-s3-replication-and-performance/README.md)
- Related: [051. AWS Backup](../051-aws-backup/README.md)
