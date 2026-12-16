# 095. Managed Prometheus, Managed Grafana and OpenTelemetry

> Amazon Managed Service for Prometheus stores container metrics, Amazon Managed Grafana draws dashboards, and OpenTelemetry is the open standard that collects the data. AWS runs the servers.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Roughly $0 to a few dollars (Prometheus bills for samples ingested and stored; Grafana bills per active user per month; remove both at the end; check the pricing pages)

All examples use **us-east-1** and the fake account id `123456789012`.

---

## 🧠 In plain English (real-world analogy)

Picture a **hospital monitoring ward**.

- Every patient has **sensors** that read heart rate, temperature and oxygen once every few seconds (your apps and servers exposing metrics).
- A **nurse with a trolley** walks round and collects the readings, or a sensor radios them in (the collector: Prometheus-style scraper, OpenTelemetry Collector, or the AWS managed collector).
- All readings go into a **central records room** that is very good at storing numbers over time and answering questions like "what was the average heart rate last Tuesday?" (**Managed Prometheus**).
- On the wall is a **big display board** with charts and red lights (**Managed Grafana**).
- Everyone agrees on the **same form and the same language** for the readings, so any ward's equipment works with any records room (**OpenTelemetry**, the open standard).

| Hospital analogy | Technology |
|---|---|
| Patient sensors | **Exporters** and instrumented apps exposing `/metrics` |
| Nurse with trolley | **Scraper** or **collector** |
| Records room | **Amazon Managed Service for Prometheus** workspace |
| Question you ask the records room | **PromQL** query |
| Wall display board | **Amazon Managed Grafana** workspace |
| Common form for readings | **OpenTelemetry (OTel)** and its OTLP protocol |
| Alarm bell that calls the doctor | **Alert manager** rules |

> 💡 **Where the analogy breaks:** a records room normally hands you a file. Prometheus-style systems are **time-series databases** designed for fast numeric queries over recent data, not general long-term storage of arbitrary documents.

---

## 🤔 Why does this exist?

- **Prometheus is the standard for Kubernetes metrics.** Most cloud-native tools already expose Prometheus-format metrics. But running Prometheus yourself is painful at scale: storage, high availability, upgrades, long retention.
- **Dashboards in Grafana are the common language** of operations teams. Running Grafana servers, logins and plugins is another chore.
- **Vendor lock-in worry.** Teams want to instrument once with an open standard (OpenTelemetry) and send data anywhere.
- **Fit with existing skills.** If your team already knows PromQL and Grafana, you can keep that and let AWS handle scale and availability.
- **CloudWatch is powerful but different.** It has its own query language and pricing. For container-heavy workloads with many labels (high cardinality), Prometheus-style tooling is often a better fit.

---

## ⚡ In one minute

- **Amazon Managed Service for Prometheus (AMP)** is a serverless, Prometheus-compatible metrics store. You create a **workspace**, push metrics to its **remote write** endpoint, and query with **PromQL**.
- AMP automatically scales ingestion, storage and queries, and replicates data across **three Availability Zones** in the Region. Metrics are kept **150 days by default** and you can configure up to **1095 days (3 years)**.
- You pay for **ingestion and storage** (compressed samples) and **queries**. Check the pricing page.
- **Amazon Managed Grafana (AMG)** is a managed Grafana. You create a **workspace**, sign in via **IAM Identity Center or SAML 2.0**, and connect data sources (AMP, CloudWatch, X-Ray, OpenSearch and others). It is priced **per active user** in a workspace.
- **OpenTelemetry** is the open standard for metrics, logs and traces. **AWS Distro for OpenTelemetry (ADOT)** and the **OpenTelemetry Collector** can send metrics to AMP and traces to X-Ray.
- On **EKS**, an **AWS managed collector** (a managed scraper) can collect Prometheus metrics for you without running your own agents.
- Typical pipeline: **apps expose metrics, collector scrapes, AMP stores, Grafana displays, alert rules notify**.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Prometheus** | Open-source system for collecting and querying numeric time-series metrics |
| **Metric** | A named number that changes over time, such as `http_requests_total` |
| **Label** | A key-value tag on a metric, like `method="GET"`, `pod="web-1"` |
| **Time series** | One metric name plus one unique set of labels, with values over time |
| **Cardinality** | How many different time series you have. Too many labels with many values explodes cost |
| **Scrape** | Pulling metrics from an endpoint (usually `/metrics`) on a schedule |
| **Exporter** | A small program that exposes metrics for software that does not (node exporter, kube-state-metrics) |
| **Remote write** | The protocol for sending scraped samples to a remote store like AMP |
| **PromQL** | Prometheus Query Language, for example `rate(http_requests_total[5m])` |
| **Workspace (AMP)** | A logical, isolated Prometheus space with its own endpoints and settings |
| **Workspace (AMG)** | A logical Grafana server |
| **SigV4** | AWS request-signing; AMP requires it for writes and reads |
| **Recording rule** | A saved PromQL query that precomputes a result as a new metric |
| **Alerting rule** | A PromQL condition that raises alerts when true for a set time |
| **Alert manager** | Groups, deduplicates and routes alerts (AMP has a managed one that sends to SNS) |
| **OpenTelemetry (OTel)** | Open standard and tools for metrics, logs and traces |
| **OTLP** | OpenTelemetry Protocol, the wire format (gRPC port 4317, HTTP 4318) |
| **Collector** | A pipeline process: receivers, processors, exporters |
| **ADOT** | AWS Distro for OpenTelemetry, AWS-supported OTel build |
| **AWS managed collector** | An AWS-run scraper that collects Prometheus metrics from an EKS cluster and writes to AMP |
| **Data source (Grafana)** | A connection from Grafana to a store of data |

---

## 🟢 Level 1 - Beginner: the basics

### The three moving parts

```mermaid
flowchart LR
    A["Your apps and nodes<br/>expose /metrics"] -->|"scrape"| C["Collector<br/>(managed collector, ADOT,<br/>or Prometheus agent)"]
    C -->|"remote write<br/>signed with SigV4"| P[("Amazon Managed Service<br/>for Prometheus workspace")]
    P -->|"PromQL queries"| G["Amazon Managed Grafana<br/>dashboards"]
    P --> R["Alert rules"] --> S["SNS topic"]
    U["Users<br/>IAM Identity Center / SAML"] --> G
```

1. **Expose.** Your app (or an exporter) serves plain text at `/metrics`. Example lines:

```
http_requests_total{method="GET",code="200"} 10234
http_requests_total{method="GET",code="500"} 17
```

2. **Collect.** A collector visits those endpoints every 15 to 60 seconds, reads the lines, and attaches extra labels (cluster, namespace, pod).
3. **Store.** The collector sends the samples to AMP via **remote write**, authenticating with IAM (SigV4). AMP stores them compressed, replicated across three AZs.
4. **Query.** Grafana (or you, via API) asks AMP questions in **PromQL**.
5. **Alert.** Alerting rules in AMP evaluate regularly; alerts go through the managed alert manager to an SNS topic.

### Why Prometheus works the way it does

- **Pull model.** The collector pulls from targets, rather than every app pushing. That means the collector knows when a target is **down** (the scrape fails, metric `up` = 0).
- **Labels, not hierarchy.** You do not make metric names like `web.server1.cpu`. You use `cpu_usage{host="server1"}` and slice by label. That is what makes PromQL powerful.
- **Counters and gauges.** A **counter** only goes up (requests served); you usually look at its **rate**. A **gauge** goes up and down (memory used).

A first PromQL idea: requests per second over the last 5 minutes:

```
sum(rate(http_requests_total[5m]))
```

### OpenTelemetry in one picture

OTel is not a database or a dashboard. It is **how telemetry data is produced and shipped**:

- **SDKs and auto-instrumentation** inside your app produce metrics, traces and logs.
- The **Collector** receives (OTLP, Prometheus, and more), **processes** (batch, filter, add attributes) and **exports** to a backend (AMP, X-Ray, CloudWatch, a third-party tool).

The point: change backends later without re-instrumenting your code.

### First hands-on: create a workspace and write one sample

**Cost:** a workspace itself costs nothing until you ingest data. Writing a few samples costs essentially nothing.

**Console steps (AMP)**

1. Open **Amazon Managed Service for Prometheus** in us-east-1. Choose **Create workspace**, alias `my-prom`, **Create**.
2. Open the workspace. Copy the **Endpoint - remote write URL** and the **Endpoint - query URL**. They look like `https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-EXAMPLE-0000/api/v1/remote_write`.

**CLI**

```bash
aws amp create-workspace --alias my-prom --region us-east-1
# returns workspaceId such as ws-12345678-abcd-1234-abcd-123456789012

aws amp list-workspaces --region us-east-1
aws amp describe-workspace --workspace-id ws-12345678-abcd-1234-abcd-123456789012 --region us-east-1
```

**Create a Grafana workspace (Console)**

1. Open **Amazon Managed Grafana**, **Create workspace**, name `my-grafana`.
2. **Authentication:** choose **AWS IAM Identity Center** (or SAML). You must have Identity Center enabled in your organization.
3. **Permission type:** **Service managed**. Select the data sources you want AWS to grant access to: **Amazon Managed Service for Prometheus**, **CloudWatch**.
4. Create the workspace, then in **Authentication** assign your Identity Center user as **Admin**.
5. Open the workspace URL and sign in with Identity Center.
6. In Grafana, **Connections** then **Data sources** then **Add data source** then **Prometheus**. Set the URL to the AMP **query** endpoint (without the trailing `/api/v1/query`), choose **SigV4 auth** on, region `us-east-1`, then **Save and test**.

✅ **You should see:**

- AMP workspace status **Active**, with remote write and query endpoints.
- Grafana workspace **Active** with a workspace URL like `https://g-abc123.grafana-workspace.us-east-1.amazonaws.com`.
- "Data source is working" after saving the Prometheus data source. In **Explore** you can run `up` once metrics arrive (empty until a collector writes data).

**What just happened?**

- AMP is an empty metrics store with secure endpoints. Nothing flows into it until a collector writes.
- Grafana is a managed server that signs in users with your identity provider and signs its calls to AMP with SigV4, using a role AWS created for the workspace.
- Next step is to connect a collector, which is where most of the work is.

---

## 🟡 Level 2 - Practitioner: using it for real

### Three ways to get metrics into AMP

| Method | What you run | Best for |
|---|---|---|
| **AWS managed collector** (scraper) | Nothing; AWS runs it and scrapes your EKS cluster's Prometheus-style endpoints | EKS; least effort |
| **ADOT collector / OpenTelemetry Collector** | A Deployment, DaemonSet or sidecar you manage | Flexible pipelines, traces plus metrics, non-EKS |
| **Prometheus server in agent mode** (or full Prometheus with `remote_write`) | A Prometheus instance you manage, which forwards to AMP | Existing Prometheus setups |
| **Direct SDK or OTLP push** | Your app (or a collector) | Custom metrics from Lambda or batch jobs (through a collector) |

### Mini scenario 1: managed collector for EKS

The AWS managed collector is created for a cluster; it scrapes standard targets (kubelet, cAdvisor, kube-state-metrics if present, annotated pods, and so on) and writes to your workspace. Outline of the CLI shape (verify exact fields with `aws amp create-scraper help`, since the config is a structured document):

```bash
# 1) scraper configuration file: standard Prometheus scrape_configs in YAML (my-scraper.yml)
# 2) create the scraper
aws amp create-scraper \
  --alias my-eks-scraper \
  --source eksConfiguration="{clusterArn=arn:aws:eks:us-east-1:123456789012:cluster/my-cluster,subnetIds=[subnet-0123456789abcdef0,subnet-0fedcba9876543210]}" \
  --destination ampConfiguration="{workspaceArn=arn:aws:aps:us-east-1:123456789012:workspace/ws-12345678-abcd-1234-abcd-123456789012}" \
  --scrape-configuration configurationBlob=$(base64 -i my-scraper.yml) \
  --region us-east-1
```

After creating it, you must give the scraper access to the cluster (an EKS access entry or the `aws-auth` mapping, as the docs describe) so it can read cluster targets. The console flow from **EKS cluster, Observability** tab walks through this.

### Mini scenario 2: OpenTelemetry Collector to AMP

A minimal Collector pipeline that receives OTLP metrics and Prometheus scrapes, and writes to AMP (uses the `prometheusremotewrite` exporter with SigV4 via the `sigv4auth` extension):

```yaml
extensions:
  sigv4auth:
    region: us-east-1
    service: aps

receivers:
  otlp:
    protocols:
      grpc: { endpoint: 0.0.0.0:4317 }
      http: { endpoint: 0.0.0.0:4318 }
  prometheus:
    config:
      scrape_configs:
        - job_name: my-app
          scrape_interval: 30s
          static_configs:
            - targets: ['localhost:8080']

processors:
  batch:

exporters:
  prometheusremotewrite:
    endpoint: https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-12345678-abcd-1234-abcd-123456789012/api/v1/remote_write
    auth:
      authenticator: sigv4auth

service:
  extensions: [sigv4auth]
  pipelines:
    metrics:
      receivers: [otlp, prometheus]
      processors: [batch]
      exporters: [prometheusremotewrite]
```

The role used by the Collector needs the `aps:RemoteWrite` permission on the workspace. On EKS, bind it to the pod with **IAM Roles for Service Accounts (IRSA)** or **EKS Pod Identity**. If you also send traces, add a `traces` pipeline with the `awsxray` exporter (see the X-Ray topic).

IAM policy for the writer (placeholders):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["aps:RemoteWrite"],
    "Resource": "arn:aws:aps:us-east-1:123456789012:workspace/ws-12345678-abcd-1234-abcd-123456789012"
  }]
}
```

Readers (Grafana, scripts) need `aps:QueryMetrics`, `aps:GetLabels`, `aps:GetSeries`, `aps:GetMetricMetadata`.

### Mini scenario 3: alerting rules

Alerting and recording rules live in a **rules file** you upload to the workspace; the **managed alert manager** routes alerts to an SNS topic.

```yaml
groups:
  - name: web-alerts
    rules:
      - alert: HighErrorRate
        expr: sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) > 0.02
        for: 5m
        labels:
          severity: page
        annotations:
          summary: "5xx error rate above 2 percent for 5 minutes"
```

```bash
aws amp create-rule-groups-namespace \
  --workspace-id ws-12345678-abcd-1234-abcd-123456789012 \
  --name web-alerts \
  --data fileb://web-alerts.yml \
  --region us-east-1
```

Alert manager configuration (also uploaded per workspace) names the SNS topic as a receiver. The SNS topic policy must allow the AMP service principal to publish. Check the "Managed alert manager" doc page for the exact config keys.

The `for: 5m` is the Prometheus equivalent of "M out of N": the condition must hold continuously for 5 minutes before the alert fires.

### Mini scenario 4: a Grafana dashboard that actually helps

Pick the **four golden signals** for each service: **latency, traffic, errors, saturation**. Example panels (PromQL):

| Panel | Query |
|---|---|
| Traffic (req/s) | `sum(rate(http_requests_total[5m]))` |
| Error percent | `100 * sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))` |
| p95 latency | `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))` |
| CPU saturation per pod | `sum by (pod) (rate(container_cpu_usage_seconds_total[5m]))` |

Use **variables** (namespace, service) so one dashboard covers many services, and store dashboards as JSON in Git (provision through the Grafana API or Terraform).

### Grafana data sources and users

- Supported AWS-integrated data sources include CloudWatch, Amazon OpenSearch Service, AWS X-Ray, AWS IoT SiteWise, Amazon Timestream and AMP. It also supports many open-source and third-party data sources.
- **Authentication:** AWS IAM Identity Center or SAML 2.0 identity providers.
- **Roles inside Grafana:** Admin, Editor, Viewer. Pricing depends on active users and the license/role type (check the pricing page).
- **Permission type:** *Service managed* (AWS creates roles for selected data sources) or *Customer managed* (you provide the IAM role). Customer managed gives tighter control and is needed for cross-account data sources.
- Grafana versions and available features differ per workspace version; choose a supported version when creating the workspace (check the docs for the current list).

### Integrations

| With | How |
|---|---|
| **EKS** | Managed collector; EKS console Observability tab; Container Insights alternative |
| **ECS** | ADOT collector as sidecar; ECS Container Insights |
| **Lambda** | ADOT Lambda layer sends OTLP to a collector or CloudWatch |
| **CloudWatch** | AMG reads CloudWatch metrics and logs; CloudWatch also has an OTLP endpoint for metrics (check docs) |
| **X-Ray** | AMG data source for traces; ADOT exports traces to X-Ray |
| **SNS / alert manager** | Alert delivery |
| **IAM Identity Center** | Login to Grafana |
| **VPC endpoints** | Private connectivity to AMP from VPC (interface endpoint for `aps-workspaces`) |
| **CloudFormation / Terraform / CDK** | Workspaces, rule groups, scrapers, data sources as code |

### Cost model (what you pay for)

**AMP**
- **Metric samples ingested** (tiered by volume).
- **Metric storage**: compressed size of samples and metadata, per GB-month.
- **Query samples processed.**
- Managed collector has its own charge (check the page).
- Retention longer than 150 days increases the storage portion.

**AMG**
- **Per active user per month**, with different prices for Editor/Admin and Viewer roles.
- No charge for idle workspaces apart from user licensing (check the page).

**Collectors and data transfer**: the compute you run, cross-AZ and NAT data transfer.

The biggest cost driver is **cardinality**: every unique combination of label values is a separate time series. A label such as `user_id` or `request_id` can create millions of series and a huge bill.

### Monitoring and troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Collector gets `403` writing to AMP | Missing `aps:RemoteWrite`, wrong region, or bad SigV4 service name (`aps`) | Fix IAM role binding (IRSA/Pod Identity) and sigv4 region/service |
| Grafana data source test fails | Wrong URL (must be the workspace base URL, not including the query path), SigV4 off, or permissions | Use base URL, enable SigV4, grant `aps:Query*` to the Grafana role |
| No metrics in AMP | Targets not scraped; collector pods crashing | Check collector logs, `up` metric, scrape config |
| Queries are slow or time out | High cardinality, long ranges, heavy regex | Add recording rules, reduce labels, narrow time range |
| Cost spike | Cardinality explosion (a new label with unique values) | Find top series by metric, drop labels via relabeling |
| Samples dropped / out-of-order | Duplicate collectors writing the same series without a distinguishing label | Use HA external labels or a single writer |
| Alerts never arrive | Alert manager receiver misconfigured, SNS policy missing | Check config, SNS topic policy for AMP, subscription |
| Cannot log in to Grafana | Identity Center user not assigned to the workspace | Assign user/group and role in workspace Authentication |

---

## 🔴 Level 3 - Architect: designing with it

### Choosing your observability stack on AWS

| Need | CloudWatch (native) | AMP + AMG | Third-party SaaS |
|---|---|---|---|
| AWS service metrics (EC2, RDS, Lambda) | Native, no setup | Via CloudWatch data source in Grafana | Via integrations |
| Kubernetes and app metrics with many labels | Possible (Container Insights, OTLP), cost can grow | Excellent: PromQL, Prometheus ecosystem | Excellent but pricey |
| Query language | CloudWatch metric math, Logs Insights | PromQL | Vendor specific |
| Dashboards | CloudWatch dashboards | Grafana, rich community dashboards | Vendor UI |
| Alerting | CloudWatch alarms (PromQL alarms exist too) | Prometheus alerting rules, managed alert manager | Vendor |
| Portability | AWS-only | High (open formats) | Medium |
| Operational effort | Lowest | Low (managed) | Lowest |
| Cost shape | Per metric, per alarm, per query | Per sample ingested/stored/queried; per Grafana user | Per host, per GB, or per user |

Mixed use is normal: **CloudWatch for AWS service metrics and alarms, AMP/AMG for Kubernetes and application metrics, X-Ray/OTel for traces**, with **Grafana as the single pane**.

### Trade-offs table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Self-managed Prometheus on EKS | Full control, no per-sample AWS cost | You run HA, storage, upgrades, scale limits | Tiny setups or strict customisation |
| AMP + managed collector | Least ops on EKS, scalable, HA | Per-sample cost; some config limits | EKS-first teams |
| AMP + ADOT/OTel Collector | Flexible, metrics + traces, any compute | You run collectors | Mixed compute (ECS, EC2, Lambda, EKS) |
| AMG | No Grafana ops, SSO, AWS data sources preconfigured | Per-user cost; limited to supported regions and versions/plugins | Teams of tens of users |
| Self-hosted Grafana | Plugin freedom, no per-user license | Patching, auth, HA | Heavy plugin or enterprise Grafana needs |
| CloudWatch Container Insights | Zero-config EKS/ECS metrics | Less flexible queries; cost | Quick start, fewer custom metrics |
| Send everything to a SaaS | One vendor | Ongoing high cost, data egress | Large org already standardised on one |

### Architecture patterns

```mermaid
flowchart TD
    subgraph EKS["EKS cluster(s)"]
        APP["Apps with OTel SDK"]
        COL["OTel Collector<br/>DaemonSet / Deployment"]
        APP -->|"OTLP"| COL
    end
    subgraph EC2["EC2 / ECS"]
        APP2["Apps"] --> COL2["ADOT collector sidecar"]
    end
    COL -->|"remote write"| AMP[("AMP workspace<br/>per environment")]
    COL2 -->|"remote write"| AMP
    COL -->|"traces"| XR["X-Ray / CloudWatch traces"]
    AMP --> AMG["Managed Grafana<br/>central account"]
    CW["CloudWatch"] --> AMG
    XR --> AMG
    AMP --> AM["Alert manager"] --> SNS["SNS to pager"]
```

1. **Workspace per environment** (prod, nonprod) and sometimes per team: isolates cost, access and blast radius. Avoid one huge workspace for everything.
2. **Central Grafana** in a shared services account with **cross-account data sources** (customer managed permissions with role assumption), so one pane covers many accounts.
3. **Recording rules for heavy dashboards.** Precompute expensive queries (for example per-service p95) once, query the result cheaply.
4. **Collector tier.** Use a DaemonSet for node-level scraping and a Deployment (gateway) for batching, filtering and tail sampling before export.
5. **Dual write during migration** when moving from self-hosted Prometheus: write to both, compare dashboards, then cut over.

### Cardinality and cost governance (the architect skill)

- Establish a **label policy**: allowed labels (service, env, cluster, namespace, status class), banned labels (user id, request id, full URL path, timestamps).
- Use **relabel configs** or collector **processors** to drop high-cardinality labels and noisy metrics at the edge, before ingestion.
- **Normalize URL paths** (`/users/{id}` not `/users/123`).
- Use **histograms with sensible buckets**. Native histograms and exemplars may help; check feature support in AMP.
- Report **top metrics by series count** monthly and charge back by team.
- Choose a **scrape interval** deliberately: 15 s costs four times as many samples as 60 s. Use 60 s for most metrics and shorter only for critical ones.

### Reliability and limits

- AMP is **regional, multi-AZ** (data replicated across three AZs). Design for **regional failure** by keeping alerts that matter in more than one place (for example also a CloudWatch alarm) or by dual-writing to a second region for critical workloads.
- **Collector buffering:** configure queues and retries; a transient AMP outage should not lose data. Use persistent queues where available.
- **Quotas** exist on active series per workspace, ingestion rate, sample size, labels per series, query limits, and workspaces per region. Defaults are generous but finite; check the AMP quotas page and request increases early.
- **Retention:** default 150 days, configurable up to 1095 days. For longer history, downsample (recording rules) or export to S3.
- AMG is available only in **selected regions** (a smaller list than AMP; for example us-east-1, us-east-2, us-west-2, several Asia Pacific and Europe regions and GovCloud). Check the supported regions list.
- Workspace **versions and plugins** are controlled by AWS; enterprise plugins require the enterprise option.

### Security and IAM

- **Writers** (`aps:RemoteWrite`) and **readers** (`aps:QueryMetrics` and related) are separate; keep them separate roles. Scope by workspace ARN.
- Use **IRSA or EKS Pod Identity** for collectors. No long-lived keys in pods.
- **Private access:** create interface **VPC endpoints** for AMP in your VPC so collectors do not need internet access; apply endpoint policies (see the PrivateLink topic).
- **Encryption:** AMP encrypts data at rest by default, with an option for a customer managed KMS key. Use it for regulated data.
- **Grafana access control:** integrate with IAM Identity Center groups, map groups to Admin, Editor and Viewer, use team folders and folder permissions, and avoid sharing a single admin account.
- **Metrics and labels can leak secrets or personal data** (for example a label with an email). Review label policies.
- **API keys / service accounts for Grafana** should be short-lived and stored in Secrets Manager.
- Alert manager SNS topics should be restricted by topic policy to AMP.

### Cost levers

| Lever | Effect |
|---|---|
| Drop high-cardinality labels and unused metrics | Largest saving |
| Increase scrape interval (15 s to 60 s) | Roughly 4x fewer samples |
| Aggregate at the collector (recording rules or processors) | Fewer series stored |
| Right-size retention | Less storage |
| Separate workspaces per env with budgets | Visibility and chargeback |
| Reduce Grafana editors; use viewers where possible | Per-user licensing |
| Avoid dashboards that query huge ranges on auto-refresh | Fewer query samples |
| Compare to CloudWatch for simple AWS-service metrics | Do not pay twice |

### When NOT to use it

- **Pure serverless or low-label workloads** where CloudWatch metrics and alarms are enough and simpler.
- **Logs and full-text search**: use CloudWatch Logs or OpenSearch; Prometheus stores numbers, not text.
- **Very small teams** without Prometheus skills; the learning curve of PromQL and cardinality is real.
- **Billing or financial data** needing exact, queryable records: use a database.
- **Strict single-region only** data residency in a region where AMP or AMG is not offered.

### Equivalents in other clouds

| AWS | GCP | Azure |
|---|---|---|
| Amazon Managed Service for Prometheus | Google Cloud Managed Service for Prometheus | Azure Monitor managed service for Prometheus |
| Amazon Managed Grafana | (Grafana Cloud / self-host; Cloud Monitoring dashboards) | Azure Managed Grafana |
| ADOT / OTel Collector | OpenTelemetry Collector (Google exporters) | Azure Monitor OpenTelemetry Distro |
| AWS managed collector | Managed collection (PodMonitoring) | Azure Monitor metrics add-on for AKS |

### Anti-patterns

- Putting unbounded values (user id, request id, URL with ids) into labels.
- One giant shared workspace with no ownership.
- Scraping everything at 10 s "just in case".
- Dashboards with 60 panels and 5 s refresh for everyone.
- Running two collectors that both write the same series without differentiating labels.
- Alerting on every metric instead of symptoms, as with any alerting system.
- Treating Grafana as a log store, or Prometheus as long-term archive.
- No IAM separation between readers and writers; a shared admin role everywhere.

---

## 🌍 Real-world example

**StreamBox** (fictional) runs 3 EKS clusters (about 400 pods) plus some ECS services. They self-hosted Prometheus; every few weeks it ran out of disk or memory and dashboards went blank during incidents.

Migration:

1. Created two AMP workspaces: `prod` and `nonprod`.
2. Deployed the **OTel Collector** as a DaemonSet plus a gateway Deployment on each cluster, with the `prometheusremotewrite` exporter and `sigv4auth`, using EKS Pod Identity for IAM.
3. Dual-wrote for 2 weeks to old Prometheus and AMP, then cut over.
4. Created one **Managed Grafana** workspace in a shared-services account with IAM Identity Center groups: 6 admins/editors, 40 viewers.
5. Added a **label policy** and drop rules in the collector.

```mermaid
flowchart LR
    C1["EKS prod x2"] --> G1["Collector gateway"]
    C2["ECS services"] --> G1
    G1 --> PW[("AMP prod workspace")]
    N["EKS nonprod"] --> NW[("AMP nonprod workspace")]
    PW --> GR["Managed Grafana<br/>46 users"]
    NW --> GR
    PW --> AL["Alert rules to SNS to pager"]
```

Numbers and reasoning:

- Before the label policy: about 9 million active series, driven by a `path` label with raw URLs and a `pod_ip` label. After dropping those and normalising paths: about 2.4 million active series, roughly a 73% reduction in ingestion, which is the main cost driver.
- Scrape interval moved from 15 s to 30 s for general metrics and stayed at 15 s only for the order service.
- Grafana licence: 6 editors/admins plus 40 viewers, much cheaper than giving everyone editor.
- Outcome: no more blank-dashboard incidents; on-call time to open the "golden signals" dashboard dropped to seconds; the platform team stopped maintaining Prometheus storage.

---

## 🧹 Clean up

```bash
# Delete the managed collector (if you created one)
aws amp list-scrapers --region us-east-1
aws amp delete-scraper --scraper-id s-12345678-abcd-1234-abcd-123456789012 --region us-east-1

# Delete alert/rule namespaces then the AMP workspace
aws amp delete-rule-groups-namespace \
  --workspace-id ws-12345678-abcd-1234-abcd-123456789012 --name web-alerts --region us-east-1
aws amp delete-workspace --workspace-id ws-12345678-abcd-1234-abcd-123456789012 --region us-east-1

# Delete the Grafana workspace
aws grafana list-workspaces --region us-east-1
aws grafana delete-workspace --workspace-id g-abc123 --region us-east-1
```

Also remove any collector Deployments/DaemonSets you installed in a cluster, any IAM roles created for the lab, VPC endpoints, and the SNS topic. Grafana licence charges stop when the workspace (or its users) are removed.

---

## ⚠️ Common mistakes

1. **Unbounded labels** (user id, full URLs) causing cardinality explosion.
2. **Scraping too often** at 10 to 15 s for everything.
3. **Wrong SigV4 settings** (region or service name `aps`).
4. **Wrong data source URL in Grafana** (including the query path).
5. **Two collectors writing the same series** with no distinguishing label.
6. **One workspace for every team and environment.**
7. **Forgetting to grant reader/writer permissions separately.**
8. **Giving everyone Grafana Editor** and paying for it.
9. **No alert manager SNS policy**, so alerts silently fail.
10. **Assuming AMG exists in every region** where AMP exists.

---

## ✅ Check yourself

**Beginner**

1. What is the role of each of these: AMP, AMG, OpenTelemetry?
2. What is PromQL?
3. How does AMP authenticate writes?

<details><summary>Answers</summary>

1. AMP stores and queries Prometheus-format metrics; AMG shows dashboards (managed Grafana); OpenTelemetry is the open standard and tooling for producing and collecting telemetry (metrics, logs, traces).
2. The Prometheus Query Language for selecting and calculating over time-series metrics, for example `rate(http_requests_total[5m])`.
3. With AWS SigV4 request signing using IAM credentials. The writer's role needs `aps:RemoteWrite` on the workspace.
</details>

**Architect**

4. Your AMP bill tripled this month. How do you find and fix the cause?
5. Design observability for a multi-account organisation using EKS, ECS and Lambda.

<details><summary>Answers</summary>

4. Look for cardinality growth: top metrics by active series, new labels with unique values (ids, IPs, raw paths). Fix with relabel/processor drops, path normalisation, lower scrape intervals, recording rules and a label policy. Add budgets per workspace and per team charge-back.
5. A workspace per environment (or account group) fed by OTel Collectors (DaemonSet/gateway on EKS, sidecar on ECS, ADOT layer on Lambda) using IAM roles scoped to `aps:RemoteWrite`; a central Managed Grafana workspace in a shared services account with cross-account data sources (customer managed role), IAM Identity Center groups for access; CloudWatch for AWS service metrics; traces to X-Ray; alert rules to SNS and a paging tool; VPC endpoints for private access; and a label policy.
</details>

---

## 🎤 Interview questions

<details><summary>1. Why choose Amazon Managed Service for Prometheus over self-hosting Prometheus?</summary>

AMP removes the work of running storage, HA and scaling. It replicates across three AZs, scales ingestion and queries automatically, and keeps PromQL and the Prometheus ecosystem. You trade control and low fixed cost for convenience and per-sample pricing.
</details>

<details><summary>2. What is the difference between pull and push, and how does AMP fit?</summary>

Prometheus pulls (scrapes) from targets; the collector scrapes and then pushes to AMP via remote write. Short-lived jobs and Lambda push through a collector (for example OTLP).
</details>

<details><summary>3. What is cardinality, and why does it matter?</summary>

The number of unique time series, determined by label value combinations. Cost, memory and query time scale with it, so labels with unbounded values (user ids) are dangerous.
</details>

<details><summary>4. How do users log in to Managed Grafana?</summary>

Through AWS IAM Identity Center or a SAML 2.0 identity provider. Users or groups are assigned Admin, Editor or Viewer on the workspace. It is priced per active user.
</details>

<details><summary>5. Where does OpenTelemetry fit with X-Ray and CloudWatch?</summary>

OTel is the instrumentation and collection standard. Via ADOT or the Collector, traces can go to X-Ray, metrics to AMP or CloudWatch. X-Ray SDKs are in maintenance mode, and AWS recommends OTel.
</details>

<details><summary>6. How do you make Grafana see metrics from multiple accounts?</summary>

Use a customer managed Grafana role that can assume read-only roles in each account (or read from a central AMP workspace that all accounts write to), then add data sources per account.
</details>

---

## 📚 Official docs

- [What is Amazon Managed Service for Prometheus?](https://docs.aws.amazon.com/prometheus/latest/userguide/what-is-Amazon-Managed-Service-Prometheus.html)
- [What is Amazon Managed Grafana?](https://docs.aws.amazon.com/grafana/latest/userguide/what-is-Amazon-Managed-Service-Grafana.html)
- [Migrating from X-Ray instrumentation to OpenTelemetry (covers ADOT, the Collector and CloudWatch agent)](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-migration.html)
- [Amazon Managed Service for Prometheus pricing](https://aws.amazon.com/prometheus/pricing/)
- [Amazon Managed Grafana pricing](https://aws.amazon.com/grafana/pricing/)

---

## 🔗 Related topics

- Previous: [094 Synthetics and canaries](../094-synthetics-and-canaries/README.md)
- Next: [096 KMS](../../11-security/096-kms/README.md)
- Related: [088 CloudWatch metrics and dashboards](../088-cloudwatch-metrics-and-dashboards/README.md)
- Related: [091 X-Ray and tracing](../091-xray-and-tracing/README.md)
- Related: [EKS overview and architecture](../../06-containers-and-kubernetes/063-eks-overview-and-architecture/README.md)
- Related: [IAM Identity Center and SSO](../../02-iam-and-identity/017-identity-center-sso/README.md)
