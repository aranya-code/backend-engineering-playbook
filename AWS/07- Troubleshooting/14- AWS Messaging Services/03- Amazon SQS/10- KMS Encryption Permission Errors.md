# 10- KMS Encryption Permission Errors

## Overview

Amazon Simple Queue Service (SQS) supports server-side encryption (SSE) to protect message data at rest. When encryption is enabled, SQS integrates with AWS Key Management Service (KMS) to protect message encryption keys.

KMS encryption permission errors occur when an SQS producer, consumer, or integrated AWS service cannot perform the required cryptographic operation using the configured KMS key.

These failures are particularly difficult to diagnose because the SQS IAM permissions may be correct while the underlying KMS authorization is incomplete.

Typical symptoms include:

- `AccessDeniedException` during `SendMessage`.
- `KMS.AccessDeniedException` during message publishing or consumption.
- `kms:GenerateDataKey` authorization failures.
- `kms:Decrypt` authorization failures.
- SNS-to-SQS delivery failures for encrypted queues.
- Lambda consumers failing to process messages from encrypted queues.
- DLQ redrive operations failing against encrypted queues.

A reliable troubleshooting process must validate SQS permissions, KMS IAM permissions, KMS key policies, grants, encryption configuration, and the identity making the request.

## SQS Server-Side Encryption Architecture

SQS server-side encryption protects message bodies while they are stored in the queue.

SQS supports two main encryption configurations:

| Encryption option | Key management | Operational characteristics |
|---|---|---|
| SSE-SQS | AWS-owned encryption keys managed by SQS | Simplified configuration without customer-managed KMS key policies |
| SSE-KMS | AWS KMS key, including customer-managed keys | Supports customer-controlled key policies, auditing, and key lifecycle management |

With SSE-KMS, SQS uses envelope encryption. A data key is used to encrypt message data, while KMS protects the data key.

### Envelope Encryption Flow

```mermaid
sequenceDiagram
    participant P as Producer
    participant S as SQS
    participant K as AWS KMS
    participant C as Consumer

    P->>S: SendMessage
    S->>K: GenerateDataKey
    K-->>S: Plaintext and encrypted data key
    S->>S: Encrypt message body
    S-->>P: MessageId
    Note over S: Encrypted message stored
    C->>S: ReceiveMessage
    S->>K: Decrypt encrypted data key
    K-->>S: Plaintext data key
    S->>S: Decrypt message body
    S-->>C: Message body
```

The diagram represents the logical encryption lifecycle. SQS manages the encryption and decryption operations; applications do not directly encrypt and decrypt SQS message bodies when using SQS server-side encryption.

### Why Data Key Reuse Matters

SQS uses data key reuse to reduce the frequency of KMS calls.

The queue attribute `KmsDataKeyReusePeriodSeconds` controls how long SQS can reuse a data key before requesting a new one.

This affects:
- KMS API request volume.
- Encryption-related latency.
- KMS request costs.
- Dependency on KMS availability.
- The frequency at which relevant KMS permissions are exercised.

A shorter reuse period increases KMS interactions. A longer period reduces KMS calls but changes the data-key reuse window.

The reuse period does not disable encryption or eliminate the need for KMS permissions.

## Understanding KMS Permissions for SQS

### Required KMS Operations

The permissions required depend on the workload and encryption configuration.

| KMS action | Typical purpose |
|---|---|
| `kms:GenerateDataKey` | Generate a data key for encryption |
| `kms:Decrypt` | Decrypt an encrypted data key |
| `kms:DescribeKey` | Inspect key metadata where required by the workflow |
| `kms:CreateGrant` | Create a KMS grant when explicitly required by an integration or provisioning workflow |

For SQS SSE-KMS, producers and consumers commonly require `kms:GenerateDataKey` and `kms:Decrypt` permissions on the customer-managed key, subject to the documented SQS integration behavior and applicable key policy.

Do not automatically grant every KMS action to every application role. Determine which principal performs the operation and which permissions are required for that integration.

### Producer Permissions

A producer sending messages to an SSE-KMS queue may require:

- `sqs:SendMessage`
- `kms:GenerateDataKey`
- `kms:Decrypt`

Example IAM identity policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublishingToEncryptedQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    },
    {
      "Sid": "AllowKMSOperationsForSQS",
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

### Consumer Permissions

A consumer retrieving messages from an SSE-KMS queue may require:

- `sqs:ReceiveMessage`
- `sqs:DeleteMessage`
- `kms:Decrypt`

Example IAM identity policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowConsumingFromEncryptedQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    },
    {
      "Sid": "AllowKMSDecryption",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

The precise permissions depend on the integration and how the principal interacts with the queue. Validate the actual request path rather than assuming every consumer has the same requirements.

## KMS Key Policy Configuration

### Why the Key Policy Matters

KMS key policies define who can use a KMS key and which cryptographic operations are permitted.

An IAM identity policy allowing `kms:Decrypt` does not automatically guarantee access to a customer-managed KMS key. The key policy must also authorize the principal or enable IAM policies in the account to delegate access.

This is one of the most common causes of SQS encryption failures.

### Example Key Policy

The following example allows a dedicated application role to use a customer-managed key for SQS encryption operations.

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
      "Sid": "AllowOrderWorkerKMSUsage",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/order-worker-role"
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

The account-root statement enables IAM policies in the account to delegate KMS permissions, subject to other applicable restrictions. It does not mean that every identity automatically receives unrestricted access.

For stricter environments, use a dedicated principal statement and carefully controlled IAM policies.

### Important Key Policy Considerations

- The key policy must authorize the intended principal.
- IAM policies must grant the required actions when access is delegated through IAM.
- Explicit denies in applicable policies still apply.
- The key must be enabled and available.
- The key must be in the appropriate Region.
- Cross-account access requires authorization in both accounts.
- Key deletion or disabling can interrupt queue operations.

Do not replace an existing production key policy with a minimal example without preserving key administration, recovery, and service access statements.

## Common KMS Encryption Errors

### AccessDeniedException: kms:GenerateDataKey

**Typical error:**

```text
AccessDeniedException:
User is not authorized to perform kms:GenerateDataKey
```

This commonly occurs when a producer attempts to send a message to an SSE-KMS queue but lacks the required KMS authorization.

**Possible causes:**

- Missing `kms:GenerateDataKey` in the IAM policy.
- Key policy does not authorize the producer.
- Incorrect KMS key ARN.
- Explicit deny in an applicable policy.
- Incorrect assumed role.
- Cross-account key authorization is incomplete.
- KMS key is disabled or unavailable.

**Troubleshooting:**

1. Identify the principal using `sts get-caller-identity`.
2. Inspect the queue's `KmsMasterKeyId`.
3. Verify the producer's IAM policy.
4. Inspect the KMS key policy.
5. Check permissions boundaries and SCPs.
6. Confirm the key is enabled and in the correct Region.
7. Retry the exact publishing operation after correcting the authorization.

### AccessDeniedException: kms:Decrypt

**Typical error:**

```text
AccessDeniedException:
User is not authorized to perform kms:Decrypt
```

This may occur when SQS needs to decrypt an encrypted data key as part of message processing.

Possible causes include:

- Missing `kms:Decrypt`.
- Key policy does not authorize the principal.
- KMS key was disabled.
- Key was scheduled for deletion.
- Incorrect key ARN or Region.
- Cross-account key policy is incomplete.
- A service integration lacks the required KMS authorization.

Inspect both the SQS queue configuration and KMS key policy before modifying permissions.

### KMS Key Disabled

An IAM policy can be correct while operations fail because the KMS key is disabled.

Inspect the key:

```bash
aws kms describe-key \
  --key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
  --region ap-south-1
```

Check the key state.

Common states include:

| Key state | Operational meaning |
|---|---|
| `Enabled` | Key is available for permitted cryptographic operations |
| `Disabled` | Cryptographic operations are unavailable |
| `PendingDeletion` | Key is scheduled for deletion |
| `PendingImport` | Imported key material is not yet available |
| `Unavailable` | Key material or key availability is unavailable |

A disabled or unavailable key can make messages inaccessible until the key becomes usable again.

### KMS Key Scheduled for Deletion

A customer-managed key scheduled for deletion enters a pending-deletion state.

During this period, cryptographic operations are unavailable.

Inspect the key state:

```bash
aws kms describe-key \
  --key-id alias/orders-queue-key \
  --region ap-south-1 \
  --query "KeyMetadata.{KeyId:KeyId,KeyState:KeyState,DeletionDate:DeletionDate}"
```

If the key is pending deletion and the deletion has not completed, an authorized administrator may cancel deletion:

```bash
aws kms cancel-key-deletion \
  --key-id alias/orders-queue-key \
  --region ap-south-1
```

After cancellation, the key must be re-enabled if necessary.

Treat key deletion as a critical data-access risk. Messages encrypted with a permanently deleted customer-managed key may become unrecoverable.

## Inspecting SQS Encryption Configuration

Before changing IAM permissions, verify which key the queue actually uses.

### Retrieve Queue Attributes

```bash
aws sqs get-queue-attributes \
  --queue-url https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue \
  --attribute-names \
    KmsMasterKeyId \
    KmsDataKeyReusePeriodSeconds \
    SqsManagedSseEnabled \
  --region ap-south-1
```

Important attributes:

| Attribute | Description |
|---|---|
| `KmsMasterKeyId` | KMS key configured for SSE-KMS |
| `KmsDataKeyReusePeriodSeconds` | Data key reuse period |
| `SqsManagedSseEnabled` | Indicates whether SQS-managed server-side encryption is enabled |

A queue using SSE-SQS does not require the application to manage a customer-managed KMS key policy for SQS encryption.

Do not infer the encryption mode from application configuration alone. Inspect the actual queue attributes.

### Retrieve KMS Key Metadata

```bash
aws kms describe-key \
  --key-id alias/orders-queue-key \
  --region ap-south-1
```

Inspect:
- Key ARN.
- Key state.
- Key manager.
- Key usage.
- Key specification.
- Enabled status.
- Region and account.

### Retrieve KMS Key Policy

```bash
aws kms get-key-policy \
  --key-id alias/orders-queue-key \
  --policy-name default \
  --region ap-south-1
```

Review the policy for:
- The application role.
- Service principals where applicable.
- Account-level IAM delegation.
- Explicit denies.
- Cross-account access.
- Administrative and recovery permissions.

## Troubleshooting SNS-to-SQS Encryption Failures

SNS can publish to an encrypted SQS queue when the queue policy and KMS configuration authorize the delivery path.

There are two independent authorization concerns:

1. The SQS queue policy must allow SNS to call `sqs:SendMessage`.
2. The KMS configuration must authorize the relevant encryption operations for the service integration.

### Queue Policy

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSNSDelivery",
      "Effect": "Allow",
      "Principal": {
        "Service": "sns.amazonaws.com"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue",
      "Condition": {
        "ArnEquals": {
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
        }
      }
    }
  ]
}
```

### KMS Key Policy

The KMS key policy must support the SNS-to-SQS integration. A service-principal statement can be used where required by the integration's authorization model.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSNSForOrdersTopic",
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
          "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:orders-topic"
        }
      }
    }
  ]
}
```

Validate the service integration's documented key-policy requirements and supported condition keys before deploying this example. The SNS service principal and source ARN conditions must match the actual delivery path.

### SNS Delivery Diagnostics

Inspect SNS metrics:

- `NumberOfNotificationsDelivered`
- `NumberOfNotificationsFailed`
- `NumberOfNotificationsRedrivenToDlq`
- `NumberOfNotificationsFailedToRedriveToDlq`

Also inspect:
- SNS subscription configuration.
- SQS queue policy.
- KMS key policy.
- SNS topic and SQS queue Region.
- Delivery status logging where configured.

A successful SNS publish does not guarantee successful delivery to the encrypted SQS queue.

## Troubleshooting Lambda Consumers

Lambda event source mappings poll SQS queues and deliver messages to the function.

For encrypted queues, verify both SQS consumption permissions and the relevant KMS authorization.

Typical execution-role permissions include:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumeOrdersQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    },
    {
      "Sid": "DecryptQueueMessages",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

Verify the KMS key policy as well as the Lambda execution role.

Also inspect:
- Event source mapping state.
- Lambda invocation errors.
- Lambda throttling.
- Queue backlog.
- Age of oldest message.
- DLQ movement.
- KMS key state.

For Lambda event source mappings, distinguish the Lambda execution role from the permissions required by the service to configure the mapping.

## Cross-Account KMS Access

Cross-account encrypted SQS access requires coordinated authorization across accounts.

Example architecture:

```mermaid
flowchart LR
    A["Account A<br/>Producer Role"] --> B["Account B<br/>SQS Queue"]
    B --> C["Account B<br/>Customer-Managed KMS Key"]
    D["Account B<br/>KMS Key Policy"] --> C
    E["Account A<br/>IAM Policy"] --> A
```

Assume:
- Account A owns the producer.
- Account B owns the SQS queue.
- Account B owns the customer-managed KMS key.

The producer requires:
- An identity policy allowing the required SQS operation.
- An identity policy allowing required KMS operations.
- Authorization from the queue policy.
- Authorization from the KMS key policy.

### Cross-Account IAM Policy

Attach an appropriate policy to the producer role in Account A:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowQueuePublishing",
      "Effect": "Allow",
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:222222222222:orders-queue"
    },
    {
      "Sid": "AllowQueueKMSOperations",
      "Effect": "Allow",
      "Action": [
        "kms:GenerateDataKey",
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:222222222222:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

### Cross-Account Key Policy

The key policy in Account B must authorize the external role or otherwise enable the intended cross-account access model.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAccountAProducer",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111111111111:role/order-producer-role"
      },
      "Action": [
        "kms:GenerateDataKey",
        "kms:Decrypt"
      ],
      "Resource": "*"
    }
  ]
}
```

Cross-account KMS access requires both the external principal's IAM policy and the key policy in the key-owning account to authorize the operation.

For cross-account integrations, validate service-specific restrictions and ensure the queue and key configuration supports the intended architecture.

## Diagnosing KMS Permissions with AWS CLI

### Identify the Active Principal

```bash
aws sts get-caller-identity
```

Example response:

```json
{
  "UserId": "AROAXXXXXXXXXXXXX:order-worker",
  "Account": "123456789012",
  "Arn": "arn:aws:sts::123456789012:assumed-role/order-worker-role/order-worker"
}
```

Confirm that the application is using the expected role.

### Inspect the IAM Role

```bash
aws iam list-attached-role-policies \
  --role-name order-worker-role
```

Inspect inline policies:

```bash
aws iam list-role-policies \
  --role-name order-worker-role
```

### Simulate KMS Permissions

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/order-worker-role \
  --action-names kms:GenerateDataKey kms:Decrypt \
  --resource-arns arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555
```

Inspect:
- `EvalDecision`
- `MatchedStatements`
- `MissingContextValues`
- `PermissionsBoundaryDecisionDetail`
- `OrganizationsDecisionDetail`

The IAM policy simulator does not fully replace evaluation of KMS key policies, grants, cross-account authorization, or all runtime request context.

### Inspect KMS Grants

KMS grants can authorize principals to perform cryptographic operations.

List grants:

```bash
aws kms list-grants \
  --key-id alias/orders-queue-key \
  --region ap-south-1
```

Inspect:
- Grantee principal.
- Operations.
- Constraints.
- Grant retirement information.

Do not create or remove grants blindly. Determine which integration or provisioning workflow owns them.

### Inspect CloudTrail KMS Events

CloudTrail can help identify failed KMS API calls.

Relevant event names include:

- `GenerateDataKey`
- `Decrypt`
- `CreateGrant`
- `DescribeKey`
- `DisableKey`
- `ScheduleKeyDeletion`

Example:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=GenerateDataKey \
  --max-results 20 \
  --region ap-south-1
```

Inspect:
- Event time.
- Principal identity.
- KMS key identifier.
- Error code.
- Error message.
- Request parameters.
- Source service information where recorded.

KMS API events are valuable for correlating authorization failures with SQS application errors.

## Python Application Diagnostics

Boto3 applications should capture AWS error codes and request metadata without exposing sensitive message data.

```python
import logging

import boto3
from botocore.exceptions import ClientError

logger = logging.getLogger(__name__)


def send_encrypted_message(queue_url: str, message_body: str) -> str:
    sqs = boto3.client("sqs", region_name="ap-south-1")

    try:
        response = sqs.send_message(
            QueueUrl=queue_url,
            MessageBody=message_body,
        )

        return response["MessageId"]

    except ClientError as exc:
        error = exc.response.get("Error", {})
        metadata = exc.response.get("ResponseMetadata", {})

        logger.exception(
            "Encrypted SQS publishing failed",
            extra={
                "error_code": error.get("Code"),
                "error_message": error.get("Message"),
                "http_status": metadata.get("HTTPStatusCode"),
                "request_id": metadata.get("RequestId"),
                "queue_url": queue_url,
            },
        )
        raise
```

The application should not attempt to perform KMS encryption manually when using SQS server-side encryption.

For Django, FastAPI, Celery, and standalone workers, centralize AWS client configuration and exception handling in an infrastructure integration layer.

### Retry Strategy

KMS authorization failures should not be retried indefinitely.

| Failure category | Recommended handling |
|---|---|
| `AccessDeniedException` | Fail fast and investigate authorization |
| Disabled KMS key | Escalate key availability issue |
| Invalid key identifier | Correct configuration |
| Throttling | Use bounded exponential backoff with jitter |
| Temporary service failure | Retry according to SDK and application policy |
| Network timeout | Retry carefully, accounting for uncertain request outcomes |

An SQS send request that times out may have succeeded even if the application did not receive the response. Design publishing workflows to tolerate duplicate events.

## Terraform Configuration for Encrypted SQS

Use Terraform to manage queue encryption, IAM policies, and KMS key configuration consistently.

### Customer-Managed KMS Key

```hcl
resource "aws_kms_key" "sqs" {
  description             = "KMS key for encrypted orders queue"
  enable_key_rotation     = true
  deletion_window_in_days = 30

  tags = {
    Environment = "production"
    Service     = "orders"
  }
}

resource "aws_kms_alias" "sqs" {
  name          = "alias/orders-queue-key"
  target_key_id = aws_kms_key.sqs.key_id
}
```

### Encrypted SQS Queue

```hcl
resource "aws_sqs_queue" "orders" {
  name = "orders-queue"

  kms_master_key_id                 = aws_kms_key.sqs.arn
  kms_data_key_reuse_period_seconds = 300

  visibility_timeout_seconds = 60
  message_retention_seconds  = 345600

  tags = {
    Environment = "production"
    Service     = "orders"
  }
}
```

The reuse period shown is an example. Select a value based on the workload's security requirements, KMS request volume, latency, and cost.

### IAM Policy for the Producer

```hcl
data "aws_iam_policy_document" "producer" {
  statement {
    sid    = "SendOrders"
    effect = "Allow"

    actions = [
      "sqs:SendMessage"
    ]

    resources = [
      aws_sqs_queue.orders.arn
    ]
  }

  statement {
    sid    = "UseOrdersKMSKey"
    effect = "Allow"

    actions = [
      "kms:GenerateDataKey",
      "kms:Decrypt"
    ]

    resources = [
      aws_kms_key.sqs.arn
    ]
  }
}

resource "aws_iam_policy" "producer" {
  name   = "orders-producer-policy"
  policy = data.aws_iam_policy_document.producer.json
}
```

The KMS key policy must also support the intended access model. Attaching this IAM policy alone does not guarantee access.

### Deployment Validation

Before deploying:
- Verify the KMS key policy.
- Confirm the application role ARN.
- Check the queue's encryption attributes.
- Validate the key Region and account.
- Review deletion and recovery settings.
- Confirm that existing queue policies are preserved.
- Test producer and consumer access independently.

## Monitoring and Production Operations

KMS encryption failures can interrupt message publishing and consumption even when SQS itself is healthy.

Monitor both services and application-level behavior.

### SQS Monitoring

Useful metrics include:

- `NumberOfMessagesSent`
- `NumberOfMessagesReceived`
- `NumberOfMessagesDeleted`
- `ApproximateNumberOfMessagesVisible`
- `ApproximateNumberOfMessagesNotVisible`
- `ApproximateAgeOfOldestMessage`

A sudden increase in visible messages or message age may indicate that consumers cannot decrypt messages or complete processing.

### KMS Monitoring

Monitor:
- KMS API request volume.
- KMS throttling.
- KMS API errors.
- Key state changes.
- Key policy changes.
- Key deletion scheduling.
- Unexpected changes to grants.

CloudTrail provides an important audit source for KMS administrative and cryptographic API activity.

### Operational Alerting

Create alerts for:
- Sustained producer publishing failures.
- Consumer decryption failures.
- KMS throttling.
- Queue backlog growth.
- DLQ message accumulation.
- KMS key disabled or scheduled for deletion.
- Unexpected key policy modifications.

Correlate SQS and KMS events using timestamps, request identifiers where available, and application correlation IDs.

### Availability and Disaster Recovery

A customer-managed KMS key is a critical dependency for encrypted queue access.

Production safeguards should include:
- Enable key rotation where appropriate.
- Restrict key administration permissions.
- Protect key policies from accidental modification.
- Prevent unauthorized key deletion.
- Maintain a recovery process for disabled keys.
- Include key dependencies in disaster recovery planning.
- Ensure destination queues and their encryption keys are available during regional recovery.

A queue backup or message archive does not guarantee recoverability if the encryption key required to decrypt the data is permanently unavailable.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Correct approach |
|---|---|---|
| Granting only SQS permissions | KMS operations may still fail | Validate SQS and KMS authorization separately |
| Adding KMS IAM permissions but ignoring the key policy | Principal may remain unauthorized | Inspect both IAM and key policies |
| Assuming `kms:Decrypt` is the only required permission | Producers may fail during data key generation | Verify producer and consumer requirements |
| Using an incorrect KMS key ARN | Authorization targets the wrong resource | Inspect `KmsMasterKeyId` |
| Disabling a production key | Encrypted queue operations fail | Protect key state changes |
| Scheduling key deletion without dependency analysis | Existing messages may become unrecoverable | Validate queue dependencies before deletion |
| Giving every workload `kms:*` | Excessive cryptographic access | Grant only required operations |
| Ignoring cross-account key policies | External workloads cannot use the key | Configure authorization in both accounts |
| Treating SNS delivery failures as ordinary SQS failures | Incorrect troubleshooting path | Inspect SNS delivery, queue policy, and KMS authorization |
| Retrying authorization failures indefinitely | Increased noise and unnecessary requests | Correct the authorization failure |
| Assuming data key reuse eliminates KMS permissions | Future KMS calls can still fail | Maintain required permissions throughout the queue lifecycle |

## Key Takeaways

- SSE-KMS uses KMS-protected data keys; SQS manages message encryption and decryption, while applications authorize the relevant service operations.
- SQS permissions and KMS permissions are separate authorization requirements; both must be configured correctly.
- Customer-managed KMS key policies, IAM policies, grants, and cross-account authorization must be evaluated together.
- Protect KMS key availability and lifecycle because disabling or deleting a key can make encrypted queue data inaccessible.
- Monitor KMS failures alongside SQS delivery, processing, backlog, and DLQ metrics to identify encryption-related incidents quickly.