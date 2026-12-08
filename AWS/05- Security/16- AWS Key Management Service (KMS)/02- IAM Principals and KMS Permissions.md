# 02- IAM Principals and KMS Permissions

## Overview

AWS Key Management Service (KMS) uses IAM principals, key policies, grants, and other authorization controls to determine who can perform cryptographic operations on a KMS key.

An IAM principal represents an identity that can make AWS API requests. It can be an IAM user, IAM role, AWS account, federated identity, or AWS service principal.

KMS permissions determine which principals can perform operations such as:

- Encrypting and decrypting data.
- Generating data encryption keys.
- Re-encrypting ciphertext.
- Managing grants.
- Describing key metadata.
- Enabling, disabling, or scheduling deletion of keys.
- Managing key policies and aliases.

Understanding the relationship between IAM principals and KMS permissions is essential when designing secure backend applications and AWS infrastructure.

A production KMS authorization design should distinguish:

- Human identities from application identities.
- Key administrators from cryptographic users.
- Encryption permissions from decryption permissions.
- Same-account access from cross-account access.
- Direct KMS API access from AWS service-integrated access.
- Runtime permissions from deployment permissions.

This separation reduces the impact of compromised credentials and makes authorization easier to audit.

## IAM Principals

An IAM principal is an identity that can make requests to AWS services.

KMS evaluates the principal associated with an API request when deciding whether the requested operation is authorized.

### Types of IAM principals

| Principal | Description | Typical KMS usage |
|---|---|---|
| IAM user | Long-lived identity within an AWS account | Limited administrative or legacy access |
| IAM role | Assumable identity with temporary credentials | Application workloads, CI/CD, and AWS services |
| AWS account | Account-level principal | Cross-account authorization and IAM delegation |
| Federated principal | Identity authenticated through an external identity provider | Workforce and CI/CD access |
| AWS service principal | AWS service identity | Service-integrated encryption workflows |

### IAM users

IAM users represent identities with long-term credentials or other configured authentication mechanisms.

They can receive KMS permissions through IAM policies when the key policy enables IAM delegation.

For production workloads, avoid embedding IAM user access keys in:

- Django or FastAPI configuration.
- Docker images.
- Kubernetes manifests.
- GitHub Actions secrets.
- Application source code.
- Environment files committed to repositories.

Prefer IAM roles and temporary credentials.

### IAM roles

IAM roles are the standard identity mechanism for AWS workloads.

A role provides temporary credentials after an authorized principal assumes it.

Common examples include:

- EC2 instance roles.
- ECS task roles.
- EKS workload roles.
- Lambda execution roles.
- CI/CD deployment roles.
- Cross-account access roles.

For example, a FastAPI service running on ECS can use its task role to call KMS without storing static AWS access keys.

```mermaid
flowchart TD
    A["Backend Application"] --> B["AWS SDK"]
    B --> C["Container Credential Provider"]
    C --> D["ECS Task Role"]
    D --> E["Temporary AWS Credentials"]
    E --> F["KMS API"]
    F --> G["Authorization Evaluation"]
```

### AWS account principal

An AWS account principal is commonly represented using the account root ARN:

```text
arn:aws:iam::123456789012:root
```

In a KMS key policy, this principal is frequently used to enable IAM policies in the account to delegate permissions.

It does not mean that only the root user receives the permissions.

### AWS service principals

Some AWS services interact with KMS on behalf of resources or applications.

Examples include:

```text
s3.amazonaws.com
sns.amazonaws.com
sqs.amazonaws.com
```

Service principals are used in service-integrated authorization configurations where supported.

Do not assume that every AWS service requires a service principal in the key policy. Some integrations use the calling role, KMS grants, or service-specific authorization mechanisms.

## IAM Identity Policies and KMS Key Policies

KMS authorization commonly involves two policy mechanisms:

- IAM identity policies attached to users, groups, or roles.
- Resource-based key policies attached to KMS keys.

An identity policy grants permissions to a principal. A key policy controls access to the key itself.

For same-account access, the key policy must either authorize the principal directly or enable IAM delegation.

### IAM identity policy

Example policy attached to an application role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowApplicationDecrypt",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:DescribeKey"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

This policy grants the role the specified permissions at the identity-policy level.

The key policy must also permit the role directly or enable IAM delegation.

### Key policy delegation

A common key policy statement enables IAM policies in the owning account to delegate KMS permissions.

```json
{
  "Sid": "EnableIAMUserPermissions",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:root"
  },
  "Action": "kms:*",
  "Resource": "*"
}
```

This statement establishes account-level delegation. It does not independently give every IAM principal unrestricted access. The principal still needs applicable IAM permissions, and other authorization controls continue to apply.

### Direct key policy authorization

A key policy can also grant access directly to a specific IAM role.

```json
{
  "Sid": "AllowApplicationRoleDecrypt",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:role/ApplicationRole"
  },
  "Action": [
    "kms:Decrypt",
    "kms:DescribeKey"
  ],
  "Resource": "*"
}
```

Direct authorization is useful when access should be explicitly controlled by the key policy rather than delegated through IAM policies.

### Authorization comparison

| Configuration | Result |
|---|---|
| IAM allows, key policy enables IAM delegation | Access can be granted, subject to other applicable controls |
| IAM allows, key policy does not enable delegation and does not directly authorize principal | IAM policy alone does not grant key access |
| Key policy directly allows principal | Access can be granted, subject to other applicable controls |
| Key policy denies principal | Access is denied |
| IAM policy explicitly denies operation | Access is denied |
| SCP or permissions boundary blocks operation | Access is denied |

An explicit deny overrides an applicable allow.

## KMS Permission Categories

KMS permissions can be grouped according to operational responsibility.

This classification helps design IAM policies that follow least privilege.

### Cryptographic permissions

These permissions allow principals to perform encryption-related operations.

| Permission | Purpose | Typical use |
|---|---|---|
| `kms:Encrypt` | Encrypts plaintext | Direct encryption using a symmetric or supported asymmetric key |
| `kms:Decrypt` | Decrypts ciphertext | Application data retrieval |
| `kms:GenerateDataKey` | Generates plaintext and encrypted data keys | Envelope encryption |
| `kms:GenerateDataKeyWithoutPlaintext` | Generates an encrypted data key without returning plaintext | Workflows that delegate plaintext key generation or use another encryption process |
| `kms:ReEncryptFrom` | Allows use of a source key in re-encryption | Key migration and re-encryption |
| `kms:ReEncryptTo` | Allows use of a destination key in re-encryption | Key migration and re-encryption |
| `kms:GenerateDataKeyPair` | Generates an asymmetric data key pair | Supported hybrid encryption workflows |
| `kms:GenerateDataKeyPairWithoutPlaintext` | Generates an encrypted asymmetric data key pair | Workflows that do not require plaintext key material returned by KMS |

Not every operation is supported by every KMS key type.

For example, data key generation operations apply to symmetric encryption keys.

### Key inspection permissions

These permissions allow principals to inspect key metadata.

| Permission | Purpose |
|---|---|
| `kms:DescribeKey` | Retrieves key metadata |
| `kms:ListAliases` | Lists aliases in the account and Region |
| `kms:ListKeys` | Lists KMS keys |
| `kms:ListResourceTags` | Lists tags associated with a key |
| `kms:GetKeyPolicy` | Retrieves a key policy |
| `kms:ListGrants` | Lists grants associated with a key |

Read access should be separated from cryptographic access where practical.

A monitoring role may need `kms:DescribeKey` without needing `kms:Decrypt`.

### Key administration permissions

Administrative permissions control key configuration and lifecycle.

| Permission | Purpose |
|---|---|
| `kms:CreateKey` | Creates a KMS key |
| `kms:PutKeyPolicy` | Replaces the key policy |
| `kms:EnableKey` | Enables a disabled key |
| `kms:DisableKey` | Disables a key |
| `kms:EnableKeyRotation` | Enables automatic key rotation where supported |
| `kms:DisableKeyRotation` | Disables automatic key rotation |
| `kms:UpdateKeyDescription` | Updates the key description |
| `kms:TagResource` | Adds or updates tags |
| `kms:UntagResource` | Removes tags |
| `kms:ScheduleKeyDeletion` | Schedules key deletion |
| `kms:CancelKeyDeletion` | Cancels a pending deletion |

These operations should normally be restricted to security administrators and approved infrastructure deployment roles.

### Alias management permissions

Aliases provide stable names for KMS keys.

| Permission | Purpose |
|---|---|
| `kms:CreateAlias` | Creates an alias |
| `kms:UpdateAlias` | Changes the key associated with an alias |
| `kms:DeleteAlias` | Deletes an alias |
| `kms:ListAliases` | Lists aliases |

Alias management is separate from cryptographic usage.

A principal that can update an alias may influence which key an application uses if the application resolves the alias dynamically. Protect alias modification accordingly.

### Grant management permissions

Grants delegate selected KMS operations to another principal.

| Permission | Purpose |
|---|---|
| `kms:CreateGrant` | Creates a grant |
| `kms:ListGrants` | Lists grants |
| `kms:RevokeGrant` | Revokes a grant |
| `kms:RetireGrant` | Retires a grant |
| `kms:ListRetirableGrants` | Lists grants that a principal can retire |

Grant management should be restricted because an unauthorized grant can provide additional access to a key.

## Least-Privilege Permission Design

Least privilege means granting only the permissions necessary for a principal to perform its assigned responsibility.

For KMS, this means avoiding a single broad policy for all users and workloads.

A production environment should define separate permission profiles.

### Recommended permission profiles

| Principal | Typical permissions | Avoid |
|---|---|---|
| Application encryption role | `kms:Encrypt`, `kms:GenerateDataKey` as required | Key administration |
| Application decryption role | `kms:Decrypt` | Key policy modification |
| Envelope encryption role | `kms:GenerateDataKey`, `kms:Decrypt` | `kms:*` |
| Key administrator | Key configuration and lifecycle operations | Unnecessary application data access |
| Auditor | Read-only metadata and policy inspection | Cryptographic operations |
| CI/CD deployment role | Required infrastructure deployment permissions | Unrestricted key administration |
| Backup or recovery role | Explicitly approved recovery operations | General-purpose application access |

The exact permissions depend on the encryption architecture and AWS service integration.

### Separate encryption and decryption roles

Some systems have distinct services responsible for writing and reading encrypted data.

For example:

- A document ingestion service encrypts uploaded files.
- A document retrieval service decrypts files.
- A security administration role manages the KMS key.

This reduces the impact of a compromised service.

Example encryption-only identity policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowDocumentEncryption",
      "Effect": "Allow",
      "Action": [
        "kms:Encrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

Example decryption-only identity policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowDocumentDecryption",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

For envelope encryption, the writer generally needs `kms:GenerateDataKey`, while the reader needs `kms:Decrypt` to recover the data key.

## Permissions for Envelope Encryption

Envelope encryption uses a data encryption key (DEK) to encrypt application data. KMS protects the DEK rather than directly encrypting the entire application payload.

The application commonly performs the following operations:

1. Calls `GenerateDataKey`.
2. Receives a plaintext DEK and an encrypted copy.
3. Encrypts application data locally using the plaintext DEK.
4. Stores the ciphertext and encrypted DEK.
5. Calls `Decrypt` later to recover the DEK.
6. Decrypts the application payload locally.

### Permission requirements

| Operation | KMS permission |
|---|---|
| Generate plaintext and encrypted DEK | `kms:GenerateDataKey` |
| Recover plaintext DEK | `kms:Decrypt` |
| Re-encrypt an encrypted DEK | `kms:ReEncryptFrom` and `kms:ReEncryptTo` as required |
| Inspect key metadata | `kms:DescribeKey` |

### Architecture

```mermaid
sequenceDiagram
    participant API as Backend API
    participant KMS as AWS KMS
    participant DB as PostgreSQL

    API->>KMS: GenerateDataKey
    KMS-->>API: Plaintext DEK + Encrypted DEK
    API->>API: Encrypt payload locally
    API->>DB: Store ciphertext and encrypted DEK

    API->>DB: Retrieve encrypted record
    DB-->>API: Ciphertext + Encrypted DEK
    API->>KMS: Decrypt encrypted DEK
    KMS-->>API: Plaintext DEK
    API->>API: Decrypt payload locally
```

The application must protect plaintext data keys in memory and avoid logging them.

Deleting a Python variable with `del` does not guarantee secure memory zeroization.

## IAM Permissions for AWS Service Integrations

AWS services may call KMS directly or use KMS grants on behalf of workloads.

The required permissions depend on the service and encryption configuration.

### Amazon S3 SSE-KMS

For S3 server-side encryption with KMS:

- Upload operations commonly require `kms:GenerateDataKey`.
- Download operations commonly require `kms:Decrypt`.
- Multipart upload workflows can require both operations.
- The S3 bucket policy and KMS key policy must permit the intended access.

An application role may have an identity policy such as:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3ObjectEncryption",
      "Effect": "Allow",
      "Action": [
        "kms:GenerateDataKey",
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

For S3 operations, the application also requires the relevant S3 permissions.

### Amazon EBS

EBS encryption uses KMS to protect volume and snapshot data.

The permissions required depend on whether the principal creates, attaches, copies, or restores encrypted resources.

Do not assume that an EC2 instance's application role automatically controls the KMS permissions used by the EBS service workflow.

### Amazon RDS

RDS uses KMS for storage encryption.

Key access must remain available throughout the database lifecycle, including backup restoration and recovery workflows.

Disabling or deleting the key can make encrypted database resources unavailable.

### AWS Secrets Manager

Secrets Manager uses KMS to encrypt secret values.

The permissions required depend on whether a principal creates, updates, retrieves, or manages a secret.

A workload retrieving a secret encrypted with a customer-managed key generally needs the appropriate Secrets Manager permissions and KMS decryption authorization.

### Amazon SQS and SNS

Encrypted queues and topics use KMS for server-side encryption.

Consider the permissions required by:

- Producers publishing messages.
- Consumers receiving messages.
- AWS services publishing to encrypted queues or topics.
- Administrators managing encryption configuration.

Service-integrated access can require key policy statements or grants in addition to caller permissions.

## Cross-Account IAM Principals

Cross-account KMS access allows a principal in one AWS account to use a key owned by another account.

This is common in centralized security architectures where a dedicated account manages encryption keys.

For example:

- Account A owns the KMS key.
- Account B runs a backend application.
- An IAM role in Account B needs to decrypt data encrypted with the key in Account A.

### Authorization requirements

Both accounts must be configured.

**Key-owning account:**

- The key policy must authorize the external principal.
- The key must be enabled and usable.
- Applicable conditions must match the request.

**External account:**

- The IAM role must have an identity policy allowing the KMS operation.
- The role must be assumed by the intended workload.
- Applicable SCPs and permission boundaries must allow the operation.

Example identity policy in the external account:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowExternalKeyDecrypt",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:DescribeKey"
      ],
      "Resource": "arn:aws:kms:ap-south-1:111111111111:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

The key policy in the owning account must separately authorize the external role.

Cross-account KMS authorization is not equivalent to copying a key into another account. The key remains owned by its original account.

## IAM Permissions for Different Compute Environments

### EC2 instance roles

Applications running on EC2 should use instance profiles backed by IAM roles.

The AWS SDK retrieves temporary credentials through the EC2 instance metadata service.

Avoid storing access keys in application configuration.

### ECS task roles

For ECS, use task roles rather than the ECS container instance role for application-level KMS access.

The task role provides credentials to the application container.

Do not confuse:

- Task execution role: used by ECS for operations such as pulling images and sending logs.
- Task role: used by application code running inside the container.

A FastAPI application that calls KMS should normally receive permissions through its task role.

### EKS workload identity

For Kubernetes workloads on EKS, use a workload identity mechanism such as EKS Pod Identity or IAM Roles for Service Accounts (IRSA), according to the cluster architecture.

Avoid attaching broad KMS permissions to the worker node role when only one application needs access.

### Lambda execution roles

Lambda functions use execution roles to access KMS.

Grant the required permissions to the function's execution role.

Do not assume that configuring Lambda environment-variable encryption automatically grants the function permission to call arbitrary KMS APIs.

## IAM Conditions for KMS Permissions

IAM conditions restrict when a principal can perform a KMS operation.

They are useful for enforcing additional boundaries without creating a separate key for every workload.

### Restrict by encryption context

```json
{
  "Sid": "AllowDecryptForSpecificApplication",
  "Effect": "Allow",
  "Action": "kms:Decrypt",
  "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555",
  "Condition": {
    "StringEquals": {
      "kms:EncryptionContext:application": "document-processing"
    }
  }
}
```

The application must supply the matching encryption context.

Encryption context is authenticated but not encrypted. Never include confidential values.

### Restrict through an AWS service

The `kms:ViaService` condition can restrict supported requests to a particular integrated AWS service.

```json
{
  "Sid": "AllowDecryptThroughS3",
  "Effect": "Allow",
  "Action": [
    "kms:Decrypt",
    "kms:GenerateDataKey"
  ],
  "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555",
  "Condition": {
    "StringEquals": {
      "kms:ViaService": "s3.ap-south-1.amazonaws.com"
    }
  }
}
```

Validate the exact service request path before applying this restriction.

### Restrict by VPC endpoint

The `aws:SourceVpce` condition can restrict supported requests to a specific VPC endpoint.

This is useful when applications access KMS through a KMS interface VPC endpoint.

Example:

```json
{
  "Sid": "AllowKMSFromApprovedEndpoint",
  "Effect": "Allow",
  "Action": [
    "kms:Decrypt",
    "kms:GenerateDataKey"
  ],
  "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555",
  "Condition": {
    "StringEquals": {
      "aws:SourceVpce": "vpce-0123456789abcdef0"
    }
  }
}
```

A VPC endpoint condition can block legitimate access paths that do not traverse the specified endpoint. Test deployments, administrative operations, and AWS service integrations before enforcing it.

## Managing IAM Principals and KMS Permissions with Python

Backend applications should use the AWS SDK's default credential provider chain or an explicitly configured role-based credential mechanism.

### Using Boto3 with an application role

```python
import boto3


def decrypt_data_key(
    encrypted_data_key: bytes,
    key_region: str = "ap-south-1",
) -> bytes:
    kms = boto3.client("kms", region_name=key_region)

    response = kms.decrypt(
        CiphertextBlob=encrypted_data_key,
    )

    return response["Plaintext"]
```

The application does not pass static credentials to `boto3.client()`.

Boto3 retrieves credentials from the configured AWS credential provider chain, which can use ECS task roles, EC2 instance roles, Lambda execution roles, or other supported identity mechanisms.

### Explicit role assumption

A deployment or administrative workflow may need to assume a separate role.

```python
import boto3


def create_kms_client(
    role_arn: str,
    region: str = "ap-south-1",
):
    sts = boto3.client("sts", region_name=region)

    response = sts.assume_role(
        RoleArn=role_arn,
        RoleSessionName="kms-administration-session",
    )

    credentials = response["Credentials"]

    return boto3.client(
        "kms",
        region_name=region,
        aws_access_key_id=credentials["AccessKeyId"],
        aws_secret_access_key=credentials["SecretAccessKey"],
        aws_session_token=credentials["SessionToken"],
    )
```

The caller needs permission to assume the target role, and the target role must trust the caller.

For long-running applications, prefer a supported role credential provider that automatically refreshes temporary credentials rather than manually managing a single STS session.

## IAM Permission Boundaries and Organization Controls

KMS authorization is affected by organization-level and identity-level restrictions.

### Service control policies

AWS Organizations SCPs define the maximum permissions available to principals in member accounts.

An SCP does not grant permissions. It can prevent an otherwise authorized principal from using KMS.

For example, an SCP can deny destructive KMS operations across an organizational unit.

### Permissions boundaries

A permissions boundary limits the maximum permissions that an IAM user or role can receive through identity policies.

If an application role's boundary does not permit `kms:Decrypt`, adding an allow statement to the role's identity policy does not overcome that restriction.

### Session policies

Session policies can further restrict permissions when a principal assumes a role.

They are useful for temporary access scenarios where the resulting session should have fewer permissions than the underlying role.

### Authorization evaluation

```mermaid
flowchart TD
    A["KMS API Request"] --> B["Identify Principal"]
    B --> C["Evaluate Key Policy"]
    C --> D["Evaluate IAM Policies or Direct Authorization"]
    D --> E["Evaluate Grants"]
    E --> F["Evaluate SCPs and Permission Boundaries"]
    F --> G["Evaluate Session and Endpoint Restrictions"]
    G --> H{"Explicit Deny or Missing Required Allow?"}
    H -->|Yes| I["Access Denied"]
    H -->|No| J["Operation Authorized"]
```

The actual evaluation depends on the request type and authorization mechanism. A principal may be authorized directly by the key policy, through IAM delegation, or through a grant. All applicable restrictions still matter.

## Permission Testing and Validation

KMS permissions should be tested using the same identity and request path used by the application.

A successful policy deployment does not prove that the application can use the key.

### Verify the current identity

```bash
aws sts get-caller-identity
```

Confirm that the expected role and account are active.

### Inspect attached role policies

```bash
aws iam list-attached-role-policies \
  --role-name ApplicationRole
```

### Inspect inline role policies

```bash
aws iam list-role-policies \
  --role-name ApplicationRole
```

### Inspect the key policy

```bash
aws kms get-key-policy \
  --key-id alias/application-data-key \
  --policy-name default \
  --region ap-south-1
```

### Inspect key metadata

```bash
aws kms describe-key \
  --key-id alias/application-data-key \
  --region ap-south-1
```

### Test encryption

```bash
aws kms encrypt \
  --key-id alias/application-data-key \
  --plaintext fileb://sample.txt \
  --output text \
  --query CiphertextBlob \
  --region ap-south-1
```

### Test decryption

Use the ciphertext produced by the encryption operation:

```bash
aws kms decrypt \
  --ciphertext-blob fileb://ciphertext.bin \
  --output text \
  --query Plaintext \
  --region ap-south-1
```

The CLI returns plaintext as a base64-encoded value in the JSON response. Avoid exposing sensitive plaintext in terminal output or shell history.

For production testing, use non-sensitive test data and the actual application role.

### IAM policy simulation

The IAM policy simulator can help evaluate identity policies:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/ApplicationRole \
  --action-names kms:Decrypt \
  --resource-arns arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555
```

The simulator is useful for investigating identity policy behavior, but it does not fully reproduce every KMS authorization scenario. Validate key policies, grants, service conditions, and organization restrictions separately.

## Monitoring and Auditing IAM-to-KMS Access

KMS API activity is recorded through AWS CloudTrail.

Monitor both successful and denied operations.

Important events include:

- `Decrypt`
- `Encrypt`
- `GenerateDataKey`
- `DescribeKey`
- `CreateGrant`
- `RevokeGrant`
- `PutKeyPolicy`
- `DisableKey`
- `ScheduleKeyDeletion`

IAM events also matter because changes to role policies and trust relationships can alter KMS access.

Monitor:

| Area | What to monitor |
|---|---|
| Role assumption | Unexpected `AssumeRole` activity |
| IAM policies | Changes to attached and inline policies |
| Key policies | Unauthorized or unexpected modifications |
| Cryptographic usage | Unusual encryption and decryption volume |
| Grants | Unexpected grant creation or revocation |
| Key lifecycle | Disabling and deletion scheduling |
| Application errors | KMS throttling and authorization failures |

For centralized environments, aggregate CloudTrail logs into a dedicated security account.

Do not log plaintext keys, secret values, or decrypted application payloads.

## Performance, Reliability, and Cost Considerations

### Performance

KMS API calls introduce network latency and request overhead.

For high-throughput backend services:

- Use envelope encryption for application payloads.
- Avoid unnecessary KMS calls.
- Consider data key caching only after evaluating its security implications.
- Reuse SDK clients rather than creating a new client for every request.
- Apply bounded retries with exponential backoff and jitter.
- Monitor throttling and request volume.

### Reliability

KMS access depends on the key's state, Region, permissions, and availability.

Applications should handle:

- `AccessDeniedException`
- `DisabledException`
- `NotFoundException`
- `KMSInvalidStateException`
- `ThrottlingException`
- Network and service errors

Do not retry authorization failures indefinitely. Investigate policy and identity configuration.

### High availability and disaster recovery

KMS keys are Regional unless configured using supported Multi-Region key capabilities.

A disaster recovery strategy should preserve:

- The key or an appropriate Regional recovery key.
- Required IAM principals and policies.
- Key policies and grants.
- Encryption context requirements.
- Encrypted data keys and ciphertext.
- Application configuration and key references.

Restoring encrypted data without access to the required key is not a complete recovery strategy.

### Cost

KMS usage can incur charges for customer-managed keys and API requests.

Permission design affects operational behavior and should avoid unnecessary cryptographic calls.

Monitor usage by key and application where practical, and review whether shared keys create unwanted access coupling between workloads.

## Common Mistakes and Production Pitfalls

| Mistake | Why it happens | Recommended approach |
|---|---|---|
| Assuming IAM permissions automatically grant KMS access | KMS has a separate key policy authorization model | Enable IAM delegation or authorize the principal directly |
| Giving every workload `kms:*` | Broad permissions simplify initial integration | Use workload-specific permission profiles |
| Using IAM users for application access | Static credentials appear easier to configure | Use workload roles and temporary credentials |
| Confusing ECS task and execution roles | Both roles are associated with containers | Put application KMS permissions on the task role |
| Granting permissions to the EKS node role | Node-level configuration is easier initially | Use workload identity for individual applications |
| Giving administrators unnecessary decrypt access | Administration and data access are combined | Separate key administration from cryptographic usage |
| Forgetting cross-account identity policies | Only the key-owning account is configured | Configure both sides of cross-account authorization |
| Ignoring grants | Service integrations create permissions dynamically | Inspect and manage grant lifecycle |
| Overusing wildcard resources | Policies are copied between projects | Restrict identity policies to intended key ARNs |
| Ignoring encryption context | Policy and application implementations evolve independently | Define and test a shared context contract |
| Assuming `DescribeKey` grants decryption | Metadata access is confused with cryptographic access | Grant the required cryptographic operation separately |
| Using an incorrect Region | KMS clients target a different Regional key | Align application, key, and service Regions |
| Treating IAM simulation as complete validation | The simulator does not reproduce every KMS authorization path | Test with the actual principal and service integration |
| Retrying `AccessDeniedException` indefinitely | All KMS errors are treated as transient | Diagnose authorization before retrying |

## Troubleshooting Access Denied Errors

Use a structured investigation when a backend application receives a KMS authorization error.

### Verify the active principal

```bash
aws sts get-caller-identity
```

Confirm the expected account and assumed role.

### Inspect the role's identity policies

Check both attached and inline policies.

Verify that:

- The required KMS action is present.
- The resource ARN identifies the correct key.
- No explicit deny applies.
- The role's permissions boundary allows the action.

### Inspect the key policy

Confirm that:

- The principal is authorized directly, or IAM delegation is enabled.
- No explicit deny applies.
- Conditions match the request.
- The key is in the expected account and Region.

### Inspect grants

```bash
aws kms list-grants \
  --key-id alias/application-data-key \
  --region ap-south-1
```

Check whether the expected service or principal has an appropriate grant.

### Check organization restrictions

Review:

- SCPs.
- Permissions boundaries.
- Session policies.
- VPC endpoint policies.
- Resource policies.
- Service-specific authorization requirements.

### Check key state

```bash
aws kms describe-key \
  --key-id alias/application-data-key \
  --region ap-south-1 \
  --query 'KeyMetadata.KeyState'
```

A disabled or otherwise unusable key cannot perform normal cryptographic operations.

### Check encryption context

If a policy requires encryption context, compare the exact context used during encryption and decryption.

A missing or mismatched context can cause an authorization or cryptographic failure.

## Production IAM and KMS Permission Checklist

- [ ] Every application workload uses an appropriate IAM role.
- [ ] Static AWS access keys are not embedded in application code or containers.
- [ ] IAM policies grant only required KMS actions.
- [ ] Identity policies reference the intended key ARNs.
- [ ] Key policies enable IAM delegation or explicitly authorize required principals.
- [ ] Key administration is separated from application cryptographic access.
- [ ] Cross-account authorization is configured on both sides.
- [ ] ECS, EKS, EC2, and Lambda use the appropriate workload identities.
- [ ] AWS service integrations follow their documented KMS authorization model.
- [ ] Encryption context conditions are consistent and tested.
- [ ] Grants are reviewed and monitored.
- [ ] SCPs and permission boundaries are included in access reviews.
- [ ] CloudTrail captures key usage and IAM changes.
- [ ] Disaster recovery includes key access and decryption validation.

## Key Takeaways

- IAM roles are the preferred identities for backend workloads because they provide temporary credentials without embedding long-lived AWS access keys.
- KMS access requires an appropriate key policy authorization path in addition to applicable IAM permissions.
- Separate cryptographic permissions, key administration, auditing, and deployment responsibilities.
- Cross-account access requires authorization in both the key-owning account and the external principal's account.
- Validate KMS permissions using the actual workload identity and request path, accounting for grants, conditions, and organization-level restrictions.