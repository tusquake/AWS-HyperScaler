# 017. IAM Identity Center (SSO)

> IAM Identity Center is the recommended way for people to sign in once and get temporary access to many AWS accounts and applications, using permission sets instead of IAM users.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~60 min | **Cost to practice:** Free (IAM Identity Center has no additional charge; you pay only for the AWS resources you use). Needs AWS Organizations for the full feature set.

## 🧠 In plain English (real-world analogy)

Think of a **big office building with many floors, run by one security desk**.

- Old way: every floor has its own lock, and every employee carries a key ring with 12 different keys. Keys get lost, copied, and never returned when someone quits.
- New way: you show your badge **once** at the front desk. The desk checks who you are, then hands you a **day pass** that opens only the floors your job needs. The pass **expires** tonight.
- If you leave the company, security cancels your badge in one place. Every floor is closed to you at once.

| Analogy | AWS term |
|---|---|
| The front security desk | **IAM Identity Center** |
| Your company badge | Your **identity** (a user in Identity Center or in your company directory) |
| Job role cards: "Floor 3 admin", "Read-only visitor" | **Permission sets** |
| Day pass that expires | **Temporary credentials** (an IAM role session) |
| Giving a person or team access to a floor | An **assignment** (user or group + permission set + account) |
| The employee list | **Identity source** (Identity Center directory, Active Directory, or an external IdP like Okta or Microsoft Entra ID) |
| The visitor portal where you pick a floor | The **AWS access portal** |

**Where the analogy breaks:** a day pass is one card. In AWS, the desk actually creates a **fresh IAM role** inside each account for each permission set, and your session assumes that role. Nothing permanent is handed to you.

## 🤔 Why does this exist?

- **IAM users do not scale.** One user per person per account means hundreds of passwords and keys to create, rotate and delete.
- **Long-term access keys leak.** Temporary credentials expire by themselves, so a leak has a short life.
- **People already have a corporate identity.** Companies want one place (Okta, Entra ID, Google Workspace) to hire and fire. AWS should follow it.
- **Audit and compliance.** Auditors ask "who had access to production last Tuesday?" The answer should come from one system.
- **Better developer experience.** One sign-in page, one CLI command (`aws sso login`), no keys in files.

## ⚡ In one minute

- IAM Identity Center (the new name of AWS Single Sign-On, renamed in July 2022) is the **recommended** way to give **human users** access to AWS accounts.
- You set up **users and groups** (or connect an external identity provider), then create **permission sets**, then **assign** a group + permission set to an account.
- Behind the scenes it creates **IAM roles** in the target accounts (names start with `AWSReservedSSO_`). Users get **temporary credentials**.
- Two instance types: **organization instance** (recommended; manages access to many accounts) and **account instance** (limited to supporting some AWS applications in one account).
- You sign in at your **AWS access portal URL** (like `https://d-1234567890.awsapps.com/start`) and use the CLI with `aws configure sso` and `aws sso login`.
- The service itself is free. It is a Regional service: you choose a home Region once, and changing it later is not simple.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| IAM Identity Center | The AWS service that manages workforce sign-in and access to accounts and apps. |
| Identity source | Where users and groups come from: Identity Center directory, Active Directory, or an external IdP. |
| IdP (Identity Provider) | The system that proves who you are, such as Okta or Microsoft Entra ID. |
| SAML | A standard way for an IdP to tell AWS "this person is who they say they are". |
| SCIM | A standard that automatically copies users and groups from your IdP into Identity Center. |
| Permission set | A reusable template of permissions (managed policies, inline policy, boundary) that becomes a role in each assigned account. |
| Assignment | The link: principal (user or group) + permission set + AWS account. |
| AWS access portal | The web page where users see their accounts and roles and sign in. |
| Organization instance | Identity Center enabled in the Organizations management account (or delegated admin). Best practice. |
| Account instance | Identity Center bound to one account, for isolated app use only. |
| Delegated administrator | A member account allowed to manage Identity Center so you do not log in to the management account. |
| Session duration | How long the temporary credentials last (permission set setting). |
| ABAC | Attribute-based access control: decide access from tags/attributes instead of per-person lists. |

## 🟢 Level 1 - Beginner: the basics

### The big picture

```mermaid
flowchart LR
    U["Person"] --> Portal["AWS access portal"]
    Portal --> IC["IAM Identity Center"]
    IC --> IDS["Identity source (directory or Okta/Entra ID)"]
    IC --> PS["Permission set: ReadOnly"]
    PS --> R1["Role in account prod"]
    PS --> R2["Role in account dev"]
    R1 --> S1["Temporary credentials"]
```

### The four things you configure

1. **Enable** IAM Identity Center (once per organization, in one Region).
2. **Identity source:** keep the built-in directory for a start, or connect your company IdP.
3. **Permission sets:** "what can they do?" (for example `AdministratorAccess`, `ReadOnlyAccess`, `PowerUserAccess`, or your own).
4. **Assignments:** "who gets which permission set in which account?"

### Pick your home Region carefully

Identity Center lives in **one Region** when you enable it. Users sign in through that Region's portal. For this repo's examples we use `us-east-1`. Choose the Region closest to your team or the one your company standardises on. Moving later means recreating configuration. Recent updates allow replicating an instance to extra Regions for resilience, but you still pick one primary Region.

### First hands-on: sign in with Identity Center (about 20 minutes)

**Cost:** free. You need an AWS account that is the **management account** of an Organization (or a fresh account where you let AWS create one). Use a sandbox. Never experiment in a company's real management account.

**Console steps**

1. Sign in to the Console as an administrator (not root if you can avoid it). Select region **us-east-1**.
2. Search for **IAM Identity Center** and open it.
3. Choose **Enable**. If asked, create an AWS Organization (choose **Enable with AWS Organizations**). This creates an **organization instance**.
4. In the left menu, choose **Users**, then **Add user**. Fill in username (`alice`), email, first and last name. Choose to send an email invitation. Create the user.
5. Choose **Groups**, then **Create group**. Name it `Admins`. Add `alice` to it.
6. Choose **Permission sets**, then **Create permission set**. Choose **Predefined permission set** and **AdministratorAccess** (for a sandbox) or `ReadOnlyAccess`. Keep the default session duration of 1 hour for now.
7. Choose **AWS accounts**, tick your account, choose **Assign users or groups**. Select the `Admins` group, then the permission set, then submit.
8. Alice opens the email, sets a password, and **registers MFA** at first sign-in. She opens the **AWS access portal URL** (shown on the Identity Center dashboard, something like `https://d-1234567890.awsapps.com/start`).

✅ You should see in the portal your account name and id, with a link for **Management console** and one for **Access keys**.

**CLI equivalents** (admin side). First find your instance:

```bash
aws sso-admin list-instances --region us-east-1
```

✅ You should see something like:

```json
{
  "Instances": [
    {
      "InstanceArn": "arn:aws:sso:::instance/ssoins-1234567890abcdef",
      "IdentityStoreId": "d-1234567890",
      "OwnerAccountId": "123456789012",
      "Status": "ACTIVE"
    }
  ]
}
```

Then create a permission set and assign it (replace ids with yours):

```bash
INSTANCE_ARN=arn:aws:sso:::instance/ssoins-1234567890abcdef

aws sso-admin create-permission-set \
  --instance-arn $INSTANCE_ARN \
  --name ReadOnly \
  --session-duration PT4H \
  --description "Read-only for everyone"

# Attach an AWS managed policy to it (use the PermissionSetArn returned above)
aws sso-admin attach-managed-policy-to-permission-set \
  --instance-arn $INSTANCE_ARN \
  --permission-set-arn arn:aws:sso:::permissionSet/ssoins-1234567890abcdef/ps-1234567890abcdef \
  --managed-policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess

# Assign a group to an account with that permission set
aws sso-admin create-account-assignment \
  --instance-arn $INSTANCE_ARN \
  --target-id 111122223333 \
  --target-type AWS_ACCOUNT \
  --permission-set-arn arn:aws:sso:::permissionSet/ssoins-1234567890abcdef/ps-1234567890abcdef \
  --principal-type GROUP \
  --principal-id 90670000-aaaa-bbbb-cccc-111122223333
```

The assignment is created asynchronously. Check progress with `aws sso-admin describe-account-assignment-creation-status`.

**CLI for the person (user side):**

```bash
aws configure sso
# SSO session name: my-sso
# SSO start URL: https://d-1234567890.awsapps.com/start
# SSO region: us-east-1
# SSO registration scopes: sso:account:access
# (a browser opens; approve; then choose the account and role)
# CLI profile name: dev-readonly

aws sso login --profile dev-readonly
aws sts get-caller-identity --profile dev-readonly
```

✅ You should see an ARN like this. Notice it is an **assumed role**, not a user:

```json
{
  "UserId": "AROAEXAMPLEID:alice",
  "Account": "111122223333",
  "Arn": "arn:aws:sts::111122223333:assumed-role/AWSReservedSSO_ReadOnly_1a2b3c4d5e6f7890/alice"
}
```

**What just happened?** You never created an IAM user. Identity Center created an IAM role named `AWSReservedSSO_ReadOnly_...` in the target account, and your sign-in assumed it. The CLI cached short-lived credentials in `~/.aws/sso/cache`. When the session ends, you run `aws sso login` again.

## 🟡 Level 2 - Practitioner: using it for real

### Identity source options

| Source | How users get there | Good for | Watch out for |
|---|---|---|---|
| Identity Center directory | You create users in the console/API | Small teams, labs | Manual user admin |
| External IdP (Okta, Microsoft Entra ID, Google Workspace, Ping, others) via SAML and SCIM | Company IdP provisions users and groups automatically | Most companies | SCIM has sync delays; attributes must map correctly |
| Active Directory (AWS Managed Microsoft AD or AD Connector) | Connect an existing directory | Windows-heavy companies | Directory has its own cost and Regions |

Only **one identity source** can be active at a time. Changing it later is possible but affects every assignment, so plan it.

### Permission sets in detail

A permission set can contain:

| Part | Use |
|---|---|
| AWS managed policies | Quick start (`ReadOnlyAccess`, `PowerUserAccess`, job function policies) |
| Customer managed policies (by name) | Policies you create in **each target account** with the same name |
| Inline policy | A custom JSON policy stored with the permission set |
| Permissions boundary | Cap on the role (see [016-permissions-boundaries-and-scps](../016-permissions-boundaries-and-scps/README.md)) |
| Session duration | 1 to 12 hours; the default is 1 hour |
| Relay state | Optional start page in the console after sign-in |
| Tags | For ABAC and organisation |

When you **change** a permission set, you must **re-provision** it so every assigned account gets the updated role. The console shows a banner for this. In CLI terms the operation is `aws sso-admin provision-permission-set`.

### Mini scenario 1: three job roles for a team

| Group | Permission set | Accounts |
|---|---|---|
| `platform-admins` | `AdministratorAccess` (session 4h, MFA enforced) | All except security-tooling |
| `developers` | `PowerUserAccess` (no IAM changes) | dev, test |
| `developers` | `ReadOnlyAccess` | prod |
| `auditors` | `SecurityAudit` + `ViewOnlyAccess` | all |

Assign **groups, not users.** A new hire is added to a group in the IdP and gets all the access automatically. A leaver is disabled once and loses everything.

### Mini scenario 2: break-glass and the root user

Identity Center depends on its own service and your IdP. If either is down, people cannot sign in. Keep:

- A small number of **break-glass IAM roles or users** in each account with strong MFA and alarms, not used day to day.
- The management account **root user** with a hardware or passkey MFA, locked away, used only for tasks that need root.
- Alarms (EventBridge or CloudWatch) on any use of the break-glass path.

### Mini scenario 3: ABAC with attributes

Instead of one permission set per team, pass an attribute such as `team=payments` from the IdP and write one policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances"],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/team": "${aws:PrincipalTag/team}"
        }
      }
    }
  ]
}
```

Each person can start or stop only EC2 instances tagged with their own team. Fewer permission sets, easier growth. You must turn on **attributes for access control** in Identity Center settings and map the attribute.

### Using the CLI and SDKs with Identity Center

Modern CLI config uses an `sso-session` block (written by `aws configure sso`):

```ini
[sso-session my-sso]
sso_start_url = https://d-1234567890.awsapps.com/start
sso_region = us-east-1
sso_registration_scopes = sso:account:access

[profile dev-readonly]
sso_session = my-sso
sso_account_id = 111122223333
sso_role_name = ReadOnly
region = us-east-1
```

SDKs (boto3, Java, JS, Go) understand this config and refresh credentials automatically. Useful commands:

```bash
aws sso login --profile dev-readonly     # start or refresh a session
aws sso logout                            # clear cached tokens
aws configure list-profiles
export AWS_PROFILE=dev-readonly
```

### Integrations

- **AWS Organizations:** organization instance and account assignments are driven by your accounts. See [007-accounts-and-organizations](../../01-aws-fundamentals/007-accounts-and-organizations/README.md).
- **CloudTrail:** sign-in and assignment events are logged (look for `sso.amazonaws.com` events and `AssumeRoleWithSAML` in target accounts). See [092-cloudtrail](../../10-observability/092-cloudtrail/README.md).
- **AWS managed applications** (for example Redshift, Amazon Q/Quick, Kiro and others) can use Identity Center as their user directory, with **trusted identity propagation** so audits show the real person, not a shared role.
- **IAM account access manager:** a newer IAM feature that lets you assign existing, hand-built IAM roles to Identity Center users and groups across accounts (useful when you need custom trust policies or role tags). Use permission sets for the simple case.
- **Terraform, CloudFormation and CDK** can manage permission sets and assignments as code.
- **AWS CLI in CloudShell** inherits the console session. See [006-console-cli-and-cloudshell](../../01-aws-fundamentals/006-console-cli-and-cloudshell/README.md).

### Pricing and quotas

- IAM Identity Center has **no additional charge**.
- Quotas to check in the docs: number of permission sets per instance, accounts per permission set assignment, users and groups, and the API rate limits (important when you script thousands of assignments). Look at the IAM Identity Center quotas page and Service Quotas before large rollouts.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| User sees no accounts in the portal | No assignment, or the group is empty | Check group membership and assignments for the account |
| `The SSO session associated with this profile has expired or is otherwise invalid` | Token expired | `aws sso login --profile <name>` |
| Role missing in account after you edited the permission set | Not re-provisioned | Re-provision the permission set |
| Customer managed policy not applied | Policy with that exact name does not exist in the target account | Create it in every account first |
| SCIM users not appearing | Token expired or sync paused in the IdP | Regenerate the SCIM token and check IdP provisioning logs |
| Cannot find `AWSReservedSSO_` role in trust policies | The role name has a hash suffix | Use a wildcard match on the role ARN pattern or a condition on `aws:PrincipalArn` with `StringLike` |
| `AccessDenied` with an explicit deny in an SCP | Guardrail from Organizations | See [016-permissions-boundaries-and-scps](../016-permissions-boundaries-and-scps/README.md) |
| "Invalid grant" on first CLI login | Browser sign-in did not complete or clock skew | Retry; check local time |

## 🔴 Level 3 - Architect: designing with it

### Where Identity Center fits

```mermaid
flowchart TD
    HR["HR system"] --> IdP["Corporate IdP: Okta or Entra ID"]
    IdP -->|"SAML sign-in + SCIM sync"| IC["IAM Identity Center (org instance, delegated admin)"]
    IC --> PS["Permission sets"]
    PS --> Dev["Accounts: dev, test"]
    PS --> Prod["Accounts: prod"]
    PS --> Sec["Accounts: security, log archive"]
    Pipe["CI/CD (not people)"] -->|"OIDC federation, IAM roles"| Prod
```

Rule: **people** go through Identity Center. **Workloads** use IAM roles (instance profiles, task roles, OIDC for CI). Do not give pipelines a person's Identity Center identity.

### Design decisions

| Decision | Option | Pros | Cons | Choose when |
|---|---|---|---|---|
| Identity source | Identity Center directory | Zero extra systems | Manual user admin, no corporate lifecycle | Small teams, labs |
| | External IdP + SCIM | Joiner/mover/leaver in one place, existing MFA | Depends on IdP availability, sync quirks | Almost all companies |
| | Active Directory | Fits Windows shops | Extra directory cost and ops | Existing AD estate |
| Instance type | Organization instance | Manages account access, one place | Lives in management account or delegated admin | Always for production |
| | Account instance | Isolated app use | Cannot manage AWS account access | Narrow app scenarios only |
| Admin location | Management account | Simple | Mixes workloads and admin into the most powerful account | Tiny orgs |
| | Delegated admin member account | Keeps management account quiet | One more account to harden | Recommended |
| Permission model | Many fine-grained permission sets | Clear | Sprawl | Highly regulated |
| | Few sets + ABAC | Scales | Needs good tagging discipline | Many teams |
| Session length | Short (1 to 4h) | Smaller leak window | More re-logins | Production admin |
| | Long (8 to 12h) | Convenience | Longer exposure | Read-only, non-prod |

### Security design

- **MFA:** require it. For the Identity Center directory, configure MFA settings (prefer phishing-resistant FIDO2 passkeys or security keys). With an external IdP, enforce MFA at the IdP and make sure the IdP policy is strong.
- **Least privilege per account type:** admin in dev, read-only in prod, break-glass elevated access with approval. Many companies add **just-in-time elevation** with a request and approval flow (open-source or partner tools) on top of Identity Center, so nobody holds standing prod admin.
- **Protect the identity source.** Whoever can edit groups in the IdP can grant AWS access. Treat it as production security.
- **Audit:** organisation CloudTrail records sign-ins and role assumptions. Alert on admin permission set assignments and on new `AssumeRole` from unexpected IPs.
- **Guardrails:** SCPs apply to Identity Center roles in member accounts. Use them for the baseline.
- **Trust policies:** if you reference Identity Center roles in resource policies, use a pattern on the role path (`aws-reserved/sso.amazonaws.com/`) with `ArnLike`, not exact ARNs with hashes.

### Availability and DR

- Identity Center is a Regional service in its home Region. If that Region is impaired, the portal and `aws sso login` may be affected. Already-issued sessions keep working until they expire, but new logins fail.
- Mitigations: enable **multi-Region replication** of the instance where available; keep break-glass IAM roles and root MFA documented; test the break-glass procedure twice a year; keep your IdP highly available.
- Document the **recovery runbook:** who has root of the management account, where the MFA devices are, how to reach delegated admin.

### Networking

Identity Center is a public AWS service reached over HTTPS. Workstations need access to `*.awsapps.com` and `*.amazonaws.com` for sign-in and token exchange. On locked-down corporate networks add these to the proxy allow list. For private network access to AWS APIs use VPC endpoints for the services your workloads call, but human sign-in still goes through the public portal.

### Cost levers

The service is free. Cost optimization here is indirect:

- Fewer standing admins means smaller blast radius, so fewer expensive incidents.
- Central off-boarding avoids orphaned IAM users with active keys.
- ABAC reduces the number of permission sets and the work to maintain them.

### Limits and migration

- Know the quotas for permission sets, assignments and API rate (batch assignments in scripts and handle throttling with back-off).
- Migrating from IAM users: create groups and permission sets that mirror current access, assign them, have people log in via the portal, then disable the old users' passwords and access keys, then delete them after a quiet period confirmed with IAM **last used** data.
- Changing identity source later affects all existing user mappings, so test it in a sandbox first.

### When NOT to use it

- **Workloads and pipelines.** Use IAM roles (instance profiles, task roles, IRSA or Pod Identity, GitHub OIDC). Identity Center is for humans.
- **Customer-facing sign-in.** Use Amazon Cognito (see [103-cognito](../../11-security/103-cognito/README.md)). Identity Center is for your workforce.
- **A single standalone account with one user** and no Organization: IAM Identity Center still helps, but a plain IAM user with MFA may be acceptable for a throw-away lab.
- **Accounts outside your Organization** (partners, acquisitions) can sometimes be added through SAML federation or the IAM roles approach, but they are not first-class.

### Equivalents on other clouds

| AWS | Google Cloud | Azure |
|---|---|---|
| IAM Identity Center | Cloud Identity / Google Workspace with IAM, Workforce Identity Federation | Microsoft Entra ID with Azure RBAC |
| Permission set | IAM role bindings and groups | Azure RBAC role assignments, Privileged Identity Management |
| AWS access portal | Google Cloud console via Workforce Identity | Azure portal / My Apps |
| Customer identities | Identity Platform | Entra External ID (B2C) |

### Anti-patterns

- IAM users with passwords and access keys for each employee.
- Assigning permission sets to individual users instead of groups.
- One shared `AdministratorAccess` assignment for everybody "for now".
- Running Identity Center administration from the root user or a daily-use account.
- No break-glass plan.
- Long session durations for production admin sets.
- Giving CI/CD an Identity Center user.
- Never reviewing assignments after reorganisations.

## 🌍 Real-world example

**Story:** "Harbor Freight Tech" has 9 AWS accounts, 40 engineers and 120 IAM users created over five years. Twelve access keys were found in old repositories during a security review.

**Plan:**

1. Create an Organization instance of IAM Identity Center in `us-east-1`. Delegate administration to the `security-tooling` account.
2. Connect Microsoft Entra ID with SAML + SCIM. Groups: `eng-platform`, `eng-app`, `eng-data`, `finance-readonly`, `auditors`.
3. Permission sets: `PlatformAdmin` (4h session), `AppDeveloper` (PowerUser without IAM, 8h), `DataEngineer`, `ReadOnly`, `Billing`.
4. Assignments: `eng-app` gets `AppDeveloper` in dev and test, `ReadOnly` in prod. `eng-platform` gets `PlatformAdmin` everywhere with an approval workflow for prod.
5. Engineers move to `aws configure sso`. After two weeks, IAM user passwords are disabled and access keys without recent use are deactivated, then deleted.

```mermaid
flowchart LR
    Entra["Entra ID groups"] -->|"SCIM"| IC["Identity Center"]
    IC --> PA["PlatformAdmin"]
    IC --> AD["AppDeveloper"]
    IC --> RO["ReadOnly"]
    PA --> All["All 9 accounts"]
    AD --> Dev["dev and test"]
    RO --> Prod["prod"]
```

**Numbers (illustrative):** 120 IAM users reduced to 3 break-glass IAM roles and 0 long-term human keys. Off-boarding time dropped from "whenever someone remembered" to under 1 hour (disable in Entra ID, sessions expire within 4 to 8 hours). Cost: 0 USD for the service.

**Reasoning:** temporary credentials plus group-based access removed the biggest class of leaks (stale keys) and gave auditors one list to review.

## 🧹 Clean up

IAM Identity Center is free, so leaving it is safe. If you want to undo the lab:

```bash
INSTANCE_ARN=arn:aws:sso:::instance/ssoins-1234567890abcdef

# Remove the assignment, then the permission set
aws sso-admin delete-account-assignment \
  --instance-arn $INSTANCE_ARN \
  --target-id 111122223333 \
  --target-type AWS_ACCOUNT \
  --permission-set-arn arn:aws:sso:::permissionSet/ssoins-1234567890abcdef/ps-1234567890abcdef \
  --principal-type GROUP \
  --principal-id 90670000-aaaa-bbbb-cccc-111122223333

aws sso-admin delete-permission-set \
  --instance-arn $INSTANCE_ARN \
  --permission-set-arn arn:aws:sso:::permissionSet/ssoins-1234567890abcdef/ps-1234567890abcdef

aws sso logout
```

In the console delete the test user and group under **Users** and **Groups**. Remove cached profiles from `~/.aws/config` if you do not need them. If you were testing with AdministratorAccess, delete that assignment first.

## ⚠️ Common mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Assigning to users, not groups | Does not scale and off-boarding is manual | Use groups from your IdP |
| Editing a permission set and not re-provisioning | Accounts keep the old role | Re-provision after every change |
| Creating the instance in the wrong Region | Hard to move later | Decide the home Region first |
| Customer managed policy missing in target accounts | Assignment fails to apply it | Deploy the policy to all accounts with the same name |
| Using Identity Center for CI/CD | Humans' identities in pipelines, no MFA possible | Use OIDC federation and IAM roles |
| No break-glass access | Total lockout if IdP or Region fails | Create and test emergency roles |
| Long admin sessions | Larger window for stolen sessions | 1 to 4 hours for powerful sets |
| Leaving old IAM users alongside SSO | Two doors, one forgotten | Disable and remove them after migration |
| Hard-coding role ARNs with the hash suffix | Breaks when the role is recreated | Use pattern matches on the reserved path |

## ✅ Check yourself

**Beginner**

1. What do users receive when they sign in through IAM Identity Center, a password or temporary credentials?
2. What is a permission set?
3. What does the command `aws sso login` do?

**Architect**

4. Why should you assign permission sets to groups, and where should those groups come from?
5. Your Region has an outage and nobody can log in through the portal. What should have been prepared?

<details>
<summary>Answers</summary>

1. Temporary credentials from an IAM role session. No long-term keys are created.
2. A reusable template of permissions (managed and inline policies, boundary, session duration) that Identity Center provisions as an IAM role in each assigned account.
3. It opens a browser sign-in through the access portal and stores a short-lived token so the CLI can request role credentials for your profile.
4. Groups make joiners, movers and leavers easy and auditable. They should come from the corporate IdP (synced by SCIM) so there is one source of truth for who works at the company.
5. Break-glass IAM roles or users with MFA in key accounts (documented and tested), root user recovery procedure for the management account, optional multi-Region replication of the Identity Center instance, and a highly available IdP.

</details>

## 🎤 Interview questions

<details>
<summary>1. Why is IAM Identity Center preferred over IAM users for employees?</summary>

It gives temporary credentials, a single place to manage joiners and leavers, central MFA, easy multi-account access with permission sets, and no long-term keys to leak. AWS best practice recommends federation with an identity provider for human users.
</details>

<details>
<summary>2. Explain the flow when a user runs aws sso login and then an S3 command.</summary>

The CLI starts an OIDC device or browser authorization against the Identity Center portal, the user authenticates (and does MFA), and the CLI stores an access token. When a command runs, the CLI calls `sso:GetRoleCredentials` with that token for the configured account and role and gets short-lived credentials for the `AWSReservedSSO_` role. It then signs the S3 request with them.
</details>

<details>
<summary>3. Organization instance versus account instance?</summary>

An organization instance, deployed in the management account (or a delegated admin), is the best practice and the only one that can manage access to AWS accounts through permission sets. An account instance is bound to one account and is only for isolated use of certain AWS managed applications.
</details>

<details>
<summary>4. How do you handle a change to a permission set?</summary>

Edit it, then re-provision it so Identity Center updates the role in every assigned account. Customer managed policies referenced by name must already exist in each account.
</details>

<details>
<summary>5. How would you give CI pipelines access to AWS?</summary>

Not through Identity Center. Use IAM roles with OIDC federation (for example GitHub Actions or GitLab) so the pipeline gets temporary credentials, scoped by repository and branch conditions in the trust policy. See [086-github-actions-with-oidc](../../09-cicd/086-github-actions-with-oidc/README.md).
</details>

<details>
<summary>6. What is ABAC and why use it with Identity Center?</summary>

Attribute-based access control grants access by matching tags or attributes (for example the user's `team` attribute and a resource's `team` tag). It reduces the number of permission sets and policies you maintain as teams grow.
</details>

## 📚 Official docs

- [What is IAM Identity Center?](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
- [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Service control policies (SCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)

## 🔗 Related topics

- Previous: [016-permissions-boundaries-and-scps](../016-permissions-boundaries-and-scps/README.md)
- Next: [018-access-keys-and-best-practices](../018-access-keys-and-best-practices/README.md)
- [012-iam-fundamentals](../012-iam-fundamentals/README.md)
- [014-roles-and-sts](../014-roles-and-sts/README.md)
- [007-accounts-and-organizations](../../01-aws-fundamentals/007-accounts-and-organizations/README.md)
- [086-github-actions-with-oidc](../../09-cicd/086-github-actions-with-oidc/README.md)
