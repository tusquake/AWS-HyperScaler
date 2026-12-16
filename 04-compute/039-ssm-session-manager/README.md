# 039. Systems Manager Session Manager

> Session Manager lets you open a shell on an EC2 instance (or other managed machine) through AWS, with no open SSH port, no key pair and a full audit trail.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** Free for Session Manager itself; roughly $0.01 for a tiny instance, more if you add VPC endpoints (delete after)

## 🧠 In plain English (real-world analogy)

Think of **a hotel where you do not carry a room key**.

- Old way (SSH): every room has a door facing the street and you carry a metal key. If someone copies the key or the street door is left open, a stranger can walk in.
- New way (Session Manager): the room has **no street door at all**. Instead, a staff member inside the room calls the front desk and says "I am here and I am listening". When you want to go in, you ask the front desk. The desk checks your **ID badge** (IAM), logs the visit, and connects you by phone line to the staff member.

| Analogy | AWS term |
|---|---|
| Street door with a key | Public IP + port 22 + SSH key pair |
| Staff member inside the room | SSM Agent on the instance |
| Front desk | Systems Manager service (Session Manager) |
| Your ID badge and the rules about who may enter | IAM permissions |
| The visit log and recordings | CloudTrail, CloudWatch Logs, S3 session logs |
| Phone line connection | An encrypted WebSocket channel |

**Where the analogy breaks:** the agent does not wait for a call. It makes **outbound** HTTPS connections to AWS and keeps them open. That is why no inbound port is needed. It also means the instance **must** have a way to reach AWS (internet, NAT or VPC endpoints), or no one can get in.

## 🤔 Why does this exist?

SSH and RDP bring many problems:

- **Open ports:** port 22 or 3389 exposed to the internet is attacked within minutes.
- **Key management:** key pairs get shared, copied to laptops, forgotten, never rotated, and ex-employees keep them.
- **Bastion hosts:** extra servers to patch, pay for and secure.
- **No clear audit:** who ran what, when? SSH logs live on each server and can be edited.
- **Private subnets:** servers with no public IP are hard to reach.

Session Manager gives **IAM-controlled, logged, keyless access without inbound networking**.

## ⚡ In one minute

- **AWS Systems Manager (SSM)** is a toolbox of operations features; **Session Manager** is the "shell access" part. **Run Command**, **Patch Manager**, **Parameter Store** and others are siblings.
- An instance is **managed** when the **SSM Agent** runs on it, it has an **IAM role** with SSM permissions (`AmazonSSMManagedInstanceCore`), and it can reach the SSM endpoints.
- Connect from the Console, the `aws ssm start-session` CLI (needs the Session Manager plugin), or an SSH config that proxies through SSM.
- Access is controlled by **IAM** policies on `ssm:StartSession`; every session can be **logged** to CloudTrail, CloudWatch Logs or S3.
- Supports **port forwarding** (reach an RDS database in a private subnet) and **SSH over SSM** without opening port 22.
- There is no extra charge for Session Manager. You pay for any VPC endpoints, logging storage and the instances.
- Linux, Windows and macOS instances, plus on-premises servers (hybrid activation), are supported.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Systems Manager (SSM) | AWS service family for operating fleets of machines. |
| Session Manager | The SSM capability that opens interactive shells. |
| SSM Agent | The small program on the instance that talks to Systems Manager. |
| Managed node / managed instance | A machine registered with SSM and showing as "Online". |
| Instance profile | The wrapper that attaches an IAM role to an EC2 instance. |
| `AmazonSSMManagedInstanceCore` | The AWS managed policy that gives an instance the SSM basics. |
| DHMC | Default Host Management Configuration: gives SSM permissions to all instances in an account/Region without per-instance roles. |
| Session Manager plugin | A local helper program you install so the AWS CLI can start sessions. |
| Session document | A template (for example `SSM-SessionManagerRunShell`) defining what a session does. |
| Port forwarding | Tunnelling a local port to a port on the instance or a remote host. |
| VPC interface endpoints | Private doors inside your VPC to AWS services (`ssm`, `ssmmessages`, `ec2messages`). |
| `ssm-user` | The default OS user that sessions run as on Linux. |
| Hybrid activation | Registering non-EC2 servers (on-premises, other clouds) with SSM. |
| Fleet Manager | A console view of managed nodes (including remote file/registry access). |

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

Three parties are involved: **you**, **the Systems Manager service**, and **the SSM Agent** on the instance.

```mermaid
sequenceDiagram
    participant U as You (console or CLI)
    participant IAM as IAM
    participant SSM as Systems Manager service
    participant A as SSM Agent on the instance
    A->>SSM: Opens outbound HTTPS and WebSocket channels, keeps them alive
    U->>IAM: Signs the StartSession request
    IAM-->>U: Allowed (policy check)
    U->>SSM: StartSession for instance i-0123...
    SSM->>A: Tells the agent over its open channel: session requested
    A->>SSM: Opens a data channel for this session
    U->>SSM: Connects to the data channel (WebSocket over TLS)
    SSM-->>U: Shell input and output stream both ways
```

Step by step:

1. At boot the **SSM Agent** starts. It uses the instance role's temporary credentials to register with the Systems Manager service. It talks to three groups of endpoints: `ssm`, `ssmmessages` and `ec2messages` (for the older command channel).
2. The agent holds an **outbound** connection open and waits.
3. When you call `StartSession`, IAM checks that you may start a session on that instance.
4. The service sends a message to the agent through the connection it already holds.
5. The agent starts a shell and attaches it to a new WebSocket data channel, encrypted with TLS (and optionally with a KMS key for extra encryption).
6. Your terminal sends keystrokes through the service, and gets output back.
7. When you disconnect (or the idle timeout hits), the channel closes and the shell ends.

Key idea: **nothing connects in to your instance.** The instance calls out. So the security group can have **zero inbound rules**.

### What an instance needs

Four conditions. If a session does not work, one of these is missing.

1. **SSM Agent installed and running.** It is pre-installed on Amazon Linux 2023, Amazon Linux 2, recent Ubuntu, and Windows Server AMIs from AWS.
2. **IAM permissions for the instance:** attach the managed policy `AmazonSSMManagedInstanceCore` to the instance's role (via an instance profile), or enable **Default Host Management Configuration**.
3. **Network path to the SSM endpoints** over HTTPS (443): via a NAT gateway or internet gateway with a public IP, or via **VPC interface endpoints**.
4. **IAM permissions for the user** to call `ssm:StartSession` on that instance.

### Who is allowed to connect (you)

A minimal user policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ssm:StartSession",
      "Resource": [
        "arn:aws:ec2:us-east-1:123456789012:instance/*",
        "arn:aws:ssm:*:*:document/SSM-SessionManagerRunShell"
      ],
      "Condition": { "StringEquals": { "ssm:resourceTag/Env": "dev" } }
    },
    {
      "Effect": "Allow",
      "Action": ["ssm:TerminateSession", "ssm:ResumeSession"],
      "Resource": "arn:aws:ssm:*:*:session/${aws:username}-*"
    }
  ]
}
```

The condition means "you may only open sessions on instances tagged `Env=dev`". (If you use Identity Center or roles, use `${aws:userid}` or the equivalent for your setup; see [012-iam-fundamentals](../../02-iam-and-identity/012-iam-fundamentals/README.md).)

### Hands-on lab (about 15 minutes)

**Region: `us-east-1`.** **Cost:** about a cent for a `t3.micro` for under an hour. There is no charge for Session Manager. If your instance is in a **public subnet with a public IP** (the default VPC), no endpoints are needed. For a private subnet, see Level 2.

Goal: connect to a server with **no inbound ports and no key pair**.

#### Console steps

1. **IAM** then **Roles** then **Create role**. Trusted entity: **AWS service**, use case **EC2**. Attach the policy **AmazonSSMManagedInstanceCore**. Name it `my-ssm-role`. Create. (The console creates a matching instance profile of the same name.)
2. **EC2** then **Launch instances**. Name `ssm-lab`. AMI **Amazon Linux 2023**, type `t3.micro`. **Key pair: Proceed without**. Network: default VPC, **auto-assign public IP: enable**. Security group: create one with **no inbound rules**.
3. Under **Advanced details** then **IAM instance profile**, choose `my-ssm-role`. Launch.
4. Wait about 2 minutes for the instance to pass status checks. Open **Systems Manager** then **Fleet Manager** (or **Session Manager**). Your instance should appear as **Online**.
5. **Session Manager** then **Start session**, select the instance, click **Start session**. (Or in EC2, select the instance then **Connect** then **Session Manager** tab.)

#### CLI steps

Install the Session Manager plugin on your computer first (see the official docs for your OS; it is a small installer or package). Then:

```bash
# Is the instance registered? (look for PingStatus Online)
aws ssm describe-instance-information \
  --query 'InstanceInformationList[].[InstanceId,PingStatus,PlatformName,AgentVersion]' \
  --output table --region us-east-1

# Open a shell
aws ssm start-session --target i-0123456789abcdef0 --region us-east-1
```

Inside the session:

```bash
whoami
hostname
sudo dnf check-update | head
exit
```

✅ **You should see:**

- In the instance list `PingStatus` = `Online`.
- A prompt like `sh-5.2$` and `whoami` printing `ssm-user`.
- The instance's security group still has **zero inbound rules**.
- After `exit`, the session shows as `Terminated` under **Session Manager** then **Session history**.

**What just happened?**

1. The agent had registered by itself using the instance role, over outbound HTTPS.
2. Your request was authorised by IAM, then relayed to the agent through the open channel.
3. A shell ran as `ssm-user` (with passwordless sudo by default).
4. The session was recorded in the account's history and in CloudTrail (`StartSession` event).

**If the instance does not show up:** wait 5 minutes; confirm the role is attached; confirm outbound internet or VPC endpoints; check the agent log (`/var/log/amazon/ssm/amazon-ssm-agent.log`). See the troubleshooting table below.

## 🟡 Level 2 - Practitioner: using it for real

### Private subnets: VPC endpoints

An instance in a private subnet with no NAT cannot reach SSM. Create three **interface VPC endpoints** in the VPC (Console: **VPC** then **Endpoints**):

| Endpoint service name | Purpose |
|---|---|
| `com.amazonaws.us-east-1.ssm` | Main SSM API |
| `com.amazonaws.us-east-1.ssmmessages` | Session Manager data channel |
| `com.amazonaws.us-east-1.ec2messages` | Run Command and agent messaging |

Settings: enable **Private DNS**; attach a security group that allows **inbound 443 from the instance subnets or security groups**; place one endpoint network interface in each AZ you use.

Optional extras: `com.amazonaws.us-east-1.logs` (CloudWatch Logs), `com.amazonaws.us-east-1.kms` (if you encrypt the session), and the S3 gateway endpoint (if you log to S3 or use S3-hosted agent updates).

```bash
aws ec2 create-vpc-endpoint --vpc-id vpc-0abc1234def567890 \
  --vpc-endpoint-type Interface \
  --service-name com.amazonaws.us-east-1.ssmmessages \
  --subnet-ids subnet-0abc1234def567890 subnet-0def4567abc123890 \
  --security-group-ids sg-0123456789abcdef0 \
  --private-dns-enabled
```

Pricing: interface endpoints cost money per hour per AZ plus per GB. Three endpoints in two AZs is six endpoint-hours per hour. Compare with the cost of a NAT gateway; both are valid ([030](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md)).

### Default Host Management Configuration (DHMC)

Instead of attaching a role to every instance, turn on DHMC for the account and Region (Systems Manager then **Fleet Manager** then **Account management** then **Configure Default Host Management Configuration**). SSM then uses a service role (default `AWSSystemsManagerDefaultEC2InstanceManagementRole`) for instances that do not have their own instance profile. This is handy for fleets built by other teams. Instances need IMDSv2 and a recent agent for it. If an instance has its own profile, that profile is used. Check the docs for the exact requirements.

### Port forwarding (reach private databases without a bastion)

```bash
aws ssm start-session --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["22"],"localPortNumber":["2222"]}'
```

Forward to a **remote host** (like an RDS database) through the instance:

```bash
aws ssm start-session --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["mydb.abc123xyz.us-east-1.rds.amazonaws.com"],"portNumber":["5432"],"localPortNumber":["15432"]}'
```

Now point your local DB client at `localhost:15432`. The traffic goes: your laptop, then AWS SSM, then the instance, then the database. The database security group must allow the instance.

### SSH through Session Manager (no port 22 open)

Add to `~/.ssh/config`:

```text
Host i-* mi-*
    ProxyCommand sh -c "aws ssm start-session --target %h --document-name AWS-StartSSHSession --parameters 'portNumber=%p'"
```

Then `ssh ec2-user@i-0123456789abcdef0`. You still need an SSH key or EC2 Instance Connect-pushed key, but you do not need any open inbound port. Useful for `scp` and tools that need SSH.

### Run commands without a session (Run Command)

Sibling feature: run a script on many instances at once, no interactive shell:

```bash
aws ssm send-command --document-name AWS-RunShellScript \
  --targets Key=tag:Env,Values=dev \
  --parameters 'commands=["uptime","df -h"]' \
  --comment "health check"
aws ssm list-command-invocations --command-id <command-id> --details
```

### Logging and auditing sessions

Where to look:

| Source | What you get |
|---|---|
| CloudTrail | Who started and ended a session, and when (not the commands) |
| Session history (console) | List of sessions with status |
| CloudWatch Logs (configured in Session Manager preferences) | Full text of the session (stdin/stdout) |
| S3 (configured in preferences) | Session transcripts as objects |
| Optional KMS encryption | Encrypt session data and logs with your key |

Configure under **Systems Manager** then **Session Manager** then **Preferences**: enable CloudWatch logging (and S3), set **idle session timeout** (default 20 minutes, up to 60), set **maximum session duration**, enable **KMS encryption**, configure the shell profile (for example, a banner or run-as user).

The instance role must be allowed to write to the chosen log group or bucket (for example `logs:CreateLogStream`, `logs:PutLogEvents`, or `s3:PutObject`).

### Run as a different OS user

By default sessions run as `ssm-user`. In **Preferences** enable **Run As** and name an OS user (for example `ec2-user`), or let a session tag `SSMSessionRunAs` on the IAM principal decide per person. Per-person OS users make audit logs more meaningful.

### Mini scenario 1: replace a bastion host

Before: a `t3.small` bastion in a public subnet with port 22 open to the office. Cost about $15 per month, plus key management. After: remove the bastion. Engineers use `aws ssm start-session` to the app instances (private subnets) and port forwarding to the database. Add three VPC endpoints. Net effect: fewer servers, zero inbound ports, audit logs in CloudWatch.

### Mini scenario 2: stop people from leaving an instance open

Use a **Session Manager preference** idle timeout of 10 minutes, a `ssm:resourceTag` condition on IAM so engineers can only reach `Env=dev` instances, and a separate break-glass role for production with MFA required (`aws:MultiFactorAuthPresent` condition).

### Mini scenario 3: troubleshoot why an instance is not managed

```bash
aws ssm describe-instance-information \
  --filters Key=InstanceIds,Values=i-0123456789abcdef0 \
  --query 'InstanceInformationList[0].PingStatus'
# empty = not registered
aws ec2 describe-iam-instance-profile-associations \
  --filters Name=instance-id,Values=i-0123456789abcdef0
```

If empty: no role, no path to SSM, or the agent stopped. Use **Systems Manager** then **Fleet Manager** or the **Quick Setup** wizard, and the **AWSSupport-TroubleshootManagedInstance** Automation runbook (read-only checks).

### Integrations

| Service | How it connects |
|---|---|
| IAM / Identity Center | Who may start sessions; tag-based rules. |
| EC2 and EC2 Instance Connect | Alternative access options; EC2 Instance Connect Endpoint offers private SSH. |
| VPC endpoints | Private connectivity to SSM. |
| CloudWatch Logs / S3 / KMS | Session logging and encryption. |
| CloudTrail / EventBridge | Audit and alerting on `StartSession`. |
| Patch Manager, Run Command, Inventory, State Manager | Other SSM features use the same agent and role. |
| ECS / EKS | ECS Exec uses SSM under the hood to run a shell in a container. |
| Parameter Store | Config and secrets for your servers. |

### Pricing model

- **Session Manager has no additional charge** for sessions on EC2 instances. (On-premises/hybrid managed nodes use "advanced instances", which have a small per-hour charge; check the SSM pricing page.)
- You pay for: **interface VPC endpoints** (hourly per AZ + data), **CloudWatch Logs** ingestion and storage, **S3** log storage, **KMS** requests, and NAT gateway data if you use one.
- Some SSM features (Automation beyond a free allowance, Parameter Store advanced tier, OpsCenter) have their own pricing.

### Troubleshooting

| Symptom / message | Cause | Fix |
|---|---|---|
| Instance not listed / "Not connected" | No instance profile, wrong policy, or no network path | Attach role with `AmazonSSMManagedInstanceCore`; give a path (NAT, IGW, or three VPC endpoints) |
| `SessionManagerPlugin is not found` | Plugin not installed locally | Install the plugin and make sure it is on your PATH |
| `TargetNotConnected` | Agent offline or instance stopped | Check agent status; wait for registration (up to 5 minutes after launch) |
| `AccessDeniedException ... ssm:StartSession` | Your IAM policy missing or condition mismatch | Add allow; check tags and resource ARNs |
| Session opens then disconnects | Idle timeout or no outbound connectivity during session | Raise timeout; check endpoints |
| Works in console, fails in CLI | CLI region/profile mismatch | Set `--region` and `--profile` |
| Private instance, endpoints made, still offline | Endpoint security group does not allow 443, or Private DNS off | Fix SG; enable Private DNS; check the VPC has DNS support and hostnames on |
| Agent too old | Missing features | Update through Fleet Manager or Quick Setup |
| Wrong user or no sudo | Run As setting | Check Preferences |

## 🔴 Level 3 - Architect: designing with it

### Access design: a pattern for teams

```mermaid
flowchart LR
    P[Engineer via Identity Center] -->|assumes role with MFA| R[Role: ssm-dev-access]
    R -->|StartSession allowed if tag Env=dev| SSM[Session Manager]
    SSM --> I1[Dev instances]
    SSM -. denied .-> I2[Prod instances]
    I1 --> L[(CloudWatch Logs and S3 transcripts, KMS encrypted)]
    CT[CloudTrail StartSession events] --> EV[EventBridge alert for prod sessions]
```

Principles:

1. **People get access with Identity Center roles** (permission sets), not IAM users with long-lived keys.
2. **Tag-based authorisation:** `ssm:resourceTag/Env`, `ssm:resourceTag/Team`. Tag hygiene becomes a security control.
3. **Prod needs more:** MFA, a ticket-linked session tag, shorter timeouts, and EventBridge alerts to a chat channel.
4. **Everything is logged,** with logs delivered to a **separate log-archive account** the engineers cannot edit.
5. **Remove SSH altogether:** no key pairs on instances, security groups with no inbound admin rules, an SCP that denies `ec2:AuthorizeSecurityGroupIngress` for ports 22 and 3389 to `0.0.0.0/0`.

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Session Manager | No inbound ports, IAM auth, logging, works in private subnets | Needs agent, role and endpoints/NAT; plugin needed for CLI | Default for admin shell access |
| SSH with key pairs | Universal tooling | Key sprawl, open ports, weak audit | Legacy, unsupported OS |
| Bastion host | Familiar | Extra server, patching, port exposure | Rarely, if SSM is not possible |
| EC2 Instance Connect (public) | Short-lived keys pushed via IAM | Needs port 22 reachable | Quick access with IP restrictions |
| EC2 Instance Connect Endpoint | Private SSH without public IPs or agent | Needs SSH + endpoint; less rich logging | Instances where SSM agent is not possible |
| Client VPN / Site-to-site VPN | Network-level access for many ports | Heavier, network-wide access | Broad private access, hybrid ([031](../../03-networking-vpc/031-site-to-site-vpn/README.md)) |
| Teleport / third-party PAM | Recording, approvals | Cost, new tool | Strong compliance needs |

### HA and reliability

- Session Manager is a **Regional** service. If SSM is unavailable in a Region, you lose shell access but **not** your workloads. Plan a break-glass path: for a very critical system, keep a documented alternative (for example EC2 Instance Connect Endpoint, or serial console access through the EC2 Serial Console), tested and tightly controlled.
- Use **one endpoint network interface per AZ** (the endpoint is highly available across AZs when you select several subnets).
- The agent auto-reconnects. Include the agent in your golden AMI ([036](../036-amis-and-user-data/README.md)) and keep it updated with State Manager or Quick Setup.
- SSM has a published SLA; check the AWS Systems Manager SLA page for current terms.

### Security design details

- **Least privilege for users:** limit `ssm:StartSession` by tag, document name (`SSM-SessionManagerRunShell` vs port forwarding), and source (condition on `aws:SourceIp` or VPC endpoint). Deny port forwarding documents for people who need only a shell, or the reverse.
- **Custom session documents** can force a specific shell, run a command, or restrict to a fixed command (a "restricted" session for operators).
- **Least privilege for instances:** the instance role should hold only what the workload needs. `AmazonSSMManagedInstanceCore` is broad for SSM but does not give data access. Do not add admin policies to instance roles.
- **Endpoint policies:** attach VPC endpoint policies so only your principals use the SSM endpoints.
- **Encryption:** TLS in transit always; add KMS encryption to the session channel for end-to-end protection from AWS-side inspection requirements.
- **Command visibility:** the keystroke log can include passwords typed in the shell. Protect the log group, restrict readers, mask via custom shell profiles where possible, and avoid typing secrets.
- **IMDSv2** protects the role credentials the agent uses; keep it required.
- **Disable SSH, not just hide it:** the real win comes when there is no alternative door.

### Networking

- Required outbound: TCP 443 to the three SSM endpoints. Check whether VPC DNS hostnames and DNS support are enabled when using private DNS.
- Endpoint cost vs NAT gateway: with many private instances and little other internet traffic, three endpoints are cheaper than a NAT. With a NAT already in place you might skip endpoints (traffic then exits via NAT to the public SSM endpoints, which has data processing charges).
- Hybrid: on-premises servers can register using hybrid activations; connect over Direct Connect or VPN with VPC endpoints ([032](../../03-networking-vpc/032-direct-connect/README.md)).
- Multi-account: create endpoints in each VPC or use a central egress/inspection VPC with careful DNS design.

### Cost levers

| Lever | Detail |
|---|---|
| Replace bastions | Removes instance, EIP and public IPv4 costs |
| Share one set of endpoints per VPC | Do not duplicate per subnet beyond AZ need |
| Log retention | Set CloudWatch Logs retention (for example 90 days), archive to S3/Glacier |
| Avoid NAT-only for SSM | Endpoints can be cheaper at high volumes |
| Use DHMC | Cuts operational effort; no extra fee |
| Filter logging | Log prod sessions fully, dev sessions less verbosely |

### Quotas and limits

- Concurrent sessions per instance and per account: defaults exist (check Service Quotas / docs; for example a per-account Region limit for active sessions).
- Session idle timeout: default 20 minutes; maximum 60 minutes. Maximum session duration is configurable.
- Session data log: 1 MB limit for some streaming sizes; very high output may be throttled.
- Agent resource use: small, but heavy logging adds CPU use.
- Document and parameter limits apply (document size, parameters per document).
- Supported OS versions for the agent: check the list before standardising on an exotic distro.

### When NOT to use Session Manager

- You must run heavy interactive tools that need a full SSH feature set (X11 forwarding, some jump scenarios): use SSH over SSM or an alternative.
- The OS has no agent support (some appliances, old OSes): use EC2 Instance Connect Endpoint, serial console or a vendor method.
- Highly latency-sensitive interactive sessions (SSM adds relay latency).
- Network-wide access to many ports is required: a VPN may be simpler.
- Automation should use **Run Command**, **Automation** or CI/CD, not interactive shells. If you often need a shell in production, treat that as a signal to improve observability and deployment.

### Alternatives and other clouds

| AWS | GCP | Azure |
|---|---|---|
| Session Manager | IAP TCP forwarding / OS Login | Azure Bastion / Run Command |
| SSM Agent | Guest environment / OS Config agent | Azure VM Agent |
| EC2 Instance Connect | OS Login with 2FA | Entra ID login for VMs |
| Run Command | OS Config / gcloud compute ssh --command | Run Command / Automation |
| Port forwarding | IAP tunnel | Bastion native client tunnelling |
| Serial console | Interactive serial console | Serial console |

### Anti-patterns

- Opening port 22 "just for now".
- Leaving key pairs on instances while also using SSM (two doors).
- Giving every engineer `ssm:StartSession` on `*`.
- No logging, or logs in the same account that engineers can delete.
- Attaching `AdministratorAccess` to instance roles to "make SSM work".
- Skipping the VPC endpoints and then opening a NAT or public IP only for SSM without thinking about cost.
- Using shells to make production changes with no change control.
- Forgetting that stopped instances are unreachable (and not "Online").

## 🌍 Real-world example

**Company:** a fintech with 180 EC2 instances across 3 accounts (dev, staging, prod). Audit finding: 22 security groups allow SSH from `0.0.0.0/0`, 4 bastion hosts, 60 shared `.pem` files in a team drive.

**Change plan:**

```mermaid
flowchart TD
    A[Identity Center groups: Dev, SRE] --> B[Permission sets with ssm StartSession conditions]
    B --> C[Session Manager]
    C --> D[Private instances, no inbound rules]
    D --> E[Three VPC endpoints per VPC]
    C --> F[CloudWatch Logs in log-archive account, KMS, 1 year]
    G[SCP: deny open 22 and 3389] --> D
```

**Numbers and reasoning:**

- Agent rollout: the AMIs already had the agent; for 31 older instances, State Manager (Quick Setup) updated it in one run. DHMC covered instances without profiles.
- 3 accounts x 2 VPCs x 3 endpoints x 2 AZs = 36 endpoint-hours per hour. At roughly $0.01 per endpoint-hour per AZ, that is roughly $260 per month (check the current price), plus data. This replaced 4 bastions (about $60 a month) and the NAT data used for admin traffic, but the real value was removing all inbound admin ports and shared keys.
- Policies: Dev group can open sessions on `Env=dev` only; SRE can open on prod with MFA and a 30-minute duration; prod sessions trigger an EventBridge notification.
- Outcome: the 22 open security groups were closed and the SCP prevented regressions. The next audit showed 0 SSH exposures, 100% of sessions logged, and a typical access request went from "wait for key" to "already have access". Mean time to reach a broken prod instance dropped from about 15 minutes to 1 minute.

## 🧹 Clean up

```bash
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0
aws ec2 delete-security-group --group-id sg-0123456789abcdef0          # after the instance is gone
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids vpce-0123456789abcdef0 vpce-0fedcba9876543210   # if you created endpoints
aws iam remove-role-from-instance-profile --instance-profile-name my-ssm-role --role-name my-ssm-role
aws iam delete-instance-profile --instance-profile-name my-ssm-role
aws iam detach-role-policy --role-name my-ssm-role --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name my-ssm-role
```

Also delete test CloudWatch log groups and S3 transcripts, and turn off Session Manager preferences you changed. Interface endpoints are the one item here that costs money by the hour, so make sure they are gone.

## ⚠️ Common mistakes

- **Forgetting the instance role** (the most common reason an instance is "not managed").
- **Private subnet with no path** to SSM (no NAT, no endpoints).
- **Creating only one or two of the three endpoints** (`ssm`, `ssmmessages`, `ec2messages`).
- **Endpoint security group not allowing 443** from the instances.
- **Not installing the Session Manager plugin** locally.
- **Expecting SSM to work immediately** after launch (allow a few minutes).
- **No session logging.**
- **Granting `ssm:StartSession` on all instances** to everyone.
- **Typing secrets in sessions** that are recorded.
- **Keeping SSH open as well** "just in case".

## ✅ Check yourself

**Beginner**

1. Does Session Manager need port 22 open on the instance?
2. Name the managed policy usually attached to an instance role to make SSM work.
3. Which user do you land as on Linux by default?

**Architect**

4. Your instances are in private subnets with no NAT. What do you create so Session Manager works?
5. How would you let developers reach only dev instances and keep an audit of every command typed?

<details>
<summary>Answers</summary>

1. No. The agent makes outbound HTTPS connections, so no inbound port is required.
2. `AmazonSSMManagedInstanceCore` (or enable Default Host Management Configuration).
3. `ssm-user`.
4. Three interface VPC endpoints: `ssm`, `ssmmessages` and `ec2messages` (with Private DNS and a security group allowing 443 from the instances).
5. An IAM policy allowing `ssm:StartSession` with an `ssm:resourceTag/Env = dev` condition, plus Session Manager preferences that stream session logs to CloudWatch Logs or S3 (KMS encrypted), with CloudTrail for start/stop events.
</details>

## 🎤 Interview questions

<details>
<summary>1. How does Session Manager work without inbound ports?</summary>

The SSM Agent on the instance opens outbound HTTPS/WebSocket connections to the Systems Manager endpoints and keeps them open. When a user starts a session, IAM authorises it and the service relays the shell stream through the agent's connection.
</details>

<details>
<summary>2. What are the prerequisites for an instance to be managed?</summary>

A running SSM Agent, an IAM role (instance profile) with SSM permissions or DHMC, and network access to the SSM endpoints.
</details>

<details>
<summary>3. How do you audit what people did in sessions?</summary>

CloudTrail for who started and ended sessions, and Session Manager logging to CloudWatch Logs or S3 for the full text, optionally KMS-encrypted, delivered to a protected log account.
</details>

<details>
<summary>4. How do you reach a private RDS database from your laptop securely?</summary>

Use Session Manager port forwarding to a remote host (`AWS-StartPortForwardingSessionToRemoteHost`) through an instance that can reach the database, with the instance allowed in the DB security group. No bastion with open ports is needed.
</details>

<details>
<summary>5. Session Manager vs bastion host?</summary>

Session Manager has no inbound ports, no key management, IAM-based access, built-in logging, and no server to patch, but depends on the agent, role and connectivity to AWS. A bastion exposes a port and needs maintenance.
</details>

<details>
<summary>6. What is your break-glass plan if SSM has an outage or the agent is broken?</summary>

A documented, tested alternative such as EC2 Instance Connect Endpoint, the EC2 Serial Console, or rescuing the volume with a helper instance, restricted by IAM and alerting.
</details>

## 📚 Official docs

- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Setting up Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started.html)
- [Install the Session Manager plugin for the AWS CLI](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html)
- [Create VPC endpoints for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html)
- [Default Host Management Configuration](https://docs.aws.amazon.com/systems-manager/latest/userguide/fleet-manager-default-host-management-configuration.html)
- [AWS Systems Manager pricing](https://aws.amazon.com/systems-manager/pricing/)

## 🔗 Related topics

- Previous: [038-ebs-snapshots](../038-ebs-snapshots/README.md)
- Next: [040-launch-templates](../040-launch-templates/README.md)
- Related: [034-ec2](../034-ec2/README.md), [030-privatelink-and-vpc-endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md), [017-identity-center-sso](../../02-iam-and-identity/017-identity-center-sso/README.md), [014-roles-and-sts](../../02-iam-and-identity/014-roles-and-sts/README.md)
