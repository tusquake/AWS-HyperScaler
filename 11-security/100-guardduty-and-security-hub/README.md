# 100. GuardDuty and Security Hub

> GuardDuty watches your AWS account for signs of attack and raises findings. Security Hub collects findings from many security services, checks your setup against standards, and ranks what to fix first.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** GuardDuty has a 30-day free trial per account per Region, then usage-based; Security Hub also has a trial. Practice cost is near $0 if you disable both afterwards (check the pricing pages)

---

## 🧠 In plain English (real-world analogy)

Think of **a building's security system**.

- **GuardDuty is the camera-and-alarm system with a smart guard** who watches camera footage (network logs, DNS logs, CloudTrail events) and says "someone is trying doors at 3 am and that face is on a known-criminal list".
- **Security Hub is the security control room** with one big screen. Reports from the cameras (GuardDuty), the fire-safety inspector (Inspector), the privacy auditor (Macie) and the building-code checklist (CSPM controls) all land on one screen, sorted by how dangerous they are.

| Building security | AWS |
|---|---|
| Camera footage | CloudTrail, VPC Flow Logs, DNS query logs |
| Smart guard watching footage | **GuardDuty** (threat detection) |
| Alarm report | A **finding** |
| Building-code checklist | **Security standards and controls** (for example CIS, AWS Foundational Security Best Practices) |
| Control room screen | **Security Hub** |
| Guard calls the fire brigade | **EventBridge** rule to Lambda, SNS or ticketing |

> 💡 **Where the analogy breaks:** GuardDuty does **not block** anything. It only reports. Someone or something (your automation) must act on the finding.

---

## 🤔 Why does this exist?

- **You cannot read every log.** An average account produces millions of events a day. Attacks hide in the noise.
- **Stolen credentials are the top cloud risk.** You need to notice "this access key is being used from a new country, calling unusual APIs".
- **Misconfiguration causes most breaches** (an open S3 bucket, a security group open to the world). Standards checklists find those automatically.
- **Many tools, many consoles.** Without a central place, findings get lost.
- **Compliance** needs evidence that you check continuously.

---

## ⚡ In one minute

- **GuardDuty** = managed **threat detection**. Turn it on with one click; no agents for the core feature.
- It analyses **CloudTrail management events, VPC Flow Logs and DNS logs** (you do not need to enable those yourself for GuardDuty to see them) using threat intelligence, machine learning and anomaly detection.
- Optional **protection plans**: S3, EKS (audit logs and runtime), Malware Protection (EC2 and S3), RDS login activity, Lambda network activity, and Runtime Monitoring (EC2, ECS and EKS).
- **Security Hub** = a **central place** for security findings and posture. It was re-launched in December 2025 with near-real-time risk analytics and exposure findings; the older posture-check product is now called **Security Hub CSPM**.
- Both support **AWS Organizations**: one **delegated administrator** account sees every account.
- Findings flow to **EventBridge**, so you can automate responses.
- Both are **Regional**. Turn them on in every Region you use (and consider all Regions, since attackers love unused ones).

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Finding** | One alert: what happened, which resource, how severe |
| **Severity** | Low, Medium, High, Critical (GuardDuty uses a number 1.0-8.9 mapped to levels; Security Hub uses its own scale) |
| **Threat intelligence** | Lists of known bad IPs and domains |
| **Baseline / anomaly** | What "normal" looks like, so unusual stands out |
| **Protection plan** | An optional GuardDuty feature covering a resource type (S3, EKS...) |
| **Delegated administrator** | An account in your Organization allowed to manage the service for all accounts |
| **Member account** | An account whose findings flow up to the administrator |
| **Trusted IP list / threat list** | Lists you give GuardDuty: IPs to ignore, or IPs to alert on |
| **Suppression rule** | A rule that auto-archives noisy findings you have judged harmless |
| **CSPM** | Cloud Security Posture Management: checking configuration against best practices |
| **Control / standard** | One check (for example "S3 buckets should block public access") / a group of controls |
| **ASFF / OCSF** | Finding formats. ASFF (AWS Security Finding Format) is the older JSON schema; OCSF (Open Cybersecurity Schema Framework) is the open schema used by the new Security Hub |
| **Exposure finding** | A finding that combines several weaknesses into one "this path to your data is open" story |

---

## 🟢 Level 1 - Beginner: the basics

### How GuardDuty works (under the hood)

GuardDuty reads **copies** of log data that AWS already collects, independently of your own settings. It does not slow down your workloads and needs no agents for the base feature.

```mermaid
flowchart LR
    CT["CloudTrail events"] --> GD["GuardDuty<br/>threat intel + ML + rules"]
    FL["VPC Flow Logs"] --> GD
    DNS["DNS query logs"] --> GD
    GD --> F["Findings"]
    F --> SH["Security Hub"]
    F --> EB["EventBridge"]
    EB --> ACT["Lambda / SNS / ticket / chat"]
```

Detection ideas it uses:

| Idea | Example finding |
|---|---|
| **Known bad** (threat lists) | `Backdoor:EC2/C&CActivity.B` (instance talks to a command-and-control server) |
| **Anomaly** (unusual behaviour) | `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS` (instance role credentials used from outside AWS) |
| **Behaviour patterns** | `Recon:EC2/PortProbeUnprotectedPort` (someone port-scanning you) |
| **Crypto mining** | `CryptoCurrency:EC2/BitcoinTool.B!DNS` |
| **S3 abuse** | `Exfiltration:S3/AnomalousBehavior` (with the S3 protection plan) |

### How Security Hub works

1. You enable Security Hub. It connects to integrated services (GuardDuty, Inspector, Macie, IAM Access Analyzer, Firewall Manager, partners).
2. With **CSPM**, it runs **controls** against your resources using AWS Config (so AWS Config recording must be on) and reports pass or fail.
3. It normalises everything into one format and stores it centrally.
4. It correlates signals to show **exposures** and priority.

> 💡 **Mental model:** GuardDuty answers "is something bad happening?". CSPM answers "is anything set up in a risky way?". Security Hub answers "of everything, what should I look at first?".

### First hands-on: turn on GuardDuty and make a sample finding

**Cost:** 30-day free trial in a new Region, then billed per volume of events analysed (check the pricing page). Disable at the end. **Region:** us-east-1.

**Console steps**
1. Open **GuardDuty**, then **Get started**, then **Enable GuardDuty**.
2. Go to **Settings**, then **Generate sample findings**.
3. Open **Findings**. Sample findings have `[SAMPLE]` in the title. Click one and read the details: severity, resource, actor IP, time.

**CLI**
```bash
aws guardduty create-detector --enable --region us-east-1
# returns { "DetectorId": "12abc34d567e8fa901bc2d34e56789f0" }

aws guardduty create-sample-findings \
  --detector-id 12abc34d567e8fa901bc2d34e56789f0 \
  --finding-types Backdoor:EC2/C\&CActivity.B \
  --region us-east-1

aws guardduty list-findings --detector-id 12abc34d567e8fa901bc2d34e56789f0 --region us-east-1
```

✅ **You should see:** a finding of type `Backdoor:EC2/C&CActivity.B` flagged as sample, severity High.

**What just happened?** The detector is GuardDuty's per-Region switch. It immediately begins analysing your logs. Sample findings are fake data so you can try integrations safely without an attack.

### Security Hub first look

1. Open **Security Hub** and follow the enable flow (it asks you to enable AWS Config recording for posture controls; Config costs money, see [AWS Config](../../10-observability/093-aws-config/README.md)).
2. Choose standards: **AWS Foundational Security Best Practices** is the best starting point.
3. Open **Findings** and sort by severity.

The console flow has changed with the new Security Hub; follow the on-screen setup and the docs linked below. CLI for the CSPM-era API is `aws securityhub ...` (check `aws securityhub help` for the version you have).

---

## 🟡 Level 2 - Practitioner: using it for real

### GuardDuty protection plans

| Plan | Watches | Needs |
|---|---|---|
| **Foundational** (always on) | CloudTrail management events, VPC Flow Logs, DNS logs | Nothing |
| **S3 Protection** | CloudTrail data events for S3 (unusual reads, deletes, policy changes) | Enable the plan; no need to turn on data events yourself |
| **EKS Protection** | Kubernetes audit logs | Enable the plan |
| **Runtime Monitoring** | OS-level behaviour on EC2, ECS (Fargate included) and EKS through a lightweight agent | Agent (managed automatically if you choose) |
| **Malware Protection for EC2** | Scans EBS volumes when a finding suggests an infected instance | Enable the plan |
| **Malware Protection for S3** | Scans new objects uploaded to chosen buckets | Enable per bucket |
| **RDS Protection** | Anomalous logins to Aurora and RDS | Enable the plan |
| **Lambda Protection** | Network activity from Lambda functions | Enable the plan |

Enable only what you need and use. Each plan has its own pricing line.

### Realistic scenarios

**Scenario 1: alert on High findings by email.**
EventBridge rule on GuardDuty findings with severity at least 7, target an SNS topic:
```bash
aws events put-rule --name gd-high-findings --region us-east-1 \
  --event-pattern '{"source":["aws.guardduty"],"detail-type":["GuardDuty Finding"],"detail":{"severity":[{"numeric":[">=",7]}]}}'

aws events put-targets --rule gd-high-findings --region us-east-1 \
  --targets Id=1,Arn=arn:aws:sns:us-east-1:123456789012:security-alerts
```
(The SNS topic also needs a resource policy that lets EventBridge publish. See [EventBridge](../../07-serverless-event-driven/074-eventbridge/README.md) and [SNS](../../07-serverless-event-driven/076-sns/README.md).)

**Scenario 2: auto-isolate a compromised EC2 instance.**
On finding type `UnauthorizedAccess:EC2/*` or `Backdoor:EC2/*`, EventBridge starts a Lambda or Step Functions workflow that:
1. Swaps the instance's security group to an empty "quarantine" group (no inbound or outbound).
2. Snapshots the EBS volumes for forensics.
3. Tags the instance `quarantine=true` and notifies on-call.

It does not terminate the instance, because you want evidence. A cautious design uses human approval for production.

**Scenario 3: suppress noise.** A vulnerability scanner your company owns triggers `Recon:EC2/Portscan`. Create a **suppression rule** (filter: finding type = that, and remote IP = scanner IP) with action **Archive**. Findings still exist (archived) but stop alerting. Review suppression rules every quarter.

### Multi-account setup (the right way)

In AWS Organizations:
1. From the management account, designate a **security tooling account** as GuardDuty and Security Hub delegated administrator (`aws guardduty enable-organization-admin-account --admin-account-id 123456789012`).
2. In that account, set **auto-enable for new members** so every new account is covered on day one.
3. Aggregate findings into one **home Region** with Security Hub **cross-Region aggregation** (a finding aggregator), so you read one console.

See [Accounts and Organizations](../../01-aws-fundamentals/007-accounts-and-organizations/README.md).

### Security Hub in practice

| Feature | What it gives you |
|---|---|
| **Standards** (AWS FSBP, CIS, PCI DSS, NIST 800-53) | Pass/fail per control and a score |
| **Automation rules** | Auto-change severity, suppress, or add notes to findings matching criteria |
| **Custom actions** | A console button that sends selected findings to EventBridge (for example to open a ticket) |
| **Exposure findings** | Combines weaknesses (for example internet-reachable instance + vulnerable software + overly broad role) into a prioritised risk |
| **Integrations** | GuardDuty, Inspector, Macie, Access Analyzer, Firewall Manager, and many partner products (Jira, ServiceNow, SIEMs) |

### Pricing model

- **GuardDuty:** you pay for the **volume analysed**: CloudTrail management event counts, VPC Flow Log and DNS log GB, plus separate meters for each protection plan (S3 events, EKS audit logs, runtime vCPU-hours, malware scan GB). 30-day free trial for each feature. Exact rates are on the pricing page.
- **Security Hub:** historically priced per **security check** and per **finding ingested**; the new version has its own pricing tied to the resources and findings processed. Check the current pricing page. Note that CSPM relies on **AWS Config**, whose configuration-item charges can exceed Security Hub's own fee in big accounts.
- **Levers:** enable only needed plans; set up suppression rules; disable Security Hub standards you do not follow (every enabled control runs checks).

### Monitoring GuardDuty and Security Hub themselves

- Alarm if the **detector gets disabled** (CloudTrail event `DeleteDetector` or `UpdateDetector` with `enable=false`); a smart attacker's first move is to turn off the alarm.
- Check member coverage: GuardDuty's **Accounts** page shows which accounts are not enabled.
- Review **finding export**: export to S3 (with a KMS key) for long retention, since GuardDuty keeps findings only for 90 days.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No findings at all | Normal for a quiet account! Or detector disabled in this Region | Generate sample findings to test the pipeline |
| Same noisy finding repeats | Known benign activity (scanner, red team) | Suppression rule or trusted IP list |
| Security Hub controls say "No data" | AWS Config not recording | Enable Config recorder (include global resources in one Region) |
| Cannot see member findings | Member not accepted or auto-enable off | Use delegated administrator and auto-enable |
| EventBridge rule never fires | Rule created in the wrong Region | Create the rule in the same Region as the findings |
| Runtime Monitoring agent not running on EKS | Node IAM or add-on issue | Check the GuardDuty EKS add-on status |

---

## 🔴 Level 3 - Architect: designing with it

### Reference architecture: central security account

```mermaid
flowchart LR
    subgraph Members["Member accounts (all Regions)"]
        G1["GuardDuty"]
        I1["Inspector"]
        M1["Macie"]
        C1["Config + CSPM controls"]
    end
    Members --> SH["Security Hub<br/>(delegated admin, home Region)"]
    SH --> EB["EventBridge"]
    SH --> S3["S3 log archive<br/>(KMS, Object Lock)"]
    EB --> SOAR["Lambda / Step Functions<br/>auto-response"]
    EB --> SIEM["SIEM / ticketing / chat"]
```

### Design options

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **GuardDuty + Security Hub (native)** | Fast to start, low ops, tight AWS integration | Less flexible correlation outside AWS | Most AWS-centric teams |
| **Add Amazon Detective** | Graph investigation of a finding's history | Extra cost | Regular investigations |
| **Send to a SIEM** (Splunk, Sentinel, Security Lake with OpenSearch) | Multi-cloud correlation, long retention, custom detections | You own detection logic | Large SOC, multi-cloud |
| **Amazon Security Lake** | Central, normalised OCSF data lake in your S3 | Storage and query cost | Long-term analytics and many tools |
| **Third-party CNAPP** (Wiz, Prisma, etc.) | Rich multi-cloud posture | Licence cost | Multi-cloud estates |

### Security and IAM

- **Separate the security account**: the people who administer the workloads must not be able to disable detection. Use **SCPs** to deny `guardduty:DeleteDetector`, `guardduty:DisassociateFromMasterAccount`, `securityhub:DisableSecurityHub` and similar (see [Permissions Boundaries and SCPs](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)).
- **Remediation roles:** auto-response Lambda gets a narrow role (change security group, create snapshot, tag), not admin.
- **Encrypt exported findings** with KMS ([KMS](../096-kms/README.md)); enable S3 Object Lock for tamper-proof evidence.
- **Cross-account:** the admin account reads members' findings via the service integration, not via IAM roles you manage.
- **Pair with CloudTrail** ([CloudTrail](../../10-observability/092-cloudtrail/README.md)). GuardDuty reads management events itself, but you still want your own trail for audit and for data events you care about.

### HA, DR and SLA

- Both are Regional managed services. Findings do **not** replicate across Regions automatically, except via Security Hub cross-Region aggregation (which copies findings to the home Region; the source Region keeps its copy).
- Enable detection in **all Regions**, including those you never use, since attackers deploy there to avoid attention. Use an SCP to deny unused Regions too.
- Export findings to S3 with cross-Region replication for DR of evidence.
- Design response automation to be **idempotent** (running twice is safe), because EventBridge delivers at least once.

### Limits and quotas (verify in each service's quotas page)

| Item | Note |
|---|---|
| GuardDuty finding retention | 90 days in the service; export for longer |
| One detector per account per Region | Yes |
| Member accounts per administrator | Large (tens of thousands by default for GuardDuty; check the quotas page) |
| Trusted IP list / threat list size | Limited number of lists and entries per detector |
| Finding publishing frequency to EventBridge | New findings immediately; updates every 6 hours by default (configurable to 15 minutes or 1 hour) |

### Cost levers

- GuardDuty cost scales with **CloudTrail event volume and flow log volume**; noisy accounts (big data pipelines, heavy S3 data events) cost more. Look at the **Usage** tab to see cost by data source and by account.
- Turn off plans for resource types you do not have (no EKS? no EKS plan).
- In Security Hub keep only relevant standards; each control runs on schedule and on change.
- Dev/test accounts: consider enabling at lower plan levels but never **zero** coverage.
- **Config** costs: limit recorded resource types where you can, but keep what CSPM needs.

### When NOT to rely on them

- They are **detective**, not **preventive**: they will not stop an attack. Pair with preventive controls (SCPs, security groups, least-privilege IAM, [WAF](../099-waf-and-shield/README.md), [Network Firewall](../102-network-firewall/README.md)).
- Not a replacement for **vulnerability scanning** (see [Inspector and Macie](../101-inspector-and-macie/README.md)).
- Do not treat a green score as "secure". Controls check configuration, not business logic.

### Alternatives and equivalents

| Cloud | Threat detection | Posture and aggregation |
|---|---|---|
| **Google Cloud** | Security Command Center (Event Threat Detection) | Security Command Center |
| **Azure** | Microsoft Defender for Cloud (threat protection) | Defender for Cloud, Microsoft Sentinel as SIEM |
| **Neutral** | Falco, Wazuh, SIEMs, Wiz, CrowdStrike | CNAPP tools |

### Anti-patterns

- Enabling GuardDuty in **one Region only**.
- **Nobody reads the findings.** An alert with no owner is useless; assign on-call and SLAs (High findings within hours).
- Auto-terminating instances (destroys evidence and can cause outages from false positives).
- Giving workload admins power to **disable** the detector.
- Suppressing broad finding types instead of narrow filters.
- Skipping AWS Config and wondering why CSPM shows nothing.

---

## 🌍 Real-world example

**Story:** a startup with 12 AWS accounts leaked an IAM access key in a public repository. Within 40 minutes an attacker used it to launch 20 large GPU instances in `ap-southeast-2`, a Region the company never used, for crypto mining. The bill started at about $90 per hour.

**What GuardDuty did:** it raised `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration` style and `CryptoCurrency:EC2/BitcoinTool.B` findings in that Region (it was enabled in all Regions through the organization). An EventBridge rule forwarded the High findings to a Lambda function that:
1. Attached an explicit-deny policy to the offending IAM user (revoking effective access).
2. Stopped the instances (not terminated) and snapshotted the volumes.
3. Paged the on-call engineer.

```mermaid
flowchart LR
    K["Leaked key used in unused Region"] --> GD["GuardDuty finding (High)"]
    GD --> EB["EventBridge"]
    EB --> L["Lambda: deny policy, stop instances, snapshot"]
    EB --> P["Pager"]
    GD --> SH["Security Hub (central view)"]
```

**Result:** detection to containment in about 9 minutes; damage limited to roughly $15 of compute rather than a multi-thousand-dollar weekend. Follow-up: an SCP denying unused Regions, the key moved to roles via [Identity Center](../../02-iam-and-identity/017-identity-center-sso/README.md), and secret scanning on repositories. Reasoning: detection everywhere plus automated first response beats human reaction time.

---

## 🧹 Clean up

If you only practised, turn the services off so the trial does not roll into paid usage:
```bash
aws guardduty list-detectors --region us-east-1
aws guardduty delete-detector --detector-id 12abc34d567e8fa901bc2d34e56789f0 --region us-east-1
aws events remove-targets --rule gd-high-findings --ids 1 --region us-east-1
aws events delete-rule --name gd-high-findings --region us-east-1
```
For Security Hub, use the console **Settings, General, Disable** flow (or `aws securityhub disable-security-hub` for the CSPM-era API), then stop the AWS Config recorder if you started it only for this lab.

---

## ⚠️ Common mistakes

1. Enabling in only **one Region**.
2. No one **owns** findings.
3. Forgetting that GuardDuty is **detective only**.
4. Letting admins **disable** it (no SCP).
5. Running CSPM without **AWS Config** recording.
6. **Auto-terminating** instances on findings.
7. Not exporting findings (retention is 90 days).
8. Ignoring cost drivers like S3 data events and high-volume Flow Logs.
9. Treating **sample findings** as real, or never testing the alert path.

---

## ✅ Check yourself

**Beginner**

1. What data does GuardDuty analyse by default?
2. What does Security Hub add that GuardDuty alone does not?
3. Can GuardDuty block an attacker?

<details><summary>Answers</summary>

1. CloudTrail management events, VPC Flow Logs and DNS logs (read by GuardDuty directly).
2. A central view across many services and accounts, posture checks against standards, and prioritisation of what to fix.
3. No. It reports. Your automation or people must respond.
</details>

**Architect**

4. How do you stop a workload admin from turning detection off?
5. How would you build an automated first response safely?

<details><summary>Answers</summary>

4. Run detection from a separate security account with delegated admin and use SCPs to deny the disable and delete actions on GuardDuty and Security Hub for member accounts.
5. EventBridge to Step Functions or Lambda with a narrow role; quarantine rather than terminate; snapshot for evidence; human approval for production; make it idempotent and alert on failures.
</details>

---

## 🎤 Interview questions

<details><summary>1. How do you cover a 50-account Organization?</summary>

Delegated administrator in a security tooling account, auto-enable for new members, all Regions, cross-Region aggregation in Security Hub, SCPs to protect the setup.
</details>

<details><summary>2. GuardDuty vs Inspector vs Macie?</summary>

GuardDuty detects threats and suspicious activity. Inspector scans for software vulnerabilities. Macie finds sensitive data in S3. Security Hub aggregates all of them.
</details>

<details><summary>3. How long does GuardDuty keep findings?</summary>

90 days. Export to S3 for longer retention.
</details>

<details><summary>4. A finding says an EC2 role's credentials are used outside AWS. What do you do?</summary>

Treat as a compromise: revoke the role's active sessions (add a deny policy with a time condition), isolate the instance, snapshot, investigate how credentials leaked (for example SSRF to the metadata service; enforce IMDSv2), rotate secrets.
</details>

<details><summary>5. Why can Security Hub's cost surprise you?</summary>

CSPM depends on AWS Config, and Config recording charges plus per-check charges grow with the number of resources and accounts.
</details>

---

## 📚 Official docs

- [What is Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
- [GuardDuty finding types](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-active.html)
- [What is AWS Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html)
- [Security Hub generally available announcement](https://aws.amazon.com/about-aws/whats-new/2025/12/security-hub-near-real-time-risk-analytics)
- [GuardDuty pricing](https://aws.amazon.com/guardduty/pricing/)
- [AWS CLI `guardduty`](https://docs.aws.amazon.com/cli/latest/reference/guardduty/index.html)

---

## 🔗 Related topics

- Previous: [099. WAF and Shield](../099-waf-and-shield/README.md)
- Next: [101. Inspector and Macie](../101-inspector-and-macie/README.md)
- Related: [CloudTrail](../../10-observability/092-cloudtrail/README.md), [AWS Config](../../10-observability/093-aws-config/README.md), [EventBridge](../../07-serverless-event-driven/074-eventbridge/README.md), [Access Analyzer and Least Privilege](../../02-iam-and-identity/020-access-analyzer-and-least-privilege/README.md)
