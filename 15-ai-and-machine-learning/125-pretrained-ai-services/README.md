# 125. Pretrained AI Services

> Ready-made AWS AI APIs (Rekognition, Textract, Transcribe, Polly, Translate, Comprehend and more) that do one job well with no model training. Use them when the task is narrow and well known.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** Usually free or cents (many services have a free tier or small per-unit prices; check each pricing page)

---

## 🧠 In plain English (real-world analogy)

Think of **a row of specialist vending machines** versus **hiring and training your own employee**. Need text read from a photo of a receipt? Put the photo in the OCR machine. Need speech turned into text? Use the transcription machine. You do not train anyone; you pay per use.

| Vending machine analogy | AWS service |
|---|---|
| Reads text from scans and forms | **Textract** |
| Describes what is in a photo or video | **Rekognition** |
| Audio in, text out | **Transcribe** |
| Text in, spoken audio out | **Polly** |
| Text in one language, out in another | **Translate** |
| Reads text for meaning (sentiment, entities) | **Comprehend** |
| Chatbot with voice or text | **Lex** |
| Search across company documents using natural language | **Kendra** |
| Product recommendations | **Personalize** |

> 💡 **Where the analogy breaks:** a vending machine gives the same item every time. AI services give probabilistic answers with confidence scores. You must handle "not sure" results.

---

## 🤔 Why does this exist?

- **Most teams do not have ML experts or labelled data.** These services come already trained on huge datasets.
- **Cheaper and faster** than building and running your own model for common tasks.
- **No infrastructure:** you call an API; AWS scales it.
- **Predictable behaviour:** a narrow service is easier to test and explain than a general chatbot.
- **Compliance features** such as encryption, VPC endpoints and data handling controls are built in.

---

## ⚡ In one minute

- **Pretrained AI services = API calls for vision, speech, text, language, search and recommendations.**
- You send data (image, PDF, audio, text) and get **JSON** back with results and **confidence scores**.
- Many are **synchronous** (small input, immediate answer) and **asynchronous** (large files, job then result in S3).
- Pay **per unit**: per image, per page, per minute of audio, per character, per 100-character unit.
- Always check a service's **availability status**. AWS has closed some AI services to new customers (for example Amazon Fraud Detector, and some Lookout services have ended). See the lifecycle page.
- Use **Bedrock** for open-ended generation; use these services for fixed, well-defined tasks.
- Add **human review** (for example Amazon A2I) when mistakes are costly.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **OCR** | Optical character recognition: reading text from images |
| **NLP** | Natural language processing: computers working with human language |
| **Entity** | A named thing in text (person, place, company, date) |
| **Sentiment** | Positive, negative, neutral or mixed feeling in text |
| **Confidence score** | A number (0-100 or 0-1) saying how sure the service is |
| **Synchronous / asynchronous** | Immediate reply versus start a job and fetch results later |
| **Custom vocabulary** | Your own words/terms to improve recognition |
| **Face collection** | A stored set of face vectors for searching |
| **PII** | Personally identifiable information |
| **A2I** | Amazon Augmented AI: add human reviewers to AI results |
| **Label** | A word describing an object or scene found in an image |
| **Bounding box** | A rectangle (as fractions of image size) showing where something is |

---

## 🟢 Level 1 - Beginner: the basics

### The menu

| Area | Service | What it does |
|---|---|---|
| **Vision** | Rekognition | Object and scene labels, text in images, faces, content moderation, celebrity and custom labels, video analysis |
| **Documents** | Textract | Extract printed and handwritten text, tables, forms, invoices, IDs from scans |
| **Speech to text** | Transcribe | Transcribe audio and video, speaker labels, custom vocabulary, PII redaction, call analytics |
| **Text to speech** | Polly | Natural voices in many languages |
| **Translation** | Translate | Neural machine translation, custom terminology |
| **Text analysis** | Comprehend | Sentiment, entities, key phrases, language detection, PII detection, topic modelling, classification |
| **Chat** | Lex | Build voice and text bots with intents and slots |
| **Search** | Kendra | Intelligent enterprise search; a GenAI index option for RAG |
| **Recommendations** | Personalize | Real-time personalised recommendations |
| **Healthcare** | HealthScribe, Comprehend Medical | Clinical conversation notes and medical entities |

Caution: some older AI services were closed to new customers or retired in recent years (for example Amazon Forecast and Amazon Fraud Detector for new customers, and parts of Lookout). If a service appears in old tutorials, check the [AWS service lifecycle page](https://aws.amazon.com/products/lifecycle) first. New projects often use SageMaker AI or Bedrock for those use cases.

### How it works under the hood

```mermaid
flowchart LR
    App["Your app"] -->|"image bytes or S3 location"| API["AI service API"]
    API --> M["Pretrained model(s) managed by AWS"]
    M --> API
    API -->|"JSON: results + confidence"| App
```

1. Your app calls the API with the data, or with a pointer to it in S3.
2. AWS runs the data through models it trained and maintains (you cannot see or change the weights).
3. The service returns structured JSON, nearly always with confidence scores.
4. For big inputs, the call returns a **job ID**, and you poll or subscribe to a notification (SNS) and then read results.

Why designed this way: the model is the expensive part. AWS amortizes training and GPU hosting across all customers, so you pay a few fractions of a cent per call. The trade-off is you cannot change the model, only configure it (vocabularies, terminology, thresholds, custom labels).

Data handling: by default some services may use content to improve the service, with an **opt-out policy** available via AWS Organizations AI services opt-out policies. Check each service's FAQ and set the policy if your rules require it.

### First hands-on: three tiny calls

**Cost:** pennies, many within free tier. **Region:** `us-east-1`. Use any small test image and a short text. Never use real personal data.

```bash
# 1. Detect labels in an image already in S3
aws rekognition detect-labels --region us-east-1 \
  --image '{"S3Object":{"Bucket":"my-bucket-123","Name":"photo.jpg"}}' \
  --max-labels 5

# 2. Sentiment of text
aws comprehend detect-sentiment --region us-east-1 \
  --language-code en --text "The delivery was late and the box was damaged."

# 3. Translate text
aws translate translate-text --region us-east-1 \
  --source-language-code en --target-language-code es \
  --text "Where is the train station?"
```

✅ **You should see**
1. `Labels` like `Dog` with a `Confidence` such as 98.7.
2. `Sentiment: NEGATIVE` with a `SentimentScore` object.
3. `TranslatedText` in Spanish.

**Console equivalent:** open each service and use its **Try it** or demo page.

**What just happened?** You called three separate managed models. Nothing was stored in your account except the logs; you get billed per image, per 100 characters (Comprehend units) and per character (Translate).

Typical first errors:

| Error | Fix |
|---|---|
| `AccessDeniedException` | Add the needed permission (for example `rekognition:DetectLabels`) and S3 read access to the object |
| `InvalidImageFormatException` | Rekognition accepts JPEG and PNG for image calls; convert |
| `InvalidS3ObjectException` | Bucket must be in the same Region as the call; check the key |
| `TextSizeLimitExceededException` | Text too long; split it into smaller pieces |

---

## 🟡 Level 2 - Practitioner: using it for real

### Textract: documents to data

| API | Use | Mode |
|---|---|---|
| `DetectDocumentText` | Plain text lines and words | Sync (image/single page); async for multi-page PDFs |
| `AnalyzeDocument` | Add `TABLES`, `FORMS`, `QUERIES`, `SIGNATURES`, `LAYOUT` features | Sync single page; `StartDocumentAnalysis` for multi-page |
| `AnalyzeExpense` | Invoices and receipts | Sync and async |
| `AnalyzeID` | Passports and driver's licences | Sync |

```bash
aws textract analyze-document --region us-east-1 \
  --document '{"S3Object":{"Bucket":"my-bucket-123","Name":"invoice.png"}}' \
  --feature-types TABLES FORMS
```

The result is a list of **blocks** (PAGE, LINE, WORD, KEY_VALUE_SET, TABLE, CELL) linked by IDs. Libraries such as the Textract response parser turn them into tables. **Queries** let you ask "What is the invoice total?" and get the answer with confidence.

### Transcribe: speech to text

```bash
aws transcribe start-transcription-job --region us-east-1 \
  --transcription-job-name call-001 \
  --language-code en-US \
  --media '{"MediaFileUri":"s3://my-bucket-123/call.mp3"}' \
  --output-bucket-name my-bucket-123

aws transcribe get-transcription-job --transcription-job-name call-001 --region us-east-1
```

✅ Status goes `IN_PROGRESS` then `COMPLETED`, and a JSON transcript lands in S3. Options: speaker identification, **custom vocabulary** for product names, **PII redaction**, automatic language identification, subtitles, and streaming transcription for live audio. **Call Analytics** adds sentiment and summarization for contact centres.

### Polly: text to speech

```bash
aws polly synthesize-speech --region us-east-1 \
  --output-format mp3 --voice-id Joanna \
  --engine neural --text "Your order has shipped." hello.mp3
```

Voice engines include standard, neural, long-form and generative (check availability for the voice and language). **SSML** (a markup language) lets you control pauses, speed and pronunciation.

### Comprehend: understanding text

| Feature | Output |
|---|---|
| Sentiment | POSITIVE / NEGATIVE / NEUTRAL / MIXED with scores |
| Entities | People, places, organizations, dates, quantities |
| Key phrases | Main topics in the text |
| PII detection and redaction | Locate names, emails, card numbers |
| Language detection | Dominant language |
| Custom classification / entity recognition | Train with your labelled data (managed training) |
| Toxicity detection | Flags harmful text |

For free-form summarisation and Q&A, an LLM via [Bedrock](../122-bedrock-and-generative-ai/README.md) is usually a better fit than Comprehend.

### Rekognition: deeper vision

| Feature | Notes |
|---|---|
| `DetectLabels`, `DetectText`, `DetectModerationLabels` | Common sync calls |
| Face detection / comparison / search | Face collections store vectors, not images |
| **Custom Labels** | Train on your own images for your own objects; billed for training and inference hours; stop the model when idle |
| Video analysis | Async jobs: `StartLabelDetection`, results via SNS |
| PPE detection | Checks for protective gear |

Face analysis involves serious privacy, fairness and legal duties. Follow AWS responsible-use guidance and local law, require human review for consequential decisions, and check current policy for law-enforcement use.

### Kendra, Lex, Personalize (short notes)

| Service | Key idea |
|---|---|
| **Kendra** | Index documents from S3, SharePoint and more; natural-language search; GenAI index can feed RAG. It has an hourly index cost, so size carefully. Compare with [Bedrock Knowledge Bases](../123-rag-with-bedrock-knowledge-bases/README.md) |
| **Lex** | Define intents (what the user wants) and slots (details needed). Integrates with Amazon Connect and Lambda fulfilment. Newer versions can use LLM features |
| **Personalize** | Provide interaction data, train a recommender, call `GetRecommendations`. Costs include training and a campaign's provisioned throughput or on-demand pricing |

### Scenario: invoice intake pipeline

```mermaid
flowchart LR
    U["Supplier uploads PDF"] --> S3[("S3 bucket")]
    S3 -->|"event"| L["Lambda"]
    L --> T["Textract AnalyzeExpense (async)"]
    T -->|"SNS done"| L2["Lambda: parse + validate"]
    L2 -->|"low confidence"| A2I["Human review (A2I)"]
    L2 -->|"high confidence"| DB[("DynamoDB")]
    A2I --> DB
```

Rules: auto-accept fields with confidence at or above 95%, send others for review, and log everything. Tune the threshold using a sample of real invoices.

### Scenario: call-centre insights

Audio files arrive in S3, a Lambda starts a Transcribe job with PII redaction, an EventBridge rule on job completion triggers Comprehend sentiment on the transcript, and a QuickSight dashboard shows sentiment by agent and day. The same flow can use Transcribe Call Analytics instead of two services.

### Integrations

| With | Role |
|---|---|
| **S3** | Input and output files |
| **Lambda / Step Functions** | Orchestrate async jobs and retries |
| **SNS / EventBridge** | Job-complete notifications |
| **IAM** | Service roles to read S3 and write results (Textract and Transcribe need roles for some async modes) |
| **KMS** | Encrypt outputs |
| **VPC endpoints** | Private access to the APIs |
| **CloudWatch / CloudTrail** | Metrics (call counts, errors) and audit |
| **Bedrock** | Hand extracted text to an LLM for summary or reasoning |

### Pricing model basics

| Service | Pay per |
|---|---|
| Rekognition | Image or video minute analysed; Custom Labels per training hour and inference hour |
| Textract | Page (price varies by feature: text, forms, tables, queries, expense, ID) |
| Transcribe | Second of audio (rounded up), with tiers; streaming differs |
| Polly | Characters synthesized |
| Translate | Characters |
| Comprehend | Units of 100 characters (minimum per request); custom models add training and endpoint hours |
| Kendra | Index capacity per hour plus connectors |
| Personalize | Data ingestion, training hours and recommendations |

Several have a free tier (often for the first 12 months or in a limited form for new account plans). Free-tier rules changed in 2025; read each service page. Levers: skip pages you do not need, use cheaper features (plain text instead of tables) when enough, cache results, and batch.

### Monitoring and troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ThrottlingException` / `ProvisionedThroughputExceededException` | TPS quota hit | Retry with backoff, request a quota increase |
| Poor transcription of product names | Unknown terms | Add custom vocabulary |
| Textract missing table cells | Low-quality scan | Better resolution (above about 150 DPI), deskew, use `TABLES` feature |
| Wrong sentiment on sarcasm | Model limits | Add human review or use an LLM |
| Async job `FAILED` | Unsupported format, bad S3 permission, file too large | Read `FailureReason` on the job |
| Unexpected bill | Custom Labels model left running, Kendra index left on | Stop or delete idle resources |

---

## 🔴 Level 3 - Architect: designing with it

### Choosing between pretrained, LLM and custom

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Pretrained AI service** | Cheap, fast to ship, predictable, scored output | Fixed capability, little tuning | Narrow, common task (OCR, transcription, translation) |
| **Bedrock LLM** | Flexible, handles messy or new tasks, can reason and summarise | Costly per token, non-deterministic | Open-ended tasks, extraction from varied layouts, summaries |
| **Combine both** | Textract for accurate text, LLM for understanding | Two steps to build and monitor | Documents needing structure plus reasoning |
| **Custom model on SageMaker AI** | Full control and your own data | Needs data, ML skill, MLOps | Specialised domains where services fail |
| **Open-source on your own compute** | No per-call fee, portable | You run GPUs and updates | Very high steady volume, special needs |

Rule of thumb: start with the service that matches the task; measure on 100 real samples; only move to an LLM or custom model if accuracy is not good enough or cost at volume favours it.

### Design patterns

| Pattern | Idea |
|---|---|
| **Event-driven pipeline** | S3 event, queue (SQS) for buffering, Lambda or Step Functions calls the service, results to DynamoDB or S3 |
| **Confidence-based routing** | High confidence auto-process, medium goes to human review, low rejects |
| **Hybrid** | Pretrained extraction then LLM for classification or summary |
| **Async with callback** | Start job, publish to SNS on completion, avoids Lambda waiting |
| **Cost guard** | SQS plus concurrency caps to stay inside API throughput quotas and budget |

### HA, DR and SLA

- These are Regional managed services, designed across AZs. You do not configure AZs.
- For DR, pick a second Region where the service is available, keep source data replicated (S3 CRR), and make the pipeline deployable in IaC. Note that custom models, face collections, vocabularies and Kendra indexes are Regional and must be recreated or copied.
- Buffer with SQS so spikes and brief outages become delays, not data loss; use dead-letter queues.
- Each service publishes its own SLA; check the pages.

### Security and privacy

- **IAM:** scope per service and per S3 prefix. Roles for async jobs trust the service principal.
- **Data use:** apply the Organizations **AI services opt-out policy** if content must not be used to improve services.
- **Encryption:** KMS on S3 inputs and outputs; TLS in transit; VPC interface endpoints for private traffic.
- **PII:** redact early (Transcribe redaction, Comprehend PII detection) before storing or sending text to other systems.
- **Responsible AI:** document purpose, test for bias across groups, keep a human in consequential decisions (hiring, credit, identity, policing), and keep audit logs.
- **Residency:** keep calls in an allowed Region; verify the service is offered there.

### Cost levers

Choose the cheapest feature that works, filter pages before Textract, downsample images, cache repeated lookups, use batch/async modes, stop Custom Labels models when idle, right-size Kendra capacity, and use Budgets alarms per service. At very high steady volume compare to self-hosted options.

### Quotas and limits

Each API has requests-per-second quotas and size limits (for example image size, pages per document, audio length, characters per request). They vary by service and Region, and many are adjustable in Service Quotas. Design for throttling, and check the docs rather than memorising numbers.

### Lifecycle risk

AWS periodically closes services to new customers or retires them. Before building on a niche AI service, check the [service lifecycle page](https://aws.amazon.com/products/lifecycle), keep an abstraction layer so you can swap the provider, and have a migration path (often SageMaker AI or Bedrock).

### Equivalents

| AWS | Google Cloud | Azure |
|---|---|---|
| Rekognition | Cloud Vision AI / Video Intelligence | Azure AI Vision / Face |
| Textract | Document AI | Azure AI Document Intelligence |
| Transcribe | Speech-to-Text | Azure AI Speech |
| Polly | Text-to-Speech | Azure AI Speech (TTS) |
| Translate | Cloud Translation | Azure AI Translator |
| Comprehend | Natural Language AI | Azure AI Language |
| Lex | Dialogflow | Azure AI Bot Service / Copilot Studio |
| Kendra | Vertex AI Search | Azure AI Search |

### Anti-patterns

- Using an LLM for plain OCR or transcription (higher cost, lower accuracy).
- Auto-acting on low-confidence results.
- Using face analysis for consequential decisions without governance.
- No retry or throttling plan.
- Leaving paid always-on resources (Kendra index, Custom Labels endpoint) running.
- Building a core product on a service that is closing to new customers without checking.

---

## 🌍 Real-world example

**Scenario:** an insurance firm processes 40,000 claim PDFs a month.

```mermaid
flowchart LR
    P["Claims portal"] --> S3[("S3")]
    S3 --> Q["SQS queue"]
    Q --> SF["Step Functions"]
    SF --> TX["Textract: forms + tables"]
    TX --> CM["Comprehend: detect and redact PII in notes"]
    CM --> LLM["Bedrock: summary for adjuster"]
    SF -->|"confidence under 90%"| H["Human review (A2I)"]
    SF --> DB[("Claims DB")]
```

- **Volume:** 40,000 PDFs, about 5 pages each, so 200,000 pages a month. Page-based Textract pricing decides most of the bill; checking the price per page for the features used gives the forecast.
- **Reasoning:** Textract extracts fields far cheaper and more accurately than asking an LLM to read images. The LLM is used only on the short notes text, keeping tokens small.
- **Controls:** about 12% of documents fall under the 90% confidence threshold and go to human review; the rest flow straight through.
- **Result:** manual data entry drops from about 6 minutes to about 1 minute per claim on average, and an SQS queue keeps API calls inside quotas on busy Mondays.

---

## 🧹 Clean up

Most calls leave nothing behind. Remove what you created.

```bash
# Delete a Transcribe job record
aws transcribe delete-transcription-job --transcription-job-name call-001 --region us-east-1

# Delete a Rekognition face collection (if you made one)
aws rekognition delete-collection --collection-id my-faces --region us-east-1
```

- Stop and delete any **Rekognition Custom Labels** model versions and **Comprehend custom endpoints**; they bill hourly.
- Delete any **Kendra index** and **Personalize campaigns/trackers** you created.
- Empty and delete test S3 buckets:

```bash
aws s3 rm s3://my-bucket-123 --recursive
aws s3 rb s3://my-bucket-123
```

---

## ⚠️ Common mistakes

| Mistake | Fix |
|---|---|
| Trusting results without confidence checks | Set thresholds and review paths |
| Using sync APIs on multi-page PDFs | Use the async `Start...` APIs |
| Wrong Region for S3 input | Keep bucket and API Region the same |
| Leaving paid endpoints running | Stop or delete after testing |
| Sending real personal data in tests | Use synthetic data |
| Using old tutorials for closed services | Check the lifecycle page |
| Ignoring throttling | Queue, retry, request quota |

---

## ✅ Check yourself

**Beginner**

1. Which service extracts text and tables from scanned documents?
2. What does a confidence score tell you?
3. Why do some calls return a job ID instead of the result?

**Architect**

4. When would you pick Textract plus an LLM instead of only an LLM?
5. How do you design for a service that might be retired?

<details>
<summary>Answers</summary>

1. Amazon Textract.
2. How sure the model is. Use it to decide whether to accept, review or reject.
3. Large inputs run asynchronously; you poll or get notified, then read results.
4. When accuracy, cost and determinism for extraction matter. Textract reads fields reliably at a low per-page price, and the LLM handles reasoning on small text.
5. Wrap the service behind your own interface, store raw inputs and outputs, monitor the lifecycle page, and keep a migration option (SageMaker AI or Bedrock).
</details>

---

## 🎤 Interview questions

<details>
<summary>1. When use a pretrained AI service instead of Bedrock?</summary>
When the task is narrow and well defined (OCR, transcription, translation). It is cheaper, more predictable and gives structured outputs with confidence scores.
</details>

<details>
<summary>2. Sync versus async APIs?</summary>
Sync returns immediately for small inputs. Async starts a job for large or long inputs and delivers results later, via polling or SNS and S3 output.
</details>

<details>
<summary>3. How do you handle low-confidence output?</summary>
Route it to human review (A2I or a custom queue), log decisions and use reviewed data to adjust thresholds or custom models.
</details>

<details>
<summary>4. How can you protect customer data used with these services?</summary>
Least-privilege IAM, KMS encryption, VPC endpoints, PII redaction, and the Organizations AI services opt-out policy for content use.
</details>

<details>
<summary>5. Rekognition Custom Labels or build your own model?</summary>
Custom Labels for quick, small-data object detection without ML skills. A custom SageMaker model if you need control, specific architectures, or lower cost at scale.
</details>

---

## 📚 Official docs

- [AWS product lifecycle (availability changes)](https://aws.amazon.com/products/lifecycle)
- [Amazon Fraud Detector availability change](https://docs.aws.amazon.com/frauddetector/latest/ug/frauddetector-availability-change.html)
- [Amazon Rekognition](https://docs.aws.amazon.com/rekognition/latest/dg/what-is.html)
- [Amazon Textract](https://docs.aws.amazon.com/textract/latest/dg/what-is.html)
- [Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html)

---

## 🔗 Related topics

- Previous: [124 ML pipelines and MLOps](../124-ml-pipelines-and-mlops/README.md)
- Next: [126 Well-Architected Framework](../../16-architecture-and-migration/126-well-architected-framework/README.md)
- Related: [122 Bedrock and generative AI](../122-bedrock-and-generative-ai/README.md)
- Related: [123 RAG with Bedrock Knowledge Bases](../123-rag-with-bedrock-knowledge-bases/README.md)
- Related: [Step Functions](../../07-serverless-event-driven/073-step-functions/README.md)
- Related: [SQS](../../07-serverless-event-driven/075-sqs/README.md)
