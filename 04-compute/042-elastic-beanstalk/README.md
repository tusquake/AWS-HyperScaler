# 042. AWS Elastic Beanstalk

> Elastic Beanstalk is AWS's "upload your code and we build the servers around it" service. It creates EC2 servers, a load balancer and auto scaling for you, and you keep full access to them.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Beanstalk itself is free. You pay for the EC2 instance (and load balancer, if any) it creates. A single small instance kept for 1-2 hours costs a few cents to well under $1 (delete it at the end; check the pricing page)

---

## 🧠 In plain English (real-world analogy)

Think of **moving into a furnished apartment run by a property manager**.

You bring your belongings (your code). The manager has already arranged the walls, plumbing, electricity, and a cleaner who comes by. If you need a second bedroom (more servers), the manager adds one. If the heater breaks, the manager replaces it.

But it is still *your* apartment. You hold a key. You can walk in, move furniture, and even knock down a wall (log in to the EC2 server and change things). That is the big difference from a hotel (a fully hidden platform like AWS Lambda), where you can never see behind the front desk.

| Apartment analogy | Elastic Beanstalk term |
|---|---|
| The building company's "furnished apartment" service | **Elastic Beanstalk** |
| Your furniture and belongings | Your **application code** (a zip file or a container) |
| A labelled box of belongings, version 1, version 2 | An **application version** |
| The apartment type (Python flat, Java flat, Docker flat) | The **platform** |
| One particular apartment where someone lives | An **environment** |
| Plumbing, electricity, lift that the manager installs | EC2, load balancer, Auto Scaling group, security groups |
| The property manager's rulebook | **Configuration** (option settings, `.ebextensions`) |
| Moving your stuff to the new apartment next door and swapping the door number | **Blue/green deployment** (CNAME swap) |

> 💡 **Where the analogy breaks:** a property manager never deletes your apartment by accident. Beanstalk will happily delete and recreate servers when it updates them. Anything you changed by hand on a server (SSH edits) is lost. Treat the servers as disposable.

---

## 🤔 Why does this exist?

- **Beginners get stuck on plumbing.** To run a simple web app on plain AWS you must create a VPC subnet choice, security groups, EC2, a load balancer, an Auto Scaling group, health checks, log shipping, and alarms. That is a lot before you serve one page.
- **Developers want to push code, not build infrastructure.** Beanstalk turns "here is my zip" into a running, load-balanced, scalable app.
- **It does not lock you in.** Everything Beanstalk creates is ordinary AWS resources you can see in the console. If you outgrow it, you can read what it built.
- **Operations come built in:** rolling deployments, health dashboards, log retrieval, managed platform updates.
- **It predates containers and serverless.** Many existing apps (Java, .NET, PHP, Python, Node.js, Ruby, Go) run on it, so it remains important to understand, especially for lift-and-shift moves.

---

## ⚡ In one minute

- **Beanstalk = managed orchestration for web apps and workers** on EC2. The service has no extra charge. You pay for the resources it makes.
- You create an **application**, upload an **application version** (a source bundle), and run it in an **environment**.
- Two **environment tiers**: **web server** (serves HTTP traffic) and **worker** (reads jobs from an SQS queue).
- Environments are **single instance** (cheap, for dev) or **load balanced** (an Auto Scaling group behind a load balancer, for production).
- Deployment policies: **all at once, rolling, rolling with additional batch, immutable, traffic splitting**, plus **blue/green** by swapping URLs.
- Linux platforms are now built on **Amazon Linux 2023**. Older Amazon Linux AMI and Amazon Linux 2 platform branches have been retired, so check the platform list before choosing one.
- Use the **EB CLI** (`eb init`, `eb create`, `eb deploy`) for a smooth workflow, or the console.
- For new designs, compare it with **ECS on Fargate**, **App Runner** (check its availability for new customers), and **Lambda**. Beanstalk is best for teams who want classic servers without building them by hand.

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **Application** | A folder-like container that groups your versions and environments (for example `my-shop`) |
| **Application version** | One labelled upload of your code, stored in an S3 bucket Beanstalk manages |
| **Source bundle** | The zip (or WAR/JAR) file you upload |
| **Environment** | A running copy of your app with its AWS resources (EC2, load balancer, and so on) |
| **Environment tier** | Web server tier or worker tier |
| **Platform** | The runtime stack, for example "Python 3.x running on 64bit Amazon Linux 2023" |
| **Platform branch** | One runtime flavour, such as a specific language version. Branches reach end of support and get retired |
| **Platform version** | A specific release of a branch with its patches |
| **Managed platform updates** | Beanstalk patches the OS and runtime in a maintenance window |
| **Instance profile** | The IAM role attached to your EC2 servers so your code can call AWS |
| **Service role** | The IAM role Beanstalk itself uses to manage your resources |
| **`.ebextensions`** | A folder of YAML/JSON config files in your bundle that customise the environment |
| **`.platform`** | A folder for hooks and nginx config on Amazon Linux 2 and later platforms |
| **Procfile** | A file that tells Beanstalk how to start your app process |
| **Enhanced health** | Detailed per-instance health reporting with a colour (Ok, Warning, Degraded, Severe) |
| **CNAME swap** | Switching the public URLs of two environments (used for blue/green) |
| **EB CLI** | A separate command line tool (`eb`) made for Beanstalk |

---

## 🟢 Level 1 - Beginner: the basics

### How it works under the hood (the mental model)

Beanstalk is not a server. It is a **robot that builds and updates a CloudFormation stack** for you.

When you "create an environment", this happens:

1. You pick a **platform** and give it a code bundle.
2. Beanstalk stores your bundle in an **S3 bucket** (named something like `elasticbeanstalk-us-east-1-123456789012`).
3. Beanstalk generates a **CloudFormation** template and creates a stack. (CloudFormation is AWS's tool that creates resources from a text description.)
4. The stack makes: a **security group**, an **Auto Scaling group** with a **launch template**, **EC2 instance(s)**, and, for load balanced environments, an **Application Load Balancer** (ALB) plus **CloudWatch alarms** that drive scaling.
5. Each EC2 instance boots from an **AMI** (machine image) that already contains the OS and your language runtime. A **Beanstalk host agent** on the box downloads your bundle from S3, unpacks it to `/var/app/current`, and starts it.
6. A **reverse proxy** (nginx by default on most Linux platforms) listens on port 80 and forwards requests to your app process.
7. A health agent on each instance reports metrics to Beanstalk, which paints the dashboard colours.

```mermaid
flowchart LR
    Dev["You: zip or eb deploy"] --> S3["S3: application versions"]
    S3 --> BS["Elastic Beanstalk<br/>(creates a CloudFormation stack)"]
    BS --> ALB["Application Load Balancer"]
    ALB --> ASG["Auto Scaling group"]
    ASG --> I1["EC2 instance<br/>nginx + your app"]
    ASG --> I2["EC2 instance<br/>nginx + your app"]
    I1 --> DB["(Optional) RDS database"]
    I2 --> DB
    Users["Users"] --> ALB
```

Why is it designed this way? Because AWS wanted a path that **starts simple but stays standard**. Everything under the hood is a normal service you already learn about in other topics (EC2, Auto Scaling groups, load balancers). Beanstalk only automates the wiring.

> 💡 Newer news: the Beanstalk documentation now distinguishes **Beanstalk Standard** (the classic EC2-based model described here) from **Beanstalk Cluster** (an EKS-based option that runs container images). This module teaches Standard, which is what most existing apps use. Check the current docs if you want the Cluster option.

### Single instance vs load balanced

| | Single instance | Load balanced |
|---|---|---|
| What is created | 1 EC2 (with an Elastic IP) inside an Auto Scaling group of 1 | ALB + Auto Scaling group (min 2 for HA) |
| Cost | Lowest | EC2 cost per instance + ALB hourly and usage |
| Resilient to a server failure | Replaced automatically, with downtime | Yes, traffic moves to healthy instances |
| Zero downtime deploys | Only all-at-once or immutable | All policies |
| Use for | Learning, dev, test | Production |

### Platforms

You pick a platform, which decides the runtime your code runs on. Linux examples include Docker, Go, Java SE, Tomcat, .NET Core on Linux, Node.js, PHP, Python and Ruby; Windows with IIS is also offered. The set of language versions changes every few months as old ones are retired.

To see what is available right now (do not guess):

```bash
# Region used in all examples: us-east-1
aws elasticbeanstalk list-available-solution-stacks --region us-east-1
# or, with the EB CLI installed:
eb platform list
```

Pick a branch that says **Amazon Linux 2023**. Amazon Linux AMI and Amazon Linux 2 branches have been retired (AWS says retired branches get no more maintenance updates and recommends migrating).

### First hands-on: deploy a tiny web app

**Cost:** a single `t3.micro`-class instance for an hour or two. Cents, as long as you delete it. If your account is on the newer credit-based free plan, check which services it allows; Beanstalk creates EC2 resources so keep to a small instance type your plan covers.

**Prerequisites:** an AWS account, an IAM identity with permission to use Beanstalk (an admin sandbox user is easiest), and the Region set to **us-east-1**.

**Console steps**

1. Open the console and search for **Elastic Beanstalk**. Choose **Create application**.
2. Environment tier: **Web server environment**.
3. Application name: `hello-eb`. Environment name is filled for you.
4. Platform: choose **Node.js** (or **Python**), a branch on Amazon Linux 2023, platform version recommended.
5. Application code: choose **Sample application**.
6. Presets: **Single instance (free tier eligible)** (the wording may vary; pick the single-instance choice).
7. Service access: choose **Create and use new service role**. For the EC2 instance profile, create one with the managed policies Beanstalk lists (the wizard guides you). Do not skip this: without an instance profile the instances cannot pull your bundle.
8. Choose a VPC and subnet (the default VPC is fine for learning; tick **Public IP address**).
9. Submit and wait 5-10 minutes.

✅ **You should see** the environment health turn **Ok (green)** and a URL such as `hello-eb.us-east-1.elasticbeanstalk.com`. Open it: you will see the sample page.

**Same thing with the EB CLI**

Install the EB CLI separately (`pip install awsebcli`, or the official installer; see the docs link). Then, in an empty folder with a tiny app:

```bash
mkdir hello-eb && cd hello-eb
# create a minimal app: application.py (Python) or server.js (Node.js). Example for Python/Flask:
cat > application.py <<'EOF'
from flask import Flask
application = Flask(__name__)

@application.route("/")
def hello():
    return "Hello from Elastic Beanstalk!"
EOF
printf "flask\n" > requirements.txt

eb init hello-eb --platform python --region us-east-1   # pick a current Python branch if asked
eb create hello-env --single                              # single instance environment
eb status                                                 # health and URL
eb open                                                   # opens the URL in your browser
```

If `eb init` rejects the platform name, run `eb platform list` or `eb init` with no arguments and pick from the menu. Platform names change over time.

✅ **You should see** `Health: Green` and the text "Hello from Elastic Beanstalk!" in the browser.

**What just happened?**

- `eb init` created a hidden `.elasticbeanstalk/config.yml` in your folder to remember the application, platform and Region.
- `eb create` zipped your folder, uploaded it to S3 as application version `app-...`, and told Beanstalk to build the environment.
- Beanstalk created the stack, the instance booted, the agent unpacked your code, and nginx forwarded port 80 to your app (the Python platform looks for an object called `application` in `application.py` by default).
- Health turned green when the instance passed its basic checks.

### Deploying a change

Edit `application.py` (change the text), then:

```bash
eb deploy
```

The EB CLI zips the **current committed state if you use git** (it uses `git archive` of the last commit) or the folder if you do not use git. A common beginner surprise: **uncommitted changes in a git repository are not deployed**. Commit first, or use `eb deploy --staged`.

---

## 🟡 Level 2 - Practitioner: using it for real

### Anatomy of a source bundle

```text
my-app/
  application.py           # your code
  requirements.txt         # dependencies (Python); package.json for Node.js
  Procfile                 # how to start the process (some platforms)
  .ebextensions/
    01-env.config          # option settings and resources
  .platform/
    nginx/conf.d/proxy.conf   # extra nginx config
    hooks/postdeploy/10-migrate.sh   # scripts at lifecycle points
```

Key rules:

- The zip must have your code at the **top level**, not inside an extra folder. A frequent failure is zipping the parent folder.
- Maximum source bundle size is 500 MB.
- On Amazon Linux 2 and 2023 platforms, use `.platform/hooks` (`prebuild`, `predeploy`, `postdeploy`) for scripts. Old `.ebextensions` `commands:` still work but are best kept for resources and option settings.

### Configuration: option settings

An **option setting** is a key in a namespace. You can set them in the console, with `eb config`, or in `.ebextensions` like this:

```yaml
# .ebextensions/01-env.config
option_settings:
  aws:elasticbeanstalk:application:environment:
    APP_ENV: production
    LOG_LEVEL: info
  aws:autoscaling:asg:
    MinSize: 2
    MaxSize: 6
  aws:elasticbeanstalk:environment:
    LoadBalancerType: application
  aws:elasticbeanstalk:healthreporting:system:
    SystemType: enhanced
```

Environment properties (`aws:elasticbeanstalk:application:environment`) become **environment variables** inside your process. Use them for non-secret config. Put real secrets in **AWS Secrets Manager** or **SSM Parameter Store** and read them at runtime using the instance profile, instead of typing them into option settings (anyone with read access to the environment config can see them).

### Environment tiers: web vs worker

| | Web server tier | Worker tier |
|---|---|---|
| Receives | HTTP requests through a load balancer | Messages from an **SQS** queue |
| Typical use | Websites, APIs | Background jobs, emails, report generation |
| How work arrives | User request | A daemon on each instance reads the queue and POSTs each message to a local URL of your app |
| Scaling | Based on network or CPU | Often on queue depth or CPU |

The worker tier uses a dead-letter queue for messages that keep failing. This pairs with the SQS topic in the serverless section.

### Deployment policies: how new code goes live

| Policy | What it does | Downtime | Speed | Rollback |
|---|---|---|---|---|
| **All at once** | Updates every instance together | Yes, brief | Fastest | Redeploy old version |
| **Rolling** | Updates a batch at a time; the batch is out of service while updating | No, but capacity is reduced | Medium | Redeploy |
| **Rolling with additional batch** | Starts an extra batch first so full capacity is kept | No | Slower | Redeploy |
| **Immutable** | Launches a brand-new Auto Scaling group with new instances, then swaps in | No | Slowest of the in-place options | Terminate the new instances |
| **Traffic splitting** | Immutable plus sending a percentage of traffic to the new version for an evaluation period (canary) | No | Slow | Reroute and terminate new |
| **Blue/green (separate environments)** | Deploy to a second environment, then **swap CNAMEs** | No | Slow | Swap back |

Notes from the docs worth remembering:

- Single-instance environments only support **all at once** and **immutable**.
- Immutable and traffic-splitting replace all instances, which **resets EC2 burst credits** on burstable instance types (T-series). On a small T instance that can matter.
- Blue/green needs a DNS change (the CNAME), so clients that cache DNS may take time to switch.

Set the policy in `.ebextensions`:

```yaml
option_settings:
  aws:elasticbeanstalk:command:
    DeploymentPolicy: Immutable
    HealthCheckSuccessThreshold: Ok
    Timeout: "600"
```

### Mini scenario 1: a Node.js API with an RDS database (the right way)

**Problem:** the first tutorials tick "Create an RDS database in the environment". That ties the database life to the environment. When you terminate the environment, the database goes too.

**Better approach:**

1. Create the **RDS** instance separately (see the RDS topic).
2. Put it in private subnets; allow inbound on the DB port from the **environment's security group**.
3. Pass the host name as an environment property; fetch the password from Secrets Manager at start.

```bash
eb setenv DB_HOST=my-db.abc123xyz.us-east-1.rds.amazonaws.com DB_NAME=shop
eb printenv
```

`eb setenv` updates the environment configuration, which triggers an environment update. Use it sparingly in production.

### Mini scenario 2: custom nginx setting and a startup hook

Increase the upload size limit and run a database migration after each deploy:

```text
# .platform/nginx/conf.d/uploads.conf
client_max_body_size 50M;
```

```bash
#!/bin/bash
# .platform/hooks/postdeploy/10-migrate.sh   (must be executable: chmod +x)
cd /var/app/current
python manage.py migrate --noinput
```

Be careful: with **more than one instance**, every instance runs the hook. Make migrations safe to run twice, or use `leader_only` style options in `.ebextensions` for one-time tasks.

### Mini scenario 3: HTTPS and a custom domain

1. Request a certificate in **AWS Certificate Manager (ACM)** in the same Region.
2. In the environment, add an **HTTPS listener** on port 443 to the ALB with that certificate (console: **Configuration, Load balancer, Add listener**).
3. Create a **Route 53 alias record** pointing your domain to the environment URL.
4. Optionally redirect HTTP to HTTPS using an ALB listener rule.

### Integrations with other AWS services

| Service | How it connects |
|---|---|
| **RDS / Aurora** | Separate database; allow from the environment security group |
| **S3** | Your code uses the instance profile to read and write buckets |
| **SQS** | Worker tier reads from it |
| **CloudWatch** | Metrics and alarms; instance logs can stream to CloudWatch Logs (enable log streaming in the environment config) |
| **ACM and Route 53** | HTTPS and DNS |
| **Secrets Manager / SSM Parameter Store** | Secrets and config read at runtime |
| **CodePipeline** | CI/CD that deploys a new version to an environment (check the CI/CD section for the current service lineup) |
| **VPC** | You choose subnets; run instances in private subnets behind a public ALB for production |
| **X-Ray** | Optional daemon you can enable by option setting |

### Pricing model basics

- **Elastic Beanstalk has no extra charge.**
- You pay for: EC2 instances (or Reserved/Savings Plans/Spot-based Auto Scaling), the **load balancer** (hourly plus capacity units), **EBS volumes**, **data transfer**, **S3** (versions and logs), and **CloudWatch**.
- Levers: use a single-instance environment for dev, turn environments off at night (terminate and recreate from a saved configuration), pick a smaller instance family, use Savings Plans, and delete old application versions.
- **Lifecycle policy for versions:** each deploy adds an application version. Set an application version lifecycle policy (console, **Application versions, Settings**) to remove old ones.

### Monitoring and logs

- **Health tab:** colour per instance with reasons such as "Process default has been unhealthy for 5 minutes".
- **Request logs:** console **Logs, Request logs, Last 100 lines** or `eb logs`.
- **Instance logs on disk:** `/var/log/web.stdout.log` (app output), `/var/log/nginx/`, `/var/log/eb-engine.log` (deploy steps).
- **CloudWatch alarms** exist for scaling. Add your own for 5xx rate on the load balancer.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `502 Bad Gateway` from nginx | Your app did not start, or listens on the wrong port | Read `web.stdout.log`; listen on the port in the `PORT` variable (default 5000 for many platforms); check the Procfile |
| Environment stuck **Severe** after deploy | App crashes at start (missing dependency or env var) | `eb logs`; fix and redeploy |
| `Instance deployment failed` | A hook or `.ebextensions` command exited non-zero | Read `/var/log/eb-engine.log` |
| `You do not have the required permissions` on create | Missing IAM permissions or instance profile | Use the wizard-created roles; check your IAM policy |
| Zip deploys but shows old code | Uncommitted git changes not included | Commit, or `eb deploy --staged` |
| `Unable to assume role` on create | Service role missing or trust policy wrong | Recreate the service role in the wizard |
| Health stays Warning "Impaired services on 1 instance" | Health check path returns non-200 | Set the ALB health check path to a cheap `/health` route |
| Environment update times out and rolls back | Rolling or immutable instance never got healthy | Check app logs; raise the timeout only after fixing the root cause |

---

## 🔴 Level 3 - Architect: designing with it

### When Beanstalk is the right tool

- A **traditional web app** that expects long-lived processes, local disk caches, and sticky sessions, which you want to move to AWS quickly.
- A **small team** with no platform engineer, wanting a managed pattern (load balancer + scaling + deploys) without learning every part.
- **Many near-identical environments** (dev, staging, prod) created from the same saved configuration.

### Alternatives and trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| **Elastic Beanstalk** | Fast start, full EC2 control, free service | Older model; less modern than containers; slower deploys; customisation via `.ebextensions` gets messy | Lift-and-shift of classic web apps; small teams |
| **ECS on Fargate** | No servers, container-native, fine-grained scaling | Needs container build pipeline; more concepts up front | New container apps |
| **EKS** | Kubernetes ecosystem and portability | Most operational surface | You already run Kubernetes |
| **App Runner** | Simplest container/source deploy | Less control; check whether it accepts new customers in your account and Region | Very small services (verify availability first) |
| **Lambda + API Gateway** | Scale to zero, pay per request | Cold starts, runtime limits, rewrite needed | Event-driven or spiky APIs |
| **Plain EC2 + ASG + ALB with IaC** | Total control, no extra layer | You build and maintain everything | Platform teams with Terraform/CDK skills |

**Equivalents in other clouds:** Google App Engine (closest in spirit) and Cloud Run; Azure App Service.

### Production architecture checklist

- **Load balanced**, Auto Scaling min **2 instances in 2+ Availability Zones** (an AZ is a separate data centre group inside a Region).
- Instances in **private subnets**; the ALB in public subnets; outbound via NAT gateway or VPC endpoints.
- **Immutable** or **traffic splitting** deployment for production.
- **Enhanced health** on, with a real health check path.
- Database **outside** the environment lifecycle.
- **Managed platform updates** on, in a weekly low-traffic window, with instance replacement for patch-level updates (`minor and patch` level).
- A **second environment** of the same shape for blue/green major upgrades (language version change, new OS branch).

### HA, DR and SLA

- Beanstalk itself is a control plane. Your availability equals the availability of the EC2 + ALB + ASG design you chose. With 2+ AZs and health checks you get automatic replacement of failed instances.
- **DR (disaster recovery):** keep your app as code. Because environments can be recreated from a source bundle plus saved configuration (`eb config save`), a second Region can be stood up by creating the same environment there. Replicate data separately (RDS cross-Region replicas, S3 replication). Use Route 53 failover records.
- Backups: Beanstalk does not back up your data. Databases are your job.

### Security and IAM

| Area | Practice |
|---|---|
| **Instance profile** | Least privilege. The default `aws-elasticbeanstalk-ec2-role` is for Beanstalk basics; add narrow permissions for your own buckets and secrets |
| **Service role** | Keep the managed policies for enhanced health and managed updates |
| **Access to servers** | Prefer **SSM Session Manager** over SSH keys; close port 22 |
| **Secrets** | Secrets Manager or Parameter Store, never plain environment properties |
| **TLS** | ACM certificate on the ALB; redirect HTTP to HTTPS |
| **WAF** | Attach AWS WAF to the ALB for web attacks |
| **IMDSv2** | Require the v2 instance metadata service (it blocks a class of credential-theft attacks) via launch template settings |
| **Patching** | Managed updates, and rebuild environments often |

### Networking

- You choose the VPC, subnets for instances and subnets for the load balancer. Put them in different subnet sets for production.
- Security groups: the ALB group allows 80/443 from the internet; the instance group allows the app port only from the ALB group.
- If instances are private and need AWS APIs, add **VPC endpoints** or a NAT gateway.

### Cost levers

1. **Right-size** instance types (Graviton-based `t4g`/`m7g`-style families are often cheaper where your runtime supports ARM; check the platform supports it).
2. **Savings Plans** or Reserved Instances for the steady minimum.
3. **Spot** instances in the Auto Scaling group for worker tiers that tolerate interruption (set via option settings).
4. **Single instance** for non-production, and scheduled termination of idle environments.
5. Delete unused **application versions** and old environments.

### Quotas and limits to know

Check the quotas page for exact values. The ones that bite: number of environments and applications per Region, application versions per Region, source bundle size (500 MB), and the underlying EC2 and ALB quotas.

### Anti-patterns

- **Editing servers by hand.** The next scale-out or update discards it. Put changes in `.ebextensions`/`.platform`.
- **Putting the database inside the environment** for production.
- **Using "all at once" for production.**
- **Staying on a retired platform branch.** Retired branches get no patches. Plan the move to the current Amazon Linux 2023 branch with a blue/green environment.
- **Huge `.ebextensions` programs** that reimplement infrastructure as code. Use CloudFormation, CDK or Terraform instead and keep Beanstalk for the app.
- **Ignoring burst credits** on T-family instances after immutable deploys.

### When NOT to use it

- Event-driven or scale-to-zero workloads (use Lambda).
- Container-native platforms that need rich service discovery, sidecars and per-service scaling (use ECS or EKS).
- Strict infrastructure-as-code governance where every resource must be declared by your own templates.

---

## 🌍 Real-world example

**Story:** a small company has a 6-year-old Java Spring web app serving about 40,000 visits a day. It runs on one hand-patched server under a desk-sized budget. A hardware failure takes it down for a day.

**What they did:**

```mermaid
flowchart LR
    U["Users"] --> R53["Route 53"]
    R53 --> ALB["ALB (public subnets, 2 AZs)"]
    ALB --> A["EC2 (private, AZ a)<br/>Java SE platform"]
    ALB --> B["EC2 (private, AZ b)<br/>Java SE platform"]
    A --> RDS["RDS MySQL Multi-AZ"]
    B --> RDS
```

- Moved the app to a Beanstalk **load balanced** environment, min 2 / max 6 instances, scaling on CPU at 60 percent.
- Moved the database to **RDS Multi-AZ**, outside the environment.
- Deployment policy **immutable**; weekly managed updates.
- Result in the first month: deploys went from a 30-minute manual night task to about 10 minutes with no downtime; a failed instance in week 3 was replaced automatically with no visible outage; monthly infrastructure cost went from "one big server" to roughly two small instances plus an ALB plus RDS, which they judged acceptable for the availability gained.

**Reasoning:** they did not need Kubernetes or a rewrite. Beanstalk gave a proven pattern fast. A year later, when the team wanted container images and faster releases, they moved the same app into a Docker image on ECS Fargate because the environment structure was already clean.

---

## 🧹 Clean up

Beanstalk resources keep costing money (EC2, load balancer) until the environment is terminated.

```bash
# EB CLI, from your project folder
eb terminate hello-env          # asks you to type the environment name to confirm

# Or with the AWS CLI
aws elasticbeanstalk terminate-environment --environment-name hello-env --region us-east-1
aws elasticbeanstalk delete-application --application-name hello-eb --terminate-env-by-force --region us-east-1
```

Then check:

1. **EC2, Instances** and **Load balancers** show nothing left from the environment.
2. **CloudFormation** has no stack named `awseb-...`.
3. **S3**: the bucket `elasticbeanstalk-us-east-1-<account id>` can stay (tiny cost), or empty and delete it if you will not use Beanstalk again.
4. Delete the instance profile and service role if you created them only for this lab.

---

## ⚠️ Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Zipping a parent folder | Beanstalk cannot find your app; 502 or "no application" | Zip the **contents** with code at the top level |
| Creating the RDS database inside the environment | Terminating the environment deletes the database | Create RDS separately |
| Hard-coded port | App listens on the wrong port, health fails | Read the `PORT` variable or follow the platform default |
| Deploying with uncommitted changes (git) | Old code goes live | Commit first or use `--staged` |
| Single instance in production | One failure means downtime | Load balanced, min 2 across AZs |
| Public IPs on production instances | Larger attack surface | Private subnets, ALB in front |
| Running old platform branches | No security patches after retirement | Migrate to Amazon Linux 2023 branches |
| Secrets in environment properties | Visible to anyone who can read config | Secrets Manager / Parameter Store |
| Never cleaning old versions | S3 grows and you hit version quotas | Application version lifecycle policy |

---

## ✅ Check yourself

**Beginner**

1. What does Elastic Beanstalk charge for?
2. What is the difference between an application, an application version, and an environment?
3. Why should you avoid editing a Beanstalk server by hand?

**Architect**

4. You must upgrade from an old language runtime to a new platform branch with zero downtime and an easy rollback. Which approach, and why?
5. Your team asks whether to start a new greenfield API on Beanstalk or ECS Fargate. What questions do you ask before answering?

<details>
<summary>Answers</summary>

1. Nothing for the service itself. You pay for the EC2 instances, load balancer, storage, data transfer and other resources it creates.
2. The **application** is the container grouping everything. An **application version** is one uploaded code bundle. An **environment** is a running set of AWS resources running one version of the code.
3. Beanstalk replaces servers during scaling, immutable deploys and platform updates. Manual changes live only on that server and are lost. Put changes in `.ebextensions`/`.platform` files in the source bundle.
4. **Blue/green with two environments**: create a new environment on the new platform branch, test it, then swap CNAMEs. Rollback is swapping back. Mention that data lives outside (RDS) and DNS caching can delay the swap.
5. Is the team container-native? Does it need scale to zero? How fast must deploys be? Does it need per-service scaling and service discovery? How strong is the team's ops skill? Greenfield container APIs generally fit ECS Fargate; Beanstalk fits classic web apps and small teams.

</details>

---

## 🎤 Interview questions

<details>
<summary>1. What is Elastic Beanstalk and what does it create for you?</summary>

A managed service that deploys and runs web apps on EC2. It creates a CloudFormation stack with EC2 instances in an Auto Scaling group, optionally an Application Load Balancer, security groups and CloudWatch alarms, and stores your versions in S3.
</details>

<details>
<summary>2. Compare Beanstalk deployment policies.</summary>

All at once is fastest but has downtime. Rolling updates in batches with reduced capacity. Rolling with additional batch keeps full capacity. Immutable launches new instances in a new Auto Scaling group for quick, safe rollback. Traffic splitting adds canary traffic shifting. Blue/green uses two environments and a CNAME swap.
</details>

<details>
<summary>3. Web tier vs worker tier?</summary>

The web tier serves HTTP through a load balancer. The worker tier reads jobs from an SQS queue and sends each to your app, with a dead-letter queue for failures.
</details>

<details>
<summary>4. How do you handle secrets and a database for a production Beanstalk app?</summary>

Keep the database outside the environment (RDS) so terminating the environment is safe. Read secrets at runtime from Secrets Manager or Parameter Store using the instance profile, and restrict database access to the environment security group.
</details>

<details>
<summary>5. When would you migrate away from Beanstalk?</summary>

When you want container-native workflows, per-service scaling, scale to zero, or stronger infrastructure-as-code control. Typical targets are ECS Fargate, EKS or Lambda.
</details>

<details>
<summary>6. How are platform updates handled?</summary>

Managed platform updates apply patch and minor updates in a maintenance window, optionally replacing instances. Major changes (new language version or OS branch) are done by creating a new environment and swapping.
</details>

---

## 📚 Official docs

- [What is AWS Elastic Beanstalk?](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html)
- [Elastic Beanstalk Linux platforms](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/platforms-linux.html)
- [Deploying applications to Elastic Beanstalk environments (deployment policies)](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.deploy-existing-version.html)
- [Elastic Beanstalk Docker platform branches](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/docker-platform.html)
- [Elastic Beanstalk pricing](https://aws.amazon.com/elasticbeanstalk/pricing/)
- [The EB CLI](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3.html)

---

## 🔗 Related topics

- Previous: [041. Auto Scaling Groups](../041-auto-scaling-groups/README.md)
- Next: [043. AWS Batch](../043-aws-batch/README.md)
- Related: [034. EC2](../034-ec2/README.md)
- Related: [040. Launch Templates](../040-launch-templates/README.md)
- Related: [061. ECS Overview](../../06-containers-and-kubernetes/061-ecs-overview/README.md)
- Related: [069. ECS vs EKS vs App Runner](../../06-containers-and-kubernetes/069-ecs-vs-eks-vs-app-runner/README.md)
