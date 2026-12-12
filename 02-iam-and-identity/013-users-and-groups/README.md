# 013. IAM Users and Groups

> An IAM user is a named identity with its own sign-in or access keys, and a group is a folder of users that share permissions. Learn them to understand legacy accounts and to do clean, safe setup.

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~50 min | **Cost to practice:** Free (IAM users and groups cost nothing; delete them at the end)

---

## 🧠 In plain English (real-world analogy)

Imagine a **gym**.

- Every member has a **membership card** with their name on it: that is the **IAM user**.
- The gym sorts members into **plans**: "Day pass", "Trainer", "Manager". Each plan opens different rooms. Those plans are **groups**.
- When someone joins, the desk just puts them in the right plan. When they leave, the desk cancels the card.
- A **PIN plus a fingerprint** at the door is **MFA** (two proofs, not one).
- A **spare key** you give to a robot cleaner is an **access key**: it works without you, so if it is lost, anybody can use it.

| Gym analogy | IAM term |
|---|---|
| Membership card with your name | **IAM user** |
| Card number printed on it | User name and ARN |
| PIN at the front door | **Console password** |
| Fingerprint scan as well as PIN | **MFA** |
| Spare key for a robot | **Access key** (ID plus secret) |
| Membership plan | **IAM group** |
| Plan's list of allowed rooms | **Policy attached to the group** |

> 💡 **Where the analogy breaks:** a gym member can be in only one plan at a time, but an IAM user can belong to **several groups** at once (up to 10 by default), and permissions add up. Also, groups are **not identities**: a group cannot sign in or be named as a principal in a resource policy.

---

## 🤔 Why does this exist?

- **No shared logins.** Each person gets their own user so logs say who did what.
- **Grant once, apply to many.** Instead of attaching a policy to 30 users, attach it to one group.
- **Easy joining and leaving.** Add or remove a user from a group, and permissions follow.
- **Programs outside AWS** historically needed something to sign requests with, so users with access keys were created.
- **Modern note:** AWS now recommends **IAM Identity Center** or federation for people, and **roles** for programs. IAM users remain for a few cases (some third-party tools, break-glass access, small labs). Knowing them is still essential because most existing accounts have them.

---

## ⚡ In one minute

- An **IAM user** = a name, optionally a **console password**, optionally up to **2 access keys**, optionally **MFA devices**.
- A new user has **zero permissions** until you attach a policy or add it to a group with policies.
- A **group** contains users only (no nested groups). Attach policies to the group.
- A user may be in several groups; permissions are the **union** of all of them (a Deny still wins).
- **Use groups, not per-user policies.** Policies on users are hard to audit.
- **Always enable MFA** for any user that can sign in to the console.
- **Avoid access keys.** If you must have them: one purpose each, least privilege, rotate, and delete when unused.
- Sign in to the console at your account's URL (alias URL like `https://my-lab-acme.signin.aws.amazon.com/console`, or by account ID).

---

## 📖 Words you'll see

| Term | Plain meaning |
|---|---|
| **IAM user** | A long-lived identity inside one account |
| **User name** | Unique name inside the account (up to 64 characters; not case sensitive for uniqueness) |
| **Console password / login profile** | The password used to sign in to the web console |
| **Access key** | An access key ID (starts with `AKIA`) plus a secret; used by CLI and SDKs |
| **Last used** | IAM records when a key or password was last used; use it to clean up |
| **MFA device** | A passkey, security key, or authenticator app tied to the user |
| **Group** | A set of users that share attached policies |
| **Attach** | Link a managed policy to a user, group or role |
| **Managed policy** | A standalone policy with its own ARN (AWS managed or customer managed) |
| **Inline policy** | A policy embedded inside one user, group or role; deleted with it |
| **Path** | Optional folder-like prefix in the ARN, for example `/engineering/` |
| **Credential report** | A CSV listing every user and the status of their credentials |
| **Service-specific credentials** | Special username/password for a few services (for example Amazon Keyspaces) |
| **Password policy** | Account-wide rules (length, rotation, reuse) for IAM user passwords |

---

## 🟢 Level 1 - Beginner: the basics

### How the pieces fit

```mermaid
flowchart LR
    U1["User: maya"] --> G1["Group: developers"]
    U2["User: raj"] --> G1
    U2 --> G2["Group: billing-viewers"]
    G1 --> P1["Policy: PowerUserAccess"]
    G2 --> P2["Policy: Billing (view)"]
```

Raj is in two groups, so he gets the union of both groups' permissions.

### Ways an IAM user can be used

| Method | Credential | Used by |
|---|---|---|
| Web console | User name + password (+ MFA) | A person |
| CLI / SDK / API | Access key ID + secret | A script or tool |
| Both | Both | Rare; avoid giving both unless needed |

Each user can have **at most 2 access keys** (so you can rotate: create a second, switch, delete the first).

### First hands-on: create a group and a user

**Cost:** free. IAM is global; we use **us-east-1** for CLI defaults. We create a read-only lab user.

**Console steps**

1. Open **IAM, User groups, Create group**. Name it `lab-readonly`.
2. In **Attach permissions policies**, search `ReadOnlyAccess`, tick it, then **Create user group**.
3. Open **Users, Create user**. User name `lab-maya`.
4. Tick **Provide user access to the AWS Management Console** (the console may offer to use Identity Center instead; for this lab choose the option to create an **IAM user**). Choose **I want to create an IAM user**, **Custom password**, and keep **Users must create a new password at next sign-in** ticked.
5. On the permissions step choose **Add user to group**, tick `lab-readonly`.
6. Review and **Create user**. Save the sign-in URL and password in a safe place (the console shows them once).

✅ You should see the user listed, with group `lab-readonly`, and **Console access: Enabled without MFA** (we fix that next).

**Same with the CLI**

```bash
# A group with the AWS managed ReadOnlyAccess policy
aws iam create-group --group-name lab-readonly
aws iam attach-group-policy --group-name lab-readonly \
    --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess

# A user, added to the group
aws iam create-user --user-name lab-maya
aws iam add-user-to-group --user-name lab-maya --group-name lab-readonly

# Console password that must be changed on first sign-in
# (replace the placeholder with your own long random value; never reuse a real password)
aws iam create-login-profile --user-name lab-maya \
    --password '<a-long-random-temporary-password>' --password-reset-required

# Check the result
aws iam get-group --group-name lab-readonly
aws iam list-attached-group-policies --group-name lab-readonly
aws iam list-groups-for-user --user-name lab-maya
```

✅ You should see `lab-maya` under `Users` in `get-group`, and `ReadOnlyAccess` in the attached policies list.

**What just happened?**

- `create-user` made an identity with **no permissions**.
- Adding it to the group gave it the group's policy. **Nothing was attached to the user directly.**
- `--password-reset-required` forces a new password at first sign-in, so the admin never knows the final one.

### Test it (optional)

Open a **private browser window** and go to the sign-in URL (`https://123456789012.signin.aws.amazon.com/console`, with your real account ID or alias). Sign in as `lab-maya`, set a new password, open **S3** and **EC2** (you can look). Try to create a bucket.

✅ You should see an error like `User: arn:aws:iam::123456789012:user/lab-maya is not authorized to perform: s3:CreateBucket ... because no identity-based policy allows the s3:CreateBucket action`. That is least privilege working.

### Add MFA

Console: **IAM, Users, lab-maya, Security credentials, Assign MFA device**. Choose a **passkey or security key** (best) or an **authenticator app** and follow the prompts. Users can also manage their own MFA after sign-in.

From the CLI, enabling a *virtual* MFA device requires two consecutive codes from the app; it is easier in the console. Use the console steps for learning.

---

## 🟡 Level 2 - Practitioner: using it for real

### Which policies go where

| Where | Good for | Watch out |
|---|---|---|
| **Group** managed policy | Normal job permissions | Max 10 managed policies per group by default |
| **User** managed policy | Rare, one-off | Hard to audit; avoid |
| **Inline** user/group policy | A policy that must live and die with that user | Size caps: 2,048 characters (user), 5,120 (group) total, white space excluded |

Key quotas: groups per account 300 (up to 500), managed policies per user 10 (up to 20), per group 10, and a user may join up to 10 groups by default. Verify in Service Quotas.

### Scenario 1: let users manage their own password and MFA, and force MFA

A classic starter policy lets users handle their own credentials and denies everything else until MFA is on. Attach it to a group called `all-staff`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowViewAccountInfo",
      "Effect": "Allow",
      "Action": ["iam:GetAccountPasswordPolicy", "iam:ListVirtualMFADevices"],
      "Resource": "*"
    },
    {
      "Sid": "AllowManageOwnPasswordAndMFA",
      "Effect": "Allow",
      "Action": [
        "iam:ChangePassword",
        "iam:GetUser",
        "iam:CreateVirtualMFADevice",
        "iam:EnableMFADevice",
        "iam:ResyncMFADevice",
        "iam:ListMFADevices"
      ],
      "Resource": [
        "arn:aws:iam::*:user/${aws:username}",
        "arn:aws:iam::*:mfa/${aws:username}"
      ]
    },
    {
      "Sid": "DenyEverythingElseWithoutMFA",
      "Effect": "Deny",
      "NotAction": [
        "iam:CreateVirtualMFADevice",
        "iam:EnableMFADevice",
        "iam:GetUser",
        "iam:ListMFADevices",
        "iam:ListVirtualMFADevices",
        "iam:ResyncMFADevice",
        "iam:ChangePassword",
        "iam:GetAccountPasswordPolicy",
        "sts:GetSessionToken"
      ],
      "Resource": "*",
      "Condition": { "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" } }
    }
  ]
}
```

AWS publishes a fuller version ("Allow users to manage their own credentials and require MFA") in the IAM docs; start from that sample for production. Note `${aws:username}` is a **policy variable**: it fills in the caller's own name.

Create and attach it:

```bash
aws iam create-policy --policy-name self-service-mfa \
    --policy-document file://self-service-mfa.json
aws iam create-group --group-name all-staff
aws iam attach-group-policy --group-name all-staff \
    --policy-arn arn:aws:iam::123456789012:policy/self-service-mfa
aws iam add-user-to-group --user-name lab-maya --group-name all-staff
```

### Scenario 2: set a password policy

```bash
aws iam update-account-password-policy \
    --minimum-password-length 14 \
    --require-symbols --require-numbers \
    --require-uppercase-characters --require-lowercase-characters \
    --max-password-age 90 --password-reuse-prevention 12

aws iam get-account-password-policy
```

This applies only to **IAM users' passwords**, not the root user and not Identity Center. Modern guidance (such as NIST) favors **long passwords and MFA** over forced frequent rotation; choose what your compliance needs.

### Scenario 3: safe access key life-cycle (if you must have keys)

```bash
# Create (the secret is shown ONCE; save it straight into a secrets store)
aws iam create-access-key --user-name lab-ci-user

# Rotation: make a second key, switch the app, then disable and delete the old one
aws iam list-access-keys --user-name lab-ci-user
aws iam get-access-key-last-used --access-key-id <old-access-key-id>
aws iam update-access-key --user-name lab-ci-user \
    --access-key-id <old-access-key-id> --status Inactive
aws iam delete-access-key --user-name lab-ci-user \
    --access-key-id <old-access-key-id>
```

The recommended order: **create new, deploy new, watch last-used on old, make old Inactive (a safe "test delete"), wait, delete.** Inactive can be flipped back; delete cannot.

Store keys only in a secrets manager or CI secret store, never in code. Configure the CLI with a **named profile** (`aws configure --profile lab-ci`) and never commit `~/.aws/credentials`.

### Scenario 4: offboarding a person

```bash
U=lab-maya
aws iam list-groups-for-user --user-name $U
aws iam list-access-keys --user-name $U
aws iam list-mfa-devices --user-name $U
# Fast stop: remove the console password immediately
aws iam delete-login-profile --user-name $U
# deactivate each key, then later clean up completely (see Clean up section)
```

If people are in Identity Center, you simply disable the user in the identity provider and access ends everywhere, which is one more reason to move off IAM users.

### Audit and monitoring

| Task | Command or place |
|---|---|
| Who has keys, passwords, MFA | `aws iam generate-credential-report` then `get-credential-report` |
| Unused credentials | IAM console, **Security recommendations**, or Access Analyzer unused access findings |
| Last activity for a user's permissions | IAM console, user, **Last Accessed** tab; or `generate-service-last-accessed-details` |
| Console sign-in events | CloudTrail `ConsoleLogin` events |
| Key creation alarms | EventBridge rule on `CreateAccessKey` |
| Config rules | `iam-user-mfa-enabled`, `iam-user-unused-credentials-check`, `access-keys-rotated`, `iam-user-no-policies-check` |

### Integration points

- **Organizations:** SCPs apply to IAM users too.
- **IAM Identity Center:** replaces most IAM users for humans.
- **Secrets Manager:** store third-party keys and rotate them.
- **CloudTrail:** logs each call with the user name.
- **Billing:** by default IAM users cannot see billing pages unless the account setting "IAM user and role access to billing" is enabled and a policy allows it.

### Pricing model

IAM users, groups and policies are **free**. You pay for what the users create. Watch for forgotten users with admin rights and old keys: they cost nothing on the bill but carry the highest risk.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `EntityAlreadyExists` creating a user | Names are unique and not case sensitive | Pick a new name |
| `LimitExceeded: Cannot exceed quota for AccessKeysPerUser: 2` | A user can have 2 keys | Delete or deactivate one |
| `DeleteConflict: Cannot delete entity, must delete login profile first` | Dependencies exist | Remove login profile, keys, MFA, group membership, policies, then the user |
| User cannot sign in | Wrong URL or account; password reset needed; no login profile | Use the correct account alias URL; check `get-login-profile` |
| Access denied for newly added policy | Eventual consistency | Wait and retry |
| `NoSuchEntity` | Typo or wrong account | `aws sts get-caller-identity` |
| User sees nothing in billing | Billing access for IAM is off, or no billing permission | Account owner enables IAM access to billing; attach billing policy |
| MFA code rejected | Phone clock drift | Resync time; use `resync-mfa-device` |

---

## 🔴 Level 3 - Architect: designing with it

### When IAM users are still the right tool

| Use case | Better option | If IAM user is unavoidable |
|---|---|---|
| People (console + CLI) | **Identity Center** | Tiny lab only; MFA; no keys |
| Apps on AWS | **Roles** | Never |
| CI/CD | **OIDC federation** to a role | Restricted user with keys in the CI secret store |
| On-premises server | **IAM Roles Anywhere** (certificate-based) or SSM Hybrid | Restricted keys with IP condition |
| Third-party SaaS | **Cross-account role + external ID** | Keys with strict policy and rotation |
| Break-glass | A small number of IAM users with hardware MFA, credentials sealed offline | This is a valid use |
| Legacy tools without SSO | Check for newer support | Service-specific credentials |

### Group design

```mermaid
flowchart TD
    A["all-staff<br/>self-service + MFA enforcement"]
    B["developers<br/>scoped to dev"]
    C["db-admins<br/>RDS and snapshots"]
    D["security-auditors<br/>SecurityAudit + ViewOnlyAccess"]
    E["billing<br/>cost viewers"]
    A --- B
    A --- C
    A --- D
    A --- E
```

Rules of thumb:

1. Name groups by **job function** (AWS provides managed policies for job functions such as `job-function/Billing`, `job-function/DatabaseAdministrator`).
2. Keep a base group (`all-staff`) with MFA and self-service rules, and add job groups on top.
3. Because groups cannot nest, you cannot do inheritance. Use more attachments (within the 10 managed policy limit) or switch to roles and permission sets.
4. Avoid groups for resource-specific access in big estates. That scales better with ABAC (tags) or roles per project.
5. Store membership in code (Terraform or CloudFormation) or sync from the IdP.

### Trade-offs

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| IAM user + group per person | Simple, no extra service | Long-term credentials, manual offboarding | One-account labs |
| Identity Center permission sets | SSO, temporary credentials, multi-account | Needs set-up; learning curve | Default for people |
| Shared IAM user | Cheap | No accountability | Never |
| Role-assumption by IAM users from a central account | Central identity, per-account roles | Users still have long-term credentials | Legacy multi-account estates (migrate off) |
| Break-glass IAM user | Works if the IdP is down | Must be guarded and tested | One per org, with alarms |

### Security architecture

- **MFA enforcement** through the policy shown earlier, plus hardware keys for admins.
- **IP and network conditions** on keys: `aws:SourceIp`, `aws:SourceVpc`, `aws:SourceVpce`, with the caveat that IP-based rules can break access via AWS services acting for you (use `aws:ViaAWSService` exceptions).
- **Tight permissions on credential management:** only security admins should have `iam:CreateAccessKey`, `iam:CreateUser`, `iam:AttachUserPolicy`, `iam:PutUserPolicy`, `iam:AddUserToGroup` (a user able to add themselves to the admin group is an admin). Protect high-privilege groups with SCPs or permission boundaries.
- **Permissions boundary on users** (and roles) created by delegated admins, so a delegated admin cannot create an identity more powerful than themselves.
- **Key hygiene automation:** a scheduled check (Config rule `access-keys-rotated` with 90 days) and an auto-disable function for keys older than N days, notifying the owner first.
- **Leaked-key response:** AWS may attach the `AWSCompromisedKeyQuarantine` policy if it detects a key exposed publicly. Respond by deactivating the key, reviewing CloudTrail for what it did, rotating it, and checking for new users or roles an attacker created.
- **Detect anomalies:** GuardDuty findings like `UnauthorizedAccess:IAMUser/...`.

### Scale limits and fixes

| Limit | Default | Fix |
|---|---|---|
| Users per account | Several thousand (check Service Quotas) | Do not use IAM users at scale; use Identity Center / federation |
| Groups per account | 300 (up to 500) | Fewer, job-based groups |
| Groups a user can join | 10 | Collapse groups; use roles and permission sets |
| Managed policies per group | 10 | Merge policies (watch the 6,144 character limit per policy) |
| Access keys per user | 2 | By design, for rotation |
| User name length | 64 characters | Short, consistent naming |

(Defaults can change. Confirm in Service Quotas and the IAM quotas page.)

### Naming and organization

- Use **paths** for large estates: `/engineering/` and `/contractors/` appear in the ARN (`arn:aws:iam::123456789012:user/engineering/maya`) and allow policies to target a whole path. Paths are fixed at creation.
- Suggested naming: user = work email prefix (`maya.lee`), group = job (`developers`), policy = `team-purpose` (`payments-readonly`).
- Tag users (`team`, `owner-manager`, `expires`) so access reviews and ABAC work.

### HA, DR and continuity

- IAM data is replicated to all Regions; sign-in works while changes depend on the IAM control plane. Keep **break-glass** access that does not depend on your IdP or on being able to create new IAM objects during an incident.
- Export IAM configuration as code. Test that you can rebuild groups and memberships in a new account.

### When NOT to use IAM users

- Humans in any organization of more than a handful of people.
- Any workload on AWS compute.
- Customers of your application (use Cognito or another customer identity system).

### Equivalents

| Cloud | People | Programs |
|---|---|---|
| AWS | IAM Identity Center users and groups (or legacy IAM users) | IAM roles |
| Google Cloud | Google accounts / Cloud Identity groups | Service accounts |
| Azure | Microsoft Entra ID users and groups | Managed identities, service principals |

On Google and Azure the central directory is the default. AWS grew from per-account users, which is why Identity Center was added later.

### Anti-patterns

- Admin users with access keys on laptops.
- Policies attached directly to users (no group).
- Users who are in 9 groups nobody understands.
- Keys unused for a year still active.
- Service accounts modeled as IAM users with passwords.
- "Temporary" contractor users with no expiry tag and no review.

---

## 🌍 Real-world example

**Story:** A 25-person company has 31 IAM users after three years. Seven belong to people who left, 14 have access keys, and nobody has MFA except the owner.

```mermaid
flowchart LR
    A["Audit: credential report"] --> B["Disable 7 ex-staff + 9 unused keys"]
    B --> C["Create groups by job + all-staff MFA policy"]
    C --> D["Move people to Identity Center"]
    D --> E["Replace app keys with roles; 2 left in Secrets Manager with rotation"]
    E --> F["Delete remaining human IAM users; keep 2 break-glass users"]
```

**Numbers and reasoning**

| Step | What they found or did | Why it mattered |
|---|---|---|
| Credential report | 31 users, 14 active keys, 6 keys older than 400 days, 30 users without MFA | The report is free and shows the risk list in minutes |
| Deactivate before delete | Set old keys Inactive, waited 2 weeks, nothing broke except one forgotten cron job, which they then moved to a role | Inactive is reversible |
| Groups by job | 5 groups replaced 31 custom attachments | Permissions can now be explained on one page |
| Identity Center | 25 staff moved over a weekend, MFA enforced by the IdP | Offboarding now takes one action in the IdP |
| End state | 2 IAM users (break-glass) with hardware MFA, alarm on their sign-in, 2 app keys instead of 14 | Key risk down by about 85%; the cost remained $0 |

---

## 🧹 Clean up

Delete in this order (a user cannot be deleted while it still has attached things).

```bash
# 1. The lab user
aws iam delete-login-profile --user-name lab-maya
# deactivate and delete any access keys:  aws iam list-access-keys --user-name lab-maya
# remove MFA if you added it (console: Security credentials, Remove) or:
#   aws iam list-mfa-devices --user-name lab-maya
aws iam remove-user-from-group --user-name lab-maya --group-name lab-readonly
aws iam remove-user-from-group --user-name lab-maya --group-name all-staff
aws iam delete-user --user-name lab-maya

# 2. The groups
aws iam detach-group-policy --group-name lab-readonly \
    --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
aws iam delete-group --group-name lab-readonly
aws iam detach-group-policy --group-name all-staff \
    --policy-arn arn:aws:iam::123456789012:policy/self-service-mfa
aws iam delete-group --group-name all-staff

# 3. The lab policy and password policy (optional)
aws iam delete-policy --policy-arn arn:aws:iam::123456789012:policy/self-service-mfa
aws iam delete-account-password-policy
```

If you created a virtual MFA device, also delete it (`aws iam delete-virtual-mfa-device --serial-number <arn>`) after deactivating it. IAM users cost nothing, but clean labs avoid confusion and risk.

---

## ⚠️ Common mistakes

| Mistake | Fix |
|---|---|
| Attaching policies to individual users | Attach to groups |
| Creating access keys for people "to use the CLI" | Use Identity Center and `aws sso login` |
| No MFA on console users | Enforce with a policy and hardware keys for admins |
| Giving a user `iam:*` and thinking it is only user management | `iam:*` can make anyone (including themselves) admin |
| Leaving keys active after an employee leaves | Offboarding checklist, and automation from HR events |
| Pasting access keys into chats or code | Use secrets stores; scan repositories (git secret scanning) |
| Forgetting groups cannot nest | Flatten groups or move to roles / permission sets |
| Sharing the console password | One user per person |
| Assuming password policy covers root | It applies only to IAM users |

---

## ✅ Check yourself

**Beginner**

1. What permissions does a brand new IAM user have?
2. Can a group contain another group?
3. How many access keys can one IAM user have, and why that number?

**Architect**

4. A user is in group A (Allow S3 read) and group B (Deny S3 read on bucket `secrets-123`). Can they read `secrets-123`?
5. How would you phase out IAM users for 200 engineers across 15 accounts?

<details>
<summary>Answers</summary>

1. None. Everything is denied until a policy allows it.
2. No. Groups hold only users.
3. Two, so you can rotate without downtime: create the second, switch applications, then delete the first.
4. No. An explicit Deny always overrides an Allow.
5. Connect Identity Center to the company IdP, create permission sets per job, assign groups to accounts, migrate people, move CLI usage to `aws sso login`, convert application keys to roles or OIDC federation, then use the credential report to confirm and delete the remaining users, keeping a minimal break-glass set.
</details>

---

## 🎤 Interview questions

<details>
<summary>1. What is the difference between an IAM user and a role?</summary>

A user has long-term credentials (password and/or access keys) tied to one identity. A role has no long-term credentials; it is assumed to get temporary ones, and it can be used by services, federated people or other accounts.
</details>

<details>
<summary>2. Why use groups?</summary>

To manage permissions by job function in one place. Adding or removing a user from a group changes their access without editing many policies, and audits are simpler.
</details>

<details>
<summary>3. How do you rotate an IAM access key without downtime?</summary>

Create the second key, update the application and verify it works, check last-used on the old key, set the old key Inactive, wait a safe period, then delete it.
</details>

<details>
<summary>4. How would you enforce MFA for IAM users?</summary>

Attach a policy to a group that denies all actions except the MFA self-service actions when `aws:MultiFactorAuthPresent` is false, and use hardware or passkey MFA for privileged users. Better: move people to Identity Center where the IdP enforces MFA.
</details>

<details>
<summary>5. What would you do if an access key was exposed on GitHub?</summary>

Deactivate the key immediately, check CloudTrail for what it did, review newly created users, roles and resources, rotate or delete the key, and remove it from Git history. Turn on secret scanning and consider that AWS may have already applied a quarantine policy.
</details>

<details>
<summary>6. How do you audit IAM users quickly?</summary>

Generate the credential report, find users without MFA, old passwords, keys older than 90 days and unused credentials, then use access last used information and Access Analyzer to remove what is not needed.
</details>

---

## 📚 Official docs

- [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [IAM and AWS STS quotas](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html)
- [What is IAM?](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

---

## 🔗 Related topics

- Previous: [012 IAM fundamentals](../012-iam-fundamentals/README.md)
- Next: [014 Roles and STS](../014-roles-and-sts/README.md)
- [015 Policies and JSON](../015-policies-and-json/README.md)
- [017 Identity Center (SSO)](../017-identity-center-sso/README.md)
- [018 Access keys and best practices](../018-access-keys-and-best-practices/README.md)
- [020 Access Analyzer and least privilege](../020-access-analyzer-and-least-privilege/README.md)
