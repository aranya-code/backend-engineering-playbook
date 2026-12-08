# 01- KMS Key Policies

## Overview

AWS Key Management Service (AWS KMS) key policies are resource-based policies that control access to KMS keys. They define which AWS principals can administer a key, perform cryptographic operations, create grants, and allow integrated AWS services to use the key.

Every KMS key has a key policy. Unlike most AWS resources, a KMS key does not automatically inherit access permissions from IAM identity policies. The key policy is the primary authorization mechanism, and IAM policies can grant access only when the key policy enables that delegation.

This distinction is critical when designing encryption for production backend systems. A correctly configured IAM role does not necessarily have permission to use a KMS key. The key policy must also permit the applicable access model.

KMS key policies are commonly used to secure:

- Amazon S3 objects encrypted with customer managed keys.
- Amazon RDS databases and snapshots.
- Amazon EBS volumes.
- AWS Secrets Manager secrets.
- Amazon SQS queues and SNS topics.
- Lambda environment variables and application data.
- Application-level encryption using the AWS SDK or Boto3.
- Cross-account encryption and decryption workflows.

Key policies should be designed as part of the application's security architecture, not treated as a configuration detail added after encryption is enabled.

Official documentation: [Key policies in AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html).

## KMS Authorization Model

KMS supports three primary mechanisms for controlling access to keys:

1. Key policies.
2. IAM identity policies.
3. KMS grants.

These mechanisms work together, but they have different responsibilities.

### Key Policies

A key policy is attached directly to a KMS key.

It defines which principals can access the key and which KMS operations they can perform.

Every KMS key must have a key policy, including AWS managed keys and customer managed keys.

Key policies are regional. A key policy controls access to its associated key in the Region where that key exists.

### IAM Policies

IAM policies are attached to IAM users, groups, or roles.

They can grant permissions such as:

- `kms:Encrypt`
- `kms:Decrypt`
- `kms:GenerateDataKey`
- `kms:DescribeKey`

However, an IAM policy cannot independently grant access to a KMS key unless the key policy allows the account to delegate permissions through IAM.

### KMS Grants

Grants provide a mechanism for delegating limited KMS permissions without repeatedly modifying the key policy.

They are particularly useful for AWS services that need temporary or resource-specific access to a key.

For example, an AWS service may create a grant to use a customer managed key on behalf of a resource or workload.

### Authorization Architecture

```mermaid
flowchart TD
    A[AWS Principal] --> B[KMS API Request]

    B --> C[Authorization Evaluation]

    C --> D[Key Policy]
    C --> E[IAM Identity Policy]
    C --> F[KMS Grants]

    D --> G{Access Allowed?}
    E --> G
    F --> G

    G -->|Yes, with no applicable explicit deny| H[Execute KMS Operation]
    G -->|No| I[AccessDeniedException]
```

The diagram represents the authorization inputs, not three independently sufficient allow mechanisms. An IAM allow does not override a key policy that fails to enable IAM delegation, and an applicable explicit deny blocks access.

## Key Policy Structure

KMS key policies use JSON policy documents similar to IAM policies.

A key policy contains a `Version` and one or more `Statement` entries.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableIAMPermissions",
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

### Policy Elements

| Element | Purpose |
|---|---|
| `Version` | Specifies the IAM policy language version |
| `Statement` | Contains one or more permission statements |
| `Sid` | Optional statement identifier |
| `Effect` | Specifies `Allow` or `Deny` |
| `Principal` | Identifies the AWS principal receiving permission |
| `Action` | Defines permitted or denied KMS operations |
| `Resource` | Identifies the resource to which the statement applies |
| `Condition` | Adds contextual restrictions to the statement |

### Principal

The `Principal` element identifies who can access the key.

Common principal types include:

| Principal Type | Example |
|---|---|
| AWS account principal | `arn:aws:iam::123456789012:root` |
| IAM role | `arn:aws:iam::123456789012:role/ApplicationRole` |
| IAM user | `arn:aws:iam::123456789012:user/Developer` |
| AWS service principal | `s3.amazonaws.com` |

Prefer IAM roles over IAM users for application workloads.

For example:

```json
{
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:role/BackendApplicationRole"
  }
}
```

### Resource

For a KMS key policy, the `Resource` element is generally:

```json
"Resource": "*"
```

This does not mean that the statement grants access to every KMS key in the account.

The key policy is attached to a specific KMS key, so `*` represents the key to which that policy is attached.

### Action

KMS actions represent API operations or permission groups.

Examples:

| Action | Purpose |
|---|---|
| `kms:Encrypt` | Encrypt plaintext |
| `kms:Decrypt` | Decrypt ciphertext |
| `kms:GenerateDataKey` | Generate a data key |
| `kms:GenerateDataKeyWithoutPlaintext` | Generate an encrypted data key without returning plaintext |
| `kms:ReEncryptFrom` | Use a key as the source of a re-encryption operation |
| `kms:ReEncryptTo` | Use a key as the destination of a re-encryption operation |
| `kms:DescribeKey` | Retrieve key metadata |
| `kms:CreateGrant` | Create a grant |
| `kms:PutKeyPolicy` | Update the key policy |
| `kms:ScheduleKeyDeletion` | Schedule key deletion |

Use the minimum actions required by the application.

For example, a service that only decrypts application configuration should not automatically receive `kms:Encrypt`, `kms:CreateGrant`, or key-administration permissions.

## Default KMS Key Policy

### What Is the Default Key Policy?

When a KMS key is created without an explicitly supplied key policy, AWS KMS creates a default policy.

The default policy differs depending on whether the key is created through the AWS Management Console or programmatically.

The programmatic default policy includes a statement that allows the owning AWS account to delegate KMS permissions through IAM policies.

Example:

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

### Understanding the Account Root Principal

The principal:

```text
arn:aws:iam::123456789012:root
```

represents the AWS account principal.

It does not mean that only the account root user can use the key.

This statement enables the account to delegate KMS access through IAM policies.

For example, an IAM role in the account can receive `kms:Decrypt` through an identity policy when the key policy includes this delegation statement.

### Why the Default Statement Matters

Without the account delegation statement, an IAM policy that allows `kms:Decrypt` may have no effect.

Consider this IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/example-key-id"
    }
  ]
}
```

This policy alone is insufficient if the KMS key policy does not enable IAM delegation or explicitly allow the principal.

### Preventing Key Lockout

A KMS key must remain manageable throughout its lifecycle.

If a key policy grants administrative access to only one IAM role and that role is deleted or becomes inaccessible, the key can become difficult to manage.

Retain a controlled recovery path through the account principal or another protected administrative principal.

AWS KMS also performs a policy lockout safety check when a key policy is created or updated. This check helps prevent a policy change that would remove the caller's ability to update the policy again.

Do not bypass this safety check simply to force a policy deployment.

## Key Administrators vs Key Users

A production KMS design should separate key administration from cryptographic usage.

### Key Administrators

Key administrators manage the lifecycle and configuration of a key.

Typical responsibilities include:

- Updating key policies.
- Enabling and disabling keys.
- Managing aliases.
- Configuring rotation.
- Managing grants.
- Reviewing key metadata.
- Scheduling key deletion.

Key administrators should not automatically receive permission to encrypt or decrypt application data.

### Key Users

Key users perform cryptographic operations.

Typical responsibilities include:

- Encrypting data.
- Decrypting data.
- Generating data keys.
- Re-encrypting ciphertext.
- Using the key through an integrated AWS service.

### Separation of Duties

| Responsibility | Key Administrator | Key User |
|---|---:|---:|
| Update key policy | Yes | No |
| Enable or disable key | Yes | No |
| Configure rotation | Yes | No |
| Create aliases | Yes | No |
| Encrypt data | Not by default | Yes |
| Decrypt data | Not by default | Yes |
| Generate data keys | Not by default | Yes |
| Create grants | If explicitly permitted | Only when required |

This separation reduces the impact of compromised application credentials.

A backend application role should generally have cryptographic permissions only. It should not be able to change the key policy or schedule key deletion.

## Designing a Production Key Policy

A practical key policy normally contains separate statements for:

- Account-level IAM delegation.
- Key administration.
- Direct cryptographic usage.
- Service-mediated usage where required.
- Grant creation for integrated AWS services.

The following example illustrates a customer managed symmetric encryption key.

### Example Key Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableAccountIAMDelegation",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowKeyAdministration",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/KMSAdministratorRole"
      },
      "Action": [
        "kms:DescribeKey",
        "kms:GetKeyPolicy",
        "kms:PutKeyPolicy",
        "kms:EnableKey",
        "kms:DisableKey",
        "kms:EnableKeyRotation",
        "kms:DisableKeyRotation",
        "kms:UpdateKeyDescription",
        "kms:CreateAlias",
        "kms:UpdateAlias",
        "kms:DeleteAlias",
        "kms:ListGrants",
        "kms:CreateGrant",
        "kms:RevokeGrant",
        "kms:TagResource",
        "kms:UntagResource"
      ],
      "Resource": "*"
    },
    {
      "Sid": "AllowBackendCryptographicOperations",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/BackendApplicationRole"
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

This policy provides:

- Account-level IAM delegation.
- A dedicated administrative role.
- A backend role with cryptographic permissions.
- No direct policy-management permissions for the application.

The example is a starting point, not a universal production policy. Add service-specific grant permissions, conditions, and additional actions only when the workload requires them.

The account-level delegation statement is powerful. Protect IAM policy attachment and role-assumption permissions so that unauthorized principals cannot grant themselves access through IAM.

## IAM Policies and Key Policies Together

### Same-Account Access

Within the same AWS account, a key policy can directly allow a specific IAM role.

Alternatively, the key policy can enable IAM delegation, allowing an IAM policy to grant access.

Example IAM policy:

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
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/example-key-id"
    }
  ]
}
```

When the key policy enables IAM delegation, this policy can grant the role access to the key, subject to applicable explicit denies and other authorization controls.

### Direct Key Policy Authorization vs IAM Delegation

| Approach | Permission Defined In | Advantages | Considerations |
|---|---|---|---|
| Direct key policy authorization | KMS key policy | Explicit principal-level access | Policy can become large |
| IAM delegation | IAM policy, enabled by key policy | Centralized identity permission management | Requires careful IAM governance |
| KMS grant | Grant associated with key | Useful for service and resource workflows | Grant lifecycle must be managed |

A practical organization may use account-level IAM delegation for general workload access while retaining direct key policy statements for specific cross-account or service integration requirements.

## Cross-Account KMS Access

### How Cross-Account Access Works

A workload in one AWS account may need to use a KMS key owned by another account.

For example:

- Account A owns a customer managed KMS key.
- Account B runs a backend application.
- The backend role in Account B needs to decrypt data encrypted with the key in Account A.

Cross-account KMS access requires permission in both accounts.

The key policy in the key-owning account must allow the external account or principal.

The IAM policy in the caller's account must also allow the required KMS operation.

```mermaid
flowchart TD
    A[Account B Backend Role] --> B[Assume / Use AWS Credentials]
    B --> C[KMS Decrypt Request]
    C --> D[Account A KMS Key Policy]
    C --> E[Account B IAM Policy]
    D --> F{Authorization}
    E --> F
    F -->|Allowed| G[Decrypt Operation]
    F -->|Denied| H[AccessDeniedException]
```

### Key Policy in Account A

Allow the external account principal to use the key.

```json
{
  "Sid": "AllowExternalAccountUsage",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::444455556666:root"
  },
  "Action": [
    "kms:Decrypt",
    "kms:DescribeKey"
  ],
  "Resource": "*"
}
```

This delegates the specified permissions to the external account. It does not automatically grant every role in that account access.

### IAM Policy in Account B

Attach an identity policy to the application role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DecryptFromExternalAccount",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:DescribeKey"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/example-key-id"
    }
  ]
}
```

Both policies are required.

### Cross-Account Considerations

- Use the full KMS key ARN in application configuration.
- Do not use an alias ARN when an API requires a key identifier that must resolve across accounts.
- Ensure the key and caller operate in compatible Regions.
- Protect the external account's IAM role and trust policies.
- Review both accounts' CloudTrail records.
- Avoid broad external account permissions.
- Verify the key policy after every cross-account configuration change.

Cross-account access through KMS key policies is supported for applicable cryptographic operations and `kms:CreateGrant`. Other key-management operations are not generally delegated through this mechanism.

AWS-managed keys cannot be shared for cross-account use in the same way as customer managed keys. Use a customer managed key when another account needs direct KMS access.

## Service-Mediated Access with KMS

AWS services frequently use KMS keys on behalf of an IAM principal.

Examples include:

- S3 encrypting objects.
- EBS encrypting volumes.
- RDS encrypting database storage.
- Secrets Manager encrypting secrets.
- SQS encrypting messages.
- SNS encrypting topics.

The application may not call KMS directly. Instead, the integrated AWS service calls KMS using a forward access session associated with the requesting principal.

### The `kms:ViaService` Condition

The `kms:ViaService` condition key restricts KMS usage to requests made through specified AWS services.

Example:

```json
{
  "Sid": "AllowSecretsManagerUse",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:role/BackendApplicationRole"
  },
  "Action": [
    "kms:Decrypt",
    "kms:GenerateDataKey"
  ],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "kms:ViaService": "secretsmanager.ap-south-1.amazonaws.com"
    }
  }
}
```

This condition restricts the statement to supported requests made through Secrets Manager in the specified Region.

It does not replace the IAM permissions required to access Secrets Manager itself.

### Why Use `kms:ViaService`?

Consider a backend application that needs to retrieve database credentials from Secrets Manager.

The application should be able to retrieve the secret, but it may not need direct permission to call `kms:Decrypt` against arbitrary ciphertext.

A `kms:ViaService` condition can restrict the KMS usage to the intended service integration.

This reduces the ways a compromised application role can use the key.

### Important Limitations

- The condition applies only to supported forward access session requests.
- The integrated service must support the condition key.
- The service and Region value must match the actual request path.
- Direct SDK calls to KMS do not satisfy a service-mediated condition.
- Incorrect conditions can break service access even when IAM permissions appear correct.

See [AWS KMS condition keys](https://docs.aws.amazon.com/kms/latest/developerguide/conditions-kms.html).

## Encryption Context Conditions

### What Is Encryption Context?

Encryption context is additional authenticated data supplied with supported symmetric encryption operations.

It consists of key-value pairs that are cryptographically bound to the encrypted data.

For example:

```json
{
  "application": "billing-service",
  "environment": "production",
  "tenant_id": "tenant-123"
}
```

The encryption context is not secret. It is included in plaintext API request metadata and can appear in CloudTrail records.

The same encryption context must be supplied when decrypting data that was encrypted with that context.

### Restricting Access with Encryption Context

KMS key policies can use encryption-context condition keys to restrict cryptographic operations.

Example:

```json
{
  "Sid": "AllowBillingApplicationDecrypt",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:role/BillingApplicationRole"
  },
  "Action": [
    "kms:Decrypt"
  ],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "kms:EncryptionContext:application": "billing-service",
      "kms:EncryptionContext:environment": "production"
    }
  }
}
```

This allows decryption only when the required encryption-context values are present and match.

### Python Example with Boto3

```python
import boto3


kms = boto3.client("kms", region_name="ap-south-1")

encryption_context = {
    "application": "billing-service",
    "environment": "production",
    "tenant_id": "tenant-123",
}

encrypted = kms.encrypt(
    KeyId="arn:aws:kms:ap-south-1:123456789012:key/example-key-id",
    Plaintext=b"sensitive-payload",
    EncryptionContext=encryption_context,
)

decrypted = kms.decrypt(
    CiphertextBlob=encrypted["CiphertextBlob"],
    EncryptionContext=encryption_context,
)

plaintext = decrypted["Plaintext"]
```

### Production Considerations

- Use stable encryption-context keys and values.
- Ensure encryption and decryption use the same context.
- Do not put passwords, tokens, or other secrets in the context.
- Avoid using mutable attributes as the only authorization boundary.
- Design context values around trusted application identity and resource ownership.
- Test policy conditions with both valid and invalid context values.

Encryption context can provide useful defense in depth, but it does not replace application authorization.

## Grants in AWS KMS

### What Is a Grant?

A KMS grant is a delegation mechanism that allows a principal to perform specific operations on a KMS key.

Grants are useful when permissions need to be created dynamically or associated with an AWS resource lifecycle.

For example, an AWS service may create a grant that allows it to use a customer managed key for a particular encrypted resource.

### Grant Components

| Component | Purpose |
|---|---|
| Grantee principal | Principal receiving permission |
| Operations | Allowed KMS operations |
| Retiring principal | Principal allowed to retire the grant |
| Constraints | Optional restrictions on grant use |
| Grant token | Supports immediate use of a newly created grant before eventual consistency completes |

### Example Grant

```python
import boto3


kms = boto3.client("kms", region_name="ap-south-1")

response = kms.create_grant(
    KeyId="arn:aws:kms:ap-south-1:123456789012:key/example-key-id",
    GranteePrincipal=(
        "arn:aws:iam::123456789012:role/ReportingApplicationRole"
    ),
    Operations=[
        "Decrypt",
    ],
    Name="reporting-application-decrypt",
)

grant_id = response["GrantId"]
grant_token = response["GrantToken"]
```

The caller must have permission to create the grant, and the key policy must authorize that grant creation.

### Grant Constraints

A grant can include encryption-context constraints.

Example:

```python
response = kms.create_grant(
    KeyId="arn:aws:kms:ap-south-1:123456789012:key/example-key-id",
    GranteePrincipal=(
        "arn:aws:iam::123456789012:role/ReportingApplicationRole"
    ),
    Operations=[
        "Decrypt",
    ],
    Constraints={
        "EncryptionContextEquals": {
            "application": "reporting-service",
            "environment": "production",
        }
    },
)
```

### Grants vs Key Policies

| Feature | Key Policy | KMS Grant |
|---|---|---|
| Attached to | KMS key | KMS key |
| Typical use | Primary access control | Delegated access |
| Permission lifecycle | Policy-managed | Grant-managed |
| Supports temporary workflows | Less convenient | Suitable |
| Supports service integrations | Yes | Commonly used |
| Supports encryption-context constraints | Yes | Yes |
| Can be revoked | By updating policy or other authorization controls | Yes, using grant revocation where authorized |

Avoid creating grants indiscriminately. Monitor grant creation and retirement, especially when integrated services create grants automatically.

## KMS Key Policy Conditions

Conditions provide additional restrictions on when a principal can use a key.

Common condition keys include:

| Condition Key | Purpose |
|---|---|
| `kms:ViaService` | Restricts service-mediated key usage |
| `kms:CallerAccount` | Restricts requests to a specified account |
| `kms:EncryptionContext:context-key` | Matches a specific encryption-context value |
| `kms:EncryptionContextKeys` | Restricts the encryption-context keys |
| `kms:GrantIsForAWSResource` | Restricts grant creation for AWS resource use |
| `kms:GrantOperations` | Restricts the operations in a grant |
| `kms:RequestAlias` | Restricts operations based on the alias used in a request |
| `aws:PrincipalArn` | Restricts access based on the requesting principal ARN |

### Restricting Grant Creation to AWS Resources

A common pattern is to allow an application role to create grants only for supported AWS resource integrations.

```json
{
  "Sid": "AllowAWSResourceGrants",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:role/InfrastructureRole"
  },
  "Action": [
    "kms:CreateGrant"
  ],
  "Resource": "*",
  "Condition": {
    "Bool": {
      "kms:GrantIsForAWSResource": "true"
    }
  }
}
```

This reduces the risk of unrestricted grant creation.

### Avoid Overly Restrictive Conditions

Conditions can accidentally block legitimate service operations.

For example, a `kms:ViaService` condition designed for Secrets Manager can break a workload that also needs direct KMS operations.

Separate the access paths into different policy statements instead of combining unrelated requirements into one restrictive statement.

## Key Policies for Common Backend Services

### Amazon S3

For S3 objects encrypted with a customer managed KMS key, the relevant principals and service-mediated access path must be authorized.

Typical application permissions include:

- `s3:GetObject`
- `s3:PutObject`
- `kms:Decrypt` for reading encrypted objects
- `kms:GenerateDataKey` for writing encrypted objects

The exact KMS permissions depend on the S3 operation, encryption configuration, and whether the request is made directly or through an integrated service workflow.

Example key policy statement:

```json
{
  "Sid": "AllowS3UseForApplicationRole",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:role/DocumentServiceRole"
  },
  "Action": [
    "kms:Decrypt",
    "kms:GenerateDataKey"
  ],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "kms:ViaService": "s3.ap-south-1.amazonaws.com"
    }
  }
}
```

For S3, also consider encryption-context restrictions where appropriate.

S3 commonly uses an encryption context containing the object ARN or bucket-level information, depending on the S3 encryption configuration.

### Amazon RDS

RDS uses KMS keys to encrypt database storage, snapshots, and related resources.

The permissions required by the RDS service and the principal creating or managing the resource depend on the operation.

For example, creating an encrypted RDS instance with a customer managed key may require the deployment principal to have the appropriate KMS permissions and grant-creation capability.

Do not assume that the database application role needs direct `kms:Decrypt` permission. RDS storage encryption is handled by the managed service.

### AWS Secrets Manager

Secrets Manager uses KMS to encrypt secret values.

An application retrieving a secret typically needs:

- `secretsmanager:GetSecretValue`
- KMS permissions required for the selected customer managed key.

Example:

```json
{
  "Sid": "AllowSecretsManagerDecrypt",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::123456789012:role/BackendApplicationRole"
  },
  "Action": [
    "kms:Decrypt"
  ],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "kms:ViaService": "secretsmanager.ap-south-1.amazonaws.com"
    }
  }
}
```

The application should retrieve secrets through Secrets Manager rather than downloading encrypted secret ciphertext and decrypting it independently.

### Amazon SQS

For an encrypted SQS queue, the producer and consumer may require different KMS permissions.

| Workload | Typical KMS Permission |
|---|---|
| Producer | `kms:GenerateDataKey` and applicable encryption permissions |
| Consumer | `kms:Decrypt` |
| Queue service | Service-mediated use through the configured integration |

The exact requirements depend on the queue encryption mode and service integration.

Restrict access to the intended queue and avoid granting broad KMS usage to every application role.

## Key Policies with AWS CDK

AWS CDK provides constructs for creating KMS keys and configuring their key policies.

The following example creates a customer managed symmetric encryption key with:

- Key rotation enabled.
- A dedicated administrator role.
- A dedicated backend application role.
- Restricted cryptographic permissions.
- An alias for application configuration.

### CDK Python Example

```python
from aws_cdk import (
    Stack,
    aws_iam as iam,
    aws_kms as kms,
)
from constructs import Construct


class KmsPolicyStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(
            scope,
            construct_id,
            **kwargs,
        )

        kms_admin_role = iam.Role(
            self,
            "KmsAdministratorRole",
            assumed_by=iam.AccountPrincipal(
                self.account,
            ),
            description="Administrates the application KMS key",
        )

        backend_role = iam.Role(
            self,
            "BackendApplicationRole",
            assumed_by=iam.AccountPrincipal(
                self.account,
            ),
            description="Uses the application KMS key",
        )

        key = kms.Key(
            self,
            "ApplicationDataKey",
            description="KMS key for application data encryption",
            enable_key_rotation=True,
            key_spec=kms.KeySpec.SYMMETRIC_DEFAULT,
            key_usage=kms.KeyUsage.ENCRYPT_DECRYPT,
            admins=[
                kms_admin_role,
            ],
            policy=None,
        )

        key.grant_encrypt_decrypt(
            backend_role,
        )

        key.add_alias(
            "alias/application-data",
        )
```

The example uses `AccountPrincipal` for role trust to keep the focus on KMS policy construction. In a production deployment, replace this with a narrowly scoped workload trust policy, such as an ECS task role, Lambda execution role, or federated CI/CD role.

The CDK `Key` construct manages the key policy and can add permissions when grants are created.

### Explicit Key Policy Configuration

For more direct control, define the policy statements explicitly.

```python
from aws_cdk import (
    aws_iam as iam,
    aws_kms as kms,
)


key_policy = iam.PolicyDocument(
    statements=[
        iam.PolicyStatement(
            sid="EnableAccountIAMDelegation",
            effect=iam.Effect.ALLOW,
            principals=[
                iam.AccountRootPrincipal(),
            ],
            actions=[
                "kms:*",
            ],
            resources=[
                "*",
            ],
        ),
        iam.PolicyStatement(
            sid="AllowBackendDecrypt",
            effect=iam.Effect.ALLOW,
            principals=[
                iam.ArnPrincipal(
                    "arn:aws:iam::123456789012:role/BackendApplicationRole"
                ),
            ],
            actions=[
                "kms:Decrypt",
                "kms:DescribeKey",
            ],
            resources=[
                "*",
            ],
        ),
    ]
)

key = kms.Key(
    self,
    "ApplicationDataKey",
    enable_key_rotation=True,
    policy=key_policy,
)
```

When providing a custom key policy, verify that it retains an appropriate administrative recovery path and the required permissions for future policy updates.

Do not assume that a custom policy automatically includes the default account delegation statement.

### Grant-Based CDK Permissions

For most application roles, prefer the CDK grant APIs when their generated permissions match the required access pattern.

```python
key.grant_encrypt_decrypt(
    backend_role,
)
```

For a decrypt-only workload:

```python
key.grant_decrypt(
    backend_role,
)
```

Review the synthesized CloudFormation policy to verify the resulting actions and conditions.

## Managing Key Policies with AWS CLI

### Retrieve a Key Policy

```bash
aws kms get-key-policy \
  --key-id "$KMS_KEY_ID" \
  --policy-name default \
  --region ap-south-1
```

### List Key Policies

```bash
aws kms list-key-policies \
  --key-id "$KMS_KEY_ID" \
  --region ap-south-1
```

### Update a Key Policy

Store the policy in a JSON file:

```text
kms-key-policy.json
```

Apply it:

```bash
aws kms put-key-policy \
  --key-id "$KMS_KEY_ID" \
  --policy-name default \
  --policy file://kms-key-policy.json \
  --region ap-south-1
```

KMS validates the policy and performs a lockout safety check unless the caller explicitly bypasses it.

Avoid using the bypass option in normal deployment workflows.

### Inspect Key Metadata

```bash
aws kms describe-key \
  --key-id "$KMS_KEY_ID" \
  --region ap-south-1
```

### Inspect Grants

```bash
aws kms list-grants \
  --key-id "$KMS_KEY_ID" \
  --region ap-south-1
```

### Review Key Rotation

```bash
aws kms get-key-rotation-status \
  --key-id "$KMS_KEY_ID" \
  --region ap-south-1
```

Use the CLI for operational inspection and controlled troubleshooting. For long-term infrastructure management, keep policy changes in CDK or CloudFormation.

## Policy Evaluation and Troubleshooting

KMS authorization failures are often caused by a mismatch between the key policy, IAM policy, grants, or service integration configuration.

### Authorization Evaluation

For a same-account request, check:

1. Does the key policy directly allow the principal?
2. If relying on IAM policies, does the key policy enable IAM delegation?
3. Does the principal's IAM policy allow the required KMS operation?
4. Is there an applicable explicit deny?
5. Is the key enabled and in the correct Region?
6. Are any conditions satisfied?
7. Does the request use the intended key?

For cross-account access, additionally verify:

- The key policy allows the external account or principal.
- The caller's IAM policy allows the KMS operation.
- The external account is enabled in the key's Region.
- The request uses the correct key ARN.

### Common Access Errors

| Error | Possible Cause | Investigation |
|---|---|---|
| `AccessDeniedException` | Missing key policy or IAM permission | Inspect both policy layers |
| `InvalidKeyUsageException` | Operation incompatible with key usage | Check key specification and usage |
| `DisabledException` | Key is disabled | Inspect key state |
| `KMSInvalidStateException` | Key is not in a usable state | Inspect key lifecycle status |
| `NotFoundException` | Incorrect key ID, ARN, or Region | Verify key identifier and Region |
| `InvalidCiphertextException` | Wrong ciphertext or encryption context | Verify ciphertext and encryption context |
| Grant-related access failure | Missing or invalid grant | Inspect grants and grant constraints |

### Troubleshooting Workflow

```mermaid
flowchart TD
    A[KMS Access Denied] --> B[Identify Caller Principal]
    B --> C[Identify KMS Key and Region]
    C --> D[Inspect Key Policy]
    D --> E[Inspect IAM Policy]
    E --> F[Inspect Grants]
    F --> G[Check Conditions]
    G --> H[Check Key State]
    H --> I[Check Service Integration]
    I --> J[Reproduce with Minimal Request]
```

### Verify the Effective Principal

When an application runs through an assumed IAM role, the caller is typically represented by an STS assumed-role session ARN.

Use:

```bash
aws sts get-caller-identity
```

Do not confuse the assumed-role session ARN with the underlying IAM role ARN used in policy configuration.

### Verify the Encryption Context

For a ciphertext created with an encryption context, the decrypt request must supply the matching context.

A mismatch can result in `InvalidCiphertextException`, even when IAM and key policy permissions are correct.

### Inspect CloudTrail

KMS API activity is recorded through CloudTrail.

Investigate:

- `Encrypt`
- `Decrypt`
- `GenerateDataKey`
- `CreateGrant`
- `RevokeGrant`
- `PutKeyPolicy`
- `DisableKey`
- `ScheduleKeyDeletion`

CloudTrail can help identify the requesting principal, key, operation, and relevant request context.

Do not assume that every application-level encryption event is represented by an application log. Correlate CloudTrail records with backend request identifiers where possible.

## Security Best Practices

### Separate Key Administration and Usage

Use separate IAM roles for:

- Key administration.
- Application encryption and decryption.
- Infrastructure deployment.
- Security auditing.

Do not grant application runtime roles permission to modify key policies.

### Avoid Wildcard Principals

Avoid:

```json
{
  "Principal": "*"
}
```

A wildcard principal can expose the key to unintended principals unless restrictive conditions are applied.

Prefer explicit role ARNs or account principals with carefully controlled IAM delegation.

### Restrict Cryptographic Actions

Avoid granting:

```json
{
  "Action": "kms:*"
}
```

to ordinary application roles.

Use only the operations required by the workload.

### Protect Policy Modification

The following operations should be tightly controlled:

- `kms:PutKeyPolicy`
- `kms:CreateGrant`
- `kms:RevokeGrant`
- `kms:ScheduleKeyDeletion`
- `kms:DisableKey`
- `kms:EnableKey`

An administrator who can modify the key policy may be able to grant additional access, even if the original policy does not explicitly permit that principal to perform cryptographic operations.

### Use Conditions Where Appropriate

Apply conditions such as:

- `kms:ViaService`
- Encryption-context restrictions.
- `kms:GrantIsForAWSResource`
- `kms:CallerAccount`

Conditions should reflect the actual service integration and request path.

Test them before production deployment.

### Protect Key Deletion

Key deletion is destructive and may make encrypted data permanently unrecoverable.

Use a controlled deletion process:

- Restrict `kms:ScheduleKeyDeletion`.
- Require change approval.
- Review key dependencies.
- Maintain recovery and retention procedures.
- Use the mandatory deletion waiting period.
- Avoid deleting keys that protect retained backups or historical data.

### Monitor Key Usage

Enable CloudTrail and review key-policy changes, grant activity, and cryptographic operations.

Alert on unexpected changes to key policies and unusual decryption activity.

## Reliability and Disaster Recovery

KMS key policies are part of the data-recovery architecture.

If a key becomes unavailable, encrypted application data may become inaccessible even when the underlying storage remains healthy.

### Key Availability

A KMS key can become unavailable for cryptographic operations when it is:

- Disabled.
- Pending deletion.
- In a state incompatible with the requested operation.
- Restricted by an updated key policy.
- Inaccessible because of an authorization change.

Before changing a key policy, identify all dependent workloads and AWS resources.

### Backup and Recovery Considerations

For critical encrypted data:

- Document key ownership and Region.
- Maintain controlled key-administration access.
- Review multi-Region key requirements.
- Ensure backup and restore workflows can access the required keys.
- Test restoration using the actual recovery roles.
- Retain keys for as long as dependent backups and data must remain decryptable.
- Coordinate key deletion with data-retention requirements.

Backing up ciphertext without preserving access to the required encryption key is not a complete recovery strategy.

### Multi-Region Keys

KMS multi-Region keys have related key material across Regions, but each regional key has its own key policy and regional resource identity.

Do not assume that changing the key policy in one Region automatically changes the policy of its related multi-Region keys.

Manage and validate the policies of each regional key independently.

## Cost Considerations

Key policies do not have a separate charge, but the KMS operations and resources they authorize can incur costs.

| Component | Cost Consideration |
|---|---|
| Customer managed KMS keys | Monthly key charges |
| KMS API requests | Applicable request charges |
| Automatic key rotation | Applicable KMS pricing rules |
| CloudTrail | Event delivery and storage configuration |
| CloudWatch | Metrics, alarms, and log ingestion |
| Multi-Region keys | Charges for each regional key |
| External integrations | Additional service and data-processing costs |

Avoid unnecessary KMS calls in high-throughput backend services.

For large application payloads, use envelope encryption rather than sending the entire payload directly to KMS.

## Common Mistakes and Production Pitfalls

### Assuming IAM Permissions Are Sufficient

**Problem:** An IAM role has `kms:Decrypt`, but KMS returns `AccessDeniedException`.

**Reason:** The key policy does not enable IAM delegation or directly authorize the principal.

**Solution:** Inspect the key policy and verify that it enables the intended authorization model.

### Removing the Account Delegation Statement

**Problem:** IAM administrators can no longer grant access through identity policies.

**Reason:** The key policy no longer contains the account-level IAM delegation statement.

**Solution:** Retain the statement when IAM-based permission management is required.

### Giving Application Roles `kms:*`

**Problem:** A compromised backend role can modify key access or perform administrative operations.

**Reason:** Cryptographic usage and key administration are combined.

**Solution:** Grant only the cryptographic operations the application requires.

### Confusing Account Root with the Root User

**Problem:** Engineers assume the default account principal gives direct access only to the root user.

**Reason:** The account principal is misunderstood.

**Solution:** Recognize that it enables account-level IAM delegation.

### Configuring Only One Side of Cross-Account Access

**Problem:** A role in another account cannot use the key.

**Reason:** The key-owning account permits access, but the caller's IAM policy does not, or vice versa.

**Solution:** Configure both the key policy and the external IAM policy.

### Overusing `kms:ViaService`

**Problem:** Direct KMS SDK calls fail after a service restriction is introduced.

**Reason:** The request does not originate through the service specified in the condition.

**Solution:** Separate direct cryptographic access and service-mediated access into distinct statements.

### Incorrect Encryption Context

**Problem:** Decryption fails even though the role has permission.

**Reason:** The encryption context differs from the one used during encryption.

**Solution:** Persist and reconstruct the required context consistently.

### Deleting a Key Before Its Data Retention Period Ends

**Problem:** Historical backups and encrypted records become unrecoverable.

**Reason:** Key deletion is treated as ordinary infrastructure cleanup.

**Solution:** Track key dependencies and require an approved deletion process.

### Treating Grants as Permanent Policy Statements

**Problem:** Unexpected principals retain access through grants.

**Reason:** Engineers inspect only the key policy and IAM policies.

**Solution:** Include grants in access reviews and operational audits.

### Replacing a Key Policy Without Reviewing Existing Statements

**Problem:** AWS services or workloads lose access after deployment.

**Reason:** A new policy is treated as a partial update.

**Solution:** Review the complete policy document before applying `PutKeyPolicy`.

## Production Architecture Recommendations

For a backend platform using multiple AWS services, a practical KMS architecture separates key administration, workload access, and service-mediated encryption.

```mermaid
flowchart TD
    A[Security Administration Account] --> B[KMS Administrator Role]
    B --> C[Customer Managed KMS Key]

    C --> D[Backend Application Role]
    C --> E[Secrets Manager]
    C --> F[S3]
    C --> G[SQS]
    C --> H[RDS]

    D --> I[Application Encryption / Decryption]
    E --> J[Database Credentials]
    F --> K[Document Storage]
    G --> L[Encrypted Messages]
    H --> M[Encrypted Database Storage]

    N[CloudTrail] --> O[Security Monitoring]
    C --> N
```

Recommended design decisions:

| Area | Recommendation |
|---|---|
| Key ownership | Use dedicated customer managed keys for sensitive workloads |
| Administration | Separate key administrators from application roles |
| IAM delegation | Retain account delegation when IAM-based authorization is required |
| Application access | Grant only required cryptographic actions |
| AWS service integration | Use service-specific conditions where supported |
| Cross-account access | Configure both key policy and caller IAM policy |
| Encryption context | Use stable, non-sensitive contextual attributes |
| Grants | Review grant creation and lifecycle |
| Key rotation | Enable rotation where supported and appropriate |
| Monitoring | Audit policy changes and cryptographic operations |
| Recovery | Preserve key availability for the full data-retention period |
| Infrastructure | Manage key policies through CDK or CloudFormation |

## Interview Questions

### What is an AWS KMS key policy?

A key policy is a resource-based policy attached to a KMS key. It is the primary mechanism for controlling who can administer or use that key.

### Is a KMS key policy mandatory?

Yes. Every KMS key must have a key policy.

### Can an IAM policy independently grant KMS access?

No. The key policy must enable IAM delegation or directly authorize the principal. An IAM allow policy alone is not sufficient.

### What does the account root principal mean in a default key policy?

It represents the AWS account principal and enables the account to delegate permissions through IAM policies. It does not mean that only the root user can use the key.

### What is the difference between a key administrator and a key user?

A key administrator manages the key's configuration and lifecycle. A key user performs cryptographic operations such as encryption, decryption, and data-key generation.

### How does cross-account KMS access work?

The key-owning account must authorize the external account or principal in the key policy. The external account must also attach an IAM policy granting the required KMS operations to the caller.

### What is the purpose of `kms:ViaService`?

It restricts KMS key usage to supported requests made through specified AWS services, helping limit direct use of the key by an application principal.

### What is encryption context?

Encryption context is non-secret key-value metadata cryptographically bound to supported symmetric encryption operations. The matching context must be supplied during decryption.

### What is a KMS grant?

A grant is a delegation mechanism that allows a principal to perform specific operations on a KMS key without repeatedly modifying the key policy.

### Why should application roles not receive `kms:*`?

It combines cryptographic usage with administrative capabilities, increasing the impact of compromised application credentials.

### Does a multi-Region KMS key share one policy across Regions?

No. Each regional key has its own key policy and resource identity. Policies must be managed and validated independently.

## Official References

- [Key policies in AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html)
- [Default KMS key policy](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-default.html)
- [Creating a KMS key policy](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-overview.html)
- [Controlling access to KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/control-access.html)
- [Using IAM policies with AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/iam-policies.html)
- [Allowing users in other accounts to use a KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html)
- [AWS KMS condition keys](https://docs.aws.amazon.com/kms/latest/developerguide/conditions-kms.html)
- [KMS grants](https://docs.aws.amazon.com/kms/latest/developerguide/grants.html)
- [Determining access to KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/determining-access-key-policy.html)
- [Troubleshooting KMS permissions](https://docs.aws.amazon.com/kms/latest/developerguide/policy-evaluation.html)
- [AWS CDK KMS Construct Library](https://docs.aws.amazon.com/cdk/api/v2/python/aws_cdk.aws_kms/README.html)
- [AWS KMS API permissions reference](https://docs.aws.amazon.com/kms/latest/developerguide/kms-api-permissions-reference.html)

## Key Takeaways

- Every KMS key requires a key policy, and IAM policies can grant access only when the key policy enables IAM delegation or directly authorizes the principal.
- Separate key administration from cryptographic usage; application roles should receive only the KMS operations required by their workloads.
- Cross-account KMS access requires authorization in both the key-owning account's key policy and the caller's IAM policy.
- Use conditions such as `kms:ViaService` and encryption-context restrictions to narrow access, while ensuring they match the actual request path.
- Treat key policies, grants, rotation, monitoring, and recovery access as critical parts of the data-protection architecture.