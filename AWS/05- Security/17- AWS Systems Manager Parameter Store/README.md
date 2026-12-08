# README

## Overview

AWS Systems Manager Parameter Store provides centralized, hierarchical storage for application configuration, operational settings, and sensitive values.

This folder focuses on securing application configuration with Parameter Store and AWS Key Management Service (KMS), with particular emphasis on `SecureString` encryption.

Parameter Store is useful for backend applications running on EC2, ECS, EKS, and Lambda. It provides a managed API for storing and retrieving configuration without embedding sensitive values in application code or container images.

The documentation covers encryption behavior, KMS integration, IAM authorization, application retrieval, caching, and production security practices.

## Documentation Index

| File | Description |
|---|---|
| [01- SecureString Encryption with KMS.md](./01-%20SecureString%20Encryption%20with%20KMS.md) | SecureString encryption architecture, Standard and Advanced tiers, KMS key selection, IAM permissions, Boto3 integration, caching, cross-account access, monitoring, and production security practices |

## Recommended Learning Path

Follow this sequence to understand how Parameter Store protects sensitive application configuration and how backend services consume it.

```mermaid
flowchart TD
    A["Parameter Store Fundamentals"] --> B["SecureString"]
    B --> C["KMS Encryption"]
    C --> D["Standard vs Advanced"]
    D --> E["IAM and Key Policies"]
    E --> F["Application Integration"]
    F --> G["Caching and Refresh"]
    G --> H["Monitoring and Disaster Recovery"]
```

Recommended progression:

1. Understand Parameter Store hierarchy and parameter types.
2. Learn how `SecureString` uses KMS encryption.
3. Compare Standard direct encryption with Advanced envelope encryption.
4. Configure customer-managed KMS keys and least-privilege IAM policies.
5. Retrieve encrypted parameters from Python backend applications.
6. Implement caching and controlled configuration refresh.
7. Design monitoring, credential updates, and disaster recovery procedures.

## SecureString Encryption Architecture

`SecureString` protects sensitive parameter values using KMS.

<AsyncImage query="AWS Systems Manager Parameter Store SecureString KMS encryption architecture diagram AWS official style" aspectRatio="16:9" width="100%" />

The main components are:

| Component | Responsibility |
|---|---|
| Parameter Store | Stores parameters and exposes retrieval APIs |
| SecureString | Encrypts sensitive parameter values at rest |
| AWS KMS | Protects encryption keys and performs cryptographic operations |
| IAM role | Authorizes application access to parameters and KMS |
| Backend application | Retrieves and consumes decrypted configuration |

Applications should retrieve configuration through their workload identity and avoid embedding secrets in source code, Docker images, or deployment artifacts.

## Core Engineering Concepts

### Parameter Types and Tiers

- `String` and `StringList` are intended for non-sensitive configuration.
- `SecureString` encrypts sensitive values using KMS.
- Standard parameters support values up to 4 KB.
- Advanced parameters support values up to 8 KB and additional parameter policies.
- Standard SecureString uses direct KMS encryption.
- Advanced SecureString uses envelope encryption.

### KMS Integration

A SecureString parameter can use the AWS managed `alias/aws/ssm` key or a customer-managed KMS key.

Customer-managed keys provide greater control over:

- Key policies and administrative access.
- Workload-specific permissions.
- Cross-account authorization.
- Key rotation configuration.
- Security governance and auditing.

### Application Integration

Backend services can retrieve parameters through Boto3 or supported AWS integrations.

Common application environments include:

- Django and FastAPI services.
- ECS and Fargate workloads.
- EKS workloads using Pod Identity or IRSA.
- Lambda functions.
- Celery workers and background processing services.

### Caching and Refresh

Parameter Store retrieval adds network latency and API dependencies.

Production applications should define:

- Configuration initialization behavior.
- Cache TTL and invalidation.
- Secret refresh procedures.
- Worker and connection-pool refresh behavior.
- Failure handling when a parameter cannot be retrieved.

## Backend Engineering Use Cases

| Use case | Parameter Store application |
|---|---|
| Database configuration | Store database credentials as SecureString |
| External API integration | Store API tokens and client secrets |
| Microservices | Centralize environment-specific configuration |
| Docker workloads | Retrieve secrets at runtime instead of embedding them in images |
| Kubernetes | Allow workload identities to retrieve encrypted parameters |
| Celery workers | Provide shared configuration to independent worker processes |
| CI/CD | Provision and update application parameters through controlled deployment workflows |
| Multi-account architecture | Use customer-managed KMS keys with cross-account authorization |

## Security and Operational Considerations

- Use `SecureString` for confidential configuration.
- Apply least-privilege SSM and KMS permissions.
- Separate parameter provisioning from application runtime access.
- Prefer IAM workload roles and temporary credentials.
- Never log decrypted parameter values.
- Restrict recursive parameter-path access.
- Use customer-managed KMS keys when custom key governance or cross-account access is required.
- Cache values deliberately rather than retrieving secrets on every request.
- Define explicit secret update and application refresh procedures.
- Monitor parameter access and KMS operations through CloudTrail.
- Protect KMS keys against accidental disablement or deletion.
- Provision and validate parameters and keys in disaster recovery Regions.

## Common Mistakes

| Mistake | Engineering impact |
|---|---|
| Storing passwords as `String` | Sensitive values are not encrypted by Parameter Store |
| Granting only SSM permissions | Decrypted retrieval may fail due to missing KMS authorization |
| Using broad recursive path access | Applications may access unintended parameters |
| Retrieving parameters on every request | Increased latency, API traffic, and operational dependency |
| Logging decrypted values | Credentials can leak through application logs |
| Assuming updates refresh running applications | Processes may continue using stale credentials |
| Treating Parameter Store as a rotation service | Updating a parameter does not automatically update the target system |
| Deleting or disabling the KMS key | Encrypted parameters may become inaccessible |

## Production Readiness Checklist

- [ ] Sensitive configuration uses `SecureString`.
- [ ] Parameter hierarchy follows a consistent naming convention.
- [ ] Standard and Advanced tiers are selected deliberately.
- [ ] KMS key ownership and administration are defined.
- [ ] IAM policies are scoped to required parameter paths and keys.
- [ ] Runtime applications use workload identities.
- [ ] Parameter retrieval is centralized in the application configuration layer.
- [ ] Secret values are excluded from logs and traces.
- [ ] Cache TTL and refresh behavior are documented.
- [ ] Parameter updates account for existing application connections.
- [ ] CloudTrail monitoring and operational alerts are configured.
- [ ] Disaster recovery includes parameter and KMS key availability.

## Key Takeaways

- Parameter Store centralizes application configuration, while `SecureString` protects sensitive values using KMS encryption.
- Standard SecureString uses direct KMS encryption; Advanced SecureString uses envelope encryption and supports larger values and parameter policies.
- SecureString retrieval requires appropriate Systems Manager and KMS authorization.
- Backend applications should centralize retrieval, cache values deliberately, and define explicit secret-refresh behavior.
- Production security depends on IAM least privilege, KMS key lifecycle management, auditability, and tested disaster recovery procedures.