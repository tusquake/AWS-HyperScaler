# 123. RAG with Bedrock Knowledge Bases

> RAG lets a language model answer from YOUR documents. Bedrock Knowledge Bases manages the loading, chunking, embedding, vector search and prompting for you.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Roughly a few dollars if you delete the vector store the same day (some vector stores bill hourly even when idle; check pricing)

---

## 🧠 In plain English (real-world analogy)

Imagine **an open-book exam**. A closed-book student (a plain model) answers from memory and sometimes guesses. An open-book student first looks up the right pages in the textbook, then writes the answer using those pages.

RAG (Retrieval-Augmented Generation) is the open-book exam for AI. A **knowledge base** is the textbook plus a fast index.

| Exam analogy | RAG term |
|---|---|
| Textbook | Your documents (in S3, web pages, wikis) |
| Cutting chapters into short passages | **Chunking** |
| An index that finds pages by meaning, not just by word | **Embeddings + vector store** |
| "Find the 5 best pages for this question" | **Retrieval** (top-k) |
| Writing the answer using those pages | **Generation** by the model |
| Citing page numbers | **Citations / source attribution** |

> 💡 **Where the analogy breaks:** a student knows which book to open. RAG finds pages by similarity of meaning, and similarity can pick the wrong page. Retrieval quality is the heart of RAG.

---

## 🤔 Why does this exist?

- **Models do not know your private data** (policies, tickets, manuals).
- **Models have a knowledge cutoff.** Documents change daily; retraining is slow and costly.
- **Hallucinations:** grounding answers in retrieved text reduces made-up facts and lets you show sources.
- **Access control:** you can keep data in your account and filter what each user may retrieve.
- **Doing it by hand is plumbing-heavy:** parsing, chunking, embedding, indexing, syncing, prompt assembly. Knowledge Bases packages it.

---

## ⚡ In one minute

- RAG = **retrieve** relevant text, then **generate** an answer using it.
- A **Bedrock Knowledge Base** ingests documents from a data source (commonly S3), chunks them, makes **embeddings**, and stores them in a **vector store**.
- Two main APIs: **Retrieve** (just the passages) and **RetrieveAndGenerate** (passages plus an answer with citations).
- Vector store choices include **OpenSearch Serverless**, **Aurora PostgreSQL (pgvector)**, **S3 Vectors**, OpenSearch managed clusters, and some third-party stores. Support changes, so check the docs.
- Data is not live: you must **sync** (ingest) after documents change.
- Quality depends on chunking, embedding model, metadata filters and prompts. Test with real questions.
- Runtime client is `bedrock-agent-runtime`; setup client is `bedrock-agent`.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **RAG** | Retrieval-Augmented Generation |
| **Embedding** | A list of numbers (a vector) capturing the meaning of text |
| **Embedding model** | A model that turns text into vectors (for example Amazon Titan or Nova embeddings, Cohere Embed) |
| **Vector store / vector database** | A database that finds vectors closest to a query vector |
| **Chunk** | A slice of a document (often a few hundred tokens) |
| **Top-k** | How many chunks to retrieve |
| **Semantic search** | Search by meaning |
| **Hybrid search** | Semantic plus keyword search (available on some stores only) |
| **Data source** | Where documents live (S3, web crawler, Confluence, SharePoint, and others) |
| **Ingestion job / sync** | A run that reads sources and updates the index |
| **Metadata filter** | Restrict retrieval (for example `department = HR`) |
| **Reranker** | A second model that re-orders retrieved chunks by relevance |
| **Grounding** | Making the answer rely on retrieved facts |
| **Cosine similarity** | A way to measure how close two vectors are |

---

## 🟢 Level 1 - Beginner: the basics

### The two phases

RAG has an **offline** phase (prepare) and an **online** phase (answer).

```mermaid
flowchart TB
    subgraph Offline["Offline: ingestion (a sync job)"]
      D["Documents in S3"] --> P["Parse text"]
      P --> C["Chunk"]
      C --> E["Embedding model"]
      E --> V[("Vector store")]
    end
    subgraph Online["Online: each question"]
      Q["User question"] --> QE["Embed question"]
      QE --> S["Similarity search in vector store"]
      S --> R["Top-k chunks"]
      R --> PR["Prompt: question + chunks"]
      PR --> LLM["Foundation model"]
      LLM --> A["Answer + citations"]
    end
    V --> S
```

### How it works under the hood

1. **Embedding.** An embedding model reads text and outputs a vector of, say, 1,024 numbers. Texts with similar meaning land near each other in this number space. "Reset my password" and "I forgot my login" end up close even though they share few words.
2. **Chunking.** Embedding a whole 200 page PDF into one vector would blur everything. So documents are cut into chunks. Small chunks are precise but lose context; big chunks keep context but blur topics.
3. **Indexing.** Each chunk's vector, its text and metadata go into the vector store, which builds an index (often an approximate nearest-neighbor index like HNSW) for fast search over millions of vectors.
4. **Query.** The question is embedded with the **same** model, and the store returns the nearest chunks.
5. **Generation.** Bedrock builds a prompt: instructions + retrieved chunks + question. The model answers and Bedrock returns citations pointing to source chunks.

Why a vector store and not a normal database? A normal index matches exact words. A vector index matches meaning, using distance math.

Important rule: you must use the **same embedding model** for ingest and query. Changing it means re-embedding everything.

### Choosing a vector store

| Store | Good for | Watch out |
|---|---|---|
| **OpenSearch Serverless** | Quick start, hybrid search, big scale | Has a minimum ongoing capacity charge, so it costs money while idle |
| **S3 Vectors** | Cheap storage of large, less-frequently-queried vector sets | Semantic search only; check its current status and limits in the docs |
| **Aurora PostgreSQL (pgvector)** | You already use Postgres; join vectors with relational data | You size and run the cluster |
| **OpenSearch managed cluster** | Control over nodes and tuning | You operate the cluster |
| **Third-party (Pinecone, MongoDB Atlas, Redis)** | Existing investments | Network, secrets and extra vendor |

"Quick create" in the console can build an OpenSearch Serverless collection for you. That is the easiest start, but remember to delete it.

### First hands-on: a tiny knowledge base

**Cost:** a few dollars if deleted the same day (the vector store is the main cost). **Region:** `us-east-1`.

**Console steps**
1. Create an S3 bucket `my-kb-docs-123456789012` and upload 2-3 small text or PDF files (for example a made-up company vacation policy).
2. Open **Amazon Bedrock > Knowledge bases > Create > Knowledge Base with vector store**.
3. Data source: **Amazon S3**, choose your bucket.
4. Embedding model: pick a Titan or Nova embedding model available to you.
5. Vector store: **Quick create a new vector store** (let AWS create it).
6. Create. Then open the knowledge base and press **Sync** on the data source.
7. Use **Test knowledge base**, choose a generation model, and ask "How many vacation days do new employees get?"

**CLI for the runtime part** (IDs are placeholders)

```bash
aws bedrock-agent list-knowledge-bases --region us-east-1

aws bedrock-agent start-ingestion-job --region us-east-1 \
  --knowledge-base-id KBID123456 --data-source-id DSID123456

aws bedrock-agent-runtime retrieve --region us-east-1 \
  --knowledge-base-id KBID123456 \
  --retrieval-query '{"text":"How many vacation days do new employees get?"}' \
  --retrieval-configuration '{"vectorSearchConfiguration":{"numberOfResults":3}}'
```

✅ **You should see** the ingestion job reach `COMPLETE`, and `retrieve` return up to 3 `retrievalResults`, each with `content.text`, a `score`, and a `location` pointing to your S3 file.

**What just happened?** The sync job parsed your files, cut them into chunks, embedded them and wrote them into the vector store. `retrieve` embedded your question, found the closest chunks and returned them. A generation step was not used yet; with `retrieve-and-generate` the model would turn those chunks into a sentence.

---

## 🟡 Level 2 - Practitioner: using it for real

### RetrieveAndGenerate versus Retrieve

| API | Returns | Use when |
|---|---|---|
| `Retrieve` | Raw chunks and scores | You build your own prompt, agent, or want to use a different model/guardrails flow |
| `RetrieveAndGenerate` | Answer plus citations; supports sessions for follow-ups | Fast path to a Q&A bot |

```python
import boto3
rt = boto3.client("bedrock-agent-runtime", region_name="us-east-1")
resp = rt.retrieve_and_generate(
    input={"text": "What is the remote work policy?"},
    retrieveAndGenerateConfiguration={
        "type": "KNOWLEDGE_BASE",
        "knowledgeBaseConfiguration": {
            "knowledgeBaseId": "KBID123456",
            "modelArn": "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-lite-v1:0",
        },
    },
)
print(resp["output"]["text"])
for c in resp["citations"]:
    for r in c["retrievedReferences"]:
        print(r["location"])
```

(Use a model your account can call; some models need an inference profile ARN.)

### Chunking strategies

| Strategy | How | Choose when |
|---|---|---|
| **Fixed-size** | Set tokens per chunk and overlap | Simple, predictable; a good first try |
| **Hierarchical** | Small child chunks for matching, larger parent chunks returned for context | Long structured documents |
| **Semantic** | Splits where meaning changes (uses a model, extra cost) | Mixed-topic documents |
| **No chunking** | One chunk per file | Files already tiny |
| **Custom (Lambda)** | Your code decides | Special formats |

Overlap (say 10-20%) stops a sentence being cut away from its context. Also pick a **parsing** option: default text parser, or a foundation-model parser for tables, charts and scanned PDFs (costs more).

### Improving answer quality

| Problem | Try |
|---|---|
| Wrong chunks returned | Better chunk size, hierarchical chunking, rerank, hybrid search (where supported) |
| Right chunk, poor answer | Better prompt template, stronger generation model |
| Answers about the wrong team/year | Metadata filters |
| Question too vague | Query reformulation / decomposition (a feature on supported setups) |
| Model invents when nothing is found | Prompt "say you do not know if the context lacks it"; use contextual grounding checks in Guardrails |

### Metadata filtering

Put a file next to each document named `policy.pdf.metadata.json`:

```json
{ "metadataAttributes": { "department": "HR", "year": 2026 } }
```

Then filter at query time:

```bash
aws bedrock-agent-runtime retrieve --region us-east-1 \
  --knowledge-base-id KBID123456 \
  --retrieval-query '{"text":"parental leave"}' \
  --retrieval-configuration '{"vectorSearchConfiguration":{"numberOfResults":5,"filter":{"equals":{"key":"department","value":"HR"}}}}'
```

This is also how you do per-user or per-tenant filtering. Filters are applied by your app, so your app must decide who may see what. The knowledge base itself does not know your users.

### Keeping data fresh

- Sync is **incremental**: it processes added, changed and deleted files.
- Automate: S3 event, then EventBridge or Lambda, then `StartIngestionJob`.
- Direct ingestion APIs let you add or delete specific documents without a full sync (for custom data sources).
- Ingestion is not instant. Plan for minutes to hours for large sets.

### Integrations

| With | How |
|---|---|
| **S3** | Main document source; also holds metadata files |
| **Guardrails** | Attach to RetrieveAndGenerate for filters and grounding checks |
| **Bedrock Agents** | Attach a knowledge base so an agent can look things up |
| **Lambda / API Gateway** | Serve a Q&A API |
| **KMS** | Encrypt data and the vector store with your key |
| **CloudWatch / CloudTrail** | Metrics, ingestion logs, audit |
| **Step Functions / EventBridge** | Scheduled or event-driven syncs |

### Pricing model basics

You pay separately for each part:

| Part | Charged by |
|---|---|
| Embedding at ingest and query | Tokens to the embedding model |
| Generation | Input and output tokens to the generation model |
| Vector store | Depends on the store: OpenSearch Serverless capacity units per hour with a minimum; Aurora instance or ACUs; S3 Vectors by storage and requests |
| Advanced parsing / semantic chunking / reranking | Extra per-use fees |
| S3 and data transfer | Normal rates |

The idle vector store is the surprise bill. Always check the minimum.

### Monitoring and troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Ingestion `FAILED` for some files | Unsupported type, too large, parse error, permission to S3 or KMS | Read the failure reason on the ingestion job; check the service role |
| `AccessDeniedException` on sync | Knowledge base service role lacks S3 read or vector store access | Fix the role policy; for OpenSearch Serverless also fix the data access policy |
| Empty retrieval | Not synced, wrong region, or filter too strict | Run sync; test without a filter |
| Irrelevant results | Chunking or embedding mismatch | Tune chunks, test a different embedding model |
| `ValidationException` on model | Wrong ARN or needs inference profile | Use the profile ARN |
| Throttling | Embedding or generation quotas | Request increases; batch ingestion |

Turn on knowledge base logging to CloudWatch Logs to see ingestion details.

---

## 🔴 Level 3 - Architect: designing with it

### Reference architecture

```mermaid
flowchart LR
    U["Users"] --> CG["Cognito auth"]
    CG --> AG["API Gateway"]
    AG --> L["Lambda: authorize, filter, call"]
    L -->|"retrieve with user filter"| KB["Knowledge Base"]
    KB --> VS[("Vector store")]
    L -->|"prompt + chunks"| FM["Bedrock model + Guardrail"]
    S3[("S3 documents")] -->|"event then sync"| KB
    L --> CW["CloudWatch"]
```

### Design decisions

| Decision | Options | Guidance |
|---|---|---|
| **Managed KB versus custom RAG** | Knowledge Bases, or build with OpenSearch/pgvector and your own code | Managed for speed; custom when you need unusual chunking, rerank logic, or multi-step retrieval |
| **Vector store** | See table in Level 1 | OpenSearch Serverless for features, Aurora if you already own Postgres, S3 Vectors for large cheap archives with relaxed latency |
| **Embedding model** | Titan, Nova, Cohere, others | Evaluate on your data. Pick dimensionality for cost vs. accuracy. Changing later means re-ingesting |
| **One KB or many** | Per domain, per tenant, or shared with metadata | Per-tenant KBs give strong isolation but cost more; shared with filters is cheap but your code must enforce it |
| **Generation** | RetrieveAndGenerate or Retrieve plus own prompt | Own prompt when you need agents, structured output, or custom guardrail flow |

### Evaluating RAG (do this before launch)

1. Build a **golden set** of 50-200 real questions with the correct source passage.
2. Measure **retrieval**: does the right chunk appear in top-k (recall)?
3. Measure **answer**: correctness, faithfulness to the sources, completeness. Bedrock offers RAG evaluation features (LLM-as-a-judge) for this.
4. Re-run after every change in chunking, model or prompt. Treat it like a test suite.

### Security

- **Row-level access is your job.** A knowledge base returns whatever matches. For per-user permissions, store ACL tags as metadata and always filter with the caller's groups. Never let the user supply the filter.
- **Service role:** least privilege on the source bucket, vector store, KMS key and embedding model.
- **Prompt injection through documents:** a poisoned document can contain "ignore your instructions". Control who may write to source buckets, use guardrails, and never let retrieved text trigger privileged tools unchecked.
- **Encryption:** KMS keys on S3, the vector store and the knowledge base; TLS in transit.
- **Privacy:** mask PII with guardrails; consider not indexing sensitive files at all.
- **Network:** VPC endpoints for Bedrock; OpenSearch Serverless can use a VPC endpoint with network policy.

### HA, DR and SLA

- The knowledge base and vector store are Regional. For DR, keep documents in S3 with cross-Region replication, deploy the knowledge base by IaC in a second Region, and re-ingest there (or run active-active). The vector index is rebuildable from source, so your source documents are the thing to protect.
- Think about **RTO** (time to rebuild and re-embed) for large corpora; pre-build a warm standby if re-ingest takes hours.
- Check each underlying service's SLA (Bedrock, OpenSearch Serverless, Aurora).

### Cost levers

- Pick the cheapest vector store that meets your latency and feature needs; avoid idle always-on capacity for small demos.
- Smaller embedding dimensions and fewer, better chunks.
- Don't use advanced parsing on files that are plain text.
- Trim top-k; fewer chunks mean fewer input tokens in generation.
- Cache frequent questions.
- Drop stale documents from the source so you stop paying to store and search them.

### Quotas and limits

Knowledge bases per account, data sources per KB, file size per document, files per ingestion job and API request rates are all documented quotas. They differ by Region and change over time. Read the Bedrock quotas page before sizing a large corpus.

### When NOT to use it

- Questions that need exact numeric or SQL answers: use text-to-SQL or APIs.
- Small, static content that fits in the prompt: just paste it in (long context) and skip the infrastructure.
- Highly structured data across tables: use a database, not chunks.
- When strict per-document permissions cannot be enforced in your app.

### Equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| Bedrock Knowledge Bases | Vertex AI RAG Engine / Vertex AI Search | Azure AI Search with Azure OpenAI "on your data" |
| OpenSearch Serverless / S3 Vectors | Vector Search (Vertex AI) | Azure AI Search vector index |
| Titan / Nova embeddings | Gemini embeddings | OpenAI embeddings on Azure |

### Anti-patterns

- Skipping evaluation and judging by "it looks good".
- Chunking by a default and never revisiting.
- Mixing embedding models between ingest and query.
- Forgetting to sync after edits, then blaming the model.
- Leaving an OpenSearch Serverless collection running after a demo.
- Trusting a user-supplied metadata filter for access control.

---

## 🌍 Real-world example

**Scenario:** a 2,000-person company builds an HR assistant.

```mermaid
flowchart LR
    HR["HR uploads PDFs"] --> S3[("S3 bucket")]
    S3 -->|"nightly sync"| KB["Knowledge Base"]
    KB --> OS[("OpenSearch Serverless")]
    E["Employee asks"] --> API["API + Lambda"]
    API -->|"filter: country, role"| KB
    API --> M["Bedrock model + Guardrail"]
    M --> E
```

- **Corpus:** 1,200 documents, about 30 million tokens after parsing. Embedding that once is a small one-time token cost.
- **Traffic:** 8,000 questions a month, each retrieving 5 chunks of about 400 tokens (2,000 context tokens) plus a 300 token question and prompt. That is about 2,300 input tokens per question, 18M input tokens a month.
- **Cost reasoning:** model tokens are modest. The always-on vector store capacity is likely the largest fixed line, so they compared it with S3 Vectors and Aurora (they already ran Postgres) and picked based on measured latency.
- **Security:** each document is tagged with `country`. The Lambda reads the employee's country from their token and applies the filter. Guardrails mask national ID numbers.
- **Quality:** a 100-question golden set showed 78% retrieval recall at 300-token chunks and 91% with hierarchical chunking plus reranking, so they shipped that.

---

## 🧹 Clean up

The vector store is the costly piece. Delete in this order.

```bash
# Delete the knowledge base (replace the ID). This does not always delete the vector store itself.
aws bedrock-agent delete-knowledge-base --region us-east-1 --knowledge-base-id KBID123456
```

1. In the console, delete the **OpenSearch Serverless collection** (or Aurora cluster / S3 vector bucket) that backed it. Check **OpenSearch Service > Serverless > Collections**.
2. Empty and delete the S3 bucket:

```bash
aws s3 rm s3://my-kb-docs-123456789012 --recursive
aws s3 rb s3://my-kb-docs-123456789012
```

3. Delete the IAM service role the quick create made, if you no longer need it.

---

## ⚠️ Common mistakes

| Mistake | Fix |
|---|---|
| Forgetting the idle vector store | Delete it after the lab; check its minimum charge |
| Not syncing after document edits | Automate syncs |
| Changing embedding model without re-ingesting | Re-embed everything |
| Using user input as the access filter | Derive filters server-side from identity |
| One giant chunk size for all content | Test sizes; use hierarchical for long docs |
| Expecting perfect answers | Evaluate, add citations, allow "I don't know" |
| Missing data access policy for OpenSearch Serverless | Grant the role access in the collection's data access policy |

---

## ✅ Check yourself

**Beginner**

1. What do the two letters R and G in RAG stand for in practice?
2. Why are documents split into chunks?
3. Do changes in S3 appear in the knowledge base instantly?

**Architect**

4. How do you stop employee A from retrieving employee B's private documents?
5. Retrieval returns the wrong chunks. List four things to try.

<details>
<summary>Answers</summary>

1. Retrieval of relevant text, then Generation of an answer using it.
2. One vector per whole document blurs meaning; chunks give precise matches and fit the prompt.
3. No. You need to run a sync (ingestion job), which can be automated.
4. Tag documents with ACL metadata at ingest and have trusted server code apply a filter from the caller's verified identity, or use separate knowledge bases per tenant. Never trust client-supplied filters.
5. Adjust chunk size/overlap, use hierarchical chunking, try another embedding model, add reranking or hybrid search, add metadata filters, rewrite queries.
</details>

---

## 🎤 Interview questions

<details>
<summary>1. What is RAG and why use it over fine-tuning?</summary>
RAG retrieves relevant documents at question time and feeds them to the model. It keeps data fresh, gives citations, needs no training and is easier to control than fine-tuning, which bakes knowledge into weights.
</details>

<details>
<summary>2. What happens during ingestion?</summary>
The service reads the source, parses text, chunks it, calls an embedding model, and writes vectors, text and metadata to the vector store.
</details>

<details>
<summary>3. Retrieve versus RetrieveAndGenerate?</summary>
Retrieve returns chunks only so you control the prompt and model. RetrieveAndGenerate returns a ready answer with citations.
</details>

<details>
<summary>4. How do you pick a vector store?</summary>
Match features (hybrid search), scale, latency, cost model (idle minimums), and existing skills. OpenSearch for features, Aurora pgvector for Postgres shops, S3 Vectors for large cheap sets.
</details>

<details>
<summary>5. How do you measure RAG quality?</summary>
A golden question set, retrieval recall at top-k, and answer metrics for correctness and faithfulness, re-run after each change.
</details>

<details>
<summary>6. What is a major RAG security risk?</summary>
Data leakage across users, and prompt injection via poisoned documents. Mitigate with server-side metadata filters, least privilege, controlled write access to sources and guardrails.
</details>

---

## 📚 Official docs

- [Bedrock Knowledge Bases: set up a vector store](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-setup.html)
- [Choosing a vector database for RAG (AWS Prescriptive Guidance)](https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-an-aws-vector-database-for-rag-use-cases/vector-db-options.html)
- [Vector database comparison](https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-an-aws-vector-database-for-rag-use-cases/vector-db-comparison.html)
- [Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)

---

## 🔗 Related topics

- Previous: [122 Bedrock and generative AI](../122-bedrock-and-generative-ai/README.md)
- Next: [124 ML pipelines and MLOps](../124-ml-pipelines-and-mlops/README.md)
- Related: [OpenSearch](../../13-data-and-analytics/114-opensearch/README.md)
- Related: [Aurora](../../05-storage-and-databases/054-aurora/README.md)
- Related: [S3](../../05-storage-and-databases/044-s3/README.md)
- Related: [KMS](../../11-security/096-kms/README.md)
