# README

## Overview

AWS Key Management Service (AWS KMS) provides centralized creation, storage, management, and access control for cryptographic keys. It is a foundational component of AWS security architectures, particularly for applications that use envelope encryption to protect sensitive data.

KMS integrates with AWS services such as Amazon S3, Amazon EBS, Amazon RDS, AWS Secrets Manager, and AWS Lambda. Backend applications can also call KMS APIs directly through AWS SDKs to encrypt data keys, decrypt encrypted data keys, and manage cryptographic operations.

This documentation focuses on KMS concepts and implementation patterns relevant to backend engineers, including envelope encryption, data key generation, and data key caching.

## Documentation Index

| File | Description |
|---|---|
| [01- Envelope Encryption.md](./01-%20Envelope%20Encryption.md) | Understand envelope encryption, data encryption keys, encrypted data keys, KMS integration, and application-level encryption workflows. |
| [02- GenerateDataKey API.md](./02-%20GenerateDataKey%20API.md) | Explore the KMS `GenerateDataKey` API, request parameters, response structure, Boto3 implementation, and encryption workflows. |
| [03- Data Key Caching.md](./03-%20Data%20Key%20Caching.md) | Learn how to reuse cryptographic materials safely, configure AWS Encryption SDK caching, and optimize KMS request volume. |

## Recommended Learning Path

The documents build on one another. Follow this sequence to understand the complete application-side encryption workflow.

```mermaid
flowchart TD
    A[Envelope Encryption] --> B[GenerateDataKey API]
    B --> C[Data Key Caching]
    C --> D[Production Encryption Architecture]

    A --> E[Understand DEKs and KMS Keys]
    B --> F[Generate and Encrypt Data Keys]
    C --> G[Optimize Key Reuse Safely]
```

| Stage | Document | Engineering Focus |
|---|---|---|
| Fundamentals | Envelope Encryption | Separate data encryption from key protection |
| API implementation | GenerateDataKey API | Generate plaintext and encrypted data keys |
| Performance optimization | Data Key Caching | Reduce KMS requests while controlling key reuse |
| Production application | Combined concepts | Build secure, scalable encryption workflows |

## Core KMS Concepts

### KMS Keys

A KMS key is a logical resource representing cryptographic key material and its associated configuration, permissions, and lifecycle.

Important concepts include:

- Key policies and IAM permissions.
- Customer-managed keys and AWS-managed keys.
- Key rotation and key lifecycle.
- Regional key behavior.
- Grants and encryption context.
- CloudTrail auditing.

### Envelope Encryption

Envelope encryption uses two levels of encryption:

- A data encryption key (DEK) encrypts application data.
- A KMS key protects the DEK.

The application performs bulk encryption locally rather than sending the complete application payload to KMS.

```mermaid
flowchart TD
    A[Application Data] --> B[Plaintext DEK]
    B --> C[Local Data Encryption]
    C --> D[Ciphertext]

    E[AWS KMS] --> F[Encrypted DEK]
    B --> E

    D --> G[Storage]
    F --> G
```

This approach is useful for encrypting documents, database fields, files, and application payloads.

### GenerateDataKey API

`GenerateDataKey` requests a new data encryption key from KMS.

The response contains:

- `Plaintext`: the data key used by the application for local encryption.
- `CiphertextBlob`: the encrypted representation of the data key.
- `KeyId`: the KMS key that generated the encrypted data key.

The application encrypts its payload locally and stores the encrypted data key with the ciphertext.

### Data Key Caching

Data key caching temporarily reuses eligible cryptographic materials to reduce KMS API calls.

It is particularly relevant to high-throughput workloads where generating a new data key for every operation introduces unnecessary latency and request volume.

Caching must be bounded by:

- Maximum cache age.
- Maximum encrypted message count.
- Maximum plaintext bytes encrypted.
- Cache capacity.
- Security-domain and tenant isolation.

The AWS Encryption SDK provides caching cryptographic materials managers to implement controlled reuse.

## Encryption Architecture

A typical backend encryption architecture uses an application service, AWS KMS, and durable storage.

```mermaid
flowchart TD
    A[Client] --> B[API Gateway or Load Balancer]
    B --> C[FastAPI / Django Service]

    C --> D[Encryption Service]
    D --> E[Data Key Cache]
    E -->|Cache Miss| F[AWS KMS]

    F --> G[Plaintext DEK]
    F --> H[Encrypted DEK]

    G --> D
    H --> D

    D --> I[Local Authenticated Encryption]
    I --> J[Ciphertext]

    J --> K[Amazon S3 / PostgreSQL]
    H --> K
```

### Application responsibilities

| Component | Responsibility |
|---|---|
| FastAPI / Django | Expose application encryption and decryption workflows |
| Encryption service | Coordinate encryption and decryption operations |
| AWS Encryption SDK | Manage encryption materials and authenticated message encryption |
| Local data key cache | Reuse eligible cryptographic materials |
| AWS KMS | Protect data keys and enforce key authorization |
| Amazon S3 / PostgreSQL | Store encrypted application data and associated metadata |
| IAM | Control application access to KMS operations |
| CloudTrail | Audit relevant KMS API activity |
| CloudWatch | Monitor service metrics and operational health |

## Production Engineering Considerations

### Security

- Apply least-privilege IAM permissions.
- Restrict KMS key usage through key policies and grants.
- Never log plaintext data keys or sensitive payloads.
- Use authenticated encryption and validate encryption context.
- Keep encryption context free of secrets.
- Isolate cryptographic materials between tenants and security domains.
- Protect process memory and restrict container debugging access.
- Define cache invalidation procedures for security incidents.

### Performance and Scalability

- Use envelope encryption for application payloads larger than direct KMS encryption limits.
- Reuse a process-local cache rather than constructing one for every request.
- Configure bounded cache age, message count, and byte count.
- Measure KMS request volume and cache effectiveness.
- Account for independent caches across application workers and replicas.
- Benchmark encryption throughput using representative payload sizes.

### Reliability and Availability

- Treat local caches as ephemeral optimization layers.
- Ensure cache misses can obtain fresh materials from KMS.
- Configure bounded retries with exponential backoff and jitter.
- Handle KMS throttling and authorization failures separately.
- Test application behavior after container restarts and cache loss.
- Maintain access to the required KMS keys for historical ciphertext.

### Monitoring and Auditing

Monitor:

- KMS `GenerateDataKey` and `Decrypt` request volume.
- KMS throttling and authorization failures.
- Encryption and decryption latency.
- Application cache hits and misses.
- Encryption operation failures.
- Application memory utilization.

Use CloudTrail for KMS API auditing and CloudWatch for operational metrics and alarms.

### Disaster Recovery

- Preserve ciphertext and encrypted data keys.
- Retain required encryption context and message metadata.
- Ensure recovery environments can access the appropriate KMS keys.
- Plan explicitly for Regional KMS key behavior.
- Test decryption in the recovery Region.
- Do not treat an in-memory data key cache as a recovery mechanism.

## Common Engineering Mistakes

| Mistake | Consequence | Recommended Approach |
|---|---|---|
| Encrypting large payloads directly with KMS | Exceeds direct encryption plaintext limits | Use envelope encryption |
| Storing only ciphertext | Decryption may be impossible without the encrypted DEK | Store encrypted data keys or the complete Encryption SDK message |
| Logging plaintext data keys | Exposes sensitive cryptographic material | Log only safe operational metadata |
| Using broad KMS permissions | Increases the impact of compromised workloads | Apply least-privilege IAM and key policies |
| Assuming KMS rotation re-encrypts application data | Existing ciphertext remains protected by its original encrypted data key | Plan data re-encryption or rewrapping separately |
| Using unbounded data key caching | Extends plaintext key exposure and increases key reuse | Configure age, message, and byte thresholds |
| Sharing plaintext keys through Redis | Expands the cryptographic trust boundary | Prefer process-local caching |
| Ignoring encryption context | Can weaken application-level isolation and authorization assumptions | Validate expected context during decryption |
| Assuming KMS keys are automatically available across Regions | Recovery workloads may not be able to decrypt historical data | Design and test Regional key access explicitly |

## Practical Backend Use Cases

| Use Case | KMS Integration |
|---|---|
| Document management system | Encrypt uploaded documents using envelope encryption |
| Multi-tenant SaaS | Isolate encryption through tenant-aware context and key policies |
| Payment processing | Protect sensitive application data and encryption keys |
| Database field encryption | Encrypt selected sensitive fields before persistence |
| File processing pipeline | Encrypt documents before S3 storage |
| Event-driven processing | Protect sensitive payloads processed by Lambda or Celery workers |
| High-throughput API | Use bounded data key caching to reduce KMS request volume |

## Tools and Technologies

| Tool | Purpose |
|---|---|
| AWS KMS | Cryptographic key management and data key protection |
| AWS Encryption SDK | Application-level authenticated encryption |
| Boto3 | Python integration with KMS APIs |
| IAM | Identity-based authorization |
| CloudTrail | KMS API auditing |
| CloudWatch | Monitoring and alerting |
| Amazon S3 | Encrypted object storage |
| PostgreSQL | Application metadata and encrypted payload storage |
| FastAPI / Django | Backend application integration |
| Docker / Kubernetes | Containerized deployment and workload isolation |

## Key Takeaways

- AWS KMS protects cryptographic keys and integrates with AWS services and application-level encryption workflows.
- Envelope encryption separates bulk data encryption from KMS key protection, making it suitable for backend payloads and large files.
- `GenerateDataKey` provides plaintext and encrypted data key material; the application performs the actual local payload encryption.
- Data key caching reduces KMS request volume but requires bounded reuse, tenant isolation, and careful plaintext key protection.
- Production KMS architectures must account for IAM authorization, key lifecycle, monitoring, Regional recovery, and historical ciphertext decryption.