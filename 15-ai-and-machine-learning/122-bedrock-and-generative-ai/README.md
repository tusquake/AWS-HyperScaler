# 122. Bedrock and Generative AI

> Amazon Bedrock gives you many foundation models (text, image, embeddings) through one managed API, with no servers to run. Use it to add chat, summaries, extraction and agents to your apps.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free to read; a few test prompts cost cents (pay per token). Check the Bedrock pricing page.

---

## 🧠 In plain English (real-world analogy)

Think of **a talent agency with a huge roster of expert freelancers**. You do not hire, house or train each expert. You call the agency, describe the job, pick an expert (or let the agency suggest one), and pay per job done. The agency also has house rules (no leaking secrets, no rude replies) that apply to every expert.

| Agency analogy | Bedrock term |
|---|---|
| The agency | **Amazon Bedrock** |
| Each freelancer expert | A **foundation model** (FM) from a provider (Anthropic, Amazon, Meta, Mistral, and others) |
| Writing the job brief | The **prompt** |
| The single phone number for all experts | The **Converse API** |
| Pay per word of brief and reply | **Token** pricing |
| House rules posted at the door | **Guardrails** |
| An expert who can also run errands (call your systems) | **Agents** |
| Reference library the expert can read before answering | **Knowledge Bases** (see the RAG topic) |

> 💡 **Where the analogy breaks:** a human expert understands your job. A model predicts likely next words. It can sound confident and be wrong ("hallucination"). You must design for that.

---

## 🤔 Why does this exist?

- **Running large models yourself is hard.** They need expensive GPUs, scaling, patching and tuning.
- **Model choice changes fast.** A single API lets you swap models without rewriting the app.
- **Enterprise needs:** your prompts and data must stay private, encrypted and governed (IAM, VPC, logging).
- **Safety:** companies need filters for harmful content, personal data and off-topic answers.
- **Pay for use:** no idle GPU bill; you pay per token (or reserve capacity for steady loads).

---

## ⚡ In one minute

- **Bedrock = managed access to foundation models** through APIs in your AWS account.
- Main APIs: **Converse / ConverseStream** (chat style, same shape for all models) and **InvokeModel** (model-specific raw body).
- You pay **per input and output token** (on-demand), or buy **Provisioned Throughput** for steady load.
- Extras: **Guardrails**, **Knowledge Bases** (RAG), **Agents**, **Flows**, **fine-tuning/customization**, **batch inference**, **model evaluation**.
- Your prompts are **not used to train the base models** and stay in your account's control (check the data protection page).
- Model names, versions and regional availability change often. Always look up the live list.
- Runtime client name is `bedrock-runtime`; the control plane client is `bedrock`.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Foundation model (FM)** | A very large pre-trained model that can do many tasks |
| **LLM** | Large language model, an FM that works on text |
| **Token** | A chunk of text (about 3 to 4 English characters). Billing and limits count tokens |
| **Prompt** | The instructions and input you send |
| **System prompt** | Standing instructions ("You are a polite support bot") |
| **Context window** | Max tokens the model can read at once (input plus output) |
| **Inference** | Running the model to get an answer |
| **Temperature / top-p** | Settings controlling randomness. Lower = steadier |
| **Embedding** | A list of numbers that captures meaning, used for search |
| **Hallucination** | A confident but false answer |
| **RAG** | Retrieval-Augmented Generation: fetch your documents first, then answer from them |
| **Guardrail** | A configurable filter on inputs and outputs |
| **Inference profile** | A named route to a model, including cross-Region profiles that spread load |
| **Provisioned Throughput** | Reserved model capacity billed per hour |
| **Agent** | A model that plans steps and calls tools (APIs, Lambda) to finish a goal |

---

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

You never see the GPUs. AWS (and the model provider's weights, hosted by AWS) runs the model in a shared, managed fleet. Your request travels like this:

```mermaid
flowchart LR
    App["Your app / SDK / CLI"] -->|"IAM-signed HTTPS"| RT["bedrock-runtime endpoint"]
    RT --> G["Guardrail (optional)"]
    G --> M["Foundation model"]
    M --> G2["Guardrail on output (optional)"]
    G2 --> App
    RT -.-> L["CloudWatch metrics and optional invocation logs"]
```

Step by step:

1. Your code signs the request with IAM credentials (like any AWS API call).
2. You send a **model ID**, **messages** and **inference settings**.
3. The text is split into **tokens**. The model reads them all and then produces new tokens one at a time, each guessed from what came before.
4. Generation stops at a stop token or the max tokens you set.
5. You are billed for input tokens plus output tokens.

Why designed this way: models are stateless. **Bedrock does not remember earlier chats.** Every call must resend the conversation history you want the model to see. That is why the context window and token cost matter.

### Model families (examples, check the live list)

| Family | Typical use |
|---|---|
| **Amazon Nova** (text, multimodal, image, video) | Low-cost general tasks; AWS-built |
| **Anthropic Claude** | Strong reasoning, coding, long documents |
| **Meta Llama** | Open-weight option |
| **Mistral** | Efficient text models |
| **Amazon Titan / Nova embeddings, Cohere embed** | Turn text into embeddings for search |
| **Stability AI and others** | Image generation |

Availability differs per Region. Some providers (for example Anthropic) may ask you to submit a short use-case form the first time. Serverless models are now generally enabled by default in an account when permitted by IAM and AWS Marketplace permissions; verify in the Bedrock console under **Model catalog**.

### Ways to use it

| Way | When |
|---|---|
| Console **Playground** | Try prompts with no code |
| **Converse API** | Default for new apps (same shape for all chat models, supports tools and streaming) |
| **InvokeModel** | Needed for some models (image generation, embeddings) with a provider-specific JSON body |
| **Agents / Flows / Knowledge Bases** | Higher-level building blocks |

### First hands-on: one prompt

**Cost:** cents. **Region:** `us-east-1` (assumed everywhere below).

**Console**
1. Open Amazon Bedrock, choose **Playgrounds > Chat**.
2. Pick a small model (for example an Amazon Nova model).
3. Type: "Explain what an S3 bucket is to a 10 year old in 3 sentences."

**CLI** (model IDs change; list them first)

```bash
aws bedrock list-foundation-models --region us-east-1 \
  --by-output-modality TEXT \
  --query "modelSummaries[].modelId" --output text

aws bedrock-runtime converse --region us-east-1 \
  --model-id amazon.nova-lite-v1:0 \
  --messages '[{"role":"user","content":[{"text":"Explain an S3 bucket to a 10 year old in 3 sentences."}]}]' \
  --inference-config '{"maxTokens":200,"temperature":0.3}'
```

Some newer models require an **inference profile ID** (for example prefixed with `us.`) instead of the bare model ID. If you see that error, list profiles with `aws bedrock list-inference-profiles` and use the ID shown.

✅ **You should see** JSON with `output.message.content[0].text`, a `stopReason` of `end_turn`, and a `usage` block listing `inputTokens` and `outputTokens`.

**Common first errors**

| Error | Meaning and fix |
|---|---|
| `AccessDeniedException` ... not authorized to perform `bedrock:InvokeModel` | Your IAM identity lacks permission. Add an allow for `bedrock:InvokeModel` (Converse uses the same permission) on the model ARN |
| `ValidationException: on-demand throughput isn't supported` | Use an inference profile ID instead of the base model ID |
| `ResourceNotFoundException` / model not available | Model not offered in this Region, or the ID is wrong |
| `ThrottlingException` | You hit your tokens-per-minute or requests-per-minute quota. Retry with backoff or request a quota raise |

**What just happened?** Your CLI made a signed call to the `bedrock-runtime` service. The model produced tokens, Bedrock counted them, and you will be billed for them. Nothing was stored for later; the next call starts blank.

### Python (boto3) example

```python
import boto3
br = boto3.client("bedrock-runtime", region_name="us-east-1")
resp = br.converse(
    modelId="amazon.nova-lite-v1:0",
    system=[{"text": "You are a concise cloud tutor."}],
    messages=[{"role": "user", "content": [{"text": "What is a VPC?"}]}],
    inferenceConfig={"maxTokens": 300, "temperature": 0.2},
)
print(resp["output"]["message"]["content"][0]["text"])
print(resp["usage"])
```

---

## 🟡 Level 2 - Practitioner: using it for real

### Prompting that works

| Technique | What to do |
|---|---|
| **Be specific** | State role, task, format and length |
| **Give examples (few-shot)** | Show 2-3 input/output pairs |
| **Ask for structure** | "Reply as JSON with keys: sentiment, reason" |
| **Separate data from instructions** | Wrap user text in tags so injected text is less likely to be obeyed |
| **Lower temperature** | For extraction and classification use 0 to 0.3 |
| **Set max tokens** | Caps cost and runaway answers |

### Core features

| Feature | What it does | Notes |
|---|---|---|
| **Streaming (`ConverseStream`)** | Sends tokens as they are made | Better user experience for chat |
| **Tool use (function calling)** | Model asks your code to call a function, you run it and send results back | The base of agents |
| **Multimodal input** | Send images or documents with text (on supporting models) | Check per-model limits |
| **Guardrails** | Content filters, denied topics, word filters, sensitive information (PII) filters, contextual grounding checks | Create once, apply by ID to any Converse call or via the ApplyGuardrail API |
| **Knowledge Bases** | Managed RAG over your documents | See [RAG with Bedrock Knowledge Bases](../123-rag-with-bedrock-knowledge-bases/README.md) |
| **Agents** | Model plans, calls action groups (Lambda or API schema) | Good for multi-step tasks; test hard for loops and cost |
| **Prompt management / Flows** | Version prompts, build visual workflows | Helps teams govern prompts |
| **Model customization** | Fine-tuning, continued pre-training, distillation on supported models | Try prompting and RAG first |
| **Batch inference** | Process many prompts from S3 at a reduced price versus on-demand | For non-urgent jobs |
| **Model evaluation** | Compare models and prompts with metrics or human review | Use before choosing a model |
| **Prompt caching** | Reuse a long repeated prefix at lower cost and latency (supported models) | Great for big system prompts |

Newer agent-focused services (for example Amazon Bedrock AgentCore, a runtime and tooling layer for hosting agents) keep evolving. Check the docs for current scope.

### Scenario 1: support-ticket summaries

A helpdesk tool sends each new ticket (about 600 tokens) to a small, cheap model with a prompt: "Summarize in 2 sentences and tag urgency as low/medium/high. Reply as JSON." Temperature 0.1.

- Per ticket: roughly 800 input plus 100 output tokens.
- At 10,000 tickets a month that is about 8M input and 1M output tokens. Multiply by the current per-token prices on the pricing page to forecast the bill. Small models usually keep this in the low tens of dollars; large models cost many times more.

### Scenario 2: safe public chatbot with Guardrails

1. Create a guardrail in the console (**Bedrock > Guardrails**): block hate/violence, deny the topic "legal advice", mask emails and phone numbers.
2. Pass it on every call:

```bash
aws bedrock-runtime converse --region us-east-1 \
  --model-id amazon.nova-lite-v1:0 \
  --messages '[{"role":"user","content":[{"text":"My email is a@b.com, can I sue my landlord?"}]}]' \
  --guardrail-config '{"guardrailIdentifier":"gr-abc123example","guardrailVersion":"1"}'
```

(Use your real guardrail ID and a published version number.) ✅ You should see `stopReason: guardrail_intervened` and your configured blocked message.

### Scenario 3: tool use skeleton

```python
tools = {"tools": [{"toolSpec": {
  "name": "get_order_status",
  "description": "Look up an order by id",
  "inputSchema": {"json": {"type": "object",
     "properties": {"order_id": {"type": "string"}},
     "required": ["order_id"]}}}}]}
resp = br.converse(modelId=MODEL, messages=msgs, toolConfig=tools)
if resp["stopReason"] == "tool_use":
    # find the toolUse block, run your function, then send a toolResult message back
    pass
```

The model never runs your code. It only asks. Your code decides whether to run it. That is your security checkpoint.

### Integrations

| With | How |
|---|---|
| **Lambda / API Gateway** | Serverless backend for chat or summarization APIs |
| **S3** | Batch inference input/output, documents for knowledge bases |
| **Step Functions** | Orchestrate multi-step AI workflows with retries (direct Bedrock integration) |
| **CloudWatch** | Invocation metrics (count, latency, tokens, throttles) |
| **CloudTrail** | Audit who called Bedrock APIs |
| **VPC endpoints (PrivacyLink)** | Reach `bedrock-runtime` without the internet |
| **KMS** | Customer-managed keys for customizations, knowledge bases, agents |

### Logging and monitoring

- Turn on **model invocation logging** (Bedrock settings) to send prompts and responses to CloudWatch Logs and/or S3. This stores sensitive text, so encrypt it and restrict access.
- Watch metrics: `Invocations`, `InvocationLatency`, `InputTokenCount`, `OutputTokenCount`, `InvocationThrottles`, `InvocationClientErrors`.
- Set a Budget alert; token spend scales with traffic.

### Pricing model basics

| Mode | You pay for | Choose when |
|---|---|---|
| **On-demand** | Input and output tokens (images/video per unit for some models) | Starting, spiky, unknown load |
| **Batch** | Tokens at a discount, results later | Bulk, not urgent |
| **Provisioned Throughput** | Model units per hour with a commitment option | Steady high traffic, or required for some custom models |
| **Service tiers / priority options** | Different latency and price levels on supported models | Tune cost versus speed |
| **Guardrails, Knowledge Bases, Agents** | Extra per-use charges (text units, vector store, underlying model tokens) | Remember the whole chain, not just the model |

Levers: use the smallest model that passes your tests, shorten prompts, cap output tokens, cache repeated prefixes, batch offline work.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Throttling at low traffic | New account quotas are small | Open Service Quotas, request an increase; use cross-Region inference profiles |
| Answers cut off mid-sentence | `maxTokens` too low | Raise it |
| Wrong or invented facts | Model has no source | Add RAG, lower temperature, ask it to say "I don't know" |
| High latency | Large model or long prompt | Stream, smaller model, trim context |
| Model not listed | Region or access issue | Switch Region or check Model catalog |

---

## 🔴 Level 3 - Architect: designing with it

### Design patterns

```mermaid
flowchart TB
    U["Users"] --> AG["API Gateway + auth (Cognito)"]
    AG --> L["Lambda orchestrator"]
    L --> GR["Guardrails"]
    L --> KB["Knowledge Base (RAG)"]
    L --> FM["Bedrock model (via inference profile)"]
    L --> T["Tools: Lambda / internal APIs"]
    L --> DDB["DynamoDB: chat history"]
    FM --> CW["CloudWatch + invocation logs"]
```

| Pattern | Idea | Trade-off |
|---|---|---|
| **Prompt-only** | One call, good prompt | Cheapest, fastest; limited to what the model knows |
| **RAG** | Fetch your data, then answer | Fresh and sourced; needs a good retrieval pipeline |
| **Agent** | Model plans and calls tools | Flexible; harder to test and bound in cost |
| **Workflow with LLM steps** | Step Functions calls the model at fixed points | Predictable and auditable; less flexible |
| **Router / cascade** | Cheap model first, escalate hard cases to a big one | Saves money; needs a quality check |
| **Fine-tuned model** | Customize on your data | Fixed style or domain gains; needs data, cost and maintenance |

### Choosing an approach

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Bedrock on-demand | No ops, pay per token | Quotas, variable latency | Most workloads |
| Bedrock Provisioned Throughput | Stable latency, reserved capacity | Hourly cost even idle | Steady, high, latency-sensitive |
| SageMaker endpoint hosting your own model | Full control, custom models | You run capacity and scaling | Unsupported or tightly tuned models |
| Pretrained AI services (Textract, Comprehend...) | Cheaper and deterministic for narrow tasks | Narrow | See [pretrained AI services](../125-pretrained-ai-services/README.md) |
| Third-party API directly | Newest models first sometimes | Data leaves AWS governance | Rare, with legal review |

### HA, DR and SLA

- Bedrock is a Regional service. Use **cross-Region inference profiles** to spread load across Regions in a geography and absorb throttling; data stays within the profile's geography (confirm in docs for compliance needs).
- For hard multi-Region DR, deploy the app in two Regions and fail over at Route 53. Knowledge bases and guardrails are per Region, so replicate their definitions with IaC and re-sync data sources.
- Treat the model call like any dependency: timeouts, retries with jitter, circuit breaker, and a graceful fallback (cached answer, smaller model, "try later").
- Check the Bedrock SLA page for the current commitment.

### Security and IAM

- **Least privilege:** allow `bedrock:InvokeModel` and `bedrock:InvokeModelWithResponseStream` only on the specific model or inference profile ARNs your app needs.
- **Prompt injection:** attackers hide instructions in user text or documents ("ignore previous rules"). Defences: guardrails, separate system prompt and data, least-privilege tools, human approval for risky actions, never give the model credentials.
- **Data:** do not put secrets in prompts. Mask PII with guardrails. Encrypt logs with KMS.
- **Network:** interface VPC endpoint plus endpoint policy; deny internet egress for sensitive workloads.
- **Governance:** use SCPs to restrict which Regions and models teams may use; tag and attribute costs with application inference profiles.
- **Compliance:** Bedrock is in scope for many programs; check AWS Artifact and the compliance page for yours.

### Cost levers

Smaller model, prompt trimming, prompt caching, batch mode, output caps, caching whole answers (DynamoDB/ElastiCache) for repeated questions, routing, deleting unused provisioned throughput (it bills hourly until removed).

### Quotas and limits to know

| Item | Reality |
|---|---|
| Requests and tokens per minute | Per model, per Region, adjustable via Service Quotas; new accounts start low |
| Max input size | Limited by the model's context window |
| Provisioned Throughput | Needs commitment choice and may need a quota request |
| Agent / Knowledge Base counts | Account-level limits; see Bedrock quotas page |

Exact numbers change. Read the Bedrock quotas page instead of trusting a table copied from a blog.

### When NOT to use it

- Exact math, strict rules, or compliance decisions that must be 100% repeatable: use code.
- Narrow, well-solved tasks (OCR, language detection): a pretrained AI service is cheaper and more predictable.
- When you cannot tolerate occasional wrong answers and have no human check.

### Equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| Bedrock | Vertex AI (Model Garden, Gemini API) | Azure AI Foundry / Azure OpenAI |
| Guardrails | Model Armor / safety filters | Azure AI Content Safety |
| Knowledge Bases | Vertex AI Search / RAG Engine | Azure AI Search |

### Anti-patterns

- Choosing the biggest model "to be safe" without an evaluation.
- No guardrails or logging on a public bot.
- Letting an agent call destructive tools without approval.
- Assuming the model remembers earlier chats.
- Copying one hardcoded model ID everywhere; models are retired and replaced, so keep IDs in config.
- No quotas planned before a launch day.

---

## 🌍 Real-world example

**Scenario:** an online retailer adds an assistant to its help center.

```mermaid
flowchart LR
    C["Customer chat"] --> A["API Gateway"]
    A --> F["Lambda"]
    F -->|"retrieve policies"| K["Knowledge Base"]
    F -->|"generate answer"| M["Bedrock model"]
    F -->|"order lookup tool"| O["Orders API"]
    M --> GR["Guardrail"]
    GR --> C
```

- **Load:** 50,000 chats a month, about 6 turns each, roughly 1,500 input tokens per turn after adding retrieved text.
- **Math:** 50,000 x 6 x 1,500 = 450M input tokens a month. Output maybe 100M. Costs are dominated by input, so trimming retrieved chunks and caching the system prompt saves the most.
- **Reasoning:** a small model handles 85% of simple questions; a router sends hard or angry cases to a larger model, and refund actions need a human click. Guardrails block off-topic and mask card numbers. Invocation logs go to a locked-down S3 bucket for quality review.
- **Result:** average resolution without a human rises, with a Budget alert on token spend and a dashboard for throttles and latency.

---

## 🧹 Clean up

On-demand calls leave nothing running. Remove what you created:

```bash
# Delete a test guardrail (replace the ID)
aws bedrock delete-guardrail --guardrail-identifier gr-abc123example --region us-east-1
```

- Delete any **Provisioned Throughput** in the console (it bills every hour until removed).
- Delete test agents, knowledge bases and their vector stores (they cost while they exist).
- Turn off invocation logging, or delete the log group and S3 objects if you logged test prompts.

---

## ⚠️ Common mistakes

| Mistake | Fix |
|---|---|
| Believing outputs are always true | Ground with RAG, validate, add human review |
| Not resending chat history | Store history and send it each turn |
| Hardcoding old model IDs | Read from config; track deprecations |
| Leaving Provisioned Throughput on | Delete after tests |
| Logging prompts without protection | Encrypt and restrict access |
| Giving agents broad IAM | Scope each tool tightly |
| Ignoring token cost of long prompts | Trim, cache, summarize history |

---

## ✅ Check yourself

**Beginner**

1. What is a token and why does it matter?
2. Does Bedrock remember your previous conversation?
3. Which API gives one request shape across many chat models?

**Architect**

4. How would you reduce Bedrock cost by 60% without hurting quality?
5. How do you defend an agent against prompt injection?

<details>
<summary>Answers</summary>

1. A chunk of text the model reads or writes. You pay per token and context limits are in tokens.
2. No. Each call is independent; you resend the history.
3. The Converse API (and ConverseStream).
4. Measure with an evaluation set, then: smaller model for easy cases (router), shorter prompts, prompt caching, batch mode for offline work, output caps, answer caching.
5. Treat all model output and retrieved text as untrusted. Use guardrails, least-privilege tools, argument validation in code, human approval for risky actions, and never place credentials in prompts.
</details>

---

## 🎤 Interview questions

<details>
<summary>1. What is Amazon Bedrock?</summary>
A managed service giving API access to several providers' foundation models, plus guardrails, knowledge bases, agents and customization, without managing infrastructure.
</details>

<details>
<summary>2. On-demand versus Provisioned Throughput?</summary>
On-demand is per-token, flexible, subject to quotas. Provisioned reserves capacity for an hourly fee, giving steady performance for sustained workloads and is required for some customized models.
</details>

<details>
<summary>3. When use RAG, fine-tuning or prompting?</summary>
Prompting first. RAG when answers need fresh or private facts. Fine-tuning when you need a consistent style or domain skill that prompts cannot give.
</details>

<details>
<summary>4. How do you keep a model's output safe?</summary>
Guardrails (content, denied topics, PII, grounding checks), input validation, logging, human review for high-risk actions, and IAM limits on tools.
</details>

<details>
<summary>5. How do you handle throttling?</summary>
Retry with exponential backoff and jitter, request quota increases, use cross-Region inference profiles, queue work (SQS), and degrade gracefully.
</details>

<details>
<summary>6. Bedrock versus SageMaker?</summary>
Bedrock consumes ready-made foundation models as an API. SageMaker AI is for building, training and hosting your own models with more control and more operations.
</details>

---

## 📚 Official docs

- [What is Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Bedrock knowledge base setup](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-setup.html)
- [Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)
- [Bedrock quotas](https://docs.aws.amazon.com/general/latest/gr/bedrock.html)

---

## 🔗 Related topics

- Previous: [121 SageMaker overview](../121-sagemaker-overview/README.md)
- Next: [123 RAG with Bedrock Knowledge Bases](../123-rag-with-bedrock-knowledge-bases/README.md)
- Related: [125 Pretrained AI services](../125-pretrained-ai-services/README.md)
- Related: [124 ML pipelines and MLOps](../124-ml-pipelines-and-mlops/README.md)
- Related: [Lambda basics](../../07-serverless-event-driven/070-lambda-basics/README.md)
- Related: [KMS](../../11-security/096-kms/README.md)
