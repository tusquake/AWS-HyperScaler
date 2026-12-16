# 006. Console, CLI and CloudShell

> The three ways to talk to AWS: click in the web Console, type commands with the AWS CLI, or use CloudShell, a free browser terminal that already has the CLI and your login ready.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~40 min | **Cost to practice:** Free (CloudShell and the CLI cost nothing; the lab only reads data)

## 🧠 In plain English (real-world analogy)

Think of a **bank**.

- You can walk into a **branch** and talk to a teller. It is friendly, visual and slow for big jobs. That is the **Console**.
- You can fill in a **standard paper form** and hand it over. It is exact, repeatable, and you can photocopy it 100 times. That is the **CLI** (command line interface).
- You can borrow a **desk inside the bank** that already has a pen, forms and a badge, so you do not bring your own. That is **CloudShell**.
- Behind all three is the **same back office**. Whatever way you ask, the same people do the work.

| Analogy | AWS term |
|---|---|
| The branch and teller | AWS Management Console |
| The paper form | AWS CLI command |
| The borrowed desk with a badge | AWS CloudShell |
| The back office | The AWS API (application programming interface) |
| Your customer ID card | Your credentials |

**Where the analogy breaks:** a bank teller can say "I am not sure, let me ask". The AWS API never guesses. Every click and every command becomes one exact API call, and it either works or returns an error.

## 🤔 Why does this exist?

- A beginner needs something **visual** to learn what exists. The Console does that.
- A team needs **repeatable** work. Clicking 40 times is slow and error-prone. A command can be saved, reviewed and rerun.
- Automation (scripts, pipelines, other programs) cannot click. It needs a text interface to the same features.
- Setting up a laptop with the CLI, the right version and secure login takes effort. CloudShell removes that setup.
- Everything must be auditable. Because all three go through one API, AWS can log every action in one place (CloudTrail).

## ⚡ In one minute

- **Everything in AWS is an API call.** The Console, CLI, SDKs (software development kits) and Infrastructure as Code tools all call the same API.
- The **Console** is best for learning, looking around and one-off tasks.
- The **AWS CLI** (use version 2) is best for scripts and fast, repeatable work.
- **CloudShell** is a browser terminal inside the Console. It is free, has the CLI pre-installed and uses the credentials of whoever is signed in.
- Do **not** use the root user for daily work. Sign in as an IAM Identity Center user or an IAM role.
- Always check **which Region** the Console top-right shows. Resources are mostly regional. In this repo the example Region is `us-east-1` (N. Virginia).
- Use `aws sts get-caller-identity` to answer "who am I right now?".

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Console | The website at console.aws.amazon.com where you click around |
| CLI | A program called `aws` that you run in a terminal |
| CloudShell | A free browser-based terminal with the CLI already installed |
| API | The rules a program follows to ask AWS to do something |
| SDK | A code library (Python, JavaScript, Java...) that calls the API for you |
| Region | A geographic area such as `us-east-1`. Most resources live in one Region |
| Profile | A named set of CLI settings (account, Region, login method) |
| Credentials | The proof of who you are (keys or a temporary token) |
| Access key | A long-lived ID plus secret used by the CLI. Avoid when you can |
| Session token | A short-lived password that comes with temporary credentials |
| Output format | How the CLI prints results: `json`, `table`, `text`, `yaml` |
| JMESPath | A small query language used by `--query` to pick fields out of JSON |
| Pagination | When a result is long, the CLI fetches it in pages |
| ARN | Amazon Resource Name. The unique ID of any AWS thing |

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood

Every AWS action is an **HTTPS request** to a service endpoint, for example `ec2.us-east-1.amazonaws.com`. The request says "do this action, with these inputs" and carries a **signature**. The signature is math done with your secret key (or temporary credentials) that proves the request came from you and was not changed on the way. This is called **Signature Version 4 (SigV4)**.

```mermaid
flowchart LR
    U["You"] --> C["Console (browser)"]
    U --> L["AWS CLI (terminal)"]
    U --> S["CloudShell (browser terminal)"]
    C --> A["AWS API (HTTPS + SigV4)"]
    L --> A
    S --> L
    A --> I["IAM checks: who are you, are you allowed?"]
    I --> R["Service does the work"]
    I --> T["CloudTrail records the call"]
```

What happens on **one request**:

1. You click or type. A tool builds an API request.
2. The tool signs it with your credentials.
3. AWS **authenticates** you (is this signature valid?).
4. AWS **authorizes** you (do your IAM policies allow this action on this resource?).
5. The service does the work and returns a result or an error.
6. CloudTrail logs who did what, when and from where.

Why this design? One API means one security check, one audit log and one set of permissions for every tool. That is why a permission error looks the same in the Console and the CLI.

### The Console

- Sign in at the account sign-in page. If you are a person, use **IAM Identity Center** or an IAM user/role. Never the root user for daily work (see [../005-setup-free-account-and-free-tier/README.md](../005-setup-free-account-and-free-tier/README.md)).
- **Region selector** (top right): choose where you create things. IAM, Route 53, CloudFront and a few others are **global** and ignore it.
- **Search bar** (top): type a service name or a feature. Faster than menus.
- **Account menu** (top right): shows the account ID and the role you are using. Check it before deleting anything.
- **Favorites and recently visited** help you jump back quickly.
- **Unified settings** let you set default Region, language and theme.

The Console is great for exploring. Its weakness: no record of "what I clicked", so it is hard to repeat or review.

### The AWS CLI

The CLI is one program, `aws`, with a pattern:

    aws <service> <operation> [options]

Example: `aws s3api list-buckets`. The service is `s3api`, the operation is `list-buckets`.

Use **AWS CLI version 2**. Version 1 still exists, but v2 is the current line and is what the docs show. Install steps depend on your OS; follow the "Install or update the AWS CLI" page in the official docs. Check it:

```bash
aws --version
# aws-cli/2.x.x Python/3.x Linux/x86_64 ...
```

Get help for any command, offline:

```bash
aws help
aws ec2 help
aws ec2 describe-instances help
```

### CloudShell

CloudShell opens a terminal in the browser from the **terminal icon** in the Console top bar (or the `>_` button).

- It is **free** to use. You pay only for other AWS resources you create from it.
- It runs in the Region you picked in the Console. Not every Region supports it, so check the docs if the icon is missing.
- It uses the **same identity** you signed in with. No keys to set up.
- You get roughly **1 GB of persistent storage** in your home directory per Region. Files elsewhere vanish when the session ends.
- Idle sessions end after some time (about 20 to 30 minutes of inactivity), and the environment is deleted after a long period of non-use. Check the CloudShell docs for the current numbers.
- It comes with the AWS CLI, Python, Node.js, git, and other common tools.

### First hands-on: who am I, and what Regions exist?

**Cost:** Free. Region used: `us-east-1`. These commands only read information.

**Console steps:**

1. Sign in to the Console and choose **N. Virginia (us-east-1)** in the Region selector.
2. Click the **CloudShell** icon in the top bar. Wait about a minute for "Welcome to AWS CloudShell".

**Command steps (inside CloudShell):**

```bash
# 1. Which identity are the commands using?
aws sts get-caller-identity

# 2. What Region is this shell using?
echo $AWS_REGION

# 3. List Regions your account can use, as a table
aws ec2 describe-regions --query "Regions[].RegionName" --output table
```

✅ **You should see** (names are examples):

```text
{
    "UserId": "AROAEXAMPLEID:my-session",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/MyAdminRole/my-session"
}
us-east-1
-----------------------
|   DescribeRegions   |
+---------------------+
|  us-east-1          |
|  us-east-2          |
|  eu-west-1          |
...
```

**What just happened?**

- `sts get-caller-identity` asked the Security Token Service "who is this?". It needs **no permissions**, so it always works and is the first thing to run when debugging.
- Because you used SSO or a role, the `Arn` says `assumed-role`. That means temporary credentials. This is the healthy, safe case.
- `--query` filtered the long JSON down to the one field you wanted. `--output table` made it readable.

## 🟡 Level 2 - Practitioner: using it for real

### How the CLI finds credentials and Region

The CLI (and every SDK) looks for settings in a fixed order, **first match wins**:

| Order | Source | Example |
|---|---|---|
| 1 | Command-line options | `--region eu-west-1`, `--profile dev` |
| 2 | Environment variables | `AWS_ACCESS_KEY_ID`, `AWS_PROFILE`, `AWS_REGION` |
| 3 | Assume-role and web identity settings | role in the config file |
| 4 | Files in `~/.aws/` | `credentials` and `config` |
| 5 | Container credentials | ECS task role |
| 6 | Instance profile | EC2 instance role |

Why this matters: a stray `AWS_ACCESS_KEY_ID` in your shell **overrides** your profile. Many "wrong account" accidents come from this. Run `env | grep AWS_` when things look odd.

The two files:

```ini
# ~/.aws/config
[default]
region = us-east-1
output = json

[profile dev]
sso_session = my-sso
sso_account_id = 123456789012
sso_role_name = DeveloperAccess
region = us-east-1

[sso-session my-sso]
sso_start_url = https://my-company.awsapps.com/start
sso_region = us-east-1
sso_registration_scopes = sso:account:access
```

### Sign in the safe way: SSO profiles

For people, use IAM Identity Center (see [../../02-iam-and-identity/017-identity-center-sso/README.md](../../02-iam-and-identity/017-identity-center-sso/README.md)). The CLI then gets **short-lived credentials** and no long-lived key sits on your laptop.

```bash
aws configure sso          # guided setup, creates a profile
aws sso login --profile dev
aws sts get-caller-identity --profile dev
aws sso logout
```

Recent CLI v2 versions also offer a console-credentials login (`aws login`) for people who sign in with the root, IAM user or federated Console identity. It is newer, so check the "Login for AWS local development" page in the CLI docs to see if your version supports it.

If you must use long-lived keys (for example a legacy tool), run `aws configure`, but read [../../02-iam-and-identity/018-access-keys-and-best-practices/README.md](../../02-iam-and-identity/018-access-keys-and-best-practices/README.md) first.

### Mini scenario 1: find things fast with `--query` and `--output`

You want only the running servers' IDs and names.

```bash
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].[InstanceId, Tags[?Key=='Name']|[0].Value]" \
  --output table
```

Key ideas:

| Flag | What it does |
|---|---|
| `--filters` | **Server-side** filter. AWS trims the data before sending. Fast. |
| `--query` | **Client-side** filter (JMESPath). Runs on your machine after download. |
| `--output` | `json` (default), `table` (human), `text` (scripts), `yaml` |
| `--no-paginate` | Return only the first page |
| `--max-items`, `--page-size` | Control result size |
| `--dry-run` | On many EC2 commands: test permissions without doing it |
| `--debug` | Print the raw HTTP details. Helpful for strange errors |

Prefer `--filters` when it exists, because it moves less data. Use `--query` to shape what is printed.

### Mini scenario 2: switch accounts safely with profiles

You have a `dev` and a `prod` account. Never rely on memory; name the profile every time.

```bash
aws s3 ls --profile dev
aws s3 ls --profile prod
export AWS_PROFILE=dev        # sets the default for this terminal only
aws sts get-caller-identity   # confirm before any change
```

A good habit is to show the profile in your shell prompt, and to put `sts get-caller-identity` at the top of any script that changes things.

### Mini scenario 3: use CloudShell as a safe jump point

A teammate has no laptop setup. They open CloudShell, and:

```bash
aws s3 ls
aws logs tail /aws/lambda/my-function --follow
```

No keys stored, no install, and the access is exactly what their role allows. When they close the tab, nothing sensitive is left on a laptop.

Handy CloudShell features: upload and download files from the **Actions** menu, multiple tabs, a split-pane layout, and a settings option for font and theme. You can also install extra tools into your home directory, and they persist.

### Console, CLI, SDK, IaC: which one when?

| Tool | Best for | Weak at |
|---|---|---|
| Console | Learning, exploring, quick fixes, reading dashboards | Repeating, reviewing, scaling |
| CLI | Scripts, one-liners, debugging, CI steps | Complex logic, long-term state tracking |
| SDK | Real applications calling AWS | Quick one-offs |
| IaC (CloudFormation, CDK, Terraform) | Whole environments, reviewable, repeatable | Tiny experiments |

See [../../08-infrastructure-as-code/079-cloudformation/README.md](../../08-infrastructure-as-code/079-cloudformation/README.md) for IaC.

### Related helper tools

- **AWS CLI auto-prompt**: `aws --cli-auto-prompt` suggests commands as you type.
- **`aws configure list`**: shows where each setting is coming from. Best first step in debugging credentials.
- **`aws sts decode-authorization-message`**: decodes the long coded text inside some "not authorized" errors.
- **AWS Tools for PowerShell**: same API for Windows users.
- **AWS Console Mobile Application**: read dashboards and alarms on a phone.

### Monitoring and auditing your own actions

- **CloudTrail Event history** (Console) shows management actions in the last 90 days at no cost. Every Console click and CLI call appears here, with the user agent (`console.amazonaws.com` vs `aws-cli/2.x`).
- To keep logs longer, create a **trail** that writes to S3.

### Troubleshooting

| Symptom / message | Likely cause | Fix |
|---|---|---|
| `Unable to locate credentials. You can configure credentials by running "aws configure".` | No profile or environment variables set | Run `aws configure sso` or set `AWS_PROFILE` |
| `An error occurred (ExpiredToken) when calling the ... operation: The security token included in the request is expired` | Temporary credentials timed out | `aws sso login --profile dev` again |
| `An error occurred (AccessDenied) when calling the ListBuckets operation: User: arn:aws:sts::123456789012:assumed-role/ReadOnly/me is not authorized to perform: s3:ListAllMyBuckets` | The identity lacks permission | Read which action is missing; ask for a policy change (see [../../02-iam-and-identity/015-policies-and-json/README.md](../../02-iam-and-identity/015-policies-and-json/README.md)) |
| `Could not connect to the endpoint URL: "https://ec2.xx-fake-1.amazonaws.com/"` | Wrong Region name | Check `aws configure list` and Region spelling |
| Command works but returns nothing | Wrong Region or account | Compare with the Console Region and run `get-caller-identity` |
| `The config profile (dev) could not be found` | Profile name typo | `aws configure list-profiles` |
| CloudShell icon missing | Region not supported, or policy blocks it | Switch Region, or ask admin about `AWSCloudShellFullAccess` |
| `Invalid choice` | Typo or old CLI | `aws <service> help`, update the CLI |

## 🔴 Level 3 - Architect: designing with it

### Design: how a company should expose these tools

| Pattern | What it is | Pros | Cons | Choose when |
|---|---|---|---|---|
| Console only | Everyone clicks | No setup, easy to learn | No audit trail of intent, drift, human error | Sandboxes and training only |
| SSO + CLI profiles | Identity Center, short-lived keys | No long-lived keys, central off-boarding | Initial setup, need to re-login | Default for all human engineers |
| CloudShell for ad hoc work | Browser terminal, no laptop keys | Zero install, nothing stored locally | Limited resources, time-outs, 1 GB storage | Break-glass, support staff, workshops |
| CI/CD role (OIDC) | Pipeline assumes a role with no stored key | No secrets to leak, scoped per repo | Needs trust policy design | All automation |
| Long-lived IAM user keys | Static key pair | Works with old tools | Leak risk, hard to rotate | Last resort only |

### Principles

- **Humans use SSO. Machines use roles.** Static access keys are the highest-risk item in most breaches.
- **Make Console and CLI equal in power but not in risk.** Use IAM conditions such as `aws:MultiFactorAuthPresent` for sensitive actions.
- **Prefer pipelines for changes in production.** People read in the Console and the CLI; the pipeline writes.
- **Standardize the CLI environment.** Pin a CLI version in CI images; commands and output evolve.

### Security and IAM

- Restrict who can use CloudShell with IAM. The AWS managed policy `AWSCloudShellFullAccess` grants it. Remove it from roles that should not have a shell.
- CloudShell inherits the user's permissions. It does **not** give extra power. But it can reach the internet, so data can be copied out. If this is a concern, use IAM and, for a private network setting, CloudShell VPC environments (check docs for availability).
- Use `aws:SourceIp` or `aws:ViaAWSService` conditions carefully. Console calls to other services come from AWS, not your IP.
- Turn on **CloudTrail** in all Regions, to an S3 bucket in a separate logging account.
- Rotate or remove keys; see [../../02-iam-and-identity/018-access-keys-and-best-practices/README.md](../../02-iam-and-identity/018-access-keys-and-best-practices/README.md).
- Do not paste secrets in shell history. Use Secrets Manager or Parameter Store and fetch at runtime.

### HA, DR and limits

- The Console and CLI are **control plane** tools. In a big regional event, the control plane for that Region can be slower or fail while running workloads continue. **Design so you do not need the Console to stay up.** (Static stability.)
- Sign-in has regional sign-in endpoints. Know your fall-back path (for example, a break-glass IAM role) before you need it.
- API calls are **throttled**. Scripts that loop fast can hit `ThrottlingException` or `RequestLimitExceeded`. The CLI and SDKs retry with backoff. Configure `AWS_RETRY_MODE=standard` or `adaptive` and `AWS_MAX_ATTEMPTS`.
- Console sessions time out (the default sign-in session is limited; Identity Center lets admins change it). Do not run long tasks that depend on an open tab.
- CloudShell has per-Region storage and session limits. It is not a place to run long jobs; use EC2, CodeBuild or ECS for those.

### Cost levers

- The Console, CLI and CloudShell are free. Cost comes only from what you create and from **API request charges** on some services (for example S3 requests, Cost Explorer API calls).
- A common surprise: a script that lists a huge S3 bucket makes millions of requests. Use `--max-items`, prefixes and S3 Inventory.

### When NOT to use each

- Do not **click** production changes that need repeating. Use IaC.
- Do not use the **CLI** for complex branching logic. Use an SDK or Step Functions.
- Do not use **CloudShell** for long-running jobs or heavy builds.

### Alternatives and equivalents

| Idea | AWS | Google Cloud | Azure |
|---|---|---|---|
| Web UI | Management Console | Cloud Console | Azure portal |
| CLI | `aws` (CLI v2) | `gcloud` | `az` |
| Browser terminal | CloudShell | Cloud Shell | Azure Cloud Shell |
| Short-lived human login | IAM Identity Center | Cloud Identity + `gcloud auth login` | Microsoft Entra ID + `az login` |
| Query result filter | `--query` (JMESPath) | `--format` / `--filter` | `--query` (JMESPath) |

### Anti-patterns

- Putting `aws configure` keys in CloudShell. It already has your identity.
- Root user access keys. Never create them.
- Copying a prod terminal command from chat without checking the profile.
- Hard-coding Regions in scripts instead of passing `--region` or reading `AWS_REGION`.
- Parsing human `table` output in scripts. Use `json` or `text`.
- Sharing one IAM user between people. You lose the audit trail.

## 🌍 Real-world example

A 12-person startup has two accounts: `dev` and `prod`.

**Before:** Engineers had IAM users with access keys on laptops. One key was committed to a public repo by mistake. Within hours a stranger started crypto-mining on large instances. The bill was over $4,000 for one weekend.

**After:**

- Everyone signs in through Identity Center. CLI profiles use `aws sso login`. Credentials last a few hours.
- The on-call engineer uses **CloudShell** from a phone browser at night, with a read-only role.
- GitHub Actions deploys through an OIDC role. No static keys exist.
- A budget alert and CloudTrail alarm watch for strange activity.

```mermaid
flowchart LR
    P["Engineer"] --> IC["Identity Center login"]
    IC --> RO["ReadOnly role (prod)"]
    IC --> DV["Developer role (dev)"]
    P --> CS["CloudShell"]
    GH["GitHub Actions"] --> OIDC["OIDC role (deploy)"]
    RO --> API["AWS API"]
    DV --> API
    CS --> API
    OIDC --> API
    API --> CT["CloudTrail log in S3"]
```

**Reasoning:** short-lived credentials make a leak useless after hours; different roles per account limit blast radius; one API means one audit trail.

## 🧹 Clean up

Nothing billable was created. Optional tidy-up:

```bash
# Remove cached SSO tokens
aws sso logout

# Remove a profile you no longer need: edit ~/.aws/config and delete its [profile ...] block
```

In CloudShell, you can delete all its data from **Actions > Delete AWS CloudShell home directory** if you want a fresh start.

## ⚠️ Common mistakes

- Working in the wrong **Region** and thinking resources "disappeared".
- Working in the wrong **account**. Always check the account ID in the top-right menu or with `get-caller-identity`.
- Leaving old `AWS_ACCESS_KEY_ID` environment variables set, which override profiles.
- Using the root user for daily tasks.
- Running AWS CLI v1 commands from old blog posts and getting different output.
- Treating the Console as the source of truth for a team. Without IaC, nobody knows how it was built.
- Putting access keys in code, Docker images or chat.
- Expecting CloudShell files to live forever outside the home directory.

## ✅ Check yourself

**Beginner**

1. What command tells you which identity the CLI is using?
2. Why is CloudShell easier than installing the CLI on a laptop?
3. Where is the Region shown in the Console, and why does it matter?

**Architect**

4. Your team wants zero long-lived keys. Which login and automation methods do you choose?
5. A script fails only in the evening with `ThrottlingException`. What are two fixes?

<details>
<summary>Answers</summary>

1. `aws sts get-caller-identity`. It needs no permissions.
2. It is pre-installed, uses your Console login, needs no keys, and is free.
3. The top-right Region selector. Most resources are regional, so the wrong Region shows an empty list.
4. People use IAM Identity Center with `aws sso login`. Pipelines use OIDC-assumed roles. Servers use instance, task or function roles.
5. Use retry mode `standard` or `adaptive` so the SDK backs off, and reduce or spread request volume (smaller batches, caching, event-driven design). A quota increase is a third option for some APIs.
</details>

## 🎤 Interview questions

1. **What is the relationship between the Console, the CLI and the SDKs?**
   <details><summary>Answer</summary>All three are clients of the same AWS API. They sign requests the same way, are checked by IAM the same way and appear in CloudTrail.</details>

2. **How does the CLI decide which credentials to use?**
   <details><summary>Answer</summary>In order: command-line options, environment variables, assume-role and web-identity config, shared credentials and config files, container credentials, then the instance profile. The first source that provides a value wins.</details>

3. **When would you choose CloudShell?**
   <details><summary>Answer</summary>Quick ad hoc commands, workshops, support or break-glass access, or a locked-down laptop. Not for long jobs or heavy builds.</details>

4. **Why avoid access keys for people?**
   <details><summary>Answer</summary>They are long-lived, easy to leak and hard to track. SSO gives short-lived credentials, central control and easy off-boarding.</details>

5. **What is the difference between `--filters` and `--query`?**
   <details><summary>Answer</summary>`--filters` is applied by the service before data is returned. `--query` is applied by the CLI after the data is downloaded.</details>

## 📚 Official docs

- [What is the AWS CLI?](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
- [Configuration and credential file settings](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)
- [Using IAM Identity Center with the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)
- [What is AWS CloudShell?](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html)
- [AWS Management Console documentation](https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/getting-started.html)
- [Signature Version 4 signing](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html)

## 🔗 Related topics

- Previous: [005. Set up a free account and Free Tier](../005-setup-free-account-and-free-tier/README.md)
- Next: [007. Accounts and Organizations](../007-accounts-and-organizations/README.md)
- Related: [IAM fundamentals](../../02-iam-and-identity/012-iam-fundamentals/README.md)
- Related: [Identity Center (SSO)](../../02-iam-and-identity/017-identity-center-sso/README.md)
- Related: [Access keys and best practices](../../02-iam-and-identity/018-access-keys-and-best-practices/README.md)
- Related: [CloudFormation](../../08-infrastructure-as-code/079-cloudformation/README.md)
