# 112. Lake Formation

> AWS Lake Formation is the permission and governance layer for your S3 data lake. It lets you say who can see which databases, tables, columns and rows, in one place, instead of juggling S3 and IAM policies.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free for Lake Formation itself (you pay only for the underlying S3, Glue and Athena usage, a few cents for the lab)

---

## 🧠 In plain English (real-world analogy)

Think of a **big office building with a records room**. The records room (S3) has thousands of folders. You want:

- Finance to read invoices, but not salaries.
- Marketing to read customer names, but not phone numbers.
- An intern to see only rows from their own region.

Without a central system you would hand out keys to the whole room and hope people behave, or write a long list of door rules on each shelf. **Lake Formation is the front-desk security guard with a smart visitor system.** Nobody walks into the records room directly. People ask the guard (through Athena, Redshift, EMR, Glue), the guard checks one central rulebook, and then fetches only the allowed columns and rows.

| Building analogy | Lake Formation term |
|---|---|
| Records room | **S3 data lake** |
| Catalogue of what is in each cabinet | **Glue Data Catalog** |
| Front-desk guard | **Lake Formation** (permission engine) |
| Central rulebook | **Lake Formation permissions** (GRANT / REVOKE) |
| Colored stickers on cabinets ("PII", "Finance") | **LF-Tags** |
| "Sees only rows from Europe" rule | **Row filter** (data filter) |
| "Hide the phone column" rule | **Column-level permission** |
| Guard hands the visitor a temporary pass for a single shelf | **Credential vending** (temporary S3 access) |
| Head of security | **Data lake administrator** |

> 💡 **Where the analogy breaks:** if someone has direct S3 or IAM permission to the files, they can bypass the guard. Lake Formation only protects data when you also **close the side doors** (S3 access) and route all access through the guard.

---

## 🤔 Why does this exist?

- **IAM and S3 policies do not understand tables, columns or rows.** They know buckets, prefixes and objects. You cannot say "hide column `ssn`" in an S3 bucket policy.
- **Many tools, one rulebook.** Athena, Redshift Spectrum, EMR, Glue and QuickSight should all obey the same rules.
- **Policies explode at scale.** With hundreds of tables and dozens of teams, per-table IAM policies become unmanageable. Tags solve that.
- **Sharing across accounts** needs a controlled method that does not copy data.
- **Compliance.** Regulations require column masking, row restriction and an audit trail.

---

## ⚡ In one minute

- **Lake Formation** adds **fine-grained access control** (database, table, column, row, cell) on top of the **Glue Data Catalog** and S3.
- It has **no extra charge**. You pay for S3, Glue, Athena and so on.
- You **register an S3 location** with Lake Formation. After that, Lake Formation can vend **temporary credentials** to integrated engines.
- Permissions use a **GRANT/REVOKE** model (like SQL) and **LF-Tags** (tag-based access control) for scale.
- **Data filters** give row-level and cell-level control.
- **Cross-account sharing** with no data copying (through AWS Resource Access Manager).
- Integrated with **Athena, Redshift Spectrum, EMR, Glue, QuickSight** and others.
- Also has **blueprints** and **governed tables** in older docs. Modern designs use **Apache Iceberg** tables with Lake Formation permissions. Check current docs for status of older features.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Data lake** | Files in S3 organized as tables and cataloged. |
| **Data lake administrator** | An IAM user or role allowed to manage Lake Formation permissions. |
| **Principal** | Who gets permissions: IAM user, role, SAML/IAM Identity Center user or group, or an AWS account. |
| **Registered location** | An S3 path you tell Lake Formation to manage. |
| **Credential vending** | Lake Formation gives an engine short-lived S3 credentials scoped to what the user may read. |
| **Permission** | Allowed action: `SELECT`, `INSERT`, `DELETE`, `DESCRIBE`, `ALTER`, `DROP`, `CREATE_TABLE`, `DATA_LOCATION_ACCESS`, ... |
| **Grant option** | Right to pass a permission on to others. |
| **LF-Tag** | A key with allowed values, like `sensitivity = public, internal, pii`. |
| **TBAC / LF-TBAC** | Tag-based access control: grant permissions on tags, not on each table. |
| **Named resource method (NRAC)** | Grant on a specific database, table or column by name. |
| **Data filter** | A saved rule that restricts columns and/or rows for a table. |
| **Cell-level security** | Combination of column and row filters. |
| **Hybrid access mode** | Lets you adopt Lake Formation gradually, while some principals still use IAM-only access. |
| **IAMAllowedPrincipals** | A special group meaning "use IAM only". If a table grants to it, Lake Formation checks are effectively bypassed. |
| **Service-linked role** | Role Lake Formation uses to access your registered S3 locations. |
| **Resource Access Manager (RAM)** | AWS service used to share resources across accounts. |

---

## 🟢 Level 1 - Beginner: the basics

### The mental model: two doors, one guard

Without Lake Formation, there are **two layers** of access to a lake table:

1. **Metadata**: can I see the table in the Glue Data Catalog? (IAM `glue:GetTable`)
2. **Data**: can I read the files in S3? (IAM `s3:GetObject`)

With Lake Formation active, the flow is different:

1. User runs a query in **Athena**.
2. Athena asks **Lake Formation**: "can this user SELECT from table X, which columns, which rows?"
3. Lake Formation checks its permissions (and tags and filters).
4. If allowed, it gives Athena **temporary credentials** limited to the data location of that table.
5. Athena reads the files and applies column and row filtering before returning results.
6. The user never needs a direct S3 permission.

Why this design? Because S3 cannot filter columns inside a Parquet file. The **query engine** must enforce it, so the engine must be a **trusted integrated engine** that asks Lake Formation. And the engine only gets the data it is allowed to see.

```mermaid
flowchart LR
  U[User or role] --> Q[Athena or Redshift<br/>Spectrum or EMR]
  Q -->|1 is this allowed| LF[Lake Formation<br/>permissions]
  LF -->|2 yes plus temp credentials<br/>and column row filters| Q
  Q -->|3 read allowed data| S3[(S3 registered location)]
  LF --- GC[(Glue Data Catalog)]
```

### Permission types in plain words

| Level | Example grant |
|---|---|
| **Data location** | "This role may create tables pointing at `s3://my-bucket-123/sales/`" |
| **Database** | `DESCRIBE` or `CREATE_TABLE` on database `sales_db` |
| **Table** | `SELECT` on `sales_db.orders` |
| **Column** | `SELECT` on `orders(order_id, amount)` only |
| **Row (via filter)** | `SELECT` on `orders` where `region = 'EU'` |

Lake Formation permissions combine with IAM: for most integrated services **both** must allow the action (IAM allows the API call, Lake Formation allows the data).

### First hands-on (small lab)

**Cost to practice:** a few cents. **Region:** us-east-1. You need data in a Glue table. Reuse the `shop.orders` idea from the Athena and Glue topic or create one quickly.

**Setup**

1. Create a bucket and upload a small CSV (for example `orders.csv` with columns `order_id,customer,region,amount`) under `s3://my-bucket-123/orders/`.
2. In Athena, `CREATE DATABASE shop;` and create an external table `shop.orders` on that folder (as in the Athena topic).
3. Create two IAM roles for the demo: `LF-Analyst-EU` and `LF-Admin-Demo` (an IAM user or role with Athena access, Glue read, and an S3 results bucket). Give **no S3 data permission** to the analyst role.

**Console steps**

1. Open **AWS Lake Formation**. On first visit it asks you to add yourself as a **data lake administrator**. Accept.
2. **Administration > Data Catalog settings:** for a clean lesson, **untick** "Use only IAM access control for new databases/tables" (newer accounts may already have it off). This keeps new resources under Lake Formation control.
3. **Administration > Data lake locations > Register location:** path `s3://my-bucket-123/orders/`, role **AWSServiceRoleForLakeFormationDataAccess** (service-linked role).
4. For existing tables, remove the default grant to **IAMAllowedPrincipals**: **Data permissions**, find `shop.orders`, revoke `Super` from `IAMAllowedPrincipals`. This is the step many people forget. Without it, IAM-only access still works.
5. **Data permissions > Grant:** principal `LF-Analyst-EU`, resource `shop.orders`, columns `order_id, region, amount` (exclude `customer`), permission `SELECT`.

**CLI equivalents**

```bash
aws lakeformation register-resource \
  --resource-arn arn:aws:s3:::my-bucket-123/orders \
  --use-service-linked-role

aws lakeformation grant-permissions \
  --principal DataLakePrincipalIdentifier=arn:aws:iam::123456789012:role/LF-Analyst-EU \
  --resource '{"TableWithColumns":{"DatabaseName":"shop","Name":"orders","ColumnNames":["order_id","region","amount"]}}' \
  --permissions SELECT
```

**Test:** assume the analyst role and run in Athena:

```sql
SELECT * FROM shop.orders LIMIT 5;
```

✅ **You should see:** only the columns `order_id`, `region`, `amount` returned. A query that names the `customer` column fails with an error such as `COLUMN_NOT_FOUND` or `Insufficient Lake Formation permission(s)`, because the column is hidden.

**What just happened?** The analyst had no S3 access. Athena asked Lake Formation, which allowed three columns, issued temporary credentials for the data path, and Athena returned only those columns.

---

## 🟡 Level 2 - Practitioner: using it for real

### The adoption trap: IAMAllowedPrincipals and the default setting

Historically, Glue databases and tables were created with a default permission for the special group **IAMAllowedPrincipals** (meaning: IAM policies alone decide). Lake Formation permissions then did nothing for those resources. Two switches control this:

1. **Data Catalog settings:** "Use only IAM access control for new databases" and "...for new tables in new databases". Unticked means new resources are LF-controlled.
2. **Existing resources** have `IAMAllowedPrincipals` grants you must revoke before LF controls them.

**Hybrid access mode** lets you opt in specific databases or tables so some principals use Lake Formation permissions while others keep IAM-based access during a migration. This is the safe path for production.

### Registering locations: two modes

| Mode | Meaning |
|---|---|
| **Service-linked role** | Lake Formation uses `AWSServiceRoleForLakeFormationDataAccess` to access the location. Simple. |
| **Custom role** | You choose a role (needed for cross-Region buckets, specific KMS keys, or special control). Role must trust `lakeformation.amazonaws.com`. |

If the bucket uses **SSE-KMS**, the role Lake Formation uses needs `kms:Decrypt` on the key.

### LF-Tag based access control (the scalable way)

Instead of granting table by table, you:

1. **Define tags:** `domain = {sales, finance, hr}`, `sensitivity = {public, internal, pii}`.
2. **Attach tags** to databases, tables and columns.
3. **Grant permissions on tag expressions** to principals: "Analyst role may `SELECT` where `domain=sales AND sensitivity IN (public, internal)`".
4. New tables tagged correctly are **automatically covered**. No new grants needed.

```bash
aws lakeformation create-lf-tag --tag-key sensitivity \
  --tag-values public internal pii

aws lakeformation add-lf-tags-to-resource \
  --resource '{"TableWithColumns":{"DatabaseName":"shop","Name":"orders","ColumnNames":["customer"]}}' \
  --lf-tags TagKey=sensitivity,TagValues=pii

aws lakeformation grant-permissions \
  --principal DataLakePrincipalIdentifier=arn:aws:iam::123456789012:role/LF-Analyst-EU \
  --resource '{"LFTagPolicy":{"ResourceType":"TABLE","Expression":[{"TagKey":"sensitivity","TagValues":["public","internal"]}]}}' \
  --permissions SELECT DESCRIBE
```

Tags can be assigned at database, table and column level and are **inherited** downward (a column inherits from its table unless overridden).

| Approach | Pros | Cons | Choose when |
|---|---|---|---|
| **Named resource (NRAC)** | Simple, explicit | Does not scale, many grants | Small lakes, a few tables |
| **LF-TBAC (tags)** | Scales, consistent, auto-applies to new tables | Needs a tag taxonomy and discipline | Many teams, many tables, central governance |

### Row-level and cell-level security with data filters

A **data filter** is a named rule on a table: which columns to include (or exclude) and a **row filter expression** (a SQL `WHERE` fragment).

```bash
aws lakeformation create-data-cells-filter --table-data '{
  "TableCatalogId":"123456789012",
  "DatabaseName":"shop",
  "TableName":"orders",
  "Name":"eu_only",
  "RowFilter":{"FilterExpression":"region = '\''EU'\''"},
  "ColumnNames":["order_id","region","amount"]
}'

aws lakeformation grant-permissions \
  --principal DataLakePrincipalIdentifier=arn:aws:iam::123456789012:role/LF-Analyst-EU \
  --resource '{"DataCellsFilter":{"TableCatalogId":"123456789012","DatabaseName":"shop","TableName":"orders","Name":"eu_only"}}' \
  --permissions SELECT
```

Now the EU analyst sees only EU rows and only three columns, even though the files hold everything. A US analyst gets a different filter on the same table. One copy of the data, many views.

### Cross-account sharing

Typical situation: Account A (producer) owns the lake. Account B (consumer) wants some tables.

1. In A, **grant** permissions on tables (or LF-Tags) to **Account B's ID** (or an organization/OU) with **grant option** for B's admin.
2. This uses **AWS RAM** under the hood (a share is created; you accept it in B if needed, unless in the same organization with sharing enabled).
3. In B, create a **resource link** (a pointer table in B's catalog to A's table) and grant permissions to B's local users.
4. B's analysts query through the resource link. Data is **not copied**. Lake Formation in A still enforces filters.

Use **version 4 or later of cross-account sharing** settings (cross-account version setting in Data Catalog settings; check docs for the current recommended version).

### Integration with other services

| Service | How it uses Lake Formation |
|---|---|
| **Athena** | Enforces column, row and cell permissions. Needs engine version 3 or later and workgroup settings as documented. |
| **Redshift / Spectrum** | External schemas on the Glue catalog respect LF permissions. Redshift data sharing can be governed by LF. |
| **EMR** | Supported with runtime roles or integration (check version requirements). |
| **Glue ETL** | Jobs use the job role's LF permissions (Glue 3.0+ for fine-grained, check docs). |
| **QuickSight** | Can query LF-governed data via Athena with the QuickSight role granted. |
| **SageMaker Unified Studio / DataZone** | Governance and data discovery on top of the catalog |
| **IAM Identity Center** | Trusted identity propagation lets Lake Formation grants target **individual SSO users and groups**, not just IAM roles |
| **CloudTrail** | Records Lake Formation API calls and credential vending events |
| **S3** | Registered locations; bucket policies should not give analysts direct access |

### Monitoring and audit

- **CloudTrail:** `GetDataAccess` events show which principal accessed which table and location. Query them in Athena or CloudTrail Lake.
- **Lake Formation console:** the **Permissions** and **Data lake locations** views show current grants.
- **CLI to list:**

```bash
aws lakeformation list-permissions \
  --resource '{"Table":{"DatabaseName":"shop","Name":"orders"}}'
```

- Alarm on grants to `IAMAllowedPrincipals` appearing on sensitive databases (an AWS Config rule or EventBridge on `GrantPermissions` calls).

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Insufficient Lake Formation permission(s)` | Missing LF grant, or only the IAM policy exists | Grant `SELECT` and `DESCRIBE`, check the right principal (role, not user) |
| Table is visible to everyone | `IAMAllowedPrincipals` still has Super | Revoke it for the database and tables |
| `AccessDenied` from S3 though LF grant exists | Location not registered, KMS key not allowed, or engine not using LF | Register location, add `kms:Decrypt` to the role, confirm the engine integration |
| Cannot create a table in a database | Missing `CREATE_TABLE` and `DATA_LOCATION_ACCESS` | Grant both |
| Resource link table fails in account B | Missing permission on the link and the target, or the RAM share not accepted | Grant on both the resource link (`DESCRIBE`) and the target table (`SELECT`), accept the share |
| Row filter ignored | Using an engine or path that bypasses LF (for example direct S3 reads) | Remove direct S3 access, route through integrated engines |
| Tags do not apply | Tag not inherited as expected, or expression grant too narrow | Use `get-resource-lf-tags` to inspect, adjust |
| Athena shows no databases | No `DESCRIBE` on the database | Grant `DESCRIBE` |

---

## 🔴 Level 3 - Architect: designing with it

### Where Lake Formation sits in a platform

```mermaid
flowchart TB
  subgraph Producers
    P1[Sales account<br/>lake bucket]
    P2[Finance account<br/>lake bucket]
  end
  subgraph Governance["Central governance account"]
    GC[(Glue Data Catalog)]
    LF[Lake Formation<br/>LF-Tags plus grants]
  end
  subgraph Consumers
    C1[Analytics account<br/>Athena]
    C2[BI account<br/>Redshift and QuickSight]
    C3[ML account<br/>EMR and SageMaker]
  end
  P1 --> GC
  P2 --> GC
  LF --- GC
  LF -->|cross-account share<br/>resource links| C1
  LF --> C2
  LF --> C3
```

This is the **data mesh / hub-and-spoke** shape: domain accounts own data, a central account owns the catalog and policy, consumers get governed access without copies.

### Design decisions

| Decision | Option | Pros | Cons | Choose when |
|---|---|---|---|---|
| Permission model | **LF-TBAC** | Scales to thousands of tables | Needs taxonomy governance | Multi-team enterprise |
| | **Named resource** | Explicit and simple | Grant explosion | Small lake |
| | **IAM-only (no LF)** | Zero new concepts | No column/row security | Only coarse bucket-level needs |
| Account strategy | **Single account lake** | Simple | Blast radius, mixed ownership | Small orgs |
| | **Central catalog + producer/consumer accounts** | Clear ownership, isolation | More setup, cross-account sharing | Regulated or large orgs |
| Row security | **Data filters** | One copy, central rules | Filter expression complexity | Regional or tenant restriction |
| | **Physical copies per audience** | Simple reads | Storage, drift, stale data | Never preferred except hard isolation |
| Identity | **IAM roles per persona** | Easy | No per-user audit | Services and groups |
| | **IAM Identity Center users and groups** | Per-user identity end to end | Newer, needs supported engines | Human analysts, audit needs |
| Migration | **Hybrid access mode** | Gradual, low risk | Two systems during transition | Existing lakes |
| Table format | **Iceberg** | Modern, row-level changes, works with LF | Needs migration | New lakes |
| Masking | **Column removal / filters** | Built in | No partial masking (for example last 4 digits) | Simple needs; for tokenization or partial masking, transform to a curated table or use Redshift dynamic data masking |

### Tag taxonomy design

Keep it small and stable. Example:

| Tag key | Values | Meaning |
|---|---|---|
| `domain` | sales, finance, hr, marketing | Owning business area |
| `sensitivity` | public, internal, confidential, pii | Data class |
| `zone` | raw, curated, mart | Lake layer |
| `env` | dev, prod | Environment |

Rules: tag at the **database** level for defaults and override at **column** level for PII columns. Automate tagging in your ingestion pipeline (Glue jobs call `add-lf-tags-to-resource`) and scan with **Macie** (S3) or Glue sensitive data detection to find PII needing tags. Treat tags as code (Terraform supports Lake Formation resources).

### Security design

1. **Close the side doors.** Bucket policies deny `s3:GetObject` to everyone except the Lake Formation service role and pipeline roles. Analysts have no S3 data permissions.
2. **Remove `IAMAllowedPrincipals`** from every governed database. Alert if it reappears.
3. **Separate admin roles:** a **data lake administrator** (policy owners) is different from ETL roles and analysts. Keep the admin list short. Admins can grant anything.
4. **Least privilege per persona** with tag expressions.
5. **KMS:** customer-managed keys per zone. The Lake Formation location role (or service-linked role) needs decrypt rights. Key policies are a common failure point.
6. **Cross-account:** share to **organization units** rather than lists of account IDs. Use SCPs to stop principals from creating unmanaged copies in other accounts.
7. **Audit:** CloudTrail data access events to a central log archive. Query with Athena. Alert on large access, new grants and admin changes.
8. **Network:** VPC endpoints for S3, Glue, Lake Formation, Athena; endpoint policies to restrict to your buckets.

### Limitations and caveats (verify current docs)

| Topic | Note |
|---|---|
| **Engines** | Fine-grained control works only with integrated engines. Custom code reading S3 directly sees everything it has IAM for. |
| **Credential vending and S3 access grants** | Another AWS feature, **S3 Access Grants**, maps identities to S3 prefixes (no column security). Use it for file-oriented access, Lake Formation for table-oriented. |
| **Governed tables / blueprints** | Older features. Governed tables are legacy; prefer Iceberg. Check the docs for what remains supported. |
| **Partial masking** | Not built in. Use curated copies or Redshift dynamic data masking. |
| **Scale of grants** | Account-level quotas on tags and expressions. Check Service Quotas. |
| **Regions** | Catalog and permissions are Regional. A multi-Region lake needs a per-Region setup. |
| **Performance** | Credential vending adds a small overhead per query; negligible for analytic queries, noticeable for very chatty workloads. |

### HA, DR, SLA

- Lake Formation is a regional managed control plane, multi-AZ by AWS. There is nothing to configure for HA.
- **DR:** permissions and catalog are Regional metadata. Export and recreate through **IaC** (Terraform, CloudFormation or CDK). Data DR uses S3 replication. In the DR Region, recreate the catalog, tags and grants from code and register the replicated locations.
- Test the failover by running a real query in the DR Region with an analyst role.

### Cost levers

- Lake Formation itself is free. Costs come from: **Glue Data Catalog** (storage and requests beyond free tier), **S3**, **Athena scans**, **Glue jobs**, **CloudTrail data events**.
- The governance benefit is avoiding **data copies** per audience. Fewer copies means less S3 storage and fewer pipelines.
- Control Athena costs with workgroup limits (see the Athena topic).

### When NOT to use Lake Formation

- All consumers are trusted and bucket-level IAM control is enough.
- Data is in databases (Aurora, Redshift native tables) that have their own fine-grained controls. (Redshift native RLS/CLS is used there, with LF for shared lake data.)
- You need real-time per-request authorization in an application. Lake Formation is for analytic engines, not an app authorization layer.
- Tiny team, one bucket, one dataset: the overhead may not pay off yet.

### Cross-cloud equivalents

| Need | AWS | Google Cloud | Azure |
|---|---|---|---|
| Central data governance | Lake Formation (+ DataZone) | Dataplex, BigQuery policy tags | Microsoft Purview, Unity Catalog (Databricks) |
| Column/row security | LF column and row filters | BigQuery column-level security and row access policies | Synapse/Fabric RLS and CLS |
| Tag-based policy | LF-Tags | Policy tags | Purview sensitivity labels |

### Anti-patterns

- Enabling Lake Formation but leaving `IAMAllowedPrincipals` and direct S3 access in place (a false sense of security).
- Granting `Super` or admin to analysts.
- A new tag value invented by every team (taxonomy chaos).
- Many data admins.
- One monolithic role for all pipelines.
- Granting to individual IAM users instead of roles and groups.
- Copying data per audience instead of filtering.
- No monitoring of `GetDataAccess` events.

---

## 🌍 Real-world example

**Company:** a healthcare analytics firm. One lake holds patient visits (about 40 TB). Three groups need access:

| Group | Needs |
|---|---|
| Data scientists | De-identified columns, all rows |
| Regional analysts | Identified columns for their own region only |
| Finance | Billing columns, no clinical columns |

**Before:** three copies of the data (de-identified, per-region, finance) maintained by pipelines. About 40 TB x 3 storage, nightly jobs, frequent drift and two compliance findings.

**After:**

1. Central governance account holds the catalog. Producer accounts register their S3 locations.
2. Tags: `sensitivity = {identified, deidentified, billing, clinical}` on columns, `region` handled by **row filters**.
3. Grants by tag expression: data scientists get `SELECT` on `sensitivity=deidentified`; finance gets `billing`; regional analysts get `identified` plus a data filter `region = 'EU'` (or `'US'`).
4. Bucket policies deny everything except the Lake Formation role and pipelines. `IAMAllowedPrincipals` removed everywhere.
5. Analytics, BI and ML run in separate consumer accounts through resource links. Analysts sign in with IAM Identity Center so every query is traceable to a person.

**Numbers (illustrative):** copies drop from three to one, saving about 80 TB of S3 (roughly $1,800 per month at S3 Standard-like prices) and three pipelines. A compliance audit that took two weeks takes two days because CloudTrail shows exactly who read which table.

```mermaid
flowchart LR
  P[(One governed copy<br/>S3 Iceberg)] --> LF[Lake Formation<br/>tags and filters]
  LF -->|deidentified columns| DS[Data scientists]
  LF -->|billing columns| FIN[Finance]
  LF -->|identified plus region filter| RA[Regional analysts]
```

Reasoning: policy replaces copies. One dataset, many controlled views.

---

## 🧹 Clean up

Lake Formation has no cost of its own, but undo the lab to keep your account tidy:

```bash
aws lakeformation revoke-permissions \
  --principal DataLakePrincipalIdentifier=arn:aws:iam::123456789012:role/LF-Analyst-EU \
  --resource '{"TableWithColumns":{"DatabaseName":"shop","Name":"orders","ColumnNames":["order_id","region","amount"]}}' \
  --permissions SELECT

aws lakeformation deregister-resource \
  --resource-arn arn:aws:s3:::my-bucket-123/orders

aws glue delete-database --name shop
aws s3 rm s3://my-bucket-123 --recursive
aws s3 rb s3://my-bucket-123
```

Also delete LF-Tags and data filters you created (`delete-lf-tag`, `delete-data-cells-filter`), the demo IAM roles, and remove yourself as a data lake administrator if this is a shared account. Re-tick the "Use only IAM access control" settings only if your team relied on them.

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Forgetting to revoke `IAMAllowedPrincipals` | LF rules not enforced | Revoke and monitor |
| Leaving direct S3 access to analysts | Bypasses filters | Deny in bucket policies |
| Not registering the S3 location | Engines cannot get credentials | Register it |
| Missing KMS permission | Access denied despite grants | Allow `kms:Decrypt` for the LF role |
| Granting only LF, no IAM service permissions | API calls fail | Provide Athena, Glue permissions too |
| Using named grants at scale | Unmaintainable | LF-Tags |
| Too many data lake admins | Anyone can grant anything | Keep a short list |
| No cross-account `DESCRIBE` on resource links | Tables not visible | Grant on link and target |
| Assuming masking exists | No partial masking | Use curated views or Redshift masking |

---

## ✅ Check yourself

**Beginner**

1. Why does Lake Formation vend temporary credentials?
2. What does a data filter do?
3. What does registering an S3 location mean?

**Architect**

4. You enabled Lake Formation but analysts still see all columns. List two likely causes.
5. When would you choose LF-Tags over named-resource grants?

<details>
<summary>Answers</summary>

1. So the integrated query engine can read only the S3 data a user is allowed to see, without the user needing direct S3 permissions.
2. It restricts a table by columns and/or rows (cell-level), so different audiences see different slices of one dataset.
3. You tell Lake Formation to manage access to that S3 path, so it can vend credentials for it using a service-linked or custom role.
4. `IAMAllowedPrincipals` still holds permission on the table or database, or analysts have direct S3 and IAM access (or use an engine that does not enforce LF).
5. When there are many tables and teams: tags scale, apply automatically to new tagged tables, and avoid grant explosion.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. What problem does Lake Formation solve?</summary>

Fine-grained, centralized, auditable access control (database, table, column, row, cell) over S3 data lakes across multiple analytic engines, plus governed cross-account sharing without copies.
</details>

<details>
<summary>2. How is Lake Formation different from IAM and S3 policies?</summary>

IAM and S3 policies control API actions and objects. Lake Formation controls table-level and below, enforced by integrated engines, and issues scoped temporary credentials. Both IAM and LF must allow access.
</details>

<details>
<summary>3. Explain LF-TBAC.</summary>

Attach LF-Tags (key/values) to databases, tables and columns, then grant permissions on tag expressions. New resources with matching tags are covered automatically, which scales better than per-table grants.
</details>

<details>
<summary>4. How do you share a table to another account?</summary>

Grant permissions (or tags) to the other account or OU using Lake Formation (which uses RAM). The consumer creates a resource link in its catalog and grants local principals. No data is copied.
</details>

<details>
<summary>5. What is the biggest pitfall when adopting it on an existing lake?</summary>

`IAMAllowedPrincipals` and existing direct S3 and IAM access keep bypassing it. Use hybrid access mode for gradual migration, then revoke and close the side doors.
</details>

---

## 📚 Official docs

- [What is AWS Lake Formation?](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html)
- [Lake Formation permissions reference](https://docs.aws.amazon.com/lake-formation/latest/dg/lf-permissions-reference.html)
- [Lake Formation tag-based access control](https://docs.aws.amazon.com/lake-formation/latest/dg/tag-based-access-control.html)
- [Cross-account data sharing in Lake Formation](https://docs.aws.amazon.com/lake-formation/latest/dg/cross-account-permissions.html)
- [Lake Formation pricing](https://aws.amazon.com/lake-formation/pricing/)

---

## 🔗 Related topics

- Previous: [Kinesis, Firehose and MSK](../111-kinesis-firehose-and-msk/README.md)
- Next: [QuickSight](../113-quicksight/README.md)
- Related: [Athena and Glue](../108-athena-and-glue/README.md)
- Related: [Redshift](../109-redshift/README.md)
- Related: [S3 security and encryption](../../05-storage-and-databases/047-s3-security-and-encryption/README.md)
- Related: [KMS](../../11-security/096-kms/README.md)
- Related: [Identity Center and SSO](../../02-iam-and-identity/017-identity-center-sso/README.md)
