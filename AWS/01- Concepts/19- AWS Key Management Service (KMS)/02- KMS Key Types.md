# 02- KMS Key Types

## Overview

AWS Key Management Service (KMS) supports several cryptographic key types designed for different security and application requirements. Selecting the correct key type determines which cryptographic operations are available, how data is protected, how keys are distributed, and how applications integrate with KMS.

KMS keys are logical resources that provide access to cryptographic key material. The material may be generated and stored by AWS KMS or imported from an external source, depending on the key configuration. Applications generally interact with a KMS key through its key ID, ARN, or alias rather than accessing the underlying material directly.

Key types should be selected based on the cryptographic operation:

- **Symmetric encryption keys** protect application data and are commonly used for envelope encryption.
- **Asymmetric encryption keys** support public-key encryption and digital signatures.
- **HMAC keys** generate and verify message authentication codes.
- **Multi-Region keys** support cryptographic operations across related Regional KMS keys.

A key type is different from a key origin, key specification, key usage, or key rotation configuration. These properties describe separate aspects of a KMS key.

## KMS Key Classification

KMS key configurations can be understood through several independent dimensions.

| Dimension | Examples | Purpose |
|---|---|---|
| Key type | Symmetric, asymmetric, HMAC | Determines cryptographic behavior |
| Key specification | `SYMMETRIC_DEFAULT`, `RSA_2048`, `ECC_NIST_P256`, `HMAC_256` | Defines the algorithm family and key size |
| Key usage | `ENCRYPT_DECRYPT`, `SIGN_VERIFY`, `GENERATE_VERIFY_MAC` | Restricts permitted cryptographic operations |
| Key origin | `AWS_KMS`, `EXTERNAL`, `AWS_CLOUDHSM` | Defines where key material originates |
| Regional configuration | Regional, multi-Region | Determines whether related keys can operate across Regions |
| Rotation configuration | Automatic, on-demand, disabled | Defines key-material rotation behavior where supported |

These dimensions are related but should not be treated as interchangeable.

For example, a customer-managed symmetric KMS key with `AWS_KMS` origin and `ENCRYPT_DECRYPT` usage is a different configuration from an asymmetric RSA key with `SIGN_VERIFY` usage.

## Symmetric Encryption Keys

### What They Are

A symmetric encryption key uses the same secret key material for encryption and decryption.

AWS KMS primarily uses symmetric keys for protecting application data, encrypting data keys, and integrating with AWS services.

The standard symmetric encryption specification in KMS is:

```text
SYMMETRIC_DEFAULT
```

For symmetric encryption operations, KMS uses authenticated encryption with an AES-GCM-based cryptographic implementation.

### How Symmetric Encryption Works

The application sends plaintext to KMS through an authorized API operation. KMS performs the cryptographic operation using protected key material and returns ciphertext.

Decryption requires access to the same KMS key and the appropriate permissions.

```mermaid
sequenceDiagram
    participant App as Backend Application
    participant KMS as AWS KMS

    App->>KMS: Encrypt(KeyId, Plaintext)
    KMS->>KMS: Authorize request
    KMS->>KMS: Encrypt using symmetric key
    KMS-->>App: CiphertextBlob

    App->>KMS: Decrypt(CiphertextBlob)
    KMS->>KMS: Authorize request
    KMS->>KMS: Decrypt using key material
    KMS-->>App: Plaintext
```

The application does not receive the underlying KMS key material.

### Supported Operations

Common operations include:

| Operation | Purpose |
|---|---|
| `Encrypt` | Encrypts plaintext directly |
| `Decrypt` | Decrypts ciphertext |
| `GenerateDataKey` | Generates a plaintext data key and an encrypted copy |
| `GenerateDataKeyWithoutPlaintext` | Generates an encrypted data key without returning plaintext |
| `ReEncrypt` | Re-encrypts ciphertext under another KMS key |
| `GenerateDataKeyPair` | Generates a data key pair for supported encryption workflows |

Direct symmetric KMS encryption supports plaintext up to 4,096 bytes. Larger payloads should use envelope encryption.

### Envelope Encryption

Envelope encryption is the standard approach for protecting application data larger than the direct KMS encryption limit.

Instead of sending the entire payload to KMS, the application requests a data key and performs bulk encryption locally.

The workflow is:

1. The application calls `GenerateDataKey`.
2. KMS returns a plaintext data key and an encrypted copy.
3. The application encrypts the payload using the plaintext data key.
4. The application stores the ciphertext and encrypted data key.
5. The plaintext data key is discarded as soon as practical.
6. During decryption, the application sends the encrypted data key to KMS.
7. KMS returns the plaintext data key.
8. The application decrypts the payload and discards the plaintext key.

```mermaid
sequenceDiagram
    participant App as Backend Application
    participant KMS as AWS KMS
    participant DB as Database or Object Storage

    App->>KMS: GenerateDataKey(KeyId)
    KMS-->>App: Plaintext Data Key + Encrypted Data Key

    App->>App: Encrypt payload using AES-GCM
    App->>App: Discard plaintext data key
    App->>DB: Store ciphertext + encrypted data key + metadata

    Note over App,DB: Later: data retrieval

    App->>DB: Retrieve encrypted payload and data key
    DB-->>App: Ciphertext + Encrypted Data Key
    App->>KMS: Decrypt(Encrypted Data Key)
    KMS-->>App: Plaintext Data Key
    App->>App: Decrypt payload
    App->>App: Discard plaintext data key
```

### Python Example: Generate a Data Key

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

# Encrypt application data locally using a maintained
# authenticated-encryption library such as AES-GCM.
#
# Store:
# - encrypted application payload
# - encrypted_data_key
# - encryption algorithm and format version
#
# Never log or persist plaintext_data_key.
```

The example demonstrates data-key generation only. A production implementation must also define a versioned ciphertext format, nonce handling, authentication-tag handling, and secure plaintext-key lifecycle management.

For AES-GCM, a nonce must never be reused with the same encryption key. Use a cryptographic library rather than implementing encryption primitives manually.

### Advantages

- Suitable for high-volume application data encryption.
- Integrates with most AWS storage and messaging services.
- Supports envelope encryption.
- Keeps master key material within the KMS security boundary.
- Avoids distributing a long-lived master encryption key to application instances.

### Limitations

- Direct encryption has a 4,096-byte plaintext limit.
- Applications need a separate encryption format for large payloads.
- KMS API calls introduce network latency.
- Requests are subject to KMS quotas and throttling.
- Access to a key does not automatically provide application-level authorization to individual records.

### When to Use

Use symmetric keys for:

- Encrypting application configuration and sensitive payloads.
- Protecting database fields through envelope encryption.
- Encrypting files uploaded to S3.
- Encrypting data keys used by backend services.
- Integrating with EBS, RDS, DynamoDB, SQS, SNS, and other AWS services.
- Protecting secrets and application data with customer-managed key policies.

## Asymmetric Keys

### What They Are

Asymmetric cryptography uses a mathematically related public and private key pair.

The public key can be distributed to other systems, while the private key must remain protected.

AWS KMS supports asymmetric keys for public-key encryption and digital signatures.

The two primary usage configurations are:

- `ENCRYPT_DECRYPT`
- `SIGN_VERIFY`

A key is created for a specific usage. A key configured for signing cannot be repurposed as an encryption key.

### Asymmetric Encryption

For an asymmetric encryption key:

- The public key encrypts data.
- The corresponding private key decrypts data.

The public key can be retrieved and distributed without exposing the private key.

```mermaid
flowchart TD
    A[Backend or External Client] --> B[Retrieve KMS Public Key]
    B --> C[Encrypt Data Using Public Key]
    C --> D[Send Ciphertext to Backend]
    D --> E[Backend Calls KMS Decrypt]
    E --> F[KMS Uses Protected Private Key]
    F --> G[Plaintext Returned to Backend]
```

This is useful when an external party must encrypt information for an application without receiving access to the private key.

### RSA Key Specifications

KMS supports RSA key specifications for supported asymmetric operations.

| Key specification | Key size |
|---|---:|
| `RSA_2048` | 2,048 bits |
| `RSA_3072` | 3,072 bits |
| `RSA_4096` | 4,096 bits |

RSA encryption supports specific padding modes, including:

- RSAES-OAEP with SHA-1.
- RSAES-OAEP with SHA-256.

The selected padding algorithm must be compatible between the encryption and decryption operations.

RSA encryption is not suitable for encrypting large application payloads directly. It is generally used to encrypt small values, such as data encryption keys.

### Python Example: Retrieve a Public Key

```python
import boto3

kms = boto3.client("kms", region_name="ap-south-1")

response = kms.get_public_key(
    KeyId="arn:aws:kms:ap-south-1:123456789012:key/example-key-id"
)

public_key_der = response["PublicKey"]
key_spec = response["KeySpec"]
key_usage = response["KeyUsage"]
encryption_algorithms = response.get("EncryptionAlgorithms", [])

print("Key specification:", key_spec)
print("Key usage:", key_usage)
print("Supported encryption algorithms:", encryption_algorithms)
```

The returned public key is DER-encoded. An application can load it using a cryptographic library and use a supported encryption algorithm.

The public key should be distributed through a controlled mechanism. Applications should verify that the public key belongs to the expected KMS key and that its usage and supported algorithms match the intended protocol.

### Asymmetric Digital Signatures

Digital signatures provide integrity and authenticity verification.

For a signing key:

- The private key signs a message or digest.
- The public key verifies the signature.

The private key remains inside KMS. Applications request signing operations through the KMS API.

```mermaid
sequenceDiagram
    participant Service as Signing Service
    participant KMS as AWS KMS
    participant Consumer as External Consumer

    Service->>KMS: Sign(Message or Digest)
    KMS->>KMS: Sign using protected private key
    KMS-->>Service: Digital Signature
    Service->>Consumer: Message + Signature
    Consumer->>Consumer: Verify using public key
    Consumer-->>Consumer: Accept or reject message
```

### Supported Elliptic Curve Specifications

KMS supports elliptic curve key specifications for supported signing operations.

| Key specification | Curve | Typical use |
|---|---|---|
| `ECC_NIST_P256` | NIST P-256 | General-purpose digital signatures |
| `ECC_NIST_P384` | NIST P-384 | Higher security strength |
| `ECC_NIST_P521` | NIST P-521 | Higher security strength |
| `ECC_SECG_P256K1` | secp256k1 | Compatible blockchain and specialized signing workflows |

Availability depends on the selected key usage and supported algorithm configuration.

### Signature Algorithms

Examples of supported signing algorithms include:

| Algorithm | Description |
|---|---|
| `RSASSA_PSS_SHA_256` | RSA-PSS with SHA-256 |
| `RSASSA_PSS_SHA_384` | RSA-PSS with SHA-384 |
| `RSASSA_PKCS1_V1_5_SHA_256` | RSA PKCS#1 v1.5 with SHA-256 |
| `ECDSA_SHA_256` | ECDSA with SHA-256 |
| `ECDSA_SHA_384` | ECDSA with SHA-384 |
| `ECDSA_SHA_512` | ECDSA with SHA-512 |

The exact supported algorithms depend on the key specification.

### Python Example: Sign and Verify

```python
import boto3

kms = boto3.client("kms", region_name="ap-south-1")

key_id = "alias/application-signing-key"
message = b"order_id=ORD-10025&status=approved"

sign_response = kms.sign(
    KeyId=key_id,
    Message=message,
    MessageType="RAW",
    SigningAlgorithm="RSASSA_PSS_SHA_256",
)

signature = sign_response["Signature"]

verify_response = kms.verify(
    KeyId=key_id,
    Message=message,
    MessageType="RAW",
    Signature=signature,
    SigningAlgorithm="RSASSA_PSS_SHA_256",
)

if not verify_response["SignatureValid"]:
    raise ValueError("Message signature verification failed")
```

For larger messages, calculate a cryptographic digest locally and use `MessageType="DIGEST"`. The digest must use the hash algorithm expected by the selected signing algorithm.

A signature does not encrypt the message. Anyone with the public key can verify it, but only an authorized holder of the private signing capability can produce a valid signature.

### Advantages

- Public keys can be distributed without exposing private keys.
- Supports secure signing workflows.
- Useful for external integrations and cross-organization trust.
- Private key material remains protected by KMS.
- Enables verification outside AWS without requiring KMS access.

### Limitations

- Cryptographic operations are generally more expensive than symmetric encryption.
- RSA encryption supports only relatively small plaintext values.
- Public-key distribution and trust validation become application responsibilities.
- Algorithm compatibility must be managed carefully.
- KMS API calls are required for private-key operations.

### When to Use

Use asymmetric keys for:

- Signing API payloads and business transactions.
- Verifying signed messages from backend services.
- Signing software artifacts and release metadata.
- Public-key encryption where external clients must encrypt data for a backend.
- Integrations where consumers need to verify signatures without KMS permissions.

## HMAC Keys

### What They Are

Hash-based Message Authentication Code (HMAC) keys generate and verify message authentication codes using a secret key and a cryptographic hash function.

HMAC provides:

- Message integrity.
- Authentication of message origin among parties sharing the secret.

Unlike asymmetric signatures, HMAC uses the same secret key for generation and verification.

AWS KMS supports HMAC key specifications such as:

| Key specification | Hash algorithm | Key size |
|---|---|---:|
| `HMAC_224` | SHA-224 | 224 bits |
| `HMAC_256` | SHA-256 | 256 bits |
| `HMAC_384` | SHA-384 | 384 bits |
| `HMAC_512` | SHA-512 | 512 bits |

HMAC keys use the `GENERATE_VERIFY_MAC` key usage.

### How HMAC Works

The producer sends a message to KMS and requests a MAC using the selected HMAC key.

The consumer or receiving service can verify the MAC using the same key and message.

```mermaid
sequenceDiagram
    participant Producer as Message Producer
    participant KMS as AWS KMS
    participant Consumer as Message Consumer

    Producer->>KMS: GenerateMac(KeyId, Message)
    KMS-->>Producer: MAC
    Producer->>Consumer: Message + MAC

    Consumer->>KMS: VerifyMac(KeyId, Message, MAC)
    KMS-->>Consumer: Valid or Invalid
    Consumer->>Consumer: Process only valid messages
```

A MAC is not a digital signature. Both parties must have permission to use the same secret key, and either party with generation access can produce a valid MAC.

### Python Example: Generate and Verify a MAC

```python
import boto3

kms = boto3.client("kms", region_name="ap-south-1")

key_id = "alias/api-message-authentication"
message = b"payment_id=PAY-1001&amount=2500"

mac_response = kms.generate_mac(
    KeyId=key_id,
    Message=message,
    MacAlgorithm="HMAC_SHA_256",
)

mac = mac_response["Mac"]

verify_response = kms.verify_mac(
    KeyId=key_id,
    Message=message,
    Mac=mac,
    MacAlgorithm="HMAC_SHA_256",
)

if not verify_response["MacValid"]:
    raise ValueError("Message authentication failed")
```

The message must be identical during generation and verification. Any modification causes verification to fail.

### Advantages

- Provides message integrity and authentication.
- Does not require public/private key distribution.
- Supports multiple HMAC hash strengths.
- Keeps the HMAC key protected within KMS.
- Useful for backend-to-backend message authentication.

### Limitations

- Both parties need access to the shared secret key or a trusted service that performs verification.
- HMAC does not provide non-repudiation.
- A compromised key allows an attacker to generate valid MACs.
- KMS API calls add latency and operational dependencies.
- HMAC does not encrypt message contents.

### When to Use

Use HMAC keys for:

- Authenticating messages between trusted backend systems.
- Protecting webhook payloads in controlled integrations.
- Verifying integrity of application-generated messages.
- Internal service protocols where both sides can use a shared secret.
- Workflows requiring centralized control over MAC generation and verification.

For externally exposed webhook integrations, evaluate whether the provider supports a compatible HMAC algorithm and whether verification can be performed locally using a securely managed secret. Do not assume an AWS KMS HMAC key can be exported for use by an external provider.

## Symmetric vs Asymmetric vs HMAC

The three key types solve different cryptographic problems.

| Capability | Symmetric | Asymmetric | HMAC |
|---|---|---|---|
| Key structure | One secret key | Public/private pair | One secret key |
| Encryption | Yes | Yes, for supported key usage | No |
| Decryption | Yes | Yes, for supported key usage | No |
| Digital signatures | No | Yes, for signing keys | No |
| Message authentication | Authenticated encryption | Digital signatures | MAC |
| Public-key distribution | Not applicable | Supported | Not applicable |
| Typical KMS usage | `ENCRYPT_DECRYPT` | `ENCRYPT_DECRYPT` or `SIGN_VERIFY` | `GENERATE_VERIFY_MAC` |
| Large payload encryption | Through envelope encryption | Not suitable directly | Not supported |
| Common backend use | Data protection | Signing and public-key encryption | Message authentication |

### Choosing the Correct Key Type

| Requirement | Recommended key type | Reason |
|---|---|---|
| Encrypt database records | Symmetric | Supports envelope encryption |
| Encrypt uploaded files | Symmetric | Integrates with S3 and data-key workflows |
| Encrypt a small value using a public key | Asymmetric | Public-key encryption |
| Sign an API response | Asymmetric | Supports independent public-key verification |
| Sign software release metadata | Asymmetric | Consumers can verify signatures |
| Authenticate internal messages | HMAC | Shared-secret message authentication |
| Protect application data keys | Symmetric | Supports KMS data-key generation |
| Verify a signed external message | Asymmetric | Public key can be distributed independently |

## Key Origin and Key Material

Key type defines cryptographic behavior. Key origin defines how the key material is obtained.

KMS supports several key-origin configurations.

| Origin | Description | Engineering considerations |
|---|---|---|
| `AWS_KMS` | KMS generates and manages key material | Standard choice for most workloads |
| `EXTERNAL` | Customer imports key material | Customer assumes additional lifecycle responsibilities |
| `AWS_CLOUDHSM` | Key material is generated and managed in a custom key store backed by CloudHSM | Useful for specialized key custody and control requirements |

### AWS-Generated Key Material

With `AWS_KMS` origin, KMS generates and protects key material within its managed infrastructure.

This is the standard configuration for most backend applications.

Advantages include:

- Managed key protection.
- Integration with AWS services.
- Support for supported rotation capabilities.
- Reduced operational responsibility for key storage.

### Imported Key Material

Imported key material allows an organization to generate key material externally and import it into KMS.

Typical use cases include:

- Regulatory or organizational key-generation requirements.
- Existing cryptographic key management processes.
- Specific key custody requirements.

Imported key material introduces additional operational responsibilities.

Consider:

- Secure generation and transport.
- Expiration configuration, if applicable.
- Reimport procedures.
- Backup and recovery of the original material.
- Incident response if external key material is compromised.

KMS cannot recover imported material after it is lost. If imported material is deleted or expires, ciphertext protected by that material may become permanently inaccessible unless the same material can be securely reimported.

### Custom Key Stores

A KMS custom key store backed by AWS CloudHSM allows key material to be generated and used within a customer-controlled CloudHSM cluster.

This provides additional control over the cryptographic infrastructure but introduces operational complexity.

Consider:

- CloudHSM cluster availability.
- Network connectivity.
- HSM capacity and scaling.
- Backup and recovery.
- Operational ownership and incident response.
- Cost of maintaining the underlying infrastructure.

A custom key store should be selected because of a concrete security or compliance requirement, not simply because it appears more controlled.

## Multi-Region Keys

### What They Are

Multi-Region keys are related KMS keys in different AWS Regions that share compatible key material and key identifiers.

They allow supported cryptographic operations to work across Regions without requiring the application to re-encrypt data merely because it moved between those Regions.

A multi-Region primary key can have replica keys in other Regions.

```mermaid
flowchart TD
    A[Primary Multi-Region KMS Key<br/>ap-south-1] --> B[Replica KMS Key<br/>ap-southeast-1]
    A --> C[Replica KMS Key<br/>us-east-1]

    B --> D[Regional Application]
    C --> E[Disaster Recovery Application]
    A --> F[Primary Application]
```

### How They Work

Multi-Region keys share compatible cryptographic key material and key identifiers, but each Regional key is an independent KMS resource.

The following properties remain Regional:

- Key policies.
- Aliases.
- Grants.
- Enabled or disabled state.
- Regional availability.
- CloudTrail events.

Creating a replica does not automatically replicate application data, S3 objects, database records, or encrypted data-key metadata.

### When to Use

Multi-Region keys are useful for:

- Multi-Region applications.
- Disaster recovery workflows.
- Cross-Region encrypted data replication.
- Applications that must decrypt replicated ciphertext in another Region.
- Systems requiring cryptographic continuity across Regional deployments.

### Production Considerations

- Replicate application data independently.
- Configure permissions and key policies in each Region.
- Monitor the availability of each Regional key.
- Test failover and recovery procedures.
- Understand primary and replica promotion behavior.
- Keep Regional aliases and configuration synchronized where required.

Multi-Region keys do not replace a disaster recovery architecture. They solve a cryptographic portability problem, not application data replication or service availability.

## KMS Key Rotation and Key Types

Key rotation replaces cryptographic key material while preserving the ability to decrypt data protected by earlier material, where supported by the key configuration.

Rotation support depends on the key type, origin, and configuration.

| Key configuration | Rotation considerations |
|---|---|
| Symmetric customer-managed key with supported AWS-generated material | Supports automatic rotation where configured and eligible |
| Asymmetric KMS key | Automatic rotation is not supported |
| HMAC KMS key | Automatic rotation is not supported |
| Imported key material | Requires consideration of import and reimport lifecycle |
| Custom key store key | Rotation capabilities depend on the configuration and supported key type |

Automatic rotation does not automatically re-encrypt all application data. KMS retains the historical key material required to decrypt existing ciphertext.

For manually rotating application-managed encryption keys:

1. Create or select a new KMS key.
2. Use the new key for future data-key generation.
3. Retain access to the old key for existing ciphertext.
4. Re-encrypt existing data when required by policy.
5. Verify that all consumers can decrypt migrated data.
6. Schedule old-key retirement only after dependency validation.

Never schedule deletion simply because a replacement key exists.

## Key Usage and Permissions

KMS key usage restricts the operations that can be performed with a key.

| Key usage | Supported operation category | Typical purpose |
|---|---|---|
| `ENCRYPT_DECRYPT` | Encrypt and decrypt | Data protection |
| `SIGN_VERIFY` | Sign and verify | Digital signatures |
| `GENERATE_VERIFY_MAC` | Generate and verify MAC | Message authentication |

KMS also enforces authorization through:

- Key policies.
- IAM policies.
- Grants.
- Service control policies.
- Permission boundaries.
- VPC endpoint policies, where applicable.

A key's cryptographic capability does not imply that an application is authorized to use it.

### Example: Restricting Cryptographic Usage

A key policy can grant a backend workload permission to use a specific key for encryption and decryption.

The following example illustrates a key policy statement. It assumes the key policy also includes the appropriate account-level administration and delegation configuration.

```json
{
  "Sid": "AllowBackendEncryptionOperations",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:role/backend-api-role"
  },
  "Action": [
    "kms:Encrypt",
    "kms:Decrypt",
    "kms:GenerateDataKey"
  ],
  "Resource": "*"
}
```

For production:

- Restrict access to specific workload roles.
- Avoid broad principal wildcards.
- Separate key administration from key usage.
- Restrict sensitive operations such as `kms:PutKeyPolicy` and `kms:ScheduleKeyDeletion`.
- Use encryption-context conditions where they provide meaningful additional controls.
- Review grants created by AWS service integrations before modifying them.

The `Resource` value in a KMS key policy statement is generally `"*"` because the policy is attached to the key itself. The statement does not grant access to every KMS key.

## Backend Architecture Patterns

### Symmetric Encryption for Application Data

A typical backend architecture uses KMS to protect data keys while the application performs bulk encryption locally.

```mermaid
flowchart LR
    A[REST API] --> B[Authentication and Authorization]
    B --> C[Encryption Service]
    C --> D[AWS KMS]
    C --> E[Local AES-GCM Encryption]
    E --> F[PostgreSQL or S3]
```

Recommended implementation boundaries:

- Keep KMS interactions inside a dedicated encryption service.
- Keep encryption-format details out of business logic.
- Store encrypted data keys with their associated ciphertext.
- Include a format version and algorithm identifier.
- Use authenticated encryption.
- Never log plaintext keys or sensitive plaintext.
- Validate record ownership before decrypting data.

### Asymmetric Signing for Microservices

A signing service can centrally control private-key usage while other services verify signatures using a distributed public key.

```mermaid
flowchart TD
    A[Order Service] --> B[Signing Service]
    B --> C[AWS KMS Sign]
    C --> D[Signature]
    D --> E[Event Bus or API]
    E --> F[Inventory Service]
    F --> G[Public Key Verification]
```

This architecture is useful when independent services need to verify message authenticity without receiving private-key access.

A production design must define:

- Signature algorithm and encoding.
- Canonical message serialization.
- Public-key distribution and rotation.
- Key identity and version metadata.
- Replay protection.
- Timestamp and expiration validation.
- Authorization of the signing service.

### HMAC for Trusted Service Communication

HMAC can authenticate messages exchanged between services that share a trusted verification mechanism.

For high-throughput systems, consider whether every MAC operation should call KMS directly. A centralized signing or verification service may provide better control, while a securely managed local HMAC secret may reduce latency when the protocol requires distributed verification.

Do not distribute a KMS HMAC key as though it were an exportable shared secret.

## Performance and Scalability

KMS operations are network calls and should be treated as external dependencies.

### Performance Considerations

| Concern | Impact | Recommendation |
|---|---|---|
| KMS request latency | Adds time to request processing | Avoid unnecessary cryptographic API calls |
| API quotas | Can cause throttling under load | Monitor usage and request quota increases when justified |
| Large payloads | Direct KMS encryption is limited | Use envelope encryption |
| High-volume encryption | Increases KMS request volume | Generate data keys and encrypt locally |
| Data-key caching | Reduces KMS calls but increases plaintext-key exposure | Use only with explicit security controls |
| Regional dependency | KMS availability affects cryptographic workflows | Design Regional recovery and failover |

### Data-Key Caching

Caching plaintext data keys can reduce KMS API calls and improve throughput.

However, it increases the period during which plaintext key material exists in application memory.

If caching is required:

- Use a maintained caching implementation.
- Set strict cache capacity and expiration limits.
- Isolate cache entries by key identity and encryption context.
- Avoid sharing plaintext keys across unrelated tenants.
- Protect process memory and restrict debugging access.
- Define cache invalidation behavior for key disablement and security incidents.

Caching should be introduced only after measuring the performance bottleneck and evaluating the security trade-off.

## Security Best Practices

### Key Separation

Use separate KMS keys for workloads with different security boundaries.

Examples:

- Production and non-production environments.
- Different business domains.
- Separate tenant or regulatory boundaries where required.
- Data encryption and signing operations.
- Different applications with independent access requirements.

This reduces the impact of compromised credentials and simplifies access reviews.

### Least-Privilege Access

Assign KMS permissions to workload IAM roles rather than embedding credentials in application configuration.

A backend running on ECS, EKS, Lambda, or EC2 should use its workload identity to access KMS.

Avoid:

- Long-lived access keys in containers.
- Broad `kms:*` permissions.
- Shared administrative roles for normal application operations.
- Granting signing permissions to services that only need verification.
- Giving decryption access to every service that can read ciphertext.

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

Use encryption context to bind cryptographic operations to meaningful application metadata. Do not include passwords, personal data, access tokens, or other secrets because encryption context is not encrypted.

### Audit and Monitoring

Use CloudTrail to audit KMS activity.

Monitor:

- Unexpected `Decrypt` activity.
- Unusual `GenerateDataKey` volume.
- Repeated `AccessDenied` errors.
- Key disablement and deletion scheduling.
- Key policy modifications.
- Grant creation and revocation.
- Unexpected cross-account usage.
- KMS throttling and application-level cryptographic failures.

Use application metrics and structured logs to capture KMS latency, error categories, retry counts, and affected workload identifiers. Never log plaintext keys, ciphertext secrets, or sensitive payloads.

## Cost Considerations

KMS costs depend on key configuration, cryptographic API request volume, and integrated service usage.

Important cost drivers include:

- Customer-managed key charges.
- Cryptographic API requests.
- Automatic rotation where applicable.
- Imported key material and custom key store infrastructure.
- KMS requests generated by services using SSE-KMS.
- Cross-Region architecture and replication requirements.

For S3 workloads, S3 Bucket Keys can reduce the number of KMS requests and associated costs for supported SSE-KMS configurations.

Cost optimization should not weaken key isolation, auditability, or access control.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Using asymmetric encryption for large files | Public-key encryption is inefficient for bulk data | Use envelope encryption with symmetric data keys |
| Treating HMAC as a digital signature | Both parties share the same secret and can generate valid MACs | Use asymmetric signing when independent verification is required |
| Assuming a KMS key can be exported | KMS protects key material and does not expose it through ordinary APIs | Use supported cryptographic operations |
| Storing plaintext data keys | Exposes the encryption boundary if storage is compromised | Store only encrypted data keys |
| Reusing AES-GCM nonces | Can compromise confidentiality and integrity | Guarantee nonce uniqueness per encryption key |
| Assuming key rotation re-encrypts data | Rotation changes key material but does not rewrite application ciphertext | Plan explicit data migration when required |
| Assuming multi-Region keys replicate data | They replicate key material relationships, not application data | Implement data replication separately |
| Giving every service decrypt permission | Expands the impact of compromised workloads | Apply workload-specific least privilege |
| Disabling an old key without dependency analysis | Existing ciphertext may become inaccessible | Inventory dependencies and test recovery |
| Treating a key alias as immutable identity | Aliases can be reassigned to another key | Use key ARNs or IDs where immutable identity matters |
| Putting secrets in encryption context | Encryption context is not encrypted | Use non-sensitive metadata only |
| Calling KMS for every byte of a large payload | Increases latency and request volume | Use envelope encryption |

## Testing and Operational Validation

KMS integrations should be tested as part of application security and reliability testing.

Recommended test scenarios:

- Valid encryption and decryption.
- Decryption with an incorrect key.
- Decryption with a missing or mismatched encryption context.
- Unauthorized workload access.
- Key disabled during application operation.
- KMS throttling and transient service errors.
- Data-key cache expiration and invalidation.
- Cross-Region recovery.
- Imported key material expiration and reimport, where applicable.
- Rotation compatibility with historical ciphertext.
- Signature verification with valid and invalid messages.
- HMAC verification with modified payloads.

Use mocks for unit tests of application logic, but retain integration tests against a controlled AWS environment to validate actual IAM policies, key policies, grants, and cryptographic behavior.

Production readiness should include a tested procedure for key recovery, policy rollback, incident response, and restoration of access to historical encrypted data.

## Interview Questions

**When should you use symmetric encryption instead of asymmetric encryption?**

Use symmetric encryption for bulk data protection and high-volume application encryption. Asymmetric encryption is appropriate when public-key distribution, independent signature verification, or public-key encryption is required.

**Why does AWS KMS recommend envelope encryption?**

KMS direct symmetric encryption is limited to 4,096 bytes. Envelope encryption uses KMS to protect a data key while the application encrypts large payloads locally. It reduces KMS request volume and avoids sending large payloads through KMS.

**What is the difference between HMAC and a digital signature?**

HMAC uses a shared secret for generation and verification. A digital signature uses a private key for signing and a public key for verification. Digital signatures support independent verification without distributing signing authority.

**Can a KMS public key be shared externally?**

Yes. The public key returned by `GetPublicKey` can be distributed. The corresponding private key remains protected by KMS. Consumers should validate the public key's identity, usage, and supported algorithms.

**Does automatic KMS key rotation re-encrypt existing data?**

No. KMS retains historical key material needed to decrypt existing ciphertext. Applications that require data to be encrypted under newly generated data keys must implement a separate re-encryption process.

**What is the difference between a multi-Region key and cross-Region replication?**

Multi-Region keys provide related KMS resources with compatible key material across Regions. They do not replicate application data, databases, or S3 objects. Data replication and failover remain application and infrastructure responsibilities.

**Can an application retrieve a symmetric KMS key's plaintext material?**

No. Ordinary KMS operations do not expose the protected key material. Applications request cryptographic operations or generate data keys through KMS.

## Key Takeaways

- Symmetric keys are the standard choice for application data encryption; use envelope encryption for payloads larger than 4,096 bytes.
- Asymmetric keys support public-key encryption and digital signatures, while HMAC keys provide shared-secret message authentication.
- Key type, key specification, key usage, origin, and rotation configuration represent separate dimensions of a KMS key.
- Multi-Region keys support cryptographic continuity across Regions but do not replicate application data or replace disaster recovery.
- Protect KMS operations with least-privilege workload identities, encryption context, audit logging, and tested key lifecycle procedures.