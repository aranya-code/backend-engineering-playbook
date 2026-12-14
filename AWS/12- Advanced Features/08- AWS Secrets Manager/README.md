# README

## Overview

AWS Secrets Manager provides secure storage, retrieval, rotation, and lifecycle management for application secrets such as database credentials, API keys, and service passwords.

It integrates with AWS KMS for encryption, AWS Lambda for automated rotation, and AWS services such as Amazon RDS, Amazon Aurora, and Amazon ECS.

For backend systems, Secrets Manager helps eliminate hardcoded credentials, centralize secret management, and reduce the operational risks associated with long-lived credentials.

This folder focuses on two important production capabilities:

- **Automatic Secret Rotation:** Periodically change credentials and update the corresponding target systems through managed rotation workflows.
- **Multi-Region Secret Replication:** Maintain Regional copies of secrets to support multi-Region applications and disaster recovery.

## Documentation Index

| File | Description |
|---|---|
| [01- Automatic Secret Rotation.md](./01-%20Automatic%20Secret%20Rotation.md) | Understand rotation architecture, Lambda-based rotation workflows, rotation strategies, secret version staging labels, application integration, and production operations. |
| [02- Multi-Region Secret Replication.md](./02-%20Multi-Region%20Secret%20Replication.md) | Learn how to replicate secrets across AWS Regions, configure Regional KMS keys, retrieve replica secrets, promote replicas, and design disaster recovery workflows. |

## Recommended Learning Path

Follow the documents in sequence to understand credential lifecycle management before implementing multi-Region secret availability.

```mermaid
flowchart TD
    A[AWS Secrets Manager Fundamentals] --> B[Automatic Secret Rotation]
    B --> C[Multi-Region Secret Replication]
    C --> D[Production Secret Management Architecture]

    B --> E[Credential Lifecycle]
    E --> F[Rotation Lambda and Secret Versions]

    C --> G[Regional Replicas]
    G --> H[Disaster Recovery and Failover]
```

| Stage | Document | Engineering Focus |
|---|---|---|
| Credential lifecycle | Automatic Secret Rotation | Automate credential changes and validate new credentials |
| Regional availability | Multi-Region Secret Replication | Maintain Regional secret copies and reduce cross-Region dependencies |
| Production architecture | Combined concepts | Design secure, resilient secret management across distributed workloads |

## Core AWS Secrets Manager Concepts

### Secret Storage

Secrets Manager stores sensitive values such as:

- Database usernames and passwords.
- API keys and service tokens.
- OAuth client secrets.
- Application credentials.
- Third-party service authentication details.

Secret values are encrypted at rest using AWS KMS.

Applications retrieve secrets through authenticated AWS API calls using IAM roles or other supported AWS identities.

### Secret Versions and Staging Labels

Secrets Manager maintains multiple versions of a secret.

| Staging Label | Purpose |
|---|---|
| `AWSCURRENT` | Identifies the current secret version |
| `AWSPREVIOUS` | Identifies the previous current version |
| `AWSPENDING` | Identifies a version being prepared during rotation |

Version staging labels are central to both rotation and replication workflows.

### Automatic Rotation

Automatic rotation periodically changes a secret and updates the associated target system.

Secrets Manager uses AWS Lambda to coordinate the rotation workflow.

The standard rotation process includes:

- `createSecret`
- `setSecret`
- `testSecret`
- `finishSecret`

Rotation must be designed to handle retries, partial failures, and application-side credential refresh.

### Multi-Region Replication

Multi-Region replication maintains Regional copies of a primary secret.

Applications can retrieve secrets from their local Region rather than depending exclusively on the primary Region.

Each replica uses a KMS key available in its own Region. Replication does not automatically replicate databases, application infrastructure, or Regional endpoints.

## Production Architecture

A typical production architecture combines secret rotation, Regional replication, and application-side secret retrieval.

```mermaid
flowchart TD
    A[Secrets Manager - Primary Region] --> B[Rotation Lambda]
    B --> C[Update Target Database]
    C --> D[Test New Credentials]
    D --> E[Update AWSCURRENT]

    E --> F[Secrets Manager Replication]
    F --> G[Replica - Region A]
    F --> H[Replica - Region B]

    G --> I[Backend Application - Region A]
    H --> J[Backend Application - Region B]

    I --> K[Regional Database]
    J --> L[Recovery Database]
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| AWS Secrets Manager | Store secrets, manage versions, rotation, and replication |
| AWS Lambda | Execute credential rotation logic |
| AWS KMS | Encrypt secret values and control cryptographic key usage |
| IAM | Authorize secret retrieval and administrative operations |
| Amazon RDS / Aurora | Database systems using managed credentials |
| FastAPI / Django | Retrieve secrets and establish application connections |
| Docker / Kubernetes | Run workloads that consume Regional secrets |
| Amazon CloudWatch | Monitor rotation functions and application behavior |
| AWS CloudTrail | Audit relevant secret-management API activity |

## Production Engineering Considerations

### Security

- Use IAM roles instead of static AWS credentials.
- Apply least-privilege permissions to secret retrieval and rotation.
- Use appropriate customer-managed KMS keys when custom key policies are required.
- Never log secret values, passwords, or connection strings.
- Separate application identities from secret administration roles.
- Validate target systems before changing credentials.
- Apply consistent access controls across all replica Regions.

### Reliability

- Make rotation steps idempotent.
- Handle partially completed rotation workflows.
- Validate new credentials before promoting them to `AWSCURRENT`.
- Monitor replica synchronization status.
- Test Regional promotion and failback procedures.
- Ensure applications can refresh cached secrets and database connections.

### Application Integration

- Retrieve secrets through a dedicated configuration or secret-provider component.
- Cache secrets with a bounded lifetime.
- Avoid calling Secrets Manager for every database operation.
- Refresh credentials after rotation.
- Rebuild or gracefully replace database connection pools when credentials change.
- Configure applications to retrieve secrets from their local Region.

### Monitoring and Auditing

Monitor:

- Lambda rotation failures and timeouts.
- Secret retrieval failures.
- KMS authorization errors.
- Replication status.
- Application authentication failures.
- Secret retrieval latency.
- Unexpected secret access.

Use CloudTrail for auditing and CloudWatch for operational metrics, logs, and alarms.

### Disaster Recovery

- Maintain replicas in appropriate recovery Regions.
- Ensure destination KMS keys are enabled and accessible.
- Deploy application workloads in recovery Regions.
- Maintain database replication or recovery infrastructure separately.
- Validate Regional credentials against the recovery database.
- Document replica promotion and failback procedures.
- Test recovery against defined RTO and RPO objectives.

## Common Engineering Mistakes

| Mistake | Consequence | Recommended Approach |
|---|---|---|
| Assuming rotation updates application memory | Applications continue using stale credentials | Implement bounded secret caching and refresh |
| Ignoring rotation retries | Partial failures can leave target credentials and secret versions inconsistent | Make rotation steps idempotent |
| Assuming replication is instantaneous | Applications may retrieve an older replica version | Monitor replication status and account for propagation delay |
| Using one database credential across unrelated services | Increases the impact of credential compromise | Use separate service identities |
| Assuming KMS keys are globally available | Replica encryption or recovery may fail | Configure destination-Region KMS keys |
| Treating secret replication as database replication | Recovery applications may have credentials but no available database | Design data and infrastructure recovery separately |
| Promoting a replica without updating applications | Workloads continue using the wrong Regional secret reference | Coordinate promotion with application configuration |
| Caching secrets indefinitely | Rotated credentials are not adopted | Use bounded TTLs and refresh policies |
| Logging secret values during debugging | Exposes sensitive credentials | Log operational metadata only |

## Practical Backend Use Cases

| Use Case | Secrets Manager Capability |
|---|---|
| Django application database credentials | Automatic password rotation |
| FastAPI microservices | Centralized secret retrieval |
| Celery workers | Managed access to database and service credentials |
| Multi-Region SaaS application | Regional secret replication |
| Disaster recovery environment | Regional replica promotion |
| Third-party API integration | Centralized API key management |
| Containerized workloads | IAM-based secret retrieval from ECS or EKS |

## Tools and Technologies

| Tool | Purpose |
|---|---|
| AWS Secrets Manager | Secret storage, rotation, and replication |
| AWS KMS | Encryption and key authorization |
| AWS Lambda | Custom and managed rotation workflows |
| Boto3 | Python integration with Secrets Manager |
| IAM | Identity and access management |
| CloudTrail | API auditing |
| CloudWatch | Monitoring and alerting |
| Amazon RDS / Aurora | Database credential rotation targets |
| FastAPI / Django | Backend application integration |
| Docker / Kubernetes | Containerized deployment |

## Official Documentation

- [AWS Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [Rotate AWS Secrets Manager secrets](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
- [Replicate AWS Secrets Manager secrets across Regions](https://docs.aws.amazon.com/secretsmanager/latest/userguide/replicate-secrets.html)
- [AWS Secrets Manager API Reference](https://docs.aws.amazon.com/secretsmanager/latest/apireference/Welcome.html)
- [AWS Secrets Manager Pricing](https://aws.amazon.com/secrets-manager/pricing/)

## Key Takeaways

- AWS Secrets Manager centralizes secret storage, access control, encryption, and lifecycle management for backend applications.
- Automatic rotation uses Lambda-based workflows to change credentials and validate the target system before promoting a new secret version.
- Multi-Region replication provides Regional secret availability, with each replica using a KMS key in its own Region.
- Applications must independently manage secret caching, credential refresh, and database connection-pool replacement.
- Production secret management requires least-privilege IAM, monitoring, idempotent rotation, Regional recovery planning, and regular failover testing.