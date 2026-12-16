# 134. Certification Roadmap

> A practical map of AWS certifications (Foundational to Specialty), which to take first, how to study using this repo, and how to prepare for the exam day. Names and exams change, so verify on the AWS site.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~40 min | **Cost to practice:** Free to plan (exam fees apply only when you register) (delete at the end)

## 🧠 In plain English (real-world analogy)

Certifications are like **driving licence levels**: a learner's permit (Foundational), a car licence (Associate), a truck or bus licence (Professional), and special endorsements such as motorcycle or hazardous goods (Specialty). The licence does not make you a great driver, but it proves you know the rules and passed a test.

| Analogy | AWS certification |
|---|---|
| Learner's permit | Cloud Practitioner, AI Practitioner |
| Car licence | Associate-level exams |
| Truck licence | Professional-level exams |
| Endorsement | Specialty exams |
| Real driving experience | Hands-on work (the exams reward it) |

**Where the analogy breaks:** a driving licence rarely expires quickly. AWS certifications expire after 3 years, and exams are updated as services change.

## 🤔 Why does this exist?

- **Proof of skill** for hiring and promotions.
- **A learning path**: the exam guides list what to learn, in order.
- **Partner requirements**: consulting partners need certified staff.
- **Confidence**: studying with a goal keeps you focused.
- **Common language** among teams and with AWS.

## ⚡ In one minute

- Four levels: **Foundational, Associate, Professional, Specialty**.
- Good first goal for beginners: **Cloud Practitioner**, then **Solutions Architect - Associate**.
- Pick by job: builder (Developer), operations (CloudOps Engineer), data (Data Engineer), ML (Machine Learning Engineer), security (Security Specialty).
- Certifications are valid for **3 years**; renew by passing the current exam (or the next level up, per AWS rules).
- Study = theory + **hands-on labs** + practice questions. Labs matter most.
- The list changes. As of this writing (December 2026) the Advanced Networking Specialty is announced to retire on December 31, 2026, and the Solutions Architect Professional exam moved to a new version (SAP-C03) in late 2026. Always check the certification page.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Foundational / Associate / Professional / Specialty | The four levels |
| Exam guide | Official PDF listing domains and weights |
| Domain | A big topic area with a percentage weight |
| Scenario question | A short story where you pick the best option |
| Multiple choice / multiple response | One right answer / two or more right answers |
| Scaled score | Score from 100 to 1,000; pass marks are around 700 for Foundational and Associate and 750 for Professional and Specialty (check the exam guide) |
| Pearson VUE | The company that runs test centres and online proctoring |
| Digital badge | Shareable proof you passed |
| AWS Skill Builder | AWS's free and paid training site |
| Well-Architected | Framework that many scenario questions test |
| Retake policy | Wait 14 days between attempts, with a limit per year (check current rules) |

## 🟢 Level 1 - Beginner: the basics

### The map (as of December 2026, verify before planning)

**Foundational**
- AWS Certified Cloud Practitioner (CLF): cloud basics, billing, shared responsibility, core services. No technical depth needed.
- AWS Certified AI Practitioner (AIF): AI, ML and generative AI concepts, Bedrock and SageMaker at overview level.

**Associate**
- Solutions Architect - Associate (SAA): design resilient, secure, cost-aware systems. The most popular first technical exam.
- Developer - Associate (DVA): build and deploy apps (Lambda, API Gateway, DynamoDB, CI/CD). Being updated, check the status.
- CloudOps Engineer - Associate (formerly SysOps Administrator): run, monitor, troubleshoot, automate.
- Data Engineer - Associate (DEA): pipelines, lakes, Glue, Kinesis, Redshift.
- Machine Learning Engineer - Associate (MLA): build, deploy and operationalize ML. Being updated, check the status.

**Professional**
- Solutions Architect - Professional (SAP): complex multi-account, migration, large-scale design.
- DevOps Engineer - Professional (DOP): CI/CD, IaC, automation, incident response at scale.
- Generative AI Developer - Professional (AIP): building production generative AI applications. A newer exam; verify availability and prerequisites.

**Specialty**
- Security - Specialty (SCS): identity, data protection, detection, incident response.
- Advanced Networking - Specialty (ANS): announced to retire December 31, 2026. Check whether you can still sit it.
- Older Specialties (Database, Data Analytics, SAP on AWS, Machine Learning Specialty) have been retired or replaced in past years. Do not follow old blog posts blindly.

**Other**
- Beta or new credentials appear (for example business-focused AI credentials). Treat beta exams as experiments.

### How exams work (the mental model)

1. You book through AWS Certification (Pearson VUE) at a test centre or online with a proctor (a person watching through your webcam).
2. Questions are multiple choice or multiple response. Some exams include unscored questions used to test future questions.
3. Each exam has domains with weights. A domain that is 30% of the exam deserves about 30% of your study.
4. Scenario questions describe a business need, often with words like **most cost-effective**, **least operational overhead**, **most secure**, **highly available**. These words are the question. Pick the option that satisfies THAT constraint, not just any working answer.
5. Result: scaled score and pass/fail, usually within days. Detailed per-domain feedback is given, not the exact questions.

### Which first? (simple chooser)

```mermaid
flowchart TD
  S[Start] --> A{New to cloud?}
  A -- Yes --> CP[Cloud Practitioner]
  A -- No --> B{Main job?}
  CP --> B
  B -- Design and build --> SAA[Solutions Architect Associate]
  B -- Write code --> DVA[Developer Associate]
  B -- Run systems --> OPS[CloudOps Engineer Associate]
  B -- Data --> DEA[Data Engineer Associate]
  B -- ML --> MLA[ML Engineer Associate]
  SAA --> SAP[Solutions Architect Professional]
  DVA --> DOP[DevOps Engineer Professional]
  OPS --> DOP
  SAA --> SEC[Security Specialty]
```

AWS does not require lower exams before higher ones, but the order above makes learning smoother.

### First hands-on (free): plan your path

Cost: **$0**.

1. Open the certification page and the **exam guide** for your first target. Note the domains and weights.
2. Make a table: domain, weight, how confident (1 to 5), which topic in this repo covers it.
3. Create a free AWS account only if you do not have one, and set a budget alarm first (see the billing topics). Check the current Free Tier rules, which are credit-based for new accounts.
4. Offline CLI practice habit:

```bash
aws help | head -20
aws s3 help | head -20
aws configure list    # shows what the CLI is configured with (offline, makes no AWS call)
```

✅ You should see a list of services and a mostly empty configuration if you have not set credentials.

**What just happened?** You turned a vague goal into a study plan tied to the official blueprint.

## 🟡 Level 2 - Practitioner: using it for real

### A study plan that works (8 weeks for Associate, part time)

| Week | Focus | How |
|---|---|---|
| 1 | Foundations: accounts, IAM, billing, Regions | Read this repo's sections 01 and 02; do the free labs |
| 2 | Networking: VPC, subnets, security groups, Route 53, ELB | Build a VPC by hand, then delete it |
| 3 | Compute and storage: EC2, EBS, S3, EFS | Launch, snapshot, lifecycle rules |
| 4 | Databases: RDS, Aurora, DynamoDB, caching | Compare choices with the "choosing a database" topic |
| 5 | Serverless and integration: Lambda, SQS, SNS, EventBridge, API Gateway | Build one event flow |
| 6 | Security, observability, cost | KMS, CloudTrail, CloudWatch, budgets |
| 7 | Architecture patterns and Well-Architected | Review reference architecture patterns |
| 8 | Practice exams, review weak domains, book exam | Timed runs, explain every wrong answer |

### Resource types

| Type | Examples | Tip |
|---|---|---|
| Official | Exam guide, sample questions, Skill Builder exam prep, AWS docs, whitepapers, FAQs | Start here, free parts are good |
| Labs | AWS free-tier account, Skill Builder labs, workshops | Hands-on is where memory forms |
| Practice exams | Official practice exam, third-party sets | Use to find gaps, not to memorise answers |
| Community | Study groups, Builder Center posts | Verify claims with docs |

### Mini scenario 1: reading a scenario question

> A company runs a web app on EC2 in one AZ. They need higher availability with the LEAST operational overhead. Which solution?

Steps: underline constraints (higher availability, least operational overhead). Candidate answers: (a) add EC2 in a second AZ behind an ALB with Auto Scaling, (b) migrate to self-managed Kubernetes on EC2, (c) write a custom script to restart instances, (d) use a larger instance. Best: (a). (b) and (c) add overhead; (d) does not add availability. The skill is **eliminate by constraint**.

### Mini scenario 2: "all options work" questions

Two answers both work. The tie-break words: "most cost-effective" (choose the cheaper managed or serverless or Spot where safe), "most secure" (least privilege, private, encrypted), "fastest recovery" (warm standby or active-active), "minimal code change" (rehost/replatform, not refactor).

### Mini scenario 3: common failure reasons and fixes

| Symptom | Cause | Fix |
|---|---|---|
| Fail by a few points, unsure why | Weak in one weighted domain | Use the score report domains, rebuild that area with labs |
| Know services but pick wrong answers | Ignoring constraint words | Practise underlining the constraint |
| Run out of time | Spending too long on hard questions | Flag and move on; first pass 1 to 1.5 minutes per question |
| Memorised practice questions | Real exam wording differs | Understand why each option is wrong |
| Online proctoring issues | Desk, ID, webcam, internet rules | Run the system test the day before; clean desk |

### Cost model

- Exam fees: roughly $100 USD for Foundational, $150 for Associate, $300 for Professional and Specialty, with local pricing and taxes. **Check the current price** on the AWS page. Beta exams are often cheaper.
- Discounts: AWS often gives a 50% voucher after you pass an exam (check the benefits page), and employers or partners may fund exams.
- Free: Skill Builder free tier, docs, exam guides, sample questions, AWS Cloud Quest and other games.
- Accessibility: AWS offers accommodations such as extra time for eligible candidates (request before booking).
- Lab spend: keep under a few dollars by deleting resources and using budgets.

### Keeping certifications alive

Valid for 3 years. AWS lets you recertify by passing the current version of the same exam, or by passing a higher-level exam in some cases (check the recertification page). Set a reminder 6 months before expiry.

## 🔴 Level 3 - Architect: designing your path

### Paths by role

| Role | Suggested sequence | Notes |
|---|---|---|
| Cloud architect | CLF (optional), SAA, SAP, Security Specialty | SAP rewards migration and multi-account experience |
| Developer | DVA, then DOP or SAA | Add the Generative AI Developer Professional if building AI products |
| DevOps / SRE | CloudOps Associate or SAA, DOP | Pair with Kubernetes certs (CKA) if on EKS |
| Data engineer | DEA, optional SAA | Strong with Glue, Kinesis, Redshift, Lake Formation |
| ML / AI engineer | AI Practitioner, MLA, Generative AI Developer Pro | Matches Bedrock and SageMaker topics here |
| Security engineer | SAA or CLF, Security Specialty | Focus on IAM, KMS, detection |
| Network engineer | SAA, Advanced Networking (if still available) | Hybrid, Direct Connect, Transit Gateway |
| Manager / sales | CLF, AI Practitioner | Fluency, not depth |

### Trade-offs: how deep to go

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| One Associate and stop | Quick, proves basics | Less depth | Early career, role needs breadth |
| Associate ladder (SAA + DVA + CloudOps) | Broad coverage ("triple") | Overlapping content, time | Consultants, partner needs |
| Straight to Professional | Efficient if experienced | Hard without hands-on | 3+ years real AWS work |
| Specialty | Deep expertise, recognised | Narrow, may retire | You live in that domain |
| Skip certs, build portfolio | Real evidence | Some employers filter by cert | Strong projects and references |

A good architect uses certifications as a **forcing function for coverage**, then builds judgment from incidents, design reviews and cost conversations.

### How to study at architect level

- Learn the **why**: for each service know when NOT to use it, limits, failure modes and the cheapest alternative.
- Practise **comparisons**: SQS vs SNS vs EventBridge, ALB vs NLB, Aurora vs DynamoDB, ECS vs EKS vs Lambda.
- Know **multi-account** design: Organizations, SCPs, Control Tower, Identity Center, centralised logging.
- Know **migration and DR**: the 7 Rs, backup and restore vs pilot light vs warm standby vs active-active, RPO and RTO.
- Know **cost**: Savings Plans vs Reserved vs Spot, data transfer charges, NAT gateway traps, S3 storage class choices.
- Use the **Well-Architected** pillars as a checklist for each answer.

### Quotas, rules and limits of the exam process

- Exam length and question count vary by level (roughly 65 questions in about 90 minutes for Foundational/Associate; Professional is longer, around 75 questions in about 180 minutes). Verify per exam guide.
- Retake wait times apply; fees are not refunded.
- ID rules and proctor rules are strict.
- NDAs forbid sharing exam content. Brain-dump sites violate AWS rules and can get you banned.

### When NOT to chase a certification

- Role does not need it and time is limited: build and ship something instead.
- Chasing every Specialty without using the services.
- Paying for suspicious "dumps" which are against the rules and teach wrong habits.

### Alternatives and equivalents

| AWS | GCP | Azure |
|---|---|---|
| Cloud Practitioner | Cloud Digital Leader | AZ-900 Azure Fundamentals |
| Solutions Architect Associate | Associate Cloud Engineer | AZ-104 / AZ-305 path |
| Solutions Architect Professional | Professional Cloud Architect | AZ-305 Azure Solutions Architect Expert |
| DevOps Engineer Professional | Professional Cloud DevOps Engineer | AZ-400 DevOps Engineer Expert |
| Security Specialty | Professional Cloud Security Engineer | AZ-500 / SC-series |
| Data Engineer Associate | Professional Data Engineer | DP-203 (check status) / Fabric exams |
| ML Engineer Associate | Professional ML Engineer | AI-102 / DP-100 |

Exam codes change; verify on each vendor's page. Also valuable, vendor neutral: CKA/CKAD (Kubernetes), Terraform Associate, and security credentials.

### Anti-patterns

- Memorising answers without understanding.
- Doing no hands-on.
- Studying only your favourite service.
- Booking the exam without checking the current exam guide version.
- Using one outdated course for a changed exam.
- Treating the badge as the goal instead of skills.

## 🌍 Real-world example

**Story:** Priya is a support engineer with some Linux skills, aiming to become a cloud engineer in 12 months.

| Month | Goal | Result |
|---|---|---|
| 1 | Cloud Practitioner | Passed, learned billing and shared responsibility |
| 2 to 4 | Solutions Architect Associate, labs: VPC, EC2, S3, RDS | Passed with a score in the 800s |
| 5 to 6 | Built a small serverless app with Terraform | Portfolio piece, real IAM debugging |
| 7 to 9 | CloudOps Engineer Associate while moving to a cloud ops role | Used monitoring and incident skills from work |
| 10 to 12 | Started Solutions Architect Professional, studied migration and multi-account | Targeting next year |

Numbers: about 8 hours per week, about $450 in exam fees (reduced by a pass voucher), under $20 in lab spend thanks to budgets and clean-ups. Outcome: promoted to cloud engineer; the badges helped get the interview, the labs won it.

```mermaid
flowchart LR
  CLF[Cloud Practitioner] --> SAA[Solutions Architect Associate]
  SAA --> OPS[CloudOps Associate]
  SAA --> SAP[Solutions Architect Professional]
  OPS --> DOP[DevOps Professional]
```

Reasoning: start broad, add depth in the direction the job moves, and never separate study from practice.

## 🧹 Clean up

Planning costs nothing. After labs:

```bash
aws ec2 describe-instances --region us-east-1 --query "Reservations[].Instances[].InstanceId"
aws s3 ls
aws budgets describe-budgets --account-id 123456789012
```

Delete any instances, volumes, NAT gateways, load balancers and buckets you created. Keep a budget alarm on. (Replace the account id with your own.)

## ⚠️ Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Ignoring exam guide weights | Studying the wrong things | Plan by domain weight |
| Only watching videos | Forgetting quickly | Do labs |
| Skipping constraint words | Wrong "working" answers | Underline them |
| Cheating or brain dumps | Ban and zero skill | Study honestly |
| Starting a Professional too soon | Frustration | Get hands-on years first |
| Not checking retirements | Wasted study | Verify on AWS page |
| Leaving lab resources running | Surprise bill | Clean up and budgets |

## ✅ Check yourself

**Beginner**
1. Name the four certification levels.
2. How long is a certification valid?
3. What do words like "least operational overhead" tell you in a question?

**Architect**
4. How would you plan a path from Cloud Practitioner to Solutions Architect Professional?
5. Why is hands-on more important than practice-question memorisation?

<details>
<summary>Answers</summary>

1. Foundational, Associate, Professional, Specialty.
2. Three years.
3. Choose the managed or serverless option; avoid self-managed solutions that add operations work.
4. CLF (optional), SAA with labs, real project experience, then SAP focusing on multi-account, migration, DR and cost.
5. Exams test judgment in scenarios; understanding why options fail transfers to new questions and to real jobs, while memorised answers do not.
</details>

## 🎤 Interview questions

<details>
<summary>1. Which AWS certification would you recommend to a beginner and why?</summary>
Cloud Practitioner for vocabulary, then Solutions Architect Associate for hands-on breadth, because it covers core services and design trade-offs.
</details>

<details>
<summary>2. Do certifications prove you can do the job?</summary>
They prove structured knowledge; real skill is shown by projects, incidents handled and design decisions. Use both.
</details>

<details>
<summary>3. How do you approach a scenario question with several valid answers?</summary>
Identify the constraint (cost, security, availability, overhead, speed), eliminate options that violate it, then pick the simplest managed solution that meets it.
</details>

<details>
<summary>4. How do you keep up with changes in AWS?</summary>
Release notes and What's New, re-invent talks, docs change logs, re-reading exam guides, and hands-on trials of new features.
</details>

<details>
<summary>5. Which certification would you pick for a security-focused role?</summary>
Solutions Architect Associate for base knowledge, then Security Specialty; supplement with hands-on IAM, KMS and detection labs.
</details>

## 📚 Official docs

- AWS Certification: https://aws.amazon.com/certification/
- Certification exam guides: https://docs.aws.amazon.com/aws-certification/latest/examguides/aws-certification-exam-guides.html
- AWS Skill Builder: https://skillbuilder.aws/
- AWS Training and Certification blog: https://aws.amazon.com/blogs/training-and-certification/

## 🔗 Related topics

- Previous: [133. Service mapping AWS, GCP, Azure](../133-service-mapping-aws-gcp-azure/README.md)
- Next: none (this is the last topic; return to the [repository index](../../README.md))
- Related: [Well-Architected framework](../126-well-architected-framework/README.md), [Reference architectures](../132-reference-architectures/README.md), [Setup free account and Free Tier](../../01-aws-fundamentals/005-setup-free-account-and-free-tier/README.md), [What is AWS](../../01-aws-fundamentals/001-what-is-aws/README.md)
