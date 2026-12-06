# README

## Overview

AWS Key Management Service (KMS) is a managed service for creating, controlling, and auditing cryptographic keys used to protect application data and AWS resources.

KMS is a core component of a production security architecture. It integrates with AWS services such as S3, EBS, RDS, DynamoDB, SQS, SNS, and Secrets Manager. Backend applications can also use KMS directly through AWS SDKs to implement encryption, envelope encryption, digital signatures, and message authentication.

This documentation covers KMS fundamentals, key types, ownership models, cryptographic operations, authorization, integrations, and production operations.

The focus is on understanding how KMS works and how to integrate it safely into backend systems, microservices, and AWS infrastructure.

## Documentation Index

| File | Description |
|---|---|
| [01- KMS Fundamentals.md](./01-%20KMS%20Fundamentals.md) | KMS architecture, key concepts, cryptographic operations, envelope encryption, authorization, integrations, and operational fundamentals |
| [02- KMS Key Types.md](./02-%20KMS%20Key%20Types.md) | Symmetric, asymmetric, and HMAC keys, key specifications, key usage, multi-Region keys, and selection guidance |
| [03- KMS Key Ownership Models.md](./03-%20KMS%20Key%20Ownership%20Models.md) | AWS-owned, AWS-managed, and customer-managed keys, ownership responsibilities, cross-account access, and lifecycle management |

## Learning Path

Follow the documentation in sequence to build a practical understanding of KMS.

```mermaid
flowchart TD
    A[KMS Fundamentals] --> B[KMS Key Types]
    B --> C[KMS Key Ownership Models]
    C --> D[Key Selection and Architecture]
    D --> E[Application Integration]
    E --> F[Production Security and Operations]
```

| Stage | Focus | Engineering outcome |
|---|---|---|
| Fundamentals | KMS architecture, key concepts, envelope encryption | Understand how KMS protects application data |
| Key Types | Symmetric, asymmetric, and HMAC keys | Select appropriate cryptographic capabilities |
| Ownership Models | AWS-owned, AWS-managed, customer-managed | Select the correct level of key control |
| Architecture | Key boundaries, policies, and integrations | Design secure encryption architectures |
| Application Integration | Boto3, backend services, AWS integrations | Implement KMS-backed application encryption |
| Operations | Rotation, monitoring, recovery, and cost | Operate KMS reliably in production |

## Core Concepts

### KMS Keys

A KMS key is a logical resource that provides access to cryptographic key material.

Applications normally reference a key through:

- Key ID
- Key ARN
- Key alias

The key material is protected by KMS and is not exposed through ordinary key-management APIs.

### Key Types

KMS supports different cryptographic key types.

| Key type | Primary purpose |
|---|---|
| Symmetric | Encryption and decryption |
| Asymmetric | Public-key encryption and digital signatures |
| HMAC | Message authentication and integrity verification |

Choose a key type according to the required cryptographic operation rather than application convenience.

### Envelope Encryption

Envelope encryption protects large application payloads without sending the entire payload to KMS.

The application requests a data key from KMS, encrypts the payload locally, and stores the encrypted data key alongside the ciphertext.

```mermaid
flowchart TD
    A[Application Payload] --> B[Request Data Key]
    B --> C[AWS KMS]
    C --> D[Plaintext Data Key]
    C --> E[Encrypted Data Key]
    D --> F[Local AES-GCM Encryption]
    A --> F
    F --> G[Encrypted Payload]
    E --> H[Persist Encrypted Data Key]
    G --> I[Database or S3]
    H --> I
```

Important implementation principles:

- Use authenticated encryption such as AES-GCM.
- Never persist or log plaintext data keys.
- Store encrypted data keys with their associated ciphertext.
- Use unique nonces for AES-GCM encryption under a given key.
- Version the application encryption format.
- Retain access to historical keys while dependent ciphertext exists.

### Key Ownership Models

KMS provides three commonly discussed ownership models.

| Model | Management responsibility | Typical use |
|---|---|---|
| AWS-owned | AWS | Service-managed encryption without direct customer key control |
| AWS-managed | AWS manages a KMS key in the customer's account | Standard encryption for integrated AWS services |
| Customer-managed | Customer | Custom key policies, lifecycle control, and cross-account access |

Customer-managed keys provide greater control but also introduce additional operational responsibilities.

### Key Authorization

KMS authorization can involve several policy layers:

- Key policies.
- IAM identity policies.
- KMS grants.
- Service control policies.
- Permission boundaries.
- VPC endpoint policies.

For customer-managed keys, the key policy must authorize the principal directly or enable IAM-based delegation for the account.

An IAM allow policy alone does not necessarily grant access to a KMS key.

## KMS Architecture in Backend Systems

A backend application should normally access KMS through its workload identity.

For example, an ECS-hosted FastAPI service can use its task role to generate data keys, encrypt sensitive records, and store ciphertext in PostgreSQL or S3.

```mermaid
flowchart LR
    A[Client] --> B[API Gateway or ALB]
    B --> C[FastAPI or Django Service]
    C --> D[Authentication and Authorization]
    D --> E[Encryption Service]
    E --> F[AWS KMS]
    E --> G[Local AES-GCM Encryption]
    G --> H[PostgreSQL or S3]

    I[ECS Task Role] --> F
```

Recommended application boundaries:

- Keep KMS operations inside a dedicated encryption service.
- Use IAM roles rather than long-lived AWS credentials.
- Separate encryption and authorization responsibilities.
- Validate record ownership before decryption.
- Use envelope encryption for large payloads.
- Handle KMS throttling and transient failures.
- Never expose cryptographic implementation details through public APIs.

## Request and Data Lifecycle

A typical application encryption lifecycle is:

1. A client sends a request to a backend API.
2. The backend authenticates the caller.
3. The application authorizes access to the requested resource.
4. The encryption service requests a data key from KMS.
5. KMS returns plaintext and encrypted data-key material.
6. The application encrypts the payload locally.
7. The application stores ciphertext and the encrypted data key.
8. During retrieval, the application loads the encrypted payload.
9. The application asks KMS to decrypt the encrypted data key.
10. The application decrypts the payload and discards the plaintext data key.

KMS authorization does not replace application-level authorization. A workload may have permission to decrypt data but must still verify that the requesting user or tenant is entitled to access the specific record.

## Backend Integration

### Python and Boto3

Python services can use Boto3 to interact with KMS.

```python
import boto3
from botocore.config import Config

kms = boto3.client(
    "kms",
    region_name="ap-south-1",
    config=Config(
        retries={
            "mode": "standard",
            "max_attempts": 5,
        },
        connect_timeout=3,
        read_timeout=10,
    ),
)

response = kms.generate_data_key(
    KeyId="alias/application-data-key",
    KeySpec="AES_256",
)

plaintext_data_key = response["Plaintext"]
encrypted_data_key = response["CiphertextBlob"]
```

The returned plaintext data key should be used only for the immediate encryption operation and discarded as soon as practical.

### Django and FastAPI

For Django and FastAPI applications:

- Implement KMS integration in a dedicated infrastructure or security module.
- Inject the encryption service into application components.
- Avoid direct KMS calls from serializers, views, or route handlers.
- Use workload IAM roles.
- Keep ciphertext and encrypted data-key metadata in a well-defined storage format.
- Test encryption logic independently from AWS integration.
- Use integration tests to validate real KMS permissions and behavior.

### AWS Service Integration

| AWS service | KMS integration |
|---|---|
| Amazon S3 | Server-side encryption with SSE-KMS |
| Amazon EBS | Encryption of block storage volumes |
| Amazon RDS | Encryption of database storage |
| Amazon DynamoDB | Encryption at rest |
| Amazon SQS | Server-side encryption |
| Amazon SNS | Server-side encryption |
| AWS Secrets Manager | Encryption of stored secrets |
| Amazon EFS | Encryption at rest |

Service-level encryption and application-level encryption solve different problems. Select the appropriate layer based on the data protection requirements.

## Security and Production Principles

### Least-Privilege Access

- Assign KMS permissions to specific workload roles.
- Separate key administrators from key users.
- Avoid broad `kms:*` permissions.
- Restrict decryption access to workloads that require it.
- Review cross-account access regularly.
- Protect key policy modification and deletion permissions.

### Encryption Context

Encryption context is authenticated, non-secret metadata associated with supported KMS cryptographic operations.

Example:

```python
response = kms.generate_data_key(
    KeyId="alias/application-data-key",
    KeySpec="AES_256",
    EncryptionContext={
        "application": "billing-api",
        "environment": "production",
        "record_type": "invoice",
    },
)
```

The same encryption context must be supplied during decryption.

Never place passwords, tokens, personal information, or other secrets in encryption context.

### Key Rotation and Lifecycle

Key lifecycle operations directly affect data availability.

- Configure rotation where supported and required.
- Understand the difference between automatic rotation and application data re-encryption.
- Retain historical key access while encrypted data depends on it.
- Inventory key dependencies before disabling or deleting keys.
- Test recovery and decryption procedures.
- Require approval for destructive lifecycle operations.

### Monitoring and Auditing

Use CloudTrail to audit supported KMS API activity and administrative changes.

Monitor:

- Unexpected decrypt operations.
- Unusual data-key generation volume.
- Access-denied errors.
- Key policy modifications.
- Key disablement and deletion scheduling.
- Grant creation and revocation.
- Cross-account key usage.
- Throttling and application-level cryptographic failures.

Capture application-level latency, retry counts, and failure categories without logging plaintext keys or sensitive payloads.

### Reliability and Disaster Recovery

KMS is a Regional service. Applications should account for Regional dependencies and recovery requirements.

For multi-Region architectures:

- Evaluate multi-Region keys where cryptographic continuity is required.
- Replicate application data independently.
- Configure permissions in each Region.
- Test decryption during failover.
- Document key recovery and access restoration.
- Avoid assuming that multi-Region keys automatically replicate encrypted data.

### Cost and Performance

KMS costs and performance are influenced by key count, cryptographic request volume, and service integrations.

Recommended practices:

- Use envelope encryption for large payloads.
- Avoid unnecessary KMS API calls.
- Measure KMS latency before introducing data-key caching.
- Evaluate S3 Bucket Keys for supported SSE-KMS workloads.
- Monitor throttling and request volume.
- Balance key isolation against key administration complexity.

## Common Production Mistakes

| Mistake | Impact | Recommended approach |
|---|---|---|
| Storing plaintext data keys | Exposes sensitive cryptographic material | Store only encrypted data keys |
| Using direct KMS encryption for large payloads | Exceeds the 4,096-byte symmetric encryption limit | Use envelope encryption |
| Giving every service decrypt permission | Expands the impact of compromised workloads | Apply workload-specific least privilege |
| Treating key rotation as data re-encryption | Existing application ciphertext remains unchanged | Implement explicit migration when required |
| Assuming multi-Region keys replicate data | Disaster recovery remains incomplete | Replicate data independently |
| Deleting keys without dependency analysis | Historical data may become unrecoverable | Inventory and test dependencies |
| Putting secrets in encryption context | Exposes sensitive metadata | Use non-secret context values |
| Ignoring KMS quotas and latency | Causes throttling and request failures | Monitor, retry safely, and design for capacity |
| Treating KMS authorization as application authorization | Can expose records across users or tenants | Enforce resource-level authorization in the backend |

## Recommended Engineering Workflow

Use this workflow when introducing KMS into a backend system.

1. Classify the data and define encryption requirements.
2. Select the required cryptographic key type.
3. Choose an ownership model.
4. Decide whether AWS-generated or external key material is required.
5. Define key policies and workload IAM permissions.
6. Implement envelope encryption or the appropriate AWS service integration.
7. Define ciphertext format, versioning, and metadata.
8. Add monitoring, audit logging, and error handling.
9. Test rotation, key disablement, and recovery scenarios.
10. Document key ownership and lifecycle responsibilities.

## Production Readiness Checklist

- [ ] Key type matches the required cryptographic operation.
- [ ] Ownership model matches security and compliance requirements.
- [ ] Key origin and lifecycle requirements are documented.
- [ ] Key policies follow least privilege.
- [ ] Application workloads use IAM roles.
- [ ] Key administration is separated from application usage.
- [ ] Encryption context contains no sensitive information.
- [ ] Envelope encryption is used for large application payloads.
- [ ] Plaintext data keys are not logged or persisted.
- [ ] Historical ciphertext remains decryptable after rotation.
- [ ] Cross-account access is tested where applicable.
- [ ] CloudTrail auditing and operational monitoring are configured.
- [ ] KMS throttling and transient failures are handled.
- [ ] Key dependencies are inventoried.
- [ ] Disaster recovery and key recovery procedures are tested.
- [ ] Key deletion requires dependency validation and approval.

## Key Takeaways

- AWS KMS provides managed cryptographic key capabilities for AWS services and backend applications.
- Symmetric, asymmetric, and HMAC keys support different cryptographic operations and should be selected according to workload requirements.
- AWS-owned, AWS-managed, and customer-managed keys differ in visibility, authorization control, and lifecycle responsibility.
- Envelope encryption, least-privilege IAM roles, encryption context, and audit logging are fundamental production practices.
- Key lifecycle management is a data availability responsibility; rotation, disablement, deletion, and disaster recovery must be designed together.