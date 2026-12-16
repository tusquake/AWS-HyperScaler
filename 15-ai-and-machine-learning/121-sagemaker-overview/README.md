# 121. Amazon SageMaker AI Overview

> Amazon SageMaker AI is AWS's managed platform to prepare data, build, train, tune and deploy machine learning models without running the servers yourself.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** Check the SageMaker pricing page; the free tier (as of the pricing page today) covers 2 months of small notebook, training and inference hours. A tiny lab costs under $1 if you delete the endpoint and shut down the space.

## 🧠 In plain English (real-world analogy)

Imagine a **professional kitchen for baking cakes at scale**.

- The **pantry** holds ingredients (your data in S3).
- The **prep station** washes and cuts (data preparation).
- The **test kitchen** is where a chef tries recipes (notebooks, experiments).
- The **big ovens** bake the final cake, rented by the hour (training jobs).
- The **recipe book with versions** records which recipe worked best (Model Registry).
- The **shop counter** serves customers all day (endpoints, inference).
- The **quality inspector** checks that cakes still taste right next month (Model Monitor).

SageMaker is the whole kitchen. You rent the ovens and counters by the hour and AWS keeps them running.

| Analogy | SageMaker term |
|---|---|
| Pantry | Amazon S3 data |
| Prep station | Processing jobs, Data Wrangler |
| Test kitchen | Studio (JupyterLab, Code Editor), notebooks |
| Rented ovens | Training jobs |
| Recipe book | Model Registry |
| Shop counter | Inference endpoints |
| Inspector | Model Monitor, Clarify |
| Assembly line chart | SageMaker Pipelines |

**Where the analogy breaks:** a cake recipe stays good. A model **decays** as real-world data changes (called drift), so a model needs watching and retraining. Also a model is not "cooked" once; you may train hundreds of variations.

## 🤔 Why does this exist?

- Machine learning needs heavy computers (GPUs) only for short bursts. Owning them is wasteful.
- Setting up Python environments, drivers, containers, clusters and distributed training by hand takes weeks.
- Getting a model from a laptop notebook into a reliable, scalable, secure API is hard ("last mile" problem).
- Teams need tracking: which data, code and settings produced which model, and who approved it.
- Governance: models in regulated industries need audit trails, bias checks and access control.

## ⚡ In one minute

- **Name:** it was called "Amazon SageMaker". On 3 December 2024 it became **Amazon SageMaker AI**. At the same time AWS launched a broader **Amazon SageMaker** platform that unifies data, analytics and AI. SageMaker AI is one part of it. API names, CLI (`aws sagemaker`), IAM prefixes and console URLs stayed the same.
- The broader platform includes **SageMaker Unified Studio** (one place for data and AI work), **SageMaker Lakehouse**, **SageMaker Catalog** and links to Athena, EMR, Glue, Redshift and Bedrock.
- Core SageMaker AI workflow: **data in S3, Studio to explore, training job, model artifact in S3, deploy to an endpoint, monitor**.
- You choose compute by **instance type** (for example `ml.m5.xlarge`; the `ml.` prefix means a SageMaker instance).
- Pay per second or hour of compute used. A forgotten endpoint or notebook keeps billing.
- For generative AI with ready-made foundation models, look at [122-bedrock-and-generative-ai](../122-bedrock-and-generative-ai/README.md) first. SageMaker is for custom models, fine-tuning and full control.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| ML model | A file of learned numbers that turns input into a prediction. |
| Training | Teaching the model by showing it lots of examples. |
| Inference | Using the trained model to predict on new data. |
| Feature | One input column used by the model (e.g. age). |
| Label | The correct answer in training data. |
| Hyperparameter | A setting chosen before training (e.g. learning rate). |
| Algorithm | The method used to learn (XGBoost, linear learner, neural net). |
| Container | A packaged runtime (Docker image) holding code and libraries ([059-container-fundamentals](../../06-containers-and-kubernetes/059-container-fundamentals/README.md)). |
| Training job | A managed run that starts instances, trains, saves the model, then stops. |
| Model artifact | The trained model file(s), saved as `model.tar.gz` in S3. |
| Endpoint | A hosted HTTPS API serving a model. |
| Domain | A SageMaker AI Studio setup for a team (users, storage, network). |
| Space | A personal or shared workspace inside a domain, running an IDE. |
| JumpStart | A hub of pretrained models and example solutions. |
| Canvas | No-code ML for business analysts. |
| HyperPod | Resilient clusters for training very large models. |
| Pipelines | Orchestration of ML steps as a workflow. |
| Drift | Real data changes so the model gets worse. |
| MLOps | DevOps practices applied to ML ([124-ml-pipelines-and-mlops](../124-ml-pipelines-and-mlops/README.md)). |

## 🟢 Level 1 - Beginner: the basics

### The ML lifecycle in six steps

```mermaid
flowchart LR
    A[1 Collect data in S3] --> B[2 Prepare and explore]
    B --> C[3 Train model]
    C --> D[4 Evaluate]
    D --> E[5 Deploy endpoint]
    E --> F[6 Monitor and retrain]
    F -.-> B
```

SageMaker AI has tools for every step. You can use them one by one or all together.

### How training works (the theory)

A **training job** is a rented, temporary computer cluster.

1. You tell SageMaker: "use this container image (the algorithm code), this instance type (`ml.m5.xlarge`), this count (1), these hyperparameters, and read data from `s3://my-bucket-123/train/`."
2. SageMaker **launches** the instances, pulls the container from ECR ([060-ecr](../../06-containers-and-kubernetes/060-ecr/README.md)), and **downloads** the data (or streams it).
3. Your code runs and learns. Logs go to CloudWatch Logs ([089](../../10-observability/089-cloudwatch-logs-and-insights/README.md)), metrics to CloudWatch.
4. At the end SageMaker **uploads the model artifact** to S3 and **terminates** the instances. You pay only for the run time (by the second).

This is why SageMaker is cost-friendly for training: no idle GPUs.

### How inference works

An **endpoint** is a long-running service.

```mermaid
flowchart LR
    App[Your app] -->|HTTPS InvokeEndpoint, SigV4 signed| EP[SageMaker endpoint]
    EP --> I1[Instance 1: container plus model]
    EP --> I2[Instance 2: container plus model]
    S3[(S3 model artifact)] -.->|loaded at start| I1
    S3 -.-> I2
```

- SageMaker starts one or more instances, loads your model from S3 into the serving container, and puts a managed load balancer in front.
- Your app calls the **SageMaker Runtime** API (`InvokeEndpoint`) with a signed request. Access is controlled with IAM.
- You can autoscale instances with Application Auto Scaling.

### Four ways to serve predictions

| Type | How it works | Good for |
|---|---|---|
| Real-time endpoint | Always-on instances, low latency | Interactive apps |
| Serverless inference | Scales to zero, pay per request time | Spiky, low traffic, can tolerate cold start |
| Asynchronous inference | Queue requests, big payloads, long processing, can scale to zero | Large inputs, minutes-long inference |
| Batch transform | A job that scores a whole dataset in S3 then stops | Nightly scoring, no live API |

### Ways to work (pick the one that fits you)

| Tool | For whom |
|---|---|
| **Canvas** | No-code, click to build and predict |
| **JumpStart** | Start from pretrained models and templates |
| **Studio** with JupyterLab or Code Editor | Data scientists and developers writing code |
| **SageMaker Python SDK** / boto3 / CLI | Automation |
| **Autopilot** | Automatic model building for tabular data |

### Safe, small first lab

**Goal:** open Studio, see the pieces, and run one tiny training job from a notebook. Cost target: well under $1. Region: us-east-1 (also the example default).

**Console steps**

1. Open the SageMaker AI console > **Studio** (or **Domains**). If you have never used it, choose the quick setup to **create a domain**. It creates an IAM execution role and a default user profile. Note the domain stays and its EFS storage costs money until deleted.
2. Launch **JupyterLab**, create a **space** with a small instance (for example `ml.t3.medium`), and start it.
3. In a notebook, run a basic SDK call to confirm access:

```python
import sagemaker
session = sagemaker.Session()
print(session.boto_region_name)
print(sagemaker.get_execution_role())
```

✅ You should see: `us-east-1` and an execution role ARN like `arn:aws:iam::123456789012:role/service-role/AmazonSageMaker-ExecutionRole-2026...`.

4. Stop the space when finished (Console > space > **Stop**). A running space bills per hour.

**CLI equivalents (read-only, safe)**

```bash
aws sagemaker list-domains --region us-east-1
aws sagemaker list-training-jobs --max-results 5 --region us-east-1
aws sagemaker list-endpoints --region us-east-1
```

**What just happened?** SageMaker created a managed environment: an IAM role that lets SageMaker read S3 and write logs, an EFS file system for your files, and a Jupyter app running on a rented instance. No server was set up by you.

## 🟡 Level 2 - Practitioner: using it for real

### Building blocks in more detail

| Feature | What it does |
|---|---|
| **Processing jobs** | Run data prep or evaluation code on managed instances |
| **Data Wrangler** | Visual data prep and feature engineering in Studio |
| **Training jobs** | Managed training, with built-in algorithms, your own container or framework containers (PyTorch, TensorFlow, scikit-learn, XGBoost) |
| **Managed Spot training** | Use spare capacity at a discount; add checkpoints so interrupted jobs resume |
| **Automatic Model Tuning** | Runs many training jobs searching for best hyperparameters |
| **Experiments** | Track runs, parameters and metrics |
| **Debugger / profiler** | Watch training for problems |
| **Model Registry** | Versions, approval status, deployment hand-off |
| **Feature Store** | Online (low latency) and offline (training) store of features |
| **Clarify** | Bias detection and explainability |
| **Model Monitor** | Detects data and quality drift on endpoints |
| **Inference Recommender** | Suggests instance types and configurations |
| **Ground Truth** | Data labelling workflows |
| **Pipelines** | Directed workflow of steps, see [124](../124-ml-pipelines-and-mlops/README.md) |
| **HyperPod** | Resilient clusters (Slurm or EKS orchestration) for large model training, with auto recovery; task governance for sharing capacity |
| **Training plans** | Reserve GPU capacity for a time window |

### Mini scenario 1: train and deploy a model with the Python SDK

Predict customer churn with XGBoost on a CSV in S3.

```python
import sagemaker
from sagemaker import image_uris
from sagemaker.estimator import Estimator
from sagemaker.inputs import TrainingInput

role = sagemaker.get_execution_role()
region = "us-east-1"
bucket = "my-bucket-123"

image = image_uris.retrieve("xgboost", region, version="1.7-1")

est = Estimator(
    image_uri=image,
    role=role,
    instance_count=1,
    instance_type="ml.m5.xlarge",
    output_path=f"s3://{bucket}/churn/output",
    hyperparameters={"objective": "binary:logistic", "num_round": 100},
)

est.fit({"train": TrainingInput(f"s3://{bucket}/churn/train.csv", content_type="text/csv")})

predictor = est.deploy(initial_instance_count=1, instance_type="ml.m5.large")
print(predictor.predict("34,2,79.5,1,0"))
```

What happens: `fit` starts the training job and waits; `deploy` builds the model, endpoint configuration and endpoint, taking a few minutes. The endpoint keeps billing until you delete it. Pick an XGBoost version that exists in `image_uris.retrieve` today; check the docs for supported versions.

### Mini scenario 2: call the endpoint from an app

```python
import boto3
rt = boto3.client("sagemaker-runtime", region_name="us-east-1")
resp = rt.invoke_endpoint(
    EndpointName="churn-endpoint-2026",
    ContentType="text/csv",
    Body="34,2,79.5,1,0",
)
print(resp["Body"].read().decode())
```

CLI equivalent (documented command):

```bash
aws sagemaker-runtime invoke-endpoint \
  --endpoint-name churn-endpoint-2026 \
  --content-type text/csv \
  --body fileb://sample.csv \
  --region us-east-1 out.json
```

The caller needs `sagemaker:InvokeEndpoint` permission only. Do not give app roles broader SageMaker rights.

### Mini scenario 3: deploy a pretrained model with JumpStart

In Studio > **JumpStart**, pick a model (for example an open-weight language or embedding model), choose **Deploy**, and select an instance type. JumpStart creates an endpoint for you. This suits teams that need a model not available in Bedrock or want to host a fine-tuned open model. Model availability and licences change often, so read each model card. Compare with the managed approach in [122-bedrock-and-generative-ai](../122-bedrock-and-generative-ai/README.md).

### Security basics

| Area | What to do |
|---|---|
| Execution role | The role SageMaker assumes. Least privilege on S3 prefixes, ECR, CloudWatch. |
| User access | Use IAM Identity Center for Studio users ([017](../../02-iam-and-identity/017-identity-center-sso/README.md)). SageMaker Role Manager helps build persona roles. |
| Network | Run in **VPC-only mode** with private subnets and VPC endpoints for S3, SageMaker API and Runtime, ECR, CloudWatch ([030](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)). |
| Encryption | KMS keys for S3, EBS volumes, endpoints and notebooks ([096](../../11-security/096-kms/README.md)). |
| Data | Keep PII out of notebooks; use Macie to scan buckets ([101](../../11-security/101-inspector-and-macie/README.md)). |
| Audit | CloudTrail records API calls; Model Cards and lineage document models. |

### Integrations

| Service | How |
|---|---|
| S3 | Data lake, artifacts |
| Glue, Athena, EMR, Redshift | Data prep and features ([108](../../13-data-and-analytics/108-athena-and-glue/README.md), [110](../../13-data-and-analytics/110-emr/README.md), [109](../../13-data-and-analytics/109-redshift/README.md)) |
| Step Functions / EventBridge | Orchestration and triggers ([073](../../07-serverless-event-driven/073-step-functions/README.md), [074](../../07-serverless-event-driven/074-eventbridge/README.md)) |
| Lambda / API Gateway | Public API in front of an endpoint ([072](../../07-serverless-event-driven/072-api-gateway/README.md)) |
| Bedrock | Foundation models, agents; combine with SageMaker for custom parts |
| CloudWatch | Metrics, logs and alarms |
| ECR | Custom containers |
| EKS | Hybrid setups, HyperPod on EKS, Kubernetes operators |

### Pricing model

You pay for:

| Item | Model |
|---|---|
| Studio, notebooks and spaces | Compute by instance and time while running; storage (EFS or EBS) until deleted. The Studio interface itself is free. |
| Processing and training | Instance per second (with minimum), plus storage volumes |
| Real-time endpoints | Instance hours, 24 hours a day, whether or not used |
| Serverless inference | Compute by memory and duration per request, plus data processed |
| Async inference | Instance hours, can scale to zero when idle |
| Batch transform | Instance time for the job |
| Feature Store, Model Monitor, Clarify, etc. | Their own usage dimensions |
| Savings Plans | Commit to hourly spend for lower rates on eligible ML instance usage |
| Free tier | New customers get a limited allowance for the first 2 months (per the pricing page now). Newer accounts may instead have a credit-based free plan ([005-setup-free-account-and-free-tier](../../01-aws-fundamentals/005-setup-free-account-and-free-tier/README.md)). |

Check the SageMaker pricing page for current figures.

### Monitoring

- CloudWatch endpoint metrics: `Invocations`, `ModelLatency`, `OverheadLatency`, `Invocation4XXErrors`, `Invocation5XXErrors`, `CPUUtilization`, `GPUUtilization`, `MemoryUtilization`.
- Training metrics: you define regex-based metrics for CloudWatch.
- Model Monitor schedules to detect data drift and quality issues; alarms on violations.
- Cost: Cost Explorer filtered by service "Amazon SageMaker" and tags ([104](../../12-cost-management/104-cost-explorer-and-cur/README.md)).

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ResourceLimitExceeded` when starting a job | Default quota for that instance type is 0 or low | Request a quota increase in Service Quotas for that instance type and usage (training, endpoint) ([010](../../01-aws-fundamentals/010-service-quotas-and-limits/README.md)) |
| `AccessDenied` reading S3 in a job | Execution role lacks S3 permission or bucket policy blocks | Fix role policy and bucket access |
| Training job `Failed: ClientError: Algorithm error` | Bad data format, wrong content type | Read CloudWatch logs for the job, validate CSV layout (label first for built-in XGBoost) |
| Endpoint stuck `Creating` then `Failed` | Container did not respond on `/ping` or model load error | Check endpoint logs in CloudWatch, test the container locally |
| High bill | Idle endpoints or running spaces | List endpoints and spaces, delete or stop. Use serverless or auto scale to zero for low traffic |
| Inference slow on first call | Serverless cold start | Use provisioned concurrency or a real-time endpoint |
| Cannot reach S3 from VPC-only domain | Missing VPC endpoints or NAT | Add gateway endpoint for S3 and interface endpoints |

## 🔴 Level 3 - Architect: designing with it

### Choosing the right AWS AI layer

```mermaid
flowchart TD
    Q{What do you need?} --> A[Ready-made AI API: vision, text, speech]
    Q --> B[Foundation models via API, RAG, agents]
    Q --> C[Custom ML models, fine-tuning, full control]
    A --> A1[Pretrained AI services, topic 125]
    B --> B1[Bedrock, topics 122 and 123]
    C --> C1[SageMaker AI]
```

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Pretrained AI services ([125](../125-pretrained-ai-services/README.md)) | No ML skill, quick | Little customisation | Standard tasks like OCR or translation |
| Bedrock ([122](../122-bedrock-and-generative-ai/README.md)) | Serverless access to many foundation models, guardrails, agents | Less control over model internals, model catalogue changes | Generative AI apps, RAG |
| SageMaker AI endpoints | Full control, any framework or open model, custom containers | You size and operate endpoints | Custom models, strict latency, special hardware |
| SageMaker Canvas / Autopilot | No-code or low-code | Less flexible | Analysts, tabular prediction |
| HyperPod | Resilient large-scale training, auto recovery | High cost, expertise needed | Pretraining or large fine-tuning |
| EC2 / EKS self-managed | Maximum control, may be cheaper at scale | You build everything (drivers, scaling, tracking) | Platform teams with strong ML-infra skills ([063](../../06-containers-and-kubernetes/063-eks-overview-and-architecture/README.md)) |

### Design patterns

| Pattern | Idea |
|---|---|
| Training in private subnets, data from S3 via VPC endpoints | No internet path, controlled egress |
| Model Registry as the gate | Only approved model versions deploy; cross-account promotion from dev to prod accounts |
| Multi-model endpoints | Host many small models behind one endpoint to share instances |
| Multi-container or inference pipelines | Preprocess and model in one endpoint |
| Production variants and shadow tests | Split traffic (A/B or canary) between model versions, or mirror traffic to test a new one |
| Async inference with S3 + SNS | Large or slow requests without holding connections |
| Feature Store | Same feature logic offline and online, avoids training-serving skew |
| Spot training with checkpoints | Often large savings for fault-tolerant training |

### HA, DR and SLA

- Real-time endpoints can spread instances across multiple AZs when you run 2 or more instances. Use at least 2 for production.
- AWS publishes an SLA for SageMaker; read the current terms.
- DR: model artifacts live in S3 (replicate cross-Region), containers in ECR (cross-Region replication), and everything else (endpoints, configs, pipelines) should be defined as code (CloudFormation, CDK, Terraform) to redeploy in another Region ([118](../../14-reliability-engineering/118-disaster-recovery/README.md)). Check instance quota in the DR Region.
- Keep a **model rollback** path: previous approved version in the registry plus a deployment guardrail (blue/green deployment with automatic rollback on alarms).

### Security and IAM at architect level

- Separate roles: **execution role** (what jobs may do), **user roles** (who may create jobs and endpoints), **invoke roles** (apps).
- Use IAM conditions to force VPC configuration and encryption on training jobs and endpoints (condition keys such as `sagemaker:VpcSubnets` exist; check the IAM reference).
- Disable direct internet access for notebooks in sensitive environments.
- Keep an account structure: separate dev, staging and prod accounts; a shared "ML platform" account for registry and artifacts ([128](../../16-architecture-and-migration/128-landing-zone-and-multi-account-strategy/README.md)).
- Treat model artifacts and training data as sensitive IP and PII; apply least privilege and CloudTrail data events.
- Guard against prompt and supply-chain risk for third-party models: scan containers (ECR scanning, [101](../../11-security/101-inspector-and-macie/README.md)), verify model sources and licences.

### Networking

- **VPC-only mode** for Studio: traffic goes through your VPC. Provide NAT or VPC endpoints for package installs and AWS APIs.
- Interface endpoints exist for the SageMaker API, SageMaker Runtime and Studio.
- Apps in other VPCs call endpoints through PrivateLink endpoints for `sagemaker.runtime`.
- Distributed training benefits from placement in a single AZ with high-bandwidth networking (EFA on supported instances). This conflicts with multi-AZ for training; accept it for training, and use multi-AZ for inference.

### Cost levers

1. **Stop idle spaces and notebooks**; set idle shutdown (lifecycle configurations).
2. **Delete unused endpoints**; use serverless or async scale-to-zero for low traffic.
3. **Managed Spot training** with checkpoints.
4. **Right-size** instances using Inference Recommender and load tests.
5. **Multi-model endpoints** for many small models.
6. **Savings Plans** for steady usage.
7. **Graviton and AWS silicon** (Inferentia, Trainium) where your framework supports them, often lower cost per prediction or per training step; test first.
8. Use smaller or distilled models, quantisation, or Bedrock on-demand when traffic is low.
9. Tag everything (project, owner) and set Budgets ([105](../../12-cost-management/105-budgets-and-alerts/README.md)).
10. Clean up S3 artifacts, EFS homes and old model versions.

### Quotas and limits

SageMaker quotas are per instance type and per usage (training job usage, endpoint usage, processing, notebook). New accounts often start with low or zero quota for GPU instances. Request increases early, and in the DR Region too. Other limits: endpoint payload size for real-time (documented limit, a few MB) versus async (up to a few GB), serverless memory and concurrency settings, and the maximum training job runtime. Check the quotas page for current values.

### When NOT to use SageMaker AI

- You only need a foundation model API: use Bedrock.
- A standard AI task (OCR, translation): pretrained services.
- Tiny experiments on a laptop with data that is not sensitive.
- Very low and rare traffic where an always-on endpoint is wasteful: use serverless, batch transform or a Lambda with a small model.
- If your team already runs a mature Kubernetes ML platform and has no need for managed features, a self-managed path may fit, but count the operations cost honestly.

### Alternatives and equivalents

| Concept | AWS | GCP | Azure |
|---|---|---|---|
| ML platform | SageMaker AI | Vertex AI | Azure Machine Learning |
| Unified data and AI studio | SageMaker Unified Studio | BigQuery Studio plus Vertex AI Workbench | Microsoft Fabric, Azure AI Foundry |
| Foundation models API | Bedrock | Vertex AI model garden, Gemini API | Azure OpenAI, AI Foundry |
| AutoML | Autopilot, Canvas | Vertex AutoML | Azure AutoML |
| Feature store | SageMaker Feature Store | Vertex AI Feature Store | Azure ML managed feature store |
| Custom accelerators | Trainium, Inferentia | TPUs | (Maia, limited availability) |

### Anti-patterns

- Leaving endpoints and spaces running for weeks.
- Admin execution role (`AdministratorAccess`) for notebooks.
- Training on production databases directly with no snapshot or lineage.
- Deploying models from notebooks by hand with no registry or pipeline.
- No monitoring, so drift is discovered by customers.
- One giant endpoint for unrelated models with different scaling needs.
- Ignoring quota lead times before a launch.
- Choosing SageMaker for a use case that an API from Bedrock would solve in a day.

## 🌍 Real-world example

**Story:** A subscription video company wants to predict which customers will cancel in the next 30 days, so the retention team can send offers.

```mermaid
flowchart LR
    DL[(S3 data lake, Parquet)] --> PJ[Processing job: features]
    PJ --> FS[(Feature Store)]
    FS --> TJ[Training job: XGBoost, Spot]
    TJ --> MR[Model Registry: pending approval]
    MR -->|approved| EP[Endpoint, 2 instances, 2 AZs]
    EP --> API[Retention app]
    EP --> MM[Model Monitor] --> AL[CloudWatch alarm]
```

Numbers and reasoning:

- Data: 8 million customers, 120 features, about 6 GB as Parquet. Training on one `ml.m5.4xlarge` with Spot takes about 25 minutes. With Spot the training cost is a small fraction of an on-demand run (check the Spot discount currently offered).
- Scoring: customers are scored once per night for the whole base (8 million rows) with **batch transform** instead of a 24 hours a day endpoint. Cost: about 40 minutes of one instance per night.
- A small real-time endpoint (2 x `ml.m5.large`, 2 AZs) serves the support agent screen for single customers on demand, an interactive use case with low load.
- Without the batch path, an always-on endpoint of the same size would cost the same every hour of the month. They keep the real-time one only because agents need instant scores.
- Governance: the Model Registry requires a data scientist and a business owner approval; the prod account can only deploy approved versions.
- Monitoring: Model Monitor flags drift when a new pricing plan changes feature distributions; an alarm triggers a retraining pipeline ([124](../124-ml-pipelines-and-mlops/README.md)).
- Result they measured: 12 percent lower churn in the targeted group versus control. The ML bill is a small share of the program's savings.

## 🧹 Clean up

Run through this list. Billing continues until each item is gone.

```bash
aws sagemaker list-endpoints --region us-east-1
aws sagemaker delete-endpoint --endpoint-name churn-endpoint-2026 --region us-east-1
aws sagemaker delete-endpoint-config --endpoint-config-name churn-endpoint-2026 --region us-east-1
aws sagemaker list-models --region us-east-1
aws sagemaker delete-model --model-name churn-model-2026 --region us-east-1
aws sagemaker list-spaces --region us-east-1
aws sagemaker list-apps --region us-east-1
```

In the Console:

1. Studio > stop all running **spaces** and delete apps.
2. Delete user profiles, then the **domain** (choose to delete the EFS home volume too if you do not need it).
3. Empty and delete lab S3 buckets and CloudWatch log groups.
4. Delete any Feature Groups, pipelines, monitoring schedules and Canvas apps.

Confirm in Cost Explorer the next day that SageMaker spend is flat.

## ⚠️ Common mistakes

1. Leaving a real-time endpoint or a Studio space running.
2. Not requesting GPU quota before a project starts.
3. Giving the execution role broad admin rights.
4. Treating the first model as the final one; no monitoring or retraining.
5. Doing everything by hand in notebooks with no pipeline or registry.
6. Using real-time endpoints for batch scoring.
7. Forgetting that VPC-only mode needs VPC endpoints or NAT.
8. Confusing SageMaker AI (the ML service) with the broader SageMaker platform and Unified Studio.

## ✅ Check yourself

**Beginner**

1. What is the difference between training and inference?
2. What happens to the instances after a training job finishes?
3. Why can a forgotten endpoint be expensive?

**Architect**

4. When would you pick batch transform or async inference instead of a real-time endpoint?
5. How do you promote a model safely from dev to prod?

<details>
<summary>Answers</summary>

1. Training teaches the model from data. Inference uses the trained model to make predictions.
2. SageMaker uploads the model artifact to S3 and terminates the instances, so you stop paying.
3. A real-time endpoint bills per instance hour while it exists, even with no traffic.
4. Batch transform when scoring a whole dataset with no live API. Async when requests are large or slow, or traffic is spiky and you want scale to zero.
5. Register versions in Model Registry, require approval, deploy through a pipeline with a cross-account role, use blue/green or shadow tests with alarms and automatic rollback.
</details>

## 🎤 Interview questions

<details>
<summary>1. What is the relationship between SageMaker AI, SageMaker, and Unified Studio?</summary>
SageMaker AI is the managed ML service (formerly Amazon SageMaker). Since December 2024 "Amazon SageMaker" also names a broader platform that includes SageMaker AI, the lakehouse, catalog and governance, and SageMaker Unified Studio, a single environment for data, analytics and AI work.
</details>

<details>
<summary>2. How would you reduce training cost?</summary>
Managed Spot with checkpoints, right-size instances, early stopping, smaller data samples while iterating, Savings Plans for steady load, and efficient data formats.
</details>

<details>
<summary>3. Explain real-time, serverless, async and batch inference.</summary>
Real-time is an always-on low-latency endpoint. Serverless scales to zero and bills per request duration. Async queues requests for long or large jobs. Batch transform scores a dataset in S3 and stops.
</details>

<details>
<summary>4. How do you secure a SageMaker environment?</summary>
VPC-only mode with endpoints, least-privilege execution and user roles, KMS encryption, IAM Identity Center for users, private S3 access, CloudTrail logging, and approval gates in the Model Registry.
</details>

<details>
<summary>5. When would you choose Bedrock over SageMaker?</summary>
When a managed foundation model through an API satisfies the need, with little ML engineering, using prompts, RAG, guardrails or agents. Choose SageMaker for custom models, fine-tuning, hosting your own weights or special hardware control.
</details>

## 📚 Official docs

- [What is Amazon SageMaker AI?](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html)
- [SageMaker AI features](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis-features.html)
- [SageMaker AI pricing](https://aws.amazon.com/sagemaker/ai/pricing/)
- [SageMaker AI CLI reference](https://docs.aws.amazon.com/cli/latest/reference/sagemaker/)

## 🔗 Related topics

- Previous: [120-resilience-hub-and-backup-strategy](../../14-reliability-engineering/120-resilience-hub-and-backup-strategy/README.md)
- Next: [122-bedrock-and-generative-ai](../122-bedrock-and-generative-ai/README.md)
- Related: [124-ml-pipelines-and-mlops](../124-ml-pipelines-and-mlops/README.md), [125-pretrained-ai-services](../125-pretrained-ai-services/README.md), [044-s3](../../05-storage-and-databases/044-s3/README.md), [030-privatelink-and-vpc-endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)
