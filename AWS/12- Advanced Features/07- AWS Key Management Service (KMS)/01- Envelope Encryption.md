# 01- Envelope Encryption

## Overview

Envelope encryption is a cryptographic pattern in which data is encrypted using a dedicated data encryption key (DEK), and that DEK is subsequently encrypted using another key managed by a trusted key management system.

In AWS, envelope encryption is commonly implemented using AWS Key Management Service (KMS).

Instead of sending large application payloads to KMS for encryption, an application uses KMS to generate or protect a data key locally. The application encrypts the actual data using the plaintext data key and stores the encrypted data key alongside the ciphertext.

This approach separates data encryption from key protection.

Envelope encryption is widely used for:

- Encrypting files uploaded to Amazon S3.
- Protecting sensitive database fields.
- Encrypting documents and application records.
- Securing messages exchanged between microservices.
- Encrypting backups and archived data.
- Protecting application data in PostgreSQL, Redis, and object storage.
- Implementing customer-managed encryption keys.

## Why Envelope Encryption Exists

AWS KMS provides cryptographic operations and centralized key management, but it is not designed to encrypt arbitrary large application payloads directly.

The KMS `Encrypt` API has a plaintext size limit of 4,096 bytes for symmetric encryption keys.

Encrypting large files or database records directly through KMS is therefore impractical.

Envelope encryption solves this problem by using two encryption layers:

1. A data encryption key encrypts the application data.
2. A KMS key encrypts the data encryption key.

The application performs bulk encryption locally using a cryptographic library, while KMS protects the key used for that encryption.

### Direct Encryption vs Envelope Encryption

| Characteristic | Direct KMS encryption | Envelope encryption |
|---|---|---|
| Data encryption | Performed by KMS | Performed locally |
| Key protection | KMS key | KMS key protects the DEK |
| Large payloads | Limited by KMS plaintext size limit | Suitable for large payloads |
| KMS API usage | Each encryption requires KMS | KMS primarily handles data keys |
| Application complexity | Lower for small values | Higher |
| Performance | Network-dependent KMS operation | Local bulk encryption |
| Typical use | Small secrets and configuration values | Files, records, and application data |

Envelope encryption is generally preferable when applications need to encrypt substantial amounts of data.

## Core Components

Envelope encryption involves several cryptographic components.

### AWS KMS Key

A KMS key is the root key used to protect data encryption keys.

It is a logical resource managed by AWS KMS. For symmetric encryption, the underlying key material is not exposed to the application.

The application uses KMS APIs to perform cryptographic operations without directly accessing the KMS key material.

Common key types include:

- AWS owned keys.
- AWS managed keys.
- Customer managed keys.

Customer managed keys provide additional control over key policies, rotation settings, grants, and lifecycle management.

**When to use customer managed keys:**

- Different applications require separate encryption boundaries.
- Data ownership or compliance requires explicit key control.
- Key policies must restrict access to particular workloads.
- Key rotation and lifecycle need to be managed explicitly.
- Cross-account encryption access must be controlled.

### Data Encryption Key (DEK)

A data encryption key is generated for encrypting application data.

The application receives a plaintext DEK and an encrypted representation of that same key.

The plaintext key is used locally for encryption and should be discarded from memory when no longer needed.

The encrypted DEK can be stored alongside the ciphertext.

### Encrypted Data Key

An encrypted data key is the DEK protected by a KMS key.

It is sometimes called a wrapped data key.

The encrypted DEK is not sufficient to encrypt or decrypt application data directly. The application must first ask KMS to decrypt it and recover the plaintext DEK.

### Ciphertext

Ciphertext is the encrypted application data produced using the DEK.

For authenticated encryption modes such as AES-GCM, the encrypted payload must also preserve the authentication tag and any required nonce or initialization vector.

### Component Relationship

```mermaid
flowchart TD
    A[AWS KMS Customer Managed Key] --> B[GenerateDataKey]
    B --> C[Plaintext DEK]
    B --> D[Encrypted DEK]

    C --> E[Local Encryption]
    F[Application Plaintext] --> E
    E --> G[Ciphertext]

    D --> H[Stored Encrypted DEK]
    G --> I[Stored Encrypted Data]

    H --> J[Encrypted Data Package]
    I --> J
```

The KMS key protects the DEK, while the DEK protects the application data.

## How Envelope Encryption Works

Envelope encryption has two primary operations:

- Encryption.
- Decryption.

### Encryption Lifecycle

The application requests a data key from AWS KMS using `GenerateDataKey`.

KMS performs the following operations:

1. Generates a cryptographically secure data key.
2. Returns the plaintext data key.
3. Encrypts the same data key under the specified KMS key.
4. Returns the encrypted data key.

The application then:

1. Uses the plaintext DEK to encrypt the application payload.
2. Stores the resulting ciphertext.
3. Stores the encrypted DEK.
4. Discards the plaintext DEK.

```mermaid
sequenceDiagram
    participant App as Backend Application
    participant KMS as AWS KMS
    participant Crypto as Local Cryptographic Library
    participant Storage as S3 or Database

    App->>KMS: GenerateDataKey(KMS Key, AES_256)
    KMS-->>App: Plaintext DEK + Encrypted DEK

    App->>Crypto: Encrypt plaintext using DEK
    Crypto-->>App: Ciphertext + Nonce + Authentication Tag

    App->>Storage: Store ciphertext and encrypted DEK
    App->>App: Discard plaintext DEK
```

### Decryption Lifecycle

When the application needs to decrypt the data:

1. Retrieve the ciphertext and encrypted DEK.
2. Send the encrypted DEK to KMS using `Decrypt`.
3. KMS verifies the encryption context when one was supplied.
4. KMS returns the plaintext DEK.
5. Use the plaintext DEK to decrypt and authenticate the ciphertext.
6. Discard the plaintext DEK.

```mermaid
sequenceDiagram
    participant App as Backend Application
    participant Storage as S3 or Database
    participant KMS as AWS KMS
    participant Crypto as Local Cryptographic Library

    App->>Storage: Retrieve encrypted data package
    Storage-->>App: Ciphertext + Encrypted DEK + Metadata

    App->>KMS: Decrypt(Encrypted DEK, Encryption Context)
    KMS-->>App: Plaintext DEK

    App->>Crypto: Decrypt and authenticate ciphertext
    Crypto-->>App: Original plaintext

    App->>App: Discard plaintext DEK
```

The application never needs direct access to the KMS key material.

## AWS KMS Data Key APIs

AWS KMS provides APIs specifically designed for envelope encryption.

### GenerateDataKey

`GenerateDataKey` generates a data key protected by a specified KMS key.

Important request parameters include:

| Parameter | Description |
|---|---|
| `KeyId` | KMS key identifier or ARN |
| `KeySpec` | Data key size, such as `AES_256` or `AES_128` |
| `EncryptionContext` | Optional authenticated context associated with the encrypted data key |
| `GrantTokens` | Optional grant tokens used for authorization propagation |

Example:

```bash
aws kms generate-data-key \
  --key-id alias/application-data-key \
  --key-spec AES_256
```

The response contains:

- `Plaintext`: The plaintext data key.
- `CiphertextBlob`: The encrypted data key.
- `KeyId`: The KMS key used.

The plaintext data key is returned as binary data. Avoid displaying it in terminal output or storing it in shell variables that may be exposed through command history or process inspection.

### GenerateDataKeyWithoutPlaintext

`GenerateDataKeyWithoutPlaintext` generates a protected data key without returning its plaintext form.

This API is useful when the application needs to provision an encrypted data key for later use but does not need to encrypt application data immediately.

It returns the encrypted data key, which can later be decrypted through KMS.

### Decrypt

`Decrypt` decrypts a previously encrypted data key.

Example:

```bash
aws kms decrypt \
  --ciphertext-blob fileb://encrypted-data-key.bin
```

For production systems, supply the expected encryption context when one was used during encryption.

KMS uses the encrypted data key metadata to identify the relevant key and enforce the associated cryptographic permissions.

### GenerateDataKey vs GenerateDataKeyWithoutPlaintext

| Feature | GenerateDataKey | GenerateDataKeyWithoutPlaintext |
|---|---|---|
| Generates a data key | Yes | Yes |
| Returns plaintext DEK | Yes | No |
| Returns encrypted DEK | Yes | Yes |
| Supports immediate local encryption | Yes | No |
| Typical use | Application-side data encryption | Provisioning protected keys for later use |

## Encryption Context

An encryption context is a set of non-secret key-value pairs associated with a KMS cryptographic operation.

It provides additional authenticated context for encryption and decryption.

For example:

```json
{
  "application": "customer-service",
  "environment": "production",
  "record_id": "customer-12345"
}
```

The encryption context is not encrypted. It is included in CloudTrail records for supported KMS operations and must not contain secrets or sensitive personal information.

When a data key is generated with an encryption context, the same context must be supplied when decrypting the encrypted data key.

If the context does not match, KMS rejects the decryption request.

### Why Encryption Context Matters

Encryption context helps prevent encrypted data keys from being used in an unintended application context.

For example, a data key encrypted for one customer record should not be silently reused as though it belonged to another record.

The context can also be incorporated into IAM or key policy conditions for supported KMS operations.

### Python Example

```python
import boto3

kms = boto3.client("kms")

encryption_context = {
    "application": "customer-service",
    "environment": "production",
    "record_id": "customer-12345",
}

response = kms.generate_data_key(
    KeyId="alias/application-data-key",
    KeySpec="AES_256",
    EncryptionContext=encryption_context,
)

plaintext_key = response["Plaintext"]
encrypted_key = response["CiphertextBlob"]
```

The encryption context should be constructed from trusted server-side values.

Do not accept an arbitrary encryption context from an untrusted client.

## Data Encryption Algorithms

AWS KMS protects the DEK, but the application performs bulk data encryption using a cryptographic library.

For symmetric data encryption, authenticated encryption is strongly preferred.

### AES-256-GCM

AES-GCM is an authenticated encryption mode that provides:

- Confidentiality.
- Integrity.
- Authentication of ciphertext.
- Optional additional authenticated data (AAD).

It is widely used for application-level envelope encryption.

Important parameters include:

| Parameter | Purpose |
|---|---|
| AES key | Encrypts and decrypts the data |
| Nonce | Ensures unique encryption operation context |
| Ciphertext | Encrypted application data |
| Authentication tag | Detects tampering |
| AAD | Authenticated but unencrypted metadata |

For AES-GCM, never reuse a nonce with the same encryption key.

A 96-bit nonce is the common recommended size for GCM.

The nonce does not need to be secret, but it must be stored with the encrypted payload.

### Why Authenticated Encryption Matters

Encryption without integrity protection may allow attackers to modify ciphertext without reliable detection.

Authenticated encryption ensures that modified ciphertext or associated authenticated data causes decryption to fail.

For application systems, use a maintained cryptographic library rather than implementing encryption algorithms manually.

## Implementing Envelope Encryption with Python

The following example uses:

- AWS KMS for data key generation and decryption.
- Boto3 for AWS API calls.
- `cryptography` for AES-256-GCM encryption.
- JSON for packaging encrypted data and metadata.

Install dependencies:

```bash
pip install boto3 cryptography
```

### Encryption Implementation

```python
import base64
import json
import os
from typing import Any

import boto3
from cryptography.hazmat.primitives.ciphers.aead import AESGCM


class EnvelopeEncryption:
    def __init__(self, key_id: str) -> None:
        self.kms = boto3.client("kms")
        self.key_id = key_id

    def encrypt(
        self,
        plaintext: bytes,
        record_id: str,
    ) -> dict[str, Any]:
        encryption_context = {
            "application": "customer-service",
            "environment": "production",
            "record_id": record_id,
        }

        response = self.kms.generate_data_key(
            KeyId=self.key_id,
            KeySpec="AES_256",
            EncryptionContext=encryption_context,
        )

        plaintext_key = response["Plaintext"]
        encrypted_data_key = response["CiphertextBlob"]

        nonce = os.urandom(12)

        try:
            aesgcm = AESGCM(plaintext_key)

            ciphertext = aesgcm.encrypt(
                nonce,
                plaintext,
                None,
            )

            return {
                "version": 1,
                "algorithm": "AES-256-GCM",
                "kms_key_id": response["KeyId"],
                "encrypted_data_key": base64.b64encode(
                    encrypted_data_key
                ).decode("ascii"),
                "nonce": base64.b64encode(nonce).decode("ascii"),
                "ciphertext": base64.b64encode(ciphertext).decode("ascii"),
                "record_id": record_id,
            }

        finally:
            del plaintext_key
```

The returned package contains everything required to recover the plaintext except the KMS permissions and encryption context.

The plaintext DEK is removed from the application variable after use. Python does not guarantee secure memory zeroization, so deleting a reference is not equivalent to erasing the key bytes from process memory.

### Decryption Implementation

```python
import base64
from typing import Any

import boto3
from cryptography.hazmat.primitives.ciphers.aead import AESGCM


class EnvelopeDecryption:
    def __init__(self) -> None:
        self.kms = boto3.client("kms")

    def decrypt(self, package: dict[str, Any]) -> bytes:
        if package.get("version") != 1:
            raise ValueError("Unsupported encrypted payload version")

        if package.get("algorithm") != "AES-256-GCM":
            raise ValueError("Unsupported encryption algorithm")

        record_id = package["record_id"]

        encryption_context = {
            "application": "customer-service",
            "environment": "production",
            "record_id": record_id,
        }

        encrypted_data_key = base64.b64decode(
            package["encrypted_data_key"],
            validate=True,
        )

        nonce = base64.b64decode(
            package["nonce"],
            validate=True,
        )

        ciphertext = base64.b64decode(
            package["ciphertext"],
            validate=True,
        )

        response = self.kms.decrypt(
            CiphertextBlob=encrypted_data_key,
            EncryptionContext=encryption_context,
        )

        plaintext_key = response["Plaintext"]

        try:
            if len(nonce) != 12:
                raise ValueError("Invalid AES-GCM nonce length")

            aesgcm = AESGCM(plaintext_key)

            return aesgcm.decrypt(
                nonce,
                ciphertext,
                None,
            )

        finally:
            del plaintext_key
```

The application reconstructs the expected encryption context using trusted server-side information.

The AES-GCM library verifies the authentication tag during decryption. If the ciphertext or nonce has been modified, decryption fails.

### Usage Example

```python
encryption = EnvelopeEncryption(
    key_id="alias/application-data-key",
)

decryption = EnvelopeDecryption()

plaintext = b"Confidential customer information"

encrypted_package = encryption.encrypt(
    plaintext=plaintext,
    record_id="customer-12345",
)

recovered_plaintext = decryption.decrypt(encrypted_package)

assert recovered_plaintext == plaintext
```

For production use, keep encryption and decryption components in a shared, tested cryptographic module.

The example demonstrates the cryptographic lifecycle. A production implementation should additionally validate package sizes, metadata, record ownership, and schema versions.

## Persisting Encrypted Data

An envelope-encrypted payload should store the encrypted DEK and the encrypted application data together.

A typical encrypted data package contains:

| Field | Description |
|---|---|
| `version` | Encryption package format version |
| `algorithm` | Data encryption algorithm |
| `kms_key_id` | KMS key identifier used for encryption |
| `encrypted_data_key` | DEK encrypted by KMS |
| `nonce` | AES-GCM nonce |
| `ciphertext` | Encrypted application data |
| `record_id` | Application record identifier |
| `metadata` | Non-sensitive application metadata |

The package can be stored in:

- Amazon S3.
- PostgreSQL.
- DynamoDB.
- Document databases.
- Encrypted message payloads.
- Backup storage.

### PostgreSQL Example

A relational table can store encrypted data and associated key metadata.

```sql
CREATE TABLE encrypted_customer_records (
    id UUID PRIMARY KEY,
    customer_id UUID NOT NULL,
    ciphertext BYTEA NOT NULL,
    encrypted_data_key BYTEA NOT NULL,
    nonce BYTEA NOT NULL,
    algorithm VARCHAR(50) NOT NULL,
    key_id TEXT NOT NULL,
    encryption_version INTEGER NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

For larger encrypted documents, store the ciphertext in Amazon S3 and retain the encrypted DEK and object metadata in PostgreSQL.

### S3 Object Architecture

```mermaid
flowchart TD
    A[Backend Service] --> B[AWS KMS]
    B --> C[Plaintext DEK]
    B --> D[Encrypted DEK]

    C --> E[Local AES-GCM Encryption]
    F[File Upload] --> E

    E --> G[Encrypted File]
    G --> H[Amazon S3]

    D --> I[PostgreSQL Metadata]
    H --> J[S3 Object Reference]
    I --> J
```

This architecture keeps bulk data encryption inside the application while using KMS to protect the data key.

For large files, use streaming or chunked authenticated encryption rather than loading the complete file into application memory.

## Encryption Context and Data Ownership

Encryption context should be designed as part of the data ownership model.

For a multi-tenant application, context may include:

```json
{
  "application": "document-service",
  "environment": "production",
  "tenant_id": "tenant-123",
  "document_id": "document-456"
}
```

This creates a cryptographic association between the encrypted data key and the intended application context.

However, encryption context alone does not provide application authorization.

The backend must still verify that the authenticated user is permitted to access the corresponding tenant and document.

### Multi-Tenant Considerations

- Derive tenant identifiers from trusted authorization context.
- Do not accept arbitrary tenant identifiers from client requests.
- Use consistent context keys and values.
- Avoid including sensitive personal information.
- Consider separate KMS keys for tenants requiring stronger isolation.
- Use key policies and IAM conditions where supported to enforce encryption-context restrictions.

## Key Rotation and Re-Encryption

Envelope encryption separates the DEK from the KMS key protecting it.

This allows key rotation without necessarily decrypting and re-encrypting the entire application dataset.

There are two distinct rotation operations.

### KMS Key Rotation

KMS key rotation changes the backing key material associated with a KMS key according to the supported rotation behavior.

For supported symmetric customer managed KMS keys, AWS KMS retains previous key material so existing ciphertext can continue to be decrypted.

Applications generally continue using the same KMS key identifier.

Automatic rotation does not require every encrypted DEK to be rewritten.

### Rewrapping Data Keys

Rewrapping changes which KMS key protects an existing encrypted DEK.

For example, an application may need to move encrypted data keys from an old customer managed key to a new customer managed key.

The `ReEncrypt` API can perform this operation without exposing the plaintext data key to the application.

Conceptually:

```mermaid
flowchart LR
    A[Encrypted DEK under Old KMS Key] --> B[KMS ReEncrypt]
    B --> C[Encrypted DEK under New KMS Key]

    D[Application Ciphertext] --> E[Unchanged]
```

The application ciphertext remains unchanged because the DEK itself has not changed.

### ReEncrypt Example

```python
import boto3

kms = boto3.client("kms")


def rewrap_data_key(
    encrypted_data_key: bytes,
    source_key_id: str,
    destination_key_id: str,
    encryption_context: dict[str, str],
) -> bytes:
    response = kms.re_encrypt(
        CiphertextBlob=encrypted_data_key,
        SourceKeyId=source_key_id,
        DestinationKeyId=destination_key_id,
        SourceEncryptionContext=encryption_context,
        DestinationEncryptionContext=encryption_context,
    )

    return response["CiphertextBlob"]
```

The source and destination encryption contexts must follow the intended cryptographic association.

For large datasets, rewrapping should be implemented as a controlled background migration with progress tracking and retry handling.

### Rotation Strategy Comparison

| Operation | Changes KMS backing material | Changes encrypted DEK | Changes application ciphertext |
|---|---|---|---|
| Automatic KMS key rotation | Yes | No | No |
| ReEncrypt | Uses destination key | Yes | No |
| Generate new DEK and encrypt again | Uses selected key | Yes | Yes |

Do not confuse automatic KMS key rotation with re-encryption of application data.

## Security Architecture

Envelope encryption provides a separation between data encryption and key management.

However, security depends on the complete application design.

### Least-Privilege IAM

The application should have only the permissions required for its encryption operations.

Common KMS permissions include:

| Permission | Purpose |
|---|---|
| `kms:GenerateDataKey` | Generate a protected data key |
| `kms:Decrypt` | Recover a plaintext data key |
| `kms:ReEncryptFrom` | Re-encrypt ciphertext using an existing key |
| `kms:ReEncryptTo` | Re-encrypt ciphertext under a destination key |
| `kms:DescribeKey` | Inspect key metadata |

The exact permissions depend on the application workflow.

A service that only encrypts new records may not need `kms:Decrypt`. A service that only reads existing encrypted records may not need `kms:GenerateDataKey`.

Use separate IAM roles for encryption and decryption workloads when the architecture benefits from that separation.

### KMS Key Policies

KMS key policies define who can use and administer a KMS key.

IAM permissions alone do not automatically grant access to a KMS key unless the key policy enables IAM-based authorization or otherwise delegates the required permissions.

A production design should explicitly review:

- Key administrators.
- Key users.
- Cross-account access.
- Service roles.
- Key deletion permissions.
- Key rotation permissions.
- Grant management permissions.

Avoid granting unrestricted `kms:*` permissions to application workloads.

### Encryption Context Conditions

KMS key policies and IAM policies can use encryption-context conditions for supported operations.

This can restrict key usage to operations carrying an expected context.

For example, a policy may require an application identifier in the encryption context.

This provides an additional authorization boundary, but the context is supplied by the caller. It must be designed carefully and cannot replace application-level authorization.

### Plaintext DEK Handling

The plaintext DEK is highly sensitive.

Treat it as a short-lived secret.

Best practices:

- Keep plaintext keys in memory only as long as required.
- Never write plaintext keys to logs.
- Never store plaintext keys in databases or object storage.
- Avoid passing keys through environment variables.
- Do not include plaintext keys in exceptions or telemetry.
- Avoid unnecessary copies of key material.
- Use process isolation for sensitive cryptographic workloads where appropriate.
- Restrict debugging and memory-dump access.

Python does not provide guaranteed secure zeroization of immutable byte objects. Deleting a variable reference does not guarantee that the underlying memory has been overwritten.

For workloads requiring strict memory-handling guarantees, evaluate a suitable cryptographic implementation and runtime architecture.

## Performance and Scalability

Envelope encryption reduces the need to send bulk application data to KMS.

However, generating or decrypting data keys still requires KMS API calls.

### Performance Factors

| Factor | Impact | Recommendation |
|---|---|---|
| KMS API latency | Adds network latency to key operations | Reuse encrypted DEKs where appropriate |
| Data size | Affects local encryption time and memory usage | Use streaming encryption for large files |
| KMS request volume | Affects throughput and cost | Choose an appropriate DEK lifecycle |
| Lambda cold starts | Can increase first-request latency | Keep initialization lightweight |
| Concurrent encryption | Increases KMS and application workload | Monitor concurrency and service quotas |
| Repeated decryption | Adds KMS calls | Use carefully scoped DEK caching when justified |

### DEK Reuse Strategies

A common design decision is whether to generate a new DEK for every encrypted object or reuse a DEK across multiple objects.

| Strategy | Advantages | Limitations |
|---|---|---|
| One DEK per object | Stronger isolation and simpler key lifecycle | More KMS API calls |
| One DEK per batch | Reduces KMS calls | Larger compromise impact |
| Long-lived shared DEK | Lower key-generation overhead | Greater key exposure and rotation complexity |

For sensitive records, generating a separate DEK per object is a strong default.

If a DEK is reused, enforce strict limits on the amount of data encrypted under that key and the number of encryption operations.

For AES-GCM, nonce uniqueness under a given key is critical. Never generate nonces using a predictable counter that can reset across processes unless the design guarantees global uniqueness.

### Caching Decrypted Data Keys

Applications may cache plaintext DEKs to reduce repeated KMS calls.

This improves performance but increases the period during which sensitive key material remains available in application memory.

If caching is necessary:

- Use short expiration periods.
- Scope cache entries to the exact encrypted data key and encryption context.
- Avoid shared caches such as Redis for plaintext DEKs unless there is a carefully reviewed security design.
- Never cache keys without a defined eviction policy.
- Monitor memory exposure and process access.
- Ensure cache invalidation follows the application's security requirements.

Caching encrypted DEKs is generally less sensitive because they cannot be used without successful KMS decryption.

## Reliability and Disaster Recovery

Envelope encryption introduces a dependency on the availability and lifecycle of the KMS key.

Even if encrypted data remains intact, it may become inaccessible if the required KMS key is disabled, deleted, or unavailable.

### Key Availability

Important operational scenarios include:

- KMS key disabled.
- KMS key scheduled for deletion.
- KMS access denied.
- IAM role permissions removed.
- KMS API throttling.
- Regional KMS service disruption.
- Encryption context mismatch.

Applications should handle these failures explicitly.

Do not interpret a KMS decryption failure as corrupted application ciphertext without inspecting the actual error.

### Disaster Recovery Strategy

For critical data:

- Keep encrypted data and encrypted DEKs backed up together.
- Preserve KMS key identifiers and encryption metadata.
- Document key ownership and recovery procedures.
- Restrict key deletion permissions.
- Test restoration using the actual recovery role.
- Plan for cross-Region recovery.
- Ensure destination keys and policies are available in the recovery Region.

A backup of ciphertext without the ability to decrypt its encrypted DEK is not a usable backup.

### Cross-Region Considerations

KMS keys are Regional resources unless using supported multi-Region key functionality.

For cross-Region disaster recovery, choose a deliberate strategy:

- Use independent Regional KMS keys and re-encrypt data keys.
- Use supported multi-Region KMS keys where appropriate.
- Replicate encrypted data and associated metadata.
- Validate permissions and encryption context in the recovery Region.

Do not assume that an encrypted data key protected by one Regional KMS key can automatically be decrypted in another Region.

## Monitoring and Auditing

KMS operations are security-sensitive and should be monitored.

AWS CloudTrail records KMS API activity, including supported cryptographic operations.

Important operations to monitor include:

- `GenerateDataKey`
- `GenerateDataKeyWithoutPlaintext`
- `Decrypt`
- `Encrypt`
- `ReEncrypt`
- `CreateGrant`
- `DisableKey`
- `ScheduleKeyDeletion`

### Operational Signals

| Signal | Why it matters |
|---|---|
| KMS access denied errors | May indicate IAM or key policy problems |
| Decryption failures | May indicate incorrect context, wrong key, or corrupted metadata |
| KMS throttling | Indicates request volume or quota pressure |
| Unexpected key usage | May indicate compromised credentials or application behavior |
| Key disablement | Can make encrypted data inaccessible |
| Scheduled key deletion | Can create permanent data-loss risk |

Use CloudWatch and CloudTrail to build operational dashboards and alerts.

Encryption context is visible in relevant audit records, so never include secrets or sensitive personal information in it.

## Cost Considerations

Envelope encryption reduces the amount of data sent to KMS, but KMS cryptographic API requests are still billable according to the applicable pricing model.

Cost depends on:

- Number of data keys generated.
- Number of data keys decrypted.
- Frequency of re-encryption operations.
- KMS key type and configuration.
- CloudTrail event storage and analysis.
- Application workload volume.
- Data retention and backup requirements.

Generating one DEK per object provides stronger isolation but increases KMS request volume.

Reusing DEKs can reduce request volume, but introduces additional security and lifecycle complexity.

Evaluate cost and security together rather than optimizing only for API request count.

## Production Best Practices

### Cryptographic Design

- Use AWS KMS to protect data encryption keys.
- Use authenticated encryption such as AES-256-GCM for application data.
- Generate cryptographically secure nonces.
- Never reuse a nonce with the same AES-GCM key.
- Store nonce, authentication tag, encrypted DEK, and algorithm metadata.
- Version the encrypted data package format.
- Validate encrypted payload metadata before decryption.

### Key Management

- Prefer customer managed KMS keys when explicit control is required.
- Apply least-privilege IAM permissions.
- Restrict KMS key administration separately from key usage.
- Define key rotation and rewrapping strategies.
- Protect against accidental key deletion.
- Test key recovery and disaster recovery procedures.

### Application Engineering

- Keep encryption logic in a dedicated module.
- Avoid implementing cryptographic primitives manually.
- Separate encryption and decryption permissions where appropriate.
- Keep plaintext DEKs short-lived.
- Use trusted server-side values for encryption context.
- Make encryption and decryption operations observable.
- Use streaming or chunked authenticated encryption for large files.

### Deployment

- Manage KMS keys and policies through infrastructure as code.
- Review key policy changes before deployment.
- Avoid embedding KMS key identifiers as assumptions throughout application code.
- Use aliases or configuration-driven key selection where appropriate.
- Test encryption and decryption using the actual application IAM roles.
- Maintain backward compatibility for previously encrypted payload formats.

## Common Mistakes and Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Encrypting large files directly with KMS | KMS symmetric encryption has a 4 KB plaintext limit | Use envelope encryption |
| Storing plaintext DEKs | Exposes the key required to decrypt application data | Store only encrypted DEKs |
| Reusing AES-GCM nonces with the same key | Can compromise confidentiality and integrity | Guarantee nonce uniqueness |
| Omitting the nonce from stored metadata | Makes decryption impossible | Persist the nonce with ciphertext |
| Ignoring authentication tags | Prevents reliable tamper detection | Use authenticated encryption |
| Using different encryption contexts during decryption | KMS rejects the operation | Reconstruct the exact expected context |
| Putting sensitive data in encryption context | Context can appear in audit records | Use non-sensitive identifiers |
| Assuming KMS rotation re-encrypts application data | Automatic rotation does not rewrite ciphertext or encrypted DEKs | Use rewrapping or data re-encryption when required |
| Deleting a KMS key without checking dependencies | Existing encrypted data may become permanently inaccessible | Audit key usage and retention before deletion |
| Caching plaintext DEKs indefinitely | Increases exposure if the application is compromised | Use short-lived, scoped caching |
| Treating encryption context as authorization | Context does not replace application access control | Enforce authorization independently |
| Backing up ciphertext without key recovery planning | Data may be unrecoverable | Preserve key lifecycle and recovery procedures |

## Key Takeaways

- Envelope encryption uses a data encryption key to encrypt application data and an AWS KMS key to protect that data key.
- `GenerateDataKey` returns both plaintext and encrypted data keys, allowing bulk encryption to happen locally without sending application payloads to KMS.
- Authenticated encryption such as AES-256-GCM provides confidentiality and integrity; nonce uniqueness and secure metadata handling are essential.
- KMS key rotation, data-key rewrapping, and full data re-encryption are different operations with different migration implications.
- Production envelope encryption requires least-privilege IAM, secure plaintext key handling, encryption-context discipline, monitoring, and tested disaster recovery procedures.