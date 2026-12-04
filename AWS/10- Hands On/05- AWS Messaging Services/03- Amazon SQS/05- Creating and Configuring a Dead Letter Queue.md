# 05- Creating and Configuring a Dead Letter Queue

## Overview

Amazon SQS Dead Letter Queues (DLQs) provide a controlled mechanism for isolating messages that repeatedly fail processing. Instead of allowing problematic messages to circulate indefinitely in the source queue, SQS moves them to a separate queue after they exceed a configured receive threshold.

A DLQ helps backend systems:

- Prevent poison messages from repeatedly consuming worker capacity.
- Isolate processing failures for investigation.
- Preserve failed messages for controlled replay.
- Monitor application and integration failures.
- Protect healthy message processing from repeatedly failing events.

DLQs are particularly important in asynchronous microservice architectures where producers and consumers operate independently. A consumer may fail because of invalid payloads, unavailable dependencies, schema incompatibilities, application defects, or unexpected business conditions.

A DLQ does not automatically fix failed messages. It provides isolation and operational visibility so failures can be investigated and recovered safely.

## Dead Letter Queue Architecture

A DLQ is a separate SQS queue configured as the destination for messages that exceed the source queue's maximum receive count.

The source queue contains messages awaiting normal processing. The DLQ contains messages that have repeatedly been received but not successfully acknowledged.

```mermaid
flowchart TD
    P[Message Producer] --> Q[Source SQS Queue]
    Q --> C[Consumer Worker]
    C -->|Successful processing| D[Delete Message]
    C -->|Processing failure| R[Message becomes visible again]
    R --> Q
    Q -->|Receive count exceeds threshold| DLQ[Dead Letter Queue]
    DLQ --> A[Investigation and Alerting]
    A --> X[Fix underlying issue]
    X --> RP[Controlled Replay]
    RP --> Q
```

The main components are:

| Component | Responsibility |
|---|---|
| Producer | Publishes messages to the source queue |
| Source queue | Stores messages awaiting processing |
| Consumer | Receives and processes messages |
| Redrive policy | Defines when repeatedly received messages move to the DLQ |
| DLQ | Stores messages that exceed the receive threshold |
| Operator or recovery worker | Investigates and reprocesses failed messages |

A DLQ should normally be configured with the same queue type as its source queue:

- Standard source queue → Standard DLQ.
- FIFO source queue → FIFO DLQ.

## How SQS Dead Letter Queues Work

### Message Receive Count

SQS tracks how many times a message has been received using the `ApproximateReceiveCount` system attribute.

The count increases when a message is received. It does not indicate whether application processing actually started or completed.

For example:

1. A message arrives in the source queue.
2. Worker A receives it.
3. Processing fails.
4. Worker A does not delete the message.
5. Visibility timeout expires.
6. Worker B receives the message.
7. Processing fails again.
8. The receive count increases.
9. SQS moves the message to the DLQ when the redrive threshold is exceeded.

The consumer does not need to manually copy the message to the DLQ. SQS performs the transfer according to the configured redrive policy.

### Redrive Policy

A redrive policy defines two important properties:

| Property | Description |
|---|---|
| `deadLetterTargetArn` | ARN of the destination DLQ |
| `maxReceiveCount` | Maximum number of receives before the message is moved to the DLQ |

For example:

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:order-processing-dlq",
  "maxReceiveCount": "5"
}
```

With `maxReceiveCount` set to `5`, SQS moves a message after it has been received more times than the configured threshold without being successfully deleted.

The value should be greater than or equal to 1.

### Message Lifecycle with a DLQ

```mermaid
stateDiagram-v2
    [*] --> SourceQueue
    SourceQueue --> InFlight: ReceiveMessage
    InFlight --> Deleted: Successful processing and DeleteMessage
    InFlight --> SourceQueue: Visibility timeout expires
    SourceQueue --> InFlight: Receive again
    InFlight --> DLQ: Receive threshold exceeded
    DLQ --> Investigating: Operator reviews message
    Investigating --> Replayed: Controlled redrive
    Replayed --> SourceQueue
```

The DLQ is not a substitute for message retention or application-level retry logic. It is the final isolation mechanism after the configured receive threshold is reached.

## Standard Queue DLQs vs FIFO Queue DLQs

The source and destination queue types must match.

| Feature | Standard DLQ | FIFO DLQ |
|---|---|---|
| Source queue | Standard | FIFO |
| Ordering | Best effort | FIFO ordering within message groups |
| Duplicate delivery | Possible | Deduplication and ordering features apply, but consumers must still be idempotent |
| Queue naming | No `.fifo` suffix | Must end with `.fifo` |
| Typical use case | Independent event processing | Ordered business workflows |

### Standard Queue Considerations

Standard queues provide at-least-once delivery. A message may be delivered more than once, including after a consumer has successfully performed a business operation but failed before deleting the message.

Consumers must therefore be idempotent.

For Standard queues, the original enqueue timestamp is retained when a message moves to the DLQ. The DLQ's retention period is calculated from that original timestamp.

Configure the DLQ retention period longer than the source queue retention period to preserve failed messages for investigation.

### FIFO Queue Considerations

FIFO queues preserve ordering within a message group. Moving a message to a DLQ can affect the sequence of business operations.

For example, consider an account workflow:

```text
AccountCreated
    ↓
AddressUpdated
    ↓
PaymentProcessed
    ↓
AccountActivated
```

If `AddressUpdated` moves to the DLQ, subsequent messages in the same message group may proceed. Replaying the failed event later can violate the intended business sequence.

For FIFO workflows, evaluate whether moving a failed message to a DLQ is acceptable. Some workflows require stopping processing for the affected message group until the failure is resolved.

For FIFO queues, the enqueue timestamp resets when a message moves to the DLQ, so retention behavior differs from Standard queues.

## Create a Dead Letter Queue Using AWS CLI

The following example creates a DLQ and a source queue for an order-processing service.

### Configure AWS CLI

```bash
aws configure --profile development
```

Verify the active identity:

```bash
aws sts get-caller-identity \
    --profile development
```

Set the Region:

```bash
export AWS_REGION=ap-south-1
```

Define queue names:

```bash
export SOURCE_QUEUE_NAME=order-processing
export DLQ_NAME=order-processing-dlq
```

### Create the DLQ

Create a Standard queue:

```bash
aws sqs create-queue \
    --queue-name "$DLQ_NAME" \
    --attributes '{
      "MessageRetentionPeriod": "1209600",
      "ReceiveMessageWaitTimeSeconds": "20",
      "SqsManagedSseEnabled": "true"
    }' \
    --region "$AWS_REGION"
```

The configuration sets:

| Attribute | Value | Purpose |
|---|---:|---|
| `MessageRetentionPeriod` | 1,209,600 seconds | Retain messages for 14 days |
| `ReceiveMessageWaitTimeSeconds` | 20 seconds | Enable long polling |
| `SqsManagedSseEnabled` | `true` | Enable SQS-managed server-side encryption |

Capture the DLQ URL:

```bash
export DLQ_URL=$(
    aws sqs get-queue-url \
        --queue-name "$DLQ_NAME" \
        --region "$AWS_REGION" \
        --query 'QueueUrl' \
        --output text
)
```

Retrieve the DLQ ARN:

```bash
export DLQ_ARN=$(
    aws sqs get-queue-attributes \
        --queue-url "$DLQ_URL" \
        --attribute-names QueueArn \
        --region "$AWS_REGION" \
        --query 'Attributes.QueueArn' \
        --output text
)
```

The DLQ ARN is required when configuring the source queue's redrive policy.

### Create the Source Queue

```bash
aws sqs create-queue \
    --queue-name "$SOURCE_QUEUE_NAME" \
    --attributes '{
      "VisibilityTimeout": "120",
      "ReceiveMessageWaitTimeSeconds": "20",
      "MessageRetentionPeriod": "345600",
      "SqsManagedSseEnabled": "true"
    }' \
    --region "$AWS_REGION"
```

Capture its URL:

```bash
export SOURCE_QUEUE_URL=$(
    aws sqs get-queue-url \
        --queue-name "$SOURCE_QUEUE_NAME" \
        --region "$AWS_REGION" \
        --query 'QueueUrl' \
        --output text
)
```

The source queue has:

- A 120-second visibility timeout.
- A 20-second long-polling default.
- Four days of message retention.
- SQS-managed encryption.

### Configure the Redrive Policy

Create a policy file:

```bash
cat > redrive-policy.json <<EOF
{
  "deadLetterTargetArn": "$DLQ_ARN",
  "maxReceiveCount": "5"
}
EOF
```

Apply the policy:

```bash
aws sqs set-queue-attributes \
    --queue-url "$SOURCE_QUEUE_URL" \
    --attributes "RedrivePolicy=$(jq -c . redrive-policy.json)" \
    --region "$AWS_REGION"
```

The `jq` command generates compact JSON suitable for the AWS CLI attribute value.

Alternatively, construct the policy directly in Python or another deployment tool if `jq` is unavailable.

### Verify the Redrive Policy

```bash
aws sqs get-queue-attributes \
    --queue-url "$SOURCE_QUEUE_URL" \
    --attribute-names RedrivePolicy \
    --region "$AWS_REGION"
```

Expected structure:

```json
{
  "Attributes": {
    "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:123456789012:order-processing-dlq\",\"maxReceiveCount\":\"5\"}"
  }
}
```

The ARN in the response should match the actual DLQ ARN.

## Restrict Which Queues Can Use the DLQ

SQS supports a redrive allow policy on the DLQ. This policy controls which source queues are permitted to use it.

The supported permission modes are:

| Permission | Behavior |
|---|---|
| `allowAll` | Allows source queues in the same account and Region |
| `denyAll` | Prevents source queues from using the DLQ |
| `byQueue` | Allows only explicitly listed source queue ARNs |

For production systems, `byQueue` is useful when a DLQ must only accept messages from known source queues.

### Configure a Redrive Allow Policy

Create a policy:

```json
{
  "redrivePermission": "byQueue",
  "sourceQueueArns": [
    "arn:aws:sqs:ap-south-1:123456789012:order-processing"
  ]
}
```

Apply it:

```bash
aws sqs set-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attributes file://redrive-allow-policy.json \
    --region "$AWS_REGION"
```

Verify:

```bash
aws sqs get-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attribute-names RedriveAllowPolicy \
    --region "$AWS_REGION"
```

The `sourceQueueArns` list supports up to 10 source queue ARNs. Use `allowAll` when a larger set of source queues legitimately shares a DLQ and the broader permission is intentional.

## Configure DLQs with Boto3

Boto3 can create queues, retrieve their ARNs, and configure redrive policies programmatically.

### Create the DLQ and Source Queue

```python
import json

import boto3

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1",
)

dlq_response = sqs.create_queue(
    QueueName="order-processing-dlq",
    Attributes={
        "MessageRetentionPeriod": "1209600",
        "ReceiveMessageWaitTimeSeconds": "20",
        "SqsManagedSseEnabled": "true",
    },
)

dlq_url = dlq_response["QueueUrl"]

dlq_attributes = sqs.get_queue_attributes(
    QueueUrl=dlq_url,
    AttributeNames=["QueueArn"],
)

dlq_arn = dlq_attributes["Attributes"]["QueueArn"]

source_response = sqs.create_queue(
    QueueName="order-processing",
    Attributes={
        "VisibilityTimeout": "120",
        "ReceiveMessageWaitTimeSeconds": "20",
        "MessageRetentionPeriod": "345600",
        "SqsManagedSseEnabled": "true",
    },
)

source_queue_url = source_response["QueueUrl"]

redrive_policy = {
    "deadLetterTargetArn": dlq_arn,
    "maxReceiveCount": "5",
}

sqs.set_queue_attributes(
    QueueUrl=source_queue_url,
    Attributes={
        "RedrivePolicy": json.dumps(redrive_policy),
    },
)

print("Source queue:", source_queue_url)
print("DLQ:", dlq_url)
```

### Configure the Redrive Allow Policy with Boto3

```python
source_queue_attributes = sqs.get_queue_attributes(
    QueueUrl=source_queue_url,
    AttributeNames=["QueueArn"],
)

source_queue_arn = source_queue_attributes["Attributes"]["QueueArn"]

sqs.set_queue_attributes(
    QueueUrl=dlq_url,
    Attributes={
        "RedriveAllowPolicy": json.dumps({
            "redrivePermission": "byQueue",
            "sourceQueueArns": [source_queue_arn],
        }),
    },
)
```

In production, queue creation and configuration should normally be managed through infrastructure as code rather than performed dynamically by application workers.

## Implementing a DLQ-Aware Consumer

A consumer should not manually move every failed message to the DLQ.

The standard approach is:

1. Receive a message.
2. Attempt processing.
3. Delete it after successful durable processing.
4. Leave it undeleted after a retryable failure.
5. Allow visibility timeout and SQS redrive policy to control subsequent attempts.

### Python Consumer Example

```python
import json
import logging
from decimal import Decimal, InvalidOperation

import boto3
from botocore.config import Config

logger = logging.getLogger(__name__)

QUEUE_URL = "https://sqs.ap-south-1.amazonaws.com/123456789012/order-processing"

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1",
    config=Config(
        connect_timeout=5,
        read_timeout=30,
        retries={
            "mode": "standard",
            "total_max_attempts": 5,
        },
    ),
)


def validate_order_event(payload: dict) -> dict:
    required_fields = {
        "event_id",
        "order_id",
        "total_amount",
    }

    missing = required_fields - payload.keys()

    if missing:
        raise ValueError(f"Missing fields: {sorted(missing)}")

    try:
        amount = Decimal(str(payload["total_amount"]))
    except InvalidOperation as exc:
        raise ValueError("Invalid total_amount") from exc

    if not amount.is_finite() or amount < 0:
        raise ValueError("total_amount must be finite and non-negative")

    return {
        **payload,
        "total_amount": amount,
    }


def process_order_event(event: dict) -> None:
    """
    Perform an idempotent business operation.

    Persist the event ID and business changes atomically in the
    application's database.
    """
    logger.info(
        "Processing order",
        extra={
            "event_id": event["event_id"],
            "order_id": event["order_id"],
        },
    )


def process_message(message: dict) -> None:
    payload = json.loads(message["Body"])
    event = validate_order_event(payload)

    process_order_event(event)

    sqs.delete_message(
        QueueUrl=QUEUE_URL,
        ReceiptHandle=message["ReceiptHandle"],
    )


def consume() -> None:
    while True:
        response = sqs.receive_message(
            QueueUrl=QUEUE_URL,
            MaxNumberOfMessages=10,
            WaitTimeSeconds=20,
            VisibilityTimeout=120,
            MessageSystemAttributeNames=[
                "ApproximateReceiveCount",
                "SentTimestamp",
            ],
        )

        for message in response.get("Messages", []):
            receive_count = int(
                message["Attributes"]["ApproximateReceiveCount"]
            )

            try:
                process_message(message)

            except (json.JSONDecodeError, ValueError):
                logger.exception(
                    "Message validation or deserialization failed",
                    extra={
                        "message_id": message["MessageId"],
                        "receive_count": receive_count,
                    },
                )

            except Exception:
                logger.exception(
                    "Message processing failed",
                    extra={
                        "message_id": message["MessageId"],
                        "receive_count": receive_count,
                    },
                )


if __name__ == "__main__":
    consume()
```

This is a baseline consumer. Production workers should also implement graceful shutdown, bounded concurrency, structured metrics, and explicit handling of permanent versus transient failures.

The example intentionally does not delete failed messages. They become visible again after the visibility timeout and are eventually moved to the DLQ according to the redrive policy.

### Idempotency Is Mandatory

A consumer can complete its database transaction and then crash before calling `DeleteMessage`.

When the message becomes visible again, another consumer can receive it.

A reliable design uses an idempotency key, such as `event_id`, and records processing completion atomically with the business operation.

For PostgreSQL:

```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A transaction can insert the event identifier and apply business changes only when the event has not already been processed.

```python
from django.db import transaction


def process_event_idempotently(event: dict) -> bool:
    with transaction.atomic():
        _, created = ProcessedEvent.objects.get_or_create(
            event_id=event["event_id"],
        )

        if not created:
            return False

        apply_order_business_changes(event)

    return True
```

The business operation and idempotency record must use the same database transaction. The example assumes `apply_order_business_changes` performs database operations within that transaction.

For external side effects, such as payment gateways or third-party APIs, use their idempotency mechanisms where available. A local database transaction cannot atomically commit an external HTTP request.

## Inspect Messages in a DLQ

When messages arrive in a DLQ, operators should inspect them before replaying or deleting them.

### Get DLQ Attributes

```bash
aws sqs get-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attribute-names All \
    --region "$AWS_REGION"
```

Important attributes include:

- `ApproximateNumberOfMessages`.
- `ApproximateNumberOfMessagesNotVisible`.
- `MessageRetentionPeriod`.
- `RedriveAllowPolicy`.
- `QueueArn`.

### Receive DLQ Messages

```bash
aws sqs receive-message \
    --queue-url "$DLQ_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 20 \
    --visibility-timeout 120 \
    --message-system-attribute-names All \
    --region "$AWS_REGION"
```

Inspect the returned fields:

| Field | Purpose |
|---|---|
| `MessageId` | Identifies the SQS message |
| `Body` | Contains the application payload |
| `ReceiptHandle` | Required for delete and visibility operations |
| `ApproximateReceiveCount` | Number of times the message has been received |
| `SentTimestamp` | Timestamp associated with the message |
| `MessageAttributes` | Application-defined message metadata |

Avoid printing sensitive payloads directly to shared terminal logs. Use redacted inspection tools or restricted operational environments.

### Delete a DLQ Message

Delete a message only after confirming that it is no longer needed.

```bash
aws sqs delete-message \
    --queue-url "$DLQ_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --region "$AWS_REGION"
```

The receipt handle must belong to the latest receive operation for that message.

## Redrive Messages from a DLQ

After fixing the underlying issue, messages can be moved from the DLQ back to a source queue.

SQS supports the `StartMessageMoveTask` API for managed DLQ redrive.

This is generally preferable to writing a custom receive-and-send loop for large-scale redrive operations.

### Start a Redrive Task

```bash
aws sqs start-message-move-task \
    --source-arn "$DLQ_ARN" \
    --destination-arn "$SOURCE_QUEUE_ARN" \
    --max-number-of-messages-per-second 10 \
    --region "$AWS_REGION"
```

The destination ARN is the ARN of the source queue.

The operation returns a task handle and status information.

### Inspect a Redrive Task

```bash
aws sqs list-message-move-tasks \
    --source-arn "$DLQ_ARN" \
    --max-results 10 \
    --region "$AWS_REGION"
```

A task can have statuses such as:

- `RUNNING`
- `COMPLETED`
- `CANCELLING`
- `CANCELLED`
- `FAILED`

The task response includes operational information such as the approximate number of messages moved and the configured movement rate.

### Cancel a Redrive Task

If replay causes unexpected failures or downstream overload, cancel the task:

```bash
aws sqs cancel-message-move-task \
    --task-handle "$TASK_HANDLE" \
    --region "$AWS_REGION"
```

A cancellation does not reverse messages that have already been moved.

### Redrive Rate

The redrive rate controls how quickly messages are moved from the DLQ.

Use a conservative rate when:

- The source queue is already processing a backlog.
- Consumers have limited database capacity.
- Downstream APIs enforce rate limits.
- The original failure involved resource exhaustion.
- Replayed messages can trigger expensive business operations.

A high redrive rate can recreate the same overload that caused the original failures.

### Boto3 Redrive

```python
response = sqs.start_message_move_task(
    SourceArn=dlq_arn,
    DestinationArn=source_queue_arn,
    MaxNumberOfMessagesPerSecond=10,
)

task_handle = response["TaskHandle"]

print("Redrive task started:", task_handle)
```

Inspect the task:

```python
tasks = sqs.list_message_move_tasks(
    SourceArn=dlq_arn,
    MaxResults=10,
)

for task in tasks.get("Results", []):
    print({
        "status": task.get("Status"),
        "approximate_number_of_messages_moved": (
            task.get("ApproximateNumberOfMessagesMoved")
        ),
        "approximate_number_of_messages_to_move": (
            task.get("ApproximateNumberOfMessagesToMove")
        ),
    })
```

The caller needs the relevant SQS permissions for starting, inspecting, and cancelling redrive tasks.

For customer-managed KMS encryption, verify that the principals and SQS service have the required KMS permissions for the source and destination queues.

## Manual Redrive and Custom Recovery

Managed redrive is appropriate for normal SQS DLQ recovery. A custom recovery process may be needed when messages require transformation, selective replay, or business-level validation.

A controlled recovery worker can:

1. Receive a message from the DLQ.
2. Validate its schema.
3. Check whether the business operation has already completed.
4. Correct or transform the payload if explicitly authorized.
5. Publish it to the intended destination.
6. Delete the original DLQ message only after successful publication.

A simplified Python example:

```python
import boto3

sqs = boto3.client("sqs", region_name="ap-south-1")

DLQ_URL = "https://sqs.ap-south-1.amazonaws.com/123456789012/order-processing-dlq"
SOURCE_QUEUE_URL = "https://sqs.ap-south-1.amazonaws.com/123456789012/order-processing"


def replay_one_message() -> bool:
    response = sqs.receive_message(
        QueueUrl=DLQ_URL,
        MaxNumberOfMessages=1,
        WaitTimeSeconds=10,
        VisibilityTimeout=120,
    )

    messages = response.get("Messages", [])

    if not messages:
        return False

    message = messages[0]

    sqs.send_message(
        QueueUrl=SOURCE_QUEUE_URL,
        MessageBody=message["Body"],
        MessageAttributes=message.get("MessageAttributes", {}),
    )

    sqs.delete_message(
        QueueUrl=DLQ_URL,
        ReceiptHandle=message["ReceiptHandle"],
    )

    return True
```

This is a simplified Standard-queue example, not a transactional replay mechanism.

There is a failure window between publishing to the source queue and deleting the DLQ message. If the worker crashes in that window, the same message may be published again.

A production recovery worker should therefore:

- Preserve the original business event identifier.
- Use idempotent consumers.
- Record replay attempts and outcomes.
- Support filtering and validation.
- Apply rate limits.
- Avoid changing payloads without an auditable transformation.
- Use FIFO-specific message group and deduplication identifiers when replaying FIFO messages.

For FIFO queues, a custom replay implementation must explicitly preserve the required ordering and message-group semantics.

## Terraform Configuration

Infrastructure as code should define the source queue, DLQ, redrive policy, and security settings.

```hcl
resource "aws_sqs_queue" "order_processing_dlq" {
  name = "order-processing-dlq"

  message_retention_seconds = 1209600

  receive_wait_time_seconds = 20

  sqs_managed_sse_enabled = true
}

resource "aws_sqs_queue" "order_processing" {
  name = "order-processing"

  visibility_timeout_seconds = 120
  receive_wait_time_seconds  = 20
  message_retention_seconds  = 345600

  sqs_managed_sse_enabled = true

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.order_processing_dlq.arn
    maxReceiveCount     = 5
  })
}

resource "aws_sqs_queue_redrive_allow_policy" "order_processing_dlq" {
  queue_url = aws_sqs_queue.order_processing_dlq.id

  redrive_allow_policy = jsonencode({
    redrivePermission = "byQueue"
    sourceQueueArns = [
      aws_sqs_queue.order_processing.arn
    ]
  })
}
```

This configuration:

- Creates a Standard DLQ.
- Creates the source queue.
- Configures the redrive threshold.
- Restricts the DLQ to the specified source queue.
- Enables SQS-managed encryption.

The `aws_sqs_queue_redrive_allow_policy` resource manages the DLQ's redrive allow policy independently of the source queue's redrive policy.

Validate and deploy:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

For production environments, consider adding:

- Queue resource policies.
- Customer-managed KMS keys where required.
- CloudWatch alarms for DLQ depth.
- Appropriate IAM permissions.
- Separate queues for independent failure domains.
- Retention settings based on recovery objectives.

## Monitoring and Alerting

A DLQ should never become an unmonitored storage location.

Messages entering a DLQ are an operational signal that a consumer is failing or a message is incompatible with the processing system.

### Important CloudWatch Metrics

| Metric | Description | Operational Use |
|---|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available in the DLQ | Detect failed messages |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight | Detect active DLQ inspection or recovery |
| `ApproximateAgeOfOldestMessage` | Age of the oldest available message | Detect delayed investigation |
| `NumberOfMessagesSent` | Messages sent to the queue | Observe queue activity |
| `NumberOfMessagesReceived` | Messages received from the queue | Observe inspection and replay activity |
| `NumberOfMessagesDeleted` | Messages deleted from the queue | Observe cleanup and recovery activity |

SQS metrics are approximate. Combine them with application-level logs and tracing.

### Create a DLQ Alarm

An alarm should notify operators when at least one message becomes visible in the DLQ.

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name order-processing-dlq-not-empty \
    --namespace AWS/SQS \
    --metric-name ApproximateNumberOfMessagesVisible \
    --dimensions Name=QueueName,Value=order-processing-dlq \
    --statistic Maximum \
    --period 60 \
    --evaluation-periods 1 \
    --datapoints-to-alarm 1 \
    --threshold 1 \
    --comparison-operator GreaterThanOrEqualToThreshold \
    --treat-missing-data notBreaching \
    --alarm-actions "$ALARM_SNS_TOPIC_ARN" \
    --region "$AWS_REGION"
```

The SNS topic ARN should reference an existing notification topic with an appropriate subscription.

For production systems, consider additional alarms for:

- Increasing DLQ message count.
- Oldest DLQ message exceeding the investigation SLA.
- Source queue backlog growth.
- Consumer processing failures.
- Repeated visibility extensions.
- Redrive task failures.

### Application-Level DLQ Logging

Include useful diagnostic fields in structured logs:

```python
logger.error(
    "Order message processing failed",
    extra={
        "message_id": message["MessageId"],
        "event_id": event_id,
        "receive_count": receive_count,
        "queue_name": "order-processing",
        "error_type": type(exc).__name__,
    },
)
```

Avoid logging credentials, payment details, access tokens, or complete sensitive payloads.

### Operational Metrics

Useful application-level metrics include:

- Messages processed successfully.
- Processing failures by exception type.
- Messages moved to the DLQ.
- Duplicate event detections.
- Replay attempts.
- Replay success and failure counts.
- Time between DLQ arrival and recovery.
- Business operations recovered successfully.

A DLQ count alone does not explain the root cause. Correlate messages with application logs, event identifiers, deployment versions, and distributed traces.

## Security Considerations

DLQs frequently contain malformed or sensitive business payloads. Treat them as operational data stores with the same security expectations as source queues.

### IAM Permissions

A consumer should have only the permissions required for normal message processing.

Example policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumeSourceQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:ChangeMessageVisibility",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:order-processing"
    }
  ]
}
```

DLQ inspection and redrive should use separate operational permissions where practical.

Avoid granting every application worker permission to inspect, purge, or redrive DLQ messages.

### Encryption

Use SQS-managed encryption or customer-managed KMS keys according to the data classification and compliance requirements.

For customer-managed keys, verify the required KMS key policies and IAM permissions for message producers, consumers, and redrive operations.

### Data Protection

- Restrict DLQ access to authorized operators and recovery services.
- Apply appropriate retention periods.
- Redact sensitive data from logs and dashboards.
- Audit message inspection and replay operations.
- Avoid using public or shared DLQs for unrelated business domains.
- Apply queue policies that restrict access to intended principals.

### Operational Separation

Separate normal consumer permissions from recovery permissions.

A useful permission model is:

| Principal | Typical Permissions |
|---|---|
| Producer | `sqs:SendMessage` on source queue |
| Consumer | Receive, delete, and visibility operations on source queue |
| Monitoring role | Read queue attributes and CloudWatch metrics |
| Recovery operator | Inspect DLQ and initiate approved redrive |
| Infrastructure deployment role | Create queues and configure policies |

## High Availability and Disaster Recovery

A DLQ is part of the recovery architecture, but it does not replace backups, replication, or disaster recovery planning.

Consider:

- Retention periods long enough for investigation and recovery.
- DLQ alarms and operational ownership.
- Idempotent message processing.
- Tested redrive procedures.
- Infrastructure definitions that can recreate queues.
- Recovery of dependent databases and external systems.
- Regional recovery requirements.
- Replay rate limits to protect downstream services.

SQS queues are regional resources. A regional outage may require a separate recovery strategy for application state and messages.

Do not assume that creating a DLQ automatically replicates messages to another Region.

For critical workflows, document the relationship between source queue, DLQ, business database, and any external systems that must be reconciled during recovery.

## Cost Considerations

DLQs add storage and operational costs, but they can reduce the impact of repeated processing failures.

Important cost factors include:

- SQS requests for message receives, sends, and deletes.
- Long polling behavior.
- Message retention duration.
- Redrive operations.
- CloudWatch metrics, dashboards, and alarms.
- KMS requests when using customer-managed encryption.

Use long polling for DLQ inspection workers to reduce unnecessary empty receives.

Avoid repeatedly polling a DLQ with short polling when no messages are present.

Retention should be long enough for investigation but not unnecessarily long. Establish a retention and cleanup policy that meets operational and compliance requirements.

## Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Messages never reach the DLQ | Redrive policy missing or incorrect | Inspect source queue `RedrivePolicy` |
| Messages reach DLQ too quickly | `maxReceiveCount` too low | Review retry threshold and transient failure patterns |
| Messages remain in source queue | Consumer repeatedly receives or processing is slow | Inspect visibility timeout and worker logs |
| DLQ cannot be configured as destination | Queue types do not match | Use Standard-to-Standard or FIFO-to-FIFO |
| Redrive task fails | Missing permissions, incompatible destination, or KMS access issue | Inspect task status and IAM/KMS policies |
| Messages are duplicated after replay | Replay operation is not idempotent | Preserve event IDs and use idempotent processing |
| DLQ is growing continuously | Underlying consumer failure remains unresolved | Investigate application errors and dependency health |
| Replayed messages overload consumers | Redrive rate is too high | Reduce replay rate and monitor downstream capacity |
| DLQ messages expire unexpectedly | Retention period is too short | Increase retention according to recovery requirements |
| FIFO workflow becomes inconsistent | Failed event removed from its message group | Review ordering and recovery requirements |

### Inspect the Source Queue Configuration

```bash
aws sqs get-queue-attributes \
    --queue-url "$SOURCE_QUEUE_URL" \
    --attribute-names \
        QueueArn \
        RedrivePolicy \
        VisibilityTimeout \
        MessageRetentionPeriod \
    --region "$AWS_REGION"
```

### Inspect the DLQ Configuration

```bash
aws sqs get-queue-attributes \
    --queue-url "$DLQ_URL" \
    --attribute-names \
        QueueArn \
        RedriveAllowPolicy \
        MessageRetentionPeriod \
        ApproximateNumberOfMessages \
    --region "$AWS_REGION"
```

### Inspect Redrive Task Failures

```bash
aws sqs list-message-move-tasks \
    --source-arn "$DLQ_ARN" \
    --max-results 10 \
    --region "$AWS_REGION"
```

Review the task status and failure details before attempting another replay.

## Production Best Practices

### Queue Design

- Use separate DLQs for independent business workflows and failure domains.
- Match source and DLQ queue types.
- Configure explicit redrive allow policies when source queues should be restricted.
- Set DLQ retention longer than source retention for Standard queues.
- Keep queue configuration in infrastructure as code.

### Consumer Design

- Implement idempotent business operations.
- Delete messages only after durable processing succeeds.
- Distinguish transient failures from permanent validation failures.
- Use bounded retries and DLQs to prevent endless processing loops.
- Log event identifiers and receive counts.
- Avoid logging sensitive message contents.

### Recovery Design

- Define an owner for every DLQ.
- Establish alerts for messages entering a DLQ.
- Document investigation and replay procedures.
- Fix the underlying issue before replaying messages.
- Use conservative redrive rates.
- Record replay decisions and outcomes.
- Test recovery procedures in non-production environments.

### Operational Checklist

- [ ] Source queue and DLQ have matching queue types.
- [ ] Source queue has a valid redrive policy.
- [ ] `maxReceiveCount` reflects the expected retry behavior.
- [ ] DLQ retention meets investigation and recovery requirements.
- [ ] Redrive allow policy restricts unintended source queues.
- [ ] Consumers use idempotency keys.
- [ ] Messages are deleted only after durable processing.
- [ ] DLQ depth and message age are monitored.
- [ ] Operators have documented inspection and replay procedures.
- [ ] Redrive operations are rate-limited and audited.
- [ ] IAM and KMS permissions are tested.
- [ ] Recovery procedures are exercised periodically.

## Interview Questions

### What is a Dead Letter Queue in Amazon SQS?

A DLQ is a separate queue that stores messages that repeatedly fail processing in a source queue. SQS moves messages to the DLQ according to the source queue's redrive policy.

### What is `maxReceiveCount`?

It defines the receive threshold in a redrive policy. When a message exceeds the configured receive count without successful deletion, SQS moves it to the DLQ.

### Does the consumer need to manually send failed messages to the DLQ?

No. SQS handles movement based on the configured redrive policy. The consumer normally leaves failed messages undeleted so they can be retried.

### What happens when a consumer crashes after receiving a message?

The message remains invisible until its visibility timeout expires. It then becomes available for another receive attempt. Repeated failures can eventually move it to the DLQ.

### Why should a DLQ retention period be longer than source queue retention?

For Standard queues, the original enqueue timestamp is retained when a message moves to a DLQ. A longer DLQ retention period provides more time for investigation and recovery.

### Can a Standard queue use a FIFO DLQ?

No. Source and DLQ queue types must match.

### What is the difference between a redrive policy and a redrive allow policy?

A redrive policy belongs to the source queue and defines the DLQ destination and receive threshold. A redrive allow policy belongs to the DLQ and controls which source queues can use it.

### How do you replay messages from a DLQ?

Use the SQS managed redrive API, such as `StartMessageMoveTask`, after fixing the underlying failure. For custom recovery, use a controlled worker that validates and republishes messages while preserving idempotency and required ordering.

### Why is idempotency important when using a DLQ?

Messages can be delivered more than once, and a consumer can fail after completing a business operation but before deleting the message. Idempotency prevents duplicate business side effects.

### Should every failed message immediately go to a DLQ?

Not necessarily. Transient failures may recover through a small number of retries. The receive threshold should balance recovery opportunities against repeated processing overhead.

### Does a DLQ guarantee message recovery?

No. It preserves failed messages for investigation and controlled recovery, subject to queue retention and permissions. Operators must still diagnose the failure and execute an appropriate recovery procedure.

## Key Takeaways

- A DLQ isolates messages that repeatedly fail processing according to the source queue's redrive policy.
- Configure matching queue types, an appropriate `maxReceiveCount`, and sufficient DLQ retention.
- Consumers must use idempotency and delete messages only after durable business processing succeeds.
- Investigate and fix the underlying failure before replaying messages; use controlled redrive rates to protect downstream systems.
- Monitor DLQ depth and message age, restrict operational permissions, and test recovery procedures regularly.