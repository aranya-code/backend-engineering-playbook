# 06- Dead Letter Queue Commands

## Overview

Amazon SQS Dead Letter Queues (DLQs) isolate messages that repeatedly fail processing so that they can be inspected, diagnosed, and recovered without continuously blocking normal message processing.

A DLQ is an ordinary SQS queue configured as the destination of a source queue's redrive policy. When a message exceeds the configured receive-count threshold, SQS moves it to the DLQ.

DLQs are primarily used to:

- Isolate poison messages that consistently fail processing.
- Prevent repeated processing attempts from consuming worker capacity.
- Preserve failed messages for investigation and controlled recovery.
- Monitor application failures and identify downstream dependency problems.
- Support operational recovery without discarding messages.

DLQs are not automatic error-correction mechanisms. They preserve messages after repeated delivery failures, but application teams remain responsible for diagnosing the cause, deciding whether a message is safe to replay, and implementing recovery.

## DLQ Architecture

A typical backend architecture uses an SQS source queue, a worker service, and a DLQ.

```mermaid
flowchart TD
    P[Producer Service] --> Q[Source SQS Queue]
    Q --> W[Consumer Worker]
    W -->|Successful processing| DB[(PostgreSQL)]
    W -->|Processing failure| R[Message becomes visible after visibility timeout]
    R --> Q
    Q -->|Receive count exceeds threshold| DLQ[Dead Letter Queue]
    DLQ --> O[Operations and Investigation]
    O -->|Controlled redrive| Q
```

The message lifecycle is:

1. A producer publishes a message to the source queue.
2. A consumer receives the message.
3. The consumer processes the message and deletes it after successful completion.
4. If processing fails or the consumer does not delete the message, it becomes visible again after the visibility timeout.
5. SQS increments the message's receive count when it is received again.
6. When the message exceeds the configured `maxReceiveCount`, SQS moves it to the DLQ.
7. Operators inspect the failed message and determine whether it should be corrected, discarded, or replayed.

## DLQ Components and Configuration

| Component | Purpose |
|---|---|
| Source queue | Receives messages for normal processing |
| Dead Letter Queue | Stores messages that exceed the retry threshold |
| `RedrivePolicy` | Configures the DLQ destination and receive-count threshold on the source queue |
| `RedriveAllowPolicy` | Controls which source queues may use a DLQ |
| `ApproximateReceiveCount` | Indicates how many times a message has been received |
| Message retention | Determines how long messages remain available |
| Redrive task | Moves messages from a DLQ back to a source or another destination queue |

A DLQ must have the same queue type as its source queue:

- Standard source queue → Standard DLQ.
- FIFO source queue → FIFO DLQ.

A DLQ should normally be created in the same AWS account and Region as its source queue.

## Inspect Existing Queues

Before configuring a DLQ, identify the source queue and inspect its current configuration.

### List Queues

```bash
aws sqs list-queues \
    --queue-name-prefix orders \
    --region ap-south-1
```

The command returns queue URLs matching the specified prefix.

### Inspect Queue Attributes

```bash
aws sqs get-queue-attributes \
    --queue-url "$SOURCE_QUEUE_URL" \
    --attribute-names All \
    --region ap-south-1
```

Important attributes include:

| Attribute | Description |
|---|---|
| `QueueArn` | ARN of the queue |
| `RedrivePolicy` | DLQ destination and receive-count threshold |
| `RedriveAllowPolicy` | Controls which source queues can use this queue as a DLQ |
| `VisibilityTimeout` | Duration a received message remains invisible |
| `MessageRetentionPeriod` | Maximum message retention period |
| `ApproximateNumberOfMessages` | Approximate number of available messages |
| `ApproximateNumberOfMessagesNotVisible` | Approximate number of messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Approximate number of delayed messages |

To inspect only DLQ-related attributes:

```bash
aws sqs get-queue-attributes \
    --queue-url "$SOURCE_QUEUE_URL" \
    --attribute-names QueueArn RedrivePolicy RedriveAllowPolicy
```

### Retrieve Queue ARN

```bash
aws sqs get-queue-attributes \
    --queue-url "$SOURCE_QUEUE_URL" \
    --attribute-names QueueArn \
    --query 'Attributes.QueueArn' \
    --output text
```

The queue ARN is required when configuring a redrive policy.

## Create a Dead Letter Queue

Create the DLQ before configuring the source queue.

### Create a Standard DLQ

```bash
aws sqs create-queue \
    --queue-name orders-dlq \
    --attributes '{
        "MessageRetentionPeriod": "1209600",
        "ReceiveMessageWaitTimeSeconds": "20",
        "SqsManagedSseEnabled": "true"
    }' \
    --region ap-south-1
```

Configuration:

| Attribute | Value | Purpose |
|---|---:|---|
| `MessageRetentionPeriod` | `1209600` | Retain messages for 14 days |
| `ReceiveMessageWaitTimeSeconds` | `20` | Enable long polling |
| `SqsManagedSseEnabled` | `true` | Enable SQS-managed server-side encryption |

The maximum SQS message retention period is 14 days.

### Create a FIFO DLQ

FIFO queue names must end with `.fifo`.

```bash
aws sqs create-queue \
    --queue-name orders-dlq.fifo \
    --attributes '{
        "FifoQueue": "true",
        "ContentBasedDeduplication": "false",
        "MessageRetentionPeriod": "1209600",
        "ReceiveMessageWaitTimeSeconds": "20",
        "SqsManagedSseEnabled": "true"
    }' \
    --region ap-south-1
```

The FIFO DLQ must be configured as a FIFO queue when the source queue is FIFO.

Do not assume that moving failed messages to a FIFO DLQ preserves the original end-to-end ordering of related business events. A message removed from its original message group can affect the sequence observed by downstream consumers.

### Capture the DLQ URL

```bash
DLQ_URL=$(aws sqs create-queue \
    --queue-name orders-dlq \
    --query 'QueueUrl' \
    --output text \
    --region ap-south-1)

echo "$DLQ_URL"
```

Retrieve its ARN:

```bash
DLQ_ARN=$(aws sqs get-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attribute-names QueueArn \
    --query 'Attributes.QueueArn' \
    --output text \
    --region ap-south-1)

echo "$DLQ_ARN"
```

For production automation, prefer infrastructure outputs or explicit configuration over relying on shell variables from an interactive session.

## Configure the Source Queue Redrive Policy

The `RedrivePolicy` is configured on the source queue.

It defines:

- `deadLetterTargetArn`: ARN of the DLQ.
- `maxReceiveCount`: Maximum receive-count threshold before a message is moved to the DLQ.

### Create a Redrive Policy File

Create `redrive-policy.json`:

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:orders-dlq",
  "maxReceiveCount": 5
}
```

Replace the example ARN with the actual DLQ ARN.

### Apply the Redrive Policy

```bash
aws sqs set-queue-attributes \
    --queue-url "$SOURCE_QUEUE_URL" \
    --attributes file://redrive-policy.json \
    --region ap-south-1
```

SQS moves messages to the DLQ after their receive count exceeds the configured threshold.

The threshold is not a guarantee of exactly five application-level retries. It is based on SQS receive behavior, not the number of times application code explicitly catches an exception.

### Verify the Redrive Policy

```bash
aws sqs get-queue-attributes \
    --queue-url "$SOURCE_QUEUE_URL" \
    --attribute-names RedrivePolicy \
    --region ap-south-1
```

### Example Configuration

```json
{
  "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:123456789012:orders-dlq\",\"maxReceiveCount\":\"5\"}"
}
```

The CLI accepts the policy as a JSON-valued queue attribute. When using a JSON file with `file://`, provide the outer attributes object and encode the policy value as a JSON string when required by the CLI input format.

For example:

```json
{
  "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:123456789012:orders-dlq\",\"maxReceiveCount\":\"5\"}"
}
```

Keep the policy in version control and validate the ARN and queue type before applying it.

## Configure the DLQ Redrive Allow Policy

The `RedriveAllowPolicy` is configured on the DLQ. It determines which source queues are allowed to designate that queue as their dead-letter destination.

Supported values:

| Permission | Behavior |
|---|---|
| `allowAll` | Any source queue in the same account and Region can use the DLQ |
| `denyAll` | No source queue can use the DLQ |
| `byQueue` | Only explicitly listed source queue ARNs can use the DLQ |

When no redrive allow policy is configured, the default behavior is `allowAll`.

### Allow All Source Queues

```bash
aws sqs set-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attributes '{
        "RedriveAllowPolicy": "{\"redrivePermission\":\"allowAll\"}"
    }' \
    --region ap-south-1
```

Use this when the DLQ is intentionally shared by source queues in the same account and Region.

### Deny All Source Queues

```bash
aws sqs set-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attributes '{
        "RedriveAllowPolicy": "{\"redrivePermission\":\"denyAll\"}"
    }' \
    --region ap-south-1
```

This prevents source queues from configuring the DLQ as their destination.

### Allow Specific Source Queues

```bash
aws sqs set-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attributes '{
        "RedriveAllowPolicy": "{\"redrivePermission\":\"byQueue\",\"sourceQueueArns\":[\"arn:aws:sqs:ap-south-1:123456789012:orders\"]}"
    }' \
    --region ap-south-1
```

The `sourceQueueArns` list supports up to 10 source queue ARNs.

For a shared DLQ, `byQueue` provides a narrower configuration than `allowAll`.

### Verify the Allow Policy

```bash
aws sqs get-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attribute-names RedriveAllowPolicy \
    --region ap-south-1
```

## Receive and Inspect DLQ Messages

Inspecting failed messages is an important operational step before replaying them.

A DLQ message may contain:

- Invalid or incomplete application data.
- An unsupported schema version.
- A business validation failure.
- A downstream service error.
- A dependency timeout.
- A message that repeatedly triggered a consumer bug.

### Receive Messages

```bash
aws sqs receive-message \
    --queue-url "$DLQ_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 20 \
    --message-system-attribute-names All \
    --message-attribute-names All \
    --region ap-south-1
```

Important options:

| Option | Purpose |
|---|---|
| `--max-number-of-messages` | Maximum messages returned in one receive request, up to 10 |
| `--wait-time-seconds` | Long-poll duration, up to 20 seconds |
| `--message-system-attribute-names` | Retrieves system attributes such as receive count |
| `--message-attribute-names` | Retrieves custom message attributes |

### Inspect Receive Count

The `ApproximateReceiveCount` system attribute helps identify how many times a message has been received.

Example response:

```json
{
  "Messages": [
    {
      "MessageId": "example-message-id",
      "ReceiptHandle": "example-receipt-handle",
      "Body": "{\"order_id\": \"ORD-1001\", \"status\": \"created\"}",
      "Attributes": {
        "ApproximateReceiveCount": "5",
        "SentTimestamp": "1795000000000",
        "SenderId": "AIDAEXAMPLE"
      }
    }
  ]
}
```

Use receive count as diagnostic information, not as a definitive application retry counter.

### Inspect Messages Without Deleting Them

Receiving a message does not remove it from the DLQ. It becomes temporarily invisible according to the queue's visibility timeout.

For investigation, avoid deleting messages until the recovery or disposal decision is approved.

Repeatedly receiving messages without deleting them can increase their receive counts and make operational inspection harder.

## Delete Messages from a DLQ

Delete a message only when it has been reviewed and is intentionally being discarded or has been safely recovered through another process.

### Delete a Single Message

Use the `ReceiptHandle` returned by the latest receive operation.

```bash
aws sqs delete-message \
    --queue-url "$DLQ_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --region ap-south-1
```

A message ID cannot be used in place of a receipt handle.

### Delete Multiple Messages

Batch deletion supports up to 10 entries per request.

```bash
aws sqs delete-message-batch \
    --queue-url "$DLQ_URL" \
    --entries '[
        {
            "Id": "message-1",
            "ReceiptHandle": "receipt-handle-1"
        },
        {
            "Id": "message-2",
            "ReceiptHandle": "receipt-handle-2"
        }
    ]' \
    --region ap-south-1
```

Batch operations are not atomic. Inspect both `Successful` and `Failed` in the response.

For production recovery tooling, record the message IDs, deletion outcome, operator identity, and reason for disposal.

## Redrive Messages from a DLQ

Redrive moves messages from a DLQ to a destination queue. It is useful after the underlying processing problem has been fixed.

SQS supports managed message move tasks for controlled redrive.

### Start a Redrive Task

```bash
aws sqs start-message-move-task \
    --source-arn "$DLQ_ARN" \
    --destination-arn "$SOURCE_QUEUE_ARN" \
    --max-number-of-messages-per-second 100 \
    --region ap-south-1
```

The destination can be omitted when using the supported default destination behavior. Explicitly specifying the destination makes operational intent clearer.

The optional rate limit controls how quickly messages are moved. Choose a rate that the consumer fleet and downstream dependencies can handle.

The command returns a task handle that can be used to monitor the operation.

### Start a Redrive Task with the Default Destination

```bash
aws sqs start-message-move-task \
    --source-arn "$DLQ_ARN" \
    --max-number-of-messages-per-second 50 \
    --region ap-south-1
```

When no destination is supplied, SQS uses the source queue associated with the DLQ's redrive configuration.

Use this behavior only when the intended destination is unambiguous and the DLQ configuration has been verified.

### List Redrive Tasks

```bash
aws sqs list-message-move-tasks \
    --source-arn "$DLQ_ARN" \
    --max-results 10 \
    --region ap-south-1
```

Use the returned task information to inspect task status, progress, and failures.

### Cancel a Redrive Task

```bash
aws sqs cancel-message-move-task \
    --task-handle "$TASK_HANDLE" \
    --region ap-south-1
```

Cancellation stops an active move task. It does not roll back messages already moved to the destination queue.

### Redrive Operational Considerations

Before starting a redrive:

- Confirm the consumer bug or downstream failure has been fixed.
- Confirm the destination queue is healthy.
- Verify that consumers are idempotent.
- Select a conservative move rate.
- Ensure downstream services can handle the additional traffic.
- Monitor queue depth, processing latency, and error rates.
- Record the task handle and recovery window.

A redrive task is asynchronous. Do not assume that starting the task means all messages have been successfully moved.

## Manual DLQ Recovery

Managed redrive is generally preferable for bulk recovery. Manual recovery can be useful when messages require inspection, transformation, or selective replay.

A manual workflow is:

1. Receive a message from the DLQ.
2. Validate its payload and metadata.
3. Correct the underlying data or transform the payload if necessary.
4. Publish the corrected message to the destination queue.
5. Confirm the publish operation succeeded.
6. Delete the original DLQ message using its latest receipt handle.

Example:

```bash
aws sqs send-message \
    --queue-url "$SOURCE_QUEUE_URL" \
    --message-body '{"order_id":"ORD-1001","status":"created"}' \
    --region ap-south-1
```

After confirming the send operation succeeded:

```bash
aws sqs delete-message \
    --queue-url "$DLQ_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --region ap-south-1
```

### Manual Recovery Failure Scenario

A manual replay can produce duplicates:

1. The destination queue accepts the message.
2. The recovery process crashes before deleting the original DLQ message.
3. The original message becomes visible again.
4. An operator or recovery process republishes it.

This is why manual recovery requires idempotency and an auditable recovery process.

For business-critical messages, use a stable business identifier such as `order_id` or `event_id` to prevent duplicate side effects.

## DLQ Integration with Python and Boto3

A backend recovery utility can inspect DLQ messages and publish approved messages to a destination queue.

### Inspect DLQ Messages

```python
import boto3
from botocore.config import Config


def create_sqs_client():
    return boto3.client(
        "sqs",
        region_name="ap-south-1",
        config=Config(
            retries={
                "mode": "standard",
                "total_max_attempts": 5,
            },
            connect_timeout=5,
            read_timeout=30,
        ),
    )


def inspect_dlq(queue_url: str, limit: int = 10) -> list[dict]:
    if not 1 <= limit <= 10:
        raise ValueError("SQS receive limit must be between 1 and 10")

    sqs = create_sqs_client()

    response = sqs.receive_message(
        QueueUrl=queue_url,
        MaxNumberOfMessages=limit,
        WaitTimeSeconds=20,
        MessageSystemAttributeNames=["All"],
        MessageAttributeNames=["All"],
    )

    return response.get("Messages", [])
```

The returned messages remain in the queue. They are temporarily invisible until their visibility timeout expires or they are explicitly released.

### Publish a Corrected Message

```python
import json
import boto3


def publish_recovered_message(
    sqs: boto3.client,
    destination_queue_url: str,
    payload: dict,
) -> str:
    response = sqs.send_message(
        QueueUrl=destination_queue_url,
        MessageBody=json.dumps(payload),
    )

    return response["MessageId"]
```

For FIFO destinations, provide the required `MessageGroupId` and deduplication configuration.

### Important Recovery Design Considerations

A production recovery utility should include:

- Explicit approval before replaying messages.
- Schema validation before publishing.
- Idempotency based on stable business identifiers.
- Structured logs containing source message IDs and recovery task IDs.
- Bounded concurrency and rate limits.
- Retry handling for transient AWS API failures.
- Separate permissions for inspection, redrive, and deletion.
- Audit records for every replay or disposal decision.

Do not build a recovery tool that automatically republishes every DLQ message without validating the underlying failure.

## DLQ Retention and Message Expiration

DLQ retention determines how long failed messages remain available for investigation.

The maximum SQS message retention period is 14 days.

A DLQ should generally have a retention period long enough to support:

- Alert investigation.
- Incident response.
- Payload correction.
- Approval workflows.
- Controlled replay.
- Compliance and operational review requirements.

### Standard and FIFO Retention Behavior

The enqueue timestamp behaves differently when messages move to a DLQ.

| Queue type | Enqueue timestamp after movement to DLQ | Retention implication |
|---|---|---|
| Standard | Resets when the message moves to the DLQ | The DLQ retention period starts again |
| FIFO | Original enqueue timestamp is preserved | The original message age continues to count toward expiration |

For Standard queues, the original enqueue timestamp is not reset when the message is moved back from the DLQ to the source queue.

For FIFO queues, the original timestamp is preserved across movement. A message can therefore expire sooner than expected if it has already spent significant time in the source queue.

Do not assume that moving a message to a DLQ always gives it a fresh retention window.

## Monitoring DLQ Activity

A DLQ should be monitored continuously. A growing DLQ often indicates a processing defect, incompatible schema, dependency failure, or incorrect retry configuration.

### Important CloudWatch Metrics

| Metric | Namespace | Purpose |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | `AWS/SQS` | Messages available for processing or investigation |
| `ApproximateNumberOfMessagesNotVisible` | `AWS/SQS` | Messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | `AWS/SQS` | Messages delayed before becoming visible |
| `ApproximateAgeOfOldestMessage` | `AWS/SQS` | Approximate age of the oldest message |

### Retrieve DLQ Queue Metrics

```bash
aws cloudwatch get-metric-statistics \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders-dlq \
    --start-time 2026-11-21T00:00:00Z \
    --end-time 2026-11-22T00:00:00Z \
    --period 300 \
    --statistics Maximum \
    --region ap-south-1
```

Use an appropriate time range for the incident or monitoring window.

SQS queue metrics are approximate and may be delayed. Avoid treating a single metric sample as an exact inventory of messages.

### Create a DLQ Alarm

A basic alarm can notify the operations team when messages accumulate.

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name orders-dlq-messages-present \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=orders-dlq \
    --statistic Maximum \
    --period 300 \
    --evaluation-periods 1 \
    --datapoints-to-alarm 1 \
    --threshold 0 \
    --comparison-operator GreaterThanThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$SNS_ALERT_TOPIC_ARN" \
    --region ap-south-1
```

This alarm detects visible messages in the DLQ. For low-volume or business-critical systems, even one failed message may require investigation.

### Production Monitoring Strategy

Monitor both the source queue and DLQ.

| Signal | Operational interpretation |
|---|---|
| DLQ visible messages increasing | Failed messages are accumulating |
| Source queue depth increasing | Consumer throughput may be insufficient |
| Oldest message age increasing | Processing latency or backlog is growing |
| DLQ messages increasing after deployment | Possible regression in consumer code |
| Redrive task failures | Destination, permissions, or message movement issue |
| DLQ messages repeatedly reappearing | Recovery may be replaying messages that still fail |

A useful alert should include the queue name, AWS Region, environment, metric value, and a link to the operational runbook.

## IAM Permissions for DLQ Operations

Use IAM roles and least-privilege permissions for DLQ management.

Typical permissions include:

| Action | Purpose |
|---|---|
| `sqs:GetQueueAttributes` | Inspect queue configuration |
| `sqs:ReceiveMessage` | Read DLQ messages |
| `sqs:DeleteMessage` | Delete reviewed messages |
| `sqs:DeleteMessageBatch` | Batch deletion |
| `sqs:SetQueueAttributes` | Configure redrive policies |
| `sqs:StartMessageMoveTask` | Start managed redrive |
| `sqs:ListMessageMoveTasks` | Inspect redrive tasks |
| `sqs:CancelMessageMoveTask` | Cancel redrive tasks |
| `sqs:SendMessage` | Publish manually recovered messages |

An operational role that only inspects messages should not automatically receive permission to delete or replay them.

### Example IAM Policy

The following policy illustrates a recovery role with permissions scoped to specific queues.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "InspectDeadLetterQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:GetQueueAttributes",
        "sqs:ReceiveMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-dlq"
    },
    {
      "Sid": "ManageDeadLetterMessages",
      "Effect": "Allow",
      "Action": [
        "sqs:DeleteMessage",
        "sqs:DeleteMessageBatch"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-dlq"
    },
    {
      "Sid": "ReplayMessages",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders"
    },
    {
      "Sid": "ManageRedriveTasks",
      "Effect": "Allow",
      "Action": [
        "sqs:StartMessageMoveTask",
        "sqs:ListMessageMoveTasks",
        "sqs:CancelMessageMoveTask"
      ],
      "Resource": [
        "arn:aws:sqs:ap-south-1:123456789012:orders-dlq",
        "arn:aws:sqs:ap-south-1:123456789012:orders"
      ]
    }
  ]
}
```

Validate the exact IAM resource and action requirements for the intended redrive operation. Queue policies, IAM identity policies, and KMS key policies are separate authorization layers.

If the queues use customer-managed KMS keys, verify that the producer, consumer, and redrive identities have the required KMS permissions.

## DLQ Design for Backend Microservices

A DLQ should be designed around the failure characteristics of the application, not simply added as a default queue configuration.

Consider an order-processing service:

```mermaid
flowchart LR
    API[Order API] --> Q[Orders Queue]
    Q --> W[Order Worker]
    W --> DB[(PostgreSQL)]
    W --> PAY[Payment Service]
    W -->|Repeated failure| DLQ[Orders DLQ]
    DLQ --> AL[CloudWatch Alarm]
    AL --> OPS[Operations Team]
    OPS --> FIX[Fix or Correct Payload]
    FIX --> RD[Controlled Redrive]
    RD --> Q
```

### Separate Transient and Permanent Failures

Not every processing failure should result in repeated retries.

| Failure | Recommended handling |
|---|---|
| Temporary network timeout | Retry with bounded backoff |
| Database connection failure | Retry after dependency recovery |
| HTTP 429 from downstream service | Respect retry guidance and apply backoff |
| Invalid message schema | Quarantine or move to DLQ |
| Missing required business data | Investigate and correct before replay |
| Unsupported event version | Deploy compatible consumer or transform the event |
| Authentication or authorization failure | Alert and fix configuration rather than blindly retrying |

SQS redrive is based on message receive behavior. It does not understand application exception types.

For systems requiring differentiated retry strategies, implement explicit retry classification and use separate retry queues or application-level scheduling where appropriate.

### Idempotency Is Mandatory

A message may be processed more than once before it reaches the DLQ.

A consumer should use a stable event identifier to protect business operations.

Example PostgreSQL table:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A consumer can claim an event inside the same database transaction as its business updates:

```python
from uuid import UUID

from django.db import transaction
from django.utils import timezone

from orders.models import Order
from events.models import ProcessedEvent


@transaction.atomic
def process_order_event(event_id: UUID, order_id: UUID) -> None:
    event, created = ProcessedEvent.objects.get_or_create(
        event_id=event_id,
        defaults={"processed_at": timezone.now()},
    )

    if not created:
        return

    order = Order.objects.select_for_update().get(id=order_id)
    order.status = "processed"
    order.save(update_fields=["status"])
```

The unique constraint on `event_id` prevents concurrent workers from independently claiming the same event.

The event claim and business update must share the same database transaction. If processing fails, the transaction rolls back both changes.

After the transaction commits, the consumer can delete the SQS message using its latest receipt handle.

This protects against duplicate delivery and against a worker crashing after committing the database transaction but before deleting the message.

## DLQ Operational Best Practices

### Configure a Sensible Receive Threshold

A low `maxReceiveCount` can move messages to the DLQ during temporary dependency failures.

A high value can cause poison messages to consume worker capacity for too long.

Choose the threshold based on:

- Expected transient failure duration.
- Visibility timeout.
- Consumer processing duration.
- Retry and backoff strategy.
- Downstream service rate limits.
- Business tolerance for processing delay.

### Configure Visibility Timeout Correctly

The visibility timeout should exceed the normal processing duration, with enough margin for expected variation.

For long-running jobs, extend visibility using `ChangeMessageVisibility` or an appropriate heartbeat mechanism.

A message that becomes visible while the original worker is still processing can be received by another worker.

### Avoid Uncontrolled Redrive

Redriving thousands of failed messages into a source queue can overwhelm consumers and downstream dependencies.

Use a controlled redrive rate and monitor:

- Source queue depth.
- Consumer concurrency.
- Database connection utilization.
- Downstream API latency.
- Error rate.
- DLQ depth.

### Preserve Investigation Data

Keep useful message attributes and correlation identifiers.

Recommended message metadata includes:

- `event_id`
- `correlation_id`
- `trace_id`
- `event_type`
- `schema_version`
- `producer`
- `created_at`

Avoid putting secrets, credentials, or unnecessary personal data in message bodies or attributes.

### Separate Recovery Permissions

Use separate operational roles for:

- Inspecting failed messages.
- Deleting messages.
- Starting redrive tasks.
- Publishing corrected messages.
- Updating queue configuration.

Require approval for destructive or high-volume recovery operations.

### Maintain a Recovery Runbook

A production DLQ runbook should define:

1. How to identify the source queue.
2. How to inspect failed messages.
3. How to correlate failures with application logs and traces.
4. How to classify transient and permanent failures.
5. How to validate a fix.
6. How to approve and execute redrive.
7. How to monitor recovery.
8. How to document discarded messages.

## Common Mistakes and Pitfalls

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Creating a DLQ without configuring `RedrivePolicy` | Messages never move automatically | Configure and verify the source queue policy |
| Configuring the policy on the DLQ instead of the source queue | The source queue does not know its DLQ destination | Set `RedrivePolicy` on the source |
| Using a Standard DLQ for a FIFO source | Queue types are incompatible | Match source and DLQ types |
| Setting an excessively low receive threshold | Temporary failures can cause premature DLQ movement | Choose a threshold based on failure behavior |
| Treating receive count as application retry count | SQS receive behavior is not identical to business retry logic | Track application retries separately when required |
| Replaying messages before fixing the consumer | Messages fail again and return to the DLQ | Fix and validate the underlying problem first |
| Redriving at an excessive rate | Can overload consumers and dependencies | Apply a controlled rate |
| Deleting before confirming replay | Can permanently lose the failed message | Confirm destination acceptance before deleting |
| Ignoring idempotency | Redelivery can duplicate business side effects | Use stable event identifiers and transactional deduplication |
| Assuming cancellation rolls back redrive | Already moved messages remain in the destination | Treat cancellation as stopping future movement only |
| Ignoring FIFO ordering implications | Moving messages to a DLQ can affect related event sequences | Design recovery around message-group semantics |
| Giving every operator delete permissions | Increases risk of accidental message loss | Separate inspection and destructive permissions |

## Production Checklist

- [ ] Create a DLQ with the same queue type as its source.
- [ ] Configure an appropriate retention period.
- [ ] Set `RedrivePolicy` on the source queue.
- [ ] Set `RedriveAllowPolicy` on the DLQ where tighter source restrictions are required.
- [ ] Verify both policies after deployment.
- [ ] Choose `maxReceiveCount` based on processing and retry behavior.
- [ ] Configure visibility timeout for actual processing duration.
- [ ] Implement idempotent consumer operations.
- [ ] Include correlation and event identifiers in messages.
- [ ] Create CloudWatch alarms for DLQ message accumulation.
- [ ] Monitor source queue backlog and oldest message age.
- [ ] Restrict DLQ inspection, deletion, and redrive permissions.
- [ ] Validate downstream capacity before bulk redrive.
- [ ] Maintain an auditable recovery runbook.
- [ ] Test failure, redrive, duplicate delivery, and recovery scenarios before production rollout.

## Key Takeaways

- A DLQ isolates messages that exceed the source queue's configured receive-count threshold; it does not automatically resolve application failures.
- `RedrivePolicy` belongs to the source queue, while `RedriveAllowPolicy` belongs to the DLQ.
- Managed redrive tasks provide controlled recovery, but cancellation does not reverse messages already moved.
- Idempotency, visibility-timeout management, and controlled replay are essential to prevent duplicate business side effects and downstream overload.
- Monitor DLQ depth, oldest message age, and redrive activity, and maintain a documented recovery process.