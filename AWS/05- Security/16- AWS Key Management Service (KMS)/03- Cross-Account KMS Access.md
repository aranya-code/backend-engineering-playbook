# 03- Cross-Account KMS Access

## Overview

AWS Key Management Service (KMS) supports controlled access to customer-managed KMS keys across AWS accounts. Cross-account access allows an application or workload in one AWS account to use a KMS key owned by another account without transferring key ownership or distributing plaintext key material.

This architecture is commonly used in multi-account AWS environments where security, platform, and application workloads are separated into dedicated accounts.

For example:

- A central security account owns and administers encryption keys.
- An application account runs ECS services, Lambda functions, or EKS workloads.
- Application roles receive narrowly scoped permissions to use selected keys.
- Security administrators retain control over key policies, rotation, and lifecycle.

Cross-account KMS access is not enabled by an IAM policy alone. Authorization generally requires both:

1. A key policy in the account that owns the KMS key.
2. An IAM identity policy in the external account that authorizes the workload principal to use the key.

Understanding this two-sided authorization model is essential when designing centralized encryption, shared data platforms, and multi-account backend architectures.

## Why Cross-Account KMS Access Matters

A multi-account AWS architecture often separates workloads according to ownership, environment, compliance, or operational responsibility.

A typical account structure might be:

| Account | Responsibility |
|---|---|
| Security account | Owns KMS keys and security controls |
| Production account | Runs production applications |
| Development account | Runs development workloads |
| Data account | Stores centralized analytical data |
| Logging account | Stores centralized audit logs |

Without cross-account access, each account may need to maintain independent encryption keys and key administration processes.

Centralized key ownership provides:

- Consistent encryption governance.
- Separation between application and security administration.
- Centralized key rotation and lifecycle management.
- Reduced duplication of security controls.
- Controlled access to shared encrypted resources.
- Better alignment with multi-account compliance requirements.

However, centralized key ownership introduces dependencies on cross-account authorization, Regional key availability, service integration, and operational coordination.

## Cross-Account KMS Architecture

Consider two AWS accounts:

- **Account A:** Security account that owns the KMS key.
- **Account B:** Application account that runs the backend workload.

The application role in Account B needs permission to encrypt and decrypt data using the key in Account A.

```mermaid
flowchart TB
    subgraph A["Account A - Security"]
        KMS["Customer-managed KMS key"]
        KP["KMS key policy"]
        ADMIN["Security administration role"]
        KP --> KMS
        ADMIN --> KMS
    end

    subgraph B["Account B - Application"]
        APP["Backend application"]
        ROLE["Application IAM role"]
        POLICY["IAM identity policy"]
        APP --> ROLE
        ROLE --> POLICY
    end

    POLICY -->|"Cross-account KMS request"| KMS
    KMS -->|"Encrypted result or plaintext result"| APP
```

The application authenticates using its Account B IAM role. AWS evaluates the role's identity policy and the key policy in Account A before authorizing the requested KMS operation.

The key remains owned by Account A.

## Cross-Account Authorization Model

Cross-account KMS access uses two-sided authorization.

### Key Policy in the Key Owner Account

The KMS key policy controls which external AWS principals may access the key.

The key owner must explicitly authorize the external account or a specific principal from that account.

For example, Account A can authorize the application role in Account B:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowExternalApplicationRole",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::222222222222:role/ProductionBackendRole"
      },
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:GenerateDataKey",
        "kms:DescribeKey"
      ],
      "Resource": "*"
    }
  ]
}
```

Replace the account ID and role name with the actual values.

The policy is attached to the KMS key in Account A.

The `Resource` value is `"*"` because a KMS key policy is attached directly to a particular key. It does not grant access to every KMS key in the account.

### IAM Identity Policy in the External Account

The application role in Account B also needs an identity policy authorizing the same operations.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UseCentralizedEncryptionKey",
      "Effect": "Allow",
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:GenerateDataKey",
        "kms:DescribeKey"
      ],
      "Resource": "arn:aws:kms:us-east-1:111111111111:key/12345678-1234-1234-1234-123456789012"
    }
  ]
}
```

This policy is attached to `ProductionBackendRole` in Account B.

The external identity policy should reference the exact KMS key ARN rather than using a wildcard.

### Authorization Flow

```mermaid
sequenceDiagram
    participant App as Backend Application
    participant STS as AWS Credentials Provider
    participant IAM as Account B IAM
    participant KMS as Account A KMS

    App->>STS: Obtain role credentials
    STS-->>App: Temporary credentials
    App->>KMS: Encrypt or Decrypt request
    KMS->>IAM: Evaluate caller identity permissions
    IAM-->>KMS: Identity policy decision
    KMS->>KMS: Evaluate key policy and applicable controls
    KMS-->>App: Operation result or AccessDenied
```

The effective authorization decision also considers applicable explicit denies, service control policies, permissions boundaries, session policies, and other relevant policy controls.

An allow in one policy does not override an explicit deny elsewhere.

### Account-Level Principal Versus Specific Role Principal

A key policy can authorize an entire external account or a specific external role.

| Principal | Behavior | Use case |
|---|---|---|
| External account root ARN | Enables the external account to delegate the permitted access through IAM policies | Centralized access managed by the external account |
| Specific external IAM role ARN | Authorizes the named role, subject to its applicable permissions | Narrow workload-specific access |
| External IAM user ARN | Authorizes a specific user principal | Generally avoid for application workloads |

Example of account-level authorization:

```json
{
  "Sid": "AllowExternalAccountDelegation",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::222222222222:root"
  },
  "Action": [
    "kms:Encrypt",
    "kms:Decrypt",
    "kms:GenerateDataKey",
    "kms:DescribeKey"
  ],
  "Resource": "*"
}
```

The external account root ARN represents the AWS account principal. It does not mean that only the root user can use the key.

This statement allows the external account to delegate the permitted operations to its IAM principals through identity policies.

For production workloads, use specific IAM roles whenever possible to reduce the authorization surface.

## Cross-Account KMS Permissions

Not every KMS operation supports cross-account authorization.

Cross-account permissions are primarily intended for cryptographic operations and selected key-inspection and grant-related operations.

| Operation | Typical cross-account availability | Purpose |
|---|---|---|
| `kms:Encrypt` | Supported | Encrypt plaintext |
| `kms:Decrypt` | Supported | Decrypt ciphertext |
| `kms:ReEncryptFrom` | Supported | Use a key as the source of re-encryption |
| `kms:ReEncryptTo` | Supported | Use a key as the destination of re-encryption |
| `kms:GenerateDataKey` | Supported | Generate a plaintext and encrypted data key |
| `kms:GenerateDataKeyWithoutPlaintext` | Supported | Generate an encrypted data key without returning plaintext |
| `kms:DescribeKey` | Supported | Retrieve key metadata |
| `kms:GetKeyRotationStatus` | Supported | Retrieve rotation status |
| `kms:GetPublicKey` | Supported | Retrieve a public key for asymmetric cryptography |
| `kms:CreateGrant` | Supported | Create a grant on the shared key |
| `kms:ListGrants` | Supported | List grants for the key |
| `kms:RetireGrant` | Supported | Retire an applicable grant |
| `kms:RevokeGrant` | Supported | Revoke a grant where authorized |
| `kms:ScheduleKeyDeletion` | Not supported as an external-account operation | Schedule key deletion |
| `kms:PutKeyPolicy` | Not supported as an external-account operation | Modify key policy |
| `kms:CreateKey` | Not supported as an external-account operation | Create a new key |
| `kms:ListKeys` | Not supported as an external-account operation | List keys in an account |

Check the current KMS API permissions reference before designing a policy around an operation not listed here. Availability and authorization requirements can differ by API and key type.

An external application should not receive key-administration permissions merely because it needs encryption or decryption.

## Implementing Cross-Account KMS Access

### Architecture Configuration

Assume the following configuration:

| Property | Value |
|---|---|
| Key owner account | `111111111111` |
| Application account | `222222222222` |
| Region | `us-east-1` |
| KMS key ID | `12345678-1234-1234-1234-123456789012` |
| Application role | `ProductionBackendRole` |
| KMS key ARN | `arn:aws:kms:us-east-1:111111111111:key/12345678-1234-1234-1234-123456789012` |

The KMS key and application workload must use compatible Regional configuration.

KMS keys are Regional resources. A key policy applies to the key in its Region, not to every key with the same logical purpose across AWS Regions.

### Create the KMS Key in Account A

Create a customer-managed symmetric encryption key in the security account.

```bash
aws kms create-key \
  --description "Centralized production backend encryption key" \
  --key-usage ENCRYPT_DECRYPT \
  --origin AWS_KMS \
  --region us-east-1
```

Capture the returned key ARN and key ID.

For production, use infrastructure as code to manage the key, its policy, aliases, tags, rotation settings, and deletion protection.

### Configure the Key Policy

Create a policy file named `cross-account-key-policy.json`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowKeyAdministration",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111111111111:role/SecurityKeyAdminRole"
      },
      "Action": [
        "kms:DescribeKey",
        "kms:GetKeyPolicy",
        "kms:PutKeyPolicy",
        "kms:EnableKey",
        "kms:DisableKey",
        "kms:EnableKeyRotation",
        "kms:DisableKeyRotation",
        "kms:ScheduleKeyDeletion",
        "kms:CancelKeyDeletion",
        "kms:TagResource",
        "kms:UntagResource",
        "kms:ListResourceTags"
      ],
      "Resource": "*"
    },
    {
      "Sid": "AllowProductionBackendRole",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::222222222222:role/ProductionBackendRole"
      },
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:GenerateDataKey",
        "kms:DescribeKey"
      ],
      "Resource": "*"
    }
  ]
}
```

This example separates key administration from application usage.

The administration role should have a carefully managed recovery path. Avoid a key policy that allows only a single administrator role with no tested recovery mechanism.

Apply the policy:

```bash
aws kms put-key-policy \
  --key-id 12345678-1234-1234-1234-123456789012 \
  --policy-name default \
  --policy file://cross-account-key-policy.json \
  --region us-east-1
```

**Important:** `PutKeyPolicy` replaces the existing key policy. It does not merge the supplied statements with the current policy. Preserve required administrative and recovery permissions before applying changes.

### Create the Application IAM Role in Account B

The workload should use an IAM role rather than long-lived access keys.

An ECS task role, Lambda execution role, or EKS workload role can serve as the application principal.

Example trust policy for an ECS task role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowEcsTasks",
      "Effect": "Allow",
      "Principal": {
        "Service": "ecs-tasks.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Create the role:

```bash
aws iam create-role \
  --role-name ProductionBackendRole \
  --assume-role-policy-document file://ecs-task-trust-policy.json
```

The role's trust policy controls which principal can assume the role. It does not grant KMS access.

### Attach the KMS Identity Policy

Create `kms-access-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UseCentralizedProductionKey",
      "Effect": "Allow",
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:GenerateDataKey",
        "kms:DescribeKey"
      ],
      "Resource": "arn:aws:kms:us-east-1:111111111111:key/12345678-1234-1234-1234-123456789012"
    }
  ]
}
```

Attach it:

```bash
aws iam put-role-policy \
  --role-name ProductionBackendRole \
  --policy-name CentralizedKmsAccess \
  --policy-document file://kms-access-policy.json
```

The role now has an identity policy that allows the selected operations. The key policy in Account A must also authorize the role.

## Using Cross-Account KMS from Python

Backend services can use the AWS SDK for Python (Boto3) to call KMS using the workload's temporary credentials.

### Credential Resolution

For an ECS task, Boto3 automatically retrieves credentials associated with the task role through the container credential provider.

For other environments, use the appropriate AWS credential provider, such as:

- Lambda execution role.
- EKS Pod Identity.
- EKS IAM Roles for Service Accounts (IRSA).
- EC2 instance profile.
- Local development profile.

Avoid embedding access keys or secret keys in application settings.

### Encrypt and Decrypt Data

The following example uses the KMS `Encrypt` and `Decrypt` APIs for small payloads.

```python
import boto3
from botocore.exceptions import BotoCoreError, ClientError


KMS_KEY_ARN = (
    "arn:aws:kms:us-east-1:111111111111:"
    "key/12345678-1234-1234-1234-123456789012"
)

kms = boto3.client("kms", region_name="us-east-1")


def encrypt_data(plaintext: bytes, tenant_id: str) -> bytes:
    if not plaintext:
        raise ValueError("Plaintext cannot be empty")

    try:
        response = kms.encrypt(
            KeyId=KMS_KEY_ARN,
            Plaintext=plaintext,
            EncryptionContext={
                "application": "orders-api",
                "tenant_id": tenant_id,
            },
        )
        return response["CiphertextBlob"]

    except (ClientError, BotoCoreError):
        raise


def decrypt_data(ciphertext: bytes, tenant_id: str) -> bytes:
    if not ciphertext:
        raise ValueError("Ciphertext cannot be empty")

    try:
        response = kms.decrypt(
            KeyId=KMS_KEY_ARN,
            CiphertextBlob=ciphertext,
            EncryptionContext={
                "application": "orders-api",
                "tenant_id": tenant_id,
            },
        )
        return response["Plaintext"]

    except (ClientError, BotoCoreError):
        raise
```

The example deliberately uses the same encryption context during encryption and decryption.

Encryption context is authenticated additional data. It is not encrypted, and the exact context must be supplied when decrypting ciphertext that was encrypted with that context.

Do not include passwords, access tokens, personal secrets, or other sensitive values in the encryption context. Context values can appear in audit records.

The direct KMS `Encrypt` API supports only small plaintext payloads. For larger application data, use envelope encryption.

### Using Envelope Encryption Across Accounts

Envelope encryption separates data encryption from key encryption.

The application requests a data key from the KMS key in Account A:

1. KMS generates a plaintext data key.
2. KMS returns the plaintext data key and an encrypted copy.
3. The application encrypts the payload locally.
4. The application stores the encrypted payload and encrypted data key.
5. During decryption, the application asks KMS to decrypt the encrypted data key.
6. The application decrypts the payload locally.

```mermaid
sequenceDiagram
    participant App as Account B Application
    participant KMS as Account A KMS
    participant DB as Application Database

    App->>KMS: GenerateDataKey
    KMS-->>App: Plaintext DEK + Encrypted DEK
    App->>App: Encrypt payload using AES-GCM
    App->>DB: Store ciphertext, nonce, tag, encrypted DEK
    App->>DB: Retrieve encrypted record
    DB-->>App: Ciphertext and encrypted DEK
    App->>KMS: Decrypt encrypted DEK
    KMS-->>App: Plaintext DEK
    App->>App: Decrypt payload using AES-GCM
```

### Python Envelope Encryption Example

Install the required dependency:

```bash
pip install boto3 cryptography
```

Implementation:

```python
import os
from dataclasses import dataclass

import boto3
from botocore.exceptions import BotoCoreError, ClientError
from cryptography.hazmat.primitives.ciphers.aead import AESGCM


KMS_KEY_ARN = (
    "arn:aws:kms:us-east-1:111111111111:"
    "key/12345678-1234-1234-1234-123456789012"
)

kms = boto3.client("kms", region_name="us-east-1")


@dataclass(frozen=True)
class EncryptedRecord:
    ciphertext: bytes
    nonce: bytes
    encrypted_data_key: bytes


def encrypt_payload(
    plaintext: bytes,
    tenant_id: str,
) -> EncryptedRecord:
    if not plaintext:
        raise ValueError("Plaintext cannot be empty")

    encryption_context = {
        "application": "orders-api",
        "tenant_id": tenant_id,
    }

    try:
        response = kms.generate_data_key(
            KeyId=KMS_KEY_ARN,
            KeySpec="AES_256",
            EncryptionContext=encryption_context,
        )

        data_key = response["Plaintext"]
        encrypted_data_key = response["CiphertextBlob"]

        nonce = os.urandom(12)

        try:
            aesgcm = AESGCM(data_key)
            ciphertext = aesgcm.encrypt(
                nonce,
                plaintext,
                tenant_id.encode("utf-8"),
            )
        finally:
            del data_key

        return EncryptedRecord(
            ciphertext=ciphertext,
            nonce=nonce,
            encrypted_data_key=encrypted_data_key,
        )

    except (ClientError, BotoCoreError):
        raise


def decrypt_payload(
    record: EncryptedRecord,
    tenant_id: str,
) -> bytes:
    encryption_context = {
        "application": "orders-api",
        "tenant_id": tenant_id,
    }

    try:
        response = kms.decrypt(
            CiphertextBlob=record.encrypted_data_key,
            KeyId=KMS_KEY_ARN,
            EncryptionContext=encryption_context,
        )

        data_key = response["Plaintext"]

        try:
            aesgcm = AESGCM(data_key)
            return aesgcm.decrypt(
                record.nonce,
                record.ciphertext,
                tenant_id.encode("utf-8"),
            )
        finally:
            del data_key

    except (ClientError, BotoCoreError):
        raise
```

`AESGCM.encrypt()` returns ciphertext with the authentication tag appended. Store the returned bytes without separating or discarding the tag.

The example uses the tenant identifier as authenticated additional data for the application-level AES-GCM operation. This prevents ciphertext from being successfully decrypted under a different tenant identifier.

The KMS encryption context is separately authenticated by KMS and must match during `Decrypt`.

Deleting a Python reference with `del` does not guarantee secure memory zeroization. Python and the underlying cryptographic libraries may retain copies of key material in memory.

For production systems:

- Keep plaintext data keys in memory for the shortest practical period.
- Never log plaintext data keys or decrypted payloads.
- Use authenticated encryption such as AES-GCM.
- Generate a unique nonce for each encryption operation under a given data key.
- Store the encrypted data key with the encrypted payload.
- Version the encryption envelope format.
- Handle authentication failures without exposing sensitive details.
- Consider an established envelope-encryption implementation such as the AWS Encryption SDK when its message format and keyring model fit the application.

## Cross-Account S3 Encryption

A common use case is allowing an application account to access objects encrypted using a KMS key owned by a security account.

Consider:

- Account A owns the KMS key.
- Account B owns the S3 bucket.
- Account B runs the application that uploads and downloads objects.
- The bucket uses SSE-KMS with the key from Account A.

The application generally needs:

- S3 permissions on the bucket and objects.
- KMS permissions in its IAM identity policy.
- Authorization in the KMS key policy.
- A compatible bucket policy.
- Correct ownership and object-access configuration.

### S3 Bucket Policy

Example bucket policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowProductionBackendObjectAccess",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::222222222222:role/ProductionBackendRole"
      },
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::centralized-production-data/*"
    }
  ]
}
```

This policy authorizes the application role to access objects. It does not grant KMS permissions.

The application role's identity policy must also authorize the required S3 operations.

### KMS Key Policy for S3 Access

The key owner can restrict the external role to KMS requests made through S3.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3UseByProductionBackend",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::222222222222:role/ProductionBackendRole"
      },
      "Action": [
        "kms:Decrypt",
        "kms:GenerateDataKey"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "kms:ViaService": "s3.us-east-1.amazonaws.com",
          "kms:CallerAccount": "222222222222"
        }
      }
    }
  ]
}
```

The `kms:ViaService` condition limits key usage to requests made through the specified AWS service in the specified Region.

The `kms:CallerAccount` condition restricts the caller account.

Validate the actual service integration and request path before adding conditions. A restrictive condition can break legitimate access paths, such as direct KMS operations or a service workflow that does not use the expected service context.

### Application IAM Policy for S3 and KMS

The application role needs both S3 and KMS permissions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AccessApplicationObjects",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::centralized-production-data/*"
    },
    {
      "Sid": "UseS3EncryptionKey",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:GenerateDataKey"
      ],
      "Resource": "arn:aws:kms:us-east-1:111111111111:key/12345678-1234-1234-1234-123456789012"
    }
  ]
}
```

Depending on the operation, S3 configuration, and encryption workflow, additional permissions may be required. For example, multipart uploads, object metadata inspection, and bucket-level operations can require different S3 permissions.

For SSE-KMS uploads, S3 typically needs data-key generation authorization. Downloads require decrypt authorization.

The KMS key policy and IAM identity policy must authorize the corresponding operations.

### Backend Upload Example

```python
import boto3


s3 = boto3.client("s3", region_name="us-east-1")

BUCKET_NAME = "centralized-production-data"
KMS_KEY_ARN = (
    "arn:aws:kms:us-east-1:111111111111:"
    "key/12345678-1234-1234-1234-123456789012"
)


def upload_document(
    document: bytes,
    object_key: str,
) -> None:
    s3.put_object(
        Bucket=BUCKET_NAME,
        Key=object_key,
        Body=document,
        ServerSideEncryption="aws:kms",
        SSEKMSKeyId=KMS_KEY_ARN,
    )
```

For downloads, use `get_object`. S3 performs the KMS decryption as part of retrieving the SSE-KMS encrypted object, provided the caller is authorized.

Do not download an SSE-KMS object and attempt to decrypt its body manually with the KMS `Decrypt` API. S3 handles the server-side encryption workflow.

## AWS RAM and Shared KMS Keys

AWS Resource Access Manager (AWS RAM) can be used to share eligible customer-managed KMS keys with other AWS accounts or principals.

This provides a managed sharing workflow for supported KMS key configurations.

### When to Use AWS RAM

AWS RAM is useful when:

- A central security account manages shared encryption keys.
- Multiple accounts consume the same key.
- The organization already uses AWS RAM for resource sharing.
- Access needs to be managed through resource shares.

Not every KMS key or configuration is eligible for RAM sharing. Verify supported key types, Regions, organization settings, and sharing constraints before choosing this approach.

### Sharing Workflow

```mermaid
flowchart TD
    A["Security account owns KMS key"] --> B["Create AWS RAM resource share"]
    B --> C["Add eligible KMS key"]
    C --> D["Share with account or organization"]
    D --> E["External account accepts or receives share"]
    E --> F["Configure workload IAM permissions"]
    F --> G["Application uses shared key"]
```

For supported shared keys, AWS RAM manages the associated resource-sharing policy. The KMS key policy can contain an `AWS_RAM` policy statement.

Do not manually modify or remove AWS-managed RAM policy statements. Manage the sharing relationship through AWS RAM.

AWS RAM sharing does not eliminate the need to configure the workload's IAM permissions or other applicable authorization controls.

## Cross-Account KMS Grants

A KMS grant is a mechanism for providing delegated permissions to a grantee principal on a specific KMS key.

Grants can be useful when access must be delegated dynamically or when an AWS service integration creates grants as part of its operation.

### Grant Characteristics

- A grant applies to one KMS key.
- A grant identifies a grantee principal.
- A grant specifies permitted operations.
- A grant can include constraints.
- Grants can be retired or revoked.
- Grants allow access; they cannot explicitly deny access.
- Grant changes are eventually consistent.

A grant is not a replacement for understanding the key policy and applicable IAM authorization.

### Create a Grant

The following command is executed in the key-owning account by a principal authorized to create grants.

```bash
aws kms create-grant \
  --key-id arn:aws:kms:us-east-1:111111111111:key/12345678-1234-1234-1234-123456789012 \
  --grantee-principal arn:aws:iam::222222222222:role/ProductionBackendRole \
  --operations Encrypt Decrypt GenerateDataKey DescribeKey \
  --name production-backend-grant \
  --region us-east-1
```

The response contains a grant ID and grant token.

For operations that need to use a newly created grant before it has propagated, the grant token can be supplied to supported KMS APIs.

Avoid creating grants on every application request. Grant creation is an administrative operation and should be managed as part of provisioning or a controlled access workflow.

## Cross-Account Access with STS AssumeRole

Cross-account KMS access does not always require the application to assume a role in the key-owning account.

There are two common approaches:

| Approach | Description | Typical use |
|---|---|---|
| Direct cross-account KMS access | Account B role calls Account A KMS key using its own credentials | Shared encryption services |
| STS role assumption | Account B workload assumes a role in Account A, then calls KMS using the assumed role | Centralized operations requiring Account A permissions |

Direct cross-account access is often simpler when the application only needs narrowly scoped cryptographic operations.

Role assumption is useful when the workload needs a broader set of permissions in the target account or when the organization centralizes access through dedicated roles.

### AssumeRole Architecture

```mermaid
sequenceDiagram
    participant App as Account B Application
    participant STS as AWS STS
    participant Role as Account A KMS Access Role
    participant KMS as Account A KMS

    App->>STS: AssumeRole
    STS->>Role: Validate trust policy
    Role-->>STS: Role session authorized
    STS-->>App: Temporary credentials
    App->>KMS: Encrypt or Decrypt
    KMS-->>App: Operation result
```

The target role in Account A must trust the external role from Account B.

Example trust policy for the role in Account A:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TrustProductionBackendRole",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::222222222222:role/ProductionBackendRole"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Attach a KMS identity policy to the target role that authorizes only the required key operations.

The source role in Account B also needs permission to call `sts:AssumeRole` on the target role.

### Boto3 AssumeRole Example

```python
import boto3


sts = boto3.client("sts", region_name="us-east-1")

response = sts.assume_role(
    RoleArn=(
        "arn:aws:iam::111111111111:"
        "role/CentralizedKmsAccessRole"
    ),
    RoleSessionName="production-backend-kms",
    DurationSeconds=3600,
)

credentials = response["Credentials"]

kms = boto3.client(
    "kms",
    region_name="us-east-1",
    aws_access_key_id=credentials["AccessKeyId"],
    aws_secret_access_key=credentials["SecretAccessKey"],
    aws_session_token=credentials["SessionToken"],
)
```

This example demonstrates the API flow. It creates a client using one set of temporary credentials, which eventually expires.

For long-running production services, use a refreshable credential provider or a supported SDK assume-role profile/provider instead of manually assuming a role once and retaining the credentials indefinitely.

## Cross-Account Access for Backend Architectures

Cross-account KMS access commonly appears in distributed backend systems.

### ECS and Fargate

For ECS workloads:

- Attach KMS permissions to the ECS task role.
- Do not confuse the task role with the task execution role.
- The task execution role is used by ECS for operations such as image pulls and log delivery.
- The application receives task-role credentials through the container credential provider.
- Restrict access to the required key ARN and operations.

### EKS

For EKS workloads:

- Use EKS Pod Identity or IRSA.
- Assign permissions to the workload identity.
- Avoid placing application KMS permissions on the worker node role.
- Keep namespace and service-account trust boundaries explicit.
- Validate the identity used by the actual pod rather than assuming it inherits the expected role.

### Lambda

For Lambda workloads:

- Attach KMS permissions to the Lambda execution role.
- Configure the key policy to authorize the execution role.
- Keep the function and KMS key Region configuration consistent.
- Avoid broad permissions on the Lambda execution role.
- Monitor KMS throttling and Lambda timeout behavior.

### Django and FastAPI

A Django or FastAPI service can use Boto3 directly or through a dedicated infrastructure adapter.

A useful separation is:

```text
application/
    api/
    services/
        document_service.py
    infrastructure/
        kms_client.py
        encrypted_repository.py
    repositories/
        document_repository.py
```

The infrastructure layer should own KMS interactions. Business services should not need to understand AWS key policies, credential resolution, or low-level encryption API details.

For applications handling sensitive records, store ciphertext and encrypted data keys in PostgreSQL or object storage. Avoid persisting plaintext data keys.

### Celery Workers

Celery workers that decrypt or encrypt data independently need their own authorized workload identity.

Do not assume that permissions assigned to the API service automatically apply to workers.

Validate:

- Worker task role.
- KMS key policy.
- Credential provider.
- Retry behavior.
- KMS throttling.
- Handling of expired or inaccessible encrypted data.

## Security Best Practices

Cross-account access expands the authorization boundary. Key policies and workload permissions should be designed deliberately.

### Apply Least Privilege

Grant only the operations required by the workload.

| Workload requirement | Typical permissions |
|---|---|
| Encrypt small payloads | `kms:Encrypt` |
| Decrypt small payloads | `kms:Decrypt` |
| Generate envelope data keys | `kms:GenerateDataKey` |
| Decrypt envelope data keys | `kms:Decrypt` |
| Inspect key metadata | `kms:DescribeKey` |
| Create grants | `kms:CreateGrant`, only when required |

Avoid granting `kms:*` to application roles.

Separate key administration, cryptographic usage, and grant management into different roles.

### Use Conditions Carefully

KMS policies support condition keys that can narrow access.

Examples include:

- `kms:ViaService`
- `kms:CallerAccount`
- `kms:EncryptionContext:...`
- `kms:EncryptionContextKeys`
- `aws:PrincipalArn`
- `aws:PrincipalAccount`

Use conditions that reflect the actual application architecture.

For example, an encryption-context condition can restrict a role to a specific application or tenant context.

```json
{
  "Sid": "AllowOrdersApplicationContext",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::222222222222:role/ProductionBackendRole"
  },
  "Action": [
    "kms:Encrypt",
    "kms:Decrypt",
    "kms:GenerateDataKey"
  ],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "kms:EncryptionContext:application": "orders-api"
    }
  }
}
```

The application must provide the matching encryption context on the relevant cryptographic operations.

Do not treat encryption context as a secret. It is visible to authorized audit and monitoring systems.

### Protect Administrative Access

- Keep key administrators separate from application operators.
- Restrict `kms:PutKeyPolicy`.
- Preserve an administrative recovery path.
- Use change review for key policy updates.
- Monitor key policy modifications.
- Protect break-glass credentials.
- Avoid allowing workload roles to schedule key deletion.

### Protect Data Keys

For envelope encryption:

- Use a cryptographically secure random nonce for each encryption operation under a given AES-GCM key.
- Authenticate relevant record metadata as additional authenticated data.
- Store the encrypted data key with its ciphertext.
- Never store plaintext data keys in PostgreSQL, Redis, S3, logs, or message queues.
- Do not assume that deleting a Python variable securely erases key material.
- Define a versioned encryption envelope format so algorithms and metadata can evolve.

### Use CloudTrail for Auditing

KMS API activity is recorded through AWS CloudTrail.

For cross-account operations, relevant events can appear in the caller account and the key-owning account.

Monitor:

- `Encrypt`
- `Decrypt`
- `GenerateDataKey`
- `CreateGrant`
- `RevokeGrant`
- `PutKeyPolicy`
- `ScheduleKeyDeletion`
- `DisableKey`
- `EnableKeyRotation`

Use CloudTrail trails or CloudTrail Lake for centralized audit analysis.

Do not depend on CloudTrail alone for real-time application authorization or operational alerting.

## Reliability and Performance

### KMS Request Latency

KMS calls introduce network latency and service dependencies.

A backend that calls KMS for every database field or every small application operation can create unnecessary latency and cost.

Use envelope encryption to reduce the number of KMS calls for large payloads.

For example, one data key can encrypt a complete application record or a bounded batch of related data, rather than requiring one KMS operation for every field.

The encryption design must still enforce nonce uniqueness, data-key lifecycle controls, and tenant isolation.

### Throttling

KMS has service quotas and request-rate limits.

A high-throughput application can encounter throttling when many workers simultaneously generate or decrypt data keys.

Mitigation strategies include:

- Exponential backoff with jitter.
- Bounded retries.
- Request concurrency limits.
- Appropriate data-key reuse where security requirements permit.
- Monitoring KMS throttling metrics.
- Avoiding unnecessary calls to `DescribeKey`.
- Reviewing service quotas before major traffic increases.

Retries should be limited and should not turn a sustained authorization or configuration error into an uncontrolled request storm.

### Caching Data Keys

The AWS Encryption SDK supports data key caching through a caching cryptographic materials manager.

Caching can reduce KMS requests and improve performance for workloads with repeated encryption operations.

However, caching plaintext cryptographic materials increases the impact of process compromise.

Set explicit limits for:

- Maximum cache age.
- Maximum messages encrypted with cached materials.
- Maximum bytes encrypted with cached materials.
- Cache size.
- Isolation between applications and tenants.

Use caching only after evaluating the security requirements and the SDK's actual cache-matching behavior.

Do not assume that an arbitrary tenant identifier automatically creates a separate cache partition. Verify the encryption context and materials-manager behavior in the selected SDK version.

Avoid storing plaintext data keys in Redis or another shared cache by default.

### Application Resilience

A KMS access failure can prevent the application from reading encrypted records.

Design for:

- Explicit timeout configuration.
- Bounded retries with backoff and jitter.
- Circuit-breaking where appropriate.
- Clear distinction between authorization failures and transient service failures.
- Operational alerts for persistent decryption failures.
- Recovery procedures for unavailable or disabled keys.

Do not silently return empty or partially decrypted data when KMS access fails.

## Monitoring and Troubleshooting

Cross-account KMS failures are frequently caused by incomplete authorization, incorrect Region configuration, or service integration constraints.

### Important Metrics and Signals

| Signal | What it indicates | Operational response |
|---|---|---|
| KMS request errors | Failed cryptographic or administrative operations | Inspect error codes and CloudTrail |
| KMS throttling | Request volume exceeds available quota | Apply backoff and review quotas |
| Application decrypt failures | Data cannot be decrypted | Verify key access and encryption metadata |
| `AccessDenied` | Authorization failure | Review IAM, key policy, and organization controls |
| Disabled key | Cryptographic operations unavailable | Validate key state and recovery process |
| Pending deletion | Key is scheduled for deletion | Cancel deletion if still within the waiting period |
| Increased KMS latency | Service or application dependency latency | Inspect application traces and service metrics |

KMS CloudWatch metrics and CloudTrail events serve different purposes. Metrics help monitor service behavior; CloudTrail provides API-level audit records.

### Common Errors

| Error | Likely cause | Resolution |
|---|---|---|
| `AccessDeniedException` | Missing identity or key policy permission | Validate both authorization sides |
| `NotFoundException` | Incorrect key ARN, ID, or Region | Verify the key and Regional endpoint |
| `DisabledException` | KMS key is disabled | Review key state and enable it if authorized |
| `KMSInvalidStateException` | Key is not in a state that supports the requested operation | Inspect key state |
| `InvalidCiphertextException` | Wrong encryption context or corrupted ciphertext | Validate stored metadata and ciphertext |
| `ThrottlingException` | Request rate exceeds service capacity | Apply bounded exponential backoff |
| `InvalidKeyUsageException` | Key usage does not support the requested operation | Check key type and usage |
| `DependencyTimeoutException` | KMS dependency or request timeout | Review network path, retries, and service health |

### Troubleshooting Checklist

When a cross-account request fails, inspect the following in order:

1. Confirm the application is using the expected IAM role.
2. Verify the caller account ID and role ARN.
3. Confirm the KMS key ARN and Region.
4. Verify the key is enabled and supports the requested operation.
5. Inspect the key policy in the key-owning account.
6. Inspect the external role's identity policy.
7. Check permissions boundaries and session policies.
8. Check service control policies and explicit denies.
9. Validate `kms:ViaService`, `kms:CallerAccount`, and encryption-context conditions.
10. Check the service-specific resource policy, such as an S3 bucket policy.
11. Inspect the relevant CloudTrail event in both accounts.
12. Verify that the ciphertext and encryption context match the original encryption operation.

For command-line validation, inspect the active identity:

```bash
aws sts get-caller-identity
```

Inspect the KMS key:

```bash
aws kms describe-key \
  --key-id arn:aws:kms:us-east-1:111111111111:key/12345678-1234-1234-1234-123456789012 \
  --region us-east-1
```

Inspect the key policy:

```bash
aws kms get-key-policy \
  --key-id arn:aws:kms:us-east-1:111111111111:key/12345678-1234-1234-1234-123456789012 \
  --policy-name default \
  --region us-east-1
```

A successful `DescribeKey` request does not prove that `Encrypt` or `Decrypt` is authorized. Test the actual operation required by the application.

## Disaster Recovery and Multi-Region Considerations

Cross-account access must be included in the application's disaster recovery design.

A Regional KMS key is not automatically available in another Region.

If an application fails over to another Region, the destination environment needs an appropriate KMS key and authorization configuration.

### Multi-Region KMS Keys

AWS KMS supports multi-Region keys for supported key types and operations.

A multi-Region key has related primary and replica keys in different Regions. These keys share key material and key ID characteristics, but each Regional key remains a separate resource with its own ARN and policy.

Important considerations:

- The primary and replica keys have separate Regional ARNs.
- Key policies are Regional and must be configured appropriately.
- IAM policies must reference the correct Regional key ARN.
- The destination workload must use the destination Region's KMS endpoint.
- Key rotation and replica behavior must be understood for the selected key configuration.
- Multi-Region keys do not automatically replicate application databases, S3 objects, or application infrastructure.

For a disaster recovery architecture, test the complete decryption path in the destination Region rather than assuming that the existence of a replica key guarantees application recovery.

### Recovery Planning

A production recovery plan should include:

- Destination Region KMS key availability.
- Destination key policy and IAM permissions.
- Required application roles and trust policies.
- Encrypted data replication.
- Database and object-storage recovery.
- Encryption envelope compatibility.
- Key disablement and deletion recovery procedures.
- Validation of cross-account access after failover.

A backup of ciphertext is insufficient if the corresponding key is permanently deleted or inaccessible.

Key deletion should have an explicit approval process, retention policy, and recovery window.

## Cost Considerations

Cross-account KMS access does not transfer key ownership or remove KMS charges.

Costs depend on the operations performed and the selected key configuration.

Consider:

- KMS API request charges.
- Customer-managed key monthly charges.
- Multi-Region key charges.
- AWS RAM usage where applicable.
- CloudTrail data and storage costs.
- Additional application latency and compute cost caused by frequent cryptographic calls.

Envelope encryption can reduce KMS request volume for large payloads.

Data-key caching can reduce repeated KMS calls but increases the security exposure of cached plaintext key material.

Measure the workload before optimizing. Security requirements should determine the acceptable data-key reuse and caching thresholds.

## Common Mistakes and Production Pitfalls

### Configuring Only the IAM Policy

**Problem:** The external role has `kms:Decrypt`, but the KMS key policy does not authorize it.

**Why it happens:** KMS authorization is often misunderstood as ordinary IAM-only authorization.

**Prevention:** Configure both the key policy and the external identity policy, unless using a supported sharing mechanism with its corresponding managed authorization workflow.

### Using the Wrong Account Principal

**Problem:** A key policy references the wrong account or role ARN.

**Why it happens:** Cross-account role names and account IDs are frequently copied between environments.

**Prevention:** Validate principal ARNs using the actual IAM role and account configuration.

### Confusing the Trust Policy with the Permission Policy

**Problem:** The application role can be assumed but cannot call KMS.

**Why it happens:** The role trust policy is mistaken for an authorization policy.

**Prevention:** Treat role assumption and KMS authorization as separate decisions.

### Using Wildcard Key Permissions

**Problem:** An application role receives `kms:*` on all keys.

**Why it happens:** Broad permissions appear to solve access issues quickly.

**Prevention:** Scope permissions to exact key ARNs and required operations.

### Assuming Cross-Account Access Works Across Regions

**Problem:** A workload uses a key ARN from another Region or calls the wrong Regional endpoint.

**Why it happens:** KMS keys are treated as global resources.

**Prevention:** Explicitly configure key ARNs, Regional clients, policies, and failover behavior.

### Forgetting the S3 Authorization Layer

**Problem:** KMS authorization is correct, but the application cannot read or write an encrypted S3 object.

**Why it happens:** KMS permissions are assumed to replace S3 permissions.

**Prevention:** Validate S3 identity policies, bucket policies, object ownership, and KMS authorization independently.

### Using Direct KMS Encryption for Large Payloads

**Problem:** Encryption fails because the plaintext exceeds the KMS `Encrypt` API size limit.

**Why it happens:** KMS is treated as a general-purpose bulk encryption engine.

**Prevention:** Use envelope encryption with a local authenticated encryption algorithm for application payloads.

### Ignoring Encryption Context

**Problem:** Decryption fails even though the application has KMS permissions.

**Why it happens:** The original encryption context is not persisted or reconstructed correctly.

**Prevention:** Define a stable, versioned encryption-context schema and store the necessary non-secret metadata with the encrypted record.

### Assuming KMS Key Rotation Re-encrypts Application Data

**Problem:** Operators expect existing encrypted application records to be rewritten when key rotation occurs.

**Why it happens:** KMS key rotation is confused with application data migration.

**Prevention:** Understand that automatic key rotation does not automatically re-encrypt application ciphertext or rewrap every encrypted data key. Use an explicit re-encryption or rewrapping process when required.

### Ignoring Grant Lifecycle

**Problem:** Applications continue to have access through grants that are no longer needed.

**Why it happens:** Grants are created dynamically without ownership or cleanup processes.

**Prevention:** Track grant creation, ownership, retirement, and revocation. Avoid generating grants for ordinary request-level operations.

## Production Implementation Checklist

### Key Ownership and Policy

- [ ] Key is owned by the intended security account.
- [ ] Key policy has a tested administrative recovery path.
- [ ] External workload principals are explicitly authorized.
- [ ] Application permissions are limited to required cryptographic operations.
- [ ] Key policy updates are reviewed and audited.
- [ ] Key deletion protection and recovery procedures are documented.

### Application Identity

- [ ] Workloads use IAM roles and temporary credentials.
- [ ] ECS task roles and execution roles are correctly separated.
- [ ] EKS workloads use Pod Identity or IRSA where appropriate.
- [ ] Lambda execution roles have only required permissions.
- [ ] Identity policies reference exact Regional key ARNs.
- [ ] Credential refresh is handled by supported SDK providers.

### Encryption Design

- [ ] Direct KMS encryption is limited to supported small payloads.
- [ ] Large payloads use envelope encryption.
- [ ] AES-GCM nonces are unique per data key.
- [ ] Encrypted data keys are stored with their corresponding ciphertext.
- [ ] Encryption context is stable and versioned.
- [ ] Plaintext keys and sensitive values are never logged.
- [ ] Data-key caching is reviewed against the threat model.

### Operations and Recovery

- [ ] CloudTrail monitoring is enabled.
- [ ] KMS throttling and application decryption failures are monitored.
- [ ] Retry behavior is bounded and uses backoff with jitter.
- [ ] Cross-account access is tested in deployment pipelines.
- [ ] Destination Region key access is tested during DR exercises.
- [ ] Key rotation, disablement, and deletion procedures are documented.
- [ ] S3, database, and application recovery dependencies are tested independently.

## Interview Questions

### What is cross-account KMS access?

It allows an IAM principal in one AWS account to use a KMS key owned by another account, subject to KMS authorization and applicable AWS policy controls.

### Is an IAM policy alone sufficient for cross-account KMS access?

No. The key-owning account must authorize the external principal through the key policy or a supported sharing mechanism, and the external principal must have the required identity permissions.

### Does the external account become the owner of the KMS key?

No. The key remains owned by the account that created it. The external account receives only the authorized access.

### What is the difference between a key policy and an IAM policy?

A key policy is a resource-based policy attached to a KMS key. An IAM policy is an identity-based policy attached to an IAM principal. Cross-account KMS access generally requires authorization on both sides.

### Can an external account modify the key policy?

Not merely because it has encryption or decryption access. Key policy administration is a separate permission boundary and is generally retained by the key-owning account.

### What is the difference between direct cross-account access and AssumeRole?

Direct cross-account access allows an external role to call the key using its own credentials when both authorization sides permit it. AssumeRole provides temporary credentials for a role in the target account, allowing the workload to operate under that role's permissions.

### Can a cross-account application use KMS for S3 SSE-KMS?

Yes. The application needs the required S3 permissions and KMS permissions, and the KMS key policy must authorize the relevant cross-account usage. Service-specific conditions and bucket policies must also be configured correctly.

### Does cross-account KMS access work automatically across Regions?

No. KMS keys are Regional. Cross-Region access requires an appropriate key in the destination Region or a supported multi-Region key design, along with Regional authorization and service configuration.

### What is the role of encryption context?

Encryption context provides non-secret authenticated additional data for KMS cryptographic operations. It must match during decryption and can be used in policy conditions to restrict key usage.

### Why use envelope encryption instead of direct KMS encryption?

Direct KMS encryption has a small plaintext size limit. Envelope encryption uses KMS to protect a data key and uses a local authenticated encryption algorithm to encrypt larger payloads efficiently.

### Does KMS automatic rotation re-encrypt existing application data?

No. Automatic rotation changes the backing key material used for new cryptographic operations. It does not automatically rewrite application ciphertext or rewrap every encrypted data key.

## Key Takeaways

- Cross-account KMS access generally requires authorization in both the key-owning account's key policy and the external account's IAM identity policy.
- Keep key administration separate from application cryptographic usage, and grant only the operations required by each workload.
- Use envelope encryption for application payloads larger than the direct KMS encryption limit, and protect data keys with authenticated encryption and controlled lifecycle management.
- Cross-account S3 encryption requires independent S3 and KMS authorization, while Regional key configuration must be included in deployment and disaster recovery plans.
- Monitor KMS activity through CloudTrail, handle throttling and authorization failures explicitly, and test key access as part of production deployment and recovery exercises.