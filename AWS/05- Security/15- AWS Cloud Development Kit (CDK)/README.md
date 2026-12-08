# README

## Overview

AWS Cloud Development Kit (CDK) is an infrastructure-as-code framework for defining AWS resources using familiar programming languages such as Python, TypeScript, Java, and C#.

This directory focuses on the security and operational aspects of CDK, particularly the infrastructure and permissions required to bootstrap and deploy CDK applications safely.

CDK deployments involve more than synthesizing CloudFormation templates. They require asset publishing, IAM role assumption, CloudFormation execution permissions, and controlled access to deployment environments. Understanding these components is essential for building secure multi-account deployment pipelines.

The documentation covers CDK bootstrap resources, IAM permissions, deployment trust relationships, and production security practices.

## Documentation Index

| File | Description |
|---|---|
| [01- CDK Bootstrap Resources and Permissions.md](./01-%20CDK%20Bootstrap%20Resources%20and%20Permissions.md) | Explains CDK bootstrap infrastructure, IAM roles, trust relationships, execution policies, cross-account deployment, CI/CD integration, and bootstrap security. |

## Recommended Learning Path

Follow this sequence to understand the security model behind CDK deployments.

```mermaid
flowchart TD
    A["CDK Deployment Architecture"] --> B["Bootstrap Resources"]
    B --> C["Bootstrap IAM Roles"]
    C --> D["Trust Relationships"]
    D --> E["CloudFormation Execution Permissions"]
    E --> F["Secure CI/CD Integration"]
    F --> G["Multi-Account Deployment Security"]
    G --> H["Production Operations"]
```

1. Understand why CDK bootstrapping is required.
2. Identify the resources created by the modern bootstrap template.
3. Understand the responsibilities of each bootstrap IAM role.
4. Learn how trust policies and permission policies work together.
5. Configure least-privilege CloudFormation execution permissions.
6. Apply secure role assumption in CI/CD pipelines.
7. Manage bootstrap infrastructure across multiple AWS accounts and Regions.

## Core Concepts

### CDK Bootstrap Infrastructure

Bootstrapping prepares an AWS account and Region for CDK deployments.

The modern bootstrap stack typically provisions:

- An S3 bucket for file assets.
- An ECR repository for Docker image assets.
- IAM roles for deployment, publishing, and lookups.
- A CloudFormation execution role.
- A bootstrap version parameter in Systems Manager Parameter Store.

Bootstrap infrastructure is shared by application stacks deployed into the same environment.

### Bootstrap IAM Roles

The modern bootstrap architecture separates deployment responsibilities.

| Role | Responsibility |
|---|---|
| Deployment action role | Initiates CloudFormation deployments |
| File publishing role | Uploads file assets to S3 |
| Image publishing role | Publishes Docker images to ECR |
| Lookup role | Performs CDK environment lookups |
| CloudFormation execution role | Creates, updates, and deletes application resources |

Role separation helps enforce least privilege and reduces the permissions required by individual deployment operations.

### Trust Relationships

Trust policies determine which identities can assume bootstrap roles.

For cross-account deployments, the source deployment identity must be authorized to assume the target account's bootstrap roles.

Secure trust configuration should restrict access to approved deployment principals rather than unnecessarily trusting broad sets of identities.

### CloudFormation Execution Permissions

The CloudFormation execution role is a critical security boundary.

Its permissions determine which AWS resources CloudFormation can manage during application deployments.

Production environments should use controlled execution policies, permission boundaries where appropriate, and review processes for IAM privilege changes.

### CI/CD Deployment Security

A production deployment pipeline should use temporary credentials through OIDC or an approved federation mechanism.

A secure deployment architecture separates:

- CI/CD authentication.
- Source deployment identity.
- Target bootstrap role assumption.
- Asset publishing.
- CloudFormation execution.

This separation improves auditability and limits the impact of compromised deployment credentials.

## Bootstrap Deployment Architecture

The following diagram illustrates how a CI/CD pipeline interacts with CDK bootstrap resources and CloudFormation.

```mermaid
flowchart TB
    subgraph CI["CI/CD Environment"]
        Runner["Deployment Runner"]
        Identity["Federated Deployment Identity"]
        CLI["CDK CLI"]
    end

    subgraph AWS["Target AWS Account and Region"]
        subgraph Bootstrap["CDK Bootstrap Stack"]
            Deploy["Deployment Action Role"]
            File["File Publishing Role"]
            Image["Image Publishing Role"]
            Lookup["Lookup Role"]
            S3["S3 Asset Bucket"]
            ECR["ECR Repository"]
            Exec["CloudFormation Execution Role"]
        end

        CFN["AWS CloudFormation"]
        Resources["Application Resources"]
    end

    Runner --> Identity
    Identity --> CLI
    CLI --> Deploy
    CLI --> File
    CLI --> Image
    CLI --> Lookup
    File --> S3
    Image --> ECR
    Deploy --> CFN
    CFN --> Exec
    Exec --> Resources
```

## Production Security Considerations

| Area | Engineering recommendation |
|---|---|
| Authentication | Use OIDC or another approved federation mechanism |
| IAM trust | Trust only approved deployment identities |
| Execution permissions | Apply least-privilege CloudFormation execution policies |
| Permission boundaries | Restrict the maximum permissions of application-created IAM roles where appropriate |
| Asset storage | Protect the bootstrap S3 bucket and ECR repository |
| Encryption | Use appropriate encryption and tightly controlled KMS keys |
| Multi-account deployment | Bootstrap each target account and Region |
| Bootstrap upgrades | Review template, IAM, and trust changes before deployment |
| Monitoring | Audit role assumptions and bootstrap resource modifications |
| Disaster recovery | Preserve bootstrap configuration and required deployment assets |

## Common Mistakes

| Mistake | Recommended approach |
|---|---|
| Deploying without bootstrapping | Bootstrap every target account-Region environment |
| Using unrestricted execution policies | Define permissions based on application resource requirements |
| Trusting entire accounts unnecessarily | Restrict trust to approved deployment roles |
| Confusing publishing and execution roles | Understand the responsibilities of each bootstrap role |
| Using long-lived CI/CD credentials | Use temporary credentials and federation |
| Manually modifying bootstrap resources | Manage changes through reviewed bootstrap templates |
| Ignoring bootstrap version compatibility | Validate and upgrade bootstrap environments deliberately |
| Deleting deployment assets prematurely | Preserve assets required for active deployments and rollback |

## Backend Engineering Use Cases

CDK bootstrap security is particularly relevant to backend infrastructure managed through automated deployment pipelines.

Typical use cases include:

- Deploying Django and FastAPI services to ECS, EKS, or Lambda.
- Publishing container images to ECR.
- Deploying serverless APIs and event-driven microservices.
- Managing S3, SQS, SNS, EventBridge, and DynamoDB infrastructure.
- Provisioning VPCs, IAM roles, security groups, and networking resources.
- Deploying infrastructure across development, staging, and production accounts.
- Enforcing controlled IAM permissions through CI/CD pipelines.

## Operational Checklist

Use this checklist when preparing or reviewing a CDK deployment environment.

- [ ] Confirm the target AWS account and Region.
- [ ] Bootstrap the environment using the intended CDK configuration.
- [ ] Verify the deployed bootstrap version.
- [ ] Inspect bootstrap IAM roles and trust policies.
- [ ] Review CloudFormation execution permissions.
- [ ] Confirm asset bucket and ECR repository access.
- [ ] Validate KMS permissions when customer-managed keys are used.
- [ ] Configure short-lived CI/CD credentials.
- [ ] Restrict cross-account role assumption.
- [ ] Review synthesized templates for unexpected IAM permissions.
- [ ] Enable appropriate CloudTrail and CloudWatch monitoring.
- [ ] Preserve bootstrap configuration and required deployment assets.

## Key Takeaways

- CDK bootstrapping creates the shared infrastructure required for asset publishing and CloudFormation deployments.
- Bootstrap IAM roles separate deployment, publishing, lookup, and resource execution responsibilities.
- CloudFormation execution permissions are a critical security boundary and should follow least-privilege principles.
- Secure multi-account deployments require explicit trust relationships and short-lived CI/CD credentials.
- Bootstrap resources, permissions, and upgrades should be managed as controlled infrastructure changes.