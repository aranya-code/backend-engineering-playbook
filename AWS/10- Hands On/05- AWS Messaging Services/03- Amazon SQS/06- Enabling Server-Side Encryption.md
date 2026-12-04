# 06- Enabling Server-Side Encryption

## Overview

Amazon Simple Queue Service (SQS) supports server-side encryption (SSE) to protect message data at rest. When SSE is enabled, SQS encrypts message bodies and message attributes before storing them and decrypts them when authorized consumers retrieve them.

Encryption at rest is an important security control for backend systems that exchange sensitive business events, including:

- Customer and account information.
- Order and payment events.
- Internal service notifications.
- Healthcare and financial processing events.
- Personally identifiable information (PII).
- Application data subject to regulatory requirements.

SQS server-side encryption reduces the need for applications to implement their own message encryption and key-management lifecycle. Producers and consumers continue using standard SQS APIs; SQS manages encryption and decryption transparently.

SSE protects data at rest. It does not replace TLS, IAM authorization, queue policies, application-level data protection, or secure logging practices.

## SQS Server-Side Encryption Options

SQS supports two primary server-side encryption options:

- **SSE-SQS:** Encryption using keys managed by Amazon SQS.
- **SSE-KMS:** Encryption using AWS Key Management Service (KMS), including AWS-managed or customer-managed KMS keys.

| Feature | SSE-SQS | SSE-KMS |
|---|---|---|
| Key management | Managed by SQS | Managed through AWS KMS |
| Customer key policy | Not required | Required for customer-managed keys |
| Key rotation control | Managed by AWS | Depends on selected KMS key |
| CloudTrail KMS auditing | No customer KMS key operations to audit | KMS key usage can be audited |
| Cross-account key administration | Not applicable | Supported with appropriate KMS configuration |
| Operational complexity | Lower | Higher |
| Typical use case | Standard encryption-at-rest requirements | Explicit key control, audit, and compliance requirements |

### SSE-SQS

SSE-SQS uses an encryption key managed by SQS.

AWS manages the key lifecycle and encryption operations. Applications do not need to create KMS keys or configure key policies.

Advantages:

- Minimal configuration.
- No customer-managed KMS key administration.
- No application changes.
- Suitable for many standard encryption-at-rest requirements.

Limitations:

- No customer-managed key policy.
- No direct customer control over key rotation.
- Less flexibility for key-level access governance.

Use SSE-SQS when the requirement is to encrypt SQS data at rest without requiring customer-managed key administration.

### SSE-KMS

SSE-KMS uses AWS KMS to protect SQS message data.

You can select:

- An AWS-managed KMS key for SQS.
- A customer-managed KMS key.

A customer-managed key provides greater control over:

- Key policies.
- IAM permissions.
- Key rotation.
- Key lifecycle.
- Cross-account access.
- Audit and compliance requirements.

Use SSE-KMS when security requirements explicitly require customer-managed encryption keys or centralized key governance.

## How SQS Server-Side Encryption Works

SQS uses envelope encryption to protect message data.

Envelope encryption combines a data encryption key with a longer-lived key-encryption key.

The high-level process is:

1. SQS obtains or uses an appropriate data encryption key.
2. The message data is encrypted using the data key.
3. The data key is protected using the configured encryption key.
4. SQS stores the encrypted message data and protected key material.
5. When an authorized consumer retrieves the message, SQS decrypts the data transparently.

```mermaid
flowchart TD
    P[Producer] --> S[SQS SendMessage]
    S --> E[Encryption Processing]
    E --> K[KMS or SQS Managed Key]
    K --> DK[Data Encryption Key]
    DK --> ENC[Encrypt Message Data]
    ENC --> STORE[(Encrypted Message Storage)]

    STORE --> R[SQS ReceiveMessage]
    R --> DEC[Decryption Processing]
    DEC --> K2[KMS or SQS Managed Key]
    K2 --> DK2[Data Key Decryption]
    DK2 --> OUT[Plaintext Message]
    OUT --> C[Authorized Consumer]
```

The producer does not encrypt the message itself when using SQS server-side encryption. The consumer also does not need to decrypt it manually.

### Encryption Boundaries

SSE protects message data stored by SQS. It does not automatically encrypt every component involved in the messaging architecture.

| Component | SSE Protection |
|---|---|
| SQS message body | Encrypted at rest |
| SQS message attributes | Encrypted at rest |
| Message metadata | Some service-managed metadata is not encrypted |
| Producer-to-SQS network traffic | Protected separately using TLS |
| Consumer-to-SQS network traffic | Protected separately using TLS |
| Application logs | Not protected by SQS SSE |
| PostgreSQL records | Require separate database encryption controls |
| Application caches | Require separate encryption controls |

Do not assume that enabling SSE protects sensitive data copied into application logs, tracing systems, databases, or external services.

## Enable SSE-SQS Using AWS CLI

SSE-SQS is suitable when SQS-managed encryption meets the application's security requirements.

### Create an Encrypted Queue

```bash
aws sqs create-queue \
    --queue-name order-processing \
    --attributes '{
      "SqsManagedSseEnabled": "true"
    }' \
    --region ap-south-1
```

Capture the queue URL:

```bash
export QUEUE_URL=$(
    aws sqs get-queue-url \
        --queue-name order-processing \
        --region ap-south-1 \
        --query 'QueueUrl' \
        --output text
)
```

### Enable SSE-SQS on an Existing Queue

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
      "SqsManagedSseEnabled": "true"
    }' \
    --region ap-south-1
```

### Verify SSE-SQS

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names SqsManagedSseEnabled \
    --region ap-south-1
```

Expected response:

```json
{
  "Attributes": {
    "SqsManagedSseEnabled": "true"
  }
}
```

The queue is configured to use SQS-managed server-side encryption.

## Enable SSE-KMS Using AWS CLI

SSE-KMS is appropriate when the application requires AWS KMS integration.

### Inspect the SQS AWS-Managed KMS Key

SQS provides an AWS-managed KMS key for SSE-KMS.

Its alias is:

```text
alias/aws/sqs
```

This key is managed by AWS and does not provide the same key-policy customization as a customer-managed key.

### Create a Customer-Managed KMS Key

Create a KMS key:

```bash
aws kms create-key \
    --description "KMS key for SQS order processing" \
    --key-usage ENCRYPT_DECRYPT \
    --origin AWS_KMS \
    --region ap-south-1
```

Capture the key ARN:

```bash
export KMS_KEY_ARN=$(
    aws kms list-keys \
        --region ap-south-1 \
        --query 'Keys[0].KeyArn' \
        --output text
)
```

In a production deployment, capture the ARN from the specific `create-key` response rather than selecting the first key returned by `list-keys`.

Create an alias:

```bash
aws kms create-alias \
    --alias-name alias/order-processing-sqs \
    --target-key-id "$KMS_KEY_ARN" \
    --region ap-south-1
```

The alias provides a stable reference for operational use.

### Enable Automatic Key Rotation

For a customer-managed symmetric encryption key:

```bash
aws kms enable-key-rotation \
    --key-id "$KMS_KEY_ARN" \
    --region ap-south-1
```

Verify:

```bash
aws kms get-key-rotation-status \
    --key-id "$KMS_KEY_ARN" \
    --region ap-south-1
```

Automatic rotation changes the backing key material while preserving the KMS key identity. It does not require changing the SQS queue's configured key ARN.

### Create an SSE-KMS Queue

Use the customer-managed key ARN:

```bash
aws sqs create-queue \
    --queue-name order-processing-kms \
    --attributes "{
      \"KmsMasterKeyId\": \"$KMS_KEY_ARN\",
      \"KmsDataKeyReusePeriodSeconds\": \"300\"
    }" \
    --region ap-south-1
```

The `KmsDataKeyReusePeriodSeconds` attribute controls how long SQS can reuse a data key before requesting a new one.

The supported range is 60 to 86,400 seconds.

A shorter reuse period can increase KMS request volume. A longer period can reduce KMS usage but changes the frequency of key operations.

Choose the value according to security requirements, workload volume, and KMS cost considerations.

### Enable SSE-KMS on an Existing Queue

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes "{
      \"KmsMasterKeyId\": \"$KMS_KEY_ARN\",
      \"KmsDataKeyReusePeriodSeconds\": \"300\"
    }" \
    --region ap-south-1
```

### Verify SSE-KMS

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        KmsMasterKeyId \
        KmsDataKeyReusePeriodSeconds \
    --region ap-south-1
```

Expected response structure:

```json
{
  "Attributes": {
    "KmsMasterKeyId": "arn:aws:kms:ap-south-1:123456789012:key/example-key-id",
    "KmsDataKeyReusePeriodSeconds": "300"
  }
}
```

## Configure KMS Permissions

When using a customer-managed KMS key, encryption configuration alone is insufficient. The KMS key policy and IAM permissions must allow the required operations.

SQS uses KMS operations to generate and decrypt data keys.

Important permissions include:

| Permission | Purpose |
|---|---|
| `kms:GenerateDataKey` | Generate data keys used for encryption |
| `kms:Decrypt` | Decrypt protected data keys |
| `kms:DescribeKey` | Inspect key metadata |
| `kms:CreateGrant` | Create grants when required by an integration or authorization model |

The exact permissions depend on the key policy, IAM policies, and the SQS integration.

### Key Policy Considerations

A KMS key policy is the primary resource policy controlling access to the key.

A production key policy should:

- Preserve account-level key administration.
- Allow only intended principals to administer the key.
- Permit required SQS service operations.
- Avoid broad access to all principals.
- Use conditions where supported and appropriate.
- Be tested with the actual producer and consumer roles.

Do not replace an existing key policy without preserving required administrative and service-access statements.

### Example Key Policy Structure

The following illustrates a policy structure for a customer-managed key. It is a starting point, not a universal drop-in policy. Adapt the principals and conditions to the account, Region, queue, and authorization model.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableAccountKeyAdministration",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowSQSServiceKeyUsage",
      "Effect": "Allow",
      "Principal": {
        "Service": "sqs.ap-south-1.amazonaws.com"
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

The account root principal statement enables the account to delegate key access through IAM policies. It does not mean every IAM principal automatically receives unrestricted key usage.

The SQS service principal and any required conditions must follow the documented authorization model for the queue and Region. Avoid adding encryption-context restrictions unless they match the actual context used by the SQS integration.

### Apply a Key Policy

Save the policy as `sqs-key-policy.json`.

```bash
aws kms put-key-policy \
    --key-id "$KMS_KEY_ARN" \
    --policy-name default \
    --policy file://sqs-key-policy.json \
    --region ap-south-1
```

A policy replacement can remove existing access. Validate the resulting policy and retain a recovery path for key administration.

### Producer and Consumer IAM Permissions

Applications using a customer-managed key may need KMS permissions in addition to SQS permissions.

A producer's queue permissions commonly include:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishToOrderQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-processing-kms"
    },
    {
      "Sid": "UseOrderQueueKmsKey",
      "Effect": "Allow",
      "Action": [
        "kms:GenerateDataKey",
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/example-key-id"
    }
  ]
}
```

A consumer's queue permissions commonly include:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumeOrderQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:ChangeMessageVisibility",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-processing-kms"
    },
    {
      "Sid": "UseOrderQueueKmsKey",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:GenerateDataKey"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/example-key-id"
    }
  ]
}
```

These examples show common permission boundaries, not a universal minimum policy for every SQS configuration. Validate the actual permissions required by the selected encryption mode and integration.

For cross-account access, both the KMS key policy and the consuming account's IAM policy must allow the required operations.

## Data Key Reuse and Performance

SQS uses data key reuse to reduce the frequency of KMS operations.

The `KmsDataKeyReusePeriodSeconds` attribute controls the reuse period.

| Reuse Period | Operational Effect |
|---|---|
| Shorter | More frequent KMS calls and potentially stronger key freshness |
| Longer | Fewer KMS calls and lower KMS request overhead |
| 60 seconds | Minimum supported period |
| 86,400 seconds | Maximum supported period |

The reuse period is a performance and security trade-off.

A high-throughput queue can generate substantial KMS request volume if data key reuse is too short.

A longer reuse period can reduce KMS costs and latency, but security requirements may dictate a shorter period.

### KMS Throttling

KMS has request quotas. A workload that generates a high volume of SQS traffic may encounter KMS throttling if its encryption configuration causes excessive key operations.

Potential symptoms include:

- KMS throttling errors.
- SQS send or receive failures.
- Increased message-processing latency.
- Consumer retry activity.
- Growing queue backlog.

Mitigation strategies include:

- Selecting an appropriate data key reuse period.
- Monitoring KMS request and throttling metrics.
- Using standard SDK retry behavior.
- Reviewing KMS quotas for the workload's Region.
- Load-testing encryption behavior before production deployment.

Do not respond to KMS throttling by disabling encryption without a security review.

## Configure Encryption with Boto3

Boto3 supports SSE configuration through the SQS queue attributes API.

### Create an SSE-SQS Queue

```python
import boto3

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1",
)

response = sqs.create_queue(
    QueueName="order-processing",
    Attributes={
        "SqsManagedSseEnabled": "true",
    },
)

queue_url = response["QueueUrl"]

print("Queue created:", queue_url)
```

### Create an SSE-KMS Queue

```python
response = sqs.create_queue(
    QueueName="order-processing-kms",
    Attributes={
        "KmsMasterKeyId": (
            "arn:aws:kms:ap-south-1:123456789012:key/example-key-id"
        ),
        "KmsDataKeyReusePeriodSeconds": "300",
    },
)

queue_url = response["QueueUrl"]

print("Encrypted queue created:", queue_url)
```

### Inspect Encryption Configuration

```python
attributes = sqs.get_queue_attributes(
    QueueUrl=queue_url,
    AttributeNames=[
        "SqsManagedSseEnabled",
        "KmsMasterKeyId",
        "KmsDataKeyReusePeriodSeconds",
    ],
)

print(attributes["Attributes"])
```

### Publish Messages Normally

SQS server-side encryption is transparent to the application.

The producer does not need to encrypt the message body manually.

```python
import json
from datetime import datetime, timezone
from uuid import uuid4

event = {
    "event_id": str(uuid4()),
    "event_type": "order.created",
    "order_id": "ORD-10001",
    "created_at": datetime.now(timezone.utc).isoformat(),
}

response = sqs.send_message(
    QueueUrl=queue_url,
    MessageBody=json.dumps(event),
)

print("Message ID:", response["MessageId"])
```

The message is encrypted by SQS according to the queue's configured encryption mode.

### Receive Messages Normally

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
    VisibilityTimeout=120,
)

for message in response.get("Messages", []):
    event = json.loads(message["Body"])

    print(event)

    sqs.delete_message(
        QueueUrl=queue_url,
        ReceiptHandle=message["ReceiptHandle"],
    )
```

The consumer receives the decrypted message body if it is authorized to access the queue and the required KMS operations succeed.

## Integrate Encryption with Django and FastAPI

Encryption should normally be configured at the infrastructure layer rather than implemented separately in each backend service.

The application uses standard SQS APIs. Its IAM role and the KMS key policy determine whether it can publish or consume messages.

### Django Configuration

Use environment-based queue configuration:

```python
import os

SQS_QUEUE_URL = os.environ["SQS_QUEUE_URL"]
AWS_REGION = os.getenv("AWS_REGION", "ap-south-1")
```

Create a reusable client:

```python
import boto3
from botocore.config import Config


def create_sqs_client():
    return boto3.client(
        "sqs",
        region_name=AWS_REGION,
        config=Config(
            connect_timeout=5,
            read_timeout=30,
            retries={
                "mode": "standard",
                "total_max_attempts": 5,
            },
        ),
    )
```

The application should not store KMS key material or AWS access keys in source code.

### FastAPI Configuration

A FastAPI application can use dependency injection for the SQS client.

```python
import os

import boto3
from fastapi import FastAPI, HTTPException
from botocore.exceptions import BotoCoreError, ClientError

app = FastAPI()

sqs = boto3.client(
    "sqs",
    region_name=os.getenv("AWS_REGION", "ap-south-1"),
)

QUEUE_URL = os.environ["SQS_QUEUE_URL"]


@app.post("/orders/{order_id}/events")
def publish_order_event(order_id: str):
    try:
        response = sqs.send_message(
            QueueUrl=QUEUE_URL,
            MessageBody=f'{{"order_id":"{order_id}"}}',
        )

    except (BotoCoreError, ClientError) as exc:
        raise HTTPException(
            status_code=503,
            detail="Message service temporarily unavailable",
        ) from exc

    return {
        "message_id": response["MessageId"],
        "status": "published",
    }
```

This endpoint demonstrates that encryption does not change the application-level send operation. A production implementation should validate the request schema, use a stable event identifier, and consider a transactional outbox when publishing is coupled to database transactions.

## Encryption with Docker and Kubernetes

Containerized workers should use workload identity rather than static AWS credentials.

### Docker

Pass the queue URL and Region through environment configuration:

```yaml
services:
  order-worker:
    build: .
    environment:
      AWS_REGION: ap-south-1
      SQS_QUEUE_URL: https://sqs.ap-south-1.amazonaws.com/123456789012/order-processing-kms
```

Do not place AWS access keys or KMS credentials in the Docker image.

For local development, use an AWS profile or another supported credential provider.

### Kubernetes

On EKS, use IAM Roles for Service Accounts (IRSA) or EKS Pod Identity to associate the workload with an IAM role.

The role should receive only the required SQS and KMS permissions.

A Kubernetes Secret containing static AWS access keys is generally inferior to workload identity because it introduces credential rotation and distribution risks.

## Encryption with Terraform

Terraform is useful for managing encryption configuration consistently across environments.

### SSE-SQS

```hcl
resource "aws_sqs_queue" "order_processing" {
  name = "order-processing"

  visibility_timeout_seconds = 120
  receive_wait_time_seconds  = 20

  sqs_managed_sse_enabled = true
}
```

### SSE-KMS with a Customer-Managed Key

```hcl
resource "aws_kms_key" "sqs" {
  description             = "Customer-managed key for SQS order processing"
  enable_key_rotation     = true
  deletion_window_in_days = 30
}

resource "aws_kms_alias" "sqs" {
  name          = "alias/order-processing-sqs"
  target_key_id = aws_kms_key.sqs.key_id
}

resource "aws_sqs_queue" "order_processing_kms" {
  name = "order-processing-kms"

  visibility_timeout_seconds = 120
  receive_wait_time_seconds  = 20

  kms_master_key_id                 = aws_kms_key.sqs.arn
  kms_data_key_reuse_period_seconds = 300
}
```

The example establishes a customer-managed key and configures the SQS queue to use it.

For production, define a deliberate KMS key policy and IAM permissions. Do not rely on broad administrative access as the long-term authorization model.

### Terraform Deployment

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

Use separate state and deployment permissions for production infrastructure. Protect Terraform state because it may contain sensitive resource metadata and configuration values.

## Change or Disable SQS Encryption

Encryption configuration should be changed through a controlled infrastructure deployment.

### Change the KMS Key

An existing SSE-KMS queue can be configured to use another supported KMS key:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes "{
      \"KmsMasterKeyId\": \"$NEW_KMS_KEY_ARN\",
      \"KmsDataKeyReusePeriodSeconds\": \"300\"
    }" \
    --region ap-south-1
```

Before changing keys:

- Verify that the new key is enabled.
- Verify that the required key policy is in place.
- Verify producer and consumer permissions.
- Test message publishing and consumption.
- Plan for messages already stored under the previous key configuration.
- Avoid disabling or scheduling deletion of the old key while messages or integrations may still require it.

### Disable SSE-KMS

To remove the customer-managed KMS key configuration, set `KmsMasterKeyId` to an empty value:

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
      "KmsMasterKeyId": ""
    }' \
    --region ap-south-1
```

This removes the customer-managed KMS key configuration; it should not be interpreted as disabling all SQS server-side encryption.

Verify the resulting attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        SqsManagedSseEnabled \
        KmsMasterKeyId \
    --region ap-south-1
```

If the queue is configured for SSE-SQS, that configuration is separate.

Do not disable encryption as a troubleshooting shortcut for KMS permission failures. Diagnose the key policy, IAM authorization, and service configuration instead.

## Monitoring and Auditing

Encryption configuration should be monitored alongside queue health and application processing.

### CloudTrail

CloudTrail records relevant KMS API activity, including operations such as:

- `GenerateDataKey`
- `Decrypt`
- `CreateGrant`
- Key policy changes.
- Key rotation configuration changes.
- Key disabling and deletion scheduling.

CloudTrail can help identify:

- Unexpected key usage.
- Unauthorized access attempts.
- Key policy modifications.
- Key lifecycle changes.
- KMS permission failures.

KMS key usage events should be correlated with SQS activity and application logs.

### CloudWatch

Monitor relevant SQS metrics:

| Metric | Purpose |
|---|---|
| `NumberOfMessagesSent` | Producer activity |
| `NumberOfMessagesReceived` | Consumer activity |
| `NumberOfMessagesDeleted` | Successful acknowledgement activity |
| `ApproximateNumberOfMessagesVisible` | Queue backlog |
| `ApproximateAgeOfOldestMessage` | Message processing delay |

Monitor KMS metrics and CloudTrail events for throttling and authorization problems.

SQS and KMS monitoring answer different questions: SQS metrics describe queue activity, while KMS telemetry helps diagnose key usage and authorization.

### Application Logging

Log operational identifiers without exposing message contents:

```python
logger.info(
    "SQS message published",
    extra={
        "queue_name": "order-processing",
        "message_id": response["MessageId"],
        "event_id": event["event_id"],
    },
)
```

Do not log plaintext sensitive payloads merely because the queue is encrypted at rest.

## High Availability and Disaster Recovery

SSE configuration introduces key-management dependencies into the messaging architecture.

For production systems:

- Keep KMS keys enabled while queues and stored messages depend on them.
- Preserve key policies and administrative access.
- Monitor key state and scheduled deletion.
- Use infrastructure as code to recreate queue and key configuration.
- Document key recovery and access restoration procedures.
- Review cross-Region recovery requirements.
- Ensure the recovery Region has the required key and queue configuration.
- Test message publishing and consumption after key-policy or key-configuration changes.

Disabling or deleting a KMS key can make encrypted data inaccessible.

A queue may remain available as an AWS resource while message operations fail because the configured KMS key is disabled or inaccessible.

For customer-managed keys, key lifecycle management is therefore part of messaging availability.

## Cost Considerations

Encryption costs depend on the selected encryption mode.

| Cost Area | SSE-SQS | SSE-KMS |
|---|---|---|
| Key administration | Managed by SQS | Customer or AWS-managed KMS key |
| KMS request charges | No customer KMS request charges for SSE-SQS | KMS request charges may apply |
| Data key reuse | Managed by SQS | Configurable |
| Operational overhead | Lower | Higher |
| Key policy maintenance | Not required | Required for customer-managed keys |

With SSE-KMS, data key reuse affects the number of KMS requests.

A shorter reuse period can increase request volume and cost. A longer reuse period can reduce request volume but must satisfy the application's security requirements.

Estimate costs using expected message throughput, queue activity, key reuse period, and applicable KMS pricing for the deployment Region.

## Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| `AccessDenied` during message publishing | Missing KMS or SQS permissions | Inspect IAM and key policies |
| `KMS.AccessDeniedException` | Key policy does not authorize required operation | Review key policy and principal |
| KMS throttling | High KMS request volume | Review reuse period and quotas |
| Consumer cannot receive messages | Missing SQS or KMS permissions, or key unavailable | Inspect consumer role and key state |
| Queue creation fails | Invalid encryption attributes or key reference | Verify key ARN, Region, and queue configuration |
| Existing queue cannot use the new key | Key policy or IAM permissions are incomplete | Validate key access before changing queue configuration |
| Messages become inaccessible | KMS key disabled or scheduled for deletion | Restore key availability where possible |
| Cross-account access fails | Key policy or account IAM policy is incomplete | Configure both sides of cross-account authorization |
| Terraform deployment fails | KMS and SQS policy dependency or authorization issue | Inspect resource dependencies and policy configuration |

### Inspect Queue Encryption Attributes

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names All \
    --region ap-south-1
```

### Inspect KMS Key Metadata

```bash
aws kms describe-key \
    --key-id "$KMS_KEY_ARN" \
    --region ap-south-1
```

### Inspect Key Rotation

```bash
aws kms get-key-rotation-status \
    --key-id "$KMS_KEY_ARN" \
    --region ap-south-1
```

### Inspect Recent KMS Events

```bash
aws cloudtrail lookup-events \
    --lookup-attributes AttributeKey=EventSource,AttributeValue=kms.amazonaws.com \
    --max-results 20 \
    --region ap-south-1
```

Review the event details for the principal, operation, key ARN, and error information.

## Common Mistakes and Production Pitfalls

| Mistake | Consequence | Recommended Approach |
|---|---|---|
| Assuming SSE encrypts application logs | Sensitive payloads may remain exposed | Apply separate logging controls |
| Confusing SSE-SQS with SSE-KMS | Incorrect assumptions about key control | Select encryption mode based on security requirements |
| Using a customer-managed key without a valid key policy | Send or receive operations can fail | Test the actual workload roles |
| Disabling a KMS key to troubleshoot queue errors | Stored messages may become inaccessible | Diagnose IAM and key-policy failures |
| Setting data key reuse too low | Increased KMS request volume and cost | Tune reuse based on security and throughput |
| Granting broad KMS permissions | Excessive access to encryption keys | Apply least-privilege policies |
| Replacing an existing key policy carelessly | Key administration or service access may be lost | Preserve required policy statements |
| Assuming SSE replaces TLS | Network traffic may be insufficiently protected | Require TLS for service communication |
| Logging plaintext message bodies | Sensitive information can leak outside SQS | Redact and minimize application logs |
| Deleting a KMS key too early | Encrypted data may become unrecoverable | Retain keys while dependent data and recovery obligations exist |
| Assuming encryption configuration automatically updates application permissions | Consumers may fail after key changes | Validate IAM and KMS authorization together |

## Production Security Checklist

- [ ] Select SSE-SQS or SSE-KMS according to security requirements.
- [ ] Enable encryption on every relevant source queue and DLQ.
- [ ] Use customer-managed KMS keys only when key control or governance requires them.
- [ ] Define and review KMS key policies.
- [ ] Grant producer and consumer roles only the required permissions.
- [ ] Use workload identity instead of static credentials.
- [ ] Require TLS for network communication.
- [ ] Avoid logging sensitive message payloads.
- [ ] Monitor KMS errors, throttling, and key lifecycle events.
- [ ] Test queue operations after key-policy changes.
- [ ] Keep key lifecycle and disaster recovery procedures documented.
- [ ] Manage encryption configuration through infrastructure as code.

## Interview Questions

### What is server-side encryption in Amazon SQS?

Server-side encryption protects SQS message data at rest. SQS encrypts messages before storing them and decrypts them when authorized consumers retrieve them.

### What is the difference between SSE-SQS and SSE-KMS?

SSE-SQS uses keys managed by SQS. SSE-KMS uses AWS KMS and can use AWS-managed or customer-managed keys, providing more control over key policies, rotation, and auditing.

### Does the producer need to encrypt messages manually?

No. SQS performs server-side encryption transparently. Producers use the normal `SendMessage` API.

### Does the consumer need to decrypt messages manually?

No. SQS decrypts messages before returning them to authorized consumers.

### What is envelope encryption?

Envelope encryption uses a data encryption key to encrypt message data and protects that data key using a longer-lived key-encryption key.

### What is `KmsDataKeyReusePeriodSeconds`?

It controls how long SQS can reuse a data key before requesting another one. A longer reuse period can reduce KMS request volume, while a shorter period can increase key freshness and KMS usage.

### What happens if a customer-managed KMS key is disabled?

Operations that require the key can fail, and encrypted messages may become inaccessible. Key availability is therefore part of SQS availability.

### Does SSE protect messages in transit?

SSE protects data at rest. TLS protects network traffic between producers, SQS, and consumers.

### Why use a customer-managed KMS key?

It provides control over key policies, lifecycle, rotation, access governance, and audit requirements.

### Does enabling SSE-KMS require changes to application code?

Normally, no. Applications continue using standard SQS APIs. However, their IAM roles and the KMS key policy must authorize the required operations.

### How does data key reuse affect cost?

A longer reuse period generally reduces KMS request frequency and cost. A shorter period can increase KMS operations. The setting should balance security requirements and workload characteristics.

### Should encryption be disabled when KMS authorization fails?

No. Investigate IAM permissions, key policies, key state, and service configuration. Disabling encryption can weaken security and may make existing data harder to protect.

## Key Takeaways

- SQS supports SSE-SQS for SQS-managed encryption and SSE-KMS for KMS-based key management.
- SSE protects message bodies and attributes at rest; TLS, IAM, application logging, and database security remain separate controls.
- Customer-managed KMS keys require deliberate key policies, IAM permissions, lifecycle management, and monitoring.
- `KmsDataKeyReusePeriodSeconds` influences KMS request volume, latency, and cost.
- Treat KMS key availability and recovery procedures as part of the SQS messaging system's availability design.