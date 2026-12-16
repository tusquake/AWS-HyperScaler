# 056. ElastiCache and MemoryDB

> ElastiCache is a managed in-memory cache (Valkey, Redis OSS, Memcached) that makes reads microsecond-fast. MemoryDB is a Valkey/Redis-compatible in-memory database that is durable, so it can be your primary store.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~70 min | **Cost to practice:** Under $1 for a serverless cache or a micro node for an hour or two (there is a billable minimum and hourly node charge; delete at the end; check the pricing page)

---

## 🧠 In plain English (real-world analogy)

A **restaurant kitchen** has a big walk-in storeroom (the database) far from the stove, and a small **prep counter** next to the chef (the cache).

- The chef needs salt constantly. Walking to the storeroom each time is slow. So the cook keeps a bowl of salt at the counter.
- The counter is small. Only the most-used items fit. When it fills, the least-used items go back.
- The counter is not the official stock. If the kitchen is cleaned, the counter is empty, and the cook refills it from the storeroom.

**MemoryDB** is like a counter that also writes every change in a **fireproof ledger** as it happens, so even if the counter is wiped, nothing is lost.

| Kitchen | Term |
|---|---|
| Storeroom | Primary database (RDS, DynamoDB, S3) |
| Prep counter | **Cache** (ElastiCache) |
| Finding salt on the counter | **Cache hit** |
| Walking to the storeroom | **Cache miss** |
| "Throw out the least-used items first" | **LRU eviction** |
| Salt that goes stale after 1 hour and is thrown out | **TTL** (time to live) |
| Fireproof ledger | MemoryDB's **multi-AZ transaction log** |

> 💡 **Where the analogy breaks:** a kitchen counter holds ingredients, but a cache stores any data structure, such as lists, sets, sorted leaderboards, counters and geospatial points, and can serve millions of requests per second.

---

## 🤔 Why does this exist?

- **Databases are slow compared to memory.** A disk-based query takes milliseconds. RAM takes microseconds (millionths of a second).
- **Reading the same data again and again wastes database capacity** and money. A cache absorbs repeated reads.
- **Some data is temporary:** sessions, rate limits, shopping carts in progress, leaderboards, job queues.
- **Some apps need database-grade durability with memory speed:** that is MemoryDB.
- **Running Redis/Memcached yourself** means patching, failover, scaling and backups. ElastiCache automates them.

---

## ⚡ In one minute

- **ElastiCache** = managed in-memory **cache**, with engines **Valkey** (open source, AWS's recommended default), **Redis OSS** (older versions) and **Memcached**.
- Two formats: **Serverless** (just a name, automatic scaling) and **node-based** (you choose node type, count, shards and replicas).
- **MemoryDB** = Valkey/Redis-compatible, **durable primary database** with a Multi-AZ transaction log. Microsecond reads, single-digit millisecond writes.
- Most common use: **cache-aside** in front of RDS, Aurora or DynamoDB, with a **TTL**.
- Other uses: sessions, counters, rate limiting, leaderboards (sorted sets), pub/sub, queues, geospatial, vector search.
- Cache data must be **rebuildable**. ElastiCache can lose data (node loss, restart). MemoryDB cannot.
- It lives **inside your VPC**, reached by private IP; always use **TLS** and **access control**.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Cache** | A fast, temporary copy of data kept close to the app |
| **Hit / miss** | Found in cache / not found |
| **Hit rate** | Hits divided by total lookups. High is good |
| **TTL** (time to live) | How long a key lives before it expires |
| **Eviction** | Removing keys when memory is full (policy such as LRU or LFU) |
| **Valkey** | Open-source fork of Redis, supported by AWS, drop-in compatible for most clients |
| **Redis OSS** | The open-source Redis versions supported on AWS up to version 7.x |
| **Memcached** | A simple, multi-threaded key-value cache with no persistence or replication |
| **Node** | One cache server |
| **Shard (node group)** | A slice of the data, with one primary and optional replicas |
| **Replica** | A copy of a shard's data on another node, for failover and read scaling |
| **Cluster mode** | Data spread over multiple shards (horizontal scale). Clients must support it |
| **Replication group** | A primary plus replicas (ElastiCache term for the set) |
| **ECPU** (ElastiCache Processing Unit) | Serverless unit of compute consumed by requests |
| **Cache-aside / lazy loading** | App checks cache first, on miss reads DB and fills cache |
| **Write-through** | App writes DB and cache together |
| **Cache stampede** | Many requests miss at once and hammer the database |
| **Global Datastore** | Cross-Region replication for Valkey/Redis |
| **Data tiering** | Keep hot data in RAM, colder data on local SSD (certain node types) |
| **ACL / RBAC** | Access control lists and users for authentication |

---

## 🟢 Level 1 - Beginner: the basics

### How a cache works under the hood

1. **Data lives in RAM.** The engine keeps a hash table (key to value) in memory. A lookup is a hash plus a memory read, with no disk wait. That is why responses take microseconds.
2. **Single-threaded command execution** (for Valkey/Redis core commands) means each command runs fully before the next, so commands like `INCR` are **atomic** with no locks. Newer versions add I/O threads for network handling, and Memcached is multi-threaded.
3. **Memory is finite.** When it fills, the **eviction policy** decides what to remove. `allkeys-lru` removes the least recently used keys, a common choice for caches. `noeviction` returns errors instead (good for MemoryDB-style stores).
4. **Replication:** writes go to the primary, which streams changes **asynchronously** to replicas. If the primary dies, a replica is **promoted**. A tiny bit of recent data can be lost (because replication is asynchronous).
5. **Cluster mode:** keys are hashed into **16,384 slots** spread across shards. The client library learns which shard owns which slot and sends commands straight there.

**MemoryDB's difference:** every write is first appended to a **Multi-AZ distributed transaction log** (synchronously replicated across AZs) before it is acknowledged. Replicas and restarts rebuild from this log. So committed data survives node and AZ failures. Reads still come from memory. The cost is write latency in the single-digit milliseconds instead of microseconds.

```mermaid
flowchart LR
    APP["App"] -->|"1. GET user:42"| C["ElastiCache"]
    C -->|"hit: return in microseconds"| APP
    APP -->|"2. on miss: SELECT"| DB[("Database")]
    DB --> APP
    APP -->|"3. SET user:42 with TTL"| C
```

### ElastiCache vs MemoryDB

| | ElastiCache | MemoryDB |
|---|---|---|
| Purpose | Cache (and some ephemeral data) | Primary database |
| Durability | No (in-memory with replicas; optional snapshots) | Yes (Multi-AZ transaction log) |
| Read latency | Microsecond | Microsecond |
| Write latency | Sub-millisecond | Single-digit milliseconds |
| Engines | Valkey, Redis OSS, Memcached | Valkey, Redis OSS compatible |
| Serverless | Yes | Check current availability |
| Cost | Lower | Higher (durability, writes) |

### The three engines

| Engine | Pick when |
|---|---|
| **Valkey** | New projects. Rich data structures, replication, cluster mode, lower price than Redis OSS on AWS (check the pricing page). Default choice |
| **Redis OSS** | Existing apps pinned to an older Redis version. AWS supports Redis OSS up to 7.x |
| **Memcached** | Very simple caching, multi-threaded, easy horizontal scaling, no persistence, no replication |

### Common data structures (Valkey/Redis)

| Type | Use |
|---|---|
| String | Cache a value, counters (`INCR`) |
| Hash | A user object with fields |
| List | Queues, recent items |
| Set | Unique tags, followers |
| Sorted set | Leaderboards, rate limit windows |
| Geo | Nearby drivers or stores |
| Stream | Event log |
| Pub/Sub | Live notifications |
| Vector (newer versions) | Similarity search for AI apps |

### First hands-on: a serverless cache and a few commands

**Cost:** ElastiCache Serverless bills for data stored (with a small minimum) and ECPUs used. A short lab costs cents. Delete after. Region **us-east-1**.

**Why serverless for the lab?** No node sizing. You give it a name.

**Console steps**

1. Open **Console, ElastiCache, Valkey caches, Create cache** (menu wording may vary).
2. Deployment: **Serverless**. Name `demo-cache`. Engine **Valkey**.
3. Network: default VPC, at least two subnets, and a security group that allows TCP **6379** from your EC2 client's security group.
4. Create. Wait a couple of minutes until **Available**.

✅ You should see the cache with an **endpoint** like `demo-cache-abc123.serverless.use1.cache.amazonaws.com:6379`.

**CLI equivalent**

```bash
aws elasticache create-serverless-cache \
    --serverless-cache-name demo-cache \
    --engine valkey \
    --security-group-ids sg-0cachecachecachecc \
    --subnet-ids subnet-0aaa1111bbbb2222c subnet-0ddd3333eeee4444f \
    --region us-east-1

aws elasticache describe-serverless-caches --serverless-cache-name demo-cache \
    --query "ServerlessCaches[0].[Status,Endpoint.Address]" --output text
```

**Connect** from an EC2 instance in the same VPC (the cache has no public address). Serverless caches require **TLS**:

```bash
valkey-cli -h demo-cache-abc123.serverless.use1.cache.amazonaws.com -p 6379 --tls
# (redis-cli works too: redis-cli -h <endpoint> -p 6379 --tls)
```

```text
> SET greeting "hello cache" EX 60
OK
> GET greeting
"hello cache"
> TTL greeting
(integer) 57
> INCR page:views
(integer) 1
> ZADD leaderboard 100 alice 250 bob
(integer) 2
> ZREVRANGE leaderboard 0 1 WITHSCORES
1) "bob"
2) "250"
3) "alice"
4) "100"
```

✅ You should see `OK`, your value, a counting-down TTL, and the leaderboard sorted by score.

**What just happened?**

1. You stored a string with a 60-second expiry. After 60 seconds `GET greeting` returns `(nil)`, because the cache removed it.
2. `INCR` was atomic: two clients incrementing at once never lose a count.
3. A sorted set kept a ranking automatically. This is far faster than `ORDER BY` on a big table.

> 🔎 **Common first errors**
> - Connection hangs or times out: security group does not allow your client on 6379, or you are outside the VPC (ElastiCache is private only unless you chose the new public-endpoint feature for serverless).
> - `Could not connect ... SSL`: you forgot `--tls`, or you are using `--tls` against a cache without in-transit encryption.
> - `NOAUTH Authentication required`: a user or auth token is required; add `--user`/`--pass`.
> - `MOVED 1234 10.0.1.5:6379`: your client does not support cluster mode. Use `-c` in the CLI, or a cluster-aware library.

---

## 🟡 Level 2 - Practitioner: using it for real

### Caching patterns

| Pattern | How | Pros | Cons |
|---|---|---|---|
| **Cache-aside (lazy)** | Read cache; on miss read DB and set cache | Simple; only caches what is used; survives cache loss | First request is slow; data can be stale |
| **Write-through** | Write DB and cache together | Cache always fresh | Writes slower; may cache never-read data |
| **Write-behind** | Write cache, flush to DB later | Fast writes | Risk of data loss; avoid unless you understand it |
| **Read-through** | Cache layer fetches from DB itself | Clean app code | Needs a library or proxy |
| **TTL only** | Expire items after N seconds | Bounds staleness | Not exact |

Cache-aside example in Python-like pseudocode:

```python
def get_user(user_id):
    key = f"user:{user_id}"
    cached = cache.get(key)
    if cached:
        return json.loads(cached)          # hit
    row = db.query("SELECT * FROM users WHERE id=%s", user_id)  # miss
    cache.set(key, json.dumps(row), ex=300)   # 5-minute TTL
    return row

def update_user(user_id, data):
    db.update(user_id, data)
    cache.delete(f"user:{user_id}")        # invalidate, do not update in place
```

Famous quote: "There are only two hard things in computer science: cache invalidation and naming things." Prefer **short TTLs plus delete-on-write** over complex invalidation.

### Scenario 1: stop a stampede

A hot product page key expires; 5,000 requests miss at once and all query the database. Fixes:

1. **Jitter the TTL** (300 plus a random 0-60 seconds) so keys do not expire together.
2. **Lock on miss:** use `SET lock:key 1 NX EX 10`. Only the winner rebuilds; others wait briefly or serve stale data.
3. **Refresh early** or in the background for the hottest keys.

### Scenario 2: sessions for a web fleet

Instead of sticky sessions on one server, store the session in Valkey as a hash with a 30-minute TTL sliding window (`EXPIRE` on every request). Any server in the Auto Scaling group can serve any user. See [041 Auto Scaling groups](../../04-compute/041-auto-scaling-groups/README.md). Use replicas and Multi-AZ so a node failure only logs a few users out. For no-logout guarantees use MemoryDB.

### Scenario 3: rate limiting an API

```text
INCR rate:user42:2026-12-16T10:05
EXPIRE rate:user42:2026-12-16T10:05 60
```

If the count goes above 100, reject. Atomic `INCR` makes this safe under concurrency.

### Scenario 4: a node-based Multi-AZ replication group

```bash
aws elasticache create-replication-group \
    --replication-group-id prod-cache \
    --replication-group-description "Prod cache" \
    --engine valkey \
    --cache-node-type cache.r7g.large \
    --num-node-groups 2 \
    --replicas-per-node-group 1 \
    --automatic-failover-enabled \
    --multi-az-enabled \
    --transit-encryption-enabled \
    --at-rest-encryption-enabled \
    --cache-subnet-group-name prod-cache-subnets \
    --security-group-ids sg-0cachecachecachecc
```

This is cluster mode with 2 shards, each with a primary and one replica in a different AZ. You must have created the subnet group first (`aws elasticache create-cache-subnet-group`). Clients connect to the **configuration endpoint**. If a primary fails, a replica is promoted, typically within tens of seconds.

### Scenario 5: MemoryDB as the system of record

A gaming session service needs a durable store with microsecond reads: cluster `session-store`. You create a subnet group, an **ACL** (user list), then the cluster:

```bash
aws memorydb create-cluster \
    --cluster-name session-store \
    --node-type db.r7g.large \
    --acl-name my-acl \
    --subnet-group-name my-memorydb-subnets \
    --num-shards 2 --num-replicas-per-shard 1 \
    --tls-enabled
```

(Run `aws memorydb create-cluster help` for current options; a user and ACL must exist first.) Data is retained across node failure because of the transaction log. You pay more than ElastiCache, but you skip the "cache plus database" double write and consistency problems.

### Scaling and capacity

| Need | Action |
|---|---|
| More memory | Bigger node type (vertical), or add shards (horizontal, cluster mode) |
| More read throughput | Add replicas; use `READONLY` or replica reads on the client |
| More write throughput | Add shards (only primaries take writes) |
| Unknown load | Use **Serverless** |
| Big dataset, mostly cold | **Data tiering** (r6gd) keeps hot keys in RAM and the rest on SSD |

Resharding online is supported for cluster mode (slots move between shards while serving traffic), with some performance impact.

### Memory management

| Setting | Meaning |
|---|---|
| `maxmemory-policy` | What to do when full: `allkeys-lru` (common for cache), `volatile-lru` (only keys with TTL), `noeviction`, `allkeys-lfu` |
| `reserved-memory-percent` | Memory kept free for overhead, snapshots and replication buffers. Leave 25% or more headroom on write-heavy nodes |
| TTL on everything | Prevents memory leaks from forgotten keys |

Backups of ElastiCache for Valkey/Redis (snapshots) fork the process and need spare memory. On a node at 95% memory a snapshot can fail or cause swapping.

### Integrations

| With | What for |
|---|---|
| **RDS / Aurora / DynamoDB** | Cache their hot reads: [053](../053-rds/README.md), [054](../054-aurora/README.md), [055](../055-dynamodb/README.md) (DynamoDB also has DAX, a purpose-built cache) |
| **Lambda** | Fast shared state (needs VPC access and connection reuse) |
| **ECS / EKS** | Shared cache for microservices |
| **CloudWatch** | Metrics, alarms. Slow log to CloudWatch Logs |
| **Secrets Manager, IAM** | IAM authentication for Valkey/Redis; store credentials |
| **KMS** | Encryption at rest |
| **EventBridge / SNS** | Cache events (failover, snapshot) |
| **Bedrock / vector** | Semantic caching and vector search on supported versions |

### Pricing model basics

| Option | What you pay for |
|---|---|
| **ElastiCache Serverless** | Data stored (GB-hours, with a small minimum) plus ECPUs consumed, plus data transfer. Valkey is priced lower than Redis OSS and has a lower minimum |
| **ElastiCache node-based** | Node-hours by node type (every node, including replicas), backup storage beyond the free allowance, data transfer. Reserved nodes give discounts |
| **MemoryDB** | Node-hours, data written to the transaction log, snapshot storage |
| **Free tier** | The newer Free Tier may include some ElastiCache usage for micro nodes; check [aws.amazon.com/free](https://aws.amazon.com/free/) and the ElastiCache pricing page. Older accounts had 750 hours of `cache.t2.micro`/`t3.micro` |

Cost intuition: memory is expensive per GB compared with disk. Cache only what is hot. Check [aws.amazon.com/elasticache/pricing](https://aws.amazon.com/elasticache/pricing/).

### Monitoring: key CloudWatch metrics

| Metric | Healthy sign |
|---|---|
| `CacheHitRate` (or `CacheHits`/`CacheMisses`) | Above 80-90% for a typical cache |
| `EngineCPUUtilization` | Under 65-70% (the engine thread is the bottleneck, not total CPU) |
| `DatabaseMemoryUsagePercentage` | Under about 75-80% |
| `Evictions` | Near zero unless you intend eviction. Rising means undersized |
| `CurrConnections`, `NewConnections` | Stable; spikes mean connection leaks |
| `ReplicationLag` | Small and steady |
| `SwapUsage` | Should be near zero |
| `NetworkBandwidthOutAllowanceExceeded` | Zero. Otherwise node network is throttled |
| Serverless: `ElastiCacheProcessingUnits`, `BytesUsedForCache` | Track cost drivers |

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Timeouts connecting | Security group, subnet, wrong endpoint, TLS mismatch | Check SG on 6379, test with `nc -vz`, match TLS setting |
| High latency spikes | Big keys (`KEYS *`, huge hashes), CPU pegged, `SMEMBERS` on large sets | Use `SCAN`, split big keys, check slow log |
| Evictions rising | Undersized memory | More memory/shards, shorter TTLs |
| Low hit rate | Poor key choice, TTL too short, caching rarely repeated data | Cache only hot, repeated reads |
| Data disappears | TTL, eviction, node replacement (ElastiCache is a cache) | Rebuild from source; use MemoryDB if you need durability |
| Failover causes errors | Clients not retrying or not cluster-aware | Retry with backoff, use cluster client |
| Memory 100% with `noeviction` | Writes rejected with OOM | Change policy or add capacity |
| `CROSSSLOT Keys in request don't hash to the same slot` | Multi-key command across shards | Use hash tags `{user42}` to colocate keys |

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

1. **Cache-aside in front of the system of record**, short TTL with jitter, delete on write.
2. **Read replicas for read scaling**, shards for write scale.
3. **Two-tier cache:** local in-process cache (tens of milliseconds TTL, handles the hottest keys) plus ElastiCache (shared).
4. **Session and token store** in MemoryDB when losing sessions is unacceptable.
5. **Leaderboards, counters and rate limiters** with sorted sets and atomic operations.
6. **Queue and stream:** Streams or lists for light workloads. For serious messaging use SQS, SNS, Kinesis or MSK.
7. **Global cache** with Global Datastore (Valkey/Redis): a primary Region and read-only secondary Regions with low replication lag, and manual failover on regional loss.
8. **Semantic cache for LLM apps:** store embeddings and responses to avoid repeated model calls (vector search support depends on engine version).
9. **Invalidate by event:** DynamoDB Streams or DB change events trigger deletes.

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **ElastiCache Serverless** | No sizing, scales automatically, simple | Higher unit price at steady heavy load, limits on tuning | New, spiky, small teams |
| **ElastiCache node-based** | Full control, reserved pricing, parameter tuning | You size, patch windows, scale events | Steady, large, cost-sensitive |
| **Valkey** | Latest features, lower price | Newer name (but wire-compatible) | Default |
| **Memcached** | Multi-threaded, simple, horizontal | No persistence, no replication, no rich types | Simple object cache at scale |
| **MemoryDB** | Durable, microsecond reads | Costlier, write latency in ms | Primary data store, sessions you cannot lose |
| **DAX** | Drop-in cache for DynamoDB | DynamoDB only, eventual consistency | DynamoDB read-heavy |
| **Local cache only** | Free, fastest | Inconsistent across servers, lost on restart | Tiny lookups, short TTLs |
| **No cache, scale the DB** | Simplest | Expensive, still slower | Low traffic |

### HA, DR and SLA

- **ElastiCache node-based:** Multi-AZ with automatic failover requires at least one replica per shard in another AZ. Failover typically takes tens of seconds; the SLA applies to Multi-AZ configurations, so read the current ElastiCache SLA page for details.
- **Asynchronous replication** means a failover can lose the last few writes. Fine for a cache. Not fine for primary data.
- **MemoryDB:** transaction log is synchronously replicated across AZs, so a primary failover loses no committed data. Multi-Region options exist; check current availability in the docs.
- **Snapshots** to S3 for ElastiCache and MemoryDB, usable to restore into a new cluster or seed another Region. AWS Backup supports some of these resources: see [051](../051-aws-backup/README.md).
- **Region loss:** use Global Datastore, or rebuild the cache empty and let the database warm it. **Plan for a cold cache:** the database must survive the load that arrives when the cache is empty. Warm up gradually, rate limit, or pre-load hot keys.

### Security and IAM

- **Network isolation:** subnets in your VPC, security group only from app tiers. Never open 6379 to `0.0.0.0/0`. See [023 Security groups and NACLs](../../03-networking-vpc/023-security-groups-and-nacls/README.md).
- **In-transit encryption (TLS)** and **at-rest encryption (KMS)**. Turn both on; encryption in transit can only be set when creating the group for some node-based configurations, so decide up front.
- **Authentication:** Valkey/Redis **ACLs** (users, passwords or **IAM authentication** with short-lived tokens). Avoid the old shared AUTH token for new designs.
- **IAM** controls the control plane (who can create or delete clusters). Use least privilege and SCPs to block public or unencrypted clusters. See [014 Roles and STS](../../02-iam-and-identity/014-roles-and-sts/README.md).
- **Dangerous commands:** use ACLs to forbid `FLUSHALL`, `KEYS`, `CONFIG` for app users.
- **Sensitive data in cache:** it is still PII. Apply the same classification, short TTLs, and encryption.
- **Audit:** CloudTrail for API calls; slow log and engine logs to CloudWatch Logs.

### Networking

- Cache nodes get private IPs in your subnets; use the **endpoint DNS names** (primary, reader, configuration endpoints), never IPs.
- Cross-AZ reads cost a small per-GB fee and add latency; many clients support **AZ-affinity** reads to prefer replicas in the same AZ.
- From other VPCs, use peering or Transit Gateway ([028](../../03-networking-vpc/028-vpc-peering/README.md), [029](../../03-networking-vpc/029-transit-gateway/README.md)). Cross-Region access is slow and costly; use Global Datastore or a cache per Region.
- Serverless offers an optional public endpoint on newer Valkey versions (IAM authentication and TLS required); keep VPC-only unless you have a clear reason.
- Place cache **in the same AZ footprint** as the app to reduce latency.

### Cost levers

| Lever | Effect |
|---|---|
| Choose Valkey over Redis OSS | Lower price on AWS for equivalent capacity |
| Graviton node types (r7g, m7g, t4g) | Better price-performance |
| Reserved nodes (1 or 3 years) | Discount for steady node-based clusters |
| Serverless for variable load; node-based for steady | Match billing to the pattern |
| Right-size from `DatabaseMemoryUsagePercentage` | Avoid paying for idle RAM |
| Data tiering (r6gd) | Cheaper per GB for big, mostly cold data |
| Fewer replicas in non-prod | Dev does not need Multi-AZ |
| Compress large values; avoid huge keys | Less memory and network |
| TTL everything | Stops unbounded growth |
| Cache only what is hot (check hit rate) | A cache with 30% hit rate may not pay for itself |
| Keep traffic in-AZ and in-Region | Lower data transfer |

### Quotas and limits (verify the current docs)

- Maximum nodes per cluster and shards per cluster (hundreds of nodes, up to 500 nodes in cluster mode; check the current value).
- Maximum item (value) size in Valkey/Redis is 512 MB, but keep values small (KBs).
- Serverless caches have a maximum data size and a maximum ECPU rate per cache (check docs and request limits).
- Number of clusters, nodes and subnet groups per Region are quota-controlled. Raise via Service Quotas: see [010](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md).
- Engine version support windows: older Redis OSS versions go to end of standard support; plan upgrades (and consider moving to Valkey).

### When NOT to use ElastiCache or MemoryDB

- Rarely repeated reads (low hit rate), or tiny traffic. A cache adds cost and complexity.
- Data that cannot be rebuilt and you chose ElastiCache. Use MemoryDB, or a real database.
- Large analytical queries: Redshift or Athena.
- Complex relational queries: SQL database.
- Large blobs: S3.
- A durable queue: SQS or Kinesis.
- If the database is simply under-indexed. Fix the query first, then cache.

### Alternatives and other clouds

| | AWS | Google Cloud | Azure |
|---|---|---|---|
| Managed Redis/Valkey cache | ElastiCache | Memorystore for Redis/Valkey | Azure Cache for Redis |
| Durable in-memory primary | MemoryDB | Memorystore (persistence options) | Azure Managed Redis (persistence) |
| DynamoDB-specific cache | DAX | (Firestore has built-in caching) | Cosmos DB integrated cache |
| Memcached | ElastiCache for Memcached | Memorystore for Memcached | Not offered as a first-party service |

### Anti-patterns

- Treating ElastiCache as the only copy of data.
- No TTLs, so memory fills with forgotten keys.
- Using `KEYS *` in production (blocks the engine). Use `SCAN`.
- One enormous key (a 500 MB hash).
- Opening the cache to the internet or skipping auth.
- Caching everything, including data read once.
- Letting the database handle a cold-cache stampede after failover with no protection.
- Multi-key operations across shards without hash tags.
- No retry logic for failover.
- Running Single-AZ in production because "it's just a cache" while the database cannot handle the cold-start load.

---

## 🌍 Real-world example

**An online ticketing site** sells concert tickets. When a popular show goes on sale, traffic jumps from 200 to 60,000 requests per second for 10 minutes.

**Before:** an Aurora PostgreSQL cluster handled all reads: event pages, seat maps, prices. At sale time CPU hit 100%, pages timed out, and the team scaled the database up (expensive and slow).

**After:**

- **ElastiCache for Valkey**, node-based, 3 shards with 1 replica each (`cache.r7g.large`), Multi-AZ, TLS and IAM auth.
- Event pages and seat-map snapshots use **cache-aside with a 10-second TTL plus jitter**, so the page is at most 10 seconds stale, and the hot key refresh uses a lock so only one request rebuilds it.
- **Seat holds** (a seat reserved for 5 minutes while paying) use `SET seat:evt9:A12 userId NX EX 300`. `NX` makes the hold atomic: only one buyer can take it.
- **Order records** stay in Aurora, the system of record.
- A **queue** (SQS) smooths purchase writes.

```mermaid
flowchart LR
    U["Buyers 60k rps"] --> ALB["Load balancer"] --> APP["App servers"]
    APP -->|"reads, seat holds"| C["ElastiCache Valkey<br/>3 shards, Multi-AZ"]
    APP -->|"on miss, orders"| DB[("Aurora PostgreSQL")]
    APP --> Q["SQS purchase queue"] --> DB
```

**Numbers (illustrative):** hit rate 97% on event and seat-map reads means only about 3% of 60,000 rps, around 1,800 rps, reach Aurora. The database went from needing a very large instance for 10 minutes of the month to a modest one. The cache cluster costs a fixed amount per month and lets the Aurora instance shrink, with a net saving and much better latency (event pages from 120 ms to under 15 ms).

**Reasoning:** the cache absorbs bursts of repeated reads. The seat hold needs atomic "set if not exists with expiry", which Valkey does natively. If the cache fails, holds can be lost, but the worst case is a buyer must retry, and orders remain safe in Aurora. If losing a hold were unacceptable, the team would use MemoryDB.

---

## 🧹 Clean up

```bash
# serverless cache
aws elasticache delete-serverless-cache --serverless-cache-name demo-cache

# node-based replication group
aws elasticache delete-replication-group --replication-group-id prod-cache --no-retain-primary-cluster

# subnet group (after the group is gone)
aws elasticache delete-cache-subnet-group --cache-subnet-group-name prod-cache-subnets

# MemoryDB (if created)
aws memorydb delete-cluster --cluster-name session-store --no-final-snapshot-name
aws memorydb delete-subnet-group --subnet-group-name my-memorydb-subnets
```

Check the Console to confirm status is `deleting` then gone (flags may differ by CLI version; run `help` on each command). Also terminate the test EC2 client and remove temporary security group rules. Snapshots, if you took any, are billed per GB; delete them.

---

## ⚠️ Common mistakes

1. **Treating a cache as durable storage.**
2. **No TTL**, then memory fills and evictions cause surprises.
3. **Forgetting TLS and auth**, or opening the port to the world.
4. **Using `KEYS *`** or huge keys that block the single-threaded engine.
5. **Not using Multi-AZ replicas** in production, so one node failure means a cold cache.
6. **Cluster-unaware clients** that fail with `MOVED` errors.
7. **Everything expires at the same time**, causing stampedes.
8. **Running at 95% memory** and breaking snapshots.
9. **Updating the cache and database in the wrong order** or non-atomically, leaving stale data. Prefer delete-on-write.
10. **Choosing a cache when the real problem is a missing database index.**

---

## ✅ Check yourself

**Beginner**

1. What is a cache hit, and why is it fast?
2. What does TTL do?
3. What is the main difference between ElastiCache and MemoryDB?

<details><summary>Answers</summary>

1. A hit means the data is already in the cache, so the app avoids the database. It is fast because data is in RAM, with no disk or heavy query processing.
2. It sets how long a key lives. After that time the cache removes it automatically.
3. ElastiCache is a cache (data can be lost). MemoryDB is a durable database with a Multi-AZ transaction log, with higher cost and write latency in the millisecond range.
</details>

**Architect**

4. Your primary fails and the cache comes back empty, and your database falls over. What do you change?
5. When do you choose Memcached over Valkey?

<details><summary>Answers</summary>

4. Design for a cold cache: Multi-AZ replicas so failover keeps data, jittered TTLs, request coalescing or locks on rebuild, rate limiting or load shedding, gradual warm-up or preloading hot keys, and a database sized for acceptable degraded load.
5. When you need only a simple multi-threaded key-value cache with easy horizontal scaling and no need for replication, persistence or rich data structures. For most new designs Valkey is the better default.
</details>

---

## 🎤 Interview questions

1. **Explain cache-aside and its risks.**
<details><summary>Answer</summary>The app checks the cache, on miss reads the database and populates the cache. Risks: stale data, stampedes on hot-key expiry, a cold cache after failures. Mitigate with TTL jitter, locks, delete-on-write and cold-cache planning.</details>

2. **ElastiCache cluster mode enabled vs disabled?**
<details><summary>Answer</summary>Disabled: one shard (one primary plus replicas), scale vertically and reads with replicas. Enabled: data hashed across up to hundreds of shards, scales writes and memory horizontally, requires cluster-aware clients, and multi-key operations must stay within one slot.</details>

3. **Why use MemoryDB instead of ElastiCache plus a database?**
<details><summary>Answer</summary>It gives durable, strongly consistent primary storage with microsecond reads, removing double-write and consistency problems, at a higher cost and with millisecond writes.</details>

4. **How do you invalidate cache entries?**
<details><summary>Answer</summary>Short TTLs, delete on write, event-driven invalidation from database streams, and versioned keys (include a version number in the key).</details>

5. **How do you secure ElastiCache?**
<details><summary>Answer</summary>Private subnets, security groups from app tiers only, TLS in transit, KMS at rest, ACL users or IAM authentication, restricted commands, least privilege IAM for the control plane.</details>

---

## 📚 Official docs

- [What is Amazon ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html)
- [What is Amazon MemoryDB](https://docs.aws.amazon.com/memorydb/latest/devguide/what-is-memorydb.html)
- [ElastiCache pricing](https://aws.amazon.com/elasticache/pricing/)
- [AWS CLI: elasticache](https://docs.aws.amazon.com/cli/latest/reference/elasticache/index.html) and [memorydb](https://docs.aws.amazon.com/cli/latest/reference/memorydb/index.html)

---

## 🔗 Related topics

- Previous: [055 DynamoDB](../055-dynamodb/README.md)
- Next: [057 Specialty databases](../057-specialty-databases/README.md)
- Related: [052 Choosing a database](../052-choosing-a-database/README.md), [053 RDS](../053-rds/README.md), [054 Aurora](../054-aurora/README.md), [041 Auto Scaling groups](../../04-compute/041-auto-scaling-groups/README.md)
