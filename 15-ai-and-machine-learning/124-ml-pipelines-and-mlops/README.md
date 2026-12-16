# 124. ML Pipelines and MLOps

> MLOps is DevOps for machine learning: automate data prep, training, testing, deployment and monitoring so models ship reliably. On AWS this is mostly SageMaker Pipelines plus a model registry.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Roughly $1-$5 for a tiny pipeline run (training and processing instances bill per second); delete endpoints right after

---

## 🧠 In plain English (real-world analogy)

Think of **a bakery that moves from one baker at home to a factory line**. At home, one baker follows a recipe in their head, and each loaf is slightly different. A factory writes the recipe down, measures the ingredients, tests every batch, labels each batch, and checks the shelf for stale bread.

| Bakery analogy | MLOps term |
|---|---|
| Written recipe with steps in order | **Pipeline** (a DAG of steps) |
| Ingredients and their quality check | **Data processing and validation** |
| Baking a batch | **Training job** |
| Taste test before shipping | **Evaluation step and approval gate** |
| Batch label with date and recipe version | **Model registry** and **lineage** |
| Delivery to shops | **Deployment** (endpoint) |
| Checking shelves for stale bread | **Monitoring and drift detection** |

> 💡 **Where the analogy breaks:** bread does not go stale by itself on the shelf because the world changed. A model does: customer behaviour shifts and a good model slowly turns bad. Monitoring is not optional.

---

## 🤔 Why does this exist?

- **Notebooks do not scale.** "It worked on my laptop" is not repeatable.
- **Models decay.** Data changes, so you must retrain and redeploy often.
- **Audit and trust:** regulators and teams ask "which data and code made this model?"
- **Handoffs fail.** Data scientists build, engineers deploy. A shared automated path removes friction.
- **Cost and speed:** automating removes manual steps and idle GPUs.

---

## ⚡ In one minute

- **MLOps = automation + versioning + monitoring** across the ML life cycle.
- On AWS the main tool is **Amazon SageMaker AI** (formerly just SageMaker): **Pipelines**, **Model Registry**, **Feature Store**, **Model Monitor**, **Clarify**, **managed MLflow**, **endpoints**.
- A pipeline is a **directed graph of steps**: process, train, evaluate, condition, register, deploy.
- Models go into a **registry** with versions and an **approval status** (for example `PendingManualApproval`, `Approved`).
- Deploy for **real-time**, **serverless**, **asynchronous** or **batch** inference.
- **Drift** (data or quality changes) triggers alerts and often retraining.
- Combine with **CodePipeline / GitHub Actions** for CI/CD of both code and models.
- Not every project needs this. Start simple, grow into it.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **ML life cycle** | Data, features, train, evaluate, deploy, monitor, repeat |
| **Pipeline** | An automated, ordered set of steps |
| **DAG** | Directed acyclic graph: steps with dependencies and no loops |
| **Training job** | A managed run that fits a model to data |
| **Processing job** | A managed run for data prep or evaluation |
| **Model artifact** | The saved model files (usually in S3, a `model.tar.gz`) |
| **Model Registry** | A catalog of model versions with metadata and approval status |
| **Model package group** | A named set of versions of one model |
| **Feature Store** | A shared store of computed input features (online and offline) |
| **Endpoint** | A hosted HTTPS API that serves predictions |
| **Drift** | Data or model quality changing from the training baseline |
| **Experiment** | A tracked run with parameters and metrics (for comparisons) |
| **Lineage** | The recorded chain from data and code to the model |
| **CI/CD/CT** | Continuous integration, delivery, and continuous training |
| **Shadow testing** | Sending live traffic copy to a new model without affecting users |

---

## 🟢 Level 1 - Beginner: the basics

### The ML life cycle in one picture

```mermaid
flowchart LR
    D["Raw data (S3)"] --> P["Process and clean"]
    P --> T["Train"]
    T --> E["Evaluate"]
    E -->|"good enough?"| R["Register model"]
    R --> A["Approve"]
    A --> DEP["Deploy endpoint"]
    DEP --> M["Monitor"]
    M -->|"drift or decay"| D
```

### How it works under the hood

SageMaker runs each step as a **managed container job** on instances it starts for you, then stops when done. That is why you pay only for the run time.

1. You write a script (for example Python with scikit-learn, XGBoost or PyTorch) or use a built-in algorithm container.
2. A **training job** starts instances, pulls your data from S3, runs the container, saves the model artifact to S3 and shuts down.
3. A **pipeline** is the same idea one level up: a service that runs steps in order, passes outputs of one step to the next, and records every run.
4. A **model registry** entry points to the artifact plus the inference container image and metrics.
5. An **endpoint** starts instances running the inference container, behind a load-balanced HTTPS API.

Why designed as jobs and containers: ML work is bursty. You may need 8 GPUs for 40 minutes then nothing. Ephemeral jobs match cost to use, and containers make runs reproducible.

### Do I need MLOps yet?

| Stage | Practical setup |
|---|---|
| Exploring | Notebook in SageMaker Studio, manual runs |
| One model in production | Script in Git, a training job, a registry entry, an alarm |
| Several models or a team | Full pipelines, approvals, monitoring, CI/CD |

### First hands-on: look at pipelines (small lab)

**Cost:** a few dollars at most; **Region:** `us-east-1`. We create nothing heavy; we inspect and then run a tiny sample.

**Console**
1. Open **Amazon SageMaker AI**, create a **Domain** if you do not have one (quick setup). Open **Studio**.
2. In Studio choose **Pipelines** and create from a template (for example the "model building" template), or open an AWS sample notebook for Pipelines.
3. Run the pipeline and watch the graph turn green step by step.

**CLI to inspect**

```bash
aws sagemaker list-pipelines --region us-east-1
aws sagemaker list-pipeline-executions --pipeline-name my-pipeline --region us-east-1
aws sagemaker list-model-package-groups --region us-east-1
```

✅ **You should see** a list of pipelines, executions with `PipelineExecutionStatus` (`Executing`, `Succeeded`, `Failed`), and registered model groups once a run has registered something.

**What just happened?** Studio built a pipeline definition (a JSON graph), SageMaker Pipelines launched each step as a job, and the final step wrote a model version to the registry.

---

## 🟡 Level 2 - Practitioner: using it for real

### Building blocks

| Component | What it does | Notes |
|---|---|---|
| **SageMaker Pipelines** | Orchestrates ML steps (processing, training, tuning, condition, register, transform, callback, Lambda, and more) | Python SDK defines the DAG; it is serverless to you |
| **Model Registry** | Versions, metrics, approval status, deployment info | The handoff point between data science and ops |
| **Feature Store** | Reuse features; online store for low latency, offline store (S3) for training | Avoids train/serve mismatch |
| **Experiments / managed MLflow** | Track parameters and metrics, compare runs | Managed MLflow tracking servers are available in SageMaker AI |
| **Clarify** | Bias detection and explainability | Run before and after training |
| **Model Monitor** | Detects data quality, model quality, bias and attribution drift on endpoints | Compares live data to a baseline |
| **Hyperparameter tuning** | Automatic model tuning jobs | Controls cost with max jobs |
| **Debugger / Profiler** | Find training bottlenecks | Useful for expensive GPU runs |
| **Projects / templates** | CI/CD scaffolding (CodePipeline or Git-based) | Quick start for teams |

### A pipeline in code (shape only)

```python
from sagemaker.workflow.pipeline import Pipeline
from sagemaker.workflow.steps import ProcessingStep, TrainingStep
from sagemaker.workflow.condition_step import ConditionStep
from sagemaker.workflow.conditions import ConditionGreaterThanOrEqualTo
from sagemaker.workflow.parameters import ParameterString

input_data = ParameterString(name="InputData", default_value="s3://my-bucket-123/raw/")
# step_process -> step_train -> step_eval are defined with your scripts/estimators
cond = ConditionGreaterThanOrEqualTo(left=eval_accuracy, right=0.85)
step_cond = ConditionStep(name="CheckAccuracy", conditions=[cond],
                          if_steps=[step_register], else_steps=[])
pipeline = Pipeline(name="my-pipeline", parameters=[input_data],
                    steps=[step_process, step_train, step_eval, step_cond])
pipeline.upsert(role_arn="arn:aws:iam::123456789012:role/SageMakerPipelineRole")
pipeline.start()
```

Key idea: the **condition step** is your quality gate. A model below the threshold never reaches the registry.

### Deployment options

| Mode | How it works | Choose when |
|---|---|---|
| **Real-time endpoint** | Always-on instances behind an API | Low latency, steady traffic |
| **Serverless inference** | Scales to zero, cold starts | Spiky, small models |
| **Asynchronous inference** | Queue requests, results to S3 | Large payloads, long jobs |
| **Batch transform** | Run over a dataset, then stop | Offline scoring |
| **Multi-model endpoint** | Many models share one fleet | Many small models, lower cost |
| **Inference components** | Pack several models/containers with per-model resources | Mixed workloads on one endpoint |

Deployment safety: use **blue/green** with traffic shifting (all-at-once, canary or linear) and **auto rollback** on CloudWatch alarms. **Shadow tests** compare a new variant to production using a copy of live traffic.

### Scenario 1: retrain weekly with a gate

1. EventBridge schedule (weekly) starts the pipeline.
2. Processing step reads fresh data from S3.
3. Training step produces a model.
4. Evaluation step writes `evaluation.json` to S3.
5. Condition: accuracy at least the current production model's metric.
6. If pass, register as `PendingManualApproval`.
7. A reviewer flips it to `Approved`; an EventBridge rule on that status change triggers deployment.

```bash
aws sagemaker update-model-package --region us-east-1 \
  --model-package-arn arn:aws:sagemaker:us-east-1:123456789012:model-package/my-group/3 \
  --model-approval-status Approved
```

### Scenario 2: drift alert

Enable **data capture** on the endpoint (writes request/response samples to S3), create a baseline from training data, schedule a **monitoring schedule** hourly or daily. When a feature's distribution moves beyond constraints, Model Monitor reports violations and emits CloudWatch metrics, so an alarm can notify you or start the retraining pipeline.

### Scenario 3: CI/CD for models

| Trigger | Action |
|---|---|
| Code change in Git (pull request) | Unit tests, a small training run on sample data |
| Merge to main | Pipeline update and execution in a staging account |
| Model approved | Deploy to staging endpoint, run tests, promote to production account with manual approval |

Use separate AWS accounts for dev, staging and prod, with the model registry shared cross-account, and GitHub OIDC or CodePipeline for the automation (no long-lived keys).

### Integrations

| With | Role |
|---|---|
| **S3** | Data, artifacts, captured traffic |
| **ECR** | Custom training and inference container images |
| **IAM** | Execution roles for jobs and pipelines |
| **EventBridge** | Triggers on schedules or status changes |
| **CodePipeline / CodeBuild / GitHub Actions** | CI/CD |
| **Step Functions** | Alternative orchestrator for mixed (non-ML) workflows |
| **CloudWatch** | Training metrics, endpoint metrics, alarms |
| **Glue / Athena / EMR** | Data preparation upstream |
| **VPC and KMS** | Private networking and encryption of jobs and artifacts |

### Pricing model basics

| What | Charged by |
|---|---|
| Studio notebooks / apps | Instance hours while running |
| Processing and training jobs | Instance seconds for the job duration |
| Endpoints | Instance hours while up, even with no traffic (serverless: per request and compute time) |
| Pipelines orchestration | Generally no extra charge for the orchestration itself; you pay the jobs |
| Feature Store | Reads, writes and storage |
| Model Monitor | The processing jobs it runs |
| Managed MLflow | Tracking server hours and storage |

Savings: **Managed Spot Training** (large discount, can be interrupted, use checkpoints), Savings Plans for SageMaker usage, right-sizing instances, stopping idle notebooks and deleting idle endpoints.

### Troubleshooting

| Error or symptom | Cause | Fix |
|---|---|---|
| `ResourceLimitExceeded` for an instance type | Account quota for that type is 0 | Request a quota increase in Service Quotas (for example `ml.p3.2xlarge for training job usage`) |
| `ClientError: AccessDenied` on S3 | Execution role lacks bucket access | Add least-privilege S3 permissions to the role |
| Training `Failed` with `AlgorithmError` | Bug in your script or bad data | Read the job's CloudWatch log stream |
| Pipeline step cached unexpectedly | Step caching reused earlier results | Disable caching or change inputs |
| Endpoint `Failed` health check | Container does not answer `/ping` correctly | Fix the inference container |
| Pipeline condition always false | Wrong JSON path to the metric | Inspect `evaluation.json` and the property file path |

---

## 🔴 Level 3 - Architect: designing with it

### Maturity levels

| Level | Description | Typical tools |
|---|---|---|
| 0 | Manual notebooks | Studio |
| 1 | Automated training pipeline, manual deploy | Pipelines + registry |
| 2 | CI/CD for pipeline code and automated deploy | CodePipeline or GitHub Actions + Pipelines |
| 3 | Automated retraining on drift, canary rollout, full lineage | Model Monitor + EventBridge + blue/green |

### Multi-account reference

```mermaid
flowchart LR
    subgraph Dev["Dev account"]
      N["Notebooks and experiments"]
    end
    subgraph Tool["Shared tooling account"]
      G["Git + CI/CD"] --> PL["Pipelines"]
      PL --> REG["Model Registry"]
    end
    subgraph Stg["Staging account"]
      SE["Staging endpoint"]
    end
    subgraph Prod["Prod account"]
      PE["Prod endpoint + Model Monitor"]
    end
    N --> G
    REG --> SE
    SE -->|"tests pass + approval"| PE
    PE -->|"drift alarm"| PL
```

Why this layout: it limits blast radius, separates duties (data scientists cannot push to prod), and gives auditors one registry as the single source of truth.

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| SageMaker Pipelines | Native, ML-specific steps, lineage, serverless | AWS-specific SDK | Default on AWS |
| Step Functions | Mixed non-ML workflow, broad integrations | Less ML metadata | Orchestrating ML inside bigger workflows |
| Airflow (MWAA) | Team already uses it, rich ecosystem | Environment cost, more to run | Existing Airflow estate |
| Kubeflow / Argo on EKS | Portable, Kubernetes native | You run the platform | Multi-cloud or platform-team shops |
| Real-time endpoint | Lowest latency | Always-on cost | Steady online traffic |
| Serverless / async / batch | Cost-efficient for spiky or offline | Cold starts, delay | Bursty or non-interactive |

### HA, DR and SLA

- Run endpoints across at least **2 instances in different AZs** for availability; a single instance is a single point of failure.
- Artifacts live in S3 (highly durable); version the bucket and replicate cross-Region for DR.
- Keep infrastructure and pipeline definitions in IaC, so a second Region can be rebuilt; replicate the model registry (package versions can be copied via artifact and image replication).
- Define a **fallback**: previous model version, a rules-based default, or cached predictions if the endpoint is down.
- Check the SageMaker SLA page for current commitments.

### Security and IAM

- **Separate roles:** one for pipeline execution, one for jobs, one for deployment. Scope S3, ECR, KMS and logs.
- **Network:** run jobs and endpoints in a VPC with no internet access (network isolation), using VPC endpoints for S3, ECR, CloudWatch and SageMaker API.
- **Encryption:** KMS keys for S3 data, volumes and endpoint storage.
- **Supply chain:** scan and pin container images in ECR; sign or review registry approvals; limit who can set `Approved`.
- **Data governance:** use Lake Formation or table-level controls for training data; keep PII out of features where possible.
- **Responsible AI:** document model cards, check bias with Clarify, and keep lineage for audits.

### Cost levers

Spot training with checkpoints, smaller or Graviton instances for CPU inference, multi-model endpoints, serverless inference for sporadic traffic, auto scaling endpoints on `InvocationsPerInstance`, scheduled shutdown of notebooks, step caching to skip repeated work, and retiring unused model versions and endpoints.

### Quotas and limits

Instance-type quotas for training, processing and endpoints (often 0 for GPU types in a new account), max concurrent jobs, pipeline step counts, and payload and timeout limits per endpoint mode are all documented per Region. Request increases early because approvals can take days for GPU instances.

### When NOT to build full MLOps

- A single model refreshed twice a year by one person.
- Exploratory research with no production use.
- When a managed AI service or a Bedrock model already solves the task (see [Bedrock](../122-bedrock-and-generative-ai/README.md) and [pretrained AI services](../125-pretrained-ai-services/README.md)).

### Equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| SageMaker Pipelines | Vertex AI Pipelines | Azure Machine Learning pipelines |
| Model Registry | Vertex AI Model Registry | Azure ML model registry |
| Feature Store | Vertex AI Feature Store | Azure ML managed feature store |
| Model Monitor | Vertex AI Model Monitoring | Azure ML data drift monitoring |

### Anti-patterns

- Deploying straight from a notebook with no registry or approval.
- No monitoring, so drift is discovered by angry customers.
- Training and serving use different feature logic (training-serving skew). Use shared feature code or a Feature Store.
- Endpoints left running over weekends.
- One account for everything, with data scientists holding prod admin rights.
- Retraining on a schedule with no quality gate, so a bad data week ships a bad model.

---

## 🌍 Real-world example

**Scenario:** a delivery company predicts parcel delay risk.

```mermaid
flowchart LR
    S3[("Weekly data in S3")] --> PR["Process"]
    PR --> TR["Train (Spot)"]
    TR --> EV["Evaluate"]
    EV --> GATE{"AUC at least 0.82?"}
    GATE -->|"yes"| REG["Register: PendingManualApproval"]
    GATE -->|"no"| STOP["Stop and notify"]
    REG --> APP["Ops approves"]
    APP --> BG["Blue/green deploy, canary 10%"]
    BG --> MON["Model Monitor + alarms"]
```

- **Before:** one data scientist retrained by hand about every 3 months and sent files by email. Accuracy fell silently between runs.
- **After:** a weekly pipeline. Training takes about 40 minutes on a modest instance using Spot, costing roughly the price of a few cups of coffee. The endpoint runs 2 small instances in two AZs.
- **Safety:** the AUC gate stopped one bad run when a source table had missing columns. Canary deployment at 10% for an hour with an alarm on error rate gives automatic rollback.
- **Monitoring:** Model Monitor flagged a seasonal shift in delivery distances, triggering a retrain two weeks earlier than the old calendar would have.

---

## 🧹 Clean up

Endpoints and notebooks are the usual cost leaks.

```bash
# Delete an endpoint, its config and model (replace names)
aws sagemaker delete-endpoint --endpoint-name my-endpoint --region us-east-1
aws sagemaker delete-endpoint-config --endpoint-config-name my-endpoint-config --region us-east-1
aws sagemaker delete-model --model-name my-model --region us-east-1

# Delete a pipeline
aws sagemaker delete-pipeline --pipeline-name my-pipeline --region us-east-1
```

- In **Studio**, shut down running apps and notebook instances.
- Delete monitoring schedules (`aws sagemaker delete-monitoring-schedule --monitoring-schedule-name my-schedule`).
- Delete the SageMaker Domain and its EFS storage if you created it only for practice.
- Empty test S3 buckets and delete any managed MLflow tracking server.

---

## ⚠️ Common mistakes

| Mistake | Fix |
|---|---|
| Leaving endpoints running | Set alarms or schedules; delete after tests |
| GPU quota is 0 | Request increase before the workshop |
| No evaluation gate | Add a condition step |
| No baseline for monitoring | Build from training data |
| Training-serving skew | Share feature code or use Feature Store |
| Overly broad execution role | Scope per job |
| Manual deployment from notebooks | Use registry approval plus CI/CD |

---

## ✅ Check yourself

**Beginner**

1. What does MLOps automate?
2. What is the model registry for?
3. Why do models need monitoring after deployment?

**Architect**

4. Design a safe path from training to production across accounts.
5. How do you cut inference cost for 200 small models with low traffic each?

<details>
<summary>Answers</summary>

1. Data prep, training, evaluation, deployment and monitoring, so they are repeatable.
2. It versions models with metrics and approval status, giving a controlled handoff and audit trail.
3. The real world changes (drift), so accuracy can fall even though the code did not.
4. Pipeline in a tooling account writes to a registry; an approval gate; staging endpoint tests; promotion to prod with canary and alarm-based rollback; separate roles and accounts.
5. Multi-model endpoints or inference components, or serverless inference if the traffic is spiky.
</details>

---

## 🎤 Interview questions

<details>
<summary>1. What is the difference between DevOps and MLOps?</summary>
MLOps adds data and model versioning, retraining, evaluation gates and drift monitoring, because behaviour depends on data as well as code.
</details>

<details>
<summary>2. What is training-serving skew?</summary>
Features computed differently in training and in production, giving worse live accuracy. Fix with shared feature logic or a feature store.
</details>

<details>
<summary>3. How do you roll out a new model safely?</summary>
Registry approval, staging tests, shadow test, blue/green canary or linear shifting, and automatic rollback on alarms.
</details>

<details>
<summary>4. Real-time, serverless, async or batch inference?</summary>
Real-time for steady low latency, serverless for spiky small models, async for large or slow requests, batch for offline scoring.
</details>

<details>
<summary>5. How do you control ML cost?</summary>
Spot training, right-size instances, auto scaling, multi-model endpoints, deleting idle resources and using Savings Plans for steady use.
</details>

---

## 📚 Official docs

- [Amazon SageMaker AI documentation](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html)
- [SageMaker Pipelines](https://docs.aws.amazon.com/sagemaker/latest/dg/pipelines.html)
- [SageMaker Model Registry](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html)
- [SageMaker Model Monitor](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html)
- [SageMaker pricing](https://aws.amazon.com/sagemaker/pricing/)

---

## 🔗 Related topics

- Previous: [123 RAG with Bedrock Knowledge Bases](../123-rag-with-bedrock-knowledge-bases/README.md)
- Next: [125 Pretrained AI services](../125-pretrained-ai-services/README.md)
- Related: [121 SageMaker overview](../121-sagemaker-overview/README.md)
- Related: [CodePipeline and CodeDeploy](../../09-cicd/085-codepipeline-and-codedeploy/README.md)
- Related: [GitHub Actions with OIDC](../../09-cicd/086-github-actions-with-oidc/README.md)
- Related: [EventBridge](../../07-serverless-event-driven/074-eventbridge/README.md)
