# 110. EMR

> Amazon EMR is a managed service for running big-data frameworks like Apache Spark, Hive, Presto/Trino, Flink and Hadoop. You use it to process very large datasets in parallel, on servers, Kubernetes, or serverless.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** roughly $1-$3 for a small cluster or EMR Serverless job run for under an hour (terminate it at the end; check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Imagine you must **count every word in 10,000 books**. One person would take months. A smarter plan: hire **100 temporary workers**, give each 100 books, have each write a small tally, then have a manager merge the tallies. Work finishes in a few hours. Then you send everyone home.

EMR is the **temp agency that supplies the workers, the desks and the manager**, already trained in the standard methods (Spark and friends). You describe the job. EMR sets up the team, runs it, and (if you want) disbands the team when done.

| Temp agency analogy | EMR term |
|---|---|
| The whole hired team | **EMR cluster** |
| Manager who splits and merges work | **Primary node** (formerly master) |
| Workers who also keep a share of the filing cabinet | **Core nodes** (run tasks and store HDFS data) |
| Extra workers with no cabinet | **Task nodes** (compute only, great for Spot) |
| The work method (MapReduce style) | **Spark / Hadoop** framework |
| The big warehouse where books live | **S3** (the usual data store) |
| Job order form | **Step** or **job run** |
| Agency that supplies workers only when work exists | **EMR Serverless** |

> 💡 **Where the analogy breaks:** workers (EC2 instances) can **vanish suddenly** when they are Spot capacity. Your job design must survive losing a worker.

---

## 🤔 Why does this exist?

- **Data got too big for one machine.** Distributed frameworks (Hadoop, Spark) split data and work across many machines.
- **Setting up Hadoop and Spark by hand is painful.** Versions, configs, networking, security, patches. EMR packages tested combinations.
- **Workloads are bursty.** Nightly or weekly jobs need 200 machines for 2 hours, not 24x7.
- **S3 as storage** lets you separate compute from storage, so clusters can be created and deleted freely.
- **Open-source flexibility.** If you need Spark tuning, Hive, HBase, Flink, Presto/Trino or custom libraries, you get full control which fully managed SQL services do not give.

---

## ⚡ In one minute

- **EMR = managed big-data processing** (Spark, Hive, Trino/Presto, Flink, HBase, Hudi, Iceberg, and more).
- **Three ways to run:**
  1. **EMR on EC2**: clusters of EC2 instances you configure (most control).
  2. **EMR on EKS**: run Spark jobs on an existing Kubernetes cluster.
  3. **EMR Serverless**: no cluster to manage. You submit a job and pay for vCPU, memory and storage used while it runs.
- **Data usually lives in S3** (read through EMRFS / the S3 connector). HDFS on the cluster is only temporary scratch.
- **Pricing for EMR on EC2:** the EC2 instance price **plus a per-instance EMR charge** (a fraction of the EC2 price). Using Spot for task nodes is the common big saving.
- **Transient clusters** (start, run steps, terminate) are the cost-efficient default for batch.
- Choose EMR when you need open-source engines, custom tuning, or very large scale. Choose Glue or Athena for simpler serverless needs.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Cluster** | A group of EC2 instances working together. |
| **Primary node** | Coordinates the cluster, runs resource managers and web UIs. |
| **Core node** | Runs tasks and stores HDFS data. Losing one can lose data in HDFS. |
| **Task node** | Runs tasks only. No HDFS data. Safe for Spot. |
| **HDFS** | Hadoop Distributed File System: replicates blocks across the cluster's disks. Temporary on EMR. |
| **EMRFS / S3 connector** | Lets Spark and Hadoop read and write S3 like a file system. |
| **YARN** | Hadoop's resource manager that assigns containers to jobs. |
| **Spark** | In-memory distributed processing engine. The most used EMR framework. |
| **Step** | One unit of work submitted to a cluster (for example a Spark job). |
| **Bootstrap action** | Script that runs on each node at startup to install software. |
| **Release label** | EMR version such as `emr-7.x.x`, which fixes the framework versions. |
| **Instance group / fleet** | How you define node types: one type per group, or many types per fleet (better for Spot). |
| **Managed scaling** | EMR automatically resizes the cluster to the workload. |
| **EMR Studio** | Web IDE with notebooks (Jupyter) to run on EMR. |
| **Application (Serverless)** | The runtime environment in EMR Serverless (Spark or Hive) that holds jobs. |
| **Pre-initialized capacity** | Warm workers kept ready in Serverless for faster start (costs while idle). |
| **Spot Instance** | Spare EC2 capacity at a deep discount that AWS can reclaim. |
| **Job run** | One execution of a Serverless or EMR on EKS job. |

---

## 🟢 Level 1 - Beginner: the basics

### The mental model: how distributed processing works

Take the word-count idea in Spark terms.

1. Your data (say 2 TB of logs) sits in S3 as many files.
2. Spark's **driver** (a program on the primary node or in a container) reads the job code and creates a plan.
3. The plan is split into **tasks**. Each task handles a chunk (a **partition**) of data, for example 128 MB.
4. The cluster manager (YARN on EMR on EC2; Kubernetes on EKS; AWS itself on Serverless) hands tasks to **executors** (worker processes) on the nodes.
5. Executors read their chunk from S3, compute, and write partial results. If a result must be grouped (for example "all lines for user 42"), data is **shuffled** across the network between executors. This is the slowest, most expensive step.
6. The driver collects or writes final output to S3.

Why it is designed like this: add more workers, get more parallel tasks, finish faster. The price is the **shuffle** and the need to handle **failures**: if an executor disappears, Spark re-runs its tasks from the data lineage.

```mermaid
flowchart TB
  S3in[(S3 input data)] --> E1[Executor on node 1]
  S3in --> E2[Executor on node 2]
  S3in --> E3[Executor on node 3]
  D[Spark driver<br/>plan and tasks] --- E1
  D --- E2
  D --- E3
  E1 -->|shuffle| E2
  E2 -->|shuffle| E3
  E1 --> S3out[(S3 output)]
  E2 --> S3out
  E3 --> S3out
```

### Cluster anatomy (EMR on EC2)

```text
 +----------------- EMR cluster (in your VPC subnet) ------------------+
 |  Primary node (1)   -> YARN ResourceManager, Spark driver (client)   |
 |  Core nodes  (N)    -> run tasks, store HDFS blocks                  |
 |  Task nodes  (M)    -> run tasks only (often Spot)                   |
 +----------------------------------------------------------------------+
            reads and writes  <->  S3 (the real data store)
```

Note: **S3 is the source of truth**. When the cluster is terminated, HDFS data disappears. That is why **transient clusters** that start, run and terminate are normal.

### The three deployment options

| | **EMR on EC2** | **EMR on EKS** | **EMR Serverless** |
|---|---|---|---|
| You manage | Cluster, nodes, scaling settings | Kubernetes cluster (existing) | Nothing but the job |
| Frameworks | Widest (Spark, Hive, Presto/Trino, Flink, HBase, Hadoop, etc.) | Spark (and some others) | Spark and Hive |
| Billing | EC2 + EMR charge per instance-second | Per vCPU-hour and GB-hour of job pods (EMR charge) plus EKS/EC2 | Per vCPU-hour, GB-hour, storage while job runs |
| Startup | Several minutes | Fast on warm cluster | Seconds to a minute or two |
| Best for | Large steady or custom clusters, deep tuning | Teams standardized on Kubernetes | Occasional or spiky Spark jobs with no ops |

### First hands-on: run a Spark job on EMR Serverless

**Cost to practice:** cents to about a dollar. **Region:** us-east-1. EMR Serverless bills only while a job runs.

**Console steps**

1. Open **Amazon EMR** > **EMR Serverless** > **Get started** (or **Create application**).
2. Name: `demo-app`. Type: **Spark**. Release: latest `emr-7.x`. Keep defaults (on-demand, auto start and stop ON).
3. Create an S3 bucket (for example `my-bucket-123`) and the **job runtime role** when prompted (the role your job uses to read S3 and write logs).
4. Choose **Submit job run**. Script: a sample such as the EMR-provided `wordcount.py` or your own file in S3 (see below). Add script arguments for the output path.
5. Watch the job state go **Pending > Scheduled > Running > Success**.

**A tiny script `wc.py`** (upload to `s3://my-bucket-123/scripts/wc.py`):

```python
import sys
from pyspark.sql import SparkSession

out = sys.argv[1]
spark = SparkSession.builder.appName("wc").getOrCreate()
lines = spark.sparkContext.parallelize(
    ["to be or not to be", "to see or not to see"])
counts = (lines.flatMap(lambda l: l.split())
               .map(lambda w: (w, 1))
               .reduceByKey(lambda a, b: a + b))
counts.toDF(["word", "n"]).write.mode("overwrite").csv(out)
spark.stop()
```

**CLI equivalent:**

```bash
aws emr-serverless create-application \
  --name demo-app --type SPARK --release-label emr-7.5.0

aws emr-serverless start-job-run \
  --application-id <app-id> \
  --execution-role-arn arn:aws:iam::123456789012:role/EMRServerlessJobRole \
  --job-driver '{"sparkSubmit":{"entryPoint":"s3://my-bucket-123/scripts/wc.py","entryPointArguments":["s3://my-bucket-123/out/"]}}' \
  --configuration-overrides '{"monitoringConfiguration":{"s3MonitoringConfiguration":{"logUri":"s3://my-bucket-123/logs/"}}}'
```

(The release label `emr-7.5.0` is an example. Use `aws emr-serverless help` and the console to pick a current release.)

✅ **You should see:** job state `SUCCESS` after 1-3 minutes, and CSV part files under `s3://my-bucket-123/out/` with lines like `to,4`, `be,2`, `or,2`, `not,2`, `see,2`.

**What just happened?** EMR Serverless started a driver and executors for you, ran the Spark code, wrote results to S3, and shut the workers down. You were billed for the vCPU-seconds and memory-seconds actually used.

---

## 🟡 Level 2 - Practitioner: using it for real

### EMR on EC2: how to create a cluster

**Console:** EMR > **Clusters** > **Create cluster**: choose release `emr-7.x`, applications (Spark, Hive, JupyterEnterpriseGateway, etc.), node types, VPC subnet, EC2 key pair or **no key** (use Session Manager), IAM roles, logging bucket, and **auto-termination** idle time.

**CLI:**

```bash
aws emr create-cluster \
  --name "demo-cluster" \
  --release-label emr-7.5.0 \
  --applications Name=Spark \
  --instance-type m5.xlarge \
  --instance-count 3 \
  --use-default-roles \
  --log-uri s3://my-bucket-123/emr-logs/ \
  --auto-termination-policy IdleTimeout=3600
```

`--use-default-roles` needs `aws emr create-default-roles` first. Notice the cost: 3 x `m5.xlarge` On-Demand plus EMR uplift. Terminate when finished.

Submit a Spark step:

```bash
aws emr add-steps --cluster-id j-XXXXXXXXXXXXX \
  --steps Type=Spark,Name=wc,ActionOnFailure=CONTINUE,Args=[s3://my-bucket-123/scripts/wc.py,s3://my-bucket-123/out/]
```

### Node roles and storage choices

| Node | Runs | Data | Spot OK? |
|---|---|---|---|
| Primary | Cluster services, driver in client mode | Small | **No** (cluster dies if lost, unless you use a multi-primary setup) |
| Core | Tasks plus HDFS | HDFS blocks | Risky (HDFS data loss) |
| Task | Tasks only | None | **Yes** |

Storage options:

| Store | Use |
|---|---|
| **S3** (EMRFS) | Durable input and output |
| **HDFS** on instance store/EBS | Temporary fast scratch, intermediate data |
| **EBS volumes** | Extra scratch space attached to nodes |
| **Glue Data Catalog** | Use as the Hive metastore so tables are shared with Athena |

### Instance fleets and Spot

- **Instance groups**: one instance type per group. Simple.
- **Instance fleets**: list up to 30 instance types (with weights) per fleet and several subnets/AZs, so EMR finds Spot capacity. Use **allocation strategy** `price-capacity-optimized` for Spot.
- **Best practice:** **On-Demand for primary and core** (or a small core), **Spot for task nodes**. Spark recovers from lost executors by recomputing.

### Managed scaling

Turn on **EMR managed scaling** and set minimum and maximum units (instances or vCPUs), including a maximum for On-Demand. EMR watches YARN metrics and resizes. Without it, many clusters sit idle or under-sized.

### Run EMR Serverless properly

Key settings of an **application**:

| Setting | Meaning |
|---|---|
| **Maximum capacity** | Cap on total vCPU, memory and disk so a bug cannot run up the bill |
| **Pre-initialized capacity** | Warm workers for instant start, billed while idle |
| **Auto start / auto stop** | Application starts on job submit, stops after idle (default 15 minutes) |
| **Network** | Attach to your VPC to reach private databases |
| **Architecture** | x86_64 or Arm64 (Graviton, usually cheaper) |
| **Worker sizes** | For Spark: driver and executor vCPU/memory (for example 4 vCPU, 16 GB) |

Pricing model: you pay for **vCPU-hours, memory GB-hours, and ephemeral storage GB-hours** (beyond the free portion) while workers run, billed per second with a one-minute minimum. Graviton is cheaper. Check the pricing page for current rates.

### Choosing the right Spark settings (basics)

| Symptom | Typical tuning |
|---|---|
| `Container killed by YARN for exceeding memory limits` | Increase `spark.executor.memoryOverhead` or executor memory |
| Slow due to few tasks | Increase partitions (`spark.sql.shuffle.partitions`, `repartition`) |
| Skewed key (one task takes forever) | Salting keys, adaptive query execution (`spark.sql.adaptive.enabled=true`, usually default) |
| Many tiny output files | `coalesce` or `repartition` before write |
| Slow S3 writes | Use the S3-optimized committer (default on recent EMR) |

### Orchestration and integration

| Tool | Use |
|---|---|
| **Step Functions** | Native integration: create cluster, add step, wait, terminate |
| **MWAA (Airflow)** | Schedule EMR and Serverless jobs |
| **EventBridge** | Scheduled starts, react to EMR state changes |
| **Glue Data Catalog** | Shared metastore with Athena and Redshift Spectrum |
| **Lake Formation** | Table and column permissions for EMR (supported with runtime roles) |
| **EMR Studio** | Notebooks and interactive development, attach to clusters or Serverless apps |
| **S3, DynamoDB, Kinesis, MSK, RDS** | Sources and sinks |
| **CloudWatch** | Cluster metrics, alarms, and logs (to S3 or CloudWatch Logs) |

### Monitoring

- **Console:** cluster status, steps, application history (Spark History Server UI, YARN UI, Ganglia where used) and EMR Serverless job run dashboards with Spark UI.
- **CloudWatch metrics:** `YARNMemoryAvailablePercentage`, `HDFSUtilization`, `IsIdle`, `AppsRunning`, `CoreNodesRunning`. Alarm on `IsIdle` for clusters that should terminate.
- **Logs:** put logs in S3 (`--log-uri`) so you can debug after a transient cluster ends.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Cluster fails to start: `VALIDATION_ERROR` or `Subnet has no available IPs` | Wrong subnet, no capacity or no IPs | Use another subnet or AZ; use instance fleets with several types |
| Step fails with `Access Denied` for S3 | EC2 instance profile or runtime role lacks S3 permission | Update the role's policy for the bucket and KMS key |
| `ExecutorLostFailure` with Spot | Spot reclaimed | Use more types, keep primary/core On-Demand, enable decommissioning, checkpoint |
| Cluster keeps running and billing | No auto-termination | Set `IdleTimeout` or terminate after steps |
| Serverless job stuck in `PENDING` | Account or application max capacity reached, or subnet exhausted | Raise limits, check max capacity |
| OutOfMemory | Executors too small or skew | Larger workers, repartition, tune |
| Slow startup on EC2 | Bootstrap actions and instance provisioning | Use custom AMI for heavy installs, or choose Serverless |
| Hive/Spark cannot see Glue tables | Metastore not set to Glue | Enable "Use for Spark/Hive table metadata" |

---

## 🔴 Level 3 - Architect: designing with it

### Choose the right engine

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **EMR Serverless** | No ops, per-job billing, fast start | Fewer frameworks, less node-level control | Spiky or scheduled Spark/Hive jobs, small teams |
| **EMR on EC2 transient** | Full control, Spot fleets, cost-efficient at scale | Startup minutes, you tune | Large nightly batch, specialized libs |
| **EMR on EC2 long-running** | Always warm, notebooks and interactive Trino, HBase | Pay 24x7 | Interactive Presto/Trino clusters, HBase |
| **EMR on EKS** | Reuse Kubernetes, share capacity with other workloads | You operate EKS | Platform teams standardized on K8s |
| **AWS Glue (Spark)** | Simple, serverless, integrates with Catalog | Less tuning, fewer frameworks | Straightforward ETL |
| **Athena** | SQL only, no infra | Not for heavy custom code | Ad-hoc SQL |
| **Redshift** | Warehouse serving | Not for arbitrary Spark code | BI serving layer |
| **SageMaker Processing / Studio** | ML-focused data prep | Cost, narrower | ML teams |

Rule of thumb: start with **Glue or EMR Serverless**. Move to **EMR on EC2** when you need unusual frameworks, extreme scale, custom AMIs, or the lowest unit cost with heavy Spot.

### Reference architecture

```mermaid
flowchart LR
  SRC[Sources<br/>Kinesis MSK RDS files] --> RAW[(S3 raw)]
  SF[Step Functions or Airflow] -->|start job| EMR[EMR Serverless or<br/>transient EMR on EC2]
  RAW --> EMR
  EMR --> CUR[(S3 curated<br/>Parquet or Iceberg)]
  CAT[(Glue Data Catalog<br/>plus Lake Formation)] --- EMR
  CUR --> ATH[Athena]
  CUR --> RS[Redshift]
  EMR --> LOG[(S3 logs and CloudWatch)]
```

### Cost design

1. **Transient clusters**: create, run, terminate. Never leave idle.
2. **Spot for task nodes** (up to about 90% off EC2 price); diversify instance types and AZs with fleets; consider **Spot with On-Demand fallback** only on the capacity that must finish.
3. **Graviton** (`m6g`, `m7g`, `r7g`) for typically better price-performance. EMR supports it for current releases.
4. **Right-size memory**: Spark is memory-hungry. Memory-optimized (`r`) families for shuffle-heavy jobs; compute-optimized for CPU-bound.
5. **Managed scaling** and **auto-termination**.
6. **Savings Plans or reservations** for the steady On-Demand baseline of long-running clusters (see the Savings Plans topic).
7. **Efficient file formats**: Parquet or ORC with compression and partitioning reduce read time and cost.
8. **S3 request optimization**: avoid millions of tiny files.
9. Always set **maximum capacity** on Serverless applications.
10. **EMR charge** is a surcharge per instance-hour, so very large clusters of small instances can cost more in uplift than fewer large ones. Compare.

### Resilience, HA and DR

- **Design jobs to be restartable and idempotent**: write to a temp path and commit atomically (the EMR S3-optimized committer, Iceberg/Hudi/Delta table formats).
- **Multi-primary** (three primary nodes) for long-running clusters in one AZ protects against a primary failure. For batch, simply rerun.
- **Spot interruption:** EMR supports graceful **decommissioning** and Spark's shuffle recovery. Keep critical stages on On-Demand.
- **AZ failure:** with instance fleets across subnets, new clusters start in another AZ. Long-running clusters are single-AZ (a cluster lives in one subnet/AZ), so recreate it elsewhere. Since data is in S3 and metadata in Glue, rebuilding is quick.
- **Region failure:** replicate S3 with Cross-Region Replication and keep the code and cluster definitions in IaC.
- **SLA:** check the EMR SLA page. Your real availability is determined by job restart design.

### Security and IAM

| Layer | Controls |
|---|---|
| **IAM roles** | **Service role** (EMR to create EC2), **instance profile** (what nodes can access), **runtime roles** (per-job least privilege, for Serverless, EKS and EC2 steps) |
| **Network** | Private subnets, security groups, VPC endpoints for S3 and Glue, no public IPs. EMR **block public access** setting for security groups is on by default for port exposure. |
| **Encryption** | At rest: S3 (SSE-KMS), EBS, local disks, HDFS. In transit: TLS between nodes. Use **security configurations** in EMR to define these once. |
| **Authentication** | Kerberos for multi-tenant clusters, **IAM Identity Center** / trusted identity propagation for EMR Studio and Lake Formation |
| **Authorization** | **Lake Formation** or Apache Ranger for table/column permissions |
| **Access to nodes** | **Session Manager** instead of SSH keys and open port 22 |
| **Audit** | CloudTrail for API calls, S3 access logs, cluster logs |
| **Images** | Use custom AMIs patched via your pipeline; EMR releases are updated, and you should move to current releases for fixes |

### Quotas and limits to know (verify)

| Item | Note |
|---|---|
| EC2 vCPU quotas | EMR on EC2 launches EC2. Your vCPU limit for Spot and On-Demand caps cluster size |
| EMR Serverless | Maximum concurrent vCPUs per account per Region (default quota, adjustable) and per-application maximum capacity |
| Instance fleets | Up to 30 instance types per fleet |
| Steps | Limit on pending and active steps per cluster (for example 256 pending) |
| Cluster lifetime | Long-running supported; auto-termination optional |
| Subnets/IPs | Large clusters need enough free IP addresses in the subnet |

### When NOT to use EMR

- Plain SQL on S3 with light concurrency: **Athena**.
- Simple ETL with no tuning needs: **Glue**.
- Interactive BI serving: **Redshift**.
- Tiny data (under a few GB): Lambda, a container, or just a database.
- Real-time millisecond streaming per event: consider Lambda, Managed Service for Apache Flink, or Kinesis consumers (EMR can run Flink/Spark streaming, but it is heavier).
- Teams without Spark skills and no time to learn tuning.

### Cross-cloud equivalents

| Need | AWS | Google Cloud | Azure |
|---|---|---|---|
| Managed Hadoop/Spark | EMR | Dataproc | HDInsight, Azure Databricks, Synapse Spark |
| Serverless Spark | EMR Serverless / Glue | Dataproc Serverless | Synapse/Fabric Spark |
| Serverless ETL | Glue | Dataflow | Data Factory |
| Third-party | Databricks on AWS | Databricks on GCP | Databricks on Azure |

### Anti-patterns

- Long-running clusters used a few hours per day.
- Storing important data only in HDFS.
- Running the primary or core nodes on Spot.
- One instance type, one AZ for Spot (capacity errors).
- Leaving Serverless without a maximum capacity.
- Opening port 22 to the internet.
- Pinning to old release labels with known vulnerabilities forever.
- Writing millions of small files.

---

## 🌍 Real-world example

**Company:** an ad-tech firm processes 6 TB of daily impression logs into aggregated tables for billing, finishing by 6 a.m.

**Old design:** a permanent 40-node on-premises-style cluster on EC2, running 24 hours, costing about $14,000 per month and used for only about 5 hours a day.

**New design:**

1. At 1 a.m., **Step Functions** starts a **transient EMR on EC2** cluster: 1 primary and 4 core nodes On-Demand (`r6g.2xlarge`), plus up to 60 **task nodes on Spot** from an **instance fleet** (six instance types across three AZs), with managed scaling.
2. A Spark job reads Parquet from S3, aggregates, and writes **Iceberg** tables to S3 with the Glue Catalog.
3. The cluster **terminates automatically** when the step ends (about 3 hours).
4. Athena and Redshift Spectrum read the results. A Serverless application handles small ad-hoc reprocessing.

**Numbers (illustrative):** 3 hours x about 65 nodes. On-Demand part about $5 per hour for the 5 stable nodes; Spot nodes at roughly 70% discount average about $0.15 per hour each, 60 x $0.15 = $9 per hour. About $14 per hour for 3 hours, or around $42 per night, about $1,300 per month. A drop from $14,000 to about $1,300 for compute, with the same output.

```mermaid
flowchart LR
  EB[EventBridge 1 a.m.] --> SF[Step Functions]
  SF --> C[Transient EMR cluster<br/>On-Demand core + Spot tasks]
  S3a[(S3 raw Parquet)] --> C
  C --> S3b[(S3 Iceberg tables)]
  C -->|auto terminate| X[Cluster gone]
  S3b --> A[Athena and Redshift]
```

Reasoning: pay for compute only during the job, put the interruptible work on Spot, keep durable data in S3.

---

## 🧹 Clean up

```bash
# EMR on EC2
aws emr list-clusters --active
aws emr terminate-clusters --cluster-ids j-XXXXXXXXXXXXX

# EMR Serverless: stop then delete the application
aws emr-serverless stop-application --application-id <app-id>
aws emr-serverless delete-application --application-id <app-id>

# S3 data, logs and scripts you created
aws s3 rm s3://my-bucket-123 --recursive
aws s3 rb s3://my-bucket-123
```

Also delete the IAM roles you made for the lab and any EMR Studio workspaces. Terminated clusters may leave EBS volumes only if you set non-default options, so check EC2 > Volumes.

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Forgetting to terminate clusters | Pay 24x7 | Auto-termination, transient design |
| Using HDFS as the system of record | Data lost at terminate | S3 as storage |
| Spot for primary or core | Cluster or data loss | Spot for tasks only |
| No maximum capacity on Serverless | Runaway bill | Set max vCPU/memory |
| Many tiny files | Slow, heavy S3 overhead | Compact, Parquet |
| Open SSH to the world | Security risk | Session Manager, private subnets |
| Single instance type for Spot | Capacity errors | Instance fleets, many types |
| Default Spark settings for everything | Spills, OOM | Tune memory and partitions |
| Old release labels | Missing fixes | Move to current releases |

---

## ✅ Check yourself

**Beginner**

1. Where should your durable data live when using EMR?
2. What is the difference between core and task nodes?
3. Which EMR option requires no cluster management?

**Architect**

4. A nightly 3-hour Spark job runs on a permanent cluster. How do you cut cost and risk?
5. Spot reclaims many nodes mid-job. What design choices limit the impact?

<details>
<summary>Answers</summary>

1. In S3 (HDFS on the cluster is temporary).
2. Core nodes run tasks and store HDFS blocks. Task nodes only run tasks, so they are safe for Spot.
3. EMR Serverless.
4. Use a transient cluster started by Step Functions or Airflow with auto-termination, On-Demand primary and core, Spot task nodes from a diversified fleet, managed scaling, Graviton, and Parquet or Iceberg data. Consider EMR Serverless.
5. Keep primary and core on On-Demand, use instance fleets with many types and AZs, enable graceful decommissioning, make jobs idempotent and restartable, and keep intermediate state recoverable.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. EMR vs Glue?</summary>

Glue is a simpler serverless ETL service with a catalog and fewer tuning options. EMR gives open-source framework breadth, node-level control, Spot fleets and custom tuning, and can be cheaper at large scale with expertise.
</details>

<details>
<summary>2. EMR on EC2, EKS and Serverless: how to choose?</summary>

Serverless for low-ops Spark/Hive jobs; EKS if you already run Kubernetes and want shared capacity; EC2 for widest frameworks, long-running or highly tuned clusters.
</details>

<details>
<summary>3. Why are transient clusters recommended?</summary>

Compute and storage are separated by S3, so clusters can be created per job and terminated, paying only for runtime.
</details>

<details>
<summary>4. How do you secure EMR?</summary>

Private subnets, security groups, security configuration for encryption, runtime roles with least privilege, Lake Formation for data permissions, Session Manager for access, and CloudTrail plus logs for audit.
</details>

<details>
<summary>5. What is the shuffle and why does it matter?</summary>

Redistribution of data across executors for joins and groupings. It is network and disk heavy, so skew and partition counts dominate performance.
</details>

---

## 📚 Official docs

- [What is Amazon EMR?](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html)
- [Amazon EMR Serverless](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/emr-serverless.html)
- [Amazon EMR on EKS](https://docs.aws.amazon.com/emr/latest/EMR-on-EKS-DevelopmentGuide/emr-eks.html)
- [Amazon EMR pricing](https://aws.amazon.com/emr/pricing/)
- [EMR best practices](https://aws.github.io/aws-emr-best-practices/)

---

## 🔗 Related topics

- Previous: [Redshift](../109-redshift/README.md)
- Next: [Kinesis, Firehose and MSK](../111-kinesis-firehose-and-msk/README.md)
- Related: [Athena and Glue](../108-athena-and-glue/README.md)
- Related: [Lake Formation](../112-lake-formation/README.md)
- Related: [Instance types and purchasing options](../../04-compute/035-instance-types-and-purchasing-options/README.md)
- Related: [EKS overview and architecture](../../06-containers-and-kubernetes/063-eks-overview-and-architecture/README.md)
