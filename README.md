<img width="1400" height="691" alt="1_Eb_SGByDs5gK0DLjP7X-gw" src="https://github.com/user-attachments/assets/e8ff92a8-ddc0-476c-8355-d94d0c71e6a1" />

# AWS Hyperscaler Learning Hub ☁️

A beginner-to-architect guide to Amazon Web Services, written for people starting from zero. It is the sibling of the [GCP Hyperscaler Learning Hub](https://github.com/tusquake/GCP-HyperScaler) and uses the same format.

## How every topic is taught

Each topic has three levels, so you can stop when you have what you need:

- 🟢 **Beginner**: a real-world analogy, plain words and a first hands-on.
- 🟡 **Practitioner**: real scenarios, configuration, pricing basics and troubleshooting.
- 🔴 **Architect**: design patterns, trade-offs, high availability, security, cost and when not to use the service.

Plus a real-world example, clean-up steps, common mistakes, check-yourself questions and interview questions.

## Status

17 of 134 topics are written so far. The rest are marked _coming soon_ and are being added.

## Free-tier safety

Hands-on labs say what they cost and end with a clean-up. Set up a budget alert before you start (topic 008 explains how).

## Curriculum

### Section 01: AWS Fundamentals
- **[001. What is AWS?](01-aws-fundamentals/001-what-is-aws/README.md)** - Amazon Web Services (AWS) is a huge menu of rented computing services (servers, storage, databases, networks, AI) that you use over the internet and pay for only while you use them.
- **[002. Why AWS is used](01-aws-fundamentals/002-why-aws-is-used/README.md)** - The real reasons companies pick AWS (speed, scale, reach, breadth, pricing options) and the honest cases where it is not the best choice.
- **[003. Cloud Computing Fundamentals](01-aws-fundamentals/003-cloud-computing-fundamentals/README.md)** - Cloud computing means renting IT resources (servers, storage, databases) over the internet on demand and paying for what you use. This topic explains the core ideas behind every AWS service.
- **[004. Global Infrastructure: Regions and Availability Zones](01-aws-fundamentals/004-global-infrastructure-regions-and-azs/README.md)** - AWS is built from Regions (geographic areas), each made of several isolated Availability Zones. You choose where your resources live, and spreading across zones is how you survive failures.
- **[005. Setup: Free Account and Free Tier](01-aws-fundamentals/005-setup-free-account-and-free-tier/README.md)** - How to open a safe AWS account, lock the root user, understand the Free Tier plans (free plan vs paid plan, credits, always-free), and set alerts so practice never surprises you.
- 006. Console Cli And Cloudshell - _coming soon_
- **[007. AWS Accounts and Organizations](01-aws-fundamentals/007-accounts-and-organizations/README.md)** - An AWS account is the basic container for resources, billing and security. AWS Organizations groups many accounts under one roof with shared billing, guardrails and central control.
- 008. Billing And Cost Basics - _coming soon_
- 009. Shared Responsibility Model - _coming soon_
- **[010. Service Quotas and Limits](01-aws-fundamentals/010-service-quotas-and-limits/README.md)** - Service quotas are the built-in caps AWS puts on your account (how many VPCs, vCPUs, roles and so on). Learn to see them, watch them and raise them before they block a launch.
- **[011. Tags, ARNs and Naming](01-aws-fundamentals/011-tags-arns-and-naming/README.md)** - ARNs are the unique address of every AWS resource, tags are sticky labels you attach to them, and naming rules keep both tidy. You use all three daily for permissions, cost reports and automation.

### Section 02: IAM & Identity
- **[012. IAM Fundamentals](02-iam-and-identity/012-iam-fundamentals/README.md)** - IAM (Identity and Access Management) decides who can sign in to your AWS account and what they are allowed to do. Every AWS request passes through it, so you learn it first.
- **[013. IAM Users and Groups](02-iam-and-identity/013-users-and-groups/README.md)** - An IAM user is a named identity with its own sign-in or access keys, and a group is a folder of users that share permissions. Learn them to understand legacy accounts and to do clean, safe setup.
- 014. Roles And Sts - _coming soon_
- 015. Policies And Json - _coming soon_
- **[016. Permissions Boundaries and SCPs](02-iam-and-identity/016-permissions-boundaries-and-scps/README.md)** - Permissions boundaries and Service Control Policies (SCPs) are guardrails that set the maximum permissions an identity or a whole account can ever have, no matter what other policies say.
- **[017. IAM Identity Center (SSO)](02-iam-and-identity/017-identity-center-sso/README.md)** - IAM Identity Center is the recommended way for people to sign in once and get temporary access to many AWS accounts and applications, using permission sets instead of IAM users.
- **[018. Access Keys and Best Practices](02-iam-and-identity/018-access-keys-and-best-practices/README.md)** - Access keys are long-lived passwords for programs. They are the number one way AWS accounts get breached, so learn how they work, how to avoid them, and how to handle the ones you cannot avoid.
- 019. Cross Account Access - _coming soon_
- 020. Access Analyzer And Least Privilege - _coming soon_

### Section 03: Networking / VPC
- 021. Vpc - _coming soon_
- **[022. Subnets, Route Tables and Gateways](03-networking-vpc/022-subnets-route-tables-and-gateways/README.md)** - Subnets slice your VPC into rooms, route tables are the road signs that say where traffic goes, and gateways are the doors to the internet or other networks.
- **[023. Security Groups and Network ACLs](03-networking-vpc/023-security-groups-and-nacls/README.md)** - Security groups and network ACLs are AWS's two built-in firewalls: security groups guard each server, network ACLs guard each subnet.
- **[024. NAT Gateway](03-networking-vpc/024-nat-gateway/README.md)** - A NAT gateway lets servers in a private subnet start connections to the internet (updates, APIs) while keeping the internet from starting connections back to them.
- **[025. Route 53](03-networking-vpc/025-route53/README.md)** - Route 53 is AWS's DNS service: it turns names like www.example.com into IP addresses, routes users to the best endpoint, checks health, and can register domains.
- 026. Elastic Load Balancing - _coming soon_
- 027. Cloudfront And Global Accelerator - _coming soon_
- 028. Vpc Peering - _coming soon_
- 029. Transit Gateway - _coming soon_
- 030. Privatelink And Vpc Endpoints - _coming soon_
- 031. Site To Site Vpn - _coming soon_
- 032. Direct Connect - _coming soon_
- 033. Vpc Flow Logs And Reachability Analyzer - _coming soon_

### Section 04: Compute
- 034. Ec2 - _coming soon_
- 035. Instance Types And Purchasing Options - _coming soon_
- 036. Amis And User Data - _coming soon_
- 037. Ebs Volumes - _coming soon_
- 038. Ebs Snapshots - _coming soon_
- 039. Ssm Session Manager - _coming soon_
- 040. Launch Templates - _coming soon_
- 041. Auto Scaling Groups - _coming soon_
- 042. Elastic Beanstalk - _coming soon_
- 043. Aws Batch - _coming soon_

### Section 05: Storage & Databases
- 044. S3 - _coming soon_
- 045. S3 Storage Classes - _coming soon_
- 046. S3 Lifecycle And Versioning - _coming soon_
- 047. S3 Security And Encryption - _coming soon_
- 048. S3 Replication And Performance - _coming soon_
- 049. Efs And Fsx - _coming soon_
- 050. Datasync And Transfer Family - _coming soon_
- 051. Aws Backup - _coming soon_
- 052. Choosing A Database - _coming soon_
- 053. Rds - _coming soon_
- 054. Aurora - _coming soon_
- 055. Dynamodb - _coming soon_
- 056. Elasticache And Memorydb - _coming soon_
- 057. Specialty Databases - _coming soon_
- 058. Database Migration Service - _coming soon_

### Section 06: Containers & Kubernetes (ECS, EKS)
- 059. Container Fundamentals - _coming soon_
- 060. Ecr - _coming soon_
- 061. Ecs Overview - _coming soon_
- 062. Ecs On Fargate - _coming soon_
- 063. Eks Overview And Architecture - _coming soon_
- 064. Eks Node Groups And Fargate - _coming soon_
- 065. Eks Networking And Ingress - _coming soon_
- 066. Eks Storage - _coming soon_
- 067. Eks Security Irsa And Pod Identity - _coming soon_
- 068. Eks Autoscaling And Karpenter - _coming soon_
- 069. Ecs Vs Eks Vs App Runner - _coming soon_

### Section 07: Serverless & Event-Driven
- 070. Lambda Basics - _coming soon_
- 071. Lambda Advanced - _coming soon_
- 072. Api Gateway - _coming soon_
- 073. Step Functions - _coming soon_
- 074. Eventbridge - _coming soon_
- 075. Sqs - _coming soon_
- 076. Sns - _coming soon_
- 077. Kinesis Streams - _coming soon_
- 078. Event Driven Architectures - _coming soon_

### Section 08: Infrastructure as Code
- 079. Cloudformation - _coming soon_
- 080. Cdk - _coming soon_
- 081. Terraform On Aws - _coming soon_
- 082. Sam And Other Iac Options - _coming soon_

### Section 09: CI/CD
- 083. Cicd Concepts - _coming soon_
- 084. Codebuild - _coming soon_
- 085. Codepipeline And Codedeploy - _coming soon_
- 086. Github Actions With Oidc - _coming soon_
- 087. Deploy To Ecs And Eks - _coming soon_

### Section 10: Observability
- 088. Cloudwatch Metrics And Dashboards - _coming soon_
- 089. Cloudwatch Logs And Insights - _coming soon_
- 090. Cloudwatch Alarms - _coming soon_
- 091. Xray And Tracing - _coming soon_
- 092. Cloudtrail - _coming soon_
- 093. Aws Config - _coming soon_
- 094. Synthetics And Canaries - _coming soon_
- 095. Managed Prometheus Grafana And Opentelemetry - _coming soon_

### Section 11: Security
- 096. Kms - _coming soon_
- 097. Secrets Manager And Parameter Store - _coming soon_
- 098. Acm Certificates - _coming soon_
- 099. Waf And Shield - _coming soon_
- 100. Guardduty And Security Hub - _coming soon_
- 101. Inspector And Macie - _coming soon_
- 102. Network Firewall - _coming soon_
- 103. Cognito - _coming soon_

### Section 12: Cost Management
- 104. Cost Explorer And Cur - _coming soon_
- 105. Budgets And Alerts - _coming soon_
- 106. Savings Plans And Reserved Instances - _coming soon_
- 107. Cost Optimization And Compute Optimizer - _coming soon_

### Section 13: Data & Analytics
- 108. Athena And Glue - _coming soon_
- 109. Redshift - _coming soon_
- 110. Emr - _coming soon_
- 111. Kinesis Firehose And Msk - _coming soon_
- 112. Lake Formation - _coming soon_
- 113. Quicksight - _coming soon_
- 114. Opensearch - _coming soon_
- 115. Data Platform Architectures - _coming soon_

### Section 14: Reliability Engineering
- 116. Sli Slo Sla And Error Budgets - _coming soon_
- 117. Incident Management - _coming soon_
- 118. Disaster Recovery - _coming soon_
- 119. Chaos Engineering With Fis - _coming soon_
- 120. Resilience Hub And Backup Strategy - _coming soon_

### Section 15: AI & Machine Learning
- 121. Sagemaker Overview - _coming soon_
- 122. Bedrock And Generative Ai - _coming soon_
- 123. Rag With Bedrock Knowledge Bases - _coming soon_
- 124. Ml Pipelines And Mlops - _coming soon_
- 125. Pretrained Ai Services - _coming soon_

### Section 16: Architecture & Migration
- 126. Well Architected Framework - _coming soon_
- 127. Choosing Compute And Services - _coming soon_
- 128. Landing Zone And Multi Account Strategy - _coming soon_
- 129. High Availability And Multi Region - _coming soon_
- 130. Hybrid And Multicloud - _coming soon_
- 131. Migration Strategies - _coming soon_
- 132. Reference Architectures - _coming soon_
- 133. Service Mapping Aws Gcp Azure - _coming soon_
- 134. Certification Roadmap - _coming soon_
