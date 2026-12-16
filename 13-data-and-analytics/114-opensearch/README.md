# 114. Amazon OpenSearch Service

> Amazon OpenSearch Service runs managed OpenSearch clusters for full-text search, log analytics and vector search, so you get fast search over lots of data without running servers yourself.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** Free tier may cover a small domain for new accounts; otherwise roughly $0.10 to $0.50 per hour for a small test domain. Delete at the end.

## 🧠 In plain English (real-world analogy)

Imagine a **huge library with no catalogue**. If you want every book that mentions "dragon", you must open every book. That takes days.

Now imagine the library builds a **card index at the back**. For every word, it lists which books and which pages contain that word. Looking up "dragon" takes a second.

OpenSearch builds that kind of index for your data. You also get helpers:

- A **head librarian** who knows where every index drawer lives (the cluster manager).
- **Several reading rooms** (data nodes), each holding a share of the drawers.
- **Spare copies** of each drawer in a different room, in case a room floods.

| Analogy | OpenSearch term |
|---|---|
| The whole library | Domain (a cluster) |
| A catalogue section, such as "fiction" | Index |
| One book record | Document (JSON) |
| One drawer of the index | Shard |
| A spare copy of a drawer | Replica shard |
| The head librarian | Dedicated cluster manager node |
| A reading room | Data node |

**Where the analogy breaks:** a library index is built once. OpenSearch updates the index live, within about a second of a new document arriving. This is called **near real time** search.

## 🤔 Why does this exist?

- A normal database (SQL) is great at "find the row with id 42". It is poor at "find the most relevant articles about red running shoes, with typos allowed".
- Log files grow to billions of lines. You need to search and chart them in seconds, not grep them one server at a time.
- Running your own search cluster (nodes, upgrades, backups, failed disks, shard balancing) is real work. AWS does that part for you.
- Modern AI apps need **vector search**: find the items whose meaning is closest to a question. OpenSearch can store and search vectors too.
- Teams need dashboards on top of search data (OpenSearch Dashboards).

## ⚡ In one minute

- OpenSearch is an open-source search and analytics engine, a fork of Elasticsearch 7.10 created in 2021.
- **Amazon OpenSearch Service** is the managed version. A **domain** is the same thing as a cluster.
- Data is stored as JSON **documents** in **indexes**, split into **shards** spread over **data nodes**.
- There are two deployment flavours: **provisioned domains** (you pick instance types) and **OpenSearch Serverless** (capacity is managed for you and billed in OCUs, OpenSearch Compute Units).
- You pay for instance hours, EBS storage and data transfer for provisioned domains. Multi-AZ traffic between nodes is not billed.
- Use it for search, log analytics, observability, and vector search. Do not use it as your main system of record database.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Domain | An OpenSearch cluster managed by AWS. |
| Node | One server (an EC2 instance under the hood) in the cluster. |
| Index | A named collection of similar documents, like a table. |
| Document | One JSON record. |
| Shard | A slice of an index. Each shard is a small self-contained search index (a Lucene index). |
| Primary shard | The main copy of a shard. Takes writes first. |
| Replica shard | A copy of a primary on another node. Serves reads and survives node loss. |
| Inverted index | The "word to documents" lookup that makes search fast. |
| Mapping | The schema: which field is text, number, date or vector. |
| Cluster manager node | Dedicated node that tracks cluster state. Formerly called "master". |
| UltraWarm / cold | Cheaper storage tiers for older, read-mostly data, backed by S3. |
| OCU | OpenSearch Compute Unit, the billing unit of Serverless and of OpenSearch Ingestion. |
| Dashboards | The web UI (the Kibana fork) for charts and queries. |
| ISM | Index State Management: policies that move or delete indexes over time. |
| k-NN | k-nearest neighbours: the vector search plugin. |

## 🟢 Level 1 - Beginner: the basics

### How search actually works (the theory)

Suppose you index two documents:

1. "Red running shoes"
2. "Blue running socks"

OpenSearch breaks the text into **tokens** (words, lower-cased) and builds an **inverted index**:

| Token | Documents |
|---|---|
| red | 1 |
| running | 1, 2 |
| shoes | 1 |
| blue | 2 |
| socks | 2 |

A search for `running shoes` looks up both tokens, finds documents 1 and 2, and scores them. Document 1 matches both words so it ranks higher. The scoring formula is called **BM25**. It rewards rare words and short fields.

### How a write and a read travel through the cluster

```mermaid
flowchart LR
    C[Client] --> N1[Any data node]
    N1 -->|route by hash of id| P[Primary shard on node A]
    P -->|copy| R[Replica shard on node B]
    N1 -->|search| S1[Shard 0]
    N1 -->|search| S2[Shard 1]
    S1 --> M[Merge and rank]
    S2 --> M
    M --> C
```

What happens, step by step:

1. **Write:** the node you call hashes the document id to choose a shard. It forwards the document to that shard's primary. The primary writes it, copies it to the replica, then answers "OK".
2. **Refresh:** new documents are not searchable until a **refresh** happens. The default is every 1 second. This is why OpenSearch is "near real time", not instant.
3. **Read (search):** the node you call is the **coordinating node**. It sends the query to one copy of every shard (primary or replica). Each shard returns its best hits. The coordinator merges and ranks them, then returns the final list.

Because every shard is searched, too many tiny shards make searches slower. Too few huge shards make recovery slow. We return to this in Level 3.

### Two ways to run it

| Option | You manage | Billed by | Good first choice when |
|---|---|---|---|
| Provisioned domain | Instance types, count, storage, shards | Instance hours + EBS + transfer | You want control, steady load, a predictable bill |
| OpenSearch Serverless | Only the collection and its policies | OCU hours + S3 storage | Spiky or unknown load, you want no node management |

Serverless collections come in types such as **search**, **time series** and **vector search**. Pick based on your workload.

### First hands-on (small, one lab)

Cost: a single `t3.small.search` node costs a few cents per hour. Region: us-east-1 (all examples). Delete when done.

**Console steps**

1. Open the Amazon OpenSearch Service console and choose **Create domain**.
2. Name it `my-search-demo`. Pick **Standard create** and the **Dev/test** template (one node, no standby).
3. Choose the latest OpenSearch version offered.
4. Instance type `t3.small.search`, 1 node, EBS 10 GiB.
5. Network: choose **Public access** for a throwaway lab only.
6. Fine-grained access control: enable it and create a master user. Store the password in a password manager, never in a file in a repo.
7. Access policy: allow only your own IP address (do not choose "allow open access").
8. Create. Status moves from **Processing** to **Active** in about 10 to 20 minutes.

**CLI equivalent** (documented command `aws opensearch create-domain`):

```bash
aws opensearch create-domain \
  --domain-name my-search-demo \
  --engine-version OpenSearch_2.19 \
  --cluster-config InstanceType=t3.small.search,InstanceCount=1 \
  --ebs-options EBSEnabled=true,VolumeType=gp3,VolumeSize=10 \
  --node-to-node-encryption-options Enabled=true \
  --encryption-at-rest-options Enabled=true \
  --domain-endpoint-options EnforceHTTPS=true \
  --advanced-security-options 'Enabled=true,InternalUserDatabaseEnabled=true,MasterUserOptions={MasterUserName=admin,MasterUserPassword=CHANGE-ME-STRONG}' \
  --region us-east-1
```

Use any engine version shown by `aws opensearch list-versions`. Pick a current one.

Check status:

```bash
aws opensearch describe-domain --domain-name my-search-demo \
  --query 'DomainStatus.[Processing,Endpoint]' --region us-east-1
```

**Add and search a document** (replace the endpoint and credentials):

```bash
curl -u admin:CHANGE-ME-STRONG -X PUT \
  "https://search-my-search-demo-abc123.us-east-1.es.amazonaws.com/shoes/_doc/1" \
  -H 'Content-Type: application/json' \
  -d '{"name":"Red running shoes","price":59}'

curl -u admin:CHANGE-ME-STRONG \
  "https://search-my-search-demo-abc123.us-east-1.es.amazonaws.com/shoes/_search?q=running"
```

✅ You should see: a JSON reply with `"hits":{"total":{"value":1...` and your document under `_source`.

**What just happened?** AWS started an EC2 instance with OpenSearch installed, attached an EBS disk, and exposed an HTTPS endpoint. Your PUT created the index `shoes` automatically, guessed a mapping, and stored the document in a primary shard. The search used the inverted index.

## 🟡 Level 2 - Practitioner: using it for real

### Cluster layout of a real domain

| Node type | Job | Notes |
|---|---|---|
| Dedicated cluster manager | Holds cluster state, elects leader, tracks shards | Use 3 for production. Keeps heavy queries from destabilising the cluster. |
| Data node | Stores shards, runs indexing and queries | Scales with data and traffic. |
| UltraWarm node | Read-mostly older data on S3 plus cache | Cheaper per GB. Indexes are read-only. |
| Cold storage | Detached indexes stored in S3 | Cheapest. Must be attached to query. |
| Coordinator (optional) | Handles request fan-out | Helps very large clusters. |

AWS also offers **OpenSearch Optimized instances** (the OR1 / OM2 style families) that keep data in S3 for durability and are aimed at indexing-heavy log workloads. Check the current instance list in the docs because families change.

### Availability options

| Setting | What it means |
|---|---|
| Single AZ | Cheapest. An AZ failure means an outage. |
| Multi-AZ (2 AZ) | Replicas live in another AZ. |
| Multi-AZ (3 AZ) | Best fault tolerance. Recommended for production. |
| Multi-AZ with standby | One AZ acts as a hot standby with a fast failover design and consistent performance. Requires specific instance types and 3 AZs. Check docs for the current support list. |

Rule of thumb: at least 1 replica for every index, and 3 AZs for production.

### Mini scenario 1: product search

You run a shop with 2 million products.

1. Create an index with a mapping so the `name` field is `text` (searchable words) and `brand` is `keyword` (exact match, good for filters):

```bash
curl -u admin:CHANGE-ME-STRONG -X PUT "$ENDPOINT/products" \
  -H 'Content-Type: application/json' -d '{
  "settings": {"number_of_shards": 2, "number_of_replicas": 1},
  "mappings": {"properties": {
    "name":  {"type": "text"},
    "brand": {"type": "keyword"},
    "price": {"type": "float"}
  }}
}'
```

2. Search with a typo allowed and a filter:

```bash
curl -u admin:CHANGE-ME-STRONG "$ENDPOINT/products/_search" \
  -H 'Content-Type: application/json' -d '{
  "query": {"bool": {
    "must":   [{"match": {"name": {"query": "runing shoes", "fuzziness": "AUTO"}}}],
    "filter": [{"term": {"brand": "acme"}}, {"range": {"price": {"lte": 100}}}]
  }}
}'
```

`filter` clauses skip scoring and are cached, so they are fast. Use them for facts, use `must` for relevance.

### Mini scenario 2: log analytics

Application logs flow in every second. Pattern:

```mermaid
flowchart LR
    A[App on ECS or EC2] --> CW[CloudWatch Logs or Firehose]
    CW --> OSI[OpenSearch Ingestion pipeline]
    OSI --> OS[OpenSearch domain]
    OS --> D[Dashboards]
```

Best practices:

- Create **one index per day** (or use data streams / rollover) such as `logs-2026.12.16`. Old data is then deleted by dropping a whole index, which is instant.
- Use **ISM** (Index State Management) policies: hot for 7 days, UltraWarm until day 30, delete at day 90.
- Put a **template** on `logs-*` so every new index gets the same shards and mappings.

Example ISM idea (written as a description, not a command): state `hot` moves to `warm` after 7 days, then to `delete` after 90 days.

### Mini scenario 3: vector search for AI

Store an embedding (a list of numbers that represents meaning) next to each document. Search for the nearest vectors.

```bash
curl -u admin:CHANGE-ME-STRONG -X PUT "$ENDPOINT/docs-vec" \
  -H 'Content-Type: application/json' -d '{
  "settings": {"index": {"knn": true}},
  "mappings": {"properties": {
    "text": {"type": "text"},
    "embedding": {"type": "knn_vector", "dimension": 1024}
  }}
}'
```

The `dimension` must equal your embedding model's output size. This is the backbone of RAG; see [123-rag-with-bedrock-knowledge-bases](../../15-ai-and-machine-learning/123-rag-with-bedrock-knowledge-bases/README.md).

### Security

| Layer | Option |
|---|---|
| Network | VPC domain (private) is recommended. Public domains need strict IP-based policies. |
| Identity | IAM resource policies, SigV4 signed requests, or fine-grained access control (internal users, SAML, Cognito for Dashboards). |
| Encryption | At rest with KMS ([096-kms](../../11-security/096-kms/README.md)), node-to-node TLS, HTTPS enforced. |
| Data access | Index-, document- and field-level security. |
| Audit | Audit logs to CloudWatch Logs. |

Note that you cannot move a domain between public and VPC access after creation in older setups. Decide early.

### Integrations

| Source | How it gets in |
|---|---|
| CloudWatch Logs | Subscription filter to a Lambda or to Firehose |
| Kinesis Data Streams / Firehose | Firehose has a built-in OpenSearch destination ([111-kinesis-firehose-and-msk](../111-kinesis-firehose-and-msk/README.md)) |
| DynamoDB | Zero-ETL integration with OpenSearch Service, or Streams plus Lambda ([055-dynamodb](../../05-storage-and-databases/055-dynamodb/README.md)) |
| S3 | OpenSearch Ingestion pipelines or Lambda |
| Aurora / RDS | Through DMS or a pipeline ([058-database-migration-service](../../05-storage-and-databases/058-database-migration-service/README.md)) |

### Pricing model

- **Provisioned:** instance-hours, EBS (or managed storage for warm/cold), data transfer out. Reserved Instances give a discount for 1 or 3 years. Check the pricing page for the figures.
- **Serverless:** OCU-hours for indexing and search (minimum capacity applies), plus S3 storage. Always read the current minimum before you assume it is cheap for tiny workloads.
- **Extended support:** old engine versions past standard support are billed extra. The docs list the schedule. Plan upgrades.
- Free tier availability changed in 2025. See [005-setup-free-account-and-free-tier](../../01-aws-fundamentals/005-setup-free-account-and-free-tier/README.md) and verify OpenSearch eligibility on the Free Tier page.

### Monitoring

Domains publish CloudWatch metrics. Alarms worth having:

| Metric | Meaning | Action |
|---|---|---|
| `ClusterStatus.red` | A primary shard is missing | Investigate now. Data unavailable. |
| `ClusterStatus.yellow` | Replicas missing | Often capacity or a node loss. |
| `FreeStorageSpace` | Disk left per node | Alarm before it drops under about 20 percent. |
| `JVMMemoryPressure` | Heap use | Sustained above about 80 percent means trouble. |
| `CPUUtilization` | CPU | Scale up or add nodes. |
| `ClusterIndexWritesBlocked` | Writes blocked (usually disk) | Free space or add storage. |

See [090-cloudwatch-alarms](../../10-observability/090-cloudwatch-alarms/README.md).

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `403 Forbidden` or `security_exception` | IAM policy, IP rule or fine-grained user lacks rights | Fix the domain access policy and the user role mapping. |
| Cluster red | Node lost and no replica | Restore from snapshot or wait for node replacement. Add replicas. |
| `ClusterBlockException: index read-only / flood stage` | Disk too full | Delete old indexes, add EBS, then clear the block. |
| `circuit_breaking_exception` | A query or aggregation wants too much heap | Reduce size, add filters, scale up memory. |
| Slow searches | Too many shards, wildcard queries, big aggregations | Reduce shard count, use filters, add caching or nodes. |
| Bulk requests rejected (`429`) | Write queue full | Slow down, batch smaller, add data nodes. |

## 🔴 Level 3 - Architect: designing with it

### Sizing and shards (the part people get wrong)

- A shard is a Lucene index with fixed overhead. Thousands of tiny shards waste heap.
- Common guidance: aim for shards of about 10 to 50 GiB. Logs often favour the upper end, search workloads the lower end.
- Keep the shard count per node within the guidance in the AWS sizing docs (often related to heap size). Do not guess; read "Choosing the number of shards" in the developer guide.
- Primary shard count of an index **cannot be changed** after creation without a reindex or split/shrink operation. Pick it with growth in mind.
- Storage need is roughly: raw data size x (1 + replicas) x indexing overhead (often 1.1 to 1.5) plus headroom. Test with your own data.

### Design patterns

| Pattern | Idea |
|---|---|
| Hot-warm-cold for logs | Recent data on fast nodes, older on UltraWarm, oldest in cold, then deleted. Cuts cost dramatically. |
| Search as a derived view | The system of record is DynamoDB or Aurora. OpenSearch is rebuilt from it if lost. |
| Per-tenant indexes vs shared index with filter | Many tenants x many indexes means shard explosion. Prefer a shared index plus a tenant id filter or routing, unless isolation rules demand otherwise. |
| Blue/green upgrade | Domains upgrade in place with a blue/green style deployment. Test on a copy first from a snapshot. |
| Cross-cluster search / replication | Query or replicate across domains, even across Regions for DR. |

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Provisioned domain | Full control, predictable for steady load, Reserved discounts | You size and tune it | Large steady workloads |
| OpenSearch Serverless | No capacity planning, auto scale | Minimum OCU cost, fewer knobs, some feature gaps | Spiky or unknown load, small teams |
| Self-managed on EC2 or EKS | Full control, newest versions | You carry the ops and pager | Special plugins needed |
| CloudWatch Logs Insights | No cluster to run | Slower and costly at huge scale, less flexible | Small to medium log volume |
| Athena on S3 logs | Very cheap for rare queries | Not interactive, no full text ranking | Occasional audit queries ([108-athena-and-glue](../108-athena-and-glue/README.md)) |
| Aurora PostgreSQL pgvector | One database, simple | Not a full search engine | Small vector and keyword needs |

### HA, DR and SLA

- Use 3 AZs, 3 dedicated cluster managers, and at least 1 replica. Then the loss of an AZ keeps the domain green or yellow, not red.
- AWS publishes an SLA for the service with different tiers depending on Multi-AZ. Read the current SLA page for the exact percentages.
- **Snapshots:** automated snapshots are taken hourly and kept 14 days on current versions, stored by AWS. Take manual snapshots to your own S3 bucket for longer retention and cross-Region copies. Verify the current defaults in the docs.
- Cross-Region DR options: cross-cluster replication (follower index), or re-ingest from the source of truth. State your RPO and RTO first; see [118-disaster-recovery](../../14-reliability-engineering/118-disaster-recovery/README.md).
- Since OpenSearch is usually a derived store, "rebuild from source" may be your DR plan. Measure how long a full reindex takes.

### Security and IAM design

- Put the domain in a VPC, use security groups ([023-security-groups-and-nacls](../../03-networking-vpc/023-security-groups-and-nacls/README.md)), and reach Dashboards through a VPN, SSM port-forward or a proxy.
- Use IAM roles for apps and SigV4 signing. Never share the master user.
- Map IAM roles to fine-grained roles so a log reader cannot delete indexes.
- Encrypt with a customer managed KMS key if policy requires it.
- Watch the access policy: a resource policy with `"Principal": "*"` and no condition is a classic data leak.

### Networking

- A VPC domain places ENIs in your subnets. For 3 AZs you need subnets in 3 AZs.
- Cross-AZ traffic inside the domain is not billed, but traffic from your clients in other AZs is billed as normal data transfer.
- For private access from other VPCs use peering, Transit Gateway or a VPC endpoint to OpenSearch Serverless.

### Cost levers

1. Move old data to UltraWarm or cold, then delete on a schedule.
2. Use Graviton instance families (the `g` ones, such as `r7g`) for better price per performance.
3. Buy Reserved Instances for the steady baseline.
4. Reduce replicas on non-critical dev data.
5. Drop unused fields, avoid indexing huge text you never search, tune `_source` and compression codec.
6. Avoid over-sharding; each shard costs heap.
7. Upgrade old versions to avoid extended support fees.

### Quotas and limits to remember

| Item | Detail |
|---|---|
| Max data nodes per domain | Up to about 1000 (docs state 1002 as of this writing) |
| Max attached storage | Up to about 25 PB on the largest setups |
| Domains per Region per account | Default quota exists (often 100 provisioned). Check Service Quotas. |
| Max HTTP request payload | Depends on instance size (for example 10 MiB on smaller, 100 MiB on larger). Check the limits page. |

Verify exact numbers on the "Quotas" page; they change.

### When NOT to use it

- As your only database for orders or payments. It is eventually consistent and not transactional.
- For simple key lookups (use DynamoDB).
- For heavy joins and reporting (use Redshift or Athena, [109-redshift](../109-redshift/README.md)).
- For tiny datasets where a SQL `LIKE` or Postgres full text search is enough.

### Alternatives and equivalents

| Cloud | Search / log analytics |
|---|---|
| AWS | OpenSearch Service, CloudWatch Logs Insights |
| GCP | Elastic Cloud on GCP, Cloud Logging, Vertex AI Search |
| Azure | Azure AI Search, Azure Data Explorer, Elastic on Azure |

### Anti-patterns

- One index per user or per tiny customer (shard explosion).
- Single-node "production".
- Public domain with an open access policy.
- Letting disk hit the flood-stage watermark because no alarm exists.
- Dynamic mapping on untrusted JSON, which creates thousands of fields (mapping explosion).
- Using deep pagination with `from` + `size`. Use `search_after` instead.

## 🌍 Real-world example

**Story:** A delivery startup ships 40 GB of application logs per day and wants 30 days searchable, plus a product search for its 500,000 menu items.

```mermaid
flowchart LR
    ECS[ECS services] -->|logs| FH[Firehose]
    FH --> OS[(OpenSearch: 3 AZ, 3 managers, 3 data nodes)]
    OS --> UW[UltraWarm after 7 days]
    DDB[(DynamoDB menu items)] -->|zero-ETL| OS
    App[Mobile app search API] --> OS
```

Reasoning with numbers:

- 40 GB/day x 30 days = 1.2 TB raw. With 1 replica and overhead (x1.3) that is about 3.1 TB. Instead of keeping it all on fast nodes, the team keeps 7 days hot (about 0.73 TB with replicas) and the rest on UltraWarm.
- Daily indexes with 2 primary shards each (about 20 GB per shard) keep shard sizes healthy.
- Menu search uses a separate small index (about 2 GB). DynamoDB remains the source of truth.
- Result: roughly a 50 to 60 percent saving versus keeping all 30 days on data nodes (verify with the pricing calculator).
- Failure drill: one AZ is lost. Replicas in the other two AZs promote. The cluster is yellow for a while, then green after rebalance. Search keeps working.

## 🧹 Clean up

Delete the domain so billing stops (EBS and instance hours both stop):

```bash
aws opensearch delete-domain --domain-name my-search-demo --region us-east-1
```

Also remove any manual snapshots in your S3 bucket and any Serverless collections you created. In the Console check the **Domains** list is empty.

## ⚠️ Common mistakes

1. Leaving a test domain running over a weekend.
2. Choosing a single node and expecting HA.
3. Too many small shards.
4. Open access policy on a public endpoint.
5. Not setting alarms for free storage, so writes block.
6. Treating OpenSearch as the primary database with no way to rebuild.
7. Ignoring engine version end of support dates.
8. Forgetting that a `text` field is not good for exact filters; use `keyword`.

## ✅ Check yourself

**Beginner**

1. What is the difference between a domain, an index and a shard?
2. Why is a new document not searchable instantly?
3. What is an inverted index?

**Architect**

4. Your logs domain keeps going red during a nightly batch. List three things you would check.
5. How would you design multi-tenant search for 5,000 small customers?

<details>
<summary>Answers</summary>

1. A domain is the whole cluster. An index is a named set of documents. A shard is a slice of an index stored on a node.
2. Documents become searchable after a refresh, by default every second.
3. A lookup from each word to the documents that contain it.
4. Disk and the flood-stage watermark, heap pressure (`JVMMemoryPressure`) and rejected writes, whether replicas exist and whether a node restarted. Also check shard count and bulk size.
5. Use a shared index (or a few) with a tenant id filter and routing, use document-level security if needed, and avoid one index per tenant to prevent shard explosion. Use separate indexes only for large tenants.
</details>

## 🎤 Interview questions

<details>
<summary>1. When would you pick OpenSearch Serverless over a provisioned domain?</summary>
Unpredictable or spiky load, small teams, and no desire to size nodes. Provisioned wins for large steady workloads where Reserved Instances and tuning cut cost.
</details>

<details>
<summary>2. How do you keep log storage cost down?</summary>
Daily or rolled-over indexes, ISM policies to move to UltraWarm and cold, delete after the retention period, Graviton nodes, fewer replicas for low-value data.
</details>

<details>
<summary>3. A domain is yellow. Is that an emergency?</summary>
Not usually. All primaries are available but some replicas are not allocated. It reduces fault tolerance, so find out why (node loss, not enough nodes for replica count) before it turns red.
</details>

<details>
<summary>4. How does OpenSearch differ from DynamoDB for search?</summary>
DynamoDB is a key-value and document store with predictable single-digit-millisecond key lookups. OpenSearch provides full text relevance, aggregations and vector search but is eventually consistent. Often used together.
</details>

<details>
<summary>5. How do you secure a domain?</summary>
VPC placement, security groups, IAM and SigV4, fine-grained access control, TLS, KMS encryption, a tight resource policy and audit logs.
</details>

## 📚 Official docs

- [What is Amazon OpenSearch Service?](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)
- [Amazon OpenSearch Service pricing](https://aws.amazon.com/opensearch-service/pricing/)
- [OpenSearch project documentation](https://opensearch.org/docs/)

## 🔗 Related topics

- Previous: [113-quicksight](../113-quicksight/README.md)
- Next: [115-data-platform-architectures](../115-data-platform-architectures/README.md)
- Related: [089-cloudwatch-logs-and-insights](../../10-observability/089-cloudwatch-logs-and-insights/README.md), [111-kinesis-firehose-and-msk](../111-kinesis-firehose-and-msk/README.md), [123-rag-with-bedrock-knowledge-bases](../../15-ai-and-machine-learning/123-rag-with-bedrock-knowledge-bases/README.md), [055-dynamodb](../../05-storage-and-databases/055-dynamodb/README.md)
