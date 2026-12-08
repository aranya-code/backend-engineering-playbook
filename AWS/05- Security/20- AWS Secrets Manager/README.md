# README

## Overview

AWS Secrets Manager is a managed service for storing, retrieving, rotating, and controlling access to application secrets such as database credentials, API keys, OAuth client secrets, and third-party service tokens.

It centralizes secret storage and access management, reducing the need to embed credentials in application code, container images, configuration files, or deployment pipelines.

In production backend systems, Secrets Manager typically integrates with:

- IAM roles for workload-level access control.
- AWS KMS for encryption at rest.
- Lambda for automated secret rotation.
- ECS, EKS, and Lambda for workload integration.
- CloudTrail and CloudWatch for auditing and monitoring.
- VPC endpoints for private network access.
- CI/CD pipelines for controlled deployment-time configuration.

This folder focuses on IAM authorization, workload access, resource policies, KMS integration, and the operational considerations required to manage secrets securely.

## Documentation Index

| File | Description |
|---|---|
| [01- Secrets Access Management with IAM.md](./01-%20Secrets%20Access%20Management%20with%20IAM.md) | Understand identity-based policies, resource-based policies, KMS permissions, cross-account access, workload identities, and secure secret retrieval. |

## Architecture Overview

A typical backend application retrieves secrets from AWS Secrets Manager using its assigned IAM role. Secrets Manager evaluates the caller's authorization, retrieves the encrypted value, and uses AWS KMS to decrypt it before returning the secret to the authorized workload.

```mermaid
flowchart TD
    A["Backend Workload<br/>ECS / EKS / Lambda / EC2"]
    B["IAM Role"]
    C["AWS Secrets Manager"]
    D["IAM Authorization"]
    E["AWS KMS"]
    F["Encrypted Secret"]
    G["Application Runtime"]

    A --> B
    B --> C
    C --> D
    D -->|Authorized| F
    F --> E
    E -->|Decryption permitted| C
    C --> G
```

The application should retrieve secrets through its workload identity rather than using long-lived AWS access keys.

## Core Concepts

| Concept | Purpose | Engineering Consideration |
|---|---|---|
| Secret | Stores sensitive configuration or credentials | Avoid embedding secret values in source code or container images. |
| Secret Version | Maintains versions of a secret value | Applications must handle rotation and version transitions safely. |
| IAM Identity Policy | Grants permissions to IAM users, roles, or groups | Apply least-privilege permissions to workload roles. |
| Resource-Based Policy | Controls which principals can access a secret | Validate cross-account access and prevent unintended public access. |
| AWS KMS | Encrypts and decrypts secret values | Ensure the workload and Secrets Manager have the required KMS authorization. |
| Automatic Rotation | Updates credentials through a rotation workflow | Applications must handle changed credentials and connection refreshes. |
| VPC Endpoint | Provides private connectivity to Secrets Manager | Validate endpoint policies and network access restrictions. |
| CloudTrail | Records supported Secrets Manager API activity | Use audit events to investigate access and configuration changes. |

## Recommended Learning Path

Follow this sequence to understand the service from authorization fundamentals to production implementation.

1. **Secrets Access Management with IAM**
   - Understand identity-based and resource-based policies.
   - Learn how IAM evaluates access to secrets.
   - Understand KMS authorization requirements.
   - Implement least-privilege workload permissions.
   - Study cross-account access and workload integrations.

2. **Apply the concepts to backend workloads**
   - Configure an IAM role for an application running on ECS, EKS, Lambda, or EC2.
   - Retrieve secrets using the AWS SDK for Python (`boto3`).
   - Keep secret values out of application logs and deployment artifacts.
   - Implement controlled caching and refresh behavior.

3. **Understand production operations**
   - Configure automatic rotation where supported.
   - Separate application read permissions from rotation permissions.
   - Monitor secret retrieval and policy changes.
   - Test application behavior during credential rotation.
   - Review recovery, access auditing, and incident response procedures.

## IAM Authorization and Security Model

Secrets Manager access is not controlled by a single policy. Authorization can involve multiple AWS security mechanisms.

| Authorization Layer | Responsibility |
|---|---|
| IAM Identity Policy | Grants the calling IAM principal permission to perform Secrets Manager operations. |
| Secret Resource Policy | Grants or denies access to a specific secret. |
| KMS Key Policy | Controls access to the KMS key used to encrypt the secret. |
| IAM Permissions Boundary | Limits the maximum permissions available to an IAM principal. |
| Service Control Policy (SCP) | Establishes permission guardrails across AWS Organizations accounts. |
| VPC Endpoint Policy | Controls requests passing through a particular VPC endpoint. |

Important production considerations:

- An IAM allow does not override an applicable explicit deny.
- Cross-account access requires appropriate permissions on both the caller and the secret resource.
- Cross-account access using a customer-managed KMS key also requires appropriate KMS authorization.
- The AWS-managed `aws/secretsmanager` key cannot be used to authorize cross-account access to a secret.
- KMS key policies must allow the required access directly or enable appropriate IAM-based delegation.
- Secret resource policies should be reviewed carefully before deployment.
- Use `BlockPublicPolicy` when attaching resource policies to reduce the risk of granting broad public access.

## Backend Integration Considerations

### Workload Identity

Use the AWS identity mechanism appropriate for the deployment platform.

| Platform | Recommended Identity Mechanism |
|---|---|
| Amazon ECS | Task role |
| Amazon EKS | EKS Pod Identity or IAM Roles for Service Accounts (IRSA) |
| AWS Lambda | Lambda execution role |
| Amazon EC2 | Instance profile |
| Local Development | AWS IAM Identity Center or another approved developer credential mechanism |

Avoid distributing permanent AWS access keys to application workloads.

For ECS deployments, distinguish between:

- **Task execution role:** Used by the ECS agent for infrastructure operations such as pulling container images and supported secret injection.
- **Task role:** Used by the application process to call AWS services at runtime.

### Secret Retrieval

A backend application should retrieve only the secrets required for its operation.

Example using Python and Boto3:

```python
import json
import boto3
from botocore.exceptions import ClientError


def get_database_credentials(secret_arn: str) -> dict:
    client = boto3.client("secretsmanager")

    try:
        response = client.get_secret_value(
            SecretId=secret_arn
        )
    except ClientError:
        # Do not log the secret value or sensitive response data.
        raise

    secret_string = response.get("SecretString")

    if not secret_string:
        raise ValueError("Expected a string-based secret")

    return json.loads(secret_string)
```

Production implementations should also consider:

- Secret caching and bounded cache lifetimes.
- Retry behavior with exponential backoff and jitter.
- AWS SDK credential refresh.
- Rotation-aware database connection management.
- Startup failure behavior when a required secret is unavailable.
- Avoiding secret values in logs, exception messages, metrics, and traces.

### Secret Rotation

Automatic rotation changes a secret value through a controlled workflow. For database credentials, the rotation process must coordinate the secret value with the actual database credentials.

Applications must not assume that retrieving a secret once at process startup is sufficient for the lifetime of the application.

A production implementation should define:

- How frequently secrets are rotated.
- Whether old and new credentials can overlap during rotation.
- How application caches are refreshed.
- How existing database connections are replaced.
- How rotation failures are detected and recovered.
- Whether the application can tolerate temporary Secrets Manager unavailability.

## Production Best Practices

### Access Control

- Use dedicated IAM roles for individual workloads.
- Grant only the required Secrets Manager actions, typically `GetSecretValue` and optionally `DescribeSecret`.
- Scope permissions to exact secret ARNs wherever practical.
- Restrict KMS permissions to the required customer-managed keys.
- Separate runtime access from secret creation, modification, and rotation permissions.
- Use resource policies for explicit cross-account access requirements.
- Review IAM policies, KMS key policies, and permissions boundaries together.

### Application Design

- Retrieve secrets through workload identity.
- Avoid storing secrets in source control, Docker images, or plain-text configuration files.
- Use secret caching deliberately rather than making an API call for every application request.
- Define cache expiration and refresh behavior according to rotation requirements.
- Refresh database connection pools after credential changes.
- Fail safely when mandatory credentials cannot be retrieved.
- Never expose secret values through API responses, logs, traces, or debugging output.

### Monitoring and Auditing

Monitor relevant service activity and operational failures.

| Area | What to Monitor |
|---|---|
| Secret Retrieval | Unexpected access patterns and unauthorized retrieval attempts |
| IAM Changes | Changes to workload roles and permission policies |
| Resource Policies | Unexpected changes to secret access policies |
| KMS | Decryption failures and key policy modifications |
| Rotation | Failed or incomplete rotation workflows |
| Application | Secret retrieval failures, cache refresh failures, and authentication errors |
| Cost | Secret storage, API requests, and rotation-related usage |

Use CloudTrail to audit supported Secrets Manager API activity. Do not assume it records every cryptographic operation or every downstream use of a retrieved secret.

## Common Mistakes

| Mistake | Why It Is a Problem | Recommended Practice |
|---|---|---|
| Using long-lived AWS access keys in applications | Increases credential exposure and management overhead | Use workload IAM roles. |
| Granting `secretsmanager:*` to runtime roles | Gives applications unnecessary administrative capabilities | Grant only required actions on specific secret ARNs. |
| Ignoring KMS authorization | Secret retrieval can fail even when Secrets Manager permissions appear correct | Validate both Secrets Manager and KMS permissions. |
| Using the ECS execution role for application API calls | Confuses infrastructure permissions with application permissions | Use the ECS task role for runtime access. |
| Caching secrets indefinitely | Applications may continue using expired credentials after rotation | Use bounded caching and explicit refresh behavior. |
| Logging secret values during debugging | Exposes credentials through application logs and observability systems | Log metadata and error categories, never secret contents. |
| Using broad cross-account resource policies | Can expose secrets to unintended principals | Restrict principals, actions, resources, and conditions. |
| Assuming rotation updates application connections | Existing connections may continue using old credentials | Implement connection refresh and rotation-aware retry behavior. |
| Applying restrictive VPC endpoint conditions without testing integrations | Can block legitimate service-mediated requests | Validate application, rotation, and administrative access paths. |

## Production Readiness Checklist

- [ ] Every workload uses an appropriate IAM role.
- [ ] Runtime permissions follow least-privilege principles.
- [ ] Secret ARNs are scoped explicitly in IAM policies.
- [ ] KMS key policies and IAM permissions are validated.
- [ ] Cross-account access is restricted to approved principals.
- [ ] Secret resource policies are reviewed for unintended access.
- [ ] Secret values are not committed to source control or container images.
- [ ] Application logs and traces do not expose credentials.
- [ ] Secret caching has an explicit expiration and refresh strategy.
- [ ] Rotation workflows have monitoring and failure handling.
- [ ] Database connection pools handle credential changes.
- [ ] CloudTrail auditing is enabled and reviewed.
- [ ] VPC endpoint policies and network paths are tested.
- [ ] Secret recovery and incident response procedures are documented.

## Key Takeaways

- AWS Secrets Manager centralizes sensitive configuration and provides controlled retrieval, versioning, and rotation.
- Effective access control requires understanding IAM identity policies, secret resource policies, KMS authorization, and applicable organizational guardrails.
- Backend workloads should use dedicated IAM roles rather than long-lived AWS access keys.
- Secret rotation requires application-level cache refresh, connection management, and failure handling.
- Production security depends on least privilege, auditability, controlled network access, and preventing secret exposure through logs and deployment artifacts.