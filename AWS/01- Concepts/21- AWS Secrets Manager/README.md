# README

## Overview

AWS Secrets Manager is a managed service for storing, retrieving, rotating, and auditing sensitive application configuration. It integrates with AWS Key Management Service (KMS) to encrypt secret values at rest and uses IAM to control access.

This documentation covers the fundamentals of Secrets Manager and its encryption architecture, including secret versioning, credential rotation, KMS integration, authorization, and production application patterns.

The material is intended for backend engineers building secure applications and distributed systems using Python, Django, FastAPI, containers, and AWS infrastructure.

## Documentation Index

| File | Description |
|---|---|
| [01- Secrets Manager Fundamentals.md](./01-%20Secrets%20Manager%20Fundamentals.md) | Covers Secrets Manager architecture, secret types, naming, IAM permissions, versioning, rotation, AWS CLI, Boto3, backend integration, containers, monitoring, security, and operational practices. |
| [02- Secrets and Encryption with KMS.md](./02-%20Secrets%20and%20Encryption%20with%20KMS.md) | Explains envelope encryption, KMS key types and ownership, IAM and key policies, encryption context, cross-account access, key rotation, Python integration, and disaster recovery. |

## Recommended Learning Path

Follow the documents in sequence. Start with secret storage and retrieval, then study the encryption and authorization mechanisms that protect stored credentials.

```mermaid
flowchart TD
    A["Secrets Manager Fundamentals"] --> B["Secret Types and Data Formats"]
    B --> C["IAM Access Control"]
    C --> D["Secret Versioning and Rotation"]
    D --> E["Backend Application Integration"]
    E --> F["Secrets and Encryption with KMS"]
    F --> G["Envelope Encryption"]
    G --> H["KMS Policies and Authorization"]
    H --> I["Cross-Account and Multi-Region Access"]
    I --> J["Production Security and Recovery"]
```

## Core Concepts

| Concept | Description | Engineering Relevance |
|---|---|---|
| Secret | Logical resource containing sensitive configuration. | Centralizes credentials and application secrets. |
| Secret value | Sensitive string or binary payload. | Stores database passwords, API tokens, and certificates. |
| Secret version | A specific value associated with a secret. | Supports controlled updates and rotation. |
| Staging label | Label identifying a version, such as `AWSCURRENT`. | Allows applications to retrieve the current version without hardcoding version IDs. |
| Rotation | Process that replaces a credential in Secrets Manager and its dependent system. | Reduces credential lifetime and exposure risk. |
| KMS key | Cryptographic key managed through AWS KMS. | Protects secret encryption key material. |
| Envelope encryption | Uses a data key to encrypt data and a KMS key to protect the data key. | Separates data encryption from key management. |
| IAM policy | Identity-based authorization policy. | Controls which workloads can retrieve or manage secrets. |
| KMS key policy | Resource policy governing use and administration of a KMS key. | Controls cryptographic operations and key access. |
| Encryption context | Non-secret metadata associated with supported KMS cryptographic operations. | Adds authenticated context and supports policy conditions. |

## Secrets Manager Architecture

Secrets Manager provides managed secret storage and retrieval. Applications authenticate using AWS workload identities and retrieve secrets through service APIs.

```mermaid
flowchart TB
    APP["Backend Application<br/>Django / FastAPI / Worker"]
    IAM["IAM Workload Role"]
    SM["AWS Secrets Manager"]
    KMS["AWS KMS"]
    DB["Database / External API"]
    CT["CloudTrail"]

    APP -->|"GetSecretValue"| SM
    IAM -->|"Authorize access"| SM
    SM -->|"Decrypt protected key material"| KMS
    SM -->|"Return plaintext secret"| APP
    APP -->|"Authenticate"| DB
    SM --> CT
```

Important architectural principles:

- Applications should use workload identities instead of long-lived AWS access keys.
- Secret retrieval should be isolated from business logic.
- Applications should cache secrets with a controlled refresh strategy.
- Secret rotation must account for existing connections and running application processes.
- Secret access and KMS key usage should be monitored together.

## KMS Encryption Architecture

Secrets Manager uses envelope encryption backed by KMS.

The application normally interacts with Secrets Manager rather than calling KMS directly to decrypt ordinary secret values.

```mermaid
flowchart TD
    A["Plaintext Secret"] --> B["Secrets Manager"]
    B --> C["KMS-protected Data Key"]
    C --> D["Encrypt Secret Value"]
    D --> E["Store Encrypted Secret"]
    E --> F["Authorized Retrieval"]
    F --> G["KMS Decryption"]
    G --> H["Secrets Manager Decrypts Value"]
    H --> I["Application Receives Plaintext"]
```

Key engineering considerations:

- AWS-managed keys simplify standard secret-encryption workflows.
- Customer-managed keys provide additional policy and lifecycle control.
- Successful retrieval can depend on both Secrets Manager and KMS authorization.
- KMS key deletion or disabling can make protected secrets unavailable.
- Secret rotation and KMS key rotation are separate lifecycle operations.

## Backend Integration Patterns

Secrets Manager can provide credentials to backend services without embedding sensitive values in source code or container images.

| Technology | Integration Pattern | Production Consideration |
|---|---|---|
| Python | Boto3 client and configuration provider | Reuse clients and cache retrieved values. |
| Django | Load secrets through a configuration layer | Plan worker restarts or refresh behavior during rotation. |
| FastAPI | Retrieve configuration during application lifespan | Avoid blocking secret retrieval in request handlers. |
| Celery | Load credentials in worker initialization | Ensure long-running workers can refresh credentials. |
| Docker | Retrieve secrets through workload identity or runtime integration | Never bake credentials into images. |
| Amazon ECS | Inject supported secret values into task containers | Running tasks do not automatically refresh injected values. |
| Amazon EKS | Use supported Secrets Store CSI integration | Protect Kubernetes access and define refresh behavior. |
| CI/CD | Use deployment roles and controlled provisioning workflows | Prevent plaintext secrets from entering logs and artifacts. |

## Production Security Checklist

### Secret Management

- [ ] Use consistent secret naming and tagging conventions.
- [ ] Separate production and non-production secrets.
- [ ] Define ownership and lifecycle for every secret.
- [ ] Avoid storing unrelated credentials in one secret.
- [ ] Validate secret schemas before application use.
- [ ] Use bounded caching and controlled refresh.
- [ ] Never log plaintext secret values.

### Encryption and Authorization

- [ ] Select the appropriate AWS-managed or customer-managed KMS key.
- [ ] Review KMS key policies and IAM permissions together.
- [ ] Grant applications access only to required secret ARNs.
- [ ] Separate key administration from application cryptographic usage.
- [ ] Restrict cross-account access to approved roles.
- [ ] Never place sensitive information in encryption context.
- [ ] Monitor key-policy changes and key lifecycle operations.

### Rotation and Reliability

- [ ] Define credential rotation independently from KMS key rotation.
- [ ] Validate new credentials before promoting them.
- [ ] Account for connection pools and long-running workers.
- [ ] Monitor rotation failures and authentication errors.
- [ ] Test secret retrieval after key-policy changes.
- [ ] Define recovery procedures for accidental secret deletion.
- [ ] Test Regional replication and disaster recovery where required.

### Monitoring and Operations

- [ ] Enable appropriate CloudTrail coverage.
- [ ] Monitor secret retrieval and decryption failures.
- [ ] Alert on failed rotation workflows.
- [ ] Track API latency, throttling, and cache refresh failures.
- [ ] Review access patterns for unexpected activity.
- [ ] Include secret and KMS dependencies in disaster-recovery exercises.

## Common Mistakes

| Mistake | Impact | Recommended Practice |
|---|---|---|
| Hardcoding credentials | Secrets can leak through repositories and build artifacts. | Retrieve credentials through Secrets Manager. |
| Retrieving secrets on every request | Increases latency and API usage. | Use bounded caching. |
| Confusing secret rotation with KMS rotation | Downstream credentials may remain unchanged. | Manage both lifecycles independently. |
| Ignoring KMS authorization | Secret retrieval may fail despite Secrets Manager permissions. | Review IAM and KMS policies together. |
| Using broad application permissions | Increases the impact of workload compromise. | Apply least-privilege policies. |
| Assuming running containers refresh secrets | Workloads may continue using stale values. | Implement controlled refresh or deployment procedures. |
| Deleting KMS keys without dependency analysis | Encrypted secrets may become permanently unrecoverable. | Inventory dependencies and validate recovery first. |
| Ignoring connection pools during rotation | New database connections may fail with outdated credentials. | Coordinate credential refresh and pool recycling. |

## Further Reading

- [AWS Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [AWS Secrets Manager API Reference](https://docs.aws.amazon.com/secretsmanager/latest/apireference/Welcome.html)
- [AWS Secrets Manager Rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
- [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [AWS KMS Key Policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html)
- [AWS KMS Envelope Encryption](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#enveloping)

## Key Takeaways

- Secrets Manager centralizes sensitive configuration storage, retrieval, versioning, rotation, and auditing.
- AWS KMS protects secret values through envelope encryption, while IAM and key policies control access.
- Credential rotation must coordinate Secrets Manager, downstream systems, application caches, and connection pools.
- Customer-managed KMS keys provide additional control but introduce key-policy, lifecycle, and recovery responsibilities.
- Production implementations require least-privilege access, safe caching, monitoring, and tested disaster-recovery procedures.