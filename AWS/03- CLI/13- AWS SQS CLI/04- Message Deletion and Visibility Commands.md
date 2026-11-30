# 04- Message Deletion and Visibility Commands

## Overview

Amazon Simple Queue Service (Amazon SQS) uses visibility timeout and explicit message deletion to control message delivery and acknowledgment.

Unlike traditional queue consumers that may automatically acknowledge a message after retrieval, SQS keeps a received message in the queue until it is explicitly deleted. During processing, the message becomes temporarily invisible to other consumers.

These mechanisms provide the foundation for reliable asynchronous processing:

- Visibility timeout prevents immediate concurrent delivery of the same message.
- Message deletion acknowledges successful processing.
- Visibility changes support long-running tasks and controlled retries.
- Redelivery allows recovery when consumers fail.
- Dead-letter queues isolate messages that repeatedly fail processing.

Understanding these operations is essential when building distributed workers with Python, Django, FastAPI, Celery-style processing systems, and microservices.

## Message Visibility and Deletion Model

### What Is Visibility Timeout?

Visibility timeout is the period during which a received message remains hidden from other consumers.

When a consumer receives a message, SQS starts the visibility timeout. Other consumers cannot normally receive that message while it remains invisible.

If the consumer successfully processes the message, it deletes the message using the receipt handle.

If the consumer does not delete it before visibility expires, the message becomes available again.

The default visibility timeout is 30 seconds. The maximum is 12 hours.

### Message Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> InFlight: ReceiveMessage
    InFlight --> Deleted: DeleteMessage
    InFlight --> Available: Visibility timeout expires
    InFlight --> InFlight: ChangeMessageVisibility
    Deleted --> [*]
```

The lifecycle can be represented as:

| State | Description |
|---|---|
| Available | Message can be received by a consumer |
| In flight | Message has been received and is temporarily invisible |
| Deleted | Message has been permanently removed |
| Available again | Visibility timeout expired without successful deletion |

SQS does not provide a separate acknowledgment API. `DeleteMessage` acts as the acknowledgment operation.

### Why Visibility Timeout Exists

Without visibility timeout, multiple consumers could immediately receive the same message and execute the same business operation concurrently.

For example, consider an order-processing queue with three workers:

```mermaid
flowchart TD
    Q["SQS Queue"] --> W1["Worker 1"]
    Q --> W2["Worker 2"]
    Q --> W3["Worker 3"]
    W1 --> P["Process Order"]
    W2 --> P
    W3 --> P
```

Visibility timeout prevents ordinary concurrent delivery of the same message while it is invisible.

However, it does not guarantee that a message will never be processed more than once. Standard queues provide at-least-once delivery, and duplicate processing remains possible.

Consumers must therefore implement idempotency.

## Receipt Handle

### What Is a Receipt Handle?

A receipt handle is an opaque identifier returned by SQS when a message is received.

It is required for operations such as:

- Deleting a received message.
- Changing its visibility timeout.

Example response:

```json
{
    "Messages": [
        {
            "MessageId": "a1b2c3d4",
            "ReceiptHandle": "AQEBexample-receipt-handle...",
            "Body": "{\"order_id\":\"ORD-1001\"}"
        }
    ]
}
```

The two identifiers serve different purposes.

| Identifier | Purpose |
|---|---|
| `MessageId` | Identifies the message |
| `ReceiptHandle` | Identifies a particular receive operation and is used for deletion and visibility changes |

### Receipt Handle Changes on Redelivery

Every receive operation can produce a new receipt handle for the same message.

For example:

```text
First receive:
MessageId     = msg-1001
ReceiptHandle = handle-A

Visibility expires.

Second receive:
MessageId     = msg-1001
ReceiptHandle = handle-B
```

Use the latest receipt handle returned by the most recent receive operation.

An older receipt handle may not successfully delete the message. SQS can return a successful response for a deletion using an old handle even when the message is not actually deleted.

Do not persist receipt handles as durable business identifiers.

## Delete Message Commands

### Delete a Single Message

Use `delete-message` after successful processing.

```bash
aws sqs delete-message \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --region ap-south-1
```

The command requires:

| Parameter | Description |
|---|---|
| `--queue-url` | URL of the target queue |
| `--receipt-handle` | Receipt handle returned by `receive-message` |
| `--region` | AWS Region containing the queue |

A successful API response does not include a message body or deletion confirmation payload.

The application should treat the successful API response as confirmation that the delete request was accepted, while recognizing that SQS operations do not create a distributed transaction with the application's database.

### Receive and Delete a Message

A typical command-line workflow is:

```bash
QUEUE_URL="https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing"

RESPONSE=$(aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 1 \
    --wait-time-seconds 10 \
    --region ap-south-1)

echo "$RESPONSE"
```

Extract the receipt handle:

```bash
RECEIPT_HANDLE=$(echo "$RESPONSE" | jq -r '.Messages[0].ReceiptHandle // empty')
```

Delete the message when processing has succeeded:

```bash
if [[ -n "$RECEIPT_HANDLE" ]]; then
    aws sqs delete-message \
        --queue-url "$QUEUE_URL" \
        --receipt-handle "$RECEIPT_HANDLE" \
        --region ap-south-1
fi
```

This is a basic operational example. A production consumer must validate and process the message before deleting it.

Do not delete messages immediately after receiving them merely to clear a queue.

### Delete Multiple Messages

Use `delete-message-batch` to delete up to 10 messages in one API request.

```bash
aws sqs delete-message-batch \
    --queue-url "$QUEUE_URL" \
    --entries '[
        {
            "Id": "message1",
            "ReceiptHandle": "receipt-handle-1"
        },
        {
            "Id": "message2",
            "ReceiptHandle": "receipt-handle-2"
        },
        {
            "Id": "message3",
            "ReceiptHandle": "receipt-handle-3"
        }
    ]' \
    --region ap-south-1
```

Example response:

```json
{
    "Successful": [
        {
            "Id": "message1"
        },
        {
            "Id": "message2"
        }
    ],
    "Failed": [
        {
            "Id": "message3",
            "SenderFault": false,
            "Code": "ReceiptHandleIsInvalid",
            "Message": "The receipt handle is invalid."
        }
    ]
}
```

Batch deletion can partially succeed.

Always inspect both response collections.

| Response field | Meaning |
|---|---|
| `Successful` | Entries successfully processed by SQS |
| `Failed` | Entries that failed |
| `SenderFault` | Indicates whether the failure is attributable to the request sender |
| `Code` | Failure code |
| `Message` | Failure description |

Retry only appropriate failed entries. Do not blindly resend the entire batch.

### Batch Deletion Constraints

- Maximum 10 entries per request.
- Each entry requires a unique `Id`.
- Each entry requires a receipt handle.
- The batch is not an atomic transaction.
- Successful and failed entries must be handled independently.

Batch deletion reduces API request overhead when consumers process multiple messages together.

## Changing Visibility Timeout

### Change Visibility of a Received Message

Use `change-message-visibility` to update the visibility timeout for an already received message.

```bash
aws sqs change-message-visibility \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --visibility-timeout 180 \
    --region ap-south-1
```

This makes the message invisible for another 180 seconds from the visibility change operation.

The command affects the specified message, not the queue's default visibility configuration.

### Set Visibility to Zero

Set the visibility timeout to zero to make a message available again immediately.

```bash
aws sqs change-message-visibility \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --visibility-timeout 0 \
    --region ap-south-1
```

Use this when a consumer decides it cannot process a message and wants to release it without waiting for the existing visibility timeout to expire.

Repeatedly setting visibility to zero can cause rapid redelivery and excessive processing attempts.

### Set Visibility to a Short Duration

A short visibility timeout can be useful when a worker needs to release a message after a controlled delay.

```bash
aws sqs change-message-visibility \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --visibility-timeout 30 \
    --region ap-south-1
```

For example, a worker experiencing a temporary downstream dependency failure may release the message after a short delay.

For a more sophisticated retry strategy, use dedicated retry queues or a scheduling mechanism.

### Visibility Timeout Limits

| Constraint | Value |
|---|---:|
| Default queue visibility timeout | 30 seconds |
| Minimum visibility timeout | 0 seconds |
| Maximum visibility timeout | 12 hours |
| Maximum extension from message receipt | 12 hours |

The 12-hour maximum is measured from when SQS receives the message. Repeated visibility extensions do not reset this overall limit.

A task that can exceed this limit should be redesigned, split into smaller units, or managed through a workflow system appropriate for long-running execution.

## Visibility Timeout and Long-Running Tasks

### Why Visibility Extensions Are Necessary

A fixed visibility timeout may be insufficient when processing duration varies.

Consider a document-processing worker:

```text
Document download:       15 seconds
Document validation:     20 seconds
OCR processing:          90 seconds
Database persistence:    10 seconds
Total:                  135 seconds
```

If the visibility timeout is 60 seconds, the message may become available while the original worker is still processing it.

Another worker can receive the same message, resulting in concurrent execution.

Use visibility extensions when processing duration is unpredictable.

### Heartbeat-Based Visibility Extension

A long-running worker can periodically extend visibility while processing is active.

```mermaid
sequenceDiagram
    participant Q as SQS
    participant W as Worker

    W->>Q: ReceiveMessage
    Q-->>W: Message + ReceiptHandle
    Note over Q: Visibility timeout starts

    loop While processing is active
        W->>Q: ChangeMessageVisibility
        Q-->>W: Visibility extended
        W->>W: Continue processing
    end

    W->>Q: DeleteMessage
    Q-->>W: Message deletion accepted
```

The extension interval should leave enough time to recover from network latency, worker pauses, and temporary AWS API failures.

Avoid extending visibility indefinitely without checking whether the business operation is still making progress.

### Choosing a Visibility Timeout

Consider these factors:

- Average processing duration.
- High-percentile processing duration.
- Downstream service latency.
- Database transaction duration.
- Network interruptions.
- Worker shutdown behavior.
- Maximum allowed task duration.
- Retry and recovery requirements.

A useful starting point is to set the initial timeout above normal processing duration and extend it for longer-running tasks.

Do not choose the maximum timeout for every queue simply to avoid duplicate delivery. Long timeouts delay message recovery after a worker crash.

## Queue-Level Visibility Configuration

The queue's `VisibilityTimeout` attribute defines the default visibility timeout for messages received from that queue.

### Inspect Current Visibility Timeout

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names VisibilityTimeout \
    --region ap-south-1
```

Example response:

```json
{
    "Attributes": {
        "VisibilityTimeout": "30"
    }
}
```

### Update Queue Visibility Timeout

```bash
aws sqs set-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attributes '{
        "VisibilityTimeout": "180"
    }' \
    --region ap-south-1
```

This changes the default visibility timeout for subsequent receive operations.

It does not replace the per-message visibility management required by long-running workers.

### Queue-Level vs Message-Level Visibility

| Feature | Queue-level setting | Message-level setting |
|---|---|---|
| API operation | `set-queue-attributes` | `change-message-visibility` |
| Scope | Queue default | Individual received message |
| Affects | Messages received using the queue default | Specific message identified by receipt handle |
| Typical use | Standard processing configuration | Long-running tasks and controlled retries |
| Persistence | Queue configuration | Temporary message visibility state |

Use queue-level configuration for the normal processing profile and message-level changes for exceptional processing durations.

## Visibility Timeout and Retry Behavior

Visibility timeout is not a complete retry mechanism.

When processing fails, the message remains in the queue. Once visibility expires, it can be received again.

Example:

```mermaid
flowchart TD
    A["Receive Message"] --> B["Process Message"]
    B --> C{"Processing Result"}
    C -->|Success| D["Delete Message"]
    C -->|Temporary Failure| E["Set Retry Visibility"]
    E --> F["Message Available Again"]
    F --> A
    C -->|Repeated Failure| G["Dead-Letter Queue"]
```

### Retry Immediately

Set visibility to zero:

```bash
aws sqs change-message-visibility \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --visibility-timeout 0 \
    --region ap-south-1
```

Use immediate release only when another processing attempt can reasonably succeed.

### Retry After a Delay

Set a nonzero visibility timeout:

```bash
aws sqs change-message-visibility \
    --queue-url "$QUEUE_URL" \
    --receipt-handle "$RECEIPT_HANDLE" \
    --visibility-timeout 60 \
    --region ap-south-1
```

This delays redelivery for approximately 60 seconds.

For Standard queues, per-message visibility changes can be used to implement retry delays. FIFO queues have additional ordering implications: a failed message can block later messages in the same message group.

### Exponential Backoff

A retry strategy can progressively increase delay:

| Attempt | Example delay |
|---|---:|
| First retry | 5 seconds |
| Second retry | 15 seconds |
| Third retry | 30 seconds |
| Fourth retry | 60 seconds |
| Fifth retry | 120 seconds |

SQS does not automatically calculate this retry schedule for individual messages.

The application must calculate the delay and call `ChangeMessageVisibility`, or use separate retry queues and scheduling infrastructure.

Use bounded retries. Messages that repeatedly fail should eventually move to a DLQ.

## Dead-Letter Queue Integration

A dead-letter queue isolates messages that repeatedly fail processing.

A source queue uses a redrive policy containing:

- DLQ ARN.
- Maximum receive count.

Inspect the source queue configuration:

```bash
aws sqs get-queue-attributes \
    --queue-url "$QUEUE_URL" \
    --attribute-names RedrivePolicy \
    --region ap-south-1
```

Example redrive policy:

```json
{
    "deadLetterTargetArn": "arn:aws:sqs:ap-south-1:123456789012:orders-processing-dlq",
    "maxReceiveCount": 5
}
```

When the message exceeds the configured receive count, SQS moves it to the DLQ according to the redrive policy.

### Inspect DLQ Messages

```bash
aws sqs receive-message \
    --queue-url "$DLQ_URL" \
    --max-number-of-messages 10 \
    --wait-time-seconds 10 \
    --message-system-attribute-names ApproximateReceiveCount \
    --region ap-south-1
```

Investigate:
- Message structure and schema version.
- Application validation failures.
- Downstream dependency failures.
- Retry count.
- Original event identifier.
- Consumer deployment version.
- Relevant application logs and traces.

Do not automatically delete or redrive DLQ messages before understanding the failure.

### Redrive Messages from a DLQ

SQS supports the `start-message-move-task` API for moving messages from a DLQ to a source queue or another supported destination queue.

Example:

```bash
aws sqs start-message-move-task \
    --source-arn "$DLQ_ARN" \
    --destination-arn "$QUEUE_ARN" \
    --region ap-south-1
```

Inspect the move task:

```bash
aws sqs list-message-move-tasks \
    --source-arn "$DLQ_ARN" \
    --max-results 10 \
    --region ap-south-1
```

The move task can be stopped when necessary:

```bash
aws sqs cancel-message-move-task \
    --task-handle "$TASK_HANDLE" \
    --region ap-south-1
```

Operational considerations:

- Verify that the destination queue is correct.
- Ensure the underlying failure has been fixed.
- Consider message ordering requirements for FIFO workflows.
- Monitor the destination queue during redrive.
- Validate that consumers can process the recovered messages.
- Review IAM and KMS permissions required for the operation.

Redriving messages is a controlled recovery operation, not a substitute for fixing consumer defects.

## Boto3 Deletion and Visibility Operations

Python services commonly manage message acknowledgment and visibility through Boto3.

### Delete a Message

```python
import boto3

session = boto3.Session(region_name="ap-south-1")
sqs = session.client("sqs")

queue_url = "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing"

def delete_message(receipt_handle: str) -> None:
    sqs.delete_message(
        QueueUrl=queue_url,
        ReceiptHandle=receipt_handle,
    )
```

### Change Visibility Timeout

```python
def extend_visibility(
    receipt_handle: str,
    timeout_seconds: int,
) -> None:
    sqs.change_message_visibility(
        QueueUrl=queue_url,
        ReceiptHandle=receipt_handle,
        VisibilityTimeout=timeout_seconds,
    )
```

### Release a Message Immediately

```python
def release_message(receipt_handle: str) -> None:
    sqs.change_message_visibility(
        QueueUrl=queue_url,
        ReceiptHandle=receipt_handle,
        VisibilityTimeout=0,
    )
```

### Delete Messages in a Batch

```python
def delete_messages(messages: list[dict]) -> dict:
    entries = [
        {
            "Id": str(index),
            "ReceiptHandle": message["ReceiptHandle"],
        }
        for index, message in enumerate(messages)
    ]

    response = sqs.delete_message_batch(
        QueueUrl=queue_url,
        Entries=entries,
    )

    return response
```

Inspect both response collections:

```python
response = delete_messages(messages)

for item in response.get("Successful", []):
    print(f"Deleted: {item['Id']}")

for item in response.get("Failed", []):
    print(f"Delete failed: {item['Id']} - {item['Message']}")
```

Batch deletion should be performed only for messages whose business processing has completed successfully.

## Reliable Python Consumer Pattern

A production consumer should acknowledge messages only after durable processing.

The following example demonstrates a simplified PostgreSQL-backed idempotent consumer.

Assume the database has a table:

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(128) PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Python implementation:

```python
import json
import logging

import boto3
import psycopg

logger = logging.getLogger(__name__)

session = boto3.Session(region_name="ap-south-1")
sqs = session.client("sqs")

QUEUE_URL = "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-processing"
DATABASE_URL = "postgresql://app_user:password@localhost:5432/orders"


def process_event(connection, event: dict) -> None:
    event_id = event["event_id"]

    with connection.transaction():
        with connection.cursor() as cursor:
            cursor.execute(
                """
                INSERT INTO processed_events (event_id)
                VALUES (%s)
                ON CONFLICT (event_id) DO NOTHING
                RETURNING event_id
                """,
                (event_id,),
            )

            inserted = cursor.fetchone()

            if inserted is None:
                logger.info("Duplicate event skipped: %s", event_id)
                return

            cursor.execute(
                """
                UPDATE orders
                SET status = %s
                WHERE order_id = %s
                """,
                (
                    event["status"],
                    event["order_id"],
                ),
            )


def consume_once() -> None:
    response = sqs.receive_message(
        QueueUrl=QUEUE_URL,
        MaxNumberOfMessages=10,
        WaitTimeSeconds=20,
        MessageSystemAttributeNames=[
            "ApproximateReceiveCount",
        ],
    )

    messages = response.get("Messages", [])

    for message in messages:
        try:
            event = json.loads(message["Body"])

            with psycopg.connect(DATABASE_URL) as connection:
                process_event(connection, event)

            sqs.delete_message(
                QueueUrl=QUEUE_URL,
                ReceiptHandle=message["ReceiptHandle"],
            )

            logger.info(
                "Message processed and acknowledged: %s",
                message["MessageId"],
            )

        except (KeyError, ValueError, TypeError):
            logger.exception(
                "Invalid message: %s",
                message.get("MessageId"),
            )

        except Exception:
            logger.exception(
                "Message processing failed: %s",
                message.get("MessageId"),
            )
```

This example demonstrates the processing sequence, not a complete worker runtime.

Production implementations should additionally:

- Use a managed database connection pool.
- Configure SDK connection and read timeouts.
- Implement structured logging and distributed tracing.
- Classify transient and permanent failures.
- Configure DLQ behavior.
- Handle graceful shutdown.
- Extend visibility for long-running operations.
- Avoid logging credentials or sensitive message content.
- Use workload IAM roles rather than embedded AWS credentials.

The database transaction makes the event deduplication record and business update atomic within PostgreSQL. The subsequent SQS deletion remains a separate operation, so duplicate delivery is still possible and must be handled.

## Monitoring Visibility and Deletion Behavior

Queue-level metrics help identify messages that are not being processed or acknowledged correctly.

| CloudWatch metric | Purpose |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages available for retrieval |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently in flight |
| `ApproximateNumberOfMessagesDelayed` | Messages delayed before delivery |
| `ApproximateAgeOfOldestMessage` | Age of the oldest message |
| `NumberOfMessagesReceived` | Number of messages received |
| `NumberOfMessagesDeleted` | Number of messages deleted |
| `NumberOfEmptyReceives` | Number of receive requests that returned no messages |

Metrics are approximate and may be delayed.

### Detect Stuck In-Flight Messages

A continuously increasing `ApproximateNumberOfMessagesNotVisible` value can indicate:

- Workers are processing messages slowly.
- Visibility timeouts are too long.
- Consumers are not deleting messages.
- Worker concurrency is insufficient.
- Downstream dependencies are unavailable.

Compare in-flight messages with processing duration and worker activity before changing visibility settings.

### Detect Repeated Delivery

Use `ApproximateReceiveCount` to inspect how many times a message has been received.

```bash
aws sqs receive-message \
    --queue-url "$QUEUE_URL" \
    --max-number-of-messages 5 \
    --message-system-attribute-names ApproximateReceiveCount \
    --region ap-south-1
```

A high receive count can indicate:
- Repeated processing failures.
- Visibility timeout expiration.
- Consumer crashes.
- Missing delete operations.
- Downstream service instability.

Avoid using receive count as the only failure signal. Combine it with application-level logs, metrics, and traces.

## Security and IAM Permissions

Message deletion and visibility operations require specific SQS permissions.

| Operation | IAM permission |
|---|---|
| Delete one message | `sqs:DeleteMessage` |
| Delete multiple messages | `sqs:DeleteMessage` |
| Change visibility | `sqs:ChangeMessageVisibility` |
| Receive messages | `sqs:ReceiveMessage` |
| Inspect queue attributes | `sqs:GetQueueAttributes` |
| Redrive messages | Relevant SQS message-move and queue permissions |

Example policy for a worker:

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
            "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-processing"
        }
    ]
}
```

Production security practices:

- Give consumers only the permissions required for processing.
- Separate producer and consumer IAM roles.
- Avoid granting purge or delete-queue permissions to workers.
- Use TLS for API requests.
- Review queue resource policies for cross-account access.
- Review KMS permissions when using customer-managed encryption keys.
- Use IAM roles for EC2, ECS, EKS, and Lambda workloads.
- Audit administrative operations through CloudTrail.

## Common Mistakes and Production Pitfalls

### Deleting with MessageId Instead of ReceiptHandle

`DeleteMessage` requires a receipt handle, not a message ID.

Use the handle returned by the receive operation.

### Deleting Before Processing Completes

Deleting immediately after receiving a message can permanently lose work if processing subsequently fails.

Complete durable business processing before deletion.

### Reusing an Old Receipt Handle

Receipt handles can change between receive operations.

Always use the latest receipt handle.

### Setting Visibility Timeout Too Low

A timeout shorter than the processing duration can cause redelivery while the original worker is still active.

Use measured processing durations and visibility extensions.

### Setting Visibility Timeout Too High

An excessively long timeout delays recovery after a worker crashes.

Use a reasonable default and extend visibility only when necessary.

### Assuming Visibility Timeout Prevents Every Duplicate

Standard queues provide at-least-once delivery.

Visibility timeout reduces concurrent delivery but does not eliminate duplicate processing.

Implement idempotency.

### Treating Batch Deletion as Atomic

Batch deletion can partially succeed.

Inspect `Successful` and `Failed` entries separately.

### Releasing Messages Without Backoff

Setting visibility to zero repeatedly can create retry storms.

Use controlled delays, bounded retries, and DLQs.

### Ignoring FIFO Message Group Blocking

An undeleted FIFO message can prevent later messages in the same group from progressing.

Monitor failed messages and choose message groups based on the required ordering boundary.

### Extending Visibility Indefinitely

Visibility extensions cannot exceed the 12-hour maximum measured from initial receipt.

Break long-running operations into smaller tasks or use a workflow orchestration service when necessary.

## Production Best Practices

- Delete messages only after durable business processing succeeds.
- Always use the latest receipt handle.
- Implement idempotent consumers because duplicate delivery remains possible.
- Choose queue-level visibility timeout based on measured processing duration.
- Extend visibility for long-running tasks using a heartbeat mechanism.
- Avoid excessively long visibility timeouts that delay failure recovery.
- Use batch deletion for throughput while handling partial failures.
- Apply bounded retry policies and configure dead-letter queues.
- Monitor visible messages, in-flight messages, oldest-message age, and receive counts.
- Keep FIFO message groups aligned with business ordering requirements.
- Protect deletion, purge, and queue administration operations through least-privilege IAM.
- Test worker crashes, database failures, network interruptions, and duplicate delivery before production deployment.

## Key Takeaways

- `DeleteMessage` acknowledges successful processing, while `ChangeMessageVisibility` controls when an unacknowledged message becomes available again.
- Receipt handles are receive-operation-specific; always use the latest handle returned by SQS.
- Set visibility timeouts according to processing duration and extend them for long-running tasks without exceeding the 12-hour limit.
- Visibility timeout does not guarantee exactly-once processing; use durable application-level idempotency.
- Combine controlled retries, dead-letter queues, monitoring, and least-privilege IAM to operate reliable SQS consumers.