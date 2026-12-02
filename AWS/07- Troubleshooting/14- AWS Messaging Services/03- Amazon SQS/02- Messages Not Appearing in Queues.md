# 02- Messages Not Appearing in Queues

## Overview

Amazon Simple Queue Service (SQS) messages may appear to be missing even when producers report successful publishing. In most cases, the messages are not actually lost. They may be delayed, invisible, consumed by another worker, routed to a different queue, or moved to a dead-letter queue (DLQ).

Troubleshooting requires examining the complete message lifecycle:

- Producer publishing.
- Queue configuration.
- Message availability and visibility.
- Consumer activity.
- Dead-letter queue behavior.
- Message retention and expiration.

A successful `SendMessage` response confirms that SQS accepted the message. It does not guarantee that the message remains visible until a particular consumer retrieves it.

## SQS Message Lifecycle

SQS manages messages through different states depending on queue configuration and consumer activity.

```mermaid
stateDiagram-v2
    [*] --> Available: SendMessage
    Available --> InFlight: ReceiveMessage
    InFlight --> Deleted: DeleteMessage
    InFlight --> Available: Visibility timeout expires
    Available --> DLQ: Redrive policy threshold reached
    Available --> Expired: Retention period expires
    InFlight --> DLQ: Redrive policy threshold reached
    Deleted --> [*]
    DLQ --> [*]
    Expired --> [*]
```

A message can be accepted successfully but become unavailable to a consumer because another consumer has already received it.

### Important Message States

| State | Description | Visibility |
|---|---|---|
| Available | Message is waiting for a consumer. | Visible |
| In flight | Message has been received but not deleted. | Temporarily invisible |
| Delayed | Message is waiting for its delivery delay to expire. | Not visible |
| Deleted | Consumer successfully deleted the message. | Unavailable |
| In DLQ | Message was moved to a configured dead-letter queue. | Available in DLQ |
| Expired | Message exceeded the queue retention period. | Permanently unavailable |

## Troubleshooting Workflow

Use this sequence to identify where the message lifecycle is breaking.

```mermaid
flowchart TD
    A["Message not visible in queue"] --> B["Verify queue URL and Region"]
    B --> C["Verify producer SendMessage response"]
    C --> D{"Correct queue?"}
    D -->|No| E["Correct queue configuration"]
    D -->|Yes| F["Inspect queue attributes"]
    F --> G["Check delay and retention"]
    G --> H["Inspect visible and in-flight messages"]
    H --> I["Check consumer activity"]
    I --> J["Inspect DLQ and redrive policy"]
    J --> K["Review application and CloudWatch logs"]
    K --> L["Identify lifecycle failure"]
```

Recommended investigation order:

1. Confirm the producer sends to the intended queue.
2. Verify the AWS account and Region.
3. Inspect the `SendMessage` response.
4. Check queue delay and message retention settings.
5. Inspect visible, in-flight, and delayed message metrics.
6. Check whether consumers are receiving or deleting messages.
7. Inspect the dead-letter queue.
8. Review application logs and CloudTrail where relevant.

## Incorrect Queue URL or Region

One of the most common causes is publishing to a different queue than the one being inspected.

SQS APIs generally operate on queue URLs rather than queue ARNs.

### Verify Queue URL

```bash
aws sqs get-queue-url \
  --queue-name orders-queue \
  --region ap-south-1
```

Example response:

```json
{
  "QueueUrl": "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue"
}
```

### Verify AWS Identity

```bash
aws sts get-caller-identity
```

### List Queues

```bash
aws sqs list-queues \
  --region ap-south-1
```

Compare the following values:

| Configuration | Expected |
|---|---|
| AWS account | Account owning the intended queue |
| Region | Region where the queue exists |
| Queue name | Exact queue name |
| Queue URL | URL returned by SQS |
| Application environment | Development, staging, or production |

A queue with the same name can exist in multiple AWS accounts or Regions. Never assume that matching queue names identify the same resource.

## Producer Publishing Failures

A producer may report that a message was sent even when the application is using an incorrect queue URL or interpreting the response incorrectly.

### Verify SendMessage Response

```bash
aws sqs send-message \
  --queue-url <queue-url> \
  --message-body '{"event_id":"evt-10001","event_type":"order.created"}' \
  --region ap-south-1
```

Example response:

```json
{
  "MD5OfMessageBody": "example-md5-value",
  "MessageId": "example-message-id"
}
```

A successful response confirms that SQS accepted the message.

It does not confirm that:

- A consumer received it.
- The message is currently visible.
- The message was processed successfully.
- The message was not subsequently deleted.
- The message was not moved to a DLQ.

### Python Producer Verification

```python
import json
import boto3
from botocore.exceptions import ClientError


sqs = boto3.client("sqs", region_name="ap-south-1")


def publish_order_event(
    queue_url: str,
    event: dict,
) -> str:
    try:
        response = sqs.send_message(
            QueueUrl=queue_url,
            MessageBody=json.dumps(event),
        )

        return response["MessageId"]

    except ClientError:
        raise
```

Log the returned message ID and application event ID. These identifiers help correlate producer activity with downstream processing logs.

Avoid logging sensitive message bodies.

## Message Visibility Timeout

The visibility timeout controls how long a received message remains hidden from other consumers.

When a consumer receives a message, SQS makes it temporarily invisible. If the consumer does not delete it before the visibility timeout expires, the message becomes available again.

### Example

Assume:

- Visibility timeout: 60 seconds.
- Consumer receives a message at 10:00:00.
- Consumer processing takes 90 seconds.

At approximately 10:01:00, the message may become visible again while the original consumer is still processing it.

Another consumer can receive the same message.

This can create the impression that messages are disappearing and reappearing unexpectedly.

### Inspect Visibility Timeout

```bash
aws sqs get-queue-attributes \
  --queue-url <queue-url> \
  --attribute-names VisibilityTimeout \
  --region ap-south-1
```

### Recommended Configuration

The visibility timeout should provide sufficient time for normal processing, including expected downstream latency.

For long-running workloads:

- Configure an appropriate queue-level visibility timeout.
- Extend visibility using `ChangeMessageVisibility` when processing requires more time.
- Monitor processing duration and receive counts.
- Make consumers idempotent.
- Avoid setting excessively long visibility timeouts without considering recovery time after worker crashes.

The maximum visibility timeout is 12 hours from the original `ReceiveMessage` request. Repeated visibility extensions do not reset this overall limit.

## Messages Are Being Consumed by Another Worker

A queue can appear empty because another consumer has already received its messages.

This commonly happens in:

- ECS worker services.
- Kubernetes deployments.
- Celery workers.
- Multiple EC2 consumer instances.
- Auto-scaled background processing systems.

Once a consumer receives a message, it becomes invisible to other consumers until it is deleted or its visibility timeout expires.

### Inspect Queue Attributes

```bash
aws sqs get-queue-attributes \
  --queue-url <queue-url> \
  --attribute-names All \
  --region ap-south-1
```

Important counters include:

| Attribute | Meaning |
|---|---|
| `ApproximateNumberOfMessages` | Approximate number of visible messages |
| `ApproximateNumberOfMessagesNotVisible` | Approximate number of in-flight messages |
| `ApproximateNumberOfMessagesDelayed` | Approximate number of delayed messages |

These counters are approximate and may not represent an instantaneous, exact queue state.

### Diagnostic Interpretation

| Visible | Not visible | Possible explanation |
|---:|---:|---|
| 0 | High | Consumers have received messages but have not deleted them. |
| High | 0 | Messages are waiting for consumers. |
| 0 | 0 | Queue may be empty, or messages may be delayed, deleted, expired, or moved to a DLQ. |
| High | High | Producers are publishing faster than consumers are completing work. |

Do not use repeated `ReceiveMessage` calls as a passive inspection technique. Receiving messages changes their visibility state and can interfere with production consumers.

## Message Delay Configuration

SQS supports delayed delivery. A message sent with a delay is not immediately available for consumption.

Delay can be configured at the queue level or per message for standard queues.

### Inspect Queue Delay

```bash
aws sqs get-queue-attributes \
  --queue-url <queue-url> \
  --attribute-names DelaySeconds \
  --region ap-south-1
```

### Publish with Message Delay

```bash
aws sqs send-message \
  --queue-url <queue-url> \
  --message-body '{"event_id":"evt-10002"}' \
  --delay-seconds 120 \
  --region ap-south-1
```

The message becomes available after the configured delay.

Important considerations:

- The maximum supported delay is 15 minutes.
- Per-message delay is supported for standard queues.
- FIFO queues do not support per-message `DelaySeconds`; delay is configured at queue level.
- A message can be successfully accepted while remaining unavailable during its delay period.

## Dead-Letter Queue Configuration

Messages may disappear from the source queue because they were moved to a dead-letter queue after repeated unsuccessful receives.

A redrive policy defines:

- The target DLQ.
- The maximum receive count before a message is moved.

### Inspect Redrive Policy

```bash
aws sqs get-queue-attributes \
  --queue-url <queue-url> \
  --attribute-names RedrivePolicy \
  --region ap-south-1
```

Example:

```json
{
  "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:ap-south-1:123456789012:orders-dlq\",\"maxReceiveCount\":\"5\"}"
}
```

### Inspect DLQ Messages

Retrieve the DLQ URL:

```bash
aws sqs get-queue-url \
  --queue-name orders-dlq \
  --region ap-south-1
```

Inspect approximate message counts:

```bash
aws sqs get-queue-attributes \
  --queue-url <dlq-url> \
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible \
  --region ap-south-1
```

A message moved to a DLQ is not necessarily lost. It has been isolated for investigation.

### Common Reasons for DLQ Movement

- Consumer exceptions.
- Invalid message payloads.
- Database connectivity failures.
- Downstream API timeouts.
- Incorrect visibility timeout.
- Consumer crashes before deletion.
- Repeated application-level validation failures.

Do not blindly redrive messages without understanding the original failure. Correct the processing issue first and consider whether replaying the messages can create duplicate business effects.

## Message Retention Expiration

SQS automatically removes messages after the configured retention period.

The retention period can range from 60 seconds to 14 days.

### Inspect Retention Period

```bash
aws sqs get-queue-attributes \
  --queue-url <queue-url> \
  --attribute-names MessageRetentionPeriod \
  --region ap-south-1
```

If consumers remain unavailable for too long, messages can expire before processing resumes.

For standard queues, a message moved to a DLQ retains its original enqueue timestamp for retention-age purposes. The DLQ retention period should therefore be longer than the source queue retention period when appropriate.

For FIFO queues, the enqueue timestamp resets when a message moves to a DLQ.

### Production Recommendation

Set retention according to:

- Maximum expected consumer outage.
- Business recovery requirements.
- DLQ investigation requirements.
- Storage and operational cost.
- Replay and disaster recovery requirements.

Do not assume that increasing retention alone solves consumer availability problems.

## Incorrect Consumer Behavior

A consumer can receive and delete messages before completing the intended business operation.

This creates a real message-loss scenario from the application's perspective.

### Incorrect Processing Sequence

```python
message = sqs.receive_message(
    QueueUrl=queue_url
)

sqs.delete_message(
    QueueUrl=queue_url,
    ReceiptHandle=message["Messages"][0]["ReceiptHandle"]
)

process_business_operation(message)
```

The message is deleted before business processing completes.

If the application crashes during processing, SQS cannot redeliver the deleted message.

### Correct Processing Sequence

```python
message = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=1,
)

for item in message.get("Messages", []):
    try:
        process_business_operation(item["Body"])

        sqs.delete_message(
            QueueUrl=queue_url,
            ReceiptHandle=item["ReceiptHandle"],
        )

    except Exception:
        logger.exception(
            "Message processing failed",
            extra={
                "message_id": item["MessageId"],
            },
        )
```

The message is deleted only after successful processing.

In production, also implement:

- Explicit payload validation.
- Idempotency.
- Controlled retry behavior.
- DLQ configuration.
- Visibility timeout management.
- Structured error logging.

## SQS Long Polling and Empty Receives

An application may report that no messages are available because it uses short polling or receives messages at the wrong time.

Short polling can return empty responses even when messages exist because SQS samples a subset of servers.

Long polling waits for messages to become available, reducing unnecessary empty responses.

### Configure Long Polling

```bash
aws sqs set-queue-attributes \
  --queue-url <queue-url> \
  --attributes ReceiveMessageWaitTimeSeconds=20 \
  --region ap-south-1
```

Or configure it per request:

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
)
```

Recommended practices:

- Prefer long polling for background consumers.
- Use an HTTP client read timeout longer than the long-poll wait time.
- Avoid excessive concurrent polling.
- Monitor empty receive rates.
- Ensure the worker does not interpret an empty response as a permanent queue failure.

The maximum long-poll wait time is 20 seconds.

## FIFO Queue Considerations

FIFO queues have additional ordering and deduplication behavior that can affect message availability.

### Message Group Blocking

FIFO messages within the same message group are processed in order.

If a message in a group is in flight, later messages in that group are generally unavailable until the earlier message is deleted or becomes visible again.

A slow or failing consumer can therefore block subsequent messages in the same group.

### Deduplication

FIFO deduplication can suppress messages with the same deduplication ID within the five-minute deduplication interval.

With content-based deduplication enabled, SNS or SQS derives the deduplication ID from the message body according to the service's deduplication behavior.

This can make a producer's repeated send operation appear to have no additional effect.

### Troubleshooting FIFO Queues

Inspect:

- `MessageGroupId`.
- `MessageDeduplicationId`.
- `ContentBasedDeduplication`.
- Consumer processing duration.
- In-flight messages.
- Receive count and DLQ behavior.

Avoid using one message group for every workload unless strict global ordering is required. Multiple groups allow parallel processing across independent ordering boundaries.

## Message Size and Serialization Problems

A producer may fail before the message reaches SQS because the payload is invalid or exceeds service limits.

SQS supports message bodies up to 1 MiB.

Check:

- Message body size.
- JSON serialization.
- Unsupported application data types.
- Message attribute count and size constraints.
- SDK exceptions returned by `SendMessage`.

Example validation:

```python
import json


MAX_MESSAGE_SIZE_BYTES = 1024 * 1024


def serialize_event(event: dict) -> str:
    message = json.dumps(
        event,
        separators=(",", ":"),
    )

    size = len(message.encode("utf-8"))

    if size > MAX_MESSAGE_SIZE_BYTES:
        raise ValueError(
            f"SQS message exceeds 1 MiB: {size} bytes"
        )

    return message
```

The overall SQS message size calculation includes message attributes. Validate the complete message against the service limits, not only the serialized body.

For large payloads, store the data in S3 and publish a reference containing the bucket, object key, and required metadata.

## CloudWatch Monitoring

CloudWatch provides queue metrics that help identify whether messages are waiting, delayed, or being processed.

| Metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages currently available for retrieval. |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight. |
| `ApproximateNumberOfMessagesDelayed` | Messages waiting for their delivery delay. |
| `ApproximateAgeOfOldestMessage` | Age of the oldest message in the queue. |
| `NumberOfMessagesSent` | Number of messages sent to the queue. |
| `NumberOfMessagesReceived` | Number of messages received by consumers. |
| `NumberOfMessagesDeleted` | Number of messages deleted. |
| `NumberOfEmptyReceives` | Number of receive requests returning no messages. |

Metrics are approximate and may be emitted with delays. They should be correlated with producer and consumer application logs.

### Useful Monitoring Patterns

| Symptom | Possible interpretation |
|---|---|
| Visible messages increasing | Consumer throughput is insufficient. |
| Not-visible messages increasing | Consumers are receiving messages but may be slow or stuck. |
| Oldest message age increasing | Processing latency or consumer outage. |
| Empty receives increasing | Normal idle polling, short polling, or incorrect queue configuration. |
| DLQ message count increasing | Repeated processing failures. |
| Sent count increasing but expected queue remains empty | Wrong queue, delayed messages, consumer activity, or another lifecycle issue. |

Do not interpret `NumberOfMessagesReceived` as a count of unique business events. A message can be received multiple times.

## Production Diagnostic Commands

### Inspect All Queue Attributes

```bash
aws sqs get-queue-attributes \
  --queue-url <queue-url> \
  --attribute-names All \
  --region ap-south-1
```

### Inspect Queue Metrics

```bash
aws cloudwatch list-metrics \
  --namespace AWS/SQS \
  --region ap-south-1
```

### Receive a Diagnostic Message

```bash
aws sqs receive-message \
  --queue-url <queue-url> \
  --max-number-of-messages 1 \
  --wait-time-seconds 10 \
  --attribute-names All \
  --message-attribute-names All \
  --region ap-south-1
```

Receiving a message changes its visibility state. Use this command only when authorized to consume the message or when working with a dedicated diagnostic queue.

If the message is not deleted, it becomes visible again after its visibility timeout expires.

### Inspect Queue Redrive Configuration

```bash
aws sqs get-queue-attributes \
  --queue-url <queue-url> \
  --attribute-names RedrivePolicy RedriveAllowPolicy \
  --region ap-south-1
```

`RedrivePolicy` controls how messages move from a source queue to a DLQ. `RedriveAllowPolicy` controls which source queues can use a queue as a DLQ.

## Security and Operational Considerations

### IAM Permissions

Verify that the producer and consumer have the required permissions.

| Role | Typical permissions |
|---|---|
| Producer | `sqs:SendMessage` |
| Consumer | `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:ChangeMessageVisibility`, `sqs:GetQueueAttributes` |
| Operations role | Read-only queue inspection and approved DLQ operations |

Use queue resource policies where cross-account access or service-to-queue access is required.

### Encryption

For SSE-KMS encrypted queues, verify:

- The KMS key is enabled.
- The key policy permits the required access.
- Producer and consumer permissions satisfy the encryption requirements.
- The key is in the correct Region.

SQS permissions alone do not guarantee that KMS operations will succeed.

### Avoid Destructive Diagnostics

Do not use the following operations casually:

- `PurgeQueue` permanently removes messages from a queue.
- `DeleteMessage` permanently removes the specified message.
- `ChangeMessageVisibility` changes message availability.
- `ReceiveMessage` changes message visibility.
- DLQ redrive changes message placement and can trigger business processing.

Use dedicated diagnostic queues whenever possible. For production investigation, prefer read-only inspection and CloudWatch metrics before performing message operations.

## Common Mistakes and Prevention

| Mistake | Why it causes problems | Prevention |
|---|---|---|
| Inspecting the wrong queue URL | Messages are sent to a different queue. | Verify account, Region, and queue URL. |
| Assuming successful publishing means consumer processing | SQS acceptance and application processing are separate stages. | Correlate producer and consumer logs. |
| Ignoring in-flight messages | Other consumers may already have received the messages. | Inspect `ApproximateNumberOfMessagesNotVisible`. |
| Setting visibility timeout too low | Messages can be received again while processing is still active. | Align visibility timeout with processing duration. |
| Deleting before processing | A crash can permanently lose the business operation. | Delete only after successful processing. |
| Ignoring DLQs | Failed messages appear to disappear from the source queue. | Monitor and inspect DLQs. |
| Using short polling unnecessarily | Empty responses can occur despite available messages. | Prefer long polling. |
| Ignoring FIFO message groups | One blocked group can delay subsequent messages. | Design group IDs around independent workloads. |
| Using destructive commands for diagnostics | Messages can be permanently removed or made invisible. | Prefer metrics and read-only inspection. |
| Assuming queue counters are exact | SQS metrics are approximate and eventually updated. | Correlate metrics with application-level evidence. |

## Key Takeaways

- Messages that appear missing may be delayed, in flight, consumed, deleted, expired, or moved to a DLQ.
- Always verify the queue URL, AWS account, and Region before investigating application behavior.
- Visibility timeout, consumer concurrency, long polling, and FIFO message groups directly affect message availability.
- Consumers must delete messages only after successful processing and use idempotency to handle duplicate delivery.
- Use CloudWatch metrics, queue attributes, producer logs, and consumer logs together; avoid destructive operations during diagnostics.