# 05- Messages Reappearing After Processing

## Overview

Messages reappearing after processing is a common Amazon SQS operational issue. A consumer receives and processes a message, but the message becomes visible in the queue again instead of being permanently removed.

This behavior usually indicates that the message was not successfully deleted, its visibility timeout expired, or the consumer's processing and acknowledgement lifecycle is incorrectly implemented.

A message becoming visible again does not necessarily mean the business operation failed. The consumer may have completed the operation successfully but failed to acknowledge it by calling `DeleteMessage`.

This distinction is important in production systems because repeated processing can cause:

- Duplicate database updates.
- Multiple payment attempts.
- Repeated notifications.
- Duplicate order creation.
- Repeated downstream API requests.
- Unnecessary infrastructure and processing costs.

The investigation must distinguish between **message delivery**, **business processing**, and **message deletion**. These are separate operations with independent failure conditions.

## Understanding the SQS Message Lifecycle

When a consumer receives a message, SQS does not immediately remove it from the queue. Instead, it temporarily hides the message using the visibility timeout.

The consumer must explicitly delete the message after successful processing.

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> InFlight: ReceiveMessage
    InFlight --> Deleted: DeleteMessage succeeds
    InFlight --> Available: Visibility timeout expires
    InFlight --> Available: Visibility set to zero
    InFlight --> InFlight: ChangeMessageVisibility
    Deleted --> [*]
```

### Message lifecycle states

| State | Description |
|---|---|
| Available | Message can be received by consumers |
| In-flight | Message has been received and is temporarily invisible |
| Deleted | Consumer successfully deleted the message |
| Visible again | Message becomes available after visibility expires or is changed |

The message lifecycle is independent of the business operation performed by the consumer.

For example:

1. Consumer receives an order message.
2. Consumer inserts the order into PostgreSQL.
3. Database transaction commits successfully.
4. Consumer crashes before calling `DeleteMessage`.
5. Visibility timeout expires.
6. SQS makes the message available again.
7. Another consumer receives the same message.

The order may already exist in the database even though SQS redelivers the message.

This is why SQS consumers must be idempotent.

## Common Causes of Messages Reappearing

### Consumer does not call DeleteMessage

The most direct cause is that the consumer processes the message but never deletes it.

A successful `ReceiveMessage` operation does not acknowledge or remove the message.

Incorrect implementation:

```python
def process_message(message):
    event = json.loads(message["Body"])
    process_business_event(event)

    # Message is not deleted.
```

The message becomes visible again after the visibility timeout expires.

Correct implementation:

```python
def process_message(sqs, queue_url, message):
    event = json.loads(message["Body"])

    process_business_event(event)

    sqs.delete_message(
        QueueUrl=queue_url,
        ReceiptHandle=message["ReceiptHandle"],
    )
```

Delete the message only after the business operation has completed successfully.

If processing fails, allow the message to be retried or move it through an explicitly designed failure-handling workflow.

### DeleteMessage fails

A consumer may call `DeleteMessage` but fail to remove the message.

Common reasons include:

- Network interruption.
- Request timeout.
- AWS service errors.
- Invalid or outdated receipt handle.
- Insufficient IAM permissions.
- Application shutdown during deletion.
- Incorrect queue URL or AWS Region.

A successful business operation followed by a failed deletion can result in redelivery.

The consumer must distinguish between business processing failures and acknowledgement failures.

**Recommended approach:**

- Log deletion failures separately from processing failures.
- Include the SQS message ID and business event ID in logs.
- Retry transient deletion failures carefully.
- Never repeat an irreversible business operation just because deletion confirmation is uncertain.
- Ensure the business operation is idempotent.

### Visibility timeout expires before processing finishes

Visibility timeout determines how long a received message remains invisible.

If processing exceeds the configured timeout, SQS can make the message available again even while the original consumer is still working.

Example:

| Event | Time |
|---|---:|
| Consumer A receives message | 10:00:00 |
| Visibility timeout starts | 10:00:00 |
| Consumer A starts processing | 10:00:02 |
| Visibility timeout expires | 10:00:30 |
| Consumer B receives the message | 10:00:31 |
| Consumer A completes processing | 10:00:45 |
| Consumer B is still processing | 10:00:50 |

Both consumers may execute the same business operation.

This can produce concurrent database updates and duplicate external API calls.

**Resolution:**

- Measure actual processing duration.
- Configure a suitable visibility timeout.
- Extend visibility during long-running processing.
- Limit concurrent work when necessary.
- Implement idempotency independently of visibility settings.

### DeleteMessage uses an outdated receipt handle

Every successful receive operation returns a receipt handle.

The receipt handle is associated with that particular receive operation. It is not a permanent message identifier.

When a message is received again, SQS returns a new receipt handle.

Using an older receipt handle can cause deletion to fail or behave unexpectedly. In particular, a successful deletion response using an old receipt handle does not guarantee that the message was deleted.

Incorrect approach:

```python
receipt_handle = stored_receipt_handle

sqs.delete_message(
    QueueUrl=queue_url,
    ReceiptHandle=receipt_handle,
)
```

Correct approach:

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=10,
)

for message in response.get("Messages", []):
    current_receipt_handle = message["ReceiptHandle"]

    process_business_event(json.loads(message["Body"]))

    sqs.delete_message(
        QueueUrl=queue_url,
        ReceiptHandle=current_receipt_handle,
    )
```

Always use the receipt handle returned by the current receive operation.

### Consumer acknowledges before processing completes

Deleting a message before the business operation commits creates the opposite failure.

Example:

1. Consumer receives a message.
2. Consumer deletes the message.
3. Consumer starts processing.
4. Database operation fails.
5. SQS cannot redeliver the deleted message.

This causes message loss rather than message reappearance.

Incorrect implementation:

```python
def process_message(sqs, queue_url, message):
    sqs.delete_message(
        QueueUrl=queue_url,
        ReceiptHandle=message["ReceiptHandle"],
    )

    process_business_event(json.loads(message["Body"]))
```

The correct ordering is:

```text
Receive message
    |
    v
Validate message
    |
    v
Execute business operation
    |
    v
Commit successful result
    |
    v
Delete message
```

For database-backed consumers, commit the database transaction before acknowledging the message.

### Consumer process crashes or is terminated

Messages can reappear when a consumer terminates unexpectedly.

Typical causes include:

- Container restart.
- Kubernetes pod termination.
- ECS task replacement.
- Out-of-memory termination.
- Unhandled Python exception.
- Deployment during message processing.
- Worker process termination.
- Host failure.

If the consumer does not delete the message, SQS makes it available after the visibility timeout expires.

Graceful shutdown should stop accepting new work and allow in-progress operations to complete within the available shutdown period.

If processing cannot complete before termination, do not acknowledge the message prematurely. Let it become available for another consumer.

### Batch deletion partially fails

SQS batch deletion supports deleting up to ten messages in one request.

A batch operation can partially succeed. The response contains successful and failed entries.

Do not assume that every message was deleted just because the batch API returned successfully.

Example:

```python
response = sqs.delete_message_batch(
    QueueUrl=queue_url,
    Entries=[
        {
            "Id": "message-1",
            "ReceiptHandle": receipt_handle_1,
        },
        {
            "Id": "message-2",
            "ReceiptHandle": receipt_handle_2,
        },
    ],
)

for entry in response.get("Successful", []):
    logger.info("Message deleted", extra={"entry_id": entry["Id"]})

for entry in response.get("Failed", []):
    logger.error(
        "Message deletion failed",
        extra={
            "entry_id": entry["Id"],
            "code": entry.get("Code"),
            "message": entry.get("Message"),
            "sender_fault": entry.get("SenderFault"),
        },
    )
```

Retry only failed entries when appropriate. Do not repeat the business operation for messages whose processing already succeeded.

## Diagnostic Workflow

Use the following workflow to identify why a message reappears.

```mermaid
flowchart TD
    A["Message reappears after processing"] --> B["Check consumer logs"]
    B --> C{"Was business processing successful?"}
    C -->|No| D["Inspect application exceptions"]
    C -->|Yes| E["Check DeleteMessage execution"]
    E --> F{"Was deletion successful?"}
    F -->|No| G["Inspect receipt handle, IAM and network"]
    F -->|Yes| H["Check current receipt handle and queue configuration"]
    H --> I["Inspect visibility timeout"]
    I --> J{"Did processing exceed visibility timeout?"}
    J -->|Yes| K["Adjust timeout or extend visibility"]
    J -->|No| L["Inspect competing consumers and message lifecycle"]
    D --> M["Check retry count and DLQ"]
    G --> N["Implement safe acknowledgement and idempotency"]
    K --> N
    L --> N
    M --> N
```

### Verify the consumer's processing and deletion sequence

Inspect application logs to establish whether the consumer:

1. Received the message.
2. Started processing.
3. Completed the business operation.
4. Committed the database transaction.
5. Called `DeleteMessage`.
6. Received a successful deletion response.

Use structured logs with correlation identifiers.

```python
logger.info(
    "Message processing completed",
    extra={
        "message_id": message["MessageId"],
        "event_id": event["event_id"],
        "operation": "process_order",
    },
)
```

Log deletion separately:

```python
logger.info(
    "SQS message deletion acknowledged",
    extra={
        "message_id": message["MessageId"],
        "event_id": event["event_id"],
    },
)
```

Avoid logging the complete message body if it contains sensitive information.

### Inspect ApproximateReceiveCount

SQS exposes `ApproximateReceiveCount` as a message system attribute.

It indicates how many times a message has been received without being successfully deleted.

```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=10,
    MessageSystemAttributeNames=[
        "ApproximateReceiveCount",
        "SentTimestamp",
    ],
)

for message in response.get("Messages", []):
    attributes = message.get("Attributes", {})

    logger.info(
        "Received SQS message",
        extra={
            "message_id": message["MessageId"],
            "receive_count": attributes.get("ApproximateReceiveCount"),
            "sent_timestamp": attributes.get("SentTimestamp"),
        },
    )
```

A steadily increasing receive count can indicate:

- Consumer exceptions.
- Failed deletion.
- Visibility timeout expiration.
- Repeated container termination.
- Poison messages.
- Incorrect acknowledgement logic.

`ApproximateReceiveCount` is diagnostic information, not a guaranteed business-processing attempt counter.

**Operational warning:** Receiving a message changes its visibility. Do not repeatedly call `ReceiveMessage` on production queues solely to inspect attributes. Use existing consumer logs, controlled diagnostics, and CloudWatch metrics where possible.

### Inspect queue attributes

Use AWS CLI to inspect visibility timeout and redrive configuration.

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names \
        VisibilityTimeout \
        ReceiveMessageWaitTimeSeconds \
        RedrivePolicy \
        MessageRetentionPeriod \
        ApproximateNumberOfMessages \
        ApproximateNumberOfMessagesNotVisible \
    --region ap-south-1
```

Important attributes:

| Attribute | Purpose |
|---|---|
| `VisibilityTimeout` | Default visibility timeout |
| `ReceiveMessageWaitTimeSeconds` | Default long-polling duration |
| `RedrivePolicy` | Configures the dead-letter queue and receive limit |
| `MessageRetentionPeriod` | Maximum message retention period |
| `ApproximateNumberOfMessages` | Approximate visible message count |
| `ApproximateNumberOfMessagesNotVisible` | Approximate in-flight message count |

Queue attributes provide useful configuration context, but they do not prove whether a particular message was deleted.

### Inspect CloudWatch metrics

Monitor the relationship between received and deleted messages.

| Metric | What to investigate |
|---|---|
| `NumberOfMessagesReceived` | Repeated receive activity |
| `NumberOfMessagesDeleted` | Successful message deletion activity |
| `ApproximateNumberOfMessagesVisible` | Messages available for processing |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in-flight |
| `ApproximateAgeOfOldestMessage` | Growing processing backlog |
| `NumberOfEmptyReceives` | Consumer polling behavior |

A high receive count combined with low deletion activity may indicate processing or acknowledgement failures.

CloudWatch metrics are approximate and aggregated. They cannot establish the exact lifecycle of an individual message.

## Correctly Configuring Visibility Timeout

Visibility timeout is one of the most important settings when investigating messages that reappear during processing.

### Choose a suitable timeout

The initial visibility timeout should provide sufficient time for normal processing, including expected database and downstream service latency.

For example:

| Processing characteristic | Consideration |
|---|---|
| Fast database operation | Relatively short timeout may be sufficient |
| Multiple downstream API calls | Include network and retry latency |
| File processing | Account for file size and processing duration |
| Large batch processing | Avoid one timeout that is too short for the entire batch |
| Long-running workflow | Use periodic visibility extensions |

Do not select a timeout based only on average processing time. Consider high-percentile processing duration and failure recovery.

### Update visibility timeout

The queue-level default can be changed using AWS CLI.

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes VisibilityTimeout=120 \
    --region ap-south-1
```

This sets the default visibility timeout to 120 seconds for messages received from the queue without an overriding per-message visibility setting.

Changing the queue default affects future receives. It does not retroactively change the visibility timeout of messages already in-flight.

### Extend visibility for long-running messages

For processing that can exceed the initial timeout, use `ChangeMessageVisibility`.

```python
import logging

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)

sqs = boto3.client("sqs", region_name="ap-south-1")


def extend_message_visibility(
    queue_url: str,
    receipt_handle: str,
    timeout_seconds: int = 120,
) -> None:
    try:
        sqs.change_message_visibility(
            QueueUrl=queue_url,
            ReceiptHandle=receipt_handle,
            VisibilityTimeout=timeout_seconds,
        )

    except (ClientError, BotoCoreError):
        logger.exception("Unable to extend message visibility")
        raise
```

The consumer must use the receipt handle from the current receive operation.

Important limits and considerations:

- Visibility timeout can be configured up to 12 hours.
- The maximum visibility period is 12 hours from the original `ReceiveMessage` request.
- Repeated visibility extensions do not reset that overall limit.
- A failed extension can allow another consumer to receive the message.
- A visibility extension does not replace idempotency.

For operations that may exceed the maximum processing window, redesign the workflow into smaller independently acknowledged steps or use a durable workflow orchestration approach.

## Implementing a Reliable Python Consumer

A production consumer should separate business processing from SQS acknowledgement.

The following implementation demonstrates:

- Long polling.
- Message validation.
- Business processing.
- Deletion after successful processing.
- Error logging.
- Retry through visibility expiration.
- Idempotency as a required business-layer responsibility.

```python
import json
import logging
import os
import signal
import time

import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger(__name__)
logging.basicConfig(level=logging.INFO)

QUEUE_URL = os.environ["SQS_QUEUE_URL"]

sqs = boto3.client("sqs", region_name="ap-south-1")

running = True


def shutdown_handler(signum, frame):
    global running
    running = False
    logger.info("Shutdown requested", extra={"signal": signum})


signal.signal(signal.SIGTERM, shutdown_handler)
signal.signal(signal.SIGINT, shutdown_handler)


def process_business_event(event: dict) -> None:
    """
    Execute an idempotent business operation.

    The implementation must use a durable idempotency key
    and commit business changes before returning.
    """
    event_id = event["event_id"]

    logger.info(
        "Processing business event",
        extra={"event_id": event_id},
    )

    # Replace with the application's transactional service layer.


def process_message(message: dict) -> None:
    event = json.loads(message["Body"])

    if not isinstance(event, dict):
        raise ValueError("Message body must contain a JSON object")

    process_business_event(event)

    # Delete only after business processing has committed.
    sqs.delete_message(
        QueueUrl=QUEUE_URL,
        ReceiptHandle=message["ReceiptHandle"],
    )

    logger.info(
        "Message acknowledged",
        extra={
            "message_id": message["MessageId"],
            "event_id": event["event_id"],
        },
    )


def consume() -> None:
    while running:
        try:
            response = sqs.receive_message(
                QueueUrl=QUEUE_URL,
                MaxNumberOfMessages=10,
                WaitTimeSeconds=20,
                VisibilityTimeout=120,
                MessageSystemAttributeNames=[
                    "ApproximateReceiveCount",
                ],
            )

            for message in response.get("Messages", []):
                if not running:
                    break

                try:
                    process_message(message)

                except (json.JSONDecodeError, KeyError, ValueError):
                    logger.exception(
                        "Message validation or processing failed",
                        extra={"message_id": message["MessageId"]},
                    )

                except (ClientError, BotoCoreError):
                    logger.exception(
                        "AWS operation failed",
                        extra={"message_id": message["MessageId"]},
                    )

                except Exception:
                    logger.exception(
                        "Unexpected message processing failure",
                        extra={"message_id": message["MessageId"]},
                    )

        except (ClientError, BotoCoreError):
            logger.exception("SQS receive operation failed")
            time.sleep(5)


if __name__ == "__main__":
    consume()
```

The example intentionally leaves `process_business_event` as an application integration point. It must implement durable idempotency and transactional business updates.

Additional production considerations:

- The 120-second timeout must be based on measured processing duration.
- Sequential processing of ten messages means the timeout must account for the time each message waits before processing starts.
- For concurrent processing, use bounded concurrency and ensure each message's visibility remains valid.
- A validation failure should follow an explicit poison-message policy rather than being silently discarded.
- Repeated failures should eventually reach a configured DLQ.
- Graceful shutdown must account for in-flight messages and the container's termination grace period.
- A failed `DeleteMessage` must not trigger a repeated business operation.

## Batch Processing and Visibility Timeout

Batch receiving introduces an important timing consideration.

SQS can return up to ten messages in one `ReceiveMessage` request. All returned messages become in-flight as part of that receive operation.

If the consumer processes them sequentially, later messages may spend a significant portion of their visibility period waiting for earlier messages to finish.

Example:

| Message | Processing duration | Approximate completion |
|---|---:|---:|
| Message A | 30 seconds | 00:30 |
| Message B | 30 seconds | 01:00 |
| Message C | 30 seconds | 01:30 |
| Message D | 30 seconds | 02:00 |

With a 60-second visibility timeout, Messages C and D may become visible before processing finishes.

Possible solutions:

- Reduce `MaxNumberOfMessages`.
- Increase visibility timeout based on total batch processing duration.
- Process messages concurrently with bounded concurrency.
- Extend visibility for messages waiting in the processing pipeline.
- Separate long-running messages into dedicated queues.

Do not increase concurrency without considering database connection limits, downstream rate limits, and application resource usage.

## Batch Delete and Acknowledgement Reliability

When processing multiple messages, use `DeleteMessageBatch` to reduce API overhead.

However, batch deletion can partially fail.

A reliable implementation should retain the mapping between each SQS message ID, receipt handle, and business event ID.

```python
def delete_processed_messages(
    sqs_client,
    queue_url: str,
    messages: list[dict],
) -> None:
    entries = [
        {
            "Id": str(index),
            "ReceiptHandle": message["ReceiptHandle"],
        }
        for index, message in enumerate(messages)
    ]

    response = sqs_client.delete_message_batch(
        QueueUrl=queue_url,
        Entries=entries,
    )

    successful_ids = {
        entry["Id"]
        for entry in response.get("Successful", [])
    }

    failed_entries = response.get("Failed", [])

    logger.info(
        "Batch deletion completed",
        extra={
            "successful_count": len(successful_ids),
            "failed_count": len(failed_entries),
        },
    )

    for entry in failed_entries:
        logger.error(
            "Batch message deletion failed",
            extra={
                "entry_id": entry["Id"],
                "code": entry.get("Code"),
                "message": entry.get("Message"),
                "sender_fault": entry.get("SenderFault"),
            },
        )
```

Only include messages whose business operations have already succeeded.

For failed deletion entries, retry deletion using the relevant current receipt handles when appropriate. Do not repeat completed business operations.

## Docker, ECS, and Kubernetes Considerations

Messages can reappear because of container lifecycle behavior, not just application logic.

### Docker

Common causes:

- Container exits unexpectedly.
- Application process crashes.
- Container restart occurs during processing.
- Docker stop timeout is shorter than the processing duration.

Recommendations:

- Handle `SIGTERM` and `SIGINT`.
- Stop polling for new messages during shutdown.
- Allow in-flight operations to finish within the configured grace period.
- Keep processing idempotent.
- Configure restart policies based on application requirements.

### Amazon ECS

ECS tasks can be replaced during deployments, scaling, health-check failures, or infrastructure events.

Recommendations:

- Use the ECS task role for SQS API access.
- Configure the container's stop timeout appropriately.
- Handle termination signals.
- Avoid acknowledging messages before business transactions commit.
- Ensure task shutdown does not leave unbounded in-flight work.

The task execution role is generally used by the ECS agent for operations such as image pulls and log delivery. Application code should use the task role.

### Kubernetes

Kubernetes can terminate pods during rolling deployments, node drains, scaling, and health-check failures.

Important configuration:

```yaml
spec:
  terminationGracePeriodSeconds: 120
  containers:
    - name: sqs-consumer
      image: example/sqs-consumer:latest
      lifecycle:
        preStop:
          exec:
            command: ["/bin/sh", "-c", "sleep 5"]
```

The application must still handle termination signals and stop accepting new work.

A `preStop` hook does not replace application-level graceful shutdown. The grace period must be long enough for the consumer to stop polling and complete or safely abandon in-flight operations.

## Dead-Letter Queue and Repeated Redelivery

A message that repeatedly fails processing can continue to reappear until it is successfully deleted, expires, or is moved to a configured DLQ.

The source queue's redrive policy controls the maximum receive count and the destination DLQ.

Example:

```json
{
  "maxReceiveCount": 5,
  "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:orders-dlq"
}
```

A DLQ is useful for:

- Poison messages.
- Invalid payloads.
- Persistent application errors.
- Unavailable dependencies.
- Messages requiring manual investigation.

Do not use the DLQ as a substitute for fixing acknowledgement logic.

Before redriving messages:

1. Identify the failure reason.
2. Verify whether the business operation already completed.
3. Confirm that consumer idempotency is active.
4. Fix the underlying issue.
5. Redrive in controlled batches.
6. Monitor source queue and DLQ metrics.

For Standard queues, a message moved to a DLQ retains its original enqueue timestamp for retention-age purposes, although the DLQ retention period is measured from the original enqueue time. For FIFO queues, the enqueue timestamp resets when the message moves to the DLQ.

## IAM and Network Troubleshooting

A consumer needs the appropriate SQS permissions to receive, delete, and change message visibility.

Example IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:ChangeMessageVisibility",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders"
    }
  ]
}
```

Check the following when deletion or visibility changes fail:

- Consumer IAM role.
- Queue resource policy.
- AWS account and Region.
- Queue URL.
- VPC endpoint policy.
- Network connectivity.
- DNS resolution.
- KMS authorization when using SSE-KMS.

For encrypted queues, SQS permissions and KMS permissions are separate authorization concerns.

A successful receive operation does not prove that deletion and visibility-change operations are authorized.

## Monitoring and Alerting

Monitor message lifecycle behavior at both the SQS and application levels.

### CloudWatch metrics

| Metric | Operational use |
|---|---|
| `NumberOfMessagesReceived` | Detect repeated receive activity |
| `NumberOfMessagesDeleted` | Monitor successful deletions |
| `ApproximateNumberOfMessagesVisible` | Identify available backlog |
| `ApproximateNumberOfMessagesNotVisible` | Identify in-flight messages |
| `ApproximateAgeOfOldestMessage` | Detect processing delays |
| `NumberOfEmptyReceives` | Evaluate polling behavior |

### Application metrics

Add application-level metrics for:

- Message processing duration.
- Business processing failures.
- Message deletion failures.
- Visibility extension failures.
- Repeated receive counts.
- Duplicate business events detected.
- DLQ routing activity.

Use structured logs and distributed tracing to correlate a message across the producer, consumer, database, and downstream services.

Do not treat CloudWatch receive and delete metric differences as an exact count of reappearing messages. Metrics are aggregated and approximate, and their counts can include retries and other message lifecycle behavior.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Recommended approach |
|---|---|---|
| Assuming receive automatically deletes a message | Message reappears after visibility expires | Explicitly call `DeleteMessage` |
| Deleting before business processing completes | Permanent message loss on processing failure | Commit business changes before deletion |
| Using an old receipt handle | Message may not be deleted as expected | Use the handle from the current receive |
| Setting visibility too low | Concurrent processing and repeated delivery | Measure processing duration and configure sufficient headroom |
| Ignoring batch deletion failures | Some messages remain available | Inspect `Successful` and `Failed` entries |
| Retrying business processing after deletion failure | Duplicate side effects | Retry acknowledgement without repeating completed work |
| Ignoring container shutdown behavior | In-flight messages reappear during deployments | Implement graceful shutdown |
| Assuming a successful delete response proves exactly-once execution | Other duplicate sources remain possible | Use application-level idempotency |
| Treating DLQ as the primary fix | Underlying acknowledgement failures remain | Fix processing and deletion logic |
| Inspecting production messages through repeated receives | Diagnostic activity changes message visibility | Prefer logs, metrics, and controlled testing |

## Production Best Practices

- Separate message receipt, business processing, and deletion into explicit stages.
- Delete messages only after successful business processing and transaction commit.
- Use the receipt handle returned by the current receive operation.
- Make business operations idempotent because deletion failures can cause redelivery.
- Configure visibility timeout using measured high-percentile processing duration.
- Extend visibility for long-running processing where necessary.
- Account for batch processing time when receiving multiple messages.
- Inspect partial failures returned by batch deletion APIs.
- Implement graceful shutdown in Docker, ECS, and Kubernetes consumers.
- Configure DLQs for persistent processing failures.
- Monitor receive, delete, visibility, and application-level processing metrics.
- Test crashes after database commit but before message deletion.
- Never assume that a successful business operation and successful message acknowledgement are one atomic operation.

## Key Takeaways

- SQS messages reappear when they are not successfully deleted or become visible after their visibility timeout expires.
- A successful business operation does not guarantee that the corresponding SQS message was deleted.
- Always use the receipt handle from the current receive operation and inspect batch deletion failures.
- Configure visibility timeout around actual processing duration, and extend it when long-running work requires additional time.
- Implement durable idempotency and graceful consumer shutdown to make redelivery safe during failures and deployments.