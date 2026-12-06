# 01- KMS Fundamentals

## Overview

AWS Key Management Service (KMS) is a managed service for creating, storing, controlling, and auditing cryptographic keys used to protect data across AWS applications and services.

KMS provides centralized key management and cryptographic operations without requiring applications to manage the underlying key material directly.

It is commonly used to protect:

- S3 objects and EBS volumes.
- RDS databases and snapshots.
- Secrets stored in AWS Secrets Manager.
- Application data and sensitive configuration.
- SQS messages and SNS topics.
- CloudWatch logs.
- Backup archives and exported datasets.
- Application-level data encrypted by Python, Django, or FastAPI services.

KMS is a foundational component of AWS security architecture because encryption alone is insufficient. Production systems must also control who can use keys, which operations are permitted, how keys are rotated, and how cryptographic activity is audited.

KMS addresses these requirements through key policies, IAM policies, grants, cryptographic APIs, and integration with AWS services.

## KMS Architecture

KMS operates as a centralized cryptographic service.

Applications and AWS services request cryptographic operations through KMS APIs. KMS enforces authorization and performs supported operations using managed key material.

For many AWS service integrations, KMS participates in envelope encryption rather than directly encrypting every byte of application data.

### High-level architecture

```mermaid
flowchart TD
    A[Application or AWS Service] --> B[KMS API]
    B --> C[Authorization Evaluation]
    C --> D[KMS Key]
    D --> E[Cryptographic Operation]
    E --> F[Encrypted Data or Data Key]
    F --> G[Application Storage]

    H[IAM Policies] --> C
    I[KMS Key Policy] --> C
    J[KMS Grants] --> C
    K[CloudTrail] --> L[Audit Events]
    B --> K
```

### Core components

| Component | Responsibility |
|---|---|
| KMS key | Logical representation of a cryptographic key |
| Key material | Actual cryptographic material used for operations |
| Key policy | Primary resource policy controlling key access |
| IAM policy | Grants IAM principals permissions when permitted by the key policy |
| Grant | Delegates selected cryptographic permissions |
| Alias | Human-readable reference to a KMS key |
| Data key | A key generated for application-level data encryption |
| Envelope encryption | Encrypts data with a data key and protects that key with a KMS key |
| CloudTrail | Records supported KMS API activity |
| Rotation | Replaces key material according to supported rotation configuration |

## What Is a KMS Key?

A KMS key is a logical resource that represents a cryptographic key and its associated configuration.

It includes:

- Key metadata.
- Key material or a reference to externally managed key material.
- Key policy.
- Key state.
- Key usage configuration.
- Cryptographic algorithm configuration.
- Rotation settings where supported.
- Regional and ownership information.

Applications normally reference KMS keys through their key ARN, key ID, or alias.

### Key ARN

A KMS key ARN identifies a specific key in an AWS account and Region.

Example:

```text
arn:aws:kms:us-east-1:123456789012:key/12345678-1234-1234-1234-123456789012
```

### Key alias

An alias provides a readable name for a key.

Example:

```text
alias/application-data
```

Aliases are useful because they decouple application configuration from a specific key ID.

An alias can be reassigned to another compatible key, subject to the required permissions and operational controls.

However, an alias is not the key itself. Always understand whether a configuration expects a key ARN, key ID, or alias.

### Key metadata versus key material

| Item | Description |
|---|---|
| Key metadata | Information such as key ID, description, usage, state, and policy |
| Key material | Cryptographic material used to perform encryption or signing |
| Key ARN | Globally unique resource identifier within its AWS partition |
| Alias | Mutable friendly reference to a key |

For AWS-managed and customer-managed KMS keys, the underlying key material is protected by the KMS service. Applications do not receive the plaintext key material through normal KMS key-management APIs.

## Types of KMS Keys

KMS supports different key ownership and management models.

### AWS-owned keys

AWS-owned keys are created, managed, and used by AWS services.

Characteristics:

- They are not managed directly in the customer's account.
- Customers cannot inspect or modify their key policies.
- They are managed by AWS.
- They provide encryption for supported AWS service integrations.

Use AWS-owned keys when the service-managed encryption model meets the application's security and operational requirements.

### AWS-managed keys

AWS-managed keys are created and managed by AWS services in the customer's account.

They commonly use service-specific aliases such as:

```text
aws/s3
aws/ebs
aws/rds
```

Characteristics:

- AWS manages the key lifecycle.
- Customers can view key metadata and audit relevant activity.
- Customers cannot directly manage the key policy or rotation configuration in the same way as customer-managed keys.
- The service determines how the key is used.

Use AWS-managed keys when service-level encryption is sufficient and custom key-management controls are unnecessary.

### Customer-managed keys

Customer-managed keys provide direct control over key configuration and access policies.

Customers can manage:

- Key policies.
- IAM permissions.
- Grants.
- Aliases.
- Rotation configuration where supported.
- Key enablement and disablement.
- Scheduled deletion.
- Cross-account access.
- Monitoring and auditing.

Use customer-managed keys when requirements include:

- Fine-grained access control.
- Separation of duties.
- Cross-account access.
- Custom key lifecycle management.
- Explicit key deletion controls.
- Centralized encryption governance.
- Detailed operational auditing.

### Key ownership comparison

| Feature | AWS-owned | AWS-managed | Customer-managed |
|---|---|---|---|
| Managed by | AWS | AWS | Customer |
| Visible in customer KMS console | No | Yes | Yes |
| Custom key policy | No | No | Yes |
| Custom IAM access configuration | No | Limited by service configuration | Yes |
| Customer-controlled rotation | No | No | Supported where key type permits |
| Scheduled deletion control | No | No | Yes |
| Cross-account policy configuration | No | Not directly configurable | Yes |
| Suitable for custom security requirements | Limited | Limited | Yes |

Customer-managed keys provide greater control but introduce additional operational responsibilities and cost.

## KMS Key Types and Algorithms

KMS supports symmetric and asymmetric cryptographic keys, as well as HMAC keys.

The correct key type depends on the cryptographic operation.

### Symmetric encryption keys

Symmetric keys use the same cryptographic key material for encryption and decryption.

KMS symmetric encryption keys commonly use AES-256-GCM for supported encryption operations.

Characteristics:

- One key is used for encryption and decryption.
- Plaintext key material is not exposed through normal KMS APIs.
- Suitable for envelope encryption.
- Integrated with many AWS services.
- Supports encryption context for authenticated encryption operations.

Use symmetric keys for:

- Database encryption.
- S3 encryption.
- Application data encryption.
- Secrets encryption.
- Envelope encryption workflows.

### Asymmetric keys

Asymmetric cryptography uses a public-private key pair.

Depending on the key specification, KMS supports RSA and elliptic-curve algorithms for encryption, decryption, signing, and verification.

| Operation | Public key | Private key |
|---|---|---|
| Encryption | Encrypts | Not used for encryption |
| Decryption | Not used for decryption | Decrypts |
| Signing | Not used for signing | Signs |
| Verification | Verifies | Not used for verification |

Asymmetric keys are useful when cryptographic operations require a public key that can be distributed independently of the private key.

Examples:

- Digital signatures.
- External systems that encrypt data using a public key.
- Signature verification workflows.
- Integrations requiring asymmetric cryptographic interoperability.

The supported operations depend on the selected key specification and usage.

### HMAC keys

HMAC keys support keyed hashing operations.

HMAC provides message authentication and integrity verification using a shared secret key.

Typical use cases include:

- Request signing.
- Message authentication.
- Integrity verification.
- Cryptographic authentication between trusted systems.

HMAC is not encryption. It does not hide the original message.

### Key type comparison

| Key type | Cryptographic model | Common operations | Typical use |
|---|---|---|---|
| Symmetric | Shared secret | Encrypt, decrypt, generate data keys | Data encryption |
| Asymmetric | Public-private pair | Encrypt, decrypt, sign, verify | Digital signatures and public-key encryption |
| HMAC | Shared secret | Generate MAC, verify MAC | Message authentication |

## Envelope Encryption

Envelope encryption is one of the most important KMS concepts.

KMS is designed to protect data encryption keys rather than requiring every application byte to pass through a KMS encryption operation.

A data encryption key encrypts the actual application data. KMS protects that data key using a KMS key.

This reduces KMS API calls and supports efficient encryption of large files and datasets.

### Why envelope encryption exists

Directly calling KMS to encrypt every application payload is inefficient and constrained by KMS API plaintext size limits.

Envelope encryption separates responsibilities:

- Data encryption keys perform bulk encryption locally.
- KMS protects the data encryption keys.
- Encrypted data and encrypted data keys can be stored together.

### Encryption lifecycle

1. The application requests a data key from KMS.
2. KMS generates a plaintext data key and an encrypted copy.
3. The application receives both representations.
4. The application encrypts the data locally using the plaintext data key.
5. The application discards the plaintext data key from memory as soon as practical.
6. The application stores the ciphertext and encrypted data key.
7. During decryption, the application sends the encrypted data key to KMS.
8. KMS decrypts the data key.
9. The application decrypts the original data locally.

```mermaid
sequenceDiagram
    participant App as Application
    participant KMS
    participant Storage

    App->>KMS: GenerateDataKey
    KMS-->>App: Plaintext data key + encrypted data key
    App->>App: Encrypt plaintext locally
    App->>App: Discard plaintext data key
    App->>Storage: Store ciphertext + encrypted data key

    App->>Storage: Retrieve ciphertext + encrypted data key
    Storage-->>App: Return encrypted data and encrypted data key
    App->>KMS: Decrypt encrypted data key
    KMS-->>App: Plaintext data key
    App->>App: Decrypt application data
    App->>App: Discard plaintext data key
```

### Envelope encryption components

| Component | Responsibility |
|---|---|
| KMS key | Protects data encryption keys |
| Plaintext data key | Encrypts application data |
| Encrypted data key | Allows the plaintext data key to be recovered through KMS |
| Ciphertext | Encrypted application data |
| Encryption context | Optional non-secret authenticated metadata associated with KMS operations |

### Advantages

- Reduces the number of KMS calls.
- Supports large data encryption.
- Keeps long-term key material protected by KMS.
- Allows local encryption and decryption.
- Supports application-specific encryption workflows.
- Separates data encryption from key-encryption responsibilities.

### Limitations

- Applications must implement secure data-key handling.
- Plaintext data keys temporarily exist in application memory.
- Encryption metadata must be stored correctly.
- Decryption requires access to the KMS key.
- Key lifecycle changes can affect access to previously encrypted data.

For large objects, envelope encryption is generally preferable to attempting direct KMS encryption.

## KMS Cryptographic Operations

KMS exposes APIs for cryptographic operations.

### Common operations

| API | Purpose |
|---|---|
| `Encrypt` | Encrypts supported plaintext directly with a KMS key |
| `Decrypt` | Decrypts ciphertext produced by supported KMS operations |
| `GenerateDataKey` | Generates a plaintext and encrypted data key |
| `GenerateDataKeyWithoutPlaintext` | Generates an encrypted data key without returning plaintext |
| `ReEncrypt` | Re-encrypts ciphertext under another KMS key |
| `Sign` | Produces a digital signature |
| `Verify` | Verifies a digital signature |
| `GenerateMac` | Generates an HMAC |
| `VerifyMac` | Verifies an HMAC |
| `DescribeKey` | Retrieves key metadata |
| `GetKeyPolicy` | Retrieves a key policy |

The available operations depend on the key type and key usage configuration.

### Direct encryption example

Direct KMS encryption is appropriate for small values within the supported API plaintext size limit.

```python
import boto3

kms = boto3.client("kms", region_name="us-east-1")

response = kms.encrypt(
    KeyId="alias/application-data",
    Plaintext=b"small-sensitive-value",
    EncryptionContext={
        "application": "billing-api",
        "environment": "production",
    },
)

ciphertext = response["CiphertextBlob"]
```

Decrypt using the same encryption context:

```python
response = kms.decrypt(
    CiphertextBlob=ciphertext,
    KeyId="alias/application-data",
    EncryptionContext={
        "application": "billing-api",
        "environment": "production",
    },
)

plaintext = response["Plaintext"]
```

Encryption context values are authenticated but not secret. Do not include passwords, access tokens, or sensitive personal information in them.

### Direct encryption limitations

KMS direct encryption has a small plaintext size limit that depends on the cryptographic algorithm and operation.

For symmetric KMS encryption, the plaintext limit is 4,096 bytes.

Use envelope encryption for larger payloads.

## Encryption Context

Encryption context is optional authenticated metadata associated with supported symmetric encryption operations.

It is a set of non-secret key-value pairs.

Example:

```python
encryption_context = {
    "application": "document-service",
    "environment": "production",
    "tenant": "tenant-123",
}
```

The same encryption context must be supplied when decrypting ciphertext created with that context.

### Why encryption context matters

It provides additional cryptographic binding between encrypted data and its intended application context.

For example, a ciphertext encrypted with:

```json
{
  "application": "billing-api",
  "environment": "production"
}
```

cannot be decrypted successfully by supplying a different context.

### Encryption context considerations

- Use stable identifiers.
- Keep values non-sensitive.
- Apply consistent formatting.
- Store required context alongside ciphertext or derive it reliably.
- Avoid putting user-controlled values into security-sensitive policy conditions without validation.
- Do not assume encryption context is automatically stored with every encrypted payload.

Encryption context can also be used in IAM and key policy conditions to restrict cryptographic operations.

## Key Policies and IAM Permissions

KMS authorization is a critical part of the security model.

A KMS key policy is the primary resource-based policy controlling access to a KMS key.

IAM policies can also grant access, but the key policy must permit the relevant authorization model.

### Authorization components

| Component | Purpose |
|---|---|
| Key policy | Defines access to the KMS key |
| IAM policy | Grants permissions to IAM users and roles when enabled by the key policy |
| Grant | Delegates specific KMS permissions to a principal or AWS service |
| SCP | Restricts permissions available within AWS Organizations |
| Permissions boundary | Limits the maximum permissions an IAM principal can receive |

### Key policy example

The following example enables the account to use IAM policies to grant access to the key:

```json
{
  "Version": "2012-10-17",
  "Id": "key-default-policy",
  "Statement": [
    {
      "Sid": "EnableAccountIAMPermissions",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    }
  ]
}
```

The account principal in this policy enables the account to delegate permissions through IAM policies. It does not mean every IAM principal automatically receives unrestricted access.

### IAM permission example

A backend role that needs to decrypt application data might receive:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DecryptApplicationData",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:DescribeKey"
      ],
      "Resource": "arn:aws:kms:us-east-1:123456789012:key/12345678-1234-1234-1234-123456789012"
    }
  ]
}
```

Grant only the operations required by the application.

An application that only decrypts existing data should not automatically receive permission to create keys, modify policies, or schedule key deletion.

### Key policy versus IAM policy

| Key policy | IAM policy |
|---|---|
| Attached directly to a KMS key | Attached to an IAM principal |
| Primary KMS resource authorization mechanism | Grants permissions through the key policy's authorization model |
| Can directly authorize principals | Cannot independently override a key policy that does not permit IAM delegation |
| Supports conditions and principal restrictions | Supports identity-based permission conditions |

An explicit deny in an applicable policy overrides an allow.

Always evaluate the complete authorization path rather than inspecting only one policy.

## KMS Grants

A grant is a mechanism for delegating selected KMS permissions to a principal.

Grants are commonly used by AWS services that need temporary or controlled access to KMS keys.

For example, an AWS service may create a grant to use a customer-managed key for an encrypted resource.

### Grant characteristics

- Grants specify permitted operations.
- Grants identify a grantee principal.
- Grants can include constraints.
- Grants can be retired or revoked.
- Grants are useful for service integrations and delegated access.

### Grant versus key policy

| Aspect | Key policy | Grant |
|---|---|---|
| Purpose | Defines key access rules | Delegates selected key operations |
| Typical use | Long-lived access configuration | Service and workflow delegation |
| Scope | Key-level policy | Specific grantee and operations |
| Lifecycle | Managed through policy updates | Can be retired or revoked |

Do not modify grants manually without understanding the AWS service integration that created them.

## Key Rotation

Key rotation replaces the cryptographic key material associated with a KMS key while retaining the logical key resource.

For supported key types, automatic rotation can be enabled.

### Why rotation matters

Rotation reduces the period during which a single key material version is used for new cryptographic operations.

It is useful for:

- Compliance requirements.
- Cryptographic hygiene.
- Reducing long-term key material exposure.
- Meeting internal security standards.

### Automatic rotation

For supported symmetric customer-managed keys, automatic rotation can be enabled.

Example:

```bash
aws kms enable-key-rotation \
  --key-id alias/application-data \
  --region us-east-1
```

Check rotation status:

```bash
aws kms get-key-rotation-status \
  --key-id alias/application-data \
  --region us-east-1
```

### Rotation behavior

When KMS rotates key material:

- The logical KMS key ID remains unchanged.
- Existing ciphertext remains decryptable.
- New encryption operations use the current key material.
- KMS retains the historical key material required to decrypt older ciphertext.

Automatic rotation does not mean that applications must re-encrypt all existing ciphertext immediately.

### Manual rotation

Manual rotation can be implemented by creating a new KMS key and changing the application or service configuration to use it.

Existing ciphertext may need to be re-encrypted through a controlled migration.

Use manual rotation when:

- The key type does not support automatic rotation.
- A cryptographic migration is required.
- A different key specification is needed.
- Key ownership or account boundaries are changing.

### Rotation limitations

Rotation support depends on key type, origin, and configuration.

Do not assume every KMS key supports automatic rotation.

Review current AWS documentation for supported key types and rotation intervals.

## Key Lifecycle and States

KMS keys have lifecycle states that determine which operations are available.

### Important key states

| State | Meaning |
|---|---|
| Enabled | Key is available for supported cryptographic operations |
| Disabled | Cryptographic operations are unavailable |
| Pending deletion | Key is scheduled for deletion |
| Pending import | Imported key material is awaiting import |
| Unavailable | Key material or backing infrastructure is temporarily unavailable |
| Creating | Key creation is in progress |
| Updating | Key configuration is being updated |

The exact states depend on key type and origin.

### Disable versus delete

Disabling a key prevents its use for supported cryptographic operations but preserves the key resource.

Deleting a key permanently removes its key material after the scheduled deletion period.

These operations have very different consequences.

### Key deletion

Customer-managed KMS keys support scheduled deletion with a waiting period.

Example:

```bash
aws kms schedule-key-deletion \
  --key-id alias/legacy-application-data \
  --pending-window-in-days 30 \
  --region us-east-1
```

Cancel scheduled deletion when appropriate:

```bash
aws kms cancel-key-deletion \
  --key-id alias/legacy-application-data \
  --region us-east-1
```

### Production deletion controls

Before deleting a key:

- Identify every application and AWS resource that depends on it.
- Search encrypted backups and archived data.
- Verify that no required ciphertext depends on the key.
- Check cross-account usage.
- Review retention and compliance requirements.
- Obtain required approvals.
- Use a controlled waiting period.
- Maintain an inventory of key dependencies.

Deleting a KMS key can make dependent ciphertext permanently unrecoverable.

## KMS Integration with AWS Services

KMS integrates with many AWS services to provide encryption at rest.

### Common integrations

| AWS service | KMS use |
|---|---|
| Amazon S3 | Server-side encryption with KMS keys |
| Amazon EBS | Encryption of volumes and snapshots |
| Amazon RDS | Database and snapshot encryption |
| Amazon DynamoDB | Encryption at rest |
| Amazon SQS | Server-side message encryption |
| Amazon SNS | Server-side topic encryption |
| AWS Secrets Manager | Secret encryption |
| Amazon EFS | Encryption at rest |
| CloudWatch Logs | Log group encryption |
| AWS Backup | Encryption of backup data |
| Amazon Redshift | Data warehouse encryption |

Service integration requirements differ.

Some services use KMS grants, service-linked roles, or service principals. Review the relevant service's KMS authorization requirements.

### S3 SSE-KMS

S3 supports server-side encryption using KMS keys.

When a client uploads an object:

1. The client sends an S3 request.
2. S3 uses the configured encryption mode.
3. S3 requests the required cryptographic operation from KMS.
4. KMS authorizes the operation.
5. S3 stores the encrypted object.

For SSE-KMS, access can depend on both S3 permissions and KMS permissions.

A principal may have `s3:GetObject` permission but still fail to retrieve an object if it lacks the required KMS decryption permission.

### S3 configuration example

```bash
aws s3api put-bucket-encryption \
  --bucket application-private-data \
  --server-side-encryption-configuration '{
    "Rules": [
      {
        "ApplyServerSideEncryptionByDefault": {
          "SSEAlgorithm": "aws:kms",
          "KMSMasterKeyID": "alias/application-data"
        },
        "BucketKeyEnabled": true
      }
    ]
  }'
```

S3 Bucket Keys can reduce KMS request costs for supported SSE-KMS workloads.

They change how S3 uses KMS to protect object encryption keys, so evaluate the associated security and audit implications.

## KMS with Python Applications

Python applications commonly use KMS through `boto3`.

### Install dependency

```bash
pip install boto3
```

### Create a KMS client

```python
import boto3

kms_client = boto3.client(
    "kms",
    region_name="us-east-1",
)
```

In production, use the AWS SDK credential provider chain.

For AWS workloads, prefer:

- ECS task roles.
- EKS workload identity.
- EC2 instance profiles.
- Lambda execution roles.

Avoid hardcoding AWS access keys in application code or Docker images.

### Generate a data key

```python
import boto3

kms_client = boto3.client(
    "kms",
    region_name="us-east-1",
)

response = kms_client.generate_data_key(
    KeyId="alias/application-data",
    KeySpec="AES_256",
    EncryptionContext={
        "application": "document-service",
        "environment": "production",
    },
)

plaintext_data_key = response["Plaintext"]
encrypted_data_key = response["CiphertextBlob"]
```

The plaintext data key should be used only for the immediate encryption operation and discarded as soon as practical.

For production data encryption, use a well-reviewed envelope-encryption implementation rather than inventing a custom cryptographic storage format.

### Decrypt a data key

```python
response = kms_client.decrypt(
    CiphertextBlob=encrypted_data_key,
    KeyId="alias/application-data",
    EncryptionContext={
        "application": "document-service",
        "environment": "production",
    },
)

plaintext_data_key = response["Plaintext"]
```

The encryption context must match the original encryption operation.

Do not log plaintext data keys, encrypted key blobs unnecessarily, or sensitive plaintext payloads.

## Envelope Encryption for Application Data

A common backend use case is encrypting sensitive records before storing them in PostgreSQL or object storage.

For example:

```text
Application
  |
  | GenerateDataKey
  v
AWS KMS
  |
  | Plaintext data key + encrypted data key
  v
Application
  |
  | Encrypt payload locally
  v
PostgreSQL / S3
  |
  +-- Ciphertext
  +-- Encrypted data key
  +-- Encryption metadata
```

A practical encrypted record might contain:

| Field | Purpose |
|---|---|
| `ciphertext` | Encrypted application payload |
| `encrypted_data_key` | Data key encrypted by KMS |
| `kms_key_arn` | KMS key used to protect the data key |
| `encryption_context` | Required non-secret context, if used |
| `algorithm` | Encryption algorithm and format version |
| `created_at` | Encryption metadata timestamp |

Use authenticated encryption such as AES-GCM for application payloads.

Each encryption operation must use a unique nonce for a given AES-GCM key. Nonce reuse can compromise confidentiality and integrity.

Use a maintained cryptographic library and a versioned encryption format. Do not implement cryptographic primitives manually.

## KMS with Django and FastAPI

KMS can be integrated into backend services through a dedicated encryption abstraction.

Avoid calling KMS directly from every model method or route handler.

A service-layer abstraction improves:

- Testability.
- Error handling.
- Key configuration management.
- Encryption format consistency.
- Migration between keys.
- Observability.

Example service structure:

```text
backend/
  ├── config/
  │   └── settings.py
  ├── security/
  │   ├── kms_client.py
  │   ├── encryption_service.py
  │   └── encryption_models.py
  ├── documents/
  │   ├── models.py
  │   ├── services.py
  │   └── api.py
  └── tests/
      └── test_encryption_service.py
```

### Production integration recommendations

- Use IAM workload roles for KMS access.
- Keep KMS calls outside database transaction-critical sections where possible.
- Use bounded network timeouts and retries.
- Handle throttling with exponential backoff and jitter.
- Do not retry authorization failures indefinitely.
- Cache only data that is safe to cache.
- Avoid caching plaintext data keys beyond the required operation.
- Make encryption metadata versioned and recoverable.
- Use mocks for unit tests and controlled AWS integration tests for end-to-end validation.

## Cross-Account KMS Access

KMS supports cross-account access through key policies and IAM permissions.

A common architecture centralizes encryption keys in a security account while applications run in separate workload accounts.

```mermaid
flowchart TD
    A[Workload Account] --> B[Application IAM Role]
    B --> C[Cross-account KMS Request]
    C --> D[Security Account KMS Key]
    D --> E[Key Policy Evaluation]
    E --> F[Cryptographic Operation]
    F --> A
```

Cross-account access generally requires:

1. A key policy in the key-owning account that permits the external account or principal.
2. An IAM policy in the consuming account that grants the required KMS operations.
3. Correct organization and service control policy configuration.
4. Any required grants or service-specific permissions.

### Cross-account design considerations

- Use explicit account and role ARNs.
- Avoid granting broad access to an entire external account unless required.
- Separate key administration from key usage.
- Monitor cross-account cryptographic operations.
- Test both positive and negative authorization paths.
- Account for Region restrictions and service integration requirements.

KMS keys are Regional resources. Cross-account access does not make a key globally available.

## Multi-Region KMS Keys

KMS supports multi-Region keys for selected key types and configurations.

A multi-Region key consists of related Regional keys that share compatible key material and key identifiers.

It allows cryptographic operations in multiple Regions without requiring the same ciphertext to be re-encrypted solely because the application moved between those Regions.

### Why multi-Region keys exist

They support architectures that require:

- Cross-Region disaster recovery.
- Regional application deployments.
- Encrypted data replication.
- Cryptographic interoperability across Regions.

### Architecture

```mermaid
flowchart TD
    A[Primary Region] --> B[Primary Multi-Region Key]
    C[Secondary Region] --> D[Replica Multi-Region Key]

    B <--> D
    A --> E[Encrypted Application Data]
    C --> F[Replicated Encrypted Data]
```

### Important limitations

- Multi-Region keys are still separate Regional KMS resources.
- Key policies and aliases are managed per Region.
- Replicas must be created and managed deliberately.
- Multi-Region keys do not automatically replicate application data.
- They do not replace backup and disaster recovery planning.
- Service integrations may have specific multi-Region constraints.

Use multi-Region keys only when the application requires cross-Region cryptographic compatibility.

For many workloads, independent Regional keys with controlled re-encryption workflows are sufficient.

## KMS Performance and Scalability

KMS is a managed service, but applications still need to account for API latency, request quotas, and cryptographic operation volume.

### Performance considerations

- KMS calls introduce network latency.
- Direct KMS encryption is unsuitable for large payloads.
- Envelope encryption reduces KMS operations for bulk data.
- Excessive data-key generation can increase request volume and cost.
- Concurrent workloads can encounter request throttling.
- Cross-Region KMS calls can increase latency.

### Scalability recommendations

- Use envelope encryption for application payloads.
- Avoid KMS calls for every individual record when a safe data-key reuse strategy is appropriate.
- Use SDK retry behavior with bounded attempts and backoff.
- Monitor KMS request rates and throttling.
- Keep cryptographic operations in the application's intended Region.
- Design batch processing to avoid synchronized request bursts.

Data-key caching can reduce KMS calls, but it increases the lifetime and reuse of plaintext data keys. If used, define strict limits for time, number of encryptions, and data volume, and assess the security implications.

### KMS quotas

KMS enforces request quotas that vary by operation, Region, and key type.

Production systems should:

- Review current Regional quotas.
- Monitor throttling errors.
- Request quota increases when justified.
- Load-test encryption workflows.
- Avoid assuming all cryptographic operations have identical throughput limits.

## Security Best Practices

### Key access control

- Use customer-managed keys when custom access control is required.
- Separate key administrators from key users.
- Restrict `kms:PutKeyPolicy`.
- Restrict `kms:ScheduleKeyDeletion`.
- Grant only required cryptographic operations.
- Use conditions to constrain key usage where appropriate.
- Review grants regularly.

### Application security

- Use IAM roles instead of long-term credentials.
- Never log plaintext data keys.
- Avoid storing plaintext encryption keys in databases.
- Use authenticated encryption for application-level payloads.
- Validate encryption context.
- Protect ciphertext metadata from unauthorized modification.
- Use secure memory-handling practices where practical.

### Key lifecycle security

- Enable rotation where supported and required.
- Monitor key disablement and deletion events.
- Maintain an inventory of key dependencies.
- Use deletion waiting periods and approval workflows.
- Test recovery using retained encrypted backups.
- Document key ownership and operational responsibilities.

### Separation of duties

A secure KMS design separates key administration from routine cryptographic usage.

For example:

| Role | Responsibilities |
|---|---|
| Security administrator | Manage key policies and lifecycle |
| Application role | Encrypt and decrypt permitted application data |
| Platform team | Provision KMS resources through IaC |
| Auditor | Review CloudTrail and key configuration |
| Incident responder | Investigate suspicious cryptographic activity |

The application role should not be able to modify the key policy or schedule deletion unless explicitly required.

## Monitoring and Auditing

KMS operations should be monitored as part of the broader security and operational monitoring strategy.

### CloudTrail

CloudTrail records supported KMS API activity.

Important events include:

- `CreateKey`
- `PutKeyPolicy`
- `EnableKeyRotation`
- `DisableKey`
- `ScheduleKeyDeletion`
- `CancelKeyDeletion`
- `Encrypt`
- `Decrypt`
- `GenerateDataKey`
- `ReEncrypt`
- `CreateGrant`
- `RevokeGrant`

Use CloudTrail to investigate:

- Unexpected decrypt operations.
- Changes to key policies.
- Key deletion attempts.
- Unexpected cross-account usage.
- Unusual application-role activity.

### CloudWatch

Monitor relevant service and application metrics.

| Metric or signal | Why it matters |
|---|---|
| KMS request volume | Identifies usage growth |
| Throttling errors | Indicates quota pressure |
| Cryptographic failures | May indicate configuration or authorization issues |
| API latency | Identifies performance degradation |
| Key state changes | Detects operational changes |
| Decrypt failures | May indicate missing permissions or incorrect encryption context |

KMS API activity should be correlated with application request IDs where possible.

Do not assume every application-level failure will appear as a dedicated KMS CloudWatch metric. Emit application metrics for cryptographic operation outcomes.

## Cost Considerations

KMS pricing generally depends on key type, key storage, and cryptographic request volume.

Potential cost drivers include:

- Customer-managed key charges.
- Cryptographic API requests.
- Multi-Region key replicas.
- Imported key material configurations.
- AWS service encryption integrations.
- High-volume envelope encryption workflows.

### Cost optimization

- Use AWS-managed keys when custom key controls are unnecessary.
- Use envelope encryption for large data workloads.
- Enable S3 Bucket Keys for supported SSE-KMS workloads when appropriate.
- Avoid unnecessary data-key generation.
- Monitor KMS API request volume.
- Review unused customer-managed keys.
- Do not disable security controls solely to reduce cost.

Cost optimization must preserve required access control, auditability, and key lifecycle guarantees.

## Disaster Recovery Considerations

KMS key availability is part of the application's data recovery strategy.

Encrypted backups are useful only if the required key material remains available.

A disaster recovery plan should include:

- Key inventory and ownership.
- Key policy recovery procedures.
- Backup encryption dependencies.
- Cross-Region key strategy.
- Key replication or re-encryption procedures.
- Access to required IAM roles.
- Recovery testing.
- Key deletion protection and approval controls.

### Recovery scenarios

| Scenario | Consideration |
|---|---|
| Application Region unavailable | Use a supported Regional recovery design |
| KMS key disabled | Re-enable only after authorization and incident review |
| Key scheduled for deletion | Cancel deletion before the waiting period ends if recovery is required |
| Key permanently deleted | Ciphertext protected only by that key may become unrecoverable |
| Cross-account access failure | Validate both key policy and caller IAM permissions |
| Backup restored in another Region | Ensure the destination environment can use the required key |

Do not treat multi-Region keys as a substitute for backup testing.

A production recovery exercise should restore encrypted data and verify successful decryption using the intended recovery roles.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is a problem | Recommended approach |
|---|---|---|
| Using KMS `Encrypt` for large files | Direct encryption has a small plaintext limit | Use envelope encryption |
| Confusing key policies with IAM policies | IAM permissions may not be sufficient | Verify the key policy authorization model |
| Giving applications `kms:*` | Creates excessive cryptographic and administrative permissions | Grant only required operations |
| Deleting a key without dependency analysis | Existing ciphertext may become unrecoverable | Maintain a key dependency inventory |
| Assuming rotation re-encrypts all data | Rotation preserves access to old ciphertext but does not migrate application data | Plan re-encryption separately when required |
| Logging plaintext data keys | Exposes the ability to decrypt application data | Never log key material |
| Treating encryption context as secret | Context is not confidential | Use non-sensitive metadata only |
| Ignoring KMS throttling | High-volume applications can fail under load | Monitor quotas and use bounded retries |
| Using aliases as permanent key identity | Aliases can be reassigned | Track key ARNs and manage alias changes |
| Sharing key administration with application roles | A compromised application can alter key access | Separate administration and usage roles |
| Assuming cross-account access requires only IAM permissions | KMS key policy authorization is also required | Configure both accounts correctly |
| Assuming encrypted backups are always recoverable | Required key material may be unavailable | Test full restore and decryption workflows |

## Testing Strategy

KMS integration testing should cover authorization, encryption correctness, lifecycle behavior, and operational failure handling.

### Unit tests

Mock KMS API interactions and verify:

- Correct key identifier is used.
- Encryption context is passed consistently.
- Encrypted data keys are stored with ciphertext.
- Plaintext data keys are not logged.
- Decryption failures are handled safely.
- KMS throttling is handled according to retry policy.

### Integration tests

Use a dedicated non-production KMS key and test:

| Scenario | Expected result |
|---|---|
| Authorized encryption | Encryption succeeds |
| Authorized decryption | Original plaintext is recovered |
| Wrong encryption context | Decryption fails |
| Missing `kms:Encrypt` permission | Encryption is denied |
| Missing `kms:Decrypt` permission | Decryption is denied |
| Disabled key | Cryptographic operation is rejected |
| Invalid key identifier | Request fails |
| Throttling response | Bounded retry behavior is applied |
| Key rotation | Existing ciphertext remains decryptable |
| Cross-account access | Only configured principals can use the key |

### Recovery tests

- Restore encrypted backups.
- Verify KMS key availability.
- Validate key policy recovery.
- Test cross-Region access where applicable.
- Confirm that the application can decrypt historical data.
- Verify that key deletion controls prevent accidental data loss.

## Key Takeaways

- AWS KMS centralizes cryptographic key management, access control, and auditing for AWS applications and services.
- Customer-managed keys provide granular policy, lifecycle, and cross-account controls, but introduce operational responsibilities.
- Envelope encryption uses data keys for bulk encryption while KMS protects those keys.
- Key policies, IAM policies, and grants must be evaluated together to determine effective access.
- Key rotation, monitoring, dependency inventory, and tested recovery procedures are essential to preventing permanent data loss.