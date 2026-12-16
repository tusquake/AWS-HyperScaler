# 067. EKS Security: IRSA and Pod Identity

> How to give one pod its own small set of AWS permissions (an IAM role) without sharing keys or the node's power. Two ways: IRSA (older, OIDC-based) and EKS Pod Identity (newer, simpler).

**Level:** 🟢 Beginner → 🟡 Practitioner → 🔴 Architect | **Time:** ~55 min | **Cost to practice:** roughly $0.10 per hour of EKS cluster plus a small node; IAM and Pod Identity are free (delete at the end)

> Region used in examples: **us-east-1**. Account id `123456789012` is a placeholder.

## 🧠 In plain English (real-world analogy)

Picture an **office building with a security desk**.

- Old way: every employee on a floor shares **one master key card** for the floor. If one person is careless, anyone can walk into any room on that floor.
- Better way: each employee gets **their own badge**, and the badge only opens the rooms they need.
- The badge is **short-lived**. It stops working after a few hours and is renewed automatically.
- The security desk (a trusted service) checks "is this really employee Maria from the Accounts team?" before it prints a badge.

| Analogy | AWS / Kubernetes term |
|---|---|
| Shared master key card for the floor | The node's IAM role (instance profile) |
| Individual badge | An IAM role mapped to one Kubernetes service account |
| The employee's ID proof | The pod's service account identity |
| Security desk | AWS STS (Security Token Service) with OIDC (IRSA) or the EKS Auth service (Pod Identity) |
| Badge that expires | Temporary credentials |
| The list of "who may get which badge" | IRSA: role trust policy. Pod Identity: association |

**Where the analogy breaks:** a person carries a badge in a pocket. A pod gets credentials through an environment variable and a token file or a local endpoint, so there is no physical badge to lose. But a **container is not a security boundary**: a pod that escapes onto the node can reach more than it should.

## 🤔 Why does this exist?

- Apps in pods call AWS APIs (read S3, write DynamoDB, publish to SNS). AWS wants signed requests with credentials.
- Putting **long-lived access keys** in a Secret or image is a leak waiting to happen.
- Using the **node role** gives every pod on the node the same permissions. One compromised pod gets everything.
- Teams need **least privilege per workload** and a clear audit trail of who did what.
- Security and platform teams want to **separate jobs**: IAM admins manage permissions, cluster admins manage pods.

## ⚡ In one minute

- Both IRSA and Pod Identity map a **Kubernetes service account** to an **IAM role**. Pods using that service account get temporary credentials for that role.
- **IRSA** (IAM Roles for Service Accounts) uses an **OIDC identity provider** per cluster and the `sts:AssumeRoleWithWebIdentity` call.
- **EKS Pod Identity** uses an **agent on each node** and a single trust principal `pods.eks.amazonaws.com`. No OIDC provider to create.
- AWS describes Pod Identity as the simpler method. Use it for new work on EC2 nodes. IRSA is still needed on **Fargate**, and where Pod Identity is not supported.
- Pod Identity needs the **EKS Pod Identity Agent** add-on (not needed with EKS Auto Mode).
- Pod Identity supports up to **5,000 associations per cluster**. A service account maps to **one role in the same account** as the cluster.
- Also lock down **IMDS** (the instance metadata endpoint) so pods cannot steal the node role.

## 📖 Words you'll see

| Word | Plain meaning |
|---|---|
| Service account (SA) | A Kubernetes identity for a pod. Not an AWS thing. |
| IAM role | An AWS identity with permissions that something can assume for a short time. |
| STS | Security Token Service. Hands out temporary credentials. |
| OIDC | OpenID Connect. A standard way for one system to vouch for an identity to another. |
| IRSA | IAM Roles for Service Accounts. Uses an OIDC provider for the cluster. |
| Pod Identity | EKS feature that associates a role with a service account without OIDC setup. |
| Association | The EKS record "role X belongs to SA Y in namespace Z of cluster C". |
| Trust policy | The role's "who may assume me" document. |
| Projected token | A short-lived signed token Kubernetes mounts into the pod as a file. |
| IMDS | Instance Metadata Service at `169.254.169.254`, which hands out the node role's credentials. |
| Access entry | EKS way to map an IAM principal to Kubernetes RBAC (who can use `kubectl`). Different from pod identity. |
| RBAC | Role-based access control inside Kubernetes. |
| Hop limit | IMDSv2 setting that limits how many network hops the metadata reply can travel. |

## 🟢 Level 1 - Beginner: the basics

### Two different questions

Security on EKS answers two separate questions. Do not mix them.

| Question | Answered by |
|---|---|
| Who may run `kubectl` against my cluster? (human to Kubernetes) | EKS **access entries** + Kubernetes RBAC |
| What may my pod do in AWS? (pod to AWS) | **IRSA** or **Pod Identity** (this topic) |

### The problem, shown

A pod needs to read one bucket.

```mermaid
flowchart LR
    subgraph Bad["Bad: node role shared by all pods"]
        P1["pod A (needs S3)"] --> N["Node role: S3 + DynamoDB + SQS + more"]
        P2["pod B (needs nothing)"] --> N
    end
    subgraph Good["Good: role per service account"]
        P3["pod A"] --> R1["Role: read my-bucket-123 only"]
        P4["pod B"] --> R2["No AWS role"]
    end
```

### How Pod Identity works (theory)

Parts:

1. **EKS Pod Identity Agent**: a DaemonSet (one pod per node). It listens on the link-local address `169.254.170.23` (port 80 and 2703).
2. **EKS Auth service** (an AWS service): checks the pod's identity and assumes the role for it.
3. **Association**: your instruction "service account `reader` in namespace `apps` gets role `my-reader-role`".
4. **AWS SDK**: reads two environment variables EKS injects and calls the agent for credentials.

Steps on a request:

1. You create an association. EKS remembers it.
2. A pod starts using service account `reader`. EKS webhook sees the association and adds environment variables (`AWS_CONTAINER_CREDENTIALS_FULL_URI`, `AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE`) plus a mounted token file.
3. Your code calls `s3.get_object(...)`. The SDK's default credential chain sees the container-credentials variables and asks the Pod Identity Agent, sending the token.
4. The agent calls the EKS Auth service (`AssumeRoleForPodIdentity`). EKS checks the token and the association, then returns temporary credentials for the role.
5. The SDK signs the S3 request with those credentials. CloudTrail records the role session with the cluster, namespace and service account as tags.

```mermaid
sequenceDiagram
    participant Pod as Pod (SA: reader)
    participant Agent as Pod Identity Agent (on node)
    participant Auth as EKS Auth service
    participant S3 as Amazon S3
    Pod->>Agent: get credentials (SA token)
    Agent->>Auth: AssumeRoleForPodIdentity
    Auth-->>Agent: temporary credentials for role
    Agent-->>Pod: credentials
    Pod->>S3: signed request
```

### How IRSA works (theory)

IRSA relies on **OIDC federation**.

1. Each EKS cluster has an **OIDC issuer URL**. You register that URL in IAM as an **OIDC identity provider**.
2. A role's **trust policy** says: "trust tokens from this OIDC provider, only when the subject (`sub`) equals `system:serviceaccount:apps:reader`".
3. You **annotate** the service account with `eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/my-reader-role`.
4. A webhook in the cluster injects a **projected token** file and env vars (`AWS_ROLE_ARN`, `AWS_WEB_IDENTITY_TOKEN_FILE`).
5. The SDK calls STS `AssumeRoleWithWebIdentity` directly with that token. STS verifies the token signature against the cluster's OIDC keys, checks the trust policy and returns credentials.

The key difference: with IRSA **each SDK in each pod** talks to STS. With Pod Identity the **agent** and the EKS Auth service do it.

### Side by side

| Topic | IRSA | EKS Pod Identity |
|---|---|---|
| Needs OIDC provider per cluster | Yes | No |
| Trust principal in role | Federated OIDC provider (per cluster) | `pods.eks.amazonaws.com` (same everywhere) |
| Where you configure | Service account annotation + IAM trust policy | EKS association (API / Console / CLI) |
| Works on Fargate | Yes | No |
| Works on Windows nodes | Yes | No |
| Works on EKS Anywhere / self-managed K8s | Yes (self-managed possible) | No, EKS on EC2 Linux only |
| Role reuse across clusters | Edit trust policy per cluster | One role, add an association per cluster |
| Extra component | None (webhook built in) | Pod Identity Agent add-on (not for Auto Mode) |
| Role trust updates | Edit IAM | None |
| Cross-account | Role in the same account as the cluster, then chain | Same account as cluster; chain with role assumption for others |

### First hands-on: Pod Identity for a pod that lists an S3 bucket

**Cost:** EKS cluster and node (reuse the one from earlier topics). IAM and Pod Identity are free. A bucket with one tiny object costs nearly nothing.

**Prereq:** a cluster named `my-cluster`, `kubectl` and `aws` CLI configured. Pick a bucket name that is globally unique, shown here as `my-bucket-123`.

**Step 1 - Install the agent add-on** (skip if Auto Mode):

Console: EKS -> your cluster -> Add-ons -> Get more add-ons -> **Amazon EKS Pod Identity Agent** -> Create.

```bash
aws eks create-addon --cluster-name my-cluster \
  --addon-name eks-pod-identity-agent --region us-east-1
kubectl get daemonset -n kube-system eks-pod-identity-agent
```

**Step 2 - Create the IAM role.** Trust policy file `trust.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "pods.eks.amazonaws.com" },
      "Action": ["sts:AssumeRole", "sts:TagSession"]
    }
  ]
}
```

```bash
aws iam create-role --role-name my-reader-role \
  --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name my-reader-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

(The read-only managed policy is broad. For real use write a custom policy limited to your bucket. See Level 3.)

**Step 3 - Create the association:**

```bash
kubectl create namespace apps
kubectl create serviceaccount reader -n apps

aws eks create-pod-identity-association \
  --cluster-name my-cluster \
  --namespace apps \
  --service-account reader \
  --role-arn arn:aws:iam::123456789012:role/my-reader-role \
  --region us-east-1
```

**Step 4 - Run a pod with that service account:**

```bash
kubectl run s3test -n apps --restart=Never \
  --image=public.ecr.aws/aws-cli/aws-cli:latest \
  --overrides='{"spec":{"serviceAccountName":"reader"}}' \
  --command -- aws s3 ls s3://my-bucket-123
kubectl logs -n apps s3test
```

**✅ You should see:** a listing of the objects in `my-bucket-123`.

Check the injected variables:

```bash
kubectl get pod s3test -n apps -o jsonpath='{.spec.containers[0].env}' | tr ',' '\n' | grep AWS_CONTAINER
```

You should see `AWS_CONTAINER_CREDENTIALS_FULL_URI` and `AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE`.

**What just happened?**

- You created a role that only the EKS Pod Identity service may assume.
- The association linked it to service account `reader` in namespace `apps`.
- The pod got injected env vars; the AWS CLI's default credential chain used them; no keys were stored anywhere.

## 🟡 Level 2 - Practitioner: using it for real

### IRSA setup, step by step

Use IRSA when you must run on **Fargate**, or you already have it everywhere.

```bash
# 1. Get the cluster's OIDC issuer
aws eks describe-cluster --name my-cluster \
  --query 'cluster.identity.oidc.issuer' --output text
# example: https://oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE

# 2. Register it in IAM (one time per cluster). With eksctl:
eksctl utils associate-iam-oidc-provider --cluster my-cluster --approve --region us-east-1
```

Role trust policy for IRSA (note the `sub` condition, it is what limits the role to one service account):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE:sub": "system:serviceaccount:apps:reader",
          "oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE:aud": "sts.amazonaws.com"
        }
      }
    }
  ]
}
```

Annotate the service account:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: reader
  namespace: apps
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/my-reader-role
```

**Common IRSA gotcha:** without the `sub` condition, **any** service account in the cluster could assume the role. Always set it.

### Scenario 1: a controller that needs a custom policy

The AWS Load Balancer Controller needs permissions to create load balancers. Steps:

1. Download its published IAM policy JSON from the controller's docs and create an IAM policy.
2. Create a role with the Pod Identity trust policy and attach the policy.
3. Create an association for service account `aws-load-balancer-controller` in `kube-system`.
4. Install the controller with its service account name set to match.

The same flow works for the EBS CSI driver (see [066-eks-storage](../066-eks-storage/README.md)), external-dns, Karpenter (see [068-eks-autoscaling-and-karpenter](../068-eks-autoscaling-and-karpenter/README.md)) and cluster add-ons.

### Scenario 2: same role across dev, test and prod clusters

With IRSA you edit the trust policy for every cluster, and it has a size limit. With Pod Identity you create **one role** and one association per cluster. Add **session tags**: EKS Pod Identity automatically adds tags such as `eks-cluster-name`, `kubernetes-namespace` and `kubernetes-service-account` to the session. You can use them in policy conditions, for example to say "an S3 prefix per namespace".

Example policy using a tag:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::my-bucket-123/${aws:PrincipalTag/kubernetes-namespace}/*"
    }
  ]
}
```

One policy, many namespaces, each confined to its own folder.

### Scenario 3: cross-account access

Pod Identity supports a role in the **cluster's account**. To reach another account, that role assumes a role in the other account (**role chaining**), or you configure a target role association where the feature is available. Check the current Pod Identity docs for the cross-account options before you design. Keep the chain short: chained sessions are limited to one hour.

### Locking down the node role and IMDS

Even with Pod Identity or IRSA, a pod can still call `http://169.254.169.254` and get the **node's role credentials** unless you block it.

| Control | Effect |
|---|---|
| IMDSv2 required (`HttpTokens: required`) | Needs a session token. Stops simple SSRF theft. |
| `HttpPutResponseHopLimit: 1` | Replies cannot reach containers using bridge networking. Pods on the pod network are blocked. |
| Node role with only what nodes need | `AmazonEKSWorkerNodePolicy`, `AmazonEC2ContainerRegistryPullOnly` (or ReadOnly), CNI policy |
| Network policy / host firewall | Block egress to `169.254.169.254` for app namespaces |

Pods with `hostNetwork: true` always have IMDS access. Avoid `hostNetwork` for app pods.

### Pod-level and cluster-level security checklist

| Area | Practice |
|---|---|
| Authentication to the cluster | Use EKS **access entries** with IAM principals; stop using the old `aws-auth` ConfigMap for new work |
| Kubernetes RBAC | Namespaced roles, no cluster-admin for apps |
| Pod Security Standards | Enforce `baseline` or `restricted` through Pod Security Admission labels on namespaces |
| Secrets | Enable envelope encryption of Kubernetes secrets with KMS; better, store secrets in Secrets Manager and read them at runtime |
| Network | Kubernetes NetworkPolicy (supported by the VPC CNI) and, if needed, security groups for pods |
| Images | Scan in ECR, pin versions, run as non-root, read-only root file system |
| Audit | Enable control plane logs (api, audit, authenticator) to CloudWatch Logs |
| Threat detection | GuardDuty EKS protection and runtime monitoring |

### Pricing model basics

- IRSA and Pod Identity are **free**. You pay for the cluster and nodes as usual.
- STS calls are free. CloudTrail management events are free for the first copy. Control plane logging costs CloudWatch ingestion.

### Monitoring and auditing

- **CloudTrail**: look for `AssumeRoleForPodIdentity` (Pod Identity) and `AssumeRoleWithWebIdentity` (IRSA). Calls made with the role show the session name.
- **IAM Access Analyzer** can generate a least-privilege policy from CloudTrail activity. See [020-access-analyzer-and-least-privilege](../../02-iam-and-identity/020-access-analyzer-and-least-privilege/README.md).
- Kubernetes audit logs show which service account a pod used.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Unable to locate credentials` in pod | Pod not using the associated service account, or the pod started before the association | Check `serviceAccountName`; restart the pod. Associations can take several seconds to apply |
| Pod uses the **node role** instead | SDK is too old or credential chain skips container credentials | Upgrade to a recent SDK version; do not hard-code a profile |
| `AccessDenied ... not authorized to perform sts:AssumeRole` | Trust policy missing `pods.eks.amazonaws.com` or missing `sts:TagSession` | Fix the trust policy |
| Pod Identity does nothing on Fargate | Not supported | Use IRSA on Fargate |
| IRSA: `InvalidIdentityToken` | OIDC provider not created, thumbprint or URL mismatch | Re-create the provider with the cluster's issuer URL |
| IRSA: `Not authorized to perform sts:AssumeRoleWithWebIdentity` | `sub` or `aud` condition does not match namespace and service account | Fix the condition string |
| Timeouts reaching `169.254.170.23` | Proxy in the way, or agent not running | Add the address to `NO_PROXY`; check the DaemonSet |
| New role permission not working | IAM change is eventually consistent | Wait a few seconds and retry |

## 🔴 Level 3 - Architect: designing with it

### Design patterns

1. **One role per workload.** Name roles after the app (`orders-api-prod`), attach a tight custom policy, and create the association from your IaC.
2. **Permissions in IaC, one source of truth.** Create role + policy + association in the same Terraform/CDK stack as the app, so deleting the app deletes its access.
3. **Namespace-scoped data using session tags.** Use `${aws:PrincipalTag/kubernetes-namespace}` in resource paths for multi-tenant clusters.
4. **Platform "paved road".** A Helm chart or module that takes `serviceAccount.name` and `policyDocument` and creates the role and association automatically.
5. **Defence in depth.** Pod identity + IMDSv2 hop limit 1 + NetworkPolicy + least-privilege node role + GuardDuty.

### Trade-off table

| Option | Pros | Cons | Choose when |
|---|---|---|---|
| Pod Identity | No OIDC setup, reusable roles, session tags, scales better, clear separation of duties | EC2 Linux nodes only, same-account role, needs agent add-on | New clusters on EC2 or Auto Mode |
| IRSA | Works on Fargate, Windows, EKS Anywhere; mature | One OIDC provider per cluster, trust policy edits per cluster, 100-ish OIDC providers per account limit pressure | Fargate, existing estates, non-EKS clusters |
| Node role for everything | Zero setup | Every pod shares permissions; blast radius is the node | Never for apps. Only for node-level needs (pull images, CNI) |
| Static access keys in Secrets | Works anywhere | Long-lived, leak-prone, rotation burden | Avoid. Last resort for external systems |
| IAM Roles Anywhere | For workloads outside AWS | Needs a certificate authority | Non-AWS clusters calling AWS |

### Failure modes and limits

- **Pod Identity Agent down on a node:** pods on that node lose new credentials once cached ones expire. Run the add-on version recommended for your cluster; watch the DaemonSet health.
- **Association delays:** associations are eventually consistent (seconds). Do not create them in a hot path.
- **STS throttling:** IRSA means many SDK clients calling STS; large fleets can hit STS limits. Pod Identity reduces per-pod load by centralising through the agent and service.
- **Limits:** 5,000 Pod Identity associations per cluster. One role per service account. IAM role trust policy size is limited (a reason IRSA across many clusters becomes painful).
- **Credential lifetime:** credentials are short-lived and refreshed by the SDK. Make sure your SDK supports refresh for long-running jobs.
- **Minimum SDK versions:** older SDKs may not support container credentials with the new variables. Check the Pod Identity minimum SDK page.

### Security design notes

- **Separate duties:** IAM admins own roles/policies. Platform team owns associations. Use SCPs or permission boundaries to cap what a workload role may ever do. See [016-permissions-boundaries-and-scps](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md).
- **Confused deputy:** for cross-account chaining use `sts:ExternalId` or source conditions where the pattern applies.
- **Containers are not a security boundary.** Pods on one node share a kernel. For hostile multi-tenancy, separate node groups per tenant or separate clusters or accounts.
- **Audit by tag:** the session tags let you search CloudTrail for everything one service account did.
- **Break-glass:** keep a human admin path via IAM Identity Center and EKS access entries. See [017-identity-center-sso](../../02-iam-and-identity/017-identity-center-sso/README.md).

### Networking

- The Pod Identity Agent uses `hostNetwork` and ports 80 and 2703 on `169.254.170.23` (IPv4) or `[fd00:ec2::23]` (IPv6). Do not let something else on the node use those ports.
- Pods using proxies must bypass them for that link-local address.
- With **security groups for pods**, follow the VPC CNI settings called out in the Pod Identity docs.
- Pods in private subnets reach STS and S3 through NAT or **VPC endpoints**. Use interface endpoints for `sts` and the EKS Auth service to avoid public routing where required. See [030-privatelink-and-vpc-endpoints](../../03-networking-vpc/030-privatelink-and-vpc-endpoints/README.md).

### Cost levers

Identity is free. Related costs: NAT gateway data for STS/S3 calls (use gateway endpoint for S3), CloudTrail data events if you enable them, CloudWatch Logs for audit logs (set retention).

### Migrating from IRSA to Pod Identity

1. Install the Pod Identity Agent add-on.
2. Edit each role trust policy to **add** the `pods.eks.amazonaws.com` principal (keep the OIDC statement during migration).
3. Create associations for each service account.
4. Roll the pods. If both are configured, the SDK uses Pod Identity credentials first (confirm in a test namespace).
5. Remove the annotations and the old trust statements once verified.

### When NOT to use Pod Identity

- Pods on Fargate or Windows nodes.
- Clusters that are not EKS (self-managed, EKS Anywhere).
- You need the pod to assume a role in a different account directly with no chain and the current docs do not cover it.

### Alternatives and cloud equivalents

| AWS | GCP | Azure |
|---|---|---|
| EKS Pod Identity / IRSA | GKE Workload Identity Federation | AKS Workload Identity (Microsoft Entra) |
| Node role | Node service account | Kubelet managed identity |
| STS temporary credentials | Short-lived access tokens | Entra tokens |

### Anti-patterns

- One shared role for all pods in the cluster.
- IRSA trust policy without `sub` condition.
- Giving `AdministratorAccess` or `s3:*` on `*` to an app role.
- Leaving IMDS open with hop limit 2 on application nodes.
- Putting access keys in a ConfigMap or environment variable.
- Using the node role for the Load Balancer Controller "to save time".

## 🌍 Real-world example

**Story:** a data team runs 12 microservices on one EKS cluster across dev, test and prod. At first all pods used the node role with `s3:*` and `dynamodb:*`. A security review found that a bug in a thumbnail service (SSRF to IMDS) could have exposed every table.

**Fix:**

1. Move to Pod Identity. One role per service, 12 roles total, each with a custom policy that names its own bucket prefix or table.
2. The `orders` service role allows `dynamodb:PutItem`, `GetItem`, `Query` on one table ARN, nothing else.
3. IMDSv2 required, hop limit 1, node role trimmed to the three managed node policies.
4. The same 12 roles are reused in the three clusters by adding 3 associations each (36 associations, far below the 5,000 cap). Before this, IRSA would have meant editing trust policies in every cluster.
5. CloudTrail search by service-account tag proves in an audit which service touched what.

```mermaid
flowchart LR
    T["thumbnail pod (SA: thumb)"] --> A["Pod Identity Agent"]
    A --> E["EKS Auth"]
    E --> R["role thumb-prod: s3 Get/Put on images/ prefix"]
    R --> S3["S3 bucket"]
    T -. "IMDS blocked" .-> X["node role (not reachable)"]
```

**Result:** blast radius of a compromised pod dropped from "whole account data stores" to "one prefix". Effort was about two days of IaC work and no recurring cost.

## 🧹 Clean up

```bash
kubectl delete pod s3test -n apps
kubectl delete serviceaccount reader -n apps
kubectl delete namespace apps

# list then delete the association
aws eks list-pod-identity-associations --cluster-name my-cluster --region us-east-1
aws eks delete-pod-identity-association --cluster-name my-cluster \
  --association-id a-0123456789abcdef0 --region us-east-1

aws iam detach-role-policy --role-name my-reader-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam delete-role --role-name my-reader-role

# optional if you installed it only for this lab
aws eks delete-addon --cluster-name my-cluster --addon-name eks-pod-identity-agent
```

Remove the test bucket object and bucket if you created them. Delete the cluster if it was only for practice.

## ⚠️ Common mistakes

1. **Using the node role** for app permissions.
2. **Forgetting `sts:TagSession`** in the Pod Identity trust policy.
3. **IRSA trust without `sub`**, letting any service account assume the role.
4. **Expecting Pod Identity on Fargate.** Use IRSA there.
5. **Hard-coding credentials or profile** in the app so the SDK never uses the injected ones.
6. **Old SDK** that ignores container credentials.
7. **Not restarting pods** after creating the association.
8. **Overly broad managed policies** (`AmazonS3FullAccess`) for convenience.
9. **IMDS left open** to pods.

## ✅ Check yourself

**Beginner**

1. Why is it risky for all pods to use the node's IAM role?
2. What two things does a Pod Identity association connect?
3. What is the trust principal in a Pod Identity role?

<details><summary>Answers</summary>

1. Every pod gets the same permissions, so one compromised pod can use all of them.
2. A Kubernetes service account (in a namespace of a cluster) and an IAM role.
3. `pods.eks.amazonaws.com`, with actions `sts:AssumeRole` and `sts:TagSession`.

</details>

**Architect**

4. You run 40 clusters and one app role. Compare the effort of IRSA and Pod Identity.
5. A tenant namespace must only reach its own S3 prefix with a single shared policy. How?

<details><summary>Answers</summary>

4. IRSA needs an OIDC provider per cluster and a trust policy entry per cluster (with size limits). Pod Identity needs one role with a fixed trust principal plus one association per cluster, easily automated.
5. Use a policy resource such as `arn:aws:s3:::bucket/${aws:PrincipalTag/kubernetes-namespace}/*` with Pod Identity session tags.

</details>

## 🎤 Interview questions

<details><summary>1. IRSA vs Pod Identity?</summary>
Both map a service account to an IAM role. IRSA uses the cluster's OIDC provider and `AssumeRoleWithWebIdentity`, and works on Fargate. Pod Identity uses a node agent and the EKS Auth service with one trust principal, is simpler to manage across clusters, but supports only Linux EC2 nodes.
</details>

<details><summary>2. How do pods get credentials without keys?</summary>
EKS injects environment variables and a token. The SDK's default credential chain exchanges that for temporary role credentials from the agent (Pod Identity) or STS (IRSA).
</details>

<details><summary>3. How do you stop pods from using the node role?</summary>
Require IMDSv2 with hop limit 1, avoid hostNetwork, block the metadata IP with network policy, and keep the node role minimal.
</details>

<details><summary>4. How do you audit what a pod did in AWS?</summary>
CloudTrail shows role sessions; Pod Identity adds cluster, namespace and service account session tags. Combine with Kubernetes audit logs.
</details>

<details><summary>5. What is the difference between EKS access entries and Pod Identity?</summary>
Access entries decide which IAM principals can call the Kubernetes API (kubectl). Pod Identity decides which AWS permissions a running pod has.
</details>

## 📚 Official docs

- [Learn how EKS Pod Identity grants pods access to AWS services](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)
- [Scale cluster compute with Karpenter and Cluster Autoscaler](https://docs.aws.amazon.com/eks/latest/userguide/autoscaling.html)

## 🔗 Related topics

- Previous: [066-eks-storage](../066-eks-storage/README.md)
- Next: [068-eks-autoscaling-and-karpenter](../068-eks-autoscaling-and-karpenter/README.md)
- Related: [014-roles-and-sts](../../02-iam-and-identity/014-roles-and-sts/README.md), [016-permissions-boundaries-and-scps](../../02-iam-and-identity/016-permissions-boundaries-and-scps/README.md), [063-eks-overview-and-architecture](../063-eks-overview-and-architecture/README.md), [097-secrets-manager-and-parameter-store](../../11-security/097-secrets-manager-and-parameter-store/README.md)
