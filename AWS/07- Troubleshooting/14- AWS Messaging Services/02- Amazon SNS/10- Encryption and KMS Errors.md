# 10- Encryption and KMS Errors

## Overview

Amazon Simple Notification Service (SNS) supports server-side encryption (SSE) to protect message data at rest. SNS uses AWS Key Management Service (KMS) to encrypt and decrypt messages associated with encrypted topics.

Encryption-related failures can prevent publishers from publishing messages, subscribers from receiving notifications, or SNS from accessing the encryption key required for message processing.

These failures commonly occur because of:

- Incorrect KMS key policies.
- Missing IAM permissions.
- Disabled or deleted KMS keys.
- Incorrect key ARN or region.
- Cross-account key authorization problems.
- Key rotation or key replacement issues.
- Encryption configuration mismatches.
- Missing permissions for downstream encrypted destinations.

In production event-driven architectures, encryption problems can affect multiple services simultaneously. A single KMS authorization failure can interrupt publishing or delivery across several microservices.

Troubleshooting requires understanding where encryption occurs, which principal performs each KMS operation, and which key policy and IAM permissions apply.

## SNS Server-Side Encryption Architecture

SNS server-side encryption protects messages stored by the service using an AWS KMS key.

When a publisher sends a message to an encrypted SNS topic, SNS uses the configured KMS key to protect the message data before storing it.

The encryption process involves data keys generated and protected by KMS.

SNS uses envelope encryption rather than directly encrypting every message with the KMS key.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant S as Amazon SNS
    participant K as AWS KMS
    participant D as SNS Storage
    participant C as Subscriber

    P->>S: Publish message
    S->>K: GenerateDataKey
    K-->>S: Plaintext and encrypted data key
    S->>S: Encrypt message using data key
    S->>D: Store encrypted message and encrypted data key
    S->>D: Retrieve encrypted message
    S->>K: Decrypt encrypted data key
    K-->>S: Plaintext data key
    S->>S: Decrypt message
    S->>C: Deliver notification
```

The KMS key protects the data key. SNS uses the data key to encrypt and decrypt message content.

This architecture provides:

- Encryption at rest.
- Centralized key management.
- Access control through IAM and key policies.
- Key rotation support.
- Auditability through AWS CloudTrail.

SNS manages the internal encryption and decryption operations. Application publishers and subscribers do not normally need to decrypt SNS storage data themselves.

## Understand SNS Encryption Configuration

SNS supports encryption using:

- AWS-managed KMS keys.
- Customer-managed KMS keys.

The choice affects control over key policies, access permissions, auditing, and key lifecycle management.

### AWS-managed keys

AWS-managed keys are created and managed by AWS for a supported service integration.

For SNS, the AWS-managed key alias is:

```text
alias/aws/sns
```

Advantages:

- Minimal key administration.
- AWS manages key rotation.
- No need to maintain a custom key policy for normal service usage.

Limitations:

- Limited control over key policies.
- Limited flexibility for cross-account authorization.
- Less control over key lifecycle and administrative access.

Use AWS-managed keys when the default encryption controls satisfy the application's security requirements.

### Customer-managed keys

Customer-managed keys provide explicit control over key policies and lifecycle management.

They are appropriate when an organization requires:

- Custom key access policies.
- Cross-account encryption authorization.
- Centralized security administration.
- Detailed key usage auditing.
- Controlled key rotation.
- Explicit separation of key administrators and application operators.

However, incorrect key policies can interrupt SNS publishing or delivery.

### Comparison

| Feature | AWS-managed key | Customer-managed key |
|---|---|---|
| Key administration | AWS | Customer |
| Custom key policy | No direct customer control | Supported |
| Key rotation | AWS-managed | Configurable |
| Cross-account flexibility | Limited | Supported with appropriate policies |
| Key deletion control | AWS-managed lifecycle | Customer-controlled |
| Operational responsibility | Lower | Higher |
| Custom authorization | Limited | Flexible |

## Inspect SNS Topic Encryption

Start by checking the topic's encryption configuration.

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --region ap-south-1
```

Inspect:

```text
KmsMasterKeyId
```

This attribute identifies the KMS key configured for the topic.

A customer-managed key might appear as:

```text
arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555
```

An AWS-managed key can be referenced using:

```text
alias/aws/sns
```

Verify:

- The topic is configured with the intended key.
- The key belongs to the expected account.
- The key is in the same region as the SNS topic.
- The key is enabled.
- The key policy permits the required operations.
- The relevant IAM identity has the required permissions.

### Set the topic encryption key

To configure a customer-managed key:

```bash
aws sns set-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --attribute-name KmsMasterKeyId \
    --attribute-value arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

Verify the updated configuration:

```bash
aws sns get-topic-attributes \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --region ap-south-1
```

Changing the topic's KMS key does not automatically re-encrypt previously stored messages. Existing messages retain their original encryption characteristics until they are no longer retained by the service.

## KMS Permissions Required by SNS

SNS requires permissions to use the configured KMS key.

Important KMS actions include:

| KMS action | Purpose |
|---|---|
| `kms:GenerateDataKey` | Generates a data key used for message encryption |
| `kms:Decrypt` | Decrypts the encrypted data key |
| `kms:DescribeKey` | Retrieves key metadata |
| `kms:CreateGrant` | Creates a grant when required by a supported integration |

The exact permissions depend on the operation, service integration, and authorization configuration.

For SNS topic encryption, ensure the required permissions are granted to the relevant publisher identities and that the KMS key policy permits SNS to use the key for the intended topic.

Do not assume that allowing `sns:Publish` automatically grants access to the KMS key.

SNS authorization and KMS authorization are separate security checks.

## Understand KMS Authorization

KMS authorization involves multiple policy mechanisms.

| Policy mechanism | Responsibility |
|---|---|
| IAM identity policy | Grants permissions to an IAM user or role |
| KMS key policy | Defines who can use and administer the key |
| KMS grant | Provides delegated access to a key |
| Service control policy | Restricts permissions across an AWS organization |
| Permissions boundary | Limits the maximum permissions available to an identity |
| Session policy | Restricts permissions for a temporary session |

For a customer-managed key, the key policy is particularly important.

An IAM policy granting `kms:Decrypt` does not automatically provide access if the key policy does not enable the relevant IAM authorization or directly authorize the principal.

### Inspect the key policy

```bash
aws kms get-key-policy \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --policy-name default \
    --region ap-south-1
```

Review:

- Key administrators.
- Key users.
- SNS service permissions.
- Publisher role permissions.
- Cross-account principals.
- Explicit deny statements.
- Conditions restricting key usage.

### Example key policy

The following is a representative policy structure for a customer-managed key.

It preserves account-level administration and grants SNS service access under a source restriction.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableAccountIAMPermissions",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowSNSUseForOrdersTopic",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": [
        "kms:GenerateDataKey",
        "kms:Decrypt"
      ],
      "Resource": "*",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-events"
        }
      }
    }
  ]
}
```

This is an illustrative policy component, not a universal replacement for an existing key policy.

The account-root statement enables IAM policies in the account to participate in authorization. It does not mean every identity automatically receives unrestricted KMS access.

For production:

- Preserve the existing key administration statements.
- Restrict key usage to approved principals.
- Apply service-specific conditions where supported.
- Avoid wildcard principals.
- Test changes in a non-production environment.
- Maintain a recovery path for key administrators.

## Publisher Permission Failures

The application publishing to an encrypted SNS topic may require KMS permissions in addition to `sns:Publish`.

Consider a backend service running with an IAM role:

```text
arn:aws:iam::123456789012:role/orders-api-role
```

The role needs permission to publish to the SNS topic and use the configured KMS key as required by SNS.

### Example IAM policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishOrdersEvents",
      "Effect": "Allow",
      "Action": [
        "sns:Publish"
      ],
      "Resource": "arn:aws:sns:ap-south-1:123456789012:orders-events"
    },
    {
      "Sid": "UseOrdersSNSKey",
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

The key policy must also authorize the role, either directly or through enabled IAM policy delegation.

Apply least privilege. Do not grant `kms:*` to an application role merely to resolve a publishing failure.

### Identify the publisher identity

For workloads using an assumed IAM role:

```bash
aws sts get-caller-identity
```

For ECS, EKS, EC2, or Lambda workloads, verify the actual runtime role rather than assuming that the developer's local AWS credentials are being used.

Common mistakes include:

- Updating the wrong IAM role.
- Modifying a developer role instead of the workload role.
- Using a key ARN from another region.
- Forgetting an explicit deny in an organization policy.
- Granting IAM permissions without enabling the corresponding key-policy authorization.

## KMS Key State and Lifecycle Errors

A KMS key must be usable when SNS needs it.

Inspect the key:

```bash
aws kms describe-key \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

Important fields include:

- `KeyState`
- `Enabled`
- `KeyManager`
- `KeyUsage`
- `KeySpec`
- `Origin`
- `Arn`

### Common key states

| Key state | Meaning | Operational impact |
|---|---|---|
| `Enabled` | Key is active | Normal cryptographic operations are available |
| `Disabled` | Key has been disabled | Cryptographic operations fail |
| `PendingDeletion` | Key is scheduled for deletion | Key is unavailable for normal use |
| `PendingImport` | Imported key material is not available | Cryptographic operations cannot proceed |
| `Unavailable` | Key is temporarily unavailable | Operations may fail until restored |

A disabled key cannot be used for normal encryption or decryption operations.

### Enable a disabled key

```bash
aws kms enable-key \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

Verify:

```bash
aws kms describe-key \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

Do not automatically enable a key without understanding why it was disabled. A deliberate security response or key compromise investigation may have caused the state change.

### Pending deletion

A key scheduled for deletion is not available for normal cryptographic use.

If deletion was initiated accidentally, cancel deletion when the key is still within the pending deletion period:

```bash
aws kms cancel-key-deletion \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

Then enable the key if necessary.

Key deletion is irreversible after the waiting period completes. Existing encrypted data that depends on the deleted key may become unrecoverable.

Treat key deletion as a high-impact change requiring approval and dependency analysis.

## KMS Key Rotation

Key rotation changes the cryptographic key material used for future operations while preserving the ability to decrypt data encrypted with older key material.

For supported customer-managed symmetric encryption keys, automatic rotation can be enabled.

### Enable automatic rotation

```bash
aws kms enable-key-rotation \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

Inspect rotation status:

```bash
aws kms get-key-rotation-status \
    --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
    --region ap-south-1
```

Automatic rotation is supported only for eligible KMS keys.

Rotation generally does not require changing the SNS topic configuration because the key ARN remains the same.

However, replacing the KMS key with a different key ARN is a separate operation and requires additional configuration and authorization changes.

### Rotation versus key replacement

| Operation | Behavior | SNS impact |
|---|---|---|
| Automatic key rotation | New key material is used under the same logical KMS key | Normally transparent to SNS |
| Manual key rotation | New KMS key is created | Topic configuration must be updated |
| Key replacement | Topic switches to a different KMS key ARN | New key authorization must be validated |
| Key deletion | Key becomes permanently unavailable after deletion completes | Encrypted data may become inaccessible |

Do not confuse automatic key rotation with replacing the KMS key.

## Cross-Account KMS Authorization

Cross-account SNS encryption requires authorization across account boundaries.

Consider:

- Account A owns the SNS topic.
- Account B owns the customer-managed KMS key.

The KMS key policy in Account B must authorize the relevant principal from Account A.

The identity in Account A must also have an IAM policy granting the required KMS actions.

A cross-account authorization flow requires both sides to permit access.

```mermaid
flowchart TD
    A[Publisher in Account A] --> B[SNS Topic in Account A]
    B --> C[KMS Request]
    C --> D[KMS Key Policy in Account B]
    D --> E{Principal Authorized?}
    E -->|Yes| F[Cryptographic Operation]
    E -->|No| G[AccessDenied]
```

### Cross-account key policy example

In Account B:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAccountAUseOfKey",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111111111111:root"
      },
      "Action": [
        "kms:GenerateDataKey",
        "kms:Decrypt",
        "kms:DescribeKey"
      ],
      "Resource": "*"
    }
  ]
}
```

This delegates authorization to Account A's IAM policies for the specified KMS actions.

The key policy must preserve appropriate key administration permissions.

In Account A, grant the relevant publisher role the required permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UseExternalSNSKey",
      "Effect": "Allow",
      "Action": [
        "kms:GenerateDataKey",
        "kms:Decrypt",
        "kms:DescribeKey"
      ],
      "Resource": "arn:aws:kms:ap-south-1:222222222222:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

Cross-account KMS usage requires a compatible key type and supported operation. Review the exact service integration requirements before deploying the policy.

Do not grant the entire external account unrestricted KMS access when a specific workload role can be authorized.

## SNS-to-SQS Encryption Failures

SNS can deliver notifications to an SQS queue encrypted with a KMS key.

This introduces a separate encryption boundary.

There are two independent encryption configurations:

1. SNS topic encryption.
2. SQS queue encryption.

The KMS key used by the SNS topic does not automatically authorize SNS to send messages to an encrypted SQS queue.

### SNS topic encryption

SNS uses its configured KMS key to protect topic messages at rest.

### SQS queue encryption

SQS uses its configured encryption key to protect messages stored in the queue.

For an SQS queue encrypted with a customer-managed KMS key, SNS requires the permissions needed to use that key for message delivery.

A representative key policy statement is:

```json
{
  "Sid": "AllowSNSForSQSDelivery",
  "Effect": "Allow",
  "Principal": {
    "Service": "sns.amazonaws.com"
  },
  "Action": [
    "kms:Decrypt",
    "kms:GenerateDataKey"
  ],
  "Resource": "*",
  "Condition": {
    "ArnEquals": {
      "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-events"
    }
  }
}
```

Integrate the statement into the existing SQS KMS key policy.

Also verify the SQS queue resource policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSNSToSendMessages",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-processing",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-events"
        }
      }
    }
  ]
}
```

The queue policy and KMS key policy solve different authorization problems.

A valid SQS resource policy does not compensate for a missing KMS permission.

Likewise, a valid KMS key policy does not grant SNS permission to call `sqs:SendMessage`.

### Troubleshooting checklist

- Confirm the queue encryption key.
- Confirm the SNS topic ARN.
- Inspect the queue resource policy.
- Inspect the KMS key policy.
- Verify the SNS service principal.
- Verify the source ARN condition.
- Check cross-account key ownership.
- Check whether the key is enabled.
- Inspect SNS delivery failure logs.

## SNS-to-Lambda Encryption Considerations

SNS topic encryption and Lambda environment-variable encryption are separate configurations.

SNS encrypts messages stored by the topic.

Lambda may independently use a customer-managed KMS key to encrypt environment variables.

These configurations should not be confused.

| Encryption boundary | Key responsibility |
|---|---|
| SNS topic | Protects SNS message data at rest |
| Lambda environment variables | Protects Lambda environment configuration |
| SQS destination | Protects messages stored in SQS |
| Application database | Protects persistent application data |
| Secrets Manager | Protects stored application secrets |

A Lambda function receiving a message from an encrypted SNS topic does not normally need permission to decrypt SNS's internal message storage.

SNS performs the relevant encryption and decryption operations as part of its service workflow.

However, the Lambda execution role may need separate KMS permissions if the function accesses encrypted resources such as:

- S3 objects encrypted with a customer-managed key.
- DynamoDB tables using customer-managed encryption.
- Secrets encrypted with a customer-managed key.
- Application-managed encrypted data.

Investigate the actual failing KMS operation rather than granting the Lambda role broad KMS access.

## KMS Encryption Context

KMS encryption context provides additional authenticated metadata associated with supported cryptographic operations.

It is a collection of non-secret key-value pairs that can be used in authorization conditions and audit records.

For example, a key policy may restrict access based on an encryption context condition when the integrated service supplies the expected context.

Important considerations:

- Encryption context values are not secret.
- The context must match exactly when used in policy conditions.
- Incorrect conditions can cause authorization failures.
- Service-generated encryption context values should not be guessed.
- Inspect CloudTrail and service documentation before adding context restrictions.

Do not introduce encryption context conditions into an SNS key policy without confirming the context used by the relevant SNS integration.

## Diagnose KMS Errors Using CloudTrail

CloudTrail records KMS API activity and is one of the most useful tools for investigating encryption authorization failures.

Look for operations such as:

- `GenerateDataKey`
- `Decrypt`
- `DescribeKey`
- `CreateGrant`

### Search CloudTrail events

Use the AWS CLI:

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventSource,AttributeValue=kms.amazonaws.com \
    --max-results 50 \
    --region ap-south-1
```

Inspect events for:

- `AccessDenied`
- `AccessDeniedException`
- `DisabledException`
- `KMSInvalidStateException`
- `NotFoundException`
- Incorrect key identifiers.
- Unexpected principals.
- Unexpected source resources.

For a more focused investigation, use CloudTrail Lake or CloudTrail event history to filter by:

- Event name.
- Event source.
- Error code.
- Principal ARN.
- KMS key ARN.
- Event time.

### Example investigation workflow

```text
SNS Publish failure
        |
        v
Identify failing KMS operation
        |
        v
Inspect CloudTrail event
        |
        v
Identify principal and key ARN
        |
        v
Check key state
        |
        v
Inspect key policy and IAM policy
        |
        v
Check SCP, boundary, and explicit deny
        |
        v
Retry controlled publication
```

CloudTrail records should be correlated with SNS delivery status logs and application logs.

A successful KMS operation does not prove that the entire SNS publication or delivery operation succeeded.

## Common KMS Error Messages

| Error | Likely cause | Recommended investigation |
|---|---|---|
| `AccessDeniedException` | Missing IAM or key-policy permission | Inspect principal, IAM policy, and key policy |
| `KMSAccessDeniedException` | KMS authorization failure | Inspect the KMS event in CloudTrail |
| `DisabledException` | Key is disabled | Verify key state and operational intent |
| `KMSInvalidStateException` | Key is not in a usable state | Inspect lifecycle state |
| `NotFoundException` | Incorrect key identifier or region | Verify key ARN and region |
| `InvalidArnException` | Malformed ARN | Correct the key ARN |
| `InvalidCiphertextException` | Ciphertext or encryption context mismatch | Verify the original ciphertext and context |
| `ThrottlingException` | KMS request rate exceeded service limits | Review request volume and retry behavior |
| `AccessDenied` during SQS delivery | Queue or KMS authorization problem | Inspect both SQS and KMS policies |

Error names can vary by API and service integration. Always inspect the complete exception and corresponding CloudTrail event.

## Python Boto3: Diagnose SNS Encryption Configuration

A backend service can inspect topic encryption and the configured KMS key.

```python
import logging

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

REGION = "ap-south-1"

sns = boto3.client("sns", region_name=REGION)
kms = boto3.client("kms", region_name=REGION)

TOPIC_ARN = (
    "arn:aws:sns:ap-south-1:123456789012:orders-events"
)


def inspect_topic_encryption() -> dict:
    try:
        topic = sns.get_topic_attributes(
            TopicArn=TOPIC_ARN,
        )

        key_id = topic["Attributes"].get("KmsMasterKeyId")

        if not key_id:
            return {
                "encrypted": False,
                "topic_arn": TOPIC_ARN,
            }

        key = kms.describe_key(KeyId=key_id)

        metadata = key["KeyMetadata"]

        return {
            "encrypted": True,
            "topic_arn": TOPIC_ARN,
            "kms_key_id": key_id,
            "key_state": metadata["KeyState"],
            "key_manager": metadata["KeyManager"],
            "key_arn": metadata["Arn"],
        }

    except (ClientError, BotoCoreError):
        logger.exception(
            "Unable to inspect SNS encryption configuration",
        )
        raise
```

This diagnostic checks the topic configuration and KMS key metadata.

It does not prove that the publishing identity has all required KMS permissions. A controlled publish operation and CloudTrail inspection are still necessary.

## Terraform: SNS Topic with Customer-Managed KMS Key

Terraform should manage the KMS key, key policy, SNS topic, and required permissions as a coherent configuration.

Example:

```hcl
data "aws_caller_identity" "current" {}

data "aws_region" "current" {}

resource "aws_kms_key" "sns" {
  description             = "KMS key for SNS orders topic"
  enable_key_rotation     = true
  deletion_window_in_days = 30

  policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Sid = "EnableAccountIAMPermissions"

        Effect = "Allow"

        Principal = {
          AWS = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:root"
        }

        Action = "kms:*"
        Resource = "*"
      },
      {
        Sid = "AllowSNSUse"

        Effect = "Allow"

        Principal = {
          Service = "sns.amazonaws.com"
        }

        Action = [
          "kms:GenerateDataKey",
          "kms:Decrypt"
        ]

        Resource = "*"

        Condition = {
          ArnEquals = {
            "aws:SourceArn" = "arn:aws:sns:${data.aws_region.current.name}:${data.aws_caller_identity.current.account_id}:orders-events"
          }
        }
      }
    ]
  })
}

resource "aws_sns_topic" "orders" {
  name              = "orders-events"
  kms_master_key_id = aws_kms_key.sns.arn
}
```

This is a starting configuration. Production key policies should explicitly model key administrators and approved publisher roles rather than relying on a broad account-level administration pattern without review.

### Grant the publisher role access

Example IAM policy:

```hcl
resource "aws_iam_policy" "sns_publisher" {
  name = "orders-sns-publisher"

  policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Effect = "Allow"

        Action = [
          "sns:Publish"
        ]

        Resource = aws_sns_topic.orders.arn
      },
      {
        Effect = "Allow"

        Action = [
          "kms:GenerateDataKey",
          "kms:Decrypt"
        ]

        Resource = aws_kms_key.sns.arn
      }
    ]
  })
}
```

Attach this policy to the actual runtime role used by the publisher.

Do not assume that creating the key and topic automatically grants the application's execution role the required permissions.

### Terraform deployment considerations

- Preserve key administration permissions.
- Restrict service access to the intended topic.
- Grant only the required KMS actions.
- Use the correct region and account.
- Avoid embedding sensitive values in key policies.
- Review policy changes before applying.
- Protect KMS resources from accidental deletion.
- Test publishing after deployment.

## Monitoring and Operational Best Practices

Encryption failures should be monitored independently from ordinary SNS publishing and delivery failures.

### CloudTrail monitoring

Monitor KMS events for:

- Authorization failures.
- Disabled key usage.
- Key policy modifications.
- Key deletion scheduling.
- Key enable and disable operations.
- Unexpected principal activity.
- Unusual KMS API request volume.

### SNS monitoring

Monitor:

| Metric | Purpose |
|---|---|
| `NumberOfMessagesPublished` | Confirms topic publication activity |
| `NumberOfNotificationsDelivered` | Measures successful subscriber delivery |
| `NumberOfNotificationsFailed` | Identifies delivery failures |

Metric availability and dimensions depend on the topic and subscription configuration.

### KMS monitoring

Useful operational signals include:

- KMS API errors.
- KMS request throttling.
- Key state changes.
- Key policy modifications.
- Key rotation status.
- Key deletion scheduling.

Use CloudTrail event monitoring for key administration and authorization changes.

### Recommended alarms

Create alarms or security detections for:

- Unexpected KMS access-denied events.
- KMS key disable operations.
- KMS key deletion scheduling.
- SNS delivery failure increases.
- Failed publication attempts.
- Changes to production key policies.
- Unexpected cross-account key access.

Avoid alerting on every expected KMS operation. Focus on authorization failures, configuration changes, and abnormal activity.

## Reliability and Disaster Recovery

KMS key availability is part of the message-processing dependency chain.

If a required key becomes unavailable, SNS operations that depend on it can fail.

Production systems should therefore treat KMS lifecycle management as an application reliability concern.

Recommended practices:

- Restrict key administration to approved roles.
- Enable automatic rotation for eligible customer-managed keys.
- Monitor key state changes.
- Prevent accidental key deletion.
- Review key policy changes through controlled deployment pipelines.
- Maintain documented key recovery procedures.
- Test key replacement in a non-production environment.
- Validate cross-account access before production rollout.

### Key deletion protection

Use Terraform lifecycle protection where appropriate:

```hcl
resource "aws_kms_key" "sns" {
  description             = "KMS key for SNS production topic"
  enable_key_rotation     = true
  deletion_window_in_days = 30

  lifecycle {
    prevent_destroy = true
  }
}
```

This protects against accidental Terraform destruction.

It does not prevent an authorized administrator from scheduling key deletion directly through AWS APIs or the console.

Combine infrastructure protection with IAM controls, CloudTrail monitoring, and operational approval processes.

### Disaster recovery considerations

For regional recovery:

- Plan how encrypted message-processing infrastructure will be recreated.
- Provision equivalent KMS keys in the recovery region.
- Deploy matching SNS topics and subscriptions.
- Recreate required key policies and IAM permissions.
- Validate cross-account authorization.
- Test publishing and delivery in the recovery environment.

KMS keys are regional resources unless using a supported multi-Region key configuration.

Do not assume that copying an SNS topic configuration automatically creates the required encryption key and authorization setup in another region.

## Production Troubleshooting Runbook

Use the following sequence when encrypted SNS operations fail.

| Step | Check | Expected result | If unsuccessful |
|---|---|---|---|
| 1 | SNS topic encryption | Correct `KmsMasterKeyId` | Correct topic encryption configuration |
| 2 | KMS key ARN | Correct account and region | Correct key reference |
| 3 | KMS key state | Enabled | Investigate and restore key availability |
| 4 | KMS key policy | Required principals authorized | Correct key policy |
| 5 | Publisher IAM policy | Required KMS actions granted | Update workload role |
| 6 | SNS service access | SNS can use the key | Correct service authorization |
| 7 | Cross-account access | Both accounts authorize the operation | Fix key and identity policies |
| 8 | SQS encryption | Queue key allows SNS delivery | Correct queue key policy |
| 9 | CloudTrail | No unexpected KMS authorization failures | Investigate principal and failed operation |
| 10 | Controlled publish | SNS accepts the test event | Inspect SNS and KMS errors |
| 11 | Subscriber delivery | Notification reaches the destination | Inspect subscription and delivery logs |
| 12 | Recovery monitoring | Errors return to normal | Validate alarms and operational recovery |

### Controlled publication test

After verifying the key and policy configuration, publish a test message:

```bash
aws sns publish \
    --topic-arn arn:aws:sns:ap-south-1:123456789012:orders-events \
    --message '{"event_id":"evt-kms-test-001","event_type":"order.created"}' \
    --region ap-south-1
```

Then verify:

1. SNS accepted the message.
2. No KMS authorization error occurred.
3. The expected subscriber received the notification.
4. The destination consumer processed the message.
5. CloudTrail contains no unexpected KMS failures.

A successful test should be performed using the same IAM role and execution environment as the production publisher.

Testing with an administrator's credentials can hide missing permissions in the actual application role.

## Common Mistakes and Production Pitfalls

| Mistake | Why it causes problems | Better approach |
|---|---|---|
| Granting `sns:Publish` without KMS permissions | SNS publication may fail during encryption operations | Validate both SNS and KMS authorization |
| Updating IAM but not the key policy | KMS may still reject the principal | Inspect both policy layers |
| Confusing SNS and SQS encryption | Each service has a separate encryption boundary | Configure and test each key independently |
| Using a key from another region | Regional key and topic requirements are violated | Use the correct regional key |
| Disabling a production key without dependency analysis | SNS operations may fail | Review dependencies before key-state changes |
| Scheduling key deletion without checking consumers | Encrypted data may become unrecoverable | Use approval and deletion protection |
| Granting `kms:*` to application roles | Excessive permissions increase security risk | Apply least privilege |
| Allowing unrestricted service principals | Unintended resources may use the key | Apply supported source restrictions |
| Replacing an entire key policy | Existing administrators or workloads may lose access | Merge policy statements carefully |
| Assuming key rotation replaces the key ARN | Automatic rotation and key replacement are different operations | Treat key replacement as a separate migration |
| Ignoring CloudTrail | Root causes remain difficult to identify | Correlate KMS events with SNS failures |
| Testing with administrator credentials | Production role permissions remain untested | Test with the actual workload identity |
| Assuming SNS decrypts through the subscriber role | SNS manages its own message encryption workflow | Diagnose the actual principal and KMS operation |
| Ignoring customer-managed SQS encryption | SNS delivery can fail despite a correct queue policy | Validate both queue and KMS policies |

## Key Takeaways

- SNS server-side encryption uses KMS-backed envelope encryption, and publishers may need KMS permissions in addition to `sns:Publish`.
- Customer-managed keys require correct key policies, IAM authorization, key state, and regional configuration.
- SNS topic encryption and downstream SQS or Lambda resource encryption are separate security boundaries with independent authorization requirements.
- Use CloudTrail to identify the failing KMS operation, principal, key ARN, and authorization error before modifying policies.
- Protect production keys against accidental deletion, monitor key lifecycle changes, and test encryption recovery procedures before deployment.