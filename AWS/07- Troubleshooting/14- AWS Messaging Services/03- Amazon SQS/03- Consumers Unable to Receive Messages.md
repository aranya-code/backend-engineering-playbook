# 03- Consumers Unable to Receive Messages

## Overview

Amazon Simple Queue Service (SQS) consumers retrieve messages using the `ReceiveMessage` API. When consumers cannot receive messages, the problem may originate from IAM permissions, queue configuration, network connectivity, message visibility, polling behavior, encryption, or application-level implementation.

A consumer receiving an empty response does not necessarily indicate that the queue is empty. SQS uses distributed message storage, and short polling can return empty responses even when messages are available.

Troubleshooting should distinguish between:

- Consumer cannot access the queue.
- Consumer receives empty responses.
- Messages are available but remain invisible.
- Messages are being consumed by another worker.
- Consumer receives messages but cannot process them.
- Messages are blocked by FIFO message group ordering.
- Consumer is using incorrect credentials, queue URL, or Region.

## Consumer Message Retrieval Lifecycle

A typical SQS consumer follows this sequence:

1. Establish AWS credentials.
2. Resolve the intended queue URL.
3. Call `ReceiveMessage`.
4. SQS returns available messages.
5. The consumer processes each message.
6. The consumer deletes successfully processed messages.
7. Failed messages become visible again after the visibility timeout or are moved to a DLQ according to the redrive policy.

```mermaid
sequenceDiagram
    participant C as SQS Consumer
    participant IAM as AWS IAM
    participant S as Amazon SQS
    participant DB as PostgreSQL

    C->>IAM: Resolve workload credentials
    IAM-->>C: Temporary credentials
    C->>S: ReceiveMessage
    S-->>C: Messages and receipt handles
    C->>DB: Process business operation
    DB-->>C: Transaction committed
    C->>S: DeleteMessage
    S-->>C: Successful deletion
```

A failure at any stage can prevent successful message processing.

## Troubleshooting Workflow

```mermaid
flowchart TD
    A["Consumer cannot receive messages"] --> B["Verify AWS identity"]
    B --> C["Verify queue URL and Region"]
    C --> D["Check IAM permissions"]
    D --> E["Check queue resource policy"]
    E --> F["Inspect queue attributes"]
    F --> G["Check visible and in-flight messages"]
    G --> H["Verify polling configuration"]
    H --> I["Inspect network and endpoint connectivity"]
    I --> J["Check encryption and KMS permissions"]
    J --> K["Inspect consumer application logs"]
    K --> L["Identify and resolve failure"]
```

Recommended investigation sequence:

1. Verify the consumer's AWS identity and credential source.
2. Confirm the queue URL, account, and Region.
3. Check identity-based IAM permissions.
4. Inspect queue resource policies.
5. Inspect queue attributes and message counters.
6. Verify visibility timeout and long-polling configuration.
7. Check network connectivity and VPC endpoint policies.
8. Inspect KMS permissions when encryption is enabled.
9. Review consumer logs, exceptions, and worker health.

## Incorrect AWS Credentials or IAM Permissions

A consumer needs appropriate permissions to retrieve and manage messages.

The primary permissions are:

| IAM action | Purpose |
|---|---|
| `sqs:ReceiveMessage` | Retrieve messages from a queue. |
| `sqs:DeleteMessage` | Delete successfully processed messages. |
| `sqs:ChangeMessageVisibility` | Extend or modify message visibility. |
| `sqs:GetQueueAttributes` | Inspect queue configuration and attributes. |
| `sqs:GetQueueUrl` | Resolve a queue URL by name when required. |

### Verify AWS Identity

Run the following command using the same credentials or execution role as the consumer:

```bash
aws sts get-caller-identity
```

Verify:

- AWS account ID.
- IAM user or assumed role.
- Credential provider configuration.
- Active AWS profile, if applicable.
- Whether the workload is using an unexpected role.

A developer workstation may have permissions that are not available to an ECS task, EC2 instance, or EKS workload.

### Example Consumer IAM Policy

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
        "sqs:ChangeMessageVisibility",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

Apply the policy to the consumer's execution role or workload identity.

Avoid granting `sqs:*` when only message consumption is required.

### Check Explicit Deny Statements

An explicit deny overrides an applicable allow.

Inspect:

- IAM identity policies.
- Queue resource policies.
- IAM permission boundaries.
- AWS Organizations service control policies.
- VPC endpoint policies.
- Session policies.

For cross-account access, verify both the consumer's identity permissions and the queue's resource policy.

## Incorrect Queue URL or Region

SQS APIs use queue URLs to identify queues. A consumer can successfully authenticate to AWS but still receive from the wrong queue.

### Resolve Queue URL

```bash
aws sqs get-queue-url \
  --queue-name orders-queue \
  --region ap-south-1
```

### Verify Queue Attributes

```bash
aws sqs get-queue-attributes \
  --queue-url <queue-url> \
  --attribute-names All \
  --region ap-south-1
```

Check the following:

| Configuration | Expected value |
|---|---|
| Queue name | `orders-queue` |
| Region | `ap-south-1` |
| AWS account | Account owning the queue |
| Queue URL | URL returned by SQS |
| Application environment | Intended deployment environment |

Do not assume that the SDK automatically uses the Region encoded in the queue URL. Configure the client explicitly.

### Python Client Configuration

```python
import boto3
import os


def create_sqs_client():
    return boto3.client(
        "sqs",
        region_name=os.environ["AWS_REGION"],
    )


sqs = create_sqs_client()
```

Use the workload's AWS credential provider chain rather than embedding access keys in application configuration.

## Queue Contains No Visible Messages

A consumer may be functioning correctly but receive no messages because the queue has no currently available messages.

Possible explanations include:

- Producers have not published messages.
- Messages are delayed.
- Other consumers have already received the messages.
- Messages were deleted.
- Messages expired.
- Messages were moved to a DLQ.

### Inspect Queue Counters

```bash
aws sqs get-queue-attributes \
  --queue-url <queue-url> \
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible ApproximateNumberOfMessagesDelayed \
  --region ap-south-1
```

| Attribute | Interpretation |
|---|---|
| `ApproximateNumberOfMessages` | Approximate number of visible messages. |
| `ApproximateNumberOfMessagesNotVisible` | Approximate number of in-flight messages. |
| `ApproximateNumberOfMessagesDelayed` | Approximate number of delayed messages. |

These counters are approximate and may not reflect an instantaneous queue state.

### Diagnostic Interpretation

| Visible | Not visible | Possible explanation |
|---:|---:|---|
| 0 | 0 | No currently visible or in-flight messages; check delayed messages, DLQ, retention, and publishing. |
| 0 | High | Other consumers may have received messages. |
| High | 0 | Messages are available but consumers may not be polling correctly. |
| High | High | Producers may be publishing faster than consumers can process. |

Do not repeatedly call `ReceiveMessage` from an operational terminal merely to inspect queue contents. Receiving messages changes their visibility state and can interfere with production consumers.

## Visibility Timeout Problems

When a consumer receives a message, SQS temporarily hides it from other consumers.

If the message is not deleted before the visibility timeout expires, it becomes available again.

This behavior can cause:

- Duplicate processing.
- Unexpected message reappearance.
- Concurrent processing of the same message.
- Increased in-flight message counts.
- Delayed processing of subsequent FIFO messages.

### Inspect Visibility Timeout

```bash
aws sqs get-queue-attributes \
  --queue-url <queue-url> \
  --attribute-names VisibilityTimeout \
  --region ap-south-1
```

### Configure Visibility Timeout

```bash
aws sqs set-queue-attributes \
  --queue-url <queue-url> \
  --attributes VisibilityTimeout=120 \
  --region ap-south-1
```

Choose a timeout that accommodates normal processing duration and expected downstream latency.

For long-running workloads, extend visibility using `ChangeMessageVisibility` while processing.

The maximum visibility timeout is 12 hours from the original `ReceiveMessage` request. Repeated extensions do not reset this overall limit.

## Short Polling and Long Polling

SQS supports short polling and long polling.

Short polling samples a subset of SQS servers and may return an empty response even when messages are available.

Long polling waits for messages to become available, reducing unnecessary empty receives.

| Behavior | Short polling | Long polling |
|---|---|---|
| Wait time | Returns without waiting for messages | Waits up to 20 seconds |
| Empty responses | More likely | Reduced |
| API request volume | Can be higher | Usually lower |
| Latency | Immediate response | May wait for messages |
| Typical use | Specialized low-latency polling requirements | Background consumers |

### Enable Long Polling at Queue Level

```bash
aws sqs set-queue-attributes \
  --queue-url <queue-url> \
  --attributes ReceiveMessageWaitTimeSeconds=20 \
  --region ap-south-1
```

### Configure Long Polling in Python

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
)
```

Important considerations:

- The maximum long-poll wait time is 20 seconds.
- Configure the HTTP read timeout to exceed the long-poll wait time.
- Avoid excessive concurrent polling.
- Monitor empty receive rates.
- Do not interpret an empty response as proof that the queue is permanently empty.

## Consumer Network Connectivity Problems

A consumer running inside a private subnet may be unable to reach the SQS service endpoint.

Common environments include:

- EC2 instances in private subnets.
- ECS tasks using private networking.
- EKS pods.
- Docker containers running on EC2.
- On-premises applications connected through VPN or Direct Connect.

### Required Connectivity

The consumer must be able to establish HTTPS connectivity to the appropriate regional SQS endpoint.

For example:

```text
https://sqs.ap-south-1.amazonaws.com
```

A private subnet generally requires one of the following:

- A NAT gateway or another suitable outbound network path.
- An SQS interface VPC endpoint.

### VPC Endpoint Troubleshooting

Verify:

- The endpoint exists in the intended VPC.
- The endpoint is associated with the correct subnets.
- Security groups allow HTTPS traffic.
- Network ACLs permit the required traffic.
- DNS resolution is configured correctly.
- The endpoint policy allows the required SQS actions.
- The consumer uses the intended regional endpoint.

An endpoint policy can restrict access even when IAM permissions allow the operation.

### Connectivity Test

From an environment with the AWS CLI installed:

```bash
aws sqs get-queue-attributes \
  --queue-url <queue-url> \
  --attribute-names QueueArn \
  --region ap-south-1
```

A timeout or DNS resolution failure suggests a connectivity problem. An authorization error indicates that the request reached AWS but was rejected by an authorization boundary.

## KMS Encryption Permission Errors

SQS supports server-side encryption using SQS-managed encryption keys and AWS KMS customer-managed keys.

When a queue uses SSE-KMS, consumers may require additional KMS permissions.

### Inspect Queue Encryption Configuration

```bash
aws sqs get-queue-attributes \
  --queue-url <queue-url> \
  --attribute-names KmsMasterKeyId KmsDataKeyReusePeriodSeconds \
  --region ap-south-1
```

For customer-managed keys, verify:

- The key exists in the correct Region.
- The key is enabled.
- The key policy allows the required operations.
- The consumer role has applicable KMS permissions.
- Grants and cross-account permissions are configured correctly.

Typical KMS permissions for encrypted queue consumption can include:

- `kms:Decrypt`

The exact authorization requirements depend on the encryption configuration and key policy.

SQS authorization and KMS authorization are separate. A consumer with `sqs:ReceiveMessage` may still fail when it cannot use the configured KMS key.

Do not disable encryption simply to bypass an authorization problem.

## FIFO Queue Message Group Blocking

FIFO queues preserve ordering within each message group.

If a consumer receives a message from a message group but does not delete it, subsequent messages in that group may remain unavailable until the earlier message is deleted or becomes visible again.

### Example

```text
Message Group: customer-123

Message A -> In flight
Message B -> Waiting
Message C -> Waiting
```

If Message A repeatedly fails processing, Messages B and C may remain blocked.

### Troubleshooting

Inspect:

- `MessageGroupId`.
- Consumer processing duration.
- Visibility timeout.
- Message receive count.
- DLQ configuration.
- Whether a particular consumer is stuck processing a message.

### Production Recommendations

- Use message group IDs based on independent ordering boundaries.
- Avoid assigning every message to one global group unless global ordering is required.
- Monitor long-running in-flight messages.
- Make consumers idempotent.
- Configure DLQs carefully, understanding that moving a failed FIFO message to a DLQ can break strict end-to-end ordering for that group.

## Consumer Application Errors

A consumer may successfully receive messages but fail before processing or deleting them.

Common causes include:

- JSON deserialization errors.
- Invalid message schemas.
- Database connection failures.
- Downstream API timeouts.
- Unhandled exceptions.
- Incorrect receipt handle usage.
- Worker process crashes.
- Thread or task concurrency problems.

### Inspect Consumer Logs

Capture:

- SQS message ID.
- Application event ID.
- Queue name.
- Receive count.
- Processing duration.
- Exception type.
- Downstream dependency status.

Avoid logging credentials or unrestricted message payloads.

### Correct Processing Pattern

```python
import json
import logging

import boto3
from botocore.exceptions import ClientError


logger = logging.getLogger(__name__)

sqs = boto3.client("sqs", region_name="ap-south-1")


def process_message(queue_url: str, message: dict) -> None:
    receipt_handle = message["ReceiptHandle"]
    message_id = message["MessageId"]

    try:
        event = json.loads(message["Body"])

        process_business_event(event)

        sqs.delete_message(
            QueueUrl=queue_url,
            ReceiptHandle=receipt_handle,
        )

        logger.info(
            "SQS message processed",
            extra={
                "message_id": message_id,
                "event_id": event.get("event_id"),
            },
        )

    except (json.JSONDecodeError, ValueError):
        logger.exception(
            "Invalid SQS message",
            extra={"message_id": message_id},
        )
        raise

    except ClientError:
        logger.exception(
            "SQS API operation failed",
            extra={"message_id": message_id},
        )
        raise

    except Exception:
        logger.exception(
            "SQS message processing failed",
            extra={"message_id": message_id},
        )
        raise
```

The example deliberately does not delete a message after processing failure. A production worker should combine this behavior with a configured DLQ and an explicit poison-message policy.

Use the receipt handle returned by the current receive operation. Do not persist it as a permanent message identifier because a subsequent receive produces a new receipt handle.

## Batch Receive and Partial Processing

SQS supports receiving up to 10 messages in one `ReceiveMessage` request.

Batch processing can improve throughput, but failure handling must be implemented per message.

A common mistake is treating a batch as one atomic unit. SQS batch APIs can return partial failures, and successfully processed messages must not be unnecessarily retried.

For consumer processing:

- Track each message independently.
- Delete only successfully processed messages.
- Retry failed messages according to the application's failure policy.
- Inspect individual entries returned by `DeleteMessageBatch`.
- Do not assume that one successful batch API response means every entry succeeded.

For FIFO queues, preserve message group ordering when introducing concurrent batch processing.

## Dead-Letter Queue Investigation

A consumer may appear unable to receive messages because messages have already moved to a DLQ.

Inspect the source queue redrive policy:

```bash
aws sqs get-queue-attributes \
  --queue-url <queue-url> \
  --attribute-names RedrivePolicy \
  --region ap-south-1
```

Inspect the DLQ:

```bash
aws sqs get-queue-url \
  --queue-name orders-dlq \
  --region ap-south-1
```

```bash
aws sqs get-queue-attributes \
  --queue-url <dlq-url> \
  --attribute-names All \
  --region ap-south-1
```

Investigate:

- `maxReceiveCount`.
- Consumer exception logs.
- Message schema changes.
- Database and downstream dependency failures.
- Visibility timeout configuration.
- DLQ retention period.

Do not redrive messages until the underlying failure is understood and the consumer can process the messages safely.

## Docker, ECS, and Kubernetes Considerations

Containerized consumers introduce additional operational failure points.

| Environment | Common issue | Investigation |
|---|---|---|
| Docker | Incorrect environment variables or missing AWS credentials | Inspect container environment and credential configuration. |
| ECS | Incorrect task role | Verify the task role, not only the task execution role. |
| EKS | Incorrect IRSA or EKS Pod Identity configuration | Verify the service account and workload identity association. |
| Kubernetes | Incorrect ConfigMap or Secret | Inspect deployment configuration and rollout status. |
| EC2 | Incorrect instance profile | Verify the attached instance profile and role permissions. |

### ECS Considerations

The ECS task execution role is generally used by the ECS agent for operations such as pulling images and publishing logs.

The application normally uses the ECS task role for AWS API calls such as SQS message retrieval.

Granting SQS permissions only to the task execution role does not automatically authorize the application container.

### Kubernetes Considerations

For EKS workloads:

- Verify the service account associated with the pod.
- Confirm the configured workload identity mechanism.
- Check IAM trust relationships and role permissions.
- Inspect pod logs and restart counts.
- Verify DNS and network connectivity to the regional SQS endpoint.

## Monitoring and Observability

CloudWatch metrics help identify whether the problem is related to message availability, consumer throughput, or repeated empty polling.

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Tracks messages waiting for consumers. |
| `ApproximateNumberOfMessagesNotVisible` | Tracks messages currently in flight. |
| `ApproximateNumberOfMessagesDelayed` | Tracks delayed messages. |
| `ApproximateAgeOfOldestMessage` | Identifies queue processing delays. |
| `NumberOfMessagesReceived` | Tracks receive activity. |
| `NumberOfMessagesDeleted` | Tracks deletion activity. |
| `NumberOfEmptyReceives` | Identifies empty polling responses. |

Metrics are approximate and should be correlated with application-level telemetry.

### Recommended Alerts

Configure alerts for:

- Increasing visible message backlog.
- Increasing age of the oldest message.
- Sustained high in-flight message counts.
- DLQ message accumulation.
- Consumer processing failures.
- Unexpected increases in empty receives.
- Consumer service availability and restart rates.

Do not alert on every empty receive. Idle queues naturally produce empty responses.

## Security and Operational Best Practices

- Use IAM roles and temporary credentials instead of static access keys.
- Restrict consumer permissions to the required queue.
- Review queue resource policies and VPC endpoint policies.
- Use least-privilege KMS permissions for encrypted queues.
- Prefer long polling for background workloads.
- Set HTTP read timeouts above the configured long-poll wait time.
- Delete messages only after durable business processing.
- Use idempotency to handle at-least-once delivery.
- Configure DLQs and monitor their message counts.
- Avoid destructive queue operations during diagnostics.

The following operations have side effects and require caution:

| Operation | Side effect |
|---|---|
| `ReceiveMessage` | Changes message visibility. |
| `DeleteMessage` | Permanently deletes a message. |
| `ChangeMessageVisibility` | Changes when a message becomes available. |
| `PurgeQueue` | Permanently removes messages from the queue. |
| DLQ redrive | Moves messages and can trigger business processing. |

Prefer read-only queue inspection and CloudWatch metrics before manually receiving or modifying production messages.

## Common Mistakes and Prevention

| Mistake | Why it causes problems | Prevention |
|---|---|---|
| Using incorrect AWS credentials | Consumer may authenticate as an unexpected principal. | Verify the runtime identity. |
| Granting permissions to the wrong ECS role | Application uses the task role, not necessarily the execution role. | Configure the task role correctly. |
| Using the wrong queue URL | Consumer polls a different queue. | Verify account, Region, and queue URL. |
| Ignoring queue resource policies | Identity-based permissions alone may not satisfy resource authorization. | Inspect both policy layers. |
| Using short polling unnecessarily | Empty responses can occur despite available messages. | Configure long polling. |
| Setting HTTP timeout too low | Long-poll requests can terminate prematurely. | Set the read timeout above the wait time. |
| Ignoring in-flight messages | Other consumers may already have received the messages. | Inspect visibility counters and worker health. |
| Incorrect visibility timeout | Messages can become visible while processing is active. | Align timeout with processing duration. |
| Ignoring KMS permissions | Encrypted messages may not be retrievable. | Verify key policies and KMS authorization. |
| Using one FIFO message group for all events | One blocked message can delay the entire workload. | Design independent message groups. |
| Deleting before processing | Consumer crashes can cause permanent business-level message loss. | Delete only after successful processing. |
| Treating every empty response as an error | Idle polling is normal behavior. | Monitor empty receives in context. |

## Key Takeaways

- Consumer failures can originate from IAM, queue configuration, network connectivity, KMS authorization, polling behavior, or application code.
- Always verify the runtime AWS identity, queue URL, and Region before investigating message processing.
- Long polling reduces empty receives, while visibility timeout controls message availability after retrieval.
- FIFO message group ordering, DLQs, and consumer concurrency can affect which messages are available.
- Delete messages only after successful durable processing, and combine idempotency, structured logging, and CloudWatch monitoring for reliable consumption.